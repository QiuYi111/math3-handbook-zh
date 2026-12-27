---
title: 其他用途
---

## 无和集

一个正整数集合$A$是和自由的，如果其中不存在$x, y, z \in A$使得$x + y = z$（@def:sum-free）。这里$x = y$是允许的。因此$\{1, 2\}$不是和自由的。舒尔定理（@thm:schur）指出，当$n$足够大时，无法用少数几个和自由集合覆盖$[n]$。$[n]$有多少个和自由子集？

::: example ex:hcon-sum-free-three ($[3]$的子集)
集合$[3]$有8个子集。集合$\{1, 2\}$和$\{1, 2, 3\}$不是和自由集，因为$1 + 1 = 2$。集合$\{1, 3\}$是和自由集，因为$1 + 1 = 2$、$1 + 3 = 4$和$3 + 3 = 6$都不是其中的元素。同样地，$\{2, 3\}$也是和自由集，空集以及包含一个元素的三个集合也是如此。因此共有6个和自由子集。
:::

奇数的集合是和自由的，因为两个奇数的和是偶数。在$[n]$中有$\lceil n/2 \rceil$个奇数。因此至少有$2^{\lceil n/2 \rceil}$个和自由子集。一个最大元素为$z$的和自由集$A \subseteq [n]$，对于每个$x < z$，至多包含$x$和$z - x$中的一个，并且不包含$z/2$。因此它至多有$\lceil n/2 \rceil$个元素。我们需要为仅有少数和的集合建立类似的形式。

::: lemma lem:hcon-many-sums (许多求和)
设$0 < \varepsilon \le \frac12$和$n \ge 4/\varepsilon$。设$A \subseteq [n]$至少有$\big( \frac12 + \varepsilon \big) n$个成员。那么存在至少$\frac18 \varepsilon^2 n^2$个由$A$中的成员$x, y, z$构成的三元组，满足$x < y$和$x + y = z$。
:::

::: proof
设 $z$ 是 $A$ 中最大的 $\lceil \varepsilon n / 2 \rceil$ 个元素之一，设 $B$ 为 $A$ 中小于 $z$ 的元素的集合。则
$$ \lvert B \rvert \ge \lvert A \rvert - \lceil \tfrac{\varepsilon n}{2} \rceil \ge \Big( \frac12 + \frac \varepsilon 2 \Big) n - 1 . $$
集合$B$和$\{z - x : x \in B\}$是集合$[z-1]$的子集，且大小相同。因此，它们至少有$2 \lvert B \rvert - (z - 1) \ge (1 + \varepsilon) n - 2 - (n - 1) = \varepsilon n - 1$个公共元素$x$。对于这样的$x$，$x$和$z - x$都在$A$中。我们排除$x = z/2$，至少剩下$\varepsilon n - 2 \ge \frac12 \varepsilon n$个值$x$。它们形成至少$\frac14 \varepsilon n$对$\{x, z - x\}$。至少有$\frac12 \varepsilon n$种选择$z$，这就得出了结论。
:::

::: theorem thm:hcon-sum-free (无和集的个数)
$[n]$的无和子集个数是$2^{n/2 + o(n)}$，因为$n \to \infty$。
:::

::: proof
奇数给出下界 $2^{n/2}$。对于上界，令 $0 < \varepsilon \le \frac12$ 和 $c = \frac18 \varepsilon^2$。令 $\mathcal{H}$ 为顶点集为 $[n]$ 的 3-均匀超图，其边是满足 $\{x, y, x+y\}$ 且 $x < y$ 和 $x + y \le n$ 的集合。$[n]$ 的每个无和子集都是 $\mathcal{H}$ 的一个独立集。

我们需要估计各顶点的度数。一个数$v$作为和，至多出现在$\frac n2$条边中；作为两个加数之一，至多出现在$n$条边中。因此$\Delta_1(\mathcal{H}) \le 2n$。如果一条边包含数字$u < v$，那么它的第三个成员是$v - u$或$u + v$。所以$\Delta_2(\mathcal{H}) \le 2$，且$\Delta_3(\mathcal{H}) \le 1$。

我们使用@cor:hcon-iterate，取$k = 3$、$N = n$和
$$ E = c n^2 , \qquad r = \Big\lfloor \frac{c n}{2} \Big\rfloor , \qquad b = \lceil \sqrt n\, \rceil , $$
对于$n \ge 2/c$。然后$\frac Er \ge 2n$。@eq:hcon-iterate-condition中的三个条件成立，因为
$$ 2n \le \frac Er , \qquad 2 \le \frac bn \cdot 2n \qquad \text{and} \qquad 1 \le \Big( \frac bn \Big)^2 \cdot 2n . $$
所以每个无和集$I \subseteq [n]$都有一个子集$S$，满足$I \subseteq f(S)$，使得$f(S)$中的边数少于$c n^2$。由@lem:hcon-many-sums可得$\lvert f(S) \rvert < \big( \frac12 + \varepsilon \big) n$，因为$n \ge \frac 2c = \frac{16}{\varepsilon^2} \ge \frac4\varepsilon$。由$b \le 2 \sqrt n$和$r \ge \frac{cn}{4}$可得
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bn}{r} \le \frac{2^{16}}{c} \sqrt n . $$
由@eq:hcon-number-of-containers可知，无和子集的个数至多为
$$ (n+1)^{2^{16} \sqrt n / c} \cdot 2^{(1/2 + \varepsilon) n} \le 2^{(1/2 + 2 \varepsilon) n} $$
对所有足够大的 $n$成立。这在每个 $\varepsilon \in (0, \frac12]$上都成立。
:::

对于$n = 5$，一个问题就足以看出两个容器（@fig:hcon-sum-free）。

::: figure fig:hcon-sum-free {fig=d7-hcon-sum-free width=1}
$[5]$的16个无和子集，分别归入两个容器。问题是“是否包含1？”如果答案是“是”，就排除2，因为$1 + 1 = 2$。因此，包含1的5个无和集位于$\{1, 3, 4, 5\}$。其余11个位于$\{2, 3, 4, 5\}$。两个容器中都含有和，例如$1 + 3 = 4$和$2 + 3 = 5$。
:::

事实上，$[n]$至多有$C\, 2^{n/2}$个无和子集，其中$C$是常数。P. Cameron 和 P. Erdős 提出了这一猜想，B. Green@green2004和 A. Sapozhenko 证明了它。Green 的证明也从一个简短的容器列表开始，他用傅里叶分析找到了这些容器。

## 更多结果

我们列出一些其他结果，不给出证明。综述[@baloghmorris2018]中还有更多结果，并附有参考文献。

*极大图。* 设$n$是4的倍数。根据@prop:hcon-many-maximal证明中的图，在$[n]$上至少有$2^{n^2/8}$个极大无三角形图。J. Balogh 和 Š. Petříčková 用容器方法证明了这样的图至多有$2^{n^2/8 + o(n^2)}$个。因此，这个简单的构造几乎是最优的。

*颜色列表。* 超图的每个顶点都有一个列表，其中列出$q$种允许的颜色。我们从每个列表中选一种颜色，使得没有任何边只有一种颜色。*列表色数*是使所有$q$种颜色的列表都能这样选取的最小$q$。设$k \ge 2$，并设$\mathcal{H}$是平均度为$d$且$\Delta_2(\mathcal{H}) = 1$的$k$-一致超图。D. Saxton 和 A. Thomason 证明了它的列表色数至少为
$$ \Big( \frac{1}{(k-1)^2} + o(1) \Big) \log_k d \qquad (d \to \infty) $$
[@saxtonthomason2015]。对于普通染色，这样的界不成立：平均度大的二部图的色数为2。为了回答这个问题，他们发展了自己的方法。并集界是对各颜色类所在的容器取的。

*没有三点共线的点。* 在平面上取$n$个点，其中任意四点不共线。P. Erdős 问：我们能否总能选出若干个点，使得其中没有三个共线？J. Balogh 和 J. Solymosi 构造了包含$n$个点的集合，其中这样的点数至多为$n^{5/6 + o(1)}$。他们的超图的顶点是网格$[m]^3$上的点，边是位于同一直线上的三点组合。他们取网格的一个随机子集，删除少数几个点，然后将剩余点投影到平面上。

*等差数列。* 设$r_k(n)$为$[n]$的一个子集的最大大小，该子集中不含$k$项的等差数列。根据 J. Balogh、H. Liu 和 M. Sharifzadeh 的一个定理，对每个$k \ge 3$，存在常数$C$和无穷多个$n$，使得$[n]$中至多有$2^{C r_k(n)}$个子集不含这样的等差数列。$2^{r_k(n)}$是所有$n$的下界。令人惊讶的是，这个证明不需要对$r_k(n)$有好的界。

*随机集合中的等差数列。* 设$k \ge 3$和$\delta > 0$。当$p \ge C n^{-1/(k-1)}$时，密度为$p$的随机子集$[n]$以趋于1的概率具有如下性质：它的任意一个至少含$\delta p n$个元素的部分，都包含一个含$k$项的等差数列。这归功于 Conlon 和 Gowers [@conlongowers2016] 以及 Schacht [@schacht2016]。这是关于稀疏随机集合的 Szemerédi 定理的一种形式。当$k = 3$时，@exr:hcon-random-progressions可由@cor:rmvl-roth推出这一结论。

::: check chk:hcon-applications
1. 图@fig:hcon-sum-free中哪个容器包含集合$\{2, 3\}$？找出该容器中所有属于该容器的两元素之和。
2. 证明$\{\lfloor n/2 \rfloor + 1, \dots, n\}$是和无集。它有多少个元素？
3. 为什么@thm:hcon-sum-free的证明中的超图舍去了$x + x = z$这种形式的和？
:::
