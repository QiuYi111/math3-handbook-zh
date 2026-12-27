---
title: 列染色与有向图中的环
---

本节中，对每个顶点随机选择一种颜色。不良事件是局部的：一条边两端颜色相同，或一个顶点的所有出邻点都具有该顶点的颜色。

## 列表着色

回顾 D3 中的内容：列表赋值 $L$ 给图 $v$ 的每个顶点指定一个颜色集合 $L(v)$。一个 $L$-着色是满足 $c(v) \in L(v)$（对每个 $v$，@def:lcol-list-assignment）的正常着色。如果颜色 $L(v)$ 只出现在 $v$ 的少数几个邻居的列表中，那么从这些列表中随机选颜色，很少会发生冲突。

::: theorem thm:lll-list-coloring (冲突较少的列表) {lean="none: rests on the local lemma, and list colorings are not in Mathlib"}
设 $G$ 为一个有限图，$d \ge 1$ 为一个整数，$L$ 为图 $G$ 的一个染色列表赋值，其中每个顶点 $v$ 对应一个列表 $|L(v)| \ge 2ed$。假设对于每个顶点 $v$ 和每个颜色 $c \in L(v)$，顶点 $v$ 的至多 $d$ 个邻接顶点 $u$ 具有颜色 $c \in L(u)$。则 $G$ 存在一个 $L$ 染色。
:::

::: proof
设 $\ell = \lceil 2ed \rceil$。将每组颜色列表替换为其中恰好 $\ell$ 种颜色的子集；对较小列表而言，一个 $L$-染色是指对 $L$ 的染色，且假设仍成立。对每个顶点独立地、均匀地从 $L(v)$ 中选择 $c(v)$。对于每条边 $uv$ 和每种颜色 $c \in L(u) \cap L(v)$，定义事件 $A_{uv, c}$ 为 $c(u) = c(v) = c$。则 $\mathbb{P}(A_{uv, c}) = 1/\ell^2$，且该染色是一个 $L$-染色，当且仅当没有这样的事件发生。

事件 $A_{uv, c}$ 由 $c(u)$ 和 $c(v)$ 决定。事件 $A_{uw, c'}$ 涉及 $u$，通过 $\ell$ 颜色中的一个 $c' \in L(u)$，且对于每个 $c'$，最多有 $d$ 个 $w$ 邻居属于 $u$，其列表中包含 $c'$。因此，最多有 $\ell d$ 个事件涉及 $u$，最多有 $\ell d$ 个事件涉及 $v$，其中 $A_{uv, c}$ 被同时计入。根据 @lem:lll-variables，事件之间存在一个度数至多为 $2\ell d - 2$ 的依赖图。由于 $\ell \ge 2ed$，
$$ e \cdot \frac{1}{\ell^2} \, (2 \ell d - 1) < \frac{2ed}{\ell} \le 1 , $$
且@cor:lll-symmetric给出了一种$L$染色。
:::

这些列表不必相同，$G$的列表色数可以很大：该条件是对每种颜色分别检查的。重采样算法能找到这种着色。算法会重新抽取一条冲突边的两个端点的颜色，如@fig:lll-list所示。

::: example ex:lll-list-k33 ($K_{3,3}$上的列表)
设$G = K_{3,3}$，其部分为$\{u_1, u_2, u_3\}$和$\{v_1, v_2, v_3\}$。配对$u_i v_j$拥有颜色$6(i - 1) + 2(j - 1) + 1$和$6(i - 1) + 2(j - 1) + 2$的$\{1, \dots, 18\}$。每个顶点获得其三个配对的颜色，共六种颜色。颜色$L(v)$恰好出现在一个$v$的邻点的颜色列表中，因此$d = 1$，且$2e \approx 5.44 \le 6$。所以@thm:lll-list-coloring成立。此处边$u_i v_j$上的冲突需要两个端点都选择它们共有的两种颜色中的同一项。
:::

::: figure fig:lll-list {fig=d4-lll-list width=1}
图 $K_{3,3}$ 列出了 $\{1, \dots, 18\}$ 中每种 6 个颜色，每对 $u_i v_j$ 对应两种颜色（@ex:lll-list-k33），因此 $d = 1$ 且 $2ed \approx 5.44 \le 6$。选出的颜色（加粗）来自重采样算法（种子 3）在 2 次重采样之后的结果：$u_1, u_2, u_3$ 分别得到 4、11、17，$v_1, v_2, v_3$ 分别得到 14、9、5。
:::

## 有向图中的偶数环

在有向图中，只要每个顶点的出度至少为 1，就一定存在有向环：沿弧一直走，直到某个顶点重复出现。N. Alon 和 N. Linial 利用局部引理，在出度较大而入度不比出度大很多时，找到了一个偶数长度的环 [@alonlinial1989]。

::: proposition prop:lll-even-cycle (偶数环) {lean="none: rests on the local lemma"}
设$D$为一个有向图，其中每个顶点的出度至少为$\delta \ge 1$，入度至多为$\Delta$。若
$$ e \, (\Delta \delta + 1) \, 2^{-\delta} \le 1 , $$ {#eq:lll-even-cycle}
则$D$存在一个偶长的有向环。
:::

::: proof
删除弧，直到每个顶点的出度恰好为 $\delta$。入度不会增加，新图中的环也是 $D$ 中的环。用 $N^+(v)$ 表示 $v$ 的 $\delta$ 个出邻点组成的集合。

独立均匀地把每个顶点染成 0 或 1，设 $A_v$ 为 $v$ 的所有出邻点都取与 $v$ 相同颜色的事件。假设任何 $A_v$ 都不发生。从任一顶点 $v_0$ 出发，再从 $v_t$ 移到颜色不同的出邻点 $v_{t+1}$。沿路径前进时颜色交替。图是有限的，所以某个 $v_j$ 会与之前的某个 $v_i$ 相等；取这样的 $j$ 中最小的。那么 $v_i, \dots, v_{j-1}$ 是一个长度为 $j - i$ 的有向环，且 $j - i$ 是偶数，因为 $v_i$ 和 $v_j$ 颜色相同。

固定 $v$。对于每个在 $N^+(v)$ 外部的顶点着色，事件 $A_v$ 的条件概率为 $2^{-\delta}$，因为 $\delta$ 的出邻点必须取 $v$ 的颜色。对这些着色求和，如同 @lem:lll-variables 的证明所示，表明 $A_v$ 与所有由 $N^+(v)$ 外部顶点颜色决定的事件相互独立。事件 $A_u$ 由 $u$ 和 $N^+(u)$ 的颜色决定。因此，$A_v$ 与所有 $A_u$ 中包含 $u \notin N^+(v)$ 和 $N^+(u) \cap N^+(v) = \emptyset$ 的事件相互独立。共有 $\delta$ 个顶点 $u \in N^+(v)$。每个 $w \in N^+(v)$ 至多有 $\Delta - 1$ 个非 $v$ 的入邻点，因此至多有 $\delta (\Delta - 1)$ 个顶点 $u \ne v$ 拥有 $N^+(u) \cap N^+(v) \ne \emptyset$。因此，事件的依赖图的度至多为 $\delta \Delta$，且 @eq:lll-even-cycle 等于 @eq:lll-symmetric 与 $p = 2^{-\delta}$ 和 $d = \delta \Delta$ 的组合。由 @cor:lll-symmetric 可知，存在一种着色避免所有 $A_v$。
:::

该证明不使用 @lem:lll-variables 中的图。那个图会把 $A_v$ 与每个满足 $v \in N^+(u)$ 的 $A_u$ 相连，最多多出 $\Delta$ 个事件。更精细的论证利用的是：在已知 $v$ 颜色时，$A_v$ 仍保持独立。把 2 换成 $k$ 种颜色后，同样的证明给出长度为 $k$ 的倍数的环（@exr:lll-even-cycle-mod-k）。

::: check chk:lll-colorings
1. 当 $d = 3$ 时，在 @thm:lll-list-coloring 中列表必须多长？
2. 在证明@prop:lll-even-cycle时，为何可以先删除弧？
3. 为什么$A_v$和$A_u$在一般情况下当$u \in N^+(v)$时不独立？
:::
