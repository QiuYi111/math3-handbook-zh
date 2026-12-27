---
title: 时间对空间
---

在$T$步内，一台有$k$条工作带的机器最多访问$k(T + 1)$个单元格。因此$\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(T)$。1977年，人们找到了第一个节省空间的方法。

::: theorem thm:spcx-hpv (霍普克罗夫特、保罗和瓦伦廷证明了) {lean="none: Mathlib has no space classes"}
如果$T(n) \geq n$是空间可构造的，那么$\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(T / \log T)$[@hopcroftpaulvaliant1977]。
:::

2025年，R. 威廉斯证明了可以开平方根，最多相差一个对数。

::: theorem thm:spcx-williams (威廉斯) {lean="none: Mathlib has no space classes"}
设$T(n) \geq n$，并设一台机器对每个长度为$n$的输入，在空间$O(\sqrt{T(n) \log T(n)})$内计算出$\operatorname{bin}(T(n))$。那么
$$ \mathrm{DTIME}(T) \subseteq \mathrm{SPACE}\bigl( \sqrt{T \log T} \bigr) . $$
:::

证明来自[@williams2025]。我们把时间切成区间，把带子切成块。一个区间内发生的事，只取决于之前少数几个区间。所以计算是一棵树，由@thm:spcx-cook-mertz对它求值。

## 区间与块

$M$在至多$t = c \, T(n)$步内判定$A$，其中$c \geq 1$为常数，使用$k \geq 1$条工作带。它停机后，我们让它的格局保持不变。设$b$为一个整数，稍后我们再选定它。我们把时间切成$B = \lceil t / b \rceil$个*区间*，每个区间长$b$步。我们把每条工作带切成*块*，每块有$b$个单元格：第$q$块含单元格$qb, qb + 1, \dots, qb + b - 1$，且每个带头都从单元格$0$开始。输入带不切。

带头随时都可能越过块的边界，区间中间也不例外。但在$b$步内，它最多移动$b$个单元格。设区间$i$开始时，带$j$的带头在块$q_j(i)$中。那么在整个区间内，它都在块$q_j(i) - 1$、$q_j(i)$、$q_j(i) + 1$这三个块之一中，如@fig:spcx-blocks所示。区间结束时，它所在的块为$q_j(i + 1) = q_j(i) + g_j(i)$，其中$g_j(i) \in \{-1, 0, 1\}$。

::: figure fig:spcx-blocks {fig=d14-spcx-blocks width=0.95}
一个带头在带子上的移动路径。带子被切成每块$b = 4$个单元格。时间向下，共七个区间，每个区间$4$步。圆点标出区间的开始。在区间内，带头从不离开阴影的三个块。
:::

区间$i$的记录是指区间$i$结束时的下列数据：

- $M$的状态以及所有头的位置，包括输入带上的头位置；
- 对每条工作带$j$，三个块$q_j(i) - 1$、$q_j(i)$、$q_j(i) + 1$的内容。

一个位置是绝对值最多为$t + n + 1$的整数，因此记录是一个长度为$O(b + \log t)$的词。

计算区间$i$的记录需要哪些数据？首先是它开始时的状态和所有带头的位置。这些在$i - 1$的记录里。然后，每条带$j$开始时这三个块的内容。取其中一个，即块$r = q_j(i) + e$（$e \in \{-1, 0, 1\}$）。设$i' < i$为满足$|q_j(i') - r| \leq 1$的最后一个较早的区间。在$i'$之后、$i$之前，带头从未在块$r$中。所以它的内容在$i'$的记录里。如果不存在这样的$i'$，就没有带头访问过块$r$，它的所有单元格都是空白。最后需要输入中的字母，这些机器自己从输入带上读。有了这些，它模拟$M$的$b$步，并写出新记录。

所以$i$的记录至多是$3k + 1$个更早记录的函数。区间$1$不需要其他记录。

::: example ex:spcx-blocks (七个区间)
在@fig:spcx-blocks中，带头在各区间$1, \dots, 7$开始时位于块$0, 0, 1, 2, 2, 1, 0$中。区间$7$需要来自$6$的状态，来自$6$的块$0$和$1$，以及块$-1$。最后一段较早的区间、其三个块中含块$-1$的，是$2$。所以$7$的子节点是$6$和$2$。$6$的子节点是$5$和$3$。区间$4$需要块$3$，但没人访问过它，所以该块是空白，$4$唯一的子节点是$3$。@fig:spcx-tree画出了这棵树。
:::

::: figure fig:spcx-tree {fig=d14-spcx-tree width=0.85}
@fig:spcx-blocks的七个区间的树。每条边上标着父节点从子节点取的内容：状态连同位置，或块的编号。同一个区间出现在几个顶点上，它的记录每次都重新计算。
:::

## 证明

::: proof (@thm:spcx-williams的证明)
*树。* 根是区间$B$。区间为$i \geq 2$的顶点，其子节点是区间$i - 1$，以及上面的区间$i'$，每个$e$和每条带$j$对应一个（如果存在）。相同的只取一次。区间为$1$的顶点是叶子。沿着边，区间编号变小，所以高度至多为$B - 1$。每个顶点至多有$d = 3k + 1$个子节点，每个值是一个记录。

*移动是未知的。* 要找到子节点，机器需要数值$q_j(i)$，而它在计算之前并不知道这些数值。它们都可以从移动$g_j(i) \in \{-1, 0, 1\}$关于$1 \leq j \leq k$和$1 \leq i < B$的表$G$得出，因为$q_j(1) = 0$。表有$k(B - 1)$个条目，因此是$O(B)$位。机器在循环中依次尝试全部$3^{k(B-1)}$张表，都用同一批单元格。它不猜测，所以是确定性的。

*错误的表会自己暴露。* 对一张表$G$，我们定义一棵树，其中的数值$q_j(i)$由$G$给出。我们添加一个特殊值$\bot$。区间为$i$的顶点，其函数$f_u$如下：

- 若某个子节点的值为$\bot$，或不是正确形式的记录，则值为$\bot$；
- 若对于某个$j$，磁带头$j$未位于记录$i - 1$中的块$q_j(i)$内，则其值为$\bot$；
- 否则，它从$i - 1$的记录中的状态和位置出发，按上面的做法模拟$b$步；
- 如果$i < B$，且对某个$j$，带$j$的带头在结束时不在块$q_j(i) + g_j(i)$中，则值为$\bot$；
- 否则该值就是新的记录。

在$b$步内没有带头离开它的三个块，所以$f_u$对所有词都有定义，正如@thm:spcx-cook-mertz所要求的。

叶子从初始格局做同样的事。如果$G$是真实移动的表，那么对$i$归纳可知，所有值都是真实的记录。如果不是，设$i$是第一个含错误条目$g_j(i)$的区间。到此为止数值$q_j$都是真的，所以$i$之前的记录都是真的，$i$的值是$\bot$。区间$i$是$i + 1$的子节点，后者是$i + 2$的子节点，依此类推。所以根的值为$\bot$。

所以恰好有一张表使根的值不是$\bot$。这个值中的状态是$M$在$Bb \geq t$步之后的状态，且机器给出与$M$相同的答案。

*空间。* 由@thm:spcx-cook-mertz，我们需要一台机器$F$来处理树的数据。表$G$和数字$b$、$B$放在一条单独的带上。从顶点名称出发，$F$带一个记录当前区间的计数器，从根往下走。在每个经过的顶点，它借助求和计数器和区间计数器，在$O(\log t)$个单元格内从$G$中找到子节点。为计算$f_u$，它保存$3k$个块并模拟$b$步，用空间$O(b + \log t)$。所以$\sigma = O(b + B + \log t)$。值的长度为$O(b + \log t)$，数字$d$是常数，所以$h \leq B$。如果$b \geq \log t$，那么总空间是
$$ O(b + B \log b + \sigma) = O\Bigl( b + \Bigl( \frac tb + 1 \Bigr) \log b \Bigr) . $$ {#eq:spcx-balance}

*$b$的选取。* 设$b$是满足$b^2 \geq t \, \ell(t)$的最小整数。由于$t \geq \ell(t)$，有$b \geq \ell(t) \geq \log t$。此外$b \leq \sqrt{t \, \ell(t)} + 1$、$t / b \leq \sqrt{t / \ell(t)}$，且$\log b = O(\log t)$。所以两项都是$O(\sqrt{t \log t}) = O(\sqrt{T \log T})$，因为$t = c \, T(n)$。由假设，机器在允许的空间内计算$\operatorname{bin}(T(n))$，然后用$O(\log t)$位的数计算$t$、$b$、$B$。输入带头的位置需要$\ell(n + 1) = O(\log t)$个单元格，因为$T(n) \geq n$。
:::

对于$T = 10^{12}$步，$\sqrt{T \log T}$约为$6.3 \cdot 10^6$。所以相差一个常数倍，几百万个单元格就够了。

可以不用关于$T$的假设。机器尝试$t = 1, 2, 4, 8, \dots$，每次都检查根处的状态是否是$M$会停机的状态。最后一个$t$小于$2c \, T(n)$。

## 接下来

::: corollary cor:spcx-williams-lower (线性空间几乎需要二次时间) {lean="none: Mathlib has no space classes"}
存在一个集合$A \in \mathrm{SPACE}(n)$，它不在任何$\mathrm{DTIME}(n^{2 - \varepsilon})$中，对任意$\varepsilon > 0$都不成立。
:::

::: proof
设$f(n) = \lceil n / \ell(n) \rceil$，其中用$1$代替$0$。那么$f(n) = o(n)$。函数$n$是空间可构造的，所以由@thm:spcx-hierarchy，存在集合$A \in \mathrm{SPACE}(n)$，满足$A \notin \mathrm{SPACE}(f)$。

假设 $A \in \mathrm{DTIME}(n^{2 - \varepsilon})$ 对于某个 $\varepsilon > 0$ 成立。更小的 $\varepsilon$ 会得到更大的类，因此我们可以取 $\varepsilon < 1$ 为有理数。则 $T(n) = \lceil n^{2 - \varepsilon} \rceil \geq n$ 成立，且 $\operatorname{bin}(T(n))$ 可在空间 $O(\log n)$ 内计算。由 @thm:spcx-williams 可知，集合 $A$ 属于 $\mathrm{SPACE}(\sqrt{T \log T})$。
$$ \sqrt{T \log T} = O\bigl( n^{1 - \varepsilon/2} \sqrt{\log n} \bigr) = O\Bigl( \frac n{\log n} \Bigr) . $$
所以 $A \in \mathrm{SPACE}(f)$，矛盾。
:::

若能将指数$\frac12$替换为每一个$\delta > 0$，则可通过类似论证得到$\mathrm{P} \neq \mathrm{PSPACE}$。在2026年12月24日，对于具有多个磁带的机器，尚不知优于$\frac12$的指数。

::: check chk:spcx-williams
1. 假设方块的长度为$2b$，区间长度为$b$。头在一个区间内能访问多少个方块？
2. 为什么输入头的位置在记录中，而输入本身却不属于记录的一部分？
3. 将$b = \sqrt T$代入@eq:spcx-balance。你得到什么界限？
:::
