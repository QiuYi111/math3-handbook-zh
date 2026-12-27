---
title: 斯坦因现象
---

设$X$具有分布$N(\theta, \mathbf{1}_d)$，其中$\theta \in \mathbb{R}^d$，损失为总平方误差$\lvert a - \theta \rvert^2 = \sum_i (a_i - \theta_i)^2$。规则$X$的风险为$d$。1956年，查尔斯·斯坦证明了在$d \ge 3$时该规则不可容许 [@stein1956a]。后来，他和威拉德·詹姆斯（Willard James）给出了更好规则的公式。我们用斯坦的一个恒等式 [@stein1981] 来证明他们的定理。

## 施泰因恒等式

对$d = 1$，该恒等式就是一次分部积分：$\varphi_0'(x) = -x \, \varphi_0(x)$，所以$\int x \, g(x) \, \varphi_0(x) \, dx = \int g'(x) \, \varphi_0(x) \, dx$。我们需要在$\mathbb{R}^d$中某一点处不光滑的函数，所以前提条件很重要。

::: lemma lem:dcsn-stein-identity (施泰因恒等式) {lean="none: Mathlib has integration by parts, but not this identity for the normal law"}
设$X$具有分布$N(\theta, \mathbf{1}_d)$，且设$g \colon \mathbb{R}^d \to \mathbb{R}^d$可测。对每个$i = 1, \ldots, d$，假设：

1. 在几乎每条平行于$i$轴的直线上，$g_i$在每个有界区间上绝对连续；
2. $\partial_i g_i(X)$和$(X_i - \theta_i) \, g_i(X)$都是可积的。

则，记散度$\operatorname{div} g = \sum_i \partial_i g_i$，有
$$ E_\theta \langle X - \theta, g(X) \rangle = E_\theta \operatorname{div} g(X) . $$ {#eq:dcsn-stein-identity}
如果再加上$E_\theta \lvert g(X) \rvert^2 < \infty$，那么2的第二部分自动成立，并且
$$ E_\theta \lvert X + g(X) - \theta \rvert^2 = d + E_\theta \big( 2 \operatorname{div} g(X) + \lvert g(X) \rvert^2 \big) . $$ {#eq:dcsn-stein-risk}
:::

::: proof
由1可知，在$\mathbb{R}^d$中的几乎每一个点处，偏导数$\partial_i g_i$存在。

*一条直线。* 设$h \colon \mathbb{R} \to \mathbb{R}$在每个有界区间上绝对连续，设$s \in \mathbb{R}$和$w(t) = \varphi_0(t - s)$，且设$h' w$和$(t - s) h w$在$\mathbb{R}$上可积。则$hw$在有界区间上绝对连续，其导数为$h' w - (t - s) h w$。因此，对于$a < b$，由@thm:ldiff-ftc可得。
$$ h(b) w(b) - h(a) w(a) = \int_a^b \big( h'(t) - (t - s) h(t) \big) w(t) \, dt . $$ {#eq:dcsn-one-line}
对于$b \to \infty$右边收敛，所以$h(b) w(b)$有极限。如果极限不是$0$，那么对于所有很大的$t$，$\lvert (t - s) h(t) w(t) \rvert$都将大于某个正数，从而不可积。因此极限是$0$。同理可得，对$a \to -\infty$有$h(a) w(a) \to 0$。故得$\int h' w = \int (t - s) h w$。

*所有直线。* 固定$i$。$X$的密度是$\varphi_0(x_k - \theta_k)$的乘积。由条件2及菲比尼定理（@thm:fub-fubini），在几乎每条平行于第$i$轴的直线上，函数$h(t) = g_i(x_1, \ldots, t, \ldots, x_d)$满足第一步的条件，其中$s = \theta_i$。因此，该直线上的两个积分相等。对其他坐标积分，得到$E_\theta (X_i - \theta_i) g_i(X) = E_\theta \, \partial_i g_i(X)$，再对$i$求和。

*风险。* 如果$E_\theta \lvert g(X) \rvert^2 < \infty$，那么$(X_i - \theta_i) g_i(X)$是两个具有有限二阶矩的变量的乘积，因此可积。展开$\lvert (X - \theta) + g(X) \rvert^2$，并对中间项使用@eq:dcsn-stein-identity。
:::

**斯坦因恒等式**的条件2不能简化为$\partial_i g_i(X)$的可积性。对于$d = 2$和$g(x) = (c(x_2), 0)$，其散度是$0$。如果$c(X_2)$不可积，例如$c(x_2) = e^{x_2^2}$，那么@eq:dcsn-stein-identity的左边就没有意义。

@eq:dcsn-stein-risk的右边是$d + 2 \operatorname{div} g(X) + \lvert g(X) \rvert^2$的平均值，其中不含$\theta$。因此，数据给出了该规则风险的无偏估计。

## 詹姆斯与斯坦因定理

如果处处有$2 \operatorname{div} g + \lvert g \rvert^2 < 0$，则风险小于$d$。取适当的$g$，它具有$-c x/\lvert x \rvert^2$的形式，即可使这一点成立。

::: theorem thm:dcsn-james-stein (詹姆斯和斯坦因) {lean="none: Mathlib has no estimators for the normal mean"}
设$X$服从分布$N(\theta, \mathbf{1}_d)$，具有$d \ge 3$。该规则
$$ \delta_{JS}(X) = \Big( 1 - \frac{d - 2}{\lvert X \rvert^2} \Big) X , \qquad \delta_{JS}(0) = 0 , $$ {#eq:dcsn-james-stein}
有风险
$$ R(\theta, \delta_{JS}) = d - (d - 2)^2 \, E_\theta \lvert X \rvert^{-2} < d \qquad \text{for every } \theta \in \mathbb{R}^d . $$ {#eq:dcsn-james-stein-risk}
所以$X$不是容许的。在$\theta = 0$处，对每个$d \ge 3$，$\delta_{JS}$的风险都是$2$。
:::

::: proof
*有限的期望值。* $X$的概率密度至多为 $1$。在极坐标下，$\lvert x \rvert^{-2}$在单位球内的积分是常数乘以 $\int_0^1 r^{d - 3} \, dr$，当 $d \ge 3$成立时，该值有限。在球外，$\lvert x \rvert^{-2} \le 1$成立。因此 $E_\theta \lvert X \rvert^{-2} < \infty$，且其为正数。

*引理的假设。* 设$g(x) = -(d - 2) x/\lvert x \rvert^2$和$g(0) = 0$。一条不包含$0$且平行于坐标轴的直线，位于$g$光滑的集合内，因此满足条件1。对于$x \ne 0$
$$ \partial_i g_i(x) = -(d - 2) \Big( \frac{1}{\lvert x \rvert^2} - \frac{2 x_i^2}{\lvert x \rvert^4} \Big) , \qquad \operatorname{div} g(x) = -\frac{(d - 2)^2}{\lvert x \rvert^2} , \qquad \lvert g(x) \rvert^2 = \frac{(d - 2)^2}{\lvert x \rvert^2} . $$
所有这些函数的绝对值至多为 $(d - 2)^2/\lvert x \rvert^2$。因此 $\partial_i g_i(X)$是可积的，且 $E_\theta \lvert g(X) \rvert^2 < \infty$。现在 @eq:dcsn-stein-risk是 @eq:dcsn-james-stein-risk。

$0$的值。设$\theta = 0$，并用@eq:dcsn-stein-identity表示$x/\lvert x \rvert^2$。左边是$E_0 \, 1 = 1$，右边是$(d - 2) E_0 \lvert X \rvert^{-2}$。所以$E_0 \lvert X \rvert^{-2} = \frac{1}{d - 2}$，风险为$d - (d - 2) = 2$。
:::

这是**詹姆斯-斯坦因估计量**。**收缩估计量**是把数据向一个固定点或一个集合移动的估计量，这里向$0$移动。对每个$v \in \mathbb{R}^d$，规则$v + \delta_{JS}(X - v)$对每个$\theta$的风险都低于$d$；当$\theta$接近$v$时，收益很大。

计算风险时，用到$\lvert X \rvert^2$服从非中心卡方分布；该分布是泊松变量$K$以$\frac12 \lvert \theta \rvert^2$为均值的混合分布（@prop:nlm-noncentral-mean）。给定$K = k$，它服从自由度为$d + 2k$的卡方分布。在证明的最后一步中，用$d + 2k$代替$d$，可得其倒数的均值。所以
$$ E_\theta \lvert X \rvert^{-2} = E \, \frac{1}{d - 2 + 2K} \ge \frac{1}{d - 2 + \lvert \theta \rvert^2} , $$ {#eq:dcsn-poisson}
其中不等式为 Jensen 不等式。下表列出了由该公式得出的$d = 10$的风险。规则$X$具有风险$10$。

| $\lvert \theta \rvert^2$ | $0$ | $5$ | $10$ | $20$ | $40$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| 风险为 $\delta_{JS}$ | $2.00$ | $4.78$ | $6.21$ | $7.59$ | $8.62$ | $9.40$ |

对于$d = 3$，在$\theta = 0$处风险是$2.00$，在$\lvert \theta \rvert^2 = 3$处风险是$2.59$。

这个因子从哪里来？假设$\theta$服从先验$N(0, \tau^2 \mathbf{1}_d)$。贝叶斯法则是$\big( 1 - \frac{1}{1 + \tau^2} \big) X$。如果我们不知道$\tau^2$，可以估计它。在这个先验下，$X$服从分布$N(0, (1 + \tau^2) \mathbf{1}_d)$；根据在$0$处的取值，$\frac{d - 2}{\lvert X \rvert^2}$的均值是$\frac{1}{1 + \tau^2}$。所以，$\delta_{JS}$就是用未知因子的无偏估计得到的贝叶斯法则。

## 一个永不为负的因素

如果$\lvert X \rvert^2 < d - 2$，则@eq:dcsn-james-stein中的因子为负。最好停在$0$。

::: proposition prop:dcsn-positive-part (正部) {lean="none: Mathlib has no estimators for the normal mean"}
设$d \ge 3$，且设$\delta_+(X) = \max\big( 0, \, 1 - \frac{d - 2}{\lvert X \rvert^2} \big) X$。则对任意$\theta \in \mathbb{R}^d$，有$R(\theta, \delta_+) < R(\theta, \delta_{JS})$。
:::

::: proof
设$u(x) = \frac{d - 2}{\lvert x \rvert^2} - 1$和$B = \{x : 0 < \lvert x \rvert^2 < d - 2\}$。在$B$上，有$u > 0$、$\delta_{JS}(x) = -u(x) x$和$\delta_+(x) = 0$。在$B$之外，两个规则几乎处处一致。所以
$$ R(\theta, \delta_{JS}) - R(\theta, \delta_+) = E_\theta \, \mathbf{1}_B(X) \big( \lvert u(X) X + \theta \rvert^2 - \lvert \theta \rvert^2 \big) = E_\theta \, \mathbf{1}_B(X) \big( u(X)^2 \lvert X \rvert^2 + 2 u(X) \langle X, \theta \rangle \big) . $$
所有项都是可积的，因为$u(x) \lvert x \rvert \le (d - 2)/\lvert x \rvert$在$B$上成立。第一项具有正的平均值。对于第二项，$B$和$u$在$x \mapsto -x$下不变。密度$p_\theta$满足$X$的$p_\theta(x) = q(x) \, e^{\langle x, \theta \rangle}$，其中$q > 0$是偶函数。取积分在$x$和$-x$上的平均值：
$$ E_\theta \, \mathbf{1}_B(X) \, u(X) \langle X, \theta \rangle = \frac12 \int_B u(x) \, q(x) \, \langle x, \theta \rangle \big( e^{\langle x, \theta \rangle} - e^{-\langle x, \theta \rangle} \big) \, dx \ge 0 , $$
因为 $s (e^s - e^{-s}) \ge 0$ 对每个实数 $s$ 成立。所以风险之差为正，也对 $\theta = 0$ 成立。
:::

在$\theta = 0$处，风险从$2$降到$1.26$（对应$d = 10$），再降到$1.60$（对应$d = 3$）。@fig:dcsn-stein-risk画出了两个规则。规则$\delta_+$也不是容许的（见[@brown1971a]）：这个问题的容许规则是$x$的光滑函数，而$\delta_+$在$\lvert x \rvert^2 = d - 2$处有尖角。

::: figure fig:dcsn-stein-risk {fig=p7-dcsn-stein-risk width=1.0 panels=2}
正态均值在$\mathbb{R}^d$中三种规则的风险，作为$\lvert \theta \rvert^2$的函数：观测值$X$（高度为$d$的直线）、詹姆斯-斯坦因规则（实线）及其正部（虚线）。(a) $d = 3$。(b) $d = 10$。
:::

## 十八名击球员

::: example ex:dcsn-players (打击率)
布拉德利·埃夫隆和卡尔·莫里斯统计了18名球员在1970赛季前45次击球后的打击率[@efronmorris1975]。任务是预测每位球员在赛季剩余的比赛中平均打击率$p_i$。打击率是安打数占击球次数的比例。如果一名球员每次击球有$q_i$的概率打出安打，那么$y_i$的方差为$q_i(1 - q_i)/45$，且近似服从正态分布。之后很多次击球的平均$p_i$代表未知的$q_i$。

18个平均值的均值是$\bar y = 0.265$。以$v = \bar y (1 - \bar y)/45$为所有$y_i$的方差时，收缩后的值是
$$ z_i = \bar y + c \, (y_i - \bar y) , \qquad c = 1 - \frac{(18 - 3) \, v}{\sum_i (y_i - \bar y)^2} = 0.212 . $$ {#eq:dcsn-players}
数字$d - 2$被替换为$d - 3$，因为$\bar y$来自同样的数据（@exr:dcsn-common-mean）。这是他们1977年文章中的算法[@efronmorris1977]。罗伯托·克莱门特的打击率是$0.400$，由此得到$0.294$，而他在赛季剩余时间的打击率是$0.346$。瑟曼·芒森的$0.178$变为$0.247$，而他的打击率是$0.316$。

前45次击球后平均打击率的平方误差之和是$\sum_i (y_i - p_i)^2 = 0.075$，收缩值的平方误差之和是$\sum_i (z_i - p_i)^2 = 0.021$。（文章中印的是$0.077$和$0.022$。我们是从三位小数的表格中计算的。）18名球员中有16人，$z_i$比$p_i$更接近$y_i$。@fig:dcsn-players画出了他们的全部数据。
:::

::: figure fig:dcsn-players {fig=p7-dcsn-players width=0.75}
每位球员有三个数值，分别用线段连接：击球45次后的平均值$y_i$（上方）、收缩值$z_i$（中间），以及赛季剩余部分的平均值$p_i$（下方）。虚线垂直线表示共同均值$0.265$。对于$y_i$离$p_i$更远的四名球员，用虚线连接。具有相同$y_i$的球员共用一个点。
:::

::: pitfall pit:dcsn-one-coordinate (收益体现在总和中)
Stein 现象说的是总平方误差。单个坐标上的误差可能增大。设$d = 10$和$\theta = (3, 0, \ldots, 0)$。第一个坐标的风险$E_\theta (\delta_{JS}(X)_1 - \theta_1)^2$为$2.84$，而$X_1$的风险为$1$。当一个坐标远离$0$，而其他坐标接近$0$时，该坐标上的误差增大了，其他坐标的误差则减小了。
:::

::: check chk:dcsn-stein
1. 使用@eq:dcsn-stein-risk求实数$c$对应的$cX$的风险。与直接计算结果比较。
2. 对于$d = 2$，公式@eq:dcsn-james-stein给出了什么？为什么定理对$d = 2$没有说明？
3. 设$X$服从分布$N(\theta, \sigma^2 \mathbf{1}_d)$，其中$\sigma^2$已知。写出詹姆斯-斯坦因规则，以及它在$\theta = 0$处的风险。
:::
