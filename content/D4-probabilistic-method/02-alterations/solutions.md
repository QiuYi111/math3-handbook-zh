---
title: 答案与解法
---

## 自我检测

::: answer chk:altr-opening
1. 一种具有$X = 0$的着色仅在均值较小时存在。当$\mathbb{E}[X] \ge 1$时，这样的着色可能不存在，但总是存在一种具有$X \le \mathbb{E}[X]$的着色，修复步骤会处理它的不良集合。
2. 如果它是两个集合的公共顶点，那一个顶点。程序移除第一个集合中的一个顶点；如果该顶点在第二个集合中，则不为第二个集合移除任何元素。最坏情况下，会移除两个顶点。
3. $n = 6, 7, 8$的值为$5.53$、$5.91$和$5.81$，所以$n = 7$最佳。该界为$R(4, 4) > 5.9$，因此$R(4, 4) \ge 6$。真实值为18。
:::

::: answer chk:altr-independent
1. 在选择$p = 1/d$中，它必须至多为1。
2. 这里 $d = 6$。该定理给出 $\alpha \ge 1000/12$，因此 $\alpha \ge 84$。Caro和Wei给出 $\alpha \ge 1000/7$，因此 $\alpha \ge 143$。
3. 移除公共顶点会破坏两条边。该证明对每条边计一次移除，因此移除的顶点数可能比$Y$少，但界限依然成立。
:::

::: answer chk:altr-girth
1. 长度为4的环在$K_5$中使用了5个顶点中的4个，4个顶点各包含3个环。因此共有$5 \cdot 3 = 15$。借助$p = 1$，@eq:altr-cycles-mean得到$(5)_4 / 8 = 120 / 8 = 15$。
2. 这个例子只计算边数，对每个环移除一条边，比移除一个顶点及其所有边更省。D3的证明需要$\alpha(G') < a$，只有诱导子图能保持$G$的独立集仍为独立集。
3. 使用@lem:vcol-random-pairs的步骤。它需要一个含$\ell$个不同点对的集合$F$，因此概率是$p^\ell$。
:::

::: answer chk:altr-dominating
1. 这里 $\delta = 2$，所以界限是 $30 (1 + \ln 3)/3 \approx 21.0$，且 $\gamma(C_{30}) \le 20$。实际值10是这个值的一半。
2. $Y$的一个顶点未被$X$支配。从支配集移除顶点可能导致某些顶点未被支配，而添加顶点则能保持集合的支配性。
3. 当某个顶点$w$未被支配时，选择$v = w$满足$c(w) \ge 1$。因此贪心选择满足$c(v) \ge 1$，并至少支配一个新顶点。
:::

::: answer chk:altr-crossing
1. 对于$K_{3,3}$，界限是$9 - 18 + 6 = -3$；对于彼得森图，界限是$15 - 30 + 6 = -9$。所以这个界限得不出任何结论，尽管这两个图都不是平面图。没有短圈的图需要@exr:altr-crossing-bipartite中更强的界限。
2. 有两处。一个交叉点有四个不同的端点，由此得到概率$p^4$。而$H$的绘制是良绘图，所以它的交叉数至少为$\operatorname{cr}(H)$。
3. 取所有点对时，同一条线上的边会重叠，所以绘制不是良绘图。连续的点得到计数$m = I(P, L) - \lvert L \rvert$，且线段仅在公共端点处相交。
:::

::: answer chk:altr-codes
1. $V(10, 2) = 1 + 10 + 45 = 56$。界限是$512 / 56 \approx 9.1$，所以某个码至少有10个码字。
2. 一对接近的码字不能同时出现在码中，正如一条边的两个端点不能同时属于独立集。最小距离为$d$的码是接近图的一个独立集。
3. 对于$d = 1$，我们有$V = 1$和$q = 1$。所以$S$包含所有码字，没有一对码字接近，且证明得到$2^n$个码字。整个立方体$\{0, 1\}^n$是最好的码。
:::

::: answer chk:altr-limits
1. 在界限$\mathbb{E}[J] \le n^{-a}$中。它使底数$n e^{-p(a - 1)/2}$至多为$1/n$。
2. 剩下的图是一个诱导子图。其中两个顶点在它里面相邻，当且仅当它们在随机图中相邻。
3. 对于$k = 1000$，$k / \ln k \approx 144.8$。然后$(k / \ln k)^{3/2} \approx 1742$和$(k / \ln k)^2 \approx 20957$，后者约为前者的12倍。
:::

## 练习题

::: solution exr:altr-ramsey-k6
$n = 17, \dots, 22$的值为$16.24$、$16.87$、$17.34$、$17.63$、$17.69$和$17.45$。最大值在$n = 21$处取得，且$R(6, 6) > 17.69$，因此$R(6, 6) \ge 18$。均值$\binom{n}{6} 2^{-14}$在$n = 17$时为$0.76$，在$n = 18$时为$1.13$。因此一阶矩法得到$R(6, 6) > 17$，与上述界限相同。Erdős的界限给出$R(6, 6) > 8$。对于$k = 6$，删除法没有收益。当$k$更大时才有收益，如@ex:altr-ramsey-k10中的$k = 10$所示。
:::

::: solution exr:altr-dominating-cubic
界限是$n$的$(1 + \ln 4)/4 \approx 0.597$倍。彼得森图有$n = 10$和$\delta = \Delta = 3$，所以$\gamma \le 5.97$，即$\gamma \le 5$，且$\gamma \ge 10/4$，即$\gamma \ge 3$。把顶点看作$\{1, \dots, 5\}$的2元子集，两个子集不相交时相邻。集合$D = \{12, 13, 23\}$是支配集。与$D$中三对都相交的顶点包含$\{1, 2, 3\}$的两个元素，所以它在$D$中。其他任何顶点都与$D$中的某一对不相交。所以$\gamma = 3$。
:::

::: solution exr:altr-crossing-k6
对于$K_6$的上界是$15 - 18 + 6 = 3$。图@fig:altr-crossing(b)有3个交叉点，因此$\operatorname{cr}(K_6) = 3$。对于$K_7$的上界是$21 - 21 + 6 = 6$，而$H(7) = \tfrac{1}{4} \cdot 3 \cdot 3 \cdot 2 \cdot 2 = 9$，这是$K_7$的交叉数。
:::

::: solution exr:altr-codes-15
$V(15, 4) = 1 + 15 + 105 + 455 + 1365 = 1941$。删除法界限是$2^{14} / 1941 \approx 8.4$，即9个码字；贪心法界限是$2^{15} / 1941 \approx 16.9$，即17个码字。取$t = 2$时，Hamming 界是$2^{15} / V(15, 2) = 32768 / 121 \approx 270.8$，所以至多270个码字。长度为15、参数为$d = 5$的二元 BCH 码有128个码字。
:::

::: solution exr:altr-independent-p
1. 设$S$、$X$和$Y$如证明中所示，则$\mathbb{E}[X - Y] = np - mp^2$。某个结果满足：其$X - Y$至少等于均值；删除每条内边的一个端点后，剩下的独立集至少有$X - Y$个顶点。
2. 导数$n - 2mp$在$p = n/(2m)$处为零，得到$n^2/(2m) - n^2/(4m) = n^2/(4m)$。结合$m = nd/2$，可知$n/(2d)$。
3. 最好的$p$必须位于$[0, 1]$中，且$n/(2m) \le 1$当且仅当$m \ge n/2$。
:::

::: solution exr:altr-hypergraph-independent
将每个顶点以概率 $p$放入 $S$。设 $X = \lvert S \rvert$，设 $Y$为位于 $S$内部的边数。一条边位于 $S$内部的概率为 $p^3$，因此 $\mathbb{E}[X - Y] = np - mp^3$。取 $p = \sqrt{n/(3m)}$，它至多为 1，因为 $m \ge n/3$。于是 $mp^3 = mp \cdot n/(3m) = np/3$，且 $\mathbb{E}[X - Y] = \tfrac{2}{3} np$。固定一个满足 $X - Y \ge \tfrac{2}{3} np$的结果，从每条位于 $S$内部的边中移除一个顶点。剩下的部分不含任何边，且至少有 $\tfrac{2}{3} n \sqrt{n/(3m)}$个顶点。
:::

::: solution exr:altr-short-cycles-count
1. 有$\binom{n}{4}$组4个顶点，每组在它的6对顶点都是边时形成一个$K_4$，由@lem:vcol-random-pairs知其概率为$p^6$。
2. 经过顶点1、长度为$\ell$的圈对应于互不相同的顶点序列$(1, v_2, \dots, v_\ell)$。这样的序列有$(n - 1)^{\underline{\ell - 1}}$个，每个圈对应两个序列，每个方向一个。每个圈出现的概率为$p^\ell$。
3. 总和是 $n (n - 1)^{\underline{\ell - 1}} p^\ell / 2 = n^{\underline{\ell}} \, p^\ell / 2$。每个环有 $\ell$ 个顶点，因此对所有顶点求和会使得每个环被计算 $\ell$ 次。除以 $\ell$ 得到 @eq:altr-cycles-mean。
:::

::: solution exr:altr-greedy-steps
1. 经过$t$步后，集合有$t$个顶点，此后每一步至少支配剩下的$u_t$个未支配顶点之一。因此最多再进行$u_t$步。
2. 这是证明@prop:altr-greedy-dominating中的不等式$u_{i + 1} \le u_i (1 - (\delta + 1)/n)$，被使用了$t$次。
3. $t = 21, 22, 23$的值为$31.94$、$31.85$和$31.86$，因此$t = 22$最优，贪心集合至多包含31个顶点。@thm:altr-dominating给出$10 (1 + \ln 10) \approx 33.0$。用$(1 - (\delta + 1)/n)^t$得到的界限比用指数形式的略好。
:::

::: solution exr:altr-crossing-bipartite
1. 连通图的情形由@prop:planar-edge-bound给出。否则有$c \ge 2$个连通分量，顶点数分别为$n_1, \dots, n_c$。顶点数满足$n_i \ge 3$的分量至多有$2 n_i - 4 \le 2 n_i - 2$条边；顶点数满足$n_i \le 2$的分量有$n_i - 1 \le 2 n_i - 2$条边。总和至多为$2n - 2c \le 2n - 4$。
2. 在一个有$\operatorname{cr}(G)$个交叉点的良绘图中，对每个交叉点移除其中一条边。剩下的平面图$H$有$n$个顶点，且不含三角形。由第1部分，它至多有$2n - 4$条边，因此$m - \operatorname{cr}(G) \le 2n - 4$。
3. $K_{3,3}$有$n = 6$和$m = 9$，所以$\operatorname{cr} \ge 1$。$K_{4,4}$有$n = 8$和$m = 16$，所以$\operatorname{cr} \ge 4$。这两个界限都是实际值。
:::

::: solution exr:altr-rich-lines
设$L$为至少含$r$个点的直线集合，且$\ell = \lvert L \rvert$。则$r \ell \le I(P, L) \le 4 (n \ell)^{2/3} + 4n + \ell$，所以$(r - 1) \ell \le 4 (n \ell)^{2/3} + 4n$。若$4n \ge 4 (n \ell)^{2/3}$，则$(r - 1) \ell \le 8n$且$\ell \le 16 n / r$，因为$r - 1 \ge r/2$。否则$(r - 1) \ell \le 8 (n \ell)^{2/3}$，所以$\ell^{1/3} \le 8 n^{2/3} / (r - 1)$且$\ell \le 512 n^2 / (r - 1)^3 \le 4096 n^2 / r^3$。两种情形下$\ell$都至多等于这个和。
:::

::: solution exr:altr-dominating-exact
1. 在证明中，$\mathbb{E}\lvert Y \rvert \le n (1 - p)^{\delta + 1}$出现在步骤$1 - p \le e^{-p}$之前。
2. 导数$n - n (\delta + 1)(1 - p)^\delta$在$1 - p = (\delta + 1)^{-1/\delta}$时为零。此时$(1 - p)^{\delta + 1} = (\delta + 1)^{-1} (1 - p)$，值为$n \bigl( 1 - (1 - p) + (1 - p)/(\delta + 1) \bigr) = n \bigl( 1 - \tfrac{\delta}{\delta + 1} (\delta + 1)^{-1/\delta} \bigr)$。
3. 对于$\delta = 3$，这是$n (1 - 0.75 \cdot 4^{-1/3}) \approx 0.528 n$，而@eq:altr-dominating给出的是$0.597 n$。
:::

::: solution exr:altr-crossing-best-p
设 $g(p) = m/p^2 - 3n/p^3$。则 $g'(p) = -2m/p^3 + 9n/p^4$，它在 $p = 9n/(2m)$处为零。当$m \ge 9n/2$时，这个$p$至多为1。
$$ g(p) = \frac{4 m^3}{81 n^2} - \frac{3n \cdot 8 m^3}{729 n^3} = \frac{36 m^3 - 24 m^3}{729 n^2} = \frac{4 m^3}{243 n^2} . $$
常数$4/243 \approx 1/60.75$略大于$1/64$，但需要将$m \ge 4n$替换为$m \ge 4.5 n$。
:::

::: hint exr:altr-unit-circles
1. 移除最多有两个点在$P$上的圆。它们至多贡献$2 \lvert C \rvert$个交点。在其余每个圆上，用弧连接相邻的点，因此一个有$k$个点的圆产生$k$条边。任意两点至多位于两个单位圆上，因此每对点至多被连接两次。保留每对点中的其中一条边：至少一半的边得以保留，并形成一个图。两个圆至多相交两次，且多个弧可能经过同一点，因此计数弧对而非点对。一对交叉的边位于两个不同的圆上，且每对圆至多产生2个弧对交叉。因此该画法至多有$2 \binom{\lvert C \rvert}{2} \le \lvert C \rvert^2$对交叉边。该画法不必是良图，但根据@def:altr-crossing-number后引用的事实，$\operatorname{cr}(G)$不超过这个数值。如同@thm:altr-szemeredi-trotter的证明一样应用交叉引理。
2. 取$C$为以$P$中各点为圆心的$n$个单位圆。距离为1的一对点产生两次相交，因此相交次数至多为$I(P, C)/2 \le c'' n^{4/3}$。
:::

::: hint exr:altr-r4k
设$p = n^{-1/2}$。$K_4$的副本个数的均值至多为$n^4 p^6 / 24 = n/24$。由$a = \lceil 4 n^{1/2} \ln n \rceil + 1$可得$p (a - 1)/2 \ge 2 \ln n$，因此大小为$a$的独立集的平均个数至多为$n^{-a}$。从每个$K_4$副本和每个大小为$a$的独立集中各删去一个顶点：剩下的顶点数超过$n/2$，因此$R(4, a) > n/2$。再像@prop:altr-r3k的证明中那样翻转$a \approx 4 n^{1/2} \ln n$，得到$n \ge c (k / \ln k)^2$。
:::

::: hint exr:altr-ajtai-averaging
设$N = \binom{n}{s}$。一个顶点属于$\binom{n - 1}{s - 1}$个集合，一条边属于$\binom{n - 2}{s - 2}$个集合，一个交叉属于$\binom{n - 4}{s - 4}$个集合，因为它的四个端点互不相同。因此求平均可得
$$ \operatorname{cr}(G) \frac{s^{\underline{4}}}{n^{\underline{4}}} \ge m \frac{s^{\underline{2}}}{n^{\underline{2}}} - 3s . $$
在$m \ge 8n$时，取接近$8 n^2 / m$的$s$，它介于4和$n$之间，并使用$s^{\underline{4}} / n^{\underline{4}} \le (s/n)^4$和$s^{\underline{2}} / n^{\underline{2}} \ge \bigl( (s - 1)/n \bigr)^2$。情形$4n \le m < 8n$可由$\operatorname{cr}(G) \ge m - 3n$推出，因为此时$m - 3n \ge m/4 \ge m^3 / (256 n^2)$。
:::

::: hint exr:altr-distinct-distances
删去点数至多为2的圆，这些圆在$n(n - 1)$个相交中至多损失$2nt$个。在每个其余圆上连接相邻的点。一对点$u, v$只有当连接它们的弧所在圆的圆心位于$u v$的垂直平分线上时，才由一段弧连接。如果这对点被连接超过$k$次，那么这条垂直平分线上有超过$k$个圆心。用@exr:altr-rich-lines来限制含多个圆心的垂直平分线的数量，并删去重数高的边。剩下的图是一个重数至多为$k$、至少有$c n^2$条边的图。每对圆至多相交两次，因此像@exr:altr-unit-circles中那样数弧对，该画法至多有$2 \binom{nt}{2} \le (nt)^2$对交叉边，且$\operatorname{cr}$不超过这个数。关于重数至多为$k$的多重图的交叉引理指出，当$m \ge 4kn$时，$\operatorname{cr} \ge m^3 / (64 k n^2)$。这里，$n$较大时成立$m \ge c n^2 \ge 4kn$，因为$k$远小于$n$。由此得到$n^4 / k \le c \, n^2 t^2$，所以$t \ge c \, n / \sqrt{k}$。取接近$n^{2/5}$的$k$，就得到$t \ge c \, n^{4/5}$。
:::

::: solution exr:altr-dominating-compute
使用生成器`rand.NewPCG(2026, 2)`，并对每个$q$各用一个图，程序给出以下大小。

| $q$ | $\delta$ | 上界 | 随机方法，20次的平均值 | 贪心方法 |
| --- | --- | --- | --- | --- |
| 0.02 | 2 | 279.8 | 161.8 | 67 |
| 0.05 | 10 | 123.6 | 90.2 | 33 |
| 0.10 | 25 | 65.5 | 53.0 | 20 |
| 0.20 | 58 | 34.4 | 27.9 | 11 |

随机方法的均值始终低于上界，正如证明中所说。贪心方法得到的集合要小得多。上界只依赖于$\delta$，而随机图只有少数顶点度数低，多数顶点度数较高，因此该上界对它而言是宽松的。@fig:altr-dominating-greedy展示了同样的比较。
:::

::: solution exr:altr-lean-complement
在 Mathlib 中，`G.IsIndepSet s`指出，`s`的每两个不同的顶点在`G`中不相邻，且当`u ≠ v`成立而`G.Adj u v`不成立时，`Gᶜ.Adj u v`成立。因此，这两个性质对每一对顶点而言实质相同。引理`SimpleGraph.isClique_compl`表述了这一点，第二个证明展开定义。

```lean
import Mathlib.Combinatorics.SimpleGraph.Clique

open SimpleGraph

variable {V : Type*} (G : SimpleGraph V) (s : Set V)

/-- An independent set of `G` is a clique of the complement `Gᶜ`, and back. -/
example : G.IsIndepSet s ↔ Gᶜ.IsClique s :=
  (isClique_compl G).symm

/-- The same fact, from the definitions. -/
example (h : G.IsIndepSet s) : Gᶜ.IsClique s := by
  intro u hu v hv huv
  exact ⟨huv, h hu hv huv⟩
```

该代码已用 Lean 4.36.0 和 Mathlib 检查。由@thm:altr-independent可知，$G$有一个至少含$n/(2d)$个顶点的独立集，而由这一事实可知，它是$\overline{G}$中的一个团。
:::
