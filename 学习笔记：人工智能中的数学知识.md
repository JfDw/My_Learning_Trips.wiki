# 人工智能中常见的数学知识

## S函数
* sigmoid函数(logistic function, 逻辑函数)
1. 定义： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)=\frac{1}{1+e^{-x}} " />
2. 通分： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)=\frac{e^x}{1+e^{x}} " />
3. 伪对称： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)+sigmoid(-x)=1 " />
4. 导数： <img src="https://latex.codecogs.com/gif.latex? sigmoid^{'}(x)=sigmoid(x)(1-sigmoid(x))" />

标准sigmoid函数：
![标准逻辑函数](https://upload.wikimedia.org/wikipedia/commons/8/88/Logistic-curve.svg)

* tanh函数
1. 定义：<img src="https://latex.codecogs.com/gif.latex?tanh(x)=\frac{e^x-e^{-x}}{e^x+e^{-x}} " />

其他S函数：
![其他S函数](https://upload.wikimedia.org/wikipedia/commons/6/6f/Gjl-t%28x%29.svg)


【总结】sigmoid函数优点：
* 实现简单，导数易计算；
* 值域在0和1之间，可以用作输出层，表示概率，具备部分可解释性。


但是，缺点在于:
* 梯度饱和现象：在sigmoid函数曲线的两端，梯度接近于0，从而在层级神经网络结构中，导致训练缓慢，以及梯度消失现象。
* Zigzag现象（Z字形）：sigmoid函数只有正数输出，不是zero-centered的：如果输入x是正数，则sigmoid的输出在0.5和1之间，其梯度在0和0.5之间；反之，如果输入x是负数，则梯度为负的（why？）， 这就可能导致Zigzag现象。
* 在分类任务中，sigmoid函数正逐渐被tanh函数取代作为标准的激活函数

## 熵
熵是随机变量不确定性的度量：不确定性越大，熵值越大；若随机变量退化成定值，熵值为0；均匀分布是“最不确定”的分布。 


### 熵的定义
假设离散随机变量X的概率分布为P(X)，则其熵为：<img src="https://latex.codecogs.com/gif.latex?H(P)=-\sum_{x}P(x)\log P(x)" />

### 最大熵原理
最大熵原理是统计学的一般原理。最大熵原理认为：学习概率模型时，在满足限制条件的所有可能概率模型中，熵最大的模型是最好的模型。

### 最大熵模型
最大熵模型根据最大熵原理，满足限制条件的前提下，选择最优的概率分布。最大熵模型学习算法的数学推到略去，推到结论为：**最大熵模型的学习可转化为以最大熵模型似然函数为目标函数的优化问题**，并且目标函数是凸函数，有很多工具可以保证全局最优解，如迭代尺度法、梯度下降法、牛顿迭代法等。

关于最大熵的推导过程可参考：https://zhuanlan.zhihu.com/p/29978153

