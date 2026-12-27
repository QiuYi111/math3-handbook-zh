---
title: 原函数
---

在区间上，每一个连续函数都有一个原函数，其积分等于原函数在两个点处的函数值之差。在平面上，一个连续的复值函数不一定存在原函数。本节说明，原函数存在的充要条件是沿闭合曲线的积分恒为零。

## 导数的积分

::: definition def:cint-primitive (原始的)
设$U \subseteq \mathbb{C}$为开集，$f \colon U \to \mathbb{C}$为连续函数。$f$在$U$上的一个**原函数**是满足$F' = f$在$U$上成立的全纯函数$F \colon U \to \mathbb{C}$。
:::

::: lean def:cint-primitive
:::

在一个区域上，$f$的两个原函数相差一个常数，因为它们的差的导数是$0$（@thm:hol-zero-derivative）。每个多项式在$\mathbb{C}$上有原函数；每个幂级数在其收敛圆盘内也有原函数，这是逐项积分（@thm:cps-holomorphic）得到的。对于整数$n \ne -1$，函数$z^{n+1}/(n+1)$是$z^n$的原函数：$n \ge 0$时在$\mathbb{C}$上成立，$n \le -2$时在$\mathbb{C} \setminus \{0\}$上成立。一个区域上的对数分支是该区域内$1/z$的原函数（@def:cps-branch-log）。

::: theorem thm:cint-primitive-integral (导数的积分)
设$f$在开集$U$上有一个原函数$F$，且$\gamma \colon [a, b] \to U$是一条分段光滑的曲线。则
$$ \int_\gamma f(z) \, dz = F(\gamma(b)) - F(\gamma(a)) . $$ {#eq:cint-primitive-integral}
特别地，对$U$中的每条闭合曲线$\gamma$，有$\oint_\gamma f(z) \, dz = 0$。
:::

::: proof
在一段$[t_{j-1}, t_j]$上，其中$\gamma$属于类$C^1$，链式法则给出$\frac{d}{dt} F(\gamma(t)) = f(\gamma(t)) \gamma'(t)$。将微积分基本定理应用于实部和虚部，得到
$$ \int_{t_{j-1}}^{t_j} f(\gamma(t)) \, \gamma'(t) \, dt = F(\gamma(t_j)) - F(\gamma(t_{j-1})) . $$
沿$j$逐段求和，前后相消，得到$F(\gamma(b)) - F(\gamma(a))$。
:::

::: lean thm:cint-primitive-integral
:::

这是N2中的梯度定理（@thm:gradient-theorem）在复数形式下的表述。利用它，$z^2$沿从$0$到$1 + i$的任意曲线的积分都等于$\frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$。

::: example ex:cint-no-log (函数 1/z 在去心平面上没有原函数)
由@prop:cint-circle-powers，$\oint_{C(0,1)} dz/z = 2\pi i \ne 0$。因此$1/z$在$\mathbb{C} \setminus \{0\}$上无原函数，且在整个$\mathbb{C} \setminus \{0\}$上不存在对数的分支。这是@prop:cps-no-global-log，现用积分予以证明。在带切口的平面$\mathbb{C} \setminus (-\infty, 0]$上，主对数是$1/z$的一个原函数，且该圆经过切口。
:::

## 逆命题

一个积分沿任意闭合路径均为零的连续函数具有原函数，即从固定点到$z$的积分。下一个引理计算其导数。

::: lemma lem:cint-derivative-integral (差商)
设$f$在开集$U$上连续，设$z \in U$，且设$D(z, \delta) \subseteq U$。假设$F \colon U \to \mathbb{C}$满足
$$ F(z + h) - F(z) = \int_{[z, z + h]} f(w) \, dw \qquad (|h| < \delta) . $$ {#eq:cint-increment}
则$F'(z) = f(z)$。
:::

::: proof
由于$\int_{[z, z+h]} dw = h$，有$f(z) h = \int_{[z, z + h]} f(z) \, dw$。所以
$$ \Big| \frac{F(z + h) - F(z)}{h} - f(z) \Big| = \frac{1}{|h|} \Big| \int_{[z, z + h]} \big( f(w) - f(z) \big) \, dw \Big| \le \max_{w \in [z, z + h]} |f(w) - f(z)| , $$
由长度为$|h|$的线段的长度估计可知。右边当$h \to 0$时趋近于$0$，因为$f$在$z$处连续。
:::

::: lean lem:cint-derivative-integral
:::

::: theorem thm:cint-primitive-exists (原函数的存在性) {lean="none: needs a primitive defined by integrals along polygons in a region; Mathlib has primitives only on discs"}
设$U$为一个区域，设$f \colon U \to \mathbb{C}$为连续函数。下列陈述等价。

1. 函数$f$在$U$上存在原函数。
2. 沿$U$中的每一条闭合分段光滑曲线对$f$积分等于$0$。
3. 沿$U$中的每一个闭合多边形对$f$积分得到$0$。
:::

::: proof
第1部分由@thm:cint-primitive-integral推出第2部分，第3部分是第2部分的特例。

假设第3部分成立，并固定$z_0 \in U$。由于$U$是开集且连通，对每个$z \in U$，存在一个在$U$内的多边形$P_z$，从$z_0$到$z$（@thm:mcon-open-path-connected）。令$F(z) = \int_{P_z} f(w) \, dw$。若$Q$是另一个在$U$内的多边形，从$z_0$到$z$，则$P_z$与$-Q$连接构成一个在$U$内的闭合多边形。由第3部分可知其积分值为$0$，因此$Q$具有相同的值，$F$是良定义的。

设$z \in U$，且$D(z, \delta) \subseteq U$。对于$|h| < \delta$，线段$[z, z + h]$位于圆盘内，因此$P_z$与$[z, z + h]$一起构成从$z_0$到$z + h$的多边形。故$F(z + h) = F(z) + \int_{[z, z + h]} f$，而@lem:cint-derivative-integral给出$F'(z) = f(z)$。
:::

证明还给出了更多结论。如果$U$关于点$c$是星形的（@def:star-shaped），我们可以取线段$[c, z]$作为$P_z$。此时证明只需用到以$c$为一个顶点的三角形的边界上的积分。@sec:cint-disc中柯西定理的证明就用到了这种形式。

::: corollary cor:cint-primitive-star (星形集上的原函数)
设$U$是开集，且关于点$c$是星形的。设$f$在$U$上连续。假设对每个以$c$为一个顶点、且$T \subseteq U$的三角形，都有$\oint_{\partial T} f(z) \, dz = 0$。则$F(z) = \int_{[c, z]} f(w) \, dw$是$f$在$U$上的一个原函数。
:::

::: proof
设$z \in U$和$D(z, \delta) \subseteq U$，并设$|h| < \delta$。三角形$T$，其顶点为$c$、$z$和$z + h$，位于$U$内。其每一点都在从$c$到$[z, z + h]$上某点的线段上，且$U$包含这些线段。边界$[c, z, z + h, c]$的积分值为$0$，所以
$$ F(z + h) = \int_{[c, z + h]} f = \int_{[c, z]} f + \int_{[z, z + h]} f = F(z) + \int_{[z, z + h]} f . $$
由@lem:cint-derivative-integral，$F'(z) = f(z)$。
:::

::: lean cor:cint-primitive-star
:::

::: check chk:cint-primitives
1. 沿任意从$1$到$2i$的曲线计算$\int_\gamma (3z^2 - 2z) \, dz$。
2. $1/z^2$在$\mathbb{C} \setminus \{0\}$上是否有原函数？$1/z$呢？
3. 在@thm:cint-primitive-exists的证明中，哪里用到了$U$连通这一条件？
:::
