# SpringBoot核心知识

## 

springboot解决前端中文乱码问题：

- `@RequestMapping(produces = "application/json; charset=utf-8")`
- 配置文件中设置编码：`#设置响应为utf-8 spring.http.encoding.force-response=true`





#### 单元测试

@SpringBootTest标记该类为springboot单元测试类，并加载项目上下文环境

@RunWith(SpringRunner.class)测试启动器，加载springboot测试注解

```
@RunWith(SpringRunner.class)
@SpringBootTest
public class DemoApplicationTests {

  @Autowired
  private HelloController helloController;

  @Test
  public void contextLoads() {
    System.out.println(helloController.test());
  }

}
```



#### 热部署

- 引入坐标：

  ```
  <!-- 引入热部署依赖 --> <dependency>   <groupId>org.springframework.boot</groupId>   <artifactId>spring-boot-devtools</artifactId> </dependency>
  ```

- IDEA工具热部署配置

#### 全局配置文件

- application.properties
- application.yml

@ConfigurationProperties将配置文件中以..为开头

yml文件扩展名可以为.yml或者.yaml

yml中各种数据类型的写法：

```
person:
  family: [fater, mother]
  id: 12
  name: 张三
  map: {k1: v1, k2: v2, k3: v3}
  hobby: [吃饭,睡觉,打豆豆]
  pet: {type: dog, name: 旺财}
```

千万注意：在{}的对象中，key和value值之间一定要隔一个分号，否则无法正确注入



##### 配置文件属性值的两种配置方式

- ```
  注解@ConfigurationProperties
  配合属性的set方法
  
  ```

- @Value

  ```
  @Component
  public class Student {
  
    @Value("${person.id}")
    private int id;
    @Value("${person.name}")
    private String name;
    }
    
    //使用
    @Autowired
    private Student student;
  ```

  需要注意的是：使用@Value注解不支持map、对象等数据类型的注入、



#### 手动加载自定义配置文件

使用`@PropertySource`注解，指定自定义配置文件所在路径：

```
@Component
@PropertySource("classpath:test.properties")
@ConfigurationProperties(prefix = "test")
```



####  手动加载基于配置类

`@Configuration`注解:

将该方法返回的实例注入ioc容器中：

```

```

```
@Configuration //相当于xml中的一个配置public class MyConfig {    @Bean(name = "iService") //将返回值对象作为组件添加到spring容器中,标识id默认为方法名    public MyService myService() {      return new MyService();    }}
```

测试：

```
  @Test
  public void testMyConfig() {
    System.out.println(applicationContext.containsBean("iService"));;
  }
```

打印结果为true



#### 随机数设置

```
my.secret=${random.value}         // 配置随机值 
my.number=${random.int}   // 配置随机整数        
my.bignumber=${random.long}    // 配置随机long类型数
my.uuid=${random.uuid}            // 配置随机uuid类型数 my.number.less.than.ten=${random.int(10)}    // 配置小于10的随机整数 
${random.int[1,10]}// 配置1-10的随机整数 (注意：1,10之间不能有空格)
my.number.in.range=${random.int[1024,65536]} // 配置范围在[1024,65536]之间的随机整数
```





#### 参数间引用

```
person:
  id: 0
  name: 年龄可能是：${person.id}
```





## Springboot高级技术

#### Springboot整合mybatis

- 数据库脚本

  ```
   CREATE DATABASE springbootdata; 
   DROP TABLE IF EXISTS `t_article`;
  CREATE TABLE `t_article` (
    `id` int(20) NOT NULL AUTO_INCREMENT COMMENT '文章id',
    `title` varchar(200) DEFAULT NULL COMMENT '文章标题',
    `content` longtext COMMENT '文章内容',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8;
  
  -- ----------------------------
  -- Records of t_article
  -- ----------------------------
  INSERT INTO `t_article` VALUES ('1', 'Spring Boot基础入门', '从入门到精通讲 解...');
  INSERT INTO `t_article` VALUES ('2', 'Spring Cloud基础入门', '从入门到精通讲 解...');
  
  -- ----------------------------
  -- Table structure for t_comment
  -- ----------------------------
  DROP TABLE IF EXISTS `t_comment`;
  CREATE TABLE `t_comment` (
    `id` int(20) NOT NULL AUTO_INCREMENT COMMENT '评论id',
    `content` longtext COMMENT '评论内容',
    `author` varchar(200) DEFAULT NULL COMMENT '评论作者',
    `a_id` int(20) DEFAULT NULL COMMENT '关联的文章id',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8;
  
  -- ----------------------------
  -- Records of t_comment
  -- ----------------------------
  INSERT INTO `t_comment` VALUES ('1', '很全、很详细', 'luccy', '1');
  INSERT INTO `t_comment` VALUES ('2', '赞一个', 'tom', '1');
  INSERT INTO `t_comment` VALUES ('3', '很详细', 'eric', '1');
  INSERT INTO `t_comment` VALUES ('4', '很好，非常详细', '张三', '1');
  INSERT INTO `t_comment` VALUES ('5', '很不错', '李四', '2');
  
  ```

- 导入Maven坐标：（mybatis-spring以及mysql驱动包）

  ```
  <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>1.3.3</version>
      </dependency>
  
      <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>5.1.25</version>
      </dependency>
  ```

- 编写实体类`Comment`

  ```
  public class Comment {
  
    private Integer id;
  
    private String content;
  
    private String author;
  
    private Integer aId;
    //省略getter/setter/toString方法
    }
  ```

##### 注解方式

- 编写mapper接口`CommentMapper`

  ```
  @Mapper
  public interface CommentMapper {
    @Select("select * from t_comment where id = #{id}")
    Comment selectById(Integer id);
  
  }
  ```

  其中@Mapper接口表示该类是一个mybatis接口文件，能够被springboot扫描并加载到容器中，可以在springboot启动类上添加MapperScan扫描某个包下的mapper文件，避免在大量的接口上添加@Mapper注解。

- 在springboot配置文件中配置数据库连接信息：

  ```
  # MySQL数据库连接配置
  spring.datasource.url=jdbc:mysql://localhost:3306/springbootdata?serverTimezone=UTC
  spring.datasource.username=root
  spring.datasource.password=123456
  spring.datasource.driver-class-name=com.mysql.jdbc.Driver
  ```

  

- 编写测试方法进行测试接口

  ````
  @RunWith(SpringRunner.class)
  @SpringBootTest
  public class SpringBootMybatisTests {
  
  
    @Autowired
    private CommentMapper commentMapper;
  
    @Test
    public void selectById() {
      Comment comment = commentMapper.selectById(1);
      System.out.println(comment);
    }
  
  }
  ````

  

- 运行结果：

  ```
  Comment{id=1, content='很全、很详细', author='luccy', aId=null}
  ```

  可以看到comment的aId字段没有值，原因是因为我们在数据库中对应的字段名为a_id，无法正确映射到当前字段上，解决办法：可以在Spring Boot全 局配置文件application.properties中添加开启驼峰命名匹配映射配置：

  ```
  #开启驼峰命名匹配映射
  mybatis.configuration.map-underscore-to-camel-case=true
  ```

  输出结果如下：

  ```
  Comment{id=1, content='很全、很详细', author='luccy', aId=1}
  ```

  此时已经能够着将字段正确映射到实体类对应字段上。

  

##### 注解方式

- 实体类：

  ```
  public class Article {
  
    private Integer id;
  
    private String title;
  
    private String content;
    //省略getter/setter/toString方法
    }
  ```

- 创建Mapper接口

  ```
  @Mapper
  public interface ArticleMapper {
    Article selectById(Integer id);
  }
  ```

  

- ArticleMapper.xml：(位置：resources/mapper文件夹下面)

  ```
  <?xml version="1.0" encoding="UTF-8" ?> 
  <!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  <mapper namespace="com.liu.springbootdemo.mapper.ArticleMapper">
    <select id="selectById" parameterType="int"  resultType="Article">
    select * from t_article where id = #{id}
    </select>
  </mapper>
  ```

  

- Springboot文件配置：

  ```
  #配置MyBatis的xml配置文件路径
  mybatis.mapper-locations=classpath:mapper/*.xml
   #配置XML映射文件中指定的实体类别名路径
  mybatis.type-aliases-package=com.liu.springbootdemo.pojo
  ```

  

- 测试

  ```
    @Autowired
    private ArticleMapper articleMapper;
  
    @Test
    public void testxmlmybatis() {
      Article article = articleMapper.selectById(1);
      System.out.println(article);
    }
  ```

  

- 输出：

  ```
  Article{id=1, title='Spring Boot基础入门', cotent='从入门到精通讲 解...'}
  ```

  

#### Springboot整合JPA

- 添加依赖

  ```
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
      </dependency>
  
  
      <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>5.1.25</version>
      </dependency>
  ```

  

- 编写实体类：@Entity、@Table、@Id、@GenetatedValue、@Column注解

  ```
  @Entity(name = "t_comment") //设置ORM实体并指定映射的表名
  public class Comment {
  
    @Id// 表明映射对应的主键id
    @GeneratedValue(strategy = GenerationType.IDENTITY)// 设置主键自增策略
    private Integer id;
  
    private String content;
  
    private String author;
  
    @Column(name = "a_id") //指定映射的表字段名
    private Integer aId;
    
    //省略getter/setter/toString方法
    }
  ```

  

- 创建Repository接口继承JpaRepository接口

  ```
  public interface CommentRepository extends JpaRepository<Comment, Integer> {
  
  }
  ```

  

- 编写单元测试进行接口方法测试

  ```
  @RunWith(SpringRunner.class)
  @SpringBootTest
  public class SpringbootJpaApplicationTests {
  
    @Autowired
    private CommentRepository commentRepository;
  
    @Test
    public void contextLoads() {
      System.out.println(commentRepository.findById(1));
    }
  
  }
  ```

  输出：

  ```
  Optional[Comment{id=1, content='很全、很详细', author='luccy', aId=1}]
  ```

  

  当springboot版本低于2.1.4时，启动可能会报错：

  ```
  ***************************
  APPLICATION FAILED TO START
  ***************************
  
  Description:
  
  Field usuarioDao in es.uc3m.tiw.Controladores.Controlador required a bean named 'entityManagerFactory' that could not be found.
  
  Action:
  
  Consider defining a bean named 'entityManagerFactory' in your configuration.
  ```

  只需要将springboot版本号修改为2.1.4及以上即可。

  

#### 整合Redis

- 添加redis依赖启动器

  ```
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
      </dependency>
  ```

  

- 编写实体类。@RedisHash指定实体类对象的Redis中的存储空间@Id、

  ```
  @RedisHash("person") //指定操作实体类对象在Redis数据库中的存储空间
  public class Person {
  
    @Id //标识实体类主键
    private String id;
  
    @Indexed //标识对应属性在Redis数据库中生成二级索引
    private String firstname;
  
    @Indexed
    private String lastname;
  
    private Address address;
    //省略getter/setter/toString方法
    
    }
  ```

  针对实体类中的注解进行说明：

  - @RedisHash("persons")：用于指定操作实体类对象在Redis数据库中的存储空间，此处表示针对 Person实体类的数据操作都存储在Redis数据库中名为persons的存储空间下。
  - @Id：用于标识实体类主键。在Redis数据库中会默认生成字符串形式的HashKey表示唯一的实体 对象id，当然也可以在数据存储时手动指定id。 
  - @Indexed：用于标识对应属性在Redis数据库中生成二级索引。使用该注解后会在Redis数据库中 生成属性对应的二级索引，索引名称就是属性名，可以方便的进行数据条件查询。

- 编写Repository接口，继承CrudRepository接口,并编写查询方法

  ```
  public interface PersonRepository extends CrudRepository<Person, String> {
  
    List<Person> findByAddress_City(String city);
  
  }
  ```

  

- Redis数据库连接配置

  ```
  spring.redis.host=127.0.0.1
  spring.redis.port=6379
  spring.redis.password=
  ```

  

- 编写单元测试进行接口方法测试

```
@Autowired
  private PersonRepository personRepository;

  @Test
  public void savePersonToRedis() {
    Person person = new Person();
    person.setId("1");
    person.setFirstname("liu");
    person.setLastname("jiao");
    Address address = new Address();
    address.setCity("成都东");
    address.setCountry("四川省");
    person.setAddress(address);
    person.setAddress(address);
    personRepository.save(person);
  }

  @Test
  public void selectPersonToRedis() {

    List<Person> citys = personRepository.findByAddress_City("成都东");
    for (Person city : citys) {
      System.out.println(city);
    }
  }
```

执行`savePersonToRedis`方法后，可以用Redis可视化工具看到数据添加到了person存储空间下，调用`selectPersonToRedis`查询结果如下：

```
Person{id='1', firstname='liu', lastname='jiao', address=Address{city='成都东', country='四川省'}}
```

至此，springboot整合Redis实现增删改查功能结束。



### Spring缓存管理

#### 默认缓存管理

  Spring框架支持透明地向应用程序添加缓存对缓存进行管理，其管理缓存的核心是将缓存应用于 操作数据的方法，从而减少操作数据的执行次数，同时不会对程序本身造成任何干扰。
Spring Boot继承了Spring框架的缓存管理功能，通过使用@EnableCaching注解开启基于注解的缓存支 持，Spring Boot就可以启动缓存管理的自动化配置。 



通过以下步骤可以开启并验证springboot默认缓存管理：

- 编写实体类：

  ```
  @Entity(name = "t_comment") //设置ORM实体并指定映射的表名
  public class Comment {
  
    @Id// 表明映射对应的主键id
    @GeneratedValue(strategy = GenerationType.IDENTITY)// 设置主键自增策略
    private Integer id;
  
    private String content;
  
    private String author;
  
    @Column(name = "a_id") //指定映射的表字段名
    private Integer aId;
    //省略getter/setter/toString方法
    
    }
  ```

  

- 编写数据库操作的Repository接口文件

  ```
  public interface CommentRepository extends JpaRepository<Comment, Integer> {
  
  }
  ```

  

- 

@EnableCaching注解：开启基于注解的缓存支持()

@Cacheable 将该方法查询结果存放在springboot默认缓存中，cacheNames属性作用：起一个缓存命名空间，对应环境唯一标识。



缓存中key：默认只有一个参数的情况下，key为方法参数值，如果没有参数或者多个参数的情况下，会使用SimpleKeyGenerate类来生成key



缓存的底层结构：ConcurrentMap



@CachePut注解



@CacheEvict注解：数据删除操作





##### springboot支持的缓存组件：

- Generic
- JCache
- EhCache2.x
- Hazelcast
- Infinispan
- Couchbase
- Redis
- Caffieie
- Simple（springboot默认支持的缓存组件）



#### 基于Redis的springboot缓存实现



#### 基于API的Redis缓存实现

RedisTemplate

缓存数据存储在redis中时默认为HEX格式存储，无法直接查看



####  自定义Redis缓存序列化机制



