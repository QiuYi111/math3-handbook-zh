---
title: 洛伦兹形式
---

$\mathbb{R}^3$的点积在每个非零向量上均为正数。在本节中，我们改变其最后一项的符号。新形式也会取负值，且柯西-施瓦茨不等式方向发生反转。

::: definition def:hyb-lorentz-form (洛伦兹形式)
**兰兰**在$\mathbb{R}^3$上的洛伦兹形式是
$$\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3 = x^{\mathsf{T}} J y, \qquad J = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{pmatrix}.$$
:::

::: lean def:hyb-lorentz-form
:::

在第10章至第12章中，括号 $\langle x, y \rangle$ 表示洛伦兹型，$x \cdot y$ 是点积。该型是对称双线性的（@def:form-bilinear）。它的矩阵 $J$ 可逆，所以它是非退化的（@def:form-nondegenerate），且符号差为 $(2, 1)$（@def:form-signature）。由西尔维斯特定律（@thm:form-sylvester），$\mathbb{R}^3$ 上每个符号差为 $(2, 1)$ 的型，在适当的基下矩阵都是 $J$。因此这一个型就涵盖了所有情形。注意 $J^2 = I$ 和 $\langle J a, x \rangle = a \cdot x$。

## 三种向量

::: definition def:hyb-timelike (时空间量、空间量和光速量向量)
设$x \ne 0$为一个$\mathbb{R}^3$维向量。当$\langle x, x \rangle < 0$时，它是一个**时空间向量**；当$\langle x, x \rangle > 0$时，它是一个**空间向量**；当$\langle x, x \rangle = 0$时，它是一个**光向量**。
:::

::: lean def:hyb-timelike
:::

::: definition def:hyb-light-cone (光锥)
**光锥** 是满足 $\langle x, x \rangle = 0$ 的向量 $x$ 的集合，即 $x_1^2 + x_2^2 = x_3^2$。
:::

::: lean def:hyb-light-cone
:::

写出$x' = (x_1, x_2)$。当$|x'| < |x_3|$时，向量是类时的，位于@fig:hyb-light-cone的双锥内部；当$|x'| > |x_3|$时，向量是类空的，位于双锥外部。这些名称来自物理学。1908年，赫尔曼·闵可夫斯基将空间和时间合并为具有这种形式的一个空间，其中$x_3$作为时间@minkowski1909。来自$0$的光沿锥面传播，较慢的物体在锥内运动。

::: figure fig:hyb-light-cone {fig=g2-hyb-light-cone width=0.62}
平面$x_2 = 0$。光锥与它相交于两条虚线，阴影区域包含满足$x_3 > 0$的类时向量。通过$e_3 = (0, 0, 1)$的上支是@sec:hyb-model的$\mathbf{H}^2$的一部分。
:::

$x$的正交补是$x^{\perp} = \{ y : \langle x, y \rangle = 0 \}$。当$x \ne 0$时，它是一个过$0$的平面。与点积不同，当$x$为类光时，$x$位于$x^{\perp}$中。

::: lemma lem:hyb-complement (类时向量的正交补)
设$x$是类时的。则对$x^{\perp}$中每个非零的$y$，有$\langle y, y \rangle > 0$；且每个向量$v$都可唯一地写成$a x + z$，其中$a$是一个数，$z$在$x^{\perp}$中。
:::

::: proof
设$y \ne 0$在$x^{\perp}$中，因此$x' \cdot y' = x_3 y_3$。若$y_3 = 0$，则$\langle y, y \rangle = |y'|^2 > 0$。否则，$\mathbb{R}^2$中的柯西-施瓦茨不等式给出
$$|x_3| \, |y_3| = |x' \cdot y'| \le |x'| \, |y'| < |x_3| \, |y'|.$$
所以$|y_3| < |y'|$，且$\langle y, y \rangle > 0$。对于第二个结论，$a = \langle v, x \rangle / \langle x, x \rangle$，而$z = v - a x$是唯一的选择。
:::

::: lean lem:hyb-complement
:::

所以在平面$x^{\perp}$上，洛伦兹形式是一个内积，有长度和角度。这就是双曲平面中角度有意义的原因。

## 反向不等式

::: theorem thm:hyb-reverse-cauchy-schwarz (反向柯西-施瓦茨不等式) {lean="none: this library has not stated it yet"}
设$x$是类时的，$y$是任意向量。

1. $\langle x, y \rangle^2 \ge \langle x, x \rangle \langle y, y \rangle$，当且仅当$y$是$x$的倍数时取等号。
2. 如果$y$也是类时的，则当$x_3$和$y_3$同号时，有$\langle x, y \rangle < 0$；当它们异号时，有$\langle x, y \rangle > 0$。
:::

::: proof
对于第1部分，由@lem:hyb-complement，将$y = a x + z$写成$z$在$x^{\perp}$中的形式。然后
$$\langle x, y \rangle^2 - \langle x, x \rangle \langle y, y \rangle = a^2 \langle x, x \rangle^2 - \langle x, x \rangle (a^2 \langle x, x \rangle + \langle z, z \rangle) = -\langle x, x \rangle \langle z, z \rangle,$$
它是正数，除非$z = 0$。对于第2部分，$|x' \cdot y'| \le |x'| \, |y'| < |x_3 y_3|$，所以$\langle x, y \rangle = x' \cdot y' - x_3 y_3$的符号与$-x_3 y_3$相同。
:::

对于类空向量$(1, 0, 0)$和$(0, 1, 0)$，第1部分不成立，因为$0 < 1$。

::: check chk:hyb-lorentz
1. 把向量$(1, 1, 2)$、$(3, 4, 5)$和$(2, 0, 1)$分类为类时、类空和类光。
2. 对$x = (0, 0, 1)$和$y = (1, 1, 2)$检验@thm:hyb-reverse-cauchy-schwarz的第1部分。
3. 找出$e_3^{\perp}$中的一个非零向量。它是什么类型？为什么@lem:hyb-complement会预测这一点？
:::
