## 环境准备

MHA搭建要求至少一主两从，本文中也是一主两从的架构，相关环境介绍如下：

- 10.13.53.41    master mha node
- 10.13.7.97      slave1 mha node 
- 10.13.108.19 slave2 mha node
- 10.13.108.19 slave2  mha manager



LINUX：Centos7.6

MYSQL：5.7



#### 修改主机名

分别在三台主机上修改IP主机名：

```
vim /etc/hosts
```

添加如下配置：

```
10.13.53.41 master
10.13.7.97 slave1
10.13.108.19 slave2
```

#### 关闭防火墙

每个主机上都需要进行操作：

```
systemctl stop iptables
systemctl stop firewalld
systemctl disable firewalld.service
```



#### 配置主机间SSH信任，实现免密登录

分别在每台主机上创建密钥对：

```
ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
```

将公钥分别发送到其他主机上

```
ssh-copy-id -i /root/.ssh/id_dsa.pub root@master
ssh-copy-id -i /root/.ssh/id_dsa.pub root@slave1
ssh-copy-id -i /root/.ssh/id_dsa.pub root@slave2
```

验证免密登录是否成功：

```
ssh master
ssh slave1
ssh slave2
```

如果不用输入密码就能登录，则证明配置成功。



## 主从复制搭建

#### 软件包准备

相关软件：链接: https://pan.baidu.com/s/1-1cOZXTMJWsttZfRsXC3Bw 提取码: gf8w 



下载后，需要分别将MYSQL安装包`mysql-5.7.28-1.el7.x86_64.rpm-bundle.tar`和MHA node安装包`mha4mysql-node-0.58-0.el7.centos.noarch.rpm`上传到三台主机上，并且将MHA manager安装包`mha4mysql-manager-0.58-0.el7.centos.noarch.rpm`上传到slave2上。



#### 卸载已有数据库

某些centos主机自带了`mariadb`数据库，因此需要先卸载再安装。

查看自带的`mariadb`数据库：

```
rpm -qa|grep mariadb
```

卸载自带的`mariadb`数据库：

```
rpm -e mariadb-libs-5.5.60-1.el7_5.x86_64
```
不行的话使用：`yum remove mysql-libs`

如果之前有安装过其他版本的MYSQL，也可以通过上面的命令进行卸载。



#### 安装MYSQL

分别在主库、从库上进行以下操作：

- 解压MYSQL安装文件：

```
  tar -xvf mysql-5.7.28-1.el7.x86_64.rpm-bundle.tar
```

- 安装common模块：

```
  rpm -ivh mysql-community-common-5.7.28-1.el7.x86_64.rpm
```

- 安装libs模块：

```
  rpm -ivh mysql-community-libs-5.7.28-1.el7.x86_64.rpm
```

- 安装libs补丁包：

```
  rpm -ivh mysql-community-libs-compat-5.7.28-1.el7.x86_64.rpm
```

- 安装mysql client端：

```
  rpm -ivh mysql-community-client-5.7.28-1.el7.x86_64.rpm
```

- 安装mysql server端：

```
  rpm -ivh mysql-community-server-5.7.28-1.el7.x86_64.rpm
```

- 安装devel（可选）：

```
  rpm -ivh mysql-community-devel-5.7.28-1.el7.x86_64.rpm
```

- 初始化MYSQL：

```
  mysqld --initialize --user=mysql
```

- 查看mysql默认生成的密码：

```
  cat /var/log/mysqld.log
```

  找到日志最后生成的默认登录密码，并记下，下面登录需要使用。

- 将mysql服务做成系统服务并启动：

```
  systemctl start mysqld.service
```

- 登录MYSQL：

```
  mysql -uroot -p
```

  输入上面在日志文件中找到的默认密码。

- 登录成功后，修改root账号密码：

```
  set password=password('root');
```

- 退出后，使用root账号的新密码重新登录MYSQL。



#### 主从复制配置

##### 主节点配置

- 修改master主节点配置文件

```
  vim /etc/my.cnf
```

  添加如下配置：

```
  #开启binlog功能，并制定binlog文件名
  log_bin=mysql-bin
  #指定server-id,每台MYSQL节点的server-id应不相同
  server-id=1
  #表示每次事务提交，MYSQL都会把binglog刷到磁盘，是最安全但是性能最差的配置,默认为0
  sync-binlog=1
  #不进行主从复制的数据库名
  binlog-ignore-db=information_schema
  binlog-ignore-db=performance_schema
  binlog-ignore-db=sys
  #需要进行主从复制的数据库名
  # binlog-do-db=lagou
```

- 修改之后重启master节点服务：

```
  systemctl restart mysqld.service
```

- 登录master MySQL，进行主库对从库的授权操作：

```
  grant replication slave on *.* to 'root'@'%' identified by 'root';
  grant all privileges on *.* to 'root'@'%' identified by 'root';
  flush privileges;
```

- 查看主库状态：

```
  show master status\G;
```

  记下`File`名称和`Position`的值后面会用到。

##### 从节点配置

- 修改MySQL配置文件：

```
  vim /etc/my.cnf
```

  添加如下配置：

```
  server-id=2
  #开启replay-log,并制定log名
  relay_log=mysql-relay-bin
  # 一个集群中只有master节点才可写，其他都应该设置为仅可读
  read_only=1
```

- 重启slave节点的MYSQL服务

- 登录slave节点MYSQL，并设置slave状态：

```
  change master to master_host='10.13.53.41',master_port=3306,master_user='root',master_password='root',master_log_file='mysql-bin.000001',master_log_pos=869;
```

  master_host、port、user、password就是主节点的IP、端口号、登录账户、密码，master_log_file、master_log_pos为主节点中`show master status\G;`查看到的`File`和`Position`值。

- 设置slave状态后，开启slave状态：

```
  start slave;
```

- 查看slave状态：

```
  show slave status\G;
```

  看到数据显示：

```
  Slave_IO_Running: Yes
  Slave_SQL_Running: Yes
  Slave_IO_State: Waiting for master to send event
```

  则表示主从状态正常。



需要注意的是，在其他slave节点进行配置时，除了my.cnf中设置的server-id不一样，其他都完全一致。



#### 采用半同步复制机制（可选）

MYSQL主从复制机制默认机制是：

- master执行变更操作并commit之后，将操作记录写到binlog中,binglogDump Thread接到写入请求后，读取binlog信息推送给slave的I/O Thread
- slave的I/O Thread将读取到的Binlog信息写入到本地Relay Log中
- Slave的SQL Thread检测到Relay Log的变更请求，解析relay log中内容在从库上执行。

在上述过程中，如果master执行成功后，主机宕机了，但是binlog未推送给Slave，就会导致从库中数据丢失的问题，为了解决这个问题，可以采用半同步复制机制。

同步复制机制原理是master在事务提交之前，等待slave节点的ACK消息，接收到ACK后，才进行事务提交，这样会降低数据丢失的概率。

下面是配置半同步复制机制的操作。

在master节点上(进入MySQL)：

- 查询是否支持动态插件安装：

```
  select @@have_dynamic_loading;
```

- 安装semi插件：

```
  install plugin rpl_semi_sync_master soname 'semisync_master.so';
```

- 查看半同步复制参数：

```
  show variables like '%semi%';
```

- 修改半同步复制参数：

```
  set global rpl_semi_sync_master_enabled=1; #开启semi功能
  set global rpl_semi_sync_master_timeout=1000;#修改超时时间
```



在Slave节点上(进入MySQL)：

- 安装semi插件：

```
  install plugin rpl_semi_sync_slave soname 'semisync_slave.so';
```

- 参数设定：

```
  set global rpl_semi_sync_slave_enabled=1;
```

- 配置完成后重启Slave：

```
  start slave;
```



#### 测试

在master节点上新建库、表，并向表中插入数据，查看Slave中是否有相同的数据产生，如果进行了同步，则主从复制搭建成功。



验证半同步复制机制是否生效：

在master主机上查看/var/log/mysqld.log文件中是否有semi sync的日志输出：

```
Semi-sync replication initialized for transactions.
2021-02-28T09:47:42.766272Z 6 [Note] Semi-sync replication enabled on the master
```

其中有semi-synv字样则证明生效。

## MHA架构搭建



#### 搭建过程

MHA搭建需要在主从复制的基础上进行，并且最少要有一主两从。

- 所有节点安装MHA node所需的perl模块

```
  rpm -ivh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```

- 安装所需控件：

```
  yum -y install perl-DBD-MySQL \
  perl-Config-Tiny \
  perl-Time-HiRes \
  perl-Mail-Sender \
  perl-Mail-Sendmail \
  perl-MIME-Base32 \
  perl-MIME-Charset \
  perl-MIME-EncWords \
  perl-Params-Classify \
  perl-Params-Validate.x86_64 \
  perl-Log-Dispatch \
  perl-Parallel-ForkManager
  
  yum -y install net-tools
```

- 在master中创建mha账号，并授权：

```
  grant all on *.* to 'mhaadmin'@'10.13.%.%' identified by 'mhaadmin';
```

- 在manager节点（此处是slave2节点）上新建mha工作目录，并添加mha配置文件：

```
  mkdir /etc/mha_master/
  vim /etc/mha_master/mha.cnf
```

  文件内容：

```
  [server default]
  #mha管理用户
  user=mhaadmin
  # mha管理密码
  password=mhaadmin
  #master服务器保存二进制日志文件的位置，二进制安装的Mysql其文件位置在mysql/data/目录下
  master_binlog_dir=/var/lib/mysql
  #mha_master自己的工作路径
  manager_workdir=/etc/mha_master/app1
  #mha_master自己的日志文件
  manager_log=/etc/mha_master/manager.log
  #每个远程主机的工作目录在何处
  remote_workdir=/mydata/mha_master/app1
  #基于ssh的密钥认证
  ssh_user=root
  #数据库用户名
  repl_user=root
  #数据库密码
  repl_password=root
  #ping间隔时长
  ping_interval=1
  #节点1，master节点
  [server1]
  #主机IP
  hostname=10.13.53.41
  #ssh端口
  ssh_port=22
  #节点2，slave1
  [server2]
  hostname=10.13.7.97
  ssh_port=22
  #是否可以成为master节点候选者
  candidate_master=1
  #默认情况下,如果一个slave 落后 master超过100 mb的继电器日志(=需要申请超过100 mb的中继日志),MHA不选择作为一个新主人的master,因为这需要太长时间来恢复。通过设置 check_repl_delay=0,MHA忽略复制延迟当选择一个新master。
  check_repl_delay=0
  #节点3，slave2
  [server3]
  hostname=10.13.108.19 
  ssh_port=22
```

- 在三个节点上分别安装mha node：

```
  rpm -ivh mha4mysql-node-0.58-0.el7.centos.noarch.rpm
```

- 在manager节点上安装mha manager：

```
  mha4mysql-manager-0.58-0.el7.centos.noarch.rpm
```

- 安装成功后，就可以通过命令检查配置的各个主机间ssh通信是否正常：

```
  masterha_check_ssh -conf=/etc/mha_master/mha.cnf
```

  如果输出日志最后提示：

```
  All SSH connection tests passed successfully.
```

  则证明环境配置正确。

- 查看整个集群复制状态：

```
  masterha_check_repl -conf=/etc/mha_master/mha.cnf
```

  输出：MySQL Replication Health is OK. 即可表示成功。

- 在manager节点启动MHA：

```
  nohup masterha_manager -conf=/etc/mha_master/mha.cnf &> /etc/mha_master/manager.log &
```

  日志查看：

```
  tail -f /etc/mha_master/manager.log
```

  

  停止MHA的命令：

```
  masterha_stop -conf=/etc/mha_master/mha.cnf
```

  

- master 节点的状态：

```
  masterha_check_status -conf=/etc/mha_master/mha.cnf
```

  输出：

```
  mha (pid:8543) is running(0:PING_OK), master:10.13.53.41
```

  代表着MHA服务运行OK。



#### 常见错误

- 如果ssh通信检测报错，通常是ssh免密登录没设置成功，或者登录密码设置错误。



- 查看整个集群复制状态时报错：

```
log-bin is not set on slave 10.13.108.19(10.13.108.19:3306). This host cannot be a master
```

这是因为在Slave节点上没有开启bin-log功能，无法成为master候选者，解决办法：在Slave上配置bin-log：

vim /etc/my.cnf

添加如下配置：（与master保持一致）

```
log-bin=slave2-logbin
sync-binlog=1
binlog-ignore-db=information_schema
binlog-ignore-db=performance_schema
binlog-ignore-db=sys
```

然后重启slave ：`start slave`

再进行集群复制状态检查。



- 切换主库后，需要在另一个主库上也执行授权操作，否则从库和主库无法同步数据：

```
  grant replication slave on *.* to 'root'@'%' identified by 'root';
  grant all privileges on *.* to 'root'@'%' identified by 'root';
  flush privileges;
```

- 故障转移后，如果主节点恢复，需要重新设置master主节点：

```
  stop slave;
  change master to master_host='10.13.53.41',master_port=3306,master_user='root',master_password='root',master_log_file='mysql-bin.000007',master_log_pos=423;
  start slave;
```

##### 

#### MHA验证

- 在manager节点上打开mha manager日志：

```
  tail -f /etc/mha_master/manager.log
```

- 停止master节点：

```
  systemctl stop mysqld.service
```



- 然后观察manager节点上mha 主从切换的日志输出:

```
mha：change master ....to 192.23.121... completed!
```

即可表示主库切换成功。

可以在新的主库中测试主从复制是否起效。



需要注意的是，MHA切换成功后，MHA会自动挂掉，应该是需要手动恢复的。

