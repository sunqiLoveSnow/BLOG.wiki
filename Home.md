Electronic Trading Algorighm
----------------
##Schedule-Based Strategies
### VWAP
适用条件：
1. 最小化与基准（benchmark）之间的执行差额
2. low conviction order
3. 切分大订单（被动模式）
4. 交易模式具有规律性的股票
5. 有“完成”要求

不适用条件：
1. 市场异常，成交量和以往相差很大
2. high conviction order
3. 市场震荡 high volatility
4. Short order duration
5. If concerned with paying the spread

可用金融产品：股票、listed 衍生品
参数表：
1. % of Volume，基于一天内成交量的预测
2. day or night
3. Duration（起止时间可选，默认从open-auction到close-auction，auction participation 基于历史vol的分布）
4. Urgency
### TWAP
### Arrival Price
### Close

##Volume-In-Line Strategies
###Target Percentage of Volume
###Dynamic

##Liquidity-Seeking Strategies
###NightVision
###NightOwl
###Discretionary
###Pegged
###Capiture

