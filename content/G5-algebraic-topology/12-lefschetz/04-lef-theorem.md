---
title: 不动点定理
---

本节证明具有$L(f) \neq 0$的映射存在不动点。其思想源于霍普夫迹公式：一个将每个点都移动很远的映射，会使每一个小胞腔都脱离自身，因此其胞腔矩阵的所有对角线元素都是$0$。

## 定理

有限单纯复形是 CW 复形。$|\mathcal{L}|$的胞腔是其开单纯形，而单纯形$s$的特征映射是从标准单纯形到$|s|$（一个与其同维的圆盘）的仿射映射。该定理对这些空间的收缩核成立：若存在映射$i \colon X \to |\mathcal{K}|$和$r \colon |\mathcal{K}| \to X$，使得对某个有限单纯复形$\mathcal{K}$有$r i = \mathrm{id}_X$（@def:htpy-retraction），则空间$X$就是这样的收缩核。

::: theorem thm:lef-lefschetz (莱夫谢茨不动点定理) {lean="none: Mathlib has no Lefschetz fixed point theorem"}
设$X$是有限单纯复形的一个退化，且$f \colon X \to X$是一个满足$L(f) \neq 0$的映射。则$f$存在不动点。
:::

我们称这为**Lefschetz不动点定理**。证明首先假设$X = |\mathcal{K}|$。

1. 若$f$使每个点移动超过$\varepsilon$，则进行细分，直到单纯形的直径小于$\frac{\varepsilon}{2}$。
2. 单纯逼近$g$与$f$的距离不超过$\frac{\varepsilon}{2}$，因此$g$会把每个单纯形移出它自身。
3. 则霍普夫迹公式给出 $L(g) = 0$，以及 $L(f) = L(g)$。
4. 兰兰根据@prop:lef-homotopy-invariance的第4条规则化简为$|\mathcal{K}|$。

::: proof
步骤1至3。设$X = |\mathcal{K}|$，且假设对所有$x$有$f(x) \neq x$。函数$x \mapsto |x - f(x)|$在紧空间$X$上连续且为正，因此它有最小值$\varepsilon > 0$。选取$s$满足$\operatorname{mesh} \operatorname{Sd}^s \mathcal{K} < \frac{\varepsilon}{2}$，并令$\mathcal{K}' = \operatorname{Sd}^s \mathcal{K}$，这是$X$的一个三角剖分。由@thm:lef-simplicial-approximation可知，存在一个单纯同伦逼近$g \colon \operatorname{Sd}^r \mathcal{K}' \to \mathcal{K}'$到$f$，且同伦于$f$。根据其证明后的注记，$|f(x) - g(x)| < \frac{\varepsilon}{2}$，所以对所有$x$有$|x - g(x)| > \frac{\varepsilon}{2}$。

给$X$取CW结构，其胞腔是$\mathcal{K}'$的开单形。它的$k$-骨架是$\operatorname{Sd}^r \mathcal{K}'$中维数不超过$k$的单形之并，而$g$把这些单形映入$k$-骨架。所以$g$是胞腔映射。设$\sigma$是$\mathcal{K}'$的一个$k$-单形。对$x \in |\sigma|$有$|x - g(x)| > \frac{\varepsilon}{2} > \operatorname{diam} |\sigma|$，所以$g(x) \notin |\sigma|$。$g_k$在$\sigma$处的对角元，是$g$在$|\sigma|$上的映射与到$X^k / X^{k-1}$的球面$|\sigma| / \partial |\sigma|$的商映射的复合的次数。这个复合是常值映射，因为$g(|\sigma|)$不碰开单形。所以每个对角元都是$0$，由@thm:lef-hopf-trace得$L(g) = 0$。由@prop:lef-homotopy-invariance得$L(f) = L(g) = 0$。

第4步。将$r i = \mathrm{id}_X$与$i \colon X \to |\mathcal{K}|$联立，令$F = i f r \colon |\mathcal{K}| \to |\mathcal{K}|$。由@prop:lef-homotopy-invariance的规则4得$L(F) = L((i f) r) = L(r (i f)) = L(f) \neq 0$。由前3步可知，$F(y) = y$对某个$y$成立。于是$y \in i(X)$，设$y = i(x)$与$x = r(y)$，且$i(f(x)) = i f r (y) = y = i(x)$。由于$r i = \mathrm{id}$，映射$i$是单射，因此$f(x) = x$。
:::

该定理仅需理性同调，但它在$L(f) = 0$时无任何说明。第12.1节中$S^2$的反射具有$L = 0$以及一个固定点圆。

每一个紧致流形，以及每一个有限的CW复形，都是一个有限单纯复形的 retract [@hatcher2002, 第2.C节]。我们不证明这一事实。它涵盖了球面、射影空间和曲面。

## 具有不动点性质的空间

一个空间$X$具有**不动点性质**，如果每个映射$X \to X$都有一个不动点。

::: proposition prop:lef-brouwer (布劳威尔定理再次出现) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设$X$是有限单纯复形的退化，且$H_0(X; \mathbb{Q}) \cong \mathbb{Q}$和$H_k(X; \mathbb{Q}) = 0$对$k > 0$成立。则$X$具有不动点性质。特别地，当$X$是收缩的，如同盘$D^n$一样时，该性质成立。
:::

::: proof
空间$X$是路径连通的，因此$f_*$将点类映射到点类，即$H_0(X; \mathbb{Q})$的同一个生成元。所以$L(f) = 1$，且@thm:lef-lefschetz成立。合同空间的同调等于一个点的同调（@def:htpy-contractible，@thm:shom-homotopy-invariance）。盘$D^n$与一个闭单纯形同胚，而闭单纯形是一个有限单纯复形。
:::

这是本书中布劳威尔定理的第三个证明，此前已有@thm:fgrp-brouwer和@cor:exc-brouwer。它也适用于锥体空间，例如有限单纯复形的锥体，或有限树。

紧致性不能被省略。直线$\mathbb{R}$和开区间$(0, 1)$是可缩的，但$x \mapsto x + 1$和$x \mapsto x^2$将它们的每一点都移动了。有限单纯复流形的 retract 是紧致的，因为它是紧致空间在重嵌映射下的像，因此@prop:lef-brouwer不适用于它们。

不动点性质传递到收缩核。设$r \colon X \to A$是到子空间$A$的收缩（@def:htpy-retraction），$f \colon A \to A$是映射。若$X$具有不动点性质，则$f r \colon X \to X$固定某个$x$。这个$x = f(r(x))$在$A$中，所以$r(x) = x$且$f(x) = x$。圆没有这个性质，因为$z \mapsto -z$移动每一点。所以$S^1$不是$D^2$的收缩核，这又一次是@cor:fgrp-no-retraction的结论。

::: proposition prop:lef-even-projective (即使是射影空间) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设 $n \ge 1$。空间 $\mathbb{R}P^{2n}$ 和 $\mathbb{C}P^{2n}$ 具有不动点性质。空间 $\mathbb{R}P^{2n-1}$ 和 $\mathbb{C}P^{2n-1}$ 不具有。
:::

::: proof
由@prop:cell-rpn可知，群$H_k(\mathbb{R}P^{2n})$与$k > 0$是有限的。因此$H_k(\mathbb{R}P^{2n}; \mathbb{Q}) = 0$对$k > 0$成立，且@prop:lef-brouwer适用。

设$f$是$\mathbb{C}P^{2n}$上的映射，$\alpha$是$H^2(\mathbb{C}P^{2n})$的生成元。则$f^* \alpha = d \alpha$对整数$d$成立，且$f^*(\alpha^k) = d^k \alpha^k$，因为$f^*$是环映射。由@thm:cup-projective知，$\alpha^k$生成$H^{2k}$。由@prop:coh-free-case$H^{2k} \cong \operatorname{Hom}(H_{2k}, \mathbb{Z})$，可知$f^*$是$f_*$的对偶。因此$f_*$也使$H_{2k} \cong \mathbb{Z}$乘以$d^k$。
$$ L(f) = 1 + d + d^2 + \cdots + d^{2n} . $$
对于$d = 1$这是$2n + 1$。否则它是$(d^{2n+1} - 1)/(d - 1)$，且$d^{2n+1} \neq 1$对整数$d \neq 1$成立。所以$L(f) \neq 0$。

对于奇数位置，线性映射$(x_1, x_2, \ldots, x_{2n-1}, x_{2n}) \mapsto (-x_2, x_1, \ldots, -x_{2n}, x_{2n-1})$作用于$\mathbb{R}^{2n}$没有实特征向量，因此它在$\mathbb{R}P^{2n-1}$上诱导的映射不固定任何直线。在$\mathbb{C}P^{2n-1}$处使用$[z_1 : z_2 : \cdots] \mapsto [-\bar{z}_2 : \bar{z}_1 : \cdots]$，并对每一对应用相同的规则。若存在不动点，则对某些$\lambda \in \mathbb{C}$有$-\bar{z}_2 = \lambda z_1$和$\bar{z}_1 = \lambda z_2$。于是得到$-\bar{z}_2 = \lambda \bar{\lambda} \bar{z}_2$，因此对每一对有$z_2 = 0$和$z_1 = 0$。
:::

在$\mathbb{R}P^2$上，若$\mathbb{R}^3$的一个可逆线性映射恰有一条实特征线，它就诱导出恰有一个不动点的映射（@fig:lef-rp2）。对不是由矩阵给出的映射，不动点仍然存在，但没有公式可以求出它。

::: figure fig:lef-rp2 {fig=g5-lef-rp2 width=0.55}
射影平面视为一个圆盘 $x^2 + y^2 \le 1$，一个点 $(x, y)$ 代表通过 $(x, y, \sqrt{1 - x^2 - y^2})$ 的直线，且边界上相对的点被等同。箭头显示由 $M = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 2 \end{pmatrix}$ 所诱导的映射，以及 $\theta = \frac{\pi}{6}$。其唯一不动点是中心，对应特征向量的直线 $e_3$。
:::

## 球面图示

::: proposition prop:lef-sphere-degree (球面的映射) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设 $n \ge 1$，设 $f \colon S^n \to S^n$为一个满足 $\deg f \neq (-1)^{n+1}$的映射。则 $f$存在不动点。若 $n$为偶数，则每个映射 $f$：$S^n$存在一点 $x$，使得 $f(x) = x$或 $f(x) = -x$成立。
:::

::: proof
由@eq:lef-sphere，$L(f) = 1 + (-1)^n \deg f$，其中$0$仅对$\deg f = (-1)^{n+1}$成立。球面是单纯形的边界，因此@thm:lef-lefschetz适用。对于偶数$n$，条件为$\deg f \neq -1$。若$\deg f = -1$，则$a f$的度为$(-1)(-1) = 1$，依据@prop:cell-antipodal和@thm:cell-degree-properties。所以$a f$有一个不动点$x$，且$f(x) = -x$。
:::

@prop:cell-antipodal的第二部分以另一种方式证明了第一个命题：没有不动点的映射是同伦于反向映射的。第二个命题说明，$S^{2n}$上的切向量场必在某处消失。确实，如果$v(x) \perp x$和$v(x) \neq 0$处处成立，则$f(x) = v(x) / |v(x)|$满足$f(x) \neq \pm x$。这又是@prop:cell-hairy-ball。

::: check chk:lef-theorem
1. 证明圆没有固定点性质，并计算旋转的$L$。
2. 设$X$为两个圆的楔积。求一个无不动点的映射$X \to X$，并计算其黎曼-勒施策茨数。
3. 哪些映射$f \colon S^3 \to S^3$未被@prop:lef-sphere-degree覆盖？给出一个没有不动点的例证。
:::
