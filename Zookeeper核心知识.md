## 1. Zookeeper基础


分布式系统面临的问题：分布式服务直接的协调。


解决分布式系统之间协调问题的方法：

- 通过网络进行信息共享；
- 通过共享存储


Zookeeper作用：通过共享存储，解决分布式系统之间的协调问题。流程如下：

- 主节点更新任务数据；

- Zookeeper通知从节点，任务数据发生了改变；

- 从节点从Zookeeper获取最新的任务数据

  

 Zookeeper定义：

> Zookeeper是一个开源的分布式协调服务，设计目标是将那些复杂的且容易出错的分布式一致性服务封装起来，构成以后高效可靠的原语集，并以一些简单的接口提供给用户使用。Zookeeper是一个典型的分布式数据一致性的解决方案，分布式应用可以基于zookeeper实现数据订阅/发布、负载均衡、命名服务、集群管理、分布式锁和分布式队列等功能。



Zookeeper中的基本概念：

- 集群角色：Zookeeper中有Leader、Follower、Observer三种角色。集群中的所有机器通过Leader选举来选定一台被称为Leader的机器，Leader服务器为客户端提供读写服务，Follower、Observer都可以提供读服务，但是Observer不参与Leader选举过程，不参与写操作的过半写成功策略，因此Observer可以在不影响写性能的情况下提升集群的性能。

- 会话：客户端会话，一个客户端连接是指客户端和服务端直接的TCP连接。客户端启动的时候，会与服务器建立一个TCP连接，从第一个连接建立开始，客户端会话的生命周期也开始，通过这个连接，客户端能通过心跳检测与服务器保持有效的会话，也能够向Zookeeper服务器发送请求并接受响应，同时还能够通过该连接接收服务器的Watch事件通知。

- 数据节点（ZNode）：数据模型中的数据单元，也称为数据节点ZNode，例如/app/path，每个ZNode上有数据内容和属性信息。

- 版本：每个ZNode上会有一个叫做Stat的数据结构，Stat记录了这个ZNode的三个数据版本，分别是：

  - version：当前ZNode的版本
  - cversion：当前ZNode子节点的版本
  - aversion：当前ZNode的ACL版本

- Watcher：事件监听器。zookeeper允许用户在指定节点注册事件监听，在一些特定事件触发时，zookeeper服务器会将事件通知到订阅监听的客户端，该机制是zookeeper实现分布式协调服务的重要特性。

- ACL：zookeeper采用ACL(Access Controller List)策略来进行权限控制，其中有如下五个权限：（增删改查及设置权限）

  - CREATE：创建子节点权限；
  - READ：获取节点数和子节点列表的权限；
  - WRITE：更新节点数据的权限；
  - DELETE：删除子节点的权限；
  - ADMIN：设置节点ACL的权限。

  其中CREATE和DELETE这两种权限都是针对子节点的权限控制。



## 2. Zookeeper环境搭建

Zookeeper三种搭建方式：

- 单机模式
- 集群模式
- 伪集群模式

#### 2.1 单机模式搭建

- 下载安装包。地址： http://zookeeper.apache.org/releases.html。

- 上传到linunx服务器并解压，以zookeeper-3.4.14版本为例：

```
  tar -zxvf zookeeper-3.4.14.tar.gz
```

- 在zk解压目录下创建存放数据的data目录：

```
  cd zookeeper-3.4.14
  mkdir data
```

- 修改配置文件名称

```
  cd conf 
  mv zoo_sample.cfg zoo.cfg
```

- 修改配置文件内容：

```
  dataDir=/root/zookeeper-3.4.14/data
```

  

- 启动zk：

```
  cd bin
  ./zkServer.sh start
```

- 关闭zk服务：

```
  ./zkServer.sh stop
```

- 查看zk服务状态：

```
  ./zkServer.sh status
```

  成功的状态：

```
  [root@10-13-53-41 bin]# ./zkServer.sh status
  ZooKeeper JMX enabled by default
  Using config: /liujiao/apache-zookeeper-3.5.8-bin/bin/../conf/zoo.cfg
  Client port found: 2181. Client address: localhost.
  Mode: standalone
```

  未运行的状态：

```
  [root@10-13-53-41 bin]# ./zkServer.sh status
  ZooKeeper JMX enabled by default
  Using config: /liujiao/apache-zookeeper-3.5.8-bin/bin/../conf/zoo.cfg
  Client port found: 2181. Client address: localhost.
  Error contacting service. It is probably not running.
```

  

#### 2.2 伪集群模式搭建

- 创建一个集群文件夹来存放zk：

```
  mkdir zkcluster
```

- 复制三份安装文件到zkcluster文件夹下，并分别命名为zk01、zk02、zk03

```
  mv apache-zookeeper-3.5.8-bin zkcluster/zk01
  cd zkcluster/
  cp -r zk01/ zk02/
  cp -r zk01/ zk03/
```

  到此为止zkcluster目录下有了zk01、zk02、zk03三个目录，接下来我们分别修改他们的配置文件。

- 在三个目录下分别创建data目录，并在data目录下创建logs目录，用于存放数据和日志文件

```
  mkdir data
  cd data 
  mkdir logs
```

- 在conf/zoo.cfg中配置data目录以及log目录，并将其客户端端口分别修改为2181、2182、2183

```
  dataDir=/liujiao/zkcluster/zk01/data
  dataLogDir=/liujiao/zkcluster/zk01/data/logs
  clientPort=2181
```

- 在每一个zookeeper的data目录下创建一个myid文件，内容分别为1、2、3，这个文件就是记录每个服务器的ID。

```
  touch myid
  vim myid
```

- 在每⼀个zookeeper 的 zoo.cfg配置集群服务器IP列表:

```
  server.1=10.13.53.41:2181:3881
  server.2=10.13.53.41:2182:3882
  server.3=10.13.53.41:2183:3883
  #server.服务器ID=服务器IP地址：服务器之间通信端⼝：服务器之间投票选举端
```

- 分别启动每台zk服务器即可。



## 3. Zookeeper 客户端API

##### 3.1 Zookeeper系统模型

- ZK数据模型ZNode：ZNode是ZK中最小数据单元，是一个层次化的ZNode树。如下图所示：

  ![image-20201230110253916](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20201230110253916.png)

- ZNode类型：

  - 持久性节点：最常见的一种节点类型，节点创建后会一直保存在服务器端，直到主动删除；
  - 持久顺序节点：有顺序的持久性节点，在创建节点时，会在节点后面加一个数字后缀来表示其顺序；
  - 临时节点：生命周期和客户端会话保持一致，临时节点不能创建子节点；
  - 临时顺序节点：有顺序的临时节点。

- 事务ID：ZK中的事务是能够改变ZK服务器状态的操作，一般包括节点创建、删除、数据节点内容更新等操作。对于每个事务请求，ZK会为其分配一个全局唯一事务ID,用**ZXID**来表示，通常是一个64位数字。每一个ZXID对应一次更新操作，从这些ZXID可以间接识别出ZK处理这些更新操作请求的全局顺序。

- ZK状态信息：整个zk节点包括数据内容和节点状态信息组成

```
  [zk: localhost:2181(CONNECTED) 4] ls2 /zookeeper
  'ls2' has been deprecated. Please use 'ls [-s] path' instead.
  [config, quota]
  cZxid = 0x0
  ctime = Thu Jan 01 08:00:00 CST 1970
  mZxid = 0x0
  mtime = Thu Jan 01 08:00:00 CST 1970
  pZxid = 0x0
  
  cversion = -2
  dataVersion = 0
  aclVersion = 0
  ephemeralOwner = 0x0
  dataLength = 0
  numChildren = 2
```

  其中各项的解释：

  [config, quota]就是该数据节点的数据内容。

```
   cZxid 就是 Create ZXID，表示节点被创建时的事务ID。
   ctime 就是 Create Time，表示节点创建时间。
   mZxid 就是 Modified ZXID，表示节点最后⼀次被修改时的事务ID。
   mtime 就是 Modified Time，表示节点最后⼀次被修改的时间。
   pZxid 表示该节点的⼦节点列表最后⼀次被修改时的事务 ID。只有⼦节点列表变更才会更新 pZxid，
  ⼦节点内容变更不会更新。
   cversion 表示⼦节点的版本号。
   dataVersion 表示内容版本号。
   aclVersion 标识acl版本
   ephemeralOwner 表示创建该临时节点时的会话 sessionID，如果是持久性节点那么值为 0
   dataLength 表示数据⻓度。
   numChildren 表示直系⼦节点数。
```

  

- Watcher-数据变更通知。zk引入了Watcher机制来实现分布式的数据发布/订阅功能。ZK允许客户端向服务端注册Watcher监听，当服务端的一些指定事件触发了这个Wacther，就会向指定客户端发送一个事件通知来实现分布式的通知功能。

  ZK的Watcher机制主要包括：

  - 客户端线程
  - 客户端WatcherManager
  - ZK服务器

  工作流程：客户端在向ZK服务器注册的同时，会将Watcher对象存储在客户端的WatcherManager中，当ZK服务器触发监听事件后，会向客户端发送通知，客户端线程从WatcherManager中取出对应的Watcher对象来执行回调逻辑。

  

![](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20201230112216690.png)

- ACL-保障数据的安全。权限控制机制，标识：`scheme​：id：​permission`，组成：
  - 权限模式（Scheme）：用于确定权限验证过程中使用的检验策略，有四种模式：
    - 通过IP地址来进行权限控制
    - Digest：使用"username:password"形式来配置，zk会先对其进行SHA-1加密和BASE64编码。
    - world：开放的权限控制模式
    - Super：超级用户模型
  - 授权对象（ID）
  - 权限（Permission）：
    - CREATE：创建节点。允许在该数据节点下创建子节点
    - DELETE：删除子节点
    - READ：数据节点的读取权限，允 许授权对象访问该数据节点并读取其数据内容或⼦节点列表等
    - WRITE：数据节点更新权限
    - · ADMIN（A）：数据节点的管理权限，允许授权对象 对该数据节点进⾏ ACL 相关的设置操作



##### 3.2 命令行操作ZK

- 客户端连接ZK服务器：

```
  #连接本地ZK服务
  ./zkCli.sh
  #连接指定IP、PORT的ZK服务
  ./zkCli.sh -server ip:port
```

- 创建节点（create）

```
  create [-s] [-e] path data acl
  -s ：顺序节点 -e ：临时节点，默认创建指定持久节点，acl用来进行权限控制
```

  例如：

```
  create -s /zk-test 123 #创建顺序节点
  create -e /zk-temp 123 #创建临时节点
  create /zk-permanent 123 #创建永久节点
  
```

  

- 读取节点

  - ls：查看子节点列表

  - get：查看节点数据

    例如：

  ```
    ls /zk-test
    get/zk-test
  ```

    注意：节点路径要以 / 开头

- 更新节点

```
  set path data [version]
```

  例如：

```
  set /zk-permanent 4576
```

  更新后使用ls2 path 命名去查看节点信息，可以看到dataVersion版本号会增加。

- 删除节点

```
  delete path [version]
```

  例如：

```
  delete /zk-test0000000000
```

  注意：若删除节点存在子节点，那么无法删除该节点，必须先删除子节点，再删除父节点。

##### 3.3 API客户端操作ZK

- 创建Session

```
  public class CreateSession implements Watcher {
  
      //是使一个线程等待，不让main方法结束
      private static CountDownLatch countDownLatch = new CountDownLatch(1);
  
      public static void main(String[] args) throws IOException, InterruptedException {
          /*
           客户端可以通过创建⼀个zk实例来连接zk服务器
           new Zookeeper(connectString,sesssionTimeOut,Wather)
           connectString: 连接地址：IP：端⼝
           sesssionTimeOut：会话超时时间：单位毫秒
           Wather：监听器(当特定事件触发监听时，zk会通过watcher通知到客户端)
           */
          final ZooKeeper zooKeeper = new ZooKeeper("106.75.177.44:2181", 5000, new CreateSession());
          System.out.println(zooKeeper.getState());
  
          countDownLatch.await();
  
          System.out.println("会话真正建立");
      }
  
      //该方法能接收到来自ZK服务器的通知
      public void process(WatchedEvent watchedEvent) {
          if(watchedEvent.getState() == Event.KeeperState.SyncConnected) {
              countDownLatch.countDown();
          }
      }
  }
```

  

- 添加节点

```
  public class CreateSession implements Watcher {
  
      //是使一个线程等待，不让main方法结束
      private static CountDownLatch countDownLatch = new CountDownLatch(1);
  
      private static ZooKeeper zooKeeper = null;
      public static void main(String[] args) throws IOException, InterruptedException {
          zooKeeper = new ZooKeeper("106.75.177.44:2181", 5000, new CreateSession());
          countDownLatch.await();
      }
  
      //该方法能接收到来自ZK服务器的通知
      public void process(WatchedEvent watchedEvent) {
          /*if(watchedEvent.getState() == Event.KeeperState.SyncConnected) {
              countDownLatch.countDown();
          }*/
          //创建节点
          try {
  
              //创建持久性节点
              String node_persistant = zooKeeper.create("/test-persistent", "持久节点内容".getBytes("utf-8"), ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);
              //创建持久性顺序节点
              String node_persistant_seq = zooKeeper.create("/test-persistent-seq", "持久顺序节点内容".getBytes("utf-8"), ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT_SEQUENTIAL);
              String node_tem = zooKeeper.create("/test-tem", "临时节点内容".getBytes("utf-8"), ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);
              //创建临时节点
              System.out.println("创建成功：" + node_persistant + "," + node_persistant_seq + ", " + node_tem) ;
          } catch (Exception e) {
              System.out.println("异常: " + e);
          }
      }
  }
```

- 获取节点内容

```
  public class CreateSession implements Watcher {
  
      //是使一个线程等待，不让main方法结束
      private static CountDownLatch countDownLatch = new CountDownLatch(1);
  
      private static ZooKeeper zooKeeper = null;
  
      public static void main(String[] args) throws IOException, InterruptedException {
          zooKeeper = new ZooKeeper("106.75.177.44:2181", 5000, new CreateSession());
  
          Thread.sleep(Integer.MAX_VALUE);
      }
  
      //该方法能接收到来自ZK服务器的通知
      public void process(WatchedEvent watchedEvent) {
          //子节点列表发生变化时，服务器会发出NodeChildrenChanged通知，但不会把变化情况告诉客户端需要客户端自行获取，且通知是一次性的，需反注册复监听
          if(watchedEvent.getType() == Event.EventType.NodeChildrenChanged) {
              //再次获取节点数据
              try {
                  List<java.lang.String> children = zooKeeper.getChildren(watchedEvent.getPath(), true);
                  System.out.println(children);
              } catch (KeeperException e) {
                  e.printStackTrace();
              } catch (InterruptedException e) {
                  e.printStackTrace();
              }
          }
  
          //当连接创建了，服务端发送给客户端SyncConnected事件
          if(watchedEvent.getState() == Event.KeeperState.SyncConnected) {
  
              try {
                  //获取单个节点内容：
                  byte[] data = zooKeeper.getData("/zk-permanent", true, null);
                  System.out.println(new java.lang.String(data,"utf-8"));
  
                  //获取子节点List
                  final List<java.lang.String> children = zooKeeper.getChildren("zk-permanent", true);
                  System.out.println(children);
              } catch (KeeperException e) {
                  e.printStackTrace();
              } catch (InterruptedException e) {
                  e.printStackTrace();
              } catch (UnsupportedEncodingException e) {
                  e.printStackTrace();
              }
          }
      }
  }
```

  

- 更新节点数据

```
  public class CreateSession implements Watcher {
  
      //是使一个线程等待，不让main方法结束
      private static CountDownLatch countDownLatch = new CountDownLatch(1);
  
      private static ZooKeeper zooKeeper = null;
  
      public static void main(String[] args) throws IOException, InterruptedException {
          zooKeeper = new ZooKeeper("106.75.177.44:2181", 5000, new CreateSession());
  
          Thread.sleep(Integer.MAX_VALUE);
      }
  
      //该方法能接收到来自ZK服务器的通知
      public void process(WatchedEvent watchedEvent) {
          try {
              //获取单个节点内容：
              byte[] data = zooKeeper.getData("/zk-permanent", true, null);
              System.out.println("节点原始数据：" + new String(data, "utf-8"));
  
              //更新节点数据 -1代表最新版本
              Stat stat = zooKeeper.setData("/zk-permanent", "修改后的内容".getBytes(), -1);
              byte[] data2 = zooKeeper.getData("/zk-permanent", true, null);
              System.out.println("节点修改后数据：" + new String(data, "utf-8"));
          } catch (KeeperException e) {
              e.printStackTrace();
          } catch (InterruptedException e) {
              e.printStackTrace();
          } catch (UnsupportedEncodingException e) {
              e.printStackTrace();
          }
      }
  }
```

  

- 删除节点

```
  public class CreateSession implements Watcher {
  
      //是使一个线程等待，不让main方法结束
      private static CountDownLatch countDownLatch = new CountDownLatch(1);
  
      private static ZooKeeper zooKeeper = null;
  
      public static void main(String[] args) throws IOException, InterruptedException {
          zooKeeper = new ZooKeeper("106.75.177.44:2181", 5000, new CreateSession());
  
          Thread.sleep(Integer.MAX_VALUE);
      }
  
      //该方法能接收到来自ZK服务器的通知
      public void process(WatchedEvent watchedEvent) {
          try {
              //获取单个节点内容：
              Stat exists = zooKeeper.exists("/test-persistent", false);
              System.out.println(exists == null ? "不存在":"存在");
              zooKeeper.delete("/test-persistent", -1);
              Stat exists2 = zooKeeper.exists("/test-persistent", false);
              System.out.println(exists2 == null ? "不存在":"存在");
          } catch (KeeperException e) {
              e.printStackTrace();
          } catch (InterruptedException e) {
              e.printStackTrace();
          }
      }
  }
```

  

##### 3.4 ZKClient操作ZK

zkClient介绍：

ZkClient是一个开源的 Zookeeper客户端，封装了原生的ZK API接口，是一个更易用的客户端，同时，ZkClient在内部还实现了诸如session超时重连、watcher反复注册等功能。

ZkClient使用：

- 添加依赖：

```
  <dependency>
   <groupId>com.101tec</groupId>
   <artifactId>zkclient</artifactId>
   <version>0.2</version>
   </dependency>
```

  

- 创建会话：

```
  public class CreateSession {
   /*
   创建⼀个zkClient实例来进⾏连接
   注意：zkClient通过对zookeeperAPI内部包装，将这个异步的会话创建过程同步化了
   */
   public static void main(String[] args) {
       ZkClient zkClient = new ZkClient("127.0.0.1:2181");
       System.out.println("ZooKeeper session established.");
   }
  }
```

  

- 创建节点：

```
  //createParents的值设置为true，可以递归创建节点
   zkClient.createPersistent("/lg-zkClient/lg-c1",true);
```

  createPersistent表示创建持久节点，第二个参数为true表示可以递归创建节点，并且父节点可以不存在。

- 删除节点：

  ZkClient提供了递归删除节点的接口，可以先删除所有存在的子节点，再删除父节点。

```
  String path = "/lg-zkClient/lg-c1";
   ZkClient zkClient = new ZkClient("127.0.0.1:2181", 5000);
   zkClient.deleteRecursive(path);
```

  

- 获取子节点：

```
  List<String> children = zkClient.getChildren("/lg-zkClient");
   System.out.println(children);
  
   //注册监听事件
   zkClient.subscribeChildChanges(path, new IZkChildListener() {
   public void handleChildChange(String parentPath, List<String>
      currentChilds) throws Exception {
       System.out.println(parentPath + " 's child changed,
      currentChilds:" + currentChilds);
   }
   });
   zkClient.createPersistent("/lg-zkClient");
   Thread.sleep(1000);
   zkClient.createPersistent("/lg-zkClient/c1");
   Thread.sleep(1000);
   zkClient.delete("/lg-zkClient/c1");
   Thread.sleep(1000);
   zkClient.delete(path);
   Thread.sleep(Integer.MAX_VALUE);
```

  获取子节点，并注册监听事件后，当该节点下面的子节点发生变化时，就会触发该监听事件。并且ZkClient可以对一个不存在的子节点进行监听。

- 获取数据

```
  //注册监听
   zkClient.subscribeDataChanges(path, new IZkDataListener() {
   public void handleDataChange(String path, Object data) throws
  Exception {
   System.out.println(path+"该节点内容被更新，更新后的内容"+data);
   }
   public void handleDataDeleted(String s) throws Exception {
   System.out.println(s+" 该节点被删除");
   }
   });
   //获取节点内容
   Object o = zkClient.readData(path);
   System.out.println(o);
   //更新
   zkClient.writeData(path,"4567");
   Thread.sleep(1000);
   //删除
   zkClient.delete(path);
   Thread.sleep(1000);
```

  

  ZK客户端和服务端建立是一个异步过程。

  



## 4. Zookeeper应用场景

### 4.1 数据发布与订阅

即全局配置中心。

在日常开发中，经常会有需要将一些不容易变更的公共配置信息存储到一个公共的地方，并且在配置信息发生改动时，各个客户端能及时收到通知，获取最新的配置数据的需求，由于Zookeeper提供了watcher监听机制，能方便地实现该功能。

实现原理：

在进行配置管理之前，需要在ZK上初始化一个数据节点，并将配置信息写入该数据节点中；

集群中每个节点在启动的时候，会从ZK指定节点读取数据，并注册一个该节点的数据变更监听器；

当ZK上的数据发生变更，ZK就能将变更通知到各个客户端，每个客户端接收到变更通知后，重新从ZK节点获取数据即可。



### 4.2 命名服务

被命名的实体可以是集群中的机器、提供的服务地址或者远程对象等，这些都可以统称为名字。其中较为常⻅的就是⼀些分布式服务框架（如RPC、RMI）中 的服务地址列表，通过使⽤命名服务，客户端应⽤能够根据指定名字来获取资源的实体、服务地址和提 供者的信息等。

例如：使用Zookeeper来实现分布式唯一ID分配机制。

UUID的缺点：

- 长度过长
- 含义不明

由于ZK可以创建顺序节点，并且可以通过API获取到创建的节点顺序号，因此可以利用该特性来生成全局唯一ID。

步骤如下：

- 所有客户端都会根据自己的任务类型，在指定类型的任务下面通过调用create()接口来创建一个顺序节点，例如创建"job-"节点；
- 节点创建完毕后，create()接口会返回一个完整的节点名，例如"job-000000000003"
- 客户端拿到这个返回值后，拼接上type类型，例如"type2-job-000000000003"，就可以作为一个全局唯一ID了。

### 4.3 集群管理

集群管理中常见需求：

- 如何快速统计出当前生产环境下一共有多少台机器；
- 如果快速获取到机器上下线的情况；
- 如何实时监控集群中每台主机的运行时状态



通过ZK如何解决集群管理的问题：

ZK的两大特性：

- 客户端可以注册某节点的监听，当该节点的节点内容或者子节点列表发生变更时，ZK会向订阅监听的客户端发送变更通知；
- 在ZK上创建的临时节点，一旦客户端与服务器的会话失效，那么临时节点会自动清除

利用这两个特性，就可以实现集群机器存活监控系统。监控系统在某节点，例如/clustermanage注册监听，当客户端添加到集群后，需要在该节点下创建一个临时节点，例如/clustermanage/{hostname}，这样监控系统就能实时监测机器变动情况。



### 4.4 Master选举

在分布式系统中，需要在多个集群节点中选举出一个leader节点来协调集群中其他系统单元是常见的场景，例 如，在⼀些读写分离的应⽤场景中，客户端的写请求往往是由 Master来处理的；⽽在另⼀些场景中， Master则常常负责处理⼀些复杂的逻辑，并将处理结果同步给集群中其他系统单元。Master选举可以 说是ZooKeeper最典型的应⽤场景了。

那么ZK如何实现Master的选举呢？

Master选举最重要的就是需要保证多个节点中只有一个能选举成功，那么我们可以利用ZK的强一致性，就能保证在分布式高并发情况下节点的创建一定能够保证全局唯一性，即ZK将会保证客户端无法重复创建一个已经存在的数据节点。

客户端集群定时在ZK上某指定节点下创建临时节点，并且只有一个创建成功，该客户端即为Master，同时，其他节点在该节点注册watcher监听，如果master宕机，ZK会通知其他客户端，重新进行Master选举。

### 4.5 分布式锁

分布式锁是控制分布式系统中同步访问共享资源的一种方式。如果不同的系统或者同一个系统的不同主机之间共享了一个或者一组资源，那么访问这些些资源的时候，往往需要通过⼀些互斥⼿段来防⽌彼此之 间的⼲扰，以保证⼀致性，在这种情况下，就需要使⽤分布式锁了。

我们来看看使⽤ZooKeeper如何实现分布式锁，这⾥主要讲解排他锁和共享锁两类分布式锁。

- 排他锁：，⼜称为写锁或ᇿ占锁，是⼀种基本的锁类型。如果事务 T1对 数据对象 O1加上了排他锁，那么在整个加锁期间，只允许事务 T1对 O1进⾏读取和更新操作，其他任 何事务都不能再对这个数据对象进⾏任何类型的操作——直到T1释放了排他锁。

  ZK实现排它锁：

  - 定义锁：在ZK中通过一个临时数据节点来表示锁，例如/zklock/lock该节点就可以被定义为一个锁
  - 获取锁：在获取锁之前，所有客户端都会试图使用create()接口去创建该节点，由于ZK能保证在所有客户端中，只有一个能创建成功，因此创建成功的客户端即获取到了锁。同时，所有其他的未获取到锁的客户端注册/zklock节点的监听
  - 释放锁：由于锁节点为临时节点，当客户端业务逻辑执行完或者客户端宕机的情况下，该节点会被删除，其他客户端监听到子节点发生变更的通知，会重新去进行锁获取

- 共享锁：共享锁（Shared Locks，简称S锁），⼜称为读锁，同样是⼀种基本的锁类型。如果事务T1对数据对象O1加上了共享锁，那么当前事务只能对O1进⾏读取操作，其他事务也只能对这 个数据对象加共享锁——直到该数据对象上的所有共享锁都被释放。 共享锁和排他锁最根本的区别在于，加上排他锁后，数据对象只对⼀个事务可⻅，⽽加上共享锁后，数 据对所有事务都可⻅。

  下⾯我们就来看看如何借助ZooKeeper来实现共享锁。

  

  - 定义锁：使用一个临时顺序节点来定义锁，例如："/shared_lock/host1-R0000000001"，那么该节点即代表一个锁；

  - 获取锁：在需要获取共享锁时，所有客户端都会到/shared_lock 这个节点下⾯创建⼀个临时顺序节点，如果当前 是读请求，那么就创建例如/shared_lock/host1-R-0000000001的节点；如果是写请求，那么就创建例 如/shared_lock/host2-W-0000000002的节点。

    判断读写顺序：

    通过Zookeeper来确定分布式读写顺序，⼤致分为四步

    1. 创建完节点后，获取/shared_lock节点下所有⼦节点，并对该节点变更注册监听。 
    2. 确定⾃⼰的节点序号在所有⼦节点中的顺序。
    3. 对于读请求：若没有⽐⾃⼰序号⼩的⼦节点或所有⽐⾃⼰序号⼩的⼦节点都是读请求，那么表 明⾃⼰已经成功获取到共享锁，同时开始执⾏读取逻辑，若有写请求，则需要等待。对于写请求：若⾃⼰不 是序号最⼩的⼦节点，那么需要等待。 　　
    4. 接收到Watcher通知后，重复步骤1。

  - 释放锁，其释放锁的流程与独占锁⼀致。

  

### 4.6 分布式队列

分布式队列大概可以分为两类：

- FIFO先入先出队列模型；
- 等待队列元素聚集后统一安排处理执行的Barrier模型



- FIFO模型

  FIFO 队列是⼀种⾮常典型且应⽤⼴泛的按序执⾏的队列 模型：先进⼊队列的请求操作先完成后，才会开始处理后⾯的请求。

  使⽤ZooKeeper实现FIFO队列，和之前提到的共享锁的实现⾮常类似。FIFO队列就类似于⼀个全写的共 享锁模型，⼤体的设计思路其实⾮常简单：所有客户端都会到/queue_fifo 这个节点下⾯创建⼀个临时 顺序节点，例如如/queue_fifo/host1-00000001。

  创建完节点后，根据如下4个步骤来确定执⾏顺序。 

  1. 通过调⽤getChildren接⼝来获取/queue_fifo节点的所有⼦节点，即获取队列中所有的元素。 
  2.  确定⾃⼰的节点序号在所有⼦节点中的顺序。
  3. 如果⾃⼰的序号不是最⼩，那么需要等待，同时向⽐⾃⼰序号⼩的最后⼀个节点注册Watcher监 听。
  4.  接收到Watcher通知后，重复步骤1。

- Barrier模型：

  在分布式系统中，Barrier特指系统之间的⼀个协调条件，规定了⼀个队列的 元素必须都集聚后才能统⼀进⾏安排，否则⼀直等待。这往往出现在那些⼤规模分布式并⾏计算的应⽤ 场景上：最终的合并计算需要基于很多并⾏计算的⼦结果来进⾏。这些队列其实是在 FIFO 队列的基础 上进⾏了增强，⼤致的设计思想如下：开始时，/queue_barrier 节点是⼀个已经存在的默认节点，并且 将其节点的数据内容赋值为⼀个数字n来代表Barrier值，例如n=10表示只有当/queue_barrier节点下的 ⼦节点个数达到10后，才会打开Barrier。之后，所有的客户端都会到/queue_barrie节点下创建⼀个临 时节点，例如/queue_barrier/host1。

  创建完节点后，按照如下步骤执⾏。 

  1. 通过调⽤getData接⼝获取/queue_barrier节点的数据内容：10。 
  2. 通过调⽤getChildren接⼝获取/queue_barrier节点下的所有⼦节点，同时注册对⼦节点变更的 Watcher监听。 
  3. 统计⼦节点的个数。
  4.  如果⼦节点个数还不⾜10个，那么需要等待.
  5. 接受到Wacher通知后，重复步骤2
