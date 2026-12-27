---
title: 黎曼球面
---

函数$1/z$在$0$处没有定义，并且当$z \to 0$时，$|1/z|$无界增长。给这种行为一个值会很有用。我们在平面上加一个点$\infty$，使结果成为一个紧致度量空间，也就是一个球面。

## 扩充平面

::: definition def:hol-extended-plane (扩充平面)
**扩充复平面**是集合 $\hat{\mathbb{C}} = \mathbb{C} \cup \{ \infty \}$，其中 $\infty$是一个新点。
:::

::: lean def:hol-extended-plane
:::

我们对$z \in \mathbb{C}$使用规则$z + \infty = \infty$，对$z \neq 0$使用规则$z \cdot \infty = \infty$和$z / 0 = \infty$，对$z \in \mathbb{C}$使用规则$z / \infty = 0$。表达式$\infty + \infty$、$0 \cdot \infty$、$0/0$和$\infty/\infty$仍无定义。无穷远处只有一个点$\infty$，不是$+\infty$和$-\infty$两个点：在平面中，每个方向都通向同一个无穷远点。

## 球极投影

设$S = \{ X \in \mathbb{R}^3 : X_1^2 + X_2^2 + X_3^2 = 1 \}$为单位球面，$N = (0, 0, 1)$为它的北极。把$\mathbb{C}$放在$\mathbb{R}^3$中，作为平面$X_3 = 0$，并让$z = x + iy$位于点$(x, y, 0)$。过$N$和$(x, y, 0)$的直线与$S$再交于一点。@fig:hol-stereographic给出了过$N$和实轴的截面图。

::: figure fig:hol-stereographic {fig=n5-hol-stereographic width=0.55}
过$N$及实轴的球面一段。从$N$引经过$2$的直线，交球面于$(0.8, 0.6)$，位于上半部；过$\tfrac12$的直线交球面于$(0.8, -0.6)$，位于下半部。单位圆外的点映射到球面的上半部，单位圆内的点映射到下半部。
:::

::: definition def:hol-stereographic (正射投影)
**球极投影**是映射$P \colon \hat{\mathbb{C}} \to S$，满足$P(\infty) = N$且
$$ P(z) = \frac{1}{|z|^2 + 1} \big( 2x, \; 2y, \; |z|^2 - 1 \big) \qquad \text{for } z = x + iy \in \mathbb{C} . $$ {#eq:hol-stereographic}
:::

::: lean def:hol-stereographic
:::

该公式来自直线$N + t((x, y, 0) - N) = (tx, ty, 1 - t)$。当$t^2|z|^2 + (1 - t)^2 = 1$时，即$t = 0$和$t = 2/(|z|^2 + 1)$时，这条直线在$S$上。映射$P$是从$\hat{\mathbb{C}}$到$S$的双射。它的逆映射把$N$映到$\infty$，把$S$上的点$X \neq N$映到
$$ P^{-1}(X) = \frac{X_1 + i X_2}{1 - X_3} . $$ {#eq:hol-stereographic-inverse}
单位圆保持不变，圆盘$\mathbb{D}$映到$S$的下半部分，$0$映到南极。

::: definition def:hol-riemann-sphere (黎曼球面)
**黎曼球面**就是扩充平面$\hat{\mathbb{C}}$连同距离$\chi(z, w) = |P(z) - P(w)|$，这个距离是各点在$S$上的像之间的欧氏距离。距离$\chi$称为**弦距**。
:::

::: lean def:hol-riemann-sphere
:::

弦距是一个度量，因为$P$是单射的，且欧几里得距离是一个度量。利用@eq:hol-stereographic进行计算得到
$$ \chi(z, w) = \frac{2 |z - w|}{\sqrt{1 + |z|^2} \sqrt{1 + |w|^2}}, \qquad \chi(z, \infty) = \frac{2}{\sqrt{1 + |z|^2}} . $$ {#eq:hol-chordal}
所以 $\chi(z, w) \le 2|z - w|$，并且在$\mathbb{C}$的每个有界集合上，弦距与距离$|z - w|$具有相同的收敛数列。设$z_n$是$\mathbb{C}$中的数列，则它依弦距趋于$\infty$，当且仅当$|z_n| \to \infty$。

::: proposition prop:hol-sphere-compact (黎曼球是紧致的)
度量空间$(\hat{\mathbb{C}}, \chi)$是紧致的。
:::

::: proof
由定义，$P$是从$(\hat{\mathbb{C}}, \chi)$到带欧几里得距离的$S$的等距映射。球面$S$在$\mathbb{R}^3$中既闭又有界，所以由 Heine-Borel 定理（@thm:cpt-heine-borel）可知它是紧致的。等距映射保持紧致性。
:::

::: lean prop:hol-sphere-compact
:::

所以，每个复数序列都有子列在$\hat{\mathbb{C}}$中收敛，收敛到一个复数或$\infty$。当$z \to \infty$时，极限$f(z) \to L$指$f(1/w) \to L$在$w \to 0$时的情形；而$f(z) \to \infty$指$|f(z)| \to \infty$。

## 圆映成圆

$S$上的圆，是$S$与某个平面的交集，这个平面到中心$0$的距离小于$1$。我们把$\mathbb{C}$中的直线也算作过$\infty$的圆，所以直线$L$代表$L \cup \{\infty\}$。@fig:hol-sphere-circles画出了平面中的一条直线和一个圆，以及它们在$S$上的像。

::: figure fig:hol-sphere-circles {fig=n5-hol-sphere-circles width=0.6}
平面 $X_3 = 0$ 上方的球面 $S$。直线 $x = \tfrac12$ 映为 $S$ 上过 $N$ 的圆，并位于平面 $X_1 + X_3/2 = \tfrac12$ 上。圆 $|z - \tfrac32| = \tfrac12$ 映为一个不过 $N$ 的圆。球面后面的部分用虚线表示。
:::

::: theorem thm:hol-stereographic-circles (圆和直线都映成圆)
球极投影把 $\mathbb{C}$ 中的每个圆映成 $S$ 上不过 $N$ 的圆，把 $\mathbb{C}$ 中的每条直线（连同 $\infty$）映成 $S$ 上过 $N$ 的圆。$S$ 上的每个圆都这样得到。
:::

::: proof
设 $\Pi$ 是平面 $a_1 X_1 + a_2 X_2 + a_3 X_3 = a_0$（其中 $(a_1, a_2, a_3) \neq 0$）。对 $z = x + iy \in \mathbb{C}$，把 @eq:hol-stereographic 代入 $\Pi$ 的方程并乘以 $|z|^2 + 1$。则 $P(z) \in \Pi$ 成立当且仅当
$$ (a_3 - a_0)(x^2 + y^2) + 2a_1 x + 2a_2 y - (a_3 + a_0) = 0 . $$ {#eq:hol-circle-equation}
若$a_3 \neq a_0$，即$N \notin \Pi$，则这是圆、一个点或空集的方程。若$a_3 = a_0$，即$N \in \Pi$，则它是直线的方程，因为此时$(a_1, a_2) \neq 0$（否则$\Pi$就是$X_3 = 1$，而它与$S$只在$N$处相交）。所以，$P^{-1}$把圆$\Pi \cap S$映成$\mathbb{C}$中的圆或直线；它不可能是点或空集，因为$P^{-1}$是双射，且$\Pi \cap S$是无限的。

反过来，设圆$|z - c|^2 = \rho^2$满足$c = c_1 + ic_2$和$\rho > 0$，则它的方程是$x^2 + y^2 - 2c_1 x - 2c_2 y + |c|^2 - \rho^2 = 0$。当$a_1 = -c_1$、$a_2 = -c_2$及$a_3, a_0$时，它具有@eq:hol-circle-equation的形式，其中$a_3 - a_0 = 1$和$a_3 + a_0 = \rho^2 - |c|^2$。直线$2a_1 x + 2a_2 y = 2a_0$在$a_3 = a_0$时具有@eq:hol-circle-equation的形式。在两种情况下，$P$都把曲线映到$\Pi \cap S$中；而由第一部分，$P^{-1}(\Pi \cap S)$是满足同一方程的圆或直线，所以它的像是$\Pi \cap S$的全部。
:::

::: lean thm:hol-stereographic-circles
:::

第九章用@thm:hol-stereographic-circles把圆和直线归为同一族。在球面上，反演$z \mapsto 1/z$是绕实轴旋转角$\pi$的旋转（@exr:hol-inversion-sphere）。

::: check chk:hol-riemann-sphere
1. 计算 $P(i)$、$P(1 + i)$ 和 $P^{-1}(0, -\tfrac35, \tfrac45)$。
2. 计算 $\chi(0, \infty)$、$\chi(1, -1)$ 和 $\chi(1, i)$。
3. $\mathbb{C}$中哪一组点映到$S$的赤道？哪一组映到圆$X_1 = 0$？
:::
