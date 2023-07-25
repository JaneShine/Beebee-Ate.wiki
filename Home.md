欢迎来到Beebee-Ate的wiki页面！
Welcome to the Beebee-Ate wiki!

![image](https://github.com/JaneShine/Beebee-Ate/assets/40978299/0d6390c5-760c-45f3-82a5-2efe241dea79)




# 回测引擎
回测引擎是bb-8的核心，分为交易(Trade)/策略(Strategy)/报告(Reporter)三个主模块，其回测链路为：数据/算法 --> 回测引擎 --> 数据/算法。引擎本身只处理订单与交易，以便用户通过自定义的数据与算法得到定制化的策略结果。bb-8的回测引擎最细颗粒度为单个标的，同时支持任意标的在任意形式上进行组合构造。除了使用内置的回测引擎对股票衍生品策略进行监控外，使用者也可以在private目录中撰写继承`Strategy`基类的脚本进行股票/基金等其他资产的回测，也可以继承`Reporter`基类添加符合回测策略的绩效评价指标。`Trade`基类不对公众开源。

# Backtesting Engine
The backtesting engine is the core of bb-8, divided into three main modules: Trade, Strategy, and Reporter. The backtesting flow is as follows: Data/Algorithm --> Backtesting Engine --> Data/Algorithm. The engine itself only handles orders and trades, allowing users to obtain customized strategy results through custom data and algorithms.

The bb-8 backtesting engine operates at the finest granularity of individual underlying assets and supports the construction of combinations for any underlying asset in any form. In addition to using the built-in backtesting engine for monitoring equity derivatives strategies, users can also write scripts that inherit from the `Strategy` base class in the "private" directory for backtesting other assets such as stocks and funds. Users can also inherit from the `Reporter` base class to add performance evaluation metrics that fit the backtesting strategy. The `Trade` base class is not open to the public.




