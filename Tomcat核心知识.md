
## Tomcat系统架构

软件以及源码下载地址：

https://tomcat.apache.org/download-80.cgi



#### 1 浏览器访问服务器的流程

- 用户发起请求
- 浏览器发起TCP连接请求
- 服务器接收请求并建立连接
- 浏览器生成HTTP格式的数据包
- 发送请求数据包
- 解析HTTP格式数据包
- 执行请求
- 生成HTTP格式的数据包
- 服务器发送响应数据包给浏览器
- 浏览器解析HTTP格式的数据包
- 浏览器呈现静态数据给用户

注意浏览器访问服务器使用的是HTTP协议，HTTP是应用层协议，用于定义数据通信的格式，具体的数据传输使用的是TCP/IP协议

#### 2 Tomcat请求处理流程

Tomcat是一个HTTP服务器（能够接收并处理HTTP请求，因此是一个HTTP服务器）



Tomcat请求处理流程：HTTP服务器接收到请求之后，把请求交给Servlet容器来处理，Servlet容器通过Servlet接口调用业务处理类。



Servlet容器和Servlet接口共同组成了Servlet规范。



Tomcat既按照Servlet规范要求去实现了Servlet容器，同时也具有HTTP服务器的功能，因此Tomcat有两个身份：

- HTTP服务器
- Servlet容器



#### 3 Tomcat Servlet容器处理流程

![image-20201216203812085](C:\Users\hgvgh\AppData\Roaming\Typora\typora-user-images\image-20201216203812085.png)

当请求某个URL资源时：

- HTTP服务器会把请求信息封装为ServletRequest对象；
- 根据请求的URI资源映射定位对应的处理Servlet；
- 如果Servlet还未被加载， 则使用反射机制创建该Servlet，并调用Servlet的init方法来完成初始化；
- 调用该Servlet的service方法来处理请求，并将请求结果封装为ServletResponse对象；
- 把  ServletResponse对象返回给HTTP服务器，HTTP服务器将数据返回客户端。

#### 4 Tomcat整体架构

两个核心组件：

- Connector连接器组件：负责和客户端的Socket通信，网络字节流和request、response的转化，对应角色：HTTP服务器

- Container容器组件：加载和管理Servlet，并处理请求逻辑，：对应角色：Servlet容器，



#### 5 Tomcat连接器组件Coyote

Coyote是Tomcat连接器组件的名称。客户端通过Coyote与服务器建立连接，发送请求并返回响应。

- Coyote封装了底层的网络通信(Socket请求以及请求响应）
- Coyote使Catalina容器（容器组件）与具体的请求协议以及IO操作方式完全解耦；
- Coyote将Socket输入转换为Request对象，进一步封装后交由Catalina容器进行处理，处理完成后，Catalina通过Coyote提供的Response对象将结果写入流中；
- Coyote负责具体协议（应用层）和IO（传输层）相关内容

![image-20201216205250667](C:\Users\hgvgh\AppData\Roaming\Typora\typora-user-images\image-20201216205250667.png)

Tomcat支持的应用层协议：

- HTTP/1.1
- AJP
- HTTP/2

Tomcat支持的IO模型：

- NIO
- NIO2
- APR



Coyote的组件：

- EndPoint：Coyote通信端点，即通信监听的接口，是具体Socket接收和发送处理器，是对传输层的抽象，因此EndPoint是用来实现TCP/IP协议的；
- Processor：Coyote协议处理接口，Processor接收来自EndPoint的Socket读取字节流解析成Tomcat的Request对象，并通过Adaptor将其交由容器处理，Processor是对应用层协议的抽象；
- ProtocolHandler：Coyote接口，包括EndPoint和Processor两部分
- Adaptor：负责将Tomcat Request对象转换为ServletRequest对象



#### 6 Tomcat Servlet容器Catalina

Tomcat是由一系列可配置的组件构成的Web容器，而Catalina是Tomcat的Servlet容器。

可以认为整个Tomcat就是一个Catalina实例，Tomcat启动的时候就会初始化这个实例，Catalina实例通过加载server.xml完成其他实例的创建，创建并管理一个Server,Server创建并管理多个服务，每个服务又可以有多个Connector和一个Container。

- Catalina：负责解析Tomcat的配置文件，以此来创建服务器Server组件并进行管理；
- Server：
- Service：是Server内部的组件，一个Server包含多个Service,它将若干个Connector组件绑定到一个Container；
- Container:容器，负责处理用户的Servlet请求，并返回对象给web用户的模块



Container组件包含：

- Engine：表示整个Catalina的Servlet引擎，用来管理多个虚拟站点，一个Service最多只能有一个Engine,但是一个引擎包含多个Host；
- Host：代表一个虚拟主机，一个HOST可以包含多个Context；
- Context：表示一个web应用程序，一个web应用可以包含多个Wrapper；
- Wrapper：表示一个Servletr，Wrapper作为容器中的最底层，不能包含子容器。



## Tomcat服务器核心配置

配置文件：conf/server.xml

核心配置组件结构：

```
<server>
	<listener>
	</listener>
	<GlobalNamingResources>
	</GlobalNamingResources>
	<service>
		<Executor />
		<Connector/>
		<Engine>
			<Host>
			</Host>
		</Engine>
	</service>
</server
```





<Executor />定义的是共享线程池，给Connector使用。

配置示例：

```

<Executor name="commonThreadPool"
namePrefix="thread-exec-"
maxThreads="200"
minSpareThreads="100"
maxIdleTime="60000"
maxQueueSize="Integer.MAX_VALUE"
prestartminSpareThreads="false"
threadPriority="5"
className="org.apache.catalina.core.StandardThreadExecutor"/>
```

相关参数介绍：

- name：线程池名，方便connector组件使用；

- namePrefix：所创建的每个线程的名称前缀，一个单独的线程名称为namePrefix+threadNumber ；

- maxThreads：线程池中最大线程数；

- minSpareThreads：活跃线程数，也就是核心线程数，这些线程不会被销毁，会一直存在；

- maxIdleTime：线程空闲时间，超过该时间后，空闲线程会被销毁，默认值为6000，单位毫秒，也就是一分钟；

- maxQueueSize：暂不需要改，表示在被执行前最大线程排队数目，默认为int的最大值；

  

使用：

```
<Connector port="8080" 
protocol="HTTP/1.1"
executor="commonThreadPool" 
maxThreads="1000"
minSpareThreads="100"
acceptCount="1000"
maxConnections="1000"
connectionTimeout="20000"
compression="on"
compressionMinSize="2048"
disableUploadTimeout="true"
redirectPort="8443"
URIEncoding="UTF-8" /> 
```



host标签：

- name：名称
- appBase：可执行程序存放目录（可以是相对路径，也可以是绝对路径）
- unpackWARS：是否解压war包，默认为true
- autoDeploy：是否自动部署



<context>标签可以将访问路径映射到磁盘上：

```
<Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
			
		<Context docBase="C:\Users\hgvgh\Desktop\lagou\ROOT" path="/web3"></Context> 

        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />

      </Host>
```



访问：http://localhost:8080/web3/时，就会去加载C:\Users\hgvgh\Desktop\lagou\ROOT下面的内容。注意的是这里的文件路径不要有中文。





## Tomcat类加载机制

#### 1 JVM类加载机制

类加载：字节码文件加载到JVM内存的过程。

类加载器（classloader）：其实也是一个类，JVM启动的时候先把类加载器加载到内存中，其他的类交由类加载器去进行加载。



JVM内置的类加载器：（这几个是父子关系）

- 引导类加载器：C++编写，加载java核心库（rt.jar）
- 扩展类加载器：JAVA编写，加载JAVA_HOME下面的类(ext/*.jar)
- 系统类加载器：默认的类加载器，搜索环境变量classpath中指明的路径。

此外，也可以自定义类加载器，继承系统类加载器，来加载指定路径的类文件。



类加载流程：

- 用户自己的类加载器，把加载请求传给父加载器，父加载器再传给其父加载器，一直到顶层加载器；
- 最顶层的加载器首先针对其特定的位置加载，如果加载不到则转交给子类；
- 如果一直到底层的类加载器都没有加载到，则会抛出ClassNotFoundDException。

因此，如果在classpath和自定义目录下游相同的class文件，会优先加载classpath目录下的文件。



#### 2 双亲委派机制

- 定义

当某个类加载器需要加载一个class文件时，首先会把任务委托给上级类加载器，递归这个操作，如果上级类加载器没加载到才会进行加载

- 作用：
  - 防止重复加载同一个class文件
  - 保证核心class文件不被篡改



#### 3 Tomcat类加载机制

改变：没有严格遵从双亲委派机制。

- 先从Bootstrap ClassLoader加载指定的类
- 未加载到，从/WEB-INF/classes加载
- 未加载到，从/WEB-INF/lib/*.jar加载
  - 未加载到，则依次从System、Common、Shared加载



## Tomcat对HTTPS支持



HTTP协议是明文传输，不安全，因此HTTPS是用来加强数据传输安全的，传输的时候会对数据进行加密。



HTTPS和HTTP主要区别：

- HTTPS协议需要向相关机构进行申请SSL证书
- HTTP默认8080端口，HTTPS默认是8443端口
- HTTL是具有SSL加密的安全传输协议，对数据的传输进行加密， 效果相当于HTTP的升级版
- HTTP连接是无状态，不安全的；HTTPS协议是由SSL+HTTP协议构建的课进行加密传输、身份认证的网络协议，比HTTP协议安全



Tomcat开启HTTPS支持：

- 使用JDK中的keytool工具生成免费的密钥库文件（证书）

```
keytool -genkey -alias lagou -keyalg RSA -keystore lagou.keystore 
```

- 配置conf/server.xml

  ```
  <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"    maxThreads="150" schema="https" secure="true" SSLEnabled="true">    <SSLHostConfig>        <Certificate certificateKeystoreFile="/Users/yingdian/workspace/servers/apache-tomcat8.5.50/conf/lagou.keystore" certificateKeystorePassword="lagou123"  type="RSA" />    </SSLHostConfig> </Connector>
  ```

  

certificateKeystoreFile是上一步生成的证书存放路径；

certificateKeystorePassword是上一步中填写的密码

type是加密算法名称

- 使用HTTS协议访问8443端口：https://localhost:8443/

## Tomcat性能优化

系统性能的衡量指标：

- 响应时间
- 吞吐量



Tomcat优化两个方面：

- JVM虚拟机优化（优化内存模型）
- Tocmat自身配置优化（共享线程池、IO模型）



优化原则：

- 提供优化思路
- 没有绝对优的参数值，必须根据自身环境来调整，优化是一个过程

#### 1 虚拟机运行优化

JVM调优主要区域：堆



主要参数：

- -server 启动Server,以服务端模式运行，建议开启
- -Xms最小堆内存，建议与-Xmx设置相同参数
- -Xmx最大堆内存，建议设置为可用内存的80%
- -XX:MetaspaceSize 元空间初始值
- XX:MaxMetaspaceSize元空间最大内存
- -XX:NewRatio年轻代和老年代大小比值，取值为证书，默认为2，不需要修改
- -XX:SurvivorRatio：Eden区与Surivor区大小比值，默认为8，不需要修改

堆结构：

- 老年代
- 年轻代



```
JAVA_OPTS="-server -Xms2048m -Xmx2048m -XX:MetaspaceSize=256m XX:MaxMetaspaceSize=512m"
```



配置地址：

catalina.sh



垃圾回收器：

- 串行收集器：单线程执行所有垃圾回收工作
- 并行收集器：以并行方式执行年轻代的垃圾回收，适用于多处理器或多线程硬件上运行的数据量较大的应用
- 并发收集器：并发的方式执行大部分垃圾回收工作
- CMS收集器：并发标记清除收集器
- G1收集器：适用于大容量内存的多核服务器（JDK1.7后才有）



Tomcat切换垃圾收集器：

增加JAVA_OPTS：

在bin/catalina.sh脚本中，追加如下配置：

```
JAVA_OPTS=="-XX:+UseConcMarkSweepGC"
```

参数：

- -XX:+UseSerialGC：启用串行收集器
- -XX:+UseParallelGC：启用并行垃圾收集器
- -XX:+UseParNewGC：年轻代采用并行收集器
- -XX:ParallelGCThreads：年轻代以及老年代垃圾回收试验的线程数
- XX:+UseConcMarkSweepGC（CMS）：对于老年代，启用CMS垃圾收集器
- -XX:+UseG1GC：启用G1收集器

#### 2 Tomcat配置调优

- 调整共享线程池

  ![image-20201220120402176](https://pic4.zhimg.com/80/v2-2d45ead01cc019b6863d979c47b0d23b_1440w.jpg)

- 调整tomcat连接器

  ![image-20201220120444757](https://pic3.zhimg.com/80/v2-3d355e4a153384d443c13d07bc9d44f6_1440w.jpg)

- 禁用AJP连接器

![](https://pic3.zhimg.com/80/v2-ad65246e4014b9ea1a66c8b731623e42_1440w.png)

- 调整IO模式：

  ![image-20201220120634544](https://pic1.zhimg.com/80/v2-acd105211c28ee2d723281a61d0535cc_1440w.jpg)

- 动静分离：使用NGINX+TOMCAT相结合的部署方案，NGINX负责静态资源访问，Tomcat负责动态资源处理