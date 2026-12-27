---
title: 七条规则
---

## 规则

要找一组单项式基，有时需要碰运气。下一个定理用规则代替运气：这些规则能从两个方程的系数算出每一个交数。

::: theorem thm:bzt-rules (交数的规则) {lean="none: this library has only rules 4 and 7, not the other rules and the uniqueness"}
设$f$、$g$、$h$为$k[x, y]$和$p \in \mathbb{A}^2$中的非零多项式。

1. 如果$f$和$g$有一个在$p$处取值为零的公因式，则$i_p(f, g) = \infty$。否则$i_p(f, g)$是一个非负整数$\ge 0$。
2. $i_p(f, g) = 0$当且仅当$f(p) \ne 0$或$g(p) \ne 0$。
3. 如果$T$是$\mathbb{A}^2$的仿射坐标变换，则$i_p(f \circ T, g \circ T) = i_{T(p)}(f, g)$。
4. $i_p(f, g) = i_p(g, f)$.
5. $i_{(0, 0)}(x, y) = 1$.
6. $i_p(f, gh) = i_p(f, g) + i_p(f, h)$，其中只要有一个加数是$\infty$，和就是$\infty$。
7. 对每个满足$g + af \ne 0$的$a \in k[x, y]$，都有$i_p(f, g + af) = i_p(f, g)$。

只有一种方式，可以给所有$p$、$f$、$g$指定一个数或$\infty$，使得这七条规则成立。
:::

::: proof
我们先检查规则，然后根据这些规则进行计算。

*规则成立。* 规则1和规则2由@prop:bzt-finite给出。规则3成立，是因为$T$给出了局部环的同构。在规则4和规则7中，两边的理想相等。在规则5中，商环是$\mathcal{O}/(x, y) = k$。

*规则6。* 用$\mathcal{O}$表示$p$处的局部环。一个不可约多项式整除$gh$，当且仅当它整除$g$或$h$。因此由规则1，左边为无穷当且仅当右边为无穷。现在设$f$和$gh$在$p$处没有取值为零的公因式。我们证明这个序列
$$ 0 \longrightarrow \mathcal{O}/(f, h) \xrightarrow{\ g\ } \mathcal{O}/(f, gh) \longrightarrow \mathcal{O}/(f, g) \longrightarrow 0 $$ {#eq:bzt-additive}
是精确的。则维度相加。第二个映射是满射，其核由$g$的类生成，这正是第一个映射的像。我们必须证明第一个映射是单射的。设$gu = af + bgh$与$u, a, b \in \mathcal{O}$。经过乘以一个公分母，得到$\mathcal{O}$的一个单位，这些是多项式。设$c$为$f$与$g$的最大公因式，且$f = cf_1$、$g = cg_1$。则$g_1(u - bh) = af_1$，所以$f_1$整除$u - bh$。因此$u \in (f_1, h)\mathcal{O}$。这里$c(p) \ne 0$，所以$c$是单位，且$(f_1, h)\mathcal{O} = (f, h)\mathcal{O}$。

*由规则算出交数。* 我们证明这些规则不依赖定义就能确定$i_p(f, g)$。如果$f$和$g$有一个经过$p$的公因式，这就是规则1。否则数$n = i_p(f, g)$是有限的，我们对$n$作归纳。由规则3，可设$p$为原点。若$n = 0$，由规则2即可确定。设$n \ge 1$。则$f$和$g$在原点处取值为零。

*第1步。* 假设$f(x, 0)$和$g(x, 0)$都非零，次数分别为$r$和$s$。由规则4，设$r \le s$。从$g$中减去一个倍数$cx^{s - r}f$（其中$c \in k$），使$f(x, 0)$和$g(x, 0)$的首项相消。新多项式不是$0$，因为$f$不整除$g$。由规则7，交数不变。次数之和下降，或者新多项式在$y = 0$上的限制为$0$。因此经过有限步后，必有一个限制为$0$。

*第2步。* 由规则4，设$f(x, 0) = 0$，因此$f = yf_1$。于是$g(x, 0) \ne 0$，因为$y$不是公因式。由规则4和规则6，
$$ i_p(f, g) = i_p(y, g) + i_p(f_1, g) . $$
设$g(x, 0) = x^mq(x)$，其中$q(0) \ne 0$。这里$m \ge 1$，因为$g$在原点处取值为零。差$g - g(x, 0)$是$y$的倍数。因此由规则7、6、4、5和2，
$$ i_p(y, g) = i_p(y, x^mq) = m\,i_p(y, x) + i_p(y, q) = m . $$
数$i_p(f_1, g) = n - m$小于$n$，由归纳法，规则就能确定它。
:::

这个证明就是一个算法，@sec:bzt-computing把它变成了程序。在@ex:bzt-cusp-node中，规则7给出$i_0(f, x^2)$，规则6给出$2\,i_0(y^2 - x^3, x) = 2\,i_0(y^2, x) = 4$。对@fig:bzt-stairs右侧的阶梯，我们得到
$$ i_0(y^2 - x^3, x^2y) = 4 + i_0(x^3, y) = 4 + 3 = 7 . $$

## 光滑点与重数

在$F$的光滑点处，这个数就是我们所知的阶。

::: proposition prop:bzt-order (平面上某光滑点处的数值为（）{lean="none: Mathlib 中平面上曲线在光滑点处的局部环不是一个离散赋值环，因此无法比较 i_p(F, G) with the order of G has no statement there"}
设$F$和$G$为非零齐次多项式，设$p$是曲线$F$的平滑点，设$F_1$是$F$经过$p$的不可约分支。

1. 如果$F_1$不能整除$G$，则$i_p(F, G) = \operatorname{ord}_p(G)$，形式$G$在$p$上关于$V(F_1)$的阶。
2. 如果$F_1$整除$G$，则$i_p(F, G) = \infty$。
:::

曲线$F$还可能有不经过$p$的其他分支，这些分支也可以是重复的。如果$F$没有重因子，则第1条中的阶，就是在$V(F)$上$p$处@def:pcrv-order的阶。

::: proof
第2部分包含在@prop:bzt-finite中。对第1部分，转到仿射部分，设$f_1$和$g$分别是$F_1$和$G$的方程。$F$的其他不可约因子在$p$处不为零，且$F_1$没有重复（@prop:pcrv-simple）。因此$(F, G)_p = (f_1, g)\mathcal{O}_p$。环$V = \mathcal{O}_p/(f_1)$是$V(F_1)$在$p$处的局部环（@prop:pcrv-local-ring），它是一个离散赋值环（@thm:pcrv-dvr）。设$t$为一致化元，并设$n = \operatorname{ord}_p(G)$。则$g = ut^n$，其中$u$是单位。因此$\mathcal{O}_p/(f_1, g) = V/(t^n)$。它的维数是$n$，因为每个$t^iV/t^{i + 1}V$都同构于剩余域$k$。
:::

如果$p$在两条曲线上都是奇异点，则由重数可得到交数的下界。

::: proposition prop:bzt-multiplicities (重数与交数) {lean="none: Mathlib has no multiplicities of plane curves together with intersection numbers in the local ring, so this inequality and its case of equality have no statement there"}
设$F$和$G$为非零形式，且$p \in \mathbb{P}^2$。则
$$ i_p(F, G) \ge m_p(F)\,m_p(G) . $$
等式成立，当且仅当$F$和$G$在$p$处没有公切线。
:::

可以允许有重复因子；如果$p$不同时位于两条曲线上，则两边都是$0$。@exr:bzt-multiplicities贯穿了整个证明：它把$\mathcal{O}_p/(F, G)_p$与次数小于$m_p(F) + m_p(G)$的多项式作比较。特别地，$i_p(F, G) = 1$意味着$p$在两条曲线上都是光滑点，并且在该点有两条不同的切线。

::: example ex:bzt-fourteen (一个三重点和一个四重点)
设 $\operatorname{char} k \ne 2, 5$，在原点处取
$$ f = (x^2 + y^2)^2 + 3x^2y - y^3 , \qquad g = (x^2 + y^2)^3 - 4x^2y^2 . $$
重数分别是 $3$ 和 $4$，$y = 0$ 是两者的切线。所以这个数大于 $12$。规则7给出 $g - (x^2 + y^2)f = yh$ 与
$$ h = y^4 - 2x^2y^2 - 3x^4 - 4x^2y , \qquad h + 3f = yq , \quad q = 5x^2 - 3y^2 + 4x^2y + 4y^3 . $$
由于 $f(x, 0) = x^4$，我们有 $i_0(f, y) = 4$。所以
$$ i_0(f, g) = i_0(f, y) + i_0(f, y) + i_0(f, q) = 4 + 4 + i_0(f, q) . $$
$f$和$q$的最低次部分分别是$y(3x^2 - y^2)$和$5x^2 - 3y^2$。它们在$\mathbb{P}^1$中没有公共零点：当$y = 0$时，第二个式子为$5x^2$；当$y^2 = 3x^2$时，它为$-4x^2$。因此$i_0(f, q) = 3 \cdot 2 = 6$，且$i_0(f, g) = 14$。Fulton 在其著作@fulton1969的第3章中计算了这个例子。
:::

::: check chk:bzt-rules
1. 用规则计算$i_0(y^2 - x^3, y - x)$，并与@prop:bzt-multiplicities比较。
2. 用规则证明：对$f = x + y^2$和$g = y + x^3$，有$i_0(f, g) = 1$。
3. 设$p$是$F$和$G$的平滑点。什么时候$i_p(F, G) \ge 2$成立？
4. 理想$(x^2, xy, y^2)$在原点处的商空间维数为$3$。为什么这不是两条曲线$f$与$g$在条件$m_0(f) = m_0(g) = 2$下的交点数？
:::
