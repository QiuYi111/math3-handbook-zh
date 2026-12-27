---
title: 切向测度
---

切平面是一个集合放大图的极限。我们现在对测度取这个极限。对于定义在 $\mathbb{R}^n$ 上的 Radon 测度 $\mu$，一个点 $x$ 和 $r > 0$，令
$$ \mu_{x,r}(A) = \mu(x + rA) , \qquad \int \varphi \, d\mu_{x,r} = \int \varphi \Big( \frac{y - x}{r} \Big) d\mu(y) . $$ {#eq:mdns-blow-up}
这是$\mu$在映射$\eta_{x,r}(y) = \frac{y - x}{r}$下的像。它是 Radon 测度，也是$\mu$在$x$处的*放大*。我们需要三条规则：
$$ \mu_{x,r}(\overline{B}(y, \varrho)) = \mu(\overline{B}(x + ry, r\varrho)) , \qquad (\mu_{x,r})_{y,\varrho} = \mu_{x + ry, \, r\varrho} , \qquad \operatorname{supp} \mu_{x,r} = \eta_{x,r}(\operatorname{supp} \mu) . $$ {#eq:mdns-blow-up-rules}

::: definition def:mdns-tangent-measure (切向测度)
设$\mu$是$\mathbb{R}^n$上的 Radon 测度，且$x \in \mathbb{R}^n$。称$\mathbb{R}^n$上的 Radon 测度$\nu \ne 0$为$\mu$在$x$处的**切向测度**，如果存在数$r_j > 0$满足$r_j \to 0$和$c_j > 0$，使得$c_j \, \mu_{x,r_j} \to \nu$弱星成立。所有这些测度的集合记作$\operatorname{Tan}(\mu, x)$。
:::

因子$c_j$可任意取。零测度不计，因为取足够小的因子，它在每一点都会出现。若$\nu \in \operatorname{Tan}(\mu, x)$，$c > 0$，$\varrho > 0$，则$c \, \nu \in \operatorname{Tan}(\mu, x)$，$\nu_{0,\varrho} \in \operatorname{Tan}(\mu, x)$：用因子$c \, c_j$，或用半径$\varrho \, r_j$。在$\mu$的支撑集之外的点处，集合$\operatorname{Tan}(\mu, x)$为空。

## 存在性

::: proposition prop:mdns-tangent-exists (切向测度存在)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度，设$s \ge 0$，且设$x$为一点，满足$0 < \Theta_*^s(\mu, x)$和$\Theta^{*s}(\mu, x) < \infty$。

1. 每个序列$r_j \to 0$都有子序列，使得$r_j^{-s} \mu_{x,r_j}$弱星收敛到某个切向测度$\nu$。对所有$\varrho > 0$
$$ \omega_s \, \Theta_*^s(\mu, x) \, \varrho^s \le \nu(\overline{B}(0, \varrho)) \le \omega_s \, \Theta^{*s}(\mu, x) \, \varrho^s . $$ {#eq:mdns-tangent-mass}
2. $\operatorname{Tan}(\mu, x)$的每个元素都是第 1 部分中的$c \, \nu$，其中$c > 0$，且极限为$\nu$。
:::

::: proof
*第 1 部分.* 令$\mu_j = r_j^{-s} \mu_{x,r_j}$。则$\mu_j(\overline{B}(0, \varrho)) = r_j^{-s} \mu(\overline{B}(x, \varrho r_j))$。当$j \to \infty$时，这些数的上极限至多为$\omega_s \Theta^{*s}(\mu, x) \varrho^s$，下极限至少为$\omega_s \Theta_*^s(\mu, x) \varrho^s$。所以每个球的质量有界，由@thm:hcov-weak-compactness知存在子列弱星收敛到极限$\nu$。由@prop:hcov-weak-limits知，紧集在极限中不损失质量，这就是@eq:mdns-tangent-mass中的下界。当$\varrho' > \varrho$时，由同一命题得$\nu(B(0, \varrho')) \le \omega_s \Theta^{*s}(\mu, x) \varrho'^s$。令$\varrho' \to \varrho$。下密度为正，所以$\nu \ne 0$。

*第 2 部分.* 设$c_j \mu_{x,r_j} \to \tau \ne 0$。取第 1 部分中的子列，并取函数$\varphi \in C_c(\mathbb{R}^n)$，使它在$\overline{B}(0, 1)$上满足$\varphi \ge 0$和$\varphi = 1$。则$\int \varphi \, d\mu_j \to \int \varphi \, d\nu > 0$，且$c_j r_j^s \int \varphi \, d\mu_j \to \int \varphi \, d\tau$。所以$c_j r_j^s$收敛到某个数$c$，且$\tau = c \, \nu$，其中$c > 0$，因为$\tau \ne 0$。
:::

::: example ex:mdns-corner (角点的切向测度与康托测度的切向测度)
*角点.* 设$E$是两条线段的并，它们有公共端点$0$，夹角在$(0, \pi)$内，且设$\mu = \mathcal{H}^1 \llcorner E$。设$V$是从$0$出发的射线的并，包含这两条线段。当$r$很小时，测度$r^{-1} \mu_{0,r}$和$\mathcal{H}^1 \llcorner V$在每个固定球上相同。所以$\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{H}^1 \llcorner V : c > 0 \}$。在线段的内点处，切向测度是该线段所在直线上$\mathcal{H}^1$的倍数。

*$0$处的康托测度.* 测度$2^k \nu_{0,3^{-k}}$给$[0, 1]$赋质量$1$，且使该处密度为$\nu$。在$[0, 3^k]$上，它是$3^k C$的自然测度，总质量为$2^k$。当$k \ge i$时，它们在$[0, 3^i]$上相同，因此收敛到测度$\nu^\infty$，其支撑集为$\bigcup_k 3^k C$。对序列$r_j \to 0$，写成$r_j = 3^{-k_j} \varrho_j$，其中$1 \le \varrho_j < 3$。取$\varrho_j$的子列，它收敛到某个$\varrho$，于是$2^{k_j} \nu_{0,r_j} = (2^{k_j} \nu_{0,3^{-k_j}})_{0,\varrho_j}$收敛到$(\nu^\infty)_{0,\varrho}$。所以$\operatorname{Tan}(\nu, 0) = \{ c \, (\nu^\infty)_{0,\varrho} : c > 0 , \, 1 \le \varrho < 3 \}$。$(\nu^\infty)_{0,\varrho}$的支撑集的间隙为$(3^k/\varrho, 2 \cdot 3^k/\varrho)$，而其他间隙$(a, b)$都不满足$b = 2a$。所以不同的$\varrho$给出不同的支撑集。@fig:mdns-tangent展示了这两种情形。
:::

::: figure fig:mdns-tangent {fig=n20-mdns-tangent width=0.95}
(a) 带角点的曲线，通过两个放大镜观察。极限是一条直线和一对射线。(b) $0$处的康托测度，取$r = 1$、$\frac12$、$\frac13$。第一幅图和第三幅图在$[0, 1]$上相同。
:::

对有限测度的$m$-可求长集$E$，由@thm:rcfb-tangent和第 2 部分知，在几乎每个$x \in E$处$\operatorname{Tan}(\mathcal{H}^m \llcorner E, x) = \{ c \, \mathcal{H}^m \llcorner T_xE : c > 0 \}$。若因子可任意取，逆命题不成立，如@pit:rcfb-factor所示。

## 移动中心

在角点处，切向测度$\mathcal{H}^1 \llcorner V$在其他点处的切向测度是直线，而这些直线不是$\mu$在该角点处的切向测度。我们将看到，这只会发生在零测集上。对不可测集$A$，我们也用$\mu(A)$表示其外测度，如第 1 章所述。

::: lemma lem:mdns-approach (集合中各方向上的点)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度，$A \subset \mathbb{R}^n$是任意集合。

1. 对$\mu$-几乎每个$a \in A$
$$ \lim_{r \to 0} \frac{\mu(A \cap \overline{B}(a, r))}{\mu(\overline{B}(a, r))} = 1 . $$ {#eq:mdns-outer-density}
2. 设$a \in A$满足@eq:mdns-outer-density，设$c_j \mu_{a,r_j} \to \nu$弱星收敛到$c_j > 0$，且$r_j \to 0$，再设$y \in \operatorname{supp} \nu$。则存在点$a_j \in A$满足$\frac{a_j - a}{r_j} \to y$，且$c_j \mu_{a_j,r_j} \to \nu_{y,1}$弱星成立。
:::

::: proof
*第1部分。* 只需对有界集 $A \cap B(0, k)$ 证明。设 $A$ 有界。存在 Borel 集 $G \supset A$，它是开集的交，且满足 $\mu(G) = \mu(A) < \infty$。对每个 Borel 集 $B$，都有 $\mu(A \cap B) = \mu(G \cap B)$。否则左边更小，于是 $\mu(A) \le \mu(A \cap B) + \mu(A \setminus B) < \mu(G \cap B) + \mu(G \setminus B) = \mu(G)$。所以可在 @eq:mdns-outer-density 的分子中用 $G$ 替换 $A$。现在对函数 $1_G$ 用 @cor:hcov-lebesgue-points，得到对 $G$ 的 $\mu$-几乎每一点，极限为 $1$。

*第二部分.* 设 $\delta \in (0, 1)$，且假设对于无穷多个 $j$，球 $B_j = B(a + r_j y, \delta r_j)$内不含 $A$中的任何点。当 $R = |y| + 1$时，球 $B_j$位于 $D_j = \overline{B}(a, R r_j)$内。因此 $\mu(A \cap D_j) \le \mu(D_j) - \mu(B_j)$，且
$$ c_j \, \mu(B_j) \le c_j \, \mu(D_j) \Big( 1 - \frac{\mu(A \cap D_j)}{\mu(D_j)} \Big) . $$
由弱星收敛，数$c_j \mu(D_j) = c_j \mu_{a,r_j}(\overline{B}(0, R))$有界。所以当$j$时，右边趋于$0$。但由@prop:hcov-weak-limits得$\liminf_j c_j \mu(B_j) \ge \nu(B(y, \delta)) > 0$，因为$y \in \operatorname{supp} \nu$。这矛盾。所以$a + r_j y$到$A$的距离除以$r_j$趋于$0$，于是可以选取点$a_j$。

代入 $y_j = \frac{a_j - a}{r_j}$。由 @eq:mdns-blow-up-rules可知 $\mu_{a_j,r_j} = (\mu_{a,r_j})_{y_j,1}$。对于 $\varphi \in C_c(\mathbb{R}^n)$，这给出
$$ \int \varphi \, d(c_j \mu_{a_j,r_j}) = \int \varphi(z - y_j) \, d(c_j \mu_{a,r_j})(z) \to \int \varphi(z - y) \, d\nu(z) = \int \varphi \, d\nu_{y,1} , $$
因为$\varphi(\cdot - y_j) \to \varphi(\cdot - y)$一致收敛，且支撑集都在同一个测度有界的紧集中。
:::

## 切测度的切测度

::: lemma lem:mdns-metric (弱星收敛的度量)
存在函数$\varphi_1, \varphi_2, \dots \in C_c(\mathbb{R}^n)$使得
$$ d(\mu, \nu) = \sum_{k=1}^\infty 2^{-k} \min \Big( 1, \Big| \int \varphi_k \, d\mu - \int \varphi_k \, d\nu \Big| \Big) $$
是$\mathbb{R}^n$上 Radon 测度集上的一个度量，且$\nu_j \to \nu$弱星当且仅当$d(\nu_j, \nu) \to 0$。用这个度量，该集合可分。
:::

::: proof
设$N \ge 1$。空间$C(\overline{B}(0, N))$可分（@cor:sw-separable），所以它在边界上为零的函数有可数稠密子集。把它们用$0$延拓。再加一个函数$h_N \in C_c(\mathbb{R}^n)$，使$0 \le h_N \le 1$且$h_N = 1$在$\overline{B}(0, N)$上。令$\varphi_1, \varphi_2, \dots$为所有这些函数，取遍所有$N$。

若$\nu_j \to \nu$弱*收敛，则由控制收敛定理对求和得到$d(\nu_j, \nu) \to 0$。反之，对每个$k$设$\int \varphi_k \, d\nu_j \to \int \varphi_k \, d\nu$成立。函数$h_N$表明$\nu_j(\overline{B}(0, N))$对所有$j$都被一个数$M_N$有界，且$\nu$亦然。令$\varphi \in C_c(\mathbb{R}^n)$在$B(0, N)$外恒为零。对$\varepsilon > 0$，从$N$族中选取$\varphi_k$，使其满足$|\varphi - \varphi_k| \le \varepsilon$。则$\limsup_j |\int \varphi \, d\nu_j - \int \varphi \, d\nu| \le 2 \varepsilon M_N$。所以$\nu_j \to \nu$。对$d(\mu, \nu) = 0$作同样的估计可得$\int \varphi \, d\mu = \int \varphi \, d\nu$对所有$\varphi$成立，故由@thm:rmk-riesz得到$\mu = \nu$。

映射$\mu \mapsto (\int \varphi_k \, d\mu)_k$以等距方式嵌入到所有实数列构成的空间中，该空间的度量为$\sum_k 2^{-k} \min(1, |a_k - b_k|)$。这个空间是可分的，其子集也是可分的。
:::

::: theorem thm:mdns-tangent-tangent (切测度的切测度)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度。对$\mu$几乎每一个$a$，对任意$\nu \in \operatorname{Tan}(\mu, a)$和任意$y \in \operatorname{supp} \nu$都有：

1. $\nu_{y,\varrho} \in \operatorname{Tan}(\mu, a)$ 对应每一个 $\varrho > 0$；
2. $\operatorname{Tan}(\nu, y) \subset \operatorname{Tan}(\mu, a)$.
:::

::: proof
第一步：$\varrho = 1$。假设在点$a$处有$\nu \in \operatorname{Tan}(\mu, a)$和$y \in \operatorname{supp} \nu$，且满足$\nu_{y,1} \notin \operatorname{Tan}(\mu, a)$。那么存在一个数$k \ge 1$，使得
$$ d(\nu_{y,1}, \, c \, \mu_{a,r}) \ge \tfrac1k \qquad \text{for all } c > 0 \text{ and } 0 < r < \tfrac1k . $$ {#eq:mdns-bad-point}
如果不是这样，那么对每个$k$，都存在$c_k > 0$和$r_k < \frac1k$，其距离小于$\frac1k$。因此$c_k \mu_{a,r_k} \to \nu_{y,1}$，而$\nu_{y,1} \ne 0$将是一个切线量。

设 $A_k$ 是满足如下条件的点 $a$ 的集合：存在一对 $(\nu, y)$，使 @eq:mdns-bad-point 成立。我们要证明外测度下 $\mu(A_k) = 0$。所以 $A_k$ 未必可测。由 @lem:mdns-metric，Radon 测度空间是可数个集合 $\mathcal{D}_1, \mathcal{D}_2, \dots$ 的并，每个的直径小于 $\frac{1}{2k}$。设 $A_{k,l}$ 是满足如下条件的 $a \in A_k$ 的集合：存在一对，且还有 $\nu_{y,1} \in \mathcal{D}_l$ 成立。只需对每个 $l$ 证明 $\mu(A_{k,l}) = 0$。

假设$\mu(A_{k,l}) > 0$。由@lem:mdns-approach可知，某个$a \in A_{k,l}$满足@eq:mdns-outer-density，这对集合$A_{k,l}$成立。取这对$(\nu, y)$作为该$a$对应的那一对，并令$c_j \mu_{a,r_j} \to \nu$。该引理还给出点$a_j \in A_{k,l}$，满足$c_j \mu_{a_j,r_j} \to \nu_{y,1}$。点$a_j$有其对应的一对$(\nu', y')$，且$\nu'_{y',1} \in \mathcal{D}_l$。因此$\nu'_{y',1}$与$\nu_{y,1}$之间的距离小于$\frac{1}{2k}$。将$a_j$处的@eq:mdns-bad-point代入，得到
$$ d(\nu_{y,1}, \, c_j \mu_{a_j,r_j}) \ge \tfrac1k - \tfrac{1}{2k} = \tfrac{1}{2k} \qquad \text{for all large } j . $$
这与收敛性相矛盾。

*步骤2：每一个$\varrho$。由@eq:mdns-blow-up-rules$\nu_{y,\varrho} = (\nu_{y,1})_{0,\varrho}$，且$\operatorname{Tan}(\mu, a)$对$\nu \mapsto \nu_{0,\varrho}$封闭。*

*步骤3：极限。* 设$\nu_i \in \operatorname{Tan}(\mu, a)$且$\nu_i \to \tau \ne 0$。对每个$i$，选取$c_i > 0$和$r_i < \frac1i$满足$d(\nu_i, c_i \mu_{a,r_i}) < \frac1i$。于是$c_i \mu_{a,r_i} \to \tau$，故$\tau \in \operatorname{Tan}(\mu, a)$。$\operatorname{Tan}(\nu, y)$中的一个元素正是这样的测度极限$c_i \, \nu_{y,\varrho_i}$，这些测度由步骤2是$\mu$在$a$处的切测度。
:::

## 如果密度存在

::: definition def:mdns-uniform (均匀分布测度)
一个在$\mathbb{R}^n$上的**均匀分布测度**$\nu \ne 0$若满足$\nu(\overline{B}(x, r)) = \nu(\overline{B}(y, r))$对所有$x, y \in \operatorname{supp} \nu$和所有$r > 0$成立。它被称为$s$-均匀，且常数为$c > 0$，当且仅当$\nu(\overline{B}(x, r)) = c \, r^s$对所有$x \in \operatorname{supp} \nu$和所有$r > 0$成立。
:::

$\mathbb{R}^n$上的勒贝格测度是$n$-均匀的，常数为$c = \omega_n$；$m$维平面上的$\mathcal{H}^m$是$m$-均匀的，常数为$c = \omega_m$。球面的表面测度是均匀分布的，但不对任何$s > 0$是$s$-均匀的，因为大球的测度保持不变。

::: proposition prop:mdns-uniform (密度使切测度均匀)
设$\mu$是$\mathbb{R}^n$上的 Radon 测度，且$s \ge 0$。设$E$为点$x$的集合，在这些点上密度$\Theta^s(\mu, x)$存在且$0 < \Theta^s(\mu, x) < \infty$。则对$\mu$-几乎每一个$a \in E$，$\mu$在$a$处的每个切测度都是$s$-均匀的。$r_j^{-s} \mu_{a,r_j}$的极限具有常数$c = \omega_s \Theta^s(\mu, a)$。
:::

::: proof
设有理数$q > 0$和整数$k, l \ge 1$，设$E_{q,k,l}$为点$x \in E$的集合，这些点满足
$$ \big| \mu(\overline{B}(x, r)) - q \, \omega_s r^s \big| \le \tfrac1l \, \omega_s r^s \qquad \text{for all } 0 < r < \tfrac1k . $$ {#eq:mdns-cuts}
对每个$x \in E$和每个$l$，存在$q$和$k$满足$x \in E_{q,k,l}$。由@lem:mdns-approach，几乎每个$a \in E$都满足@eq:mdns-outer-density，且对包含它的可数多个集合$E_{q,k,l}$都成立。固定这样的$a$，并令$\theta = \Theta^s(\mu, a)$。

设$\nu$是$r_j^{-s} \mu_{a,r_j}$的弱*极限，并设$y \in \operatorname{supp} \nu$、$\varrho > 0$和$l \ge 1$。选取$q$和$k$满足$a \in E_{q,k,l}$。则$|\theta - q| \le \frac1l$。该引理给出点$a_j \in E_{q,k,l}$，满足$r_j^{-s} \mu_{a_j,r_j} \to \nu_{y,1}$。当$j$足够大时，有$\varrho r_j < \frac1k$，所以在点$a_j$处，对半径$\varrho r_j$有@eq:mdns-cuts成立，且
$$ \big( \theta - \tfrac2l \big) \omega_s \varrho^s \le r_j^{-s} \mu(\overline{B}(a_j, \varrho r_j)) \le \big( \theta + \tfrac2l \big) \omega_s \varrho^s . $$
中间的数是$r_j^{-s} \mu_{a_j,r_j}$在$\overline{B}(0, \varrho)$上的测度。由@prop:hcov-weak-limits得
$$ \nu(B(y, \varrho)) \le \big( \theta + \tfrac2l \big) \omega_s \varrho^s , \qquad \nu(\overline{B}(y, \varrho)) \ge \big( \theta - \tfrac2l \big) \omega_s \varrho^s . $$
设$l \to \infty$。第一个界对每个$\varrho' > \varrho$也成立，且由$\varrho' \to \varrho$得到$\nu(\overline{B}(y, \varrho)) \le \theta \omega_s \varrho^s$。所以$\nu$是$s$-均匀的，常数为$\omega_s \theta$。由@prop:mdns-tangent-exists，在$a$处的其他切测度都是这种极限的倍数。
:::

::: check chk:mdns-tangent-measures
1. 求$\operatorname{Tan}(\mu, x)$，其中$\mu$是位于$x$处的点质量。
2. @prop:mdns-tangent-exists的哪一部分在下密度为$0$时失效？
3. 为何@thm:mdns-tangent-tangent的证明将测度空间划分为小集合？
:::
