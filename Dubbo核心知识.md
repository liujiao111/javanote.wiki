# Dubbo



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

![https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fstatic.lsd365.com%2Fupload%2Fimage%2Flingsidao%2F20200321%2F1584782162227498.png&refer=http%3A%2F%2Fstatic.lsd365.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=jpeg?sec=1612438197&t=fee30d4769d8d1273072157c96918b34](https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fstatic.lsd365.com%2Fupload%2Fimage%2Flingsidao%2F20200321%2F1584782162227498.png&refer=http%3A%2F%2Fstatic.lsd365.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=jpeg?sec=1612438197&t=fee30d4769d8d1273072157c96918b34)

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