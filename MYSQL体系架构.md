## MYSQL架构

### MYSQL体系架构

![image-20210302152801816](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210302152801816.png)

- 网络连接层

- 服务层：

  - 连接池（线程重用，提升并发处理能力）：负责存储和管理客户端与数据库连接，一个线程负责管理一个连接
  - SQL接口：用于接收客户端发送的SQL命令，并返回用户需要查询的结果
  - 解析器：负责将请求的SQL解析生成一个“解析树”，然后根据一些MYSQL规则进一步检查解析数是否合法
  - 查询优化器：当解析树通过解析器语法检查后，将交由优化器将其转化为执行计划，然后与存储引擎交互
  - 缓存：如果查询缓存中有命中的查询结果，则直接从查询缓存中取数据返回
  - 系统管理和控制工具

- 存储引擎层：负责MYSQL中数据存储和提取，与底层文件系统进行交互。MYSQL存储引擎是插件式的，服务器中的查询执行引擎通过接口与存储引擎进行通信，屏蔽了不同存储引擎之间的差异，常见的存储引擎有MYISAM和InnoDB。

- 文件系统层：该层负责将数据库的数据和日志存储到文件系统上，并完成与存储引擎的交互，是文件的物理存储层。主要包括：

  - 日志文件

    - 错误日志：默认开启，查看错误日志：

      ```show VARIABLES like '%log_err%'```

    - 通用查询日志：记录一般查询语句

      ```
      show VARIABLES like '%general%'
      ```

    - 二进制日志文件：记录了对MYSQL数据库执行的更改操作，并且记录了语句的发生时间、执行时长，但是不记录select、show等不修改数据库的SQL，主要用于数据库恢复和主从复制。

      ```
      show VARIABLES like '%log_bin%'; //查看bin log是否开启
      show VARIABLES like '%binlog%';//查看bin log参数
      show binary logs; //查看日志文件
      ```

    - 慢查询日志：记录所有执行时间超时的查询SQL，默认是10秒。

      ```
      show VARIABLES like '%slow_query%'; //查看慢查询日志功能是否开启
      show VARIABLES like '%long_query_time%'; //查看超时时间
      set long_query_time=5; //修改默认超时时间
      ```

  - 配置文件：存放MYSQL所有的配置信息文件，如：my.cnf、my.ini等。

  - 数据文件

    - db.opt文件：存储库使用的字符集和校验规则

    - frm文件：存储与表相关的元数据信息

    - MYD：MyISAM存储引擎专用，存放数据

    - MYI文件：MyISAM存储引擎专用，存放索引

    - .idb和.IBDATA文件：存放数据文件（包括索引）

    - ibdata1文件：系统表空间数据文件，存储表元数据、undo日志等

    - iblogfile0、iblogfile1：Redo log日志文件

      查看数据文件存储地址：

      ```
      show VARIABLES like '%datadir%'
      ```

  - PID文件：进程ID文件

  - SOCKET文件：不重要



### MYSQL运行机制

![image-20210302154539061](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210302154539061.png)

- 建立连接：通信方式是“半双工”，对于每一个MYSQL连接，时刻都有一个线程状态来标识这个连接在做什么事情。

- 查询缓存：缓存的是select查询的结果和SQL语句，执行select查询时，会先查询缓存，判断是否存在可用的记录集，要求SQL语句和参数需要完全相同才会命中缓存。

  - 查看是否启用查询缓存以及一些空间大小限制：show VARIABLES like '%query_cache%'
  - 查看查询缓存详细参数：show status like '%Qcache%'
  - 即使开始缓存，以下SQL也不能进行缓存：
    - 查询语句使用SQL_NO_CACHE
    - 查询结果大于query_cache_limit设置
    - 查询中有一些不确定的参数，如：now()

- 解析器：分析SQL语法，生成解析树，例如检查数据表和数据列是否存在，解析名字和别名，看是否有歧义等。

- 查询优化器：根据解析树生成最优的秩序计划：

  - 静态优化（编译时优化）
  - 动态优化（运行时优化）

  例：等价变换策略：5=5 and a >5替换为a > 5

  ​      优化count、min、max函数

  ​       in条件的优化：会先进行排序，再采用二分法查找数据

- 执行引擎：负责执行 SQL 语句，此时查询执行引擎会根据 SQL 语句中表的存储引擎类型，以 及对应的API接口与底层存储引擎缓存或者物理文件的交互，得到查询结果并返回给客户端。如果开启了查询缓存，会将查询结果进行缓存，返回结果过多的话，采用增量模式返回。



建立连接相关：



通讯机制：

- 全双工：同时发送和接收数据。
- 半双工：某一时刻，要么发送数据，要么接收数据，不能同时处理。
- 单工：只能发送或者接收数据。



线程状态：

```
show PROCESSLIST; //查看用户正在运行的线程信息，root可以查看所有，其他用户只能查看自己的
show full PROCESSLIST; //查看完整的信息
```

线程状态相关参数解释：

- id：线程ID
- user：启动这个线程的用户
- Host：发送请求的客户端IP和端口号
- db：当前命令在哪个库执行
- Command：该线程正在执行的操作命令
  - Create DB：正在创建库操作 
  - Drop DB：正在删除库操作 
  - Execute：正在执行一个PreparedStatement 
  - Close Stmt：正在关闭一个PreparedStatement
  -  Query：正在执行一个语句 
  - Sleep：正在等待客户端发送语句 
  - Quit：正在退出 
  - Shutdown：正在关闭服务器
- Time：表示该线程处于当前状态的时间，单位是秒
- State：线程状态：
  - Updating：正在搜索匹配记录，进行修改 
  - Sleeping：正在等待客户端发送新请求 
  - Starting：正在执行请求处理 
  - Checking table：正在检查数据表
  - Closing table : 正在将表中数据刷新到磁盘中 
  - Locked：被其他查询锁住了记录 
  - Sending Data：正在处理Select查询，同时将结果发送给客户端
- info：一般记录线程执行的语句，默认显示前100个字符。想查看完整的使用show full processlist;



kill+线程ID可以杀死对应的线程。





### MYSQL存储引擎

存储引擎：负责数据存储和提取。与文件打交道的系统

show engines; //查看当前数据库支持的引擎信息

##### 存储引擎分类

- InnoDB：
  - 支持事务，具有提交、回滚和崩溃恢复能力，事务安全
- MEMORY：利用内存创建表，访问速度非常快，数据在内存，且默认使用hash索引，但一旦关，数据就会消失
- MYISAM：
  - 不支持事务和外键
  - 访问速度快
- MRG_MYISAM：一组MYISAM表的组合，这些MYISAM表必须结构相同，merge表本身没有数据，对merge操作可以对一组MYISAM表进行操作。
- Archive：归档类型引擎，仅支持insert和select语句
- CSV：以CSV文件进行数据存储，由于文件限制，所有的列必须强制指定not null，不支持索引和分区，适合做数据交换的中间表
- BlackHole：只进不出，进来就消失，所有插入数据都不会保存。
- Federated：可以访问远端MYSQL数据库中的表。



注：5.5版本之前默认采用MYISAM存储引擎，5.5开始默认采用InnoDB存储引擎。



##### MYISAM和InnoDB存储引擎

区别：

- 事务和外键：
  - InnoDB支持事务和外键，适合大量的insert、update操作
  - MYISAM不支持事务和外键，提供高速存储和检索，适合大量的查询操作
- 锁机制：
  - InnoDB支持行级锁，锁定指定记录。 （基于索引来加锁）
  - MYISAM支持表级锁，锁定整张表
- 索引结构：
  - InnoDB使用聚簇索引，索引和记录在一起存储，既缓存索引，也缓存记录
  - MYISAM使用非聚簇索引，索引和记录分开存储
- 并发处理能力：
  - MYISAM由于是表锁，导致写操作并发率低，读并不阻塞。
  - InnoDB读写阻塞与隔离级别有关，可以采用多版本并发控制（MVCC）来支持高并发
- 存储文件：
  - InnoDB表对应两个文件：.frm表结构文件，.ibd数据文件。最大64TB
  - MYISAM表对应三个文件，.frm表结构文件，.MYD表数据文件，.MYI索引文件。数据最大256TB



​	适用场景：

​	MYISAM：

- 不需要支持事务
- 并发相对较低
- 数据修改相对较少，以读为主
- 数据一致性要求不高

 InnoDB：

- 需要事务支持
- 行级锁对高并发有很好的适应能力
- 数据更新较为频繁
- 数据一致性要求较高



两种存储引擎如何选择？

是否需要事务？InnoDB

是否存在并发修改？InnoDB
是否追求快速查询，且数据修改较少？MYISAM



##### InnoDB存储结构

分为内存结构和磁盘结构。

![image-20210223193511898](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210223193511898.png)

- 内存结构

  - Buffer Pool：针对读操作，缓冲池，简称BP，BP以Page页为单位，默认大小16KB，BP底层采用链表数据结构管理Page，在InnoDB访问表记录和索引时会在Page页中缓存，以后使用可以减少磁盘IO操作，提升效率。

    - Page页管理机制

      Page根据状态可以分为三种类型：

      - free page：空闲page，未被使用
      - clean page：被使用page，数据没有被修改过
      - dirty page：脏页，被使用page，数据被修改过，页中数据和磁盘数据产生了不一致

    

    ​	针对上述三种page类型，InnoDB通过三种链表结构来维护和管理

    ​			free list：表示空闲缓冲区，管理free page

    ​			flush list：表示需要刷新到磁盘的缓冲区，管理dirty page，内部page按修改时间排序

    ​			lru list：表示正在使用的缓冲区，管理clean page 和dirty page，缓冲区以midpoint                    为基点，前面链表称为new列表区，存放经常访问的数据，大小默认占63%,后面的链表称为old列表区，存放使用较少数据，占37%。（脏页既存在flush链表，又存在LRU链表中但是两种互不影响）

    - 改进型LRU算法

    - Buffer Pool配置参数

      ```
      show VARIABLES like '%innodb_page_size%' ;//查看page页大小
      show VARIABLES like '%innodb_old%'; //查看lru list中old列表参数
      show VARIABLES like '%innodb_buffer%' ; //查看buffer pool参数
      ```

  ​			建议：将`innodb_buffer_pool_size`设置为总内存大小的60%-80%，将				`innodb_buffer_pool_instances`设置为多个，避免缓存争夺。

  - Change Buffer ：写缓冲区（针对增删改），默认占用25%的Buffer Pool空间，最大可调整为50%，调整参数：

    ```
    show VARIABLES like '%innodb_change_buffer_max_size%';
    set global innodb_change_buffer_max_size = 30;
    ```

    当更新一条记录时，该记录在Buffer Pool存在，则直接在Buffer Pool中修改，一次内存操作。如果该记录在Buffer Pool中不存在（没有命中），会直接在Change Buffer进行一次内存操作，不用再去磁盘查询数据，避免一次磁盘IO。当下次查询数据的时候，会先进行磁盘的读取，再从Change Buffer中读取信息进行合并， 最终载入Buffer Pool。	

    写缓冲区，仅适用于非唯一普通索引页,因为非唯一索引数据在修改时需要做唯一性校验，必须查询磁盘。

  - Log Buffer：日志缓冲区，用于保存要写入磁盘的日志，在DML操作时会产生Redo和Undo日志。

    Log Buffer空间满时会自动写入磁盘。

    ```
    show VARIABLES like '%innodb_log%'; //log buffer配置参数
    show VARIABLES like '%innodb_flush_log%'; //
    ```

    innodb_flush_log_at_trx_commit ：控制日志刷新行为，默认为1,取值有：

    - 0：表示每隔1秒写日志文件和刷盘操作（写文件表示从Log Buffer ->Os Cache, 刷盘：Os Cache -> 磁盘文件 ）

    - 1：事务提交，立刻写入日志文件和刷盘，数据不丢失，但是会频繁IO操作

    - 2：事务提交，立刻写入日志文件，每隔1秒钟进行刷盘操作

      建议设为2.

  - Adaptive Hash Index：自适应哈希索引，用于优化对Buffer Pool数据查询。InnoDB存储引擎会监控对表索引的查找，如果观察到建立哈希索引能带来速度的提升，则会建立哈希索引，所以称之为自适应哈希索引。InnoDB存储引擎会自动根据访问的频率和模式来为某些页建立哈希索引。

- 磁盘结构

  - 表空间（Tablespaces）：用于存储表结构和数据，包括：
- System TableSpace：系统表空间，各个表共享，表后缀.ibdata1
    - File_Per_Table TableSpace 独立表空间：innodb_file_per_table=ON，开启独立表空间，每创建一个表，就会生成一个.ibd文件 （重点关注）
- General TableSpace：通用表空间：文件后缀也是.ibd
    - Undo TableSpace：undo日志表空间。`show VARIABLES like '%innodb_undo_tablespaces%'`
- Temporary TableSpace：临时表空间
  - 数据字典（InnoDB Data Dictionary）：数据字典由内部系统表组成，这些表包含用于查找表、索引和表字段等对象的元数据，元数据物理上位于InnoDB系统表空间中。由于历史原因，数据字典元数据在一定程度上与InnoDB表元数据文件（.frm）中的数据重叠。
  - 双写缓冲区（DoubleWrite Buffer）：
  - 重做日志（Redo Log）：重做日志是一种基于磁盘的数据结构，用于在崩溃恢复期间更正不完整事务写入的数据。 MySQL以循环方式写入重做日志文件，记录InnoDB中所有对Buffer Pool修改的日志。当出 现实例故障（像断电），导致数据未能更新到数据文件，则数据库重启时须redo，重新把数 据更新到数据文件。读写事务在执行的过程中，都会不断的产生redo log。默认情况下，重 做日志在磁盘上由两个名为ib_logfile0和ib_logfile1的文件物理表示。
- 撤销日志（Undo Logs）：撤消日志是在事务开始之前保存的被修改数据的备份，用于例外情况时回滚事务。撤消日志 属于逻辑日志，根据每行记录进行记录。撤消日志存在于系统表空间、撤消表空间和临时表 空间中。









LRU算法:末尾淘汰法，新数据从链表头部加入，释放空间时从末尾淘汰

改进型LRU算法：链表分为new和old两个部分，加入元素时并不是从表头插入，而是从中间的minpoint插入，如果数据很快被访问，那么这个page就会向new列表头部移动，如果数据没有被访问，会逐步向old尾部移动，等待被淘汰。





##### InnoDB后台线程

四种后台线程：

- Master Thread：主线程，负责调度其他各个线程，优先级最高，作用是将缓冲池中的数据异步刷新到磁盘，保证数据一致性。包含：

  - 调用脏页刷新（Page Cleaner Thread）
  - 调用undo页回收（Purge Thread）
  - redo日志刷新（log thread）
  - 合并写缓冲等

  内部有两个主处理，分别是每隔1秒和10秒处理：

  - 每隔一秒：

    - 刷新日志缓冲区，刷新到磁盘
    - 合并写缓冲区数据，根据IO读写压力来决定是否进行操作
    - 刷新脏页数据到磁盘，根据脏页比例达到75%才进行操作

    每隔10秒：

    - 刷新脏页数据到磁盘
    - 合并写缓冲区数据
    - 刷新日志缓冲区
    - 删除无用的undo页

- IO Thread：采用异步IO来做读写处理，有四种不同线程：（总的10个线程）

  - read thread：主要负责读取操作，将数据从磁盘加载到缓存配置页（4个）
  - write thread：负责写操作，将缓存脏页刷新到磁盘，（4个）
  - log thread：将日志缓冲区内容刷新到磁盘（1个）
  - insert buffer thread：负责将写缓冲内容刷新到磁盘（1个）

- Purge Thread：负责回收已经分配的undo页

  ```
  show VARIABLES like '%innodb_purge_threads%' ;//
  ```

  value大于0表示启用的线程数，为0表示未启用该线程

- Page Cleaner Thread：将脏数据刷新到磁盘，脏数据刷盘后相应的redo log也就可以覆盖，既可以同步数据，又能达到redo log循环使用的目的，会调用write thread线程处理。

  ```
  show VARIABLES like '%innodb_page_cleaners%';
  ```

  

  

  ###### InnoDB数据存储结构

  .ibd存储文件的存储结构

  ![image-20210223195751305](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210223195751305.png)

InnoDB数据文件存储结构：一个.ibd数据文件有多个segment段，一个segment段包含多个Extent区，一个Extent区包含多个Page页，一个Page页包含多个Row行。



- TableSpace：表空间：用于存储多个.ibd数据文件，用于存储表的记录和索引， 一个文件包含多个段

- Segment：段，用于管理多个Extent，分为数据段（Leaf node Segment）、索引段(Non-Leaf node Segment)、回滚段（Rollback Segment）,一个表至少会有两个segment，一个管理数据，一个管理索引。每多创建一个索引，会多两个segment。
- Extent区，一个区包含64个连续的页，大小为1M，当表空间不足，需要分配新的页资源时，不会一页一页分，是直接分配一个区
- Page：页，用于存储多个Row行记录，大小为16KB，包含很多页类型，比如数据页，undo页，系统页，事务数据页， 大的BLOG对象页。
- Row：行记录，包含了记录的字段值、事务ID（Trx Id）、滚动指针（Roll Pointer）、字段指针（Field Pointers）等信息。



**Page页**

Page是文件最基本的单元，构成如下：

![image-20210223200755137](C:\Users\liujiao\AppData\Roaming\Typora\typora-user-images\image-20210223200755137.png)

- Page Header
- Page Body
- Page Trailer





##### InnoDB数据文件存储格式

```
show table status; //查看表的定义信息
```

```
select * from information_schema.INNODB_SYS_TABLES; //查看全部表的文件格式
select * from information_schema.INNODB_SYS_TABLES where name = 'deyou/tb_city'; //查看指定表的文件格式
```



##### InnoDB文件格式（File-Format）

- Antelop：早期的，支持两种行格式：COMPACT和REDUNDANT
- Barracuda:新的文件格式，支持所有的行格式，包括新的DYNAMIC和COMPRESSED

```
show VARIABLES like '%innodb_file_format%';
```



##### InnoDB行格式（Row-Format）

- REDUNDANT
- COMPACT
- DYNAMIC
- COMPRESSED

推荐COMPRESSED

修改行格式：

```
alter table 表名 ROW_FORMAT=格式类型;
```



##### InnoDB之Undo Log

意为撤销，返回指定某个状态的操作。数据库事务开始之前，将要修改的记录放到undo日志中，当事务回滚或者数据库崩溃时，可以利用Undo Log撤销未提交事务对数据产生的影响

用于回滚事务。

Undo Log产生：在事务开始之前产生；

Undo Log销毁：事务在提交时，并不会立刻删除Undo Log，Innodb会将该事务对应的Undo Log放到删除列表中，后面会通过后台线程purge thread来进行回收处理。

Undo Log属于逻辑日志，记录一个变化过程，例如执行一个delete，会记录一个insert；执行一个update，会记录一个相反的update。

Undo Log的存储：Undo Log采用段的方式管理和记录，在Innodb数据文件中包含一种rollback segment回滚段，内部包含1024个undo log segment。



Undo Log的作用：

- 实现事务的原子性：事务处理过程中，如果出现了错误或者用户执行了ROLLBACK语句，MYSQL可以利用Undo Log中的备份数据将数据恢复到事务开始之前的状态。
- 实现多版本并发控制（MVCC）：事务未提交之前，Undo Lof保存了未提交之前的版本数据，Undo Log中的数据可以作为数据旧版本快照供其他并发事务进行快照读



##### InnoDB之Redo Log和BIn Log

Redo Log:



Redo ：重做，以恢复操作为目的，在数据库发生意外时的重现操作

Redo Log：指事务中修改中的任何数据，将最新的数据据备份存储的位置（Redo Log），被称为重做 日志。

Redo Log 是为了实现事务的持久性而出现的产物。防止在发生故障的时间点，尚有脏页未写入表 的 IBD 文件中，在重启 MySQL 服务的时候，根据 Redo Log 进行重做，从而达到事务的未入磁盘 数据进行持久化这一特性。

每个InnoDB存储引擎至少有一个重做日志文件组，每个文件组至少有2个重做日志文件，默认为ib_logfile0和ib_logfile1。可以通过下面一组参数控制Redo Log存储：

```
show variables like '%innodb_log%';
```

Redo Buffer 持久化到 Redo Log 的策略，可通过 Innodb_flush_log_at_trx_commit 设置： 

- 0：每秒提交 Redo buffer ->OS cache -> flush cache to disk，可能丢失一秒内的事务数 据。由后台Master线程每隔 1秒执行一次操作。
-  1（默认值）：每次事务提交执行 Redo Buffer -> OS cache -> flush cache to disk，最安 全，性能最差的方式。
-  2：每次事务提交执行 Redo Buffer -> OS cache，然后由后台Master线程再每隔1秒执行OS cache -> flush cache to disk 的操作。

一般建议选择取值2，因为 MySQL 挂了数据没有损失，整个服务器挂了才会损失1秒的事务提交数 据。



BIn Log：

Redo Log 是属于InnoDB引擎所特有的日志，而MySQL Server也有自己的日志，即 Binary log（二进制日志），简称Binlog。Binlog是记录所有数据库表结构变更以及表数据修改的二进制 日志，不会记录SELECT和SHOW这类操作。

bing log的主要使用场景：

- 主从复制：在主库中开启Binlog功能，这样主库就可以把Binlog传递给从库，从库拿到 Binlog后实现数据恢复达到主从数据一致性。
- 数据恢复：可以通过mysqlbinlog工具来恢复数据

bin log文件操作：

- binlog状态查看：

  ```
  show variables like 'log_bin';
  ```

- 开启bin log功能：

  无法直接在MySQL命令行中修改，需要修改配置文件my.cnf或my.ini配置文件，在[mysqld]下面增加log_bin=mysql_bin_log，重启 MySQL服务。

  ```
  #log-bin=ON
  #log-bin-basename=mysqlbinlog
  binlog-format=ROW
  log-bin=mysqlbinlog
  ```

- 使用show binlog events命令

  ```
  show binary logs; //等价于show master logs;
  show master status;
  show binlog events;
  show binlog events in 'mysqlbinlog.000001';
  ```

- 使用mysqlbinlog 命令

  ```
  mysqlbinlog "文件名"
  mysqlbinlog "文件名" > "test.sql"
  ```

- 使用 binlog 恢复数据

  ```
  //按指定时间恢复
  mysqlbinlog --start-datetime="2020-04-25 18:00:00" --stopdatetime="2020-04-26 00:00:00" mysqlbinlog.000002 | mysql -uroot -p1234
  //按事件位置号恢复
  mysqlbinlog --start-position=154 --stop-position=957 mysqlbinlog.000002
  | mysql -uroot -p1234
  ```

  mysqldump：定期全部备份数据库数据。mysqlbinlog可以做增量备份和恢复操作。

- 删除Binlog文件

  ```
  purge binary logs to 'mysqlbinlog.000001'; //删除指定文件
  purge binary logs before '2020-04-28 00:00:00'; //删除指定时间之前的文件
  reset master; //清除所有文件
  ```

  可以通过设置expire_logs_days参数来启动自动清理功能。默认值为0表示没启用。设置为1表示超 出1天binlog文件会自动删除掉。

  

Redo Log和Bin Log区别：

- Redo Log是属于InnoDB存储引擎的功能，binlog是mysql server自带功能，并且是以二进制文件记录；
- Redo log属于物理日志，记录数据页更新状态内容，binlog是逻辑日志，记录更新过程；
- redo log日志是循环写， 日志空间大小是固定的，binlog是追加写入，写完一个写下一个，不会覆盖使用；
- Redo Log作为服务器异常宕机后事务数据自动恢复使用，Binlog可以作为主从复制和数据恢 复使用。Binlog没有自动crash-safe能力。
