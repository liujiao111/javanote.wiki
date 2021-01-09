# Dubbo

<img src="data:image/jpeg;base64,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"/>

## Dubbo介绍

> Dubbo是阿里巴巴开源的一个高性能、轻量级的RPC框架

Dubbo的三个核心能力：

- 面向接口的远程方法调用；
- 只能容错和负载均衡；
- 服务自动注册和发现

官网地址：http://dubbo.apache.org/zh-cn/index.html



Dubbo的核心组件：

- Provider：服务提供方；
- Consumer：调用远程服务的服务消费方；
- Registry：服务注册与发现中心；
- Monitor：统计服务调用次数和调用时间的监控中心；
- Container：服务运行容器，负责启动、加载、运行服务提供者



调用关系说明：

- 虚线代表异步调用，实线代表同步访问；
- 蓝色虚线：在启动时完成功能；
- 红色虚线：程序运行中执行的功能



调用流程：

- 服务提供者在服务容器启动时，向注册中心注册自己提供的服务
- 服务消费者在启动时，向注册中心订阅自己所需的 服务；
- 注册中心向服务消费者返回服务提供者地址列表，如果有列表变更，会基于长连接推送变更数据给消费者
- 服务消费者从提供者地址列表中基于软负载均衡算法选择一台提供者进行调用，如果调用失败，则重新选择一台

在调用过程中，服务提供者和消费者在内存中的调用次数和调用时间等信息会定时每分钟发送到监控中心进行记录。



Dubbo官方推荐使用Zookeeper来作为服务注册与发现中心。



## Dubbo实战

Dubbo中的所有服务调用都是基于双方约定好的接口进行调用的。

Dubbo开发有三种形式：

- 基于XML配置
- 基于注解配置
- java硬编码



java硬编码方式适合需要基于Dubbo实现自定义框架的场景，XML配置方式在生产中比较常见，因此下文中会以XML配置方式来实现Dubbo案例实战。

dubbo开发基本步骤有：

- 定义API模块，用于规范双方接口协定；
- 提供Provider模块，引入API模块依赖，并实现API模块中需要暴露的接口，并将其注册到注册中心上，对外来统一提供服务；
- 提供Consumer模块，引入API模块，并且引入与提供者相同的注册中心，并进行服务调用。



以下是详细的实现步骤：

- 创建项目`dubbodemo`并导入maven坐标：

```
  <properties>
      <dubbo.version>2.7.5</dubbo.version>
    </properties>
  
    <dependencyManagement>
      <dependencies>
        <dependency>
          <groupId>com.liu</groupId>
          <artifactId>service-api</artifactId>
          <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo</artifactId>
          <version>${dubbo.version}</version>
          <exclusions>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-common</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-common</artifactId>
          <version>${dubbo.version}</version>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-registry-zookeeper</artifactId>
          <version>${dubbo.version}</version>
          <exclusions>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-remoting-api</artifactId>
            </exclusion>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-common</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-registry-nacos</artifactId>
          <version>${dubbo.version}</version>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-rpc-dubbo</artifactId>
          <version>${dubbo.version}</version>
          <exclusions>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-remoting-api</artifactId>
            </exclusion>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-common</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-remoting-netty4</artifactId>
          <version>${dubbo.version}</version>
          <exclusions>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-remoting-api</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
        <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo-serialization-hessian2</artifactId>
          <version>${dubbo.version}</version>
          <exclusions>
            <exclusion>
              <groupId>org.apache.dubbo</groupId>
              <artifactId>dubbo-common</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
      </dependencies>
    </dependencyManagement>
```

  

- 创建API项目`service-api`并定义接口`HelloService`：

```
  public interface HelloService {
    String sayHello(String name);
  }
```

- 创建Provider项目`service-provider`，引入API以及dubbo依赖，并实现提供远程调用的接口：

```
  	<dependency>
        <groupId>com.lagou</groupId>
        <artifactId>service-api</artifactId>
        <version>1.0-SNAPSHOT</version>
      </dependency>
     //...dubbo相关依赖
```

  

```
  public class HelloServiceImpl implements HelloService {
  
    @Override
    public String sayHello(String name) {
      try {
        Thread.sleep(100);
      } catch (InterruptedException e) {
        e.printStackTrace();
      }
      return "hello : " + name;
    }
  }
```

  

- 在XML文件`dubbo-provider.xml`中配置可供远程调用的接口信息：

```
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://dubbo.apache.org/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beans        http://www.springframework.org/schema/beans/spring-beans-4.3.xsd        http://dubbo.apache.org/schema/dubbo        http://dubbo.apache.org/schema/dubbo/dubbo.xsd">
    <!-- 提供方应用信息，用于计算依赖关系 -->
    <dubbo:application name="service-provider" owner="liujiao" />
  
    <!-- 使用multicast广播注册中心暴露服务地址 -->
    <dubbo:registry address="zookeeper://106.75.177.44:2181" />
  
    <!-- 用dubbo协议在20880端口暴露服务 -->
    <dubbo:protocol name="dubbo" port="20885" />
  
    <!-- 声明需要暴露的服务接口 -->
    <dubbo:service interface="com.liu.service.HelloService" ref="helloService" />
  
    <!-- 和本地bean一样实现服务 -->
    <bean id="helloService" class="com.liu.service.impl.HelloServiceImpl" />
  </beans>
```

  

- 定义Consumer项目`service-consumer`，引入API依赖，并编写远程调用逻辑：

```
  ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("classpath:dubbo-consumer.xml");
      context.start();
      HelloService bean = context.getBean(HelloService.class);
      String liujiao = bean.sayHello("liujiao");
      System.out.println(liujiao);
      System.in.read();
```

  

- 在XML文件`dubbo-consumer.xml`中配置消费调用方细节：

```
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:dubbo="http://dubbo.apache.org/schema/dubbo"
         xsi:schemaLocation="http://www.springframework.org/schema/beans        http://www.springframework.org/schema/beans/spring-beans-4.3.xsd        http://dubbo.apache.org/schema/dubbo        http://dubbo.apache.org/schema/dubbo/dubbo.xsd">
  <!-- 提供方应用信息，用于计算依赖关系 -->
  <dubbo:application name="service-consumer"   owner="hhhh">
      <!--运维使用的端口，如果provider启动后会默认占用22222这个端口，因此该项目启动会提示该端口被占用，不影响启动，我们可以在这指定其他端口-->
      <dubbo:parameter key="qos.port" value="23232"></dubbo:parameter>
  </dubbo:application>
  
  <!-- 使用multicast广播注册中心暴露服务地址 -->
  <dubbo:registry address="zookeeper://106.75.177.44:2181" />
  <!--timeout：调用超时
  mock:mock="true" 当调用接口超时时，会调用mock类返回mock定义的返回值
  reties：请求失败后的重试次数：（注意：需要保证接口幂等）-->
      <dubbo:consumer  timeout="1000" retries="3"/>
  <dubbo:protocol name="dubbo"/>
  <!--mock也可以在某个service引用上定义：类包名规则：com.liu.service.HelloServiceMock"-->
  <dubbo:reference id ="helloService" interface="com.liu.service.HelloService"/>
  </beans> 
```

  需要注意的是，在服务提供方和消费方的XML中配置的注册中心协议和地址必须保持一致，其他相关的细节配置说明在XML文件中已经作了详细注释。



- 启动：先启动服务提供方main方法， 然后启动服务消费方main方法，在控制台打印：

```
  hello : liujiao
```

  证明已经成功完成dubbo远程调用。

  备注：在启动之前，必须保证zookeeper已经启动，并且能够访问。

  

代码地址：https://github.com/liujiao111/dubbodemo

## Dubbo高级



### SPI机制



> SPI 全称为 (Service Provider Interface) ，是JDK内置的一种服务提供发现机制。 目前有不少框架用它 来做服务的扩展发现，简单来说，它就是一种动态替换发现的机制。使用SPI机制的优势是实现解耦， 使得第三方服务模块的装配控制逻辑与调用者的业务代码分离。

##### JAVA SPI



实现步骤：

- 定义接口

  新建一个module名为`java-spi-api`，定义接口`DemoService`：

```
  public interface DemoService {
      String sayHello();
  }
```

  

- 定义实现类，并根据SPI约定进行配置

  新建module名为`java-spi-impl`，并导入模块`java-spi-api`依赖，编写实现类`DemoServiceImpl`：

```
  public class DemoServiceImpl implements DemoService {
      @Override
      public String sayHello() {
          return "Hello Java Spi!!";
      }
  }
```

  在resources目录下新建一个目录`/META-INF/services`，在该目录下创建一个以接口全限定名为名称的文件，在该文件中写入实现类的全限定名。

- 通过SPI获取实现类并调用

  新建module名为`java-spi-main`，导入`java-spi-impl`和`java-spi-api`的依赖，并利用SPI获取类，调用

```
  public class SpiMain {
  
      public static void main(String[] args) {
          ServiceLoader<EmailService> demoServices = ServiceLoader.load(EmailService.class);
          for (EmailService demoService : demoServices) {
              System.out.println(demoService.sayHello("dfdd"));
          }
      }
  }
```



##### Dubbo Spi

Dubbo Spi可以通过Adaptice动态加载URL指定的接口。



实现步骤：

- 与Java Spi实现类似，接口上需要添加`@SPI`注解，方法上添加`@Adaptive`注解，并且在接口中传入形参`org.apache.dubbo.common.URL`,如下所示：

```
import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.Adaptive;
import org.apache.dubbo.common.extension.SPI;

@SPI
public interface EmailService {
    @Adaptive
    String sayHello(URL url);
}
```

- 在SPI配置文件中指定实现类的名称

```
  email1=com.liu.service.impl.EmailServiceImpl
```

  

- 使用Dubbo Spi来获取实现类并完成调用

```
  import com.liu.EmailService;
  import org.apache.dubbo.common.URL;
  import org.apache.dubbo.common.extension.ExtensionLoader;
  
  public class DubboSpiMain {
  
      public static void main(String[] args) {
          URL url = URL.valueOf("test://localhost/email?email.service=email2");
          EmailService activateExtension = ExtensionLoader.getExtensionLoader(EmailService.class).getAdaptiveExtension();
          System.out.println(activateExtension.sayHello(url));
      }
  }
```

  注意： 

  - 因为在这里只是临时测试，所以为了保证URL规范，前面的信息均为测试值即可，关键的点在于 email.service 参数，这个参数的值指定的就是具体的实现方式。关于为什么叫 email.service 是因为这个接口的名称，其中后面的大写部分被dubbo自动转码为 . 分割。
  - 通过 getAdaptiveExtension 来提供一个统一的类来对所有的扩展点提供支持(底层对所有的扩展 点进行封装)。 
  - 调用时通过参数中增加 URL 对象来实现动态的扩展点使用。
  -  如果URL没有提供该参数，则该方法会使用默认在 SPI 注解中声明的实现。



Dubbo Spi底层实现是动态代理。

Dubbo Spi与Java Spi的区别：

- Java Spi会一次性加载所有的扩展点，比较耗时，浪费资源,Dubbo Spi可以根据所需进行动态加载，无需全部加载；
- Java Spi加载时如果有扩展点加载失败，则所有扩展点都不可用，Dubbo中每个扩展点相互独立，加载互不影响；
- Dubbo Spi提供了对扩展点包装的功能，并且支持通过set方式对其他扩展点进行注入。



### Dubbo负载均衡

负载均衡是指将请求分摊到多个操作单元上进行执行，从而共同完成工作任务。



Dubbo内置的负载均衡策略：

- 随机（random）
- 轮询（roundrobin）
- 最少活跃调用数（leastactive）
- 一致性hash（consistenthash）
- shortestresponse

默认为随机。



dubbo负载均衡策略既可以在消费端进行配置，也可以在服务端进行配置，可以配置服务级别，也可以配置方法级别。



服务端服务级别配置示例：

```
<dubbo:service interface="com.liu.service.HelloService" ref="helloService" loadbalance="roundrobin"/>
```

服务端方法级别配置：

```
<dubbo:service interface="com.liu.service.HelloService" ref="helloService" >
    <dubbo:method name="sayHello" loadbalance="random" />
  </dubbo:service>
```

客户端服务级别配置：

```
<dubbo:reference cache="true" id ="helloService" interface="com.liu.service.HelloService" loadbalance="random"/>
```

客户端方法级别配置：

```
<dubbo:reference id ="helloService" interface="com.liu.service.HelloService" loadbalance="random">
<dubbo:method name="sayHello" loadbalance="random"/>
</dubbo:reference>
```





除了使用内置的负载均衡策略外，dubbo还支持自定义负载均衡策略。



下面我们就来实现一个自定义负载均衡器，会对IP和端口号进行排序，并选择第一台节点进行调用。



自定义负载均衡策略实现步骤：

- 定义一个自定义负载均衡器，导入`dubbo`坐标

```
  <dependency>
          <groupId>org.apache.dubbo</groupId>
          <artifactId>dubbo</artifactId>
      </dependency>
```

  

- 实现`LoadBalance`接口，并重写`select`方法 

```
  public class OnlyFirstloadbalance implements LoadBalance {
      @Override
      public <T> Invoker<T> select(List<Invoker<T>> list, URL url, Invocation invocation) throws RpcException {
          //按照ip、port排序后，选择第一个
          return list.stream().sorted((i1, i2) -> {
              int ipCompare = i1.getUrl().getIp().compareTo(i2.getUrl().getIp());
              if(ipCompare == 0) {
                  return Integer.compare(i1.getUrl().getPort(), i2.getUrl().getPort());
              }
              return ipCompare;
          }).findFirst().get();
      }
  }
```

- 使用SPI机制配置

```
  onlyfirstBalance=com.liu.OnlyFirstloadbalance
```

- 在其他项目中引入即可。

  

### Dubbo过滤器



Dubbo提供了过滤器功能，通过该机制能在执行目标前后执行我们自己制定的代码逻辑。



可以实现的功能：

- IP白名单限制
- 监控
- 日志记录



Dubbo过滤器实现步骤：

- 自定义过滤器类，实现` org.apache.dubbo.rpc.Filter `接口；

```
  import org.apache.dubbo.common.constants.CommonConstants;
  import org.apache.dubbo.common.extension.Activate;
  import org.apache.dubbo.rpc.*;
  import org.apache.dubbo.rpc.Filter;
  
  @Activate(group = {CommonConstants.PROVIDER})
  public class LogFilter implements Filter {
      @Override
      public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
          Long start = System.currentTimeMillis();
          try {
              System.out.println("拦截到啦");
              return invoker.invoke(invocation);
          } finally {
              Long end = System.currentTimeMillis();
              System.out.println("耗时：" + (end - start));
          }
      }
  }
```

  使用` org.apache.dubbo.common.extension.Activate `接口进行对类进行注册 通过group 可以 指定生产端 消费端

- 在reources/META-INF/dubbo目录下新建一个文件，文件名为`org.apache.dubbo.rpc.Filter`，写入`LogFilter`类的全限定名

- 在需要进行拦截的项目中引入spi依赖，启动后即可生效

```
  <dependency>
        <groupId>com.liu</groupId>
        <artifactId>dubbo-filter</artifactId>
        <version>1.0-SNAPSHOT</version>
      </dependency>
```



一般情况下，这种非业务功能都会单独进行开发，然后使用SPI机制进行引入。



### Dubbo异步调用



Dubbo默认为同步阻塞调用，也可以自定义实现异步调用，异步调用会返回一个 Future 对 象。



- 消费方指定异步调用：

```
<dubbo:reference id ="helloService" interface="com.liu.service.HelloService" loadbalance="random">
    <dubbo:method name="sayHello" async="true" loadbalance="random"/>
</dubbo:reference>
```

async为true即表示异步调用

- 异步调用并获取返回值：

```
Future<Object> future = RpcContext.getContext().getFuture();
Object o = future.get();
System.out.println(o);
```

异步调用需要通过`Future`来获取异步返回值。



### Dubbo线程池

Dubbo中的线程池模型：

配置：

```\
<dubbo:protocol name="dubbo" port="20885" threadpool="limited"/>
```



- `fixed`：固定大小线程池，启动时创建线程，不关闭，一直持有。默认线程池类型，默认为创建200个线程。
- `cached`：非固定大小线程池，当线程不足时，会自动创建
- `limited` 可伸缩线程池，但池中的线程数只会增长不会收缩。只增长不收缩的目的是为了避免收缩时突然来了大流量引起的性能问题。
- `eager` 优先创建`Worker`线程池.



Dispatcher

- `all` 所有消息都派发到线程池，包括请求，响应，连接事件，断开事件，心跳等。

- `direct` 所有消息都不派发到线程池，全部在 IO 线程上直接执行。

- `message` 只有请求响应消息派发到线程池，其它连接断开事件，心跳等消息，直接在 IO 线程上执行。

- `execution` 只有请求消息派发到线程池，不含响应，响应和其它连接断开事件，心跳等消息，直接在 IO 线程上执行。

- `connection` 在 IO 线程上，将连接断开事件放入队列，有序逐个执行，其它消息派发到线程池。

  

自定义线程池实现线程池监控，每隔三秒打印线程数量，如果使用的线程数量超过总线程数的90%，则报警。

- 定义线程监控代码：

```
  public class WatchingThreadPool extends FixedThreadPool implements Runnable {
  
      private static final Logger LOGGER = LoggerFactory.getLogger(WatchingThreadPool.class);
  
      private static final  double ALARM_PERCENT = 0.90;
  
      private final Map<URL, ThreadPoolExecutor> THREAD_POOLS = new ConcurrentHashMap<>();
  
      public WatchingThreadPool() {
          //每隔3秒打印线程使用情况
          Executors.newSingleThreadScheduledExecutor().scheduleWithFixedDelay(this, 1, 3, TimeUnit.SECONDS);
      }
  
      @Override
      public Executor getExecutor(URL url) {
  
          //从父类中创建线程池
          Executor executor = super.getExecutor(url);
          if(executor instanceof ThreadPoolExecutor) {
              THREAD_POOLS.put(url, (ThreadPoolExecutor) executor);
          }
          return executor;
      }
  
      @Override
      public void run() {
          //遍历线程池，如果超出指定的部分，进行操作， 比如发端短信等
          for (Map.Entry<URL, ThreadPoolExecutor> entry : THREAD_POOLS.entrySet()) {
              URL key = entry.getKey();
              ThreadPoolExecutor executor = entry.getValue();
  
              //当前执行中的线程数
              int activeCount = executor.getActiveCount();
              //总线程数
              int corePoolSize = executor.getCorePoolSize();
  
              double used = (double) activeCount / corePoolSize;
              int usedNum = (int) (used * 100);
              LOGGER.info("线程池执行状态：[{}/{}]:{}%", activeCount, corePoolSize, usedNum);
  
              if(used >= ALARM_PERCENT) {
                  LOGGER.error("超出警戒值！host:{}，当前已使用量：{}%, URL:{}", key.getIp(), usedNum, key);
              }
          }
      }
  }
```

  在该类中，继承dubbo的`FixedThreadPool`，从而实现fixed固定线程池的扩展，并实现了`Runnable`接口， 每隔三秒钟获取到当前执行的线程数和总线程数的比例，超过一定的阈值则打印出警戒。

- 注册为SPI：在`resources/META-INF/dubbo`下创建文件`org.apache.dubbo.common.threadpool.ThreadPool`，并将`WatchingThreadPool`全限定名写入文件中，起名为`watching`：

```
  watching=com.liu.thread.WatchingThreadPool
```

  

- 在服务提供方引入SPI依赖，并修改其实现，模拟接口延时

```
  @Override
    public String sayHello(String name) {
      try {
        TimeUnit.SECONDS.sleep(1);
      } catch (InterruptedException e) {
        e.printStackTrace();
      }
      return "hello2 : " + name;
    }
```

- 将服务提供方的线程池类型改为自定义的线程池类型

```
    <dubbo:protocol name="dubbo" port="20885" threadpool="watching"/>
```

  

- 为了模拟并发情况，在消费方创建大量线程去调用接口

```
  public static void main(String[] args) throws IOException, InterruptedException, ExecutionException {
      ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("classpath:dubbo-consumer.xml");
      context.start();
      HelloService bean = context.getBean(HelloService.class);
      while (true) {
        for (int i = 0; i < 1000; i++) {
          Thread.sleep(5);
          new Thread(new Runnable() {
            @Override
            public void run() {
              String liujiao = bean.sayHello("liujiao");
              System.out.println(liujiao);
            }
          }).start();
        }
      }
    }
```

  

- 启动服务提供者以及消费者，可以在提供者控制台看到打印的线程占用情况，当占用量达到设定阈值后，控制台打印超出警戒的提示

```
  20:04:53.836 [pool-5-thread-1] INFO  com.liu.thread.WatchingThreadPool.run(WatchingThreadPool.java:49) - 线程池执行状态：[166/200]:83%
  20:04:56.835 [pool-5-thread-1] INFO  com.liu.thread.WatchingThreadPool.run(WatchingThreadPool.java:49) - 线程池执行状态：[164/200]:82%
  20:04:59.834 [pool-5-thread-1] INFO  com.liu.thread.WatchingThreadPool.run(WatchingThreadPool.java:49) - 线程池执行状态：[166/200]:83%
  20:05:02.833 [pool-5-thread-1] INFO  com.liu.thread.WatchingThreadPool.run(WatchingThreadPool.java:49) - 线程池执行状态：[158/200]:79%
  20:05:05.832 [pool-5-thread-1] INFO  com.liu.thread.WatchingThreadPool.run(WatchingThreadPool.java:49) - 线程池执行状态：[156/200]:78%
```

  

### Dubbo服务降级



1. 屏蔽，不进行调用，直接返回null或者其他值

```
<dubbo:consumer  timeout="1000" mock="force:return null" retries="3"/>
```

2. 调用失败时，返回null或者指定值

 ```
   <dubbo:consumer  timeout="1000" mock="fail:return 失败啦" retries="3"/>
 ```

3. 自定义返回值：

   将mock设置为true：

 ```
   <dubbo:consumer  timeout="1000" mock="true" retries="3"/>
 ```

   并自定义类来处理超时：

 ```
   public class HelloServiceMock implements HelloService{
       @Override
       public String sayHello(String name) {
           return "不好意思，请求超时啦";
       }
   }
 ```

   这里需要注意：HelloServiceMock的名字为dubbo:refrence中的接口名加+Mock



### Dubbo调用结果返回值缓存



```
<dubbo:reference cache="true" />
```





### Dubbo集群容错方案



- 失败自动切换自动重试其他机器（默认）
- 快速失败，立即报错
- 失败安全，出现异常时，直接忽略
- 失败自动恢复，记录失败请求，定时重发
- 并行调用多个服务器，只要成功一个即可返回
- 广播逐个调用所有提供者，任意一个报错则报错



代码地址：https://github.com/liujiao111/dubbodemo