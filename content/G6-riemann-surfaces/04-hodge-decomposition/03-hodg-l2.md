---
title: 平方可积形式
---

设$X$为黎曼曲面，无论紧致与否。记$A^1_c(X)$为$X$上具有紧支集的光滑$1$-形式构成的复向量空间。它有@def:sdf-inner-product的内积$\langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar\eta$，该内积在第一个位置上是线性的，范数为$\| \omega \|$。在局部坐标图中，由@eq:sdf-pointwise得$\omega \wedge \star \bar\eta = (P \bar R + Q \bar S) \, dx \wedge dy$，其中$\omega = P \, dx + Q \, dy$和$\eta = R \, dx + S \, dy$。这个空间不完备，因此一个能量趋于下确界的形式序列可能在它里面没有极限。我们把这些极限添加进去。

## 完备化

::: definition def:hodg-square-integrable (平方可积的1-形式) {lean="none: Mathlib has no space of square integrable 1-forms on a surface"}
空间$L^2(X)$是$A^1_c(X)$在度量$\| \omega - \eta \|$下的完备化（@def:cmpl-completion）。它的元素是$X$上的**平方可积 1-形式**。
:::

由@thm:cmpl-completion-exists，完备化存在且唯一。它的元素$\xi$是形式$\omega_n \in A^1_c(X)$的极限。当两个柯西序列的距离趋于$0$时，它们有相同的极限。向量空间运算和内积可以取极限：对$\xi = \lim \omega_n$和$\zeta = \lim \eta_n$，我们规定

$$ \xi + \zeta = \lim (\omega_n + \eta_n) , \qquad c \, \xi = \lim c \, \omega_n , \qquad \langle \xi, \zeta \rangle = \lim \langle \omega_n, \eta_n \rangle . $$

最后一个极限存在且与序列无关，因为根据柯西-施瓦茨不等式（@thm:cip-cauchy-schwarz）

$$ | \langle \omega_n, \eta_n \rangle - \langle \omega_m, \eta_m \rangle | \le \| \omega_n - \omega_m \| \, \| \eta_n \| + \| \omega_m \| \, \| \eta_n - \eta_m \| . $$ {#eq:hodg-pairing-limit}

内积的规则可以取极限，且$\langle \xi, \xi \rangle = \lim \| \omega_n \|^2$仅在$\xi = 0$时为$0$。所以$L^2(X)$是$\mathbb{C}$上的完备内积空间，且$A^1_c(X)$在其中稠密。特别地，若元素$\xi$对所有$\varphi \in A^1_c(X)$满足$\langle \xi, \varphi \rangle = 0$，则它是$0$。星算子保持范数，因此可延拓到$L^2(X)$，且满足$\star \star = -1$和$\langle \star \xi, \star \zeta \rangle = \langle \xi, \zeta \rangle$。

$L^2(X)$的元素目前只是柯西序列的一个类。它在一点处没有取值，也不必来自光滑形式。在平方环面上，设$h_n(x)$是周期为$1$、取值在$[0, 1]$中的光滑函数。让它们在$(0, \frac{1}{2})$上收敛到$1$，在$(\frac{1}{2}, 1)$上收敛到$0$，且对$m > n$，$h_n \ne h_m$只在总长度不超过$4/n$的区间上成立。则$\| h_n \, dx - h_m \, dx \|^2 \le 4/n$，极限是一个阶梯函数，而不是连续形式。

## 作为元素的光滑形式

在紧致曲面上，每个光滑形式都是$L^2(X)$的元素。在一般的$X$上，有限范数的形式也是。设$\omega$为光滑$1$-形式。$2$-形式$\omega \wedge \star \bar\omega$在局部坐标图中为$(|P|^2 + |Q|^2) \, dx \wedge dy$，因此它是$\ge 0$。令

$$ \| \omega \|^2 = \sup_\chi \int_X \chi \; \omega \wedge \star \bar\omega \in [0, \infty] , $$ {#eq:hodg-norm}

对所有具有紧支集的光滑$\chi \colon X \to [0, 1]$取下确界。对于$\omega \in A^1_c(X)$，这就是原来的范数。

::: lemma lem:hodg-embed (有限范数的光滑形式) {lean="none: the statement uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
设$\omega$是$X$上的光滑$1$-形式，且$\| \omega \| < \infty$。存在唯一的$\xi \in L^2(X)$，使得

$$ \langle \xi, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi \qquad \text{for all } \varphi \in A^1_c(X) . $$ {#eq:hodg-represents}

它的范数$\| \xi \| = \| \omega \|$。映射$\omega \mapsto \xi$是线性的且是单射。
:::

::: proof
唯一性成立，因为$A^1_c(X)$是稠密的。对于存在性，取紧集$K_1 \subseteq K_2 \subseteq \cdots$，其并集为$X$和$K_n \subseteq \operatorname{int} K_{n+1}$（@lem:pou-compact-exhaustion），以及在$K_n$上满足$\chi_n = 1$、支撑在$\operatorname{int} K_{n+1}$的光滑函数$\chi_n \colon X \to [0, 1]$（@prop:pou-cutoff）。令$I(\chi) = \int_X \chi \, \omega \wedge \star \bar\omega$。则$\chi_n \le \chi_{n+1}$，因此数值$I(\chi_n)$递增，且不超过$\| \omega \|^2$。每个$\chi$属于@eq:hodg-norm，其支撑包含于某个$K_n$，所以$I(\chi) \le I(\chi_n)$且$I(\chi_n) \to \| \omega \|^2$。

对于$m > n \ge 2$，函数$\chi_m - \chi_n$在$K_n$上和$K_{m+1}$外为$0$。所以$(\chi_m - \chi_n)^2 \le \chi_{m+1} - \chi_{n-1}$在每一点都成立，且

$$ \| \chi_m \omega - \chi_n \omega \|^2 \le I(\chi_{m+1}) - I(\chi_{n-1}) \to 0 . $$

所以$(\chi_n \omega)$是柯西序列。设$\xi$为它的极限。对于$\varphi \in A^1_c(X)$，对一切充分大的$n$，在$\varphi$的支集上有$\chi_n = 1$，所以$\langle \xi, \varphi \rangle = \lim \langle \chi_n \omega, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi$。由于$\chi_{n-1} \le \chi_n^2 \le \chi_n$，范数$\| \chi_n \omega \|^2 = I(\chi_n^2)$趋于$\| \omega \|^2$。

由@eq:hodg-represents，该映射是线性的。若$\omega(p) \ne 0$，取$p$处的隆起函数$\psi$。则$\langle \xi, \psi \omega \rangle = I(\psi) > 0$，所以$\xi \ne 0$。
:::

我们也把元素$\xi$写作$\omega$。更一般地，设$U \subseteq X$是开集，$\omega$是$U$上的光滑形式。若@eq:hodg-represents对所有支集在$U$中的$\varphi \in A^1_c(X)$成立，我们就说$\xi \in L^2(X)$*是$U$上的形式$\omega$*，或者说$\xi$在$U$上是光滑的。由证明的最后一步，此时$\omega$是唯一的。所以如果$\xi$在开覆盖的每个集合上都是光滑的，局部形式在重叠处一致，且由单位分解可知$\xi$在并集上是光滑的。

## 正交投影

这个核心工具在每个完备内积空间中都成立（@fig:hodg-projection）。若子空间$K$包含$K$中每个收敛序列的极限，则称它是闭的；$K^\perp$是对所有$k \in K$满足$\langle z, k \rangle = 0$的$z$的集合。

::: theorem thm:hodg-projection (投影定理)
设$V$是$\mathbb{R}$或$\mathbb{C}$上的完备内积空间，且设$K$是闭子空间。

1. 对每个$x \in V$，存在唯一的$k \in K$，使得对所有$k' \in K$都有$\| x - k \| \le \| x - k' \|$。
2. 这个$k$是$K$中具有$x - k \in K^\perp$的唯一元素。所以$V = K \oplus K^\perp$。
:::

::: proof
1. 设 $\delta = \inf_{k' \in K} \| x - k' \|$，并选取 $k_n \in K$ 满足 $\| x - k_n \| \to \delta$。在内积空间中，将左边的平方展开可得平行四边形法则
$$ \| u + v \|^2 + \| u - v \|^2 = 2 \| u \|^2 + 2 \| v \|^2 . $$ {#eq:hodg-parallelogram}
将其应用于$u = x - k_n$和$v = x - k_m$。于是$u + v = 2 (x - \frac{1}{2}(k_n + k_m))$，其中$\frac{1}{2} (k_n + k_m) \in K$，所以$\| u + v \|^2 \ge 4 \delta^2$和
$$ \| k_n - k_m \|^2 \le 2 \| x - k_n \|^2 + 2 \| x - k_m \|^2 - 4 \delta^2 \to 0 . $$ {#eq:hodg-minimizing}
所以$(k_n)$是一个柯西序列。由于$V$是完备的，它有一个极限$k$，且$k \in K$因为$K$是闭集。范数是连续的，所以$\| x - k \| = \delta$。如果$k'$是另一个距离为$\delta$的点，对$k$和$k'$同样的估计得到$\| k - k' \|^2 \le 0$。
2. 设$z = x - k$，并设$k' \in K$满足$k' \ne 0$，再设$c = \langle z, k' \rangle / \| k' \|^2$。则
$$ \delta^2 \le \| z - c k' \|^2 = \| z \|^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} = \delta^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} , $$
所以$\langle z, k' \rangle = 0$。因此$x = k + z$，且$z \in K^\perp$。如果也有一个这样的$x = k_1 + z_1$，则$k - k_1 = z_1 - z$既在$K$中，也在$K^\perp$中。所以它与自身正交，因而它是$0$。
:::

::: lean thm:hodg-projection
:::

::: figure fig:hodg-projection {fig=g6-hodg-projection width=0.9}
投影定理的证明。（a）$K$中离$x$最近的点$k$是垂足，而$k'$是$K$中的另一点。（b）$K$中两个几乎最近的点$k_n$和$k_m$。以$x - k_n$和$x - k_m$为边的平行四边形，其对角线为$2(x - b)$和$k_n - k_m$，其中$b$是$k_n$和$k_m$的中点。由于$\| x - b \| \ge \delta$，第二条对角线很短。
:::

完备性只用了一次，用于保证$(k_n)$的极限存在；这正是黎曼论证所缺少的一步。

## 两个正交子空间

记$f \colon X \to \mathbb{C}$中具有紧支集的光滑函数为$C^\infty_c(X)$。

::: definition def:hodg-exact-closure (空间 E 和 E⋆) {lean="none: the definition uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
空间$E \subseteq L^2(X)$是$\{ df : f \in C^\infty_c(X) \}$的闭包，$E^\star$是$\{ \star df : f \in C^\infty_c(X) \}$的闭包。
:::

两者都是闭子空间，且$\star E = E^\star$，$\star E^\star = E$。接下来的公式说明光滑形式与它们正交意味着什么。

::: proposition prop:hodg-orthogonal (正交性) {lean="none: the statement uses closures of spaces of exact forms among the square integrable 1-forms on a surface, which Mathlib does not have"}
1. $E$和$E^\star$是正交的。
2. 设$\omega$是开集$U \subseteq X$上的光滑$1$-形式，且$f \in C^\infty_c(U)$。则
$$ \int_U \omega \wedge \star \overline{df} = - \int_U \bar f \, d \star \omega , \qquad \int_U \omega \wedge \star \overline{\star df} = - \int_U \bar f \, d\omega . $$ {#eq:hodg-by-parts}
3. $U$上的光滑$1$-形式$\omega$是调和的，当且仅当对所有$f \in C^\infty_c(U)$，@eq:hodg-by-parts中的两个积分都是$0$。
:::

::: proof
*第二部分。* 由坐标卡中的公式，$\omega \wedge \star \eta$关于$\omega$和$\eta$是对称的。因此第一个被积函数是$d\bar f \wedge \star \omega = d(\bar f \star \omega) - \bar f \, d \star \omega$。第二个是$- \omega \wedge d\bar f = d\bar f \wedge \omega = d(\bar f \omega) - \bar f \, d\omega$，因为$\star \star = -1$。$\bar f \star \omega$和$\bar f \omega$在$U$中具有紧支集，所以由斯托克斯定理（@thm:stk-stokes），$d(\bar f \star \omega)$和$d(\bar f \omega)$的积分为$0$。

*第一部分.* 对于$g, f \in C^\infty_c(X)$，带有$\omega = dg$的第二个公式得到$\langle dg, \star df \rangle = - \int_X \bar f \, d(dg) = 0$。由@eq:hodg-pairing-limit可知，这一结果可推广至闭包。

*第三部分。* 如果$\omega$是调和的，则两边都等于$0$。反之，设在点$p$附近有$d\omega = h \, dx \wedge dy$，且$h(p) \ne 0$。取$p$处支集很小的鼓包函数$\psi$，满足$f = \psi h$，则$\int \bar f \, d\omega = \int \psi |h|^2 \, dx \, dy > 0$。对$d \star \omega$也有同样的论证。
:::

和$E \oplus E^\star$是闭的。因为若$e_n + e_n^\star$收敛，则$\| e_n - e_m \|^2 + \| e_n^\star - e_m^\star \|^2 = \| (e_n + e_n^\star) - (e_m + e_m^\star) \|^2 \to 0$，所以两部分都收敛。设$\mathcal{H}(X) = (E \oplus E^\star)^\perp$。由@thm:hodg-projection（@fig:hodg-three-spaces），

$$ L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X) . $$ {#eq:hodg-three-spaces}

由@prop:hodg-orthogonal可知，范数有限的光滑形式属于$\mathcal{H}(X)$当且仅当它是调和的：若$\omega$与所有$df$和$\star df$都正交，那么它也与它们的闭包正交。但$\mathcal{H}(X)$中的元素是抽象空间中的极限，目前还不能说明它就是一个形式。

::: figure fig:hodg-three-spaces {fig=g6-hodg-three-spaces width=0.62}
分解@eq:hodg-three-spaces画成三条互相正交的轴。平方可积的形式$\omega$是其投影$e$、$e^\star$和$h$之和。闭形式落在$E$和$\mathcal{H}(X)$张成的平面内。事实上，$E$和$E^\star$都是无限维的，而在紧致曲面上，$\mathcal{H}(X)$的维数是$2g$。
:::

::: check chk:hodg-l2
1. 下列形式$dx$、$dz/z$、$dz/z^2$和$e^{-|z|^2} dz$中，哪些在$\{ |z| > 1 \}$上具有有限范数？
2. 在正方形环面上，求$\omega = (1 + \cos 2 \pi x + \cos 2 \pi y) \, dx$在$E$、$E^\star$和$\mathcal{H}(X)$中的分量。
3. 证明@thm:hodg-projection时，哪里用到了$K$是子空间？哪里用到了它是闭的？
:::
