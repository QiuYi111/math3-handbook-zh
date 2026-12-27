---
title: 除子与次数
---

## 除子

我们把一个函数的所有零点和极点写成一个形式和。

::: definition def:cdiv-divisor (除子、次数、函数的除子)
曲线$C$上的**除子**$D = \sum_p n_p \, p$是$C$中点的有限形式和，系数$n_p$为整数。*次数*$D$是$\deg D = \sum_p n_p$。若所有$n_p \ge 0$，则除子$D$是*有效的*。若$D - E$有效，我们记作$D \ge E$。函数的*除子*$f \in k(C)$（$f \ne 0$）为
$$ \operatorname{div} f = \sum_{p \in C} (\operatorname{ord}_p f) \, p . $$ {#eq:cdiv-div}
这种形式的除子称为*主除子*。
:::

::: lean def:cdiv-divisor
:::

@eq:cdiv-div中的和由@lem:cdiv-finite可知是有限的。除子以点为基构成自由阿贝尔群，次数是到$\mathbb{Z}$的同态。我们记$n_p(D)$为$D$中$p$的系数。对于$\mathbb{P}^1$中用数表示的点，我们使用方括号：$2[0] - [\infty]$是直线上除子的记号，不是数。由@eq:cdiv-order-rules，
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = -\operatorname{div} f . $$ {#eq:cdiv-div-product}
若$\operatorname{div} f \ge 0$，则$f$处处正则，因此$f$是常数（@cor:mrat-constant）。所以，除子相同的两个函数只相差一个常数因子。

::: example ex:cdiv-cubic-divisors (三次曲线上的除子)
在$y^2 = x^3 - x$上（$\operatorname{char} k \ne 2$），@ex:cdiv-cubic-orders给出
$$ \operatorname{div} x = 2 \, (0, 0) - 2 \, O , \qquad \operatorname{div} y = (0, 0) + (1, 0) + (-1, 0) - 3 \, O . $$ {#eq:cdiv-cubic-divisors}
没有其他零点，因为$x = 0$只在$(0, 0)$处成立，而$y = 0$只在三个点处成立。
:::

## 态射的次数

设$\varphi : C \to C'$是曲线间的非常数态射。它是满射，且$\varphi^*$使$k(C)$成为$k(C')$的扩张（@cor:cdiv-fields）。两个域都是在$k$上超越次数为$1$的有限生成域，因此该扩张是有限的。

::: definition def:cdiv-morphism-degree (次数与分歧指数) {lean="none: Mathlib has no morphisms of smooth projective curves with pullbacks of functions, so their degree and ramification indices have no statement there"}
曲线**态射的次数**$\varphi : C \to C'$（非常数）是$\deg \varphi = [k(C) : \varphi^*k(C')]$。*分歧指数*是$\varphi$在$p \in C$处的$e_p = \operatorname{ord}_p(\varphi^*u)$，其中$u$是$\varphi(p)$处的一致化元。若$e_p > 1$，则称$\varphi$在$p$处*分歧*，而$\varphi(p)$是一个*分支点*。
:::

数$e_p$与$u$的选取无关，因为$\varphi^*$把$\mathcal{O}_{C',\varphi(p)}$的单位映到$\mathcal{O}_{C,p}$的单位。我们有$e_p \ge 1$，且
$$ \operatorname{ord}_p(\varphi^*f) = e_p \cdot \operatorname{ord}_{\varphi(p)} f \qquad \text{for } f \in k(C') . $$ {#eq:cdiv-order-pullback}

把多项式$t^3 - 3t$看作态射$\mathbb{P}^1 \to \mathbb{P}^1$上的映射（@fig:cdiv-fibres）。一般纤维有三个点。在$2$和$\infty$上方点更少，但分歧指数之和仍为$3$。

::: figure fig:cdiv-fibres {fig=g7-cdiv-fibres width=0.85}
$\varphi(t) = t^3 - 3t$的四条纤维，其中$\operatorname{char} k \ne 2, 3$。大数字是分歧指数，小数字是$t$的取值。例如$t^3 - 3t - 2 = (t + 1)^2(t - 2)$。每条纤维的和为$3$。
:::

::: theorem thm:cdiv-degree (纤维中的点) {lean="none: Mathlib has the fundamental identity for Dedekind domains, but not for morphisms of smooth projective curves with the points of a fibre"}
设$\varphi : C \to C'$是光滑射影曲线间的非常数态射。对每个$q \in C'$，
$$ \sum_{p \in \varphi^{-1}(q)} e_p = \deg \varphi . $$ {#eq:cdiv-fibre-sum}
:::

::: proof
设$n = \deg\varphi$，并把$k(C')$与其在$k(C)$中的像等同。每个纤维是闭集，且不是$C$的全部，因此是有限集。由@prop:vdim-finite-fibres可知，态射$\varphi$是有限态射。所以$q$有一个仿射开邻域$V$，使得$\varphi^{-1}(V)$是仿射的，且$B = k[\varphi^{-1}(V)]$是$A = k[V]$上的有限生成模。

*局部化。* 设$S \subseteq A$为满足$s(q) \ne 0$的函数的集合。则$S^{-1}A = \mathcal{O}_{C',q}$是一个离散赋值环，其一致化元为$u$。环$B_q = S^{-1}B$是它上的有限生成模，且无挠，因为它位于域$k(C)$中。所以它是自由的（A4，@cor:snf-torsion-free）。设$r$为其秩。若将$u$取逆，就得到$k(C')$上维数为$r$的整环。这个整环是一个域，其分式域为$k(C)$。所以它是$k(C)$，且$r = n$。由于$\mathcal{O}_{C',q}/(u) = k$，
$$ \dim_k B_q/uB_q = n . $$ {#eq:cdiv-fibre-dimension}

*极大理想。* $B$的极大理想对应$\varphi^{-1}(V)$中的点$p$。$p$的理想与$\varphi^*(S)$相交当且仅当$\varphi(p) \ne q$。所以$B_q$的极大理想对应纤维$\varphi^{-1}(q)$中的点$p_1, \dots, p_s$，而在$p_i$的理想$\mathfrak{m}_i$处的局部化是$\mathcal{O}_{C,p_i}$。这些是离散赋值环。因此$B_q$是 Dedekind 整环（A7，@prop:dede-local），且
$$ uB_q = \mathfrak{m}_1^{e_1} \cdots \mathfrak{m}_s^{e_s} \quad \text{with } e_i = \operatorname{ord}_{p_i}(u) = e_{p_i} $$ {#eq:cdiv-fibre-ideal}
（A7，@thm:dede-factorization）。由中国剩余定理（A4，@thm:rcrt-crt），$B_q/uB_q$是各环$B_q/\mathfrak{m}_i^{e_i}$的乘积。其中每个环都是$\mathcal{O}_{C,p_i}/(t_i^{e_i})$，在$p_i$处有统一化元$t_i$。它以$1, t_i, \dots, t_i^{e_i - 1}$为$k$上的基。所以$\dim_k B_q/uB_q = e_1 + \dots + e_s$，而@eq:cdiv-fibre-dimension给出所断言的结果。
:::

在定理$k(C)$中，不必假设在$k(C')$上可分。

::: example ex:cdiv-frobenius (弗罗贝尼乌斯映射)
设$\operatorname{char} k = p > 0$，并设$\varphi : \mathbb{P}^1 \to \mathbb{P}^1$为$t \mapsto t^p$。则$\varphi^*k(t) = k(t^p)$，且$\deg\varphi = p$。$k$中的每个元素恰有一个$p$次方根，因此$\varphi$是双射。由于$t^p - a^p = (t - a)^p$，每个分歧指数都是$p$。所以每个纤维只有一个点，计$p$次。映射$\varphi$是双射态射，但不是同构。
:::

::: corollary cor:cdiv-degree-zero (零点个数等于极点个数）{lean="none: Mathlib 中没有从曲线上的函数到 P^1 的态射，因此通过 [k(C) : k(f)] 计算零点和极点的个数})] has no statement there"}
设$f \in k(C)$不是常数。函数$f$的零点个数与函数$f$的极点个数（按重数计算）都等于$[k(C) : k(f)]$。对每个非零$f \in k(C)$，都有$\deg \operatorname{div} f = 0$。
:::

::: proof
把$f$看作态射$C \to \mathbb{P}^1$（@prop:cdiv-extend）。它的次数为$[k(C) : k(f)]$。直线上的坐标$t$是$0$处的一致化元，其拉回为$f$。所以在$f$的零点$p$处有$e_p = \operatorname{ord}_p f$。在极点处有$e_p = \operatorname{ord}_p(1/f) = -\operatorname{ord}_p f$。我们对$0$和$\infty$的纤维应用@thm:cdiv-degree。
:::

::: corollary cor:cdiv-one-pole (一个单极点) {lean="none: Mathlib has no morphism to P^1 from a function on a curve and no degree of morphisms of curves, so this corollary has no statement there"}
如果某个$f \in k(C)$恰好有一个极点，且该极点的阶为$1$，那么$f : C \to \mathbb{P}^1$是同构。
:::

::: proof
由@cor:cdiv-degree-zero可知，$f$的次数为$1$。所以$k(C) = k(f)$，且由@cor:cdiv-fields可知$f$是同构。
:::

这就回答了开头关于三次曲线上每个点的问题。当$\operatorname{char} k \ne 2$时，曲线$y^2 = x^3 - x$不是有理曲线（@prop:mrat-cubic-not-rational）。所以在它上面，不存在只有一个单极点而没有其他极点的函数。

## 直线及形式的除子

设$C \subseteq \mathbb{P}^n$，并设$G$是次数为$e$、在$C$上不恒为零的形式。在$p \in C$处选取满足$L(p) \ne 0$的线性形式$L$，并令$\operatorname{ord}_p G = \operatorname{ord}_p(G/L^e)$。这与$L$的选取无关。对于光滑平面曲线，函数的阶和形式的阶都按第6章的定义（@def:pcrv-order）。*形式的除子*是$\operatorname{div} G = \sum_p (\operatorname{ord}_p G) \, p$。它是有效的。若$G$与$G'$次数相同，则
$$ \operatorname{div} G - \operatorname{div} G' = \operatorname{div}(G/G') . $$ {#eq:cdiv-form-quotient}
所以$\operatorname{div} G$的次数只取决于$e$。我们记$H$为线性形式的除子，并称之为*超平面截线*；若$n = 2$，则称之为*直线截线*。于是$\deg \operatorname{div} G = e \cdot \deg H$。对于次数为$d$的光滑平面曲线$C = V(F)$，$G$在$p$处的阶是交数$i_p(F, G)$（@prop:bzt-order）。贝祖定理（@thm:bzt-bezout）给出$\deg \operatorname{div} G = de$。特别地，光滑平面曲线的直线截线的次数为$d$。在@fig:cdiv-divisor-line中，这就给出了两个函数的除子。

::: figure fig:cdiv-divisor-line {fig=g7-cdiv-divisor-line width=0.95}
三次曲线$y^2 = x^3 - x$上的三条直线。直线$L$与它交于$p$、$q$和$r$。直线$T$是点$p$处的切线，并与曲线再次交于$s$。竖直线$M$经过$r$、$r'$和无穷远点$O$。所以$\operatorname{div}(L/M) = p + q - r' - O$和$\operatorname{div}(T/L) = p + s - q - r$。
:::

在这条三次曲线上，无穷线给出$3O$。因此，经过$p$、$q$和$r$的直线的仿射方程$\lambda(x, y) = 0$是一个函数，其
$$ \operatorname{div} \lambda = p + q + r - 3 \, O . $$ {#eq:cdiv-three-points}

## 除子的类别

::: definition def:cdiv-class-group (线性等价与类群)
曲线$C$上的两个除子$D$和$E$*线性等价*，记作$D \sim E$，如果$D - E$是主除子。曲线$C$的**除子类群**是所有除子模去主除子所得的群$\operatorname{Cl}(C)$。次数为$0$的类构成子群$\operatorname{Cl}^0(C)$。
:::

::: lean def:cdiv-class-group
:::

由@cor:cdiv-degree-zero，等价的除子具有相同的度。因此，度是一个满射同态$\operatorname{Cl}(C) \to \mathbb{Z}$，其核为$\operatorname{Cl}^0(C)$。由@eq:cdiv-form-quotient，$C \subseteq \mathbb{P}^n$的所有超平面截面都在同一个类中，并且对次数为$e$的齐次形式有$\operatorname{div} G \sim eH$。

::: proposition prop:cdiv-line-classes (直线上的类) {lean="none: Mathlib has no isomorphisms of smooth projective curves with P^1 and no degree map on the class group of P^1 as a curve"}
对于一条光滑射影曲线 $C$，我们有 $\operatorname{Cl}^0(C) = 0$ 当且仅当 $C \cong \mathbb{P}^1$。因此 $\deg : \operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$ 是一个同构。
:::

::: proof
根据第8.1节，$\mathbb{P}^1$上的所有次数为$0$的除子都是主除子。反之，设$\operatorname{Cl}^0(C) = 0$，且设$p \ne q$是$C$上的点。则$q - p = \operatorname{div} f$对某个$f$成立。这个函数有一个极点，阶数为$1$，我们应用@cor:cdiv-one-pole。
:::

在光滑三次曲线上，$\operatorname{Cl}^0(C)$的元素对应于点（@exr:cdiv-cubic-classes）。

一个非常数态射$\varphi : C \to C'$也会移动除子。对于一点$q \in C'$令$\varphi^*q = \sum_{p \in \varphi^{-1}(q)} e_p \, p$，并由线性关系将其推广到所有除子。由@thm:cdiv-degree和@eq:cdiv-order-pullback
$$ \deg \varphi^*D = \deg\varphi \cdot \deg D , \qquad \varphi^*\operatorname{div} f = \operatorname{div} \varphi^*f . $$ {#eq:cdiv-pullback}
所以$\varphi^*$是一个同态$\operatorname{Cl}(C') \to \operatorname{Cl}(C)$。

## 计算除子

设$C$是$y^2 = h(x)$在$k = \overline{\mathbb{F}}_p$上的光滑模型，其中$p$为奇数，$h$的系数属于$\mathbb{F}_p$，次数为奇数$e$，且仅有单根。在仿射部分无极点的函数是$f = A(x) + B(x)y$。其*范数*是多项式
$$ N = (A + By)(A - By) = A^2 - B^2h . $$ {#eq:cdiv-norm}
映射$(x, y) \mapsto (x, -y)$将$f$变为$A - By$。因此，对于每一个$a \in k$，在$x = a$处的$N$的阶数等于在具有$x = a$的各点处的$f$的阶数之和。多项式$A$和$B$在此处的系数属于$\mathbb{F}_p$。该算法找出坐标在$\mathbb{F}_p$的各点处的阶数，并将所有其他点处的阶数相加。

::: algorithm alg:cdiv-divisor ($y^2 = h(x)$上函数的除子)
$h$，以及一个非零函数$f = A(x) + B(x)y$，其系数属于$\mathbb{F}_p$。输出：$f$在$O$处及每个坐标属于$\mathbb{F}_p$的点处的阶数，以及其他点处的阶数之和。

1. 放入$\operatorname{ord}_O f = -\max(2\deg A, \ 2\deg B + e)$，不包含零多项式的项。
2. 对于一点$(a, 0)$，设$m$和$n$分别为$A$和$B$在$a$处的阶。$f$的阶是$\min(2m, 2n + 1)$。
3. 对于点$(a, b)$，取$b \ne 0$中的最大公幂：$A = (x - a)^rA_1$和$B = (x - a)^rB_1$。若$A_1(a) + B_1(a)b \ne 0$，则阶为$r$。否则阶为$r$加上$A_1^2 - B_1^2h$在$a$处的阶。
4. 其余阶的和是$\deg N$减去$N$在那些$a \in \mathbb{F}_p$处的阶，其中$h(a)$是$\mathbb{F}_p$中的平方。
:::

```go file=examples/G7/divisors/divisors.go region=divisor
// Div returns the divisor of f, not 0.
func (c Curve) Div(f Func) Divisor {
    d := Divisor{Orders: map[Point]int{}, AtO: 2 - 2*len(f.A)} // the degree of A is len(f.A)-1
    if len(f.B) > 0 {
        d.AtO = min(d.AtO, 3-2*len(f.B)-len(c.H))
    }
    norm := c.Norm(f)
    for x := 0; x < c.P; x++ {
        var n int
        n, norm = c.split(norm, x)
        if points := c.Over(x); len(points) == 0 {
            d.Rest += n
        } else {
            for _, q := range points {
                if o := c.Order(f, q); o != 0 {
                    d.Orders[q] = o
                }
            }
        }
    }
    d.Rest += len(norm) - 1 // zeros over x outside F_p
    return d
}
```

第一步是@eq:cdiv-hyperelliptic-orders：两个极点阶数不同，一个为偶数，一个为奇数。在第二步中，函数$y$是正规化元，且$x - a$的阶为$2$。因此这两个项的次数仍然一奇一偶。在第三步中，函数$x - a$是正规化元。若$f_1 = A_1 + B_1y$在$(a, b)$处为$0$，则$A_1 - B_1y$在该点不为$0$。否则$A_1(a) = 0$和$2bB_1(a) = 0$，以及$A_1$和$B_1$将有公共根。因此$f_1$与其范数的阶相同。这些检验验证了每个除子的度为$0$、乘积对应阶数之和，以及直线给出@eq:cdiv-three-points。

对于$y^2 = x^3 - x$上关于$\mathbb{F}_7$的$y - x$，程序求得在$(0, 0)$处的阶为$1$，在$O$处的阶为$-3$，其余各点的阶数之和为$2$。手动计算：$N = x^2 - (x^3 - x) = -x(x^2 - x - 1)$，且$x^2 - x - 1$在$\mathbb{F}_7$中没有根，因为其判别式$5$不是平方数。它在$\overline{\mathbb{F}}_7$中的两个根给出直线$y = x$上的另外两个点。

::: check chk:cdiv-degree
1. 函数$x^2$在$y^2 = x^3 - x$上给出一个到$\mathbb{P}^1$的态射。它的次数是多少？在$0$处的分歧指数是多少？
2. 设$p = (a, b)$和$q = (a, -b)$为$y^2 = x^3 - x$上的两点。证明$p + q \sim 2O$。
3. 一条曲线$C$带$\operatorname{Cl}^0(C) \ne 0$是否可以有其唯一极点为阶数$2$的函数？
:::
