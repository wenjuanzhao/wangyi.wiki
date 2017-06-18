
# vue的使用
Vuex（把vuex看做前端的数据库）的核心store的组成部分：
![](https://github.com/wenjuanzhao/wangyi/blob/master/biji/2017-06-18_140635.png)
所以每一个vuex的使用的核心 store都是由着四部分组成的  
State：可以看作具体的数据库（根据具体的项目进行设计）
Action：对前端的数据进行处理 （进入数据库之前的处理）
Mutation：将数据（经过action处理的数据）存进操作数据库的函数
Getters：读取数据库  不会对数据库进行修改
# 模块的划分
![](https://github.com/wenjuanzhao/wangyi/blob/master/biji/%E6%A8%A1%E5%9D%97fen1.png)
![](https://github.com/wenjuanzhao/wangyi/blob/master/biji/%E6%A8%A1%E5%9D%972%E5%88%862.png)
![](https://github.com/wenjuanzhao/wangyi/blob/master/biji/2017-06-18_142342.png)