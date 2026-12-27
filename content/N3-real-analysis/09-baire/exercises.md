---
title: 练习
---

::: exercise exr:baire-nowhere-dense-sets {level=1}
判断下列集合中哪些在给定空间中是稀疏集。

1. 集合$\{ 1/n : n \ge 1 \} \cup \{ 0 \}$在$\mathbb{R}$中。
2. 集合$\mathbb{Q} \cap [0, 1]$在$\mathbb{R}$中。
3. $\mathbb{R}$中$[0, 1]$的所有小数展开不出现数字$5$的数组成的集合。
4. 连续函数$f \colon \mathbb{R} \to \mathbb{R}$的图像$\{ (x, f(x)) : x \in \mathbb{R} \}$，在$\mathbb{R}^2$中。
5. 单位圆$\{ (x, y) : x^2 + y^2 = 1 \}$，在$\mathbb{R}^2$中及在自身中。
:::

::: exercise exr:baire-meagre-sets {level=1}
1. 证明$\mathbb{Q}$与康托尔集的并集在$\mathbb{R}$中是稀疏集。因此，稀疏集可以既稠密又不可数。
2. 证明$[0, 1]$在$\mathbb{R}$中不是稀疏集。
3. 集合$\mathbb{R} \times \{0\}$在$\mathbb{R}^2$中是稀疏集吗？集合$\mathbb{Q} \times \mathbb{R}$在$\mathbb{R}^2$中是稀疏集吗？
:::

::: exercise exr:baire-g-delta-forms {level=1}
分别把每个集合写成$\mathbb{R}$中可数个开集的交；在可能时，也写成$\mathbb{R}$中可数个闭集的并。

1. 闭区间 $[0, 1]$。
2. 开区间 $(0, 1)$。
3. 集合 $\{ 1/n : n \ge 1 \}$。
4. 集合 $\mathbb{R} \setminus \{ 1/n : n \ge 1 \}$。
:::

::: exercise exr:baire-continuity-points-examples {level=1}
求每个函数$\mathbb{R} \to \mathbb{R}$的连续点集合，并以$G_\delta$集的形式写出。

1. 函数$f(x) = x \, \mathbf{1}_{\mathbb{Q}}(x)$在有理数处等于$x$，在无理数处等于$0$。
2. 该函数当$x \ne 0$时等于$\sin(1/x)$，在$0$处取$0$。
3. 函数 $\mathbf{1}_{[0, 1)}$。
:::

::: exercise exr:baire-closed-sets {level=2}
设$X$为一个度量空间。

1. 证明一个闭集$X$是处处稀疏当且仅当它的内部为空。
2. 证明开集$U$的边界$\overline{U} \setminus U$是稀疏集。
3. 证明一个集合是稀疏集当且仅当它的闭包是稀疏集，并找出一个内部为空但不是稀疏集的集合。
:::

::: exercise exr:baire-real-line {level=2}
不用@thm:baire-category证明：$\mathbb{R}$不是可数个无处稠密集$A_1, A_2, \dots$的并。提示：选取长度为正的闭有界区间$I_1 \supseteq I_2 \supseteq \cdots$，满足$I_n \cap A_n = \varnothing$，并利用嵌套区间性质（@prop:reals-nested-intervals）。
:::

::: exercise exr:baire-irrationals {level=2}
1. 证明集合$\mathbb{R} \setminus \mathbb{Q}$是$G_\delta$集，并且它不是$F_\sigma$集。
2. 证明集合$\{ x \in \mathbb{R} : x \sqrt 2 \notin \mathbb{Q} \}$是一个稠密$G_\delta$集。
3. 证明：非空完备度量空间若无孤立点，则它的可数稠密子集不是$G_\delta$集。
:::

::: exercise exr:baire-dense-g-delta {level=2}
设$X$为一个非空完备度量空间且无孤立点，设$G$为$X$中的稠密$G_\delta$集。

1. 证明$G$不可数。提示：若$G = \{ g_1, g_2, \dots \}$，把$G$与稠密开集$X \setminus \{g_n\}$相交。
2. 证明$X$的两个稠密$G_\delta$集的交集是稠密的$G_\delta$集。
3. 推导出：$\mathbb{R}$中既稠密又可数的子集不可能是$G_\delta$集；并且，每个开区间与$\mathbb{R}$的稠密$G_\delta$集的交集都是不可数的。
:::

::: exercise exr:baire-quotients-compute {level=2 compute=true}
使用计算@alg:baire-difference-quotients的程序，例如`examples/N3/weierstrass`包。

1. 计算 Weierstrass 函数在 $a = \tfrac12$ 和 $b = 3$ 以及 $a = \tfrac12$ 和 $b = 13$ 下的 $Q_k$ 和 $k = 4, \dots, 40$，取距离 $\tfrac13$ 最近的具有 $46$ 位二进制的 dyadic 点。求出 $\log_2 Q_k$ 的斜率，并与 $1 - \log 2/\log b$ 比较。
2. 计算高木函数在$0$和$\tfrac{3}{10}$处的$Q_k$，按点取整到分母为2的幂的点。用N1中的斜率$D_n = n$解释它在$0$处的增长。
3. 计算 $Q_k$ 在 $f(x) = x^2$ 处关于 $\tfrac12$ 的值，并解释为何当 $k$ 较大时，该值与 $1 + 2^{-k}$ 不再一致。
:::

::: exercise exr:baire-lean {level=2 lean=true}
用 Lean 4 和 Mathlib 表述这些事实。Mathlib 用 `Dense s`、`IsOpen s`、`IsGδ s` 和 `BaireSpace X` 表示一个巴拿赫空间。

1. 在完备度量空间中，一列稠密开集的交集是稠密的。
2. 无理数集是$\mathbb{R}$的一个$G_\delta$集。
3. 函数$f \colon \mathbb{R} \to \mathbb{R}$的连续点集是一个$G_\delta$集。
4. 一致有界原理，即@thm:baire-uniform-boundedness的第1部分。
:::

::: lean exr:baire-lean
:::

::: exercise exr:baire-hamel {level=3}
向量空间$V$的一个哈梅尔基是集合$B$，使得$V$的每个向量都能以唯一一种方式表示成$B$中向量的有限线性组合。

1. 设$V$是有可数哈梅尔基$e_1, e_2, \dots$的巴拿赫空间。证明$e_1, \dots, e_n$的张成空间$V_n$是闭的，且内部为空。提示：使用@cor:nsp-finite-dim，并证明包含一个球的子空间是整个空间。
2. 推导出：一个具有可数Hamel基的巴拿赫空间是有限维的。
3. 推导出多项式空间不存在使其成为Banach空间的范数。
:::

::: exercise exr:baire-monotone {level=3}
设$M_{c,d}$是$f \in C[0, 1]$中在$[c, d]$上递增的函数的集合，其中有理数$c < d$满足$[0, 1]$。

1. 证明$M_{c,d}$在$C[0, 1]$中是闭的。
2. 证明$M_{c,d}$的内部为空。提示：加上一个小锯齿形函数，它的斜率很陡。
3. 推导出$C[0, 1]$中在某个区间上单调的函数构成一个贫集。
:::

::: exercise exr:baire-c-one-meagre {level=3}
设$C^1[0, 1]$是$C[0, 1]$中在$[0, 1]$上有连续导数的函数的集合，端点处只取单侧导数。

1. 对$n \ge 1$，证明满足$|f(t) - f(s)| \le n |t - s|$（对所有$s, t$）的函数集合$L_n$在$C[0, 1]$中是闭的，且内部为空。
2. 推导出$C^1[0, 1]$在$C[0, 1]$中是贫集，而无需使用@thm:baire-nowhere-differentiable。
3. $C^1[0, 1]$在$C[0, 1]$中是否稠密？
:::

::: exercise exr:baire-smooth {level=3}
设$f \colon \mathbb{R} \to \mathbb{R}$具有各阶导数，并设对每个$x$，存在一个$n \ge 0$，使得$f^{(n)}(x) = 0$。

1. 证明集合$A_n = \{ x : f^{(n)}(x) = 0 \}$是闭集且覆盖$\mathbb{R}$。
2. 推导出$f$在某个正长度的区间上与一个多项式一致。
3. 证明这些多项式片段是稠密的：每个开区间都包含一个子区间，$f$在该子区间上是多项式。
:::

::: exercise exr:baire-one-sided {level=4 source=banach1931}
设$R_n$是$f \in C[0, 1]$中满足下列条件的函数集合：存在$x \in [0, 1 - \tfrac1n]$，使得对所有$h \in (0, \tfrac1n]$都有$|f(x + h) - f(x)| \le n h$。

1. 证明$R_n$是闭集且内部为空。
2. 证明：在$[0, 1)$中某点具有有限右导数的每个函数都属于某个$R_n$。
3. 推导出在$[0, 1)$中任一点都不具有有限右导数的函数构成$C[0, 1]$中的剩余集。
:::

::: exercise exr:baire-holder {level=4 source=hardy1916}
设$0 < a < 1$和$b > 1$，且$ab > 1$。设$W$为由@eq:baire-weierstrass给出的函数，并设$\alpha = \log(1/a)/\log b$，从而$0 < \alpha < 1$。

1. 证明：对一切$x$和满足$0 < |h| \le 1$的$h$，有$|W(x + h) - W(x)| \le C |h|^\alpha$，其中$C$是常数。提示：按满足$b^{-m} \le |h| < b^{1-m}$的$m$把级数分成两部分，并对$k < m$的项使用中值定理。
2. 设$b$是满足$ab > 1 + \tfrac{3\pi}{2}$的奇整数。用@prop:baire-weierstrass-function的证明中的点$y_m$证明：对任何$x$和任何$\beta > \alpha$，都不存在界$|W(t) - W(x)| \le C |t - x|^\beta$，使得对所有靠近$x$的$t$都成立。
:::

::: exercise exr:baire-class-one-closed {level=4 source=baire1899}
设$X$为完备度量空间，且设$f \colon X \to \mathbb{R}$。

1. 设$f$属于贝尔第一类。证明：对每个非空闭集$F \subseteq X$，$f$在$F$上的限制有连续点。
2. 设$E$是构成康托集各阶段$C_n$的区间的端点集。证明$\mathbf{1}_E$在$\mathbb{R}$上不是贝尔第一类函数。
3. 贝尔证明了第1部分的反命题对$X = \mathbb{R}$成立。用它证明托梅函数是贝尔第一类函数。
:::
