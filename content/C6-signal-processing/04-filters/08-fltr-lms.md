---
title: 自学习的滤波器
---

维纳滤波器需要协方差，但在免提电话中，这些协方差是未知的。远端的语音$x$从扬声器发出，经过房间，作为回声进入麦克风。我们已知$x$和麦克风信号$d$。如果知道房间的冲激响应，我们就能算出回声并把它减掉。我们让一个滤波器自己学会这些参数。

## 每个样本一步

这里的数都是实数。我们将最近$L$个输入样本组成列向量$x_n = (x[n], x[n-1], \dots, x[n-L+1])^{\mathsf T}$。抽头为$h \in \mathbb{R}^L$的滤波器给出输出$h^{\mathsf T} x_n$。我们希望使$f(h) = \frac12\, \mathbb{E}\, (d[n] - h^{\mathsf T} x_n)^2$尽量小。$f$的梯度是$-\mathbb{E}\big[ (d[n] - h^{\mathsf T} x_n)\, x_n \big]$，但这个平均值我们无法计算。随机梯度下降法用一个样本@def:sgd-method代替平均值，这里就是当前样本。

::: definition def:fltr-lms (最小均方算法)
设$\mu > 0$为步长，并设$h_0 \in \mathbb{R}^L$。**最小均方算法**（简称LMS算法）对$n = 0, 1, 2, \dots$计算
$$ e[n] = d[n] - h_n^{\mathsf T} x_n , \qquad h_{n+1} = h_n + \mu\, e[n]\, x_n . $$ {#eq:fltr-lms}
:::

::: lean def:fltr-lms
:::

::: algorithm alg:fltr-lms (学习滤波器)
**输入：**输入$x$、期望信号$d$、抽头个数$L$和步长$\mu$。

1. $h \leftarrow 0$
2. 对每个时刻$n$：计算$e[n] \leftarrow d[n] - \sum_{k=0}^{L-1} h[k]\, x[n-k]$，其中当$n < k$时取$x[n - k] = 0$
3. 然后对$0 \le k < L$计算$h[k] \leftarrow h[k] + \mu\, e[n]\, x[n-k]$

**输出：**误差$e$和最终的抽头$h$。
:::

该程序是`examples/C6/filters/lms.go`。一个样本需要$2L + 1$次乘法。在电话中，输出是$e$。

## 步长可以有多大？

若$(x_n, d[n])$对不同$n$彼此独立，则分析很简洁。对实滤波器来说这并不成立，因为$x_n$和$x_{n+1}$共享$L - 1$个样本。但这一结果仍能很好地描述小步长的情况。

::: proposition prop:fltr-lms-mean (抽头的均值) {lean="none: the mean of the LMS taps needs the independence of the data from the past taps and the expectation of a recursion of random vectors, which has no short proof from Mathlib"}
设$(x_n, d[n])$（$n \ge 0$）相互独立且同分布，并具有有限的二阶矩。设$R = \mathbb{E}\, [x_n x_n^{\mathsf T}]$为正定矩阵，令$h^* = R^{-1}\, \mathbb{E}\, [d[n]\, x_n]$。对于固定的初值$h_0$，@eq:fltr-lms的抽头满足
$$ \mathbb{E}\, h_n - h^* = (I - \mu R)^n\, (h_0 - h^*) . $$ {#eq:fltr-lms-mean}
因此，对所有起始值$h_0$，$\mathbb{E}\, h_n \to h^*$当且仅当$0 < \mu < \frac{2}{\lambda_{\max}}$，其中$\lambda_{\max}$是$R$的最大特征值。
:::

由@eq:fltr-wiener，向量$h^*$就是抽头为$0, \dots, L-1$的维纳滤波器。

::: proof
把更新写成$h_{n+1} = h_n + \mu\, d[n]\, x_n - \mu\, x_n x_n^{\mathsf T} h_n$。$h_n$只依赖于下标小于$n$的那些对，所以它与$(x_n, d[n])$独立。由归纳法可得$\mathbb{E}\, \lVert h_n \rVert < \infty$，因为$\mathbb{E}\, \lVert x_n x_n^{\mathsf T} h_n \rVert \le \mathbb{E}\, \lVert x_n \rVert^2\, \mathbb{E}\, \lVert h_n \rVert$。独立变量乘积的期望等于期望的乘积（@thm:expectation-product-independent）。所以
$$ \mathbb{E}\, h_{n+1} = \mathbb{E}\, h_n + \mu R h^* - \mu R\, \mathbb{E}\, h_n , $$
这就是$\mathbb{E}\, h_{n+1} - h^* = (I - \mu R)(\mathbb{E}\, h_n - h^*)$。

对称矩阵$R$有由正交单位向量构成的特征向量基（@thm:spectral-real）。在特征值为$\lambda > 0$的特征向量方向上，误差每一步都乘以$1 - \mu\lambda$。这些幂都趋于$0$，当且仅当对每个特征值都有$\lvert 1 - \mu\lambda \rvert < 1$，即$0 < \mu\lambda < 2$。
:::

对小步长来说，最慢的方向对应最小特征值。最大特征值不超过迹，$\lambda_{\max} \le L\, \mathbb{E}\, x[n]^2$。所以$\mu < \frac{2}{L\, \mathbb{E}\, x[n]^2}$是保证均值收敛的稳妥选择，它只需要输入的功率。

## 平均值并不足够

均值可能趋于$0$，而各次取值本身却在增长。我们对白高斯输入计算均方，利用@prop:fltr-lms-mean中的独立性。$x_n$的各元素是独立的标准正态变量，因此$R = I$。设$d[n] = h^{*\mathsf T} x_n + v[n]$，其中噪声$v[n]$的均值为$0$、方差为$\sigma^2$，且与其他所有量独立。令$u_n = h_n - h^*$。则$u_{n+1} = (I - \mu\, x_n x_n^{\mathsf T}) u_n + \mu\, v[n]\, x_n$。对固定向量$u$，有$\mathbb{E}\, (x_n^{\mathsf T} u)^2 = \lVert u \rVert^2$和$\mathbb{E}\, \lVert x_n \rVert^2 (x_n^{\mathsf T} u)^2 = (L + 2) \lVert u \rVert^2$。计算第二个期望时，旋转坐标轴，使$u$沿第一条轴。然后对标准正态变量$z$使用$\mathbb{E}\, z^4 = 3$，对其余$L - 1$个分量使用$\mathbb{E}\, z^2 = 1$。合起来
$$ \mathbb{E}\, \lVert u_{n+1} \rVert^2 = \big( 1 - 2\mu + (L + 2)\, \mu^2 \big)\, \mathbb{E}\, \lVert u_n \rVert^2 + \mu^2 \sigma^2 L . $$ {#eq:fltr-lms-square}
该因子小于$1$只在$0 < \mu < \frac{2}{L + 2}$时成立。当$L = 8$时，该值为$0.2$，而@prop:fltr-lms-mean允许所有小于$2$的步长。

对于低于$\frac{2}{L+2}$的步长，均方距离趋于@eq:fltr-lms-square的不动点，
$$ \frac{\mu\, \sigma^2 L}{2 - (L + 2)\, \mu} . $$ {#eq:fltr-lms-floor}
所以有噪声时，抽头永远不会静止。小步长学得慢，最后接近$h^*$；大步长则相反。

::: pitfall pit:fltr-lms-mean (均值的收敛性)
上界$\frac{2}{\lambda_{\max}}$是关于$\mathbb{E}\, h_n$的结论。对于上述输入，若步长在$\frac{2}{L+2}$与$2$之间，一次运行中的抽头可能爆炸。应使用比$\frac{2}{L\, \mathbb{E}\, x[n]^2}$小几倍的步长。
:::

::: example ex:fltr-echo (500步消除回声)
房间的回声路径为$h^* = (0, 0, 0.5, 0, 0, -0.25, 0, 0.125)$：在第2、第5和第7个样本后各有一个反射。输入是方差为$1$的白高斯噪声，初值$h_0 = 0$，到$h^*$的距离为$0.573$。没有其他噪声时，一次运行中的距离$\lVert h_n - h^* \rVert$为

| 步骤 | $\mu = 0.02$ | $\mu = 0.1$ | $\mu = 0.4$ |
| --- | --- | --- | --- |
| 50 | $0.223$ | $0.0120$ | $2.0 \cdot 10^4$ |
| 100 | $0.0642$ | $5.6 \cdot 10^{-4}$ | $1.1 \cdot 10^9$ |
| 200 | $0.00783$ | $7.8 \cdot 10^{-8}$ | |
| 500 | $1.6 \cdot 10^{-5}$ | 低于 $10^{-15}$ | |

当$\mu = 0.02$时，误差的均值每步缩小一个因子，500步后缩小为原来的$0.98^{500} = 4.1 \cdot 10^{-5}$，距离达到$2.3 \cdot 10^{-5}$。步长$0.4$低于均值收敛的界限，但高于$0.2$，运行会爆炸。

现在第二个人对着麦克风说话。我们用标准差为$\sigma = 0.1$的噪声来模拟这个声音。由@eq:fltr-lms-floor，当$\mu = 0.02$时距离稳定在$\sqrt{0.00089} = 0.030$附近，当$\mu = 0.1$时稳定在$\sqrt{0.008} = 0.089$附近。@fig:fltr-lms中的运行结果与这些数值一致。
:::

::: figure fig:fltr-lms {fig=c6-fltr-lms width=1}
抽头到回声路径的距离，以对数刻度表示。（a）无噪声时，步长分别为$0.02$、$0.1$和$0.4$。（b）麦克风中有标准差为$0.1$的噪声时，步长分别为$0.02$和$0.1$。
:::

自学习的滤波器不需要设计。在变化的房间里，同样的步长能让抽头跟上变化。

::: check chk:fltr-lms
1. 设 $L = 1$、$x[n] = 1$ 和 $d[n] = 3$ 对所有 $n$ 成立。写出 $h_n$ 关于 $h_0 = 0$ 的表达式。对于哪些 $\mu$ 它趋近于 $3$？哪一个 $\mu$ 最快？
2. 输入变得响两倍。你需要如何改变$\mu$？
3. 为什么当输入为$x = 0$时自学习的滤波器会失效？@prop:fltr-lms-mean中的哪条假设被破坏了？
:::
