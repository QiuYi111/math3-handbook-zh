---
title: 形式为 T = x φ(T) 的方程
---

第七章和第八章为每类树找到了一个方程。平面树是一个根和一列平面树，因此其生成函数由@eq:smb-plane-trees满足$P = x/(1 - P)$。有标号根树是一个根和一个有标号根树的集合，因此其指数生成函数由@thm:lbl-tree-equation满足$T = x \, e^{T}$。三叉树是一个根，带三个子树位置，每个位置可以为空或填有子树。按节点数计数时，其生成函数满足$T = x \, (1 + T)^3$。这三个方程都具有形式
$$ T = x \, \phi(T) , $$ {#eq:lgi-equation}
其中$\phi(w) = \sum_{k \ge 0} \phi_k w^k$是形式幂级数。系数$\phi_k$是有$k$个子节点的节点的权重：平面树为 1，有标号树为$1/k!$，三叉树为$\binom{3}{k}$。

## 一个解

复合式$\phi(T)$在$T$的常数项为 0 时有意义，正如 D1 所示：此时$T^k$中没有低于$x^k$的项，而$\sum_k \phi_k T^k$的每个系数都是有限和。

::: theorem thm:lgi-unique-solution (这个方程有一个解) {lean="none: this library has only the compositional inverse, not the solution of the equation"}
设$\phi$是一个形式幂级数。

1. 方程@eq:lgi-equation恰有一个解$T$，满足$T(0) = 0$。其系数$t_n$是关于$\phi_0, \dots, \phi_{n-1}$的整系数多项式。
2. 设$F$是形式幂级数，满足$F(0) = 0$和$f_1 \ne 0$。则恰有一个级数$G$满足$G(0) = 0$和$F(G(x)) = x$。它也满足$G(F(x)) = x$。
:::

::: proof
1. 写$T = \sum_{n \ge 1} t_n x^n$。$x \, \phi(T)$中$x^n$的系数就是$\sum_k \phi_k T^k$中$x^{n-1}$的系数。幂$T^k$中没有低于$x^k$的项，而它的$x^{n-1}$系数是满足$j_1 + \dots + j_k = n - 1$的乘积$t_{j_1} \cdots t_{j_k}$之和，所以每个$j_i \le n - 1$。因此方程成为
$$ t_n = \sum_{k = 0}^{n-1} \phi_k \sum_{j_1 + \dots + j_k = n - 1} t_{j_1} \cdots t_{j_k} , $$
其中所有$j_i \ge 1$，右边只涉及$t_1, \dots, t_{n-1}$。因此方程依次确定$t_1, t_2, \dots$，并且对$n$归纳，每个$t_n$都是关于$\phi_0, \dots, \phi_{n-1}$的整系数多项式。

2. 令$\phi(w) = w/F(w) = 1/(f_1 + f_2 w + f_3 w^2 + \dots)$。这是形式幂级数，因为$f_1 \ne 0$且$F(w) = w/\phi(w)$。对于满足$G(0) = 0$的级数$G$，方程$F(G) = x$写成$G/\phi(G) = x$，即$G = x \, \phi(G)$。由第 1 部分，它恰有一个解。其系数$g_1 = \phi_0 = 1/f_1$不为 0，所以$G$同样有级数$H$满足$G(H(x)) = x$。复合满足结合律，与多项式相同。所以$F = F(G(H)) = (F \circ G)(H) = H$，且$G(F(x)) = G(H(x)) = x$。
:::

前几项是$t_1 = \phi_0$、$t_2 = \phi_0 \phi_1$和$t_3 = \phi_0 \phi_1^2 + \phi_0^2 \phi_2$。每个系数的乘积都是一棵树：$\phi_0 \phi_1^2$是一个有三个节点的路径，这些节点的子节点数分别为1、1和0；$\phi_0^2 \phi_2$是一个有两个叶子的根节点。在@sec:lgi-plane-trees中，这种解读就成为拉格朗日公式的第二种证明。如果$\phi_0 = 0$，那么唯一的解是$T = 0$，因为树总要有叶子。

::: definition def:lgi-compositional-inverse (复合逆)
设$F$是一个形式幂级数，且满足$F(0) = 0$。形式幂级数$G$满足$G(0) = 0$和$F(G(x)) = x$，是$F$的**复合逆**。
:::

::: lean def:lgi-compositional-inverse
:::

由@thm:lgi-unique-solution，满足$F(0) = 0$的级数$F$有复合逆，当且仅当$f_1 \ne 0$，并且这个逆是唯一的。当$f_1 = 0$时，级数$F(G)$没有$x$项，所以没有$G$能符合要求。第2部分的证明表明，求$F(w) = w/\phi(w)$的逆和解$T = x \, \phi(T)$是同一件事。从现在起，我们记作$\psi(w) = w/\phi(w)$，因此$T$是$\psi$的复合逆。

::: example ex:lgi-inverse-plane-trees (两个反函数)
平面树满足$P = x/(1 - P)$，即$P - P^2 = x$。所以$P$是$\psi(w) = w - w^2$的复合逆，并且$\phi(w) = 1/(1 - w)$。二次公式中取使结果为$P(0) = 0$的符号，就得到$P = \bigl(1 - \sqrt{1 - 4x}\bigr)/2$，即卡塔兰数的 D1 级数：$P = x + x^2 + 2x^3 + 5x^4 + \dots$。

带根标号树满足$T e^{-T} = x$。所以$T$是$\psi(w) = w \, e^{-w}$的复合逆。没有公式（不管是带根号还是带对数的公式）能给出$T$。它的系数来自@sec:lgi-cayley中的拉格朗日公式。
:::

## 迭代

@thm:lgi-unique-solution的证明通过先前的系数计算$t_n$，但每一步都会再次展开$\phi(T)$。一种更简单的方案是重复方程本身。代入$T_0 = 0$和
$$ T_{j+1} = x \, \phi(T_j) \qquad (j \ge 0) . $$ {#eq:lgi-iteration}

::: proposition prop:lgi-iteration (迭代）{lean="none: 需要先给出`T`是`T = x φ(T)`的解，这一点还没有陈述（thm:lgi-unique-solution 的第1部分)"}
对于每一个$j \ge 0$，级数$T_j$和$T$中$x^0, x^1, \dots, x^j$的系数相同。
:::

::: proof
当$j = 0$时，两者的常数项都是 0。假设$T_j - T$没有低于$x^{j+1}$的项。那么$T_j^k - T^k = (T_j - T)(T_j^{k-1} + \dots + T^{k-1})$也没有低于$x^{j+1}$的项，$\phi(T_j) - \phi(T)$同样如此。乘以$x$，每一项的次数都增加 1，所以$T_{j+1} - T = x \bigl(\phi(T_j) - \phi(T)\bigr)$没有低于$x^{j+2}$的项。
:::

每一步至少确定一个新的系数。@fig:lgi-iteration展示了平面树的迭代过程。其中$T_1 = x$，$T_2 = x/(1 - x)$，以及$T_3 = x(1 - x)/(1 - 2x)$。在这个例子中，每一步恰好确定一个新的系数。

::: figure fig:lgi-iteration {fig=d2-lgi-iteration width=0.9}
$x^1, \dots, x^8$在迭代$T_1, \dots, T_7$中的系数，对应$\phi(w) = 1/(1 - w)$，每行对应一个$T_j$。彩色项等于解中对应的卡塔兰数$C_{n-1}$，也就是最后一行。$T_j$这一行与解在$x^j$处一致。
:::

迭代需要$n$步来得到$n$个系数，每一步要把两个级数复合。`examples/D2/lagrange`中的 Go 函数`Iterate`用`examples/D2/series`的精确级数完成这件事。下一节的拉格朗日公式则一个一个地给出每个系数。

::: check chk:lgi-equations
1. 通过迭代求$T = x \, (1 + T)^2$的$t_1, t_2, t_3, t_4$。
2. 求$F(w) = w/(1 + w)$的复合逆，并验证$G(F(x)) = x$。
3. 下列级数$w + w^2$、$w^2 + w^3$和$e^w - 1$中，哪些具有复合逆？
:::
