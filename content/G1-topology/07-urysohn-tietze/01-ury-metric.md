---
title: 度量情形
---

设$A$和$B$是度量空间$X$中的两个不相交的非空闭集。由@prop:mcont-urysohn可知该函数
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} $$
是连续的，在$A$上$g = 0$，在$B$上$g = 1$。在正常空间中没有距离，因此需要另一条途径来构造这样的函数。这条途径经过的是使$g$值较小的集合。

## 等值线

对于$0 < r \le 1$置入$U_r = \{ x : g(x) < r \}$。每个$U_r$是开集，因为$g$是连续的。每个包含$A$，且包含$U_1 = X \setminus B$。对于$r < s$，闭集$\{ x : g(x) \le r \}$包含$U_r$，所以它也包含$\overline{U_r}$，且位于$U_s$之中。所以
$$ A \subseteq U_r, \qquad \overline{U_r} \subseteq U_s \quad \text{for } r < s, \qquad U_1 = X \setminus B . $$ {#eq:ury-nested}
函数$g$可以由这些集合看出：$g(x)$是所有满足$x \in U_r$的$r$的下确界。一般证明的思路是：只从正常性出发，构造具有性质@eq:ury-nested的开集，然后用这个下确界定义函数。第二步只需可数多个集合，并且在任意拓扑空间中都能做。

## 从嵌套开集出发的函数

集合$D \subseteq [0, 1]$在$[0, 1]$中稠密，是指$\mathbb{R}$中每个与$[0, 1]$的交多于一个点的开区间都包含$D$的一个点。二进有理数$k/2^n$（其中$0 \le k \le 2^n$）构成这样的集合。

::: lemma lem:ury-family (从嵌套开集出发的函数)
设$X$为一个拓扑空间，设$D$是$[0, 1]$的一个稠密子集，且满足$1 \in D$，设$(U_r)_{r \in D}$是$X$中的开集，且当$r < s$成立时满足$\overline{U_r} \subseteq U_s$。定义
$$ f(x) = \inf \big( \{ r \in D : x \in U_r \} \cup \{ 1 \} \big) . $$
那么$f \colon X \to [0, 1]$是连续的。此外，在$\overline{U_r}$上$f \le r$，在$U_r$外$f \ge r$。
:::

::: proof
先证两个不等式。设$x \in \overline{U_r}$。对每个满足$s > r$的$s \in D$，有$x \in \overline{U_r} \subseteq U_s$，因此$f(x) \le s$。当$r < 1$时，这样的$s$可以任意接近$r$，所以$f(x) \le r$；当$r = 1$时，该界显然成立。接下来设$x \notin U_r$。对$D$中的任意$s < r$，有$U_s \subseteq \overline{U_s} \subseteq U_r$，因此$x \notin U_s$。所以每个满足$x \in U_s$的$s$都大于$r$，故$f(x) \ge r$。

由@prop:tmap-subbasis-test可知，只需证明集合$f^{-1}([0, a))$和$f^{-1}((b, 1])$是开集，因为集合$[0, a)$和$(b, 1]$构成$[0, 1]$的一个子基。取$0 < a \le 1$；对于$a > 1$，第一个集合是$X$。若$f(x) < a$，则存在某个$r \in D$满足$r < a$，且有$x \in U_r$，这由下确界的定义可得。反之，若$x \in U_r$满足$r < a$，则有$f(x) \le r < a$。因此
$$ f^{-1}([0, a)) = \bigcup_{r \in D, \, r < a} U_r , $$
这是开集的并集。现在取$0 \le b < 1$。若$f(x) > b$，在$D$中取$r < s$满足$b < r < s < f(x)$。那么$x \notin U_s$，否则会有$f(x) \le s$，从而$x \notin \overline{U_r}$。反之，若$x \notin \overline{U_r}$，取$r > b$可得$x \notin U_r$，进而$f(x) \ge r > b$。所以
$$ f^{-1}((b, 1]) = \bigcup_{r \in D, \, r > b} \big( X \setminus \overline{U_r} \big) , $$
这又是开集的并集。
:::

对于度量函数$g$的水平集，当满足$D = (0, 1]$时，引理恢复为$f = g$。在一般情况下，我们将$D$取为二进有理数，因为可以逐个为每个二进有理数选择一个集合。该引理不要求$A \subseteq U_r$或$U_1 = X \setminus B$。这些条件仅确定$f$的值：若$A \subseteq U_0$，则$f = 0$在$A$上成立，若$U_1 = X \setminus B$，则$f = 1$在$B$上成立。

::: check chk:ury-metric
1. 设 $X = \mathbb{R}$，$A = \{ 0 \}$ 和 $B = \{ 1 \}$。求 $0 < r \le 1$ 的集合 $U_r = \{ g < r \}$。
2. 在@lem:ury-family中，在$[0, 1]$的二进有理数中，对$r$取$X = \mathbb{R}$和$U_r = (-\infty, r)$。那么$f$是什么？
3. 为何@lem:ury-family的证明选取$b$与$f(x)$之间的两个点$r < s$，而非一个点？
:::
