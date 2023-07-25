欢迎来到Beebee-Ate的wiki页面！
Welcome to the Beebee-Ate wiki!

![image](https://github.com/JaneShine/Beebee-Ate/assets/40978299/0d6390c5-760c-45f3-82a5-2efe241dea79)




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




