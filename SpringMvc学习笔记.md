# SpringMVC



#### SpringMVC中DispatcherServlet的url-pattern拦截配置方式：

- 带后缀，比如*.do，*.action
- / 不会拦截.jsp请求
- /* 拦截所有，包括JSP





#### url-pattern配置

/  不会拦截.jsp,但是会拦截除servlet和jsp以外的静态资源，如.html,.css

为啥/会拦截静态资源

因为Tomcat容器中也有一个web.xml，项目中的web.xml和tomcat容器中的文件是继承关系，父web.xml中有一个DefaultServlet，配置了一个/的拦截，子web.xml中的/覆盖了这个web.xml、

为啥不拦截jsp？

因为父web.xml中有一个JspServlet，这个servlet拦截.jsp文件，而我们没有覆盖其配置，所以springmvc不拦截JSP



如何解决/拦截静态资源的问题？

- 静态资源配置方案一：

  ```
  <mvc:default-servlet-handler/>
  ```

  添加该标签后，会在SpringMVC上下文中定义一个DefaultServletHttpRequest对象，该对象会对进入的url请求进行过滤，如果发现是静态资源，则会把请求转给web应用服务器处理。

  该方案的局限：**静态资源只能放在webapp的根目录下（其他目录下都不行）**

- 静态资源配置方案二：

  ```
  <mvc:resources mapping="/WEB-INF/html/" location="/resource/**" />
  ```

  springmvc在发现访问/resource开头的请求时，会转发到/WEB-INF/html/目录下去查找对应的静态资源

核心三大件：

- 处理器映射器
- 处理器适配器
- 视图解析器





#### 数据输出

SpringMVC在handler方法上传入Map、Model和ModelMap参数，并向这些参数中保存数据，都可以在页面获取到数据。

- ModelAndView
- ModelMap
- Model
- Map集合



这三个有什么区别？

其实运行时的具体类型都是一样的，都是`BindingAwareModelMap`。相当于给`BindingAwareModelMap`中保存的数据都会放在请求域中。



#### 请求参数绑定

http协议传输的都是文本



日期类型，无法直接在形参中申明

```
<!--
 ⾃动注册最合适的处理器映射器，处理器适配器(调⽤handler⽅法)
 -->
 <mvc:annotation-driven conversionservice="conversionServiceBean"/>
 <!--注册⾃定义类型转换器-->
 <bean id="conversionServiceBean"
class="org.springframework.format.support.FormattingConversionServiceF
actoryBean">
 <property name="converters">
 <set>
 <bean class="com.lagou.edu.converter.DateConverter">
</bean>
 </set>
 </property>
 </bean>
```





#### SpringMVC请求处理流程：

- 



#### 拦截器

拦截器配置的拦截规则:

/**目录及其子目录所有请求

排除某个url的拦截：

```
<mvc:exclude-mapping path="/demo/**">
```



多个拦截器的执行顺序：

preHandle按照拦截器在xml中配置顺序执行，postHandle和afterCompletion是倒序执行。





#### 异常处理机制：

- 使用注解：

  ```
  @ExceptionHnaler()
  public ModelAndView handlerException(Exception e, HttpServletResponse response) {
  	//...跳转到异常页面
  }
  
  ```

  这个只会在当前controller中生效。

  

  全局生效：

  ```
  @ControllerAdvise
  public class GlobalExceptionHanlder{
  	public ModelAndView handlerException(Exception e, HttpServletResponse response) {
  	//...跳转到异常页面
  }
  }
  ```





#### SpringMVC重定向时参数传递的问题：

- 转发：url不会变，参数也不会丢失，属于一个请求

- 重定向：url会变，参数会丢失，属于两个请求



如何处理：

在接口申明`RedirectAttributes`对象，

使用

```
redirectAttributes.addFlashAttribute("name", name);
```





## 手写SpringMVC框架

- Tomcat加载web.xml
  - 前端控制器DispatchServlet加载配置文件
  - 扫描指定包下面的注解
  - IOC容器进行相应的bean初始化以及依赖注入维护
  - SpringMVC相关组件初始化：
    - 建立url和method之间的影射关系(HandlerMapper处理器映射器)
  - 等待请求进来，处理请求



javax-servlet-api的scope设置为provided,表示部署到服务器后就使用服务器自带的servlet，避免冲突。

