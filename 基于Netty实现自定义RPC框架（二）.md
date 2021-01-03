# 基于Netty实现自定义RPC框架（二）



在[基于Netty实现自定义RPC框架（一）](https://zhuanlan.zhihu.com/p/341230538)中，我们已经实现了RPC的基础部分，即消费者可以通过接口代理方式来调用远程方法，但是该方式仍然有弊端：服务的IP、端口仍然是硬编码方式，一旦服务提供方更改了地址，我们仍需修改代码来完成调用，这显然不符合好代码的设计，因此本章我们就来解决这个问题。我们借助Zookeeper来实现注册中心功能，大概逻辑是：服务提供方将自己的调用地址信息存储到ZK服务器上，服务消费者从ZK上获取服务端地址列表，选择其一台服务器进行调用。在这里我们也简单地实现了根据服务器性能来完成调用的负载均衡的功能。



大概有以下三个步骤：

- 服务端启动后将自己的地址注册到ZK服务器上；

- 客户端运行一个后台脚本去调用各个服务器，并记录每个服务器的响应时间，作为消费者调用时的负载均衡策略；

- 客户端调用前从ZK上获取服务器列表，并选择响应时间最短（性能最好）的一台服务器进行调用；

  

下面就通过代码来完善我们的RPC框架。



## 实现步骤

- 在rpc-common模块中添加zookeeper客户端zkclient坐标依赖：

```
  <dependency>
        <groupId>com.101tec</groupId>
        <artifactId>zkclient</artifactId>
        <version>0.2</version>
      </dependency>
```

  当然，你也可以用其他的客户端API，比如zookeeper官方提供的原生API，或者curator等。

- 客户端启动的时候将自身的IP以及绑定的端口以ip-port的格式存储到ZK上指定节点下。

  在startServer中，Bootstrap绑定了IP和端口号后，注册到ZK上：

```
  public static void startServer(String hostName, int port) {
      NioEventLoopGroup eventLoopGroup = new NioEventLoopGroup();
  
      ServerBootstrap serverBootstrap = new ServerBootstrap();
  
      serverBootstrap.group(eventLoopGroup)
          .channel(NioServerSocketChannel.class)
          .childHandler(new ChannelInitializer<SocketChannel>() {
            protected void initChannel(SocketChannel socketChannel) throws Exception {
              ChannelPipeline pipeline = socketChannel.pipeline();
              //添加解码自定义序列化方式（JSON格式序列化）
              pipeline.addLast(new RpcDecoder(RpcRequest.class, new JSONSerializer()));
              //返回给客户端数据为字符串，因此编码方式为StringEncoder即可。
              pipeline.addLast(new StringEncoder());
              //自定义Handler
              pipeline.addLast(new ServiceHandler());
            }
          });
      serverBootstrap.bind(hostName, port);
      System.out.println("server start in port:" + port);
  
      //将节点IP和端口注册到ZK上
      binIpAndPortToZk(hostName, port);
    }
  
    private static void binIpAndPortToZk(String hostName, int port) {
      ZkClient zkClient = new ZkClient(ZkConstant.ZK_SERVER_STR);
      //创建一个临时节点，节点名称：IP-端口号
      if(! zkClient.exists(ZkConstant.RPC_PARENT_NODE_NAME + "/" + hostName + "-" + port)) {
        zkClient.createEphemeral( ZkConstant.RPC_PARENT_NODE_NAME + "/" + hostName + "-" + port);
      }
  
      System.out.println(" create zk node in zk, node name :" + ZkConstant.RPC_PARENT_NODE_NAME + "/" + hostName + "-" + port);
    }
```

  这里新增的binIpAndPortToZk方法逻辑是：

  	-	建立ZK连接；
  	-	在某个持久节点下面创建一个新节点，节点名称格式为/ip-port，并且该节点类型为临时性节点，为什么要设置为临时节点？因为临时节点可以在服务端宕机后，zk客户端连接即关闭，ZK检测到可以将该节点清除，实现自动动态进行服务注册和下线的功能。



​		服务端的改动主要就是这么多，下面我们来进行客户端的改造。

- 客户端

  - 定时任务统计每个服务的响应时间。

    我们会在客户端维护一个定时任务，每个5秒去获取ZK上的服务端列表，进行连接尝试，并记录每个服务的耗时时间，将其耗时时间记录在自身节点上，并且如果5秒未连接上某一服务器，则将该节点从ZK节点上清除。

  ```
    public class ZkServerCron {
    
        public static void main(String[] args) throws InterruptedException {
            ZkClient zkClient = new ZkClient(ZkConstant.ZK_SERVER_STR);
            while (true) {
                //每隔5秒去连接服务器
    
                List<String> children = zkClient.getChildren(ZkConstant.RPC_PARENT_NODE_NAME);
                for (String child : children) {
                    String ip = child.split("-")[0];
                    String port = child.split("-")[1];
                    Bootstrap bootstrap = new Bootstrap();
                    //2)创建连接池对象
                    EventLoopGroup group = new NioEventLoopGroup();
                    //3)创建客户端的引导对象
                    //4)配置启动引导对象
                    bootstrap.group(group)
                            //设置通道为NIO
                            .channel(NioSocketChannel.class)
                            //设置请求协议为TCP
                            .option(ChannelOption.TCP_NODELAY,true)
                            //监听channel 并初始化
                            .handler(new ChannelInitializer<SocketChannel>() {
                                protected void initChannel(SocketChannel socketChannel) throws Exception {
                                    //获取ChannelPipeline
                                    ChannelPipeline pipeline = socketChannel.pipeline();
                                    //设置编码
                                    pipeline.addLast(new StringDecoder());
                                    pipeline.addLast(new RpcEncoder(RpcRequest.class, new JSONSerializer()));
                                }
                            });
                    long start = System.currentTimeMillis();
                    //获取unix时间戳至今的秒数
    
                    bootstrap.connect(ip, Integer.parseInt(port));
                    long end = System.currentTimeMillis();
                    long time = (end - start);
    
                    //如果耗时超过5秒，则认为该节点失效，从ZK节点上删除
                    if(time > 5000) {
                        zkClient.delete(ZkConstant.RPC_PARENT_NODE_NAME + "/" + ip + "-" + port);
                    }
    
                    //将该节点数据修改为耗时时间
                    zkClient.writeData(ZkConstant.RPC_PARENT_NODE_NAME + "/" + ip + "-" + port, time + "");
    
                }
                Thread.sleep(5000);
            }
        }
    }
  ```

    

  - 客户端消费方改造：从ZK指定节点下获取子节点列表，并根据记录的每个节点服务器的响应时间实现负载均衡调用：

  ```
    public class RpcConsumer {
    
      //1.创建一个线程池对象  -- 它要处理我们自定义事件
      private static ExecutorService executorService =
          Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());
    
      //2.声明一个自定义事件处理器  UserClientHandler
      private static UserClientHandler userClientHandler;
    
      //3.编写方法,初始化客户端  ( 创建连接池  bootStrap  设置bootstrap  连接服务器)
      public static void initClient() throws InterruptedException {
        //1) 初始化UserClientHandler
        userClientHandler  = new UserClientHandler();
    
        //从ZK服务器上获取服务端IP端口列表
        ZkClient zkClient = new ZkClient(ZkConstant.ZK_SERVER_STR);
        List<String> children = zkClient.getChildren(ZkConstant.RPC_PARENT_NODE_NAME);
    
        //根据ZK中存储的服务端节点列表启动RPC服务端连接
        startServerByZkNodeList(children, zkClient);
    
        //注册该节点监听，如果下面的子节点列表发生变化，则重新进行服务端连接
        zkClient.subscribeChildChanges(ZkConstant.RPC_PARENT_NODE_NAME, new IZkChildListener() {
          public void handleChildChange(String parentPath, List<String> currentChilds) throws Exception {
            System.out.println("检测到有子节点发生改变，重新获取子节点列表");
            startServerByZkNodeList(currentChilds, zkClient);
          }
        });
      }
    
      /**
       * 根据ZK中存储的服务端节点列表启动RPC服务端连接
       * @param children
       */
      private static Bootstrap startServerByZkNodeList(List<String> children, ZkClient zkClient) throws InterruptedException {
        System.out.println(children);
        userClientHandler = new UserClientHandler();
        Bootstrap bootstrap = new Bootstrap();
        //2)创建连接池对象
        EventLoopGroup group = new NioEventLoopGroup();
        //3)创建客户端的引导对象
        //4)配置启动引导对象
        bootstrap.group(group)
                //设置通道为NIO
                .channel(NioSocketChannel.class)
                //设置请求协议为TCP
                .option(ChannelOption.TCP_NODELAY,true)
                //监听channel 并初始化
                .handler(new ChannelInitializer<SocketChannel>() {
                  protected void initChannel(SocketChannel socketChannel) throws Exception {
                    //获取ChannelPipeline
                    ChannelPipeline pipeline = socketChannel.pipeline();
                    //设置编码
                    pipeline.addLast(new StringDecoder());
                    pipeline.addLast(new RpcEncoder(RpcRequest.class, new JSONSerializer()));
                    //添加自定义事件处理器
                    pipeline.addLast(userClientHandler);
                  }
                });
    
        //获取节点数据(服务器响应时间)
        String ip = null;
        int port = 0;
        int chooseTime = Integer.MAX_VALUE ;
        //获取响应时间最小的那台服务器进行调用
        for (String child : children) {
          Object o = zkClient.readData(ZkConstant.RPC_PARENT_NODE_NAME + "/" + child);
          if(o == null) {
            continue;
          }
          int time = Integer.parseInt(o.toString());
          if(time < chooseTime) {
            chooseTime = time;
            ip = child.split("-")[0];
            port = Integer.parseInt(child.split("-")[1]);
          }
        }
    
    
       //如果ZK服务器上还未保存服务端的响应时间信息，则随机选择一台服务端进行绑定
        if(chooseTime == 0 || ip == null) {
          //随机选择一台服务器进行绑定
          int i = new Random().nextInt(children.size());
          String randomServerStr = children.get(i);
          ip = randomServerStr.split("-")[0];
          port = Integer.parseInt(randomServerStr.split("-")[1]);
        }
    
        bootstrap.connect(ip, port).sync();
        System.out.println("绑定了>..." + ip + port);
        return bootstrap;
      }
    
    
      //4.编写一个方法,使用JDK的动态代理创建对象
      // serviceClass 接口类型,根据哪个接口生成子类代理对象
      public static Object createProxy(Class<?> serviceClass){
        return Proxy.newProxyInstance(Thread.currentThread().getContextClassLoader(),
            new Class[]{serviceClass}, new InvocationHandler() {
              public Object invoke(Object o, Method method, Object[] params) throws Throwable {
                //1)初始化客户端cliet
                if(userClientHandler == null){
                  initClient();
                }
                //2)给UserClientHandler 设置param参数
                RpcRequest rpcRequest = new RpcRequest();
    
                //调用类名约定：
                String className = serviceClass.getName().substring(0, 1).toLowerCase() + serviceClass.getName().substring(1);
                rpcRequest.setClassName(className);
                rpcRequest.setMethodName(method.getName());
                rpcRequest.setRequestId(UUID.randomUUID().toString().replaceAll("-", ""));//生成一个唯一的请求ID
                Class<?>[] parameterTypes = new Class[]{Object.class};
                rpcRequest.setParameterTypes(parameterTypes);
                rpcRequest.setParameters(params);
                userClientHandler.setParam(rpcRequest);
    
                //3).使用线程池,开启一个线程处理处理call() 写操作,并返回结果
                Object result = executorService.submit(userClientHandler).get();
    
                //4)return 结果
                return result;
              }
            });
      }
    }
  ```

  在客户端逻辑中，`zkClient.subscribeChildChanges`方法来实现指定的父节点监听，当ZK服务器发现该节点下的子节点发生改变时，会通知客户端，客户端会获取到最新的子节点列表，并重新进行负载均衡调用。

- 对应的ZkConstant类

```
  public  class ZkConstant {
  
      //ZK服务器连接地址
      public static final String ZK_SERVER_STR ="106.75.177.44:2181";
  
      //RPC使用的父节点名称
      public static final String RPC_PARENT_NODE_NAME = "/rpc";
  }
```





## 效果测试：

- 启动两台服务器后：会在ZK服务器指定节点下创建对应的临时子节点；
- 启动客户端后，能获取到可供调用的服务端列表，完成调用；
- 某一台服务端宕机后，ZK服务器上会将对应的节点删除，客户端能检测到对应的节点清除事件，并重新获取子节点列表，选择一台服务器完成调用；
- 当集群中添加一台机器后，ZK服务器上会新增一个字节点，客户端检测到子节点变更后重新获取子节点列表，选择一台服务器完成调用；



代码地址：[https://github.com/liujiao111/myrpc2](https://github.com/liujiao111/myrpc2)