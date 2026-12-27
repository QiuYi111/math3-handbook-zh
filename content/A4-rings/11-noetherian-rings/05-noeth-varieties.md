---
title: 簇与理想
---

## 零点集

多项式方程定义点的集合。基定理说明：任何这样的方程组，即使是无穷组，表达的内容也不比有限组多。设$F$为一个域，记$F^n$为满足$a_i \in F$的点$a = (a_1, \dots, a_n)$的集合。

::: definition def:noeth-variety (仿射簇)
对于$F[x_1, \dots, x_n]$中的多项式集合$S$，$S$的*零点集*是
$$ V(S) = \{ a \in F^n : f(a) = 0 \text{ for every } f \in S \} . $$
$F^n$中的**仿射簇**是形如$V(S)$的集合。对于集合$X \subseteq F^n$，我们记
$$ I(X) = \{ f \in F[x_1, \dots, x_n] : f(a) = 0 \text{ for every } a \in X \} . $$
:::

::: lean def:noeth-variety
:::

我们记$V(f_1, \dots, f_m)$为$V(\{f_1, \dots, f_m\})$。在$\mathbb{R}^2$中，圆$V(x^2 + y^2 - 1)$、抛物线$V(y - x^2)$、两条坐标轴$V(xy)$和一个点$V(x - 1, y - 2)$都是仿射簇。$F^n = V(0)$和$\emptyset = V(1)$也是仿射簇。在$\mathbb{R}^1$中，集合$V(x^2 + 1)$是空集；在$\mathbb{C}^1$中，它是$\{ i, -i \}$：仿射簇依赖于域。

集合$I(X)$是一个理想。如果$f$和$g$在$X$上恒为零，那么对于每一个多项式$h$，$f - g$和$hf$也恒为零。同样，若所有$S$的多项式在一个点上恒为零，则任意组合$h_1 f_1 + \dots + h_k f_k$与$f_j \in S$也在该点上恒为零。因此$V(S) = V((S))$：一个代数集是某个理想的零点集。

::: proposition prop:noeth-variety-operations (并集与交集)
设$I$和$J$是$F[x_1, \dots, x_n]$的理想。则
$$ V(I) \cup V(J) = V(IJ) , \qquad V(I) \cap V(J) = V(I + J) . $$
两个仿射簇的并集和交集都是仿射簇。
:::

::: proof
理想$IJ$由乘积$fg$生成，其中$f \in I$且$g \in J$。若$a \in V(I)$，则对所有这些乘积都有$f(a) g(a) = 0$，所以$a \in V(IJ)$；对$a \in V(J)$同理。若$a$不属于两者中的任何一个，取$f \in I$和$g \in J$，使得$f(a) \neq 0$且$g(a) \neq 0$。由于$F$是域，有$(fg)(a) \neq 0$，且$a \notin V(IJ)$。一个点属于$V(I + J)$，当且仅当对所有满足$f \in I$和$g \in J$的$f + g$，该点处取值为零，也就是说，当且仅当它属于$V(I)$和$V(J)$。
:::

::: lean prop:noeth-variety-operations
:::

圆与抛物线的交集是$V(x^2 + y^2 - 1, y - x^2)$，@fig:noeth-varieties画出了它。把$x^2 = y$代入第一个方程：$y^2 + y - 1 = 0$，所以$y = (-1 \pm \sqrt5)/2$。只有根$y = (\sqrt5 - 1)/2 \approx 0.618$是实数的平方，且$x = \pm \sqrt{y} \approx \pm 0.786$。交集有两个点。

::: figure fig:noeth-varieties {fig=a4-noeth-varieties width=0.9}
$\mathbb{R}^2$中的三个仿射簇。左图：圆$V(x^2 + y^2 - 1)$。中图：抛物线$V(y - x^2)$。右图：两条曲线及其交集$V(x^2 + y^2 - 1, \, y - x^2)$，即满足$y = (\sqrt5 - 1)/2$和$x = \pm \sqrt{y}$的两个交点。
:::

## 有限个方程

::: proposition prop:noeth-varieties-stop (代数簇与链条件)
1. $F^n$中的每个仿射簇都可以写成$V(f_1, \dots, f_m)$，其中$f_1, \dots, f_m$是有限多个多项式。
2. $F^n$中仿射簇的每个递减链$V_1 \supseteq V_2 \supseteq V_3 \supseteq \cdots$都会终止：存在某个$k$，使得$V_k = V_{k+1} = \cdots$。
:::

::: proof
1. 设$V = V(S)$。理想$(S)$由@cor:noeth-polynomials有限生成，设生成元为$f_1, \dots, f_m$。所以$V = V((S)) = V(f_1, \dots, f_m)$。
2. 首先，对每个仿射簇$V$，都有$V(I(V)) = V$。$V$中的每个点都是$I(V)$中所有多项式的零点，所以$V \subseteq V(I(V))$。若$V = V(S)$，则$S \subseteq I(V)$；多项式集合变小，零点集就变大，所以$V(I(V)) \subseteq V(S) = V$。现在，簇的链给出理想链$I(V_1) \subseteq I(V_2) \subseteq \cdots$，因为在$V_k$上取值为零的多项式，在更小的集合$V_{k+1}$上也取值为零。由@cor:noeth-polynomials，这条链终止，即$I(V_k) = I(V_{k+1}) = \cdots$。应用$V$可得$V_k = V_{k+1} = \cdots$。
:::

::: lean prop:noeth-varieties-stop
:::

第一部分有具体的例子。取无穷多个方程，例如对任意$k \geq 1$取$x^k y = 0$，对任意$k \geq 5$取$y^k = 0$。它们生成的理想是$(xy, y^5)$，所以两个方程有相同的解：$x$轴。证明并没有给出这个有限集。它的存在来自链条件。

理想$I(V)$可以严格大于满足$V = V(J)$的理想$J$。当$J = (x^2)$属于$F[x]$时，对应的簇是$\{0\}$，且$I(\{0\}) = (x)$。在$\mathbb{C}$上，$J$与$I(V(J))$之间的精确关系是希尔伯特零点定理，A7和代数几何分卷会讨论它。

## 不可约分支

两条坐标轴$V(xy)$是簇$V(x)$和$V(y)$的并。一个非空仿射簇$V$称为*不可约*的，如果由$V = W_1 \cup W_2$（$W_1$和$W_2$是仿射簇）总能推出$V = W_1$或$V = W_2$。$\mathbb{R}^2$中的直线、圆和一个点都是不可约的，而$V(xy)$不是。

::: proposition prop:noeth-components (有限个分量)
$F^n$中的每个仿射簇都是有限多个不可约仿射簇的并。
:::

::: proof
仿射簇的每个非空集合$\mathcal{S}$都有极小元，即不真包含$\mathcal{S}$中任何其他成员的成员。如果它没有极小元，我们就能在$\mathcal{S}$中选出$V_1 \supsetneq V_2 \supsetneq \cdots$，这与@prop:noeth-varieties-stop矛盾。这就是@thm:noeth-equivalent的论证，只是包含方向反过来了。设$\mathcal{S}$是所有不能写成有限多个不可约簇之并的簇的集合，并假设它非空。设$V$是它的极小元。那么$V$不是空集，因为它是零个簇之并，所以$V$不是不可约的。于是$V = W_1 \cup W_2$，其中$W_1, W_2$是真包含于$V$的仿射簇。它们不在$\mathcal{S}$中，所以每一个都是有限多个不可约簇的并，从而$V$也是。矛盾。
:::

这种证明方式叫*诺特归纳法*：要对满足链条件的族中的每个成员证明一个命题，就去看极小或极大的反例。在最短的这种并中，各个不可约簇就是$V$的*不可约分支*。@sec:noeth-primary在理想的情形下得到同样的结构，只是用准素理想代替不可约簇。

@fig:noeth-descending展示了一个严格递减的簇链。每一步都增加一个方程，经过几步之后，再添加任何新方程都不能使集合变小，除非使它变为空集。

::: figure fig:noeth-descending {fig=a4-noeth-descending width=0.95}
$\mathbb{R}^2$中的递减簇链。从左到右依次为：$x$轴与圆的并$V(y(x^2 + y^2 - 1))$；圆$V(x^2 + y^2 - 1)$；两个点$V(x^2 + y^2 - 1, y)$；一个点$V(x^2 + y^2 - 1, y, x - 1)$。再下一步只能到达空集，此后链就终止了。
:::

::: check chk:noeth-varieties
1. 在$\mathbb{R}^2$中画出$V(xy, x + y - 2)$和$V(x^2 - y^2)$。
2. 将$V(x^2 - y^2)$表示为不可约簇的并集。
3. 求出$\mathbb{R}^2$中的单个多项式$f$，使$V(f) = V(x, y)$成立。在$\mathbb{C}^2$中是否存在这样的多项式？
:::
