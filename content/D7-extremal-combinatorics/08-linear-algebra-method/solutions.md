---
title: 答案与解法
---

## 自测

::: answer chk:ldim-opening
1. 不对。这个含5人的俱乐部包含所有人，所以它和每个含1人的俱乐部都恰好有一个共同成员。
2. 三对夫妻的并集是8个俱乐部。那个单独的人不在其中任何一个里。
3. 它们是各俱乐部的大小。
:::

::: answer chk:ldim-oddtown
1. 在最后一步：与$v_j$相乘得到$c_j (v_j \cdot v_j)$，而它等于$c_j$只是因为$\lvert S_j \rvert$是奇数。
2. 至多$2^{\lfloor 9/2 \rfloor} = 16$，并且16是可以达到的。
3. 这里$A A^{\mathsf T} = 2J + 2I$，有7行。行列式是$2^7 (1 + 2 \cdot \frac72) = 2^{10} = 1024$。这样的集合是存在的：取一个Fano平面中各条线的补集。
:::

::: answer chk:ldim-graham-pollak
1. 我们需要$\bigl( \sum_i x_i \bigr)^2 = 0$。这样，对$i < j$的求和与平方和就有了联系。
2. 至少是9。第一块的大小没有影响。
3. 答案是向量$(1, 1, 0)$。
:::

::: answer chk:ldim-two-distance
1. 界是$\binom52 = 10$，而例子有6个点。
2. 距离$a$和$b$都是正数。
3. 是。这些距离是边长和对角线。
:::

::: answer chk:ldim-intersections
1. 两者都至多给出$n$个集合。在@thm:ldim-ray-chaudhuri-wilson中，$s = 1$。
2. 任意两个成员的公共元素个数必须是偶数，界是$\binom n1 = n$。对同样大小的集合来说，这就是@thm:ldim-oddtown。
3. $x(x - 2) = 2 \binom x2 - \binom x1$.
:::

::: answer chk:ldim-ramsey
1. 大小4、9、14、19能连成一条边。一个团至多有$\binom{125}{4} = 9\,691\,375$个顶点。
2. 出现的大小个数是$p^2 - p$。当$p = 3$时，这个数是6；而$\binom{27}{6} = 296\,010$远大于351。
3. 不对。这样的三元组在$[7]$中有两个点$x, y$。如果它不是一条线，那么经过$x$和$y$的线与它有两个公共元素，而不是一个。
:::

::: answer chk:ldim-borsuk
1. 共有$\binom73 = 35$个半集。如果不允许有一对满足$\lvert A \cap B \rvert = 2$，那么族中的成员至多有$\binom71 = 7$个。
2. 距离最大的向量$x$内积最小，且这个内积是负的。@lem:ldim-half-sets讨论的是内积为0的情况。取平方后，0就成了最小值。
3. $\binom53 / \binom51 = 2$，所以至少需要两种颜色。
:::

::: answer chk:ldim-skew-pairs
1. $a = 2$，$b = 3$，至多缺$\binom52 = 10$条边。所以28条边中至少需要18条。
2. 它给出$D_{ii} \ne 0$，因为那$a + b$行属于不同的元素。
3. 是连通的。它并不是边数最少的：有5个顶点的路径只有4条边。
:::

::: answer chk:ldim-computing
1. 这里$n - 1 = 6$。在$\mathbb{F}_2$和$\mathbb{F}_3$上秩是6，在$\mathbb{F}_5$上秩是7。
2. 模$p$下线性无关的行，可以取出一个行列式不被$p$整除的部分，所以该行列式不为0。一个模$p$下为0的行列式，可以是$p$的非零倍数。
3. 新的边将$uv$和$r - 2$这两个顶点连接在一起，形成一个$K_r$的副本，且每个包含$uv$的副本都具有这种形式。
:::

## 练习题

::: solution exr:ldim-four-clubs
$[4]$中奇数大小的集合是4个单元素集和4个三元集。两个单元素集不相交，两个不同的三元集有2个公共元素。单元素集$\{i\}$与一个三元集的交集是偶数，当且仅当$i$不在该三元集中，所以该三元集就是$[4] \setminus \{i\}$。如果列表同时包含这两种类型，那么列表中的每个单元素集都这样属于列表中的每个三元集，所以两者各有一个，列表含2个俱乐部。因此，含4个俱乐部的列表要么全是单元素集，要么全是三元集。这样的列表有2个。
:::

::: solution exr:ldim-size-one
1. 所有集合大小都是1，所有交集都是空的，共有$n$个集合。由@thm:ldim-oddtown，没有更大的集合族。
2. 当$n = 1$和$n = 2$时，没有其他奇数大小的集合。当$n = 3$时，唯一其他的集合是$[3]$。它与每个$\{i\}$都有一个公共元素，所以它只能单独出现。因此当$n \le 3$时，这个族是唯一最大的。当$n \ge 4$时，$[4]$中的四个三元集与$\{5\}, \dots, \{n\}$合在一起，是另一个有$n$个成员的族。
:::

::: solution exr:ldim-k5-bicliques
1. 取从5到$\{1, 2, 3, 4\}$的星，再加上$\{1, 2\}$与$\{3, 4\}$之间的$K_{2,2}$，以及两条单边$12$和$34$。
2. 不是星的双团只能是$K_{2,2}$或$K_{2,3}$，因为总共只有5个顶点；而这两个都含有4-圈。下面说明其中两个不能不相交。$K_{2,3}$之外的边是一条边和一个三角形，不含4-圈。从$\{1, 2\}$与$\{3, 4\}$之间的$K_{2,2}$中去掉一条边后，剩下的边是$12$、$34$以及与5相连的另外三条边。一个4-圈会少用一个顶点。如果少用的是5，那么只剩两条边。如果少用的是1，那么2只有邻居5。其他顶点的情况和1一样。所以至多有一个成员不是星。
:::

::: solution exr:ldim-pair-points
1. 配对$\{i, j\}$与$2 \cdot 3 = 6$个其他配对各有一个公共元素，并与$\binom32 = 3$个配对不相交。所以距离为$\sqrt 2$的点有6个，距离为2的点有3个。
2. 顶点是5元集合中的所有二元子集，两个顶点不相交时就连一条边。这是彼得森图。
3. 两条直线有且仅有一个公共点，因此有两个点在4个坐标上不同。唯一的距离是2。这7个点是超平面$\sum_i x_i = 3$中一个正单纯形的顶点，该超平面的维数为6。
:::

::: solution exr:ldim-odd-odd
设$m \ge 1$为成员个数，并设$u_i = v_i + v_1$在$\mathbb{F}_2$上。所有乘积$v_i \cdot v_j$均为1，当$i = j$时也是如此。所以$u_i \cdot u_j = 1 + 1 + 1 + 1 = 0$且$u_i \cdot v_1 = 1 + 1 = 0$。设$U$为$u_i$的张成空间，其维数为$d$，并设$W$为$U$和$v_1$的张成空间。向量$v_1$不在$U$中，因为$v_1 \cdot v_1 = 1$，但对所有$u \in U$都有$u \cdot v_1 = 0$。所以$\dim W = d + 1$。$W$中的每个向量与$U$中的每个向量的乘积都是0，因此$W \subseteq U^{\perp}$且$d + 1 \le n - d$。所以$d \le \lfloor (n-1)/2 \rfloor$。$m$个向量$u_i$是$U$中互不相同的元素，因此$m \le 2^d$。

当取等号时，取各对$\{1, 2\}, \{3, 4\}, \dots$在$[n - 1]$中的并集，并把元素$n$加入每个并集。这样的集合共有$2^{\lfloor (n-1)/2 \rfloor}$个。
:::

::: solution exr:ldim-fano
1. $\{0, 1, 3\}$中两个成员之差模7为$\pm 1, \pm 2, \pm 3$，且每个非零类恰好出现一次。因此，两个平移后的集合恰好有一个公共元素。我们有$n = m = 7$和$\lambda = 1$，所有集合的大小都是3。于是$A A^{\mathsf T} = 2I + J$，行列式为$2^7 (1 + \frac72) = 576$。所以$\lvert \det A \rvert = 24$。
2. 设$A$为$n \times n$表，每行对应一个集合。则$A A^{\mathsf T} = (k - \lambda) I + \lambda J$和$A J = k J$。由@thm:ldim-fisher的证明可知，$A$的各行线性无关，所以$A$可逆且$A^{-1} J = \frac1k J$。因此

$$ A^{\mathsf T} A = A^{-1} (A A^{\mathsf T}) A = (k - \lambda) I + \lambda A^{-1} J A = (k - \lambda) I + \tfrac{\lambda}{k} J A . $$

设$r_j$为包含$j$的集合个数。$A^{\mathsf T} A$在$(j, j)$处的元素是$r_j$，且$J A$中第$j$列的每个元素都是$r_j$。因此$r_j = (k - \lambda) + \frac{\lambda}{k} r_j$。这给出$r_j \frac{k - \lambda}{k} = k - \lambda$，以及$r_j = k$。
:::

::: solution exr:ldim-one-distance
设这些点为$x_0 = 0, x_1, \dots, x_m$，并设$d > 0$为距离。对于$i, j \ge 1$，我们有$x_i \cdot x_i = d^2$，且当$i \ne j$时$d^2 = \lvert x_i - x_j \rvert^2 = 2 d^2 - 2 x_i \cdot x_j$，因此$x_i \cdot x_j = \frac12 d^2$。若$\sum_i c_i x_i = 0$，则如同@eq:ldim-fisher

$$ 0 = \Bigl\lvert \sum_i c_i x_i \Bigr\rvert^2 = \tfrac12 d^2 \Bigl( \sum_i c_i \Bigr)^2 + \tfrac12 d^2 \sum_i c_i^2 , $$

所以所有$c_i$都为0。$m$向量在$\mathbb{R}^n$中线性无关，因此$m \le n$，最多有$n + 1$个点。

点$e_1, \dots, e_{n+1}$位于$\mathbb{R}^{n+1}$中，两两距离为$\sqrt 2$，且都在超平面$\sum_i x_i = 1$内，该超平面是$\mathbb{R}^n$的一个副本。
:::

::: solution exr:ldim-lines
1. 设$\Lambda$为所有这些直线的集合。对每个点$x$，设$S_x \subseteq \Lambda$为经过$x$的直线的集合。两个不同的点$x, y$恰好在一条公共直线上，因此$\lvert S_x \cap S_y \rvert = 1$。若$S_x = S_y$，则$S_x$只有一条直线，且这条直线包含$x$和其余所有点。这不可能。因此，我们有$n$个$\Lambda$的不同子集，每个都含$\lambda = 1$个元素，而@thm:ldim-fisher给出$n \le \lvert \Lambda \rvert$。
2. 在一条直线上取$n - 1$个点，再取一个不在该直线上的点。这些直线就是这条直线以及经过该点的$n - 1$条直线。
3. 我们仅使用了两点确定一条直线，且没有一条直线包含所有点这两个条件。因此，我们得到如下定理：设$P$是一个含有$n \ge 2$个元素的集合，设$\Lambda$是$P$的若干子集构成的族，其中没有任何一个子集等于$P$。假设$P$中任意两个元素恰好共同属于一个子集。那么$\Lambda$至少有$n$个成员。
:::

::: solution exr:ldim-two-sizes
1. 任意两个不同的二元子集有0个或1个公共元素，所以所有$\binom n2$个二元子集都可以选。对$s = 2$的界也是这个数。
2. 固定一个含$k - 2$个元素的集合$C$，取所有形如$C \cup \{x, y\}$的集合，其中$x, y \notin C$。这样的集合有$\binom{n-k+2}{2}$个，其中任意两个至多有$k - 2$个公共元素。例如，也可至多有$k - 1$个。
3. 条件说明这个三元组族是两两相交的。当$n \ge 6$时，由@thm:sset-ekr可知至多有$\binom{n-1}{2}$个三元组。第2部分取$k = 3$也给出这个数。所以$f(n, 3, \{1, 2\}) = \binom{n-1}{2}$。
4. 每个三元组包含3个二元子集，且任何二元子集至多出现在一个三元组中。因此三元组至多有$\binom72 / 3 = 7$个，而法诺平面的直线正好是7个这样的三元组。该定理只给出$\binom72 = 21$。
:::

::: solution exr:ldim-sphere
1. 将中心移到0，设$R$为半径。对于$x, y \in X$，有$\lvert y - x \rvert^2 = 2R^2 - 2 x \cdot y$。于是定义$f_x(y) = (2R^2 - a^2 - 2 x \cdot y)(2R^2 - b^2 - 2 x \cdot y)$为球面上的函数。同样，对其他点有$f_x(x) = a^2 b^2 \ne 0$和$f_x(x') = 0$，所以这些函数线性无关。它们位于函数$y_i y_j$的张成空间中，其中$i \le j$、$y_i$和1。这些共有$\binom{n+1}{2} + n + 1$个函数。在球面上$y_1^2 + \dots + y_n^2 = R^2$，所以其中一个可由其余函数线性表示。维数至多为$\binom{n+1}{2} + n = \frac12 n (n + 3)$。
2. 正五边形有5个点在圆上，且$\frac12 \cdot 2 \cdot 5 = 5$。
3. 每个点$e_i + e_j$到超平面中点$\frac{2}{n+1} (1, \dots, 1)$的距离都相同。这个界是$\frac12 n(n+3)$，而该集合有$\frac12 n (n + 1)$个点，因此差为$n$。
:::

::: solution exr:ldim-weak-triangles
1. 一步操作连接两个有共同邻点的顶点，所以它们原本就在同一个连通分量中。因此，一步操作不改变连通分量；能变到$K_n$的图是连通的。反之，设$G$连通但不完全。取两个不相邻的顶点以及它们之间的一条最短路径。这条路径的第一个和第三个顶点不相邻，且有共同邻点。因此可以进行一步操作，图仍保持连通。经过有限步后，图变成$K_n$。
2. 一棵树有 $n - 1$ 条边，因此有 $\binom n2 - (n - 1) = \binom{n-1}{2}$ 步。
3. 一轮操作连接所有距离为2的顶点对。距离为$k$的两个顶点之间的距离变为$\lceil k/2 \rceil$。开始时最大距离是$n - 1$，结束时必须是1。因此轮数是最小的$t$，使$2^t \ge n - 1$，即$\lceil \log_2 (n-1) \rceil$。
:::

::: solution exr:ldim-plane
1. 两个三角形有公共边$QR$，所以$PS$是一个三角形高的两倍，且$PS = \sqrt 3$。用3种颜色时，$P, Q, R$有三种不同的颜色，$Q, R, S$也是如此。因此$S$与$P$同色。
2. 点$S$在以$P$为中心、半径为$\sqrt 3$的圆上运动。由于$1 < 2 \sqrt 3$，经过若干次旋转会得到$\lvert S S' \rvert = 1$。用3种颜色染色时，$S$和$S'$都与$P$同色。但它们之间的距离为1，矛盾。所以这7个点用3种颜色不够。
3. 界为$\binom n3 / \binom n1 = \frac16 (n-1)(n-2)$。当$n = 6$时，这个界是$\frac{20}{6}$；当$n = 7$时，这个界是5。所以最小的$n$是7。
:::

::: solution exr:ldim-cube
1. 该程序找到16个点，对应的距离为$\sqrt 2$和2。包`linalg`中的函数`CubeTwoDistance`对每一对距离生成一个图，并寻找最大的团。
2. 取所有含偶数个1的字。其中任意两个字在2个或4个位置上不同。反之，设所有距离都是$\sqrt 2$或2。那么任意两个字都在偶数个位置上不同，所以它们含1的个数具有相同的奇偶性。两种奇偶性各有16个字。
3. 当$n = 5$时，定理的界是$\binom72 = 21$。对$\{0, 1\}^4$，程序找到8个点，而界是15。对$\{0, 1\}^6$，程序找到16个点，而界是28。
:::

::: solution exr:ldim-lean
空间$\mathbb{F}_2^n$的维数是$n$，所以这$n + 1$个向量线性相关。在$\mathbb{F}_2$中，每个系数是0或1。因此，一个系数不全为零的线性关系对应某个非空集合$S$上的和。第2部分使用各俱乐部的关联向量。和的第$x$个坐标等于$S$中包含$x$的俱乐部个数，模2。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.Tactic

open Finset

theorem sum_zero {n : ℕ} (v : Fin (n + 1) → (Fin n → ZMod 2)) :
    ∃ S : Finset (Fin (n + 1)), S.Nonempty ∧ ∑ i ∈ S, v i = 0 := by
  have h : ¬ LinearIndependent (ZMod 2) v := by
    intro h
    have := h.fintype_card_le_finrank
    simp at this
  obtain ⟨g, hg, i, hi⟩ := Fintype.not_linearIndependent_iff.mp h
  refine ⟨univ.filter (fun j => g j ≠ 0), ⟨i, by simp [hi]⟩, ?_⟩
  rw [sum_filter]
  refine Eq.trans (sum_congr rfl fun j _ => ?_) hg
  have two : ∀ x : ZMod 2, x = 0 ∨ x = 1 := by decide
  rcases two (g j) with hj | hj <;> simp [hj]

theorem clubs {n : ℕ} (C : Fin (n + 1) → Finset (Fin n)) :
    ∃ S : Finset (Fin (n + 1)), S.Nonempty ∧
      ∀ x, Even (S.filter (fun i => x ∈ C i)).card := by
  obtain ⟨S, hS, h⟩ := sum_zero (fun i x => if x ∈ C i then (1 : ZMod 2) else 0)
  refine ⟨S, hS, fun x => ?_⟩
  have := congrFun h x
  rw [Finset.sum_apply, sum_boole] at this
  exact ZMod.natCast_eq_zero_iff_even.mp this
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:ldim-nonuniform
1. 对所有因子$f_i(v_i) = \prod_l (\lvert A_i \rvert - l)$都满足$l < \lvert A_i \rvert$，所以它不为0。设$j < i$，并设$l = \lvert A_i \cap A_j \rvert \in L$。若$l = \lvert A_i \rvert$，则$A_i \subseteq A_j$，而由$\lvert A_j \rvert \le \lvert A_i \rvert$得到$A_i = A_j$，这是错误的。因此$l < \lvert A_i \rvert$，并且$f_i(v_j)$有因子$l - l = 0$。
2. 假设$\sum_i c_i f_i = 0$，且并非所有$c_i$都为0。设$j$为满足$c_j \ne 0$的最小下标。在点$v_j$处，所有满足$i > j$的$f_i$的值都为0。因此$c_j f_j(v_j) = 0$，矛盾。
3. 每个$f_i$都是次数至多为$s$的多项式。在$\{0, 1\}^n$上，我们可以用$e \ge 1$代替每一个幂$x_i^e$，依据是$x_i$。于是$f_i$是至多含$s$个不同变量的乘积的线性组合。这样的乘积共有$\sum_{i=0}^{s} \binom ni$个。
4. 取$[n]$的所有大小属于$L = \{0, \dots, s - 1\}$的子集，即每个子集至多含$s$个元素。两个不同的、各至多含$s$个元素的子集，至多有$s - 1$个公共元素。
:::

::: solution exr:ldim-raigorodskii
1. 对于$x \ne y$我们有$x \cdot y \le a + b - 1$，因为$\lvert x - y \rvert^2 = 2(a + b) - 2 x \cdot y$是正数。一项$x_i y_i = -1$使用了$-1$的$x$或$y$，所以$x \cdot y \ge -2b$。在$a + b$类中，$a + b - p$之后的下一个较小数是$a + b - 2p$。根据$p$的条件，它小于$a + b - (a + 3b) = -2b$。因此只剩下$a + b - p$。距离就是$\sqrt{2p}$。
2. 对于 $x \in X$，令 $f_x(y) = \prod_l (x \cdot y - l)$ 在 $\mathbb{F}_p$ 上，其中 $l$ 遍历所有不同于 $a + b$ 所在类的 $p - 1$ 类。然后根据第1部分，$f_x(x) \ne 0$ 和 $f_x(y) = 0$ 对每个其他 $y \in X$ 也成立。因此，这些函数在 $X$ 上是独立的。$f_x$ 的次数至多为 $p - 1$。向量的分量为 $-1, 0, 1$，因此为 $y_i^3 = y_i$，且每个指数在不增加次数的情况下最多可取 2。因此，$D$ 的单项式张成的空间包含所有 $f_x$。
3. 对于每一个我们计数的单项式，$q^{\sum c_i - (p - 1)} \ge 1$。所以$D \le q^{-(p-1)} \sum q^{\sum c_i}$，并且我们可以让求和遍历所有$c \in \{0, 1, 2\}^n$。这个和是$(1 + q + q^2)^n$。
4. 设$a = \lfloor 0.3 n \rfloor$和$b = \lfloor 0.06 n \rfloor$，并设$p$为大于$\frac12 (a + 3b)$的最小素数。由@thm:ldim-chromatic-space证明中关于素数的结论，$p / n \to 0.24$成立，因此对大的$n$有$p \le a + b$。在$V$中，同色的两个向量在缩放后距离不等于$\sqrt{2p}$。所以$\chi(\mathbb{R}^n) \ge \lvert V \rvert / D$。这里$\lvert V \rvert = \binom na \binom{n-a}{b}$。利用同一证明中的二项式系数估计，$\frac1n \log \lvert V \rvert$趋于$-0.3 \log 0.3 - 0.06 \log 0.06 - 0.64 \log 0.64$，因此$\lvert V \rvert = (2.2605\dots + o(1))^n$。由第3部分知$D \le (0.23^{-0.24} \cdot 1.2829 + o(1))^n = (1.8254\dots + o(1))^n$。两者之比为$1.2383\dots$，大于1.238。
:::

::: solution exr:ldim-parts
1. 设 $r_k = a_k + b_k$。对每个 $k$，给出 $X_k$ 个向量在 $\mathbb{R}^{r_k}$ 中，如 @thm:ldim-skew-bollobas 的证明所示，令 $D^{(k)}_{ij}$ 为 $A_i \cap X_k$ 和 $B_j \cap X_k$ 行的行列式。（若 $r_k = 0$，则取值为 1。）它恰好为 0 当且仅当 $A_i \cap B_j$ 在 $X_k$ 中有元素。令 $D_{ij} = \prod_k D^{(k)}_{ij}$。则 $D_{ii} \ne 0$，且 $D_{ij} = 0$ 对于 $i < j$ 成立，因此矩阵 $D$ 的秩为 $m$。由 @eq:ldim-laplace 知，$D^{(k)}_{ij} = u^{(k)}_i \cdot z^{(k)}_j$ 可表示为具有 $\binom{r_k}{a_k}$ 个坐标的向量的组合。将关于 $k$ 的乘积展开：$D_{ij}$ 是两个向量的标量积，每个向量对应每项因子中一个坐标的选取。因此，秩至多为 $\prod_k \binom{r_k}{a_k}$。
2. 设$e_1, \dots, e_m$为按步骤顺序排列的缺失边，设$K^i$为$e_i$补成$K_{s,t}$的副本的顶点集。如同@cor:ldim-weak-saturation中所做，取$A_i = e_i$，并设$B_i$为所有在$K^i$之外的顶点组成的集合。各部分为：由$X_1 = M$与$a_1 = 1$构成的一部分，$b_1 = \mu - s$，以及由$X_2 = N$与$a_2 = 1$、$b_2 = \nu - t$构成的一部分。对于$j > i$，边$e_j$不在$K^i$上的副本中。它连接$M$与$N$，因此$e_j \not\subseteq K^i$。将第1部分按逆序应用得到$m \le (\mu - s + 1)(\nu - t + 1)$。要取等号，在$M$中选$s - 1$个顶点，在$N$中选$t - 1$个顶点，并取所有至少有一个端点属于所选顶点的边。每条缺失边都会立即与这些顶点构成一个副本。
:::

::: solution exr:ldim-odd-cover
1. 由@ex:ldim-rank-j可知，秩在$n$为偶数时是$n$，在$n$为奇数时是$n - 1$，所以秩是$2 \lfloor n/2 \rfloor$。设$B_k$为矩阵，当$i \in X_k$时，$j \in Y_k$，其在$(i, j)$处为1。该条件表明在$\mathbb{F}_2$上$J - I = \sum_k (B_k + B_k^{\mathsf T})$。每个$B_k$的秩为1，所以和的秩至多为$2m$。由此得到$m \ge \lfloor n/2 \rfloor$。
2. 给每个顶点赋予一个由四个符号组成的词：符号$k$在顶点属于$X_k$时为1，在属于$Y_k$时为0，否则为$*$。$1, \dots, 8$的词是

$$ {*}111, \quad {*}000, \quad 1{*}10, \quad 110{*}, \quad 10{*}1, \quad 0{*}01, \quad 01{*}0, \quad 001{*} . $$

一条边被覆盖的次数，等于其中一词为1、另一词为0的位置数。检查28对组合，得到每对要么有1个、要么有3个这样的位置。边$12$、$36$、$48$和$57$被覆盖三次，其余的被覆盖一次。作为检验，$4 \cdot 9 = 36 = 24 + 3 \cdot 4$。
3. 当$n = 3$时上界是1。但一个双团不含三角形，所以不能覆盖$K_3$的三条边。由@thm:ldim-graham-pollak可知，两个就够了。
:::

::: solution exr:ldim-mod-six
1. 对于$k \equiv 0$对角线上的元素是$f(k) \equiv (-1)(-2)(-3)(-4)(-5) = -120 \equiv 0 \pmod 6$。没有一个因子能被6整除，但它们的乘积可以。因此我们不能说这个行列式不为0。
2. 将$j$以二进制表示，各位数字为$j_0, j_1, \dots$。模2时有$(1 + x)^{2^i} \equiv 1 + x^{2^i}$，因此$(1 + x)^j \equiv \prod_i (1 + x^{2^i})^{j_i}$。$x^{2^i}$的系数是$j_i$。所以$\binom{j}{2^i} \equiv j_i \pmod 2$，而$8 \mid j$表示$j_0 = j_1 = j_2 = 0$。在三进制下，同样的论证得到$\binom{j}{3^i} \equiv j_i \pmod 3$，且$9 \mid j$表示$j_0 = j_1 = 0$。
3. 设$E_r(x)$为从$x_1, \dots, x_{71}$中任取$r$个不同变量的所有乘积之和。若$x \in \{0, 1\}^{71}$中有$j$个1，则$E_r(x) = \binom jr$。令

$$ Q_2 = 1 - (1 - E_1)(1 - E_2)(1 - E_4), \qquad Q_3 = 1 - (1 - E_1^2)(1 - E_3^2) . $$

那么$Q_2$为偶数当且仅当$8 \mid j$。模3时，每个因子$1 - E_r^2$是0或1，所以$Q_3$能被3整除当且仅当$9 \mid j$。次数是7和8。取$Q = 3 Q_2 + 4 Q_3$。它模2同余于$Q_2$，模3同余于$Q_3$。所以$6 \mid Q(x)$当且仅当$72 \mid j$。由于$0 \le j \le 71$，这意味着$j = 0$。
4. 当取值为0和1时，可将$z_i^e$替换为$z_i$。所以模6该多项式为$\sum_I c_I \prod_{i \in I} z_i$，其中$I$遍历$[71]$中至多含8个元素的子集，且$c_I \in \{0, \dots, 5\}$。设$S_w$为所有三元组$(I, u, c)$的集合，其中$1 \le c \le c_I$，$u$是单词$w$在$I$中各位置上的部分。单词$w$和$w'$有公共三元组$(I, u, c)$，当且仅当它们在$I$中所有位置上一致。所以$\lvert S_w \cap S_{w'} \rvert = \sum_I c_I \prod_{i \in I} z_i$。
5. 当$w = w'$时，所有$z_i$都是1，所以$\lvert S_w \rvert = \sum_I c_I = k$对所有单词相同，且$k \equiv Q(0) \equiv 0 \pmod 6$。当$w \ne w'$时，某个$1 - z_i$是1，所以交集大小不能被6整除。特别地，这些集合互不相同，所以$k > 0$。共有$q^{71}$个集合。三元组的总数$h$至多为$5 \sum_{i \le 8} \binom{71}{i} q^i \le C q^8$，其中$C = 5 \cdot 2^{71}$。所以$\binom h5 \le h^5 \le C^5 q^{40}$，当$q$足够大时，它小于$q^{71}$。原文使用2和3的更高次幂。于是变量数比次数增长得快，集合数大于$h$的每个固定次幂。
:::
