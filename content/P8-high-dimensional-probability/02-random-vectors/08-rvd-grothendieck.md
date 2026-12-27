---
title: 高斯变量的符号
---

设$A = (a_{ij})$为一个实$m \times n$矩阵。我们要找符号$s_i, t_j \in \{-1, 1\}$，使$\sum a_{ij} s_i t_j$尽可能大。一般情形下还没有已知的快速方法。一个更容易的问题是：把每个符号换成单位向量，在任意维空间的单位向量中最大化$\sum a_{ij} \langle u_i, v_j \rangle$。这是一个半定规划，C4卷可以在多项式时间内以任意给定精度求解。符号是$\mathbb{R}^1$中的单位向量，所以第二个最大值至少不小于第一个。格罗滕迪克证明，无论矩阵多大，这个最大值至多比第一个大一个常数倍。证明用高斯向量把单位向量变成符号。

## 符号乘积的平均值

记$\operatorname{sgn}(x) = 1$当$x \ge 0$时，记$\operatorname{sgn}(x) = -1$当$x < 0$时。

::: lemma lem:rvd-sign-identity (符号恒等式) {lean="none: a new tie, planned for this chapter"}
设$u$和$v$是$\mathbb{R}^d$中的单位向量，夹角为$\alpha = \arccos \langle u, v \rangle \in [0, \pi]$。则
$$ \mathbb{P}\big( \operatorname{sgn} \langle g, u \rangle \ne \operatorname{sgn} \langle g, v \rangle \big) = \frac{\alpha}{\pi} , \qquad \mathbb{E}\big[ \operatorname{sgn} \langle g, u \rangle \, \operatorname{sgn} \langle g, v \rangle \big] = \frac2\pi \arcsin \langle u, v \rangle . $$ {#eq:rvd-sign-identity}
:::

::: proof
当$d = 1$时，有$v = \pm u$，两个公式都成立。设$d \ge 2$。只需看$g$在包含$u$和$v$的平面上的投影。在该平面的一个正交基中，它的两个坐标独立，服从分布$N(0, 1)$（@prop:lind-gaussian-linear），所以它的方向$\theta$在单位圆上均匀分布（@lem:rvd-direction）。$\langle \theta, u \rangle$的符号在半圆上为负，而$v$对应的半圆是同一个，只是转了$\alpha$。两个符号在两条长为$\alpha$的弧上不同（端点除外）。所以概率是$\frac{2\alpha}{2\pi} = \frac\alpha\pi$，正如@fig:rvd-signs所示。乘积的均值为$1 - \frac{2\alpha}{\pi} = \frac2\pi \big( \frac\pi2 - \alpha \big)$，且$\frac\pi2 - \arccos s = \arcsin s$。
:::

::: figure fig:rvd-signs {fig=p8-rvd-signs width=0.62}
两条分别垂直于$u$和$v$的直线把平面分成四个扇形。在两个阴影扇形中（每个的角度为$\alpha$），$\langle g, u \rangle$和$\langle g, v \rangle$的符号不同。这里$\alpha = 50$度，所以符号不同的概率是$\frac{50}{180} = 0.278$。
:::

如果没有反正弦，这个恒等式就能立刻解决问题：对$\langle g, u_i \rangle$和$\langle g, v_j \rangle$取符号，均值就是向量取值的$\frac2\pi$倍。克里维金的证明去掉了反正弦。它先把向量换成另一些单位向量，新向量的内积是旧内积的正弦的倍数。

## 格罗滕迪克不等式

::: theorem thm:rvd-grothendieck (格罗滕迪克不等式) {lean="none: not in Mathlib, and the proof needs infinite sums of tensor powers"}
设$A = (a_{ij})$为一个实$m \times n$矩阵，对所有符号$s_i, t_j \in \{-1, 1\}$有$\big\lvert \sum_{i,j} a_{ij} s_i t_j \big\rvert \le 1$。则在实希尔伯特空间中，对所有单位向量$u_1, \ldots, u_m, v_1, \ldots, v_n$有
$$ \Big\lvert \sum_{i,j} a_{ij} \langle u_i, v_j \rangle \Big\rvert \le K , \qquad K = \frac{\pi}{2 \log(1 + \sqrt2)} = 1.7822\ldots $$ {#eq:rvd-grothendieck}
:::

这就是**格罗滕迪克不等式**。常数$K$与$m$、$n$以及空间无关。

::: proof
*第1步：新向量。* 给定的$m + n$个向量张成一个有限维空间，维数为$d$，所以可以假设它们在$\mathbb{R}^d$中。对$x \in \mathbb{R}^d$和$q \ge 1$，令$x^{\otimes q}$为$\mathbb{R}^{d^q}$中的向量，其坐标为$x_{k_1} x_{k_2} \cdots x_{k_q}$，其中$1 \le k_1, \ldots, k_q \le d$。它是张量积$x \otimes \cdots \otimes x$（@def:tp-tensor-product）。$q$个相同和的乘积给出
$$ \langle x^{\otimes q}, y^{\otimes q} \rangle = \sum_{k_1, \ldots, k_q} x_{k_1} y_{k_1} \cdots x_{k_q} y_{k_q} = \langle x, y \rangle^q . $$ {#eq:rvd-tensor-power}
设$c > 0$。正弦有级数$\sin(c s) = \sum_{q \text{ odd}} (-1)^{(q-1)/2} \frac{c^q}{q!} s^q$。对每个奇数$q$，用相应的部分定义一个向量，
$$ \Phi(x) = \Big( \sqrt{\tfrac{c^q}{q!}} \; x^{\otimes q} \Big)_{q \text{ odd}} , \qquad \Psi(y) = \Big( (-1)^{(q-1)/2} \sqrt{\tfrac{c^q}{q!}} \; y^{\otimes q} \Big)_{q \text{ odd}} . $$
它们是平方可和序列，因此是希尔伯特空间$\ell^2$中的元素，并由@eq:rvd-tensor-power
$$ \langle \Phi(x), \Psi(y) \rangle = \sin( c \langle x, y \rangle ) , \qquad \lvert \Phi(x) \rvert^2 = \lvert \Psi(x) \rvert^2 = \sum_{q \text{ odd}} \frac{c^q}{q!} \lvert x \rvert^{2q} = \sinh c \quad \text{for } \lvert x \rvert = 1 . $$
选取$c$使$\sinh c = 1$，即$c = \log(1 + \sqrt2)$。则$U_i = \Phi(u_i)$和$V_j = \Psi(v_j)$是单位向量，且
$$ \langle U_i, V_j \rangle = \sin( c \langle u_i, v_j \rangle ) , \qquad \lvert c \langle u_i, v_j \rangle \rvert \le c < 1 < \tfrac\pi2 . $$ {#eq:rvd-krivine-vectors}

*第2步：随机符号。* 向量$U_i$和$V_j$张成$\ell^2$的一个子空间，维数至多为$m + n$。该子空间的一个正交基把它们映到$\mathbb{R}^{m+n}$中的单位向量，内积不变。设$g$是其中的标准高斯向量，并令$s_i = \operatorname{sgn} \langle g, U_i \rangle$和$t_j = \operatorname{sgn} \langle g, V_j \rangle$。由@lem:rvd-sign-identity和@eq:rvd-krivine-vectors，得$\mathbb{E}[s_i t_j] = \frac2\pi \arcsin \sin( c \langle u_i, v_j \rangle ) = \frac{2c}{\pi} \langle u_i, v_j \rangle$。

*第3步：取均值。* 对$g$的每个取值，有$\lvert \sum a_{ij} s_i t_j \rvert \le 1$。均值也满足同样的界：
$$ 1 \ge \Big\lvert \mathbb{E} \sum_{i,j} a_{ij} s_i t_j \Big\rvert = \frac{2c}{\pi} \Big\lvert \sum_{i,j} a_{ij} \langle u_i, v_j \rangle \Big\rvert . $$
所以@eq:rvd-grothendieck成立，其中$K = \frac{\pi}{2c}$。
:::

::: example ex:rvd-two-by-two (二的平方根的间隙)
设$A$的行分别为$(1, 1)$和$(1, -1)$。对于符号$\sum a_{ij} s_i t_j = s_1 (t_1 + t_2) + s_2 (t_1 - t_2)$。其中一个括号是$0$，另一个是$\pm 2$，因此最大值为$2$。对于单位向量，最佳$u_1$和$u_2$分别沿$v_1 + v_2$和$v_1 - v_2$方向，其值为$\lvert v_1 + v_2 \rvert + \lvert v_1 - v_2 \rvert$。两个平方的和为$4$，因此值最多为$\sqrt{2 \cdot 4} = 2 \sqrt2$，当且仅当为正交的$v_1$和$v_2$时取等。两个最大值的比值为$\sqrt2$。
:::

格罗滕迪克不等式中最佳常数至少为$1.414$。它小于克里维涅数@braverman2013，其具体值尚不清楚。

## 最大的切口

符号恒等式也给出图的算法。设图有顶点$1, \ldots, N$，边上的权重为$w_{ij} \ge 0$。把一个割分成两部分的取值，是两部分之间边的权重之和。用符号表示两部分时，最大割为
$$ M = \max_{s \in \{-1, 1\}^N} \sum_{\text{edges } ij} w_{ij} \, \frac{1 - s_i s_j}{2} , \qquad M \le M_v = \max_{\lvert u_i \rvert = 1} \sum_{\text{edges } ij} w_{ij} \, \frac{1 - \langle u_i, u_j \rangle}{2} . $$ {#eq:rvd-cut}
第二个最大值是在$\mathbb{R}^N$的单位向量中取的，同样是一个半定规划。Goemans 和 Williamson 计算这样的向量，并令$s_i = \operatorname{sgn} \langle g, u_i \rangle$。

::: proposition prop:rvd-rounding (Goemans 与 Williamson 的舍入法) {lean="none: needs the sign identity first"}
设$u_1, \ldots, u_N$为在@eq:rvd-cut中取值为$M_v$的单位向量。随机切割$s_i = \operatorname{sgn} \langle g, u_i \rangle$的期望值至少为$\beta M_v$，其中
$$ \beta = \min_{0 < \alpha \le \pi} \frac{2 \alpha}{\pi (1 - \cos \alpha)} = 0.8785\ldots $$ {#eq:rvd-cut-factor}
所以 $\beta M_v \le M \le M_v$。
:::

::: proof
由@lem:rvd-sign-identity，边$ij$被割断的概率为$\alpha_{ij} / \pi$，其中$\alpha_{ij}$是$u_i$与$u_j$之间的夹角。由$\beta$的定义，这个概率至少为$\beta \, \frac{1 - \cos \alpha_{ij}}{2}$，对$\alpha_{ij} = 0$也成立。乘以$w_{ij} \ge 0$，然后对所有边求和。

$F(\alpha) = \alpha / (1 - \cos \alpha)$的导数与$k(\alpha) = 1 - \cos \alpha - \alpha \sin \alpha$同号。这里$k(0) = 0$，$k(\pi) = 2$，且$k'(\alpha) = - \alpha \cos \alpha$。所以$k$在$[0, \frac\pi2]$上递减，在$[\frac\pi2, \pi]$上递增，并且在$(0, \pi)$内恰有一个零点$\alpha_0$。在$F$处取最小值。二分法给出$\alpha_0 = 2.3311$和$\beta = \frac2\pi F(\alpha_0) = 0.87857$，即@fig:rvd-cut中的最低点。
:::

::: figure fig:rvd-cut {fig=p8-rvd-cut width=0.85}
角度从$40$度到$180$度时，因子$\frac{2 \alpha}{\pi (1 - \cos \alpha)}$的最小值$0.8786$在$133.6$度处取得。
:::

对有$5$个顶点的环，比值为$0.8845$（@exr:rvd-five-cycle）。这里每条边的界就够了，因为权重非负。在格罗滕迪克不等式中，$a_{ij}$有正有负，所以证明需要第1步。

::: check chk:rvd-grothendieck
1. @lem:rvd-sign-identity对$u = v$和$u = -v$说了什么？
2. 设$A$为$n \times n$单位矩阵。比较符号取最大值与单位向量取最大值的情况。
3. 证明中在哪里使用了$c < \frac\pi2$？
:::
