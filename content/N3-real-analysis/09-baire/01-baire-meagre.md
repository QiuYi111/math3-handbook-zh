---
title: 无处稠密集与贫集
---

说一个实数集“小”，有几种方式。有限集是小的；可数集在 N1 的意义下也是小的，因为实数是不可数的（@thm:reals-uncountable）。本章使用第三种意义，它只依赖开集。一个集合在这种意义下是小的，是指它在每一点附近都很稀疏：每个球都包含一个不含该集合的更小球。

## 无处稠密集

我们使用第 2 章的内部与闭包（@def:mtop-interior、@def:mtop-closure）。稠密集的闭包是整个空间（@def:mtop-dense）。另一个极端是闭包中不含任何球的集合。

::: definition def:baire-nowhere-dense (无处稠密集)
设$X$为一个度量空间。集合$A \subseteq X$是$X$的**零密度集**，或称在$X$中是**零密度的**，当且仅当它的闭包的内部为空：$\operatorname{int} \overline{A} = \varnothing$。
:::

::: lean def:baire-nowhere-dense
:::

这个名称表示$A$在任何球内都不稠密。若$A$在球$B(x, r)$内稠密，则该球内每一点都属于$\overline{A}$，于是这个球落在$\overline{A}$的内部。下面的结果给出了本章证明所使用的定义形式。

::: proposition prop:baire-nowhere-dense-balls (用球刻画的无处稠密集)
设$A$和$A'$是度量空间$X$的子集。

1. 集合$A$是无处稠密集，当且仅当$X$的每个非空开集$U$都包含一个非空开集$V$，使得$V \cap A = \varnothing$。
2. 集合$A$是无处稠密集，当且仅当开集$X \setminus \overline{A}$在$X$中稠密。
3. 若$A$和$A'$都是无处稠密集，则$A \cup A'$以及$A$的每个子集也都是无处稠密集。
:::

::: proof
1. 设$\operatorname{int} \overline{A} = \varnothing$，并设$U$是开集且非空。则$U \not\subseteq \overline{A}$，否则$U \subseteq \operatorname{int} \overline{A}$。于是$V = U \setminus \overline{A}$非空。由于它是$U$与开集$X \setminus \overline{A}$的交集，所以是开集，并且它不交$A$。反之，设$U = \operatorname{int} \overline{A}$非空，并设$V \subseteq U$是开集且非空。由$x \in V$属于$\overline{A}$，开集$V$包含以$x$为中心的球，所以$V$与$A$相交。因此不存在这样的$V$不交$A$。
2. 集合$D$稠密，当且仅当每个非空开集都与它相交。集合$X \setminus \overline{A}$与每个非空开集$U$相交，当且仅当不存在这样的$U$包含于$\overline{A}$，即当且仅当$\operatorname{int} \overline{A} = \varnothing$。
3. 设$U$是开集且非空。由第1部分可知，存在一个非空开集$V \subseteq U$，它避开$A$，进而存在一个非空开集$V' \subseteq V$，它避开$A'$。因此$V'$避开$A \cup A'$。每个避开$A$的集合都遗漏了$A$的子集。
:::

::: lean prop:baire-nowhere-dense-balls
:::

由归纳法，有限个无处稠密集的并仍是无处稠密集。可数并则未必，下面的有理数就是例子。

::: example ex:baire-nowhere-dense (无处稠密集)
1. 在$\mathbb{R}$中，集合$\mathbb{Z}$是闭集，且不含任何区间，所以它是无处稠密集。每个有限集也是如此。
2. $\mathbb{R}^2$中的一条直线是闭集，且不含任何圆盘，所以它在$\mathbb{R}^2$中是无处稠密集。但在$\mathbb{R}$本身中，整条直线不是无处稠密的，可见这一概念依赖于所在的空间。
3. 集合$A = \{ 1/n : n \ge 1 \}$在$\mathbb{R}$中不闭，且$\overline{A} = A \cup \{0\}$。这个闭包不含任何区间，所以$A$是无处稠密集。
4. 康托集$C$在$\mathbb{R}$中是无处稠密的。它是闭的，并且包含于@def:cpt-cantor-set所构成的集合$C_n$，后者是$2^n$个长度为$3^{-n}$的区间的并。所以，对任意$n$，$C$不含长度超过$3^{-n}$的区间，也就是说，它不含任何区间。
5. 集合$\mathbb{Q}$在$\mathbb{R}$中内点为空，但它不是处处稠密的，因为$\overline{\mathbb{Q}} = \mathbb{R}$。内点为空并不足够：闭包的内点也必须为空。
6. 一个度量空间中的单个点$\{x\}$是闭集，其内部是$\{x\}$或$\varnothing$。因此，$\{x\}$是 nowhere dense 当且仅当$x$不是该空间的孤立点（@def:mtop-isolated-point）。
:::

在@fig:baire-cantor-nowhere-dense中，关于康托尔集上点$\tfrac14 = 0.0202\ldots_3$的球$B(\tfrac14, 0.06)$包含间隙$(\tfrac{7}{27}, \tfrac{8}{27})$，这是一个遗漏了$C$的开区间。这是@prop:baire-nowhere-dense-balls第1部分的作用。每个关于$C$上点的球都包含这样的间隙。

::: figure fig:baire-cantor-nowhere-dense {fig=n3-baire-cantor-nowhere-dense width=0.8}
顶部：康托尔集的第五阶段在$[0, 1]$上，点$\tfrac14$周围的球$B(\tfrac14, 0.06)$（浅色）。底部：窗口$[0.17, 0.33]$的放大图。第三阶段的空隙$(\tfrac{7}{27}, \tfrac{8}{27})$（深色）位于该球内，且不包含康托尔集。
:::

## 稀疏集与余集

有理数集是可数个单点的并集，而每个单点在$\mathbb{R}$中都是无处稠密的。

::: definition def:baire-meagre (稀疏集（meagre set）)
设$X$为一个度量空间。集合$M \subseteq X$是$X$的**可数稀疏集**，或称在$X$中是**可数稀疏的**，当且仅当它是可数个$X$中无处稠密集$A_n$的可数并集$M = \bigcup_{n \ge 1} A_n$。
:::

::: lean def:baire-meagre
:::

稀疏集的子集是稀疏的，这由@prop:baire-nowhere-dense-balls的第3部分可知。可数个稀疏集的并是稀疏的，因为可数个可数族的并仍是可数族。

::: example ex:baire-meagre (稀疏集的性质)
1. $\mathbb{R}$的每个可数子集在$\mathbb{R}$中都是稀疏的，因为每个单点都是无处稠密的。特别地，$\mathbb{Q}$在$\mathbb{R}$中是稀疏的，代数数集也是如此。
2. 康托尔集作为无处稠密集，在$\mathbb{R}$中是稀疏的，尽管它是不可数的（@thm:cpt-cantor-set）。所以稀疏集不一定可数。
3. 集合$\mathbb{Q}$在自身中是稀疏的。每个点$q$在$\mathbb{Q}$中都是无处稠密的，因为以$q$为中心、半径为$\mathbb{Q}$的每个球都包含其他有理数。
4. 集合$\mathbb{Z}$在自身中不是稀疏的。$\mathbb{Z}$的每个点都是孤立的，因此$A$的任意非空子集$\mathbb{Z}$都包含开集$\{n\}$。所以$A$不是无处稠密的。$\mathbb{Z}$中唯一无处稠密的子集是$\varnothing$。
:::

稀疏集的补集是稠密集。

::: definition def:baire-residual (余集)
设$X$为一个度量空间。集合$R \subseteq X$是$X$的**稠密余集**，或称在$X$中为稠密余集，当且仅当其补集$X \setminus R$在$X$中是微集。
:::

::: lean def:baire-residual
:::

有些书把余集称为共稀疏集。无理数集构成$\mathbb{R}$的一个余集，因为其补集$\mathbb{Q}$是稀疏的。可数个余集的交仍是余集，包含余集的集合也是余集。余集可以用稠密开集来刻画。

::: proposition prop:baire-residual-dense-open (用稠密开集刻画余集)
度量空间$X$的集合$R$是余集，当且仅当它包含$X$中可数多个稠密开集$U_n$的交集$\bigcap_{n} U_n$。
:::

::: proof
设$X \setminus R = \bigcup_n A_n$，其中每个$A_n$都是无处稠密的。由@prop:baire-nowhere-dense-balls的第2部分可知，集合$U_n = X \setminus \overline{A_n}$是开集且稠密的，并且
$$ \bigcap_n U_n = X \setminus \bigcup_n \overline{A_n} \subseteq X \setminus \bigcup_n A_n = R . $$
反之，设$\bigcap_n U_n \subseteq R$，其中每个$U_n$都是开且稠密的。集合$F_n = X \setminus U_n$是闭集。若$F_n$内存在一个非空开集，则该开集将避开稠密集$U_n$，因此$F_n$的内部为空，且作为自身的闭包，它是处处稀疏的。于是$X \setminus R \subseteq \bigcup_n F_n$是一个可数个稠密集的并集，故为一个微弱集，因此$X \setminus R$是微弱的。
:::

::: lean prop:baire-residual-dense-open
:::

## G-δ 集与 F-σ 集

@prop:baire-residual-dense-open中的交集有一个名称。开集的并是开集，有限个开集的交也是开集，但可数个开集的交不一定是开集：区间$(-\tfrac1n, \tfrac1n)$的交是$\{0\}$。

::: definition def:baire-g-delta (G-δ 集)
度量空间$X$的子集称为 **G-δ 集**，记作$G_\delta$，当且仅当它是$X$中可数多个开集的交。
:::

::: lean def:baire-g-delta
:::

::: definition def:baire-f-sigma (F-σ 集)
度量空间$X$的子集称为 **F-σ 集**，记作$F_\sigma$，当且仅当它是$X$中可数多个闭集的并。
:::

::: lean def:baire-f-sigma
:::

根据德摩根定律，一个集合是$G_\delta$当且仅当它的补集是$F_\sigma$。

::: example ex:baire-g-delta (G-δ 集与 F-σ 集（续）)
1. 每个开集都是$G_\delta$，每个闭集都是$F_\sigma$。
2. 度量空间中的每个闭集$A$都是$G_\delta$，因为可由@cor:mcont-closed-sets的第2部分得到$A = \bigcap_n \{ x : d(x, A) < 1/n \}$。所以每个开集都是$F_\sigma$。
3. 区间$[0, 1)$同时属于这两类：$[0, 1) = \bigcap_n (-\tfrac1n, 1) = \bigcup_n [0, 1 - \tfrac1n]$。
4. 集合$\mathbb{Q}$在$\mathbb{R}$中是$F_\sigma$，因为它是闭集$\{q\}$的并。因此无理数集是一个$G_\delta$集，即开集$\mathbb{R} \setminus \{q\}$在$q \in \mathbb{Q}$上的交。
:::

一个稠密的$G_\delta$集$G = \bigcap_n U_n$在每个度量空间中都是余集。每个$U_n$包含$G$，因此是稠密的，并且@prop:baire-residual-dense-open成立。@sec:baire-first-uses中证明$\mathbb{Q}$不是$\mathbb{R}$的$G_\delta$集，需要下一节的定理。

::: check chk:baire-meagre
1. 集合$\{ m + 1/n : m \in \mathbb{Z}, \ n \ge 1 \}$在$\mathbb{R}$中是否是处处稀疏的？
2. $x$轴在$\mathbb{R}^2$中是否无处稠密？它在$\mathbb{R}^2$中是否稀疏？
3. 把开区间$(0, 1)$写成一个$F_\sigma$集，把闭区间$[0, 1]$写成一个$G_\delta$集。
:::
