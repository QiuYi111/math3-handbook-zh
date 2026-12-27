---
title: 重数
---

希尔伯特-塞缪尔多项式的次数就是维数。它的首项系数说明该点的奇点有多严重。乘以一个阶乘就能把这个系数变成整数。

::: definition def:hsam-multiplicity (重数)
设$(A, \mathfrak{m}, k)$为维数为$d$的诺特局部环，$\mathfrak{q}$为定义理想，$M$为有限生成的$A$-模。重数$e(\mathfrak{q}, M)$等于$d!$乘以$n^d$在$\chi_{\mathfrak{q}, M}(n)$中的系数。数$e(A) = e(\mathfrak{m}, A)$称为局部环$A$的**重数**。
:::

::: lean def:hsam-multiplicity
:::

所以$e(\mathfrak{q}, M) = \lim_{n \to \infty} d!\,\ell(M/\mathfrak{q}^nM)/n^d$，其中极限存在，是因为由@cor:hsam-module-dimension知$d(M) \le d$。这个因子用的是$d = \dim A$而不是$d(M)$，因此这个数具有可加性。由@cor:hsam-completion得$e(\hat{A}) = e(A)$。

::: proposition prop:hsam-multiplicity-rules (重数的法则)
设$A$、$\mathfrak{q}$、$M$和$d$如@def:hsam-multiplicity所述。

1. $e(\mathfrak{q}, M)$是整数，且至少为$0$。它为正，当且仅当$d(M) = d$。特别地，$e(\mathfrak{q}, A) \ge 1$。
2. 若$0 \to N \to M \to L \to 0$是精确的，且模是有限生成的，则$e(\mathfrak{q}, M) = e(\mathfrak{q}, N) + e(\mathfrak{q}, L)$。
3. 如果$\mathfrak{q} \subseteq \mathfrak{q}'$是定义理想，则$e(\mathfrak{q}, M) \ge e(\mathfrak{q}', M)$。
:::

::: proof
1. 取次数至多为 $j \ge 1$ 的多项式中项 $bn^j$ 的差 $h(n + 1) - h(n)$，得到一个次数至多为 $j - 1$ 且含项 $jbn^{j - 1}$ 的多项式。经过 $d$ 步后，$\chi_{\mathfrak{q}, M}$ 变为常数 $e(\mathfrak{q}, M)$。当 $n$ 很大时，所有值均为整数，因此该常数为 1。该多项式在 $n$ 很大时非负，因此其 $n^d$ 项的系数非负，且仅当次数为 $d$ 时非零。
2. 若$N = 0$，则无需证明。否则，在@lem:hsam-additive中，多项式$\rho$的次数小于$d(N) \le d$，因此不改变$n^d$的系数。
3. 这里$\mathfrak{q}^nM \subseteq \mathfrak{q}'^nM$，所以$\ell(M/\mathfrak{q}^nM) \ge \ell(M/\mathfrak{q}'^nM)$。两边除以$n^d$，再令$n$趋于无穷。
:::

::: lean prop:hsam-multiplicity-rules
:::

在维度 $0$ 中，多项式是常数 $\ell(M)$，因为当 $n$ 足够大时有 $\mathfrak{q}^n = 0$。因此，$e(A) = \ell(A)$ 对于一个 Artinian 局部环成立。这在第 A6 章关于长度的内容中有所提及。局部环 $k[x]/(f)$ 在 $f$ 的根 $\alpha$ 处的乘数为 $k[x]/((x - \alpha)^m)$，即根的重数 $m$，其长度为 $m$。

## 超曲面与平面曲线

::: proposition prop:hsam-plane-curve (超曲面的重数)
设$R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$，其中$r \ge 1$；又设$f \in k[x_1, \dots, x_r]$非零，其阶为$s \ge 1$。则$e(R) = 1$，且$A = R/(f)$的维数为$r - 1$，重数为$e(A) = s$。
:::

::: proof
由@prop:hsam-hypersurface-lengths知，$R$的多项式为$\binom{n + r - 1}{r}$，首项为$n^r/r!$。由于$\dim R = r$，得$e(R) = 1$。应用帕斯卡法则$s$次，$A$的多项式为
$$ \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r} = \sum_{j = 1}^{s} \binom{n - j + r - 1}{r - 1} . $$
这$s$项中每一项的首项都是$n^{r - 1}/(r - 1)!$。所以$\dim A = d(A) = r - 1$，且$e(A) = s$。
:::

::: lean prop:hsam-plane-curve
:::

所以，平面曲线$f = 0$在原点处的重数为$1$，当且仅当$f$含有非零的一次项，也就是原点为光滑点。节点$y^2 = x^2 + x^3$和尖点$y^2 = x^3$的重数都是$2$，锥面$xz = y^2$的顶点也是。这个数分不出节点和尖点，但它们的切锥可以。

锥面也可以用同样的方法从其希尔伯特多项式看出。设$S$和$A$如@eq:hsam-vertex-dimension所述，其中$P_S \ne 0$和$\operatorname{HS}_S(t) = g(t)/(1 - t)^c$如@thm:hsam-hilbert所述。$P_S$的首项为$g(1)n^{c - 1}/(c - 1)!$。像@lem:hsam-difference的证明中那样求和，得到$\chi_{\mathfrak{m}, A}$的首项$g(1)n^c/c!$。所以$e(A) = g(1)$成立。锥面$xz = y^2$满足$g = 1 + t$，重数为$2$。对于扭曲三次曲线$\sum_n (3n + 1)t^n = (1 + 2t)/(1 - t)^2$，所以其锥面的顶点重数为$3$。

## 过该点的直线

重数计算的是与一般直线的交点数。设$A$为阶数为$s$的平面曲线$f = 0$在原点处的局部环，并设$u = y - ax$，其中$a \in k$。商环$A/(u)$是$k[x]/(f(x, ax))$在$x = 0$处的局部环，并且
$$ f(x, ax) = x^s f_s(1, a) + (\text{terms of higher degree}) . $$
所以$\ell(A/(u)) \ge s$，取等号当且仅当$f_s(1, a) \ne 0$，也就是说，直线$y = ax$不在切锥中。若$f(x, ax) = 0$，则这条直线包含在曲线中，长度是无穷大。对节点$f(x, ax) = x^2(a^2 - 1 - x)$，若$a \ne \pm 1$，则直线与曲线在原点相交两次；若$a = \pm 1$，则相交三次。直线$y = ax$中，若$a$不是$1$也不是$-1$，则它与节点在$x = a^2 - 1$处（@fig:hsam-multiplicity）还有一个交点。直线$x = 0$与节点只在原点相交，相交两次。如果最低次齐次式能被$k$上的每个一次齐次式整除，那么$k$上没有一般直线。域只有两个元素时的曲线$xy(x + y) = x^4$就是一个例子。在无限域上，过原点的直线除有限多条外都是一般直线。

::: figure fig:hsam-multiplicity {fig=a7-hsam-multiplicity width=0.6}
一条过$y^2 = x^2 + x^3$节点的直线$y = ax$。它在原点处与曲线相交两次，分别对应两个分支，另一次在$x = a^2 - 1$处相交。
:::

这就用参数解释了这些长度。设$\dim A = 1$，且$u \in \mathfrak{m}$是非零因子。由@prop:hsam-hypersurface的第3部分得$\dim A/(u) = 0$，所以$(u)$是定义理想。乘以$u^i$给出$A/(u) \cong u^iA/u^{i + 1}A$，所以
$$ \ell(A/u^nA) = n\,\ell(A/(u)) , \qquad e((u), A) = \ell(A/(u)) \ge e(A) . $$ {#eq:hsam-one-parameter}
在节点处，参数$x$给出$2 = e(A)$，切线$y - x$给出$3$。

*重数遗漏了什么。* $k[x, y]/(x^2, xy)$在原点处的局部环的各层为$1, 2, 1, 1, \dots$，所以当$n \ge 2$时有$\ell(A/\mathfrak{m}^n) = n + 1$。它的维数为$1$，且$e(A) = 1$，尽管该环不是整环。多出的元素$x$只改变常数项。

*一个平面和一条直线。* 设$A$为$k[x, y, z]/(xy, xz)$在原点处的局部环，这里是一个平面和一条相交于一点的直线。次数为$n \ge 1$且不属于$(xy, xz)$的单项式是$x^n$，以及$y, z$中的$n + 1$个单项式。由@lem:hsam-vertex知各层为$1, 3, 4, 5, \dots$，且当$n \ge 1$时有$\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} + n - 1$。它满足：维数为$2$，且$e(A) = 1$。这条直线只改变低次项。

@fig:hsam-map展示了本章各结果之间的相互依赖。参数系在第11章讨论正则环时会再次出现，重数在A16讨论科恩-麦考利环时会再次出现。

::: figure fig:hsam-map {fig=a7-hsam-map width=0.85}
本章内容一图总览。计数把分级环引向希尔伯特-塞缪尔多项式。它的次数是维数，首项系数是重数。
:::

::: check chk:hsam-multiplicity
1. 求$x^3 + y^3 = xy$、$x^3 = y^4$和$x + y^5 = 0$在原点处的重数。
2. 在临界点计算 $e((x), A)$ 和 $e((y), A)$。哪条线是通用的？
3. 对于以扭三次曲线为底的锥的顶点，求所有$n$对应的$\ell(A/\mathfrak{m}^n)$，并再次读出$e(A)$。
:::
