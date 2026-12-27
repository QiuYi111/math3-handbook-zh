---
title: 用阈值去除噪声
---

平滑滤波能去除噪声，但也会把跳跃变模糊。现在我们用一个基，信号在其中只有少数大系数，而噪声均匀地分布在所有系数上。

设$y = f + \sigma z$，其中$f \in \mathbb{R}^N$是信号，$\sigma > 0$和$z_1, \dots, z_N$是独立的标准正态变量。这就是白噪声（@def:ltis-white-noise）。设$g_1, \dots, g_N$是$\mathbb{R}^N$的一组标准正交基，并设$\theta_i = \langle g_i, f \rangle$。$y$的系数为$c_i = \theta_i + \sigma w_i$，其中$w_i = \langle g_i, z \rangle$。每个$w_i$都是方差为$\sum_n g_i(n)^2 = 1$的独立正态变量之和，所以也是标准正态变量（@ex:jd-normal-sum）。

如果我们知道一个噪声很少超过的水平，就可以把低于它的值设为$0$。

::: proposition prop:sprs-largest-noise (N个正态变量中的最大值) {lean="none: the bound for the largest of N normal variables needs the Mills ratio bound for the Gaussian tail, which Mathlib does not have"}
设$N \ge 2$，设$w_1, \dots, w_N$为标准正态变量。则
$$ \mathbb{P}\Big( \max_i |w_i| > \sqrt{2 \log N} \Big) \le \frac{1}{\sqrt{\pi \log N}} . $$ {#eq:sprs-largest-noise}
:::

证明给出单个正态变量尾部的界，再把这些界相加$N$次（@exr:sprs-largest-noise）。这不需要独立性。对$N = 1024$，水平为$3.7233$，界为$0.2143$。若变量独立，概率为$0.1824$。

设$\lambda = \sigma \sqrt{2 \log N}$。**小波阈值法**对某个小波基的系数在水平$\lambda$处做软阈值处理（@def:prox-soft-thresholding）：
$$ \hat f = \sum_i S_\lambda(c_i) \, g_i , \qquad S_\lambda(c) = \operatorname{sign}(c) \max(|c| - \lambda, 0) . $$ {#eq:sprs-threshold}
由@prop:prox-soft-thresholding，这个规则在所有$u$上使$\frac12 \lVert u - c \rVert^2 + \lambda \lVert u \rVert_1$最小。

## 与“预言家”的比较

这样的规则能有多好？假设有一位“预言家”告诉我们哪些$\theta_i$满足$|\theta_i| > \sigma$。对这些指标我们保留$c_i$，每个的均方误差为$\sigma^2$。对其余指标我们取$0$，误差为$\theta_i^2$。总和为$\sum_i \min(\theta_i^2, \sigma^2)$。在看见数据之前选定的任何指标都不能使均值更小。除一个阶为$\sigma^2 \log N$的额外项外，阈值法只比它差约$2 \log N$倍。

::: theorem thm:sprs-oracle (多诺霍与约翰斯通) {lean="none: Donoho and Johnstone's oracle bound needs the risk of soft thresholding for a normal variable with Gaussian integrals, which Mathlib does not give as a short proof"}
设$N \ge 2$，$c_i = \theta_i + \sigma w_i$，其中$w_1, \dots, w_N$是标准正态变量，且$\lambda = \sigma \sqrt{2 \log N}$。则
$$ \mathbb{E} \sum_{i=1}^{N} \big( S_\lambda(c_i) - \theta_i \big)^2 \le (2 \log N + 1) \Big( \sigma^2 + \sum_{i=1}^{N} \min(\theta_i^2, \sigma^2) \Big) . $$ {#eq:sprs-oracle}
:::

::: proof
把$c$、$\theta$和$\lambda$都除以$\sigma$，可以假设$\sigma = 1$和$\lambda = \sqrt{2 \log N}$。设$w$为标准正态变量，$\theta \in \mathbb{R}$，$R(\theta) = \mathbb{E}(S_\lambda(\theta + w) - \theta)^2$。我们证明两个界。

首先，$R(\theta) \le 1 + \lambda^2$。写成$S_\lambda(\theta + w) = \theta + w - b(w)$。这里$b(w)$是把$\theta + w$在$\pm \lambda$处截断，所以$|b| \le \lambda$，且$b$是递增函数。因此$w \, (b(w) - b(0)) \ge 0$，再由$\mathbb{E} w = 0$得到$\mathbb{E}\, w b(w) \ge 0$。于是
$$ R(\theta) = \mathbb{E}(w - b(w))^2 = 1 - 2 \, \mathbb{E} \, w b(w) + \mathbb{E} \, b(w)^2 \le 1 + \lambda^2 . $$ {#eq:sprs-risk-large}

其次，$R(\theta) \le \frac1N + \theta^2$。为此我们证明
$$ (S_\lambda(\theta + w) - \theta)^2 \le \max\big( S_\lambda(w)^2, \theta^2 \big) . $$ {#eq:sprs-risk-cases}
若$S_\lambda(\theta + w) = 0$，左边为$\theta^2$。若$\theta + w > \lambda$，左边为$(w - \lambda)^2$。对于$w \ge \lambda$，这是$S_\lambda(w)^2$，而对于$w < \lambda$，我们有$0 < \lambda - w < \theta$，因此它小于$\theta^2$。情形$\theta + w < -\lambda$是对称的。还需对$\mathbb{E} S_\lambda(w)^2$进行估计。设$\varphi$为标准正态密度。对于$u \ge 0$，$\varphi(\lambda + u) = e^{-\lambda^2/2} e^{-\lambda u} \varphi(u) \le \frac1N \varphi(u)$，所以
$$ \mathbb{E} S_\lambda(w)^2 = 2 \int_0^\infty u^2 \varphi(\lambda + u) \, du \le \frac2N \int_0^\infty u^2 \varphi(u) \, du = \frac1N . $$ {#eq:sprs-risk-zero}

综合来看，$R(\theta) \le (1 + \lambda^2) \big( \frac1N + \min(\theta^2, 1) \big)$：对$|\theta| > 1$用第一个界，对$|\theta| \le 1$用第二个界。对$i$求和，就是结论，因为$1 + \lambda^2 = 2 \log N + 1$。
:::

例如，设$N = 1024$，$\sigma = 1$，并设$20$个系数为$8$，其余为$0$。原始数据的均方误差为$1024$。阈值化后的误差为$1004 \cdot 0.000021 + 20 \cdot 14.8629 = 297.3$，定理给出$14.863 \cdot 21 = 312.1$。理想（oracle）的误差为$20$。所以几乎全部误差都来自大系数：软阈值化将每个大系数向$0$移动了$\lambda$。

## 这个程序

实际中$\sigma$未知。最细层含有一半系数。对只有少数跳变的信号，这些系数几乎全是纯噪声。均值为$0$、标准差为$\sigma$的正态变量，其绝对值的中位数为$0.6745\,\sigma$。因此，该层系数的绝对值的中位数除以$0.6745$，就是$\sigma$的估计值。

::: algorithm alg:sprs-denoise (用估计的阈值做小波阈值化)
`Haar`以哈尔基的形式返回$\mathbb{R}^n$的系数。它要求$2$是 2 的幂$n$，也就是 n 次幂。第一项是常数向量的系数，不变；最细层占后半部分。

```go file=examples/C6/sparse/sparse.go region=denoise
n := len(y)
c := Haar(y)
sigma = Median(c[n/2:]) / 0.6745
level = sigma * math.Sqrt(2*math.Log(float64(n)))
for i := 1; i < n; i++ {
    c[i] = Soft(c[i], level)
}
return InverseHaar(c), sigma, level
```
:::

::: example ex:sprs-block (手工计算八个值)
设$y = (3, 5, 4, 8, 13, 11, 7, 5)$，取层数$2$。系数依次是常数项$\frac{56}{\sqrt8} = 19.80$、$\frac{20 - 36}{\sqrt8} = -5.66$，然后是$\frac{8 - 12}{2} = -2$和$\frac{24 - 12}{2} = 6$。最细层的系数是$\frac{1}{\sqrt2}(-2, -4, 2, 2) = (-1.41, -2.83, 1.41, 1.41)$。

阈值化得到$-3.66$，然后得到$0$和$4$，再得到$(0, -0.83, 0, 0)$。逆变换是
$$ \hat f = (5.71, 5.71, 5.12, 6.29, 10.29, 10.29, 6.29, 6.29) . $$
平均值$7$被保留，细微差异消失。
:::

@fig:sprs-threshold展示了该程序在更长记录上的运行情况。

::: figure fig:sprs-threshold {fig=c6-sprs-threshold width=0.95}
左：有 $1024$ 个点的信号@fig:sprs-coefficients，噪声为$\sigma = 0.5$。中：它的哈尔小波系数，以及阈值$\pm 1.85$。常数项系数和另外七个绝对值大于$8$的系数没有画出。右：结果，信号以灰色显示。
:::

程序估计的$\sigma$为$0.4966$。在检验的$1023$个系数中，它保留了$21$个。平方误差从$253.7$降到$73.5$。理想界@eq:sprs-oracle代入真实的$\sigma$，得均值$128.4$。结果是阶梯形，而信号是斜坡。

::: check chk:sprs-denoising
1. 如果除了第一个系数以外，所有系数都低于阈值，该方法返回什么？
2. 软阈值化会把一个远大于$\lambda$的系数改变多少？
3. @fig:sprs-threshold中的记录有$\lambda = 1.85$。如果把记录乘以$10$，$\lambda$会变成什么？
4. 为什么用最细层系数的标准差估计$\sigma$，不如用中位数？
:::
