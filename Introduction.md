# 简介
Beebee-Ate(bb-8)是一个基于统一框架的回测引擎对金融资产进行策略观点验证或监控的项目，目前主要支持期权和期货的回测与监控。bb-8集数据/算法/交易/绩效为一体，其设计开发的初衷是能够轻量级地有效回答某一类与策略观点有关的问题，例如：
  * 从2023年出至今，某个策略（例如领口策略）能获得怎样的收益？
  * 在高波动的市场行情下，某个期权策略能否对宽基指数收益率起到平滑作用？

架构上，bb-8的基类支持用户新增算法接口与数据接口/自定义策略/撰写具体关心的绩效指标；服务上，bb-8内置常用场内期权定价与波动率曲面算法，另外还支持对上市时间不长的期权价格进行某个历史时序上的仿真价格模拟；交易上，bb-8模拟国内股票衍生品交易中发送订单与保证金交易的实盘情况，为用户记录并输出交易结果。

# Introduction
Beebee-Ate (bb-8) is a project based on a unified framework for backtesting and monitoring financial assets with a focus on options and futures. It integrates data, algorithms, trading, and performance analysis, aiming to efficiently address questions related to strategy perspectives in a lightweight manner. For example:

  * What returns can a specific strategy (e.g., collar strategy) generate from its inception in 2023 until now?
  * Can a certain option strategy act as a smoothing effect on the returns of broad-based indices during high-volatility market conditions?

In terms of architecture, bb-8's base class supports user additions of algorithm interfaces, data interfaces, custom strategies, and specific performance metrics. On the service side, bb-8 incorporates common on-exchange option pricing and volatility surface algorithms. Additionally, it allows simulation of historical time series for recently listed options' price behavior. Regarding trading, bb-8 simulates the real-life scenarios of sending orders and margin trading in domestic stock derivatives, recording and outputting the trading results for users.