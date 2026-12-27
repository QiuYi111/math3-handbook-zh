---
title: 笛卡尔模型
---

到目前为止，各公理只有小模型，没有大模型。本节验证$\mathbb{R}^2$是一个希尔伯特平面，从而说明：如果实数相容，这些公理也相容。然后它改变一个关系，来说明 SAS 不能由其余公理推出。

::: theorem thm:hax-cartesian-model (笛卡尔平面) {lean="none: the proof needs a check of each axiom of a Hilbert plane in coordinates, and it is long"}
令点为$\mathbb{R}^2$中的元素，直线为集合$\{ (x, y) : ax + by = c \}$，其中$(a, b) \ne (0, 0)$。称$B$在$A$和$C$之间，如果对某个满足$0 < t < 1$的$t$有$B = A + t(C - A)$。若线段长度相同$\lVert B - A \rVert$就全等；若角度度量相同就全等，其中$\angle BAC$的度数为$\arccos \frac{(B - A) \cdot (C - A)}{\lVert B - A \rVert \, \lVert C - A \rVert}$。这是一个带角度度量的希尔伯特平面，其中 Playfair 公理和阿基米德公理都成立。
:::

::: proof
关联。两个不同的点恰好位于一条直线上：系数$(a, b, c)$解两个线性方程，其解集是$\mathbb{R}^3$中过原点的一条直线，由此得到唯一的一条直线。一条直线含无穷多个点，而且$(0, 0)$、$(1, 0)$、$(0, 1)$不共线。

顺序。一条直线是一个点$P$和一个向量$\mathbf{v} \ne \mathbf{0}$所定义的映射$s \mapsto P + s\mathbf{v}$的像。一个点在另两点之间，当且仅当它的$s$值介于这两点的值之间。所以 B1、B2 和 B3 是关于$\mathbb{R}$的顺序的事实。对于帕施公理，设$\ell$为直线$f(x, y) = 0$，其中$f(x, y) = ax + by - c$。那么
$$f(A + t(C - A)) = (1 - t) f(A) + t f(C),$$
所以，对于不在$\ell$上的$A$和$C$，线段$AC$与$\ell$相交，当且仅当$f(A)$和$f(C)$异号。若$\ell$与$AB$相交，则$f(A)$和$f(B)$异号，而$f(C) \ne 0$与其中一个同号、与另一个异号。所以$\ell$与$AC$或$BC$相交。

全等。对于 C1，设射线的顶点为$C$，方向为单位向量$\mathbf{u}$。它的点是$C + s\mathbf{u}$，其中$s \ge 0$，到$C$的距离为$s$，所以$s = \lVert B - A \rVert$给出唯一的点。C2 和 C5 成立，因为全等就是数值相等。对于 C3，若$B = A + t(C - A)$，则$\lVert B - A \rVert = t \lVert C - A \rVert$且$\lVert C - B \rVert = (1 - t)\lVert C - A \rVert$，所以沿线段长度相加。对于 C4，把射线的方向旋转角度$+\theta$和$-\theta$；当$0 < \theta < 180$时，两条新射线中恰好一条位于给定的一侧。对于 C6，点积给出余弦定理
$$\lVert C - B \rVert^2 = \lVert B - A \rVert^2 + \lVert C - A \rVert^2 - 2 \lVert B - A \rVert \, \lVert C - A \rVert \cos \angle BAC.$$
两条边及其夹角可确定第三条边。三条边则可通过同一法则确定其余两个角的余弦值。

陈述中的度量具有角度度量的四个性质。与$ax + by = c$平行的直线是$ax + by = c'$，其中$c' \ne c$；并且过直线外给定点的这样的直线恰好有一条，所以 Playfair 公理成立。阿基米德公理成立，因为实数具有同样的性质。
:::

这个证明还有第二个用途。它说明了每一个公理都依赖于实数。在C1中，我们需要将射线上的长度$\lVert B - A \rVert$作为坐标，而这需要平方根。

::: example ex:hax-rational-not-hilbert (有理平面不是希尔伯特平面)
在@ex:hax-rational-plane的有理平面上，取$\mathbb{R}^2$中的介于关系，关联公理和顺序公理成立，证明相同。C1 不成立。在从$(0, 0)$经$(1, 1)$的射线上，到$(0, 0)$的距离为$1$的点是$(1/\sqrt{2}, 1/\sqrt{2})$，它不是有理点。
:::

希尔伯特的关联、顺序和全等公理也不能保证圆相交。存在满足 Playfair 公理的希尔伯特平面，其中过圆内一点的直线不与圆相交，两个本应相交的圆也不相交 [@greenberg2010]。希尔伯特的第五组公理弥补了这些缺口。阿基米德公理是其中之一，另一个是完备性公理。它说：我们不能给平面添加新的点和直线，使扩大的系统仍满足其余公理。五组公理全有之后，模型只有一个。

::: theorem thm:hax-categorical (一个模型) {lean="none: the statement uses the axiom of completeness, which this library has not defined yet"}
每个满足 Playfair 公理、阿基米德公理和完备性公理的希尔伯特平面，都与@thm:hax-cartesian-model的笛卡尔平面同构。
:::

我们不证明这一点。证明中定义线段的乘积，并用它从一条直线上的线段构造一个域 [@hartshorne2000，第4章]。阿基米德公理使这个域成为$\mathbb{R}$的子域，完备性公理使它等于$\mathbb{R}$。

## 出租车平面

保持$\mathbb{R}^2$中的点、直线、介于关系和角的全等，改变线段的全等：当$d_T(A, B) = d_T(C, D)$时称$AB \cong CD$，其中用到[出租车距离]{.idx}
$$d_T(P, Q) = \lvert p_1 - q_1 \rvert + \lvert p_2 - q_2 \rvert.$$
这是出租车在由方格街区组成的城市中行驶的距离 [@krause1975]。

::: proposition prop:hax-taxicab-sas (边角边是独立的) {lean="none: the statement uses the taxicab plane, which this library has not defined yet"}
出租车平面满足关联公理、顺序公理以及公理 C1 至 C5，但不满足 SAS。
:::

::: proof
只有线段的全等改变了，所以只需检查 C1、C2 和 C3。在射线$C + s\mathbf{u}$、$s \ge 0$上，距离$d_T(C, C + s\mathbf{u}) = s (\lvert u_1 \rvert + \lvert u_2 \rvert)$与$s$成正比地从$0$增长，所以 C1 成立。C2 成立，因为全等仍是数值相等。对于 C3，在线段上距离$d_T$也与参数$t$成正比，所以长度相加。

对于 SAS，取@fig:hax-taxicab中的三角形。第一个三角形中，$A = (0, 0)$、$B = (-1, 1)$和$C = (1, 1)$。第二个三角形中，$A' = (0, 0)$、$B' = (0, 2)$和$C' = (2, 0)$。两者都在$A$和$A'$处有直角，并且$d_T(A, B) = d_T(A, C) = d_T(A', B') = d_T(A', C') = 2$。但$d_T(B, C) = 2$和$d_T(B', C') = 4$。
:::

::: figure fig:hax-taxicab {fig=g2-hax-taxicab width=1}
SAS 对出租车距离不成立。(a) 以$A$为直角顶点的直角三角形的两条直角边的出租车长度都是 2，第三条边也是 2。(b) 以$A'$为直角顶点的直角三角形的两条直角边长度也都是 2，但第三条边长度是 4。
:::

所以 SAS 与希尔伯特平面的其余公理独立：它在出租车平面中不成立，在$\mathbb{R}^2$中成立。这就是希尔伯特把它列为公理的原因。

::: check chk:hax-cartesian
1. 计算$d_T((1, 2), (-2, 4))$和同样两点的欧几里得距离。
2. 直线$2x - y = 1$与从$(0, 0)$到$(2, 1)$的线段相交吗？用帕施公理证明中的符号检验法。
3. 在出租车几何平面中，求从$(0, 0)$出发经过$(1, 2)$的射线上，到$(0, 0)$的出租车距离为$6$的点。
:::
