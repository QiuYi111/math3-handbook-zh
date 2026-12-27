---
title: 完备化是诺特环
---

环$\hat{A}$可能比$A$大得多：$\mathbb{Z}_p$和$k[[x]]$都是不可数的，即使$k$是有限域。当$A$是诺特环时，它的理想仍由有限多个元素生成。证明考察元素的最低次项，就像A4中基定理的证明考察首项一样。

## 伴随分次环

对于环$R$的理想$\mathfrak{a}$，相邻幂的商构成分次环
$$ \operatorname{gr}_{\mathfrak{a}}(R) = \bigoplus_{n \ge 0} \mathfrak{a}^n/\mathfrak{a}^{n+1} . $$ {#eq:acmp-graded}
$a \in \mathfrak{a}^m$所在类和$b \in \mathfrak{a}^n$所在类的乘积是$ab$在$\mathfrak{a}^{m+n}/\mathfrak{a}^{m+n+1}$中的类。它不依赖于$a$和$b$的选取。满足$f \notin \mathfrak{a}^{d+1}$的元素$f \in \mathfrak{a}^d$具有初始形式$\operatorname{in}(f)$，即其在$d$次齐次分量中的类。对于$R = k[x, y]$和$\mathfrak{a} = (x, y)$，该环又是$k[x, y]$，而$\operatorname{in}(f)$由最低次项构成。第9章研究这个环。

::: lemma lem:acmp-graded (从分次环回到环)
设$\mathfrak{a}$是环$R$的理想，且$R$关于$\mathfrak{a}$是完备的。若$\operatorname{gr}_{\mathfrak{a}}(R)$是诺特环，则$R$是诺特环。
:::

::: proof
设$J \neq 0$是$R$的理想。由完备性$\bigcap \mathfrak{a}^n = 0$，所以每个非零的$f \in J$都有初始形式。由于$\operatorname{gr}_{\mathfrak{a}}(R)$是诺特环，由所有这些形式生成的理想由其中有限多个生成，即$\operatorname{in}(f_1), \dots, \operatorname{in}(f_s)$，其中$f_i \in J$。设$d_i$是$\operatorname{in}(f_i)$的次数，并令$\mathfrak{a}^j = R$表示$j < 0$。我们证明$J = (f_1, \dots, f_s)$。

首先，令$g \in J \cap \mathfrak{a}^n$。$g$在$n$次分量中的类就是$0$或$\operatorname{in}(g)$。因此它是和式$\sum c_i \operatorname{in}(f_i)$，其中可取次数为$n - d_i$的$c_i$，且当$n < d_i$时$c_i = 0$。把$c_i$提升为$u_i \in \mathfrak{a}^{n - d_i}$，当$n < d_i$时取$u_i = 0$，得到
$$ g - \sum_i u_i f_i \in J \cap \mathfrak{a}^{n+1} . $$ {#eq:acmp-correct}

现在令$f \in J$。从$g_0 = f \in \mathfrak{a}^0$出发，对$n = 0, 1, 2, \dots$应用@eq:acmp-correct。这得到$u_{i,n} \in \mathfrak{a}^{n - d_i}$，满足$g_{n+1} = g_n - \sum_i u_{i,n} f_i \in \mathfrak{a}^{n+1}$。由于$R$是完备的，和$h_i = \sum_n u_{i,n}$收敛：$h_i$是$R$中的元素，满足
$$ h_i \equiv \sum_{n < m + d_i} u_{i,n} \pmod{\mathfrak{a}^m} \qquad \text{for all } m \ge 0 . $$
对每个$m$，模$\mathfrak{a}^m$时，当$n$充分大时元素$f - \sum_i h_i f_i$等于$g_n$，因此它属于$\mathfrak{a}^m$。于是$f - \sum_i h_i f_i \in \bigcap \mathfrak{a}^m = 0$。
:::

::: lean lem:acmp-graded
:::

::: theorem thm:acmp-noetherian (完备化是诺特环)
设$A$是诺特环，$I$是$A$的理想。则$I$-进完备化$\hat{A}$是诺特环。
:::

::: proof
设$\mathfrak{a} = I\hat{A}$。由@prop:acmp-complete，$\hat{A}$是$\mathfrak{a}$-进完备的，且对所有$n$有$\hat{A}/\mathfrak{a}^n \cong A/I^n$。这些同构相容，因此$\mathfrak{a}^n/\mathfrak{a}^{n+1} \cong I^n/I^{n+1}$，且$\operatorname{gr}_{\mathfrak{a}}(\hat{A}) \cong \operatorname{gr}_I(A)$。设$I = (a_1, \dots, a_s)$。$a_i$在$I/I^2$中的类生成$\operatorname{gr}_I(A)$，作为$A/I$上的代数。所以$\operatorname{gr}_I(A)$是$(A/I)[x_1, \dots, x_s]$的商环。根据希尔伯特基定理（A4，@thm:noeth-hilbert-basis，@cor:noeth-polynomials），该环是诺特环。现在@lem:acmp-graded适用于$R = \hat{A}$。
:::

::: lean thm:acmp-noetherian
:::

::: corollary cor:acmp-power-series (幂级数环是诺特环)
若$A$是诺特环，则$A[[x_1, \dots, x_n]]$是诺特环。特别地，对每个域$k$，$k[[x_1, \dots, x_n]]$都是诺特环，而$p$进整数环$\mathbb{Z}_p$也是诺特环。
:::

::: proof
由 @prop:acmp-power-series，环 $A[[x_1, \dots, x_n]]$ 是 $A[x_1, \dots, x_n]$ 的完备化，而根据 A4，@cor:noeth-polynomials，该环是 Noether 环。环 $\mathbb{Z}_p$ 是 $\mathbb{Z}$ 关于 $(p)$ 的完备化。
:::

::: lean cor:acmp-power-series
:::

诺特环的每个完备化都是某个幂级数环的商环。设$I = (a_1, \dots, a_s)$。映射$A[x_1, \dots, x_s] \to A$（$x_i \mapsto a_i$）是满射。它使$A$成为$A[x_1, \dots, x_s]$上有限生成的模，且$(x_1, \dots, x_s)^n A = I^n$。由@thm:acmp-exact的第1部分，完备化映射$A[[x_1, \dots, x_s]] \to \hat{A}$是满射。因此$\hat{A}$中的元素是以$A$为系数、$a_1, \dots, a_s$中的幂级数。对于$A = \mathbb{Z}$和$I = (p)$，这给出$\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$（@exr:acmp-zp-power-series）。

::: example ex:acmp-graded-z5 (分次环相似的两个环)
对于$R = \mathbb{Z}_5$和$\mathfrak{a} = (5)$，环$\operatorname{gr}_{\mathfrak{a}}(R)$是$\mathbb{F}_5[x]$，其中$x$是$5$在$\mathfrak{a}/\mathfrak{a}^2$中的类。环$\mathbb{F}_5[[x]]$取$\mathfrak{a} = (x)$时，有相同的分次环。在两个环中，元素都是一列以$\mathbb{F}_5$为系数的数字串，只有$\mathbb{Z}_5$中的进位才能区分它们。在$\mathbb{Z}_5$中，$5 \cdot 1 \neq 0$；在$\mathbb{F}_5[[x]]$中，$5 \cdot 1 = 0$。由齐次元生成的$\mathbb{F}_5[x]$的理想是$0$或$(x^d)$。由@lem:acmp-graded的证明，$\mathbb{Z}_5$的非零理想为$(f)$，其中$\operatorname{in}(f)$具有某个次数$d$。于是$f = 5^du$，其中$5 \nmid u$，所以$u$是单位，该理想为$(5^d)$。同样，$\mathbb{F}_5[[x]]$的每个非零理想都是$(x^d)$。
:::

::: check chk:acmp-noetherian
1. 求$\operatorname{in}(f)$，对$f = 50$在$\mathbb{Z}$中取$\mathfrak{a} = (5)$，并对$f = y^2 - x^2 - x^3$在$k[x, y]$中取$\mathfrak{a} = (x, y)$。
2. 证明：对非零的$f$和$g$，$\operatorname{in}(f)\operatorname{in}(g)$可以等于$0$。使用$A = k[x]/(x^2)$和$\mathfrak{a} = (x)$。
3. $k[x, y]/(xy)$在$(x, y)$处的完备化是诺特环吗？它是整环吗？
:::
