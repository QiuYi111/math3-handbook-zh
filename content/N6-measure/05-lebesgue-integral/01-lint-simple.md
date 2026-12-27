---
title: 简单函数的积分
---

简单函数 $\varphi$ 的 @fig:lint-opening 在一个测度约为 $0.56$ 的集合上取值 $2$。在该集合上，$\varphi$ 下的面积是高度为 $2$、总宽度为 $0.56$ 的若干矩形的并集，因此其面积为 $2 \cdot 0.56$。其他层次各自贡献自己的矩形。因此，简单函数下的面积是各值乘以对应测度的和，这个和无需取极限。

## 定义

在测度空间$(X, \mathcal{A}, \mu)$中，集合的测度可以$\infty$。因此我们使用$[0, \infty]$的运算：$a + \infty = \infty$，$a \cdot \infty = \infty$适用于$a > 0$，以及$0 \cdot \infty = 0$。最后一条规则说明，在无限测度的集合上取值为$0$不会增加面积，就像函数$0$在$\mathbb{R}$上的情况一样。

::: definition def:lint-simple-integral (简单函数的积分)
设$\varphi \ge 0$是测度空间$(X, \mathcal{A}, \mu)$上的简单函数，其标准形式为$\varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$，即@def:mfn-simple。简单函数$\varphi$的**积分**是
$$ \int \varphi \, d\mu = \sum_{i=1}^k a_i \, \mu(A_i) \in [0, \infty] . $$
:::

例如，$\mathbf{1}_{\mathbb{Q}}$在$\mathbb{R}$上关于勒贝格测度$m$的积分是$1 \cdot m(\mathbb{Q}) + 0 \cdot m(\mathbb{R} \setminus \mathbb{Q}) = 0 + 0 \cdot \infty = 0$。N1中的黎曼积分完全无法处理这个函数（@prop:ri-dirichlet）。

## 同一函数的其他形式

在第四章中，函数$\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$的标准形式是在$[0, 1)$上取$1$，在$[1, 2]$上取$3$，在$(2, 3]$上取$2$。按定义得到$1 \cdot 1 + 3 \cdot 1 + 2 \cdot 1 = 6$。第一种形式直接给出同样的数：$1 \cdot m([0, 2]) + 2 \cdot m([1, 3]) = 2 + 4 = 6$。@fig:lint-refinement说明了原因。公共细分的各部分就是同样的矩形，只是用两种方式堆叠。

::: figure fig:lint-refinement {fig=n6-lint-refinement width=0.9}
$\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$的两种形式。左图：两项，一项在$[0, 2]$上高度为$1$，另一项在$[1, 3]$上高度为$2$，叠在一起。右图：标准形式，在三个区间$[0, 1)$、$[1, 2]$、$(2, 3]$上的取值分别为$1$、$3$、$2$。两幅图的总面积都是$6$。
:::

::: proposition prop:lint-well-defined (简单函数的积分)
设$\varphi, \psi \ge 0$是定义在$(X, \mathcal{A}, \mu)$上的简单函数。

1. 若$\varphi = \sum_{j=1}^m c_j \mathbf{1}_{E_j}$与$c_j \ge 0$及可测集$E_j$，这些集合可能相交，则$\int \varphi \, d\mu = \sum_{j=1}^m c_j \, \mu(E_j)$。
2. 对于$a, b \ge 0$，$\int (a\varphi + b\psi) \, d\mu = a \int \varphi \, d\mu + b \int \psi \, d\mu$。
3. 如果 $\varphi \le \psi$，那么 $\int \varphi \, d\mu \le \int \psi \, d\mu$。
:::

::: proof
1. 对每个集合$J \subseteq \{1, \dots, m\}$，设$B_J$为恰好属于$j \in J$中那些$E_j$的点的集合。这些$B_J$可测且两两不交，并且在$B_J$上$\varphi = \sum_{j \in J} c_j$。每个$E_j$都是满足$j \in J$的那些$B_J$的不交并。标准形式中的每个集合$A_i$都是满足$\sum_{j \in J} c_j = a_i$的那些$B_J$的不交并。由$\mu$的可加性，
$$ \sum_i a_i \, \mu(A_i) = \sum_J \Big( \sum_{j \in J} c_j \Big) \mu(B_J) = \sum_j c_j \sum_{J \ni j} \mu(B_J) = \sum_j c_j \, \mu(E_j) . $$
所有项都属于$[0, \infty]$，因此求和的顺序无关紧要。

2. 写出$\varphi = \sum a_i \mathbf{1}_{A_i}$和$\psi = \sum b_l \mathbf{1}_{B_l}$的标准形式。于是$a\varphi + b\psi = \sum_i a a_i \mathbf{1}_{A_i} + \sum_l b b_l \mathbf{1}_{B_l}$是集合可以重叠的表示形式，由第1部分即得结论。

3. 函数$\psi - \varphi \ge 0$是简单函数，且$\psi = \varphi + (\psi - \varphi)$。由第2部分可得$\int \psi = \int \varphi + \int (\psi - \varphi) \ge \int \varphi$。
:::

下一节还会用到另一个事实。固定简单函数$\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$，对可测集$E$令$\nu(E) = \int \varphi \mathbf{1}_E \, d\mu = \sum_i a_i \, \mu(A_i \cap E)$。每个$E \mapsto \mu(A_i \cap E)$都是测度，权为$a_i \ge 0$的有限个测度之和仍是测度。所以$\nu$是测度，@thm:salg-continuity的连续性也适用于它。

## 精确分数的计算

程序包`examples/N6/integral`把一个直线上的简单函数存储为一种形式：项的列表$c \, \mathbf{1}_E$，其中$E$是端点为有理数的区间$[a, b)$的并集。它用精确分数按两种方式计算积分：一种按这种形式，一种按标准形式；测试会检查两者是否一致。

::: algorithm alg:lint-simple (简单函数积分的两种形式)
1. 已知项$c_j \mathbf{1}_{E_j}$，每一项$E_j$是若干不相交区间的并集$[a, b)$
2. 从该形式：返回 $\sum_j c_j \, m(E_j)$，其中 $m([a, b)) = b - a$
3. 将所有端点$a$和$b$排序，得到$p_0 < p_1 < \dots < p_r$。
4. 每一块$[p_{s-1}, p_s)$
5. | 求值 $v = \sum \{ c_j : [p_{s-1}, p_s) \subseteq E_j \}$
6. | 将$p_s - p_{s-1}$加到取值$v$的测度上
7. 返回 $\sum_v v \cdot m(\{\varphi = v\})$
:::

第二步是

```go file=examples/N6/integral/integral.go region=form
s := new(big.Rat)
for _, t := range form {
    s.Add(s, new(big.Rat).Mul(t.C, Measure(t.Set)))
}
return s
```

对于@fig:lint-refinement中的函数，把闭区间换成半开区间，两种方式都得到$6$。区间端点的测度为$0$，所以不会改变积分值。对于$\frac12 \mathbf{1}_{[0, 1/3) \cup [1/2, 1)} - \frac34 \mathbf{1}_{[1/4, 3/4)} + \frac13 \mathbf{1}_{[0, 1)}$，两种方式都得到$\frac38$。这种形式带有负系数。这类函数在@sec:lint-integrable的意义下可积，该算法对它们也适用。

::: check chk:lint-simple
1. 用两种方法计算$\int \varphi \, dm$，其中$\varphi = 3 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{[0, 4]}$。
2. 设$\mu$是定义在$\mathbb{N}$上的计数测度。计算$\int \mathbf{1}_{\{1, 2, 3\}} \, d\mu$和$\int \mathbf{1}_{\mathbb{N}} \, d\mu$。
3. 为何需要规则$0 \cdot \infty = 0$来计算$\mathbf{1}_{[0, 1]}$在$\mathbb{R}$上的积分？
:::
