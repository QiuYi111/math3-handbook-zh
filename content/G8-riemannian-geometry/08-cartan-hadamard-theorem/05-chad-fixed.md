---
title: 不动点
---

平面的等距变换所构成的有限群有一个不动点，例如一个轨道各点的平均点。在流形中没有点的加法，但有最小的球。

::: proposition prop:chad-ball (最小的球)
设$A \subseteq H$有界且非空。对$z \in H$，令$F(z) = \sup_{a \in A} d(z, a)^2$；再取$r \ge 0$，使$r^2 = \inf F$。存在唯一一点$c \in H$，使$F(c) = r^2$。对所有$z \in H$，
$$ F(z) \ge r^2 + d(z, c)^2 . $$ {#eq:chad-centre}
:::

所以，以$c$为球心、半径为$r$的闭球包含$A$，而任何半径不超过$r$的其它球都不包含它。我们称$c$为$A$的*中心*。本章只用这个中心。第 11 章研究另一个中心，即到各点距离平方的平均值最小的点。这两个点一般不同（@exr:chad-finite-motions）。

::: proof
函数$\sqrt{F}$有限，且$|\sqrt{F(z)} - \sqrt{F(w)}| \le d(z, w)$。因此$F$是连续的。设$z, w \in H$的中点为$m$。对每个$a \in A$，我们取@eq:chad-cat0，其中$t = \frac{1}{2}$，然后取上确界：
$$ r^2 \le F(m) \le \tfrac{1}{2} F(z) + \tfrac{1}{2} F(w) - \tfrac{1}{4} d(z, w)^2 . $$
设$F(z_i) \to r^2$。则$d(z_i, z_j)^2 \le 2(F(z_i) - r^2) + 2(F(z_j) - r^2)$，所以$(z_i)$是柯西列。其极限$c$满足$F(c) = r^2$。同一个不等式表明$c$是唯一的。现在设$c_z$为从$c$到$z$的测地线。同样地，对$0 < t < 1$，
$$ r^2 \le F(c_z(t)) \le (1 - t) r^2 + t F(z) - t(1 - t) \, d(c, z)^2 . $$
减去$(1 - t)r^2$，除以$t$，再令$t \to 0$。
:::

在@fig:chad-centre中，$A$的三个点确定了这个球。

::: figure fig:chad-centre {fig=g8-chad-centre width=1.0}
(a) $\mathbb{H}^2$中的五个点、包含它们的最小球及其中心$c$。其中三个点在球面上。图中路径显示了8.9节中最远点规则的前$40$步。(b) 该规则下的距离$d(c_i, c)$以及界$r/\sqrt{i}$，其中$r = 1.797$。两个坐标轴都取对数刻度。
:::

::: theorem thm:chad-cartan-fixed-point (Cartan 不动点定理)
设群$G$通过等距变换作用于阿达马流形$H$，且$G$的某个轨道有界。则存在一点$c \in H$，使对所有$g \in G$都有$gc = c$。特别地，当$G$紧致且连续作用时，这也成立。
:::

::: proof
设$A = Gx$是有界轨道，其中心为$c$。对$g \in G$，有$gA = A$。等距变换$g$把$A$的最小球变成$gA = A$的最小球。这个球是唯一的，所以$gc = c$。若$G$紧致且连续作用，则轨道$Gx$是$G$在$g \mapsto gx$下的像。因此它紧致，从而有界。
:::

这是**卡坦不动点定理**。

::: corollary cor:chad-torsion-free (无有限阶元素)
设$M$完备、连通，且$K \le 0$。则$\pi_1(M)$中除$1$外的每个元素都是无限阶的。
:::

::: proof
群$\pi_1(M)$通过覆叠变换作用于万有覆叠，即一个阿达马流形，这些覆叠变换都是等距变换。有限阶元素生成一个有限群。由@thm:chad-cartan-fixed-point，这个群有不动点。但有不动点的覆叠变换就是恒等变换。
:::

::: example ex:chad-compact-subgroups (矩阵的紧致群)
设$G \subset \mathrm{SL}(2, \mathbb{R})$是一个紧致子群。它通过$z \mapsto \frac{az + b}{cz + d}$作用于上半平面$\mathbb{H}^2$，且是等距变换。因此存在一点$z_0$被$G$固定。选取$h \in \mathrm{SL}(2, \mathbb{R})$满足$h z_0 = i$。则$hGh^{-1}$固定$i$，固定$i$的矩阵正是$\mathrm{SO}(2)$的矩阵。所以$\mathrm{SL}(2, \mathbb{R})$的每一个紧致子群都共轭于$\mathrm{SO}(2)$的一个子群。第11章对$\mathrm{SL}(n, \mathbb{R})$作了这种处理。
:::

::: pitfall pit:chad-sphere-fixed (正曲率)
在$S^n$上，由$\mathrm{id}$和$-\mathrm{id}$这两个元素组成的群没有不动点。证明在最小球这一步失效。两个对跖点组成的集合半径为$\frac{\pi}{2}$，而它们之间的球面$S^{n-1}$上的每一点都是中心。
:::

::: check chk:chad-fixed
1. $x, y \in H$中两点所成集合的中心和半径是什么？
2. 群$\mathbb{Z}$通过平移作用于$\mathbb{R}$。@thm:chad-cartan-fixed-point的哪个假设不成立？
3. $\mathbb{R}P^3$去掉一点后，能否有曲率满足$K \le 0$的完备度量？
:::
