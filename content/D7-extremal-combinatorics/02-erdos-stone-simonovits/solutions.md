---
title: 答案与解法
---

## 自我检测

::: answer chk:esst-opening
1. 它有$3t$个顶点，$3t^2$条边和$t^3$个三角形。
2. 不对。正八面体使用了7个顶点中的6个。移除任意一个顶点后，四边形的至少两条边仍然缺失，且它们共用一个顶点。因此，其余6个顶点中不包含正八面体（由@ex:esst-six可知）。
3. 第一步：比$\lfloor n^2/4 \rfloor$多一条边时，三角形的数量可能少至$\lfloor n/2 \rfloor$个，例如向$T_2(n)$添加一条边时就是如此。这些三元组不属于$\binom{n}{3}$个三元组中的正部分。
:::

::: answer chk:esst-density
1. 由@eq:esst-average，$\operatorname{ex}(8, \mathcal{H}) \le 8 \cdot 20/5 = 32$。由@prop:esst-density-exists，$\pi(\mathcal{H}) \le 20/35 = 4/7$。
2. 一个$m$-集若满足$m < v$，就不包含$\mathcal{H}$的副本。于是$\operatorname{ex}(m, \mathcal{H}) = \binom{m}{k}$，也就不存在能给出该副本的丰富集。
3. 一个副本由$v(H)$个顶点的像给出，因此最多有$n^{v(H)}$个副本。这适用于每一个有$n$个顶点且具有$c = 1$的图。因此，超饱和性给出了最大的可能阶数。
:::

::: answer chk:esst-partite
1. 它有$4^3 = 64$条边。密度是$64/\binom{12}{3} = 64/220 = 16/55 \approx 0.291$。
2. 如果$S$与$T$成对，那么对每个$x \in T$，$S \cup \{x\}$都是一个有$k$个顶点的边。所以$x \notin S$。
3. 超图$K^{(k)}(1)$只有一条边，这条边有$k$个类，每个类含一个顶点。
:::

::: answer chk:esst-blowup
1. 它有$4 \cdot 3 = 12$个顶点和$2 \cdot 3^3 = 54$条边。
2. 在最后一步。类$W_i$接替了$\mathcal{H}$中顶点$i$的位置，因此每种颜色必须恰好属于一个类。否则，$\mathcal{H}$的某个顶点可能完全没有所属的类。
3. 对角线与两个面边构成一个三角形，所以 $\chi(H) \ge 3$。立方体是二部图。给对角线的一个端点涂第三种颜色。所以 $\chi(H) = 3$ 和 $\pi(H) = \frac{1}{2}$。
:::

::: answer chk:esst-logarithm
1. 在新类的步骤中，顶点$u_i$与每个满足$j \in I$的$R_j$中的每个顶点相邻。因此，它与$K_{s-1}(a)$的副本中所有顶点相邻，我们不需要由来自不同$R_j$的顶点构成的团。
2. 索引集合的数目大约为$2^{2 \log n} = n^{2 \log 2} > n$。那么在$L$中，集合的数目多于顶点数，并且可能没有哪个集合$I$出现超过一次。
3. 对于$\varepsilon \ge \frac{1}{r}$，条件要求至少$\frac{n^2}{2}$条边，这多于$\binom{n}{2}$。没有图能有这么多条边。
:::

::: answer chk:esst-second-term
1. 两个中间顶点之间的边。第一条路径的两端、第二条路径的两端以及两个中间顶点构成三对不相邻的顶点对。
2. 它给出$36 + 7 + 3 = 46$。
3. 该定理指出，对大的$n$，$\frac{n^2}{4} + \varepsilon n^2$条边已足够。由于$n^{3/2} = n^{-1/2} \cdot n^2$，当$n$充分大时，额外项小于$\varepsilon n^2$。
:::

::: answer chk:esst-tetrahedron
1. $V_2$之后的类为$V_0$。因此，两个顶点在$V_2$中、一个顶点在$V_0$中的三元组是边，即$xyz$和$xyw$。三元组$xzw$和$yzw$不是边。
2. 当每个集合$A \cup \{v\}$（含一条边$A$和一个顶点$v \notin A$）恰好含一个不是边的三元组时。因此，每个含一条边的4顶点集合恰好有3条边。
3. 对于$(3, 3, 1)$来说是$9 + 3 \cdot 3 + 3 \cdot 1 + 0 = 21$。对于$(3, 2, 2)$来说是$12 + 3 \cdot 2 + 1 \cdot 2 + 1 \cdot 3 = 23$。
:::

::: answer chk:esst-jumps
1. 它是从 0 到 $\frac{5!}{5^5} = \frac{120}{3125} = 0.0384$的开区间。
2. 否，对于$0.09$：由@prop:esst-jump-zero可知，0 对$k = 4$是一个跳跃值，其中$c = \frac{3}{32} = 0.09375$，而@prop:esst-jump-gap排除了 0 与$c$之间的所有 Turán 密度。$0.1$高于$\frac{3}{32}$，本节的结果不能决定这个问题。
3. 于是该定义对每个$\alpha$成立。由@eq:esst-mean，某个含$m$个顶点的集合密度至少为$\alpha + \varepsilon > \alpha$。边数是整数，所以该密度是有限多个大于$\alpha$的数之一。其中最小的一个给出了这一$m$的一个$c$。
:::

::: answer chk:esst-computing
1. 这条链是 $2$, $\lfloor \frac{4 \cdot 2}{2} \rfloor = 4$, $\lfloor \frac{5 \cdot 4}{3} \rfloor = 6$, $\lfloor \frac{6 \cdot 6}{4} \rfloor = 9$, $\lfloor \frac{7 \cdot 9}{5} \rfloor = 12$。这些是 $\lfloor n^2/4 \rfloor$，因此这条链证明了曼特尔定理对这些 $n$ 成立。
2. $\mathcal{H}$在超图中的副本，是完全超图中不缺任何边的副本。
3. 一个副本由它的三组对边确定，因此共有$5 \cdot 3 \cdot 1 = 15$个副本。由@ex:esst-six可知，最小的缺失边集含$\tau = 15 - 13 = 2$条边。
:::

## 练习题

::: solution exr:esst-three-densities
彼得森图的色数是3：它包含一个5圈，并且外层5圈与内层5圈共有一种用3种颜色的合法着色。例如，按顺序把外层顶点着色为$1, 2, 1, 2, 3$，把内层相同位置的顶点着色为$2, 1, 3, 3, 2$。位置$i$的内层顶点与位置$i + 2$和$i - 2$相邻，五条内层边连接的颜色为$2,3$、$1,3$、$3,2$、$3,2$和$2,1$。因此它的Turán密度是$\frac{1}{2}$。立方体是二部图，所以它的Turán密度是0。图$K_7$的Turán密度是$1 - \frac{1}{6} = \frac{5}{6}$。

对每个$\varepsilon > 0$和所有充分大的$n$，凡是有$n$个顶点、密度至少为$\frac{1}{2} + \varepsilon$、$\varepsilon$或$\frac{5}{6} + \varepsilon$的图，都包含彼得森图、立方图或$K_7$。
:::

::: solution exr:esst-five
1. 一个三元组恰好包含在五个四顶点组中的两个组里。每个五组都需要一个缺失的三元组。若最多缺失两个三元组，则最多只能得到四个组，因此至少缺失三个三元组。
2. 把一个三元组换成其余两个顶点组成的二元组，把一组四个顶点换成位于这组之外的另一个顶点。三元组包含在这组四个顶点里，当且仅当这组四个顶点之外的顶点属于这个二元组。所以我们寻找覆盖全部5个顶点的3个二元组。5个顶点上不含孤立顶点的3条边组成一个3个顶点的路径和一条单独的边。确实，5个顶点、3条边的图至少有2个连通分量，若不含孤立顶点，各分量的大小只能是2和3。在重新命名后，这样的图只有一种，总共有$\binom{5}{2} \cdot 3 = 30$个。
:::

::: solution exr:esst-turan-ten
这个数是$4 \cdot 3 \cdot 3 + \binom{4}{2} \cdot 3 + \binom{3}{2} \cdot 3 + \binom{3}{2} \cdot 4 = 36 + 18 + 9 + 12 = 75$。密度是$75/120 = 0.625$。商$\operatorname{ex}(n, K_4^{(3)})/\binom{n}{3}$从上方趋近其极限（@pit:esst-below-limit）。所以有限$n$的值至少为$\pi(K_4^{(3)}) \ge \frac{5}{9}$，而该猜想说的是极限。
:::

::: solution exr:esst-partite-density
密度是$a^3/\binom{3a}{3}$。它等于$1$，$\frac{8}{20} = 0.4$，$\frac{27}{84} \approx 0.321$和$\frac{1000}{4060} \approx 0.246$。由于$\binom{3a}{3} = \frac{27}{6} a^3 + O(a^2)$，极限是$\frac{6}{27} = \frac{2}{9}$。

由@cor:esst-partite-zero，$K^{(3)}(a)$的Turán密度为0。这两个数回答不同的问题。第一个是超图本身的密度。第二个是一个大的宿主图在必然包含这个固定超图的副本之前所需的密度。
:::

::: solution exr:esst-c4-quotient
1. 商分别是$\frac{4}{6} \approx 0.667$、$\frac{6}{10} = 0.6$、$\frac{7}{15} \approx 0.467$、$\frac{9}{21} \approx 0.429$和$\frac{11}{28} \approx 0.393$。它们逐渐减小。
2. 这个界限是 $\lfloor \frac{(n+1) \operatorname{ex}(n, C_4)}{n - 1} \rfloor$。从 $n = 4$得：$\lfloor 20/3 \rfloor = 6$，此条件成立。从 $n = 5$得：$\lfloor 36/4 \rfloor = 9$，实际值为 7。从 $n = 6$得：$\lfloor 49/5 \rfloor = 9$，此条件成立。从 $n = 7$得：$\lfloor 72/6 \rfloor = 12$，实际值为 11。
3. $\operatorname{ex}(9, C_4) \le \lfloor 99/7 \rfloor = 14$，以及 $\pi(C_4) \le \frac{11}{28}$。真正的图的塔尔密度是 0，因为 $C_4$ 是二部图。只看一个小情形的平均值，是看不出这一点的。
:::

::: solution exr:esst-bipartite
1. 设$H$的边为$X$和$Y$，且设$t = \max(\lvert X \rvert, \lvert Y \rvert, 1)$。则$H$包含于$K_{t,t}$。由@thm:tur-kst知，不含$K_{t,t}$的图至多有$\frac{1}{2} (t-1)^{1/t} n^{2 - 1/t} + \frac{1}{2}(t-1) n$条边。除以$n^2$后趋于0。因此对所有$n \ge n_0$，它小于$\delta$，且具有$\delta n^2$条边的图包含$K_{t,t}$和$H$。
2. 6阶循环包含在$K_{3,3}$中。对于 $t = 3$，把上界除以$n^2$得到$\frac{1}{2} \cdot 2^{1/3} n^{-1/3} + \frac{1}{n}$。这个值随$n$增大而减小。对于$n = 300$，有$n^{1/3} > 6.69$，因为 $6.69^3 < 299.5$，所以它小于$0.63/6.69 + 0.0034 < 0.0976 < \frac{1}{10}$。
:::

::: solution exr:esst-delta-triangle
1. 需要$\lfloor m^2/4 \rfloor \le 0.55 \binom{m}{2}$。对于 $m = 3, \dots, 10$，左边依次是$2, 4, 6, 9, 12, 16, 20, 25$，右边依次是$1.65, 3.3, 5.5, 8.25, 11.55, 15.4, 19.8, 24.75$。所以条件不成立。对于$m = 11$，它是$30 \le 30.25$。所以$m = 11$。
2. 至少有$\frac{\varepsilon}{2} = \frac{1}{20}$个11元集是丰富的，并且每个这样的11元集都包含一个三角形。一个三角形位于$\binom{n-3}{8}$个11元集中。所以三角形的个数至少为$\frac{1}{20} \binom{n}{11}/\binom{n-3}{8} = \frac{1}{20} \binom{n}{3}/\binom{11}{3} = \binom{n}{3}/3300$。
3. 边的数量是$e \ge \frac{3}{10} n(n-1)$。界限$\frac{e(4e - n^2)}{3n}$随着$e$对于$e \ge n^2/4$而增长，并且这里对$n \ge 6$成立。因此至少有
$$ \frac{\frac{3}{10} n (n-1) \cdot \left( \frac{6}{5} n(n-1) - n^2 \right)}{3n} = \frac{n(n-1)(n-6)}{50} = \frac{3}{25} \cdot \frac{n-6}{n-2} \binom{n}{3} $$
个三角形。对于较大的 $n$，这个数约为第2部分中上界的 396 倍。
:::

::: solution exr:esst-finite-family
1. 一个不含$\mathcal{F}$的图是$H$-自由的，对每个$H \in \mathcal{F}$。因此，对每个$H$有$\pi(\mathcal{F}) \le \pi(H)$。对于另一个不等式，令$r + 1 \ge 2$为$\mathcal{F}$中最小的色数。Turán图$T_r(n)$不含$\mathcal{F}$的任何成员。所以$\pi(\mathcal{F}) \ge 1 - \frac{1}{r}$，且这是最小的$\pi(H)$，由@eq:esst-chromatic得出。
2. 是的，色数是正整数，因此在无限族中也存在最小的一个，证明方法相同。
3. 不等式$\pi(\mathcal{F}) \le \min \pi(H)$对每个 $k$ 都成立。第二部分用到图序列$T_r(n)$：它不含任何成员，并且同时具有最大的密度。对于$k \ge 3$，单个成员的良好宿主可以是不同的超图。
:::

::: solution exr:esst-unequal-parts
设 $\beta < 1$，并选取 $\eta$，使其满足 $0 < \eta < 1 - \beta$ 和 $\eta \le \frac{1}{3}$。由 @thm:esst-supersaturation 可知，该图至少包含 $\alpha n^{r+1}$ 个团，每个团有 $r + 1$ 个顶点，其中 $0 < \alpha \le 1$ 依赖于 $r$ 和 $\varepsilon$。令 $\mathcal{M}$ 为这些团的集合，并在 @lem:esst-covered 的证明中进行归纳步骤，使用 $s = r + 1$ 和 $c' \le \eta$。

证明给出了不相交的完全子图 $R_j$，包含 $r$ 个顶点，对应于 $j \in I$，其中包含 $\lvert I \rvert = a \ge \frac{\alpha}{4} c' \log n$，从而构成一个 $K_r(a)$ 的副本。它还给出了一组顶点 $W$，使得对每个 $v \in W$ 和 $j \in I$，$R_j \cup \{v\}$ 是一个完全子图。因此，每个 $v \in W$ 都在 $R_j$ 之外，并且与这些顶点都相邻。这样的索引集合至多有 $2^m \le 2 n^{c' \log 2} \le 2 n^{\eta}$ 个，所以
$$ \lvert W \rvert \ge \frac{\alpha n/4}{2 n^{\eta}} = \frac{\alpha}{8} n^{1 - \eta} \ge n^{\beta} $$
成立，只要$n$足够大。$K_r(a)$的$r$个类和集合$W$就是各个部分。对于 $\beta = \frac{1}{2}$，可以取$\eta = \frac{1}{3}$，就像在@eq:esst-last-part中那样。我们没有说$W$内部没有边，而且也不需要这样。
:::

::: solution exr:esst-inside-edges
1. 设$G$包含一个正八面体，顶点集为$X$。若$\lvert X \cap A \rvert \ge 4$，则$G_A$包含$C_4$，如同@thm:esst-octahedron的证明所示。对于$B$也成立。在最后一种情形下，$\lvert X \cap A \rvert = \lvert X \cap B \rvert = 3$。在正八面体的三个顶点中，至多有一对不相邻。因此，每组都包含一条3个顶点的路径。现在设$G_A$包含一个4圈$x y x' z$，且$b, b' \in B$。配对$\{x, x'\}$、$\{y, z\}$和$\{b, b'\}$是正八面体的对径顶点对。若两个图都包含一条3个顶点的路径，则使用@pit:esst-both-parts。
2. 各部分的顶点数至少有4个。根据第1部分，这两部分中的4条边要么是同一部分内的4圈，要么是每部分各有一条3个顶点的路径。
:::

::: solution exr:esst-decaen-five
1. 设$Q$为一个副本，并设$v \notin Q$。五个顶点$Q \cup \{v\}$不构成$K_5^{(3)}$，所以存在三元组$\{v, x, y\}$，其中$x, y \in Q$，而它不是一条边。$Q \cup \{v\}$中的四顶点集合里，有两个包含这个三元组。这两个集合不是副本，而且每个都与$Q$有3个公共顶点。不同的$v$对应不同的集合$Q'$。所以至少有$2 (n - 4) q$对。对于边$T$，设$c(T)$为包含$T$的$K_4^{(3)}$的副本数。则$\sum_T c(T) = 4q$。一对的公共三元组$T = Q \cap Q'$是一条边，且有$n - 3$个四顶点集合包含它。所以这对的数量是
$$ \sum_T c(T) (n - 3 - c(T)) \le 4 (n - 3) q - \frac{16 q^2}{e} . $$
若$q > 0$，将它除以$q$得到$\frac{16 q}{e} \le 4(n - 3) - 2(n - 4) = 2(n - 2)$。
2. 考虑由边 $A$ 和顶点 $v \notin A$ 组成的配对，这样的配对共有 $(n - 3) e$ 个。其中$4q$个配对里的$A \cup \{v\}$是$K_4^{(3)}$的副本。其余每个配对都给出三元组$B$，它不是边，正如在@thm:esst-decaen的证明中那样。
3. 利用那个证明中对$\lvert P \rvert$的上界，
$$ (n - 3) e - \frac{n - 2}{2} e \le (n - 3) e - 4q \le 3(n-2) e - \frac{9 e^2}{\binom{n}{2}} . $$
所以$9e \le \left( 3(n - 2) - (n - 3) + \frac{n-2}{2} \right) \binom{n}{2} = \frac{5n - 8}{2} \binom{n}{2}$。由于$\binom{n}{2} = \frac{3}{n-2} \binom{n}{3}$，得到$e \le \frac{5n - 8}{6(n - 2)} \binom{n}{3}$，并且$1 - \frac{n-4}{6(n-2)} = \frac{5n - 8}{6(n-2)}$。该因式趋于$\frac{5}{6}$。
:::

::: solution exr:esst-linear
1. 每条边包含3个点对，且没有任何点对被重复计算。所以 $3 e(\mathcal{G}) \le \binom{n}{2}$。在芬诺平面中，任意两个点恰好位于一条线上，因此等式成立：$7 = \frac{7 \cdot 6}{6}$。
2. 由@cor:esst-jump可知，只需证明费诺平面不是3部图。假设$V_1$是三个类之一，使得每条直线包含每个类中的一个点。每个点在3条直线上，且每条直线恰好包含$V_1$中的一个点。因此直线的总数为$3 \lvert V_1 \rvert$。但7不能被3整除。所以Turán密度至少为$\frac{2}{9}$。$\mathcal{H}$中少量边并不使$\pi(\mathcal{H})$变小。关键在于如何将$\mathcal{H}$进行划分。
:::

::: solution exr:esst-search-six
该程序寻找满足所有15组四顶点的最小三元组集合。四顶点或五顶点的三元组组合均无效，六顶点的组合有效，因此$\operatorname{ex}(6, K_4^{(3)}) = 20 - 6 = 14$。在$\binom{20}{6} = 38\,760$组六顶点的三元组组合中，恰好有30组有效。其中一组是
$$ 012, \; 123, \; 034, \; 035, \; 145, \; 245 . $$
对所有 720 种顶点排列逐一作用，找出全部 30 组，因此在重新命名后只有一个解。它是 Turán 构造中缺失的三元组集合，各个类为$\{0, 3\}$、$\{1, 2\}$、$\{4, 5\}$。数目相符：三个大小为 2 的类构成的构造有$3 \cdot 2^3 = 24$种对称性，而$720/24 = 30$。
:::

::: solution exr:esst-lean-density
第1部分：对$H$作正常的 3 着色，得到一个完全三分图，每部分有$\lvert V(H) \rvert$个顶点。Mathlib 中的定理$r = 2$得到这个图。第2部分：Turán 图`turanGraph n 2`有一个正常的 2 着色，所以它不含$H$。所以$\operatorname{ex}(n, H) \ge \lfloor n^2/4 \rfloor$，而它对于 $n \ge 3$ 至少是$\frac{1}{2} \binom{n}{2}$，因此极限至少为$\frac{1}{2}$。

```lean
import Mathlib.Combinatorics.SimpleGraph.Coloring.Constructions
import Mathlib.Combinatorics.SimpleGraph.Extremal.ErdosStoneSimonovits
import Mathlib.Combinatorics.SimpleGraph.Extremal.Turan
import Mathlib.Combinatorics.SimpleGraph.Extremal.TuranDensity

open Filter Finset SimpleGraph

variable {W : Type*} [Fintype W] {H : SimpleGraph W}

/-- A large smallest degree gives a copy of a graph with a proper 3-coloring. -/
example (hH : H.Colorable 3) {ε : ℝ} (hε : 0 < ε) :
    ∀ᶠ n in atTop, ∀ {G : SimpleGraph (Fin n)} [DecidableRel G.Adj],
      G.minDegree ≥ (1 / 2 + ε) * n → H ⊑ G := by
  obtain ⟨C⟩ := hH
  have hC : H ⊑ completeEquipartiteGraph 3 (Fintype.card W) :=
    isContained_completeEquipartiteGraph_of_colorable C _ fun _ ↦ Fintype.card_subtype_le _
  filter_upwards [eventually_completeEquipartiteGraph_isContained_of_minDegree hε 2
    (Fintype.card W)] with n hn G _ hG
  refine hC.trans (hn ?_)
  norm_num at hG ⊢
  linarith

/-- Without a proper 2-coloring the density is at least 1/2. -/
example (hH : ¬ H.Colorable 2) : 1 / 2 ≤ turanDensity H := by
  refine ge_of_tendsto (tendsto_turanDensity H) ?_
  filter_upwards [eventually_ge_atTop 3] with n hn
  have hfree : H.Free (turanGraph n 2) := fun h ↦
    hH ((Colorable.turanGraph n 2).of_hom h.some.toHom)
  have hle : turanNumber n 2 ≤ extremalNumber n H := by
    simpa using card_edgeFinset_le_extremalNumber hfree
  rw [turanNumber_two] at hle
  have h4 : n ^ 2 ≤ 4 * extremalNumber n H + 3 := by lia
  have h4' : (n : ℝ) ^ 2 ≤ 4 * extremalNumber n H + 3 := by exact_mod_cast h4
  have hn' : (3 : ℝ) ≤ n := by exact_mod_cast hn
  rw [Nat.cast_choose_two, le_div_iff₀ (by nlinarith)]
  linarith
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。

在第3部分中，设$0 < \varepsilon \le \frac{1}{2}$和$\gamma = \frac{1}{2} + \frac{\varepsilon}{4}$。只要剩下的$j$顶点图中还有顶点度数小于$\gamma j$，就删去该顶点。设过程停止时的顶点数为$n'$；若所有顶点都被删去，则$n' = 0$。我们删去的边至多有$\gamma \sum_{j \le n} j = \gamma \binom{n+1}{2} = \gamma \binom{n}{2} + \gamma n$条，剩下的边至多有$\frac{n'^2}{2}$条。所以
$$ \frac{n'^2}{2} \ge \left( \frac{1}{2} + \varepsilon - \gamma \right) \binom{n}{2} - \gamma n = \frac{3 \varepsilon}{4} \binom{n}{2} - \gamma n \ge \frac{\varepsilon}{8} n^2 $$
对很大的$n$，由于$\frac{3\varepsilon}{8} > \frac{\varepsilon}{8}$，有$n' \ge \frac{\sqrt{\varepsilon}}{2} n$。剩下的图最小度至少为$\gamma n'$，且$n'$随$n$趋于无穷大。由第1部分（取$\frac{\varepsilon}{4}$），当$n$足够大时，它包含$H$。所以对每个这样的$\varepsilon$都有$\pi(H) \le \frac{1}{2} + \varepsilon$，再结合第2部分得到$\pi(H) = \frac{1}{2}$。
:::

::: solution exr:esst-random-partite
设 $N = \binom{n}{k}$。以概率 $p = a \, n^{-\beta}$独立地取每一条 $N$ 种可能的边，其中 $a = (2 k^k)^{-1/(t^k - 1)} < 1$。令 $X$ 表示边的数量，$Y$ 表示 $K^{(k)}(t)$ 的复制数量。至多有 $n^{kt}$ 种可能的复制，每种复制包含 $t^k$ 条边。由于 $\beta (t^k - 1) = k(t-1)$，
$$ \mathbb{E}[Y] \le n^{kt} p^{t^k} = p \cdot n^{kt} a^{t^k - 1} n^{-k(t-1)} = \frac{p \, n^k}{2 k^k} \le \frac{pN}{2} = \frac{\mathbb{E}[X]}{2} , $$
因为 $N \ge (n/k)^k$ 对于 $n \ge k$。所以存在一个结果具有 $X - Y \ge \frac{pN}{2}$。从每个副本中移除一条边。结果不包含 $K^{(k)}(t)$，且它至少有
$$ \frac{pN}{2} \ge \frac{a}{2 k^k} \, n^{k - \beta} $$
边。所以$c = \frac{a}{2 k^k}$成立。对于$k = 3$和$t = 2$，我们有$\beta = \frac{3}{7}$，其指数是$\frac{18}{7} \approx 2.571$。@thm:esst-erdos-partite中的指数是$2.75$。
:::

::: solution exr:esst-minus-edge
1. 不含$\infty$的集合是$\{0, \dots, 4\}$去掉一个数$j$。每个数出现在5个三元组$\{i, i+1, i+3\}$中的3个里，所以其中2个不含$j$。含$\infty$的集合有三个数。在模5意义下，它们要么是$\{0, 1, 2\}$，要么是$\{0, 1, 3\}$。第一种情况下，有两对相邻的数，即$01$和$12$，且$012$不是三元组$\{i, i+1, i+3\}$之一。第二种情况下，有一对相邻的数，即$01$，且$013$是其中一个三元组。所以两个集合都恰好包含2个三元组。
2. 我们对$j$进行归纳。当$j = 0$时，只有一个顶点。当$j \ge 1$时，取4个顶点。若它们分布在4个类中，则由第1部分，含2条边。若恰有两个顶点在同一类，其余两个分别在另外两个类中，则每条边必须用到这同一类中的两个顶点，所以至多有2条边。若各类的顶点数为$2 + 2$，则没有边。若为$3 + 1$，则只有某一类内的三元组能成为边。若4个顶点都在同一类中，则用归纳假设。所以任意4个顶点都不含3条边。
3. 设$f_j$为$n = 6^j$个顶点上的边数。则$f_0 = 0$，且$f_j = 10 \cdot 6^{3(j-1)} + 6 f_{j-1}$。设$g_j = f_j/6^{3j}$。则$g_j = \frac{10}{216} + \frac{g_{j-1}}{36}$，所以$g_j$趋向于方程$g = \frac{10}{216} + \frac{g}{36}$的解$g$。该解为$g = \frac{10}{216} \cdot \frac{36}{35} = \frac{1}{21}$。密度趋向于$6g = \frac{2}{7}$。最初的几个值：当$n = 6$时，7140个三元组中有10个；当$n = 36$时，有2220个。该构造归功于Frankl和Füredi [@franklfuredi1984]。
:::

::: solution exr:esst-graph-jumps
1. 设$r \ge 1$为满足$1 - \frac{1}{r} \le \alpha < 1 - \frac{1}{r+1}$的整数，并设$c = 1 - \frac{1}{r+1} - \alpha > 0$。设$\varepsilon > 0$，且$m \ge 2$。一个有$n$个顶点、密度至少为$\alpha + \varepsilon$的图，当$n$足够大时，至少有$(1 - \frac{1}{r} + \varepsilon) \binom{n}{2} \ge (1 - \frac{1}{r} + \frac{\varepsilon}{2}) \frac{n^2}{2}$条边。由@thm:esst-erdos-stone，它包含$K_{r+1}(m)$，而该图包含$T_{r+1}(m)$。$T_{r+1}(m)$的$m$个顶点至少张成$t_{r+1}(m) = \operatorname{ex}(m, K_{r+2})$条边。由@prop:esst-density-exists，这至少是$\pi(K_{r+2}) \binom{m}{2} = (1 - \frac{1}{r+1}) \binom{m}{2}$。因此这些顶点上的密度至少为$\alpha + c$。
2. 设$H \in \mathcal{F}$有$v$个顶点。则$\pi(\mathcal{F}) \le \pi(H) \le \pi(K_v) = 1 - \frac{1}{v-1} < 1$。所以存在一个$r \ge 1$，满足$1 - \frac{1}{r} \le \pi(\mathcal{F}) < 1 - \frac{1}{r+1}$。由第1部分，$\alpha = 1 - \frac{1}{r}$是一个跳跃点，其跳跃值$c = \frac{1}{r} - \frac{1}{r+1}$。由@prop:esst-jump-gap，密度不在$\alpha$与$\alpha + c$之间。所以它是$1 - \frac{1}{r}$。
:::

::: solution exr:esst-larger-tripartite
1. 假设$G$包含$K_3(t)$，且这些类属于$X_1, X_2, X_3$。在$B$中，这些类的顶点在$B$中至多有一个邻接点。若这三个类的所有顶点都位于$B$，则其中一个类会有两个邻接点在$B$，这是不可能的。因此，其中一个类，比如$X_3$，位于$A$。若仅有一个类在$X_1$和$X_2$中与$B$相交，则另一个类位于$A$。结合$X_3$，它构成一个$K_{t,t}$在$A$中，产生矛盾。若两者都与$B$相交，则每个类在$B$中恰好有一个顶点，因为$X_1$在$B$中有两个顶点将作为$X_2$在$B$中的某个顶点的邻居。因此，$X_1 \cup X_2$在$A$中有$2t - 2 \ge t$个顶点，且它们都与$t$个$X_3$的顶点相邻。再次得到$A$包含$K_{t,t}$。若两个类都不与$B$相交的情况也相同。
2. 设$\lvert A \rvert = \lceil n/2 \rceil$，且$\lvert B \rvert = \lfloor n/2 \rfloor$。当$k = 2$时，@exr:esst-random-partite给出$\beta = \frac{2(t-1)}{t^2 - 1} = \frac{2}{t+1}$。所以存在一个有$A$个顶点的无$K_{t,t}$图，至少有$c' (n/2)^{2 - 2/(t+1)}$条边。与空匹配作连接后，至少有
$$ \left\lfloor \frac{n^2}{4} \right\rfloor + c' \left( \frac{n}{2} \right)^{2 - 2/(t+1)} \ge \frac{n^2}{4} - \frac{1}{4} + c' \left( \frac{n}{2} \right)^{2 - 2/(t+1)} $$
条边。指数为正，所以当$n$足够大时，这至少是$\frac{n^2}{4} + c \, n^{2 - 2/(t+1)}$，其中$c = c'/8$。
:::

::: solution exr:esst-second-construction
1. 所有和$x + y$都是负的。所以所有箭头都从$V_i$指向$V_{i+1}$。三个顶点分属三个部时，其箭头构成一个有向圈，每个顶点各发出一条箭头。$V_i$中有两个顶点、$V_{i+1}$中有一个顶点时，两条箭头来自不同的顶点。$V_i$中有两个顶点、$V_{i-1}$中有一个顶点时，两条箭头来自同一个顶点，所以它们不是一条边。三个顶点在同一部中没有箭头。这就是Turán构造。
2. 设$Q$为四个顶点，且四个三元组都是边。没有三个顶点在同一部。假设$u, u'$在同一个部，$v$和$w$分别在另外两个部。三元组$\{u, v, w\}$有三条箭头，且没有顶点发出其中两条，所以它是圈。对$\{u', v, w\}$同理。由对称性，设$v \to w$。则$w \to u$且$w \to u'$，所以$\{u, u', w\}$不是边，矛盾。因此$Q$对某个$i$有两个顶点$u, u' \in V_i$和两个顶点$w, w' \in V_{i+1}$。共有四条箭头。三元组$\{u, u', w\}$是边，所以$w$至多发出一条箭头。四个顶点都是如此，所以每个顶点恰好发出一条、收到一条。给顶点命名，使$u \to w$。则$w \to u'$，$u' \to w'$且$w' \to u$。设$x, x'$为$u, u'$的数的个数，$y, y'$为$w, w'$的数的个数。从$V_i$到$V_{i+1}$的箭头给出$x + y < 0$和$x' + y' < 0$。其余两条给出$x' + y > 0$和$x + y' > 0$。所以$x + x' + y + y'$既负又正，矛盾。
3. 设$u \in V_i$的数为$x$。它向$V_{i+1}$中满足$x + y < 0$的数$y$的每个顶点都发出一条箭头，也向$V_{i-1}$中满足$x + y > 0$的数$y$的每个顶点都发出一条箭头。两个部有同样的数集$S$，且$x + y \ne 0$。所以$u$恰好发出$m$条箭头。至少有两对箭头的三元组，是三个部的$m^3$个三元组和两个部的$3 \cdot 2 \cdot \binom{m}{2} m$个三元组。这样的三元组不是边，当且仅当它的某个顶点在其中有两条箭头，此时这个顶点是唯一的。所以对$3m$个顶点中的每个都减去$\binom{m}{2}$：
$$ m^3 + 6m \binom{m}{2} - 3m \binom{m}{2} = m^3 + \frac{3}{2} m^2 (m - 1) = \frac{1}{2} (5m^3 - 3m^2) . $$
4. 在每部有$m$个顶点的Turán构造中，同部的两个顶点恰好位于$m$条边中。两个顶点$u \in V_i$和$w \in V_{i+1}$与$V_{i+2}$中的第三个顶点一起位于$m$条边中，与$V_i$中的第三个顶点一起位于$m - 1$条边中，所以共位于$2m - 1$条边中。现在取$V_0$中的顶点$u$和$u'$，它们在新超图中的数分别为$1$和$-2$。$V_1$中数为$y$的顶点，若$1 + y > 0$则向$u$发出箭头，若$-2 + y > 0$则向$u'$发出箭头。第二个条件从不成立，所以$V_1$的所有$m$个顶点都给出边。$V_2$中数为$y$的顶点，若$1 + y < 0$则向$u$发出箭头，若$-2 + y < 0$则向$u'$发出箭头。第二个条件总成立，第一个条件对$y = -2$成立。所以只有数为$y = 1$的那个顶点给出边。对$u, u'$有$m + 1$条边，且当$m \ge 3$时$m < m + 1 < 2m - 1$。所以这两个超图不同构。当$m = 3$时，两者都有54条边。
:::
