---
title: 分布函数
---

分布是定义在所有博雷尔集上的函数，而大多数博雷尔集都难以描述。一元实值函数要容易处理得多：我们可以画出它的图像，用它计算，把它存入表格。这样一个函数能包含整个分布吗？考虑半直线$(-\infty, x]$。它们的概率$\mathbb{P}(X \le x)$构成$x$的一个函数，本节将说明这个函数包含了全部信息。

## 定义与三个例子

::: definition def:distribution-function (分布函数)
随机变量$X$的**分布函数**是函数$F_X : \mathbb{R} \to [0, 1]$，满足
$$ F_X(x) = \mathbb{P}(X \le x) = \mu_X\big((-\infty, x]\big) . $$
许多书称它为累积分布函数，简称cdf。当只涉及一个随机变量时，我们用$F$表示$F_X$。
:::

::: lean def:distribution-function
:::

设$X$为抛一枚公平硬币三次所得的正面数。对于$x < 0$，事件$\{X \le x\}$是空集，所以$F(x) = 0$。对于$0 \le x < 1$，它是$\{X = 0\}$，所以$F(x) = \frac18$。对于$1 \le x < 2$，它是$\{X \le 1\}$，概率为$\frac18 + \frac38 = \frac48$。于是当$[2, 3)$时$F(x) = \frac78$，而当$x \ge 3$时$F(x) = 1$。@fig:rv-cdf-discrete画出了它的图像：这是一个阶梯图，在$X$的取值处跳跃。每次跳跃的大小就是该取值的概率。

::: figure fig:rv-cdf-discrete {fig=p1-cdf-discrete width=0.8}
三次抛硬币出现正面次数的分布函数。它在 0、1、2 和 3 处跃变，跃变量分别为 $\frac18$、$\frac38$、$\frac38$ 和 $\frac18$。在每次跃变处，$F$的值取上端（实心点），而非下端（空心点）。
:::

设点$[0, 1]$在$\omega$上均匀分布，令$X(\omega) = \omega$。则当$0 \le x \le 1$时$F(x) = \mathbb{P}([0, x]) = x$，其中$F = 0$在左侧，$F = 1$在右侧。对于等待时间，取同样的$\omega$在$[0, 1)$中，令$T(\omega) = -\ln(1 - \omega)$。对于$t \ge 0$，事件$\{T \le t\}$是$\{1 - \omega \ge e^{-t}\} = [0, 1 - e^{-t}]$，所以
$$ F_T(t) = 1 - e^{-t} \quad (t \ge 0), \qquad F_T(t) = 0 \quad (t < 0) . $$
@fig:rv-cdf-continuous展示了两个图形。它们没有跳跃，因为没有任何单一值具有正的概率。我们称$T$为速率等于1的等待时间。第六章会解释为何它能模拟一种无记忆的等待时间，例如盖革计数器的一次点击等待时间。

::: figure fig:rv-cdf-continuous {fig=p1-cdf-continuous width=1.0}
两个没有跳跃的分布函数。（a）$[0, 1]$上的均匀点：$F(x) = x$在$[0, 1]$上。（b）等待时间$T$，当$t \ge 0$时$F(t) = 1 - e^{-t}$；它趋于1，但永远达不到1。
:::

第三个例子混合了两种情况。红绿灯绿灯亮1分钟，红灯亮2分钟，你到达的时刻在3分钟的周期内均匀分布。如果灯是绿灯，你等待$W = 0$。如果灯是红灯，你等到它变绿，等待时间在$[0, 2]$上均匀分布。因此$\mathbb{P}(W = 0) = \frac13$，并且对于$0 \le w \le 2$，当灯是绿灯，或红灯剩下的时间最多为$w$分钟时，你最多等待$w$分钟：
$$ F_W(w) = \frac13 + \frac{w}{3} \qquad (0 \le w \le 2) . $$
@fig:rv-cdf-mixed显示了在0处一个大小为$\frac13$的跳跃，然后直线上升到$w = 2$处的1。

::: figure fig:rv-cdf-mixed {fig=p1-cdf-mixed width=0.8}
等红绿灯的等待时间$W$，其中绿灯亮1分钟，红灯亮2分钟。分布函数在0处跳跃$\mathbb{P}(W = 0) = \frac13$，然后直线上升到$w = 2$处的1。
:::

## 分布函数的性质

三个图像都从0升到1，并且在每次跳跃处，函数值取上方台阶上的值。这些性质对每个随机变量都成立。对于不减函数$F$，在每一点处的左极限和右极限都存在（N1第5章），记作$F(x-) = \lim_{y \uparrow x} F(y)$。

::: theorem thm:cdf-properties (分布函数的性质)
设$F$是随机变量$X$的分布函数。则：

1. $F$不减：若$x \le y$，则$F(x) \le F(y)$；
2. $F$右连续：对每个$x$，有$\lim_{y \downarrow x} F(y) = F(x)$；
3. $\lim_{x \to -\infty} F(x) = 0$和$\lim_{x \to +\infty} F(x) = 1$；
4. $F(x-) = \mathbb{P}(X < x)$，所以$F$在$x$处的跳跃是$F(x) - F(x-) = \mathbb{P}(X = x)$。
:::

::: proof
1. 若$x \le y$，则$\{X \le x\} \subseteq \{X \le y\}$，由概率的单调性（@thm:probability-properties）得$F(x) \le F(y)$。

2. 由于$F$不减，右极限存在，且等于沿序列$x + \frac1n$的极限。事件$\{X \le x + \frac1n\}$随着$n$增大而递减，它们的交集是$\{X \le x\}$：一个对每个$n$都不超过$x + \frac1n$的数，也不超过$x$。由从上连续（@thm:continuity-of-probability）得$F(x + \frac1n) \to F(x)$。

3. 事件$\{X \le -n\}$递减到$\varnothing$，因为当$n$很大时，每个实数$X(\omega)$都大于$-n$。所以$F(-n) \to \mathbb{P}(\varnothing) = 0$；又因为$F$不减，当$x \to -\infty$时$F(x) \to 0$。同样，事件$\{X \le n\}$递增到$\Omega$，由从下连续得$F(n) \to 1$。

4. 事件$\{X \le x - \frac1n\}$递增，其并集为$\{X < x\}$。由下连续性可得$F(x - \frac1n) \to \mathbb{P}(X < x)$，该极限为$F(x-)$。于是$\mathbb{P}(X = x) = \mathbb{P}(X \le x) - \mathbb{P}(X < x) = F(x) - F(x-)$。
:::

::: lean thm:cdf-properties
:::

第四部分指出，$F$在$x$处连续当且仅当$\mathbb{P}(X = x) = 0$。等待时间$T$具有连续的$F$，因此每个单个值的概率为0，如同第一章中的均匀分布点。

## 区间概率

分布函数通过差值及@thm:cdf-properties给出每个区间的概率。对于$a < b$：
$$ \mathbb{P}(a < X \le b) = F(b) - F(a), \qquad \mathbb{P}(X > a) = 1 - F(a), $$
$$ \mathbb{P}(a \le X \le b) = F(b) - F(a-), \qquad \mathbb{P}(a < X < b) = F(b-) - F(a), $$
$$ \mathbb{P}(a \le X < b) = F(b-) - F(a-) . $$
第一个等式成立，是因为$\{X \le b\}$是$\{X \le a\}$与$\{a < X \le b\}$的不相交并集。其余等式同理，由第4部分可得。当$F$连续时，以$a$和$b$为端点的四个区间，概率都为$F(b) - F(a)$。

::: example ex:rv-traffic-light (例题：交通灯)
设$W$为@fig:rv-cdf-mixed中的等待时间，求等待不超过一分钟的概率、等待但不是零且不超过一分钟的概率，以及等待超过90秒的概率。

等待不超过一分钟：$\mathbb{P}(W \le 1) = F(1) = \frac13 + \frac13 = \frac23$。等待但不是零且不超过一分钟：$\mathbb{P}(0 < W \le 1) = F(1) - F(0) = \frac23 - \frac13 = \frac13$。等待超过90秒：$\mathbb{P}(W > 1.5) = 1 - F(1.5) = 1 - \frac{1 + 1.5}{3} = \frac16$。直接检验最后一种情况：你是在红灯阶段的前半分钟到达的，这0.5分钟的时段，在一个3分钟的周期里。
:::

## 分布函数唯一确定分布

函数$F_X$给出每个区间的概率。它是否对每一个博雷尔集$B$给出$\mu_X(B)$？是的。我们首先陈述所需的测度论定理。

::: theorem thm:rv-uniqueness (直线上的概率的唯一性)
设$\mu$和$\nu$是定义在$(\mathbb{R}, \mathcal{B}(\mathbb{R}))$上的概率测度，且对每个$x \in \mathbb{R}$有$\mu((-\infty, x]) = \nu((-\infty, x])$。则对每个Borel集$B$有$\mu(B) = \nu(B)$。
:::

::: lean thm:rv-uniqueness
:::

我们此处不证明这个定理。它源于测度唯一性的一般结果，因为半直线在交集下是封闭的，并生成$\mathcal{B}(\mathbb{R})$，而N6对此作了完整证明。这与@thm:uniform-interval-exists的唯一性部分属于同一类事实。Billingsley（1995）在概率背景下给出了该证明[@billingsley1995]。

::: theorem thm:cdf-determines-distribution (分布函数决定了分布。)
设$X$和$Y$为随机变量，可能定义在不同的概率空间上。若$F_X(x) = F_Y(x)$对每个$x \in \mathbb{R}$成立，则$\mu_X = \mu_Y$：即$\mathbb{P}(X \in B) = \mathbb{P}(Y \in B)$对每个博雷尔集$B$成立。
:::

::: proof
由@prop:rv-distribution-is-probability可知，分布$\mu_X$和$\mu_Y$是$(\mathbb{R}, \mathcal{B}(\mathbb{R}))$上的概率测度，并且对每个$x$都有$\mu_X((-\infty, x]) = F_X(x) = F_Y(x) = \mu_Y((-\infty, x])$。现在，由@thm:rv-uniqueness可得$\mu_X = \mu_Y$。
:::

::: lean thm:cdf-determines-distribution
:::

即使没有唯一性定理，我们仍能走很远：上面的区间公式可以手工证明，$\mu_X$和$\mu_Y$在所有区间上、以及所有两两不相交区间的有限并上一致。@exr:rv-cdf-determines要求你完成这一步。该定理则涵盖了其余所有博雷尔集。

有一个逆命题：每个具有@thm:cdf-properties中性质1、2和3的函数，都是某个随机变量的分布函数。我们在@sec:rv-quantiles中借助分位数函数证明这一点。因此，直线上的分布、一个随机变量（只差分布未定），以及一个从0到1的非减右连续函数，是同一个对象的三种呈现方式。

::: pitfall pit:rv-less-or-equal (小于，还是小于或等于？)
在$x$处有跳跃时，数$\mathbb{P}(X \le x)$与$\mathbb{P}(X < x)$不同。对于三次抛掷中正面的个数，$\mathbb{P}(X \le 1) = \frac12$但$\mathbb{P}(X < 1) = \frac18$。所以要仔细读每个公式，并在跳跃处检查。有些书（大多是较早的书）定义$F(x) = \mathbb{P}(X < x)$。它们的$F$是左连续的，其区间公式在端点处也会改变。
:::

::: check chk:rv-distribution-functions
1. 一个随机变量取值为 1、2 和 4，对应的概率分别为 $\frac12$、$\frac13$ 和 $\frac16$。绘制其分布函数，并求出 $F(3)$、$F(4)$ 和 $F(4-)$。
2. 对于满足$F(t) = 1 - e^{-t}$的等待时间，求$\mathbb{P}(1 < T \le 2)$，以及满足$\mathbb{P}(T > t) = \frac12$的数$t$。
3. $G(x) = \frac12 + \frac1\pi \arctan x$是一个分布函数吗？$H(x) = \frac12 (1 + \sin x)$是一个吗？
:::
