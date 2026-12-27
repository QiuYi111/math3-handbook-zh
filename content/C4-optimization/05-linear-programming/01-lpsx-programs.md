---
title: 线性规划
---

一个线性规划问题要求在由线性方程和不等式所界定的集合上，使一个线性函数取得最优值。本节给出三个例子，然后将所有线性规划问题统一写成一种形式，此后全章均采用这种形式。

::: definition def:lpsx-linear-program (线性规划)
**线性规划**是如下形式的问题
$$ \begin{gathered} \text{minimize (or maximize) } \langle c, x \rangle \quad \text{subject to} \\ \langle a_i, x \rangle \le b_i \ (i \in I) , \quad \langle a_i, x \rangle \ge b_i \ (i \in J) , \quad \langle a_i, x \rangle = b_i \ (i \in E) , \end{gathered} $$
具有$x \in \mathbb{R}^n$和一个成本向量$c \in \mathbb{R}^n$。有限个约束由向量$a_i \in \mathbb{R}^n$、数值$b_i$以及三个互不相交的有限索引集$I$、$J$、$E$给出。**线性规划**是这类问题及其求解方法的研究。
:::

::: lean def:lpsx-linear-program
:::

线性规划的可行集在@def:cvxs-polyhedron的意义下是一个多面体，因为每个方程都可表示为一对不等式。该可行集可能是空集或无界。最优值$p^*$的定义与第3章相同。若可行集为空，则为$+\infty$；若在可行集上目标函数无下界，则对最小化问题而言为$-\infty$。在这两种情况下，该问题被称为不可行和无界。

## 三个例子

饮食问题@eq:lpsx-diet是一个包含$n = 2$个变量和五个不等式的线性规划问题。我们从现在起将变量记为$x_1$、$x_2$。设有$m$种营养素和$n$种食物，设$a_{ij}$为单位食物$j$中所含的营养素$i$的量。设$r_i$为营养素$i$的需求量，设$c_j$为食物$j$的价格。最便宜的饮食方案满足
$$ \text{minimize } \langle c, x \rangle \quad \text{subject to} \quad Ax \ge r , \quad x \ge 0 . $$
向量之间的不等式按分量逐项成立。

运输。一家公司有两个工厂，每周供应量分别为$30$和$40$单位，销售给三个市场，需求量分别为$20$、$25$和$25$。从工厂$i$运送到市场$j$的单位成本为$c_{ij}$，
$$ (c_{ij}) = \begin{pmatrix} 4 & 6 & 9 \\ 5 & 3 & 7 \end{pmatrix} . $$
设$x_{ij} \ge 0$为从工厂$i$运往市场$j$的运输量。每个工厂发出其供应量，每个市场接收其需求量，因为它们的总和均为$70$。

::: definition def:lpsx-transportation (运输问题)
设$s_1, \dots, s_p \ge 0$为供应量，$d_1, \dots, d_q \ge 0$为需求量，满足$\sum_i s_i = \sum_j d_j$，并设$c_{ij}$为单位成本。**运输问题**是
$$ \begin{gathered} \text{minimize } \sum_{i, j} c_{ij} x_{ij} \quad \text{subject to} \\ \sum_j x_{ij} = s_i \ (i = 1, \dots, p) , \quad \sum_i x_{ij} = d_j \ (j = 1, \dots, q) , \quad x \ge 0 . \end{gathered} $$ {#eq:lpsx-transport}
:::

::: lean def:lpsx-transportation
:::

这个例子有$6$个变量和$5$个方程。各方程不独立：两个供应方程的和等于三个需求方程的和。@sec:lpsx-applications给出了它的解。最优方案的成本为$350$，@fig:lpsx-transport展示了该方案。

::: figure fig:lpsx-transport {fig=c4-lpsx-transport width=0.75}
两座工厂分别有供应量$30$和$40$，三个市场分别有需求量$20$、$25$和$25$。每条路线的单位成本标注在工厂附近。最优方案中的四条路线用粗线表示，各市场附近的数量分别为$20$、$10$、$25$和$15$。其余两条路线运输量为零。总成本为$350$。
:::

*网络中的流量。* 在@sec:networks中，围绕一个由四条单向街道组成的街区（@fig:traffic-network）的交通给出了四个方程，其通解为
$$ (x_1, x_2, x_3, x_4) = (200 + t, \ t - 200, \ t - 100, \ t) . $$
流量不能为负，所以$t \ge 200$。假设城市希望该街区的总交通量最小，$x_1 + x_2 + x_3 + x_4 = 4t - 100$。这是一个关于$x$的线性规划问题：在满足四个平衡方程和$x \ge 0$的条件下，最小化总和。其解为$t = 200$，各流量为$(400, 0, 100, 200)$，总流量为$700$。一般而言，网络中节点的平衡构成一个系统$Ex = b$，其中$E$是有向图的关联矩阵，$b$表示每个节点流入或流出的量。成本最小的流在满足$Ex = b$和$x \ge 0$的条件下最小化$\langle c, x \rangle$。运输问题就是每座工厂到每个市场都有一条弧的网络情形。

## 标准形式

本章的算法仅接受一种形式。

::: definition def:lpsx-standard-form (标准形式)
**线性规划的标准形式**是如下问题
$$ \text{minimize } \langle c, x \rangle \quad \text{subject to} \quad Ax = b , \quad x \ge 0 , $$ {#eq:lpsx-standard}
其中$m \times n$矩阵$A$，$b \in \mathbb{R}^m$和$c \in \mathbb{R}^n$。其可行集是$P = \{ x \in \mathbb{R}^n : Ax = b , \ x \ge 0 \}$。
:::

::: lean def:lpsx-standard-form
:::

每一个线性规划问题都可以通过四种变换化为这种形式，这些变换不会在本质上改变解。

1. 最大化$\langle c, x \rangle$等价于最小化$\langle -c, x \rangle$。
2. 不等式$\langle a_i, x \rangle \le b_i$通过引入新变量$s_i \ge 0$变为等式$\langle a_i, x \rangle + s_i = b_i$。
3. 不等式$\langle a_i, x \rangle \ge b_i$变为$\langle a_i, x \rangle - s_i = b_i$，条件是$s_i \ge 0$。
4. 无符号约束的变量$x_j$写作$x_j = x_j^+ - x_j^-$，其中$x_j^+, x_j^- \ge 0$。

步骤2和3中的新变量$s_i$是一个**松弛变量**。它衡量约束距离成为等式还有多远，其成本为$0$。旧问题的可行点给出新问题的可行点，且成本相同，反之亦然。在步骤4中，新问题的一个点给出$x_j = x_j^+ - x_j^-$，旧问题的一个点给出$x_j^+ = \max(x_j, 0)$和$x_j^- = \max(-x_j, 0)$。

在饮食问题中，三个需求引入松弛变量$s_1, s_2, s_3$，标准形式包含$n = 5$个变量$(x_1, x_2, s_1, s_2, s_3)$，其中
$$ A = \begin{pmatrix} 2 & 1 & -1 & 0 & 0 \\ 1 & 1 & 0 & -1 & 0 \\ 1 & 3 & 0 & 0 & -1 \end{pmatrix} , \qquad b = \begin{pmatrix} 4 \\ 3 \\ 6 \end{pmatrix} , \qquad c = (3, 2, 0, 0, 0) . $$ {#eq:lpsx-diet-standard}
最优饮食 $(1, 2)$变为 $(1, 2, 0, 0, 1)$：前两个需求被恰好满足，第三个需求有 $1$个单位的余量。

从现在开始，我们假设$A$的各行线性无关，因此$A$的秩为$m$，且$m \le n$。这样做没有损失。如果$Ax = b$有解，就可以删去一行为其它各行的线性组合，解集不变。如果$Ax = b$无解，则问题不可行。@sec:lpsx-start会找出并删除这样的行，运输问题中也是如此。

## 一个凸问题

线性规划在@def:kkt-convex-problem的意义下是一个凸问题，因为线性函数是凸函数，可行集是一个多面体。因此，每个局部极小值都是全局极小值（@prop:kkt-local-global）。约束是线性的，所以依据@sec:kkt-worked的论证，每个极小值点都满足KKT条件，且无需约束规范。对于标准形式，这些条件说明存在某个$y \in \mathbb{R}^m$，使得
$$ c - A^{\mathsf T} y \ge 0 \quad \text{and} \quad x_j (c - A^{\mathsf T} y)_j = 0 \ \text{for all } j . $$
这里$y = -\nu$是方程$Ax - b = 0$的乘子$\nu$，而$c - A^{\mathsf T} y$是约束$x \ge 0$的乘子向量$\lambda$。向量$y$是第4章中@eq:ldual-lp-dual的一个可行点。@sec:lpsx-duality用线性规划的语言再次证明了这些事实，单纯形法同时计算$x$和$y$。

线性规划有两个特殊之处。首先，当最优值有限时，它总是可以达到（@thm:lpsx-fundamental），而$\inf_{x > 0} 1/x = 0$则无法达到。其次，最优解总可以在有限个点中找到，这些点是$P$的顶点。下一节将证明这两点。

::: check chk:lpsx-programs
将问题“在满足 $x_1 + x_2 \le 2$ 和 $x_1 - x_2 \ge -1$ 的条件下，最大化 $x_1 - x_2$，其中 $x_2 \ge 0$ 和 $x_1$ 为自由变量”写成标准形式。$A$、$b$ 和 $c$ 是什么？
:::
