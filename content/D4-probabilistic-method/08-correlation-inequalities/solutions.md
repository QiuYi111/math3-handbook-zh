---
title: 答案与解法
---

## 自我检测

::: answer chk:corr-opening
1. 是的。更大的集合至少包含$1, 2, 3$中的那些点。缺少$4$的集合构成下集，因为缺少$4$的集合的每个子集也缺少$4$。
2. 设 $n = 2$、$\mathcal{U} = \{S : 1 \in S\}$ 和 $\mathcal{D} = \{S : 2 \notin S\}$。则 $\mathcal{U} \cap \mathcal{D} = \{\{1\}\}$。它不是上集，因为缺少$[2]$；也不是下集，因为缺少$\emptyset$。
3. $A$是递增的，$B$是递减的。$\mathbb{P}_p(A) = 1 - (1 - p)^3$，$\mathbb{P}_p(B) = 1 - p$和$\mathbb{P}_p(A \cap B) = (1 - p)\big(1 - (1 - p)^2\big)$。差距为$(1 - p)\big((1 - p)^3 - (1 - p)^2\big) = -p (1 - p)^3 \le 0$，因此它们呈负相关，对$0 < p < 1$取严格负相关。
:::

::: answer chk:corr-harris
1. 在两个方程$\mu_p(S) = (1 - q) \, \mu_{p'}(S)$和$\mu_p(S \cup \{n\}) = q \, \mu_{p'}(S)$中，立方体的两半具有相同的度量$\mu_{p'}$。因此，归纳假设适用于每一半，且$a_0 \le a_1$和$b_0 \le b_1$在同一个度量下比较平均值。
2. $|\mathcal{A}| = |\mathcal{B}| = 2$ 和 $\mathcal{A} \cap \mathcal{B} = \{[2]\}$，所以 $4 \cdot 1 \ge 2 \cdot 2$。这是一个等式：两个事件依赖于不同的点，并且在均匀测度下相互独立。
3. 连通性是递增性质，“无三角形”是递减性质，因此由@prop:corr-decreasing可知，二者呈负相关。
:::

::: answer chk:corr-four-functions
1. $\mathcal{A} \vee \mathcal{B} = \mathcal{B}$，并且当 $\mathcal{B}$ 非空时 $\mathcal{A} \wedge \mathcal{B} = \{\emptyset\}$。于是 @eq:corr-daykin 化为 $|\mathcal{B}| \le |\mathcal{B}|$，这是一个等式。
2. 最后一个：$\alpha_1 \beta_1 = 1 > 0 = \gamma_1 \delta_1$。其余三个成立，因为$\gamma_0 \delta_0 = \gamma_1 \delta_0 = 2$。结论$(1 + 1)(1 + 1) \le (1 + 1)(2 + 0)$以等号成立，所以该引理只给出充分条件。
3. 是的。设 $a = |S \cap T|$、$s = |S|$ 和 $t = |T|$，所以 $|S \cup T| = s + t - a$。于是 $(s + t - a)^2 + a^2 - s^2 - t^2 = 2 (s - a)(t - a) \ge 0$，取以 $2$ 为底的对数后，这正是 @eq:corr-lsm。
:::

::: answer chk:corr-fkg
1. $\mathcal{P}([2])$上的均匀测度是 $\mu_p$（$p = (1/2, 1/2)$），因此它是对数超模的。$\{1\}$ 和 $\{2\}$ 上的均匀测度则不是：$\mu(\{1\}) \, \mu(\{2\}) = 1/4$，但$\mu([2]) \, \mu(\emptyset) = 0$。
2. 只有当数不小于$0$时，把两个不等式$a \le b$和$c \le d$相乘才得到$ac \le bd$。例如，把$-2 \le 1$乘以自身得到$4 \le 1$，这是错的。
3. 事件$2 \in S$的权重为$1 + 2 + 2 + 4 = 9$，事件$1 \notin S$的权重为$1 + 1 + 1 + 2 = 5$，两者合起来的权重为$1 + 2 = 3$。因此$\mu(\text{both}) = 3/13 = 39/169 < 45/169$，且它们呈负相关，正如@thm:corr-fkg对$f$和$-g$所述。
:::

::: answer chk:corr-random-graphs
1. 不是。连通性是递增性质，平面性是递减性质，因为平面图的子图仍是平面图。应用@prop:corr-decreasing。
2. $3$个元素都在$[4]$中的集合，至少有$3 + 3 - 4 = 2$个公共点。这个族有$5$个集合，而极大的相交族有$2^3 = 8$个集合，所以它不是极大的。例如，$\{1, 2\}$与它的每个集合都相交。
3. 是的。$\mu(S) \, \mu(T) = 1/16$，但$\mu(S \cup T) \, \mu(S \cap T) = \mu([3]) \, \mu(\{1\}) = 0$。
:::

::: answer chk:corr-bk
1. 总有 $\mathcal{A} \square \mathcal{D} \subseteq \mathcal{A} \cap \mathcal{D}$。设 $S \in \mathcal{A} \cap \mathcal{D}$，$K = S$ 和 $L = [n] \setminus S$。若集合 $T$ 满足 $T \cap K = S \cap K$，则 $S$，所以 $T \in \mathcal{A}$。若集合 $T$ 满足 $T \cap L = S \cap L = \emptyset$，则它属于 $S$，所以 $T \in \mathcal{D}$。
2. $S$必须包含不相交的集合 $K \ni 1$ 和 $L \ni 2$，所以 $\mathcal{A} \square \mathcal{B} = \{S : 1, 2 \in S\} = \mathcal{A} \cap \mathcal{B}$。等式@eq:corr-bk的两边都是 $p_1 p_2$。
3. 恰好是 $\mathcal{A} = \emptyset$ 和 $\mathcal{A} = \mathcal{P}([n])$。对于第二种情形，取 $K = L = \emptyset$。否则 $\emptyset \notin \mathcal{A} \ne \emptyset$。设 $S$ 是 $\mathcal{A}$ 中的极小集合。$\mathcal{A}$ 中两个不相交的 $S$ 集合都等于 $S$，且 $S \ne \emptyset$，所以 $S \notin \mathcal{A} \square \mathcal{A}$。
:::

::: answer chk:corr-limits
1. 持有$ac$的树是$6 - 2 = 4$个集合$\{ac, x, y\}$的子集，因此$\mathbb{P}(ac \in T) = 1/2$。借助$ab$和$ac$，第三条边是$cd$或$da$，因此联合概率为$2/8 = 1/4 < 5/16$。
2. 三对不相交的边$\{12, 34\}$、$\{13, 24\}$和$\{14, 23\}$，每一对都有联合概率 $1/3 > 1/9$。两条有公共顶点的边，联合概率为 $0$。
3. 两棵不同的树 $S, T$ 给出 $\mu(S) \, \mu(T) = 1/64$。并集 $S \cup T$ 至少有 $4$ 条边，因此不是一棵树，且 $\mu(S \cup T) = 0$。
:::

## 解与提示

::: solution exr:corr-list-upsets
有六个：$\emptyset$、$\{[2]\}$、$\{\{1\}, [2]\}$、$\{\{2\}, [2]\}$、$\{\{1\}, \{2\}, [2]\}$和$\mathcal{P}([2])$。只有$\emptyset$和$\mathcal{P}([2])$也是下集。非空的下集满足$\emptyset$，具有$\emptyset$的上集包含所有集合。
:::

::: solution exr:corr-harris-g3
$\mathbb{P}_p(A) = 1 - (1 - p)^3$和$\mathbb{P}_p(B) = 3p^2 (1 - p) + p^3 = 3p^2 - 2p^3$。由于$B \subseteq A$，$\mathbb{P}_p(A \cap B) = \mathbb{P}_p(B)$。差距是$\mathbb{P}_p(B) \big(1 - \mathbb{P}_p(A)\big) = (3p^2 - 2p^3)(1 - p)^3 \ge 0$。它对$p = 0$和$p = 1$而言正是$0$。
:::

::: solution exr:corr-daykin-check
合取是 $\{1\}$ 和 $[2]$，交是 $\{1\}$、$\emptyset$ 和 $\{2\}$。所以 $|\mathcal{A}| \, |\mathcal{B}| = 4 \le 2 \cdot 3 = 6$。对于 $\mathcal{A} = \mathcal{B} = \{S\}$，两边都是 $1$。
:::

::: solution exr:corr-tree-edges
每棵树有 $6$ 条边中的 $3$ 条，而 $K_4$ 的对称性把每条边映射到其他任一条边。因此 $\mathbb{P}(e \in T) = 1/2$。设 $e = 12$。给定 $f = 13$，第三条边是 $14$、$24$、$34$ 之一，因为 $23$ 会构成三角形，所以概率为 $3/16 < 1/4$。给定 $f = 34$，其余 $4$ 条边每一条都连接这两个顶点，所以概率为 $4/16 = 1/4$，这是 @eq:corr-spanning-tree 的等号情形。
:::

::: solution exr:corr-conditioning
由@prop:corr-decreasing，$\mathbb{P}_p(Q \cap R) \le \mathbb{P}_p(Q) \, \mathbb{P}_p(R)$。两边除以$\mathbb{P}_p(R)$。连通性是递增性质，平面性是递减性质。当 $p < 1$ 时，空图使 $\mathbb{P}_p(\text{planar}) > 0$。所以 $\mathbb{P}_p(\text{connected} \mid \text{planar}) \le \mathbb{P}_p(\text{connected})$。
:::

::: solution exr:corr-product-mixed
设 $n = 1$、$p_1 = 1/2$、$k = 2$、$\mathcal{U}_1 = \mathcal{U}_2 = \{\{1\}\}$、$l = 1$、$\mathcal{D}_1 = \mathcal{P}([1])$。左边为 $1/2$，乘积为 $1/4$。上集的交集是上集，下集的交集是下集。因此，对 $\bigcap_i \mathcal{U}_i$ 和 $\bigcap_j \mathcal{D}_j$ 应用 @prop:corr-decreasing 就给出所需的界。
:::

::: solution exr:corr-daykin-downsets
若$S \in \mathcal{A}$和$T \in \mathcal{B}$，则$S \cap T$属于$S$和$T$，所以它同时属于两个下集。反之，$S \in \mathcal{A} \cap \mathcal{B}$就是 $S \cap S$。所以 $\mathcal{A} \wedge \mathcal{B} = \mathcal{A} \cap \mathcal{B}$。然后由@eq:corr-daykin和$|\mathcal{A} \vee \mathcal{B}| \le 2^n$给出上界，即@eq:corr-kleitman。
:::

::: solution exr:corr-product-lsm
设 $\psi = \mu / \mu(\emptyset)$。对于不相交的 $S$ 和 $T$，等式为 $\psi(S) \, \psi(T) = \psi(S \cup T)$。对 $|S|$ 作归纳，可得 $\psi(S) = \prod_{i \in S} r_i$，其中 $r_i = \psi(\{i\}) > 0$。令 $p_i = r_i/(1 + r_i)$，它属于 $(0, 1)$。总质量为 $1 = \mu(\emptyset) \prod_i (1 + r_i)$，因此 $\mu(\emptyset) = \prod_i (1 - p_i)$。于是 $\mu(S) = \prod_{i \in S} p_i \prod_{i \notin S} (1 - p_i)$。
:::

::: solution exr:corr-holley-monotone
@eq:corr-holley 两边都是关于点 $i$ 的乘积。如果 $i$ 同时在 $S$ 和 $T$ 中，或都不在其中，则两个因子相等。如果 $i \in T \setminus S$，则两个因子都等于 $(1 - p_i) \, q_i$。如果 $i \in S \setminus T$，则左边因子为 $p_i (1 - q_i)$，右边因子为 $(1 - p_i) \, q_i$，且 $p_i (1 - q_i) \le (1 - p_i) \, q_i$ 等于 $p_i \le q_i$。所有因子至少为 $0$，因此不等式的乘积为 @eq:corr-holley。然后应用 @thm:corr-holley。
:::

::: solution exr:corr-bk-example
两个族都是上集。若集合同时含有$x \in \{1, 2\}$中的元素$x \ne y$和$y \in \{2, 3\}$中的元素，且两者不同，则该集合属于$\mathcal{A} \square \mathcal{B}$。因此，$\mathcal{A} \square \mathcal{B}$是元素个数至少为$2$的集合组成的族，且$\mu_p = 3p^2 - 2p^3$。接着，$\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) = (2p - p^2)^2$，而$\mathcal{A} \cap \mathcal{B}$是含有$2$中元素，或同时含有$1$中元素和$3$中元素的集合组成的族，且$\mu_p = p + (1 - p) \, p^2$。两式之差分别为$(2p - p^2)^2 - (3p^2 - 2p^3) = p^2 (1 - p)^2$和$p + (1 - p) \, p^2 - (2p - p^2)^2 = p (1 - p)^3$。所以$\mu_p(\mathcal{A} \square \mathcal{B}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) \le \mu_p(\mathcal{A} \cap \mathcal{B})$，正如@thm:corr-bk和@thm:corr-harris所说。
:::

::: solution exr:corr-compute
该测试`TestComputeScan`在`examples/D4/correlation/correlation_test.go`中使用生成器`rand.NewPCG(13, 14)`完成此计算。每个随机函数都是由@alg:corr-random-upset中的三个上集以$[0, 1)$中均匀权重相加而成。每个$p_i$以概率$1/10$为$0$或$1$，其余情况在$[0, 1)$中均匀分布。该测试验证每个函数是递增的，并且每个空隙至少为$-10^{-12}$。输出如下。

| $n$ | 最小差 | 最大差 | 与$0$相差不超过$10^{-12}$的差 |
| --- | --- | --- | --- |
| 2 | $-2.2 \cdot 10^{-16}$ | 0.4603 | 36 |
| 4 | $-1.1 \cdot 10^{-16}$ | 0.3746 | 17 |
| 6 | $-3.3 \cdot 10^{-16}$ | 0.1712 | 24 |
| 8 | $-1.1 \cdot 10^{-16}$ | 0.2920 | 23 |
| 10 | $-2.2 \cdot 10^{-16}$ | 0.1825 | 29 |
| 12 | $-7.8 \cdot 10^{-16}$ | 0.0799 | 35 |

奇数$n$的情形类似。负值是本应为$0$的差因舍入产生的误差。然后，对于每个从$1$到$6$的$n$，测试从`RandomIsing`中抽取$100$个随机测度，这些测度是对数超模的，并抽取两个随机族。它用$\alpha = \beta = \gamma = \delta = \mu$检验@thm:corr-four-functions的假设，并验证结论$\mu(\mathcal{A}) \, \mu(\mathcal{B}) \le \mu(\mathcal{A} \vee \mathcal{B}) \, \mu(\mathcal{A} \wedge \mathcal{B})$，所有$600$种情况均通过。
:::

::: solution exr:corr-lean
Mathlib 将@thm:corr-harris对下集的计数形式表述为`IsLowerSet.le_card_inter_finset`，其中用`2 ^ Fintype.card (Fin n)`代替了$2^n$。策略`simpa`将`Fintype.card (Fin n)`重写为`n`。

```lean
import Mathlib.Combinatorics.SetFamily.HarrisKleitman

open Finset

example (n : ℕ) (𝒜 ℬ : Finset (Finset (Fin n)))
    (h𝒜 : IsLowerSet (𝒜 : Set (Finset (Fin n))))
    (hℬ : IsLowerSet (ℬ : Set (Finset (Fin n)))) :
    #𝒜 * #ℬ ≤ 2 ^ n * #(𝒜 ∩ ℬ) := by
  simpa using h𝒜.le_card_inter_finset hℬ
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: hint exr:corr-harris-chains
对于$n = 1$，当$X_1$服从法则$\nu$时，有$\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] = \frac12 \sum_{x, y} \nu(x) \, \nu(y) \big(f(x) - f(y)\big)\big(g(x) - g(y)\big)$，且每一项至少为$0$。在归纳步骤中，固定$X_n = x$，将假设应用于$f(\cdot, x)$和$g(\cdot, x)$，并对均值$F(x) = \mathbb{E}[f(X_1, \dots, X_{n-1}, x)]$和$G(x)$使用情形$n = 1$，这两个均值关于$x$递增。
:::

::: hint exr:corr-four-sublattice
将四个函数在 $\mathcal{L}$ 外扩展为 $0$。若为 $S \notin \mathcal{L}$ 或 $T \notin \mathcal{L}$，则 @eq:corr-four-hyp 左侧为 $0$；否则，$S \cup T$ 和 $S \cap T$ 位于 $\mathcal{L}$ 内。对于 FKG，将 $\mu$ 用 $0$ 和一个递增的 $f$ 扩展，若不存在这样的 $T$，则用 $f$ 的最小值扩展，再用 $\tilde f(S) = \max\{f(T) : T \in \mathcal{L}, \, T \subseteq S\}$ 扩展。则 $\tilde f$ 是递增的，并与 $f$ 在 $\mathcal{L}$ 上一致。
:::

::: hint exr:corr-holley-to-fkg
假设@eq:corr-holley可由@eq:corr-lsm和$0 \le g(T) \le g(S \cup T)$推出。$f$的结论为$\mathbb{E}[f] \le \mathbb{E}[fg] / \mathbb{E}[g]$。对于一般的递增函数$g$，将其应用于$g + c$，其中$c$取较大值；对于递减函数$f, g$，则应用到$-f$和$-g$。
:::

::: hint exr:corr-kleitman-sharp
答案是$2^n - 1$。不存在与$\emptyset$相交的族。$n$个族$\{S : i \in S\}$，其中一个重复$k - n$次，覆盖所有非空集合。
:::

::: hint exr:corr-fkg-paper
Birkhoff 定理把格映射到其并不可约元素偏序集的下集族上，其中并运算对应并集，交运算对应交集。格上的对数超模测度和递增函数在这个集合族上变成同样的测度和函数。
:::

::: hint exr:corr-ahlswede-paper
设 $\mathcal{B} = \{[n] \setminus T : T \in \mathcal{A}\}$，故 $|\mathcal{B}| = |\mathcal{A}|$。则 $S \cap ([n] \setminus T) = S \setminus T$，故 $\mathcal{A} \wedge \mathcal{B} = \mathcal{A} - \mathcal{A}$。$S \cup ([n] \setminus T)$的补集是 $T \setminus S$，故 $|\mathcal{A} \vee \mathcal{B}| = |\mathcal{A} - \mathcal{A}|$。应用 @cor:corr-daykin。
:::
