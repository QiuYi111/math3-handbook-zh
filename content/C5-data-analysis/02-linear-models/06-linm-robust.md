---
title: 稳健回归
---

最小二乘法使每辆车的拉力与其残差成正比，因此将18英里/加仑的输入错误地改为180，会使直线大幅移动。

## 崩溃

::: definition def:linm-breakdown-point (崩溃点)
设$T$把由$n$个点组成的数据集$Z$映射到$\mathbb{R}^p$中的向量$T(Z)$。对$1 \le m \le n$中的点，设$Z_m$是把$Z$中的$m$个点替换为任意点后得到的数据集。函数$T$在$Z$处的**崩溃点**是
$$ \varepsilon^*(T, Z) = \min \Bigl\{ \frac{m}{n} : \sup_{Z_m} \lVert T(Z_m) - T(Z) \rVert = \infty \Bigr\} . $$
若$T(Z_m)$在某些$Z_m$处未定义，则上确界取为$\infty$。
:::

::: lean def:linm-breakdown-point
:::

在回归中，一个点是一对$(x_i, y_i)$。

::: theorem thm:linm-breakdown (最小二乘与中位数的崩溃) {lean="none: this library has the breakdown point of least squares, but not that of the median"}
1. 设$X$的秩为$p$，且包含全为1的列。最小二乘估计量在每个数据集上都有$\varepsilon^* = 1/n$。若把$y_i$换成$y_i + t$，$\hat\beta$就改变$t\,(X^{\mathsf T} X)^{-1} x_i$。
2. $n$个数的样本中位数在每个数据集上都有$\varepsilon^* = \lceil n/2 \rceil / n$。
:::

::: proof
1. 估计量$\hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y$关于$y$是线性的；而$y + t e_i$给$X^{\mathsf T} y$加上$t x_i$。行向量$x_i$的截距项为1，所以变化量$t (X^{\mathsf T} X)^{-1} x_i$是$t$乘以一个固定的非零向量。只要替换一个点就够了。
2. @exr:linm-breakdown-median要求给出证明：数一数中位数两侧各有几个点。
:::

对于汽车，第一辆车雪佛兰Chevelle Malibu的燃油经济性被打成162，这使@eq:linm-line的斜率移动0.30。我们想要一个更接近中位数的拟合，同时保留均值的大部分效率。

## Huber损失

P. J. Huber于1964年提出了一种损失函数，它对小残差是二次的，对大残差是线性的[@huber1964]。

::: definition def:linm-huber (Huber 损失)
设$c > 0$。截断值为$c$的**Huber损失**是
$$ \rho_c(r) = \begin{cases} \frac12 r^2 , & \lvert r \rvert \le c , \\ c \lvert r \rvert - \frac12 c^2 , & \lvert r \rvert > c . \end{cases} $$ {#eq:linm-huber}
它的导数是 $\psi_c(r) = \max(-c, \min(c, r))$。
:::

::: lean def:linm-huber
:::

@fig:linm-huber将其与平方损失和绝对损失进行比较。

::: figure fig:linm-huber {fig=c5-linm-huber width=0.85}
残差$r$的三种损失：平方损失$r^2/2$，绝对损失$\lvert r \rvert$（虚线），以及带$c = 1$的 Huber 损失$\rho_1$。在$\pm 1$处的两条虚线之间，Huber 损失沿抛物线变化；在虚线外，它是一条直线，与绝对损失平行，位于其下方半个单位。
:::

::: proposition prop:linm-huber-convex (Huber损失是凸函数)
函数$\rho_c$是凸函数，且连续可微。它的导数$\psi_c$非减，并且以$c$为界。对任意$X$和$y$，函数$F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$是凸函数，且$\beta$最小化$F$当且仅当
$$ \sum_{i=1}^{n} \psi_c(y_i - x_i^{\mathsf T} \beta)\, x_i = 0 . $$ {#eq:linm-huber-equations}
:::

::: lean prop:linm-huber-convex
:::

@exr:linm-huber-convex要求证明。

::: definition def:linm-m-estimator (M-估计量)
设$\rho : \mathbb{R} \to [0, \infty)$为偶函数，满足$\rho(0) = 0$，且在$[0, \infty)$上非减；设$s > 0$为尺度。$\beta$的**M-估计量**是$\sum_i \rho\bigl( (y_i - x_i^{\mathsf T} \beta)/s \bigr)$的最小值点。
:::

::: lean def:linm-m-estimator
:::

损失函数$r^2/2$对应最小二乘法，$\lvert r \rvert$对应最小绝对偏差，$\rho_k$对应Huber估计量。M表示最大似然型，因为当误差密度为$f$时，$\rho = -\log f$给出最大似然估计量。

尺度$s$本身不应被异常值拉偏，所以我们取最小二乘残差的$s = 1.4826 \cdot \operatorname{MAD}$（@def:desc-mad）。由于$\rho_k(r/s) = \rho_{ks}(r)/s^2$，我们改用$\rho_c$和$c = ks$，并使用通常的$k = 1.345$。对正态误差和位置参数，Huber估计量相对于均值的渐近相对效率为
$$ \frac{(2\Phi(k) - 1)^2}{2\Phi(k) - 1 - 2k\varphi(k) + 2k^2 (1 - \Phi(k))} , $$
对标准正态变量$Z$，它等于$(E\, \psi_k'(Z))^2 / E\, \psi_k(Z)^2$。当$k = 1.345$时，它为0.950。

## 迭代加权最小二乘法

记$w(r) = \psi_c(r)/r = \min(1, c/\lvert r \rvert)$，其中$w(0) = 1$。那么@eq:linm-huber-equations可写成$\sum_i w(r_i)\, r_i\, x_i = 0$，这正是权重依赖于$\beta$的加权最小二乘的正规方程。

::: definition def:linm-irls (迭代加权最小二乘法)
设$\rho$为损失函数，其导数为$\psi$，并设$w(r) = \psi(r)/r$通过连续性延拓到$r = 0$上时为正。从$\beta^0$开始，例如取最小二乘拟合。**迭代加权最小二乘**（IRLS）对$t = 0, 1, \ldots$重复以下操作：计算残差$r_i^t = y_i - x_i^{\mathsf T} \beta^t$和权重$w_i = w(r_i^t)$，再令$\beta^{t+1}$最小化$\sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$。
:::

::: lean def:linm-irls
:::

不动点满足$\sum_i \psi(r_i)\, x_i = 0$，因此对Huber损失，由@prop:linm-huber-convex可知，它最小化$F$。

::: theorem thm:linm-irls-descent (IRLS降低Huber目标函数)
设$X$的秩为$p$，设$F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$，再设$\beta^{t+1}$是从$\beta^t$出发、取$w(r) = \min(1, c/\lvert r \rvert)$时IRLS的一步。则$F(\beta^{t+1}) \le F(\beta^t)$，且等号仅在$\beta^{t+1} = \beta^t$时成立。
:::

::: proof
设$g(u) = \rho_c(\sqrt{u})$，其中$u \ge 0$。其导数在$[0, c^2]$上为$1/2$，在$(c^2, \infty)$上为$c/(2\sqrt{u})$；该导数连续且非增，因此$g$是凹函数，位于其切线下方：$g(u) \le g(u_0) + g'(u_0)(u - u_0)$。代入$u = r^2$、$u_0 = r_0^2$和$g'(r_0^2) = \frac12 w(r_0)$，即得
$$ \rho_c(r) \le \rho_c(r_0) + \tfrac12 w(r_0) (r^2 - r_0^2) \qquad \text{for all } r , $$ {#eq:linm-majorizer}
等号仅在$r = r_0$时成立。

令$r_0 = r_i^t$，$r = y_i - x_i^{\mathsf T} \beta$，并对$i$求和。右侧之和是函数$G(\beta)$，在$F \le G$处处处满足$F(\beta^t) = G(\beta^t)$。除去常数项，$G(\beta)$就是$\frac12 \sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$，所以$\beta^{t+1}$最小化$G$。于是
$$ F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t) . $$
由于所有$w_i > 0$，且$X$的秩为$p$，所以$G$严格凸，$\beta^{t+1}$是它唯一的最小值点。若$F(\beta^{t+1}) = F(\beta^t)$，则$G(\beta^t) = G(\beta^{t+1})$，所以$\beta^t$也最小化$G$，于是$\beta^t = \beta^{t+1}$。
:::

::: lean thm:linm-irls-descent
:::

函数$G$是$F$的二次上界函数，@exr:linm-irls-general把证明推广到任何$g$为凹函数的损失。

::: algorithm alg:linm-irls (用IRLS拟合Huber回归)
**输入：** 秩为$p$的$X$，$y$，截断值$k$（默认为1.345），一个容差和最多步数。

1. 用最小二乘法拟合$\beta$（@alg:linm-qr-fit），令$s$为残差的MAD的$1.4826$倍。设$c = ks$。
2. 计算 $r_i = y_i - x_i^{\mathsf T} \beta$ 和 $w_i = \min(1, c/\lvert r_i \rvert)$。
3. 将$X$和$y_i$的第$i$行乘以$\sqrt{w_i}$，再用@alg:linm-qr-fit在缩放后的数据上拟合$\beta$。
4. 如果$F(\beta)$的下降量小于容差乘以其原值，就停止。否则转到第2步。

**输出：** $\beta$、权重以及$F$的值。每一步需要一次QR分解。
:::

```go file=examples/C5/linmodel/linmodel.go region=irls-step
f := X.MulVec(beta)
Xw, yw := mat.New(n, p), make([]float64, n)
for i := 0; i < n; i++ {
    w := 1.0
    if r := math.Abs(y[i] - f[i]); r > c {
        w = c / r // the weight psi(r)/r of the quadratic majorizer
    }
    sw := math.Sqrt(w)
    for j := 0; j < p; j++ {
        Xw.Set(i, j, sw*X.At(i, j))
    }
    yw[i] = sw * y[i]
}
beta = FitQR(Xw, yw).Beta
```

## 两个例子

第一组数据@fig:linm-robust由固定种子为2026的线性同余生成器模拟生成。它们包括35个接近直线$y = 2 + 0.5x$的点，其中$x$在$[0, 10]$上均匀分布，误差服从标准差为0.5的正态分布；此外还有五个靠近$y = 0$的异常值，位于$x = 7.5, 8, 8.5, 9, 9.5$。

::: figure fig:linm-robust {fig=c5-linm-robust width=0.85}
模拟数据：35个靠近直线$y = 2 + 0.5x$的点（灰色）和五个靠近$y = 0$的异常值（空心）。最小二乘直线$2.43 + 0.283\, x$（虚线）被异常值拉低，在右侧低于大多数灰色点。Huber直线$1.90 + 0.470\, x$（强调色）则与灰色点保持一致。
:::

最小二乘残差给出$s = 1.051$和$c = 1.413$。IRLS经过7步达到Huber直线，目标函数值从51.622降至43.303、42.985和42.983，这是前三步的值。五个异常值最终的权重在0.21到0.25之间，全部35个正常点的权重保持为1。

对汽车重量与燃油经济性的数据，$c = 4.908$，IRLS在9步内给出$45.016 - 7.354\, x$，而最小二乘法给出$46.217 - 7.647\, x$。正如Cook距离所预测的，变化很小。在88辆IRLS权重$w_i$低于1的汽车中，有12辆的权重低于0.5，最低的是马自达GLC，为0.287，以及大众Dasher柴油车，为0.316。

## 最小截尾平方

Huber估计量不能限制远离其他数据的行$x_i$的拉力，因此在回归中其崩溃点仍为$1/n$。最小截尾平方 [@rousseeuw1984] 最小化$h$个最小平方残差之和，其中$h$接近$n/2$，能抵抗一半的数据的异常。其目标函数不是凸的。

::: check chk:linm-robust
1. 计算 $\rho_2(1)$、$\rho_2(5)$ 和 $\psi_2(5)$。
2. 为何尺度$s$必须来自MAD，而不是最小二乘残差的标准差？
3. 在使用 Huber 损失的 IRLS 中，哪些点的权重为 1？
:::
