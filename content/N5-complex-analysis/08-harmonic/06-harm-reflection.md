---
title: 逆命题与反射
---

调和函数具有平均值性质。本节证明其逆命题，并利用它将调和与全纯函数沿一条线扩展。

## 平均值使函数成为调和函数

::: theorem thm:harm-mean-value-converse (中值定理的逆定理) {lean="none: rests on thm:harm-dirichlet-disc"}
设$u$在开集$U$上连续且满足平均值性质。则$u$在$U$上是调和的。
:::

::: proof
设$\bar D(a, r) \subseteq U$。由@thm:harm-dirichlet-disc，把它移到圆盘$D(a, r)$上：存在函数$w$，它在$\bar D(a, r)$上连续，在$D(a, r)$上调和，且在圆周上等于$u$。令$h = u - w$。它在$\bar D(a, r)$上连续，在圆周上等于$0$，并在$D(a, r)$上具有平均值性质，因为$u$和$w$都具有这一性质。

设$M$为$h$在$\bar D(a, r)$上的最大值，并且设$M > 0$。则集合$E = \{ z \in D(a, r) : h(z) = M \}$非空，且在$D(a, r)$中闭。它也是开集。在$b \in E$处，$M - h \ge 0$在以$b$为心的每个小圆周上的平均值为$0$，所以$h = M$在以$b$为心的小圆盘上成立。由于$D(a, r)$连通，$E = D(a, r)$，由连续性知$h = M$在圆周上成立。这与$h = 0$矛盾。所以$h \le 0$，同理$h \ge 0$。因此$u = w$在$D(a, r)$上成立，且$u$在此区域上调和的。
:::

该定理给出了局部一致极限为调和函数的另一种证明：平均值性质在极限下保持不变。它还使得沿一条线检查函数的调和性变得容易，而无需预先知道函数的导数。

## 调和函数的反射

设$U$为关于实轴对称的区域：$z \in U$当且仅当$\bar z \in U$。令$U^+ = \{ z \in U : \operatorname{Im} z > 0 \}$、$U^- = \{ z \in U : \operatorname{Im} z < 0 \}$和$I = U \cap \mathbb{R}$。图@fig:harm-reflection显示了这样的区域。

::: figure fig:harm-reflection {fig=n5-harm-reflection width=0.5}
关于实轴对称的区域$U$。上半部分$U^+$与下半部分$U^-$互为镜像，它们沿实轴上的线段$I$相接（粗线）。图中标出了点$z \in U^+$及其镜像点$\bar z \in U^-$。在$\bar z$处，反射后的函数值对调和函数$v$是$-v(z)$，对全纯函数$f$是$\overline{f(z)}$。
:::

::: theorem thm:harm-schwarz-reflection (Schwarz 反射原理) {lean="none: rests on thm:harm-mean-value-converse"}
设$U$、$U^+$、$U^-$和$I$如上所述。

1. 设$v$在$U^+ \cup I$上连续，于$U^+$上调和，且在$I$上满足$0$。则$V$在$U^+ \cup I$上满足$V = v$，在$U^-$上满足$V(z) = -v(\bar z)$，于$U$上为调和函数。
2. 设$f$在$U^+ \cup I$上连续，在$U^+$上全纯，并在$I$上为实值函数。则$F$在$U^+ \cup I$上满足$F = f$，在$U^-$上满足$F(z) = \overline{f(\bar z)}$，在$U$上全纯。
:::

::: proof
1. $V$的两部分在$0$上等于$I$，所以$V$在$U$上连续。在$U^-$上，函数$V$是调和的，因为反射$(x, y) \mapsto (x, -y)$不改变拉普拉斯算子。所以$V$在$U^+$和$U^-$处具有平均值性质。设$a \in I$和$D(a, \rho) \subseteq U$。对$0 < r < \rho$，点$a + re^{-it}$是点$a + re^{it}$的镜像点，所以$V(a + re^{-it}) = -V(a + re^{it})$。$V(a + re^{it})$在$(\pi, 2\pi)$上的积分与$(0, \pi)$上的积分相互抵消，平均值为$0 = V(a)$。由@thm:harm-mean-value-converse，$V$在$U$上调和。

2. 函数$F$在$U^+$上全纯，在$U^-$上由@exr:harm-reflection-proof可知。设$a \in I$和$D = D(a, \rho) \subseteq U$。第一部分应用于$v = \operatorname{Im} f$，给出$U$上的调和函数$V$，满足$V(\bar z) = -V(z)$。由@thm:harm-conjugate-exists，存在$D$上的全纯函数$h$，满足$\operatorname{Re} h = V$。令$G = ih$，于是$\operatorname{Im} G = V$。

在$D \cap U^+$上，$G - f$是全纯的，其虚部为$0$，因此它是实常数（@prop:hol-modulus-constant）。将$G$加上这个常数；那么$G = f$在$D \cap U^+$上成立。函数$\tilde G(z) = \overline{G(\bar z)}$在$D$上全纯，且满足$\operatorname{Im} \tilde G(z) = -V(\bar z) = V(z)$。所以$G - \tilde G$在$D$上是实常数，且在$z = a$处其值为$2i \operatorname{Im} G(a) = 2i V(a) = 0$。因此$G(z) = \overline{G(\bar z)}$在$D$上成立。在$D \cap U^-$上，这给出$G(z) = \overline{f(\bar z)} = F(z)$，而在$D \cap I$上由连续性得到$G = F$。所以$F = G$在$D$上全纯。
:::

第二部分是**反射原理**的常规形式。在一条线段的一侧定义的全纯函数，若在线段上取实值，则可将其延拓至该线段另一侧。在第九章中，莫比乌斯变换将实轴映射为圆，此时反射原理则将函数关于圆弧进行反射。

::: example ex:harm-reflect-real (在实轴上取实值的函数)
设$f$为整函数，且在$\mathbb{R}$上取实值。则由第2部分可知$g(z) = \overline{f(\bar z)}$是整函数，且在$\mathbb{R}$上等于$f$。由恒等定理，$f(\bar z) = \overline{f(z)}$对所有$z$成立。当$f = \sin$时，得到$\sin \bar z = \overline{\sin z}$。因此，这类函数的零点和取值都成共轭对出现。
:::

另一个例子说明了为什么要用“在$I$上取实值”这一假设。函数$f(z) = \sqrt z$取主分支，它在闭上半平面连续，在开上半平面全纯。它在$[0, \infty)$上取实值，但在$(-\infty, 0)$上不取实值。该原理把它延拓过正实轴，成为沿负实轴割开的平面上的主分支，但不能延拓过负实轴。

::: check chk:harm-reflection
1. 设$v = \operatorname{Im}(z^2) = 2xy$在上半平面。下半平面上的反射函数$V$是什么？
2. 设$f$在上半圆盘$\{ z \in \mathbb{D} : \operatorname{Im} z > 0 \}$上全纯，连续到$(-1, 1)$，且在该处取实值。证明：若$f$在$[-1/2, 1/2]$上有无穷多个零点，则$f = 0$。
3. 为何无法利用$V$的导数在$I$的点上检验平均值性质？
:::
