---
title: 随机向量与联合分布函数
---

飞镖落在一个靶板上。设$X$为其水平坐标，$Y$为其垂直坐标，两者都从中心量起。问题“飞镖是否击中半径为$r$的靶心？”对应的事件是$\{X^2 + Y^2 \le r^2\}$。要回答这个问题，只知道$X$的分布和$Y$的分布还不够。我们需要知道平面上的每一块区域对坐标对$(X, Y)$来说有多大的可能出现。

## 随机向量

::: definition def:random-vector (随机向量)
设$X_1, \ldots, X_n$是定义在同一个概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量。映射
$$ \omega \mapsto \big(X_1(\omega), \ldots, X_n(\omega)\big) $$
从$\Omega$到$\mathbb{R}^n$是一个**随机向量**。我们将其记作$(X_1, \ldots, X_n)$，对于$n = 2$我们记作$(X, Y)$，称之为随机对。
:::

::: lean def:random-vector
:::

关于一个随机变量的事件，是形如$\{X \in B\}$的集合，其中$B$是实数轴上的博雷尔集。对于随机对，我们需要平面上的博雷尔集。矩形$(a, b] \times (c, d]$起着区间的作用：平面博雷尔集的σ-代数$\mathcal{B}(\mathbb{R}^2)$是$\mathbb{R}^2$的所有子集中的σ-代数中，包含所有矩形的最小的一个。平面上的每个开集都是顶点为有理数的矩形的可数并，所以开集、闭集、圆盘、三角形和半平面都是博雷尔集。用长方体做同样的构造，就得到$\mathcal{B}(\mathbb{R}^n)$。

::: proposition prop:jd-vector-events (随机向量的事件)
设$(X, Y)$为一个随机向量，$B \subseteq \mathbb{R}^2$为一个博雷尔集，则$\{(X, Y) \in B\}$是一个事件。函数
$$ \mu_{X,Y}(B) = \mathbb{P}\big((X, Y) \in B\big) , \qquad B \in \mathcal{B}(\mathbb{R}^2) , $$
是定义在$(\mathbb{R}^2, \mathcal{B}(\mathbb{R}^2))$上的概率测度，是$X$与$Y$的联合分布。
:::

::: proof
设$\mathcal{G}$为使$\{(X, Y) \in B\}$是事件的所有集合$B \subseteq \mathbb{R}^2$组成的族。补集的原像等于原像的补集，可数并的原像等于原像的可数并。所以$\mathcal{G}$是一个σ-代数。对于一个矩形，
$$ \{(X, Y) \in (a, b] \times (c, d]\} = \{a < X \le b\} \cap \{c < Y \le d\} , $$
两个事件的交集，因此$\mathcal{G}$包含所有矩形。由于$\mathcal{B}(\mathbb{R}^2)$是具有这一性质的最小σ-代数，故$\mathcal{B}(\mathbb{R}^2) \subseteq \mathcal{G}$。函数$\mu_{X,Y}$是一个概率：$\mu_{X,Y}(\mathbb{R}^2) = \mathbb{P}(\Omega) = 1$，且不相交集合的原像也是不相交的，因此可数可加性从$\mathbb{P}$传递到$\mu_{X,Y}$。
:::

::: lean prop:jd-vector-events
:::

一个推论：如果$g : \mathbb{R}^2 \to \mathbb{R}$连续，那么$g(X, Y)$是随机变量。事实上，$\{g(X, Y) \le t\} = \{(X, Y) \in g^{-1}((-\infty, t])\}$，而$g^{-1}((-\infty, t])$是平面上的闭集。所以$X + Y$、$XY$、$X^2 + Y^2$和$\max(X, Y)$都是随机变量；飞镖问题也有了答案：$\mathbb{P}(X^2 + Y^2 \le r^2) = \mu_{X,Y}(\text{disc of radius } r)$。

## 联合分布函数

对于一维变量，半直线 $(-\infty, x]$ 的概率决定了整个分布；对于二维变量，象限 $(-\infty, x] \times (-\infty, y]$ 起着同样的作用。

::: definition def:joint-cdf (联合分布函数)
随机向量$(X, Y)$的**联合分布函数**是函数$F_{X,Y} : \mathbb{R}^2 \to [0, 1]$，
$$ F_{X,Y}(x, y) = \mathbb{P}(X \le x, \ Y \le y) . $$
对于随机向量$(X_1, \ldots, X_n)$，它是$F(x_1, \ldots, x_n) = \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n)$。
:::

::: lean def:joint-cdf
:::

::: example ex:jd-two-dice-cdf (两个骰子)
掷一个红骰子和一个蓝骰子，设它们的点数分别为$X$和$Y$。共有36种等可能的结果。对于整数$1 \le i, j \le 6$，事件$\{X \le i, Y \le j\}$包含$ij$种结果，因此$F_{X,Y}(i, j) = ij / 36$。在整数之间，该函数为常数：$F_{X,Y}(2.5, 4) = F_{X,Y}(2, 4) = \frac{8}{36}$。在任一坐标小于1时，函数值为0，且$F_{X,Y}(x, 7) = F_{X,Y}(x, 6)$是$X$的分布函数。
:::

::: theorem thm:jd-joint-cdf-properties (联合分布函数的性质)
设$F = F_{X,Y}$。则：

1. 对于$a < b$和$c < d$，$\mathbb{P}(a < X \le b, \ c < Y \le d) = F(b, d) - F(a, d) - F(b, c) + F(a, c)$，这个数至少为0；
2. $F$在每个变量上是不减的；
3. 当$x \to -\infty$时$F(x, y) \to 0$（$y$固定）；当$y \to -\infty$时也有同样结论（$x$固定）；
4. 当$y \to \infty$时$F(x, y) \to F_X(x)$，当$x \to \infty$时$F(x, y) \to F_Y(y)$；
5. 当$h, k \to 0$且$h, k \ge 0$时，$F(x + h, y + k) \to F(x, y)$。
:::

::: proof
1. 本事件$\{X \le b, Y \le d\}$是三个两两不相交的事件$\{a < X \le b, c < Y \le d\}$、$\{X \le a, Y \le d\}$和$\{a < X \le b, Y \le c\}$的并。同样，$\{X \le b, Y \le c\}$是$\{X \le a, Y \le c\}$和$\{a < X \le b, Y \le c\}$这两个不相交事件的并，所以最后一个事件的概率是$F(b, c) - F(a, c)$。由可加性得
$$ F(b, d) = \mathbb{P}(a < X \le b, c < Y \le d) + F(a, d) + F(b, c) - F(a, c) . $$
这就是该公式，并且概率至少为 0。

2. 若$x \le x'$，则$\{X \le x, Y \le y\} \subseteq \{X \le x', Y \le y\}$，因此$F(x, y) \le F(x', y)$。在$y$中同样成立。

3. 到5。由单调性，只需考虑$x = -n$、$y = n$或$h = k = 1/n$。事件$\{X \le -n, Y \le y\}$递减到空集，事件$\{X \le x, Y \le n\}$递增到$\{X \le x\}$，事件$\{X \le x + 1/n, Y \le y + 1/n\}$递减到$\{X \le x, Y \le y\}$。由概率的连续性（@thm:continuity-of-probability）即得极限。
:::

::: lean thm:jd-joint-cdf-properties
:::

与一元情形相比，第一部分是新内容：只要求在每个变量上单调是不够的。当$x + y \ge 0$时取$F(x, y) = 1$，否则取$F(x, y) = 0$。这个$F$在每个变量上都是单调不减的，极限为0和1。但对正方形$(-1, 1] \times (-1, 1]$，第一部分会给出$F(1, 1) - F(-1, 1) - F(1, -1) + F(-1, -1) = 1 - 1 - 1 + 0 = -1$。因此这个$F$不是任何随机向量的联合分布函数。

与一元情形一样，联合分布函数确定联合分布。矩形集合对交封闭，并生成$\mathcal{B}(\mathbb{R}^2)$，所以我们在@thm:rv-uniqueness中用过的测度唯一性结论仍然适用。

::: theorem thm:jd-joint-cdf-determines (联合分布函数决定了联合分布。)
若两个随机向量$(X, Y)$和$(X', Y')$的联合分布函数相同，则对每个博雷尔集$B \subseteq \mathbb{R}^2$有$\mathbb{P}((X, Y) \in B) = \mathbb{P}((X', Y') \in B)$。（证明见N6。）
:::

::: lean thm:jd-joint-cdf-determines
:::

## 一个例题

::: example ex:jd-min-max-cdf (例题：两个点中的较小者和较大者)
在单位正方形$[0, 1]^2$中均匀地选一点$(U, V)$：正方形内每个矩形以其面积作为概率。它的存在性由@thm:uniform-interval-exists背后的 N6 定理保证。于是对$s, t \in [0, 1]$有$F_{U,V}(s, t) = st$。令$X = \min(U, V)$和$Y = \max(U, V)$。求$F_{X,Y}$。

设$0 \le x \le y \le 1$。较大的值不超过$y$，当且仅当两个值都不超过$y$，因此$\mathbb{P}(Y \le y) = y^2$。事件$\{X \le x, Y \le y\}$就是$\{Y \le y\}$这个事件去掉$\{X > x, Y \le y\} = \{x < U \le y, x < V \le y\}$这个事件；去掉的是边长为$y - x$的正方形。因此
$$ F_{X,Y}(x, y) = y^2 - (y - x)^2 = 2xy - x^2 , \qquad 0 \le x \le y \le 1 . $$
若$x > y$，则$X \le Y \le y < x$，因此$F_{X,Y}(x, y) = \mathbb{P}(Y \le y) = y^2$。@thm:jd-joint-cdf-properties的第 4 部分给出了两个分布：$F_X(x) = F_{X,Y}(x, 1) = 2x - x^2$和$F_Y(y) = F_{X,Y}(1, y) = y^2$。
:::

::: pitfall pit:jd-marginals-not-enough (X 和 Y 的分布不能确定 (X, Y) 的分布)
设$X$以概率$\frac12$分别取0或1。考虑三对变量：$Y = X$；$Y = 1 - X$；以及$Y$取一枚独立公平硬币。三种情形中，$X$和$Y$的分布都相同。但$\mathbb{P}(X \le 0, Y \le 0)$依次为$\frac12$、$0$和$\frac14$。所以联合分布所包含的信息比两个坐标各自的分布更多。
:::

::: check chk:jd-random-vectors
1. 对@ex:jd-two-dice-cdf中的两颗骰子，用@thm:jd-joint-cdf-properties的第 1 部分求$F_{X,Y}(3.5, 2)$和$\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3)$。
2. 设对公平骰子$X$有$Y = X$。用$F_X$表示$F_{X,Y}(x, y)$。
3. 某随机向量在$x, y \ge 0$时取$F(x, y) = (1 - e^{-x})(1 - e^{-2y})$，否则为 0。求$F_X$、$F_Y$和$\mathbb{P}(X \le 1, Y > 1)$。
:::
