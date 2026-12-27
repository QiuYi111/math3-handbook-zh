---
title: 单项式的阶梯
---

## 三个多项式上的算子

在本章中，除非某一节另行说明，$\mathfrak{sl}_2$是李代数$\mathfrak{sl}_2(\mathbb{C})$，其基为$e, h, f$，来自@eq:lalg-efh，括号运算为@eq:lalg-sl2-table。设复系数多项式环 $x$ 与 $y$ 上的多项式空间中，
$$ e = x \frac{\partial}{\partial y}, \qquad h = x \frac{\partial}{\partial x} - y \frac{\partial}{\partial y}, \qquad f = y \frac{\partial}{\partial x} . $$ {#eq:sltw-operators}

每一个算子都是导子，满足乘积法则$D(pq) = D(p)q + pD(q)$。两个导子的交换子仍是导子，因为混合项在$D_1(D_2(pq)) - D_2(D_1(pq))$中抵消。因此，交换子由它在$x$ 和$y$ 上的值决定。我们有
$$ e x = 0, \quad e y = x, \qquad h x = x, \quad h y = -y, \qquad f x = y, \quad f y = 0 . $$ {#eq:sltw-on-xy}
然后 $(ef - fe)x = ey = x$ 和 $(ef - fe)y = -fx = -y$，所以 $[e, f] = h$。同样地，$(he - eh)x = 0$ 和 $(he - eh)y = x + x = 2x$，所以 $[h, e] = 2e$。最后，$(hf - fh)x = -y - y = -2y$ 和 $(hf - fh)y = 0$，所以 $[h, f] = -2f$。这些是 $\mathfrak{sl}_2$ 的括号，因此多项式构成 $\mathfrak{sl}_2$ 的一个模。

这三个算子保持次数。因此，对每个$m \ge 0$，次数为$m$的齐次多项式（连同零多项式）构成一个子模。它的基是$x^m, x^{m-1}y, \dots, y^m$，维数为$m + 1$。当$m = 1$时，它是自然模$\mathbb{C}^2$，其中$x = \mathbf{e}_1$、$y = \mathbf{e}_2$。

## 沿着梯子向上和向下

在单项式上，
$$ \begin{aligned} h(x^{m-i}y^i) &= (m - 2i)\, x^{m-i}y^i, \\ e(x^{m-i}y^i) &= i\, x^{m-i+1}y^{i-1}, \\ f(x^{m-i}y^i) &= (m - i)\, x^{m-i-1}y^{i+1} . \end{aligned} $$ {#eq:sltw-on-monomials}
单项式是$h$的特征向量，对应的特征值为$m, m - 2, \dots, -m$。算子$e$将向$x^m$移动一步，算子$f$将向$y^m$移动一步。

::: example ex:sltw-cubics (三次多项式)
对于$m = 3$，梯子是$x^3$，$x^2y$，$xy^2$，$y^3$，其本征值为$3, 1, -1, -3$，如@fig:sltw-opening所示。

这个模块是不可约的。取子模中的一个非零多项式，例如$p = x^2y + 5xy^2$。那么$e(p) = x^3 + 10x^2y$和$e^2(p) = 10x^3$。因此$x^3$在子模中，对$f$重复三次可得$3x^2y$、$6xy^2$和$6y^3$。所以子模包含整个基。
:::

同样的步骤适用于每一个$p \ne 0$和每一个次数，因为梯子内部@eq:sltw-on-monomials的系数不是$0$。

所以$\mathfrak{sl}_2$在每一个维度$m + 1 \ge 1$上都有一个不可约模。这些是否就是$\mathbb{C}$上所有有限维的不可约模？第二章第三节给出了肯定的答案。证明在某个未知的模中找到扮演$x^m$角色的向量，然后据此重建出梯子。

::: check chk:sltw-opening
1. 计算 $e$、$h$ 和 $f$ 的 $x^4y$。
2. 哪些次数为 $3$ 的多项式会被 $e$ 映射到 $0$？
3. 所有次数不超过$3$的多项式的张成空间是否是一个不可约模？
:::
