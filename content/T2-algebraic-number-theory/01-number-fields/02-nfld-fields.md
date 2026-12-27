---
title: 数域
---

有理数$a + b\sqrt{-26}$（其中$a$是有理数，$b$也是有理数）在$\mathbb{Q}$上构成一个$2$维的域。高次方程会引出更高维的域。

::: definition def:nfld-number-field (数域)
**数域**是含有$\mathbb{Q}$、且作为$\mathbb{Q}$上向量空间维数有限的域$K$。维数$n = [K : \mathbb{Q}]$叫做$K$的次数。
:::

::: lean def:nfld-number-field
:::

次数为$2$的数域叫做*二次域*，次数为$3$的叫做*三次域*。由A5，@thm:fext-finite-algebraic，$K$中的每个元素$\alpha$都是$\mathbb{Q}$上的代数元，其最小多项式$m_\alpha$的次数整除$n$。在三次域中，这个次数是$1$或$3$，所以$\mathbb{Q}$之外的每个元素都能生成该域。

这个定义并没有把$K$放进复数之中。这一点很重要：$\mathbb{Q}[x]/(x^3 - 2)$嵌入$\mathbb{C}$的方式有三种，彼此没有优劣之分。当我们写$\mathbb{Q}(\sqrt[3]{2})$或$\mathbb{Q}(i)$时，我们是指定了其中一种副本。

## 一个生成元就够了

由于$\mathbb{Q}$的特征为$0$，$\mathbb{Q}$的每个有限扩张都是可分的（A5，@thm:sepn-char-zero）。所以原始元素定理适用于每个数域$K$（A5，@thm:sepn-primitive-element），且$K = \mathbb{Q}(\theta)$对某个$\theta \in K$成立。设$f = m_\theta$，次数为$n$。由A5，@thm:fext-simple-structure，数$1, \theta, \dots, \theta^{n-1}$构成$K$在$\mathbb{Q}$上的一组基，且
$$ \mathbb{Q}[x]/(f) \cong K, \qquad u(x) + (f) \mapsto u(\theta) . $$ {#eq:nfld-presentation}
所以，数域由一个不可约多项式确定。下表列出本书中再次出现的四个域。

| 域 | $f(x)$ | $n$ | $\mathbb{Q}$上的一组基 |
| --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt 2)$ | $x^2 - 2$ | 2 | $1, \sqrt 2$ |
| $\mathbb{Q}(i)$ | $x^2 + 1$ | 2 | $1, i$ |
| $\mathbb{Q}(\sqrt[3]{2})$ | $x^3 - 2$ | 3 | $1, \sqrt[3]{2}, \sqrt[3]{4}$ |
| $\mathbb{Q}(\zeta_5)$ | $x^4 + x^3 + x^2 + x + 1$ | 4 | $1, \zeta_5, \zeta_5^2, \zeta_5^3$ |

这里$\zeta_5 = e^{2\pi i/5}$，最后一个多项式由A5，@thm:cycl-irreducible可知不可约。作为点的集合，这四个域看起来不同。数$a + b\sqrt 2$位于实轴上，并在其中稠密；数$a + bi$在平面上稠密。域$\mathbb{Q}(\sqrt[3]{2})$也位于实轴上，但它嵌入$\mathbb{C}$的另外两个副本不在实轴上。@sec:nfld-embeddings用图同时展示所有副本。

::: example ex:nfld-sqrt23 (含有两个平方根的域)
域$\mathbb{Q}(\sqrt 2, \sqrt 3)$的次数是$4$，$\theta = \sqrt 2 + \sqrt 3$生成它。由$\theta^2 = 5 + 2\sqrt 6$得$(\theta^2 - 5)^2 = 24$，所以$\theta$是下面的多项式的一个根：
$$ f(x) = x^4 - 10x^2 + 1 . $$
这是$\theta$的最小多项式（A5，@ex:fext-minpoly-sqrt23）。原来的生成元可以表示成新生成元的多项式：$\theta^3 = 11\sqrt 2 + 9\sqrt 3$，所以
$$ \sqrt 2 = \tfrac12(\theta^3 - 9\theta), \qquad \sqrt 3 = \tfrac12(11\theta - \theta^3) . $$
:::

## 在数域中计算

由@eq:nfld-presentation，程序把$K$的元素存成次数小于$n$、系数为有理数的多项式$u$。乘积就是多项式的乘积，再模$f$化简。逆元由$f$和$u$的欧几里得算法得到。

::: algorithm alg:nfld-arithmetic ($\mathbb{Q}(\theta) = \mathbb{Q}[x]/(f)$中的算术)
输入：$f$是次数为$n$的首一不可约多项式，$u, v \in \mathbb{Q}[x]$的次数小于$n$。

1. 乘积：将$u$与$v$相乘，返回$uv$除以$f$的余式
2. 逆元，条件为$u \neq 0$：令$(r_0, t_0) = (f, 0)$，$(r_1, t_1) = (u, 1)$
3. | 当$r_1$不是常数时：令$q$和$r$分别为$r_0$除以$r_1$的商和余数，并把$(r_0, t_0), (r_1, t_1)$替换为$(r_1, t_1), (r, t_0 - qt_1)$
4. | 返回 $t_1/r_1$
5. 最小多项式：将$1, u, u^2, \dots$表示为$\mathbb{Q}^n$中的向量，找出最小的$k$使得$u^k = \sum_{i < k} c_iu^i$成立，并返回$x^k - \sum_{i < k} c_ix^i$
:::

::: lean alg:nfld-arithmetic
:::

在每一步，$r_0 - t_0u$和$r_1 - t_1u$都是$f$的倍数。初始时成立，步骤3保持这一性质。余式的次数不断下降，它们的最大公因式是$\gcd(f, u) = 1$，因为$f$不可约，而$u$的次数更小。所以循环以非零常数$r_1 \neq 0$结束，于是$K$中有$t_1u = r_1$。步骤5在某个$k \leq n$处停止，返回以$u(\theta)$为根、次数最低的首一多项式，这就是最小多项式（A5，@prop:fext-minpoly-unique）。

```go file=examples/T2/nfld/nfld.go region=inverse
// Inverse returns the inverse of u. At each step r0 - t0*u and r1 - t1*u are
// multiples of F, and the degree of r1 falls until r1 is a constant c != 0.
func (k Field) Inverse(u Poly) (Poly, error) {
    r0, r1 := k.F, u
    t0, t1 := Poly(nil), NewPoly(1)
    for len(r1) > 1 {
        q, r := r0.DivMod(r1)
        r0, r1 = r1, r
        t0, t1 = t1, t0.AddMul(big.NewRat(-1, 1), q.Mul(t1))
    }
    if len(r1) == 0 {
        return nil, errors.New("nfld: u is 0, or F is not irreducible")
    }
    return Poly(nil).AddMul(new(big.Rat).Inv(r1[0]), t1), nil
}
```

::: example ex:nfld-cbrt10-inverse (带分母的逆元)
设$\theta = \sqrt[3]{10}$和$u = \theta - 1$。这里一次除法就够了：$x^3 - 10 = (x - 1)(x^2 + x + 1) - 9$。所以$(\theta - 1)(\theta^2 + \theta + 1) = 9$，和
$$ \frac{1}{\theta - 1} = \frac{1 + \theta + \theta^2}{9} . $$
这个数的三倍是$b = (1 + \theta + \theta^2)/3 = 3/(\theta - 1)$。它在下一节会再次出现，并带来一个惊喜。
:::

::: check chk:nfld-fields
1. 一个三次域是否包含$\sqrt 2$？
2. 计算$\theta^5$在$\mathbb{Q}(\theta) = \mathbb{Q}[x]/(x^3 - 2)$中的值，并求$\theta$的逆元。
3. @alg:nfld-arithmetic的第5步对$u = 2$返回什么？
:::
