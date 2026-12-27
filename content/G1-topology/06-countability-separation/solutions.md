---
title: 答案与解法
---

## 自我检查

::: answer chk:sax-countability
1. 设$A \subseteq X$和$x \in A$，并设$B_1, B_2, \dots$是$x$在$X$处的一个邻域基。集合$B_n \cap A$都是$x$在$A$中的邻域。$x$在$A$中的一个邻域包含一个集合$W \cap A$，使得$W$是$x$在$X$中的一个邻域，因此它包含某个$B_n \cap A$。
2. 直线$\mathbb{R}$是第二可数的，因此是林德勒夫空间。索根弗雷线由@prop:sax-sorgenfrey可知是林德勒夫空间。不可数的离散空间则不是。
3. $0$的每个邻域都包含一个区间$[0, \varepsilon)$，该区间对所有充分大的$n$满足$1/n$。因此$1/n \to 0$。邻域$[0, 1)$中不含任何项$-1/n$，所以$-1/n$不收敛于$0$。
:::

::: answer chk:sax-t-axioms
1. 两者都是$T_0$和$T_1$空间，因为它们的有限集都是闭集。两者都不是豪斯多夫空间，因为任意两个非空开集在两者中都有交集。因此两者既不是正则的，也不是正规的。
2. 闭集是$\varnothing$、$\{ a \}$、$\{ b, c \}$和$X$，与开集相同。若$x \notin C$且$C$是闭集，则$C$和$X \setminus C$是不相交的开集。因此，答案是肯定的。该空间不是正则的，因为$\{ b \}$不是闭集，且该空间不是$T_1$空间。
3. 设$y \ne x$，取不相交的开集$U \ni x$和$V \ni y$。闭集$X \setminus V$包含$U$，因此是$x$的一个闭邻域，且不包含$y$。
:::

::: answer chk:sax-normal
1. 设$F$是林德勒夫空间$X$中的闭集，且$X$的开集覆盖$F$。加入$X \setminus F$，从$X$中取出一个可数子覆盖，再从中去掉$X \setminus F$。
2. 取$F = \{ n : n \ge 2 \}$和$G = \{ n + 1/n : n \ge 2 \}$。两者都是闭集，它们之间的距离是$0$。以点$n$和$n + 1/n$为心、半径为$1/(3n)$的各个区间之并，是两个不相交的开集，且分别包含这两组点。
3. 有限个闭集的并仍是闭集，所以$U_n'$是开集。所有集合$\overline{V_k}$的并集不一定是闭集。
:::

::: answer chk:sax-products
1. 轴$L$是闭的且离散，因此$L$的每个子集都是闭集，且$\mathbb{Z} \times \{ 0 \}$也是闭的且离散。它是可数的，所以琼斯引理只给出$2^{\aleph_0} \le 2^{\aleph_0}$，不能排除任何情况。事实上，偶点处和奇点处半径为$1/4$的切圆盘构成不相交的开集。
2. 由@prop:sax-products可知它是第一可数的。它不是第二可数的，因为它的子空间$\mathbb{R}_{\ell} \times \{ 0 \}$是索根弗雷线的一个副本，而索根弗雷线不是第二可数的。
3. 空间$L$是离散且不可数的，因此由其点构成的覆盖没有可数子覆盖。
:::

::: answer chk:sax-table
1. 不可数离散空间、索根弗雷线、索根弗雷平面、摩尔平面、$[0, \omega_1)$和有序正方形。
2. 索根弗雷平面，配以反对角线；摩尔平面，配以轴。由@thm:sax-jones可知两者都不是正规的。
3. 希尔伯特立方体、$[0, \omega_1]$和有序正方形。由@thm:sax-compact-normal可知这三个都是正规的。
:::

## 练习题

::: solution exr:sax-finite-five
1. 四个性质都成立：该空间是离散的，因此它是正则的且是正常的空间。
2. 它不是$T_0$空间。它的闭集是$\varnothing$和$X$，所以两个分离条件都成立，其中$\varnothing$是其中一个开集。
3. 它不是$T_0$空间，因为$b$和$c$位于相同的开集中。它的闭集是$\varnothing$、$\{ b, c \}$和$X$。点$a$不在$\{ b, c \}$中，而包含$\{ b, c \}$的唯一开集是$X$，所以开集不能把$a$与$\{ b, c \}$分开。对于两个不相交的闭集，其中一个是$\varnothing$，所以开集可以把它们分开。
4. 这是$T_0$空间，因为$U_a = \{ a \}$、$U_b = \{ a, b \}$和$U_c = X$各不相同。它不是$T_1$空间。它的闭集是$\varnothing$、$\{ c \}$、$\{ b, c \}$和$X$。包含$c$的唯一开集是$X$，所以开集不能把$a$与$\{ c \}$分开。对于两个不相交的闭集，其中一个是$\varnothing$，所以开集可以把它们分开。
5. 它不是$T_0$空间。每个开集都是闭集，所以两个分离条件都成立，如@sec:sax-t-axioms中检查部分的第二题所示。
:::

::: solution exr:sax-cofinite-meet
设$U$和$V$是非空开集。$U \cap V$的补集是$(X \setminus U) \cup (X \setminus V)$，是一个有限集，而$X$是无限集，因此$U \cap V$非空。有限集是闭集，所以由@prop:sax-t1-closed可知$X$是$T_1$空间。两个不同的点没有互不相交的开邻域，所以$X$不是豪斯多夫空间。
:::

::: solution exr:sax-sorgenfrey-sequences
设$x_n \to x$在$\mathbb{R}_{\ell}$中。每个开区间在$\mathbb{R}_{\ell}$中都是开集，因此$x_n \to x$在$\mathbb{R}$中。集合$[x, x + 1)$是开集，所以对所有充分大的$n$有$x_n \ge x$。反之，$x$的一个邻域包含一个区间$[x, x + \varepsilon)$，且对所有充分大的$n$有$|x_n - x| < \varepsilon$和$x_n \ge x$。序列$1/n$收敛于$0$。序列$-1/n$和$(-1)^n/n$不收敛，因为它们都有无穷多个负项。
:::

::: solution exr:sax-t1-closed-proof
命题1推出2：对每个$y \ne x$，取一个开集$V_y$，它包含$y$但不包含$x$。那么$X \setminus \{ x \}$是这些集合$V_y$的并，所以它是开集。命题2推出3，因为有限个闭集的并是闭集。命题3推出1：对于$x \ne y$，集合$X \setminus \{ y \}$是开集，它包含$x$但不包含$y$。
:::

::: solution exr:sax-subspace-regular
对每个$x \in A$，集合$\{ x \} \cap A$在$A$中是闭集，因此$A$是$T_1$空间。设$G$在$A$中为闭集且$x \in A \setminus G$。则$G = F \cap A$，其中$F$在$X$中是闭集，且$x \notin F$。取$X$的两个不相交开集$U \supseteq F$和$V \ni x$。则$U \cap A$和$V \cap A$是$A$中的两个不相交开集，且$G \subseteq U \cap A$和$x \in V \cap A$。
:::

::: solution exr:sax-second-countable-proof
设$\mathcal{B}$是一个可数基。由@def:tsp-basis可知，$\mathcal{B}$中满足$x$的集合构成$x$处的一个可数邻域基。在$\mathcal{B}$的每个非空集合中取一点。这些点构成一个可数集$D$，且每个非空开集都包含$\mathcal{B}$的某个非空集合，因此与$D$相交。为说明林德勒夫性质，设$\mathcal{U}$是一个开覆盖，并按提示选取集合。所选的集合有可数多个。若$x \in U \in \mathcal{U}$，则某个$B \in \mathcal{B}$满足$x \in B \subseteq U$，而为$B$选取的那个集合包含$x$。因此，所选集合覆盖$X$。
:::

::: solution exr:sax-rr-not-first
假设$B_1, B_2, \dots$是零函数处的一个邻域基。每个$B_n$都包含一个基本集，它只限制有限集$J_n \subseteq \mathbb{R}$中各点处的函数值，不限制其他点。集合$J_n$的并是可数的，所以存在一个$t \in \mathbb{R}$不在其中任何一个集合里。邻域$\{ f : |f(t)| < 1 \}$不包含任何$B_n$：在$t$处为$5$、在其他点处为$0$的函数属于每个$B_n$，但不属于这个邻域。度量空间是第一可数的，所以$\mathbb{R}^{\mathbb{R}}$不可度量。
:::

::: solution exr:sax-closed-subspace-normal
设$A$是正规空间$X$中的闭集。它是$T_1$空间。$A$的闭集在$X$中也是闭集，因为$A$是闭集。因此$A$的两个不相交闭集位于$X$的两个不相交开集$U$和$V$中，进而位于$A$的两个不相交开集$U \cap A$和$V \cap A$中。在摩尔平面中，满足$y > 0$的点处的基本集是一个开圆盘；轴上的点处的基本集与半平面$y > 0$的交也是一个开圆盘。所以子空间$y > 0$具有开半平面的通常拓扑。它是度量空间，所以由@thm:sax-metric-normal可知它是正规的。
:::

::: solution exr:sax-k-line-row
该空间是$T_0$、$T_1$且豪斯多夫，但不是正则的，也不是正规的（@ex:sax-k-line）。以有理数为端点的开区间，连同$K$中的点和不连同这些点，构成一个可数基。因此它是第二可数的；由@thm:sax-second-countable可知，它是第一可数的、可分的，且是林德勒夫空间。它不是紧的，因为区间$(-n, n)$覆盖它，但其中任何有限个都不能覆盖。这一行与@thm:sax-lindelof-normal相符：一个不是正规的林德勒夫空间不可能是正则的。
:::

::: solution exr:sax-classify-compute
1. 在文件夹`examples`中，命令`FINITETOP_CSV=1 go test -run TestClassifyTable -v ./G1/finitetop`会打印$n \le 5$的计数。$n = 4$这一行有$355$个拓扑，其中$219$个为$T_0$型，$1$个为$T_1$型，$15$个能把点与闭集分离，$255$个能把闭集分离。
2. 假设该空间能将点与闭集分开。设$y \in U_x$，且假设$x \notin U_y$。集合$\{ x \}$的闭包是所有满足$x \in U_z$的点$z$组成的集合，因此$y$不在其中。于是$U_y$不与闭包中满足$z$的集合$U_z$的并集相交，而这个并集包含$U_x \ni y$，这是不可能的。所以$y \in U_x$推出$x \in U_y$。这个关系是自反的、传递的，现在也是对称的，因此其等价类$U_x$构成一个划分。反之，若集合$U_x$构成一个划分，则每个开集都是块的并集，其补集也是如此，因此每个闭集$C$都是开集。于是$C$和$X \setminus C$把$C$与它外面的每一点分开。贝尔数计算$n$个点的划分数目：$1, 2, 5, 15, 52$。
:::

::: solution exr:sax-lean
```lean
example {X : Type*} [TopologicalSpace X] [T1Space X] (s : Set X) (hs : s.Finite) :
    IsClosed s :=
  hs.isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [NormalSpace Y]
    (f : X → Y) (hf : Topology.IsClosedEmbedding f) : NormalSpace X :=
  hf.normalSpace
```
:::

::: solution exr:sax-well-ordered-1c
设$\alpha < \omega_1$。若$\alpha = 0$或$\alpha$是后继$\beta + 1$，则$\{ \alpha \}$是开集，并且它本身就是一个邻域基。设$\alpha$为极限序数。它是可数的，因此其元素构成一个序列$\beta_1, \beta_2, \dots$。令$\alpha_n$为$\beta_1, \dots, \beta_n$中的最大者。包含$\alpha$的邻域包含一个区间$(\beta, \alpha]$，使得$\beta < \alpha$，且$\beta = \beta_k \le \alpha_k$对某个$k$成立。因此，开集$(\alpha_n, \alpha]$构成$\alpha$处的一个可数邻域基。在$\omega_1$处，假设$W_1, W_2, \dots$是一个邻域基。每个$W_n$包含一个区间$(\gamma_n, \omega_1]$，使得$\gamma_n < \omega_1$，且可数序数$\gamma_n$的上确界$\gamma$是可数的。邻域$(\gamma + 1, \omega_1]$不包含任何$W_n$，因为$\gamma + 1 \in W_n$。
:::

::: solution exr:sax-moore-regular
$\Gamma$的拓扑比闭半平面的通常拓扑更细：以$(x, 0)$为中心、半径为$r$的半圆盘包含以$(x, 0)$为中心、半径为$r/2$的基本集。因此$\Gamma$是豪斯多夫空间，$\Gamma$中集合的闭包包含于它的通常闭包之中。我们使用@prop:sax-regular-nbhd。在满足$y > 0$的点$p$处，令圆盘$B(p, s)$位于$y > 0$内。$B(p, s/2)$的闭包包含于半径为$s/2$的闭圆盘内，而该闭圆盘包含于$B(p, s)$。在$(x, 0)$处，令$N_r$为半径为$r$的基本集。$N_{r/2}$的闭包包含于以$(x, r/2)$为中心、半径为$r/2$的闭圆盘$E$内。对于$p \in E$，有$|p - (x, r)| \le |p - (x, r/2)| + r/2 \le r$，等号仅在$p = (x, 0)$处成立。因此$E \subseteq N_r$。
:::

::: solution exr:sax-lindelof-compact-product
设$\mathcal{U}$是$X \times K$的一个开覆盖。对每个$x \in X$，集合$\{ x \} \times K$是紧致的，因此$\mathcal{U}$中的有限多个集合就能覆盖它。它们的并集是开集，由管状引理，它包含一个集合$W_x \times K$，其中$W_x$是开集且$x \in W_x$。集合$W_x$覆盖$X$，因此其中可数多个集合$W_{x_1}, W_{x_2}, \dots$覆盖$X$。对每个$k$，取为$x_k$所选的$\mathcal{U}$中的有限多个集合。这些可数多个集合覆盖$X \times K$。Sorgenfrey直线不是紧致的，因此该结论不适用于Sorgenfrey平面。
:::

::: solution exr:sax-jones
在他的论文中，这个引理用来证明：在这一假设下，具有一个可数族开覆盖（这些开覆盖能收缩到点）的可分正常空间是可度量的。设$D$是可分正常空间中的一个不可数闭离散子集。取$D' \subseteq D$，其中$|D'| = \aleph_1$。$D$的每个子集都是闭集，因为$D$是闭离散的，所以$D'$是闭离散的。由@thm:sax-jones得$2^{\aleph_1} \le 2^{\aleph_0}$，与假设矛盾。证明在说明$A$和$D \setminus A$在$X$中是闭集时，用到了$D$是闭集这一点。
:::

::: solution exr:sax-sorgenfrey
集合$A$和$B$是闭集，因为$L$是闭离散的。每个实数要么属于$\mathbb{Q}$，要么属于某个$K_n$。假设没有闭包$\overline{K_n}$包含一个开区间。那么集合$\mathbb{R} \setminus \overline{K_n}$和$\mathbb{R} \setminus \{ q \}$（其中$q \in \mathbb{Q}$）组成可数多个稠密开集，由@thm:baire-category可知它们的交集非空。交集中的某点不属于任何$K_n$，也不属于$\mathbb{Q}$，这是不可能的。因此某个$K_n$在某个开区间$I$中稠密。取有理数$q \in I$。则$(q, -q) \in U$，所以$U$包含一个正方形$[q, q + \varepsilon) \times [-q, -q + \varepsilon)$，其中$\varepsilon \le 1/n$。取$x \in K_n$满足$q - \varepsilon < x < q$。则点$(q, -x)$既在这个正方形中，也在正方形$[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$中。因此$U$与$V$相交，这是不可能的。
:::
