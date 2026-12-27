---
title: 诺特正规化
---

本节说明每一个非零仿射代数都是多项式环上的有限代数。

## 为何某些投影会失败

设$k$是代数闭合的，考虑两条在$x$轴上的曲线。

尖点$y^2 = x^3$具有环$A = k[x, y]/(y^2 - x^3)$。该方程关于$y$是首一的，因此每个多项式都可以约化为$p(x) + q(x)y$，且$A$在$k[x]$上是有限的，其基为$1, y$。投影$(x, y) \mapsto x$将尖点映射到直线上。在$x = 0$上有一个点，而在每一个$x \neq 0$上，若$k$的特征不是$2$（@fig:nlst-normalization），则有两个点。

::: figure fig:nlst-normalization {fig=a7-nlst-normalization width=0.6}
兰兰曲线$y^2 = x^3$的实点投影到$x$轴上。在每一个$x > 0$上都有两个实点，而在$x = 0$上只有一个。对于$x < 0$，位于$x$上的两个点不是实点，因此在图中缺失。
:::

双曲线$xy = 1$表现不同。这里$A = k[x, 1/x]$，且$1/x$不是整闭环$k[x]$（@prop:intx-ufd-normal）中的整数。因此$A$不是$k[x]$上的有限扩张，且不存在$x = 0$上的点。现在通过$u = x - y$进行投影。当引入$x = y + u$时，方程变为
$$ y^2 + uy - 1 = 0 , $$ {#eq:nlst-hyperbola}
这是在$y$中首一的。因此$A = k[u, y]$在$k[u]$上是有限的，基为$1, y$，且对$u$的每一个值都有一个对应点（@fig:nlst-bad-projection）。

::: figure fig:nlst-bad-projection {fig=a7-nlst-bad-projection width=0.95}
双曲线$xy = 1$的两个投影，由其实点绘制而成。左侧沿竖直线投影到$x$轴上，且没有任何点落在$x = 0$上。右侧在同一坐标系$u = x - y$和$y$中绘制该曲线，其方程为$y^2 + uy - 1 = 0$。现在，每个实数$u$上恰好有两个实点对应。
:::

变量替换使多项式在$y$中成为首一多项式。这总是可以做到的。

::: lemma lem:nlst-monic (使多项式成为首一多项式)
设$f \in P = k[x_1, \dots, x_n]$为一个非常数多项式，总次数为$e$。

1. 若$k$为无穷大，则存在$c_1, \dots, c_{n-1} \in k$，使得对$i < n$、$x_n \mapsto x_n$的代换$x_i \mapsto x_i + c_i x_n$，可将$f$化为$c\,x_n^e + (\text{terms of lower degree in } x_n)$，其常数为$c \in k$，$c \neq 0$。
2. 对于任意域$k$，设$r$为大于$f$中所有指数的整数。代入$x_i \mapsto x_i + x_n^{r^i}$至$i < n$、$x_n \mapsto x_n$，将$f$化为$c\,x_n^s + (\text{terms of lower degree in } x_n)$，其中存在某个$s \geq 0$，且有常数$c \in k$、$c \neq 0$。
:::

::: proof
1. 设$f_e$为$f$中总次数为$e$的各项之和。代入后，总次数仍不超过$e$。项$x_n^e$的系数仅来自$f_e$，其值为$f_e(c_1, \dots, c_{n-1}, 1)$。多项式$f_e(x_1, \dots, x_{n-1}, 1)$不为零，因为当$x_n$取$1$时，总次数为$e$的不同单项式仍保持不同。无限域上的非零多项式必有非零值。这可通过变量个数的归纳法证明：一元多项式在域上若有非零值，则其根有限（A4，@thm:pring-roots）。因此可选择$c_i$满足$c = f_e(c_1, \dots, c_{n-1}, 1) \neq 0$。
2. 一个单项式$x_1^{\alpha_1} \cdots x_n^{\alpha_n}$变成关于$x_n$的首一多项式，次数为
$$ \alpha_n + \alpha_1 r + \alpha_2 r^2 + \dots + \alpha_{n-1} r^{n-1} . $$
由于$0 \leq \alpha_i < r$，指数$\alpha_n, \alpha_1, \dots, \alpha_{n-1}$是这个数在底数$r$下的各位数字。因此，$f$中的不同单项式对应不同的次数。最高次数$s$仅出现在一个单项式中，且它在$f$中的系数是常数$c$。
:::

::: lean lem:nlst-monic
:::

::: algorithm alg:nlst-normalize (一个线性变换，使$f$在$x_n$中成为首一多项式)
输入：一个非零的$f \in \mathbb{Q}[x_1, \dots, x_n]$，总次数为$e$，且$n \leq 4$。输出：整数$c_1, \dots, c_{n-1}$，以及将代入$x_i \mapsto x_i + c_i x_n$作用于$f$后得到的多项式$g$，其在$x_n^e$处的系数为常数项。

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=normalize
e := f.Degree()
c := make([]int64, n-1)
for {
    g := f.Substitute(c)          // x_i -> x_i + c_i x_n for i < n
    if g.Lead(n, e).Sign() != 0 { // the coefficient of x_n^e, equal to f_e(c, 1)
        return c, g
    }
    next(c, int64(e)) // the next vector with entries 0, 1, ..., e
}
```
:::

$0, 1, \dots, e$中的取值已经足够，因为$f_e(x_1, \dots, x_{n-1}, 1)$在每个变量中的次数至多为$e$。如同引理的第一部分，适当选取这些值会得到非零值。对于$xy - 1$，在`examples/A7/nullstellensatz`中进行的测试找出了$c_1 = 1$。代入$x \mapsto x + y$得到$y^2 + xy - 1$，它就是@eq:nlst-hyperbola，只是用$x$代替了$u$。

## 定理

**诺特标准化**重复这一变量替换，直到不再有关系为止。

::: theorem thm:nlst-noether-normalization (诺特正规化)
设$k$为无限域，$A = k[a_1, \dots, a_n]$为仿射代数，且$A \neq 0$。存在元素$y_1, \dots, y_d \in A$，满足$0 \leq d \leq n$，它们在$k$上代数无关，使得$A$是多项式环$k[y_1, \dots, y_d]$上的有限代数。$y_j$可以取为$a_1, \dots, a_n$的线性组合，系数在$k$中。
:::

::: proof
我们对$n$归纳。当$n = 0$时，有$A = k$和$d = 0$。设$n \geq 1$。若$a_1, \dots, a_n$代数无关，取$y_i = a_i$和$d = n$。否则存在非零的$f \in k[x_1, \dots, x_n]$，满足$f(a_1, \dots, a_n) = 0$。它不是常数，因为$A \neq 0$。设$e \geq 1$为其总次数。由@lem:nlst-monic的第1部分选取$c_1, \dots, c_{n-1}$，并令
$$ b_i = a_i - c_i a_n \quad (i < n) , \qquad A' = k[b_1, \dots, b_{n-1}] . $$
然后 $a_i = b_i + c_i a_n$，所以
$$ 0 = f(b_1 + c_1 a_n, \dots, b_{n-1} + c_{n-1} a_n, a_n) = c\,a_n^e + (\text{terms of lower degree in } a_n) , $$
系数在$A'$中。除以$c$可知$a_n$在$A'$上整。因此$A = A'[a_n]$是$A'$上的有限代数。由归纳法，$A'$是多项式环$k[y_1, \dots, y_d]$上的有限代数，其中$d \leq n - 1$，而$y_j$是$b_i$的线性组合，从而是$a_i$的线性组合。有限代数上的有限代数仍是有限的，所以$A$是$k[y_1, \dots, y_d]$上的有限代数。
:::

::: lean thm:nlst-noether-normalization
:::

::: proposition prop:nlst-finite-field-normalization (任意域上的诺特正规化)
设$k$为任意域，$A = k[a_1, \dots, a_n]$为仿射代数，且$A \neq 0$。存在满足$0 \leq d \leq n$的元素$y_1, \dots, y_d \in A$，它们在$k$上代数无关，使得$A$是$k[y_1, \dots, y_d]$上的有限代数。
:::

::: proof
重复定理的证明，改用@lem:nlst-monic的第2部分。在归纳步骤中，对$i < n$令$b_i = a_i - a_n^{r^i}$。关系式$f(a_1, \dots, a_n) = 0$变为关于$a_n$的方程，系数在$A' = k[b_1, \dots, b_{n-1}]$中，首项系数$c$为非零常数。它关于$a_n$的次数$s$为正，因为$c \neq 0$在$A$中。其余不变，只是$y_j$是$a_i$的多项式，不必是线性的。
:::

::: lean prop:nlst-finite-field-normalization
:::

::: example ex:nlst-f2 (在$\mathbb{F}_2$上不存在线性正规化)
设$A = \mathbb{F}_2[x, y]/(xy(x + y))$，即过原点的三条直线构成的环。假设$A$是$\mathbb{F}_2[y_1, \dots, y_d]$上的有限代数，其中$y_j$是$x$和$y$的代数无关的线性组合。则$d \neq 0$，因为$A$不是有限集。且$d \neq 2$，否则$x$和$y$在$A$中将代数无关。所以$d = 1$，且$y_1$是$x$、$y$、$x + y$之一。这三者就是$\mathbb{F}_2$上的全部非零线性组合。由于$y_1$整除$xy(x + y)$，环$A/(y_1)$等于$\mathbb{F}_2[x, y]/(y_1)$，即一元多项式环。但$A/(y_1)$是$\mathbb{F}_2[y_1]/(y_1) = \mathbb{F}_2$上的有限代数，矛盾。该命题给出了一个正规化，例如$y_1 = x + y^3$。这里$r = 3$大于$x^2 y + x y^2$的每个指数，且$\mathbb{F}_2[x, y] = \mathbb{F}_2[y_1, y]$。
:::

## 几何意义

::: proposition prop:nlst-projection (有限投影)
设$k$是一个代数闭域，$X \subseteq k^n$是一个非空仿射簇。存在$x_1, \dots, x_n$中的线性形式$\ell_1, \dots, \ell_d$，使得映射
$$ \pi : X \to k^d , \qquad \pi(a) = (\ell_1(a), \dots, \ell_d(a)) $$
是满射的，且$k^d$中的每一个点只有有限个原像。
:::

::: proof
域$k$是无限的（若它是有限的，则$1 + \prod_{c \in k}(x - c)$在$k$中无根，与A5矛盾，@def:aclo-closed）。由@thm:nlst-noether-normalization知，$A = k[X]$是多项式环$P' = k[y_1, \dots, y_d]$上的有限代数，其中$y_j$是线性形式$\ell_j$的类。设$b \in k^d$，令$\mathfrak{n}_b \subseteq P'$为其极大理想。点$a \in X$是$A$的极大理想，而$a$的极大理想与$P'$的交集正是在$\pi(a)$处为零的多项式。因此，$b$上的点是$A$中位于$\mathfrak{n}_b$之上的极大理想。由@thm:intx-lying-over知，$A$中存在位于$\mathfrak{n}_b$之上的素理想，且由@prop:intx-field知它是极大理想。所以$\pi$是满射。$\mathfrak{n}_b$上方的极大理想就是$A/\mathfrak{n}_b A$的极大理想。它是$P'/\mathfrak{n}_b = k$上的有限代数，由@prop:nart-finite-algebra知只有有限多个极大理想。
:::

::: lean prop:nlst-projection
:::

::: check chk:nlst-normalization
1. $k[x, y]/(y^2 - x^3)$是否是$k[y]$上的有限扩张？若是，请给出一组基。
2. 找出一个线性变量替换，使$x^2 y + x y^2 + 1$在$y$上关于$\mathbb{Q}$成为首一多项式。
3. 求$k[x, y]/(x^2 - x)$的一个诺特正规化。每个$k^d$的点上方有多少个点？
:::
