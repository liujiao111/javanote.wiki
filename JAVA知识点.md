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