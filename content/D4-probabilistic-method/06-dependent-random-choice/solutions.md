---
title: 答案与解法
---

## 自我检测

::: answer chk:drch-opening
1. $A$的每个顶点都与$y_1$相邻，且$y_1$位于$Y$中。图$G$是二部图，因此$Y$中的任意顶点都不与$y_1$相邻。
2. 对于$t = 1$、$A = N(y_1)$，$\mathbb{E} \lvert A \rvert$是$Y$中顶点的平均度，即$e/n$。界@eq:drch-mean-bound为$n \cdot e/n^2 = e/n$，因此它对$t = 1$是紧的。
3. $\mathbb{P}(A \ne \emptyset) = 2 \cdot 2^{-3} = 1/4$，和 $\mathbb{E} \lvert A \rvert = 100 \cdot 2^{-3} = 12.5$。
:::

::: answer chk:drch-lemma
1. $A$中的每个坏集都失去了一个顶点。因此，$U$中不再有坏集，且$U$中任意$r$个顶点至少有$m$个公共邻居。
2. @eq:drch-condition的左边是$27 - 499\,500 \cdot 0.02^3 = 27 - 3.996 = 23.004$。因此，结合@thm:drch-lemma与$a = 23$，可得到一个至少有23个顶点的集合。数$\lvert A \rvert - Z$是至少为$23.004$的整数，所以证明给出24。
3. 从$t$到$t + 1$每一步都把第一项乘以$d/n < 1$。当第二项已经较小时，较大的$t$会使差距变小。在@fig:drch-lemma中，差距在$t = 3$之后下降。
:::

::: answer chk:drch-turan
1. 嵌入先把$A$映入$U$，再把$B$的每个顶点映到一个未使用的公共邻居。最后一步时已用了$a + b - 1$个顶点。由于公共邻居只有$a$个，它们可能都被用过。
2. 在取$s$个$U$的顶点的步骤中，由于$a = 1$，集合$U$的顶点数可能少于$s$，因而$U$的性质无理由成立（@pit:drch-small-u）。
3. 这里$a = 1$、$b = 2$和$r = 1$，所以$h = 3$和$\operatorname{ex}(n, P_3) < 3n$。不含3个顶点路径的图，其最大度至多为1，因此它是匹配，确切值是$\lfloor n/2 \rfloor$。
:::

::: answer chk:drch-ramsey
1. 设$H$有$k$个顶点。则$K_{k-1}$的顶点太少，容不下$H$的一个副本，所以$K_{k-1}$的任何染色都没有单色副本。因此$r(H) > k - 1$。
2. 集合$S_w$是$w$在$w_1, \dots, w_{i-1}$中的邻点的像。顶点$w$至多有$d$个邻点，而$w_i$是其中一个，不在这个列表里。
3. $2^{3d} < d \, 2^{2d+3}$当且仅当$2^d < 8d$，即$d \le 5$。对于$Q_{10}$，推论给出$10 \cdot 2^{23} = 83\,886\,080$和$2^{30} = 1\,073\,741\,824$。所以推论给出的界更好。
:::

::: answer chk:drch-embedding
1. 在把$S$放入$U$中恰好含$r$个顶点的集合$R$的那一步。假设只涉及含$r$个顶点的集合。
2. 每个未使用的公共邻点是$b_j$的邻点的像的公共邻点。该假设对$U$中的每一个$r$个顶点成立，因此证明无需超出单射性的映射性质在$A$上的任何属性。
3. $b_3$的邻点是$a_3$和$a_1$，它们的像分别是$u_3$和$u_1$。顶点$w_1$不与$u_3$相邻。顶点$w_2$是公共邻居，但$b_2$已经用了它。所以第一个未使用的公共邻居是$w_3$。
:::

::: answer chk:drch-subdivisions
1. 1-细分的每条边把一个$F$的顶点连到一个新顶点。因此$F$的顶点构成一部分，新顶点构成另一部分。每个新顶点的度为2。
2. 有$n$个顶点的图至多有$\binom{n}{2} < n^2/2$条边，因此$\varepsilon n^2 < n^2/2$。由于$0 < \varepsilon < 1$，幂$\varepsilon^t$趋于0，所以某个$t$满足$\varepsilon^t \le \sqrt{2/n}$。
3. $\varepsilon^{3/2} \sqrt{n} = \frac{1}{8} \cdot 1000 = 125$。因此定理给出对每个$k \le 125$的$K_k$的1-细分。
:::

::: answer chk:drch-limits
1. $C_6$的每个子图最大度至多为2，所以它有度至多为2的顶点。6-圈是二部图，且其一部分中每个顶点的度都为2。因此，将@thm:drch-turan-bipartite与$r = 2$结合，得到$\operatorname{ex}(n, C_6) < 6 n^{3/2}$。
2. 子图中每个顶点的度不超过它在原图中的度，因此至多为$\Delta$。所以子图的最小度至多为$\Delta$。
3. $r(Q_6) \le 6 \cdot 2^{15} = 196\,608$。李的常数$c(r)$依赖于退化度$r$，而$Q_d$是$d$-退化的。所以该常数随$d$增大。
:::

## 练习题

::: solution exr:drch-numbers
第一项是$1000 \cdot 0.3^t$，第二项是$499\,500 \cdot 0.01^t$。差分别为：$t = 1$时为$300 - 4995 = -4695$，然后为$90 - 49.95 = 40.05$、$27 - 0.4995 = 26.5005$、$8.1 - 0.005 = 8.095$和$2.43 - 0.00005 = 2.43$。因此$t = 2$最好。@thm:drch-lemma与$a = 40$结合得到一个至少有40个顶点的集合，其中任意2个顶点至少有10个公共邻居。证明给出41。
:::

::: solution exr:drch-cube-degrees
立方体$Q_4$有$2^4 = 16$个顶点，每个顶点的度为4，共有$16 \cdot 4/2 = 32$条边。每部分有8个顶点。@cor:drch-cube给出$r(Q_4) \le 4 \cdot 2^{11} = 8192$，而$2^{3d} = 2^{12} = 4096$。因此，界$2^{3d}$对$Q_4$更好。
:::

::: solution exr:drch-subdivision-count
$K_k$的1-细分包含$K_k$的$k$个顶点，以及每条边上的一个新顶点，共有$\binom{k}{2}$条边。因此它有$k + k(k-1)/2 = k(k+1)/2$个顶点。$K_k$的每条边变成2条边，所以它有$k(k - 1)$条边。当$k = 5$时，这得到15个顶点和20条边，如@fig:drch-subdivision所示。最后，$k(k+1)/2 \le k^2$与$k + 1 \le 2k$相同，而它对$k \ge 1$成立。
:::

::: solution exr:drch-common-q3
距离为1或3的两个顶点在奇数个位置上不同，因此位于不同的部分。公共邻居会同时位于这两个顶点所在的部分，这是不可能的。所以它们没有公共邻居。距离为2的两个顶点在两个位置上不同，设为$i$和$j$。公共邻居与每个顶点都只在一个位置上不同。因此它是仅在位置$i$或仅在位置$j$上不同于第一个词的两个词之一，恰好有2个。4个偶权词$000, 011, 101, 110$中，每一对都恰好在两个位置上不同，所以每一对都恰好有2个公共邻居。
:::

::: solution exr:drch-embedding-tight
用单射把$A$映到$U$，并按顺序映射$b_1, \dots, b_b$。在第$j$步，令$S = f(N(b_j))$，并令$R$为$U$中由$r$个顶点组成且包含$S$的集合。则$\lvert N(S) \rvert \ge \lvert N(R) \rvert \ge a + b - 1$。到目前为止已用了$a + j - 1$个顶点。

如果$S$非空，则$S$的任意顶点都不在$N(S)$中，因为没有顶点与自身相邻。使用了$S$的顶点，因此最多有$a + j - 1 - \lvert S \rvert \le a + j - 2$个顶点位于$N(S)$中。由于$j \le b$，这个数量小于$a + b - 1$，所以$N(S)$中存在未使用的顶点。如果$S$为空，则$N(S) = V(G)$成立。集合$R$及其公共邻居互不相交，因此$G$至少包含$r + a + b - 1 \ge a + b > a + j - 1$个顶点。再次存在一个未使用的顶点。其余证明不变。

作为例子，设$H = K_2$且$a = b = r = 1$，于是$a + b - 2 = 0$。令$G$只有一个顶点、没有边，并令$U = V(G)$。则$\lvert U \rvert \ge \max(a, r)$，且$U$的每个顶点至少有0个公共邻居。但$G$没有边，因此不包含$K_2$。
:::

::: solution exr:drch-kst-compare
对于$s = 2$，@prop:drch-kst-again的常数是$\frac{1}{2} (t^2/2 + 2)^{1/2}$。

| $t$ | @prop:drch-kst-again | $h = 2 + t$ | @thm:tur-kst |
| --- | --- | --- | --- |
| 2 | 1 | 4 | 0.5 |
| 3 | 1.275 | 5 | 0.707 |
| 10 | 3.606 | 12 | 1.5 |

Kővári–Sós–Turán 的界在每种情况下都没法再改进，比命题给出的界大1.8到2.4倍。一般定理不用$K_{2,t}$的结构，所以又多损失3到4倍。
:::

::: solution exr:drch-ramsey-families
当$k \ge 2$时，圈$C_{2k}$是二部图，有$n = 2k$个顶点，最大度为2。该定理给出$r(C_{2k}) \le 2 \cdot 2^5 \cdot 2k = 128 k$。图$K_{s,s}$是二部图，有$n = 2s$个顶点，最大度为$s$。因此$r(K_{s,s}) \le s \, 2^{s+3} \cdot 2s = s^2 \, 2^{s+4}$。该上界比下界$2s$大$s \, 2^{s+3}$倍，而这个倍数随$s$指数增长。
:::

::: solution exr:drch-r-c4
*上界。* 将$K_6$的边染成红色和蓝色，假设其中不存在单色$C_4$。顶点$v$有5条边，因此有3条边是同一种颜色，比如红色，连接到$a$、$b$和$c$。如果三角形$abc$中有两条边是红色，比如$ab$和$ac$，那么$v b a c$就是一个红色$C_4$。因此，三角形中至少有两条边是蓝色，我们可以将它们命名为$ab$和$ac$。

设$x$和$y$为另外两个顶点。若$x$到$a, b, c$中的两个顶点有红边，设为$p$和$q$，则$v p x q$是一个红色的$C_4$。因此$x$到$a, b, c$中至少有两条蓝边。若它们分别连向$b$和$c$，则$x b a c$是一个蓝色的$C_4$。因此$x$到$a$是蓝边，到$b, c$中恰好一个是蓝边，到另一个是红边。$y$同理。若$x$和$y$到同一个顶点$z \in \{b, c\}$都是蓝边，则$x a y z$是一个蓝色的$C_4$。因此可设$xb$、$yc$为蓝边，$xc$、$yb$为红边。

如果$xy$是蓝色，那么$x y c a$是一个蓝色$C_4$。所以$xy$是红色。如果$vx$是红色，那么$v x y b$是一个红色$C_4$。如果$vy$是红色，那么$v y x c$是一个红色$C_4$。所以$vx$和$vy$是蓝色，而$v x a y$是一个蓝色$C_4$。在每种情况下我们都得到矛盾，因此$r(C_4) \le 6$。

*下界。* 在$K_5$中5环的补集仍然是一个5环。将一个5环染成红色，另一个染成蓝色。5环的四个顶点构成一条包含3条边的路径，因此5环不含$C_4$。所以$r(C_4) > 5$，且$r(C_4) = 6$。

定理取$n = 4$和$\Delta = 2$时得到$r(C_4) \le 2 \cdot 2^5 \cdot 4 = 256$。
:::

::: solution exr:drch-subdivision-turan
1-细分图$F'$是二部图。一部分是$V(F)$，有$a = f \ge 1$个顶点；另一部分是$q$个新顶点，每个有2个邻点。因此@thm:drch-turan-bipartite在$r = 2$和$h = f + q$时适用，并给出$\operatorname{ex}(n, F') < (f + q) \, n^{3/2}$。对固定的$F$，因子$f + q$是常数，所以$\operatorname{ex}(n, F') = O(n^{3/2})$。
:::

::: solution exr:drch-subdivision-random
1. 图$K_{2t+2}$有$2t + 2$个顶点和$\binom{2t+2}{2} = (t + 1)(2t + 1)$条边。因此，其1-细分有$v = (2t + 2) + (t + 1)(2t + 1) = (t + 1)(2t + 3)$个顶点和$e = 2 (t + 1)(2t + 1) = (2t + 2)(2t + 1)$条边。
2. 每个副本至少是某个单射像：该映射把$v$个顶点映入$G(n, p)$的$n$个顶点，并把边映为边。这样的映射至多有$n^v$个，每个都把$e$条边映为$e$个不同的顶点对，而这些顶点对都是边的概率为$p^e$。因此副本个数至多为$n^v p^e$。$n$的指数是
$$ v - e \, \frac{t + 1}{2t} = (t + 1) \left( 2t + 3 - \frac{(t + 1)(2t + 1)}{t} \right) = (t + 1) \cdot \frac{-1}{t} = -\frac{t + 1}{t} . $$
3. 设$X$为副本数量。由马尔可夫不等式可知，$\mathbb{P}(X \ge 1) \le \mathbb{E}[X] \le n^{-(t+1)/t}$。因此，$G(n, p)$中没有任何副本的概率至少为$1 - n^{-(t+1)/t}$。
:::

::: solution exr:drch-lean-degrees
第1部分中，`cliqueFree_of_card_lt`给出第一个命题；第二个命题用反证法得出。$K_N$中一个$H$的副本需要$\lvert V(H) \rvert$个不同顶点，和团一样，因此$r(H) \ge \lvert V(H) \rvert$。第2部分中，Mathlib 的引理`pow_sum_div_card_le_sum_pow`说明：对有限集合$s$上的$f \ge 0$，有$\bigl( \sum_{i \in s} f(i) \bigr)^{t+1} / \lvert s \rvert^t \le \sum_{i \in s} f(i)^{t+1}$。我们把它用于所有顶点上的度数。

```lean
import Mathlib.Combinatorics.SimpleGraph.Clique
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Basic.Real.Basic

open SimpleGraph Finset

/-- A graph on fewer than `n` vertices has no clique with `n` vertices. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) (n : ℕ) (h : Fintype.card V < n) :
    G.CliqueFree n :=
  cliqueFree_of_card_lt h

/-- So a graph with a clique of `n` vertices has at least `n` vertices. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) (n : ℕ) (h : ¬ G.CliqueFree n) :
    n ≤ Fintype.card V := by
  by_contra hn
  exact h (cliqueFree_of_card_lt (not_le.mp hn))

/-- The Jensen step of the lemma: the sum of the `(t+1)`-th powers of the degrees is at least
`(∑ d(v))^(t+1) / n^t`. -/
example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj] (t : ℕ) :
    (∑ v, (G.degree v : ℝ)) ^ (t + 1) / (Fintype.card V : ℝ) ^ t ≤
      ∑ v, (G.degree v : ℝ) ^ (t + 1) := by
  have h := pow_sum_div_card_le_sum_pow (s := (univ : Finset V))
    (f := fun v => (G.degree v : ℝ)) (fun v _ => by positivity) t
  simpa only [card_univ] using h

/-- With the degree sum: `(2 e)^(t+1) / n^t ≤ ∑ d(v)^(t+1)`. -/
example {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (t : ℕ) :
    (2 * (#G.edgeFinset : ℝ)) ^ (t + 1) / (Fintype.card V : ℝ) ^ t ≤
      ∑ v, (G.degree v : ℝ) ^ (t + 1) := by
  have h := pow_sum_div_card_le_sum_pow (s := (univ : Finset V))
    (f := fun v => (G.degree v : ℝ)) (fun v _ => by positivity) t
  have hs : (∑ v, (G.degree v : ℝ)) = 2 * (#G.edgeFinset : ℝ) := by
    exact_mod_cast G.sum_degrees_eq_twice_card_edges
  rw [card_univ, hs] at h
  exact h
```

代码用 Lean 4.36.0 和 Mathlib 检查过。把最后一个不等式除以$n^{t+1}$，因$2e = nd$，设$t$表示$t + 1$，得$\sum_v (d(v)/n)^t \ge d^t / n^{t-1}$。这就是@thm:drch-lemma证明中$t \ge 1$时的步骤$\mathbb{E} \lvert A \rvert \ge d^t / n^{t-1}$。
:::

::: solution exr:drch-compute-t
该图用生成器`rand.NewPCG(2026, 2)`绘制，有4890条边。种子$s$对应的集合$T$用`rand.NewPCG(s, 2)`绘制，其中$s = 1, \dots, 40$。程序给出以下数值。

| $t$ | 界限 @eq:drch-bipartite | $\lvert A \rvert$的平均值 | $\lvert U \rvert$的平均值 |
| --- | --- | --- | --- |
| 1 | $-446.10$ | 48.67 | 48.58 |
| 2 | $-25.59$ | 23.50 | 23.50 |
| 3 | 6.74 | 11.97 | 11.97 |
| 4 | 5.22 | 5.45 | 5.45 |
| 5 | 2.75 | 2.62 | 2.62 |

值$t = 1$对应最大的集合，几乎没有任何顶点被移除。对于$t = 1$和$t = 2$，该界为负数，而在$t = 3$处取得最大值。因此，该界对最佳$t$的指导作用很差。它将每一对都视为不良对，而在该图中，几乎没有任何一对的公共邻居少于10个。对于$t = 5$，40次运行的平均值略低于该上界。该上界是期望值，而40次运行的平均值因偶然因素与之有所差异。
:::

::: solution exr:drch-no-repetition
1. 集合$S$包含于$A$当且仅当$T \subseteq N(S)$。在$\binom{n}{t}$中，这样的集合$T$有$\binom{\lvert N(S) \rvert}{t}$个。设$k = \lvert N(S) \rvert \le n$。则
$$ \frac{\binom{k}{t}}{\binom{n}{t}} = \prod_{i=0}^{t-1} \frac{k - i}{n - i} \le \left( \frac{k}{n} \right)^t , $$
因为$0 \le i < t$时$(k - i)/(n - i) \le k/n$。若$k < t$，则第一个等式两边都为0。
2. 顶点$v$属于$A$当且仅当$T \subseteq N(v)$，其概率为$\binom{d(v)}{t} / \binom{n}{t}$。由期望的线性性，$\mathbb{E} \lvert A \rvert = \sum_v \binom{d(v)}{t} / \binom{n}{t}$。坏集合满足$\lvert N(S) \rvert < m$，因此由第1部分，它属于$A$的概率至多为$(m/n)^t$。所以$\mathbb{E}[Z] \le \binom{n}{r} (m/n)^t$。固定满足$\lvert A \rvert - Z \ge \mathbb{E} [\lvert A \rvert - Z]$的$T$，从$A$的每个坏集合中删去一个顶点，作法同@thm:drch-lemma的证明。
3. 对于一个$d$-正则图，第一部分结合$k = d$得到$\sum_v \binom{d}{t} / \binom{n}{t} \le n (d/n)^t = d^t / n^{t-1}$。第二项相同。因此，引理的界（含重复）至少如此大。
:::

::: solution exr:drch-bipartite-host
取参数$t = r$、$m = h$、$a = h$应用@eq:drch-bipartite。由于$e \ge 2h \, n^{2 - 1/r}$，第一项为$n (e/n^2)^r \ge n (2h)^r n^{-1} = (2h)^r$。第二项至多为$h^r / r!$。因此左边至少为$h^r (2^r - 1/r!) \ge h^r \ge h$。所以$X$中有一个含至少$h$个顶点的集合$U$，其中任意$r$个顶点在$Y$中至少有$h = a + b$个公共邻居。

现在来证明@lem:drch-embedding。由于$\lvert U \rvert \ge h \ge a \ge r$，将$A$送入$U$。对每一个$b_j$依次处理，令$S$为它的邻点的像的集合，并将$S$放入$U$的$r$个顶点构成的集合$R$中。则$R$在$Y$中有至少$a + b$个公共邻点，$S$也是如此。若$S$为空，则取全部的$Y$，它至少有$a + b$个顶点。仅使用了$j - 1 < b$个$Y$的顶点，因此可将$b_j$发送到一个未使用的顶点上。该映射是单射的，$A$映射到$X$，$B$映射到$Y$。
:::

::: solution exr:drch-cube-basic
设$D$为$G$的平均度。边数较多的颜色至少有$\frac{1}{2} \binom{N}{2}$条边，因此$D \ge (N - 1)/2$。@eq:drch-condition的左边随$D$增长。由于$t \le (3d + 1)/2$，其第一项至少为
$$ \frac{1}{N^{t-1}} \left( \frac{N - 1}{2} \right)^t = N \, 2^{-t} \left( 1 - \frac{1}{N} \right)^t \ge 2^{(3d - 1)/2} \left( 1 - \frac{t}{N} \right) . $$
对于$d \ge 2$我们有$t/N \le 3/64$，和$2^{(3d - 1)/2} = 2^{d-1} \, 2^{(d+1)/2} \ge 2^{d-1} \, 2^{3/2}$。所以第一项至少为$2^{d-1} \cdot 2^{3/2} \cdot 61/64 > 2.69 \cdot 2^{d-1}$。

由于$t \ge 3d/2$，第二项至多为
$$ \frac{N^d}{d!} \left( \frac{2^d}{2^{3d}} \right)^t = \frac{2^{3d^2 - 2dt}}{d!} \le \frac{1}{d!} \le \frac{1}{2} . $$
因此左边大于$2.69 \cdot 2^{d-1} - 1/2 \ge 2^{d-1}$，且@eq:drch-condition在$r = d$、$m = 2^d$、$a = 2^{d-1}$时成立。

由@thm:drch-lemma，$G$中有一个含至少$2^{d-1}$个顶点的集合$U$，其中任意$d$个顶点至少有$2^d$个公共邻居。设$A$为偶数重量的字集，$B$为奇数重量的字集。则$a = b = 2^{d-1}$，$B$的每个顶点有$d$个邻点，且$a + b = 2^d$。又$2^{d-1} \ge d$，所以$\lvert U \rvert \ge \max(a, d)$。由@lem:drch-embedding，$G$包含$Q_d$。因此$K_N$的任意二染色都有一个单色的$Q_d$，从而$r(Q_d) \le 2^{3d}$。
:::

::: solution exr:drch-subdivision-general
仿照@thm:drch-subdivision的证明，使用$r = 2$、$a = f$和$m = f + q \le \varepsilon^3 n$。如同该证明中$\varepsilon < 1/2$，并且具有相同的$t$和$y = \varepsilon^t$，@eq:drch-condition的左边至少为$n y$。若$t = 1$，则$n y = \varepsilon n \ge \varepsilon \sqrt{n} \ge f$。若$t \ge 2$，则$n y > \varepsilon \sqrt{2n} > \varepsilon \sqrt{n} \ge f$。所以由@thm:drch-lemma给出至少含$f \ge 2$个顶点的集合$U$，其中任意2个顶点至少有$f + q$个公共邻居。$F$的1-细分是二部图，两部分的顶点数分别为$f$和$q$，且每个新顶点有2个邻居。由@lem:drch-embedding知，$G$包含它。
:::

::: solution exr:drch-degenerate-embed
设$H$的两部分为$V_1$和$V_2$。由于$H$是$r$-退化的，我们可以把它的顶点排成一列，使得每个顶点在列中排在它前面的邻居至多有$r$个。要找这一列，就反复删去一个度至多为$r$的顶点，然后取相反的顺序。按这个顺序映射顶点，把$V_1$中的顶点映到$U_1$，把$V_2$中的顶点映到$U_2$。

设$v \in V_k$为下一个顶点，设$S$为其前面邻居的像组成的集合。它们都在$V_{3-k}$中，所以$S \subseteq U_{3-k}$，且$\lvert S \rvert \le r$。由关于$3 - k$的假设，集合$S$在$U_k$中至少有$n$个公共邻居。这包含$S = \emptyset$，所以$U_k$至少有$n$个顶点。已用的顶点少于$n$个，所以可以把$v$映到$S$的一个尚未用到的公共邻居。于是从$v$到前面顶点的每条边都映为$G$中的边，而$H$的每条边在它的较后端点被映射时得到处理。
:::

::: hint exr:drch-tight-subdivision
先证第一部分。把$U$的点对$p_1, p_2, \dots$按它们在$U$外的公共邻居数从小到大排列。若$p_i$的少于$i$个，则$p_1, \dots, p_i$中会有$i$对的公共邻居数少于$i$，这与假设矛盾。所以$p_i$在$U$外至少有$i$个公共邻居，其中至多有$i - 1$个被$p_1, \dots, p_{i-1}$用到。选一个还没被用到的，作为$p_i$的中间顶点。

再证第二部分。按照@thm:drch-lemma的证明选取$T$。对每个$i$，$A$中公共邻居数少于$i$的点对，其期望个数至多为$\binom{n}{2} (i/n)^t$。Fox 和 Sudakov 用适当的权重把这些数加起来，然后删去少数几个顶点[@foxsudakov2011，定理 8.1]。
:::
