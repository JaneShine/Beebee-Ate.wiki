欢迎来到Beebee-Ate的wiki页面！
Welcome to the Beebee-Ate wiki!

![image](https://github.com/JaneShine/Beebee-Ate/assets/40978299/0d6390c5-760c-45f3-82a5-2efe241dea79)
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

# 数据
在`datahub`中添加可能的数据源脚本与函数，内置`datamanager`与功能函数`set_data_all_at_once`对tushare数据的下载与使用进行支持。
# Data
In `datahub`, add possible data source scripts and functions to support downloading and using data from Tushare. This can be achieved through the built-in `datamanager`and the function `set_data_all_at_once` for Tushare data download and usage.

## 如何定义一个数据源
假设需要定义一个期权的交易所相关数据`Exchange`：

  * 定义`class Exchange(Arkanis)`，继承`Arkanis`数据基类；
  * 定义具体数据处理函数，并使用`Tatooine().accept(xxx)`存储数据结果到`Tatooine`对象中。

## How to define a data source
Assuming you need to define an exchange-related data source for options trading:

  * Define the `class Exchange(Arkanis)`, inheriting from the `Arkanis` data base class.
  * Define specific data processing functions and use the `Tatooine().accept(xxx)` method to store the data results into the `Tatooine` object.

## 如何使用一个数据源
还是上述`Exchange`数据的例子，在项目中调用已经被定义的数据源的方法是`Exchange().get_data(funcs).data`

## How to use a defined data source
In the aforementioned example of the `Exchange` data source, to call the already defined methods of the data source in the project, you would use the following syntax: `Exchange().get_data(funcs).data`.

# 算法
算法模块`algo`支持`Tatooine`对象或其他类型数据的输入，新增算法需要使用`@skywalker`装饰器以确保算法结果被输出为符合项目规范的形式。对于已经内置在项目中的算法，其正确的调用方式为: `Arkanis().force(func)`。譬如，以`calc_vanilla_option`为例，该算法使用Black-Scholes公式对香草期权进行定价。

如果你对目前内置的算法感兴趣，希望了解其更详细的阐述，可以参见<u>*附录一：算法文档*</u>

```python
tatooniePrice = Arkanis().force(calc_option_price_by_bs_model(S, K, r, T, sigma, option_type))
price = tatooniePrice.data()
```

# Algorithm
The algorithm module algo supports input from the `Tatooine` object or other types of data. To add a new algorithm, you need to use the `@skywalker` decorator to ensure that the algorithm's results are output in a format that complies with the project's specifications. For the built-in algorithms already present in the project, they can be correctly called as follows: `Arkanis().force(func)`.

For example, let's consider the `calc_vanilla_option` algorithm, which uses the Black-Scholes formula to price vanilla options.

If you are interested in the currently built-in algorithms and wish to learn more detailed explanations about them, please refer to <u>*Appendix One: Algorithm Documentation*.</u>

# 回测引擎
回测引擎是bb-8的核心，分为交易(Trade)/策略(Strategy)/报告(Reporter)三个主模块，其回测链路为：数据/算法 --> 回测引擎 --> 数据/算法。引擎本身只处理订单与交易，以便用户通过自定义的数据与算法得到定制化的策略结果。bb-8的回测引擎最细颗粒度为单个标的，同时支持任意标的在任意形式上进行组合构造。除了使用内置的回测引擎对股票衍生品策略进行监控外，使用者也可以在private目录中撰写继承`Strategy`基类的脚本进行股票/基金等其他资产的回测，也可以继承`Reporter`基类添加符合回测策略的绩效评价指标。`Trade`基类不对公众开源。

# Backtesting Engine
The backtesting engine is the core of bb-8, divided into three main modules: Trade, Strategy, and Reporter. The backtesting flow is as follows: Data/Algorithm --> Backtesting Engine --> Data/Algorithm. The engine itself only handles orders and trades, allowing users to obtain customized strategy results through custom data and algorithms.

The bb-8 backtesting engine operates at the finest granularity of individual underlying assets and supports the construction of combinations for any underlying asset in any form. In addition to using the built-in backtesting engine for monitoring equity derivatives strategies, users can also write scripts that inherit from the `Strategy` base class in the "private" directory for backtesting other assets such as stocks and funds. Users can also inherit from the `Reporter` base class to add performance evaluation metrics that fit the backtesting strategy. The `Trade` base class is not open to the public.




