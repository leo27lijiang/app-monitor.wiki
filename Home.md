## 概述
app-monitor是一个对应用监控的一个补充，它提供一个嵌入式的模块与应用集成，为应用提供监控的途径和手段，将应用需要对外展示的数据与外部的监控系统进行关联，应用内部着重点应该是哪些数据是监控感兴趣的从而提供那些数据，而app-monitor的作用就是为应用和监控系统架起一个桥梁。这里需要区分业务监控和应用监控的概念，在一定层面上这两者是有重叠的，但是侧重点不一样，另外，JVM的监控也是应用监控的一部分，但是这部分的监控因为JVM提供RMI的方式可以从外部进行监控，所以不放在这个区域。

应用监控也有不足的地方：
* 不能监控自身的状态(GC/Crash)
* 对应用有一定的入侵

app-monitor存在两个依赖：
* remote-netty
* jackson-core

## 整体结构
![architecture](https://raw.githubusercontent.com/leo27lijiang/app-monitor/master/docs/monitor-architecture.png)
* 接收API是入口，之前有提到应用关注的是数据信息，所以接收API是收集所有源数据的入口。
* 工具包，大部分源数据是需要经过筛选和统计之后才具备监控的要素，所以工具包是辅助应用完成这类动作的。
* 指标定义/配置，不同的工具和监控指标需要的配置不一样，所以存在一个配置模块，但这个模块不一定是实体的(类似properties文件)。大部分的工具都有一个时间间隔，默认是60秒，可以通过设置JVM参数的方式 -Dcom.lefu.monitor.rate.监控指标名称=30 的方式修改具体指标的时间间隔。
* 通道，所有的监控数据必须有通道与监控系统关联，所以通道就是应用对外输出的基础。
* Net是网络通道，默认监听一个端口，任何连接上这个端口的连接会得到应用内部所有的监控数据指标。
* Log是日志通道，所有的监控数据会写入指定的日志中。

工具包默认提供的有：
* BasicUseful 原始数据工具类，什么都不做，将原始数据发往通道。
* PercentUseful 占比数据工具类，统计所有源数据里各元素的比重。
* ThroughputsUseful 流量数据工具类，进行TPS的统计。
* StatisticUseful 统计数据工具类，统计单一数据类型(整型)的基础监控数据(avg,count,min,max,sum)。

## 示例
下面给出一个简单的示例来说明app-monitor是如何工作的：

首先是Maven依赖
```xml
<dependency>
    <groupId>com.lefu</groupId>
    <artifactId>app-monitor</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```
1. 模拟程序
  ```java
package com.lefu.posmock;
import java.io.IOException;
import com.lefu.monitor.Way;
import com.lefu.monitor.core.DefaultReceiver;
import com.lefu.monitor.core.Timer;
import com.lefu.monitor.core.log.LogWay;
import com.lefu.monitor.core.net.NetWay;
import com.lefu.monitor.core.useful.BasicUseful;
import com.lefu.monitor.core.useful.PercentUseful;
import com.lefu.monitor.core.useful.StatisticUseful;
import com.lefu.monitor.core.useful.ThroughputsUseful;
 
public class Posmock {
    private DefaultReceiver receiver;
    private Way way;
    private Timer timer;
 
    public Posmock() {
        //接收API的实例
        receiver = new DefaultReceiver();
        //准备通道
        way = new LogWay("monitor");
        //如果使用NetWay，需要在后续进行启动，在程序结束时也要进行销毁动作
        //way = new NetWay();
        //简易的时间调度工具，很多工具都依赖它
        timer = new Timer();
        //这里开始是配置了，先给接收API指定一个默认处理工具类，如果不设计，app-monitor将什么都不做
        receiver.setDefaultTool(new BasicUseful(way));
        //为每个单独的监控指标配置独立的工具类
        receiver.setUseful("Flow", new ThroughputsUseful(way, timer));
        receiver.setUseful("UseTime", new StatisticUseful(way, timer));
        receiver.setUseful("Percent", new PercentUseful(way, timer));
    }
 
    public void start() {
        timer.startUp();
        //NetWay需要在这里启动
        //way.startUp();
    }
 
    public void work() {
        for (int i = 0; i < 5; i++) {
            Thread t = new Thread(new TaskMock(receiver));
            t.setDaemon(true);
            t.start();
        }
    }
 
    public void shutdown() {
        timer.destroy();
        //NetWay需要在这里销毁
        //way.destroy();
    }
 
    /**
     * @param args
     */
    public static void main(String[] args) {
        Posmock mock = new Posmock();
        mock.start();
        mock.work();
        try {
            System.in.read();
        } catch (IOException e) {
            e.printStackTrace();
        }
        mock.shutdown();
    }
}
  ```
1. 模拟的工作线程
  ```java
package com.lefu.posmock;
import java.util.Random;
import java.util.UUID;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import com.lefu.monitor.Pair;
import com.lefu.monitor.Receiver;
import com.lefu.monitor.util.SimpleStopwatch;
import com.lefu.monitor.util.Stopwatch;
 
public class TaskMock implements Runnable {
    private final Logger log = LoggerFactory.getLogger(getClass());
    private final Receiver api;
    private final Random random = new Random();
 
    public TaskMock(Receiver api) {
        this.api = api;
    }
 
    @Override
    public void run() {
        //Stopwatch是简易的计时器，还有一个跨实例的版本，可以参考测试用例
        Stopwatch stopwatch = new SimpleStopwatch();
        int i = 0;
        while (true) {
            //每个工具类处理的数据类是不一样的
            //ThroughputsUseful只是做流量的统计，所以它只需要定义指标名称即可，其他数据会被忽略
            api.putNoneMetrics("Flow");
            i++;
            if (i % 20 == 0) {
                //每20次随机生成一个小于5的数字，计算每个数据的比重(这里可以是数据，字符串或者对象)。
                api.putMetrics("Percent", String.valueOf(random.nextInt(5)));
            }
            //使用秒表，先标记
            stopwatch.mark();
            String msg = UUID.randomUUID().toString();
            try {
                Thread.sleep(random.nextInt(1000));
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            log.info("Do something {}", msg);
            //如果需要自定义监控内容，则如下，可以添加任意多的指标数据
            //api.putStatisticSets("DIY", new Pair[] {new Pair<String>("msg",msg), new Pair<Long>("time", end)});
            //统计每次的使用时间
            api.putMetrics("UseTime", stopwatch.get());
        }
    }
}
  ```
1. 如果使用的是网络通道(NetWay)，那么只需要使用命令：
  ```
$ telnet localhost 15678
 
输出类似：
[{"name":"UseTime","timestamp":"2015-01-22 09:28:21","datapoint":{"min":0,"max":1000,"count":653,"sum":316869.0,"avg":485.25114854517614}},{"name":"Percent","timestamp":"2015-01-22 09:28:26","datapoint":{"3":8,"total":32,"2":8,"1":3,"0":5,"4":8}},{"name":"Flow","timestamp":"2015-01-22 09:28:21","datapoint":{"TPS":310}}]
 
解析脚步示例(这部分是属于nagios调度使用的，了解即可)：
$ python jsonformat.py localhost 15678 UseTime:sum Flow:TPS Percent:total
[299394.0, 294, 30]
  ```
  监控的数据就会展示出来，网络通道默认使用的 15678 的端口，可以通过增加JVM参数 -Dcom.lefu.monitor.netway.port=15678 改变端口。

1. 如果使用的是日志通道(LogWay)，那么只需要查看指定的日志内容即可。

1. app-monitor默认使用的数据结构是JSON，如果需要自定义，为指定的工具类提供StatisticFormat的实例即可