# 人工智能中常见的函数

## S函数
* sigmoid函数
1. 定义： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)=\frac{1}{1+e^{-x}} " />
2. 通分： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)=\frac{e^x}{1+e^{x}} " />
3. 伪对称： <img src="https://latex.codecogs.com/gif.latex?sigmoid(x)+sigmoid(-x)=1 " />
4. 导数： <img src="https://latex.codecogs.com/gif.latex? sigmoid^{'}(x)=sigmoid(x)(1-sigmoid(x))" />

【总结】sigmoid函数优点：
* 实现简单，导数易计算；
* 值域在0和1之间，可以用作输出层，表示概率；
* 最大熵模型，受噪声数据影响较小。 

但是，缺点在于梯度饱和现象：在sigmoid函数曲线的两端，梯度接近于0，从而在层级神经网络结构中，导致训练缓慢，以及梯度消失现象。

