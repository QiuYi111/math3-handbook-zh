---
title: 选择一个模型
---

更大的模型总是能更好地拟合手头的数据。次数为$n - 1$的多项式经过全部$n$个点，完全没有残差。但模型是用于新数据的，跟随旧数据噪声的模型对新数据的预测会很差。本节在没有新数据的情况下衡量这种误差。

## 训练误差下降

向$X$添加一列会扩大列空间，投影到更大的空间上离$\mathbf{Y}$至少不会更远。所以添加一列时，RSS 从不上升（@exr:ols-add-column），$R^2$也从不下降。平均残差平方$\frac{\operatorname{RSS}}{n}$称为训练误差，但它对判断模型大小没有多少指导意义。

@fig:ols-overfit展示了曲线$\sin(\pi x)$上的15个模拟点，这些点加入了标准差为$0.3$的噪声，并用0到9次的多项式拟合。训练误差从0次时的$0.48$降到9次时的$0.011$。9次多项式会弯曲着跟随单个数据点，而在这些点之间又远远偏离曲线。这样拟合噪声称为过拟合。

::: figure fig:ols-overfit {fig=p2-ols-overfit width=0.8}
带$y = \sin(\pi x) + 0.3z$的15个模拟点。(a) 1次、3次和9次的最小二乘多项式。(b) 训练误差$\frac{\operatorname{RSS}}{n}$和留一法误差 CV 随次数的变化。训练误差下降；CV 在3次时最小。
:::

## 调整后的决定系数

一种修正方法是把每个平方和除以其自由度。**调整后的决定系数**为
$$ \bar R^2 = 1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)} = 1 - (1 - R^2)\frac{n - 1}{n - p} . $$
分子是$s^2$，模型成立时它是$\sigma^2$的无偏估计；分母是$Y_i$的样本方差。新增一列只有降低$s^2$时才会提高$\bar R^2$。对于@fig:ols-overfit的数据，$\bar R^2$在1次时为$0.744$，在3次时为$0.937$。但它在8次时达到$0.948$，所以在这里不能防止过拟合。当模型能跟随单个数据点时，惩罚$\frac{n-1}{n-p}$太弱。

## 留一法交叉验证

直接检验模型在新数据上表现的一种方法是留出一部分数据。留出一个点，用其余$n - 1$个点拟合模型，再预测被留出的那个点。对每个点都这样做。

::: definition def:ols-loocv (留一法交叉验证)
设$\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$是用去掉观测$i$后的拟合对$Y_i$作出的预测。模型的留一法**交叉验证**误差为
$$ \operatorname{CV} = \frac1n\sum_{i=1}^n \big(Y_i - \hat y_{(i)}\big)^2 . $$
:::

::: lean def:ols-loocv
:::

每个预测误差都是诚实的：点$i$没有参与对自身的预测。梅尔文·斯通（Mervyn Stone）在1974年研究了交叉验证，既用它选择预测器，又用它评估预测器[@stone1974]。该定义要求做$n$次拟合，但对最小二乘来说，一次拟合就够了。

::: theorem thm:ols-loocv-shortcut (留一交叉验证的快捷方法)
如果每个去掉一行的设计矩阵仍具有秩$p$，那么
$$ Y_i - \hat y_{(i)} = \frac{e_i}{1 - h_{ii}} , \qquad \operatorname{CV} = \frac1n\sum_{i=1}^n \Big(\frac{e_i}{1 - h_{ii}}\Big)^2 . $$
:::

::: proof
第一个公式是@lem:ols-delete-one的第二部分。将其平方，加上$i$，再除以$n$。
:::

::: lean thm:ols-loocv-shortcut
:::

这个快捷公式展示了交叉验证如何惩罚过拟合。残差 $e_i$ 在帽子值较大的点处较小，因为拟合会跟着这些点走，而因子 $\frac{1}{1 - h_{ii}}$ 抵消了这一点。在高次多项式中，两端的帽子值趋近于 1；在 @fig:ols-overfit 中，3 次时的最大帽子值是 $0.55$，9 次时是 $0.999$。

::: algorithm alg:ols-loocv (留一法交叉验证的捷径)
输入：秩为 $p$ 的设计矩阵 $X$ 和响应 $\mathbf{y}$。输出：交叉验证误差 CV。

1. 先用 Householder QR（@alg:ols-qr）分解 $X = Q_1R$，再求解 $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$。
2. 计算残差 $e_i = y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}$ 和帽子值 $h_{ii}$，后者是 $Q_1$ 各行的长度平方。
3. 返回 $\frac1n\sum_i \big(\frac{e_i}{1 - h_{ii}}\big)^2$。
:::

在包 `examples/P2/regress` 中，`Fit` 完成前两步，拟合模型的方法 `LOOCV` 完成第三步：

```go file=examples/P2/regress/regress.go region=loocv
sum := 0.0
for i, e := range m.Resid {
    d := e / (1 - m.Hat[i]) // the error of the fit without point i
    sum += d * d
}
return sum / float64(m.N)
```

该包的测试把它与 `BruteLOOCV` 对比，后者会把模型重新拟合 $n$ 次。

::: example ex:ols-spring-cv (弹簧数据的交叉验证)
对弹簧数据，残差为 $-0.2, -0.1, 1.0, -0.9, 0.2$，帽子值为 $0.6, 0.3, 0.2, 0.3, 0.6$。逐点剔除后的预测误差为 $-0.5, -0.143, 1.25, -1.286, 0.5$ 和 $\operatorname{CV} = 0.747$。训练误差为 $\frac{1.9}{5} = 0.38$，大约只有一半大。端点的残差小，但预测误差大，因为直线会跟着这些点走。
:::

在 @fig:ols-overfit 中，CV 在 3 次时降到最小值 $0.045$，在 9 次时升到 $0.87$。它并不是一路上升：8 次时是 $0.107$，这提醒我们交叉验证本身就是一个有噪声的估计。交叉验证也用来选择岭回归的 $\lambda$，此时帽子矩阵 $X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$ 取代了 $H$。

## 重抽样

当误差不服从正态分布时，重抽样从数据中估计 $\hat{\boldsymbol{\beta}}$ 的分布。配对重抽样时，有放回地随机抽取 $n$ 行 $(X, \mathbf{y})$，重新拟合，并重复很多次；重新拟合得到的系数的散布程度可用来估计它们的标准误。残差重抽样时，保持 $X$ 不变，构造新的响应 $\hat{\mathbf{y}} + \mathbf{e}^*$，其中 $\mathbf{e}^*$ 是有放回地抽取的 $n$ 个残差。第一种方法允许方差不相等；第二种方法要求方差相等。第九章会一般地讨论重抽样。

::: pitfall pit:ols-select-then-test (选好模型之后再算的区间过短)
假设我们通过观察数据来选择模型的列。如果随后像模型事先已确定一样计算@sec:ols-inference的区间，那么这些区间会过短。因为搜索过程已经优先选择了那些系数看起来较大的列，这是由偶然性导致的。应报告模型是如何被选定的，或在未用于选择的数据上对模型进行检验。
:::

::: check chk:ols-model-choice
1. 一个模型有 $n = 40$、$p = 5$ 和 $R^2 = 0.60$。求 $\bar R^2$。
2. 一个点有残差$0.3$和杠杆值$0.9$。当该点被剔除时，其预测误差是多少？
3. 为什么CV始终至少等于训练误差 $\frac{\operatorname{RSS}}{n}$？
:::
