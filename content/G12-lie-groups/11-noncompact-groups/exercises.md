---
title: 练习
---

::: exercise exr:ncss-shear {level=1}
求$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$的因式分解$kan$、$kp$和$k_1Dk_2$。
:::

::: exercise exr:ncss-sopq {level=1}
设 $p, q \ge 1$、$p + q \ge 3$ 和 $S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$ 以及 $p$ 个符号 $+$。证明 $\theta X = SXS$ 是 $\mathfrak{so}(p, q)$ 的卡坦反演。求 $\mathfrak{k}$、$\mathfrak{p}$ 及其维数。
:::

::: exercise exr:ncss-ranks {level=1}
找出$\mathfrak{p}$的一个极大阿贝尔子空间，并求出$SL(n, \mathbb{C})$、$SO(1, n)_0$和$SU(p, q)$的实秩，不借助第11.8节的表格。
:::

::: exercise exr:ncss-permutation {level=1}
对于$g = \begin{pmatrix} 1 & 0 & 1 \\ 2 & 2 & 1 \\ 1 & 1 & 1 \end{pmatrix}$，求满足 $g \in BwB$ 的 $w$，从角点求出，也用列运算求出。其胞的维数是多少？
:::

::: exercise exr:ncss-so12 {level=2}
设$G = SO(1, 2)_0$，其坐标为$x_0, x_1, x_2$和$v = e_0 + e_1$。设$a_s$为满足$a_sv = e^sv$和$a_se_2 = e_2$的推进变换，并设
$$ n_x = \begin{pmatrix} 1 + \frac{x^2}{2} & -\frac{x^2}{2} & x \\ \frac{x^2}{2} & 1 - \frac{x^2}{2} & x \\ x & -x & 1 \end{pmatrix} . $$

1. 证明$n_x$构成$G$的子群，且$n_xv = v$和$a_sn_xa_s^{-1} = n_{e^sx}$成立。为什么$G = KAN$具有这些群？
2. 对于$g = ka_sn_x$，证明$e^s$是$gv$的第一个坐标。求在$e_0$和$e_2$所张成的平面内，由$u$给出的推进变换的因子。
:::

::: exercise exr:ncss-half-plane {level=2}
设$G = SL(2, \mathbb{R})$通过$\tau \mapsto \frac{a\tau + b}{c\tau + d}$作用在半平面和$\mathbb{R} \cup \{\infty\}$上。

1. 证明$B$是$\infty$的稳定子，且$K$在$\mathbb{R} \cup \{\infty\}$上作用传递。因此$G/B$是一个圆。
2. 证明：对于半平面中的每一个$\tau$，恰好有一个$AN$的元素将$i$映射到$\tau$。求出$\tau = 3 + 4i$的情况。
:::

::: exercise exr:ncss-roots-su21 {level=2}
设$H = E_{13} + E_{31} \in \mathfrak{su}(2, 1)$。求$\operatorname{ad} H$的特征子空间，并验证@ex:ncss-su21中的断言。
:::

::: exercise exr:ncss-order-three {level=2}
矩阵$c = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$在$SL(2, \mathbb{R})$中生成一个阶为$3$的群$C$。计算$S = \frac13\sum_{b \in C} bb^T$，并在行列式为$1$的正矩阵上求$p \mapsto \operatorname{tr}(Sp^{-1})$的最小值。利用该结果将$C$共轭至$SO(2)$。
:::

::: exercise exr:ncss-finite-field {level=2}
设$\mathbb{F}$是一个含有$q$个元素的域。证明$|BwB| = q^{\ell(w)}|B|$属于$SL(n, \mathbb{F})$。以两种方式计算$\mathbb{F}^n$的旗子数，并证明
$$ \sum_w q^{\ell(w)} = \prod_{i = 1}^n \frac{q^i - 1}{q - 1} . $$ {#eq:ncss-flag-count}
:::

::: exercise exr:ncss-ball-growth {level=2}
证明对于@ex:ncss-ball中的球，$\mu_G(B_r)/(\pi e^{2r}) \to 1$成立。然后用$|g| = (\sum g_{ij}^2)^{1/2}$代替$\lVert g \rVert$，精确计算$\{g : \log|g| \le r\}$的体积。
:::

::: exercise exr:ncss-big-cell {level=2}
设$w_0$为排列$j \mapsto n + 1 - j$。证明$g \in SL(n, \mathbb{R})$属于$Bw_0B$当且仅当对每个$j < n$，其左下$j \times j$角的行列式不为$0$。
:::

::: exercise exr:ncss-p-generates {level=3}
设$\mathfrak{g}$为简单且不紧致。证明$[\mathfrak{p}, \mathfrak{p}] = \mathfrak{k}$。因此$\mathfrak{p}$生成$\mathfrak{g}$。对于$\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$会怎样？
:::

::: exercise exr:ncss-overgroups {level=3}
设 $G = SL(3, \mathbb{R})$。证明包含 $B = MAN$ 的闭子群 $Q$ 为 $G$ 的四个群之一 $P_I$。
:::

::: exercise exr:ncss-normalizer {level=3}
证明$K$在$G$中的正规化子为其自身。
:::

::: exercise exr:ncss-kostant {level=4 source=kostant1973}
设$a = \exp H$，其中$H = \operatorname{diag}(t_1, \dots, t_n)$且$t_1 \ge \dots \ge t_n$属于$SL(n, \mathbb{R})$。对$k \in K$，令$y(k) \in \mathfrak{a}$为$ak$的$A$部分的对数。

1. 对于$n = 2$，证明$y(k)$恰好填满位于$\operatorname{diag}(t_1, t_2)$与$\operatorname{diag}(t_2, t_1)$之间的线段。
2. 对每一个$n$，证明$y(k)$位于点$wH$的凸包内，且满足$w \in W$。

科斯坦证明了$y(k)$填满整个凸包，并且对每个半单群$G$都成立。
:::

::: exercise exr:ncss-self-adjoint {level=4 source=mostow1955}
设$G \subseteq GL(n, \mathbb{R})$是连通李子群，其李代数$\mathfrak{g} \ne 0$是半单的。证明存在$h \in GL(n, \mathbb{R})$，使得$hGh^{-1}$包含每个$g^T$（每个$g$）。Look at $\mathfrak{k} \oplus i\mathfrak{p}$. 使用@thm:ccls-weyl-finite。莫斯托证明了：对所有实矩阵构成的、完全可约的代数群，这一结论都成立。
:::

::: exercise exr:ncss-hexagon {level=2 compute=true}
对$SL(3, \mathbb{R})$中的$a = \exp\operatorname{diag}(1, \frac14, -\frac54)$，对$2000$个随机旋转$k$，计算$ak$的$A$部分。把它们在对数画在平面$y_1 + y_2 + y_3 = 0$上，并与@exr:ncss-kostant比较。
:::

::: exercise exr:ncss-lean {level=2 lean=true}
设$F$为一个域，$g \in SL(2, F)$。在Lean中证明$g$是上三角矩阵，或$g = bwb'$满足$w = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$且$b, b'$为上三角矩阵，其行列式为$1$。
:::

::: lean exr:ncss-lean
:::
