---
title: 柯尼希引理
---

@sec:psc-compactness中紧致性的证明是通过推导完成的。本节给出一个只用赋值的证明。它逐个变量地构造满足的赋值，并需要一个关于二进制字符串的无限树的引理：柯尼希引理。

## 二进制字符串的树

二进制字符串是符号$0$和$1$组成的有限序列。空字符串的长度是$0$。如@sec:plf-formulas中所述，字符串$\sigma$是字符串$\sigma \tau$的初始段。对于字符串$\sigma$，字符串$\sigma 0$和$\sigma 1$是它的两个子节点。

::: definition def:psc-string-tree (二进制字符串树)
**二进制字符串树**是二进制字符串的集合$T$，使得$T$的每个成员的每个初始段都是$T$的成员。$T$的成员称为它的节点。
:::

::: lean def:psc-string-tree
:::

所以一棵非空树包含空字符串，也就是它的根。所有二进制字符串的集合是一棵树，长度不超过$5$的字符串集合也是树。不含$11$的字符串集合是一棵树：这种字符串的初始段也不含$11$。集合$\{1, 10\}$不是树，因为它不含空字符串，而空字符串是$1$的初始段。

::: definition def:psc-infinite-path (无限路径)
二进制字符串树 $T$ 的一条*无限路径*是一个由$0$和$1$组成的无限序列$b = (b_0, b_1, b_2, \dots)$，使得对每个$n$，字符串$b_0 b_1 \dots b_{n - 1}$都属于$T$。
:::

::: lean def:psc-infinite-path
:::

无限路径是从$\mathbb{N}$到$\{0, 1\}$的函数（@def:sequence）。有无限路径的树是无限的，因为它包含这条路径各种长度的初始段。该引理给出逆命题。

::: theorem thm:psc-konig (柯尼希引理)
每棵二元字符串的无限树都有一条无限路径。
:::

::: proof
称 $\sigma$ 是 $T$ 的大节点，如果 $T$ 中有无穷多个成员以 $\sigma$ 为初始段。根节点是大节点，因为 $T$ 的每个成员都以空字符串为初始段，而 $T$ 是无限的。

设$\sigma$是大节点。$T$ 中所有以$\sigma$为初始段的成员，要么就是$\sigma$本身，要么以$\sigma 0$为初始段，要么以$\sigma 1$为初始段。这三个集合的并是无限的，而第一个集合只有一个成员，所以另外两个中有一个是无限的。不妨设它是$\sigma 0$对应的集合。它非空，且它的每个成员都以$\sigma 0$为初始段，所以$\sigma 0 \in T$，于是 $\sigma 0$ 是大节点。因此每个大节点都有一个大子节点。

递归定义$b_n$：若$b_0 \dots b_{n - 1} 0$是大节点，则令$b_n = 0$；否则令$b_n = 1$。对$n$归纳，可知对每个$n$，字符串$b_0 \dots b_{n - 1}$都是大节点。空字符串是大节点；若$b_0 \dots b_{n - 1}$是大节点，则它的某个子节点是大节点，而递归选取的就是大子节点。每个大字符串都在$T$中，所以$b$是$T$中的一条无限路径。
:::

::: lean thm:psc-konig
:::

**柯尼希引理**指出：一个有无限多个节点、且每个节点只有有限多个子节点的树，必沿某条路径无限深。@fig:psc-binary-tree画出了不含$11$的字符串树，以及它的一条无限路径。这个证明并不能在有限时间内构造出这条路径。要判断一个节点是不是大节点，我们必须了解它下方无穷多个节点的信息。

::: figure fig:psc-binary-tree {fig=f2-psc-binary-tree width=0.9}
不包含$11$的二进制字符串树，画到深度$4$，$0$在左，$1$在右。每个节点标着它的字符串，含$11$的字符串不在树中（浅色）。标出的线是无限路径$0, 1, 0, 1, \dots$的开头。这条路径上的每个节点都是大节点。
:::

## 由柯尼希引理证明紧致性

设 $\Gamma$ 是变量 $p_0, p_1, \dots$ 上的公式集合。把二进制字符串 $\sigma = \sigma_0 \dots \sigma_{n - 1}$ 看作部分赋值：它对 $i < n$ 给 $p_i$ 赋值 $\sigma_i$，但不对其他变量赋值。如果 $\varphi$ 的所有变量都在 $p_0, \dots, p_{n - 1}$ 中，就说公式 $\varphi$ 被 $\sigma$ 确定。这时由 @prop:plf-coincidence，$\sigma$ 给 $\varphi$ 赋值。

$\Gamma$的*部分赋值树*是满足以下条件的字符串 $\sigma$ 的集合 $T_\Gamma$：$\Gamma$ 中没有哪个被 $\sigma$ 确定的公式在 $\sigma$ 下的值是 $0$。它是一棵树：如果 $\sigma$ 是 $\tau$ 的初始段，那么每个被 $\sigma$ 确定的公式也被 $\tau$ 以同样的值确定，所以 $\tau \in T_\Gamma$ 推出 $\sigma \in T_\Gamma$。

::: theorem thm:psc-compactness-konig (由柯尼希引理证明紧致性)
每个有限可满足的公式集合都是可满足的。
:::

::: proof
设 $\Gamma$ 是有限可满足的。我们证明 $T_\Gamma$ 在每个长度 $n$ 上都有节点。设 $\Gamma_n$ 是 $\Gamma$ 中由长度为 $n$ 的字符串确定的公式组成的集合。集合 $\Gamma_n$ 可以是无限的，但长度为 $n$ 的字符串只有 $2^n$ 个。对每个 $\varphi \in \Gamma_n$，设 $S_\varphi$ 是长度为 $n$ 的字符串中使 $\varphi$ 取值为 $1$ 的那些字符串的集合。这样的集合至多有 $2^{2^n}$ 个。对每个形如某个 $S_\varphi$ 的集合 $S$，选一个满足 $S_\varphi = S$ 的公式 $\varphi \in \Gamma_n$，并令 $\Delta$ 为所选公式组成的有限集合。那么，长度为 $n$ 的字符串属于所有满足 $\varphi \in \Gamma_n$ 的 $S_\varphi$，当且仅当它属于所有满足 $\varphi \in \Delta$ 的 $S_\varphi$。由于 $\Delta$ 是有限集，有某个赋值 $u$ 满足它。字符串 $\sigma = u(p_0) \dots u(p_{n - 1})$ 满足 $\Delta$，所以满足 $\Gamma_n$。每个被 $\sigma$ 的初始段确定的公式都属于 $\Gamma_n$，所以 $\sigma \in T_\Gamma$。

所以$T_\Gamma$是无限的，由@thm:psc-konig可知它有一条无限路径$b$。令$v(p_i) = b_i$。每个 $\varphi \in \Gamma$ 只有有限多个变量，所以它对某个$n$，被$b_0 \dots b_{n - 1}$确定。这个字符串属于$T_\Gamma$，所以 $\varphi$ 在它之下的值不是 $0$，于是 $\overline{v}(\varphi) = 1$。因此$v$满足$\Gamma$。
:::

::: lean thm:psc-compactness-konig
:::

当$\Gamma$有限时，树$T_\Gamma$是一棵搜索树。从根开始对它做深度优先搜索：一旦某个公式在该节点下为假，就剪掉该节点；搜索在第一个确定$\Gamma$中所有公式的节点处停止。@fig:psc-partial-assignments展示了一个小例子上的搜索过程，examples/F2/sat 中的函数`Branch`执行了它：

```go file=examples/F2/sat/countermodel.go region=branch
nodes++
for _, g := range at[n] {
    if g.Eval(v) == 0 {
        return false // the node is cut: a formula of Γ is false under it
    }
}
if n == len(vars) {
    return true // a branch of full length
}
for _, b := range []int{0, 1} {
    v[vars[n]] = b
    if walk(n + 1) {
        return true
    }
}
delete(v, vars[n])
return false
```

这里`at[n]`列出了在深度$n$处确定且在此之前未确定的$\Gamma$的公式。这是没有单位传播和纯文字的DPLL算法的搜索过程。

::: figure fig:psc-partial-assignments {fig=f2-psc-partial-assignments width=0.8}
$\Gamma = \{p \vee q, \neg p, q \to r\}$的变量按$p$、$q$、$r$顺序排列的部分赋值树。一个叉号标记表示该节点下$\Gamma$的公式为假，并在叉号旁写出该公式。节点$1$被$\neg p$剪除，节点$00$被$p \vee q$剪除，节点$010$被$q \to r$剪除。分支$011$（已标出）满足$\Gamma$。搜索访问了六个节点，从未进入$1$的子树。
:::

## 着色地图与平面铺砖

地图是一组国家，其中有些国家互为邻国。用四种颜色着色，就是给每个国家分配$1$、$2$、$3$、$4$中的一种颜色，使邻国颜色不同。四色定理指出：任何在平面上画出、国家连通的有限地图，都能用四种颜色着色。它的证明用计算机检查了大量情况，这里不给出。

::: example ex:psc-four-colors (无限地图)
设平面上的一个地图有可数多个国家$C_0, C_1, \dots$。对每个国家$C_i$和每种颜色$c \in \{1, 2, 3, 4\}$，取一个变量$p_{i, c}$，读作“$C_i$具有颜色$c$”。令$\Gamma$包含：对每个$i$的公式$p_{i, 1} \vee p_{i, 2} \vee p_{i, 3} \vee p_{i, 4}$，以及对每个$c \neq d$的公式$\neg (p_{i, c} \wedge p_{i, d})$。对每一对邻国$C_i$和$C_j$，令$\Gamma$包含对每个$c$的公式$\neg (p_{i, c} \wedge p_{j, c})$。$\Gamma$的任意有限子集只涉及有限多个国家。这些国家构成一个有限地图，由四色定理，它有四种着色，且这种着色满足该子集。由紧致性，$\Gamma$是可满足的，而一个满足赋值给整个地图着色。
:::

一块瓷砖是四条边各有一种颜色的单位正方形。固定一个有限的瓷砖集合。单元格是四个顶点在$\mathbb{Z}^2$中的单位正方形，每个单元格用它的左下角$(x, y)$来命名。对平面某个区域的铺砖，是在该区域的每个单元格上放一块瓷砖的副本，不旋转。有公共边的两个单元格，在这条边上的颜色必须相同。@fig:psc-tiles展示了一组三块瓷砖和一个正方形的铺砖。

::: proposition prop:psc-tiling (平面上的铺砖问题)
设一个有限的瓷砖集合能铺满每个$n \times n$的正方形，对每个整数$n \geq 1$。那么它能铺满整个平面。
:::

::: proof
设瓷砖为$t_1, \dots, t_k$。对每个单元格$(x, y)$和每个$j \leq k$，取一个变量$p_{x, y, j}$，读作“单元格$(x, y)$放的是$t_j$”。令$\Gamma$包含以下公式，对每个单元格$(x, y)$：

1. $p_{x, y, 1} \vee \dots \vee p_{x, y, k}$，以及$\neg (p_{x, y, i} \wedge p_{x, y, j})$用于$i \neq j$；
2. $\neg (p_{x, y, i} \wedge p_{x + 1, y, j})$ 当 $t_i$ 的右边缘和 $t_j$ 的左边缘颜色不同时；
3. $\neg (p_{x, y, i} \wedge p_{x, y + 1, j})$ 当 $t_i$ 的上边缘和 $t_j$ 的下边缘颜色不同时。

一个满足赋值就是平面的一个铺砖。由$\Gamma$中有限个公式只涉及有限多个单元格，而这些单元格包含在某个$n \times n$的正方形内，其中$n$取适当的值。把该正方形的一个铺砖移到适当位置，就满足这个子集。由紧致性，$\Gamma$是可满足的。
:::

::: figure fig:psc-tiles {fig=f2-psc-tiles width=0.95}
左：一组三块瓷砖，每块的每条边都有一种颜色。右：用这些瓷砖铺满一个$4 \times 4$的正方形。沿每条内部的边，相邻两个单元格的颜色相同。由@prop:psc-tiling，能铺满所有这类正方形的瓷砖集合，一定能铺满整个平面。
:::

在证明中，这些正方形不必用彼此相容的铺砖：一个$10 \times 10$正方形的铺砖不必延拓已选定的$5 \times 5$正方形的铺砖。紧致性找出平面的一个铺砖，而柯尼希引理解释了这如何做到。以$(0, 0)$为中心的、边长为$1, 3, 5, \dots$的正方形的铺砖构成一棵有限分支的树，其中一个无穷路径就是平面的一个铺砖。不存在一个算法，能对每个有限瓷砖集合判定它能否铺满平面。F5讨论这类计算理论问题。

::: check chk:psc-konig
1. 至多含两个符号$1$的二进制字符串全体是一棵树吗？它有无穷路径吗？
2. 在@fig:psc-partial-assignments中，搜索访问$00$之后哪个节点？
3. 为什么在我们的证明中，@ex:psc-four-colors的地图需要国家只有可数多个？
:::
