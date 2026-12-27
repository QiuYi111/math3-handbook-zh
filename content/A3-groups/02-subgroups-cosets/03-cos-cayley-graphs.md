---
title: 凯莱图
---

乘法表列出群的所有$n^2$乘积，对于$n = 24$而言，已有576个条目。一组生成元以少言多义。为每个元素画一个点，对每个生成元$s$，从$x$指向$xs$画一条箭头。结果是群的示意图：沿着箭头从$e$出发的路径构成生成元组成的词，该路径终点即为该词所表示的元素。

## 定义

::: definition def:cos-cayley-graph (凯莱图)
设$G$是一个群，$S$是$G$的一个子集。$G$关于生成集$S$的**凯莱图**，以$G$中的每个元素为一个顶点；对每个$x$∈$G$和每个$s$∈$S$，从$xs$到$s$画一条有向边，并标注$x$。
:::

我们为每个生成器赋予独特的颜色或线条样式。当$s^2 = e$成立时，从$x$指向$xs$的箭头与从$xs$指向$xs \cdot s = x$的箭头形成一对，我们将这对箭头画成一条无箭头的线。一条从$x$出发、遵循标记为$s_1, \dots, s_k$的箭头，并可能沿标记为$s_i$的箭头反向运行以使用$s_i^{-1}$的路径，最终到达$x s_1^{\pm 1} \cdots s_k^{\pm 1}$。因此，@prop:cos-words给出了关于这些图的第一个事实。

::: proposition prop:cos-cayley-connected (生成元与连通图)
忽略箭头的方向，$G$关于生成集$S$的凯莱图是连通的，当且仅当$S$生成$G$。
:::

::: proof
与$e$相连的顶点是$S$中的词，因此它们构成$\langle S \rangle$，通过@prop:cos-words。若$\langle S \rangle = G$，则每个顶点都与$e$相连，因此任意两个顶点可通过$e$相连。若图是连通的，则每个元素都与$e$相连，所以$\langle S \rangle = G$。
:::

从每个顶点看，图都是一样的。左乘一个元素$g$，会把顶点$x$送到$gx$，并把从$x$到$xs$的箭头变为从$gx$到$gxs$的箭头，标签不变。所以每个$g$都把整张图映到自身，保持标签不变，并把$e$送到$g$。

## 示例

当$S = \{1\}$时，$\mathbb{Z}/n$的凯莱图是由$n$个箭头组成的圈：$0 \to 1 \to \dots \to n - 1 \to 0$。这就是第 1 章中的钟，循环群也因此得名。

对于$D_n$，设它的生成元是$r$和$s$。把$r^k$标在正$n$边形的内层，把$r^k s$标在外层的同一角度上。表示$r$的箭头在$n$边形的内层从$r^k$指向$r^{k+1}$。在外层，箭头方向相反：$(r^k s) r = r^k (s r) = r^k r^{-1} s = r^{k-1} s$，这里用到了@prop:grp-dihedral-relations中的关系$sr = r^{-1}s$。表示$s$的线段连接$r^k$和$r^k s$。@fig:cos-cayley-dihedral显示了$D_6$。

::: figure fig:cos-cayley-dihedral {fig=a3-cos-cayley-dihedral width=0.55}
$D_6$关于生成元$r$（箭头）和$s$（虚线）的凯莱图。箭头在旋转的内六边形上逆时针走，在反射的外六边形上顺时针走。
:::

一个群有许多生成集，每个生成集对应一个图。@fig:cos-cayley-s3中画出了$S_3$两次。对于$(1\ 2\ 3)$和$(1\ 2)$，图形是$D_3$的图，即两个三角形，箭头方向相反。对于两个对换$(1\ 2)$和$(2\ 3)$，图形是一个六边形，其边交替使用两个生成元。绕六边形走一圈得到$(1\ 2)(2\ 3)(1\ 2)(2\ 3)(1\ 2)(2\ 3) = e$，这是两个生成元之间的关系。

::: figure fig:cos-cayley-s3 {fig=a3-cos-cayley-s3 width=0.95}
$S_3$的两个凯莱图。左图的生成元是$(1\ 2\ 3)$（箭头）和$(1\ 2)$（虚线）。右图的生成元是$(1\ 2)$（实线）和$(2\ 3)$（虚线）。一条边把$x$与$x$乘以生成元所得的顶点连起来。
:::

整数对的加法群$\mathbb{Z}^2$由$(1, 0)$和$(0, 1)$生成。它的凯莱图是@fig:cos-cayley-z2的方格网。每个小方格闭合，因为$x + (1, 0) + (0, 1) = x + (0, 1) + (1, 0)$。在左边@fig:cos-cayley-s3中的$S_3$的图中，“先$(1\ 2\ 3)$，再$(1\ 2)$”的路径与另一顺序的路径终点不同：该群是非交换的。

::: figure fig:cos-cayley-z2 {fig=a3-cos-cayley-z2 width=0.85}
$\mathbb{Z}^2$的凯莱图，其中$(1, 0)$画成向右的箭头，$(0, 1)$画成向上的虚线箭头。从$(0, 0)$出发的两条加粗路径以不同顺序走同样的步，终点相同，都是$(2, 1)$。
:::

## 四元数群

哈密顿四元数构成一个8阶群，且它不是$D_4$。

::: definition def:cos-quaternion (四元数群)
**四元数群** $Q_8$是集合 $\{1, -1, i, -i, j, -j, k, -k\}$，其运算由下列规则给出
$$ i^2 = j^2 = k^2 = -1, \qquad ij = k, \quad jk = i, \quad ki = j, \qquad ji = -k, \quad kj = -i, \quad ik = -j , $$ {#eq:cos-quaternion-rules}
其中$1$是单位元，$-1$与每一个元素可交换，$(-1)^2 = 1$，且$-x$表示$(-1)x$。
:::

从规则中看不出乘积满足结合律。用一个模型可以说明这一点。取$2 \times 2$复矩阵：
$$ \mathbf{1} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad \mathbf{i} = \begin{bmatrix} i & 0 \\ 0 & -i \end{bmatrix}, \quad \mathbf{j} = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \quad \mathbf{k} = \begin{bmatrix} 0 & i \\ i & 0 \end{bmatrix} , $$
矩阵内部包含$i^2 = -1$。简单的计算可得$\mathbf{i}^2 = \mathbf{j}^2 = \mathbf{k}^2 = -\mathbf{1}$、$\mathbf{i}\mathbf{j} = \mathbf{k}$、$\mathbf{j}\mathbf{k} = \mathbf{i}$和$\mathbf{k}\mathbf{i} = \mathbf{j}$，其余规则由此推导得出。因此，八个矩阵$\pm\mathbf{1}$、$\pm\mathbf{i}$、$\pm\mathbf{j}$、$\pm\mathbf{k}$按照规则@eq:cos-quaternion-rules相乘。它们在乘法下封闭，且矩阵乘法满足结合律。所以$Q_8$是一个群，是可逆复数矩阵$2 \times 2$的一个子群。

在$Q_8$中，元素$-1$的阶为2，六个元素$\pm i$、$\pm j$、$\pm k$的阶均为4，因为它们的平方是$-1$。所以$Q_8$有一个阶为2的元素，而$D_4$有五个。由@prop:grp-isomorphism-invariants得$Q_8 \not\cong D_4$。两个群的阶都是8，且都不是阿贝尔群，因为$ij = k \neq -k = ji$。该群由$i$和$j$生成，满足$k = ij$和$-1 = i^2$。

## 计算一个生成子群

凯莱图为有限群中求$\langle S \rangle$提供了一个算法：从$e$出发，沿着箭头走，直到没有新元素出现。这是图中的广度优先搜索。第1章里，闭包是在左边作乘法；而程序包`subgroups`像图的箭头那样在右边作乘法，并且使用凯莱表的指标。

::: algorithm alg:cos-closure (由一个集合生成的子群)
1. 把$e$放进列表$L$，并标记为已看过
2. 对于$L$中的每一个元素$x$，按顺序
3. | 对$S$中的每个生成元$g$，令$y = xg$
4. | | 若$y$尚未看过，就把它标记为已看过，并加到$L$的末尾
5. 返回 $L$
:::

```go file=examples/A3/subgroups/subgroups.go region=closure
seen := map[int]bool{0: true}
found := []int{0}
for next := 0; next < len(found); next++ {
    x := found[next]
    for _, g := range gens {
        y := t[x][g] // first g, then x
        if !seen[y] {
            seen[y] = true
            found = append(found, y)
        }
    }
}
```

$L$的每个元素都是生成元的乘积，因此$L \subseteq \langle S \rangle$。每个生成元的乘积$g_1 \cdots g_k$都可由$g_1 \cdots g_{k-1}$沿一条箭头到达，因此通过$k$的归纳法可知它属于$L$。由于群是有限的，@prop:cos-finite-subgroup表明这些乘积构成$\langle S \rangle$。此项工作是对$\langle S \rangle$中每个元素与每个生成元的配对进行一次表查找。

::: check chk:cos-cayley-graphs
1. 画出$\mathbb{Z}/6$关于生成元$S = \{2, 3\}$的凯莱图。它连通吗？
2. 在@fig:cos-cayley-dihedral中的$D_6$图上，从$e$出发沿路径$r, r, s, r$行走，会结束于何处？
3. 计算$ij$、$ji$和$(ij)^2$，其中元素皆在$Q_8$中。
:::
