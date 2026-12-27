---
title: 有限维赋范空间
---

在函数空间中，两个范数可能产生不同的收敛序列，线性映射也可能不连续。在$\mathbb{R}^n$中，这种情况都不会发生。本节证明其原因，即球面的紧致性，并说明单位球的紧致性恰好成立于有限维情形。

向量组$e_1, \dots, e_n$称为$V$的一个基，是指$V$中每个向量$x \in V$都能写成和式$x = c_1 e_1 + \dots + c_n e_n$，且系数$c_1, \dots, c_n$唯一；这组数称为$x$的坐标。有有限个基的向量空间称为有限维空间，它的所有基所含向量的个数$n$相同，这个数就是它的维数。坐标把$V$变成$\mathbb{R}^n$：映射$c \mapsto \sum c_k e_k$是从$\mathbb{R}^n$到$V$的线性双射。空间$\ell^1$和$C[0, 1]$都不是有限维的。例如，$1, x, x^2, \dots$中的函数$C[0, 1]$线性无关：和式$\sum_{k \le n} c_k x^k$是零函数，当且仅当所有$c_k$都等于$0$。

::: proposition prop:nsp-norms-equivalent (有限维中的范数)
在有限维向量空间上，任意两种范数都是等价的。
:::

::: proof
取$V$的一组基$e_1, \dots, e_n$，并令$\lVert x \rVert_1 = \sum_k |c_k|$对$x = \sum_k c_k e_k$成立。这是$V$上的一个范数。范数等价是一个等价关系，所以只需证明$V$上每个范数$\lVert \cdot \rVert$都与$\lVert \cdot \rVert_1$等价。令$B = \max_k \lVert e_k \rVert$。由三角不等式得
$$ \lVert x \rVert \le \sum_k |c_k| \, \lVert e_k \rVert \le B \lVert x \rVert_1 . $$
对于另一个方向的估计，令$\varphi(c) = \lVert \sum_k c_k e_k \rVert$对$c \in \mathbb{R}^n$成立。由同一个不等式和@prop:nsp-norm-metric可得$|\varphi(c) - \varphi(c')| \le B \sum_k |c_k - c_k'|$。因此$\varphi$在带有范数$\lVert \cdot \rVert_1$的$\mathbb{R}^n$上连续。球面$S = \{ c \in \mathbb{R}^n : \sum_k |c_k| = 1 \}$是闭集且有界，并且$\mathbb{R}^n$上的范数$\lVert \cdot \rVert_1$和$\lVert \cdot \rVert_2$等价。由@thm:cpt-heine-borel可知$S$是紧集。由@thm:mcont-extreme-value可知，$\varphi$在$S$上于某点$c$处取到最小值$a$。于是$a > 0$，因为当$\sum_k c_k e_k \ne 0$时$c \ne 0$。对$x \ne 0$，向量$x/\lVert x \rVert_1$的坐标在$S$中，所以$\lVert x \rVert \ge a \lVert x \rVert_1$。
:::

::: corollary cor:nsp-finite-dim (推论)
设$V$为有限维赋范空间。

1. 空间$V$是完备的。
2. 每个有限维子空间都是范数空间$W$中的闭集$W$。
3. 从$V$到赋范空间的每一个线性映射都是有界的。
4. $V$的一个子集是紧致的，当且仅当它是闭集且有界。
:::

::: proof
设$\Phi(c) = \sum_k c_k e_k$是$V$的一组基。由@prop:nsp-norms-equivalent知存在$a, b > 0$使$a \lVert c \rVert_1 \le \lVert \Phi(c) \rVert \le b \lVert c \rVert_1$成立。因此$\Phi$及它的逆映射都是利普希茨映射。它们把柯西列映成柯西列，把收敛列映成收敛列，把有界集映成有界集。第1部分由$\mathbb{R}^n$的完备性（见@prop:cmpl-rm-complete）得出。第2部分由第1部分和@thm:cmpl-closed-subspace得出。在第3部分中，设$T$是线性映射。则
$$ \lVert Tx \rVert \le \sum_k |c_k| \, \lVert Te_k \rVert \le \Big( \max_k \lVert Te_k \rVert \Big) \lVert x \rVert_1 \le \frac{\max_k \lVert Te_k \rVert}{a} \lVert x \rVert . $$
在第4部分中，设$A \subseteq V$是闭集且有界。它在$\Phi$下的原像是$\mathbb{R}^n$中的闭集且有界，因此由@thm:cpt-heine-borel知它是紧集。它在$\Phi$下的像$A$由@thm:mcont-compact-image知是紧集。由@prop:cpt-closed-bounded可知，在任何度量空间中，紧集都是闭集且有界。
:::

::: lean cor:nsp-finite-dim
:::

## 里斯引理

在无限维时，第4部分不成立。在$\ell^2$中，单位向量$e_k$满足：对$j \ne k$，$d_2(e_j, e_k) = \sqrt 2$。因此闭单位球不是紧集（@prop:cpt-l2-ball）。那个证明依赖$e_k$之间的直角。一般的赋范空间没有角度，下一个引理就是用来替代直角的。

::: theorem thm:nsp-riesz-lemma (里斯引理)
设$V$是赋范空间，$Y$是满足$Y \ne V$的闭子空间，并设$0 < \theta < 1$。则存在$x \in V$，满足$\lVert x \rVert = 1$，并且对每个$y \in Y$都有$\lVert x - y \rVert \ge \theta$。
:::

::: proof
取$v \in V$不在$Y$中，并令$d = \inf_{y \in Y} \lVert v - y \rVert$为它到$Y$的距离。则$d > 0$：否则，$Y$中的点可以任意接近$v$，于是$v$就在$Y$的闭包中，而该闭包就是$Y$。因为$d/\theta > d$，存在$y_0 \in Y$使$\lVert v - y_0 \rVert \le d/\theta$成立。令$x = (v - y_0)/\lVert v - y_0 \rVert$，于是$\lVert x \rVert = 1$。对$y \in Y$，向量$y' = y_0 + \lVert v - y_0 \rVert \, y$在$Y$中，且
$$ \lVert x - y \rVert = \frac{\lVert v - y' \rVert}{\lVert v - y_0 \rVert} \ge \frac{d}{d/\theta} = \theta . $$
:::

::: lean thm:nsp-riesz-lemma
:::

@fig:nsp-riesz-lemma演示了平面中范数为$\lVert \cdot \rVert_\infty$时的证明，此时单位球面是一个正方形。

::: figure fig:nsp-riesz-lemma {fig=n3-nsp-riesz-lemma width=0.55}
$\mathbb{R}^2$展示了兰兰在最大范数下对里斯引理的证明：直线为$Y$，且$\theta = 0.6$成立。阴影带包含到$Y$的距离小于$\theta$的点。点$y_0 \in Y$满足$\lVert v - y_0 \rVert \le d/\theta$，而沿$v - y_0$方向的单位向量$x$位于正方形上，在阴影带之外。
:::

::: corollary cor:nsp-compact-ball (紧单位球)
赋范空间$V$的闭单位球$\{ x \in V : \lVert x \rVert \le 1 \}$是紧的，当且仅当$V$是有限维的。
:::

::: proof
若$V$是有限维的，则闭单位球是闭集且有界，由@cor:nsp-finite-dim知它是紧集。设$V$是无限维的。取任意$x_1$满足$\lVert x_1 \rVert = 1$。假设已选定$x_1, \dots, x_n$。它们的实系数线性组合构成有限维子空间$Y_n$，由@cor:nsp-finite-dim知\(Y_n\) 是闭的，且$Y_n \ne V$。对$\theta = \tfrac12$使用里斯引理，取$x_{n+1}$满足$\lVert x_{n+1} \rVert = 1$，并对所有$y \in Y_n$有$\lVert x_{n+1} - y \rVert \ge \tfrac12$，特别对$y = x_1, \dots, x_n$成立。闭单位球中的序列$(x_n)$满足：对$m \ne n$，$\lVert x_n - x_m \rVert \ge \tfrac12$，因此没有子列是柯西列，也就没有子列收敛。由@thm:cpt-sequential-equivalence知，闭单位球不是紧集。
:::

::: lean cor:nsp-compact-ball
:::

所以$C[0, 1]$、$\ell^1$和$c_0$中的闭有界集不一定是紧集，这类集合上的连续函数可能没有最大值。第10章刻画的正是$C(K)$中的紧集：由阿泽拉-阿斯科利定理，它们是闭的、有界的且等度连续的集合。

::: check chk:nsp-finite-dim
1. 在$a \lVert x \rVert_1 \le \lVert x \rVert_\infty \le b \lVert x \rVert_1$条件下，求$a$和$b$的最佳值；不等式定义在$\mathbb{R}^3$上。
2. 设$V$为$[0, 1]$上次数不超过$2$的多项式组成的空间。映射$p \mapsto p'$在$V$上配上确界范数时是否有界？
3. 在$\ell^\infty$中，设$Y$为具有$x_1 = 0$的序列子空间。求一个单位向量$x$，使得对所有$y \in Y$都有$\lVert x - y \rVert_\infty \ge 1$。
:::

## R^n 与矩阵的范数 {#sec:nsp-link-n2 link=N2,A1}

本章对 N2 第一章的内容加以推广，使之适用于一般空间。N2 定义了在$\mathbb{R}^n$（@def:rn-norm）上的范数以及等价范数（@def:equivalent-norms）。它借助 Bolzano-Weierstrass 定理，逐坐标证明了$\mathbb{R}^n$上的所有范数都等价（@thm:norms-equivalent）。@prop:nsp-norms-equivalent把这一结论推广到每个有限维空间，用球面的紧性代替序列。@def:operator-norm（@prop:operator-norm-bound）的矩阵算子范数和界$\lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$，以及$\mathbb{R}^n$上线性映射的连续性（@prop:linear-maps-continuous），都是取$V = \mathbb{R}^n$时@def:nsp-operator-norm和@cor:nsp-finite-dim的情形。N2 把这些结果用于$\mathbb{R}^n$上映射的导数，本卷第11章则用$L(V, W)$研究 Banach 空间之间映射的导数。

本章讨论的向量空间就是 A1 中的向量空间（@def:vector-space），数域为$\mathbb{R}$。A1 定义了子空间（@def:subspace）、基（@def:basis）和维数（@def:dimension），并证明了有限维空间的所有基元素个数相同。A1 中的线性映射（@def:linear-map）就是@sec:nsp-operators中的线性映射。A1 讨论所有线性映射。在无限维情形下，有界线性映射才是实用的那一类，因为只有它们连续。
