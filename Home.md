Welcome to the senz.analyzer.poi.poiprob wiki!

模块功能
========
提供基于`gmm`模型的poi服务
- 底层算法：gmm 的初始化，训练以及分类。
- 上层服务：根据请求的 `user_trace`(即经纬度点) 和 `user_id`，经过 [parserhub/pois/](http://api.trysenz.com/productivity/parserhub/pois/) 和 gmm 模型，推测用户当前最可能的地理位置的概率集合。

其中，`parserhub/pois/`根据用户的历史数据和当前所处位置推测出用户当前所有可能的`poi labels = [hospital, home, office, estate]`; gmm 模型接受 `poi labels`，根据输入的timestamp推测出各 `poi label`对应的概率，最终输出概率集合。


API Blueprint
========
FORMAT: 1A
HOST: http://senz-senz-analyzer-poi-poiprob.daoapp.io/

- Init GMM [/create/]: 根据输入的参数和数据库中的 config 初始化模型
- Train GMM Randomly [/trainRandomly/]: 随机训练(输入的 algo_type 和 tag 对应的)模型
- Train GMM with Sequence in Database [/train/]: 使用数据库中的数据训练模型
- Train GMM with Input Sequence [/trainWithSeq/]: 使用输入的序列训练模型
- Classify [/classify/]: 用数据库中已训练好的模型对输入 seq 进行分类
- Location Probability [/locationprob/]: 推测用户将去 poi 的可能性
- Is Alive [/isAlive/]: 测试服务器是否 Alive的接口

[More details >>>](https://github.com/petchat/senz.analyzer.poi.poiprob/wiki/API-Blueprint)


数据库说明
=========
### gmm 表
- eventLabel: string, poi的类型
- tag: string, 类似于 git branch 的概念，每次使用模型需要指定tag。详情请咨询: shixiang@petchat.io
- params: object, 储存 gmm 的模型参数
- description: string, 模型此次训练的 `commit message`
- nIter: number, gmm 的最大迭代次数，详情请参考 [sklearn GMM n_iter][1]
- nMix: number, gmm 的高斯模型的混合数量，详情请参考 [sklearn GMM n_components][1]
- covarianceType: string, gmm 的协方差类型，一般选择`full`，详情请参考 [sklearn GMM covariance_type][1]
- count: number, 该模型已接受训练的数据条数。

[1]: http://scikit-learn.org/stable/modules/generated/sklearn.mixture.GMM.html