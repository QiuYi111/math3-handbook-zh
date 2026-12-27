---
title: 链接：ℂ 上的浸没
---

本节面向已从G4中了解流形的读者。后续章节不依赖本节内容。

## 光滑态射与浸没 {#sec:smo-link-g4-submersions link=G4}

本节中所有方案均为$\mathbb{C}$上的有限型方案。对于$X = V(h_1, \dots, h_m) \subseteq \mathbb{A}^N_{\mathbb{C}}$，闭点构成的集合$X(\mathbb{C})$是$\mathbb{C}^N$的子集，并具有通常拓扑。两个此类方案之间的态射由多项式给出，因此在复点上连续。故该拓扑与嵌入无关，我们可以将其粘合到所有$X$上。若$X$在$\mathbb{C}$上光滑，则$X(\mathbb{C})$是一个复流形。对于仿射代数簇，这一结论见G7第5.8节（@sec:tspc-link-g4）。这里给出相对情形。

::: proposition prop:smo-submersion (浸没) {lean="none: the statement compares with the submersions of G4, a link that is left to a later pass"}
设$f : X \to S$是光滑概型之间的态射，这些概型定义在$\mathbb{C}$上，且$x \in X(\mathbb{C})$成立。则$f$在$x$处光滑，当且仅当全纯映射$X(\mathbb{C}) \to S(\mathbb{C})$在$x$处是浸没。此时，在$x$附近取适当的局部坐标，它就是投影$\mathbb{C}^{e + d} \to \mathbb{C}^e$，其中$d$是相对维数。若$f$在$x$处 étale，则它是从$x$的某个邻域到某个开集的双全纯映射。
:::

*从光滑到浸没。* 在$s = f(x)$附近，设$S = V(h) \subseteq \mathbb{C}^m$。在$x$附近，设$X$由$S$上的方程$f_1, \dots, f_r$给出，坐标为$x_1, \dots, x_n$，如@eq:smo-standard所述。$f_i$的系数是坐标$c \in \mathbb{C}^m$的多项式。因此可以把$f_i$看作$\mathbb{C}^m \times \mathbb{C}^n$上的多项式。矩阵$(\partial f_i/\partial x_j)_{i, j \le r}$在$x$处可逆。由 N2 的@thm:implicit-function知，方程$f_1 = \dots = f_r = 0$在$x$附近等价于
$$ (x_1, \dots, x_r) = G(c, x_{r + 1}, \dots, x_n) $$
并有一个可微映射$G$。如同 G7 所述，它的导数关于$\mathbb{C}$线性，因此$G$是全纯的。于是，在$x$附近，空间$X(\mathbb{C})$是$S(\mathbb{C})$中一个开集与$\mathbb{C}^{n - r}$中一个开集的乘积，且$f$是投影。这是一个浸没（G4，@def:sie-submersion）。当$n = r$时，它局部双全纯。

*从浸没到光滑。* 这一部分只用代数。$X(\mathbb{C})$在$x$处的切空间是$\Omega_{X/\mathbb{C}} \otimes \kappa(x)$的对偶。因此，$f$在$x$处是浸没，当且仅当$\Omega_{S/\mathbb{C}} \otimes \kappa(s) \to \Omega_{X/\mathbb{C}} \otimes \kappa(x)$是单射。设$t_1, \dots, t_e$是$S$在$s$处的 étale 坐标。则$d(f^\flat(t_i))$在$x$处线性无关。我们再添加函数$g_1, \dots, g_d$，得到$X$在$x$处的 étale 坐标（@thm:smo-etale-local）。于是，在$x$附近和在$s$附近，$X$和$S \times \mathbb{A}^d$都在$\mathbb{A}^{e + d}$上 étale。由@exr:smo-etale-maps知，态射$(f, g) : X \to S \times \mathbb{A}^d$是 étale 的。它与到$S$的投影复合得到$f$，且该映射是光滑的。

我们从外部用了哪些结果？从 N2 中，我们用了实函数的隐函数定理。从复分析中，我们用了：导数为复线性的可微映射是全纯的。从 G4 中，我们用了坐标图与浸没。由 G4 的秩定理（@thm:sie-rank-theorem），流形的每个浸没局部上都是投影。在代数几何中，étale 态射代替了坐标图（@thm:smo-etale-local），因为扎里斯基开集对坐标图来说太大了。

::: example ex:smo-link-power (幂映射)
从$\mathbb{G}_m$到自身的态射$z \mapsto z^n$在$\mathbb{C}$上 étale。在复点上，目标空间的每个点都有一个中心在该点的小圆盘，映射在其上是$n$个圆盘。在扎里斯基拓扑中，对每个$n$，目标空间的任一非空开集$U$的原像都是连通的，因为$\mathbb{G}_m$不可约。
:::

::: check chk:smo-link-g4
1. $(x, y) \mapsto x^2 + y^2$作为从$\mathbb{C}^2$到$\mathbb{C}$的映射，在$(1, i)$处是否为浸没？经过该点的纤维是哪条曲线？
2. 从$\mathbb{R}$到$\mathbb{R}$的映射$x \mapsto x^3$是同胚。作为$\mathbb{A}^1_{\mathbb{R}}$的态射，$x \mapsto x^3$在$0$处是否为 étale？
:::
