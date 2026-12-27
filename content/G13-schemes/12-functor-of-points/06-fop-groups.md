---
title: 群方案
---

## 对每个测试概形的群

圆和$\operatorname{GL}_n$为每个环给出一个群。空间上的点不能以有用的方式构成群，所以我们把群放在函子上。

::: definition def:fop-group-scheme (群方案)
$S$上的**群概形**是一个$S$-概形$G$，对每个$S$-概形$T$，$G(T)$上都带有群结构，并且映射$G(T) \to G(T')$都是同态。群概形的*同态*$G \to H$是一个$S$-态射，使得所有映射$G(T) \to H(T)$都是群同态。
:::

::: lean def:fop-group-scheme
:::

由 Yoneda 引理，这等价于三个态射。乘法$G(T) \times G(T) \to G(T)$给出从$G \times_S G$的函子到$h_G$的自然映射（@eq:fpr-functor-base）。所以它们来自一个态射$m : G \times_S G \to G$。单位元来自态射$e : S \to G$，逆元来自态射$G \to G$。群公理变成态射的等式，例如$m \circ (m \times \operatorname{id}) = m \circ (\operatorname{id} \times m)$。若$S = \operatorname{Spec} k$，则由@thm:fop-rings，只需给出$k$-代数$A$上的群$G(A)$。对仿射的$G = \operatorname{Spec} B$，态射$m$是$B \to B \otimes_k B$。

::: example ex:fop-groups (四个群方案)
| 群概形 | $A$中的点 | 环 | $m$的同态 |
| --- | --- | --- | --- |
| $\mathbb{G}_a$ | $A$，加法 | $k[x]$ | $x \mapsto x \otimes 1 + 1 \otimes x$ |
| $\mathbb{G}_m$ | $A^\times$ | $k[x, x^{-1}]$ | $x \mapsto x \otimes x$ |
| $\operatorname{GL}_n$ | 可逆矩阵 | $k[x_{ij}, 1/\det]$ | $x_{ij} \mapsto \sum_l x_{il} \otimes x_{lj}$ |
| 圆 $C$ | $x^2 + y^2 = 1$ | $k[x, y]/(x^2 + y^2 - 1)$ | $x \mapsto x \otimes x - y \otimes y$, $y \mapsto x \otimes y + y \otimes x$ |

行列式是同态$\operatorname{GL}_n \to \mathbb{G}_m$。映射$A^\times \to A^\times$，$a \mapsto a^2$，是同态$\mathbb{G}_m \to \mathbb{G}_m$。
:::

::: pitfall pit:fop-point-set (点的集合不是一个群)
空间$\mathbb{G}_a = \mathbb{A}^1_k$中的点没有可用的加法。$\mathbb{G}_a \times_k \mathbb{G}_a$中的一个点不只是一对点：在两个一般点之上，还覆盖着平面的一般点和无穷多条曲线的一般点。映射$m$将平面的一般点送到$\mathbb{A}^1_k$的一般点，却将曲线$x + y = 0$的一般点送到点$0$。因此，一对点没有和。
:::

## 核与单位根

对于同态$f : G \to H$，群$\ker(G(T) \to H(T))$是$f$与$e : S \to H$的纤维积$G \times_H S$的取值。因此$f$的核再次是一个群方案：当$H$是分离的时，它是$f$在单位元处的闭纤维。

::: definition def:fop-mu (单位根) {lean="none: Mathlib has the group of roots of unity of one ring, but not the scheme"}
设$n \ge 1$。**n 次单位根方案**$\mu_n$在$S$上，是$\mathbb{G}_m \to \mathbb{G}_m$的核，即$a \mapsto a^n$。所以
$$ \mu_n(A) = \{ a \in A : a^n = 1 \} , \qquad \mu_n = \operatorname{Spec} k[x]/(x^n - 1) \quad\text{for } S = \operatorname{Spec} k . $$ {#eq:fop-mu}
:::

环在$k$上是自由的，基为$1, x, \dots, x^{n - 1}$。因此$\mu_n$是$n$点的平坦族，按次数和重数计。@fig:fop-mu展示了$\mu_3$在四个素数上的情形。

::: figure fig:fop-mu {fig=g13-fop-mu width=0.95}
方案$\mu_3$在素数$2$、$3$、$5$和$7$上。一个程序分解了$x^3 - 1$。在$2$和$5$上，有一个次数为$1$的点和一个次数为$2$的点；在$3$上有一个三重，在$7$上有三个点。
:::

::: example ex:fop-mu-two (一的平方根)
群$\mu_2(A)$在$A = \mathbb{Z}/5, \mathbb{Z}/7, \mathbb{Z}/8, \mathbb{Z}/9$时有$2, 2, 4, 2$个元素。在$\mathbb{Z}/8$中，四个奇类的平方都是$1$。方案$\mu_2 = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 1)$是两个截面$x = 1$和$x = -1$的并，二者在素数$2$上相交。
:::

设$p$为素数，$k$为一个满足$p = 0$的环。则$(a + b)^p = a^p + b^p$在每一个$k$-代数中成立。因此，*弗罗贝尼乌斯映射*$a \mapsto a^p$是同态$\mathbb{G}_a \to \mathbb{G}_a$。其核为
$$ \alpha_p = \operatorname{Spec} k[x]/(x^p) , \qquad \alpha_p(A) = \{ a \in A : a^p = 0 \} . $$ {#eq:fop-alpha}
若$k$是域，则对$k$上每个域$K$，$\alpha_p(K)$都是平凡群。只有一个元素的群看起来乏味，但方案$\alpha_p$不是$\operatorname{Spec} k$：例如$\alpha_p(k[\varepsilon]) \cong k$。方案$\mu_n$在任意基上都存在，但$\alpha_p$只在$p = 0$时存在。

## 光滑或不光滑

在特征为$p$的域上，方案$\mu_p = \operatorname{Spec} k[x]/((x - 1)^p)$不是约化的，因此不光滑。$\alpha_p$也是如此。在特征为$0$时，根据一个名为Cartier的定理，这种情况不会发生。

::: theorem thm:fop-cartier (卡特尔) {lean="none: stated here, not proved"}
设$k$为特征$0$的域，$G$为$k$上局部有限型的群方案。则$G$在$k$上光滑。
:::

证明见@stacksproject2026, Tag 047N。其思想是：经过到$k$的代数闭包的基变换后，平移将$e$移动到每一个其他闭点，因此微分层是自由的，在特征$0$下，自由的微分层意味着光滑性。因此，一个在$\mathbb{Q}$上由多项式方程组定义的系统，其解在每一个$\mathbb{Q}$-代数中构成群，就定义了一个光滑方案。无需计算任何导数。

群方案在$k$上的切空间$T_eG$是向量空间，且由@ex:fop-tangent-groups可知，它由所有$\operatorname{GL}_n$中的矩阵组成。矩阵的交换子也来自群，它使$T_eG$成为一个李代数（A9）。

::: check chk:fop-groups
1. 将$\operatorname{GL}_2$的逆写成环$k[x_{ij}, 1/\det]$的同态。
2. $a \mapsto 1 + a$是否是$\mathbb{F}_2$上的同态$\alpha_2 \to \mu_2$？在$A = \mathbb{F}_2[s, t]/(s^2, t^2)$上检验。
3. 对于哪些素数$p$，$\mu_6$在$p$处的纤维是约化的？
4. 求域$k$上的$T_1\mu_n$。它何时不是$0$？
:::
