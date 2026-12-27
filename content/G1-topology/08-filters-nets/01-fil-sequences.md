---
title: 序列失效之处
---

在度量空间中，点属于集合$A$的闭包，当且仅当$A$中存在点列收敛于该点。在第一可数空间中，这一结论仍成立（@thm:sax-sequence-lemma）。前几章的两个空间表明，一般情况下它不成立。

第一个是可数补集直线$\mathbb{R}_c$。由@prop:tsp-cocountable-sequences可知，序列在$\mathbb{R}_c$中收敛，当且仅当它从某一项起为常值序列。所以$[0, 1]$中的序列只能收敛到$[0, 1]$中的点。但$[0, 1]$的闭包是$\mathbb{R}$，因为每个非空开集的补集可数，因而与$[0, 1]$相交。在@ex:tmap-cocountable中，同样的事实给出了一个保持所有序列极限但不连续的映射。

第二个空间是$[0, \omega_1]$，即不超过第一个不可数序数的所有序数，配以序拓扑（@def:tsp-order-topology）。其中小于$\omega_1$的点构成空间$[0, \omega_1)$，即@ex:tsp-omega-one。

::: proposition prop:fil-omega-one (点 $\omega_1$)
在$[0, \omega_1]$中，点$\omega_1$位于$[0, \omega_1)$的闭包内，且$[0, \omega_1)$中的任意点列都不收敛于$\omega_1$。
:::

::: proof
包含$\omega_1$的开集包含区间$(\alpha, \omega_1]$，其中$\alpha < \omega_1$。该区间含有可数序数$\alpha + 1$。因此，包含$\omega_1$的每个开集都与$[0, \omega_1)$相交，由@prop:tsp-closure-limit-points可知$\omega_1$在闭包中。

设$(\alpha_n)$为一个可数序数序列。基数$\omega_1 = \aleph_0^+$由@thm:cof-successor-regular可知是正则的，集合$\{ \alpha_n : n \in \mathbb{N} \}$是可数的。因此@lem:cof-bounded给出一个$\gamma < \omega_1$，对每个$n$都有$\alpha_n < \gamma$。开集$(\gamma, \omega_1]$包含$\omega_1$，但不包含该序列的任何项。所以该序列不收敛于$\omega_1$。
:::

@fig:fil-omega-one给出了证明。可数序数序列始终低于某个可数上界，而该上界之上的区间是$\omega_1$的一个邻域，序列永不进入。同一个上界表明，$[0, \omega_1]$在$\omega_1$处不是第一可数的（@exr:sax-well-ordered-1c）。

::: figure fig:fil-omega-one {fig=g1-fil-omega-one width=0.9}
到$\omega_1$为止的序数，画在一条不按比例的直线上。可数序数序列$(\alpha_n)$有一个上界$\gamma < \omega_1$。彩色表示的$\omega_1$的邻域$(\gamma, \omega_1]$不包含序列的任何项，尽管它包含不可数多个可数序数。
:::

序列足以确定闭集的空间有专门的名称。

::: definition def:fil-sequential-space (序列空间)
空间$X$的子集$A$称为*序列闭*，如果它包含$A$中每个收敛序列的所有极限。空间$X$称为**序列空间**，如果$X$的每个序列闭子集都是闭集。
:::

::: lean def:fil-sequential-space
:::

闭集$A$是序列闭的。如果$x_n \to x$且每个$x_n \in A$，$x \notin A$，那么开集$X \setminus A$是$x$的一个邻域，且不包含任何$x_n$。因此在序列空间中，闭集恰好就是序列闭集。

::: proposition prop:fil-first-countable-sequential (第一可数空间是序列空间。)
每个第一可数空间都是序列空间。
:::

::: proof
设$A$为序列闭集，且设$x \in \overline{A}$。由@thm:sax-sequence-lemma的第1部分可知，$A$中的某个点列收敛于$x$。所以$x \in A$，且$A = \overline{A}$是闭集。
:::

::: lean prop:fil-first-countable-sequential
:::

每个度量空间都是序列空间，Sorgenfrey 直线也是。上面提到的两个空间不是序列空间。在$\mathbb{R}_c$中，集合$[0, 1]$是序列闭的但不是闭的。在$[0, \omega_1]$中，集合$[0, \omega_1)$是序列闭的，因为由@prop:fil-omega-one可知，它的任何点列都不以$\omega_1$为极限，且它不是闭集。

在序列空间中，序列也能检验连续性。设$f \colon X \to Y$为映射，使得$x_n \to x$蕴含$f(x_n) \to f(x)$，且设$C$在$Y$中是闭集。若$x_n \to x$且$f(x_n) \in C$，则$f(x_n) \to f(x)$，且$f(x) \in C$，因为$C$是序列闭的。所以$f^{-1}(C)$是序列闭的，因而是闭的，且$f$连续。

序列空间不一定是第一可数的。@exr:fil-arens中的阿伦斯空间是序列空间，但其中一点没有可数邻域基。因此序列空间是更大的类，但并非所有空间都属于它。要从下方到达$\omega_1$，我们需要一个与$[0, \omega_1)$一样长的索引集，一般需要一个与该点邻域族一样大的索引集。下一节讨论这样的索引集。

::: check chk:fil-sequences
1. 在$[0, \omega_1]$中，序列$\alpha_n = n$收敛吗？若收敛，极限是什么？
2. $[0, \omega_1)$是序列空间吗？
3. 设$X$为至少有两个点的平凡空间。哪些$X$的子集是序列闭的？$X$是序列空间吗？
:::
