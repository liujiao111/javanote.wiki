# Dubbo架构设计



## Dubbo调用关系
![sds](https://pic3.zhimg.com/80/v2-201e18b72d8594d03374c30eff644c6e_720w.jpg)
![image-20210112095851741](https://pic4.zhimg.com/80/v2-ecee0d971520da024a5a70af1c4d5d9f_720w.jpg)

主要由四个部分组成：

- Provider：暴露服务的服务提供方
  - protocol：负责提供者和消费者之间协议交互数据
  - Service：真实的业务服务信息，可以理解成接口和实现
  - Container：Dubbo的运行环境
- Consumer：调用服务的服务消费方
  - Protocol：负责提供者和消费者之间的协议交互数据
  - Cluster：感知提供者端的列表信息
  - Proxy：可以理解成提供者的服务调用代理类，由它接管Consumer中的接口调用逻辑
- Registry：注册中心：用于作为服务发现和路由配置等工作，提供者和消费者都会在这里进行注册
- Monitor：用于提供者和消费者中的数据统计，比如调用频次，成功失败次数等信息



Dubbo启动流程：

- 提供者端启动。容器负责加载Service信息，并通过protocol注册到注册中心；
- 消费者端启动。通过监听提供者端列表来感知提供者信息，并在提供者发生改变时，接收注册中心推送的变更通知，从而及时获取最新的提供者列表；
- 消费方发起请求，通过Proxy模块，利用Cluster模块来选择真实的要发送的提供者信息，交由Consumer中的protocol把信息发送给提供者，提供者同样需要通过 Protocol 模块来处理消费者的信息 最后由真正的服务提供者 Service 来进行处理 

## Dubbo调用链路

![image-20210112145009597](https://pic3.zhimg.com/80/v2-201e18b72d8594d03374c30eff644c6e_720w.jpg)



主要分为三个层：

- 业务逻辑层
- RPC层（远程过程调用层）
- Remoting层（远程数据传输层）



Dubbo的整体链路调用流程：

- 消费者通过Interface进行方法调用，统一交由消费者端的Proxy层来处理，Proxy层会通过ProxyFactory来进行代理对象的创建，使用到了jdk javassist技术；
- 交由Filter模块来做统一的过滤请求
- 接下来会进入最主要的Invoker调用逻辑，主要由以下几个步骤：
  - 通过Directory去配置中心读取信息，最终通过list方法获取到所有的Invoker；
  - 通过Cluster模块，根据选择的具体路由规则来选取Invoker列表；
  - 通过LoadBalance模块根据负载均衡策略选择一个具体的Invoker来处理请求；
  - 如果执行中出现错误，并且Consumer阶段配置了重试机制，则会重新尝试执行
- 继续经过Filter进行执行功能的前后封装Invoker选择具体的执行协议；
- 客户端进行编码和序列化，然后发送数据；
- 到达Consumer中的Server，在这里进行反编码和反序列化接收到的数据；
- 使用Exporter选择执行器；
- 交给Filter进行一个提供者端的过滤，到达Invoker执行器；
- 通过Invoker调用接口的具体实现，然后返回

## Dubbo源码整体设计

![image-20210112145929083](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210112145929083.png)

Dubbo的源码整体设计与调用链路十分相似，只不过在源码设计图中可以看到各个层有更为详细的层次划分。



分层介绍：

- 业务逻辑层
  - Service业务层，该层直接面向开发者，包括我们的业务代码，比如接口、实现类；
- RPC层
  - Config配置层，对外提供配置，以ServiceConfig、ReferenceConfig为核心，可以直接初始化配置类，也可以解析为配置文件生成；
  - Proxy服务代理层，无论是生产者还是消费者层，框架都会产生一个代理类，整个过程对上层透明，就是业务层对远程调用无感；
  - Registry注册中心层，封装服务地址的注册与发现，以服务的URL为中心；
  - Cluster路由层（集群容错层）提供了多个提供者的路由和负载均衡，并且他桥接注册中心，以Invoker为核心；
  - Monitor监控层，RPC调用相关的信息，如调用次数、成功失败的情况、调用时间等，都在这一层进行记录；
  - Protocol远程调用层，封装RPC调用，无论是服务的暴露，还是服务的引用，都是在Protocol中作为主功能入口，负责Invoker的整个生命周期，Dubbo中的所有模型都向Invoker靠拢；
- Remoting层
  - Exchange信息交换层：封装请求和响应的模式，如把请求由同步转换为异步；
  - Transport网络传输层：统一网络传输的接口，比如netty和mina统一为一个网络传输接口
  - Serialize数据序列化层：负责管理整个框架中的数据传输的序列化和反序列化

