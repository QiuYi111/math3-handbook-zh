---
title: 同时多次返回
---

给每一个正整数染成红色或蓝色，无论怎样染色，是否必然存在三个同色的数 $a, a + n, a + 2n$？D1 提出了范德瓦尔登定理，该定理指出：对于任意种颜色和任意长度（@thm:van-der-waerden），答案都是肯定的。我们现在用归纳法证明它，且不借助测度理论。

## Furstenberg–Weiss 定理

::: theorem thm:prc-multiple-recurrence (Furstenberg–Weiss 定理（关于一个映射的幂）)
设$X$为一个非空紧致度量空间，其距离为$d$，设$T \colon X \to X$为连续函数，$k \ge 1$和$\varepsilon > 0$。则存在一点$x \in X$及一个$n \ge 1$，使得
$$ d(T^{jn} x, x) < \varepsilon \qquad \text{for } j = 1, 2, \dots, k . $$ {#eq:prc-multiple}
:::

对于$k = 1$，这可由伯克霍夫回归定理（@thm:erg-birkhoff-recurrence）得出。对于更大的$k$，我们需要一个对所有$j$都成立的$n$。

*思路。* 对于极小集$M$中的开集$U$，存在有限个时间，使得$M$中的*每个*点都在其中某个时刻处于$U$中。我们把这组时间作为一组颜色。我们对$k$作归纳，构造开集$V_0, V_1, \dots$，相邻两步之间为$n_1, n_2, \dots$，并给每个开集涂一种颜色。当某个颜色出现两次时，两次之间各步之和就是我们要找的$n$。

::: lemma lem:prc-minimal-return (极小集中的返回)
设$M$为$T$的一个极小集合，设$U \subseteq M$在$M$中是非空且开的，且$k \ge 0$。则存在一个$n \ge 1$，使得$U \cap T^{-n}U \cap \dots \cap T^{-kn}U$非空。这里$T^{-c}U$是点$x \in M$的集合，满足$T^c x \in U$。
:::

::: proof
集合$T(M)$是$M$的非空闭子集，且$T$把它映射到自身，因此$T(M) = M$。于是对每个非空开集$V \subseteq M$，都有$T^{-c}V \ne \emptyset$。每条轨道在$M$中稠密（@prop:erg-minimal-exists），因此满足$c \ge 0$的开集$T^{-c}U$覆盖$M$。其中有限个就够了：
$$ M = T^{-c_1}U \cup \dots \cup T^{-c_q}U . $$ {#eq:prc-colors}
我们对$k$作归纳。当$k = 0$时无需证明。设$k \ge 1$，并设引理对$k - 1$以及$M$的所有非空开集成立。我们构造非空开集$V_s$、数$n_s \ge 1$和颜色$a_s \in \{c_1, \dots, c_q\}$，使得
$$ V_s \subseteq T^{-a_s}U \; (s \ge 0) , \qquad T^{jn_s} V_s \subseteq V_{s-1} \; \text{ for } s \ge 1 \text{ and } 1 \le j \le k . $$ {#eq:prc-chain}
设$V_0 = T^{-c_1}U$和$a_0 = c_1$。给定$V_{s-1}$时，关于$k - 1$的引理和集合$V_{s-1}$给出一个$n_s \ge 1$，使得$W = V_{s-1} \cap T^{-n_s}V_{s-1} \cap \dots \cap T^{-(k-1)n_s}V_{s-1}$非空。集合$T^{-n_s}W$是开的且非空，因此它与@eq:prc-colors中的某个集合相交，设为$T^{-a_s}U$。令$V_s = T^{-n_s}W \cap T^{-a_s}U$。若$y \in V_s$且$1 \le j \le k$，则$T^{n_s}y \in W$，因此$T^{jn_s}y = T^{(j-1)n_s}(T^{n_s}y) \in V_{s-1}$。这就是@eq:prc-chain。

在$a_0, a_1, \dots, a_q$中两个相等，设$a_s = a_t = a$等于$s < t$。令$n = n_{s+1} + \dots + n_t$，取一点$y \in V_t$。对于$1 \le j \le k$的第二部分@eq:prc-chain，用于$t, t - 1, \dots, s + 1$，从$V_t$下降到$V_s$，因此$T^{jn}y \in V_s \subseteq T^{-a}U$。另外$y \in V_t \subseteq T^{-a}U$。所以$z = T^a y$在$U$中，且$T^{jn}z = T^a T^{jn} y$在$U$中，对$1 \le j \le k$成立。
:::

::: proof {of=thm:prc-multiple-recurrence}
由@prop:erg-minimal-exists，空间$X$包含一个极小集$M$。设$U$是以$M$中某点为中心、半径为$\frac\varepsilon2$的$M$中的球。该引理给出一个$x \in U$，使得对$1 \le j \le k$，有$T^{jn}x \in U$。$U$中任意两点的距离小于$\varepsilon$。
:::

## 范德瓦尔登定理

::: theorem thm:prc-vdw (范德瓦尔登)
设$r, k \ge 1$。如果每个正整数染有$r$种颜色之一，则存在$a, n \ge 1$，使得$k$个数$a, a + n, \dots, a + (k-1)n$同色。
:::

::: proof
当$k = 1$时无需证明。设$k \ge 2$。着色$c$是空间$\Sigma_r$中一个由$r$个符号组成的序列的点$s = (c(1), c(2), c(3), \dots)$，而移位$\sigma$去掉第一个符号（@def:symb-shift）。该空间是紧致的（@prop:symb-cantor），距离小于$1$的两个序列的第一个符号相同（@prop:symb-cylinders）。设$X$是轨道$\{ \sigma^m s : m \ge 0 \}$的闭包。它是紧致的，且满足$\sigma(X) \subseteq X$。

由@thm:prc-multiple-recurrence对$k - 1$和$\varepsilon = 1$，存在$x \in X$和$n \ge 1$，使得$x, \sigma^n x, \dots, \sigma^{(k-1)n}x$具有相同的第一个符号。因此$x$在位置$0, n, \dots, (k-1)n$处具有相同的符号。与$x$在前$(k-1)n + 1$个位置相同的序列构成包含$x$的一个开集，所以它包含某个$\sigma^m s$。$\sigma^m s$在位置$i$处的符号是$c(m + 1 + i)$。因此$a = m + 1$和$n$就是我们要找的数。
:::

::: corollary cor:prc-vdw-finite (有限形式)
对任意$r, k \ge 1$，存在一个$N$，使得用$r$种颜色对$1, \dots, N$进行着色时，必存在一个长度为$k$的等差数列，且其所有项同色。
:::

最小的这样的$N$是**范德瓦尔登数**$W(r, k)$。有限形式可由紧致性推出（@exr:prc-vdw-finite）。D1 证明了$W(2, 3) = 9$（@exr:ram-vdw-9）。在两种颜色对调后，存在$1, \dots, 8$的三种染色，每种颜色的点都不构成三项等差数列。这些染色都不能延伸到$9$（@fig:prc-vdw）。

::: figure fig:prc-vdw {fig=n16-prc-vdw width=0.85}
$1, \dots, 8$的三种染色，都没有同色的三项等差数列。在位置$9$，颜色 R 补全了上弧的等差数列，颜色 B 补全了下弧的等差数列。
:::

::: pitfall pit:prc-vdw (长，但不无限)
该定理给出的是每种有限长度的等差数列，而不是无限长的等差数列。将块$[2^m, 2^{m+1})$按偶数$m$染成红色、按奇数$m$染成蓝色。公差为$n$的等差数列会经过每个较长的块，因此它同时含有两种颜色。
:::

证明未对$W(r, k)$给出任何界限。@exr:prc-gallai将其推广到若干互相交换的映射，以及平面上的模式。

::: check chk:prc-vdw
1. 设$T$为由$\alpha$确定的圆的旋转。哪些$n$满足@eq:prc-multiple？又对应于哪些点$x$？
2. 求 $W(r, 2)$ 和 $W(1, k)$。
:::
