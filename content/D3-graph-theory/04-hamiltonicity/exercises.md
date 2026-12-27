---
title: 练习
---

::: exercise exr:ham-small {level=1}
下列哪些图是哈密顿图，哪些是可迹的：星图$K_{1,3}$、完全二部图$K_{2,3}$、轮图$W_n$（$n \ge 3$）、立方体$Q_3$和五边形棱柱？
:::

::: exercise exr:ham-closure-small {level=1 compute=true}
使用 `examples/D3/hamilton`。

1. 画出@fig:ham-closure给出的图，使用其图程序中的边列表，并检查`Closure`返回$K_7$，`Chvatal`返回 false。
2. 在这张图上和彼得森图上运行`HeldKarp`。
3. 运行`Toughness`于循环$C_8$和$K_{3,5}$上，并与@chk:ham-toughness和@exr:ham-tough-kmn比较。
:::

::: exercise exr:ham-tough-kmn {level=1}
设 $1 \le m \le n$ 和 $n \ge 2$。证明 $t(K_{m,n}) = m/n$。对于哪些 $m$ 和 $n$，$K_{m,n}$ 是 1-坚韧的？
:::

::: exercise exr:ham-ore-edges {level=2}
设$G$有$n \ge 3$个顶点且至少有$\binom{n-1}{2} + 2$条边。证明$G$满足奥尔条件，因此是哈密顿图。找出一个有$\binom{n-1}{2} + 1$条边且不是哈密顿图的图。
:::

::: exercise exr:ham-kmn {level=2}
证明$K_{m,n}$是哈密顿图当且仅当$m = n \ge 2$，且是哈密顿连通图当且仅当$\lvert m - n \rvert \le 1$。
:::

::: exercise exr:ham-petersen-path {level=2}
在彼得森图中寻找一条哈密顿路径。证明彼得森图的任何哈密顿路径的两端点都不相邻。
:::

::: exercise exr:ham-herschel {level=2}
设$G$是@fig:ham-opening中的赫舍尔图，两侧分别有5个和6个顶点。

1. 证明 $t(G) \le 5/6$。
2. 证明哈密顿路径$G$的两个端点都在具有6个顶点的一侧。
3. 该图是3-连通的，且$\alpha(G) = 6$。@cor:ham-path-chvatal-erdos适用吗？
:::

::: exercise exr:ham-degree-sequences {level=2 compute=true}
写一个`Chvatal`的版本，它接受已排序的度数列表。分别用它处理序列$2, 2, 2, 2, 2$、$2, 3, 3, 3, 3, 4$、$1, 3, 3, 3, 4, 4$和$2, 2, 3, 4, 4, 5, 5, 5$。对每个通过检验的序列，构造具有这些度数的图，并用`HeldKarp`找出哈密顿回路。第一个序列没通过检验，这告诉你关于$C_5$的什么信息？
:::

::: exercise exr:ham-closure-traceable {level=3}
设$G$有$n \ge 2$个顶点，设$u, v$是两个不相邻且满足$\deg(u) + \deg(v) \ge n - 1$的顶点。证明$G$是可迹的，当且仅当$G + uv$是可迹的。使用@prop:ham-traceable。由此推出：当每一对不相邻顶点的度数和至少为$n - 1$时，$G$是可迹的。
:::

::: exercise exr:ham-posa {level=3}
由@thm:ham-chvatal-degree推导出@cor:ham-posa。
:::

::: exercise exr:ham-grinberg-mod3 {level=3}
设$G$是平面图，其中每个面的长度为5或8，只有一个面的长度为9。证明$G$不是哈密顿图。格林伯格构造了一个此类3-正则、3-连通的平面图，有44个顶点@grinberg1968。
:::

::: exercise exr:ham-petersen-minus {level=3}
一个具有 $n \ge 4$ 个顶点的图 $G$ 被称为 *非哈密顿图*，如果它本身不是哈密顿图，但对于每个顶点 $v$，删除该顶点后得到的图 $G - v$ 都是哈密顿图。

1. 找出彼得森图删去$u_0$后的哈密顿回路。彼得森图有一个自同构，可把$u_0$映到任意其他顶点。由此推出它是次哈密顿图。
2. 证明每个次哈密顿图都是3-连通的。
:::

::: exercise exr:ham-line-graph {level=3}
设$G$至少有3条边。$G$中的闭迹$T$若满足$G$的每条边都有一个端点在$T$上，则称它是*支配的*。证明：若$G$有支配闭迹，则第3章的线图$L(G)$是哈密顿图。
:::

::: exercise exr:ham-tough-bounds {level=3}
设$G$是连通且不完备的。证明$\kappa(G)/\alpha(G) \le t(G) \le \kappa(G)/2$。在彼得森图上验证两个界限。
:::

::: exercise exr:ham-bondy-paper {level=4}
一个图是*哈密顿连通*的，如果任意两个顶点都是一条哈密顿路径的端点。设 $G$ 有 $n \ge 3$ 个顶点，设 $u, v$ 是两个不相邻的顶点，且满足 $\deg(u) + \deg(v) \ge n + 1$。证明 $G$ 是哈密顿连通的当且仅当 $G + uv$ 是 [@bondy1976]。对两个顶点 $x, y$，添加一个新顶点 $z$，使其与 $x$ 和 $y$ 相邻，并应用 @thm:ham-closure。
:::

::: exercise exr:ham-chvatal-erdos-paper {level=4}
证明：若图 $G$ 满足 $\kappa(G) \ge \alpha(G) + 1$，则它是哈密顿连通的 [@chvatal1972]。对两个顶点 $x, y$，取一条从 $x$ 到 $y$ 的最长路径 $P$，再取一个不在路径上的顶点 $w$，并仿照 @thm:ham-chvatal-erdos 的证明，用从 $w$ 到 $P$ 的扇形结构。
:::

::: exercise exr:ham-posa-lemma {level=4}
设 $P = x_0 x_1 \dots x_k$ 是 $G$ 的一条最长路径。在 $i < k - 1$ 的边 $x_k x_i$ 处旋转，可保持端点 $x_0$ 不变，并得到新端点 $x_{i+1}$。设 $R$ 为从 $P$ 出发经若干次旋转得到的路径的端点集合。设 $N(R)$ 为 $R$ 之外、在 $R$ 中有邻点的顶点集合。设 $R^-$ 为在 $P$ 上紧挨着 $R$ 中某个顶点之前的顶点集合，设 $R^+$ 为紧挨着其后的顶点集合。证明波萨引理：$N(R) \subseteq R^- \cup R^+$，从而 $\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$。
:::
