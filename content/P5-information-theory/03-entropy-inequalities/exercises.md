---
title: 练习
---

::: exercise exr:shea-ball {level=1}
设 $R > 0$ 为实数，设 $A$ 为所有满足 $x^2 + y^2 + z^2 \le R^2$ 的 $(x, y, z) \in \mathbb{Z}^3$ 组成的集合。

1. 取$R^2 = 2$，再取$R^2 = 3$。数出$A$的点数及其三个影子中的点数，并计算上界$\sqrt{|A_{12}| \, |A_{13}| \, |A_{23}|}$。
2. 设 $R \to \infty$。证明 $|A|$除以该上界趋于 $\frac4{3 \sqrt\pi} = 0.752$。
:::

::: exercise exr:shea-equal-bits {level=1}
设$X_1 = X_2 = X_3$ 是一个公平比特，重复三次。

1. 计算@eq:shea-han两边的值，并求出$k = 1, 2, 3$ 时的数值$h_k$和$g_k$。
2. 对于三个变量的哪些分布，@eq:shea-han 取等号？
:::

::: exercise exr:shea-family {level=1}
五个变量有$H(X_1, X_2, X_3) \le 3$、$H(X_3, X_4, X_5) \le 3$、$H(X_1, X_4) \le 2$和$H(X_2, X_5) \le 2$。

1. 用@thm:shea-shearer给出$H(X_1, \ldots, X_5)$的上界。这个上界能达到吗？
2. 现在去掉对$(X_2, X_5)$的条件。从@cor:shea-weighted中找出最佳界，并找出达到该界的变量。
:::

::: exercise exr:shea-hundred-edges {level=1}
一个图有 100 条边。@prop:shea-triangles给出了其三角形的什么界限？构造一个有 100 条边且至少包含 400 个三角形的图。
:::

::: exercise exr:shea-loomis-whitney {level=2}
设$A \subset \mathbb{Z}^d$为有限且非空。

1. 证明一个盒子 $A = I_1 \times \cdots \times I_d$ 在 @eq:shea-loomis-whitney 中取等号。
2. 将每个点$A$替换为一个单位格子。若一个格子的面在另一侧没有其他格子$A$，则该面称为自由面。证明至少有$2 d \, |A|^{(d-1)/d}$个自由面。
3. 三维空间中，27 个单位格子的自由面最少有几个？
:::

::: exercise exr:shea-three-sums {level=2}
设$A$、$B$和$C$是阿贝尔群中的有限非空集合。用$A + B$表示所有和$a + b$组成的集合，用$A + B + C$表示所有和$a + b + c$组成的集合。

1. 证明$|A + B + C|^2 \le |A + B| \, |A + C| \, |B + C|$。把三个集合各按固定顺序排列。对每个$s \in A + B + C$，在所有和为$s$的三元组$(a, b, c)$中取最先的一个，比较顺序为先$a$，再$b$，最后$c$。考察这些三元组组成的集合的投影。
2. 找出元素个数为 2、3、4 的满足等号的集合。
:::

::: exercise exr:shea-dual {level=2}
设 $S_1, \ldots, S_m \subseteq [n]$，且每个 $i \in [n]$ 至多属于这些集合中的 $t$ 个。

1. 证明 $\sum_{j=1}^m H(X_{S_j} \mid X_{[n] \setminus S_j}) \le t \, H(X_1, \ldots, X_n)$。
2. 用两个公平比特及其模 2 的和，就这三组配对进行验证。
3. 对每个$k$，不借助@thm:shea-han-averages推出$g_k \le g_n$。
:::

::: exercise exr:shea-cube-boundary {level=2}
在$\{0, 1\}^n$上的立方图中，两个词恰好有一位不同就称相邻。设$A \subseteq \{0, 1\}^n$非空，令$\partial A$为$A$与其补集之间的边的集合。

1. 证明 $|\partial A| \ge |A| \log \frac{2^n}{|A|}$。对均匀随机的词$X$取自$A$，使用这些数 $H(X_i \mid X_{\setminus i})$。
2. 固定某些位置上的比特，令$A$ 为所有符合这些比特的词组成的集合。证明取等号。
:::

::: exercise exr:shea-triangle-families {level=2}
设$n \ge 3$，并设$\mathcal{F}$ 是顶点集$1, \ldots, n$上的一族图，把图看作边集。假设对一切$G, G' \in \mathcal{F}$，$G \cap G'$ 都含有一个三角形。

1. 把顶点分成两部分，使两部分大小至多相差 1。设$E_0$ 为各部分内部所有边组成的集合。证明$G \cap E_0$（其中$G \in \mathcal{F}$）至多有$2^{|E_0| - 1}$种不同的集合。
2. 使用所有这样的划分以及@cor:shea-projections来证明$|\mathcal{F}| \le 2^{\binom n2 - 2}$。
3. 找出一族包含$2^{\binom n2 - 3}$个图的图族$\mathcal{F}$。
:::

::: exercise exr:shea-derangements {level=2}
1. 证明$K_{n,n}$在@thm:shea-bregman中取等号。
2. 从$K_{n,n}$中移除一个完美匹配，得到$n \ge 2$。剩下的图有多少个完美匹配？与$n = 4$的上界比较。
3. 当$n \to \infty$时，证明第 2 部分中的数除以该上界趋于 1。
:::

::: exercise exr:shea-four-cycles {level=2}
1. 证明有 $m \ge 1$ 条边的图至多有 $\frac{m^2}2$ 个 4-圈，其中@thm:shea-friedgut-kahn。
2. 与$K_n$比较$n \to \infty$。
3. 不用熵，利用相对的边配对，证明更好的上界$\frac{m (m-1)}2$。
:::

::: exercise exr:shea-sum-entropy {level=2}
设$X$ 和$Y$ 在阿贝尔群中取有限多个值。它们不必独立。

1. 证明 $H(X + Y) \le H(X) + H(Y)$。等号在什么情况下成立？
2. 举例说明$H(X + Y) \ge H(X)$可能不成立。
3. 设$X$ 和$Y$ 独立。证明$H(X + Y) = H(X)$成立当且仅当$X$的分布$p$对一切$x$和$Y$一切概率为正的取值$y, y'$满足$p(x + y - y') = p(x)$。
:::

::: exercise exr:shea-paths {level=3}
设$G$是一个有$n$个顶点和$m \ge 1$条边的图。一个有$k$步的路径是顶点列表$(x_0, \ldots, x_k)$，其中$x_{i-1}$和$x_i$总是相邻。

1. 证明$G$中至少有$\frac{8 m^3}{n^2}$条三步的游走。先取一对均匀随机的相邻顶点$(X_1, X_2)$，再随机取$X_0$和$X_3$作为$X_1$和$X_2$的邻居。
2. 推广到$k \ge 1$步，并证明所有顶点度数相等的图能达到你得到的上界。
3. 设$G$ 为有 4 个顶点的路径。计算三步游走的数目，以及由@thm:shea-friedgut-kahn给出的下界和上界。
:::

::: exercise exr:shea-kahn-weights {level=3}
设$G$ 如@thm:shea-kahn，并设$\lambda > 0$。证明
$$ \sum_I \lambda^{|I|} \le \left( 2 (1 + \lambda)^d - 1 \right)^{N/(2d)} , $$
其中求和遍历 $G$ 的所有独立集$I$。证明$K_{d,d}$的不交并取等号。以正比于$\lambda^{|I|}$的概率选取$I$。
:::

::: exercise exr:shea-latin {level=3}
一个阶为$n$的拉丁方阵是一个具有$n$行和$n$列的表格，使得每个数$1, \ldots, n$在每一行和每一列中恰好出现一次。设$L_n$为这样的方阵的个数。

1. 逐行填表，用@thm:shea-bregman证明$L_n \le \prod_{r=1}^n (r!)^{n/r}$。与$L_4 = 576$比较。
2. 推出当$\delta_n \to 0$时$\frac{\ln L_n}{n^2} \le \ln n - 2 + \delta_n$成立。因此，$n^2$个位置每个平均至多有约$\frac n{e^2}$种选择。
:::

::: exercise exr:shea-zhao {level=4 source=zhao2010}
设$G$ 是有$N$ 个顶点的图，每个顶点的度为 $d \ge 1$。图$G \times K_2$对$G$ 的每个顶点$v$ 有两个副本$v_1$ 和$v_2$。对$G$ 的每条边$uv$，取边$u_1 v_2$ 和$u_2 v_1$。

1. 证明$G \times K_2$满足@thm:shea-kahn的条件。
2. 设$P$和$Q$是$G$的独立集，且$W = P \cup Q$。证明$W$可以被划分为两个$G$的独立集。
3. 对每个可以划分的集合$W$，固定一种划分$W = W_1 \cup W_2$。令$P' = (P \cap W_1) \cup (Q \cap W_2)$和$Q' = (Q \cap W_1) \cup (P \cap W_2)$。证明$v \in P'$的副本$v_1$与$v \in Q'$的副本$v_2$构成$G \times K_2$的一个独立集，并且可由它得到$(P, Q)$。
4. 推出$i(G)^2 \le i(G \times K_2)$，并证明@thm:shea-zhao。
:::

::: exercise exr:shea-cubic-list {level=3 compute=true}
列出所有顶点数不超过 12、每个顶点度数均为 3 的二部图，同构的只取一个。

1. 6个、8个、10个和12个顶点有多少类？
2. 会出现哪些独立集个数？把其中最大的与@thm:shea-kahn比较。
:::

::: exercise exr:shea-lean-projections {level=3 lean=true}
在 Lean 中不用熵证明$|A|^2 \le |A_{12}| \, |A_{13}| \, |A_{23}|$。设$c(b)$为$A$中在$b \in A_{12}$上方的点数。柯西—施瓦茨不等式（`sq_sum_le_card_mul_sum_sq`）给出$|A|^2 \le |A_{12}| \sum_b c(b)^2$。该和式统计影子相同的点对。构造从这些点对到$A_{13} \times A_{23}$的单射。

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

open Finset

theorem card_sq_le_projections {α β γ : Type*} [DecidableEq α] [DecidableEq β]
    [DecidableEq γ] (A : Finset (α × β × γ)) :
    A.card ^ 2 ≤ (A.image fun p => (p.1, p.2.1)).card *
      (A.image fun p => (p.1, p.2.2)).card *
      (A.image fun p => (p.2.1, p.2.2)).card := by
  sorry
```
:::

## 讨论

- **教一位同学。** 用糖块说明为什么影子为 4、6 和 9 的单位格子集合不可能有 15 个格子。哪一步需要熵，哪一步能直接看出？
- **讨论。** 三个各有 1000 行的表按@ex:shea-tables的方式连接。上界是 31,622 行，但实际结果往往短得多。真实数据中有哪些最坏情况没有的性质？
- **项目。** 取一张列数很多的表格，例如一项公众调查的答案。计算 6 个问题的$h_1, \ldots, h_6$。从$h_1$下降到$h_6$说明了什么？
