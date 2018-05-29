## 示例
请大家按照如下格式编写文档, 若对文档格式有异议则进行沟通讨论;

## 账户API

#### GET /account/find_all_accounts  获取指定用户的账户列表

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
**GET  /account/get\_account_balance_info 查询当前用户指定账户的余额**

请求参数:

|参数名称   | 是否必须 |    数据类型    |  描述 | 取值范围 |
| ---------      | -----------:|  ----------------: |  -------| :-----------:|
| userCode |	true	  |       String        | 用户编码|  |
|accountId|  true        |       String       |账户Id||

响应数据:

|参数名称   | 是否必须 |    数据类型    | 描述        |  取值范围 |
| ---------      | -----------:|  ----------------: |  -----------:| :----------:  |
|id              |	true    |	long            | 账户 Id    |     |	
|type|   true|	string  |	账户类型	|spot：现货账户|       
|userCode |   true    |   string|用户编码 | |
|list|	false|	Array|	子账户数组||	

list字段说明:

|参数名称   | 是否必须 |    数据类型    |  描述 | 取值范围 |
| ---------      | -----------:|  ----------------: |  -------| :-----------:|
| balance    |   true	  |       string        | 账户余额|            |
|currency    |  true      |       string       |   币种    |              |
|type           | true	  |       string	  |类型      | trade: 交易余额，frozen: 冻结余额|

请求响应例子:

```
/* GET  /account/get_account_balance_info?userCode= & accountId= */
{

    "code": 0,
    "data": {
        "entity": {
            "id": 793,
            "type": "spot",
            "userCode": "22222",
            "list": [
                {
                    "currency": "BTC",
                    "type": "trade",
                    "balance": "19131.5722"
                },
                {
                    "currency": "BTC",
                    "type": "frozen",
                    "balance": "50000000"
                }
            ]
        }
    }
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
## 公共API

#### GET /currency/all_list_target  查询支持的所有交易对及精度

> 请求参数

(无)

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |
| baseCurrencyId | integer | 基准货币id | |
| baseAlias | string | 基准货币 | |
| targetCurrencies | array | 目标货币列表 | |
| targetCurrencyId | integer | 目标货币id | |
| name | string | 货币名称 | |
| alias | string | 货币别名 | |
| todayStartPrice | float | 当日起始价格 | |
| currentPrice | float | 当前最新价格 | |
| pricePrecision | integer | 价格精度位数 | |
| amountPrecision | integer | 数量精度位数 | |

> 响应示例

```
{
  "code": 0,
  "message": "ok",
  "data": {
    "entities": [
      {
        "baseCurrencyId": 1,
        "baseAlias": "BTC",
        "targetCurrencies": [
          {
            "tradePareId": 1,
            "targetCurrencyId": 2,
            "name": "以太币",
            "alias": "ETH",
            "todayStartPrice": 1.64000000,
            "currentPrice": 2.09000000,
            "pricePrecision": 8,
            "amountPrecision": 8
          },
          {
            "tradePareId": 2,
            "targetCurrencyId": 3,
            "name": "比特现金",
            "alias": "BCH",
            "todayStartPrice": 0.10000000,
            "currentPrice": 0.10000000,
            "pricePrecision": 8,
            "amountPrecision": 8
          }
        ]
      },
      {
        "baseCurrencyId": 2,
        "baseAlias": "ETH",
        "targetCurrencies": [
          {
            "tradePareId": 5,
            "targetCurrencyId": 3,
            "name": "比特现金",
            "alias": "BCH",
            "todayStartPrice": 1.50000000,
            "currentPrice": 1.50000000,
            "pricePrecision": 8,
            "amountPrecision": 8
          }
        ]
      }
    ]
  }
}
```


#### GET /currency/list  查询支持的所有币种

> 请求参数

(无)

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.entities | array | 币种的数据列表 | |

> 响应示例

```
{
  "code": 0,
  "message": "ok",
  "data": {
    "entities": [
      "BTC",
      "ETH",
      "BCH",
      "LTC"
    ]
  }
}
```


## 交易API

#### POST /order/delegate_limit 下单(限价)

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 
|tradeType | true | string | 交易类型 | | sell:卖, buy:买 |
|baseCurrency | true | string | 基准货币 | | 
|targetCurrency | true | string | 目标货币 | | 
|price | true | float | 价格 | |
|quantity | true | float | 数量 | |
|clientTime | true | timestamp | 客户端时间 | |
|requestToken | true | string | 由客户端生成的随机字符串, 用于防止重复提交, 每个requestToken只会生成一笔托单 | |

> 请求示例

```
{
    "tradeType|regexp": "sell",
    "baseCurrency": "BTC", 
    "targetCurrency": "ETH",
    "price": 1.234,
    "quantity": 0.987,
    "userCode":"428569698326544384",
    "clientTime": 1526636599230,
    "requestToken":"fasdf231cv2133df"
}
```
> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| data.orderCode | string | 订单号 | |

> 响应示例

```
{
  "code": 0,
  "message": "ok",
    "data": {
    "orderCode": "3123123123"
  }
}
```

> 错误信息响应示例

```
{
  "code" : 11150004,
  "message" : "缺少参数或参数错误"
}
{
  "code" : 11150007,
  "message" : "重复请求已处理"
}
{
  "code" : 100110000,
  "message" : "系统内部错误"
}
```

#### POST /order/cancel  委托撤销

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 
|orderCode | true | string | 订单的code | 

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |


> 响应示例

```
{
  "code" : 0,
  "message" : "ok"
}
```

#### POST /order/cancel_all  委托全部撤销

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |


> 响应示例

```
{
  "code" : 0,
  "message" : "ok"
}
```


#### GET /order/detail  查询某个订单详情

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 
|orderCode | true | string | 订单的code | 

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| orderCode | string | 订单号 | |
| createdTime | timestamp | 创建时间 | |
| baseCurrency | string | 基准货币 | |
| targetCurrency | string | 目标货币 | |
| tradeType | string | 交易类型 | sell:卖, buy:买 |
| orderPrice | float | 委托单价 | |
| orderTargetQuantity | float | 委托数量 | |
| dealTargetQuantity | float | 成交数量 | |
| dealBaseAmount | float | 成交金额 | |
| serviceFee | float | 手续费 | |
| status | string | 交易类型 | DELEGATING:托单中, DELEGATE_FAILED:托单失败, TRADING:交易中, COMPLETE:完成交易, WITHDRAW:撤销 |
| lastedDealTime | timestamp | 最后成交时间 | |
| mode | string | 交易模式 | limit:限价交易, market:市价交易 |

> 响应示例

```
{
  "code": 0,
  "message": "ok",
  "data": {
    "serviceFee": 1.00000000,
    "targetCurrency": "ETH",
    "dealTargetQuantity": 3.00000000,
    "dealBaseAmount": 633333333.00000030,
    "baseCurrency": "BTC",
    "lastedDealTime": 1526625036000,
    "mode": "limit",
    "orderTargetQuantity": 0.00000110,
    "createdTime": 1526373830000,
    "orderCode": "193807730430054400000010",
    "orderPrice": 211111111.00000010,
    "tradeType": "buy",
    "status": "DELEGATE_FAILED"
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

#### GET /order/list_current  查询当前委托

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 
|startTime | false | timestamp | 开始时间 | | 
|endTime | false | timestamp | 结束时间 | | 
|baseCurrency | false | string | 基准货币 | | 
|targetCurrency | false | string | 目标货币 | | 
|tradeType | false | string | 基准货币 | | sell:卖, buy:买 |
|pageNum | false | integer | 页数 | |
|pageSize | false | integer | 每页大小 | |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| pageNum | integer | 当前页 | |
| pageSize | integer | 每页记录条数 | |
| total | integer | 总条数 | |
| data.entities | array | 具体的数据列表 | |
| orderCode | string | 订单号 | |
| date | timestamp | 创建时间 | |
| baseCurrency | string | 基准货币 | |
| targetCurrency | string | 目标货币 | |
| tradeType | string | 交易类型 | sell:卖, buy:买 |
| orderPrice | float | 委托单价 | |
| orderTargetQuantity | float | 委托数量 | |
| dealTargetQuantity | float | 成交数量 | |
| dealBaseAmount | float | 成交金额 | |
| serviceFee | float | 手续费 | |
| status | string | 交易类型 | 10:托单中, 11:托单失败, 20:交易中, 30:完成交易, 40:撤销 |

> 响应示例

```
{
    "code": 0,
    "message": "ok",
    "data": {
        "entities": [{
            "orderCode": 1024, 
            "date": 1526625036000,
            "baseCurrency": "BTC", 
            "targetCurrency": BTC", 
            "tradeType": "sell",
            "orderPrice": 12.345, 
            "orderTargetQuantity": 0.345,
            "dealTargetQuantity": 0.23,
            "dealBaseAmount": 23.456,
            "serviceFee": 0.014, 
            "status": 30 
        }],
        "pageNum": 1,
        "pageSize": 10, 
        "total": 1 
    }
}
```


#### GET /order/list_history  查询历史委托

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围|
|--------| -------- | ---- | --- | -----| --------|
|userCode | true | string | 用户的code | | 
|startTime | false | timestamp | 开始时间 | | 
|endTime | false | timestamp | 结束时间 | | 
|baseCurrency | false | string | 基准货币 | | 
|targetCurrency | false | string | 目标货币 | | 
|tradeType | false | string | 基准货币 | | sell:卖, buy:买 |
|pageNum | false | integer | 页数 | |
|pageSize | false | integer | 每页大小 | |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data | object | 响应的数据封装字段 | |
| pageNum | integer | 当前页 | |
| pageSize | integer | 每页记录条数 | |
| total | integer | 总条数 | |
| data.entities | array | 具体的数据列表 | |
| orderCode | string | 订单号 | |
| date | timestamp | 创建时间 | |
| baseCurrency | string | 基准货币 | |
| targetCurrency | string | 目标货币 | |
| tradeType | string | 交易类型 | sell:卖, buy:买 |
| orderPrice | float | 委托单价 | |
| orderTargetQuantity | float | 委托数量 | |
| dealTargetQuantity | float | 成交数量 | |
| dealBaseAmount | float | 成交金额 | |
| serviceFee | float | 手续费 | |
| status | string | 交易类型 | 10:托单中, 11:托单失败, 20:交易中, 30:完成交易, 40:撤销 |

> 响应示例

```
{
    "code": 0,
    "message": "ok",
    "data": {
        "entities": [{
            "orderCode": 1024, 
            "date": 1526625036000,
            "baseCurrency": "BTC", 
            "targetCurrency": BTC", 
            "tradeType": "sell",
            "orderPrice": 12.345, 
            "orderTargetQuantity": 0.345,
            "dealTargetQuantity": 0.23,
            "dealBaseAmount": 23.456,
            "serviceFee": 0.014, 
            "status": 30 
        }],
        "pageNum": 1,
        "pageSize": 10, 
        "total": 1 
    }
}
```

## GET /market/depth 获取 Market Depth 数据 ##

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 |
|--------| -------- | ---- | --- | -----| -------|
| targetCurrency | true | string | 目标货币 | | BTC、ETH、LBA... | 
| baseCurrency | true | string | 基准货币 | | USDT、BTC、ETH... |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data.entity | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |

> 响应示例

```json
{
	"code": 0,
	"ts": 1527575681603,
	"data": {
		"entity": {
			"ask": { 	//卖出单
				"1.59": 2.38,	// 卖1价：卖1量
				"2.16": 3.36,
				"2.21": 1.38
			},
			"bid": {	//买入单
				"1.0": 27.49,	// 买1价：买1量
				"1.01": 46.53,
				"1.02": 29.52
			}
		}
	}
}
```

## GET /market/history/kline 获取K线数据 ##

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 |
|--------| -------- | ---- | --- | -----| -------|
| targetCurrency | true | string | 目标货币 | | BTC、ETH、LBA... | 
| baseCurrency | true | string | 基准货币 | | USDT、BTC、ETH... |
| period | true | string | K线类型 | | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year |
| size | false | integer | 数量 | 300 | [1, 1000] |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data.entity | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |
| close | float | 收盘价 | |
| open | float | 开盘价 | |
| low | float | 最低价 | |
| high | float | 最高价 | |
| vol | float | 成交量 | |
| ts | timestamp | 时间戳 | |

> 响应示例

```json
{
	"code": 0,
	"ts": 1527575681603,	//时间戳
	"data": {
		"entity": {
			"close": 10.00000000,	//收盘价
			"ts": 1527041335564,	//时间戳
			"vol": 2730.00000000,	//成交额
			"high": 80.56000000,	//最高价
			"low": 10.00000000,		//最低价
			"open": 80.56000000		//开盘价
		}
	}
}
```

## GET /market/detail/merged 获取聚合行情 ##

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 |
|--------| -------- | ---- | --- | -----| -------|
| targetCurrency | true | string | 目标货币 | | BTC、ETH、LBA... | 
| baseCurrency | true | string | 基准货币 | | USDT、BTC、ETH... |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data.entity | object | 响应的数据封装字段 | |
| open | float | 开盘价 | |
| close | float | 收盘价 | |
| high | float | 最高价 | |
| low | float | 最低价 | |
| vol | float | 交易量 | |
| ask | array | 买 | |
| bid | array | 卖 | |

> 响应示例

```json
{
  "code": 0,
  "ts": 1527575681603,
  "data": {
    "entity": {
      "open": 4321,
      "close": 1234,
      "high": 4321,
      "low": 1234,
      "vol": 123,
      "ask": [
        1000,
        100.1
      ],
      "bid": [
        2000,
        200.1
      ]
    }
  }
}
```

## GET /market/history/trade 批量获取最近的交易记录 数据 ##

> 请求参数

|参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 |
|--------| -------- | ---- | --- | -----| -------|
| targetCurrency | true | string | 目标货币 | | BTC、ETH、LBA... | 
| baseCurrency | true | string | 基准货币 | | USDT、BTC、ETH... |
| size | true | integer | 数量 | |  [1, 2000] |

> 响应数据

| 参数名称 | 数据类型 | 描述 | 取值范围 |
| ------- | -------- | --- | -------- |
| code  | integer | 请求的处理结果 | 0 或其余错误码 |
| message | string | 错误信息 | |
| data.entity | object | 响应的数据封装字段 | |
| data.entities | array | 具体的数据列表 | |

> 响应示例

```json
{
  "code": "0",
  "ts": 1527575681603,
  "data": {
      "entities": [
      {
        "amount": 100,
        "price": 100,
        "direction": "buy",
        "ts": 1527575681603
      }
    ]
  }
}
```
