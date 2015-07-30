Welcome to the senz.analyzer.poi.poiprob wiki!

模块功能
========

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