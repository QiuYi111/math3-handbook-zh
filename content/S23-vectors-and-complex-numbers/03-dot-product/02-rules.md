---
title: 点积的运算律
---

我们依照第一章的规则进行求和与倍数运算。点积有自己的规则。其中大多数看起来像数字乘积的规则，但并非全部。

::: proposition prop:dot-rules (点积的运算律)
设$\mathbf{u}$、$\mathbf{v}$和$\mathbf{w}$为向量，设$t$为一个数。则

(a) $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;

(b) $\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$;

(c) $(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v}) = \mathbf{u} \cdot (t\mathbf{v})$;

（d）$\mathbf{v} \cdot \mathbf{v} \ge 0$，并且$\mathbf{v} \cdot \mathbf{v} = 0$只对$\mathbf{v} = \mathbf{0}$成立。
:::

::: proof
每条规则都可以由@eq:dot-coordinates和数的运算法则推出。对于（a），$u_1 v_1 + u_2 v_2 = v_1 u_1 + v_2 u_2$。对于（b），
$$ u_1(v_1 + w_1) + u_2(v_2 + w_2) = (u_1 v_1 + u_2 v_2) + (u_1 w_1 + u_2 w_2). $$
对于（c），$(t u_1) v_1 + (t u_2) v_2 = t(u_1 v_1 + u_2 v_2)$，$u_1 (t v_1) + u_2 (t v_2)$同理。对于（d），$v_1^2 + v_2^2$是两个平方数之和。它只有在$v_1 = 0$且$v_2 = 0$时才为0。
:::

::: lean prop:dot-rules
:::

由（a）和（b），两个向量和的点积展开为两个数字括号的乘积。第一个括号中的每一项都与第二个括号中的每一项相乘。

::: example ex:dot-expand
对于所有向量 $\mathbf{u}$ 和 $\mathbf{v}$：
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} + \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-sum}
同样地，
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2, \qquad (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-difference}
这些是代数中的公式$(a + b)^2$、$(a - b)^2$和$(a + b)(a - b)$，其中乘积被点积所替代。
:::

这些恒等式能给出不用图的几何事实。下面一个是关于平行四边形的。

::: example ex:dot-diagonals
平行四边形的邻边为$\mathbf{u}$和$\mathbf{v}$时，两条对角线分别是$\mathbf{u} + \mathbf{v}$和$\mathbf{u} - \mathbf{v}$（@fig:dot-diagonals）。把前两个恒等式相加：
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2. $$
两条对角线的平方和等于四条边的平方和。对于一个边长为3和4的矩形，两条对角线都是5，且$25 + 25 = 2 \cdot 9 + 2 \cdot 16$。
:::

::: figure fig:dot-diagonals {fig=s23-dot-diagonals width=0.6}
一个边长为$\mathbf{u} = (4, 1)$和$\mathbf{v} = (1, 3)$的平行四边形。它的对角线是$\mathbf{u} + \mathbf{v} = (5, 4)$和$\mathbf{u} - \mathbf{v} = (3, -2)$，且$41 + 13 = 2 \cdot 17 + 2 \cdot 10$。
:::

## 不成立的运算律

数的两个运算规则，在点积中没有对应的形式。

对于数，$ab = ac$且$a \ne 0$可推出$b = c$。对向量则不成立。设$\mathbf{u} = (2, 1)$、$\mathbf{v} = (3, 0)$和$\mathbf{w} = (1, 4)$。则$\mathbf{u} \cdot \mathbf{v} = 6$且$\mathbf{u} \cdot \mathbf{w} = 2 + 4 = 6$，但$\mathbf{v} \ne \mathbf{w}$。@fig:dot-no-cancel说明了原因：与$\mathbf{u}$作点积，只衡量一个向量在$\mathbf{u}$方向上走了多远。第4节将对此作精确说明。

::: figure fig:dot-no-cancel {fig=s23-dot-no-cancel width=0.55}
向量$\mathbf{v} = (3, 0)$和$\mathbf{w} = (1, 4)$与$\mathbf{u} = (2, 1)$的点积都是6。它们从$O$出发的箭头落在一条与$\mathbf{u}$垂直的直线上。每个终点在这条直线上的向量，与$\mathbf{u}$的点积都是6。
:::

::: pitfall pit:dot-no-cancel (点积中不能约分)
由$\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w}$不能推出$\mathbf{v} = \mathbf{w}$，即使$\mathbf{u} \ne \mathbf{0}$。由规则（b）可以推出$\mathbf{u} \cdot (\mathbf{v} - \mathbf{w}) = 0$。另外，点积没有向量除法：由$\mathbf{u} \cdot \mathbf{v} = 6$不能推出$\mathbf{v} = 6 / \mathbf{u}$。
:::

第二个失效的规则是$(ab)c = a(bc)$定律。对向量而言，$(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$是$\mathbf{w}$的倍数，而$\mathbf{u}\,(\mathbf{v} \cdot \mathbf{w})$是$\mathbf{u}$的倍数。这两个向量一般不同。取$\mathbf{u} = \mathbf{e}_1$、$\mathbf{v} = \mathbf{e}_1$和$\mathbf{w} = \mathbf{e}_2$，前者是$\mathbf{e}_2$，后者是$\mathbf{0}$。

::: check chk:dot-rules
1. 设$\lVert \mathbf{u} \rVert = 2$、$\lVert \mathbf{v} \rVert = 5$、$\mathbf{u} \cdot \mathbf{v} = 3$。求$\lVert \mathbf{u} + \mathbf{v} \rVert^2$和$(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$。
2. 展开 $(2\mathbf{u} - \mathbf{v}) \cdot \mathbf{w}$。
3. 求一个向量$\mathbf{w} \ne (0, 5)$，使得$(1, 1) \cdot \mathbf{w} = (1, 1) \cdot (0, 5)$。
:::
