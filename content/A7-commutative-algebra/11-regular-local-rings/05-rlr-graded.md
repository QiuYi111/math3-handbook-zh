---
title: 分次环
标签：sec:rlr-graded
---

第九章给局部环$\operatorname{gr}_{\mathfrak{m}}(A) = \bigoplus_{i \ge 0} \mathfrak{m}^i/\mathfrak{m}^{i+1}$配一个分次环。对最低次形式为$f_s$的超曲面，这个分次环是$k[x_1, \dots, x_n]/(f_s)$（@lem:hsam-lowest-form），即切锥环。余切空间是其中次数为$1$的部分。对正则局部环，这一部分决定其余各部分。

## 多项式环出现

::: theorem thm:rlr-graded (正则局部环的分次环)
设$(A, \mathfrak{m}, k)$是维数为$d$的诺特局部环。则$A$是正则局部环，当且仅当作为分次$k$-代数有$\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$，其中每个$X_i$的次数为$1$。

若$A$是正则局部环，且$x_1, \dots, x_d$生成$\mathfrak{m}$，则把$X_i$映到$x_i$在$\mathfrak{m}/\mathfrak{m}^2$中的类，就得到这样的同构。
:::

::: proof
若$\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$，比较$1$次的部分。它们给出$\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2 = d$，所以$A$是正则局部环。

反过来，设$\mathfrak{m} = (x_1, \dots, x_d)$和$S = k[X_1, \dots, X_d]$。$x_i$的类作为$k$-代数生成$\operatorname{gr}_{\mathfrak{m}}(A)$（@lem:hsam-associated-graded）。所以定理中的映射$\varphi : S \to \operatorname{gr}_{\mathfrak{m}}(A)$是满射且保持次数。下面证明：如果存在一个关系，$A$的维数就会太小。

对于$d = 0$，两个环都是$k$。取$d \ge 1$，并假设$\varphi$不是单射。它的核是分次理想，因此包含一个非零形式$g$。其次数$s$至少为$1$，因为$\varphi$在常数$k$上是恒等映射。核包含$gS$，且乘以$g$在$S$上是单射的。$S$中次数为$i$的形式构成的维数为$\binom{i+d-1}{d-1}$。所以对$i \ge s$，
$$ \dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} \le \binom{i+d-1}{d-1} - \binom{i-s+d-1}{d-1} , $$
而对$i < s$，第一项给出一个下界。对$i < n$求和，如@prop:hsam-hypersurface-lengths所示。对$n \ge s$，
$$ \ell(A/\mathfrak{m}^n) \le \binom{n+d-1}{d} - \binom{n-s+d-1}{d} . $$ {#eq:rlr-too-small}
这两个二项式都是关于$n$的多项式，其首项为$n^d/d!$，因此右边是一个次数至多为$d - 1$的多项式。故希尔伯特-萨姆尔多项式$A$（第九章）的次数$d(A)$至多为$d - 1$，与$d(A) = \dim A = d$（@thm:hsam-dimension）矛盾。所以$\varphi$是同构。
:::

::: lean thm:rlr-graded
:::

这个证明没有用到@thm:rlr-domain。事实上，它由此给出那个定理的第二个证明，因为首项形式在多项式环中相乘（@exr:rlr-domain）。

::: corollary cor:rlr-lengths (正则局部环中的长度)
设$(A, \mathfrak{m}, k)$是维数为$d$的正则局部环。则对所有$n \ge 1$有$\ell(A/\mathfrak{m}^n) = \binom{n+d-1}{d}$，且$A$的重数为$1$。
:::

::: proof
层$\mathfrak{m}^i/\mathfrak{m}^{i+1}$的维数是次数为$i$的形式的维数$\binom{i+d-1}{d-1}$。对$i < n$求和得到长度，其首项为$n^d/d!$。对$d = 0$，长度为$1$。
:::

::: lean cor:rlr-lengths
:::

长度将维数为$d$的局部正则环视为维数为$d$的仿射空间，无论该环是什么。对于$\mathbb{Z}[x]_{(p, x)}$和$\mathbb{F}_p[x, y]_{(x, y)}$，二者一致。第二个命题的逆命题不成立。$k[x, y]/(x^2, xy)$的局部环具有乘数$1$，且不是正则环。

## 正则点的切锥

由@thm:rlr-graded知，正则点处的切锥是维数为$d$的线性空间。对经过原点的超曲面$f = 0$，这就是说$f$的最低次形式是线性的，而切锥是该形式为零的超平面。@fig:rlr-graded给出结点的两个点。

::: figure fig:rlr-graded {fig=a7-rlr-graded width=0.92}
结点$y^2 = x^2 + x^3$的两个点及其切锥。左图是光滑点$(-1, 0)$：当$u = x + 1$时，最低次形式为$-u$，切锥是一条直线。右图是原点：最低次形式为$y^2 - x^2$，切锥是两条直线。
:::

在$(-1, 0)$处令$u = x + 1$。则$y^2 - x^2(1 + x) = y^2 - (u - 1)^2u$的最低次形式为$-u$，分次环为$k[u, y]/(u) \cong k[y]$。在原点处，分次环为$k[x, y]/(y^2 - x^2)$，它不是多项式环。

::: check chk:rlr-graded
1. 维数为$3$的正则局部环中，$\mathfrak{m}^2/\mathfrak{m}^3$的维数是多少？
2. 对于哪些$c \in k$，$y^2 = cx + x^3$在原点处的分次环是多项式环？
3. 维数为$1$的局部环对所有$i \ge 1$满足$\dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} = 2$。它是正则的吗？
:::
