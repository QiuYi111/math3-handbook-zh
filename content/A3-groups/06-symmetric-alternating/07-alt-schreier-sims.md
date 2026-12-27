---
title: Schreier-Sims 算法
---

@sec:alt-puzzles中的魔方群由六个生成元生成，其元素超过 $4 \cdot 10^{19}$个。没有计算机能列出它们。然而，一个短程序能在约一秒内求出该群的阶，并判定给定置换是否属于该群。思路是把群分解成一条稳定子链，并逐个轨道计数，每一步都使用第4章的轨道算法。

## 稳定子链

::: definition def:alt-stabilizer-chain (稳定化链)
令 $G$ 是有限集合 $X$ 上的一个置换群。$G$ 的 [基]{.idx} 是 $X$ 的一些点组成的一个列表 $b_1, \dots, b_k$，使得 $G$ 中只有单位元固定所有这些点。这个基的**稳定子链**是
$$ G = G_0 \geq G_1 \geq \cdots \geq G_k = \{e\} , $$
其中 $G_i$是 $G$中固定 $b_1, \dots, b_i$的元素集合。因此 $G_i$是 $b_i$在 $G_{i-1}$中的稳定子。$b_i$在 $G_{i-1}$作用下的轨道是第 $i$个基本轨道 $O_i$。
:::

@fig:alt-stabilizer-chain展示了立方体24种旋转作用于其8个顶点的链式结构。第一个基点是顶点1，其轨道为所有8个顶点。稳定子$G_1$是关于通过顶点1的对角线的三个旋转构成的群。第二个基点是与顶点1相邻的顶点2，它在$G_1$作用下的轨道是集合$\{2, 4, 5\}$，即三个邻接顶点。一个保持顶点1和顶点2不变的旋转会固定整个立方体，因此$G_2 = \{e\}$，且$24 = 8 \cdot 3$。

::: figure fig:alt-stabilizer-chain {fig=a3-alt-stabilizer-chain width=0.85}
立方体旋转的稳定子链。左图：基点1和2，以及2在1的稳定子作用下的轨道 $\{2, 4, 5\}$。右图：链 $G \geq G_1 \geq G_{12} = \{e\}$，各步的轨道大小为8和3。
:::

::: proposition prop:alt-chain-order (由链求阶)
对于如 @def:alt-stabilizer-chain所示的稳定子链，
$$ |G| = |O_1| \cdot |O_2| \cdots |O_k| . $$ {#eq:alt-chain-order}
:::

::: proof
由 @thm:act-orbit-stabilizer，当 $G_{i-1}$作用于 $X$时，稳定子 $G_i$（即 $b_i$的稳定子）在 $G_{i-1}$中的指数为 $|O_i|$。所以对每个 $i$都有 $|G_{i-1}| = |O_i| \cdot |G_i|$。将这些等式对 $i = 1, \dots, k$相乘，并利用 $|G_k| = 1$，得 @eq:alt-chain-order。
:::

对每个层 $i$ 和每个点 $y \in O_i$，选取满足 $u^{(i)}_y(b_i) = y$ 的元素 $u^{(i)}_y \in G_{i-1}$，并取 $u^{(i)}_{b_i} = e$。这些元素构成第 $i$ 层的 [横截集]{.idx}。@alg:act-orbit 的 Schreier 向量给出这些元素：第 4 章的函数 `Transversal` 沿着向量从 $y$ 追溯回 $b_i$，并在途中乘以生成元。

## 筛选

带横截系的稳定子链可以检验 $X$的一个置换 $g$是否属于 $G$。若 $g \in G$，则 $g(b_1)$是 $O_1$中的点，且 $(u^{(1)}_{g(b_1)})^{-1} g$固定 $b_1$，所以它属于 $G_1$。沿链重复这一过程。

::: algorithm alg:alt-sift (筛选)
输入：带横截系的 $G$的稳定子链，以及 $X$的一个置换 $g$。输出：是否 $g \in G$。

1. 填入$h = g$。
2. 对于$i = 1, \dots, k$：
   | 设 $y = h(b_i)$。若 $y \notin O_i$，停止：$g \notin G$。否则将 $h$ 替换为 $(u^{(i)}_y)^{-1} h$。
3. 返回 $g \in G$，当且仅当 $h = e$。
:::

在软件包 `schreiersims`中，层级从0开始编号，循环如下。

```go file=examples/A3/schreiersims/schreiersims.go region=sift
for i := start; i < len(c.Base); i++ {
    y := h[c.Base[i]]
    if !c.inOrbit(i, y) {
        return h, i // h is not in G_i
    }
    u := c.transversal(i, y)
    h = perm.Mul(u.Inv(), h) // now h fixes Base[i]
}
```

若 $g \in G$，则在第 $i$步之前，元素 $h$属于 $G_{i-1}$，所以 $h(b_i) \in O_i$，且该步之后 $h$固定 $b_i$并属于 $G_i$。最后 $h \in G_k = \{e\}$。反之，若筛选通过所有层级并以 $h = e$结束，则
$$ g = u^{(1)} u^{(2)} \cdots u^{(k)} $$ {#eq:alt-sift-product}
其中 $u^{(i)}$ 是在第 $i$ 层所用的横截集元素，所以 $g \in G$。@eq:alt-sift-product 中的因子由 $g$ 确定：$u^{(1)}$ 是点 $g(b_1)$ 对应的元素，依此类推沿链向下确定。因此 $G$ 的每个元素都恰好有这样一种表达式，这是 @prop:alt-chain-order 的第二个证明。筛分需要 $k$ 步，每一步都是置换的乘积，无论 $G$ 多大。

## 施雷尔引理

要建立一条链，我们需要每个稳定子 $G_i$的生成元，但只给出了 $G$的生成元。施赖埃尔引理从群的生成元和一个横截系出发，给出稳定子的生成元。

::: lemma lem:alt-schreier (施雷尔引理)
设$H = \langle S \rangle$是$X$的一个有限置换群，设$b \in X$，且设$O = H \cdot b$。对每个$y \in O$，令$u_y \in H$满足$u_y(b) = y$，且满足$u_b = e$。则稳定子$H_b$由[施雷尔生成元]{.idx}生成。
$$ u_{s(y)}^{-1}\, s\, u_y \qquad (s \in S,\ y \in O) . $$
:::

::: proof
每个施赖埃尔生成元都固定 $b$：$u_y$把 $b$映到 $y$，然后 $s$把 $y$映到 $s(y)$，而 $u_{s(y)}^{-1}$把 $s(y)$映回 $b$。所以它们属于 $H_b$。

反之，设 $h \in H_b$。由于 $H$是有限的，生成元的逆是一个幂，因此 $h = s_m \cdots s_2 s_1$中所有 $s_j \in S$成立。设 $y_0 = b$和 $y_j = s_j(y_{j-1})$，则 $y_m = h(b) = b$。然后
$$ h = \bigl(u_{y_m}^{-1} s_m u_{y_{m-1}}\bigr) \cdots \bigl(u_{y_2}^{-1} s_2 u_{y_1}\bigr) \bigl(u_{y_1}^{-1} s_1 u_{y_0}\bigr) , $$
因为中间的因子 $u_{y_j} u_{y_j}^{-1}$相消，两端的因子是 $u_{y_m}^{-1} = u_b^{-1} = e$和 $u_{y_0} = u_b = e$。每个括号都是施赖埃尔生成元，因为 $y_j = s_j(y_{j-1})$。
:::

对于 @fig:alt-stabilizer-chain中的魔方，取 $b = 1$，有8个点 $y$和少数几个生成元 $s$，因此引理给出群 $G_1$（阶为3）的几十个施赖埃尔生成元。其中大多数是 $e$，其余许多也重复。施赖埃尔-西姆斯算法通过筛选去掉冗余的生成元。

## 算法

算法维护一个基点表 $b_1, \dots, b_k$，并对每个层级 $i$维护一个集合 $S_i$，其中的元素属于 $G$且固定 $b_1, \dots, b_{i-1}$。令 $H_i = \langle S_i \rangle$，其轨道为 $O_i = H_i \cdot b_i$，横截系由 @alg:act-orbit给出。目标是使对每个 $i$都有 $H_i = G_{i-1}$。如果层级 $i$的每个施赖埃尔生成元经过层级 $i + 1, \dots, k$的筛选后都以 $e$结束，就称层级 $i$完成。

::: algorithm alg:alt-schreier-sims (施赖埃尔-西姆斯算法)
输入：置换群 $G$ 的生成元，作用在有限集合 $X$ 上。输出：$G$ 的一个基和一条稳定子链。

1. 选取基点，使得每个生成元都移动某个基点。设$S_1$为生成元，设$S_i$包含固定$b_1, \dots, b_{i-1}$的生成元。
2. 令 $i = k$，即最后一层。
3. 当 $i \geq 1$时：
   | 若水平$i$已完成，则将$i$减1。否则，取水平$i$的一个Schreier生成元，其筛选过程不以$e$结束，并令$r \neq e$为其余数，即筛选停止的位置$h$，位于水平$j > i$上。若$j = k + 1$成立，即筛选经过了所有层级，则添加一个由$r$移动的点作为新的基点$b_{k+1}$。将$r$加入$S_{i+1}, \dots, S_j$，并设$i = j$。
4. 返回基和集合 $S_i$。
:::

```go file=examples/A3/schreiersims/schreiersims.go region=schreiersims
i := len(c.Base) - 1
for i >= 0 {
    r, j, ok := c.schreier(i)
    if ok {
        i-- // level i is complete
        continue
    }
    if j == len(c.Base) {
        c.addLevel(moved(r)) // r fixes every base point
    }
    for l := i + 1; l <= j; l++ {
        c.Gens[l] = append(c.Gens[l], r)
        c.update(l)
    }
    i = j
}
```

*为何成立。* 余数$r$固定$b_1, \dots, b_{j-1}$，因此可以加入$S_{i+1}, \dots, S_j$。当循环离开第$i$层时，第$i, \dots, k$层已完成。由底层向上归纳可知，第$i + 1, \dots, k$层构成$H_{i+1}$的稳定链，因此逐层筛检可判断元素是否属于$H_{i+1}$。第$i$层的完备性说明每个施雷尔生成元都在$H_{i+1}$中，因此$b_i$在$H_i$中的稳定子包含于$H_{i+1}$（由@lem:alt-schreier可得）。另一包含关系成立，因为$S_{i+1}$中的元素固定$b_i$且属于$H_i$。循环结束时，$H_1 = G$成立且每层都已完成，因此得到$G$的稳定链。

*为何停止。* 新增的$r$在筛检停止的第$j$层不属于$H_j$，或$j = k + 1$且$H_{k+1}$为$\{e\}$。因此每步使某个群$H_j$严格变大，且不使任何群变小。由于基点互不相同，层数最多为$|X|$，且每个$|H_j|$整除$|G|$。所以循环会停止。

程序包`schreiersims`的函数`New`运行该算法，`Order`返回各轨道大小（按@prop:alt-chain-order计算）的乘积。`Contains`对置换进行筛检。

## 谜题，经计算

测试`TestRubik`为@fig:alt-rubik-net的六个面转动建立链。基点有 18 个面块，基本轨道的大小为
$$ 24,\ 21,\ 18,\ 15,\ 24,\ 12,\ 9,\ 6,\ 22,\ 20,\ 18,\ 16,\ 14,\ 12,\ 10,\ 8,\ 6,\ 2 . $$
它们的乘积是$43\,252\,003\,274\,489\,856\,000$，所以@sec:alt-puzzles中的上界是魔方群的阶。该测试还筛检了扭转$(1\ 9\ 35)$和翻转$(2\ 34)$，并发现它们不在群中，这与不变量一致。作为对照，它检验了$U$与右面转动的交换子筛检到$e$。在小型计算机上，该测试约需一秒。

测试`TestFifteen`让空白格依次绕棋盘上的九个 2×2 方块各走一圈，每圈都从空白格的初始位置出发并返回，如@sec:alt-puzzles所示。每圈是一个 3-循环。这条链给出阶$15!/2 = 653\,837\,184\,000$。因此这些圈生成一个阶为$|A_{15}|$的群，它由 15 个方格上所有偶排列组成（依据@prop:alt-fifteen-puzzle），即$A_{15}$。凡是空白格回到原位且排列为偶的摆法都可到达，奇排列则不可到达。

同一个程序包还检验本章的较小事实：$\langle (1\ 2), (1\ 2\ \dots\ n) \rangle$的阶为$n!$，3-循环$(1\ 2\ k)$生成一个阶为$n!/2$的群，二面体群的阶为$2n$，其中$n \leq 9$。采用随机元素并改进了计算量上界的现代算法，见 Seress [@seress2003] 的著作。

::: check chk:alt-schreier-sims
1. 一个置换群的稳定链的轨道大小依次为 5、4、3。它的阶是多少？它可能是 5 个点上的哪个置换群？
2. 在@fig:alt-stabilizer-chain的立方体中，为何顶点2在$G_1$作用下的轨道不是整个$\{2, \dots, 8\}$？
3. 在@lem:alt-schreier中，令$H = \langle (1\ 2\ 3) \rangle$和$b = 1$，满足$u_1 = e$，以及$u_2 = (1\ 2\ 3)$和$u_3 = (1\ 3\ 2)$。计算三个施雷尔生成元。
:::
