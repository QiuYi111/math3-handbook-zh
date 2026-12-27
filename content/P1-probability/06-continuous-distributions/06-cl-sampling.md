---
title: 抽样
---

帮助台多久会超负荷一次？程序可以多次模拟这个帮助台。为此，它需要本章中各分布的样本。计算机会生成行为像$\operatorname{Unif}(0, 1)$的独立样本的数值，第13章将研究它的实现方法。这里我们只问一个更简单的问题：怎样把均匀分布的数值变成某个指定分布的样本？

## 反演

第三章的分位数变换回答了所有分布的问题。若$F$为一个分布函数，且$U \sim \operatorname{Unif}(0, 1)$，则$F^{-1}(U)$具有分布函数$F$（@thm:quantile-transform）。当$F$在区间$(c, d)$上连续且严格递增，左端为$F = 0$，右端为$F = 1$时，分位数函数$F^{-1}$在$(0, 1)$上的定义是$F$在$(c, d)$上的普通反函数。因此，当$F(x) = u$能通过公式求解时，该分布很容易进行抽样。

| 分布 | $F(x)$ | 样本 $F^{-1}(U)$ |
|---|---|---|
| $\operatorname{Unif}(a, b)$ | $(x - a)/(b - a)$ | $a + (b - a) U$ |
| $\operatorname{Exp}(\lambda)$ | $1 - e^{-\lambda x}$ | $-\ln(1 - U)/\lambda$ |
| $\operatorname{Cauchy}(x_0, \gamma)$ | $\frac12 + \frac1\pi \arctan\big( (x - x_0)/\gamma \big)$ | $x_0 + \gamma \tan\big( \pi (U - \frac12) \big)$ |
| $\operatorname{Beta}(\alpha, 1)$ | $x^\alpha$ | $U^{1/\alpha}$ |
| $\mathcal{N}(0, 1)$ | $\Phi(x)$ | 用程序算出的$\Phi^{-1}(U)$ |

指数分布的样本也可以写成$-\ln(U)/\lambda$，因为$1 - U$和$U$服从相同的分布（@prop:cl-uniform-facts）。这就是@ex:rv-exponential-from-uniform中的形式。柯西样本对应@prop:cl-cauchy-tangent中的灯塔，对应的角度是$\pi(U - \frac12)$。

::: example ex:cl-sample-exponential (一个例子：三次等待)
一个程序绘制均匀分布的数值$0.12$、$0.65$和$0.97$。将它们转换为$\operatorname{Exp}(2)$的样本以及标准柯西分布的样本。

用$-\ln(1 - u)/2$得到$-\ln(0.88)/2 \approx 0.064$、$-\ln(0.35)/2 \approx 0.525$和$-\ln(0.03)/2 \approx 1.753$。用$\tan(\pi(u - \frac12))$得到$\tan(-0.38\pi) \approx -2.53$、$\tan(0.15\pi) \approx 0.51$和$\tan(0.47\pi) \approx 10.58$。映射$F^{-1}$是递增的，所以样本的大小顺序与均匀数的大小顺序一致。
:::

## 用反演法抽取正态分布

对于正态分布，$\Phi^{-1}$没有公式，但程序可以用数值方法求解$\Phi(x) = u$。因为$\Phi$连续且严格递增，所以可以用二分法。先取区间$[\ell, r]$，满足$\Phi(\ell) < u < \Phi(r)$。看中点$m$，保留函数值变号的那一半区间，重复这一步。包`examples/P1/normalcdf`中的函数`Quantile`用@eq:cl-phi-erf的参考值来做这件事。

```go file=examples/P1/normalcdf/normalcdf.go region=quantile
lo, hi := -40.0, 40.0 // PhiErf(lo) < p < PhiErf(hi)
for i := 0; i < 100; i++ {
    mid := (lo + hi) / 2
    if PhiErf(mid) < p {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

二分100次后，区间长度为$80 / 2^{100}$，远低于`float64`的精度，因此结果的精度只受`PhiErf`精度的限制。例如，`Quantile(0.975)`返回$1.959963984540054$，也就是@sec:cl-normal中熟知的$1.96$。该包中的函数`Normal`把`Quantile`作用于一个均匀数。任何正态分布都可以由标准正态分布得到：$\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$，其中@thm:normal-affine。

二分法很慢，因为每个样本都要计算100次误差函数。实际的库会用更快的方法。1958年，乔治·博克斯和梅文·穆勒找到了一种方法，可以把两个独立的均匀数$U_1$和$U_2$变成两个独立的标准正态数@box1958：
$$ Z_1 = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Z_2 = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
这个想法是把@ex:cl-dart倒过来看。平方距离$R^2 = Z_1^2 + Z_2^2$应是$\operatorname{Exp}(\frac12)$，而$-2 \ln U_1$就是该分布的一个样本。点的角度应该是均匀的，$2\pi U_2$就是均匀的。要证明$Z_1$和$Z_2$相互独立且服从正态分布，需要用到第7章中联合密度的变量代换。第13章给出了证明。

## 和与其他变换

有些定律通过与其他定律的关系很容易被采样。

- $\operatorname{Gamma}(r, \lambda)$，其中$r$是整数：它是$r$个独立$\operatorname{Exp}(\lambda)$样本的和，即$-\ln(U_1 U_2 \cdots U_r)/\lambda$（第7章证明了这个和的分布）。
- $\chi^2(k)$：它是$k$个独立标准正态样本的平方和，如@fig:cl-chi-squared所示。
- 对数正态分布：$e^{\mu + \sigma Z}$，其中$Z$是标准正态样本。
- $\operatorname{Beta}(k, n + 1 - k)$：$n$个独立均匀样本中第$k$小的那个（@exr:cl-beta-order-statistics）。

对于其他分布，有一种方法叫拒绝法：先在目标密度上方取一个简单的密度，从它下面抽取点，然后只保留目标密度下方的点。卢·德沃耶（1986）收集了数百种分布的这类方法@devroye1986，第13章证明了拒绝法是正确的。

反例：如果只知道密度的形状、但不知道它前面的常数，就很难用这些方法抽样。第13章用马尔可夫链处理这类分布。

::: pitfall pit:cl-log-zero (零的对数)
许多生成器返回$[0, 1)$中的数，所以$U = 0$可能以小概率发生。此时$-\ln(U)/\lambda$是$+\infty$，程序会出错或返回错误的值。可以改用$-\ln(1 - U)/\lambda$，它在$[0, 1)$上是安全的；或者当$U = 0$时重新抽取，函数`Normal`就是这样做的。
:::

::: check chk:cl-sampling
1. 给出一个公式，把均匀数$U$变成$\operatorname{Unif}(-1, 3)$的样本；再给出一个公式，把它变成$\operatorname{Exp}(\frac12)$的样本。
2. $2x$在$[0, 1]$上的密度是$\operatorname{Beta}(2, 1)$。求一个生成它样本的公式，并求$U = 0.25$对应的样本。
3. 说明怎样用函数`Normal`抽取$\mathcal{N}(10, 9)$的样本。
:::
