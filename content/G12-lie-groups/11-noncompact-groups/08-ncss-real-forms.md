---
title: 实形式与酉表示
---

一个复单李代数$\mathfrak{l}$可以有多个实形式，也就是满足$\mathfrak{g}_{\mathbb{C}} \cong \mathfrak{l}$的实代数$\mathfrak{g}$。其中有一个是紧实的。我们列出经典代数的其他实形式。复代数本身也是实代数，因此也列入其中。

设$\mathbb{F}$为$\mathbb{R}$、$\mathbb{C}$或$\mathbb{H}$，其中$d = \dim_{\mathbb{R}}\mathbb{F}$。在$\mathbb{F}$上的矩阵从左侧作用于列向量，标量从右侧作用。我们使用这些实李代数。

- $\mathfrak{sl}(n, \mathbb{F})$：满足$\operatorname{Re}\operatorname{tr} X = 0$的$n \times n$矩阵$X$，并且当$\mathbb{F} = \mathbb{C}$时满足$\operatorname{tr} X = 0$。
- $\mathfrak{so}(p, q)$、$\mathfrak{su}(p, q)$、$\mathfrak{sp}(p, q)$：在$\mathbb{R}$上的$X$；$\mathbb{C}$；$\mathbb{H}$，其中$X^*S + SX = 0$，$S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$中有$p$个符号$+$和$q$个符号$-$。当$\mathbb{F} = \mathbb{C}$时，还满足$\operatorname{tr} X = 0$。
- $\mathfrak{sp}(2n, \mathbb{R})$：满足$X^TS + SX = 0$的$X$，其中$S = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，分块大小为$n$。
- $\mathfrak{so}^*(2n)$：在$\mathbb{H}$上的$n \times n$矩阵$X$，其中$X^*S + SX = 0$，$S = j \cdot 1$。

::: proposition prop:ncss-real-forms (经典群的限制根) {lean="none: the proof is long and is left to a later pass"}
表中的每个代数都是半单的，且$\theta X = -X^*$是卡坦对合。表格给出连通矩阵群的$K$、实秩和限制根。这里$i < j$，所有正负号都会出现，重数写在冒号之后。重数为$0$的根不列出。

| $\mathfrak{g}$ | $K$ | 秩 | 限制根 |
| --- | --- | --- | --- |
| $\mathfrak{sl}(n, \mathbb{F})$, $n \ge 2$ | $SO(n)$, $SU(n)$, $Sp(n)$ | $n - 1$ | $\pm(t_i - t_j) : d$ |
| $\mathfrak{so}(p, q)$, $1 \le p \le q$, $p + q \ge 3$ | $SO(p) \times SO(q)$ | $p$ | $\pm t_i \pm t_j : 1$, $\pm t_i : q - p$ |
| $\mathfrak{su}(p, q)$, $1 \le p \le q$ | $S(U(p) \times U(q))$ | $p$ | $\pm t_i \pm t_j : 2$, $\pm t_i : 2(q - p)$, $\pm2t_i : 1$ |
| $\mathfrak{sp}(p, q)$, $1 \le p \le q$ | $Sp(p) \times Sp(q)$ | $p$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(q - p)$, $\pm2t_i : 3$ |
| $\mathfrak{sp}(2n, \mathbb{R})$, $n \ge 1$ | $U(n)$ | $n$ | $\pm t_i \pm t_j : 1$, $\pm2t_i : 1$ |
| $\mathfrak{so}^*(2n)$, $n \ge 2$ | $U(n)$ | $r = \lfloor n/2 \rfloor$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(n - 2r)$, $\pm2t_i : 1$ |

若$\mathfrak{g}$是复半单代数，其紧实形式为$\mathfrak{u}$，且$\mathfrak{t}$是$\mathfrak{u}$中的极大阿贝尔子代数，则$\mathfrak{k} = \mathfrak{u}$、$\mathfrak{p} = i\mathfrak{u}$和$\mathfrak{a} = i\mathfrak{t}$。限制根是$\mathfrak{g}$在$\mathfrak{t}_{\mathbb{C}}$上的根，重数均为$2$。
:::

*证明计划：* 对某个实形式$\langle v, w \rangle = v^*Sw$的代数，只需给出一个证明。元素$X$与满足$\langle v, Xw \rangle$的实形式相同，其中带有对称性。

::: proof
*半单性。* 所有代数都包含$X^*$，其中$X$。在同构意义下，复化依次为第一行的$\mathfrak{sl}_n$、$\mathfrak{sl}_n \oplus \mathfrak{sl}_n$、$\mathfrak{sl}_{2n}$，以及之后的$\mathfrak{so}_{p + q}$、$\mathfrak{sl}_{p + q}$、$\mathfrak{sp}_{2(p + q)}$、$\mathfrak{sp}_{2n}$和$\mathfrak{so}_{2n}$。对于$\mathbb{H}$，使用@prop:gliea-quaternionic：$M(n, \mathbb{H})$是$M(2n, \mathbb{C})$中与一个反线性映射可交换的实形式。将$v^*Sw$限制在$j$部分，得到$\mathbb{C}^{2n}$上的复双线性型。当$S = \operatorname{diag}(\pm1)$时它是交错的，当$S = j \cdot 1$时它是对称的，而$\mathfrak{g}$由保持该型的四元数矩阵组成。这些复代数是半单的（@ex:kill-semisimple）。因此$\mathfrak{g}$的中心是$0$，于是@prop:ncss-star适用。

*第一行。* 采用@ex:ncss-roots-sln的证明，其中$\mathfrak{g}_\alpha = \mathbb{F}E_{ij}$。若一个厄米矩阵与一个对角元互不相同的实对角矩阵可交换，则它是对角矩阵，且其对角元都是实数。

*各向同性向量。* 在其他行中，$S^* = \varepsilon S$和$S^*S = 1$，最后两行取$\varepsilon = -1$，其余行取$\varepsilon = 1$。我们找到向量$v_i^+$、$v_i^-$（$1 \le i \le r$），以及其余空间$V_0$，满足$\langle v_i^+, v_i^+ \rangle = \langle v_i^-, v_i^- \rangle = 0$和$\langle v_i^+, v_i^- \rangle \ne 0$。所有这些直线关于由$v^*w$给出的型都彼此正交，不同的配对和$V_0$对该型也成立。对于$S = \operatorname{diag}(\pm1)$，取$v_i^\pm = e_i \pm e_{p + i}$。对于$\mathfrak{sp}(2n, \mathbb{R})$，取$e_i$和$e_{n + i}$。对于$\mathfrak{so}^*(2n)$，取$v_l^\pm = e_{2l - 1} \pm e_{2l}i$（$1 \le l \le r$），其中四元数为$i$，并且$(e_1 + e_2i)^*S(e_1 + e_2i) = j - iji = 0$。其余空间$V_0$的维数为$q - p$，$0$和$n - 2r \le 1$。设$Hv_i^\pm = \pm t_iv_i^\pm$和$HV_0 = 0$。这些$H$是厄米矩阵，属于$\mathfrak{g}$，并张成一个阿贝尔空间$\mathfrak{a} \subseteq \mathfrak{p}$，其维数为$r$。

*极大性。* 设$X \in \mathfrak{p}$与$\mathfrak{a}$可交换。它保持这些直线和$V_0$。在$v_i^\pm$上，它是满足$c_i^\pm$的实数，因为它是厄米矩阵。由$\langle v_i^+, v_i^- \rangle \ne 0$，得到$c_i^- = -c_i^+$。在$V_0$上，矩阵$S$为$\pm1$或$j$。若它为$\pm1$，则$X^* = -X$，因此在$X = 0$处成立。若它为$j$，则$X$是满足$2xj = 0$的实数$x$。所以$X \in \mathfrak{a}$。

*根。* 对$X \in \mathfrak{g}$，设$\beta_X(v, w) = \langle v, Xw \rangle$。这给出所有关于$w$为线性的形式，并满足$\beta(w, v) = -\varepsilon\overline{\beta(v, w)}$。还有$\beta_{[H, X]}(v, w) = -\beta_X(Hv, w) - \beta_X(v, Hw)$。因此，如果$\beta_X$仅在$H$的两个特征空间上非零，对应的特征值为$\mu$和$\nu$，那么$X$的权为$-(\mu + \nu)$。对于$i \ne j$，它在$v_i^\pm, v_j^\pm$上的值可以是$\mathbb{F}$中的任意元素，从而得到$\pm t_i \pm t_j$，重数为$d$。在$v_i^\pm$和$V_0$上的值给出$\pm t_i$，重数为$d \dim V_0$。在$v_i^\pm, v_i^\pm$上的值$c$满足$c = -\varepsilon\bar c$。对于$\varepsilon = 1$，它是虚值，有$d - 1$个维数；对于$\varepsilon = -1$，它是实值。这给出$\pm2t_i$。对于$\mathbb{F} = \mathbb{C}$，条件$\operatorname{tr} X = 0$只去掉权$0$的一部分。

*群$K$。* 它的李代数由满足$X^* = -X$的$X \in \mathfrak{g}$组成。在第一行中，这就是$SO(n)$、$SU(n)$或$Sp(n)$的代数。在其他行中，该条件意味着$X^* = -X$和$SX = XS$。对于$S = \operatorname{diag}(\pm1)$，它们是由分块组成的成对块。在最后两行中，$X$与$S$可交换，并且$S$和实数生成$\mathbb{C}$的一个副本，于是我们得到$\mathfrak{u}(n)$。

*复代数。* 由@cor:ncss-compact-forms的证明可知，$\mathfrak{u}$的共轭是一个卡坦对合。其余部分是$\mathfrak{g}$的根分解，各根空间的复维数为$1$。
:::

每一行都通过检验：$\dim\mathfrak{p}$等于秩加上正根重数之和。对于$\mathfrak{su}(p, q)$，它等于$2pq$。

有些小代数不在列表中或重复出现。代数$\mathfrak{so}(1, 1)$、$\mathfrak{so}^*(2)$和$\mathfrak{so}(2, \mathbb{C})$是阿贝尔的。代数$\mathfrak{so}(2, 2) \cong \mathfrak{sl}(2, \mathbb{R}) \oplus \mathfrak{sl}(2, \mathbb{R})$、$\mathfrak{so}^*(4) \cong \mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$和$\mathfrak{so}(4, \mathbb{C})$不是单代数。在$3$维时，我们有$\mathfrak{su}(1, 1) \cong \mathfrak{so}(1, 2) \cong \mathfrak{sp}(2, \mathbb{R}) = \mathfrak{sl}(2, \mathbb{R})$。

我们不加证明地指出，经典列表是完备的[@cartan1914；@helgason2001]。五个例外复代数共有$12$个非紧实形式：对应$G_2$的有一个，对应$F_4$的有两个，对应$E_6$的有四个，对应$E_7$的有三个，对应$E_8$的有两个。这五个代数本身作为实代数，不计入这$12$个。

## $SL(2, \mathbb{R})$的共轭类 {#sec:ncss-classes}

在$SL(2, \mathbb{R})$中，没有一个阿贝尔子群包含所有共轭类（@fig:ncss-classes）。设$g \in SL(2, \mathbb{R})$的迹为$s$，则其特征值是$\lambda^2 - s\lambda + 1$的零点。

1. 设$|s| > 2$。此时有两个实特征值。我们可以对特征向量进行缩放，因此$g$在$SL(2, \mathbb{R})$中与$\operatorname{diag}(\lambda, 1/\lambda)$共轭。每个$s$对应一个共轭类。这个共轭类包含$A$或$-A$。
2. 设$|s| < 2$。则$g$的特征值为$e^{\pm i\varphi}$，其中$0 < \varphi < \pi$。它与转角为$\varphi$或$-\varphi$的旋转矩阵共轭。这两个旋转矩阵在$GL(2, \mathbb{R})$中由$D = \operatorname{diag}(1, -1)$共轭。它们在$SL(2, \mathbb{R})$中不共轭：将其中一个共轭到另一个的每个$GL(2, \mathbb{R})$中的矩阵，都是$D$乘以一个与这些旋转矩阵可交换的矩阵$x + yJ$，并且$\det D(x + yJ) = -(x^2 + y^2) < 0$。因此每个$s$对应两个共轭类，且都包含$K$。
3. 设$s = 2$和$g \ne 1$。则$g$与$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$或其逆矩阵共轭。二者由$D$共轭，与它们可交换的矩阵行列式为$x^2 > 0$。因此对于$s = 2$，有三个共轭类，其中包括$1$所在的类。对于$s = -2$，还有另外三个，是上述三个的相反数。

::: figure fig:ncss-classes {fig=g12-ncss-classes width=0.72}
$SL(2, \mathbb{R})$的共轭类。在单位圆盘外的点$(\frac12\operatorname{tr} g, \frac12(g_{12} - g_{21}))$处画出矩阵$g$。每条竖直线，或磁盘截出的每条直线的一半，构成一个共轭类。经过点$1$和$-1$的直线各有三个共轭类。
:::

## 酉表示 {#sec:ncss-unitary}

由第5章，紧群的每个表示对某个内积都是酉表示。非紧单群则相反。

::: proposition prop:ncss-no-unitary (没有有限维的酉表示) {lean="none: the proof needs the differential of a continuous homomorphism of Lie groups, which Mathlib does not have"}
设$G$连通，$\mathfrak{g}$为单李代数且非紧。那么每个连续同态$\pi \colon G \to U(n)$都是平凡的。
:::

::: proof
由@thm:gexp-continuous-smooth，$\pi$是光滑的。$d\pi$的核是一个理想，因此它是$\mathfrak{g}$或$0$。假设它是$0$，并取$b(X, Y) = -\operatorname{tr}(d\pi(X)d\pi(Y))$。对于$X \ne 0$，矩阵$d\pi(X)$是反对埃尔米特的，且不是$0$，所以$b(X, X)$是其各元素绝对值平方之和。因此$b$是$\mathfrak{g}$上的内积，且$b([X, Y], Z) = -b(Y, [X, Z])$。因此$\operatorname{ad} X$对$b$是斜对称的，且对所有$X$，$\kappa(X, X) = \operatorname{tr}((\operatorname{ad} X)^2) \le 0$。但$\mathfrak{p} \ne 0$，且在那里的$\kappa > 0$。所以$d\pi = 0$，并且在$\exp\mathfrak{g}$生成的群上$\pi = 1$，该群是$G$。
:::

因此$SL(2, \mathbb{R})$在$\mathbb{C}^2$上的表示对任何内积都不是酉的。$G$存在非平凡的酉表示，例如在$L^2(G)$上，但它们是无限维的。N26卷研究了这些表示。

::: check chk:ncss-real-forms
1. 求出$K$、$\mathfrak{sp}(1, 1)$的实秩和受限根。哪个代数$\mathfrak{so}(p, q)$具有相同的数值？
2. $\operatorname{diag}(2, \frac12)$在$SL(2, \mathbb{R})$中是否与它的逆共轭？
3. @prop:ncss-no-unitary的哪一个假设对$SU(2) \times SL(2, \mathbb{R})$不成立？
:::
