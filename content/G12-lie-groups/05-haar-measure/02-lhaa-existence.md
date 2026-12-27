---
title: 左哈达测度
---

本章中，$G$是维数为$n$的李群，其李代数为$\mathfrak{g}$。和 G4 中的每个流形一样，它具有可数基，但可能有不可数个连通分支。$G$的每个开集都是可数个紧集的并。因此，由@thm:rmk-regular可知，$G$上在紧集上有限的博雷尔测度是拉东测度，而且它是 σ-有限的，这正是富比尼定理所需要的条件。

对于$g \in G$和$A \subseteq G$，设$gA = \{ ga : a \in A \}$和$Ag = \{ ag : a \in A \}$。

::: definition def:lhaa-left-haar (左不变测度与右不变测度)
$G$上的**左哈尔测度**是$G$上满足$\mu \ne 0$的拉东测度，并且对所有$g \in G$和所有博雷尔集$A$都有$\mu(gA) = \mu(A)$。右哈尔测度则满足$\mu(Ag) = \mu(A)$。
:::

::: lean def:lhaa-left-haar
:::

这是李群上 N6 中的哈尔测度。对函数而言，这意味着对每个博雷尔函数$f \ge 0$和每个$g \in G$都有$\int_G f(gx) \, d\mu(x) = \int_G f(x) \, d\mu(x)$。在$\mathbb{R}^n$中，群是交换群，勒贝格测度就是一个例子。

::: example ex:lhaa-axb (映射 $ax + b$)
设$G$是$a > 0$时映射$x \mapsto ax + b$构成的群，记作$(a, b)$，其乘法为$(c, d)(a, b) = (ca, cb + d)$。左乘$(c, d)$是半平面上的仿射映射，行列式为$c^2$，它把$a^2$乘以$c^2$。因此由@thm:cvar-change-of-variables可知，测度$\frac{da \, db}{a^2}$是左哈尔测度。右乘$(c, d)$是$(a, b) \mapsto (ac, ad + b)$，其行列式为$c$，它把$a$乘以$c$。因此$\frac{da \, db}{a}$是右哈尔测度。两者互不为倍数。

设$Q$为盒子$1 \le a \le 2$，$0 \le b \le 1$。它的左测度为$\int_1^2 a^{-2} \, da = \frac12$。对于$k, m \in \mathbb{Z}$，左平移$(2^k, 2^k m) \, Q$是盒子$2^k \le a \le 2^{k+1}$，$2^km \le b \le 2^k(m + 1)$。这些盒子覆盖半平面，且左测度都为$\frac12$（@fig:lhaa-axb）。
:::

::: figure fig:lhaa-axb {fig=g12-lhaa-axb width=0.9}
方框$Q$的左平移，在映射$ax + b$的半平面中。每个方框都有左哈尔测度$\frac12$。在直线$a = 0$附近，这些方框在图中很小，因为密度$a^{-2}$在那里很大。
:::

## 一个形式的度量

一个没有零点的次数为$n$的形式，在带方向的流形上以及在无方向的流形上都给出正测度。

::: lemma lem:lhaa-density (一个形式的度量) {lean="none: Mathlib has no measure of a differential form on a manifold"}
设$M$是维数为$n$的流形，$\omega$是$M$上的$n$-形式，且处处不为$0$。

1. 在$M$上存在唯一的博雷尔测度$|\omega|$，使得对每个满足$\omega = h \, dx^1 \wedge \dots \wedge dx^n$的坐标图$x \colon U \to \mathbb{R}^n$以及每个博雷尔集$A \subseteq U$
$$ |\omega|(A) = \int_{x(A)} |h \circ x^{-1}| \, dm . $$ {#eq:lhaa-density}
它是一个拉东测度，且每个非空开集都有正的测度。
2. 设$F \colon M \to M$是微分同胚，对函数$u$有$F^*\omega = u\,\omega$。那么对所有博雷尔集$A$都有$|\omega|(F(A)) = \int_A |u| \, d|\omega|$。
:::

::: proof
1\. 若$y$是$U$上的另一个图卡，则$h$按因子$\det D(x \circ y^{-1})$变化。由@thm:cvar-change-of-variables取该行列式的绝对值，积分不变。所以@eq:lhaa-density在每个图卡区域上定义测度，且两者在交集上一致。用图卡区域$U_1, U_2, \dots$覆盖$M$，这些图卡区域在更大的图卡中具有紧闭包。集合$V_i = U_i \setminus (U_1 \cup \dots \cup U_{i-1})$两两不交并覆盖$M$。所以$|\omega|(A) = \sum_i |\omega|(A \cap V_i)$是唯一可能的定义，并且它是满足@eq:lhaa-density的测度。每个$U_i$的测度有限，且紧集被有限多个$U_i$覆盖。任一非空开集包含某个图卡中的开集，其中$|h \circ x^{-1}| > 0$的积分为正。

两边都是$A$上的测度。因此只需取$A$位于坐标图$(U, x)$中，使得$F(U)$位于坐标图$(V, y)$中，并且满足$\omega = h \, dx^1 \wedge \cdots$和$\omega = k \, dy^1 \wedge \cdots$。设$\varphi = y \circ F \circ x^{-1}$。那么由$F^*\omega = u\omega$可知$(k \circ F \circ x^{-1})\det D\varphi = (uh) \circ x^{-1}$。变量替换$\varphi$给出结论。
:::

## 存在性与唯一性

::: theorem thm:lhaa-haar (李群的哈尔测度)
设$G$是一个维数为$n$的李群。

1. 设$\omega$是$G$上的$n$-形式，且左不变，满足$\omega \ne 0$。那么$|\omega|$是左哈尔测度。
2. 如果$\mu$和$\nu$是$G$上的左哈尔测度，那么$\nu = c\mu$，其中$c > 0$是一个数。
3. 左哈尔测度在非空开集上为正。它的总质量为有限，当且仅当$G$是紧的。
:::

::: proof
1\. 这样的形式存在。它在$e$处可以取任意值$\omega_e \ne 0$，并令$\omega_g = (L_{g^{-1}})^*\omega_e$。它光滑且处处不为$0$。由@lem:lhaa-density（取$F = L_g$和$u = 1$）可知，该测度是左不变的。

3\. 设$\mu$是左哈尔测度，$U$是非空开集，且$\mu(U) = 0$。有限多个平移$gU$覆盖给定的紧集，所以每个紧集的测度为$0$。由于$G$是可数个紧集的并，故$\mu = 0$，矛盾。如果$G$是紧的，那么$\mu(G) < \infty$。否则，取$e$的一个紧邻域$U$，并选取$g_1, g_2, \dots$，使得$g_{k+1}$不在紧集$\bigcup_{i \le k} g_iUU^{-1}$中。那么集合$g_iU$两两不交，且具有相同的正测度。因此$\mu(G) = \infty$。

2\. *证明.* 把$f$关于$\mu$的积分写成两部分之积：一个固定函数的积分乘以$\mu$，再乘以只含$\nu$的数。设$f$和$\varphi$是$G$上取值于$[0, \infty)$的连续紧支集函数（紧支集），并设$\varphi \ne 0$。设$D(x) = \int_G \varphi(yx) \, d\nu(y)$。函数$y \mapsto \varphi(yx)$连续且具有紧支集，并在某个非空开集上为正。因此由第3部分组成$0 < D(x) < \infty$。$G \times G$的博雷尔集构成乘积 σ-代数，因为$G$具有可数基。由@thm:fub-tonelli可知，$D$是博雷尔函数。函数$h(x, y) = f(x)\varphi(yx)/D(x)$是$G \times G$上取值于$[0, \infty)$的博雷尔函数，并且$\int_G\int_G h(x, y) \, d\nu(y) \, d\mu(x) = \int_G f(x) \, d\mu(x)$。现在分四步变换左边。由@thm:fub-tonelli交换积分。由$\mu$在积分中把$x$换成$y^{-1}x$。再次交换积分。由$\nu$在积分中把$y$换成$xy$。左边变为
$$ \int_G\!\int_G h\big( (xy)^{-1}x, \, xy \big) \, d\nu(y) \, d\mu(x) = \int_G\!\int_G h(y^{-1}, xy) \, d\nu(y) \, d\mu(x) . $$
这里 $h(y^{-1}, xy) = f(y^{-1})\varphi(x)/D(y^{-1})$。我们得到
$$ \int_G f \, d\mu = \int_G \varphi \, d\mu \cdot \int_G \frac{f(y^{-1})}{D(y^{-1})} \, d\nu(y) . $$ {#eq:lhaa-ratio}
最后一个因子不含$\mu$。同样的公式对$\nu$代替$\mu$也成立。由于$\int\varphi \, d\mu > 0$和$\int\varphi \, d\nu > 0$，所以对所有$f$都有$\int f \, d\nu = c\int f \, d\mu$，其中$c = \int\varphi \, d\nu/\int\varphi \, d\mu$。因此由@thm:rmk-riesz中的唯一性，$\nu = c\mu$成立。
:::

::: lean thm:lhaa-haar
:::

N6 对一切局部紧群证明了同一定理（@thm:rmk-haar）。对它们来说，存在性需要另一种构造，因为它们没有形式可用。

为什么没有出现符号？映射$L_g$保持$\omega$以及由它确定的定向。右平移可能反转这个定向，例如用$O(2)$中的反射所作的右平移。但$|\omega|$中只有绝对值，所以这样的映射只以正因子改变测度。5.3 节会求出这个因子。

从现在起，设$\mu_G$是$G$上的左哈尔测度。如果$G$是紧的，我们选取满足$\mu_G(G) = 1$的那一个。如果$G$是离散且无限的，我们采用计数测度。在$G$上的积分中，我们也把$dg$记作$d\mu_G(g)$。

::: check chk:lhaa-existence
1. 第 2 部分的证明在哪里用到了测度是 σ-有限的？
2. @ex:lhaa-axb中哪个左不变形式给出测度$da \, db/a^2$？用形式$a^{-1}da$和$a^{-1}db$表示它。
3. 设$H$是$G$的开子群。证明$\mu_G$在$H$上的限制是$H$上的左哈尔测度。
:::
