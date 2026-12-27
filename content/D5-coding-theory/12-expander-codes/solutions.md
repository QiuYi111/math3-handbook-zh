---
title: 答案与解法
---

## 自我检测

::: answer chk:expc-opening
1. 列中包含奇数个1的位置：1、2、4 和 7。
2. 对于偶权码，五个位置连到一个校验。对于重复码，校验$j$连到位置$j$和$j + 1$，其中$j = 1, \dots, 4$。这个图是一条路径。
3. 它是 1，因为只有该位置上的字母为 1、其余字母均为 0 的词是码字。
:::

::: answer chk:expc-ldpc
1. $m = 4 \cdot 600/6 = 400$。因为$c$是偶数，所以维数至少为$600 - 400 + 1 = 201$。
2. 每一行都是单纯码的非零码字，所以权为 4。$H$中某一列在七个和中的各项，是某个非零线性形式的取值，因此其中四个为 1。该界给出维数至少为$7 - 7 + 1 = 1$，而实际维数是 4。
3. 在$500 \cdot 1000$个元素中有 5000 个 1，所以密度为$0.01$。
:::

::: answer chk:expc-expanders
1. 由该界得$|N(S)| \ge 33 - 3 = 30$，所以至少有$2 \cdot 30 - 33 = 27$个不同的邻点。取$\alpha = 3/4$时，定理给出超过$16.5$的界。
2. 这一对位置有 3 个邻点，所以$3 > 6\alpha$，即$\alpha < 1/2$。
3. $1/c < 0.1$，所以 $c \ge 11$。
:::

::: answer chk:expc-distance
1. $\gamma n = 20$，所以距离至少为21。
2. 它需要$\alpha = 3/4 < 1 - 1/c$在@thm:expc-random中。对于$c = 4$这种情况不成立，所以@thm:expc-random不适用。
3. 有$\lceil 7/3 \rceil = 3$个新校验。如果它们都满足，那么它们的和，也就是旧校验，也满足。
:::

::: answer chk:expc-flipping
1. $\gamma n/2 = 10$个错误。
2. 不对。它有两个未满足的校验和两个满足的校验，而算法需要更多未满足的校验。
3. 开始时多于$\gamma n/2$个错误。由证明可知，最后多于$\gamma n$个字母出错。
:::

::: answer chk:expc-spectral
1. 它给出的值是$|e(S, T) - 14| \le 4$。实际值是 16，因为所有配对都已相连。
2. 取所有偶权词组成的码。这时$\delta_0 = 2/10 = 0.2$，它小于$\lambda/d = 0.4$，所以这个界是负的，什么也说明不了。
3. 只说明速率至少为 0。
:::

::: answer chk:expc-limits
1. 使用生成矩阵的编码器。@prop:expc-spielman给出了其他具有线性编码器的码。
2. 这推不出来。一千种错误模式中可能有一种会使算法失效，而这种模式可能在错误数少得多时就出现，例如@pit:expc-single。
3. 收到的字母出错的概率，以及收到被擦除字母的概率。
:::

## 练习题

::: solution exr:expc-extended-tanner
位置 1、2、4 的度为 2，位置 3、5、6 的度为 3，位置 7 的度为 4，位置 8 的度为 1。三个校验的度为 4，一个校验的度为 8。有 8 个位置的$(2, 4)$-正则图有 4 个校验。由于$c = 2$是偶数，根据@prop:expc-ldpc-rate，其码的维数至少为$8 - 4 + 1 = 5$，而不是 4。
:::

::: solution exr:expc-rate-36
$m = 3 \cdot 1200/6 = 600$，所以维数至少为 600。再看$(4, 8)$，仍有$m = 600$。现在$c$是偶数，所以维数至少为 601。
:::

::: solution exr:expc-no-unique
单个位置有唯一的邻点。如果一对位置$\{i, j\}$没有唯一邻点，那么它们的列就相同，但各列互不相同。所以邻点数至少为 3。集合$\{1, 2, 3\}$没有唯一邻点：校验 1 读到 1 和 3，校验 2 读到 2 和 3。还有别的例子，例如$\{3, 5, 6\}$。

集合$\{3, 5, 7\}$有三条边连到校验 1，各有两条边连到校验 2 和校验 3，所以它没有唯一邻点。但 3 是奇数，所以这个词不是码字。证明只用一个方向：码字给出一个没有唯一邻点的集合。
:::

::: solution exr:expc-flip-seven
位置 7 出错时，三个校验都不满足，所以所有位置都准备好翻转。队列依次翻转位置 1、2、4，每次翻转满足一个校验。算法最终停在$1101001$，这是一个权为 4 的码字，而不是 0。位置 3 出错时，校验 1 和 2 不满足。算法翻转位置 1 和 2，最终停在$1110000$。位置 5 和 6 出错时也一样出错。只有位置 1、2、4 出错时能被纠正：此时只有一个校验不满足，而在它的位置中，只有出错的那个没有满足的校验。伴随式译码器能纠正全部七个错误。
:::

::: solution exr:expc-irregular
边数为$\bar{c} n = \bar{d} m$。所以$m/n = \bar{c}/\bar{d}$，速率至少为$1 - m/n$。在例子中$\bar{c} = 5/2$，$\bar{d} = 5$，所以界为$1/2$。
:::

::: solution exr:expc-one-or-two
设$b_1$和$b_2$分别是与$S$有一条边和两条边的校验数。$N(S)$中其余校验至少有三条边。所以
$$ c|S| \ge b_1 + 2b_2 + 3(|N(S)| - b_1 - b_2) , $$
即$2b_1 + b_2 \ge 3|N(S)| - c|S| > (3\alpha - 1)c|S|$。左边至多为$2(b_1 + b_2)$。这对$\alpha \ge 1/3$能说明一些问题，而@thm:expc-unique只对$\alpha \ge 1/2$适用。
:::

::: solution exr:expc-inner-checks
设$S$是非零词中的非零字母集合，并假设$|S| \le \gamma n$。在每个校验$N(S)$处，这些字母构成内码的非零词，所以至少有$d_0$条边连到$S$。于是$c|S| \ge d_0|N(S)| > d_0 \alpha c|S| \ge c|S|$，矛盾。对$d_0 = 2$，取所有偶权词组成的内码。这对二进制码有$d$个校验，得到@thm:expc-distance。
:::

::: solution exr:expc-greedy
最多有$m$次翻转，每次搜索最多用$n$步。所以界为$O(mn)$，对固定的$c$来说就是$O(n^2)$。

第二个程序维护$c + 1$个列表。列表$b$包含有$b$个未满足校验的位置，每个位置都知道自己在列表中的位置。一次翻转最多改变$cd$个计数，每次变化都用固定步数把一个位置移到另一个列表。找计数最大的位置时，依次查看列表$c, c - 1, \dots$，最多用$c + 1$步。所以一次翻转需$O(cd)$次操作。
:::

::: solution exr:expc-lean
```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix
import Mathlib.Basic.Real.Basic

example {V : Type*} [Fintype V] [DecidableEq V] [Nonempty V]
    (G : SimpleGraph V) [DecidableRel G.Adj] {d : ℕ}
    (h : G.IsRegularOfDegree d) :
    (d : ℝ) ∈ spectrum ℝ (G.adjMatrix ℝ) :=
  h.mem_spectrum_adjMatrix ℝ

example {V : Type*} [Fintype V] (G : SimpleGraph V)
    [DecidableRel G.Adj] {d : ℕ}
    (h : G.IsRegularOfDegree d) :
    (G.adjMatrix ℝ).mulVec (fun _ => 1) = fun _ => (d : ℝ) := by
  funext v
  simp [h v]
```
矩阵的第$v$行在$v$的每个邻点处都为 1。所以它与全 1 向量的乘积等于$v$的度。空图没有特征向量，所以第一条陈述需要`Nonempty V`。
:::

::: solution exr:expc-compute
对$c = 5$，曲线是@fig:expc-success。翻转次数的界是@prop:expc-linear-time的一部分，所以违背这个界就是程序出错。下表列出每项做一次运行时，1000 个词中被纠正的个数：

| 错误 | $c = 3$ | $c = 4$ | $c = 5$ | $c = 6$ | $c = 7$ |
| --- | --- | --- | --- | --- | --- |
| 10 | 771 | 900 | 994 | 988 | 999 |
| 20 | 408 | 592 | 965 | 964 | 988 |
| 30 | 78 | 168 | 566 | 602 | 309 |
| 40 | 1 | 9 | 13 | 26 | 0 |

每个$c$对应一个图。生成器是 Go 包`math/rand/v2`中的 PCG，对每个$c$都以种子 1 开始。`examples/D5/expander`中的测试`TestDegrees`检验这些数。对$c = 5$，图是$G_{1000}$，但其错误模式与@fig:expc-success的不同。另一个生成器给出别的数。
:::

::: solution exr:expc-cycles
1. 这个环有$s$个位置和$s$个校验。它在自己的位置上用到$cs$条边中的$2s$条，这些边通向$s$个校验。其余$(c - 2)s$条边至多通向另外$(c - 2)s$个校验。总共是$(c - 1)s$。
2. 设$r = \lfloor \log_b n \rfloor + 1$，并假设每个环有超过$2r$个位置。从一个位置出发走$2r$条边，从不沿刚走过的边返回。这样的走法有$c(d - 1)b^{r-1} > b^r$种，每种都终于一个位置。如果两种走法终于同一位置，或一种走法与自己相遇，就会得到一个至多有$4r$条边、至多有$2r$个位置的环。所以所有终点都不同，于是$n > b^r > n$。这与假设矛盾。
3. 当$n$很大时，第 2 部分的数至多为$\gamma n$。环上的位置组成集合$S$，其大小为$s \le \gamma n$，且$|N(S)| \le (c - 1)s = (1 - 1/c)cs \le \alpha cs$。
:::

::: solution exr:expc-larger-radius
重复@thm:expc-flipping的证明。如果$0 < v \le k$，那么$u > (2\alpha - 1)cv \ge cv/2$，所以有位置准备好翻转。开始时$1 \le v_0 \le (2\alpha - 1)k \le k$，且$u_0 \le cv_0 \le (2\alpha - 1)ck$。如果某时刻有$v > k$，那么更早时已有$v = k$，且$u > (2\alpha - 1)ck \ge u_0$。矛盾。

当$\alpha$接近 1 时，半径接近$\gamma n$，而距离的界$\gamma n$的一半是$\gamma n/2$。所以对这种$\alpha$，距离实际上大约是$2\gamma n$或更大。
:::

::: solution exr:expc-independent
1. 对非空独立集$S \ne \varnothing$，有$e(S, S) = 0$。所以$d|S|^2/N \le \lambda|S|$，从而$|S| \le \lambda N/d$。
2. 取$a_1^2 = |S|^2/N$时，有$\sum_{k \ge 2} a_k^2 = |S| - |S|^2/N$。所以$0 = e(S, S) \ge d|S|^2/N - \lambda(|S| - |S|^2/N)$。两边除以$|S|$，得$(d + \lambda)|S|/N \le \lambda$。
3. 对$K_N$，有$d = N - 1$和$\lambda = 1$，所以界是 1。对$C_4$，特征值为$2, 0, 0, -2$。所以$\lambda = 2$，界为$4 \cdot 2/4 = 2$，即一边的大小。
:::

::: solution exr:expc-bipartite-edges
1. 如果$(x, y)$是$\mu$的特征向量，且$x$在左、$y$在右，则$(x, -y)$也是$-\mu$的特征向量。因此特征值成对出现。取$\mathbf{q}_1 = (\mathbf{1}, \mathbf{1})/\sqrt{2N}$为$d$的特征值，$\mathbf{q}_{2N} = (\mathbf{1}, -\mathbf{1})/\sqrt{2N}$为$-d$的特征值。其余特征值的模不超过$\lambda$。在@lem:expc-mixing的和中，两项各为$\frac{d|S||T|}{2N}$，其和为$d|S||T|/N$。其他项最多为$\lambda\sqrt{|S||T|}$，由柯西-施瓦茨不等式可得。
2. 设$F$为字母非零的边的集合，$S$和$T$分别为这些边的左端与右端。则$|F| \ge \delta_0 d|S|$和$|F| \ge \delta_0 d|T|$，因此$|F| \ge \delta_0 d\sqrt{|S||T|}$。也$|F| \le e(S, T)$。由$z = \sqrt{|S||T|}$可知，部分1得出$\delta_0 dz \le dz^2/N + \lambda z$。所以$z \ge N(\delta_0 - \lambda/d)$，且$|F| \ge \delta_0 dz \ge n\delta_0(\delta_0 - \lambda/d)$。
:::

::: solution exr:expc-peel
1. 设$t_j$为从检查$j$到$S$的边数。则$\ell = \sum_{j \in N(S)} (t_j - 1)$。若移除$i$，损失减少$f_i$个$i$与$t_j \ge 2$的检查数。所有$f_i$之和等于在具有$t_j \ge 2$的检查上的$t_j$之和。由于$t_j \le 2(t_j - 1)$存在，因此至多为$2\ell$。所以存在某个$f_i \le 2\ell/r$，且$f_i$为整数。
2. 数字$\ell - \lfloor 2\ell/r \rfloor$在$\ell$增加1时不会减少，因为$2/r \le 1$。因此，一个大小为$r$且损失至少为$\ell_r$的集合，包含一个大小为$r - 1$且损失至少为$\ell_{r-1}$的子集。向下到一个损失为0的位置。该算法向上构建相同的链。
3. 损失至少为$\ell_4 = 20 - 13 = 7$。然后$\ell_3 = 7 - 3 = 4$、$\ell_2 = 4 - 2 = 2$和$\ell_1 = 2 - 2 = 0$。
:::

::: hint exr:expc-paper
1. 一个位置$A$至少有$c/2$个满足的检查，且在$N(V)$中的满足检查至少有两条边连接到$V$。
2. 一个位置$B$有超过$c/2$个未满足的检查，且它们都位于$N(V)$。
3. 若$v + b > k$，取$B'$部分的$B$与$v + |B'| = k$相乘，并使用$V \cup B'$的展开式。这得到$v > (1/2 + 2\varepsilon)k$。然后使用$V \cup B$的展开式。回合后的错误位置为$A \cup B$。
4. 经过$t$轮后，错误的位置比$(1 - 4\varepsilon)^t k$少，或者为零。因此$O(\log n)$轮足够。
:::
