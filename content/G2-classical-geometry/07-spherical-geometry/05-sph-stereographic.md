---
title: 正射投影
---

球极投影把球面映到平面上。它保持角度，并把圆映成圆。我们把$\mathbb{R}^3$的平面$x_3 = 0$与$\mathbb{R}^2$等同起来，并用$N = (0, 0, 1)$表示北极。

::: definition def:sph-stereographic (正射投影)
球面从$N$出发的**球极投影**是映射$s : S^2 \setminus \{ N \} \to \mathbb{R}^2$，它把$x$映到经过$N$和$x$的直线与平面$x_3 = 0$的交点：
$$s(x) = \frac{(x_1, x_2)}{1 - x_3}.$$
:::

::: lean def:sph-stereographic
:::

当$t = 1/(1 - x_3)$时，直线上的点$N + t(x - N)$的第三个坐标为$0$，由此得到公式。令$r^2 = u^2 + v^2$。逆映射为
$$s^{-1}(u, v) = \frac{(2u, \, 2v, \, r^2 - 1)}{r^2 + 1}.$$
为了验证这一点，注意到右边的向量长度为$1$，因为$4r^2 + (r^2 - 1)^2 = (r^2 + 1)^2$。它的第三个坐标是$1 - x_3 = 2/(r^2 + 1)$，所以$s$将其映射为$(u, v)$。因此，$s$是从$S^2 \setminus \{ N \}$到平面的一个双射。它保持赤道不变，并将南半球映射到单位圆盘内。@fig:sph-stereographic展示了这个映射。

::: figure fig:sph-stereographic {fig=g2-sph-stereographic width=1}
(a) 过$N$的截面：从$N$经过$x$的直线与平面$x_3 = 0$交于$s(x)$。(b) 经过$N$的圆$C_1$映成一条直线，圆$C_2$映成一个圆。绘图程序检查了两者的像是否正确。
:::

## 圆周映射到圆周

球面上的圆是$S^2$与一个平面$\alpha x_1 + \beta x_2 + \gamma x_3 = h$的交线，其中$\alpha^2 + \beta^2 + \gamma^2 = 1$和$|h| < 1$。当$h = 0$时，它是大圆。它经过$N$当且仅当$\gamma = h$。

::: theorem thm:sph-stereographic-circles (球极投影与圆) {lean="none: Mathlib has stereographic projection, but not its action on circles"}
设$C$为平面$\alpha x_1 + \beta x_2 + \gamma x_3 = h$中$S^2$的圆，如上所述。

1. 如果$C$经过$N$，则$s$将$C \setminus \{ N \}$映射到直线$\alpha u + \beta v = h$上。
2. 如果$C$不经过$N$，则$s$将$C$映射到以$(\alpha, \beta)/(h - \gamma)$为圆心、半径为$\sqrt{1 - h^2} / |\gamma - h|$的圆上。
:::

::: proof
平面上的一个点$(u, v)$是$C$上某点的像，当且仅当$s^{-1}(u, v)$满足平面的方程。将该方程乘以$r^2 + 1$：
$$2\alpha u + 2\beta v + \gamma (r^2 - 1) = h (r^2 + 1), \quad \text{that is,} \quad (\gamma - h) r^2 + 2\alpha u + 2\beta v - (\gamma + h) = 0.$$
(1) 若 $\gamma = h$，则方程为 $\alpha u + \beta v = h$。它是一条直线，因为 $\alpha^2 + \beta^2 = 1 - h^2 > 0$。

(2) 若 $\gamma \ne h$，除以 $\gamma - h$ 并配方法：
$$\Bigl( u + \frac{\alpha}{\gamma - h} \Bigr)^2 + \Bigl( v + \frac{\beta}{\gamma - h} \Bigr)^2 = \frac{(\gamma + h)(\gamma - h) + \alpha^2 + \beta^2}{(\gamma - h)^2} = \frac{1 - h^2}{(\gamma - h)^2}.$$
右边为正，因此这就是所给的圆。
:::

大圆的像是经过$0$的一条直线，或与单位圆相交于两个对径点的圆（@exr:sph-stereo-angles）。证明的步骤可以反过来，所以平面上的每条直线和每个圆都是球面上某个圆的像。

## 角度保持不变

两条曲线在公共点处的夹角是它们切向量之间的夹角。当一个映射保持这些夹角时，称为共形的。

::: theorem thm:sph-stereographic-conformal (球极投影保持角度) {lean="none: Mathlib has stereographic projection, but not the fact that it keeps angles"}
如果$S^2 \setminus \{ N \}$上的两条曲线相交成角$\theta$，那么它们经$s$的像相交成角$\theta$。
:::

::: proof
只需对$F = s^{-1}$证明这个结论，因为它对曲线$s \circ \gamma$也就成立。设$D = r^2 + 1$。对$F$的公式求导得
$$\frac{\partial F}{\partial u} = \frac{2}{D^2} \bigl( 1 + v^2 - u^2, \, -2uv, \, 2u \bigr), \qquad \frac{\partial F}{\partial v} = \frac{2}{D^2} \bigl( -2uv, \, 1 + u^2 - v^2, \, 2v \bigr).$$
记$p = 1 + v^2$、$q = u^2$，第一个向量去掉公因子后的平方为$(p - q)^2 + 4u^2 v^2 + 4u^2 = (p - q)^2 + 4pq = (p + q)^2 = D^2$。所以两个向量的长度都是$2/D$。它们的内积为
$$\frac{4}{D^4} \bigl( -2uv(1 + v^2 - u^2) - 2uv(1 + u^2 - v^2) + 4uv \bigr) = 0.$$
所以 $F$ 在 $(u, v)$ 处的导数是 $2/D$ 乘以一个保持长度和角度的线性映射。由链式法则，这个映射把两条曲线在公共点处的切向量映到它们在像曲线上的切向量，所以夹角不变。
:::

因子$2/(r^2 + 1)$在单位圆上等于$1$，离圆越远越趋于$0$，所以球极投影不保持长度。

## 平面上的对径映射

把平面上的点写成复数$z = u + iv$，于是$s(x) = (x_1 + i x_2)/(1 - x_3)$。则$|s(x)|^2 = (1 - x_3^2)/(1 - x_3)^2 = (1 + x_3)/(1 - x_3)$，稍作计算可得
$$s(-x) = -\frac{x_1 + i x_2}{1 + x_3} = -\frac{1}{\overline{s(x)}}.$$
同样，赤道反射$(x_1, x_2, x_3) \mapsto (x_1, x_2, -x_3)$变成映射$z \mapsto 1/\bar{z}$，即单位圆反演。第11章把这类映射作为双曲平面的运动。

::: check chk:sph-stereographic
1. 计算 $s(1, 0, 0)$、$s(0, 0, -1)$ 和 $s(0, 3/5, 4/5)$。
2. 赤道的像是什么？经线的像是什么？
3. 计算 $s^{-1}(1, 1)$。
:::
