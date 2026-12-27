---
title: 光滑射影曲线及其域
---

## 光滑曲线上的阶

::: definition def:cdiv-curve (光滑射影曲线)
一条**光滑射影曲线**是既不可约、又光滑、且维数为$1$的射影簇。
:::

::: lean def:cdiv-curve
:::

本章中，除非另作说明，*曲线*一词和字母$C$都指光滑射影曲线。直线$\mathbb{P}^1$是一条曲线。由@cor:bzt-smooth-irreducible可知，次数为$d \ge 1$的光滑齐次式$F$的零点集$V(F) \subseteq \mathbb{P}^2$是一条曲线，我们称其为次数为$d$的*光滑平面曲线*。我们反复使用两个事实。由维数的定义，$C$的闭子集若不为$C$，就是有限的。并且$C$的两个非空开子集相交，因为$C$不可约。

设 $p \in C$。局部环 $\mathcal{O}_{C,p}$由在 $p$处正则的 $k(C)$中的函数构成。它的分式域是 $k(C)$，其克鲁尔维数为 $1$。由于 $p$是一个光滑点，$\mathcal{O}_{C,p}$是一个正则局部环（@thm:tspc-cotangent）。维数为 $1$的正则局部环是离散赋值环（A7，@prop:rlr-dimension-one）。因此存在一个函数 $t \in \mathcal{O}_{C,p}$生成极大理想 $\mathfrak{m}_p$。每个非零元素 $f \in k(C)$均可表示为 $f = t^n u$，其中恰有一个整数 $n$和一个 $\mathcal{O}_{C,p}$中的单位 $u$。对于 $f \in \mathcal{O}_{C,p}$，这是 A7，@lem:dede-powers；一般情况下，$f$是两个这样的函数的商。

::: definition def:cdiv-order (点处的阶)
非零函数$f \in k(C)$在点$p \in C$处的**阶**是这个数$n$，记作$\operatorname{ord}_p f$。我们规定$\operatorname{ord}_p 0 = \infty$。若函数$t$满足$\operatorname{ord}_p t = 1$，则称它为$p$处的局部参数。若$n > 0$，则$p$是$f$在$n$处的*零点*。若$n < 0$，则$p$是$f$在$-n$处的*极点*。
:::

::: lean def:cdiv-order
:::

顺序是一个离散赋值，所以
$$ \operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g , \qquad \operatorname{ord}_p(f + g) \ge \min(\operatorname{ord}_p f, \operatorname{ord}_p g) , $$ {#eq:cdiv-order-rules}
若两个阶不同，则右边取等号。阶至少为$0$的函数正是在$p$处正则的函数，并且它们的值$f(p) \in k$。阶至少为$1$的函数正是满足$f(p) = 0$的函数。

在直线上，$t - a$是$a$处的局部参数，$1/t$是$\infty$处的局部参数，因此其中的阶就是 8.1 节中的阶。在光滑平面曲线的点$p$处，设$L$与$M$是满足$L(p) = 0$和$M(p) \ne 0$的线性形式。由@thm:pcrv-dvr，只要$L = 0$不是$p$处的切线，函数$L/M$就是$p$处的局部参数。

::: example ex:cdiv-cubic-orders (再看三次曲线)
设$\operatorname{char} k \ne 2$和$C : y^2 = x^3 - x$，其中点$O$在无穷远处。在$O$处的切线是$z = 0$，所以$w = x/y$是该点处的统一化参数。由@eq:cdiv-cubic-infinity和@eq:cdiv-cubic-orders可得，$\operatorname{ord}_O x = -2$和$\operatorname{ord}_O y = -3$。在点$(0, 0)$处的切线是$x = 0$。所以$y$是统一化参数，且$x = y^2/(x^2 - 1)$的阶为$2$。同样，$x - 1$和$x + 1$在$(1, 0)$和$(-1, 0)$处的阶均为$2$。在满足$b \ne 0$的点$(a, b)$处，切线不竖直，且$x - a$是统一化参数。
:::

::: lemma lem:cdiv-finite (有限个零点和极点) {lean="none: Mathlib has no function field of a smooth projective curve with its orders at points, so the finiteness of zeros and poles has no statement there"}
一个非零函数$f \in k(C)$仅有有限个零点和极点。
:::

::: proof
$f$的定义域是一个非空开集，所以它的补集是有限的。这个补集就是极点集。$f$的零点是$1/f$的极点。
:::

## 有理映射是态射

平面上的映射$(x, y) \mapsto [x : y]$在$(0, 0)$处无定义，且无论如何赋予该点一个值，都无法得到一个态射。在光滑曲线上这种情况不会发生（@fig:cdiv-extend）。设$C$为上述三次曲线，$p = (0, 0)$。对于仿射曲线上的点$q \ne p$，取过$p$和$q$的直线。这就是有理映射$q \mapsto [x : y]$。两个坐标都在$p$处消失。我们将两者都除以$y$，即阶数较小的函数。由于$x/y = y/(x^2 - 1)$，该映射在$p$附近是$[y/(x^2 - 1) : 1]$的。在$p$处其值为$[0 : 1]$，即切线。

::: figure fig:cdiv-extend {fig=g7-cdiv-extend width=0.72}
$y^2 = x^3 - x$的实点，以及一些过$p = (0, 0)$和曲线上的另一点$q$的直线。将$q$映到其对应直线的有理映射起初在$p$处无定义。当$q$趋向$p$时，这些直线趋于切线$x = 0$，这就是$p$处的值。
:::

::: proposition prop:cdiv-extend (从光滑曲线出发的有理映射) {lean="none: Mathlib has no rational maps from curves to projective varieties, so their extension at smooth points has no statement there"}
设$U$为一个维数为$1$的不可约准射影簇，其所有点均为光滑点，设$Y$为一个射影簇。每一个有理映射$\varphi : U \dashrightarrow Y$都是一个态射：其定义域为$U$。
:::

::: proof
设 $Y \subseteq \mathbb{P}^n$ 和 $p \in U$。映射在非空开集上是 $q \mapsto [f_0(q) : \dots : f_n(q)]$，其函数为 $f_i \in k(U)$，并非全部是 $0$。函数集合 $k(U)$ 在 $p$ 处的阶定义如同在 $C$ 中，因为仅局部环在 $p$ 处有意义。令 $m$ 为数 $\operatorname{ord}_p f_i$ 中的最小值，令 $t$ 为在 $p$ 处的统一生成元。函数 $g_i = t^{-m}f_i$ 在 $p$ 处是正则的，其中某个函数，比如 $g_j$，在 $p$ 处不是 $0$ 的。令 $V$ 为 $p$ 的一个开邻域，在此邻域内所有 $g_i$ 均为正则且 $g_j$ 无零点。则 $\psi : q \mapsto [g_0(q) : \dots : g_n(q)]$ 是一个态射 $V \to \mathbb{P}^n$，且在 $V$ 的稠密开子集上与 $\varphi$ 一致。集合 $\psi^{-1}(Y)$ 在 $V$ 中是闭集，并包含该稠密集。因此 $\psi$ 将 $V$ 映射到 $Y$，且 $p$ 在 $\varphi$ 的定义域中。
:::

每个假设都是必要的。平面的维数是$2$。对于$\operatorname{char} k \ne 2$，节点$y^2 = x^2 + x^3$不光滑，且映射$[x : y]$在其二重点处有两个极限。如果$Y$是$\mathbb{A}^1$且不是射影的，则$1/t$在$t = 0$处无定义。借助$Y = \mathbb{P}^1$，它在$\infty$处有定义。因此，每一个非常量$f \in k(C)$都是一个态射$f : C \to \mathbb{P}^1$，其极点是$\infty$上方的点。

::: corollary cor:cdiv-fields (曲线与域) {lean="none: Mathlib has no morphisms of smooth projective curves and no function fields of them, so the equivalence with fields has no statement there"}
设$C$和$C'$为光滑射影曲线。

1. 一个态射$\varphi : C \to C'$是常数或满射。
2. 映射$\varphi \mapsto \varphi^*$是从满同态$C \to C'$到$k$-代数同态$k(C') \to k(C)$的双射。
3. 若$k(C) \cong k(C')$为$k$-代数，则$C \cong C'$。
:::

::: proof
1. 图像$\varphi(C)$是闭集（@cor:mrat-image）。如果它不等于$C'$，那么它是有限的。它还是不可约的，因此是一个点。
2. 由@thm:mrat-function-fields可知，这些同态都是主导有理映射。由@prop:cdiv-extend可知，这些映射都是态射，且根据第1部分，主导态射是满射。
3. 设$\varphi$和$\psi$是一个域同构及其逆映射。则$\psi \circ \varphi$和$\varphi \circ \psi$是该域的恒等映射。由第2部分可知，它们是$C$和$C'$的恒等映射。
:::

所以，光滑射影曲线之间的双有理映射是同构。对于曲面，这不成立，第9章讨论其中的差异。

## 点是赋值环

::: proposition prop:cdiv-points (点与离散赋值环）{lean="none: Mathlib 中没有光滑射影曲线在其点处的局部环，因此与域 k(C) 的离散赋值环之间存在双射}") has no statement there"}
映射$p \mapsto \mathcal{O}_{C,p}$是从$C$的点到具有$k \subseteq V$和分数域为$k(C)$的离散赋值环$V$的双射。
:::

::: proof
*单射的。* 设$p \ne q$为$C \subseteq \mathbb{P}^n$中的点。存在线性形式$L$和$M$，使得$L(p) = 0$、$L(q) \ne 0$和$M$在$0$处不为$p$且不为$q$。函数$L/M$属于$\mathfrak{m}_p$，且是$\mathcal{O}_{C,q}$的一个单位。因此，这两个环具有不同的极大理想。

*满射。* 设$V$是一个这样的环，其赋值为$v$，并设$x_0, \dots, x_n$为$\mathbb{P}^n$的坐标。我们可以假设$x_0$在$C$上不恒为零，并令$f_i = x_i/x_0 \in k(C)$。选取$j$，使$v(f_j)$尽可能小。则$f_j \ne 0$，因为$f_0 = 1$，且对所有$i$有$f_i/f_j \in V$。这些函数生成了仿射部分$C \cap \{ x_j \ne 0 \}$的坐标环$A$，所以$A \subseteq V$。设$\mathfrak{n}$为$V$的最大理想。素理想$\mathfrak{n} \cap A$不是$0$。否则，$A$的所有非零元素都是$V$的单位，于是$V$将包含$A$的分式域$k(C)$。$A$的非零素理想属于仿射部分的一个真不可约闭子集，这个子集是一个点$p$。$A$中不在该理想内的元素是$V$的单位，因此$\mathcal{O}_{C,p} \subseteq V$。

假设$V$包含元素$f \notin \mathcal{O}_{C,p}$。那么$f = t^{-n}u$，它在$p$处有统一化子$t$，且有单位$u$和$n \ge 1$。所以$t^{-1} = t^{n - 1}u^{-1}f \in V$，且$V$包含所有形如$t^{m}u'$的元素，其中$m \in \mathbb{Z}$，而$u'$是$\mathcal{O}_{C,p}$的单位。于是$V = k(C)$，但离散赋值环不是域。故$V = \mathcal{O}_{C,p}$。
:::

对于$k(t)$而言，它在$k$上的离散赋值环是点$a \in k$对应的环，再加上一个，即$\infty$的环。

## 每一个域都有一个曲线

设$M$是$k$上有限生成的扩张域，超越次数为$1$。我们寻找一条以它为函数域的曲线。由@thm:vdim-hypersurface-model可知存在一条平面曲线，但它可能有奇点。整闭包可去掉这些奇点。

::: theorem thm:cdiv-model (光滑射影模型) {lean="none: Mathlib has no smooth projective model of a function field of transcendence degree 1, which needs the normalization of curves"}
设$M$是$k$的有限生成扩张域，且满足$\operatorname{trdeg}_k M = 1$。存在一条光滑射影曲线$C$，使得$k(C) \cong M$是$k$-代数，且任意两条这样的曲线彼此同构。$C$的点对应于满足$k \subseteq V$的离散赋值环$V$，其分式域为$M$。
:::

::: proof
唯一性是@cor:cdiv-fields的第3部分，最后一句话是@prop:cdiv-points。我们构造$C$。

*第1步。两个环。* 域$k$是完美域，因为它是代数闭的。由@lem:vdim-separating，存在$x \in M$，使得$M$是$k(x)$的有限可分扩张，且$x$在$k$上超越。设$B_1$与$B_2$分别是$k[x]$和$k[1/x]$在$M$中的整闭包。环$k[x]$与$k[1/x]$是主理想整环。由 A7，@prop:dede-closure、$B_1$与$B_2$是分式域为$M$的 Dedekind 整环。它们作为$k[x]$与$k[1/x]$上的模是有限生成的，因此是有限生成的$k$-代数。在$B_1$中对$x$取逆（原文如此），并在$B_2$中对$1/x$取逆（原文如此）。两次都得到$k[x, 1/x]$在$M$中的整闭包（A7，@prop:intx-normal-local），所以
$$ B_1[1/x] = B_2[x] . $$ {#eq:cdiv-two-rings}

*第二步：坐标。* 设$b_1, \dots, b_r$为与$B_1$及$x$一起构成$k$-代数的生成元，设$c_1, \dots, c_s$为与$B_2$及$1/x$一起生成的元素。由@eq:cdiv-two-rings可知，存在$N \ge 1$，使得对所有$i$和$j$有$x^{-N}b_i \in B_2$和$x^Nc_j \in B_1$。每一个$b_i$和每一个$c_j$都满足一个方程。
$$ b_i^e + a_1(x) \, b_i^{e - 1} + \dots + a_e(x) = 0 , \qquad c_j^e + a_1'(1/x) \, c_j^{e - 1} + \dots + a_e'(1/x) = 0 $$ {#eq:cdiv-integral-equations}
用依赖于$i$和$j$的多项式$a_l$和$a_l'$，例如$e$。我们将$N$扩大，直到它至少包含这些多项式的所有次数。考虑如下列表
$$ 1, \ x, \ x^2, \ \dots, \ x^N, \ b_1, \ \dots, \ b_r, \ x^Nc_1, \ \dots, \ x^Nc_s $$ {#eq:cdiv-model-list}
元素 $f_0, \dots, f_m$ 的 $M$。设 $J \subseteq k[X_0, \dots, X_m]$ 是由形式 $G$ 生成的理想，其中满足 $G(f_0, \dots, f_m) = 0$。它是同态映射 $X_i \mapsto f_iT$ 到多项式环 $M[T]$ 的核。因此 $J$ 是一个齐次素理想，而 $C = V(J) \subseteq \mathbb{P}^m$ 是一个不可约的射影变种，其维数为 $I(C) = J$（@thm:pvar-nullstellensatz）。它非空，因为 $X_0$ 的任意次幂都不在 $J$ 中。

*第3步。两个仿射片。* 若$f_i \ne 0$，则$C$的片段$X_i \ne 0$的坐标环是环$k[f_0/f_i, \dots, f_m/f_i] \subseteq M$。当$f_0 = 1$时，所有$f_j$都属于$B_1$，并且它们包含$x$与各个$b_i$。所以该环是$B_1$。当$f_N = x^N$时，商为$x^{-N}, \dots, x^{-1}, 1$、各个$x^{-N}b_i$与$c_j$。它们属于$B_2$并生成它。所以该环是$B_2$。因此$k(C) = M$且$\dim C = 1$（@thm:vdim-trdeg）。$C$在两个片段各点处的局部环是$B_1$与$B_2$在极大理想处的局部化。它们是离散赋值环（A7，@prop:dede-local），因此是正则的，这些点是光滑的。

*第4步。没有其他点。* 假设$q \in C$满足$X_0(q) = 0$与$X_N(q) = 0$。当$0 < i < N$时，形式$X_i^N - X_0^{N - i}X_N^i$属于$J$，因此对这些$i$，也有$X_i(q) = 0$。设$X$是$b_i$的坐标。在@eq:cdiv-integral-equations的第一个等式中，有$\deg a_l \le N \le Nl$。因此，$a_l(x)$中$x$的每个幂都是$l$个$1, x, \dots, x^N$中元素的乘积（原文如此），并且$a_l(x) = A_l(1, x, \dots, x^N)$，其中$A_l$是次数为$l$的形式。$X, X_0, \dots, X_N$中的形式$X^e + A_1X^{e - 1} + \dots + A_e$属于$J$。在$q$处，所有$A_l$都是$0$，因此$X(q) = 0$。现在设$X$是$x^Nc_j$的坐标。我们将第二个等式乘以$x^{Ne}$。此时系数是$x^{Nl}a_l'(1/x)$。这是关于$x$的多项式，且次数至多为$Nl$，因为$\deg a_l' \le Nl$。所以它仍是$1, x, \dots, x^N$中次数为$l$的形式，并像前面一样有$X(q) = 0$。而$q$的所有坐标都是$0$，这是不可能的。

所以$C$是两个部分的并集，它是一条光滑的射影曲线。
:::

::: example ex:cdiv-hyperelliptic-model (一个多项式的两个平方根)
设$\operatorname{char} k \ne 2$，设$h \in k[x]$的次数为$2m + 1$或$2m + 2$，满足$m \ge 0$，并且只有单根，设$M = k(x, y)$满足$y^2 = h(x)$。仿射曲线$y^2 = h(x)$是光滑的：若有奇点，则有$2y = 0$和$h'(x) = 0$，于是$x$是重根。所以$k[x, y]/(y^2 - h)$是整闭的（A7，@prop:dede-local），且它是$B_1$。设$u = 1/x$和$c = y/x^{m + 1}$。则
$$ c^2 = u^{2m + 2} \, h(1/u) = \tilde h(u) , $$ {#eq:cdiv-chart-infinity}
且$\tilde h$是只有单根的多项式，次数为$2m + 2$或$2m + 1$。所以$B_2 = k[u, c]$。我们可以取$N = m + 1$和$b_1 = x^Nc_1 = y$。光滑射影模型是该像的闭包。
$$ (x, y) \mapsto [1 : x : x^2 : \dots : x^{m + 1} : y] \in \mathbb{P}^{m + 2} . $$ {#eq:cdiv-hyperelliptic-model}
它在$x = \infty$上有一个或两个点，即满足$u = 0$和$c^2 = \tilde h(0)$的点。若$\deg h = 2m + 1$，则$\tilde h(0) = 0$。有一个点，我们称之为$O$，且$c$是该点处的一个一致化元。函数$u$的阶为$2$。所以
$$ \operatorname{ord}_O x = -2 , \qquad \operatorname{ord}_O y = \operatorname{ord}_O (c \, u^{-m - 1}) = -(2m + 1) . $$ {#eq:cdiv-hyperelliptic-orders}
:::

这里$N = m + 1$就足够了：方程$y^2 - h(x) = 0$的系数$a_2 = -h$次数至多为$2N$，而第4步只需要$\deg a_l \le Nl$。对于$m \ge 2$，$y^2 = h(x)$在$\mathbb{P}^2$中的射影闭包*不是*光滑模型。若$\deg h = 2m + 1 \ge 5$，其方程为$y^2z^{2m - 1} = \dots$，而在$y = 1$这一块中，每一项关于$x$和$z$的次数都至少为$2$。所以$[0 : 1 : 0]$是一个奇点。$\deg h = 2m + 2 \ge 4$的情形相同。第8.8节表明，对于$m = 2$，光滑模型不与任何光滑平面曲线同构。

::: check chk:cdiv-curves
1. 求$\operatorname{ord}_p(y - x)$在$y^2 = x^3 - x$上（$\operatorname{char} k \ne 2$）的点$p = (0, 0)$、$p = (1, 0)$和$p = O$处的值。
2. 将函数$x/y$在点$p = (1, 0)$附近表示为到$\mathbb{P}^1$的态射，并求出该点处的值。
3. 在例题中，设$h = x^6 + 1$，且$\operatorname{char} k \ne 2, 3$。光滑模型中有哪些点位于$x = \infty$之上？
:::
