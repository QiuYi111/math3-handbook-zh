---
title: 幂零李代数
---

把括号重复做下去的第二种方式，是每一步都与$L$中所有的元素取括号。

::: definition def:nsol-lower-central (李代数的下中心列)
设$L$是一个李代数。令$i \ge 0$时$L^0 = L$，$L^{i+1} = [L, L^i]$。链$L = L^0 \supseteq L^1 \supseteq L^2 \supseteq \dots$称为**代数$L$的下中心列**。
:::

::: lean def:nsol-lower-central
:::

与导出列一样，每个$L^i$都是理想，并且这个列逐级下降。A3把一个群的下中心列写作$\gamma_1(G) = G$，$\gamma_{i+1}(G) = [G, \gamma_i(G)]$（@def:solv-lower-central）。所以$L^i$对应$\gamma_{i+1}(G)$；我们的下标从$0$开始，与[@humphreys1972，第3.2节]以及Mathlib中的做法一致。@fig:nsol-lower-central-n4展示了$\mathfrak{n}_4$从@ex:nsol-n4-lower出发的下中心列。

::: figure fig:nsol-lower-central-n4 {fig=a9-nsol-lower-central-n4 width=0.9}
把$\mathfrak{n}_4$的下中心列看作$4 \times 4$矩阵中对角线上方格子组成的阶梯。项$L^i$由层级至少为$i + 1$的格子张成，所以四项$L^0, L^1, L^2, L^3$分别有$6$、$3$、$1$和$0$个格子。
:::

::: definition def:nsol-nilpotent (幂零李代数)
若对某个$n \ge 0$有$L^n = 0$，就称李代数$L$为**幂零李代数**。
:::

::: lean def:nsol-nilpotent
:::

因此，当所有括号$[x_1, [x_2, [\dots, [x_n, y] \dots]]]$都为零时，$L$是幂零的。A3把具有中心列的群称为幂零群（@def:solv-nilpotent）。同样，$L$幂零当且仅当它有一串理想$L = L_0 \supseteq L_1 \supseteq \dots \supseteq L_n = 0$，满足$[L, L_i] \subseteq L_{i+1}$。如果这样的链存在，由归纳可得$L^i \subseteq L_i$，而下中心列正是这样的一串理想。

::: example ex:nsol-nilpotent-examples (幂零与非幂零)
1. 阿贝尔李代数满足$L^1 = 0$，因此是幂零的。
2. 在$\mathfrak{n}_n$中，由层级规则得$L^i \subseteq N_{i+1}$，以及$N_n = 0$。所以$\mathfrak{n}_n$是幂零的，且$L^{n-1} = 0$。当$n = 3$时，这就是第一章中的海森堡代数，其中$[E_{12}, E_{23}] = E_{13}$对应$E_{13}$，且后者是中心元。
3. 取$L = \mathfrak{b}_2$，基为$E_{11}, E_{22}, E_{12}$。括号满足$[E_{11}, E_{12}] = E_{12}$、$[E_{22}, E_{12}] = -E_{12}$和$[E_{11}, E_{22}] = 0$。因此又有$L^1 = k E_{12}$和$L^2 = [L, k E_{12}] = k E_{12}$。下中心列停在$k E_{12}$，所以$\mathfrak{b}_2$不是幂零的。它的导出列是$\mathfrak{b}_2, k E_{12}, 0$，因此它是可解的。
4. 同样，对$n \ge 2$有$[\mathfrak{b}_n, \mathfrak{n}_n] = \mathfrak{n}_n$，因为对$i < j$有$[E_{ii}, E_{ij}] = E_{ij}$。所以当$n \ge 2$时，$\mathfrak{b}_n$不是幂零的。
:::

::: algorithm alg:nsol-lower-central (矩阵李代数的下中心列)
输入：$\mathfrak{gl}_n(\mathbb{Q})$中的矩阵$x_1, \dots, x_m$，其张成空间$L$是一个李代数。输出：$L^0, L^1, \dots$的维数，直到第一项等于$0$或与前一项相等为止。

1. 将$x_j$行化为$L$的一个基$A$，并置入$B = A$。
2. 对所有$a$∈$A$和$b$∈$B$，构造括号$[a, b]$，再对它们行化简，得到$[L, L^i]$的一个基$B'$。
3. 记录 $|B'|$。如果 $B'$为空或 $|B'| = |B|$，停止。否则将 $B$替换为 $B'$，并回到步骤 2。
:::

如前所述，维数相等意味着级数从此不变，于是$L$不是幂零的。

```go file=examples/A9/series/series.go region=lower-central
l := Basis(ls)
cur := l
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(l, cur) // L^(i+1) = [L, L^i]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break
    }
    cur = next
}
```

下一个命题由A3推出，@prop:solv-nilpotent-solvable。

::: proposition prop:nsol-nilpotent-solvable (幂零代数是可解的)
设$L$是一个李代数。则对所有$i$，都有$L^{(i)} \subseteq L^i$。因此，每个幂零李代数都是可解的。
:::

::: proof
对于$i = 0$两边都是$L$。如果$L^{(i)} \subseteq L^i$，那么$L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L, L^i] = L^{i+1}$。如果$L^n = 0$，那么$L^{(n)} = 0$。
:::

::: lean prop:nsol-nilpotent-solvable
:::

逆命题不成立：$\mathfrak{b}_2$可解，但不幂零。@fig:nsol-series-table列出了$\mathfrak{b}_n$和$\mathfrak{n}_n$的两个级数。$\mathfrak{n}_n$的导出列依次为$N_1, N_2, N_4, N_8, \dots$。事实上$[N_a, N_a] = N_{2a}$，因为每个级数至少为$2a$的单位$E_{ij}$都形如$[E_{i,i+a}, E_{i+a,j}]$，即$N_a$中两个单位的括号积。因此，这个级数下降得比下中心列$N_1, N_2, N_3, \dots$快得多。

::: figure fig:nsol-series-table {fig=a9-nsol-series-table width=0.95}
由@alg:nsol-derived-series和@alg:nsol-lower-central算出的$n = 3, 4, 5, 6$的两个级数$\mathfrak{b}_n$和$\mathfrak{n}_n$的维数。带阴影的单元格以$0$结尾，因此属于可解或幂零代数。$\mathfrak{b}_n$的下中心列终止于$\mathfrak{n}_n$，其维数为$n(n-1)/2$。
:::

::: proposition prop:nsol-center (幂零代数的中心)
设$L$是一个李代数。

1. 如果$L$是幂零的，且$L \ne 0$，则$Z(L) \ne 0$。
2. 如果$L$是幂零的，则$L/Z(L)$是幂零的。
:::

::: proof
1. 设$L^n = 0$，并设$m$是使$L^m \ne 0$成立的最大下标。则$[L, L^m] = L^{m+1} = 0$，因此$L^m$的每个元素都是中心元，且$0 \ne L^m \subseteq Z(L)$。
2. 设$\pi \colon L \to L/Z(L)$为商映射。如同@prop:nsol-solvable-closed的第2部分一样，$\pi(L^i) = (L/Z(L))^i$对所有$i$成立。若$(L/Z(L))^n = 0$，则$L^n \subseteq Z(L)$，且$L^{n+1} = [L, L^n] \subseteq [L, Z(L)] = 0$。
:::

::: lean prop:nsol-center
:::

第1部分对可解代数不成立。在满足$[x, y] = y$的代数中，元素$ax + by$与$x$交换当且仅当$b = 0$，与$y$交换当且仅当$a = 0$。因此，中心是$0$。

在幂零的$L$中，每个$\operatorname{ad} x$都是$L$上的幂零算子，因为$(\operatorname{ad} x)^n y \in L^n$。

::: definition def:nsol-ad-nilpotent (ad-幂零元)
李代数$L$中的元素$x$称为**ad-幂零元**，当$\operatorname{ad} x \colon L \to L$是幂零算子时（A2，@def:minp-nilpotent）。
:::

::: lean def:nsol-ad-nilpotent
:::

在$\mathfrak{b}_2$中，元素$E_{12}$是ad-幂零的，因为$\operatorname{ad} E_{12}$将$E_{11}$映射到$E_{12}$的倍数，将$E_{22}$映射到$E_{12}$的倍数，并映射到$0$。元素$E_{11}$不是，因为$\operatorname{ad} E_{11}$固定了$E_{12}$。对于矩阵而言，幂零意味着ad-幂零。

::: lemma lem:nsol-ad-of-nilpotent (幂零矩阵的伴随算子)
设 $x \in \mathfrak{gl}(V)$ 是一个幂零算子且满足 $x^n = 0$。则有 $(\operatorname{ad} x)^{2n - 1} = 0$ 在 $\mathfrak{gl}(V)$ 上成立。因此 $x$ 是 $\mathfrak{gl}(V)$ 的一个 ad-幂零元素，也是包含它的 $\mathfrak{gl}(V)$ 的每一个子代数中的 ad-幂零元素。
:::

::: proof
设$\lambda$和$\rho$分别是$\mathfrak{gl}(V)$上的映射$\lambda(y) = xy$和$\rho(y) = yx$。它们可交换，因为$x(yx) = (xy)x$，且$\operatorname{ad} x = \lambda - \rho$。还有$\lambda^n(y) = x^n y = 0$和$\rho^n(y) = y x^n = 0$。由于$\lambda$和$\rho$可交换，二项式展开成立：

$$
(\operatorname{ad} x)^{2n-1} = \sum_{i=0}^{2n-1} \binom{2n-1}{i} (-1)^{2n-1-i} \lambda^i \rho^{2n-1-i}.
$$

在每一项中，$i \ge n$或$2n - 1 - i \ge n$，因此每一项都是$0$。包含$x$的子代数$K$在$\operatorname{ad} x$下稳定，而$\operatorname{ad}_K x$是它的限制。
:::

::: lean lem:nsol-ad-of-nilpotent
:::

::: example ex:nsol-ad-e12 (界$2n - 1$可以达到)
取$\mathfrak{gl}_2$中的$x = E_{12}$，使$x^2 = 0$且$n = 2$。将$\operatorname{ad} x$作用于$E_{21}$三次：

$$
E_{21} \mapsto [E_{12}, E_{21}] = E_{11} - E_{22} \mapsto [E_{12}, E_{11} - E_{22}] = -2E_{12} \mapsto [E_{12}, -2E_{12}] = 0.
$$

所以当特征不是$2$时，有$(\operatorname{ad} x)^2 \ne 0$；而$(\operatorname{ad} x)^3 = 0$，正如引理中取$2n - 1 = 3$时所述。
:::

该引理的逆命题不成立。$\mathfrak{gl}(V)$中的恒等映射$I$满足$\operatorname{ad} I = 0$，但当$V \ne 0$时，$I$不是幂零的。

::: check chk:nsol-nilpotent
1. 求以$x, y$为基且满足$[x, y] = y$的代数的下中心列。它是幂零的吗？
2. $E_{11} - E_{22}$是$\mathfrak{b}_2$的ad-幂零元吗？
3. 给出$\mathfrak{gl}_2$中一个ad-幂零但不幂零的元素。
:::
