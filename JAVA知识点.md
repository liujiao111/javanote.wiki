## 读取POST请求输入流为Map集合
```
byte[] bytes = StreamUtils.copyToByteArray(request.getInputStream());
String requestBody = new String(bytes);
```
StreamUtils为spring框架提供的工具类。

## Linux查看外网IP
```
curl cip.cc
```

## Mysql查询结果导出到CSV文件
```
select * into outfile '/tmp/stationCount1.csv' fields terminated by ',' optionally enclosed by '"' escaped by '"'  lines terminated by '\r\n' from table;
```
导出后EXCEL打开中文乱码的解决办法：使用notepad++打开csv文件，将编码修改为UTF-8无BOM格式，保存退出后，重新用EXCEL打开即可。

## linux grep 查询日志
- 带有某个关键词的查询：grep 关键词 文件名，例如：`grep '11:16' catalina-2021-01-05.out`
- 同时满足带有多个关键词的查询：`grep '11:16' catalina-2021-01-05.out | grep 'chargingStart.body' | grep '5149013524823798'`

# Linux grep 从压缩归档的日志中过滤信息
```
gzip -dc catalina-2020-10-19.out.tar.gz | grep --binary-files=text -1 '过滤文本1' | grep '过滤文本2' --color 
```
其中`catalina-2020-10-19.out.tar.gz`就是压缩的日志文件。
`--color`表示高亮显示搜索文本。


# web开发中Response设置cookie不生效：
需要设置cookie可被访问的路径：
```
Cookie cookie = new Cookie("token", token);
cookie.setPath("/");
```
