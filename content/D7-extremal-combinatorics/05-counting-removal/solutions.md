---
title: 答案与解法
---

## 自我检测

::: answer chk:rmvl-opening
1. 取两组各含4个点的集合，每组包含两个三元组，例如$123$、$124$、$567$、$568$。任取其中三个三元组，它们来自这两组4点集。这三个三元组中包含某一组的两个三元组（共4个点），以及另一个三元组（含另外3个点）。因此它们共覆盖7个点。
2. 这个数列是$1 + 3 \equiv 2 \cdot 2$。在证明@prop:rmvl-construction时，我们需要用到$a = 1$、$b = 3$和$c = 2$。在$X$中取$x = 0$，三角形的顶点为$Y$中的$y = 1$和$Z$中的$z = 4$。这三个三元组是$\{0, 1, 2\}$、$\{7, 1, 4\}$和$\{0, 2, 4\}$，每个都按$X, Y, Z$的顺序写出。它们覆盖了$X$中的0和7、$Y$中的1和2，以及$Z$中的2和4，共6个点。
3. 每组包含3对点，且没有任何一对出现在两个组中。共有$\binom{n}{2}$对点，因此至多有$\frac{1}{3} \binom{n}{2}$组。
:::

::: answer chk:rmvl-triangle-removal
1. $(Y, Z)$的正则性给出了$x$两组邻居之间的密度。这两组的密度至少为$2\varepsilon$，因此这两组至少包含$\varepsilon \lvert Y \rvert$和$\varepsilon \lvert Z \rvert$个顶点。对于更小的集合，正则性无法提供任何信息。
2. 三种都可以。一个部分内部的边可以构成三角形。如果三对$(V_1, V_2)$、$(V_1, V_3)$、$(V_2, V_3)$的密度都很小，或都不规则，它们也都可能含有三角形。因此三种类型都必须删除。
3. 从每个三角形删除一条边。这样最多删除$5n$条边；当$n > \frac{5}{\varepsilon}$时，这少于$\varepsilon n^2$。
:::

::: answer chk:rmvl-ruzsa-szemeredi
1. 这$t$个三角形没有公共边。因此删除一条边至多破坏其中一个。
2. 它给出$\frac{9 \cdot 5}{64} \approx 0.7$，因此至少存在一个三元组。实际值是6。选取常数$\frac{1}{64}$是为了让证明更简短。
3. 我们得到$r_3(3k) \le k \, r_3(3) = 2k$。所以$r_3(3k + 1) \le 2k + 1$，且$r_3(3k + 2) \le 2k + 2$。对于$n = 3k$、$3k + 1$、$3k + 2$，数$\frac{2n + 2}{3}$分别为$2k + \frac{2}{3}$、$2k + \frac{4}{3}$和$2k + 2$。
:::

::: answer chk:rmvl-corners
1. 直线$x = 2$、$y = 3$和$x + y = 5$。其中任意两条都相邻，因此它们构成三条边。
2. 对于$s \in S$，有$8 - s$个点$(s + y, y)$属于$[8]^2$。所以$\lvert A \rvert = 7 + 6 + 4 = 17$。而证明只用到其中的$n \lvert S \rvert = 12$个。
3. 若$d = 0$，则$s = a + b$，且三条直线都经过点$(a, b)$。
:::

::: answer chk:rmvl-graph-removal
1. 这里$\Delta = 2$，条件是$(\frac{1}{2} - \varepsilon)^2 \ge 4 \varepsilon$。代入$\varepsilon = \frac{1}{20}$，条件变成$0.2025 \ge 0.2$，成立。代入$\varepsilon = \frac{1}{10}$，条件变成$0.16 \ge 0.4$，不成立。
2. 它说明数$e(V_1, V_2)$与$d \lvert V_1 \rvert \lvert V_2 \rvert$的差至多为$\varepsilon \lvert V_1 \rvert \lvert V_2 \rvert$。事实上，由密度的定义，这两个数相等。
3. 共有8种：从4个顶点中的每一个出发，都可以沿2个方向走。
:::

::: answer chk:rmvl-erdos-stone
1. 在使用图论中的Turán定理的步骤中。超过$\frac{n^2}{4}$条边只能保证出现一个三角形，而对于$r > 2$，我们需要一个$K_{r+1}$。
2. 此时$r = 1$，且$T_1(n)$没有边。该定理说明：对任意$n \ge n_0$，任何一个不含$H$的图至多有$\varepsilon n^2$条边。
3. 一个环整个位于图的一个块内。这里的块只有两种：三角形（只有3个顶点），以及二部图（不含奇环）。
:::

::: answer chk:rmvl-critical
1. 全部10条边。轮圈上的边，请见@ex:rmvl-critical-list。对于连接中心与轮圈顶点$v$的边，用3种颜色给轮圈染色，使只有$v$使用颜色3。去掉这条边后，中心也可以使用颜色3。
2. 不能。它是3-可着色的，而且含有两个不相交的5-圈，所以删去哪条边都还剩一个奇圈。因此对所有$n > 2$，都有$\operatorname{ex}(n, H) \ge \lfloor \frac{n^2}{4} \rfloor + 1$。
3. 在不与$u$或$v$相邻的、位于$V_1$外部的顶点的界限中。若没有它，公共邻域$N_j$可能会很小。
:::

::: answer chk:rmvl-testing
1. 它恰好需要$n$次删除，因此当且仅当$n > \varepsilon n^2$时，它是$\varepsilon$-远的，即$\varepsilon < \frac{1}{n}$。对于较大的$n$和固定的$q$，该测试几乎总是接受，因为样本中包含一个三角形的概率至多为$\binom{q}{3} \cdot \frac{6n}{n^3}$。
2. 第一个不是遗传的：一个有边的图的某个诱导子图可以只有一个顶点而没有边。第二个是遗传的。
3. 我们需要$2 e^{-q/20000} \le \frac{1}{3}$，所以$q \ge 20000 \ln 6$。由此得到$q = 35\,836$。
:::

::: answer chk:rmvl-computing
1. 这里$w = r_3(4) + 1 = 4$。搜索先考察$\{5\}$和$\{4, 5\}$。由于$3, 4, 5$，不能加入3。它继续处理$\{2, 4, 5\}$和$\{1, 2, 4, 5\}$，后者有4个成员。搜索始终不需要回退。
2. 否则，它就会成为$\{1, \dots, m - 1\}$中一个元素超过$r_3(m - 1)$个的集合。
3. 该系统在51个点上有$17 \cdot 5 = 85$个三元组，因此$f(51; 6, 3) \ge 85$。
:::

## 习题

::: solution exr:rmvl-half
1. 该引理给出$0.8 \cdot 0.4^3 = 0.0512$这一部分。随机图约有$\frac{1}{8} = 0.125$。
2. 该定理只说明该部分至少为$\frac{1}{8} - 3 \cdot \frac{1}{10} < 0$，这提供不了任何信息。而界$\frac{1}{8} - 3 \varepsilon$在$\varepsilon < \frac{1}{24}$时为正。
:::

::: solution exr:rmvl-five-nine
集合$\{1, 2, 4, 8, 9\}$是一个例子。任意两个不同元素之和为$3, 5, 6, 9, 10, 10, 11, 12, 13, 17$，且其中没有一个等于该集合中某个元素的两倍。

设集合$S \subseteq \{1, \dots, 8\}$有5个元素，且不含等差数列。四个连续整数中至多包含$r_3(4) = 3$个元素。因此一半含3个元素，另一半含2个元素。映射$x \mapsto 9 - x$交换这两半，所以可设$\{1, 2, 3, 4\}$含3个元素。它们要么是$\{1, 2, 4\}$，要么是$\{1, 3, 4\}$，因为其他选择都构成等差数列。

- 在含$1, 2, 4$的情况下，由于$2, 4, 6$和$1, 4, 7$都构成等差数列，6和7都不能取。所以$5, 8 \in S$，但$2, 5, 8$是等差数列。
- 在含$1, 3, 4$的情况下，由于$3, 4, 5$和$1, 4, 7$都构成等差数列，5和7都不能取。所以$6, 8 \in S$，但$4, 6, 8$是等差数列。
:::

::: solution exr:rmvl-small-corners
在$[2]^2$中，唯一的角是$(1,1), (2,1), (1,2)$，所以答案是3。在$[3]^2$中，角$(1,1), (2,1), (1,2)$和$(2,2), (3,2), (2,3)$互不相交，因此最多只能有$9 - 2 = 7$个点。集合@pit:rmvl-corner-sign中的7个点不含角，所以答案是7。
:::

::: solution exr:rmvl-which-critical
- $K_4$：每条边都是关键的，且对所有$n$都有$\operatorname{ex}(n, K_4) = t_3(n)$。
- $C_6$：色数为2，删去任意一条边后仍为2。没有关键边。
- $C_7$：每条边都是关键的，且对大的$n$有$\operatorname{ex}(n, C_7) = t_2(n) = \lfloor \frac{n^2}{4} \rfloor$。
- 由@ex:rmvl-critical-list可知，轮圈含4个或6个顶点的轮图没有关键边。
- 轮圈含5个顶点的轮图的色数为4，并且有关键边；因此当$n$很大时，它的极值数为$t_3(n)$。

在轮圈长度为奇数的轮图中，连接中心的边也是关键边。用3种颜色给轮圈染色，使顶点$v$是唯一使用颜色3的顶点。去掉中心与$v$之间的边后，中心也可以使用颜色3。
:::

::: solution exr:rmvl-fano
1. 三条直线中任意两条都有一个公共点，且这三个公共点互不相同。因此直线共覆盖$9 - 3 = 6$个点。
2. 由第1部分，任选的三条直线必有公共点。两条直线恰好有一个公共点$p$。所以其余直线都经过$p$，直线至多有3条。经过$p$的三条直线覆盖7个点，因此满足条件。答案是3。
3. 我们得到$f(7; 6, 3) = 3$，所以过一点的三条直线是7个点上的最优系统，在非线性系统中也是最优的。平面中的七条直线按照$\frac{1}{3} \binom{7}{2} = 7$构成最大的线性系统。六点条件会让其中过半数的三元组被删去。
:::

::: solution exr:rmvl-one-triangle
第1部分由第2部分和@thm:rmvl-ruzsa-szemeredi推出。对第2部分，设$G$是一个有$g(n)$条边的图，其中每条边恰好属于一个三角形。设$S$是它的三角形集合。则$S$中任意两个三元组至多共有一个点，$\lvert S \rvert = \frac{g(n)}{3}$，且$G$是$S$中三元组构成的图。$G$的每个三角形都属于$S$。因此由@prop:rmvl-triangles，$S$满足六点条件，故$\frac{g(n)}{3} \le f(n; 6, 3)$。

现在设$S$是一个有$f(n; 6, 3)$个三元组的系统。由@lem:rmvl-linear，它有一个线性子集$S'$，至少含$f(n; 6, 3) - \frac{n}{4}$个三元组。在$S'$的图中，每条边恰好属于一个三角形，且共有$3 \lvert S' \rvert$条边。所以$3 \lvert S' \rvert \le g(n)$，且$f(n; 6, 3) \le \frac{g(n)}{3} + \frac{n}{4}$。
:::

::: solution exr:rmvl-easy-few
1. 从每个三角形删除一条边。若$n \ge \frac{C}{\varepsilon}$，则最多删除$Cn \le \varepsilon n^2$条边。只要图中至多有$\varepsilon n^2$个三角形，这个论证就成立。
2. $G$有$\binom{k}{3}$个三角形，约为$\frac{1}{6} n^{2.7}$。而$K_k$的无三角形子图至多有$\frac{k^2}{4}$条边。因此需要且只需删除$\binom{k}{2} - \lfloor \frac{k^2}{4} \rfloor$条边，约为$\frac{1}{4} n^{1.8}$。第1部分的论证只给出界$\frac{1}{6} n^{2.7}$，它比所有边的总数还大。在$K_k$中，每条边属于$k - 2$个三角形，所以删除一条边就能破坏许多三角形。
:::

::: solution exr:rmvl-both-signs
1. 一个不包含三个点的所有 $d \ne 0$ 的集合没有角，因此是 $c^*(n) \le c(n)$。现在设 $A \subseteq [n]^2$ 包含 $c(n)$ 个点且没有角。对于一对整数 $z$，设 $A_z = A \cap (z - A)$。所有 $\lvert A_z \rvert$ 的总和为 $\lvert A \rvert^2$，其中至多有 $(2n - 1)^2$ 个集合是非空的。因此，某个 $A_z$ 至少包含 $\frac{c(n)^2}{(2n - 1)^2}$ 个点。如果 $A_z$ 包含某个 $d < 0$ 的三个点，那么映射 $p \mapsto z - p$ 将在 $A_z \subseteq A$ 中产生一个角，对应于 $-d > 0$。因此，$A_z$ 对任意 $d \ne 0$ 都不包含这样的三个点，且 $\lvert A_z \rvert \le c^*(n)$。这得出 $c(n)^2 \le (2n - 1)^2 c^*(n)$。
2. 若$c^*(n) \le \varepsilon^2 n^2$当$n$很大时，则$c(n) \le 2n \cdot \varepsilon n = 2 \varepsilon n^2$。
3. 在$[2]^2$中需避免两个三点组：角落$(1,1), (2,1), (1,2)$和包含$d = -1$的三点组$(2,2), (1,2), (2,1)$。集合$\{(1,1), (1,2), (2,2)\}$避开了这两组，因此$c^*(2) = 3$成立。在$[3]^2$中，角落$(1,1), (3,1), (1,3)$与包含$d = -1$的三点组$(2,2), (1,2), (2,1)$和$(3,3), (2,3), (3,2)$互不相交。所以$c^*(3) \le 6$成立，且包含$x \ne y$的6个点表明6是可能的。负向$d$损失一个点。
:::

::: solution exr:rmvl-roth-modulo
1. 设$A$为一个模$m$下不含等差数列的剩余类集合，将其元素写成$\{1, \dots, m\}$中的数。方程$x + y = 2z$也是一个同余式。因此这些数没有等差数列，且$\varrho(m) \le r_3(m)$。对于另一个上界，令$q = \frac{m+1}{2}$，并取一个包含$r_3(q)$个元素且不含等差数列的集合，位于$\{1, \dots, q\}$中。如同@prop:rmvl-lower的证明一样，该集合模$m$下也无等差数列。由@cor:rmvl-roth可得$\varrho(m) \le r_3(m) = o(m)$。
2. 集合$\{0, 1, 3\}$成立：和为$1, 3, 4$，倍数为$0, 2, 6$。所以$\varrho(7) \ge 3$。假设$A$有4个余数。在$A$中的6对$x, y$中，每对都有一个中间$z$，其值为$x + y \equiv 2z$，而$z$是不在$A$中的3个余数之一。对于$z \notin A$，其余两个余数$u, v \notin A$位于这三对$\{z - d, z + d\}$中的一个或两个中。因此，最多有两个这样的对属于$A$，且恰好有两个当且仅当$\{u, v\}$是第三对。由于$6 = 3 \cdot 2$，我们有$u + v \equiv 2z$对每个选择的$z$。那么也有$z + v \equiv 2u$。差值为$u - z \equiv 2z - 2u$，所以$3(u - z) \equiv 0$和$u = z$，矛盾。
:::

::: solution exr:rmvl-pentagon-five
1. 图$K_4$多一个顶点和一条边后有7条边。它没有$C_5$，因为第五个顶点的度为1。对于上界，设$G$为$K_5$去掉两条边$e$和$f$。图$K_5$有$\frac{4!}{2} = 12$个长度为5的环，每条边属于$\frac{12 \cdot 5}{10} = 6$个这样的环。若$e$和$f$有一个公共顶点，则有两个环同时包含它们：路径$e, f$可以通过另外两个顶点以两种顺序闭合。因此至少有$12 - 6 - 6 + 2 = 2$个环不包含$e$和$f$。若$e$和$f$不相交，则包含两者的环更多，共有4个。所以$G$包含$C_5$。有8条或更多边的图必含有这样的$G$。
2. 一个环位于一个块中，每个块仅有4个顶点。$G$有$6b$条边。Turán图有$\lfloor \frac{(3b+1)^2}{4} \rfloor$条边。对于$b = 1$，这是$4 < 6$，而对于$b = 2$，它是$12 = 12$。对于$b \ge 3$，我们有$\frac{(3b+1)^2}{4} \ge 6b + 1$，因为$9b^2 - 18b - 3 \ge 24$。所以$T_2(n)$在所有$b \ge 3$情况下都有更多边。
:::

::: solution exr:rmvl-edge-test
1. 测验在$X \ge \frac{1}{4} - \frac{7}{8} \varepsilon$时被接受。以@prop:rmvl-sample结合$\eta = \frac{7}{8} \varepsilon$，数字$X$与$\mu = \frac{2m}{n^2}$的差异至少为$\eta$的概率最多为
$$ 2 e^{-q \eta^2 / 2} \le 2 e^{-245/128} < 0.3 . $$
若$G \in \mathcal{P}$，则$\mu \ge \frac{1}{4}$。检验仅在$X < \mu - \eta$时拒绝。现在设$G$与$\mathcal{P}$相距$\varepsilon$。通过添加边，我们可以达到一个属于$\mathcal{P}$且具有$\lceil \frac{n^2}{8} \rceil$条边的图，因此$\lceil \frac{n^2}{8} \rceil - m > \varepsilon n^2$。所以$m < \frac{n^2}{8} - \varepsilon n^2 + 1$。对于$n \ge \frac{1}{\varepsilon}$和$\varepsilon < \frac{1}{8}$，这给出
$$ \mu < \frac{1}{4} - 2 \varepsilon + \frac{2}{n^2} \le \frac{1}{4} - 2 \varepsilon + 2 \varepsilon^2 \le \frac{1}{4} - \frac{7}{4} \varepsilon . $$
测验只有在$X \ge \mu + \eta$时才被接受。在两种情况下，误差的概率均小于$\frac{1}{3}$。
2. 假设测试存在单侧错误，并考察$q$个顶点。取$n \ge 2q + 2$和$k = \lceil \frac{n}{2} \rceil + 1$。对于至多包含$q$个顶点的集合$Q$，令$G$为在$Q$之外的一个包含$k$个顶点的完全图，其余所有顶点均为孤立点。这在$n - k \ge q$的情况下是可行的。该图有$\frac{k(k-1)}{2} \ge \frac{1}{2} \left( \frac{n}{2} + 1 \right) \frac{n}{2} > \frac{n^2}{8}$条边，因此属于$\mathcal{P}$。样本可以是集合$Q$，此时测试看不到任何边，必须接受。这对每一个$Q$都成立。因此，测试总是接受无边的图。但该图与$\mathcal{P}$的距离为$\varepsilon$，因为$\frac{n^2}{8} > \varepsilon n^2$。
:::

::: solution exr:rmvl-corner-search
函数`CornerFree`在`examples/D7/removal`中寻找满足每个角点的最小点集。它选取一个没有移除点的角点，并尝试其每个点。当剩下的不相交角点需要过多进一步点时，搜索停止。对所有子集的搜索得到$n \le 4$相同的值。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $c(n)$ | 1 | 3 | 7 | 11 | 17 | 22 |
| $c^*(n)$ | 1 | 3 | 6 | 10 | 14 | 20 |

商值$c(n)/n^2$为 1、0.75、0.778、0.688、0.68 和 0.611。它们并非在每一步都递减：数值从$n = 2$上升到$n = 3$。对于$n = 4$的一个最优集合不必是图中的集合，但它包含 11 个点，并且恰好遗漏了@ex:rmvl-grid-four五个角落中的每一个角落的一个点。位于这些角落之外的一个点$(4, 4)$，出现在每一个最优集合中。
:::

::: solution exr:rmvl-lean-five
第一个陈述是对包含5个元素的56个子集进行有限检查。差值$d$最多为3，因为$a + 2d \le 8$。Lean的内核会对其进行求值。第二个陈述是该命题的断言。

```lean
import Mathlib.Data.Finset.Powerset
import Mathlib.Order.Interval.Finset.Nat
import Mathlib.Tactic

open Finset

/-- The finite check. -/
theorem fiveOfEight : ∀ S ∈ (Icc 1 8).powersetCard 5,
    ∃ a ∈ S, ∃ d ∈ Icc 1 3, a + d ∈ S ∧ a + 2 * d ∈ S := by
  decide +kernel

/-- A subset of {1, ..., 8} with 5 members has three terms in progression. -/
example (S : Finset ℕ) (hS : S ⊆ Icc 1 8) (h : #S = 5) :
    ∃ a d, 0 < d ∧ a ∈ S ∧ a + d ∈ S ∧ a + 2 * d ∈ S := by
  obtain ⟨a, ha, d, hd, h₁, h₂⟩ := fiveOfEight S (mem_powersetCard.mpr ⟨hS, h⟩)
  exact ⟨a, d, (mem_Icc.mp hd).1, ha, h₁, h₂⟩
```
:::

::: solution exr:rmvl-diameter-two
我们称一对$\{x, v\}$为「被覆盖」的，如果$x$和$v$相邻或有共同邻居。

1. 设$e$是三角形的一条边。删除$e$后，某对$\{x, v\}$未被覆盖。这并非端点为$e$的那对，因为这两点有公共邻居。因此，$x$与$v$在$G$中不相邻，且每条连接它们并包含两条边的路径都使用$e$。两条这样的路径没有公共边，因此仅存在一条。其中间顶点是$y$，而$e$是其两条边之一。
2. 一对在$Q$中决定其路径$x, y, v$。因此，它对一条或两条边$e$是$\varphi(e)$。位于$E_1$之外的边数为$\lvert Q \rvert + D$。
3. 设$T$为所有$D$元三元组$\{x, y, v\}$的集合，其中$\varphi(xy) = \varphi(yv) = \{x, v\}$。该集合是线性的。假设有两个三元组共享两个公共点。若这两个点在$G$中相邻，则它们在两个三元组中构成一条边$e$，且$\varphi(e)$确定该三元组。若这两个点不相邻，则它们是两个三元组中的配对$\{x, v\}$，且该配对决定$y$。

   将每个顶点随机分配到三个类别之一。若$y$属于第二类，且$x$、$v$分别属于第一类和第三类（顺序不定），则保留该三元组。这种情形的概率为$\frac{2}{27}$。因此，对于某种选择，至少有$\frac{2}{27} D$个三元组被保留。设$x, y, v$是图中被保留的三元组构成的三角形，其三个顶点分别属于第一、第二和第三类。则$xy$和$yv$是$G$的边，且$\{x, v\}$是$Q$中的一对顶点，恰好有一个公共邻居。这符合$y$，因此该三角形是一个被保留的三元组。由@prop:rmvl-triangles可知，被保留的三元组满足六点条件。故$\frac{2}{27} D \le f(n; 6, 3) = o(n^2)$由@thm:rmvl-ruzsa-szemeredi得出。
4. 设$c$是$a$在$F$中的邻点，且具有$c \in N(b)$。若$ac \in E_1$，则$a, b, c$将构成一条边为$E_1$的三角形，这是不可能的。因此$\{a, c\} \in Q$成立，且$b$是它的公共邻点。共有$q_b(a)$个这样的$c$。$a$在$F$中的其他所有邻点均位于$n - d(b)$个位于$N(b)$外部的顶点之中。
5. 所有 $b$ 上的 $q_b(a)$ 之和至多为 $n$，因为每一对都有一个公共邻居。因此，对 $b \in N(a)$ 取平均得到
$$ d_F(a) \le n - \frac{1}{d(a)} \sum_{b \in N(a)} d(b) + \frac{n}{d(a)} . $$
设$W$为所有$a$中满足$d(a) \ge \sqrt{n}$的集合。对于$a \in W$，末项至多为$\sqrt{n}$。对于$a \notin W$，我们使用$d_F(a) \le n$。两端均在$W$中的边在双重求和中出现两次，每次为$\frac{d(b)}{d(a)} + \frac{d(a)}{d(b)} \ge 2$。至多$n \sqrt{n}$条边有一个端点在$W$之外。所以
$$ 2 \lvert F \rvert = \sum_a d_F(a) \le n^2 - 2 \bigl( e(G) - n^{3/2} \bigr) + n^{3/2} = n^2 - 2 e(G) + 3 n^{3/2} . $$
$Q$中的数对在$G$中不相邻，所以$\lvert F \rvert = \lvert E_1 \rvert + \lvert Q \rvert = e(G) - D$。因此$4 e(G) \le n^2 + 2D + 3 n^{3/2}$，且这是由第3部分得到的$(1 + o(1)) n^2$。

兰兰证明了当$n$足够大时，最大值恰好是$\lfloor \frac{n^2}{4} \rfloor$[@furedi1992]。他的证明也使用了鲁萨和塞梅雷迪的定理。
:::

::: solution exr:rmvl-two-graphs
1. 设$\delta_i$为@thm:rmvl-graph-removal在$H_i$和$\frac{\varepsilon}{2}$中的数量，且设$\delta = \min(\delta_1, \delta_2)$。存在一个边集$D_i$，其中至多包含$\frac{\varepsilon}{2} n^2$条$G$的边，其删除会破坏所有$H_i$的副本。删除$D_1 \cup D_2$。删除操作不会产生新的副本，因此结果中既不含$H_1$也不含$H_2$。
2. 我们可以假设 $\varepsilon \le 1$。设 $k = \lceil \frac{2}{\varepsilon} \rceil$。设 $\delta$为 @thm:rmvl-graph-removal中属于 $C_3, C_5, \dots, C_{2k+1}$和 $\frac{\varepsilon}{2k}$的数中的最小值。如同第一部分一样，我们最多进行 $\frac{\varepsilon}{2} n^2$次删除来消除所有这些环。只要存在一个度数为正且小于 $\frac{\varepsilon n}{2}$的顶点，就删除该顶点上的所有边。每个顶点至多被使用一次，因此这些操作最多再增加 $\frac{\varepsilon}{2} n^2$次删除。在新的图 $G'$中，每个顶点的度数要么为 0，要么至少为 $\frac{\varepsilon n}{2}$。

   假设$G'$含有一个奇圈，设$C$为其中最短的一个，长度为$\ell \ge 2k + 3 \ge 5$。没有顶点在$C$上有超过两个邻居。对于$C$上的一个顶点，若有第三个邻居，则构成一条弦。这条弦将$C$分成两个圈，这两个圈的长度之和为$\ell + 2$，其中一个是奇数且比$\ell$短。现在设$v$在$C$之外，并且在$C$上至少有三个邻居。它们将$C$分成至少三条弧段，这些弧段的长度之和为$\ell$，因此某条弧段的长度是奇数$a$。与$v$结合后形成一个长度为$a + 2$的奇圈。所以$a \ge \ell - 2$，其余两条或更多弧段的总长度至多为2。因此它们的长度均为1，其中一条与$v$构成三角形，矛盾。

   所以$C$上的度数之和最多为$2n$。它也至少为$\ell \cdot \frac{\varepsilon n}{2}$。因此$\ell \le \frac{4}{\varepsilon} \le 2k$，矛盾。所以$G'$没有奇数圈，它是二部图。
:::

::: solution exr:rmvl-seven-four
1. 设四个来自$S$的三元组位于7个点上。设$d_p$为包含点$p$的这些三元组的个数。所有$d_p$之和为12。任意两个三元组至多有一个公共点，因此有$\sum_p \binom{d_p}{2}$对三元组相交。当有7个点且总和为12时，这个和最小的情况是五个$d_p$为2、两个为1。因此至少有5对三元组相交。设$T_1, T_2$为可能不相交的一对。则$T_1, T_3, T_4$中任意两个都相交。若它们的公共点不同，这三个三元组就会覆盖$9 - 3 = 6$个点。因此它们有一个公共点，即$p$为$T_3$和$T_4$的公共点。对$T_2, T_3, T_4$也有同样的结论。因此四个三元组都包含$p$，共覆盖$1 + 4 \cdot 2 = 9$个点，矛盾。
2. @prop:rmvl-lower的证明中的系统是线性的，并满足六点条件。由第1部分可知，不存在7个点包含其中4个三元组。它们的大小至少为$\frac{n \, r_3(n)}{64}$，而@eq:rmvl-behrend给出$n^{2 - \gamma}$。
3. 一对点最多出现在3个三元组中，因为4个共含一对点的三元组位于6个点上。计算“一个三元组与其包含的一对点”的配对总数：$3 \lvert S \rvert \le 3 \binom{n}{2}$。
:::

::: solution exr:rmvl-pentagon-stability
1. 设$abc$为一个三角形。若没有其他顶点与$a, b, c$中的两个相邻，则$a$、$b$、$c$在三角形外的邻域两两不相交。因此$3(\delta(G) - 2) \le n - 3$，这与已知矛盾。所以存在某个$v$，它与其中两个相邻，比如与$a$和$b$相邻。现在假设三角形$\{a, b, c, v\}$外有一个顶点$w$与$a$、$c$、$v$中的两个相邻。那么存在一个$C_5$：
   - 当$a$和$c$时，圈为$w, a, v, b, c$；
   - 当$a$和$v$时，圈为$w, a, c, b, v$；
   - 当$c$和$v$时，圈为$w, c, a, b, v$。

   如果不存在这样的$w$，那么$a$、$c$、$v$在这四个顶点之外的邻域两两不相交。每个邻域至少有$\delta(G) - 3$个顶点。因此$3 (\delta(G) - 3) \le n - 4$，且$\delta(G) \le \frac{n + 5}{3}$，矛盾。
2. 对于$n \ge 15$，我们有$\frac{9n}{20} \ge \frac{n+5}{3}$，因为这意味着$7n \ge 100$。因此由第1部分可知$G$不含三角形。由于$\frac{9n}{20} > \frac{2n}{5}$，且当$r = 2$时@thm:tstb-aes说明$G$是二部图。
3. 假设删除了$s = \lceil \gamma n \rceil$个顶点，设$G_m$为剩下的$m = n - s$个顶点构成的图。我们与$\frac{m^2}{4}$进行比较。由于$\frac{n^2}{4} - \frac{m^2}{4} = \sum_{j=m+1}^{n} \left( \frac{j}{2} - \frac{1}{4} \right)$，我们有
$$ e(G_m) - \frac{m^2}{4} \ge \sum_{j=m+1}^{n} \left( \frac{j}{2} - \frac{1}{4} - \frac{9j}{20} \right) - \frac{\gamma}{160} n^2 \ge \frac{sm}{20} - \frac{s}{4} - \frac{\gamma}{160} n^2 . $$
这里 $m \ge \frac{n}{2} - 1$ 和 $\gamma n \le s \le \gamma n + 1$。因此右边至少为 $\left( \frac{\gamma}{40} - \frac{\gamma}{160} \right) n^2$ 减去一个常数乘以 $n$。当 $n$ 足够大时，这至少为 $\frac{\gamma}{80} m^2$。所以 $G_m$ 至少有 $\left( \frac{1}{2} + \frac{\gamma}{40} \right) \frac{m^2}{2}$ 条边。由 @thm:esst-erdos-stone 及 $r = 2$ 与 $t = 2$ 可知，当 $m$ 足够大时，它包含 $K_{2,2,2}$。这个图包含 $C_5$，因为 $C_5$ 可以用 3 种颜色着色，且每种颜色至多有 2 个顶点。这导致矛盾。
4. 设$\delta_1$为$r = 2$和$\frac{\varepsilon}{2}$下的@thm:tstb-stability的数目。令$\gamma = \min\left( \frac{\delta_1}{2}, \frac{\varepsilon}{2}, \frac{1}{2} \right)$和$\delta = \frac{\gamma}{320}$。令$G$不含$C_5$，且至少有$t_2(n) - \delta n^2$条边。当$n$很大时，这至少为$\frac{n^2}{4} - \frac{\gamma}{160} n^2$。第3部分中的删除在不到$\gamma n$步后停止，此时得到一个有$m > \frac{n}{2} - 1$个顶点的图，其中每个顶点的度数都大于$\frac{9m}{20}$。由第2部分，它是二部图。令$G'$为$G$删去所有被删顶点的边后得到的图。那么$G'$是二部图，并且至多缺少$\gamma n^2$条边。所以$G'$至少有$t_2(n) - (\delta + \gamma) n^2 \ge t_2(n) - \delta_1 n^2$条边，且与$T_2(n)$的距离至多为$\frac{\varepsilon}{2} n^2$。所以$G$的距离至多为$\left( \gamma + \frac{\varepsilon}{2} \right) n^2 \le \varepsilon n^2$。
:::

::: solution exr:rmvl-group-corners
1. 设 $M = \lvert \Gamma \rvert$。考虑一个图，它有三个类，每个类都是 $\Gamma$ 的副本。它的 $3M$ 个顶点是直线 $x = a$、$y = b$ 和 $x + y = s$，其中 $a, b, s \in \Gamma$。不同类型的两条直线在 $\Gamma \times \Gamma$ 中恰有一个公共点；若该点在 $A$ 中，则这两条直线相邻。$A$ 中点的这 $\lvert A \rvert$ 个三角形没有公共边。因此至少需要删除 $\varepsilon M^2 > \frac{\varepsilon}{18} (3M)^2$ 条边。对应 $\frac{\varepsilon}{18}$ 的 @thm:rmvl-triangle-removal 的数目为 $\delta$ 时，三角形超过 $27 \delta M^3$ 个。若 $M \ge N_0 = \lceil \frac{1}{27 \delta} \rceil$，则至少有 $M^2 \ge \lvert A \rvert$ 个。因此存在由直线 $x = a$、$y = b$、$x + y = s$ 构成的三角形，满足 $d = s - a - b \ne 0$。它的点 $(a, b)$、$(a + d, b)$、$(a, b + d)$ 都在 $A$ 中。
2. 设 $m = 2n - 1$，并设 $A \subseteq [n]^2$ 至少有 $\varepsilon n^2 \ge \frac{\varepsilon}{4} m^2$ 个点。$[n]^2$ 中的不同点模 $m$ 仍不同。当 $n$ 很大时，第1部分给出 $A$ 中的点 $(x, y)$、$(x', y)$、$(x, y')$，满足 $x' - x \equiv y' - y \not\equiv 0 \pmod m$。两个差都在 $-(n-1)$ 和 $n - 1$ 之间。所以它们的差至多为 $2n - 2 < m$，从而二者相等。到模 $n$ 这一步就不成立了：两个差可能是 $d$ 和 $d - n$。
3. 由第2部分得 $c^*(n) = o(n^2)$，由 @exr:rmvl-both-signs 得 $c(n) = o(n^2)$。这正是 @thm:rmvl-corners。
:::

::: solution exr:rmvl-fox
我们沿用 Fox [@fox2011] 论文中针对三角形的形式。记 $L = \frac{32}{\alpha^2}$，并令 $e(B', C')$ 为 $B' \times C'$ 中构成边的点对数目。

*第1部分，细顶点。* 三元组的数目是 $\sum_{a \in A} e(B_a, C_a)$。每个不是细顶点的顶点贡献的三元组都超过 $\frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert$ 个，因此这类顶点少于 $\frac{1}{8} \lvert A \rvert$ 个。

*集合 $U$。* 这个过程选出 $s \le L$ 个顶点，因为每个顶点至少涉及全部点对的 $\frac{1}{L}$。这些顶点都是细顶点，因此至多
$$ L \cdot \frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert = \frac{\alpha}{8} \lvert B \rvert \lvert C \rvert $$
$U$ 中的点对是边。集合 $B_{a_i}$ 把 $B$ 分成至多 $2^s$ 个部分；两个顶点属于同一部分，当且仅当它们同时属于或同时不属于每个集合 $B_{a_i}$。用集合 $C_{a_i}$ 对 $C$ 作同样的划分。这样 $U$ 就是一些部分乘积的并。在 $U$ 中密度至少为 $\alpha$ 的乘积至多覆盖 $\frac{1}{8} \lvert B \rvert \lvert C \rvert$ 个点对。若 $\lvert U \rvert \ge \frac{1}{4} \lvert B \rvert \lvert C \rvert$，则密度小于 $\alpha$ 的乘积至少覆盖 $\frac{1}{8} \lvert B \rvert \lvert C \rvert$ 个点对。所以 $(B, C)$ 是 $\alpha$-被打散的。

*集合$C'$。* 设$\lvert U \rvert < \frac{1}{4} \lvert B \rvert \lvert C \rvert$。每个$c \in C \setminus C'$都满足$\lvert U(c) \rvert > \frac{1}{2} \lvert B \rvert$。所以$\lvert C \setminus C' \rvert < \frac{1}{2} \lvert C \rvert$。令集合$A_0$由所有在$C'$中邻居少于$\alpha \lvert C' \rvert$个的$a$组成。若它至少有$\frac{1}{4} \lvert A \rvert$个元素，则分别用划分$A_0$、$A \setminus A_0$和划分$C'$、$C \setminus C'$。点对$(A_0, C')$的密度小于$\alpha$，并且至少覆盖$A \times C$中的$\frac{1}{8}$。

*随机顶点。* 在另一种情形下，有超过 $\left( \frac{3}{4} - \frac{1}{8} \right) \lvert A \rvert = \frac{5}{8} \lvert A \rvert$ 个顶点 $a$ 是细顶点，并且在 $C'$ 中至少有 $\alpha \lvert C' \rvert$ 个邻居。设 $a$ 是其中之一。此时过程已经停止，所以 $B_a \times C_a$ 在 $U$ 外的点对少于 $\frac{\alpha^2}{32} \lvert B \rvert \lvert C \rvert$ 对。这些点对的数目是 $\sum_{c \in C_a} \lvert B_a \setminus U(c) \rvert$。所以少于
$$ \frac{\alpha^2}{32} \cdot \frac{8}{\alpha} \lvert C \rvert = \frac{\alpha}{4} \lvert C \rvert \le \frac{\alpha}{2} \lvert C' \rvert $$
顶点$c \in C_a$具有$\lvert B_a \setminus U(c) \rvert > \frac{\alpha}{8} \lvert B \rvert$。至少还剩$\frac{\alpha}{2} \lvert C' \rvert$个$c \in C'$的顶点，我们称它们对$a$是好顶点。选取$r = \lceil \frac{8}{\alpha} \rceil$个相互独立的随机顶点$c_1, \dots, c_r \in C'$。其中没有一个是$a$的好顶点的概率至多为$\left( 1 - \frac{\alpha}{2} \right)^r \le e^{-4} < \frac{1}{5}$。因此，带有一个好$c_j$的$a$的期望个数至少为$\frac{4}{5} \cdot \frac{5}{8} \lvert A \rvert = \frac{1}{2} \lvert A \rvert$。选取一种达到这个数的选法。

设$A_j$是这些$a$中，使得$c_j$为第一个好顶点的集合。集合$A_1, \dots, A_r$及其他部分将$A$划分为至多$r + 1$个部分。集合$U(c_1), \dots, U(c_r)$将$B$划分为至多$2^r$个部分。这两个数都不超过$2^r \le 2^L$，因为$r \le \frac{9}{\alpha} \le L$。令$W = \bigcup_j A_j \times (B \setminus U(c_j))$。它是若干部分的乘积的并集。它至少包含$\frac{1}{2} \lvert A \rvert \cdot \frac{1}{2} \lvert B \rvert$对，其中至多$\frac{\alpha}{8} \lvert A \rvert \lvert B \rvert$是对边。至于$U$，$W$中密度小于$\alpha$的乘积覆盖了所有对中的至少$\frac{1}{4} - \frac{1}{8} = \frac{1}{8}$。因此，$(A, B)$是$\alpha$-破碎的。

*第二部分。* 若将$V_i$和$V_j$划分开，则$d = d(V_i, V_j)$是乘积密度$x_c$的平均值$\sum_c w_c x_c$，权重分别为$w_c \ge 0$和$\sum w_c = 1$。函数$f$是凸函数，所以$\sum_c w_c f(x_c) \ge f(d)$，并且$\Phi$不会变小。对于$d > 0$，差值为
$$ \sum_c w_c f(x_c) - f(d) = \sum_c w_c \, g(x_c) , \qquad g(x) = x \log \frac{x}{d} - x + d . $$
我们有$g \ge 0$，且$g$在$[0, d]$上递减。满足$x_c < \alpha \le \frac{d}{2}$的乘积的总权重至少为$\frac{1}{8}$。所以差值至少为
$$ \frac{1}{8} \, g\left( \frac{d}{2} \right) = \frac{d (1 - \log 2)}{16} > \frac{d}{60} . $$

*第三部分，好三角形。* 取尽可能多的边不相交的三角形。删去所有这些三角形的边后，所有三角形都被破坏，所以$3t > \varepsilon n^2$。图$G_0$有$3t$条边。所以$2 \varepsilon \le p \le 1$，并且
$$ \sum_{i,j} \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2} \, d(V_i, V_j) = \frac{6t}{n^2} = p $$
对每个划分，其密度为$G_0$。我们有$2 \alpha = \frac{p}{12}$。至多$\frac{1}{2} \cdot \frac{p}{12} n^2 = \frac{t}{4}$条$G_0$的边位于密度低于$2 \alpha$的数对中。顶点数少于$\frac{pn}{24k}$的部分合起来少于$\frac{pn}{24}$个顶点，所以至多$\frac{pn^2}{24} = \frac{t}{4}$条边有一个端点在这些部分中。这些三角形没有公共边。因此，至少有$\frac{t}{2}$个三角形，即好三角形，避开这两类边。

*步骤。* 假设$G_0$至多有$\delta n^3$个三角形满足
$$ 6 \delta n^3 \le \frac{\alpha^3}{2048} \left( \frac{pn}{24k} \right)^3 . $$
设一个好三角形的顶点在$V_i, V_j, V_l$中，下标可以相同。由第1部分，这三个部分构成的数对中有一对是$\alpha$-破碎的，且其密度至少为$2 \alpha$。所以至少有$\frac{t}{2}$条$G_0$的边位于这样的数对中。在对有序数对求和时，这些数对给平均密度的贡献至少为$\frac{2}{n^2} \cdot \frac{t}{2} = \frac{p}{6}$。用破碎这些数对的所有划分来细分每个$V_i$。由第2部分，数$\Phi$至少增加$\frac{1}{60} \cdot \frac{p}{6} = \frac{p}{360}$。每个部分至多被$k + 1$个划分细分，因为数对$(V_i, V_i)$至多能给出两个。所以新的部分数至多为$k \cdot 2^{(k+1)L}$。

*步骤数。* 由凸性，$f(p) \le \Phi \le 0$，并且$f(p) = -p \log \frac{1}{p}$。所以至多有$360 \log \frac{1}{p} \le 360 \log \frac{1}{2\varepsilon}$步。从一个部分开始。设$y = 3Lk$。一步之后，新数为$y' \le 3Lk \cdot 2^{(k+1)L} \le 2^{4Lk + L} \le 2^{2^y}$。所以每步至多使$y$上由2构成的塔的高度增加2。第一个$y$为$3L \le 13\,824 \, \varepsilon^{-2}$，因为$\alpha = \frac{p}{24} \ge \frac{\varepsilon}{12}$。所以部分数始终不超过某个数$K$，它是高度为$O(\log \frac{1}{\varepsilon})$的塔。现在令
$$ \delta = \frac{1}{6 \cdot 2048} \left( \frac{\varepsilon}{12} \right)^3 \left( \frac{\varepsilon}{12 K} \right)^3 . $$
至多有$\delta n^3$个三角形、却需要超过$\varepsilon n^2$次删除的图，会对每个满足$k \le K$的划分都允许一步，这是不可能的。数$\frac{1}{\delta}$是$K$和$\frac{1}{\varepsilon}$的多项式，所以它也不超过高度为$O(\log \frac{1}{\varepsilon})$的塔。
:::
