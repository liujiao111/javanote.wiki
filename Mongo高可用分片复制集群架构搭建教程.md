## 分片集群架构说明

什么是复制集：

复制集是由一组拥有相同数据集的mongodb实例组成的集群。由2台及2台以上的服务器组成，复制集成员包括：Primary主节点、Secondary从节点和投票节点。

复制集的优点：

- 高可用
- 灾难恢复
- 功能隔离

什么是分片：

分片是mongodb用来将大型集合水平分割到不同服务器（或者复制集）上所采用的方法，不需要功能强大的大型计算机就可以存储更多的数据，处理更大的负载。

为什么要使用分片：

- 存储容量需求超出单机磁盘容量
- 活跃的数据集超出单机内存容量，导致很多请求都需要从磁盘读取数据，影响性能
- IOPS超出单个mongodb节点的服务能力，随着数据增长，单机实例的瓶颈会越来越明显
- 副本集具有节点数量控制



因此结合分片与复制集能保障高可用，并存储海量的数据。

本文将使用案例说明搭建分片集群的过程。



## 架构说明

示例在一台主机上进行，使用不同端口来区分mongodb实例，当然，机器足够的话，也可以分别部署在不同机器节点上，修改IP即可。

分片集群由三个服务组成：

- Shard Server：每个shard由一个或多个mongod进程组成，用于存储数据。
- Router Server：路由节点， 数据库集群的请求入口，所有请求都通过Router(mongos)进行协调，不需要在应用程 序添加一个路由选择器，Router(mongos)就是一个请求分发中心它负责把应用程序的请求转发到对应的 Shard服务器上。
- Config Server：配置节点，存储所有数据库元信息（路由、分片）的配置。



- 分片节点：
  - 分片节点1：37017,37018,37019
  - 分片节点2：47017,47018,47019
- 路由节点：27017
- 配置节点：17017,17018,17019



## 分片集群搭建

#### 准备工作



- 下载mongodb安装包，地址：https://www.mongodb.com/try/download/community
- 将安装包解压并重命名为`mongo-cluster`文件夹



#### 配置Config节点集群

- 在`mongo-cluster`文件夹下创建`config`文件夹用于存储配置节点集群配置以及数据文件

- 创建以下文件夹：

- ```
  cd config
  mkdir vconfig1 vconfig2 vconfig3 logs
  ```

- 节点1配置文件：`config-17017.conf`:

  ```
  # 数据库文件位置，绝对路径或相对路径都可以
  dbpath=config/config1
  #日志文件位置
  logpath=config/logs/config1.log
  #以追加方式写入日志
  logappend=true
  #是否以守护进程方式运行
  fork = true
  #绑定IP
  bind_ip=0.0.0.0
  #端口号
  port = 17017
  #表示是一个配置服务器
  configsvr=true
  #配置服务器副本集名称
  replSet=configsvr
  ```

- 节点2配置文件：`config-17018.conf`:

  ```
  dbpath=config/config2
  logpath=config/logs/config2.log
  logappend=true
  fork = true
  bind_ip=0.0.0.0
  port = 17018
  configsvr=true
  replSet=configsvr
  ```

- 节点3配置文件：`config-17019.conf`:

  ```
  dbpath=config/config3
  logpath=config/logs/config3.log
  logappend=true
  fork = true
  bind_ip=0.0.0.0
  port = 17019
  configsvr=true
  replSet=configsvr
  ```

- 启动配置节点：

  ```
  cd mongo-cluster/
  ./bin/mongod -f config/config-17017.conf
  ./bin/mongod -f config/config-17018.conf
  ./bin/mongod -f config/config-17019.conf
  ```

- 进入任意配置节点，添加配置节点集群信息

  ```
  ./bin/mongo --port 17017
  use admin
  var cfg ={"_id":"configsvr",
  "members":[
  {"_id":1,"host":"localhost:17017"},
  {"_id":2,"host":"localhost:17018"},
  {"_id":3,"host":"localhost:17019"}]
  };
  rs.initiate(cfg)
  
  rs.sttaus()
  ```

  注意一定要先use admin



#### 配置shard集群

- 在`mongo-cluster`文件夹下创建`shard1`和`shard`文件夹用于存储分片节点集群配置以及数据文件

- 创建以下文件夹：

  ```
  cd shard
  mkdir shard1/shard1-37017 -p
  mkdir shard1/shard1-37018 -p
  mkdir shard1/shard1-37019 -p
  mkdir shard2/shard2-47017 -p
  mkdir shard2/shard2-47018 -p
  mkdir shard2/shard2-47019 -p
  ```

- shard1集群节点配置：

  shard1-37017.config、shard1-37018.config、shard1-37019.config

  ```
  dbpath=shard/shard1/shard1-37017
  bind_ip=0.0.0.0
  port=37017
  fork=true
  logpath=shard/shard1/shard1-37017.log
  replSet=shard1
  shardsvr=true
  
  dbpath=shard/shard1/shard1-37018
  bind_ip=0.0.0.0
  port=37018
  fork=true
  logpath=shard/shard1/shard1-37018.log
  replSet=shard1
  shardsvr=true
  
  dbpath=shard/shard1/shard1-37019
  bind_ip=0.0.0.0
  port=37019
  fork=true
  logpath=shard/shard1/shard1-37019.log
  replSet=shard1
  shardsvr=true
  ```

- shard2集群节点配置：

  shard2-47017.config、shard2-37018.config、shard2-37019.config

  ```
  dbpath=shard/shard2/shard2-47017
  bind_ip=0.0.0.0
  port=47017
  fork=true
  logpath=shard/shard2/shard2-47017.log
  replSet=shard2
  shardsvr=true
  
  dbpath=shard/shard2/shard2-47018
  bind_ip=0.0.0.0
  port=47018
  fork=true
  logpath=shard/shard2/shard2-47018.log
  replSet=shard2
  shardsvr=true
  
  dbpath=shard/shard2/shard2-47019
  bind_ip=0.0.0.0
  port=47019
  fork=true
  logpath=shard/shard2/shard2-47019.log
  replSet=shard2
  shardsvr=true
  ```

- 分别启动shard1和shard2各个节点：

  ```
  cd mongo-cluster/
  ./bin/mongod -f shard/shard1/shard1-37017.conf
  ./bin/mongod -f shard/shard1/shard1-37018.conf
  ./bin/mongod -f shard/shard1/shard1-37019.conf
  
  ./bin/mongod -f shard/shard2/shard2-47017.conf
  ./bin/mongod -f shard/shard2/shard2-47018.conf
  ./bin/mongod -f shard/shard2/shard2-47019.conf
  ```

- 分别进入shard1和shard2中的任一节点，进行集群配置

  ```
  # shard1集群节点配置
  use admin
  
  var cfg ={"_id":"shard1",
  "protocolVersion" : 1,
  "members":[
  {"_id":1,"host":"localhost:37017"},
  {"_id":2,"host":"localhost:37018"},
  {"_id":3,"host":"localhost:37019"}
  ]
  };
  rs.initiate(cfg)
  rs.status()
  
  
  ```

  ```
  # shard2集群节点配置
  use admin
  
  var cfg ={"_id":"shard2",
  "protocolVersion" : 1,
  "members":[
  {"_id":1,"host":"localhost:47017"},
  {"_id":2,"host":"localhost:47018"},
  {"_id":3,"host":"localhost:47019"}
  ]
  };
  rs.initiate(cfg)
  rs.status()
  
  
  ```



#### 路由节点配置

- 在`mongo-cluster`文件夹下创建`route`文件夹，以及`route/logs`文件夹

- 编写路由节点配置文件，`route-27017.conf`：

  ```
  port=27017
  bind_ip=0.0.0.0
  fork=true
  logpath=route/logs/route.log
  configdb=configsvr/localhost:17017,localhost:17018,localhost:17019
  ```

  

- 启动路由节点：

  ```
  ./bin/mongos -f route/route-27017.conf
  ```

  注意命令是`mongos`。



#### 分片路由配置

- 进入路由节点，添加分片节点集群信息：

  ```
  ./bin/mongo --port 27017
  
  sh.addShard("shard1/localhost:37017,localhost:37018,localhost:37019");
  sh.addShard("shard2/localhost:47017,localhost:47018,localhost:47019");
  
  sh.status()
  ```

- 开启数据库和集群分片

  ```
  为数据库开启分片功能
  sh.enableSharding("lagou_resume")
  为指定集合开启分片功能
  sh.shardCollection("lagou_resume.lagou_resume_datas",{"name":"hashed"})
  
  ```

  其中`lagou_resume`是需要进行分片的数据库名，`lagou_resume_datas`是需要进行分片的集合名，如果不存在，均会自动创建，`{"name":"hashed"}`表示根据name字段进行hash分片，并会在name字段上自动创建hash索引。



#### 向集合中插入数据进行测试

连接路由节点

```
use lagou_resume;
for(var i=1;i<= 1000;i++){
db.lagou_resume_datas.insert({"name":"test"+i,
salary:(Math.random()*20000).toFixed(2)});
}
```

然后连接shard1和shard2两个分片的数据库中进行数据验证。



到此，mongodb的分片集群架构搭建完成，但在实际环境中，mongodb需要进行分配账号密码进行安全认证。下面就对集群安全认证进行配置



## 分片集群安全认证

- 在路由节点中创建超级用户和普通用户

```
#创建超级用户
use admin

db.createUser(
... {
... user:"root",
... pwd:"123456",
... roles:[{role:"root",db:"admin"}]
... })

```

```
#创建普通用户，并授予对lagou_resume库的读写权限
use lagou_resume

db.createUser({
... user:"chengdao",
... pwd:"123456",
... roles:[{role:"readWrite",db:"lagou_resume"}]
... })

```

- 关闭所有的配置节点、分片节点、路由节点

  可以使用psmisc工具进行批量关闭：

  ```
  #安装psmisc
  yum install psmisc
  #安装完之后可以使用killall 命令 快速关闭多个进程
  killall mongod
  killall mongos
  ```

- 生成密钥文件并修改权限

  ```
  mkdir data/mongodb/
  openssl rand -base64 756 > data/mongodb/testKeyFile.file
  chmod 600 data/mongodb/testKeyFile.file
  ```

- 分别在所有的配置节点和分片节点中开启安全认证和指定密钥文件。在配置文件中追加以下配置信息：

  ```
  auth=true
  keyFile=data/mongodb/testKeyFile.file
  
  ```

  

- 在路由配置文件中 设置密钥文件

  ```
  keyFile=data/mongodb/testKeyFile.file
  ```

  

- 批量启动所有的配置节点、分片节点、路由节点，脚本：`startup.sh`：

  ```
  ./bin/mongod -f config/config-17017.conf
  ./bin/mongod -f config/config-17018.conf
  ./bin/mongod -f config/config-17019.conf
  ./bin/mongod -f shard/shard1/shard1-37017.conf
  ./bin/mongod -f shard/shard1/shard1-37018.conf
  ./bin/mongod -f shard/shard1/shard1-37019.conf
  ./bin/mongod -f shard/shard2/shard2-47017.conf
  ./bin/mongod -f shard/shard2/shard2-47018.conf
  ./bin/mongod -f shard/shard2/shard2-47019.conf
  ./bin/mongos -f route/route-27017.conf
  ```

  启动顺序：配置节点->分片节点->路由节点。



配置完成后，就可以使用账户密码进行访问`lagou_resume`数据库。例如，使用springboot访问mongodb的配置如下：

```
spring.data.mongodb.host=127.0.0.1
spring.data.mongodb.port=27017
spring.data.mongodb.database=lagou_resume
spring.data.mongodb.username=chengdao
spring.data.mongodb.password=123456
```



