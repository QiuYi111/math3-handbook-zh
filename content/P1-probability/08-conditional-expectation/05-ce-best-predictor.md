---
title: 最佳预测值
---

你必须在看到数字之前猜一个数 $Y$，并为你的误差平方支付代价。如果你没有任何其他信息，最好的猜测是常数 $c = \mathbb{E}[Y]$：@exr:exp-best-constant证明了 $\mathbb{E}[(Y - c)^2] = \operatorname{Var}(Y) + (\mathbb{E}[Y] - c)^2$，它在 $c = \mathbb{E}[Y]$处取得最小值。现在假设你先看到 $X$，并且可以让你的猜测依赖于它。你的猜测变为函数 $h$ 的形式，其中 $h(X)$ 是你选择的函数。哪一个函数能使平均成本 $\mathbb{E}[(Y - h(X))^2]$ 最小？

在每组$\{X = x\}$中，问题仍是条件概率下的经典问题：最佳常数是条件期望$g(x) = \mathbb{E}[Y \mid X = x]$。因此，最佳函数应为$g$，最佳猜测为$\mathbb{E}[Y \mid X]$。本节将证明这一点，并将其表示为一个投影。

## 定理

::: theorem thm:best-predictor (条件期望是最佳预测)
设$\mathbb{E}[Y^2] < \infty$，设$X$为离散型，或设$(X, Y)$具有联合密度，且设$g(X) = \mathbb{E}[Y \mid X]$。则$\mathbb{E}[g(X)^2] < \infty$，并且对每个函数$h$，只要$h(X)$是随机变量且$\mathbb{E}[h(X)^2] < \infty$，就有
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + \mathbb{E}\big[(g(X) - h(X))^2\big] . $$
所以$g(X)$使均方误差最小，而函数$h$只有当$h(X) = g(X)$以概率 1 成立时才能同样使误差最小。最小误差是$\mathbb{E}[(Y - g(X))^2] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$。
:::

::: proof
@thm:total-variance的证明表明了$\mathbb{E}[g(X)^2] < \infty$。设$k(x) = g(x) - h(x)$。则$\mathbb{E}[k(X)^2] < \infty$，因为$(a - b)^2 \le 2a^2 + 2b^2$，同理$\mathbb{E}[(Y - g(X))^2] < \infty$。写出$Y - h(X) = (Y - g(X)) + k(X)$并展开平方：
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + 2 \, \mathbb{E}\big[(Y - g(X)) \, k(X)\big] + \mathbb{E}\big[k(X)^2\big] . $$
还需证明中间项为 0。由柯西-施瓦茨不等式（@thm:cauchy-schwarz-expectation），$\mathbb{E}[|Y - g(X)| \, |k(X)|]$是有限的。因此在离散情况下，下面的二重级数绝对收敛，我们可以先对 $y$求和：
$$ \mathbb{E}\big[(Y - g(X)) \, k(X)\big] = \sum_x k(x) \sum_y (y - g(x)) \, p_{X,Y}(x, y) = \sum_x k(x) \, p_X(x) \big(g(x) - g(x)\big) = 0 , $$
因为 $\sum_y y \, p_{X,Y}(x, y) = g(x) \, p_X(x)$ 和 $\sum_y p_{X,Y}(x, y) = p_X(x)$。密度情形下，迭代积分的情况相同。第二项 $\mathbb{E}[k(X)^2]$ 仅在 $k(X) = 0$ 概率为 1 时为 0。最后，$\mathbb{E}[(Y - g(X))^2] = \mathbb{E}\big[\mathbb{E}[(Y - g(X))^2 \mid X]\big] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$ 由塔法则得出，且 @def:conditional-variance。
:::

::: lean thm:best-predictor
:::

## 投影的示意图

::: remark rem:ce-link-a1 (A1：条件期望作为正交投影)
线性代数给出了@thm:best-predictor的图像。考虑在一个概率空间上的随机变量$U$与$\mathbb{E}[U^2] < \infty$，当两个随机变量以概率1相等时，将其视为同一个向量。它们构成一个实向量空间$V$，并且
$$ \langle U, W \rangle = \mathbb{E}[U W] $$
（@def:inner-product-space）是$V$上的内积；长度为$\lVert U \rVert = \sqrt{\mathbb{E}[U^2]}$，而$\lVert U - W \rVert^2$是均方距离。满足$\mathbb{E}[h(X)^2] < \infty$的变量$h(X)$构成$V$的一个子空间$W_X$。@thm:best-predictor的证明表明$Y - g(X)$与$W_X$中的每个向量都正交，而$g(X)$属于$W_X$。由@def:orthogonal-projection，$\mathbb{E}[Y \mid X]$是$Y$在$W_X$上的正交投影。定理中的公式就是勾股定理（@prop:orth-pythagoras），结论是 A1 的最佳逼近定理（@thm:best-approximation）。
:::

@fig:ce-projection画出了这个图。空间$V$是无限维的，但图中只需要三个要素：向量$Y$、平面$W_X$，以及平面内的常数直线。$Y$在常数直线上的投影是$\mathbb{E}[Y]$，因为$\langle Y - c, 1 \rangle = \mathbb{E}[Y] - c$仅当$c = \mathbb{E}[Y]$时为 0。根据塔法则，先把$Y$投影到平面上、再投影到直线上，和直接把$Y$投影到直线上，得到的点相同。而@thm:total-variance就是以$Y$、$\mathbb{E}[Y \mid X]$和$\mathbb{E}[Y]$为顶点的直角三角形中的勾股定理：
$$ \lVert Y - \mathbb{E}[Y] \rVert^2 = \lVert Y - \mathbb{E}[Y \mid X] \rVert^2 + \lVert \mathbb{E}[Y \mid X] - \mathbb{E}[Y] \rVert^2 . $$

::: figure fig:ce-projection {fig=p1-projection width=0.8}
条件期望作为投影。平面包含所有$X$函数，其中直线包含常数函数。从$Y$向平面作垂线，其垂足为$\mathbb{E}[Y \mid X]$；平面内任意其他函数$h(X)$到$Y$的距离都更远。从$\mathbb{E}[Y \mid X]$向直线作垂线，其垂足为$\mathbb{E}[Y]$，这也是从$Y$向该直线作垂线的垂足。
:::

较小的子空间给出较差但更简单的预测器。函数$a + bX$构成常数与$W_X$之间的一个平面，$Y$在该平面上的投影是最佳线性预测器。其斜率为$b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$（@exr:ce-prediction），也就是 A1 第 11 章中最小二乘直线的斜率。当回归函数$g$为线性时，两个预测器一致。二元正态分布是最重要的情形。

## 二元正态分布律

设$(X, Y)$服从相关系数为$\rho$的标准二元正态分布，$|\rho| < 1$（@def:bivariate-normal），其密度为
$$ f_{X,Y}(x, y) = \frac{1}{2\pi \sqrt{1 - \rho^2}} \exp\Big( - \frac{x^2 - 2\rho x y + y^2}{2(1 - \rho^2)} \Big) . $$
在$y$中配方法：$x^2 - 2\rho x y + y^2 = (y - \rho x)^2 + (1 - \rho^2) x^2$。因此密度可分解为
$$ f_{X,Y}(x, y) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} \cdot \frac{1}{\sqrt{2\pi (1 - \rho^2)}} \exp\Big( - \frac{(y - \rho x)^2}{2(1 - \rho^2)} \Big) . $$
第二个因子是均值为 $\rho x$、方差为 $1 - \rho^2$（@def:normal-law）的正态密度函数（在 $y$ 中），其在 $y$ 上的积分等于 1。因此，第一个因子是 $f_X(x)$，第二个因子是 $f_{Y \mid X}(y \mid x)$。在给定 $X = x$ 的条件下，变量 $Y$ 服从均值为 $\rho x$、方差为 $1 - \rho^2$ 的正态分布，且
$$ \mathbb{E}[Y \mid X] = \rho X , \qquad \operatorname{Var}(Y \mid X) = 1 - \rho^2 . $$
对于具有均值$\mu_X, \mu_Y$和标准差$\sigma_X, \sigma_Y$的一般双变量正态分布对，将其应用于标准化变量：
$$ \mathbb{E}[Y \mid X = x] = \mu_Y + \rho \, \frac{\sigma_Y}{\sigma_X} (x - \mu_X) , \qquad \operatorname{Var}(Y \mid X = x) = \sigma_Y^2 (1 - \rho^2) . $$
回归函数是一条直线，且条件方差不依赖于 $x$。@fig:ce-bvn-regression 同时展示了这两个事实。

::: figure fig:ce-bvn-regression {fig=p1-bivariate-normal-regression width=1}
相关系数$\rho = 0.6$的二元正态分布的均值线。图中 800 个点，条件均值直线$y = 0.6x$（彩色）和对角线$y = x$（虚线）。在$x = 1.5$处，$Y$的条件密度是横向画出的：均值为$0.9$、标准差为$0.8$的正态分布。
:::

斜率$\rho$的绝对值小于1。一位比平均身高高2个标准差的父亲，其儿子平均只高出$2\rho$个标准差。高尔顿称这种现象为“回归到平均值”[@galton1886]。这在生物学上无需解释：它适用于任何具有$|\rho| < 1$且方差相等的配对数据，也适用于反向情况。最高的儿子，其父亲的身高平均而言比他们自己矮。

## 例：有噪声的测量值

传感器测量真实值$S$，误差$E$独立，显示为$X = S + E$。设$S$的均值为 20，标准差为 2；设$E$的均值为 0，标准差为 1；两者都服从正态分布，所以$(X, S)$服从二元正态分布。则$\mu_X = 20$，$\sigma_X^2 = 4 + 1 = 5$，$\operatorname{Cov}(X, S) = \operatorname{Var}(S) = 4$，所以$\rho \, \sigma_S / \sigma_X = \operatorname{Cov}(X, S)/\sigma_X^2 = \frac45$。真实值的最佳估计是
$$ \mathbb{E}[S \mid X = x] = 20 + \frac45 (x - 20) , $$
均方误差为$\sigma_S^2 (1 - \rho^2) = 4 \big(1 - \frac{16}{20}\big) = \frac45$。如果传感器显示为25，则最佳估计值是24，而不是25。该估计值根据真值波动范围与读数波动范围之比$\frac{4}{4 + 1}$，信任读数，并将其余部分向均值20拉回。其误差$\frac45$小于原始读数的误差1。

::: pitfall pit:ce-two-lines (两条回归线)
由$\mathbb{E}[Y \mid X = x]$对$x$得到的直线，与同一平面中由$\mathbb{E}[X \mid Y = y]$对$y$得到的直线不同。对于标准二元正态分布，前者是$y = \rho x$，后者是$x = \rho y$，即$y = x/\rho$。只有当$|\rho| = 1$时二者才相同。由$Y$预测$X$时，不要把它反过来套用由$X$预测$Y$的公式。
:::

::: check chk:ce-best-predictor
1. 在第1节的四次抛掷中，从$X$预测$Y$的最佳预测值及其均方误差。
2. 设$(X, Y)$为标准双变量正态分布，且$\rho = 0.5$。当$X = 2$时，求$Y$的最佳预测及其均方误差，并求当$Y = 2$时$X$的最佳预测。
3. 为何最佳线性预测器可能比最佳预测器更差？以@ex:ce-disc-regression所示的圆盘为例。
:::
