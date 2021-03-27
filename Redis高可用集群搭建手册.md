
## 搭建环境

- LINUX：cenots7.6
- Redis：5.0

redis集群架构：三主三从。

主节点：

- 192.168.127.128:7001 
- 192.168.127.128:7002 
- 192.168.127.128:7003

从节点：

-  192.168.127.128:7004 
- 192.168.127.128:7005 
- 192.168.127.128:7006

## 搭建步骤

- 下载redis软件包

地址：https://redis.io/download

- 将安装包上传Linux服务器并且解压到某一目录下

```
tar -zxvf redis-5.0.12.tar.gz
```

此处以解压到/liujiao/redis-5.0.12目录下为例。

- 在/liujiao/目录下创建rediscluster目录，存放redis集群节点，并且在rediscluster目录下分别创建6个文件夹，分别存放各个集群节点目录，此处将端口号作为文件夹名称。

- 在redis解压包中编译redis源码，将其安装到7001目录。

```
  cd /liujiao/redis-5.0.12
  make install PREFIX=/liujiao/rediscluster/7001
```

  make 和install命令执行完后，会在7001目录下生成bin文件夹。

- 将redis的配置文件`redis.conf`拷贝到7001目录下。并修改配置。

```
  #注释IP绑定
  #bind 127.0.0.1 ::1
  #修改端口号
  port= 7001
  #关闭保护模式
  protected-mode no
  #设置redis后台进程启动
  daemonize yes
  #开启集群功能
  cluster-enable yes
```

- 将/7001目录下所有文件复制到其他各个节点文件夹下，并且修改各自的端口号。

```
  cp -r /liujiao/rediscluster/7001/* /liujiao/rediscluster/7002
  cp -r /liujiao/rediscluster/7001/* /liujiao/rediscluster/7003
  cp -r /liujiao/rediscluster/7001/* /liujiao/rediscluster/7004
  cp -r /liujiao/rediscluster/7001/* /liujiao/rediscluster/7005
  cp -r /liujiao/rediscluster/7001/* /liujiao/rediscluster/7006
  
```

- 在/liujiao/rediscluster/目录下创建一个批量启动redis服务的脚本，启动所有redis节点

  vim  startup.sh

```
  cd 7001/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  
  cd 7002/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  cd 7003/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  cd 7004/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  cd 7005/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  cd 7006/bin
  ./redis-server ../redis.conf
  cd ..
  cd ..
  
```

- 创建redis集群，（创建时Redis里不要有数据）

  在任意一台redis的bin目录下执行命令：

```
  ./redis-cli --cluster create 192.168.127.128:7001 192.168.127.128:7002 192.168.127.128:7003 192.168.127.128:7004 192.168.127.128:7005 192.168.127.128:7006 --cluster-replicas 1
```

  `--cluster create`表示创建集群，`cluster-replicas`表示每台mater主机有一台从节点。

  需要注意的是：IP地址不能写127.0.0.1,必须是真实的物理IP，并且如果是外界需要通过外网连接redis集群的话，IP必须写公网IP，否则外界无法连接集群。

- 创建成功后，就可以使用命令客户端连接集群：

  进入任意一台redis机器：

```
  ./redis-cli -h 127.0.0.1 -p 7001 -c
```

  注意：-c 表示是以redis集群方式进行连接。



​	一些常用命令：

```
#查看集群信息
cluster info 
#查看集群节点
cluster nodes
```



## 使用jedis连接redis集群

```
JedisPoolConfig config = new JedisPoolConfig();
Set<HostAndPort> jedisClusterNode = new HashSet<HostAndPort>();
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7001));
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7002));
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7003));
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7004));
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7005));
jedisClusterNode.add(new HostAndPort("192.168.127.128", 7006));
JedisCluster jcd = new JedisCluster(jedisClusterNode, config);
jcd.set("name:001","zhangfei");
String value = jcd.get("name:001");
```

