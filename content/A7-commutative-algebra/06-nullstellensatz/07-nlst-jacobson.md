---
title: 雅各布森环
---

强零点定理指出，一个$k[x_1, \dots, x_n]$的素理想是若干极大理想的交集。这一性质也适用于$\mathbb{Z}[x_1, \dots, x_n]$。

::: definition def:nlst-jacobson (雅各布森环)
**雅各布森环**是指每个素理想都是极大理想之交的环。
:::

::: lean def:nlst-jacobson
:::

另一个名称是希尔伯特环。由@cor:prsp-radical-primes知，每个根理想都是素理想之交。因此，$A$是雅各布森环，当且仅当
$$ \operatorname{rad}(I) = \bigcap_{\mathfrak{m} \supseteq I} \mathfrak{m} \quad \text{for every ideal } I , $$ {#eq:nlst-jacobson}
其中$\mathfrak{m}$取遍包含$I$的极大理想。雅各布森环的商环还是雅各布森环，因为它的理想对应于核上方的理想。

域是雅各布森环。环$\mathbb{Z}$也是。它的非零素理想都是极大理想，且$(0)$是所有$(p)$的交，因为非零整数只有有限多个素因子。局部环$(A, \mathfrak{m})$只有在$\mathfrak{m}$是它唯一的素理想时才是雅各布森环。所以$\mathbb{Z}_{(p)}$和$k[[x]]$不是雅各布森环。

所以，对雅各布森环$A$，$\operatorname{Spec} A$中的闭点在每个闭集$V(I)$中都是稠密的，因为$V(I)$中这些点的闭包就是闭集$\bigcap_{\mathfrak{m} \supseteq I}\mathfrak{m}$。@fig:nlst-jacobson展示了$\mathbb{Z}[x]$的情形。

::: figure fig:nlst-jacobson {fig=a7-nlst-jacobson width=0.85}
$\operatorname{Spec}\mathbb{Z}[x]$的闭点，对应素理想$2$、$3$、$5$和$7$。在$p$这一列上方的实心点是$(p, x - r)$，对应模$p$的剩余类$r$。较大的点位于$x^2 + 1$的曲线上。在$3$或$7$上方的空心点是闭点$(p, x^2 + 1)$，其剩余域有$p^2$个元素。每条曲线和每一列都有无穷多个闭点，这些极大理想的交就是该曲线或该列的素理想。
:::

## 雅各布森环上的代数

::: lemma lem:nlst-jacobson (雅各布森整环上的域)
设$A \subseteq B$是整环，其中$A$是雅各布森环，且$B$作为$A$-代数由有限多个元素生成。若对某个非零$b \in B$，$B[1/b]$是域，则$A$和$B$都是域，且$B$是$A$的有限扩张。
:::

::: proof
设$L = B[1/b]$，并设$F \subseteq L$是$A$的分式域。域$L$由有限多个元素$b_1, \dots, b_s$在$A$上生成，从而也在$F$上生成。由@thm:nlst-zariski知它是$F$的有限扩张。由@lem:intx-denominators知存在非零的$c \in A$，使得所有$c\,b_j$在$A$上都是整的。于是$b_j$在$A[1/c]$上都是整的，由@prop:intx-tower的3部分，$L$也是。由@prop:intx-field知$A[1/c]$是域。

设$\mathfrak{p}$是$A$的非零素理想。若$c \notin \mathfrak{p}$，则$\mathfrak{p}$会在域$A[1/c]$中给出一个非零真理想。所以$c \in \mathfrak{p}$。若$A$不是域，它的所有极大理想都非零，且$c$会属于所有这些极大理想。由于$A$是雅各布森整环，这些极大理想的交是$(0)$，所以$c = 0$，矛盾。

所以$A$是域，$A = F$，且$L$在$A$上是有限的。整环$B$介于$A$与$L$之间。因此它在$A$上是整的，由@prop:intx-field知它是域。它在$A$上的次数是有限的。
:::

::: lean lem:nlst-jacobson
:::

::: proposition prop:nlst-jacobson (雅各布森环上的有限生成代数)
设$A$是雅各布森环，设$B$是由有限多个元素生成的$A$-代数，其结构映射为$\varphi : A \to B$。

1. $B$是一个Jacobson环。
2. 若$\mathfrak{n}$是$B$的极大理想，则$\mathfrak{m} = \varphi^{-1}(\mathfrak{n})$是$A$的极大理想，且$B/\mathfrak{n}$是$A/\mathfrak{m}$的有限扩张。

特别地，域上的所有仿射代数都是雅各布森环，环$\mathbb{Z}[x_1, \dots, x_n]$及其商环也是。
:::

::: proof
我们先证明第二部分。域 $A/\mathfrak{m}$ 是一个雅各布森环，并且它包含在由有限多个元素生成的域 $B/\mathfrak{n}$ 中。应用 @lem:nlst-jacobson 与 $b = 1$。

对第1部分，设$\mathfrak{q}$是$B$的素理想，$b \in B$且$b \notin \mathfrak{q}$。我们需要$B$的一个极大理想，它包含$\mathfrak{q}$但不包含$b$。转到整环$B' = B/\mathfrak{q}$，其中$b$的类是非零元$b'$。环$B'[1/b']$不为零，所以它有极大理想。设$\mathfrak{n}'$是这个理想在$B'$中的原像。它是素理想，且不包含$b'$。当把$b'$的类取逆时，整环$B'/\mathfrak{n}'$成为域。它在$A$的像上由有限多个元素生成；这个像是$A$的商，是整环，因而也是Jacobson环。由@lem:nlst-jacobson，$B'/\mathfrak{n}'$是域。所以$\mathfrak{n}'$在$B'$中是极大理想，它在$B$中的原像就是我们要的极大理想。
:::

::: lean prop:nlst-jacobson
:::

该命题给出了强零点定理的另一个证明。由于$P = k[x_1, \dots, x_n]$是雅各布森环，$\operatorname{rad}(J)$是所有包含$J$的极大理想之交。当$k$代数闭时，这些极大理想就是满足$a \in V(J)$的$\mathfrak{m}_a$，它们的交集是$I(V(J))$。

## 整数多项式环的剩余域

::: proposition prop:nlst-z-residue (有限剩余域)
设$\mathfrak{n}$是$\mathbb{Z}[x_1, \dots, x_n]$的一个极大理想。则$\mathfrak{n} \cap \mathbb{Z} = (p)$，其中$p$是素数，且$\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$是一个特征为$p$的有限域。特别地，作为环有限生成的域是有限域。
:::

::: proof
环$\mathbb{Z}$是一个雅各布森环，它的极大理想是那些理想$(p)$。由@prop:nlst-jacobson的第2部分，$\mathfrak{n} \cap \mathbb{Z} = (p)$，剩余域是$\mathbb{F}_p$的有限扩张，因此是有限的。作为环有限生成的域是$\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$，其中$n$是某个数，$\mathfrak{n}$是某个极大理想。
:::

::: lean prop:nlst-z-residue
:::

如果$f_1, \dots, f_m \in \mathbb{Z}[x_1, \dots, x_n]$在任何有限域中都没有公共零点，那么有整系数多项式$g_i$使得$1 = \sum g_i f_i$。否则，它们将包含在一个极大理想$\mathfrak{n}$中，而变量的类将在有限域$\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$中构成一个零点。

对于$n = 1$，$\mathbb{Z}[x]$的极大理想是理想$(p, g)$，其中$g$是首一整系数多项式，且在模$p$下不可约。这由$\mathbb{Z}[x]/(p) = \mathbb{F}_p[x]$得出，它是一个主理想整环。剩余域是$\mathbb{F}_p[x]/(g)$，有$p^{\deg g}$个元素。@fig:nlst-z-residue展示了一个有$4$个元素的情形。

::: figure fig:nlst-z-residue {fig=a7-nlst-z-residue width=0.85}
$\mathbb{Z}[x]$的极大理想$(2, x^2 + x + 1)$。左图：在$\mathbb{F}_2$上、不含$1$、次数至多为$2$的首一多项式。实心的多项式不可约，每个都给出$2$上的一个闭点。右图：$x^2 + x + 1$的剩余域，其中有$4$个元素$0, 1, \theta, \theta + 1$，$\theta$是$x$的类。箭头表示乘以$\theta$。
:::

::: algorithm alg:nlst-residue (在$(p, g)$处的剩余域)
输入：一个素数$p$和一个首一多项式$g \in \mathbb{Z}[x]$，其次数为$r \geq 1$。输出：环$\mathbb{Z}[x]/(p, g)$的元素个数$p^r$，以及该环是否为域。

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=residue
r := len(g) - 1
size := pow(p, r) // the residue classes are the polynomials of degree below r over F_p
for d := 1; 2*d <= r; d++ {
    for _, h := range monic(p, d) { // the p^d monic polynomials of degree d
        if isZero(rem(g, h, p)) {
            return size, false // h divides g modulo p, so its class is a zero divisor
        }
    }
}
return size, true // g is irreducible modulo p, and the quotient is a field
```
:::

`examples/A7/nullstellensatz`中的测试在$p = 2$和$g = x^2 + x + 1$时找到$4$个元素，并判断是域。在$x^2 + 1$时，它们在$p = 3$和$p = 7$时判断是域，而在$p = 2$和$p = 5$时判断不是域（比较@sec:intx-gaussian）。

::: check chk:nlst-jacobson
1. $\mathbb{Z}[1/6]$是雅各布森环吗？$\mathbb{Z}_{(2)}[x]/(2x - 1)$是一个域吗？这说明了$\mathbb{Z}_{(2)}$什么？
2. 找出$\mathbb{Z}[x]$的一个极大理想，其剩余域有$9$个元素；再找出一个极大理想，其剩余域有$8$个元素。
3. 证明：如果一个环只有有限多个素理想，那么它是雅各布森环，当且仅当它的所有素理想都是极大理想。
:::
