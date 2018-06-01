﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿  ﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿
## 签名策略
[API 签名认证](https://github.com/IOEx-API/api_docs/wiki/sign-api)

## 合法请求结构
基于安全考虑，所有API 请求都必须进行签名运算。一个合法的请求由以下几部分组成:  

-  请求地址 :  [https://api.ioex.com] 后面跟上请求的API地址。例：/account/find_accounts 
-  API 访问密钥（Secret-Key）:  您申请的 APIKEY 中的secretKey
-  API 用户访问key（App-Id）：您申请的 APIKEY 中的appId
-  时间戳（Timestamp）：UTC时间-毫秒级时间戳 (例: 1527836590520)
-  签名方法（Signature-Method）：用户计算签名的基于加密哈希函数和共享密钥的消息认证协议，使用HmacSHA1
-  请求参数：API 接口提供的可选参数或必选参数
-  签名（Signature）: 按照一定规则签名计算得到的值，确保签名有效和未被篡改。  

## 签名运算  
 计算签名所需的步骤  

1  规范要计算签名的请求参数
因为使用 HMAC 进行签名计算时，使用不同内容计算得到的结果会完全不同。所以在进行签名计算前，请先对请求进行规范化处理。

> GET请求  

访问地址:  https://api.ioex.com?name=Bob&id=1001&address=beijing  

对所有请求参数进行签名运算，并且ASCII码的顺序对参数key升序排列  

例：  
下面请求参数进行规范处理  
处理前：  

```
name=Bob&id=1001&address=beijing
```
处理后：  

```
address=beijing&id=1001&name=Bob
```
>  POST请求  

对整个body中整个json进行签名运算 

例：  
处理前  

```
{
"name":"Bob",
 "id":1001
 "address":beijing
}
```
处理后：

```
body=jsonstr
```
2 规范要计算签名的请求头参数  

|Key | 是否必须 | 描述 | 默认值 | 取值范围|
|--------| -------- | --- | -----| --------|
|App-Id| true | 用户访问key | |
|timestamp| true | 时间戳 | |毫秒级时间戳
|Signature-Method| true | 签名方法 |HmacSHA1 |暂不可更改
|Secret-Key| true | 访问密钥 | |

请求中的请求头需要进行 key0=vaule0&key1=value2 格式进行规范。

约定如下顺序  ：

```
App-Id
Timestamp
Signature-Method
Secret-Key
```  

eg:  

App-Id=1234567&Timestamp=2018-05-20T13:14:00Z&Signature-Method=HmacSHA1&Secret-Key=xxxxxxx

3 规范所需要进行签名的最终数据
将请求头和请求参数进行组装
>GET请求

App-Id=1234567&Timestamp=2018-05-20T13:14:00Z&Signature-Method=HmacSHA1&Secret-Key=xxxxxxx&address=beijing&id=1001&name=Bob

> POST请求

App-Id=1234567&Timestamp=2018-05-20T13:14:00Z&Signature-Method=HmacSHA1&Secret-Key=xxxxxxx&body=jsonstr

4 将需要签名的数据进行签名运算  

*  要进行签名计算的字符串（第3步中得到的结果）
*  要进行签名的密钥（Secret-Key）  
*  得到签名计算结果并进行 Base64编码

5 得到的签名计算结果  

签名计结果作为请求参数放到API请求头字段（Signature）中

6 发送API请求  

例 :

#### 账户API

##### GET /account/find_all_all_accounts 获取指定用户的账户列表  
> 请求头  

|参数名称 | 是否必须 | 描述 | 默认值 | 取值范围|
|--------| -------- | --- | -----| --------|
|appId| true | 用户访问key | |
|timestamp| true | 时间戳 | |
|signatureMethod| true | 签名方法 | |
|secretKey| true | 访问密钥 | |
|signature| true | 签名计算结果 | |
> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |

> 响应示例

```
{
  "code" : 0,
  "message" : "",
  "data" : {
    "entities" : [
      {
        "accountId" : 1,
        "userCode" : "asdasda123"
      },
      {
        "accountId" : 2,
        "userCode" : "aaaaaaa"
      },
    ]
  }
}
```

> 错误信息响应示例

```
{
  "code" : 100110000,
  "message" : "系统内部错误"
}
```
































































