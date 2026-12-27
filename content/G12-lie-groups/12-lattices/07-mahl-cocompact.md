---
title: 二次型与紧致商空间
---

格$SL(n, \mathbb{Z})$不是余紧的。算术也能给出余紧格，而马勒准则只用几行就证明了紧致性。其输入是一个无解的方程。

::: lemma lem:mahl-no-zero (一个无解的方程)
若$x, y, z$为整数且$x^2 + y^2 = 3z^2$成立，则$x = y = z = 0$。
:::

::: proof
假设有不同于$(0, 0, 0)$的解，取其中$\max(|x|, |y|, |z|)$最小的解。平方数除以$3$的余数是$0$或$1$。因此$3 \mid x^2 + y^2$仅在$3 \mid x$且$3 \mid y$时才可能成立。于是$9 \mid 3z^2$，所以$3 \mid z$。现在$(x/3, y/3, z/3)$是更小的解，矛盾。
:::

::: lean lem:mahl-no-zero
:::

设$Q$是$n$个变量的整系数二次型，并设
$$ H = \{ h \in SL(n, \mathbb{R}) : Q(hx) = Q(x) \text{ for all } x \} . $$ {#eq:mahl-form-group}
这是一个闭子群，因此是李群（@thm:gsub-closed-subgroup）。它作用在$X_n$上，且$\mathbb{Z}^n$的稳定子是$H_{\mathbb{Z}} = H \cap SL(n, \mathbb{Z})$，即$H$的*整数点*。若$Q$不定且非退化，则$H$在$X_n$中的大多数轨道都很复杂，但这条轨道不复杂。

::: lemma lem:mahl-closed-orbit (一条闭合轨道) {lean="none: not in Mathlib"}
轨道$H\mathbb{Z}^n = \{ h\mathbb{Z}^n : h \in H \}$是$X_n$的一个闭集。
:::

::: proof
设$h_k \in H$，其中$h_k\mathbb{Z}^n \to g\mathbb{Z}^n$属于$X_n$。则存在$\gamma_k \in SL(n, \mathbb{Z})$使得$h_k\gamma_k \to g$。由于$Q \circ h_k = Q$，
$$ Q \circ \gamma_k = Q \circ (h_k\gamma_k) \to Q \circ g . $$ {#eq:mahl-integral-forms}
二次型$Q \circ \gamma_k$的系数为整数。收敛的整数序列最终为常数，因此对某个$k$有$Q \circ \gamma_k = Q \circ g$。令$h = g\gamma_k^{-1}$。则$\det h = 1$且$Q \circ h = Q$，所以$h \in H$，且$g\mathbb{Z}^n = h\mathbb{Z}^n$在轨道中。
:::

::: theorem thm:mahl-anisotropic (不含零点的形式给出余紧格) {lean="none: not in Mathlib"}
设$Q$是整系数二次型，且对每个满足$v \ne 0$的$v \in \mathbb{Z}^n$都有$Q(v) \ne 0$。则$H/H_{\mathbb{Z}}$是紧的，且$H_{\mathbb{Z}}$是$H$中的余紧格。
:::

::: proof
有一个数 $C > 0$，对所有 $w \in \mathbb{R}^n$都有 $|Q(w)| \le C|w|^2$。设 $h \in H$和 $v \in \mathbb{Z}^n \setminus \{0\}$。整数 $Q(v)$不是 $0$，所以
$$ 1 \le |Q(v)| = |Q(hv)| \le C|hv|^2 . $$ {#eq:mahl-gap}
因此在整个轨道上$\ell(h\mathbb{Z}^n) \ge C^{-1/2}$。由@thm:mahl-mahler可知，该轨道有紧的闭包。由@lem:mahl-closed-orbit可知它是闭的，所以是紧的。由@prop:gsub-orbit的第2部分可知，映射$hH_{\mathbb{Z}} \mapsto h\mathbb{Z}^n$是从$H/H_{\mathbb{Z}}$到该轨道的同胚。因此$H/H_{\mathbb{Z}}$是紧的。由@exr:mahl-cocompact可知，离散子群$H_{\mathbb{Z}}$是$H$中的格。
:::

::: example ex:mahl-anisotropic (形式 $x^2 + y^2 - 3z^2$)
由@lem:mahl-no-zero可知，该定理适用于$Q = x^2 + y^2 - 3z^2$。我们可以取$C = 3$，因此每个格$h\mathbb{Z}^3$都满足$\ell \ge 1/\sqrt3$。群$H = SO(Q)$与$SO(2, 1)$共轭，它不是紧的，但$H/H_{\mathbb{Z}}$是紧的。

我们可以看出这个商空间。过$0$且在$Q$上取负值的直线，对应于满足$x^2 + y^2 < 3$的点$(x, y, 1)$。这个圆盘是双曲平面的一种模型，$H$以等距变换作用在其上。对于满足$Q(e) > 0$的向量$e$，反射
$$ s_e(v) = v - \frac{2B(v, e)}{Q(e)}e , \qquad B(v, w) = v_1w_1 + v_2w_2 - 3v_3w_3 , $$ {#eq:mahl-reflection}
保持$Q$，且$-s_e$属于$H$。当$e = (1, -1, 0)$、$(0, 1, 0)$、$(3, 0, 1)$时，$s_e$的矩阵元素都是整数。三个镜面是圆盘内的直线$x = y$、$y = 0$和$x = 1$。它们围成一个三角形，三个角分别为$\frac\pi4$、$\frac\pi6$和$\frac\pi2$（@fig:mahl-anisotropic）。它在$H_{\mathbb{Z}}$下的像无重叠地覆盖整个圆盘，我们现在来证明这一点。该三角形远离圆盘的边界，这正是定理的紧致性。

设$o = (0, 0, 1)$，设$V$是由满足$h \in H_{\mathbb{Z}}$的向量$\pm ho$组成的集合，其中最后一个坐标为正。对于圆盘中的$p = (x, y, 1)$和$V$中的$v = (a, b, c)$，有$-B(p, v) = 3c - ax - by$。由于$a^2 + b^2 = 3c^2 - 3$且$x^2 + y^2 < 3$，该值为正，而且只有有限个$v \in V$给出低于给定界的值。因此某个$v \in V$给出最小值。

*这些像覆盖整个圆盘。* $H_{\mathbb{Z}}$中的元素把这个$v$移动到$\pm o$。因此我们可以在其轨道中取$p$，使得$o$给出最小值，该最小值为$3$。顶点为$(\pm1, \pm1)$的正方形的对称保持$o$和$V$，因此我们也可以取$0 \le y \le x$。$e = (3, 0, 1)$对应的向量$s_e(o) = (3, 0, 2)$属于$V$。因此$6 - 3x \ge 3$，所以$x \le 1$，且$p$在三角形内。

*这些图像互不重叠。* 设$v = (a, b, c) \in V$与$v \ne o$。则$c \ge 2$且$|a| + |b| \le 3c - 3$。当$c \ge 5$时，这由$(|a| + |b|)^2 \le 2(a^2 + b^2) = 6(c^2 - 1) \le 9(c - 1)^2$得出。当$c = 2$和$c = 4$时，和$a^2 + b^2$是$9 = 3^2 + 0^2$和$45 = 6^2 + 3^2$，没有其他平方项；当$c = 3$时，它是$24$，不是两个平方数之和。当$p$在三角形内部时，有$0 < y < x < 1$，所以$ax + by < |a| + |b| \le 3c - 3$。因此，$o$是$V$中唯一使$3$取得最小值的向量。若$h \in H_{\mathbb{Z}}$将$p$映射到三角形内的另一点，则$ho = \pm o$。所以$h$作为正方形在圆盘上的对称变换起作用，并且只有恒等变换才把一个具有$0 < y < x$的点映射到这样的点。
:::

::: figure fig:mahl-anisotropic {fig=g12-mahl-anisotropic width=0.62}
圆盘$x^2 + y^2 < 3$作为双曲平面的一个模型，其中一个三角形在$SO(Q)$的整数点作用下的图像为$Q = x^2 + y^2 - 3z^2$。在这个模型中，镜像线是直线。深色三角形的三个顶点是$(0, 0)$、$(1, 0)$和$(1, 1)$。
:::

将此与$\mathcal{F}$比较，后者有一个尖点。对于形式$x^2 + y^2 - z^2$，定理没有给出任何结论，因为$3^2 + 4^2 = 5^2$。在这种情况下，整数点构成一个非共紧格，非零整数三元组$(x, y, z)$满足$x^2 + y^2 = z^2$，它们是该格尖点的方向。

这个定理是一般结果的特例。设$G$是由有理系数多项式定义的半单矩阵群。则其所有整数矩阵且逆也为整数的矩阵所成的群$G_{\mathbb{Z}}$是$G_{\mathbb{R}}$中的格[@borelharishchandra1962]。该格是共紧的，当且仅当$G$中所有有理矩阵都是半单的，即在$\mathbb{C}$上可对角化。戈德芒猜想了这个*紧致性判据*，[@borelharishchandra1962]和[@mostowtamagawa1962]中给出了两种证明。对于$SO(Q)$，该条件表明，当$n \ge 3$时，$Q$除$0$外没有有理零点。

::: check chk:mahl-cocompact
1. 验证当$e = (3, 0, 1)$时$s_e$具有整数项。
2. 为什么在@lem:mahl-closed-orbit的证明中用到了$Q$的系数是整数这一事实？同样的证明能否说明该引理对$Q = x^2 - \sqrt2y^2$也成立？
3. @thm:mahl-anisotropic对$Q = x_1^2 + \dots + x_n^2$说明了什么？
:::
