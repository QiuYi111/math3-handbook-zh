---
title: 答案与解法
---

## 自我检测

::: answer chk:tsp-axioms
1. 不对。并集$\{a\} \cup \{b\} = \{a, b\}$不在这个族中。
2. 不对。它的补集，即奇数集合，是无限的。
3. 设$d$是$\{0, 1\}$上的度量，且$r = d(0, 1)$。那么$B(0, r) = \{0\}$对$d$是开集。在谢尔宾斯基空间中，包含$0$的唯一开集是$\{0, 1\}$。
:::

::: answer chk:tsp-closed
1. 闭集是$\varnothing$、$\{0\}$和$\{0, 1\}$。对$\{1\}$来说，闭包是$\{0, 1\}$，内部是$\{1\}$，边界是$\{0\}$。对$\{0\}$来说，闭包是$\{0\}$，内部是$\varnothing$，边界是$\{0\}$。
2. 由补集法则，$X \setminus \operatorname{int} A = \overline{X \setminus A}$。所以$\partial A = \overline{A} \cap (X \setminus \operatorname{int} A) = \overline{A} \cap \overline{X \setminus A}$，即两个闭集的交集。
3. 取 $A = \mathbb{Q}$。然后 $\operatorname{int} A = \varnothing$，所以 $\overline{\operatorname{int} A} = \varnothing$，且 $\overline{A} = \mathbb{R}$。
:::

::: answer chk:tsp-neighbourhoods
1. 集合$[0, 1]$是$1/2$的邻域，因为$(0, 1) \subseteq [0, 1]$。它不是$1$的邻域，因为每个含$1$的开区间都含有大于$1$的点。集合$\mathbb{Q}$不是$0$的邻域，因为每个含$0$的开区间都含有无理数点。
2. $0$唯一的邻域是$\{0, 1\}$，所以该数列收敛于$0$。集合$\{1\}$是$1$的邻域，但不含任何一项$0$，所以$1$不是极限。
3. 因为$\{x\}$是$x$的一个邻域，一个数列收敛于$x$当且仅当$x_n = x$对所有充分大的$n$成立。
:::

::: answer chk:tsp-bases
1. 是的。如果$U$是开集且$x \in U$，则存在某个$(x - r, x + r)$在$U$中，我们可以取$r < 1/2$。使用@thm:tsp-basis-criterion的第2部分。
2. 否：$[0, 1] \cap [1, 2] = \{1\}$不包含任何满足$a < b$的区间$[a, b]$，所以性质2不成立。若取$a \le b$，则该族包含集合$[a, a] = \{a\}$。它构成一个基，并生成离散拓扑。
3. 补集$(-\infty, a) \cup [b, \infty)$是集合$[a - n, a)$与集合$[b, b + n)$的并集，其中$n \ge 1$。
:::

::: answer chk:tsp-subbases
1. 有限个射线$(a, \infty)$的交仍是这样的射线或$\mathbb{R}$。射线$(a_i, \infty)$的并是射线$(a, \infty)$，其中$a = \inf a_i$，或是$\mathbb{R}$。所以开集是$\varnothing$、$\mathbb{R}$以及射线$(a, \infty)$。对于闭射线，$[a, \infty) \cap (-\infty, a] = \{a\}$，所以每个点都是开集，拓扑是离散拓扑。
2. 是。它的补集由$0$和后继序数组成。这些元素都是孤立点，所以补集是若干开集的并。
3. 它收敛于$(1/2, 1)$。没有点$(1/2, t)$位于$(1/2, 1)$之上，所以每个含$(1/2, 1)$的开集都含有从$(1/2, 1)$到某个$q$的点，其中$q_1 > 1/2$。当$1/2 + 1/n < q_1$时，点$(1/2 + 1/n, 0)$位于它们之间。
:::

::: answer chk:tsp-link-n2
1. 是。对满足$a > 0$的$(a, b)$，球$B((a, b), a)$中每个点$(x, y)$都有$|x - a| < a$，所以$x > 0$。关于$(1, 5)$，取半径为$1$的球。
2. 是。开集$U$中的球$B(x, r)$包含球$B(x, \min(r, 1/2))$，所以可以用@thm:tsp-basis-criterion的第2部分。
:::

## 练习题

::: solution exr:tsp-five-families
1. 是。射线$(a_i, \infty)$的并是$(\inf a_i, \infty)$或$\mathbb{R}$，两条射线的交是其中较小的那条。
2. 不对。射线$[1/n, \infty)$的并集是$(0, \infty)$，它不在这个族中。
3. 是的，非空元素的并集和两个元素的交集都包含$0$。
4. 不对。集合$\{n\}$对于$n \ge 1$的并集是$\mathbb{N} \setminus \{0\}$，它既不是有限的，也不是$\mathbb{N}$。
5. 是的。如果一个族中的每一集合对$n \mapsto -n$封闭，那么它的并集和交集也都是封闭的。
:::

::: solution exr:tsp-two-points
共有四种拓扑：$\{\varnothing, X\}$、$\{\varnothing, \{a\}, X\}$、$\{\varnothing, \{b\}, X\}$和离散拓扑。对度量$d$，若$r = d(a, b)$，则球$B(a, r) = \{a\}$和$B(b, r) = \{b\}$是开集。所以每个度量都给出离散拓扑，而只有离散拓扑是可度量化的。
:::

::: solution exr:tsp-cofinite-closure
闭集是$\mathbb{Z}$和所有有限集；每个非空开集都是无限集，且其余集有限。偶数集是无限集，所以它的闭包是$\mathbb{Z}$。因为奇数集是无限集，它的内部是$\varnothing$，边界是$\mathbb{Z}$。集合$\{0, 1, 2\}$是闭集，其内部是$\varnothing$，边界是$\{0, 1, 2\}$。集合$\mathbb{Z} \setminus \{0\}$是开集且无限，所以它的闭包是$\mathbb{Z}$，边界是$\{0\}$。
:::

::: solution exr:tsp-order-nat
1. 对$n \ge 1$，有$\{0\} = (\leftarrow, 1)$和$\{n\} = (n - 1, n + 1)$。
2. 同样的集合说明每个$\{n\}$是开集。没有点位于$\omega$之上，所以含$\omega$的基集是$[0, \omega]$和射线$(a, \to) = (a, \omega]$。它们都包含所有$n > a$。所以$\{\omega\}$不是开集，且$n \to \omega$。
:::

::: solution exr:tsp-closure-union
1. 由@prop:tsp-closure-limit-points，当且仅当存在开集$U \ni x$不含$A$，开集$V \ni x$不含$B$时，$x \notin \overline{A} \cup \overline{B}$。于是$U \cap V$是包含$x$的开集，且不含$A \cup B$。反之，若一个包含$x$的开集不含$A \cup B$，则它既不含$A$，也不含$B$。
2. 每一个$A_i$都在并集中，所以$\overline{A_i}$在其闭包中。在$\mathbb{R}$中，集合$\{1/n\}$都是闭集，其并集的闭包包含$0$。
3. $A \cap B$位于$\overline{A}$中，也位于$\overline{B}$中，而这两个集合都是闭集。对于$A = \mathbb{Q}$和$B = \mathbb{R} \setminus \mathbb{Q}$，左边是$\varnothing$，右边是$\mathbb{R}$。
:::

::: solution exr:tsp-cofinite-sequences
1. 邻域$N$含有$x$的一个开子集，它缺少有限集$F$。集合$F$中的每个值只出现有限次，所以对所有充分大的$n$都有$x_n \notin F$，于是$x_n \in N$。
2. 唯一的极限是$0$。设$N$是$0$的邻域，它包含一个开集，该开集的补集$F$是有限的且不含$0$。各项$1, 2, 3, \dots$各只出现一次，所以从某一项起，每一项要么是$0$，要么在$F$之外。对于$x \ne 0$，含$x$的开集$\mathbb{N} \setminus \{0\}$漏掉了无穷多项。
:::

::: solution exr:tsp-product-order
1. 集合$X$和$Y$是基集的并集，因此乘积覆盖$X \times Y$。若$(x, y) \in (B_1 \times C_1) \cap (B_2 \times C_2)$，则在$B_1 \cap B_2$中选择$B_3 \ni x$，在$C_1 \cap C_2$中选择$C_3 \ni y$。然后$(x, y) \in B_3 \times C_3 \subseteq (B_1 \times C_1) \cap (B_2 \times C_2)$。
2. 这些是开盒子$(a, b) \times (c, d)$。每个点处的每个圆盘都包含一个含该点的盒子，每个盒子又包含一个圆盘。由@prop:tsp-finer-bases，这两个基给出相同的拓扑。
:::

::: solution exr:tsp-sorgenfrey
1. $[a, b)$的补集由@chk:tsp-bases可知是开集。所以$(-\infty, 0)$，即开集$[0, \infty)$的补集，也是开集；并且这两个集合互不相交，覆盖$\mathbb{R}$。
2. $0$的一个邻域中包含一些$[0, \varepsilon)$，并且当$n > 1/\varepsilon$时，有$1/n$位于这个邻域中。$\mathbb{R}_{\ell}$的拓扑比标准拓扑更细，所以$\mathbb{R}_{\ell}$中的极限也是$\mathbb{R}$中的极限，并且只可能是$0$。但是，$[0, 1)$是$0$的一个开邻域，其中不包含任何$-1/n$。
:::

::: solution exr:tsp-minimal-basis
设$\mathcal{B}$为一组基。由于$U_x$是开集且包含$x$，因此存在$B \in \mathcal{B}$，使得$x \in B \subseteq U_x$成立。开集$B$包含$x$，所以$U_x \subseteq B$，并且$B = U_x$。由@thm:tsp-basis-criterion可知，这些集合$U_x$构成一组基，因为每个开集$U \ni x$都包含$U_x$。
:::

::: solution exr:tsp-interior-axioms
这些开集必定是满足$i(U) = U$的集合$U$，所以拓扑至多只有一个。这些集合构成一个拓扑。首先，$i(X) = X$，并且$i(\varnothing) \subseteq \varnothing$。$A \cap B$的规则给出了其中两个集合的交集。这个规则还表明$A \subseteq B$蕴含$i(A) = i(A \cap B) = i(A) \cap i(B) \subseteq i(B)$。如果对每个$j$和$U = \bigcup_j U_j$都有$i(U_j) = U_j$成立，那么$U_j = i(U_j) \subseteq i(U)$，因此$U \subseteq i(U) \subseteq U$。

在这个拓扑中，$A$的内部是$i(A)$。集合$i(A)$是开集，因为$i(i(A)) = i(A)$，而且它包含在$A$中。如果$U = i(U)$在$A$中，那么$U = i(U) \subseteq i(A)$。所以$i(A)$是包含在$A$中的最大开集。
:::

::: solution exr:tsp-seven
1. @thm:tsp-fourteen的证明给出了对开集$U$成立的$cicU = cU$。取$U = iB$时，这就是$cici = ci$。对于闭集$F$，$iF \subseteq F$推出$ciF \subseteq F$和$iciF \subseteq iF$。另外，$iF \subseteq ciF$推出$iF \subseteq iciF$。所以$iciF = iF$，取$F = cB$时，这就是$icic = ic$。
2. 由于$ii = i$和$cc = c$，$i$与$c$中的一个词会缩短为交替词。根据第1部分，具有四个或更多字母的交替词会进一步缩短。最多包含三个字母的交替词是该列表中的七个。
3. 这些集合是 $A$、$iA = (0, 1) \cup (1, 2)$、$cA = [0, 2] \cup \{3\} \cup [4, 5]$、$icA = (0, 2) \cup (4, 5)$、$ciA = [0, 2]$、$iciA = (0, 2)$ 和 $cicA = [0, 2] \cup [4, 5]$。观察点 $0$、$1$、$3$、$9/2$ 和 $4 + \sqrt{2}/2$中每个集合包含哪些点。七个模式分别是 00110、00000、11111、01011、11000、01000 和 11011，彼此不同。
:::

::: solution exr:tsp-fourteen-distinct
$A$在闭包与补集运算下的轨道对$i = kck$封闭。所以它包含@exr:tsp-seven中的七个集合以及它们的补集。这七个集合互不相同，并且每一个都包含$1/2$。它们的补集也互不相同，而且都不包含$1/2$，所以这是14个不同的集合。由@thm:tsp-fourteen可知，没有更多集合了。
:::

::: hint exr:tsp-kuratowski-paper
对于第一部分，如果$A \subseteq B$，那么$c(B) = c(A \cup B) = c(A) \cup c(B)$。然后由$A \subseteq (A \setminus B) \cup B$得到$c(A) \subseteq c(A \setminus B) \cup c(B)$。
:::

::: hint exr:tsp-hausdorff-axioms
第一部分：设$x \in U_y \cap U_z$。公理 (C) 给出 $x$的两个邻域，它们分别包含在$U_y$和$U_z$中。（B）又给出一个同时包含在这两个邻域中的邻域。第二部分：每个$U_x$都是基集，所以是开集。反过来，包含$x$的开集含有一个基集$U_y \ni x$，而 (C) 给出一个$U_x \subseteq U_y$。第三部分：试试两点集上的平凡拓扑。
:::

::: solution exr:tsp-count-compute
1. 程序输出 1、1、4、29、355、6942 和 209 527。
2. 规则$y \in U_x$定义了一个预序：它满足自反性，并且由集合$U_x$的第二条规则可知它满足传递性。它恰好当集合$U_x$互不相同时满足反对称性。对于$n = 0, \dots, 6$，计数依次为 1、1、3、19、219、4231 和 130 023。
3. 最大的轨道对$1 \le n \le 6$有$2n$个集合。
4. 一个答案包含$U_0 = \{0, \dots, 6\}$、$U_1 = \{1, 2\}$、$U_2 = \{2\}$、$U_3 = \{3, 4\}$、$U_4 = \{4\}$、$U_5 = U_6 = \{5, 6\}$，以及集合$A = \{2, 3, 5\}$。
:::

::: solution exr:tsp-lean
Mathlib 同时包含以下事实：

```lean
example {X : Type*} [TopologicalSpace X] (s : Set X) :
    IsOpen s ↔ ∀ x ∈ s, s ∈ nhds x :=
  isOpen_iff_mem_nhds

example {X : Type*} [TopologicalSpace X] (s t : Set X) :
    closure (s ∪ t) = closure s ∪ closure t :=
  closure_union
```
:::
