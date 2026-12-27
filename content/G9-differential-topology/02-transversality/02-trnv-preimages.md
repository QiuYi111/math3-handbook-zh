---
title: 带边的原像
---

穿过有边界的曲面的曲线，可以在边界处停下。如果它碰到边界，就可能在那里出现奇怪的现象。因此，对有边界的流形，我们需要对边界映射再加一个条件。@fig:trnv-boundary给出了该条件成立和不成立的两个例子。

::: figure fig:trnv-boundary {fig=g9-trnv-boundary width=0.95}
半球$X$，其中$z \geq 0$，被两个平面所截。(a) 平面$x = 1/2$与$X$横截，也与它的边界横截。它在$X$中截出一个半圆，半圆的两端都在边界上。(b) 平面$x + z = 1$与$X$横截，但不与它的边界横截。它在$X$中截出一个完整的圆，这个圆在点$(1, 0, 0)$处与边界相切。
:::

## 两个条件

::: example ex:trnv-half-sphere (半球与平面)
设$X$为$S^2$中满足$z \geq 0$的点集，设$f \colon X \to \mathbb{R}^3$为包含映射。在@fig:trnv-boundary(a) 中，平面$x = 1/2$给出半圆$y^2 + z^2 = 3/4$，其中$z \geq 0$。它是一个带边的流形，其边界是它在边界上的两个点。

现在设$Z_m$是平面$z = m(1 - x)$，其中$m \neq 0$。它与边$\partial X$（即圆$x^2 + y^2 = 1$，即$z = 0$）只相交于$p = (1, 0, 0)$。平面$Z_m$的法向量$(m, 0, 1)$不是$p$的倍数，所以$f$在$p$处与$Z_m$横截。曲线$\partial X$在$p$处的切线由$(0, 1, 0)$张成，而该向量在平面内，所以$\partial f$与$Z_m$不横截。当$m = 1$时，原像$f^{-1}(Z_1)$是整个圆周。它在$\partial X$上有点，但没有边界。当$m = -1$时，该平面位于圆盘$z = 0$下方，其中$x < 1$，而$f^{-1}(Z_{-1})$是单个点$p$。这个集合甚至不具有$Z_{-1}$的余维所预示的维数$1$。
:::

::: theorem thm:trnv-preimage-boundary (横截映射在带边流形下的原像) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$为带边界的流形，设$Z \subseteq N$为$N$中的一个嵌入子流形，其余维数为$k$，且可能有边界或无边界。设$f \colon X \to N$为光滑函数，满足$f \pitchfork Z$和$\partial f \pitchfork Z$。则$W = f^{-1}(Z)$为空集，或为$X$的一个带边界的子流形，其余维数为$k$。其边界为$W \cap \partial X$，其切空间为
$$ T_xW = (df_x)^{-1}(T_{f(x)}Z) . $$ {#eq:trnv-preimage-tangent}
如果$Z$在$N$中是闭集，则$W$在$X$中是闭集，且当$X$是紧集时，它是紧集。
:::

::: proof
设$x \in W$。由切片图（@thm:sie-slice-chart），$N$中存在开集$V \ni f(x)$，以及淹没$\Phi \colon V \to \mathbb{R}^k$，满足$Z \cap V = \Phi^{-1}(\mathbf{0})$。对$q \in Z \cap V$，$d\Phi_q$的核是$T_qZ$。集合$X' = f^{-1}(V)$在$X$中是开集，且$W \cap X' = (\Phi \circ f)^{-1}(\mathbf{0})$。

我们验证$\mathbf{0}$是$\Phi \circ f$在$X'$上的正则值。设$x' \in W \cap X'$和$q = f(x')$。映射$d\Phi_q$是满射且在$T_qZ$上恒为零，因此@eq:trnv-transverse-at给出$d\Phi_q(df_{x'}(T_{x'}X)) = d\Phi_q(T_qN) = \mathbb{R}^k$。在$W \cap \partial X'$上的任意一点，用$\partial f$进行相同计算可得$\mathbf{0}$是边界映射的正则值。由@thm:msrd-preimage-boundary可知，集合$W \cap X'$是一个带边界的流形，其维数为$W \cap \partial X'$，余维数为$k$。其在$x$处的切空间包含于$\ker d(\Phi \circ f)_x$中，而$(df_x)^{-1}(T_{f(x)}Z)$成立。两者维数均为$\dim X - k$，故二者相等。

$X'$覆盖$W$。在重叠区域，两种光滑结构一致。在这两种结构中，一个函数是光滑的，当且仅当它在局部上是$X$上某个光滑函数的限制。因此，$W$是一个有边界的子流形。最后一句话成立，因为$f$是连续的，而紧空间的闭子集是紧的。
:::

允许两种极端情况。如果$k = 0$，则$Z$在$N$中是开集，且$W$在$X$中是开集。如果$k = \dim X$，则$\partial X$的维数太小，无法与$Z$横截相交。因此，$W$是$X$内部的孤立点集。如果$X$是紧集且$Z$是闭集，那么这个点集是有限的。

一个子流形$P \subseteq N$与$Z$相交若其包含映射是。该定理说明$P \cap Z$为空或为一个维度为$\dim P + \dim Z - \dim N$的子流形。

::: example ex:trnv-sphere-cylinder (球面与圆柱面)
设$S^2$为单位球面，$C$为柱面$(x - a)^2 + y^2 = b^2$，其中$b \neq 0$。可以取$a \geq 0$，因为反射$x \mapsto -x$会改变$a$的符号。公共点处的法向量为$(x, y, z)$和$(x - a, y, 0)$，二者都不为$\mathbf{0}$。两曲面在该点不横截，当且仅当一个向量是另一个的倍数。这要求$z = 0$和$xy - (x - a)y = ay = 0$。

- 如果 $a \neq 0$，则 $y = 0$，所以 $x = \pm 1$，且该点位于 $C$ 当且仅当 $b^2 = (\pm 1 - a)^2$。
- 若$a = 0$，则$z = 0$得出$x^2 + y^2 = 1$，因此$b^2 = 1$。

在两种情况下，$|b| = |1 - a|$或$|b| = |1 + a|$。反之，如果其中一个方程成立，则$(1, 0, 0)$或$(-1, 0, 0)$是具有平行法向量的公共点。因此，$S^2$和$C$是横截的，当且仅当$|b| \neq |1 - a|$和$|b| \neq |1 + a|$。

当$a = 1/2$时，两个坏半径为$1/2$和$3/2$。当$|b| < 1/2$时，柱面的轴穿过球面，交集是两条闭曲线。当$1/2 < |b| < 3/2$时，交集是一条闭曲线；当$|b| > 3/2$时，交集为空。当$|b| = 1/2$时，交集是一个以$(1, 0, 0)$为二重点的8字形曲线，这条曲线不是子流形。当$|b| = 3/2$时，交集是点$(-1, 0, 0)$。
:::

## 族

G4 证明了：在横截族中，几乎每个成员都横截（@prop:pou-parametric）。我们需要把它用到带边流形上的映射，以及同一参数下的边界映射。

::: theorem thm:trnv-parametric (族中的横截性，含边界) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$为有边界的流形，$S$和$N$为无边界的流形，$Z_1, Z_2, \dots$为$N$中有限或可数个无边界的嵌入子流形。设$F \colon X \times S \to N$为光滑函数。假设$F$及其在$\partial X \times S$上的限制$\partial F$与每个$Z_i$相横截。则对所有$s \in S$，只要其不在一个测度为零的集合内，$f_s = F(\cdot, s)$和$\partial f_s$均与每个$Z_i$相横截。
:::

::: proof
先固定 $i$。内部 $\operatorname{Int} X$是一个无边界的流形，且 $F$在 $\operatorname{Int} X \times S$上与 $Z_i$正交。因此由 @prop:pou-parametric可知，存在一个测度为零的集合 $E_i \subseteq S$，使得 $f_s$在 $s \notin E_i$的所有内点处与 $Z_i$正交。其证明将萨尔德定理（@thm:pou-sard）应用于 $F^{-1}(Z_i)$到 $S$的投影。边界 $\partial X$也是一个无边界的流形，对 $\partial F$应用同一命题可得一个测度为零的集合 $E_i'$，使得 $\partial f_s \pitchfork Z_i$在 $s \notin E_i'$上成立。

设$s \notin E_i \cup E_i'$，设$x \in \partial X$，且$f_s(x) \in Z_i$。则$d(\partial f_s)_x(T_x(\partial X))$和$T_{f_s(x)}Z_i$张成$T_{f_s(x)}N$。由于$T_x(\partial X) \subseteq T_xX$，映射$f_s$在$x$处也与$Z_i$横截。所有$E_i$和$E_i'$的可数并的测度为零。
:::

不能去掉“几乎”。对于半直线$X = [0, \infty)$上的族$F(x, s) = x + s$，其中$Z = \{0\}$，映射$\partial f_s$把点$0$送到$s$。当$s = 0$时，它撞上$Z$，因而并非横截。对$F$的假设也必不可少：如果$F(x, s) = x^2$不依赖$s$，那么没有哪个$f_s$横截于$\{0\}$。

::: check chk:trnv-preimages
1. 设$X = [0, 1]$，设$f(x) = x(1 - x)$，设$Z = \{0\} \subset \mathbb{R}$。$f \pitchfork Z$吗？$\partial f \pitchfork Z$吗？这对$f^{-1}(Z)$说明了什么？
2. 对每个$b > 0$，求单位球面与柱面$(x - 3)^2 + y^2 = b^2$的交集。对于哪些$b$，它是横截的？
3. 在@thm:trnv-parametric中，为什么$X \times S$是带边流形？为什么$S$有边界会带来麻烦？
:::
