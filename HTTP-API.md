## 示例
请大家按照如下格式编写文档, 若对文档格式有异议则进行沟通讨论;

## 账户API

#### GET /account/find_accounts  获取指定用户的账户列表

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