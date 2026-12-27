---
title: 次可加序列
---

矩阵乘积的范数的对数，至多等于各矩阵范数的对数之和。轨道上的许多量都是这种类型，它们也有平均值。

## Fekete 引理

::: definition def:bkh-subadditive (次可加序列)
一个**次可加数列**是定义在$[-\infty, \infty)$上的数列$a_1, a_2, \dots$，满足对所有$m, n \ge 1$有$a_{m+n} \le a_m + a_n$。一个定义在系统上的函数的次可加序列是可测函数序列$g_1, g_2, \dots : X \to [-\infty, \infty)$，满足
$$ g_{m+n} \le g_m + g_n \circ T^m \quad \text{almost everywhere, for all } m, n \ge 1 . $$ {#eq:bkh-subadditive}
:::

若$g_n = S_n f$，则由@eq:bkh-cocycle可知@eq:bkh-subadditive成立且取等号。

::: lemma lem:bkh-fekete (Fekete 引理)
若$(a_n)$是次可加的，则$\frac{a_n}{n}$趋近于$\inf_{k \ge 1} \frac{a_k}{k}$，这是一个数或$-\infty$。
:::

::: proof
设 $k \ge 1$。写出 $n = qk + r$ 与 $1 \le r \le k$。然后写出 $a_n \le q a_k + a_r$。首先假设所有 $a_r$ 都是有限的。对于 $n \to \infty$，我们有 $\frac qn \to \frac1k$，且 $a_r$ 只取 $k$ 的值。因此对每个 $k$，有 $\limsup_n \frac{a_n}{n} \le \frac{a_k}{k}$，从而有 $\limsup_n \frac{a_n}{n} \le \inf_k \frac{a_k}{k} \le \liminf_n \frac{a_n}{n}$。若对某个 $j$ 有 $a_j = -\infty$，则对所有 $n > j$ 有 $a_n \le a_j + a_{n-j} = -\infty$，且两边均为 $-\infty$。
:::

## Kingman 定理

::: theorem thm:bkh-kingman (次可加遍历定理)
设$(g_n)$是定义在某个系统上的次可加函数序列，且$g_1^+ = \max(g_1, 0)$可积。则存在函数$g : X \to [-\infty, \infty)$，满足$g \circ T = g$和$g^+ \in L^1(\mu)$，使得
$$ \frac{g_n}{n} \to g \quad \text{almost everywhere} , \qquad \int g \, d\mu = \lim_{n \to \infty} \frac1n \int g_n \, d\mu = \inf_{n \ge 1} \frac1n \int g_n \, d\mu . $$ {#eq:bkh-kingman}
$\gamma$在@eq:bkh-kingman中的公共值可以是$-\infty$。如果$\gamma > -\infty$，那么$\frac{g_n}{n} \to g$在$L^1$中也成立。如果系统是遍历的，则$g = \gamma$几乎处处成立。
:::

这是 Kingman 的**次可加遍历定理**。证明参考 Steele [@steele1989]。其思路是将一条长轨道分割成若干段，在每一段上，$g_l$几乎达到其下极限所允许的程度。

::: proof
*化为 $g_n \le 0$。* 由 @eq:bkh-subadditive 得 $g_n \le S_n g_1 \le S_n g_1^+$。因此 $g_n^+$ 可积，且 $[-\infty, \infty)$ 中的数列 $a_n = \int g_n \, d\mu$ 是次可加的。由 @lem:bkh-fekete 得 $\frac{a_n}{n} \to \gamma = \inf_n \frac{a_n}{n}$。设 $g_n' = g_n - S_n g_1^+$。该序列是次可加的，且 $g_n' \le 0$ 几乎处处成立。在零测集上修改后可得 $g_n' \le 0$ 处处成立。由 @thm:bkh-birkhoff，$\frac1n S_n g_1^+$ 几乎处处且依 $L^1$ 范数收敛到某个可积的不变函数，该函数的积分为 $\int g_1^+ \, d\mu$。因此，$(g_n')$ 的定理可推出 $(g_n)$ 的定理。从现在起，设 $g_n \le 0$ 对所有 $n$ 成立。

*下极限是不变的。* 设 $g = \liminf_n \frac{g_n}{n} \in [-\infty, 0]$。由 $g_{n+1} \le g_1 + g_n \circ T$ 得 $g \le g \circ T$ 几乎处处成立，因为 $g_1 \le 0$。对每个有理数 $r$，集合 $\{ g > r \}$ 在相差一个零测集的意义下包含于 $T^{-1} \{ g > r \}$。两者测度相同，因此在相差零测集的意义下相等，于是 $g \circ T = g$ 几乎处处成立。如同证明 @lem:bkh-invariant 时一样，我们可以将 $g$ 在某个零测集上修改，使得 $g \circ T = g$ 处处成立。

*上极限。* 固定 $\varepsilon > 0$ 和 $K > 0$，令 $\bar g = \max(g, -K)$。对于 $L \ge 1$，令
$$ B = B_L = \big\{ x : g_l(x) > l \, (\bar g(x) + \varepsilon) \ \text{ for } 1 \le l \le L \big\} . $$
集合$B_L$随$L$增大而递减。它们的交集是零测集，因为$\bar g + \varepsilon > \liminf_l \frac{g_l}{l}$几乎处处成立。

点$x$中，若有某个$T^kx$违反不等式@eq:bkh-subadditive，这样的点构成零测集。对于该集合外的$x$和$n > L$，我们从左到右把$\{0, 1, \dots, n - 1\}$划分为若干块。假设所有小于$k$的数都已用过。若$k \le n - L$且$T^kx \notin B$，则由$\bar g(T^kx) = \bar g(x)$知存在$l \le L$，使得$g_l(T^kx) \le l \, (\bar g(x) + \varepsilon)$。我们取块$\{k, \dots, k + l - 1\}$，称其为好块。在其他情况下，我们只取单个数$k$。由@eq:bkh-subadditive，$g_n(x)$至多等于各块上的值$g_l(T^kx)$之和。这些单个数贡献$g_1(T^kx) \le 0$。设$q$为所有好块的总长度。则
$$ g_n(x) \le q \, (\bar g(x) + \varepsilon) \le q \, \bar g(x) + n \varepsilon , \qquad q \ge n - L - S_n 1_B(x) , $$
因为每一个单个数要么大于$n - L$，要么对应某个时刻$T^kx \in B$。由于$-K \le \bar g \le 0$，我们得到
$$ g_n(x) \le \big( n - L - S_n 1_B(x) \big) \, \bar g(x) + n \varepsilon \le n \, \bar g(x) + K L + K \, S_n 1_B(x) + n \varepsilon . $$
除以$n$。由@thm:bkh-birkhoff知，对几乎每一个$x$，
$$ \limsup_{n \to \infty} \frac{g_n(x)}{n} \le \bar g(x) + K \, \mathbb{E}[1_{B_L} \mid \mathcal{I}](x) + \varepsilon . $$
随着$L \to \infty$，这些条件期望递减，它们的积分$\mu(B_L)$趋于$0$。因此它们几乎处处趋于$0$。然后分别沿序列取$\varepsilon \to 0$和$K \to \infty$。由此得到$\limsup_n \frac{g_n}{n} \le g$几乎处处成立，且极限存在。

*积分。* 对函数$-\frac{g_n}{n} \ge 0$应用 Fatou 引理，得$\int g \, d\mu \ge \gamma$。另一方面，固定$m$和$K > 0$，令$u = \max(g_m, -K)$。这个$u$是有界的，且 $g_{nm} \le \sum_{j=0}^{n-1} u \circ T^{jm}$。映射$T^m$保持$\mu$。由@thm:bkh-birkhoff对$T^m$，平均值$\frac1n \sum_{j<n} u \circ T^{jm}$几乎处处收敛到某个函数，该函数的积分为$\int u \, d\mu$。因此$m \int g \, d\mu \le \int \max(g_m, -K) \, d\mu$。令$K \to \infty$。由单调收敛定理，对每个$m$都有$m \int g \, d\mu \le a_m$，所以$\int g \, d\mu \le \gamma$。

*在 $L^1$ 中收敛。* 设 $\gamma > -\infty$。令 $u_n = -\frac{g_n}{n} \ge 0$ 和 $u = -g$。则 $u_n \to u$ 几乎处处成立，且 $\int u_n \, d\mu \to \int u \, d\mu < \infty$。我们有
$$ \int \lvert u_n - u \rvert \, d\mu = \int (u_n - u) \, d\mu + 2 \int (u - u_n)^+ \, d\mu , $$
其中两项均为有限值。第二项由控制收敛定理趋于$0$，因为$0 \le (u - u_n)^+ \le u$。

*遍历情形。* 在遍历系统中，不变函数$g$几乎处处为常数。这个常数为$\int g \, d\mu = \gamma$，当$\gamma = -\infty$时也成立。
:::

若$g_1$可积且$g_n = S_n g_1$，则该定理就是@thm:bkh-birkhoff。

## 随机矩阵的乘积

设$M : X \to \mathbb{R}^{d \times d}$可测。沿$x$的轨道，我们依次从左侧乘以各矩阵：
$$ M^{(n)}(x) = M(T^{n-1}x) \cdots M(Tx) \, M(x) . $$ {#eq:bkh-product}
设$\lVert \cdot \rVert$为算子范数，$\log 0 = -\infty$和$\log^+ t = \max(\log t, 0)$。

::: corollary cor:bkh-furstenberg-kesten (矩阵乘积的增长)
设$\log^+ \lVert M \rVert$可积。则极限
$$ \lambda(x) = \lim_{n \to \infty} \frac1n \log \lVert M^{(n)}(x) \rVert \in [-\infty, \infty) $$ {#eq:bkh-exponent}
对几乎处处$x$存在，且$\lambda \circ T = \lambda$几乎处处成立。如果系统是遍历的，则$\lambda$几乎处处为常数，且
$$ \lambda = \inf_{n \ge 1} \frac1n \int \log \lVert M^{(n)} \rVert \, d\mu . $$ {#eq:bkh-exponent-inf}
:::

::: proof
设$g_n = \log \lVert M^{(n)} \rVert$。由@eq:bkh-product得$M^{(m+n)}(x) = M^{(n)}(T^m x) \, M^{(m)}(x)$。乘积的算子范数至多等于各矩阵范数之积，因此@eq:bkh-subadditive成立。函数$g_1^+ = \log^+ \lVert M \rVert$可积。应用@thm:bkh-kingman。
:::

遍历系统的常数$\lambda$是乘积的**最大李雅普诺夫指数**。换用另一个范数，只会使$\log \lVert M^{(n)} \rVert$改变一个常数以内，因此$\lambda$对每个范数都相同。在非遍历系统中，$\lambda(x)$可能依赖于$x$，如@ex:bkh-two-parts所示。Furstenberg 和 Kesten 于 1960 年证明了该定理 [@furstenbergkesten1960]，早于 Kingman 的定理为人所知 [@kingman1968]。对于独立同分布的矩阵，该系统是以矩阵代替数字的@cor:bkh-strong-law移位系统，并且是遍历的。

::: example ex:bkh-fibonacci (随机斐波那契数列)
设$x_{n+1} = x_n \pm x_{n-1}$，每个正负号的选取都像抛一枚均匀硬币。则
$$ \begin{pmatrix} x_{n+1} \\ x_n \end{pmatrix} = \begin{pmatrix} 1 & \pm 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} x_n \\ x_{n-1} \end{pmatrix} . $$
所有矩阵$M^{(n)}$都有行列式$\pm 1$，因此$\lVert M^{(n)} \rVert \ge 1$和$\lambda \ge 0$成立。由@eq:bkh-exponent-inf可知，每个$n$为$\lambda$提供一个上界，这是对$2^n$个乘积的平均值。$n = 1, 5, 10, 20$的界限为$0.4812$、$0.2380$、$0.1880$和$0.1587$。Viswanath@viswanath2000计算了$e^\lambda = 1.13198824\ldots$，并给出了所有误差的上界。所以$\lambda = 0.1239755\ldots$，且这些界限缓慢趋近于它。@fig:bkh-kingman展示了五个随机乘积。
:::

::: figure fig:bkh-kingman {fig=n16-bkh-kingman width=0.95}
五个随机乘积的$\frac1n \log \lVert M^{(n)} \rVert$，取自@ex:bkh-fibonacci中的矩阵，横轴为$n$（对数刻度）。虚线为$\lambda = 0.12397\ldots$。
:::

对于固定的$v$，向量$M^{(n)}(x) v$如何增长？这正是 Oseledets 定理所研究的问题，该定理找出乘积的所有指数。卷 N27 给出了证明。

::: check chk:bkh-kingman
1. 设 $a_n = \sqrt n$。数列是否是子可加的？$\frac{a_n}{n}$的极限是多少？
2. 给出一个系统和一个次可加序列，使得几乎处处有$g_1 = 0$，且$\frac{g_n}{n} \to -\infty$。
3. 设所有 $M(x)$ 均为矩阵 $A$。$\lambda$ 是什么？
:::
