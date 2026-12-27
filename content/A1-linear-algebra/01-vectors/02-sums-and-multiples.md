---
title: 和与倍数
---

先走移动$\mathbf{u} = (2, 1)$，再走移动$\mathbf{v} = (1, 3)$。最后在起点以东$2 + 1 = 3$、以北$1 + 3 = 4$，到达$(3, 4)$。如果先走$\mathbf{v}$，再走$\mathbf{u}$，终点相同。@fig:vector-sum-parallelogram画出了两条路径。它们是一个平行四边形的两条边，结果是它的对角线。

::: figure fig:vector-sum-parallelogram {fig=a1-parallelogram width=0.6}
平行四边形法则适用于$\mathbf{u} = (2, 1)$和$\mathbf{v} = (1, 3)$。在（a）中，$\mathbf{v}$的起点位于$\mathbf{u}$的终点；在（b）中，顺序相反。两条路径均到达$(3, 4)$。在（c）中，两条路径构成平行四边形的两边，其对角线为$\mathbf{u} + \mathbf{v}$。
:::

现在把移动$\mathbf{v}$走两次。你向东走$2 \cdot 1 = 2$，向北走$2 \cdot 3 = 6$：箭头方向不变，长度变成两倍。把$\mathbf{v}$倒着走得到$(-1, -3)$。这两种走法都是把每一项乘以一个数。

::: definition def:sum-and-multiple (和与数乘)
设$\mathbf{u} = (u_1, \dots, u_n)$和$\mathbf{v} = (v_1, \dots, v_n)$是$\mathbb{R}^n$中的向量，$c$是实数。$\mathbf{u}$与$\mathbf{v}$的和，以及$\mathbf{v}$乘以$c$的**数乘**，都是向量
$$ \mathbf{u} + \mathbf{v} = (u_1 + v_1, \dots, u_n + v_n), \qquad c\mathbf{v} = (c v_1, \dots, c v_n). $$
:::

在线性代数中，乘向量的实数叫[标量]{.idx}。所有项都是 0 的向量叫**零向量**$\mathbf{0}$；它的箭头没有长度，也没有方向。$\mathbf{v}$的相反数是$-\mathbf{v} = (-1)\mathbf{v}$，差是$\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$。

差值也有图示。由于$\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$，向量$\mathbf{u} - \mathbf{v}$是从$\mathbf{v}$的终点指向$\mathbf{u}$的终点的移动。这又是@sec:arrows-and-lists的规则：从$P$到$Q$的箭头表示$Q - P$。

::: example ex:sums-and-multiples (和与倍数)
对于$\mathbf{u} = (2, 1)$和$\mathbf{v} = (1, 3)$：
$$ \mathbf{u} + \mathbf{v} = (3, 4), \quad \mathbf{u} - \mathbf{v} = (1, -2), \quad 2\mathbf{u} = (4, 2), \quad -\tfrac12 \mathbf{v} = (-\tfrac12, -\tfrac32). $$
在$\mathbb{R}^3$，$(1, 0, 2) + 3(0, 1, -1) = (1, 3, -1)$。
:::

@fig:scalar-multiples展示了某个向量的倍数。正倍数指向相同方向，负倍数指向相反方向，且$0\mathbf{v} = \mathbf{0}$。所有倍数共同填满经过原点且沿$\mathbf{v}$方向的直线。

::: figure fig:scalar-multiples {fig=a1-scalar-multiples width=0.75}
向量$\mathbf{v} = (2, 1)$的倍数$c\mathbf{v}$，其中$c = -2, -1, 0, \tfrac12, 1, 2, \tfrac52$。每个箭头的终点都在过原点的同一条直线上；负数$c$会把箭头掉转方向。
:::

你不能将$(1, 2)$和$(1, 2, 3)$相加：定义要求两个向量具有相同数量的分量，而$(1, 2)$没有第三个分量可以与3相加。

## 向量运算的法则

和与倍数逐项运算，因此服从数的运算法则。我们列出八条规则。第四章将这八条规则作为向量空间的定义，因此最好能记住它们的名称。

::: proposition prop:vector-arithmetic (向量运算的法则)
设$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为$\mathbb{R}^n$中的向量，设$c$、$d$为实数，则：

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.
:::

::: proof
两个向量的每一项都相等时，它们相等（@def:vector）。所以我们对每个$i$（从 1 到$n$），比较两边第$i$项。对规则 1，$\mathbf{u} + \mathbf{v}$的第$i$项是$u_i + v_i$，$\mathbf{v} + \mathbf{u}$的第$i$项是$v_i + u_i$；由实数加法的交换律，它们相等。对规则 7，$c(\mathbf{u} + \mathbf{v})$的第$i$项是$c(u_i + v_i)$，$c\mathbf{u} + c\mathbf{v}$的第$i$项是$c u_i + c v_i$；由实数乘法对加法的分配律，它们相等。其余 6 条规则同理，每一项都对应一条实数运算规则。规则 2 用加法结合律，规则 3 用$v_i + 0 = v_i$，规则 4 用$v_i + (-v_i) = 0$。规则 5 用$1 \cdot v_i = v_i$，规则 6 用乘法结合律，规则 8 用分配律$(c + d)v_i = c v_i + d v_i$。
:::

兰兰检查一条包含八个规则的陈述，规则之间用“和”符号$\land$连接：

::: lean prop:vector-arithmetic
:::

规则 1 是@fig:vector-sum-parallelogram的平行四边形法则：沿平行四边形两边绕行的两条路径终点相同。规则 7 说明：把平行四边形拉伸$c$倍，它的对角线也拉伸$c$倍。

::: pitfall
这里没有向量乘积的规则。列向量$(u_1 v_1, \dots, u_n v_n)$存在，但对于箭头来说它没有意义，本章也不使用。有意义的向量乘积是@sec:dot-length-angle的点积，其结果是一个数值，而不是一个向量。
:::

::: pitfall
两个箭头的和，是先走一个再走另一个所得路径的箭头。从$\mathbf{u}$的终点画出$\mathbf{v}$，再把起点连到新的终点。如果两个箭头都从原点开始，那么从$\mathbf{u}$的终点指向$\mathbf{v}$终点的箭头是$\mathbf{v} - \mathbf{u}$，不是$\mathbf{u} + \mathbf{v}$。
:::

::: check chk:sums-and-multiples
1. 计算 $3(1, -1, 2) - 2(0, 1, 1)$。
2. 求向量$\mathbf{x}$与$2\mathbf{x} + (1, 4) = (5, 0)$的和。
3. $(2, 1)$的哪个倍数，其终点落在$(-3, -\tfrac32)$？
:::
