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