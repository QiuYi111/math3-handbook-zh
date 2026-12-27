---
title: 证明的结束
---

每个$J_i$都很小，每个$J_i$在代数整数环中都有一个因子$(p-1)!$。目前还没有矛盾：非零代数整数也可以很小。例如，$(\sqrt2 - 1)^{10}$约为$0.00015$。我们用什么整数来代替$J_i$？我们用它们的乘积。

::: proposition prop:dlwt-product ($J_i$的乘积) {lean="none: a step of the proof on paper"}
设$C$与各数$J_1, \dots, J_n$如@def:dlwt-integrals所述，并假设$\operatorname{ev}(C) = 0$。在@lem:dlwt-divisible中取$D_i$，设$D = D_1 \cdots D_n$，再设$b = \beta_1 \cdots \beta_n$，并设$N = J_1 \cdots J_n$。

1. $D$和$b$都是非零整数。
2. $N$是整数，$((p-1)!)^n$整除$N$，且
$$ \frac{N}{((p-1)!)^n} \equiv (-1)^n\,l^{np}\,b\,D^p \pmod p . $$ {#eq:dlwt-congruence}

所以，如果素数$p$既不整除$l$，也不整除$b$和$D$，那么$N \neq 0$，并且$\lvert N\rvert \geq ((p-1)!)^n$。
:::

要避开的素数构成一个有限集，即$l\,b\,D$的素因子。这个集合不依赖于$p$，因为$l$、$b$和$D$都不依赖。

::: proof
*排列* 设$G$为$K$的伽罗瓦群，且设$\sigma \in G$。数$\sigma(\alpha_i)$是$\alpha_i$的一个共轭。由于$C$是完备的，它是一个指数，设为$\sigma(\alpha_i) = \alpha_{\tau(i)}$和$\beta_{\tau(i)} = \beta_i$。映射$\sigma$是单射，因此$\tau$是$1, \dots, n$的一个排列。它依赖于$\sigma$。

将$\sigma$作用于$f_i$的系数。乘积$(x - \alpha_1) \cdots (x - \alpha_n)$不变，因为它的因子只是被重新排列了。除式$x - \alpha_i$变为$x - \alpha_{\tau(i)}$。因此$f_i$变为$f_{\tau(i)}$，$F_i$变为$F_{\tau(i)}$。所以$\sigma(F_i(\alpha_k)) = F_{\tau(i)}(\alpha_{\tau(k)})$。由@lem:dlwt-values和$\beta_k = \beta_{\tau(k)}$可知，
$$ \sigma(J_i) = -\sum_k\beta_{\tau(k)}F_{\tau(i)}(\alpha_{\tau(k)}) = J_{\tau(i)} . $$ {#eq:dlwt-permutation}
同理，$\sigma(D_i) = \prod_{k \neq i}(l\alpha_{\tau(i)} - l\alpha_{\tau(k)}) = D_{\tau(i)}$。

*第一部分。* 由最后一个公式，$\sigma$置换$D$的因子，因此对所有$\sigma \in G$都有$\sigma(D) = D$。所以$D$是有理数（@thm:ftgt-galois-equiv）。它也是代数整数，因此$D \in \mathbb{Z}$（@prop:nfld-fractions）。每个$D_i$都不为零。数$b$是若干非零整数的乘积。

*第二部分。* 由@lem:dlwt-divisible可知，存在代数整数$\theta_i \in K$，使得
$$ J_i = (p-1)!\,\bigl(-\beta_i\,l^pD_i^p + p\,\theta_i\bigr) . $$
将这些等式相乘，得到$N = ((p-1)!)^nM$，其中
$$ M = (-1)^n\,b\,l^{np}D^p + p\,\theta , $$
其中$\theta$是以代数整数$\theta_i$、$D_i$为变元、系数为整数的多项式。所以$M$和$\theta$都是代数整数。由@eq:dlwt-permutation可知，乘积$N$在$G$下不变，所以$N$和$M$都是有理数。因此$M \in \mathbb{Z}$。于是$\theta = \frac1p\bigl(M - (-1)^nb\,l^{np}D^p\bigr)$也是有理数，并且是整数。这就是@eq:dlwt-congruence。

如果$p$不整除$l$、$b$和$D$，那么$p$不整除$M$。特别地，$M \neq 0$，所以$\lvert M\rvert \geq 1$。
:::

现在所有部分都准备好了。

::: proof
*@thm:dlwt-linear的证明。* 假设对不同的代数数$\alpha_i$，有$\beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} = 0$，其中的代数系数不全为零。由@prop:dlwt-reduction可知，存在完备的形式和$C$，满足$\operatorname{ev}(C) = 0$，且至少有两项。从现在起，$n$、$\alpha_i$和$\beta_i$都属于$C$，如@eq:dlwt-complete-sum所述。设$p$是不整除$l\,b\,D$的素数。由@prop:dlwt-product和@lem:dlwt-small，
$$ ((p-1)!)^n \leq \lvert J_1 \cdots J_n\rvert \leq c^{np}, \quad\text{so}\quad (p-1)! \leq c^p . $$
数$c$不依赖于$p$，并且$c^p/(p-1)! \to 0$。素数有无穷多个，而只有有限多个整除$l\,b\,D$。因此我们可以选择$p$，使最后一个不等式不成立。这就得到了矛盾。
:::

由@prop:dlwt-equivalent可知，这也证明了@thm:dlwt-independence。

## 一步一步看错误的等式

::: example ex:dlwt-false-relation (两个指数，再加两个)
形式和$C = 2 + [\sqrt2] + [-\sqrt2]$是完备的。它的值是$6.3563\ldots$。我们假设它为$0$，并沿着证明往下走，直到出现错误为止。已知$n = 3$、$(\alpha_i) = (0, \sqrt2, -\sqrt2)$、$(\beta_i) = (2, 1, 1)$、$l = 1$和$b = 2$。这里$D_1 = -2$和$D_2 = D_3 = 4$，所以$D = -32$。唯一需要避开的素数是$2$。

对于$p = 3$，多项式为$f_1$、$f_2$，见@fig:dlwt-polynomials，以及$f_3(x) = f_2(-x)$。所假设的等式给出
$$ J_1 = -(2F_1(0) + F_1(\sqrt2) + F_1(-\sqrt2)) = -230560, \qquad J_2, J_3 = -238592 \mp 29136\sqrt2 . $$
自同构$\sqrt2 \mapsto -\sqrt2$固定$J_1$，并交换$J_2$和$J_3$。乘积为
$$ N = -12733443643064320 = (2!)^3 \cdot (-1591680455383040) . $$
最后一个因子是 $1$ 模 $3$。这个同余关系预测了 $(-1)^3 \cdot 2 \cdot (-32)^3 = 65536 \equiv 1$。

积分给出了不同的结果。数值积分得到$-1.852$、$2.840$、$-1.648$，乘积为$8.67$。对于$p = 5$，该等式给出$N = (4!)^3 \cdot (-10565327879477146247374815625216)$，而积分的乘积为$5.90$。但$(4!)^3 = 13824$的非零倍数不可能是$5.90$。所以该等式不成立。
:::

这个论证需要数值积分。证明中的估计不用数值积分也能做到：在$[-\sqrt2, \sqrt2]$上有$\lvert x(x^2-2)\rvert \leq 1.0887$，由此得到$\lvert J_1J_2J_3\rvert \leq 32\,\bigl(2\sqrt2\,e^{\sqrt2}\bigr)^3 \cdot 1.0887^{3(p-1)}$。在$p = 7$处，这个值小于$240000$，并且$(6!)^3 = 373248000$。@lem:dlwt-small中的粗略常数需要更大的素数。@fig:dlwt-size给出了这种类型的估计。

::: figure fig:dlwt-size {fig=t8-dlwt-size width=0.85}
@ex:dlwt-false-relation中关于$\lvert N\rvert$的两个界（对数尺度）。上面的界对每个因子使用$\lvert x - \alpha_m\rvert \leq 2\sqrt2$。从$p = 67$起，它就低于$((p-1)!)^3$。
:::

数$J_i$位于$\mathbb{Q}(\sqrt2)$中。对于其他指数，这个域的次数可能很大。程序可以绕开这个域。设$g(x) = \prod_i(x - \alpha_i)$，它是一个有理系数多项式。那么存在有理系数多项式$\Psi$，使$J_i = \Psi(\alpha_i)$成立，并且$\prod_i\Psi(\alpha_i)$是乘以$\Psi$在$\mathbb{Q}[y]/(g)$上的线性变换的行列式。下面的函数计算这个行列式。

```go file=examples/T8/hermite/dlwt_product.go region=norm
// NormMod returns the product of psi(a) over the zeros a of g, as the
// determinant of the multiplication by psi on Q[y]/(g). Index i belongs to y^i.
// The leading coefficient of g is 1, and psi has len(g)-1 coefficients.
func NormMod(psi, g []*big.Rat) *big.Rat {
    n := len(g) - 1
    m := mulRows(psi, g) // row i is y^i psi modulo g
    det := big.NewRat(1, 1)
    for c := range n {
        r := c
        for r < n && m[r][c].Sign() == 0 {
            r++
        }
        if r == n {
            return new(big.Rat)
        }
        if r != c {
            m[r], m[c] = m[c], m[r]
            det.Neg(det)
        }
        det.Mul(det, m[c][c])
        for r := c + 1; r < n; r++ {
            q := new(big.Rat).Quo(m[r][c], m[c][c])
            for j := c; j < n; j++ {
                m[r][j].Sub(m[r][j], new(big.Rat).Mul(q, m[c][j]))
            }
        }
    }
    return det
}
```

::: check chk:dlwt-proof
1. 对于$C = 1 - 2[2]$计算$D_1$、$D_2$、$D$和$b$。证明回避了哪些素数？
2. 为什么$J_1$在@ex:dlwt-false-relation中是有理数，而$J_2$不是？
3. 证明在哪里用到了共轭指数具有相等的系数？
:::
