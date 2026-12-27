---
title: 图的临界群
---

## 图上的芯片

设 $G$ 是顶点为 $1, \dots, n$ 的连通图，无自环，$L$ 是其拉普拉斯矩阵（@def:graph-laplacian）：$L = D - A$，其中对角线上是各顶点的度数，每条边对应一个 $-1$。在每个顶点上放一些芯片。用向量 $c \in \mathbb{Z}^n$ 记录芯片数，称为一个配置。

::: definition def:pidm-chip-firing (芯片发射)
对 $G$ 的顶点 $v$ **发射**，就是沿 $v$ 处的每条边从 $v$ 移走一个芯片：$v$ 失去 $\deg v$ 个芯片，而 $v$ 的每个邻点得到 1 个芯片。在配置上，对 $v$ 发射是映射 $c \mapsto c - Le_v$。反复发射的过程称为**芯片发射**。
:::

::: lean def:pidm-chip-firing
:::

如果顶点 $v$ 发射 $f_v$ 次，无论顺序如何，结果都是 $c - Lf$，其中 $f = (f_1, \dots, f_n)$，因为这些操作可以相加。芯片总数保持不变，因为 $L$ 的各列之和为 $0$。@fig:pidm-chip-firing 把圈 $C_5$ 发射五次。

::: figure fig:pidm-chip-firing {fig=a6-pidm-chip-firing width=0.95}
在循环图$C_5$上进行芯片发射，顶点为$0, \dots, 4$，初始时四个芯片位于顶点$0$。每次发射时标记发射的顶点：顶点$0$、$0$、$1$、$4$、$0$依次发射，对应的配置分别为$(4, 0, 0, 0, 0)$、$(2, 1, 0, 0, 1)$、$(0, 2, 0, 0, 2)$、$(1, 0, 1, 0, 2)$、$(2, 0, 1, 1, 0)$和$(0, 1, 1, 1, 1)$。最后一种状态是$c - Lf$，其中包含$f = (3, 1, 0, 0, 1)$个芯片，且没有任何顶点拥有足够多的芯片来继续发射。
:::

从$c$出发，所能到达的所有构型都在陪集$c + L\mathbb{Z}^n$中。如果允许芯片数为负，发射也可以反向进行，即通过负的$f$实现。于是，“哪些构型是等价的？”这个问题就成了关于模$\mathbb{Z}^n / L\mathbb{Z}^n$的问题。

## 临界群

固定一个顶点$q$，设$L_q$是删去$L$中$q$所在的行和列后得到的矩阵，即约化拉普拉斯矩阵。

::: definition def:pidm-critical-group (临界群)
$G$的**临界群**是$K(G) = \mathbb{Z}^{n-1} / L_q\mathbb{Z}^{n-1}$。
:::

::: lean def:pidm-critical-group
:::

::: theorem thm:pidm-critical-order (临界群的阶数) {lean="none: the proof needs the matrix tree theorem, which Mathlib does not have"}
设$G$是一个有$n \geq 2$个顶点的连通图。

1. 每个顶点对应 $\mathbb{Z}^n / L\mathbb{Z}^n \cong \mathbb{Z} \oplus \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$、$q$。
2. $L_q$是正定的，所以$\det L_q > 0$。
3. $K(G)$是有限群，阶为$\det L_q$，并且它是$\mathbb{Z}^n / L\mathbb{Z}^n$的挠子模。因此，在同构意义下，它与$q$无关。
:::

::: proof
1. 设$s: \mathbb{Z}^n \to \mathbb{Z}$为各分量之和的映射，并设$S_0 = \ker s$。映射$s$是满射，且$\mathbb{Z}^n = S_0 \oplus \mathbb{Z}e_q$。$L$的每一列之和都是$0$，所以$L\mathbb{Z}^n \subseteq S_0$且$\mathbb{Z}^n / L\mathbb{Z}^n \cong S_0 / L\mathbb{Z}^n \oplus \mathbb{Z}$。映射$\delta: S_0 \to \mathbb{Z}^{n-1}$删去第$q$个分量，它是一个同构，因为该分量等于其余各分量之和的相反数。$L$的每一行之和也都是$0$，所以$L$的列$q$等于其余各列之和的相反数，且$L\mathbb{Z}^n$由满足$v \neq q$的列$Le_v$张成。映射$\delta$把$Le_v$映到$L_q$的第$v$列。因此$\delta$把$L\mathbb{Z}^n$满射到$L_q\mathbb{Z}^{n-1}$上，且$S_0 / L\mathbb{Z}^n \cong \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$。

2. 设$x \in \mathbb{R}^{n-1}$，令$\hat{x} \in \mathbb{R}^n$由$x$在第$q$个位置填入$0$得到。那么由@prop:laplacian-form可得$x^{\mathsf T}L_qx = \hat{x}^{\mathsf T}L\hat{x} = \sum_{\text{edges } \{i, j\}} (\hat{x}_i - \hat{x}_j)^2 \geq 0$。如果和为$0$，那么$\hat{x}$在每条边上都不变，所以在连通图$G$上不变；又因$\hat{x}_q = 0$，故$\hat{x} = 0$。因此$L_q$是正定的。它的特征值都为正，所以它们的乘积$\det L_q$也为正。

3. 设$PL_qQ = \operatorname{diag}(d_1, \dots, d_{n-1})$为Smith标准形。则$\det P \det Q = \pm 1$，所以$d_1 \cdots d_{n-1} = \pm\det L_q \neq 0$；由@eq:pidm-presented可知，$K(G) \cong \bigoplus \mathbb{Z}/d_i$，这是一个阶为$|d_1 \cdots d_{n-1}| = \det L_q$的群。在$\mathbb{Z} \oplus K(G)$中，挠子模是$0 \oplus K(G)$。模的同构把挠子模映到挠子模，所以由第1部分可知：对每个$q$，$K(G)$都同构于$\mathbb{Z}^n / L\mathbb{Z}^n$的挠子模。
:::

对于边为$12$、$23$、$34$、$41$、$13$，带对角线@ex:lap-square的正方形，删去顶点$4$得到
$$ L_4 = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 3 \end{pmatrix}, \qquad \det L_4 = 8 , $$
删除顶点$2$会得到一个行列式为$8$的不同矩阵。矩阵$L_4$的元素$-1$都是单位元，因此$\Delta_1 = 1$，且$\Delta_2 = 1$也是如此。事实上，行$1, 2$与列$2, 3$的余子式是$1 + 2 = 3$，行$1, 2$与列$1, 2$的余子式是$5$。所以$K(G) \cong \mathbb{Z}/8$。@exr:pidm-square-diagonal通过若干次操作找到了这个结果。

::: algorithm alg:pidm-critical (图的临界群) {lean="none: the proof that the method is correct rests on the order of the critical group, which is not in Lean yet"}
输入：顶点为$1, \dots, n$的连通图$G$，由边列表给出。输出：图$K(G)$的不变因子$d_i > 1$以及它的阶。

1. 根据边构建$L = D - A$，删去顶点$n$所在的行和列
2. 用@alg:snf-smith求$L_n$的Smith标准形
3. 返回大于$1$的对角元，以及它们的乘积
:::

`examples/A6/pidwork`中的第2步和第3步，其中软件包`smith`的`StructureOf`返回一个表示的不变因子：

```go file=examples/A6/pidwork/pidwork.go region=critical
st := smith.StructureOf(g.Reduced(g.N - 1))
order := big.NewInt(1)
for _, d := range st.Invariant {
    order.Mul(order, d)
}
return st.Invariant, order
```

## 圈与完全图

::: proposition prop:pidm-cycle (圈的临界群) {lean="none: the proof needs the Smith form of the reduced Laplacian of the cycle, a long computation that is not in Lean yet"}
对于$n \geq 3$，$K(C_n) \cong \mathbb{Z}/n$。
:::

::: proof
删去圈$1, 2, \dots, n$的顶点$n$。矩阵$L_n$是$(n-1) \times (n-1)$矩阵：对角线上是$2$，紧邻对角线的上下两条斜线上是$-1$，其余位置是$0$，因为顶点$1, \dots, n - 1$构成一条路。删去它的第一行和最后一列。剩下的是对角线上全为$-1$的上三角矩阵，所以其行列式为$\pm 1$，且$\Delta_{n-2} = 1$。因此$d_1 = \dots = d_{n-2} = 1$。沿最后一行展开可知，这个$m$阶三对角矩阵的行列式$t_m$满足$t_m = 2t_{m-1} - t_{m-2}$，其中$t_1 = 2$且$t_2 = 3$，所以$t_m = m + 1$且$\det L_n = n$。于是$d_{n-1} = n$且$K(C_n) \cong \mathbb{Z}/n$。
:::

::: proposition prop:pidm-complete (完全图的临界群) {lean="none: the proof needs the Smith form of the reduced Laplacian of the complete graph, a long computation that is not in Lean yet"}
当$n \geq 2$时，$K(K_n) \cong (\mathbb{Z}/n)^{n-2}$。
:::

::: proof
$K_n$的每个顶点度数都是$n - 1$，所以$L_q = nI - J$，它是$n - 1$阶矩阵，其中$J$是全1矩阵。$L_q$的每一行之和为$(n - 1) - (n - 2) = 1$。把其余各列都加到第$1$列上。于是第$1$列全为1，第$1$行为$(1, -1, \dots, -1)$。将其余各行$i$都减去第$1$行：在第$i$列得到$(n - 1) - (-1) = n$，在第$1$列得到$0$，其余位置得到$-1 - (-1) = 0$。再把第$1$列加到其余各列上，消去第$1$行的其他元素。得到的就是$\operatorname{diag}(1, n, \dots, n)$，其中$n - 2$个对角元为$n$，它已是Smith标准形。
:::

@fig:pidm-critical给出了$K_4$。它的群$(\mathbb{Z}/4)^2$的阶为$16$。

::: figure fig:pidm-critical {fig=a6-pidm-critical width=0.9}
左：完全图$K_4$，其中顶点$4$被选作$q$。中：它的约化拉普拉斯矩阵$L_4$，对角线上为$3$，其余位置为$-1$，以及它的Smith标准形$\operatorname{diag}(1, 4, 4)$。右：临界群$\mathbb{Z}/4 \oplus \mathbb{Z}/4$，它是含$16$个元素的$4 \times 4$网格。
:::

## 稳定构型与重复构型

群$K(G)$有芯片模型。把顶点$q$作为汇点：汇点永不发射，只收集芯片。如果对其他顶点上的配置$c \geq 0$，对每个$v \neq q$都有$c_v < \deg v$，那么这个配置是稳定的，此时除$q$以外没有顶点可以发射。要使$c$稳定，只要存在满足$c_v \geq \deg v$的顶点，就发射这些顶点$v \neq q$。

::: proposition prop:pidm-stabilize (稳定化过程会停止) {lean="none: the proof that chip firing stops needs a potential argument on the graph, a long argument that is not in Lean yet"}
设$G$连通。从任意配置$c \geq 0$出发，只要满足$c_v \geq \deg v$，就允许发射顶点$v \neq q$；任何这样的发射序列都经有限次发射后停止。
:::

::: proof
假设发射无限进行下去。除$q$以外的顶点最多持有初始芯片总数$N$，因为到达$q$的芯片会留在那里。某个顶点$v$无限次发射。于是$v$的每个邻点$w$都会收到无限多个芯片。若$w \neq q$，它任意时刻最多持有$N$个芯片，所以它也必须无限次发射。沿着从$v$到$q$的一条路径，可以找到一个与$q$相邻、且无限次发射的顶点，每次发射都会送一个芯片给$q$。这样$q$收集到的芯片就超过$N$，这是不可能的。
:::

一次发射过程结束时达到的稳定构型与发射顺序无关，每个顶点发射的次数也与顺序无关。这就是 Dhar 的阿贝尔性质 [@dhar1990]，这里不予证明。

::: definition def:pidm-recurrent (重复构型) {lean="none: the definition rests on the fact that stabilization stops, which is not in Lean yet"}
设$c$是顶点$v \neq q$上的稳定构型。如果下面的测试成功，就称它是*重复的*：给每个$c_v$加上从$v$到$q$的边数，然后稳定化。如果每个顶点$v \neq q$都恰好发射一次，测试就成功。
:::

这是 Dhar 的燃烧测试。名字来自从$q$开始的火。当一个顶点的芯片数不少于尚未被火到达的相邻边数时，这个顶点就会燃烧。当火烧到每个顶点时，构型$c$是重复的。

::: theorem thm:pidm-recurrent-group (重复构型) {lean="none: the proof rests on recurrent configurations and on the order of the critical group, which are not in Lean yet"}
设$G$连通，汇点为$q$。在$\mathbb{Z}^{n-1}$中，模$L_q\mathbb{Z}^{n-1}$的每个陪集恰好含有一个重复构型。因此，重复构型的个数是$|K(G)| = \det L_q$。
:::

这里不证明这个定理；见[@biggs1999]和@exr:pidm-sandpile。在汇点为$4$的圈$C_4$上，稳定构型在每个顶点$1, 2, 3$上放$0$或$1$个芯片。重复构型是至多有一个顶点为空的四个构型（@exr:pidm-cycle-four），这与$K(C_4) \cong \mathbb{Z}/4$一致。在顶点为$0, \dots, 4$、汇点为$4$的$C_5$上，顶点$0, 1, 2, 3$上的构型$(3, 0, 1, 0)$不是稳定的；让顶点$0$发射一次后就变成$(1, 1, 1, 0)$，它是稳定的。

::: check chk:pidm-critical
1. 求以$q$为端点的三个顶点构成的路的约化拉普拉斯矩阵，以及它的临界群。
2. 在以$3$为汇点的$K_3$上，列出所有稳定构型和其中的重复构型。
3. 证明：把$G$的每个顶点各发射一次，包括顶点$q$，每个构型都保持不变。
:::
