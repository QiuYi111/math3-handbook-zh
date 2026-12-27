---
title: 方差、标准差和矩
---

两个游戏都不需要付费参与。在第一个游戏中，一枚均匀的硬币决定你赢或输1欧元；在第二个游戏中，同样的硬币决定你赢或输1000欧元。两个游戏的期望收益均为0，但很少有人觉得它们同样吸引人。均值说明了数值在何处达到平衡，却没有说明这些数值围绕该点的分散程度。本节将衡量这种分散程度。

## 定义

一个初步的想法是用均值 $\mathbb{E}[|X - \mu|]$ 到均值 $\mu$ 的距离。绝对值在计算上较为不便。平方更简便，由此导出 @prop:variance-formula 的公式，进而得到切比雪夫不等式，以及在后续章节中的中心极限定理。

::: definition def:variance (方差与标准差)
设随机变量$X$满足$\mathbb{E}[X^2] < \infty$，且设$\mu = \mathbb{E}[X]$。$X$的**方差**是
$$ \operatorname{Var}(X) = \mathbb{E}\big[(X - \mu)^2\big] , $$
**标准差**为 $X$ 的 $\sigma = \sqrt{\operatorname{Var}(X)}$。当需要指明变量时，我们将它写作 $\sigma_X$。
:::

::: lean def:variance
:::

定义需要$\mu$，所以$X$必须可积。这由$\mathbb{E}[X^2] < \infty$得出，因为$|x| \le \frac12 (1 + x^2)$对所有$x$成立。则$(X - \mu)^2 = X^2 - 2\mu X + \mu^2$由线性性质可积。方差至少为0，因为它是平方的均值。它的单位是$X$的平方：当长度以米为单位时，方差的单位是平方米。标准差的单位是$X$，它是偏差$X - \mu$的典型大小。

::: proposition prop:variance-formula (方差的性质)
设$\mathbb{E}[X^2] < \infty$，且设$a, b \in \mathbb{R}$。则
$$ \operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2 \qquad \text{and} \qquad \operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X) . $$
特别是 $\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$，而 $aX + b$ 的标准差是 $|a| \, \sigma_X$。
:::

::: proof
设 $\mu = \mathbb{E}[X]$。由线性性质（@thm:linearity-expectation），
$$ \mathbb{E}\big[(X - \mu)^2\big] = \mathbb{E}[X^2] - 2\mu \, \mathbb{E}[X] + \mu^2 = \mathbb{E}[X^2] - \mu^2 . $$
变量$aX + b$的均值为$a\mu + b$，因此$(aX + b) - (a\mu + b) = a(X - \mu)$，且$\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$。该不等式成立，因为二者都等于方差，而方差至少为0。
:::

::: lean prop:variance-formula
:::

平移$b$会移动所有数值，但不改变分散程度。按$a$缩放会将所有距离乘以$|a|$。因此，若$\sigma_X > 0$，则标准化变量$Z = (X - \mu)/\sigma_X$的均值为0，方差为1。数值$Z$表示$X$与其均值相差多少个标准差。

## 例子

::: example ex:exp-variance-examples (方差)
1. 设指示变量$\mathbf{1}_A$满足$\mathbb{P}(A) = p$：$\mathbf{1}_A^2 = \mathbf{1}_A$，因此$\operatorname{Var}(\mathbf{1}_A) = p - p^2 = p(1 - p)$。均匀硬币给出$\frac14$，这是最大值。
2. 均匀骰子：$\mathbb{E}[X^2] = \frac{91}{6}$和$\mathbb{E}[X] = \frac72$，所以$\operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{35}{12}$和$\sigma \approx 1.71$。
3. 在$[a, b]$上均匀分布：先看$[0, 1]$，$\operatorname{Var}(U) = \frac13 - \frac14 = \frac{1}{12}$。然后$X = a + (b - a) U$在$[a, b]$上均匀分布，且$\operatorname{Var}(X) = \frac{(b - a)^2}{12}$。
4. 速率为 $\lambda$ 的指数分布：$\mathbb{E}[X^2] = \int_0^\infty x^2 \lambda e^{-\lambda x} \, dx = \frac{2}{\lambda^2}$（通过两次分部积分得到），所以$\operatorname{Var}(X) = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$。标准差等于均值 $\frac{1}{\lambda}$。
5. 前两局游戏的方差分别为 1 和 $10^6$，标准差分别为 1 和 1000 欧元。
:::

@fig:exp-variance-spread展示了三个均值为0、标准差分别为$\frac12$、1和2的密度函数。标准差较小会使质量靠近均值，较大的标准差则会使其分散开来。

::: figure fig:exp-variance-spread {fig=p1-variance-spread width=1}
三个均值为0的密度函数。（a）标准差为$\frac12$、1和2的正态密度；每个密度的标记显示为$\pm \sigma$。（b）在区间$[-\sqrt3 \, \sigma, \sqrt3 \, \sigma]$上均匀分布的密度，对应相同的$\sigma$值：标准差为$\sigma$的均匀分布的宽度为$2\sqrt3 \, \sigma$。
:::

反例：一个变量可以有均值而没有方差。设$X$在$[1, \infty)$上的密度为$2x^{-3}$。则$\mathbb{E}[X] = \int_1^\infty 2x^{-2} \, dx = 2$，但$\mathbb{E}[X^2] = \int_1^\infty 2x^{-1} \, dx = \infty$。所以$X$是可积的，而$\operatorname{Var}(X)$无定义。我们在此情形下写作$\operatorname{Var}(X) = \infty$。

## 矩

均值用到$X$，方差用到$X^2$。更高次幂衡量形状的其他特征：三次幂反映不对称性，四次幂反映尾部的轻重。

::: definition def:moment (矩)
设$k \ge 1$为整数，设$X$为随机变量，且$\mathbb{E}[|X|^k] < \infty$。$X$的$k$阶**矩**是$\mathbb{E}[X^k]$，其$k$阶中心矩是$\mathbb{E}[(X - \mathbb{E}[X])^k]$。
:::

::: lean def:moment
:::

所以，均值是一阶矩，方差是二阶中心矩。由@thm:lotus，$\mathbb{E}[X^k] = \sum_x x^k p_X(x)$对离散的$X$成立，$\mathbb{E}[X^k] = \int x^k f_X(x) \, dx$对具有密度的$X$成立。

::: proposition prop:exp-lower-moments (低阶矩的存在性)
如果$\mathbb{E}[|X|^k] < \infty$和$1 \le j \le k$，那么$\mathbb{E}[|X|^j] < \infty$。
:::

::: proof
当$|x| \le 1$时，有$|x|^j \le 1$；当$|x| > 1$时，有$|x|^j \le |x|^k$。所以$|X|^j \le 1 + |X|^k$，由单调性得$\mathbb{E}[|X|^j] \le 1 + \mathbb{E}[|X|^k] < \infty$。
:::

::: lean prop:exp-lower-moments
:::

::: example ex:exp-moments-worked (实例：均匀分布的矩)
设$U$在$[0, 1]$上服从均匀分布。则$\mathbb{E}[U^k] = \int_0^1 x^k \, dx = \frac{1}{k + 1}$。设$X = 2U - 1$，它在$[-1, 1]$上均匀分布。由对称性，其奇数阶矩为0，偶数阶矩为$\mathbb{E}[X^{2m}] = \int_{-1}^1 \frac{x^{2m}}{2} \, dx = \frac{1}{2m + 1}$。因此$\operatorname{Var}(X) = \frac13$，即$4 \cdot \frac{1}{12}$，正如@prop:variance-formula中所述，这里$a = 2$。四阶矩除以方差的平方为$\frac{1/5}{1/9} = \frac95$；对于正态分布，该比值为3（第六章），因为正态分布的尾部更重。
:::

::: pitfall pit:exp-variance-scale (方差相加)
$\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$，而不是$2 \operatorname{Var}(X)$。一般地$\operatorname{Var}(X + Y) \ne \operatorname{Var}(X) + \operatorname{Var}(Y)$：当$Y = -X$时，左边等于0。第七章将说明，独立变量的方差相加。标准差绝不能这样相加，即使对于独立变量也是如此。
:::

::: check chk:exp-variance
1. 求取值为 0 和 10、各自概率为 $\frac12$ 的变量的方差和标准差。
2. 摄氏温度C的均值为 20，标准差为 5。求以华氏度F表示时的均值和标准差，$F = \frac95 C + 32$。
3. 证明 $\operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2$。
:::
