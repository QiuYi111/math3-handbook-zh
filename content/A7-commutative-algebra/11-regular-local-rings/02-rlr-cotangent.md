---
title: Zariski 余切空间
标签：sec:rlr-cotangent
---

## 不含坐标的线性项

设$(A, \mathfrak{m}, k)$为局部环。商$\mathfrak{m}/\mathfrak{m}^2$是一个被$\mathfrak{m}$零化的$A$-模，因此它是$k = A/\mathfrak{m}$上的向量空间。它就是 A6 第5章中的基变换$\mathfrak{m} \otimes_A k$。

::: definition def:rlr-cotangent (Zariski 余切空间)
局部环$(A, \mathfrak{m}, k)$的 **Zariski 余切空间** 是 $k$-向量空间$\mathfrak{m}/\mathfrak{m}^2$。
:::

::: lean def:rlr-cotangent
:::

元素$f \in \mathfrak{m}$是一个在点处取零的函数。它的类$\bar f \in \mathfrak{m}/\mathfrak{m}^2$就是它的一次项，平面情形如@fig:rlr-cotangent所示。若$g \in A$在该点处的值为$c \in k$，则$\overline{gf} = c\bar f$。对偶空间就是切空间，G7 研究了它。

::: figure fig:rlr-cotangent {fig=a7-rlr-cotangent width=0.62}
$k[x, y]$中的单项式按指数排列。标为$\mathfrak{m}^2$的区域包含$\mathfrak{m}^2$中的单项式，而$1$不在$\mathfrak{m}$中。它们之间是$x$和$y$，它们的类构成层$\mathfrak{m}/\mathfrak{m}^2$的一组基。
:::

::: definition def:rlr-edim (嵌入维数)
诺特局部环$(A, \mathfrak{m}, k)$的**嵌入维数**是$\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2$。
:::

::: lean def:rlr-edim
:::

::: proposition prop:rlr-dim-edim (维数与嵌入维数)
设$(A, \mathfrak{m}, k)$为一个诺特局部环。

1. 元素$x_1, \dots, x_r \in \mathfrak{m}$生成$\mathfrak{m}$当且仅当它们的类张成$\mathfrak{m}/\mathfrak{m}^2$。所以$\operatorname{edim} A$是有限的，且它是$\mathfrak{m}$的最少生成元个数。
2. $\dim A \le \operatorname{edim} A$.
:::

::: proof
1. 这是对$M = \mathfrak{m}$应用中山引理的结果（A6，@prop:jrad-minimal-generators）。
2. 根据第1部分，$\mathfrak{m}$有$\operatorname{edim} A$个生成元。这是界@eq:hsam-embedding，也就是克鲁尔高度定理（@cor:kpit-local-finite）。
:::

::: lean prop:rlr-dim-edim
:::

A6 在「中山引理」一章的末尾介绍过数$\dim_k \mathfrak{m}/\mathfrak{m}^2$。它在那个语境中计算的是生成元的个数。在这里，它还度量一个点需要几个坐标。

## 除以一个元素

::: lemma lem:rlr-cut (商环的余切空间)
设$(A, \mathfrak{m}, k)$为诺特局部环，$I \subseteq \mathfrak{m}$为一个理想。设$W$是$I$在$\mathfrak{m}/\mathfrak{m}^2$中的像。则$\operatorname{edim} A/I = \operatorname{edim} A - \dim_k W$。若$I = (x)$，那么当$x \notin \mathfrak{m}^2$时这是$\operatorname{edim} A - 1$，当$x \in \mathfrak{m}^2$时这是$\operatorname{edim} A$。
:::

::: proof
$A/I$的极大理想是$\mathfrak{m}/I$，它的平方是$(\mathfrak{m}^2 + I)/I$。因此$A/I$的余切空间是$\mathfrak{m}/(\mathfrak{m}^2 + I)$，即用$\mathfrak{m}/\mathfrak{m}^2$对$W$取商。若$I = (x)$，则$W$由$\bar x$张成。
:::

::: lean lem:rlr-cut
:::

## 通过方程来理解

设$P = k[x_1, \dots, x_n]$为一个域$k$。多项式$f$在$f(0) = 0$处的线性部分是其次数为$1$的各项之和。它是空间$\langle x_1, \dots, x_n \rangle$中一个线性形式向量。

::: lemma lem:rlr-linear (线性部分)
设$I = (f_1, \dots, f_m)$是$P$的理想，且对所有$i$有$f_i(0) = 0$。设$A$是$P/I$在极大理想$(x_1, \dots, x_n)$处的局部化。则
$$ \operatorname{edim} A = n - r , $$ {#eq:rlr-linear}
其中$r$是$f_1, \dots, f_m$的线性部分的张成空间的维数。
:::

::: proof
放入$\mathfrak{n} = (x_1, \dots, x_n)$。模$\mathfrak{n}/(\mathfrak{n}^2 + I)$被$\mathfrak{n}$零化，因此$P \setminus \mathfrak{n}$中的元素在它上面作为单位作用。局部化不改变它，它就是$A$的余切空间。取线性部分是从$\mathfrak{n}$到$n$维线性形式空间的满射，其核为$\mathfrak{n}^2$。$\sum_i g_i f_i$的线性部分是$f_i$的线性部分的$\sum_i g_i(0)$倍，因为$f_i(0) = 0$。所以$I$的像由$f_i$的线性部分张成，商空间的维数为$n - r$。
:::

::: lean lem:rlr-linear
:::

::: example ex:rlr-edim (原点处的四个局部环)
- 平面中的直线$y = 0$满足$r = 1$，且$\operatorname{edim} = 1$。
- 节点$y^2 = x^2 + x^3$和尖点$y^2 = x^3$都没有线性部分。所以$r = 0$，而$\operatorname{edim} = 2$，维数是$1$。
- $k^3$中的锥面$xz = y^2$满足$r = 0$，且$\operatorname{edim} = 3$，其维数为$2$。
- 由$y - x^2$和$z - x^3$确定的扭曲三次曲线，其线性部分为$y$和$z$。因此$\operatorname{edim} = 3 - 2 = 1$。

超曲面的维数由@prop:hsam-plane-curve给出。
:::

这里起作用的是矩阵的秩，因此计算机用精确分数就能完成。程序存储的是整数系数，所以要先清分母。

::: algorithm alg:rlr-edim (原点处的嵌入维数)
输入：系数在$\mathbb{Q}$中、关于$n$个变量、在原点取值为零的多项式$f_1, \dots, f_m$。输出：$\mathbb{Q}[x_1, \dots, x_n]/(f_1, \dots, f_m)$在原点处的局部环的$\operatorname{edim}$。

```go file=examples/A7/regular/regular.go region=edim
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat)
    }
    for _, t := range f {
        if degree, j := linear(t); degree == 1 {
            m[i][j].Add(m[i][j], big.NewRat(t.C, 1)) // the term t is C * x_j
        }
    }
}
return n - Rank(m)
```
:::

`examples/A7/regular`中的测试求出节点和尖点的$2$、锥面的$3$，以及扭曲三次曲线的$1$。

::: check chk:rlr-cotangent
1. 求$\mathbb{Z}_{(p)}$的$\mathfrak{m}/\mathfrak{m}^2$的一组基，以及$p(p + 1)$的类在该基下的坐标。
2. $k[x, y]/(x + y^2, xy)$在原点处的局部环的嵌入维数是多少？
3. 在诺特局部环中，哪些局部环的嵌入维数为$0$？
:::
