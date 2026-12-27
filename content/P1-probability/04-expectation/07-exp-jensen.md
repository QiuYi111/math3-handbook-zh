---
title: 詹森不等式
---

方差至少为0，所以$\mathbb{E}[X^2] \ge \mathbb{E}[X]^2$（@prop:variance-formula）。取$\varphi(x) = x^2$。则不等式给出$\mathbb{E}[\varphi(X)] \ge \varphi(\mathbb{E}[X])$：平方的平均值至少等于平均值的平方。对$|x|$、对$e^x$以及每个其他凸函数也同样成立。对于只取两个值的变量，这就是凸性的定义：弦位于图像上方。本节对所有随机变量证明这一点。

## 辅助线

在开区间上的凸函数，其图像上每一点都有一条位于图像下方的直线。对可导函数，切线可以做到这一点（@prop:convex-second-derivative）。函数$|x|$在0处没有切线，但每条斜率为$cx$且满足$-1 \le c \le 1$的直线【cx】都位于其图像下方，并在0处与图像相接。我们使用弦的斜率$s(x, y) = \frac{\varphi(y) - \varphi(x)}{y - x}$，如@lem:mvt-three-chords所示。

::: lemma lem:exp-supporting-line (支撑线)
设$\varphi$在开区间$I$（@def:convex-function）上是凸函数，且$m \in I$。存在一个数$c$，使得
$$ \varphi(x) \ge \varphi(m) + c (x - m) \quad \text{for all } x \in I . $$
:::

::: proof
设$x < m < y$为$I$的点；它们存在是因为$I$是开集。由@lem:mvt-three-chords知$s(x, m) \le s(x, y) \le s(m, y)$。因此，每条斜率$s(x, m)$与$x < m$至多不超过每条斜率$s(m, y)$与$y > m$。斜率$s(x, m)$与$x < m$的集合非空且有上界，故其上确界为$c$，且对每个$y > m$有$c \le s(m, y)$。

对于$x < m$：$s(x, m) \le c$表示$\varphi(m) - \varphi(x) \le c (m - x)$，即$\varphi(x) \ge \varphi(m) + c(x - m)$。对于$y > m$：$s(m, y) \ge c$表示$\varphi(y) - \varphi(m) \ge c (y - m)$，即在$y$处的同一不等式。在$x = m$处为等式。
:::

::: lean lem:exp-supporting-line
:::

## 不等式

::: theorem thm:jensen (詹森不等式)
设$\varphi$在开区间$I$上是凸函数。设$X$是取值于$I$的可积随机变量，且$\varphi(X)$可积。则$\mathbb{E}[X] \in I$，且
$$ \varphi\big(\mathbb{E}[X]\big) \le \mathbb{E}\big[\varphi(X)\big] . $$
对于凹函数$\varphi$，不等号方向相反：$\varphi(\mathbb{E}[X]) \ge \mathbb{E}[\varphi(X)]$。
:::

::: proof
首先，$m = \mathbb{E}[X]$位于$I = (\alpha, \beta)$之中。假设$\beta$是有限的。那么$X < \beta$，因此$m \le \beta$由单调性得出。如果$m = \beta$，则$Y = \beta - X > 0$具有$\mathbb{E}[Y] = 0$。由马尔可夫不等式可知，对每个$n$都有$\mathbb{P}(Y \ge \frac1n) \le n \, \mathbb{E}[Y] = 0$，并且由概率的连续性得$\mathbb{P}(Y > 0) = 0$。这与$Y > 0$矛盾。所以$m < \beta$，同理当$\alpha$为有限时，有$m > \alpha$。

现在取$c$的@lem:exp-supporting-line作为点$m$。在每个结果中，$\varphi(X) \ge \varphi(m) + c(X - m)$。两边均可积，因此单调性与线性性质（@thm:linearity-expectation）给出
$$ \mathbb{E}[\varphi(X)] \ge \varphi(m) + c \, (\mathbb{E}[X] - m) = \varphi(m) . $$
对于凹函数$\varphi$，将其应用于凸函数$-\varphi$。
:::

::: lean thm:jensen
:::

@fig:exp-jensen展示了证明过程。在均值处的切线位于图形下方。$\varphi(X)$的均值至少等于该切线的均值，而该切线的均值就是切线在$\mathbb{E}[X]$处的值，即$\varphi(\mathbb{E}[X])$。

::: figure fig:exp-jensen {fig=p1-jensen width=0.85}
Jensen不等式适用于$\varphi(x) = e^x$和$X$在$\{0, 1, 2\}$上的情况。三个点$(x, e^x)$的均值（空点）位于图形上方，高度为$\mathbb{E}[e^X] \approx 3.70$。在均值$\mathbb{E}[X] = 1$处的图形高度为$e \approx 2.72$。在1处的支撑线是切线，且位于图形下方。
:::

## 例子

::: example ex:exp-jensen-examples (詹森不等式的推论)
1. $\varphi(x) = x^2$：$\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$，即方差至少为0。
2. $\varphi(x) = |x|$：$|\mathbb{E}[X]| \le \mathbb{E}[|X|]$，如@sec:exp-linearity所示。
3. $\varphi(x) = e^{tx}$：$e^{t \, \mathbb{E}[X]} \le \mathbb{E}[e^{tX}]$。第10章用这种形式给出尾部的指数界。
4. $\varphi(x) = \frac1x$在$(0, \infty)$上：对于$X > 0$，$\frac{1}{\mathbb{E}[X]} \le \mathbb{E}\big[\frac1X\big]$。这解释了汽车的情形@pit:exp-g-of-mean：每公里的平均时间至少等于以平均速度行驶每公里所需的时间。
:::

::: example ex:exp-am-gm (一个实例：正数的平均值)
设$a_1, \ldots, a_n > 0$，且设$X$以概率$\frac1n$取每个值$a_k$。函数$\ln$在$(0, \infty)$上是凹函数，因此凹函数的詹森不等式给出
$$ \ln\Big(\frac{a_1 + \cdots + a_n}{n}\Big) = \ln \mathbb{E}[X] \ge \mathbb{E}[\ln X] = \frac{\ln a_1 + \cdots + \ln a_n}{n} = \ln \sqrt[n]{a_1 \cdots a_n} . $$
由于$\exp$递增，算术平均值至少等于几何平均值。对于有限的$X$，这同样是@prop:jensen-finite，权重为$t_k = \frac1n$。
:::

反例：没有凸性时，不等式可能向任一方向失效。设$\varphi(x) = x^3$在$\mathbb{R}$上，它在$(-\infty, 0)$上不是凸函数。若$X = \pm 1$且概率相等，则$\varphi(\mathbb{E}[X]) = 0 = \mathbb{E}[X^3]$。若$X$以相等概率等于$-1$或$-3$，则$\varphi(\mathbb{E}[X]) = -8$和$\mathbb{E}[X^3] = -14$，因此不等式不成立。若$X$等于$1$或$3$，则不等式成立。

::: pitfall pit:exp-jensen-direction (哪一边更大？)
容易把詹森不等式的方向用反。快速检验：取$\varphi(x) = x^2$和$X = \pm 1$。则$\varphi(\mathbb{E}[X]) = 0$和$\mathbb{E}[\varphi(X)] = 1$。因此对凸函数$\varphi$，均值处的函数值是较小的一边。还要检查$\varphi$在包含$X$所有取值的一个区间上是凸的，而不仅在均值附近。
:::

::: check chk:exp-jensen
1. 用詹森不等式在$X \ge 0$的情况下比较$\mathbb{E}[\sqrt X]$与$\sqrt{\mathbb{E}[X]}$。
2. 若$X$在$\{1, 2, 3, 4\}$上均匀取值，计算$\varphi(x) = x^2$的詹森不等式两边。
3. 求@lem:exp-supporting-line在点$m = 2$和$m = -1$处对$\varphi(x) = |x|$的数$c$。在$m = 0$处，哪些数$c$成立？
:::
