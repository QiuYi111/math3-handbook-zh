---
title: 子空间
---

子集$Y$是度量空间$X$的一个度量空间，配备子空间度量（@def:ms-subspace-metric），因此具有自身的开集。这些开集与$X$中的开集不同。区间$[0, 1)$在$\mathbb{R}$中不是开集，但在空间$Y = [0, 1]$中，关于$0$的球$B_Y(0, \tfrac12) = [0, \tfrac12)$包含于$[0, 1)$，因而$[0, 1)$在$Y$中是开集（@fig:mtop-relative-open）。

::: definition def:mtop-relatively-open (相对开放集)
设 $Y \subseteq X$ 具有子空间度量。当一个集合 $U \subseteq Y$ 是度量空间 $Y$ 中的开集时，称其在 $Y$ 中是**开的**，或在 $Y$ 中是**相对开的**。一个集合在 $Y$ 中是闭集，当且仅当它在 $Y$ 中的补集在 $Y$ 中是开集。
:::

::: lean def:mtop-relatively-open
:::

一个$Y$是同一个中心的$X$球在$Y$上的迹：$B_Y(y, r) = Y \cap B(y, r)$，因为这两个集合都包含距离$y$小于$r$的$Y$上的点。这从$X$的开集得到了$Y$的开集。

::: proposition prop:mtop-relatively-open (子空间的开集)
设 $Y \subseteq X$。集合 $U \subseteq Y$在 $Y$中是开集，当且仅当 $U = Y \cap V$对某个在 $X$中开的集合 $V$成立。集合 $C \subseteq Y$在 $Y$中是闭集，当且仅当 $C = Y \cap F$对某个在 $X$中闭的集合 $F$成立。
:::

::: proof
若$V$在$X$和$y \in Y \cap V$中是开集，存在一个球$B(y, r)$包含于$V$，所以$B_Y(y, r) = Y \cap B(y, r)$包含于$Y \cap V$。因此$Y \cap V$在$Y$中是开集。反之，设$U$在$Y$中是开集。对每个$y \in U$选取$r_y > 0$满足$B_Y(y, r_y) \subseteq U$，并令$V$为球$B(y, r_y)$在$X$中的并集。则$V$在$X$中是开集，且$Y \cap V$是集合$Y \cap B(y, r_y) = B_Y(y, r_y)$的并集，该并集是$U$。

对于闭集，取补集：$Y \setminus (Y \cap V) = Y \cap (X \setminus V)$。
:::

::: lean prop:mtop-relatively-open
:::

::: figure fig:mtop-relative-open {fig=n3-mtop-relative-open width=0.8}
区间$[0, 1)$在$Y = [0, 1]$中是开集，因为它是$\mathbb{R}$中的开区间$(-1, 1)$与$Y$的交。在$Y$中，围绕$0$、半径为$\tfrac12$的球是$[0, \tfrac12)$，即$\mathbb{R}$中的球$(-\tfrac12, \tfrac12)$的一半。
:::

::: example ex:mtop-subspace-examples (子空间的开集与闭集)
1. 在$Y = [0, 1]$中，集合$[0, 1) = Y \cap (-1, 1)$是开集。集合$(\tfrac12, 1]$在$Y$中是开集，集合$[0, \tfrac12]$在$Y$中是闭集。
2. 在$Y = \mathbb{Q}$中，集合$A = \{ q \in \mathbb{Q} : q^2 < 2 \}$是开集也是闭集。它既是$\mathbb{Q} \cap (-\sqrt2, \sqrt2)$，也是$\mathbb{Q} \cap [-\sqrt2, \sqrt2]$，因为$\pm\sqrt2$不是有理数。所以$\mathbb{Q}$被分成两个开部分，即$A$及其补集，第六章指出$\mathbb{Q}$不连通。
3. 在$Y = \mathbb{Z}$中，每个集合$\{n\} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$都是开集。因此，$\mathbb{Z}$的每个子集在$\mathbb{Z}$中都是开集，如同离散空间中的情形。
:::

若$Y$在$X$中是开集，则$Y$的子集在$Y$中是开集当且仅当它在$X$中是开集，因为$Y \cap V$是$X$中两个开集的交集。同样地，若$Y$在$X$中是闭集，则在$Y$中闭的集合正是那些在$X$中闭且包含于$Y$的集合。$A \subseteq Y$在$Y$中的闭包是$Y \cap \overline{A}$，其中$\overline{A}$是$X$中的闭包。因此$\mathbb{Q}$在$\mathbb{R}$中是稠密的，其在子空间$\mathbb{Q}$中的闭包就是$\mathbb{Q}$本身。

::: check chk:mtop-subspaces
1. $(0, 1]$在$Y = [-1, 1]$中是否开？在$Y = [0, 1]$中是否开？在$Y = (0, 2)$中是否闭？
2. 证明：每个只含一个点的集合在$\mathbb{R}$的子空间$\{ 1/n : n \ge 1 \}$中是开集，而$\{0\}$在$\{0\} \cup \{ 1/n : n \ge 1 \}$中不是开集。
3. 在平面的子空间$\{ x \in \mathbb{R}^2 : x_2 = 0 \}$中，描述开集。
:::

## 从 R^n 到度量空间 {#sec:mtop-link-n2 link=N2}

N2 的第 2 章用球构造了$\mathbb{R}^n$的开集。它的某些结果只用到三角不等式，本章在每个度量空间中都证明了它们。另一些结果用到坐标或$\mathbb{R}$的完备性，它们在有些度量空间中不成立。

在每个度量空间中，成立的结果如下。球是开集，闭球是闭集（@prop:top-balls-open，此处@prop:mtop-ball-open）。并集与交集的规则成立（@prop:top-unions-intersections，此处@thm:mtop-open-set-algebra）。一个集合的内部是包含于该集合内的最大开集，其闭包是围绕该集合的最小闭集（@prop:top-interior-closure，此处@thm:mtop-closure-limits）。一个集合是闭集，当且仅当它包含其所有收敛序列的极限（@prop:top-closed-sequences，此处@thm:mtop-closed-sequential）。

需要$\mathbb{R}^n$的结果如下。每个坐标收敛则在度量（@prop:coordinatewise-convergence）下收敛，而$\ell^\infty$表明这在无穷多个坐标上不成立。每个有界序列都有收敛子列（@thm:bolzano-weierstrass-rn），而序列$e^{(n)}$的$\ell^\infty$说明这一点不成立。每个柯西序列都收敛（@prop:top-cauchy-complete），但在$\mathbb{Q}$中不成立，如第三章所示。闭有界集就是紧集（@thm:heine-borel），第四章表明这在$\ell^\infty$和$C[0, 1]$中不成立。一个球的闭包是闭球，而@ex:mtop-discrete-closure表明在离散空间中这一点不成立。
