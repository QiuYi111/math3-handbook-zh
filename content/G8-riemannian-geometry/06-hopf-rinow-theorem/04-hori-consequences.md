---
title: 初步推论
---

## 哪些流形是完备的

一个紧致连通流形是完备的，因此任意两点之间存在最短测地线。许多非紧致的流形也是完备的。

::: proposition prop:hori-homogeneous (齐性流形)
每一个齐次黎曼流形$M$都是完备的。
:::

::: proof
设 $p \in M$。存在一个 $\varepsilon > 0$，使得 $\exp_p$在 $B_{2\varepsilon}(0) \subset T_pM$上有定义。一个等距映射 $\varphi$满足 $\varphi(p) = q$，将测地线映射为测地线，因此 $\exp_q$在 $B_{2\varepsilon}(0) \subset T_qM$上有定义，且对每个 $q$具有相同的 $\varepsilon$。因此，一条单位速度的测地线若在时间 $t$有定义，则可延拓至时间 $t + \varepsilon$并回溯到 $t - \varepsilon$。所以其最大区间没有有限端点。
:::

兰兰所定义的左不变度量使李群成为齐次空间，因此是完备的。

::: proposition prop:hori-submanifold (闭子流形)
设$M$为一个完备的黎曼流形，设$N \subseteq M$为一个嵌入的子流形且是闭集。则$N$配备诱导度量后是完备的。
:::

::: proof
$N$的一个组成部分在$N$中是闭合的，因此它在$M$中也是闭合的。所以我们可以认为$N$与$M$是连通的。$N$中的曲线是$M$中长度相同的曲线，因此$d_M \le d_N$在$N$上成立。设$(x_k)$是$d_N$的一个柯西序列。它也是$d_M$的一个柯西序列，因此它有一个极限$x \in M$。由于$N$是闭集，故$x \in N$成立。$N$的拓扑是$M$所诱导的拓扑，且由$d_N$赋予（@thm:tlie-distance-metrizes）。因此$d_N(x_k, x) \to 0$成立。由@thm:hori-hopf-rinow可知，$N$是完备的。
:::

所以，$\mathbb{R}^3$中的抛物面是完备的。反之不成立（@exr:hori-closed-subset）。

一条曲线$c \colon [0, \infty) \to M$若离开每个紧集，则对每个紧集$K \subseteq M$，存在一个时间$T$，使得$c(t) \notin K$对$t \ge T$成立。

::: proposition prop:hori-divergent (离开每个紧集的曲线)
一个连通的黎曼流形$M$恰好在每条离开每个紧集的分段光滑曲线$c \colon [0, \infty) \to M$长度为无穷时是完备的。
:::

长度有限的曲线停留在某个闭球内。反过来，一条停止延伸的测地线会离开每个紧集，且长度有限。细节见@exr:hori-divergent。

## 紧致李群

::: corollary cor:hori-group-exp (紧群的指数映射)
设$G$是一个紧致连通李群。则$\exp \colon T_eG \to G$是满射的：每个元素都位于一个一参数子群上。
:::

::: proof
由@prop:rmet-biinvariant可知，$G$具有双不变度量。由@prop:rgeo-lie-group可知，经过$e$的测地线是曲线$t \mapsto \exp(tX)$。由于$G$是紧致的，该度量是完备的。由@thm:hori-hopf-rinow可知，每个$g \in G$都位于一条经过$e$的测地线上，因此$g = \exp(X)$对某个$X$成立。
:::

::: example ex:hori-sl2 (二元实数特殊线性群 SL(2, R))
由@prop:hori-homogeneous可知，$SL(2, \mathbb{R})$上的每个左不变度量都是完备的。因此每个元素都位于一条通过单位元$1$的测地线上。但该群的指数映射不是满射（@prop:lgp-sl2-not-onto）。设
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -\frac12 \end{pmatrix} , $$
并且假设 $g = \exp(X)$。那么 $h = \exp(\frac12 X)$是实矩阵，具有 $h^2 = g$。它与 $g$可交换，且 $g$有两个不同的特征值，因此 $h$是对角阵。其第一个元素 $a$满足 $a^2 = -2$，这不可能成立。

所以，无论取哪个左不变度量，经过$1$的测地线都不全是一参数子群。特别地，该群没有双不变度量，见@exr:rmet-sl2。
:::

## 使度量完备的一个因子

一个位于度量前的因子可以将缺失点移动到无穷远，正如$1/y^2$对平坦半平面在@ex:hori-powers中所做的那样。@fig:hori-conformal展示了这一点在圆盘中的情形。

::: theorem thm:hori-nomizu-ozeki (诺米祖与奥泽基)
设$(M, g)$为一个连通的黎曼流形。

1. 存在一个在$M$上的光滑函数$f > 0$，使得$f^2 g$是完备的。
2. 存在一个在$M$上的光滑函数$f > 0$，使得$f^2 g$的距离有界。
:::

::: proof
对$M$上的连续函数$\kappa \ge 0$，存在光滑函数$f > \kappa$。取紧支集的单位分解$(\psi_i)$（@thm:pou-partition-exists）、常数$c_i > \max_{\operatorname{supp} \psi_i} \kappa$以及$f = \sum_i c_i \psi_i$。

*第一部分.* 若$g$完备，则取$f = 1$。设$g$不完备。对$p \in M$，令$\rho(p)$为所有满足$\bar{B}_r(p)$紧致的$r > 0$的上确界。它为正数，因为小的闭球是紧致的。它是有限的：否则以$p$为中心的所有闭球都是紧致的，因此每个闭有界集都是紧致的，于是$g$完备。

函数$\rho$满足$|\rho(p) - \rho(q)| \le d(p, q)$。事实上，若$0 < r < \rho(p) - d(p, q)$，则$\bar{B}_r(q)$是紧集$\bar{B}_{r + d(p, q)}(p)$的闭子集。因此$\rho(q) \ge \rho(p) - d(p, q)$。所以$\rho$是连续的，但可能有尖角。选取一个光滑的$f > 1/\rho$，并令$d'$为$g' = f^2 g$的距离。我们断言：
$$ d'(p, q) < \tfrac13 \quad \Longrightarrow \quad d(p, q) < \tfrac12 \rho(p) . $$ {#eq:hori-third}
设$c$是从$p$出发的曲线，其$g$-长度为$\ell = \frac12 \rho(p)$。在$c$上成立$\rho \le \rho(p) + \ell = \frac32 \rho(p)$，因此$f > \frac{2}{3\rho(p)}$。于是$c$的$g'$-长度大于$\frac{2}{3\rho(p)} \cdot \frac{\rho(p)}{2} = \frac13$。一条$g$-长度大于$\ell$的曲线必有一段类似这样的结构。因此，从$p$到$q$的曲线，若其$g'$-长度小于$\frac13$，则其$g$-长度小于$\frac12\rho(p)$。这证明了@eq:hori-third。

设$(x_k)$是$d'$的柯西序列。存在一个$m$，使得对所有$k \ge m$都有$d'(x_m, x_k) < \frac13$。由@eq:hori-third可知，这些$x_k$位于以$x_m$为中心、半径为$\frac12\rho(x_m)$的闭$g$-球内，该集合是紧致的。因此存在一个收敛子列，且$(x_k)$收敛。两个距离都给出了$M$的拓扑，所以这对$d'$也成立。由@thm:hori-hopf-rinow可知，$g'$是完备的。

*第2部分.* 由第1部分，可取$g$为完备，因为两个因子的乘积仍是一个因子。固定$p \in M$，选取光滑函数$h$，使得对所有$x$都有$h(x) > d(p, x)$。令$f = e^{-h}$。对$x \in M$，设$\gamma \colon [0, r] \to M$是从$p$到$x$的单位速度最短$g$-测地线。则$d(p, \gamma(t)) = t$，所以$\gamma$在$f^2 g$处的长度为
$$ \int_0^r e^{-h(\gamma(t))} \, dt \le \int_0^r e^{-t} \, dt < 1 . $$ {#eq:hori-bounded}
所以在度量$f^2 g$下，任意两点的距离都小于$2$。
:::

::: figure fig:hori-conformal {fig=g8-hori-conformal width=1.0}
单位圆盘上的两种度量。从中心出发的八条射线上，圆点标出长度$1$。（a）平面的度量。每条射线在长度$1$处终止。圆的半径是$\frac12$。（b）度量$4|dx|^2/(1 - |x|^2)^2$，图中画出到中心距离为$1$、$2$、$3$、$4$的圆。每条射线长度无限。
:::

::: example ex:hori-bounded (平面上的一个有界度量)
在$\mathbb{R}^2$上取$g = |dx|^2/(1 + |x|^2)^2$。从$0$出发的每条射线（适当选取参数）都是长度为$\int_0^\infty \frac{ds}{1 + s^2} = \frac{\pi}{2}$的测地线。因此任意两点的距离小于$\pi$，$g$不完备。由@prop:tlie-round-metric可知，$4g$是在球极投影坐标下的单位球面圆度量。所以$(\mathbb{R}^2, g)$是半径为$\frac12$的球面去掉一点。
:::

::: check chk:hori-consequences
1. $\mathbb{R}^n \setminus \{0\}$在度量$|dx|^2/|x|^2$下是齐性的吗？它是完备的吗？
2. 设$M$为紧集，$g$是$M$上的一个度量。哪些度量$f^2 g$是完备的？
3. 对于平坦半平面$y > 0$，$\rho$和因子$f$分别是什么，使得$f > 1/\rho$？
:::
