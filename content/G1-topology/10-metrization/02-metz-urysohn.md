---
title: Urysohn度量化定理
---

立方体$[0, 1]^{\mathbb{N}}$可度量化，它的每个子空间都可度量化。所以，一个空间若能嵌入这个立方体，它就是可度量的。第7章把每个完全正则空间嵌入一个立方体$[0, 1]^J$中，每个紧连函数到$[0, 1]$对应一个坐标。对于可数多个坐标的立方体，我们需要一族可数的函数，它仍能把点与闭集区分开。

::: lemma lem:metz-embedding (用可数多个函数作嵌入)
设$X$是$T_1$空间，$f_1, f_2, \dots \colon X \to [0, 1]$连续。假设对每个开集$W$和每个$x \in W$，都存在一个$n$，使得$f_n(x) > 0$，且在$X \setminus W$上$f_n = 0$。那么映射$F(x) = (f_n(x))_{n \ge 1}$是把$X$嵌入$[0, 1]^{\mathbb{N}}$的嵌入映射。
:::

::: proof
映射$F$是连续的，由@thm:spq-product-universal可知，因为它的各坐标都连续。设$x \ne y$。集合$W = X \setminus \{ y \}$是开集，因为$X$是$T_1$空间，且它包含$x$。所以有某个$f_n$满足$f_n(x) > 0 = f_n(y)$，于是$F(x) \ne F(y)$。因此$F$是单射。

还需证明$F$把$X$的每个开集$W$映到子空间$F(X)$的开集。设$x \in W$，选取$n$，使得$f_n = 0$在$W$之外而$f_n(x) > 0$成立。集合$V = \{ t : t_n > 0 \}$在立方体中是开集，且$F(x) \in V$。若$F(y) \in V$，则$f_n(y) > 0$，所以$y \in W$。于是$V \cap F(X)$是$F(X)$的开集，且$F(x) \in V \cap F(X) \subseteq F(W)$。由于$x$是$W$中的任意一点，集合$F(W)$在$F(X)$中是开集。
:::

正则性和可数基给出这样一个函数族。

::: theorem thm:metz-urysohn (Urysohn度量化定理)
正则的第二可数空间$X$嵌入$[0, 1]^{\mathbb{N}}$。所以它可度量化。
:::

::: proof
由@thm:sax-second-countable可知，第二可数空间是Lindelöf空间，因此由@thm:sax-lindelof-normal可知$X$是正规的。设$\mathcal{B}$为可数基。若$\overline{B} \subseteq B'$，就称$\mathcal{B}$中的集合对$(B, B')$为良对。良对有可数多个。对每个良对，@thm:ury-urysohn给出连续函数$g \colon X \to [0, 1]$，它在$\overline{B}$上取$g = 1$，在闭集$X \setminus B'$上取$g = 0$。把这些函数列为$f_1, f_2, \dots$，若只有有限多个则重复列出。

设$W$为开集且$x \in W$。选取$B' \in \mathcal{B}$使$x \in B' \subseteq W$成立。由@prop:sax-regular-nbhd可知，存在开集$O$，使$x \in O$且$\overline{O} \subseteq B'$。选取$B \in \mathcal{B}$使$x \in B \subseteq O$。则$\overline{B} \subseteq \overline{O} \subseteq B'$，所以$(B, B')$是良对，其函数$f_n$满足$f_n(x) = 1$，且在$B'$之外$f_n = 0$，因而在$W$之外。由@lem:metz-embedding可知，映射$F = (f_n)_n$把$X$嵌入$[0, 1]^{\mathbb{N}}$。立方体可度量化，例如用第3节的度量$\sum_n 2^{-n} |s_n - t_n|$，它的每个子空间也可度量化。
:::

::: lean thm:metz-urysohn
:::

@fig:metz-hilbert-cube展示证明的两个步骤。由@def:cpt-hilbert-cube定义的Hilbert立方体$H$同胚于$[0, 1]^{\mathbb{N}}$，所以该定理把$X$放入$H$中。

::: figure fig:metz-hilbert-cube {fig=g1-metz-hilbert-cube width=1.0}
（a）良对$(B, B')$，满足$\overline{B} \subseteq B'$，以及它的Urysohn函数：它在$\overline{B}$上取$1$，在$B'$之外取$0$。（b）嵌入的前三个坐标：$X$的一个副本，位于盒子$[0, 1] \times [0, 1/2] \times [0, 1/3]$中，它是Hilbert立方体$H$的第一个面。
:::

Urysohn证明了这个定理对正规空间成立，论文于他去世后的1925年发表。Tychonoff在1926年的一篇短文中证明，正则的第二可数空间是正规的，这正是上述证明的第一步。

::: corollary cor:metz-separable (可分的可度量化空间)
对于正则空间$X$，这些性质等价。

1. $X$是第二可数的。
2. $X$可度量化且可分。
3. $X$同胚于$[0, 1]^{\mathbb{N}}$的一个子空间。
:::

::: proof
该定理表明1蕴含3。$[0, 1]^{\mathbb{N}}$的子空间可度量化。由@prop:sax-products可知立方体是第二可数的，其每个子空间也是，所以它可分。因此3蕴含2。可分的可度量化空间是第二可数的，由@prop:metz-necessary可知。因此2蕴含1。
:::

::: lean cor:metz-separable
:::

所以在正则空间中，第二可数空间恰好就是可分的可度量化空间。可度量化空间不必是第二可数的：不可数的离散空间可度量化，它的点构成一个不可数的互不相交开集族。第5节去掉了定理中的可数性。

::: check chk:metz-urysohn
1. @thm:metz-urysohn的证明中，哪一步使用了$T_1$条件？
2. 平面$\mathbb{R}^2$有由中心与半径均为有理数的开圆盘组成的可数基。举出一个良对，并画出它的Urysohn函数。
3. Sorgenfrey线是正则的，而且有可数稠密集。为什么这个定理不适用？
:::
