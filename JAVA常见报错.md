## Idea中可以正常运行，打包到tomcat下面后启动报错:
```
Unsupported major.minor version 52.0 (unable to load class javax.annotation.ManagedBean)

LifecycleProcessor not initialized
```
这种原因是因为52.0版本对应的是java1.8,而运行的时候JAVA运行时版本是1.8以下导致。

解决办法:
1. 查看tomcat的JDK版本`https://jingyan.baidu.com/article/eb9f7b6d4f5666869364e8f4.html`
2.修改tomcat的jdk:

windows系统里，tomcat默认是使用系统变量JAVA_HOME的jdk版本，如果需要更换，可以在配置文件手动指定。

分别在`bin\catalina.bat`和`bin\setclasspath.bat`文件，记事本打开编辑，开头的空白处加上：
```
set JAVA_HOME=D:\jdk\jdk1.8.0_31
set JRE_HOME=D:\jdk\jdk1.8.0_31\jre
```

Linux中对应的配置：
```
JAVA_HOME=/usr/local/jdk1.8.0_221
JRE_HOME=/usr/local/jdk1.8.0_221/jre
```


再次查看TOMCAT的JDK版本，版本正常后，运行起来就没错了。