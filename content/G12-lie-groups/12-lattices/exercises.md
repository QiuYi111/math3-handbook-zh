---
title: 练习
---

::: exercise exr:mahl-points {level=1}
求具有以下基的格子所对应的$\mathcal{F}$中的点：(a) $(1, 0)$，$(0, 1)$；(b) $(3, 1)$，$(1, 2)$；(c) $(3, 0)$，$(1, 1)$；(d) $(2, 0)$，$(1, \sqrt3)$。（格子的形状与它的协体积无关。）
:::

::: exercise exr:mahl-reduce {level=1}
用@alg:mahl-reduce约化基底$(13, 5)$、$(8, 3)$。这是什么格子？怎样不用算法看出这一点？
:::

::: exercise exr:mahl-not-lattice {level=1}
设$\Gamma \subset SL(2, \mathbb{R})$是由满足$m \in \mathbb{Z}$的矩阵$\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$组成的群。证明$\Gamma$是离散的，但它不是$SL(2, \mathbb{R})$中的格。
:::

::: exercise exr:mahl-hexagonal {level=1}
设 $\tau \in \mathcal{F}$。

1. 证明格$\mathbb{Z} + \mathbb{Z}\tau$有$2$、$4$或$6$个最短向量，并找出每种情形在何时发生。
2. 证明：设一个元素属于$SL(2, \mathbb{Z})$，且不是$\pm I$。那么它固定$\tau$的充要条件是$\tau = i$或$\tau$是$\mathcal{F}$的一个角点。
3. $X_2$中的格点中，具有最大$\ell$的格点有多少个最短向量？
:::

::: exercise exr:mahl-cocompact {level=2}
设$\Gamma$是李群$G$的离散子群，且$G/\Gamma$是紧致的。证明$G$是单模的，且$\Gamma$是$G$中的格。（取$u \ge 0$在$C_c(G)$中，使得对所有$g$都有$\sum_\gamma u(g\gamma) = 1$。对于右 Haar 测度$\nu$，证明$\int u \, d\nu$对所有这样的$u$都取同一个数。）
:::

::: exercise exr:mahl-finite-index {level=2}
设$G$为一个单模李群，其拓扑具有可数基，设$\Gamma$为一个离散子群，设$\Gamma' \subseteq \Gamma$为一个有限指数的子群$m$。证明$\operatorname{covol}(\Gamma') = m\operatorname{covol}(\Gamma)$。因此$\Gamma'$是晶格当且仅当$\Gamma$是晶格。
:::

::: exercise exr:mahl-unipotent {level=2}
设$N$是实数上$n \times n$上三角矩阵组成的群，其对角元为$1$。证明$N$中元素为整数的矩阵在$N$中构成一个紧致格。
:::

::: exercise exr:mahl-short {level=2}
再从$\mathcal{F}$的一部分的面积重新证明@eq:mahl-short。然后对$1 \le r \le (4/3)^{1/4}$证明：【待补】
$$ \lambda_1(\ell < r) = \frac6\pi\Big( \arcsin x_0 + r^2\big( \tfrac12 - x_0 \big) \Big) , \qquad x_0 = \sqrt{1 - r^{-4}} . $$ {#eq:mahl-short-long}
:::

::: exercise exr:mahl-bounded-basis {level=2}
证明：一个集合$M \subseteq X_n$的闭包是紧致的，当且仅当存在一个数$R$，使得每一个$\Lambda \in M$都有一个基，其所有向量的长度都不超过$R$。
:::

::: exercise exr:mahl-forms {level=2}
1. 设$p$是除以$4$余$3$的素数。证明$x^2 + y^2 = pz^2$除了$(0, 0, 0)$之外没有整数解。
2. 求$x^2 + y^2 = 5z^2$的一个满足$z = 1$的解。对于型$x^2 + y^2 - 7z^2$和$x^2 + y^2 - 5z^2$，@thm:mahl-anisotropic说明了什么？
:::

::: exercise exr:mahl-quadratic {level=2}
设$\alpha$是$aX^2 - bX + c$的一个无理根，其中$a \ne 0$、$b$、$c$为整数，$\alpha'$是另一个根。设$Q(m, q) = am^2 + bmq + cq^2$。

1. 证明$Q(m, q) = a(m + q\alpha)(m + q\alpha')$，并且对满足$(m, q) \ne (0, 0)$的整数，有$\ne 0$。
2. 求一个矩阵$M = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}\begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}$，使得对所有$t$，$M^{-1}g_tM$都保持$Q$。
3. 由@thm:mahl-anisotropic推出$\alpha$是难以有理逼近的。
:::

::: exercise exr:mahl-sol {level=3}
设 $G = \mathbb{R}^2 \rtimes \mathbb{R}$，其乘积为 $(v, s)(w, t) = (v + g_sw, s + t)$，其中 $g_s = \operatorname{diag}(e^s, e^{-s})$。设 $S = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$。选取 $P$ 和 $T > 0$ 满足 $PSP^{-1} = g_T$，并证明 $\Gamma = \{ (Pm, kT) : m \in \mathbb{Z}^2, k \in \mathbb{Z} \}$ 是 $G$ 中的一个紧致共轭格。与 @ex:mahl-axb-none 相比较。
:::

::: exercise exr:mahl-cusp-measure {level=3}
设$n \ge 2$。证明存在数$0 < c < C$，使得对$0 < r \le 1$有$cr^n \le \lambda_1(\ell < r) \le Cr^n$。由此推出$X_n$不是紧致的。（先证明$a_1^n = \prod_i t_i^{n - i}$。下界要用$\mathfrak{S}$中满足$\frac12 \le t_i \le 1$的部分，其中$i \ge 2$。）
:::

::: exercise exr:mahl-free {level=3}
设$U = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$和$L = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$，并设$F$是它们生成的群。

1. 证明$F$是一个自由群，其自由生成元为$U$和$L$。（观察平面上的集合$|x| > |y|$和$|x| < |y|$。）
2. 证明$F$是$SL(2, \mathbb{Z})$中这样的矩阵组成的集合：非对角元素为偶数，且对角元素除以$4$的余数为$1$。
3. 推得$F$是$SL(2, \mathbb{R})$中的格点。
:::

::: exercise exr:mahl-density {level=4 source=siegel1945b}
设$n \ge 2$。利用@thm:mahl-siegel-formula和马勒准则证明：$\mathbb{R}^n$中存在某个格，以它的点为中心等半径地放置球，密度至少为$2\zeta(n)/2^n$。在$n = 2$时，与六角格作比较。
:::

::: exercise exr:mahl-matrix {level=4 source=dani1985}
令$A$为实$m \times n$矩阵。若存在$c > 0$，使得对所有$q \in \mathbb{Z}^n \setminus \{0\}$和$p \in \mathbb{Z}^m$都有$|Aq + p|^m|q|^n \ge c$，则称其为坏逼近的。令
$$ \Lambda_A = \begin{pmatrix} I & A \\ 0 & I \end{pmatrix}\mathbb{Z}^{m + n} , \qquad g_t = \begin{pmatrix} e^{t/m}I & 0 \\ 0 & e^{-t/n}I \end{pmatrix} . $$ {#eq:mahl-matrix-flow}
证明$\{ g_t\Lambda_A : t \ge 0 \}$在$X_{m + n}$中的闭包是紧致的，当且仅当$A$是难以有理逼近的。
:::

::: exercise exr:mahl-law {level=2 compute=true}
用@alg:mahl-sample画出$100000$个随机格子。将满足$\ell < r$的比例与$r = 0.5$、$1$、$1.02$和$1.05$时的精确概率进行比较。
:::

::: exercise exr:mahl-lean {level=1 lean=true}
在 Lean 中证明：满足$x^2 + y^2 = 3z^2$的整数全都是$0$。
:::

::: lean exr:mahl-lean
:::
