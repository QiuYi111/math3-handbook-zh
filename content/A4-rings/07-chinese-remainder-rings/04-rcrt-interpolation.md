---
title: 插值
---

低年级各卷通过给定的点求多项式（S17），A2第3章为此构造了拉格朗日基（@def:dual-lagrange-basis）。本节说明，插值就是环$F[x]$中的中国剩余定理。$f$模$x - a$的余数是值$f(a)$，所以一个同余方程组就是一组取值。理想$(x - a)^m$给出的信息更多：它们还确定了导数值。

## 拉格朗日插值法

设$F$为一个域，设$a_0, a_1, \dots, a_n$是$F$中互不相同的元素。由@ex:rcrt-coprime-poly可知，理想$(x - a_i)$两两互素，它们的乘积为$(m)$。
$$ m = (x - a_0)(x - a_1) \cdots (x - a_n) . $$
由@prop:pring-factor-theorem，在$a_i$处求值得$F[x]/(x - a_i) \cong F$，且$f$的类映射到$f(a_i)$。因此，@thm:rcrt-crt给出一个同构。
$$ F[x]/(m) \;\cong\; F^{n+1}, \qquad f \mapsto (f(a_0), f(a_1), \dots, f(a_n)) . $$ {#eq:rcrt-values}
用$m$作除法（@thm:pring-division），可使每个模$m$的类恰好有一个代表元，该代表元是$0$或次数不超过$n$。这两点共同给出该定理。

::: theorem thm:rcrt-interpolation (插值)
设$F$为一个域，设$a_0, \dots, a_n$为$F$中互不相同的元素，设$b_0, \dots, b_n$为$F$中的任意元素。存在唯一的多项式$f$∈$F[x]$，它要么是$0$，要么次数不超过$n$，且对每个$i$都有$f(a_i) = b_i$。它就是
$$ f = \sum_{i=0}^{n} b_i \, l_i, \qquad l_i = \prod_{j \neq i} \frac{x - a_j}{a_i - a_j} . $$
:::

::: proof
由@eq:rcrt-values可知，存在模$m$的类，其值为$b_0, \dots, b_n$，且这样的类只有一个。该类中次数不超过$n$的唯一的$f$就是它除以$m$的余数。两个次数不超过$n$且取值相同的多项式属于同一类，因为它们的差有$n + 1$个根$a_i$，所以是$m$（@thm:pring-roots）的倍数。它的次数不超过$n$，因此它是$0$。

对于这个公式，可参照@thm:rcrt-crt的证明。对$j \neq i$而言，元素$e_i$必须满足$1$模$x - a_i$，并且属于理想$(x - a_j)$的乘积。对$j \neq i$的$x - a_j$，多项式$l_i$都是其倍数，并且$l_i(a_i) = 1$。因此$e_i = l_i$可行，且$f = \sum b_i l_i$的值为$b_i$。每个$l_i$的次数为$n$，所以$f$是$0$或次数不超过$n$。
:::

::: lean thm:rcrt-interpolation
:::

$l_i$是 A2 的拉格朗日基，该定理就是@prop:dual-lagrange。方程@eq:rcrt-idempotents成为恒等式
$$ l_i \, l_j \equiv 0 \ (i \neq j), \qquad l_i^2 \equiv l_i, \qquad l_0 + l_1 + \dots + l_n \equiv 1 \pmod m . $$
最后一个式子是多项式的等式，不只是同余式。两边次数都不超过$n$，且在$n + 1$个节点处取值相同。

::: example ex:rcrt-three-points (三个点)
求$\mathbb{Q}[x]$中次数不超过$2$的$f$，满足$f(0) = 1$、$f(1) = 3$和$f(3) = 2$。节点$0$、$1$、$3$的拉格朗日基为
$$ l_0 = \frac{(x - 1)(x - 3)}{3}, \qquad l_1 = -\frac{x(x - 3)}{2}, \qquad l_2 = \frac{x(x - 1)}{6} . $$
所以
$$ f = l_0 + 3 l_1 + 2 l_2 = \frac{-5x^2 + 17x + 6}{6} . $$
检查：$f(1) = 18/6 = 3$和$f(3) = 12/6 = 2$。
:::

@fig:rcrt-interpolation绘制了三个基本多项式及其组合。

::: figure fig:rcrt-interpolation {fig=a4-rcrt-interpolation width=0.95}
(a) 节点$0$、$1$和$3$的拉格朗日基多项式$l_0$、$l_1$和$l_2$。每个多项式在自己对应的节点处取值$1$，该节点用点标出；在其余两个节点处取值$0$。(b) 经过点$(0, 1)$、$(1, 3)$和$(3, 2)$的多项式$f = l_0 + 3 l_1 + 2 l_2$。
:::

在有限域$\mathbb{F}_p$上，同样的方法最多适用于$p$个节点，因为节点必须是$\mathbb{F}_p$中互不相同的元素。在不是域的环上，该方法可能失效。在$\mathbb{Z}[x]$中，理想$(x)$和$(x - 2)$不互素（@ex:rcrt-coprime-poly），事实上，满足$f(0) = 0$和$f(2) = 1$的多项式是$x/2$，它不属于$\mathbb{Z}[x]$。

::: algorithm alg:rcrt-polynomials (在素域上的插值)
1. $m \gets (x - a_0)(x - a_1) \cdots (x - a_n)$, $f \gets 0$
2. 对于$i = 0, \dots, n$
3. | $m_i \gets m / (x - a_i)$，用除法求余数
4. | $v \gets m_i(a_i)$；若 $v = 0$，停止：两个节点相等
5. | $e_i \gets v^{-1} m_i$
6. | $f \gets f + b_i e_i$
7. 返回 $f$
:::

第 3 步把乘积$\prod_{j \neq i}(x - a_j)$换成一个除法，第 5 步对它进行缩放，使其在$a_i$处的值为$1$。程序包`crt`使用第 2 章的`fpoly`来处理$\mathbb{F}_p$上的多项式：

```go file=examples/A4/crt/crt.go region=polynomials
m := fpoly.New(p, 1) // m = (x - a_0)(x - a_1) ... (x - a_n)
for _, a := range xs {
    m = m.Mul(fpoly.New(p, -a, 1))
}
f := fpoly.Zero(p)
for i, a := range xs {
    mi, r := m.DivMod(fpoly.New(p, -a, 1)) // m_i = m / (x - a_i)
    if !r.IsZero() {
        panic("crt: impossible remainder")
    }
    v := mi.Eval(a) // m_i(a_i), not 0 when the nodes are distinct
    if v == 0 {
        panic("crt: two nodes are equal modulo p")
    }
    e := mi.Scale(fpoly.InvMod(v, p)) // e_i(a_i) = 1, e_i(a_j) = 0
    f = f.Add(e.Scale(ys[i]))
}
return f
```

## 埃尔米特插值

现在把$x - a$换成幂$(x - a)^m$。令$x = (x - a) + a$，展开后把$f$写成$x - a$的幂：
$$ f = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots . $$
那么$f \bmod (x - a)^m$等于$c_0 + c_1(x - a) + \dots + c_{m-1}(x - a)^{m-1}$。当$F = \mathbb{Q}$、$\mathbb{R}$或$\mathbb{C}$时，求导$j$次并令$x = a$，得到$f^{(j)}(a) = j! \, c_j$。所以，模$(x - a)^m$时，$f$的类由值$f(a), f'(a), \dots, f^{(m-1)}(a)$确定，而这些值可以任意取。

::: corollary cor:rcrt-hermite (埃尔米特插值)
设$F$为$\mathbb{Q}$、$\mathbb{R}$或$\mathbb{C}$。设$a_1, \dots, a_k$是$F$中互不相同的元素，$m_1, \dots, m_k \geq 1$且$N = m_1 + \dots + m_k$。对于$F$中任意值$b_{ij}$，存在唯一的多项式$f$，它是$0$或次数小于$N$，并且满足
$$ f^{(j)}(a_i) = b_{ij} \qquad \text{for } 1 \leq i \leq k \text{ and } 0 \leq j < m_i . $$
:::

::: proof
理想$(x - a_i)$两两互素，所以由@lem:rcrt-coprime-product可知，理想$(x - a_i)^{m_i}$也两两互素。它们的乘积为$(h)$，其中$h = \prod (x - a_i)^{m_i}$，次数为$N$。由@thm:rcrt-crt，
$$ F[x]/(h) \cong F[x]/(x - a_1)^{m_1} \times \dots \times F[x]/(x - a_k)^{m_k} . $$
由推论前的说明可知，值$b_{ij}$在每个因子中确定一个类。因此它们确定模$h$的一个类，该类除以$h$的余数是唯一的$f$，次数小于$N$。
:::

对于一个点，这个推论就是多项式的泰勒公式。对于$m_i = 1$，它是@thm:rcrt-interpolation。

::: example ex:rcrt-hermite (两点的值与斜率)
求次数不超过$3$的$f$，满足$f(0) = 0$、$f'(0) = 1$、$f(1) = 1$和$f'(1) = 0$。前两个条件说明$f \equiv x \pmod{x^2}$，所以$f = x + x^2 (c + dx)$。然后有$f(1) = 1 + c + d = 1$和$f'(1) = 1 + 2(c + d) + d = 0$。因此$d = -1$、$c = 1$，且
$$ f = x + x^2 - x^3 . $$
@fig:rcrt-hermite画出了这条曲线及其两条切线。
:::

::: figure fig:rcrt-hermite {fig=a4-rcrt-hermite width=0.7}
三次曲线$f = x + x^2 - x^3$满足$f(0) = 0$和$f'(0) = 1$，以及$f(1) = 1$和$f'(1) = 0$。短线是在$0$处和$1$处的切线，斜率分别为$1$和$0$。
:::

::: check chk:rcrt-interpolation
1. 求$\mathbb{Q}[x]$中次数不超过$2$的$f$，满足$f(-1) = 4$、$f(0) = 1$和$f(1) = 0$。
2. 求$\mathbb{F}_5$上次数不超过$2$的多项式$f$，满足$f(1) = 1$、$f(2) = 0$和$f(3) = 0$。
3. 求次数不超过$2$、且满足$f(0) = 1$、$f'(0) = 2$和$f(1) = 0$的$f$。
:::
