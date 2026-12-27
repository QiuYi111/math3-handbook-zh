---
title: 测地线的指标
---

越过第一个共轭点后，测地线可以被缩短。能有几种独立的方式？

::: definition def:svar-index (索引)
**测地线的指标** $\gamma \colon [0, b] \to M$ 是$\mathcal{V}$的一个子空间的最大维数$i(\gamma)$，而$I$在这个子空间上是负定的。
:::

对端点处为$0$的所有分段光滑场，指标相同。由@eq:svar-tangential可知，$I(V, V) < 0$推出$I(V^\perp, V^\perp) < 0$。因此，$V \mapsto V^\perp$在$I$负定的子空间上是单射，且$I$在其像上负定。

::: theorem thm:svar-morse-index (莫尔斯指标定理)
设$\gamma \colon [0, b] \to M$是单位速度测地线。对$0 < t \le b$，设$m(t)$是$\gamma(t)$作为$\gamma(0)$沿$\gamma$的共轭点的重数；若不是共轭点，则$m(t) = 0$。于是指标有限，且
$$ i(\gamma) = \sum_{0 < t < b} m(t) . $$ {#eq:svar-morse}
:::

由@thm:jac-conjugate-critical，该和只有有限多项不为$0$。端点$t = b$不计入。

## 分段雅可比场

第一步是把$\mathcal{V}$换成有限维空间。

*短段。* 存在$\eta > 0$，使得当$0 < |\tau - \sigma| < \eta$时，$\gamma(\sigma)$和$\gamma(\tau)$沿它们之间的$\gamma$的那一段不共轭。为看清这一点，用有限多个@lem:rgeo-uniformly-normal的$W$覆盖紧集$\gamma([0, b])$。对小的$\eta$，每个这样的段两端都在同一个$W$中，且比其半径短。因此$\exp_{\gamma(\sigma)}$在$\gamma(\tau)$的向量附近是微分同胚，于是@thm:jac-conjugate-critical适用。如果各段都比$\eta$短，就称这个划分是*细的*。

设$0 = \tau_0 < \tau_1 < \dots < \tau_k = b$为一个细分割，设$\mathcal{T}$为在每一部分$[\tau_{i-1}, \tau_i]$上都是雅可比场的$X \in \mathcal{V}$的空间。设$\mathcal{T}'$为满足对所有$i$都有$Y(\tau_i) = 0$的$Y \in \mathcal{V}$的空间。由@exr:jac-boundary-values可知，值$X(\tau_1), \dots, X(\tau_{k-1})$确定一个场$X \in \mathcal{T}$，且$\gamma'(\tau_i)^\perp$中的所有值均出现。因此，$\mathcal{T}$具有有限维数$(k - 1)(n - 1)$。

::: lemma lem:svar-broken (化为分段雅可比场)
$\mathcal{V} = \mathcal{T} \oplus \mathcal{T}'$；当$X \in \mathcal{T}$且$Y \in \mathcal{T}'$时，$I(X, Y) = 0$；并且$I$在$\mathcal{T}'$上是正定的。因此$I$在$\mathcal{T}$上的指标与在$\mathcal{V}$上的指标相同，零空间也相同。
:::

::: proof
对$V \in \mathcal{V}$，设$X \in \mathcal{T}$是取值为$V(\tau_i)$的场。则$V = X + (V - X)$，且$V - X \in \mathcal{T}'$。同时属于两个空间的场在每一段上都是雅可比场，两端取值为$0$，所以它是$0$。在@eq:svar-parts中，对$I(X, Y)$所有项都消失。对$Y \in \mathcal{T}'$，@lem:svar-index-lemma的最后结论在每一段上成立，所以当$Y \ne 0$时$I(Y, Y) > 0$。

设$I$在子空间$N \subseteq \mathcal{V}$上负定。对$V = X + Y \in N$、$V \ne 0$，有$I(X, X) = I(V, V) - I(Y, Y) < 0$。因此$N$到$\mathcal{T}$的投影是单射，且$I$在其像上负定。所以$\mathcal{T}$上的指标不小于$\mathcal{V}$上的指标。它也不更大，因为$\mathcal{T} \subseteq \mathcal{V}$。若$X \in \mathcal{T}$属于$I$在$\mathcal{T}$上的零空间，则对所有$V \in \mathcal{V}$有$I(X, V) = 0$。反之，$\mathcal{V}$上零空间中的场是雅可比场（@lem:svar-null），所以它们属于$\mathcal{T}$。
:::

所以指标是有限的。它的定义不涉及划分，因此每个细划分都给出同一个数。

## 指标作为终点的函数

::: proof (@thm:svar-morse-index的证明)
*计划：设$i(t)$是$\gamma$在$[0, t]$上的指标。当$t$很小时它为$0$。我们证明：在时间$t_*$的左侧它不变，在$t_*$之后立即增加$m(t_*)$。*

对$t < \eta$，指标引理给出$i(t) = 0$。若$t < t'$，在$[0, t]$上两端为$0$的场可以用$0$延拓到$[0, t']$，且$I$的值不变。因此$i(t) \le i(t')$。

*一族二次型。* 固定$t_* \in (0, b]$。选取满足$j \ge 1$的$0 = \tau_0 < \dots < \tau_j < t_*$，使$\tau_0, \dots, \tau_j, t$对所有接近$t_*$的$t \in (0, b]$都是$[0, t]$的细划分。令$F = \gamma'(\tau_1)^\perp \oplus \dots \oplus \gamma'(\tau_j)^\perp$。对接近$t_*$的$x = (x_1, \dots, x_j) \in F$和$t$，令$X_t$是$[0, t]$上的分段雅可比场，满足$X_t(\tau_i) = x_i$和$X_t(t) = 0$，并令$Q_t(x) = I(X_t, X_t)$。由@lem:svar-broken和@lem:svar-null，$F$上的二次型$Q_t$的指标为$i(t)$，其零空间维数为$m(t)$。由@eq:svar-parts
$$ Q_t(x) = -\sum_{i=1}^{j} \langle \Delta X_t'(\tau_i), x_i \rangle . $$ {#eq:svar-form-family}
只有$X_t$的最后一段依赖$t$。设$C$和$S$是$Y'' + rY = 0$的矩阵解，分别满足$C(\tau_j) = 1$、$C'(\tau_j) = 0$、$S(\tau_j) = 0$、$S'(\tau_j) = 1$。矩阵$S(t)$可逆，最后一段的起始导数为$-S(t)^{-1} C(t) x_j$。所以$Q_t$连续地依赖$t$。

由西尔维斯特惯性定律（@thm:form-sylvester），$F = N \oplus N_0 \oplus P$，其中$Q_{t_*}$在$N$上负定、在$P$上正定，$N_0$是它的零空间，且这三个子空间关于$Q_{t_*}$两两正交。这里$\dim N = i(t_*)$，$\dim N_0 = m(t_*)$。

*左侧。* $N$的单位球面是紧的，所以当$t$接近$t_*$时，$Q_t$在$N$上负定。因此$i(t) \ge i(t_*)$。当$t < t_*$时，也有$i(t) \le i(t_*)$。所以当$t < t_*$接近$t_*$时，$i(t) = i(t_*)$成立。

*右侧，上界。* 当$t$接近$t_*$时，形式$Q_t$在$P$上正定。在其上负定的子空间与$P$只交于$0$。因此$i(t) \le \dim F - \dim P = i(t_*) + m(t_*)$。

*右侧，下界。* 设$t > t_*$接近$t_*$，并设$x \in N \oplus N_0$、$x \ne 0$。我们证明$Q_t(x) < 0$。用$0$把$X_{t_*}$延拓成$[0, t]$上的场$Y$。于是$I(Y, Y) = Q_{t_*}(x) \le 0$，且在$[0, \tau_j]$上$Y = X_t$。在$[\tau_j, t]$上两个场在端点处取值相同，且$X_t$是雅可比场。所以由指标引理$Q_t(x) \le I(Y, Y) = Q_{t_*}(x) \le 0$。假设两个不等号都取等号。则$x \in N_0$，且$Y = X_t$是$[\tau_j, t]$上的雅可比场。它在$[t_*, t]$上为$0$，所以它在$[\tau_j, t]$上为$0$。于是$X_{t_*}$；而因为$x \in N_0$，它是$[0, t_*]$上的雅可比场，在$[\tau_j, t_*]$上为$0$，从而处处如此。这与$x \ne 0$矛盾。所以$Q_t$在$N \oplus N_0$上负定，于是$i(t) \ge i(t_*) + m(t_*)$。

因此，当$t > t_*$接近$t_*$时，$i(t) = i(t_*) + m(t_*)$。所以$i$是左连续的分段常值函数，在每个共轭时刻$t_*$之后立即跃变$m(t_*)$。$b$之前各次跃变之和为@eq:svar-morse。
:::

## 球面

::: example ex:svar-sphere-index (球面上的指标)
在$S^n$上（$n \ge 2$），单位速度测地线上的共轭点出现在时刻$j\pi$，每个的重数为$n - 1$（@ex:jac-sphere）。所以长度为$L$的测地线的指标为$(n - 1) \cdot \#\{j \ge 1 : j\pi < L\}$。不用定理也能验证这一点。对于平行单位场$E \perp \gamma'$和$j \ge 1$，场$V_j = \sin\frac{j\pi t}{L} E$满足
$$ I(V_j, V_j) = \lambda_j \int_0^L |V_j|^2 \, dt , \qquad \lambda_j = \frac{j^2 \pi^2}{L^2} - 1 . $$ {#eq:svar-eigenvalues}
对一切$j$，以及$n - 1$个正交单位向量$E$，$V_j$场在$I$下两两正交。由傅里叶级数，每个$V \in \mathcal{V}$可写成和$\sum a_j V_j$，而$V'$是$a_j V_j'$在平均意义下的和。因此$I(V, V) = \sum a_j^2 I(V_j, V_j)$，指标是负特征值$\lambda_j$的个数，每个按其重数$n - 1$次计入（@fig:svar-index）。在$S^3$上，当$L = 3$、$4$、$7$和$10$时，它依次为$0$、$2$、$4$和$6$。
:::

::: figure fig:svar-index {fig=g8-svar-index width=1.0}
(a)@eq:svar-eigenvalues中的数$\lambda_1, \lambda_2, \lambda_3$随长度$L$变化的函数。在$L = j\pi$处，数$\lambda_j$取值为$0$。(b)$S^3$上长度为$L$的测地线的指标。在$\pi$的每个倍数处，它跳跃$2$；而在$L = j\pi$处，它仍取较低的值。
:::

所以，指标为正，当且仅当区间内部存在共轭点。若不存在共轭点，但$\gamma(b)$与$\gamma(0)$共轭，则对某个$V \ne 0$∈$\mathcal{V}$，$I(V, V) = 0$成立，此时二阶变分无法判定。

::: check chk:svar-index
1. 长度为$10$的测地线，在$\mathbb{R}^n$中的指标是多少？在$S^2 \times \mathbb{R}$中沿第一个因子的赤道大圆时，指标是多少？
2. $S^4$上一条长度恰为$2\pi$的测地线，其指标是多少？$I$的零空间维数是多少？
3. 指标定理的证明中，哪里用到了端点$b$处的重数不计入这一点？
:::
