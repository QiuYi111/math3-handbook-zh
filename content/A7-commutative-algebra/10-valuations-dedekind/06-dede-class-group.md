---
title: 理想类群
---

每个非零数都生成一个主理想，而$\mathbb{Z}[\sqrt{-5}]$中的理想$P$表明，并非每个理想都能这样产生。二者的差异构成一个群。

::: definition def:dede-class-group (理想类群)
设$A$为戴德金环，其分式域为$K$。**理想类群**$\operatorname{Cl}(A)$是$A$的非零分式理想构成的群，模去由$\alpha A$（其中$\alpha \in K^\times$）构成的主理想子群。我们用$[I]$表示$I$的类。
:::

::: lean def:dede-class-group
:::

所以$[I] = [J]$当且仅当$J = \alpha I$对某个$\alpha \in K^\times$成立。通分后可知，每个类都包含一个$A$的理想。

::: proposition prop:dede-class-trivial (平凡理想类群)
对于戴德金环$A$，以下条件等价：$\operatorname{Cl}(A)$平凡；$A$是主理想整环；$A$是唯一分解整环。
:::

::: proof
前两个条件等价，因为每个非零理想都是主理想，当且仅当每个非零分式理想都是主理想。主理想整环是唯一分解整环（A4，@thm:ufd-pid-ufd）。设$A$为唯一分解整环，$\mathfrak{p}$为非零素理想。$\mathfrak{p}$中的非零元素是素元的乘积，因此其中必有一个素元$\pi$属于$\mathfrak{p}$。理想$(\pi)$是非零素理想，所以是极大理想，从而$\mathfrak{p} = (\pi)$。由@thm:dede-factorization，每个非零理想都是主理想的乘积。
:::

::: lean prop:dede-class-trivial
:::

一个域、$\mathbb{Z}$、$\mathbb{Z}[i]$、$k[x]$以及每一个离散赋值环都有平凡类群。接下来的目标是$\mathbb{Z}[\sqrt{-5}]$的类群。

## 理想的范数

对于戴德金环$A$的非零理想$I$，设$N(I)$为$A/I$的元素个数。范数把关于理想的问题转化为关于整数的问题。

::: lemma lem:dede-norm (范数是乘性的)
1. 设$A$为戴德金环，且对每个非零素理想$\mathfrak{p}$，$A/\mathfrak{p}$都是有限的。则$N(I)$有限，并且对所有非零理想$I$、$J$，都有$N(IJ) = N(I)N(J)$。
2. 设$A = \mathbb{Z}[\sqrt d]$，且$d$不是平方数。则对每一个非零$\alpha \in A$，$\alpha A$在$A$中的指数为$|N(\alpha)|$。
:::

::: proof
1. 由@thm:dede-factorization，只需对非零素理想$\mathfrak{p}$证明$N(I\mathfrak{p}) = N(I)N(\mathfrak{p})$。这意味着$I/I\mathfrak{p}$有$N(\mathfrak{p})$个元素。它是域$A/\mathfrak{p}$上的向量空间，并且由唯一分解性可知它不为$0$。若理想$J$满足$I\mathfrak{p} \subseteq J \subseteq I$，则得到$\mathfrak{p} \subseteq I^{-1}J \subseteq A$，所以$J$是$I\mathfrak{p}$或$I$。因此$I/I\mathfrak{p}$的维数为$1$。
2. 对于$\alpha = a + b\sqrt d$，基元素$1$、$\sqrt d$乘以$\alpha$后分别变为$a + b\sqrt d$和$bd + a\sqrt d$。行列式为$a^2 - db^2 = N(\alpha)$。当行列式不为$0$时，整数矩阵的像的指数等于其行列式的绝对值，这由Smith标准形（A4，@thm:snf-smith）可得。
:::

::: lean lem:dede-norm
:::

若$N(I) = n$，则$A/I$中$n \cdot 1 = 0$，所以$n \in I$且$I$整除$(n)$。因此，要寻找范数较小的理想，就对素数进行分解。

::: proposition prop:dede-quadratic-primes ($\mathbb{Z}[\sqrt d]$中的质数)
设$d \ne 0, 1$为无平方因子的整数，且$d \equiv 2, 3 \pmod 4$，$A = \mathbb{Z}[\sqrt d]$，$p$为素数。

1. 若$r^2 \equiv d \pmod p$对某个整数$r$成立，则$\mathfrak{p} = (p, \sqrt d - r)$与$\mathfrak{p}' = (p, \sqrt d + r)$是范数为$p$的素理想，且$(p) = \mathfrak{p}\mathfrak{p}'$。它们相等当且仅当$p \mid 2r$。
2. 如果$d$不是模$p$的平方，则$(p)$是一个范数为$p^2$的素理想。
:::

::: proof
由@prop:intx-quadratic，$A$是整闭的，因此是戴德金环，并且$A/(p) \cong \mathbb{F}_p[x]/(x^2 - d)$。

1. 将$\sqrt d$送入$r$定义了一个环同态$A \to \mathbb{F}_p$，其核为$\mathfrak{p}$，因此$\mathfrak{p}$是一个范数为$p$的素理想。同样的结论适用于$\mathfrak{p}'$，其核为$-r$。乘积$\mathfrak{p}\mathfrak{p}'$由$p^2$、$p(\sqrt d + r)$、$p(\sqrt d - r)$和$d - r^2$生成，这些元素均属于$(p)$。理想$\mathfrak{p}\mathfrak{p}'$与$(p)$的范数均为$p^2$，因此二者相等。若$\mathfrak{p} = \mathfrak{p}'$，则$2r \in \mathfrak{p} \cap \mathbb{Z} = p\mathbb{Z}$。若$p \mid 2r$，则$\sqrt d + r = (\sqrt d - r) + 2r \in \mathfrak{p}$，且这两个理想相同。
2. 多项式$x^2 - d$在$\mathbb{F}_p$上不可约，因此$A/(p)$是一个有$p^2$个元素的域。
:::

::: lean prop:dede-quadratic-primes
:::

::: algorithm alg:dede-factor ($(p)$在$\mathbb{Z}[\sqrt d]$中的素因子)
输入：素数$p$和无平方因子的整数$d \ne 0, 1$。输出：$(p)$的素因子（含重复），或者若$\mathbb{Z}[\sqrt d]$不是整闭的则报错。

```go file=examples/A7/dedekind/dedekind.go region=factor
if mod(d, 4) == 1 {
    return nil, fmt.Errorf("Z[√%d] is not integrally closed", d)
}
for r := int64(0); r < p; r++ {
    if mod(r*r-d, p) == 0 { // a root r of x^2 - d modulo p
        one := Generated(d, Elem{p, 0}, Elem{-r, 1})
        two := Generated(d, Elem{p, 0}, Elem{r, 1})
        return []Ideal{one, two}, nil // equal when 2r = 0 modulo p
    }
}
return []Ideal{Generated(d, Elem{p, 0})}, nil // no root: (p) is prime
```
:::

当$d \equiv 1 \pmod 4$时，环$\mathbb{Z}[\sqrt d]$不是戴德金环，在$2$处分解失败。包含$2$的唯一素理想是$I = (2, 1 + \sqrt d)$。由于$(1 + \sqrt d)^2 = 2(1 + \sqrt d) + (d - 1)$和$4 \mid d - 1$，得到$I^2 = 2I$。若$(2)$是若干素理想的乘积，它将是$I$的幂。但$I$和$I^2 = 2I$的指数分别为$2$和$8$，而$(2)$的指数为$4$。

## $\mathbb{Z}[\sqrt{-5}]$的类群

在复平面上看$\mathbb{Z}[\sqrt{-5}]$。非零理想$I$是一个格，且$\alpha$的绝对值的平方为$N(\alpha)$。在$\mathbb{Z}[\sqrt d]$中，当$d > 0$时，范数不是绝对值的平方，所以下面的论证只覆盖$d < 0$。格的*面积*是它的一组基张成的平行四边形的面积。对整个环，面积为$\sqrt 5$；对$I$，面积为$\sqrt 5\,N(I)$。

::: lemma lem:dede-short-vector (格中的短向量)
设$\Lambda = \mathbb{Z}\alpha_1 + \mathbb{Z}\alpha_2 \subset \mathbb{C}$是面积为$\Delta > 0$的格。绝对值最小的非零$\alpha \in \Lambda$满足$|\alpha|^2 \le \frac{2}{\sqrt 3}\Delta$。
:::

::: proof
由于$\alpha$最短，对$m \ge 2$有$\alpha/m \notin \Lambda$。因此它在基$\alpha_1, \alpha_2$下的坐标互素，且$\alpha$是$\Lambda$的一组基$\alpha, \beta$的一部分。设$h$是$\beta$到直线$\mathbb{R}\alpha$的距离，则$\Delta = |\alpha|h$。给$\beta$加上$\alpha$的倍数，可设从$\beta$向该直线所作垂线的垂足到$0$的距离至多为$|\alpha|/2$。于是
$$ |\alpha|^2 \le |\beta|^2 \le \tfrac14|\alpha|^2 + h^2 , $$
所以$h \ge \frac{\sqrt 3}{2}|\alpha|$，且$\Delta = |\alpha|h \ge \frac{\sqrt 3}{2}|\alpha|^2$。
:::

::: lean lem:dede-short-vector
:::

所以$\mathbb{Z}[\sqrt{-5}]$的每个非零理想$I$都包含一个非零的$\alpha$，满足
$$ N(\alpha) \le \frac{2}{\sqrt 3}\sqrt 5\,N(I) < 3N(I) , $$ {#eq:dede-short-bound}
因为$2\sqrt 5/\sqrt 3 = \sqrt{20/3} < 3$。@fig:dede-lattice-bound展示情形$I = Q$。

::: figure fig:dede-lattice-bound {fig=a7-dede-lattice-bound width=0.62}
理想$Q$作为格，以及以$0$为圆心、半径为$r$的圆盘，其中$r^2 = \sqrt{20/3} \cdot N(Q)$约为$7.75$。该界保证圆盘内有$Q$的非零点。最短的是$\pm(1 + \sqrt{-5})$，范数为$6$。
:::

::: proposition prop:dede-class-z-sqrt-5 ($\mathbb{Z}[\sqrt{-5}]$的类群)
$\mathbb{Z}[\sqrt{-5}]$的类群的阶为$2$，由$P = (2, 1 + \sqrt{-5})$的类生成。
:::

::: proof
设$A = \mathbb{Z}[\sqrt{-5}]$，并任取一个类。设$I$是$A$中属于这个类的逆类的理想。按@eq:dede-short-bound选取$\alpha \in I$，并令$J = \alpha I^{-1}$。这是$A$的理想，因为$\alpha A \subseteq I$，且它属于给定的类。由$IJ = \alpha A$和@lem:dede-norm得$N(J) = N(\alpha)/N(I) < 3$。若$N(J) = 1$，则$J = A$。若$N(J) = 2$，则$J$整除$(2) = P^2$，所以$J = P$。因此每个类都是$[A]$或$[P]$。

这两个不同。$P$的生成元的范数会是$2$，而$a^2 + 5b^2 = 2$没有整数解。
:::

::: lean prop:dede-class-z-sqrt-5
:::

这个证明是一种方法：@fig:dede-class-group用它按范数大小整理理想。若$I$和$J$不是主理想，则$IJ$是主理想。在@eq:dede-four-products中，每个主理想所含来自$P$的类的因子个数都是偶数。范数为$\mathbb{Z}[\sqrt{-5}]$的不可约数要么给出一个主素理想，要么给出两个非主素理之积。

::: figure fig:dede-class-group {fig=a7-dede-class-group width=0.9}
$\mathbb{Z}[\sqrt{-5}]$中范数不超过$10$的所有理想，按类排列。左边是主理想，附带生成元。右边是$P$的类，其中有$S = (7, \sqrt{-5} - 3)$和$S' = (7, \sqrt{-5} + 3)$。虚线在范数$2$之上：由@prop:dede-class-z-sqrt-5，每个类已有一个范数更小的理想。
:::

对于素范数$p$的理想，检验只需一个方程：它是主理想当且仅当$a^2 + 5b^2 = p$有解。若有解，则由$a \pm b\sqrt{-5}$生成的理想是范数为$p$的素理想；由@prop:dede-quadratic-primes，没有别的素理想。

::: algorithm alg:dede-principal ($\mathbb{Z}[\sqrt{-5}]$中范数为$p$的主素理想)
输入：一个素数$p$。输出：一个范数为$p$的数$a + b\sqrt{-5}$（如果存在）。

```go file=examples/A7/dedekind/dedekind.go region=principal
for b := int64(0); 5*b*b <= p; b++ {
    for a := int64(0); a*a+5*b*b <= p; a++ {
        if a*a+5*b*b == p {
            return Elem{a, b}, true // a + b√-5 has norm p
        }
    }
}
return Elem{}, false
```
:::

这些检验找到$p = 5$（即$\sqrt{-5}$）的生成元$3 + 2\sqrt{-5}$，以及$p = 29$的生成元，而$2$、$3$、$7$和$23$都找不到。闵可夫斯基的格点定理把这一论证推广到每个数域，并说明$\mathcal{O}_L$的类群总是有限的。这是T2代数数论中的一个定理。对其他戴德金整环，类群可以是无限的。

::: check chk:dede-class-group
1. $PQ$是主理想吗？$PQQ'$呢？
2. 证明$Q^2$是主理想，并求出一个生成元。
3. 证明对$\mathbb{Z}[i]$给出的$N(J)$的界是什么？它对$\operatorname{Cl}(\mathbb{Z}[i])$说明了什么？
:::
