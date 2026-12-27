---
title: 一条奇异曲线的亏格
---

## 修正一个公式

次数为$d$的光滑平面曲线，其亏格为$(d - 1)(d - 2)/2$（@thm:cdiv-plane-genus）。

::: definition def:blw-genus (几何亏格) {lean="none: Mathlib has no smooth projective model of a plane curve with its genus, so the geometric genus has no statement there"}
**平面曲线的几何亏格**是不可约平面曲线的光滑射影模型的亏格。
:::

每个奇点都会降低亏格，降低的量由无穷近点决定。

::: theorem thm:blw-genus (奇异平面曲线的亏格) {lean="none: Mathlib has no geometric genus of a plane curve and no infinitely near points, so this genus formula has no statement there"}
设 $\operatorname{char} k = 0$，设 $F$是$\mathbb{P}^2$中次数为$d$的不可约曲线。它的几何亏格是
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_q \frac{m_q(m_q - 1)}{2} , $$ {#eq:blw-genus}
其中$q$遍历$F$的奇点及其无穷近点，且$m_q = m_q(F)$。
:::

由@thm:blw-resolution，该和是奇点$p$上的$\sum_p\delta(p)$之和。

::: proof
当$d = 1$时，曲线是直线，且$g = 0$。设$d \ge 2$，并设$\nu : C' \to V(F)$为解消。我们选择坐标，使没有奇点位于直线$z = 0$上。设$f = F(x, y, 1)$。由于$F$不可约、次数至少为$2$，且$\operatorname{char} k = 0$，导数$f_x$和$f_y$在曲线上不为$0$。所以
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$
$C'$上是一个非零的有理微分。我们计算其除子的次数。

*光滑点。* 证明@prop:cdiv-plane-differentials仅使用了该点在$F$上是光滑的这一事实。因此，在仿射平面上的光滑点处，$\omega$的阶为$0$。在点$P$处，若满足$z = 0$，则其阶为$(d - 3)i_P(F, z)$。根据贝祖定理，这些阶的和为$(d - 3)d$。

*两条规则。* 设$h$为某平面上曲线的不可约方程，该平面坐标为$x, y$，并记$\omega_h = dx/h_y = -dy/h_x$。坐标的仿射变换将$\omega_h$乘以一个常数：若$x = \alpha x' + \beta y'$且$y = \gamma x' + \varepsilon y'$，行列式为$D$，则
$$ D\,dx' = \varepsilon\,dx - \beta\,dy = (\varepsilon h_y + \beta h_x)\,\omega_h = h_{y'}\,\omega_h . $$
现在设原点的重数为$m$，且设$h(x, xy_1) = x^mh_1(x, y_1)$。在$y_1$中的导数得到$xh_y = x^m(h_1)_{y_1}$，因此
$$ \omega_h = \frac{dx}{h_y} = x^{-(m - 1)}\,\frac{dx}{(h_1)_{y_1}} = x^{-(m - 1)}\,\omega_{h_1} . $$ {#eq:blw-omega}

*奇点。* 设$p$为奇点。我们吹胀$p$，然后吹胀它上方的奇点$q$，直到曲线光滑。在每个$q$处，我们选择坐标，使$x_q = 0$不是切线。在$C'$中位于$p$上方的点$P$处，最后的微分阶数为$0$。所以由@eq:blw-omega
$$ \operatorname{ord}_P\omega = -\sum_q (m_q - 1)\operatorname{ord}_Px_q , $$
其中$q$遍历$P$下方链中被吹胀的点。现在对所有位于$p$上方的点$P$求和。由@lem:blw-ring的第4部分，用于$q$及所有后续点，$\sum_P\operatorname{ord}_Px_q$是$\mathcal{O}_q/x_q\mathcal{O}_q$的维数。这个维数是$m_q$，因为$x_q = 0$在$q$处不是切线。所以位于$p$上方的点贡献$-\sum_q m_q(m_q - 1)$。

*次数*。在特征 $0$ 下，$\omega$ 的除子是一个典范除子（@prop:cdiv-canonical），其次数为 $2g - 2$（@cor:cdiv-canonical-degree）。因此
$$ 2g - 2 = d(d - 3) - \sum_q m_q(m_q - 1) , $$
而$d(d - 3) + 2 = (d - 1)(d - 2)$给出公式。
:::

特征$0$用于求导数和最后一步。亏格为$0$的曲线同构于$\mathbb{P}^1$（@prop:cdiv-low-genus）。所以$F$是有理的，当且仅当@eq:blw-genus中的和为$(d - 1)(d - 2)/2$。

::: example ex:blw-genus (三条曲线)
设 $\operatorname{char} k = 0$。前两条曲线是不可约的，因为 $x^5$ 和 $x^5 - 1$ 在 $k(x)$ 中不是平方数。

1. $y^2z^3 = x^5$。在$[0 : 0 : 1]$处方程为$y^2 = x^5$，重数依次为$2, 2$和$1$。在$[0 : 1 : 0]$处为$z^3 = x^5$。这是@ex:blw-e8的三重点，重数依次为$3, 2$和$1$（@fig:blw-near）。所以$g = 6 - (1 + 1 + 3 + 1) = 0$。事实上，$t \mapsto [t^2 : t^5 : 1]$描述了这条曲线。
2. $y^2z^3 = x^5 - z^5$。仿射曲线$y^2 = x^5 - 1$是光滑的。在$[0 : 1 : 0]$处有$z^3 = x^5 - z^5$。切线是$z = 0$，而$z = xz_1$给出$z_1^3 = x^2 - x^2z_1^5$，这是一个双重点，最低部分为$-x^2$。下一步得到光滑点。所以$g = 6 - (3 + 1) = 2$。
3. $x^2y^2 + y^2z^2 + z^2x^2 = 0$。作为关于$z$的多项式，这是$(x^2 + y^2)z^2 + x^2y^2$。它不可约，因为$-(x^2 + y^2)$在$k(x, y)$中不是平方。点$[0 : 0 : 1]$的最低部分为$x^2 + y^2$，所以它是结点；由对称性，另外两个坐标点也是结点。所以$g \le 3 - 3 = 0$，且没有其他奇点。
:::

::: figure fig:blw-near {fig=g7-blw-near width=0.85}
曲线$y^2z^3 = x^5$的奇点及其无穷近点。每个圆圈中的数字是重数$m$，其上方数字是$m(m - 1)/2$。总和为$6 = (5 - 1)(5 - 2)/2$。
:::

## 计算

@fig:blw-near中的树可以计算。$f_m(1, y_1)$的简单根给出光滑点（@prop:blw-strict），所以只需考虑重根。

::: algorithm alg:blw-resolve (无穷近点的重数)
*输入：* 无重复因子的$f \in k[x, y]$，$f(0, 0) = 0$。*输出：* 原点重数$m$，以及每个可能为奇点的无穷近点的相同数据。

1. 求重数$m$和最低部分$f_m$。若$m = 1$，停止。
2. 对$f_m(1, y_1)$的每个重根$c$，将$f(x, x(c + v))$除以$x^m$，并对所得结果（关于$x$和$v$的多项式）应用该算法。
3. 如果$x^2$整除$f_m$，则将$f(x_1y, y)$除以$y^m$，并对结果应用该算法。
:::

```go file=examples/G7/blowup/blowup.go region=resolve
m, low := f.Lowest()
node := &Node{Mult: m}
if m <= 1 {
    return node, nil
}
roots, err := low.MultipleRoots() // directions y = cx
if err != nil {
    return nil, err
}
for _, c := range roots {
    next, err := Resolve(f.Chart(c, m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
if low.VerticalOrder() >= 2 { // the direction x = 0
    next, err := Resolve(f.Swap().Chart(new(big.Rat), m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
return node, nil
```

该过程由@thm:blw-resolution终止。该程序处理有理数，若重根不是有理数，则会报错停止。

::: algorithm alg:blw-genus (不可约平面曲线的亏格)
*输入：* 特征为$0$的域上的一个次数为$d$的不可约形式$F$，以及它的奇点列表。*输出：* 几何亏格。

1. 从$g = (d - 1)(d - 2)/2$开始。
2. 对于每个奇点，将其移到仿射平面的原点，并应用@alg:blw-resolve。
3. 对于结果中的每个重数$m$，从$g$中减去$m(m - 1)/2$。
:::

::: check chk:blw-genus
1. 在所有三个问题中，设 $\operatorname{char} k = 0$。一个不可约四次曲线有一个类型为 $A_3$ 的点，且没有其他奇点。它的几何亏格是多少？
2. 为什么不可约四次曲线不能同时有三重点和二重点？请给出两个理由。
3. 求$y^2z = x^3$的几何亏格，其中@eq:blw-genus。
:::
