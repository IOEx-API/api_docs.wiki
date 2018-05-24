ws_api_Reference  

## 正确建立webscoket连接的例子 ##
引入如下的js文件

```
<script src="http://cdn.bootcss.com/stomp.js/2.3.3/stomp.min.js"></script>
<script src="https://cdn.bootcss.com/sockjs-client/1.1.4/sockjs.min.js"></script>

```
建立连接时需要在header中携带您的appId和secretKey信息
```
    var headers = {
        appId: 'appid_value',
        secretKey: 'secretKey_value'
    };
    var socket = new SockJS("https://ip:port/webSocketServer");
    var stomp = Stomp.over(socket);
    stomp.connect(headers, function (frame) {...}
```
## 订阅KLine数据  /topic/sub.market.$target.$base.kline.$period ##
成功建立WebSocket API的连接之后，需要订阅数据

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 
| period | true| string | k线周期 |-  | 1min, 5min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, 1D, 1W, 1M  | 

正确订阅的例子  
```
 stomp.subscribe("/topic/sub.market.btc.eth.kline.1M", function (message) {
	var content = message.body;
 }, {});
```
订阅成功返回数据的例子 
```
{
	"code": 0,
	"timestamp": 1527040753311,
	"data": {
		"entity": {
			"state": "ok",
			"sub": "/topic/sub.market.btc.usdt.kline.1M"
		}
	}
}
```
之后每当KLine有更新的时候，client就会收到数据，如下
```
{
	"code": 0,
	"timestamp": 1527041335564,	//时间戳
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
订阅失败返回数据的例子（此处有待统一）  
```
{
	"code": 101011,
	"msg":"参数错误"
}
```
## 请求KLine数据 /app/req.market.$target.$base.kline.$period.$from.$to ##
websocket连接建立之后订阅该主题可以获取一次性的KLine数据

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 
| period | true| string | k线周期 |-  | 1min, 5min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, 1D, 1W, 1M  | 
| from | true| long | K线的开始时间 |-  | 小于当前系统时间  |
| to | true| long | K线的结束 |-  | 小于当前系统时间  |

请求KLine数据的例子
```
 stomp.subscribe("/app/req.market.eth.btc.kline.1M.1027066528452.1527066528452", function (message) {
	var content = message.body;
	console.log("请求K线数据回执：" + content);
 }, {});
```
返回数据的例子  
```
{
	"code": 0,
	"timestamp": 1527038111335,
	"data": {
		"entity": {
			"s": "ok",
			"close": [2, 1.4, 1.75],		//收盘价
			"ts": [1520035200000, 1522800000000, 1525478400000],		//时间戳
			"vol": [47942311, 27.1666, 48698.22537784],		//成交额
			"high": [1150, 1.5, 4.23],		//最高价
			"low": [1, 0.15, 0.5],				//最低价
			"open": [1, 1.11, 0.68]			//开盘价
		}
	}
}
```
## 订阅Market Depth数据 /topic/sub.market.$target.$base.depth ##

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 

正确订阅的例子  
```
 stomp.subscribe("/topic/sub.market.btc.eth.depth", function (message) {
	var content = message.body;
	console.log("请求托单数据回执：" + content);
 }, {});
```
订阅成功返回数据的例子  
```
{
	"code": 0,
	"timestamp": 1527040753311,
	"data": {
		"entity": {
			"state": "ok",
			"sub": "/topic/sub.market.btc.eth.depth"
		}
	}
}
```
之后每当depth有更新时，client会收到数据，例子
```
{
	"code": 0,
	"timestamp": 1527041476784,
	"data": {
		"entity": {
			"ask": {  //卖出单
				"1.59": 2.38,  // 卖1价：卖1量
				"2.16": 3.36,
				"2.21": 1.38
			},
			"bid": {  //买入单
				"1.0": 27.49,  // 买1价：买1量
				"1.01": 46.53,
				"1.02": 29.52
			}
		}
	}
}
```
## 请求Market Depth数据 /app/req.market.btc.eth.depth ##

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 

请求Market Depth数据的例子
```
 stomp.subscribe("/app/req.market.btc.eth.depth", function (message) {
	var content = message.body;
	console.log("请求托单数据回执：" + content);
 }, {});
```
返回数据的例子  
```
{
	"code": 0,
	"timestamp": 1527040652951,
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
## 订阅Trade Detail数据 /topic/sub.market.$target.$base.trade.detail ##

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 

正确订阅的例子  
```
 stomp.subscribe("/topic/sub.market.btc.eth.trade.detail", function (message) {
	var content = message.body;
	console.log("订阅交易详情：" + content);
 }, {});
```
订阅成功返回的数据
```
{
	"code": 0,
	"timestamp": 1527040753311,
	"data": {
		"entity": {
			"state": "ok",
			"sub": "/topic/sub.market.btc.eth.trade.detail"
		}
	}
}
```
之后每当Trade Detail有更新时，client就会收到数据，例子
```
{
	"code": 0,
	"timestamp": 1527041335565,
	"data": {
		"entities": [{
			"tradeFee": 0.9,	//交易费
			"base": "ETH",		//基准货币
			"target": "BTC",	//目标货币
			"ts": 10201010,		//时间戳
			"price": 0.8,		//价格
			"amount": 17.0		//数量
		}, {
			"tradeFee": 0.9,
			"base": "ETH",
			"target": "BTC",
			"ts": 10201010,
			"price": 0.8,
			"amount": 17.0
		}]
	}
}
```
## 请求Trade Detail数据 /app/req.market.$target.$base.trade.detail  ##
- 仅仅能获取最近300条Trade Detail数据

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 

请求Trade Detail数据的例子
```
 stomp.subscribe("/app/req.market.btc.eth.trade.detail", function (message) {
	var content = message.body;
	console.log("请求历史成交记录回执：" + content);
 }, {});

```
返回数据的例子
```
{
	"code": 0,
	"timestamp": 1527116672134,
	"data": {
		"entities": [{
			"direction": "sell",  	// sell 卖 buy 买
			"price": 265.00000000,	//价格
			"amount": 1855.00000000, //数量
			"ts": 1522174028000     //时间戳
		}, {
			"direction": "sell",
			"price": 265.00000000,
			"amount": 6890.00000000,
			"ts": 1522174028000
		}]
	}
}
```
## 请求Market Detail数据 /app/req.market.$target.$base.detail ##

| 参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围 | 
| - | :-: | -: |  - | :-: | :-: | 
| target | true| string | 目标货币名称 |-  | btc,eth,lba..  | 
| base | true| string | 基准货币名称 |-  | usdt,eth,btc  | 

请求Market Detail数据的例子
```
 stomp.subscribe("/app/req.market.btc.eth.detail", function (message) {
	var content = message.body;
	console.log("请求市场详情回执：" + content);
 }, {});
```
返回数据的例子
```
{
	"code": 0,
	"timestamp": 1527038907701,
	"data": {
		"entity": {
			"close": 5.00000000,	
			"open": 1.00000000,		
			"high": 5.00000000,		
			"low": 1.00000000,		
			"amount": 1.000000,		
			"count": 2.00000,		
			"vol": 74.00000000		
		}
	}
}
```