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

## 查询订单成交详细信息
#### GET /trade/get_detail 根据orderNo查询某笔订单的成交明细，一个订单号可能对应多笔成交记录

>请求参数：

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
---|---|---|---|---|---
orderNo | true| string | 订单号

>curl请求示例
```shell
curl -i http://ioex.mo9.com/trade/get_detail?orderNo=OTC20183453231234345345
```
> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |
| data.total| integer| 返回数据条数 | |
|orderNo | string  | 订单号
|userCode | string | 用户code
|orderType | string   | 限价或市价订单（limit/market）
|tradeType | string   | 买入还是卖出（sell/buy）
|dealPrice | number   | 成交价
|payQuantity | number| 支付量
|earnQuantity | number| 获得量
|serviceFee | number |  手续费
|payEncryptCurrencyAlias | string |支付数字货币简称(e.g : usdt)
|earnEncryptCurrencyAlias | string |获得数字货币简称(e.g : btc)
|dealTimeStamp | integer |成交时间

> 响应示例

```
{
    "code": 0,
    "message": "message",
    "data": {
        "entities": [
            {
                "orderNo": "OTC234234",
                "userCode": "u1489656816867",
                "orderType": "limit",
                "tradeType": "sell",
                "dealPrice": 100212,
                "payQuantity": 0.025656,
                "earnQuantity": 1245,
                "serviceFee": 0.0235,
                "payEncryptCurrencyAlias": "btc",
                "earnEncryptCurrencyAlias": "etc",
                "dealTimeStamp ": 135456462312
            }
        ]
    }
}

```

## 批量查询订单成交信息
#### GET /trade/search 批量查询订单成交信息

>请求参数：

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
---|---|---|---|---|---
tradePair| true| string | 交易对,格式：支付货币_获得货币，例如：btc_usdt，表示用btc买usdt
orderType| false| string | 订单类型,限价或市价 | |limit/market
tradeType| false| string | 交易类型,买或卖 | |buy/sell
pageNo| false| integer| 分页参数 | 1 
pageSize| false | integer | 分页参数|100

>curl请求示例
```shell
curl -i http://ioex.mo9.com/trade/search?tradePair=btc_usdt&orderType=limit&tradeType=buy&pageNo=1&pageSize=100
```
> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |
| data.total| integer| 返回数据条数 | |
|orderNo | string  | 订单号
|userCode | string | 用户code
|orderType | string   | 限价或市价订单（limit/market）
|tradeType | string   | 买入还是卖出（sell/buy）
|dealPrice | number   | 成交价
|payQuantity | number| 支付量
|earnQuantity | number| 获得量
|serviceFee | number |  手续费
|payEncryptCurrencyAlias | string |支付数字货币简称(e.g : usdt)
|earnEncryptCurrencyAlias | string |获得数字货币简称(e.g : btc)
|dealTimeStamp | integer |成交时间

> 响应示例

```
{
    "code": 0,
    "message": "message",
    "data": {
        "total":1,
        "entities": [
            {
                "orderNo": "OTC234234",
                "userCode": "u1489656816867",
                "orderType": "limit",
                "tradeType": "sell",
                "dealPrice": 100212,
                "payQuantity": 0.025656,
                "earnQuantity": 1245,
                "serviceFee": 0.0235,
                "payEncryptCurrencyAlias": "btc",
                "earnEncryptCurrencyAlias": "etc",
                "dealTimeStamp ": 135456462312
            }
        ]
    }
}

```