---
title: 理想
---

约化$\mathbb{Z} \to \mathbb{Z}/n$的核是$n\mathbb{Z}$。它对加法封闭，而且对乘以任意整数都封闭，而不只是乘以它自身的元素：如果$n$整除$a$，那么对每个$r$，$n$都整除$ra$。核的这种性质是本节的主题。

## 定义

::: definition def:rng-ideal (理想)
设$R$是一个环。$R$的一个**理想**是$(R, +)$的一个子群$I$，使得对所有$r \in R$和$a \in I$都有$ra \in I$和$ar \in I$。
:::

::: lean def:rng-ideal
:::

一个子群若对所有$r$和$a$都满足$ra \in I$，则称为**左理想**；若对所有$r$和$a$都满足$ar \in I$，则称为**右理想**。理想兼具这两条性质，为了清楚起见，有时也称作**双边理想**。在交换环中，这三个概念是一致的。每个环$R$都有理想$\{0\}$和$R$。我们记$0$表示理想$\{0\}$。

::: proposition prop:rng-ideal-test (理想的判定准则)
设$R$是一个环。$R$的一个非空子集$I$是理想，当且仅当对所有$a, b \in I$都有$a - b \in I$，并且对所有$r \in R$和$a \in I$都有$ra, ar \in I$。理想$I$就是整个$R$，当且仅当它包含$1$，也当且仅当它包含一个单位。
:::

::: proof
由@prop:cos-subgroup-test可知，第一个条件使$I$成为$(R, +)$的子群，第二个条件是@def:rng-ideal的其余部分。若$I$包含单位$u$，则$1 = u^{-1}u \in I$，于是对每个$r$都有$r = r1 \in I$，因此$I = R$。反之，$R$包含单位$1$。
:::

::: lean prop:rng-ideal-test
:::

所以，唯一同时是子环的理想是$R$本身。理想不是$R$里面的小环。它们是同态可以映到$0$的那些集合。

::: theorem thm:rng-kernel-ideal (核是理想)
环同态$\varphi : R \to S$的核是$R$的一个理想。
:::

::: proof
核是$(R, +)$的子群，因为$\varphi$是加法群的同态。若$a \in \ker \varphi$且$r \in R$，则由@prop:rng-basic-rules得$\varphi(ra) = \varphi(r)\varphi(a) = \varphi(r)0 = 0$，同理可得$\varphi(ar) = 0$。所以$ra$和$ar$都在核中。
:::

::: lean thm:rng-kernel-ideal
:::

第二章证明了逆命题：每一个理想$I$都是一个满同态到商环$R/I$的核。因此，环的理想相当于群的正规子群。

## 由元素生成的理想

在交换环中，最简单的理想是某个元素的倍数。

::: definition def:rng-generated-ideal (理想生成)
设$R$为一个交换环，设$a_1, \dots, a_n \in R$。**由$a_1, \dots, a_n$生成的理想**是集合
$$ (a_1, \dots, a_n) = \{ r_1 a_1 + r_2 a_2 + \dots + r_n a_n : r_1, \dots, r_n \in R \} . $$
形如$(a) = \{ra : r \in R\}$的理想，由一个元素生成，称为**主理想**。
:::

::: lean def:rng-generated-ideal
:::

由判定准则可知，集合$(a_1, \dots, a_n)$是理想：两个这样的和之差仍是这样的和，一个这样的和乘以$r$也仍是这样的和。它包含每个$a_i$。任何包含$a_1, \dots, a_n$的理想都包含所有的和$r_1 a_1 + \dots + r_n a_n$。所以$(a_1, \dots, a_n)$是包含$a_1, \dots, a_n$的最小理想。

::: example ex:rng-generated-ideals (生成的理想)
1. 在$\mathbb{Z}$、$(n) = n\mathbb{Z}$和$(4, 6) = 2\mathbb{Z}$中：它包含$2 = -1 \cdot 4 + 1 \cdot 6$，且每一个$4r + 6s$都是偶数。一般情况下$(a, b) = (\gcd(a, b))$，由贝祖定理可知。
2. 在$R[x]$中，理想$(x)$是由常数项为$0$的多项式组成的集合。在$\mathbb{R}[x]$中，理想$(x - 2)$是在$2$处取值这个同态的核，见@ex:rng-kernels。
3. 在$\mathbb{Z}[x]$中，理想$(2, x)$是由常数项为偶数的多项式构成的集合。第二章证明它不是主理想。
4. 在域$F$中，对每个$a \neq 0$都有$(a) = F$，因为$a$是单位。
:::

## 和、积与交集

新的理想可以从旧的理想以三种方式产生。对于一组乘积之和，我们用记号$IJ$。

::: proposition prop:rng-ideal-operations (理想的运算)
设$I$和$J$是环$R$的理想。则下列集合是$R$的理想：

1. 和$I + J = \{a + b : a \in I, b \in J\}$；
2. 交集$I \cap J$；
3. 乘积$IJ$，即所有有限和$a_1 b_1 + \dots + a_k b_k$组成的集合，其中每个$a_i \in I$，每个$b_i \in J$。

此外，$IJ \subseteq I \cap J \subseteq I \subseteq I + J$。和 $I + J$ 是包含 $I$ 和 $J$ 的最小理想。
:::

::: proof
1. $I + J$包含$0 = 0 + 0$。差$(a + b) - (a' + b') = (a - a') + (b - b')$属于$I + J$，并且$r(a + b) = ra + rb$和$(a + b)r = ar + br$都属于$I + J$。每个包含$I$和$J$的理想都包含所有的和$a + b$。
2. 理想测试的每一个条件在$I$和在$J$中成立，因此也在$I \cap J$中成立。
3. $IJ$包含$0$，且对差封闭，因为一个乘积和的相反数仍是乘积和$(-a_i)b_i$。对于$r \in R$，$r(a_1 b_1 + \dots) = (ra_1)b_1 + \dots$与$ra_i \in I$，以及$(a_1 b_1 + \dots)r = a_1(b_1 r) + \dots$与$b_i r \in J$。

每个乘积$ab$与$a \in I$和$b \in J$都在$I$中，因为$I$是理想；也在$J$中，因为$J$是理想。所以$IJ \subseteq I \cap J$。其他包含关系是显然的，因为$a = a + 0$。
:::

::: lean prop:rng-ideal-operations
:::

在$\mathbb{Z}$中，这三个都是主理想。@fig:rng-ideal-z展示了情况$I = 4\mathbb{Z}$和$J = 6\mathbb{Z}$。和是$4\mathbb{Z} + 6\mathbb{Z} = (4, 6) = 2\mathbb{Z}$。交集是$4$和$6$的公倍数集合，因此是$4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$。积是$4\mathbb{Z} \cdot 6\mathbb{Z} = 24\mathbb{Z}$，它小于交集。一般地，$m\mathbb{Z} + n\mathbb{Z} = \gcd(m, n)\mathbb{Z}$，$m\mathbb{Z} \cap n\mathbb{Z} = \operatorname{lcm}(m, n)\mathbb{Z}$和$(m\mathbb{Z})(n\mathbb{Z}) = mn\mathbb{Z}$。

::: figure fig:rng-ideal-z {fig=a4-rng-ideal-z width=1.0}
在数轴上，从$-12$到$24$之间的$\mathbb{Z}$的理想。上方两条线标出理想$4\mathbb{Z}$和$6\mathbb{Z}$。第三条线标出它们的和$4\mathbb{Z} + 6\mathbb{Z} = 2\mathbb{Z}$，即偶数。最下面一条线标出它们的交集$4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$，即上方两条线上都标出的点。
:::

## 整数的理想

A3 证明了$\mathbb{Z}$的子群是集合$n\mathbb{Z}$（@thm:cos-subgroups-of-z）。它们中的每一个都是理想，因为$n$的倍数的倍数仍是$n$的倍数。所以$\mathbb{Z}$的理想就是这些子群。

::: theorem thm:rng-ideals-of-z (Z 的理想)
$\mathbb{Z}$的每个理想都是某个唯一整数$n \geq 0$的$n\mathbb{Z} = (n)$。所以$\mathbb{Z}$的每个理想都是主理想。
:::

::: proof
理想$I$是$\mathbb{Z}$的子群，所以由@thm:cos-subgroups-of-z，存在$n \geq 0$使$I = n\mathbb{Z}$。对于$I \neq 0$，整数$n$是$I$中最小的正元素；对于$I = 0$，它是$0$。所以$n$是唯一的。
:::

::: lean thm:rng-ideals-of-z
:::

@thm:cos-subgroups-of-z的证明使用了带余除法：$I$中最小的正元素$n$整除$I$中的每个$a$，因为余数$a - qn$属于$I$，且小于$n$。第4章用同样的论证讨论其他带除法的环，例如$F[x]$和$\mathbb{Z}[i]$。

## Z/n 的理想

$\mathbb{Z}/n$的理想同样简单。对于$n$的每个正因数$d$，$d$的倍数构成理想$(d)$，它有$n/d$个元素$0, d, 2d, \dots, n - d$。对于满足$\gcd(a, n) = d$的元素$a$，理想$(a)$等于$(d)$。事实上，$d = sa + tn$在$\mathbb{Z}/n$中给出$d = sa$，所以$d \in (a)$；而$d$整除$a$，所以$a \in (d)$。@exr:rng-ideals-zn表明没有其他理想。

::: algorithm alg:rng-ideals (Z/n 的理想)
1. 对每个$d = 1, 2, \dots, n$
2. | 若 $d$整除 $n$，记录理想 $(d) = \{0, d, 2d, \dots, n - d\}$
3. 返回记录的理想
:::

```go file=examples/A4/zn/zn.go region=ideals
for d := 1; d <= r.N; d++ {
    if r.N%d != 0 {
        continue
    }
    id := Ideal{D: d}
    for x := 0; x < r.N; x += d {
        id.Elems = append(id.Elems, x)
    }
    out = append(out, id)
}
```

程序的检验对所有$n \leq 100$检查$\mathbb{Z}/n$对$n$的每个因数是否恰好有一个列出的理想。它还计算每个主理想$(a)$，即乘积$ab$的集合，并检查它有$n/\gcd(a, n)$个元素。对于$n = 24$，共有八个理想，每个因数$1, 2, 3, 4, 6, 8, 12, 24$对应一个。@fig:rng-ideal-lattice画出了这些理想。理想$(d)$包含在$(e)$中，当且仅当$e$整除$d$，所以理想的顺序正好是因数顺序倒过来。

::: figure fig:rng-ideal-lattice {fig=a4-rng-ideal-lattice width=0.9}
左图：八个理想$\mathbb{Z}/24$，每个理想到每个比它大、且中间没有别的理想的理想都有一条向上的线。$(d)$旁边的小数字是它的元素个数，即$24/d$。右图：八个$24$的因数，每个因数到每个比它大、且中间没有别的因数的倍数都有一条向上的线。两幅图形状相同，其中$(d)$对应$24/d$。
:::

## 矩阵的左理想和右理想

在非交换环中，理想必须在左右乘法下封闭，而满足这一条件的子集很少。在$M_2(\mathbb{R})$中，设$L$为第二列为$0$的矩阵集合。对任意矩阵$A$和任意$B \in L$，矩阵$AB$的列是$A$倍的矩阵$B$的列，因此矩阵$AB$的第二列是$0$。于是$L$是一个左理想。它不是右理想：$E_{11} \in L$，但$E_{11}E_{12} = E_{12}$不在$L$中。

同样地，第二行为$0$的矩阵构成一个右理想，但不是左理想。@sec:rng-simple表明$M_2(\mathbb{R})$除了$0$和$M_2(\mathbb{R})$外，没有其他的双边理想。

::: check chk:rng-ideals
1. $\{0, 3, 6, 9\}$是$\mathbb{Z}/12$的理想吗？$\{0, 4, 8, 1\}$是吗？
2. 求 $6\mathbb{Z} + 15\mathbb{Z}$、$6\mathbb{Z} \cap 15\mathbb{Z}$ 和 $(6\mathbb{Z})(15\mathbb{Z})$。
3. $\mathbb{Z}[x]$中首项系数为偶数的多项式集合是理想吗？
4. 列出 $\mathbb{Z}/18$ 的理想及其元素个数。
:::
