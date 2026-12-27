---
title: 线性组合与跨度
---

回到章节开头的机器人。它可以执行移动$\mathbf{u} = (2, 1)$和移动$\mathbf{v} = (1, 3)$，任意次数。在执行了$a$次移动$\mathbf{u}$和$b$次移动$\mathbf{v}$后，它位于$a\mathbf{u} + b\mathbf{v}$。因此问题是是否存在两个数$a$和$b$，使得
$$ a(2, 1) + b(1, 3) = (8, 9). $$
比较各项得$2a + b = 8$和$a + 3b = 9$。由第一个方程得$b = 8 - 2a$；代入第二个方程得$a + 24 - 6a = 9$，所以$a = 3$和$b = 2$。机器人走 3 次$\mathbf{u}$、2 次$\mathbf{v}$就能到达，顺序随意。@fig:grid-of-combinations画出了其中一条路径。

::: figure fig:grid-of-combinations {fig=a1-grid-of-combinations width=0.7}
点$a\mathbf{u} + b\mathbf{v}$是$a$为整数、$b$为整数时的点，其中$\mathbf{u} = (2, 1)$和$\mathbf{v} = (1, 3)$。这些点组成一个倾斜的网格。路径$\mathbf{u}, \mathbf{u}, \mathbf{u}, \mathbf{v}, \mathbf{v}$的终点是$3\mathbf{u} + 2\mathbf{v} = (8, 9)$。
:::

::: definition def:linear-combination (线性组合)
设$\mathbf{v}_1, \dots, \mathbf{v}_k$为$\mathbb{R}^n$中的向量。$\mathbf{v}_1, \dots, \mathbf{v}_k$的一个**线性组合**是一个向量
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k $$
其中$c_1, \dots, c_k$是实数。这些数$c_i$是组合的[权重]{.idx}。
:::

机器人使用整数作为权重。定义允许所有实数：半步，或倒退一步。使用实数权重时，机器人可以到达平面中的每一个点。要到达$(x, y)$需要
$$ 2a + b = x, \qquad a + 3b = y, $$
并如同上面的步骤一样得出
$$ a = \frac{3x - y}{5}, \qquad b = \frac{2y - x}{5}. $$
把它们代回去检验：$2a + b = (6x - 2y + 2y - x)/5 = x$和$a + 3b = (3x - y + 6y - 3x)/5 = y$。只用整数重量时，机器人到不了$(1, 0)$：此时$a = \tfrac35$和$b = -\tfrac15$，而这是仅有的可行重量。

::: definition def:span (张成)
设$\mathbf{v}_1, \dots, \mathbf{v}_k$为$\mathbb{R}^n$中的向量。它们的**张成**是所有这些向量的线性组合组成的集合：
$$ \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{\, c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
:::

在 Lean 中，张成就是所有这样的向量$\mathbf{x}$：对某个数列$c$，能得到组合$\mathbf{x}$。

::: lean def:span
:::

上面的计算表明 $\operatorname{span}((2, 1), (1, 3)) = \mathbb{R}^2$。

::: example ex:span-of-one-vector (一个向量的张成)
一个向量$\mathbf{v}$的张成，就是它的全部倍数$c\mathbf{v}$。如果$\mathbf{v} \neq \mathbf{0}$，这就是沿着$\mathbf{v}$的方向、经过原点的直线，如@fig:scalar-multiples所示。$\mathbf{0}$的张成是集合$\{\mathbf{0}\}$，其中只有一个点。
:::

在$\mathbb{R}^3$中，还能容纳第三个方向。取$\mathbf{w}_1 = (1, 0, 1)$和$\mathbf{w}_2 = (0, 1, 1)$。它们的组合是$a\mathbf{w}_1 + b\mathbf{w}_2 = (a, b, a + b)$：其第三个分量是前两个分量之和。因此张成的空间是平面$x + y - z = 0$，如@fig:span-line-plane所示。

::: figure fig:span-line-plane {fig=a1-span-line-plane width=0.95}
$\mathbb{R}^3$中的张成。在图（a）中，$\mathbf{w}_1 = (1, 0, 1)$的倍数填满一条过原点的直线。在图（b）中，$\mathbf{w}_1$与$\mathbf{w}_2 = (0, 1, 1)$的线性组合填满平面$x + y - z = 0$；平行四边形的对角线是$\mathbf{w}_1 + \mathbf{w}_2$。
:::

::: example ex:three-vectors (第三个向量，位于平面内或平面外)
加上$\mathbf{w}_3 = (1, 1, 2)$。由于$\mathbf{w}_3 = \mathbf{w}_1 + \mathbf{w}_2$，由$\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3$组合而成的每个向量，都只由$\mathbf{w}_1$和$\mathbf{w}_2$组合而成：
$$ a\mathbf{w}_1 + b\mathbf{w}_2 + c\mathbf{w}_3 = (a + c)\mathbf{w}_1 + (b + c)\mathbf{w}_2 . $$
张成仍是这个平面。用$\mathbf{e}_3 = (0, 0, 1)$替换$\mathbf{w}_3$。它的分量满足$0 + 0 - 1 \neq 0$，因此它不在平面上。现在$\mathbb{R}^3$中的每个向量都是它的一个组合：
$$ (x, y, z) = x\mathbf{w}_1 + y\mathbf{w}_2 + (z - x - y)\mathbf{e}_3 . $$
所以 $\operatorname{span}(\mathbf{w}_1, \mathbf{w}_2, \mathbf{e}_3) = \mathbb{R}^3$。@fig:three-vectors展示了两种情况。
:::

::: figure fig:three-vectors {fig=a1-three-vectors width=0.8}
第三个向量。在图（a）中，向量$\mathbf{w}_3 = (1, 1, 2)$是以$\mathbf{w}_1$和$\mathbf{w}_2$为边的平行四边形的对角线，所以它落在两者所在的平面内，不会扩大它们的张成。在图（b）中，向量$\mathbf{e}_3 = (0, 0, 1)$离开了这个平面；虚线从它的终点连到平面上。
:::

向量$\mathbf{e}_1 = (1, 0, 0)$、$\mathbf{e}_2 = (0, 1, 0)$、$\mathbf{e}_3 = (0, 0, 1)$是$\mathbb{R}^3$的[标准单位向量]{.idx}，且$(x, y, z) = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3$。在$\mathbb{R}^n$中，向量$\mathbf{e}_i$的第$i$个分量是 1，其余分量都是 0。

并非$\mathbb{R}^2$中任意两个向量都张成整个平面。向量$(1, 2)$和$(2, 4)$都在直线$y = 2x$上，所以每一个组合$a(1, 2) + b(2, 4) = (a + 2b)(1, 2)$也在这条直线上。它们的张成就是这条直线，而$(8, 9)$不在其中，因为$9 \neq 2 \cdot 8$。

## 张成里有什么

张成是封闭的：对它里面的向量求和、取倍数，结果还在张成里。第四章正是把这一性质作为出发点的定义，用来定义子空间。

::: proposition prop:span-closed (一个跨度在求和与倍数运算下是封闭的。)
设$S = \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$是$\mathbb{R}^n$中向量$\mathbf{v}_1, \dots, \mathbf{v}_k$的张成。那么：

1. $S$包含$\mathbf{0}$以及每一个$\mathbf{v}_i$；
2. 如果$\mathbf{x}$和$\mathbf{y}$在$S$中，那么$\mathbf{x} + \mathbf{y}$在$S$中；
3. 如果$\mathbf{x}$在$S$中，且$c$是实数，则$c\mathbf{x}$在$S$中。
:::

::: proof
第 1 部分：所有权重取 0，得到$\mathbf{0}$；在$\mathbf{v}_i$上取权重 1，其余取 0，得到$\mathbf{v}_i$。第 2 部分：写出$\mathbf{x} = a_1\mathbf{v}_1 + \dots + a_k\mathbf{v}_k$和$\mathbf{y} = b_1\mathbf{v}_1 + \dots + b_k\mathbf{v}_k$。根据@prop:vector-arithmetic的规则，
$$ \mathbf{x} + \mathbf{y} = (a_1 + b_1)\mathbf{v}_1 + \dots + (a_k + b_k)\mathbf{v}_k , $$
这是一个线性组合，因此属于$S$。对于第3部分，相同的规则得到$c\mathbf{x} = (c a_1)\mathbf{v}_1 + \dots + (c a_k)\mathbf{v}_k$，它属于$S$。
:::

@ex:three-vectors展示了后面许多章都会反复出现的一类问题。向量$\mathbf{w}_3$是$\mathbf{w}_1$和$\mathbf{w}_2$的组合，所以它不带来新方向；$\mathbf{e}_3$不是它们的组合，所以带来了一个新方向。第五章把这一性质叫做线性无关，并给出严格的定义。第二章给出一种方法，用来判断一个向量是否属于一组向量的张成。这个方法就是我们在机器人问题里手算的那个消元法。

::: pitfall
两个向量的张成不一定是一个平面。如果其中一个向量是另一个的倍数，张成就是一条直线；如果两个向量都是$\mathbf{0}$，张成就是单独一个点$\mathbf{0}$。在说“是平面”之前，先检查它们是不是倍数关系。
:::

::: pitfall
张成总是包含$\mathbf{0}$。所以不经过原点的直线或平面，例如$x + y = 1$，不是任何向量的张成空间。
:::

::: check chk:linear-combinations
1. 将$(5, 5)$表示为$(2, 1)$和$(1, 3)$的线性组合。
2. $(1, 1, 1)$是否在$\operatorname{span}((1, 0, 1), (0, 1, 1))$中？
3. 描述 $\operatorname{span}((1, -1), (-3, 3))$。
:::
