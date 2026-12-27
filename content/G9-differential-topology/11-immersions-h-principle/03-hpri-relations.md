---
title: 关系与形式解
---

浸入是映射的一阶导数的一个条件。关于这类条件的其他情况，我们能说些什么？本节将它们统一成一种语言，并表明从形式解到真正解的过渡有时可行，有时不可行。

## 把条件看作射流集合

一个点$J^1(M, N)$是三元组$(x, y, L)$，包含$x \in M$、$y \in N$以及一个线性映射$L \colon T_xM \to T_yN$（@def:trnv-jet）。一个光滑映射$f \colon M \to N$给出点$j^1f(x) = (x, f(x), df_x)$。

::: definition def:hpri-relation (一阶关系) {lean="none: Mathlib has no manifold of jets, so it has no relations as sets of jets"}
从$M$到$N$的映射的**一阶偏微分关系**是子集$\mathcal{R} \subseteq J^1(M, N)$。$\mathcal{R}$的*解*是光滑映射$f$，使得对所有$x \in M$都有$j^1f(x) \in \mathcal{R}$。

$\mathcal{R}$的*形式解*是一对$F = (f, A)$，其中$f \colon M \to N$是光滑映射，$A \colon TM \to TN$是$f$上的光滑丛同态，并且对所有$x \in M$都有$(x, f(x), A_x) \in \mathcal{R}$。我们称$f$为$F$的*底映射*。若$A_x = df_x$，则称对$F$在$x$处是*完备的*。*形式解的同伦*是一族形式解$(f_t, A_t)$，它光滑依赖于$(x, t)$。
:::

一个在每一点都全纯的形式解就是一个解。若$\mathcal{R}$是$J^1(M, N)$的开子集，则称该关系是*开放的*。

有些关系有名称。对于浸入关系$\mathcal{R}_{\mathrm{imm}}$，映射$L$是单射，其形式解称为形式浸入。对于淹没关系，$L$是满射。对于函数关系$f \colon M \to \mathbb{R}$，只要没有临界点，就有$L \neq 0$。这三种关系都是开放的。如果$M$和$N$都有黎曼度量，那么对所有$v \neq 0$都要求条件$|L(v)| < |v|$成立，这也是一个开放条件，其解称为*短*映射。条件$|L(v)| = |v|$不是开放的。它的解是保持每条曲线长度的映射。

::: definition def:hpri-h-principle (h-原理) {lean="none: Mathlib has no jets and no statement on homotopies of formal solutions"}
关系$\mathcal{R}$满足**h-原理**，如果$\mathcal{R}$的每一个形式解都可以通过形式解的同伦连接到一个全纯解。

- 如果对每个形式解$(f, A)$和每个连续函数$\delta \colon M \to (0, \infty)$，都能选取这样的同伦，使其基映射$f_t$满足$|f_t(x) - f(x)| < \delta(x)$，则称此原理*在基映射附近*成立。这里，$N$是某个$\mathbb{R}^K$的子流形，并且作为子集是闭的。
- 如果对每个在$C$的某个邻域内所有点上都全纯的形式解，都能选取这样的同伦，使其在闭集$C \subseteq M$附近保持不变，则称此原理*相对于闭集*成立。
- 如果对每个流形$P$都满足以下条件，则称此原理*带参数*成立。设$F_p$，$p \in P$，是关于$(p, x)$光滑的一族形式解。那么存在同伦$F_{p,t}$，它关于$(p, x, t)$光滑，把$F_{p,0} = F_p$连接到全纯解$F_{p,1}$。在相对形式中，$C$是$P \times M$的闭子集。
:::

字母 h 代表同伦。该原理把关于导数的问题归结为关于连续映射的问题。对于参数$P = \mathbb{R}$，它说明两个解何时能通过一系列解连接起来，正如@sec:hpri-immersions所示。

## 两个关系中成立的情况

::: example ex:hpri-line (直线上满足$f' \neq 0$的函数)
形式解是一对在$\mathbb{R}$上的光滑函数$(f, a)$，其中$a$没有零点。令$g(x) = f(0) + \int_0^x a(s) \, ds$。则$g' = a$，所以$(g, a)$是全纯的。同伦$\bigl( (1 - t) f + t g, \ a \bigr)$把$(f, a)$连接到它。因此 h-原理成立。该公式也适用于带参数的情形。但它在基映射附近不成立。取$f(x) = x^2$和$a = 1$。每个解都是单调的，因此没有解能与$f$的距离保持在$1$以内。
:::

::: example ex:hpri-circle-plane (平面中圆周的浸入)
$S^1$到$\mathbb{C}$的形式浸入是$(f, a)$，其中为两个光滑函数$S^1 \to \mathbb{C}$，且$a$没有零点。令$k$为环路$a/|a|$的度数。取一条正则闭曲线$c$，满足$\operatorname{tn}(c) = k$（@ex:hpri-turning）。写$a = |a| e^{i\alpha}$和$c' = |c'| e^{iu}$，使其角度在一个周期内都增加$2\pi k$。那么$(1 - t)\alpha + tu$也增加$2\pi k$。所以
$$ f_t = (1 - t) f + t c, \qquad a_t = |a|^{1 - t} |c'|^t e^{i((1 - t)\alpha + tu)} $$
是从$(f, a)$到全纯的$(c, c')$的形式浸入的同伦。h-原理成立。

两个形式浸入$(f_0, a_0)$和$(f_1, a_1)$恰好在度数相等时是同伦的，依据相同的公式和@lem:fgrp-degree-homotopy。因此@thm:hpri-whitney-graustein说明：圆在平面上的两个浸入是正则同伦的，当且仅当它们的微分作为形式浸入是同伦的。
:::

## 一个不成立的关系的例子

::: example ex:hpri-circle-functions (圆周上满足$f' \neq 0$的函数)
设$M = S^1$和$N = \mathbb{R}$，关系$f' \neq 0$。常数函数对$(0, 1)$是形式解。但不存在解，因为圆周上的光滑函数有最大值，而在最大值处$f' = 0$。h-原理不成立。

与@ex:hpri-circle-plane的不同之处在于允许的导数集合。在平面中，它是$\mathbb{C} \setminus \{0\}$。这个集合中的一个环的平均值可以是$0$，而圆周上函数的导数，其平均值必须是$0$。在当前的例子中，它是$\mathbb{R} \setminus \{0\}$。这个集合中的一个环始终位于$0$的一侧，所以它的平均值不是$0$。接下来的几节将把这个观察变成一个定理。
:::

::: pitfall pit:hpri-principle (h-原理并不说明解存在)
它说明，若形式解存在，则解也存在。可能不存在形式解。$S^2$在$\mathbb{R}^2$中的浸入需要依赖于$x$的光滑同构$T_xS^2 \to \mathbb{R}^2$，而这样的同构会使$TS^2$变得平凡。但它并不平凡（@thm:vbd-ts2-nontrivial）。
:::

## 连续的形式解就足够了

同伦常常来自拓扑学，此时它们仅仅是连续的。对于开关系来说，这并无害处。

::: lemma lem:hpri-smoothing (光滑形式解) {lean="none: Mathlib has no jets and no approximation theorem for maps into a manifold"}
设$\mathcal{R} \subseteq J^1(M, N)$为开集。

1. 设$(f, A)$为一个连续映射与一个取值于$\mathcal{R}$的连续丛同态的配对。设它在闭集$C \subseteq M$附近是光滑的。则它可以沿取值于$\mathcal{R}$的配对，连续地同伦到一个光滑形式解。这个同伦可以在$C$附近保持不变，并且在给定连续函数$\delta \colon M \to (0, \infty)$的情况下满足$|f_t - f| < \delta$。
2. 如果两个形式解可以通过取值于$\mathcal{R}$的连续同伦连接，则它们可以通过如@def:hpri-relation所述的形式解同伦连接。
:::

::: proof
*计划。* 我们把$A$写成一个矩阵，于是$(f, A)$成为到流形中的映射。我们逼近这个映射，再把结果投影回切空间之间的映射。

1. 由@thm:msrd-whitney我们可以取$M \subseteq \mathbb{R}^k$和$N \subseteq \mathbb{R}^K$为作为子集是闭集的子流形。设$\pi_x$为$\mathbb{R}^k \to T_xM$的正交投影，$\kappa_y$为$\mathbb{R}^K$到$T_yN$的正交投影。它们光滑地依赖于$x$和$y$。设$E$为线性映射$\mathbb{R}^k \to \mathbb{R}^K$的空间。配对$(f, A)$给出连续映射
$$ \Psi \colon M \to N \times E, \qquad \Psi(x) = (f(x), A_x \circ \pi_x) , $$
它在$C$附近是光滑的。对$(x, y, B) \in M \times N \times E$，令$r(x, y, B) = \bigl( x, y, \kappa_y \circ B|_{T_xM} \bigr) \in J^1(M, N)$。映射$r$是光滑的，且$r(x, \Psi(x)) = (x, f(x), A_x)$。因此开集$r^{-1}(\mathcal{R})$包含$\Psi$的图像。$M$的每一点都有一个邻域$V_i$和一个数$c_i > 0$，使得当$x \in V_i$且$|z - \Psi(x)| < c_i$时，有$(x, z) \in r^{-1}(\mathcal{R})$。我们也可以在$V_i$上取$c_i \leq \delta$。由@lem:trnv-small-function存在连续函数$\eta \colon M \to (0, \infty)$，满足$\eta \leq \delta$，使得对所有满足$|z - \Psi(x)| < \eta(x)$的$z \in N \times E$，都有$(x, z) \in r^{-1}(\mathcal{R})$。现在对$\Psi$应用@thm:trnv-whitney-approximation，其中函数为$\eta$，闭集为$C$。它给出一个从$\Psi$到一个光滑映射的同伦$\Psi_t$，且在$C$附近保持不变。各个射流$r(x, \Psi_t(x))$位于$\mathcal{R}$中，它们就是我们所要求的同伦。

2. 设$(f_t, A_t)$为连续同伦。如同@cor:trnv-smooth-homotopy中那样，我们使它在$t \leq 1/3$和$t \geq 2/3$上保持不变，并将其延拓到所有$t \in \mathbb{R}$。考虑流形$M \times \mathbb{R}$以及由所有满足$(x, y, L|_{T_xM}) \in \mathcal{R}$的$((x, t), y, L)$组成的关系$\mathcal{R}'$。它是开集。映射$f_t(x)$，连同在$T_xM$上的$A_t$以及沿$t$方向上的$0$，取值于$\mathcal{R}'$。它们在满足$t \leq 0$或$t \geq 1$的闭集附近是光滑的。第一部分给出一个取值于$\mathcal{R}'$且两端相同的光滑配对。它在$T_xM$上的限制就是我们所要求的同伦。
:::

::: check chk:hpri-relations
1. 把关于$f \colon \mathbb{R}^2 \to \mathbb{R}$的关系$\partial f / \partial x_1 > 0$写成射流的集合。它是开集吗？h-原理成立吗？
2. 求子浸没关系$S^2 \to \mathbb{R}$的形式解，或说明为什么不存在。
3. @lem:hpri-smoothing的第一部分中，哪一步对关系$|L(v)| = |v|$不成立？
:::
