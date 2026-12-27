---
title: 扎里斯基引理
---

::: definition def:nlst-affine-algebra (仿射代数)
设$k$是一个域。$k$上的**仿射代数**是交换$k$-代数$A$，它作为环由$k$和有限多个元素$a_1, \dots, a_n$生成。记作$A = k[a_1, \dots, a_n]$。仿射整环是整环的仿射代数。
:::

::: lean def:nlst-affine-algebra
:::

另一个名称是有限生成$k$-代数。求值$x_i \mapsto a_i$是从$k[x_1, \dots, x_n]$到$A$的同态，所以
$$ A \cong k[x_1, \dots, x_n]/I , $$
其中$I$是由满足$f(a_1, \dots, a_n) = 0$的多项式$f$生成的理想。反之，每个这样的商环都是仿射代数。由希尔伯特基定理，仿射代数是诺特环（A4，@cor:noeth-polynomials和@prop:noeth-quotient）。若$A$是仿射代数且$f \in A$，则局部化$A[1/f] = A_f \cong A[x]/(fx - 1)$也是仿射代数，依据是@prop:lclz-away-quotient。

::: pitfall
$k$上的有限代数，作为模（即向量空间）是有限生成的。仿射代数作为环是有限生成的。环$k[x]$是仿射代数，但它不是有限代数，因为$x$的幂线性无关。
:::

## 定理

对域来说，注记中的两个概念是一致的。这就是**扎里斯基引理**。

::: theorem thm:nlst-zariski (扎里斯基引理)
设$k$为一个域，设$K$为包含$k$且是$k$上的仿射代数的域。则$K$是$k$的有限扩张。
:::

::: proof
设$K = k[a_1, \dots, a_n]$。由 A5，@thm:aclo-degree-invariant，生成元中的一部分构成$K$关于$k$的超越基。将它们记为$a_1, \dots, a_r$。我们证明$r = 0$。

假设$r \geq 1$，并令$P = k[a_1, \dots, a_r]$。这是一个多项式环，因为$a_1, \dots, a_r$代数无关。元素$a_{r+1}, \dots, a_n$在$P$的分式域上是代数的。由@lem:intx-denominators，对每个这样的元素，都存在$P$的一个非零元素，它与$a_j$的乘积在$P$上是整的。令$f \in P$为这些非零元素的乘积；当$r = n$时取$f = 1$。于是对每个$j > r$，$f a_j$在$P$上是整的，所以$a_j = (f a_j)/f$在环$P[1/f]$上是整的。由@prop:intx-tower的第 3 部分，$K$在$P[1/f]$上是整的。由于$K$是域，由@prop:intx-field，$P[1/f]$是域。

现在考虑$g = 1 + a_1 f \in P$。它关于$a_1$的次数为正，所以$g \neq 0$，且$g$不是$P$的单位。在域$P[1/f]$中，它有逆元$h/f^N$，满足$h \in P$，所以$f^N = gh$。另一方面，
$$ 1 = (g - a_1 f)^N \in (g) + (f^N) = (g) $$
在$P$中。所以$g$是$P$的单位，矛盾。

因此$r = 0$，且每个$a_i$都是$k$上的代数元。在域上，代数即整。所以由@prop:intx-tower的第 2 部分，$K = k[a_1, \dots, a_n]$是$k$上的有限代数。
:::

::: lean thm:nlst-zariski
:::

证明基于一个事实。多项式环$P$在将元素$f$取倒数时不会变成域，因为$1 + a_1 f$不是单位，且与$f$没有公因式。@exr:nlst-zariski给出了第二个证明。

在$k$的扩张域中，仿射代数恰好是有限扩张。例如，$k(x)$作为$k$-代数不是有限生成的，尽管它作为一个域是由一个元素生成的。

## 剩余域

设$\mathfrak{m}$是环$A$的一个极大理想。其剩余域为$A/\mathfrak{m}$。

::: proposition prop:nlst-residue-fields (仿射代数的最大理想)
设$B$是域$k$上的一个仿射代数。

1. 对$B$的每个极大理想$\mathfrak{n}$，剩余域$B/\mathfrak{n}$是$k$的有限扩张。若$k$代数闭，则映射$k \to B/\mathfrak{n}$是同构。
2. 设$\varphi : A \to B$是$k$-代数上的同态。若$\mathfrak{n}$是$B$的最大理想，则$\varphi^{-1}(\mathfrak{n})$是$A$的最大理想。
:::

::: proof
1. 域$B/\mathfrak{n}$是在域$k$上由$B$的生成元的像生成的。因此它是$k$的一个有限扩张，依据@thm:nlst-zariski。代数闭域除了自身外没有有限扩张，依据A5，@thm:aclo-closed-equiv。
2. 令$\mathfrak{p} = \varphi^{-1}(\mathfrak{n})$。映射$\varphi$诱导嵌入$k \to A/\mathfrak{p} \to B/\mathfrak{n}$。由第 1 部分，环$A/\mathfrak{p}$包含于$k$的某个有限扩张中，所以它在$k$上是整的。由@prop:intx-field，它是域。
:::

::: lean prop:nlst-residue-fields
:::

第 2 部分对一般环不成立。包含映射$\mathbb{Z} \to \mathbb{Q}$把极大理想$(0)$拉回为$(0)$，而它并不是极大理想。这就是第一章为什么讨论所有素理想。

::: example ex:nlst-residue
在$\mathbb{Q}[x, y]$中设$\mathfrak{m} = (x^2 - 2, y^2 - 3)$。单项式$1, x, y, xy$在$\mathbb{Q}$上张成该商空间。它满射到域$\mathbb{Q}(\sqrt 2, \sqrt 3)$上，而该域在$4$上的次数为$\mathbb{Q}$。因此该映射是同构，而$\mathfrak{m}$是极大理想，其余域次数为$4$。理想$(x^2 - 2, y^2 - 2)$不是极大的。它包含$(x - y)(x + y)$。它不包含$x - y$，后者在公共零点$(\sqrt 2, -\sqrt 2)$处不为零；也不包含$x + y$，后者在$(\sqrt 2, \sqrt 2)$处不为零。
:::

::: check chk:nlst-zariski
1. 求$\mathbb{Q}[x, y]$在$(x^2 + 1, y - x)$处的剩余域，以及它相对于$\mathbb{Q}$的次数。
2. 证明局部环$k[x]_{(x)}$不是$k$上的仿射代数。把$x$取逆时会怎样？
3. 证明@thm:nlst-zariski时，哪里用到了$K$是域？
:::
