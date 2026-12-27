---
title: 域上的多项式
---

设$F$是一个域。$F$上的多项式是形如$p(x) = a_0 + a_1 x + \dots + a_m x^m$的表达式，其中系数$a_i$属于$F$。两个多项式相等，当且仅当它们的系数相等。$F$上的多项式构成集合$F[x]$，带有通常的加法和乘法。若$a_m \neq 0$，则$p$的次数是$m$，$a_m$是它的首项系数。零多项式没有次数，我们规定它的次数为$-\infty$。首项系数为$1$的多项式称为首一多项式。

在有限域上，多项式与它所确定的函数不是一回事。在$\mathbb{F}_2$上，多项式$x^2 + x$不是零多项式，但它在$0$和$1$处的值都是$0$。这就是为什么我们比较系数，而不是比较取值。

$pq$的首项系数是$p$和$q$的首项系数的乘积。域中非零元素的乘积不为零，所以
$$ \deg(pq) = \deg p + \deg q. $$
特别地，当$p \neq 0$且$q \neq 0$时，有$pq \neq 0$，因此可以约去：若$pq = pr$且$p \neq 0$，则$q = r$。

## 带余数的除法

::: proposition prop:minp-division (带余数的除法)
设$a$和$b$是$F$上的多项式，且$b \neq 0$。存在唯一的多项式$q$和$r$，使得
$$ a = qb + r, \qquad \deg r < \deg b. $$
:::

::: proof
存在性，对$a$的次数归纳。若$\deg a < \deg b$，取$q = 0$，$r = a$。否则，设$a$的次数为$m$，首项系数为$\alpha$；$b$的次数为$n \leq m$，首项系数为$\beta$。多项式$a_1 = a - (\alpha / \beta) x^{m - n} b$的次数低于$m$，因为$m$次项相互抵消。由归纳法，有$a_1 = q_1 b + r$，其中$\deg r < \deg b$。于是$a = (q_1 + (\alpha / \beta) x^{m-n}) b + r$。

唯一性。如果$qb + r = q'b + r'$，则$(q - q')b = r' - r$。右边的次数小于$\deg b$。如果$q \neq q'$，左边的次数至少为$\deg b$。所以$q = q'$，然后$r = r'$。
:::

::: lean prop:minp-division
:::

这个证明就是长除法；它在每个域上都成立，因为只除以$\beta \neq 0$的首项系数$b$。我们称$q$为商，称$r$为余式。当余式为$0$时，我们说$b$整除$a$，记作$b \mid a$。

::: algorithm alg:minp-divmod (带余数的除法)
1. 设定$q = 0$和$r = a$
2. 当 $\deg r \geq \deg b$
3. | 设 $k = \deg r - \deg b$ 和 $c = (\text{leading coefficient of } r) / (\text{leading coefficient of } b)$
4. | 把$c x^k$加到$q$上，再从$r$中减去$c x^k b$
5. 返回 $q$ 和 $r$
:::

```go file=examples/A2/poly/poly.go region=divmod
r = FromRats(a)
n := b.Degree()
q = make(Poly, max(r.Degree()-n+1, 0))
for i := range q {
    q[i] = new(big.Rat)
}
inv := new(big.Rat).Inv(b[n])
for r.Degree() >= n {
    k := r.Degree() - n                  // the next term of q is c x^k
    c := new(big.Rat).Mul(r.Lead(), inv) // it cancels the leading term of r
    q[k] = c
    for i := 0; i <= n; i++ {
        r[i+k].Sub(r[i+k], new(big.Rat).Mul(c, b[i]))
    }
    r = r.trim()
}
return q.trim(), r
```

包`examples/A2/poly`将多项式存储为其有理系数列表，因此运算精确。例如，它将$x^4 + 1$除以$x^2 + x + 1$并求得
$$ x^4 + 1 = (x^2 - x)(x^2 + x + 1) + (x + 1). $$
当$b = x - c$时，余式是常数；令$x = c$，可求得它等于$a(c)$。所以$x - c$整除$a$当且仅当$a(c) = 0$：这就是因式定理，现在适用于任意域。次数为$m$的非零多项式在$F$中至多有$m$个根，因为每个根都能分离出一个次数为$1$的因式。

## 最大公约数

::: definition def:minp-gcd (最大公约数)
设$a$和$b$是$F$上的多项式，且不全为零。$a$和$b$的一个[最大公因式]{.idx}是一个首一多项式$g$，它整除$a$和$b$，并且$a$和$b$的每个公因式都整除它。记作$g = \gcd(a, b)$。当$\gcd(a, b) = 1$时，称$a$和$b$互素。
:::

::: lean def:minp-gcd
:::

两个首一多项式若互相整除，则它们相等。因此，最大公因式至多有一个。下一个命题表明最大公因式确实存在，并且它是$a$和$b$的组合。

::: proposition prop:minp-bezout (贝祖)
设$a$和$b$是$F$上的多项式，且不全为零。则$\gcd(a, b)$存在，并且存在多项式$s$和$t$，使得
$$ sa + tb = \gcd(a, b). $$
它是形式为$sa + tb$的首一多项式，次数最低。
:::

::: proof
集合$I = \{sa + tb : s, t \in F[x]\}$包含一个非零多项式。取$g$为$I \setminus \{0\}$中次数最低的多项式，再除以它的首项系数，使$g$成为首一多项式，且仍在$I$中。用$a$除以$g$：得$a = qg + r$，其中$\deg r < \deg g$。于是$r = a - qg$属于$I$，且次数小于$g$，所以$r = 0$。因此$g \mid a$，同理$g \mid b$。若$d$整除$a$和$b$，则$d$整除$sa + tb = g$。所以$g$是最大公因式。
:::

::: lean prop:minp-bezout
:::

这个证明没有给出求$s$和$t$的方法，欧几里得算法可以做到。用$a$除以$b$，再用$b$除以所得的余式，一直做下去，直到余式为$0$：
$$ r_0 = a, \quad r_1 = b, \quad r_{i-1} = q_i r_i + r_{i+1}. $$
$r_{i-1}$与$r_i$的公因式整除$r_{i+1}$，$r_i$与$r_{i+1}$的公因式整除$r_{i-1}$。因此所有数对$(r_{i-1}, r_i)$具有相同的公因式，最后非零余式化为首一多项式即为最大公因式。每一步次数递减，因此算法最多经过$\deg b + 1$次除法（@fig:minp-euclid-steps）。若我们保留每个余式的$r_i = s_i a + t_i b$，则最终得到$s$和$t$。

::: algorithm alg:minp-gcd (扩展欧几里得算法)
1. 令$(r_0, s_0, t_0) = (a, 1, 0)$，$(r_1, s_1, t_1) = (b, 0, 1)$
2. 当$r_1 \neq 0$时
3. | 除法：$r_0 = q r_1 + r$
4. | 将$(r_0, r_1)$替换为$(r_1, r)$，将$(s_0, s_1)$替换为$(s_1, s_0 - q s_1)$，并将$(t_0, t_1)$替换为$(t_1, t_0 - q t_1)$
5. 设$c$为$r_0$的首项系数。
6. 返回$g = r_0 / c$、$s = s_0 / c$和$t = t_0 / c$
:::

```go file=examples/A2/poly/poly.go region=gcd
r0, r1 := FromRats(a), FromRats(b)
s0, s1 := New(1), Poly{} // invariant: r0 = s0 a + t0 b
t0, t1 := Poly{}, New(1) // and r1 = s1 a + t1 b
for !r1.IsZero() {
    q, r := DivMod(r0, r1)
    r0, r1 = r1, r
    s0, s1 = s1, Sub(s0, Mul(q, s1))
    t0, t1 = t1, Sub(t0, Mul(q, t1))
}
if r0.IsZero() {
    return Poly{}, Poly{}, Poly{}
}
c := new(big.Rat).Inv(r0.Lead()) // make the gcd monic
return Scale(c, r0), Scale(c, s0), Scale(c, t0)
```

::: figure fig:minp-euclid-steps {fig=a2-minp-euclid-steps width=0.85}
欧几里得算法中各余式的次数。对$\mathbb{Q}$上的$x^6 + 1$和$x^5 + 2x^3 + x + 1$，每一步次数降低 1，最大公因式为$1$。对$x^3 - 1$和$x^2 - 1$，第二个余式是$0$，最大公因式为$x - 1$。
:::

::: example ex:minp-gcd (最大公因式及其贝祖系数)
设$a = x^3 - 1$和$b = x^2 - 1$是$\mathbb{Q}$上的多项式。第一次除法给出$x^3 - 1 = x(x^2 - 1) + (x - 1)$，第二次给出$x^2 - 1 = (x + 1)(x - 1) + 0$。所以$\gcd(a, b) = x - 1$，第一行给出$x - 1 = 1 \cdot a - x \cdot b$：这里$s = 1$，$t = -x$。
:::

## 不可约多项式与因式分解

::: definition def:minp-irreducible (不可约多项式)
设$p$是$F$上的多项式，次数至少为$1$。如果它不能写成$F$上两个次数更低的多项式的乘积，就称它是$F$上的**不可约多项式**。
:::

::: lean def:minp-irreducible
:::

不可约性取决于域。次数为$1$的多项式都不可约。次数为$2$或$3$的多项式若可约，就有一个次数为$1$的因式。因此，它在$F$上不可约，当且仅当它在$F$中没有根。

::: example ex:minp-irreducible (同一个多项式在四个域上的情况)
1. 在$\mathbb{Q}$上，$x^2 - 2$不可约，因为$\sqrt{2}$不是有理数。在$\mathbb{R}$上，它是$(x - \sqrt{2})(x + \sqrt{2})$。
2. 在$\mathbb{R}$上，$x^2 + 1$不可约，因为它没有实根。在$\mathbb{C}$上，它是$(x - i)(x + i)$。
3. 在$\mathbb{F}_2$上，$x^2 + 1 = (x + 1)^2$，因为$2x = 0$。而$x^2 + x + 1$在$\mathbb{F}_2$上不可约：它在$0$和$1$处的值均为$1$。
4. 由代数基本定理，在$\mathbb{C}$上，不可约多项式就是次数为$1$的那些多项式。在$\mathbb{R}$上，不可约多项式是次数为$1$的那些，以及次数为$2$且没有实根的那些（@exr:minp-irreducible）。
:::

不可约多项式的作用相当于 F1 中的素数。关键步骤与整数情形相同。

::: lemma lem:minp-euclid (欧几里得引理)
设$p$不可约。若$p$整除$ab$，则$p$整除$a$或$p$整除$b$。
:::

::: proof
$p$的首一因式是$1$和$p$除以它的首项系数。若$p$不整除$a$，则$\gcd(p, a) = 1$，于是存在$s$和$t$，使得$sp + ta = 1$。两边乘以$b$，得$b = spb + tab$。多项式$p$整除两项，所以它整除$b$。
:::

::: lean lem:minp-euclid
:::

::: proposition prop:minp-unique-factorization (唯一分解)
每个次数至少为$1$的首一多项式$a$，在$F$上都是首一不可约多项式的乘积$a = p_1 p_2 \cdots p_k$。这些因式除顺序外是唯一的。
:::

::: proof
存在性：对次数作归纳。若$a$不可约，取$k = 1$。否则，$a = bc$，其中$b$和$c$的次数更低，可以取为首一多项式。分解$b$和$c$，再把两个列表合并。

唯一性，通过关于$k$的归纳法证明。设$p_1 \cdots p_k = p'_1 \cdots p'_l$。由@lem:minp-euclid反复应用，得$p_1$整除某个$p'_j$。两者均为首一且不可约，故$p_1 = p'_j$。消去该因式，并对两个更短的乘积分别应用归纳法。
:::

::: lean prop:minp-unique-factorization
:::

把相同的因式合并，并把$a = p_1^{e_1} \cdots p_k^{e_k}$写成互不相同的首一不可约多项式$p_i$的幂之积。于是$a$的首一因式是乘积$p_1^{d_1} \cdots p_k^{d_k}$，其中$0 \leq d_i \leq e_i$；而$\gcd(a, b)$对每个$p_i$取较小的指数。当一个多项式是若干个$1$次因式的乘积时，我们说它在$F$上[分裂]{.idx}。每个多项式都在$\mathbb{C}$上分裂。

::: check chk:minp-polynomials
用欧几里得算法求$\gcd(x^4 - 1, x^3 + x^2 + x + 1)$在$\mathbb{Q}$上的值（即最大公因式）。$x^3 + x + 1$在$\mathbb{F}_2$上不可约吗？
:::
