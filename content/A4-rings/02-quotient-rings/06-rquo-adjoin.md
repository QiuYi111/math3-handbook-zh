---
title: 由旧域构造新域
---

一个域上的多项式可能在该域中没有根。多项式$x^2 + 1$没有实根，多项式$x^2 + x + 1$在$\mathbb{F}_2$中没有根。商构造可以造出一个更大的域，使该多项式在这个域中有根。这个根是$x$的类。本节构造这样的域，并在其中进行运算。

本章始终设$F$为一个域。回顾 A2 第 5 章：次数至少为 1 的多项式$f \in F[x]$如果不能写成两个次数较小的多项式的乘积，就称为不可约的。

## F[x] 的哪些商环是域

::: proposition prop:rquo-irreducible-maximal (不可约多项式给出域)
设$f \in F[x]$的次数为$n \geq 1$。下列条件等价：

1. $f$是不可约的；
2. $(f)$是$F[x]$的一个极大理想；
3. $F[x]/(f)$是一个域；
4. $F[x]/(f)$是整环。
:::

::: proof
由@thm:rquo-prime-maximal可知，第 2 部分和第 3 部分等价，而域是整环。

假设$f$不可约，并设$g \notin (f)$。$f$的首一因式是$1$或$f$的常数倍，因此$f$与$g$的最大公因式$d$（见@def:minp-gcd）是$1$或$f$除以其首项系数。第二种情况不可能，因为$f$不能整除$g$。所以$d = 1$，且由@prop:minp-bezout可知，在$F[x]$中存在$s$和$t$，使得
$$ sf + tg = 1 . $$
在$F[x]/(f)$中，$sf$的类为零，所以$\bar t \bar g = \bar 1$。因此每个非零类都有逆元，$F[x]/(f)$是一个域。

假设$f$不可约，设为$f = gh$，其中$g$和$h$的次数在 1 到$n - 1$之间。$\bar g$和$\bar h$这两个类都不为零，因为$f$不能整除次数更小的非零多项式。但$\bar g \bar h = \bar f = \bar 0$。所以$F[x]/(f)$不是整环。
:::

::: lean prop:rquo-irreducible-maximal
:::

这个证明也给出了一种方法。要求$\bar g$的逆，就对$f$和$g$运行扩展欧几里得算法，并读出$t$。

## 克罗内克构造

::: theorem thm:rquo-adjoin-root (含有根的域)
设$f \in F[x]$是不可约的，次数为$n$。设$K = F[x]/(f)$，并令$\alpha = x + (f)$为$x$的类。那么：

1. $K$是一个域；
2. 映射 $F \to K$、$a \mapsto a + (f)$ 是单射的环同态，因此 $K$ 包含$F$的一个副本；
3. $f(\alpha) = 0$在$K$中；
4. 元素$1, \alpha, \dots, \alpha^{n-1}$构成$K$关于$F$的一组基，因此$[K : F] = n$。
:::

::: proof
1. 这是@prop:rquo-irreducible-maximal。
2. 这个映射是包含映射$F \to F[x]$后接商映射，因此是一个环同态。它的定义域是一个域，而$K$不是零环，所以根据@prop:rng-hom-from-field，它是单射。
3. 商映射 $\pi$ 是一个环同态，所以 $f(\pi(x)) = \pi(f(x))$。也就是说，$f(\alpha) = \overline{f} = \bar 0$。
4. 这是@prop:quo-polys-mod-p：$1, x, \dots, x^{n-1}$的类构成$F[x]/(f)$的一个基。
:::

::: lean thm:rquo-adjoin-root
:::

我们把$F$与其在$K$中的副本等同，并记$K = F(\alpha)$。类$\alpha$是$f$的一个**添加根**。$K$的每个元素都等于$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$，其中$a_i$在$F$中的选取方式唯一。要乘两个元素，先把它们看作$\alpha$中的多项式相乘，再用规则$f(\alpha) = 0$约化。数$n$是$K$在$F$上的次数。

::: corollary cor:rquo-root-exists (每一个多项式在某处都有一个根。)
设$g \in F[x]$的次数至少为1。则存在一个域$K$，它包含$F$，且$g$在其中有一个根。
:::

::: proof
$g$有一个不可约因式$f$：取$g$的次数最小的因式（次数$\geq 1$）。那么由@thm:rquo-adjoin-root，$f$在$K = F[x]/(f)$中有根$\alpha$，并且$g(\alpha) = 0$，因为$f$整除$g$。
:::

::: lean cor:rquo-root-exists
:::

反复使用这个推论，每次加入一个根，$g$就会在足够大的域上分解为一次因式。A5 从这里开始。

::: example ex:rquo-q-sqrt2 (域 $\mathbb{Q}(\sqrt 2)$)
多项式$x^2 - 2$没有有理根，而次数为 2 的无根多项式是不可约的。所以$K = \mathbb{Q}[x]/(x^2 - 2)$是一个域，基为$1, \alpha$，运算法则为$\alpha^2 = 2$。在$\sqrt 2$处的求值映射把$\mathbb{Q}[x]$映入$\mathbb{R}$。它的核包含极大理想$(x^2 - 2)$，且不等于$\mathbb{Q}[x]$，所以核是$(x^2 - 2)$。因此
$$ \mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2) = \{a + b\sqrt 2 : a, b \in \mathbb{Q}\} . $$
要求$1 + \alpha$的逆，做除法即可：$x^2 - 2 = (x + 1)(x - 1) - 1$。所以$1 = (x + 1)(x - 1) - (x^2 - 2)$，从而$(1 + \alpha)^{-1} = \alpha - 1$。
:::

## 有限域

设$F = \mathbb{F}_p$，$f$是次数为$n$的不可约多项式，则域$\mathbb{F}_p[x]/(f)$有$p^n$个元素，每一种$n$个系数$a_0, \dots, a_{n-1}$的选择对应一个元素。域上的二次或三次多项式不可约，当且仅当它没有根，因为可约时必有一个一次因式。在$\mathbb{F}_p$上，我们逐个检验$p$个元素。

::: example ex:rquo-f4 (含四个元素的域)
多项式$x^2 + x + 1$在$\mathbb{F}_2$上代入 0 和 1 时都取值 1，所以它是不可约的。域$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$有四个元素$0$、$1$、$\alpha$和$\alpha + 1$，规则为$\alpha^2 = \alpha + 1$，因为在$\mathbb{F}_2$中$-1 = 1$。例如，
$$ \alpha(\alpha + 1) = \alpha^2 + \alpha = 2\alpha + 1 = 1, \qquad (\alpha + 1)^2 = \alpha^2 + 2\alpha + 1 = \alpha . $$
@fig:rquo-f4-table给出了两个表格。环$\mathbb{Z}/4$也有四个元素，但它不是域，因为$\bar 2 \cdot \bar 2 = \bar 0$。在$\mathbb{F}_4$中我们有$1 + 1 = 0$，所以它的加法群是$\mathbb{Z}/2 \times \mathbb{Z}/2$，而不是$\mathbb{Z}/4$。
:::

::: figure fig:rquo-f4-table {fig=a4-rquo-f4-table width=0.9}
$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$的运算表，其中$\alpha$是$x$的类。左：加法。每个元素都是自己的负元，所以对角线上是$0$。右：乘法。每个非零元素在每一非零行的非零元素中各出现一次，所以每个非零元素都有逆元。
:::

::: example ex:rquo-f8 (一个有八个元素的域)
多项式$x^3 + x + 1$在$\mathbb{F}_2$上，当变量为0和1时取值为1，且次数为3，因此它是不可约的。在$\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$中，规则是$\alpha^3 = \alpha + 1$。$\alpha$的幂是
$$ 1, \ \alpha, \ \alpha^2, \ \alpha^3 = \alpha + 1, \ \alpha^4 = \alpha^2 + \alpha, \ \alpha^5 = \alpha^2 + \alpha + 1, \ \alpha^6 = \alpha^2 + 1, $$
以及$\alpha^7 = \alpha^3 + \alpha = 1$。这七个幂就是七个非零元素。因此$\mathbb{F}_8$的单位群是阶为 7 的循环群，由$\alpha$生成，乘法很容易：$\alpha^i \alpha^j = \alpha^{i + j}$，其中$i + j$按模 7 计算。例如$(\alpha^2 + 1)^{-1} = \alpha^{-6} = \alpha$，确有$\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$。
:::

::: example ex:rquo-f9 (一个包含九个元素的域)
在$\mathbb{F}_3$上，多项式$x^2 + 1$在$0$、$1$、$2$处的取值分别为$1$、$2$、$2$。所以它是不可约的，$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$是一个域，规则为$\alpha^2 = -1 = 2$。这里$\alpha$的阶是 4，所以它的幂只覆盖了八个非零元素中的四个。元素$\beta = 1 + \alpha$表现更好：
$$ \beta^2 = 1 + 2\alpha + \alpha^2 = 2\alpha, \qquad \beta^4 = (2\alpha)^2 = 4\alpha^2 = -4 = 2, \qquad \beta^8 = 4 = 1 . $$
所以$\beta$的阶为8，其所有幂次都是非零元素（@fig:rquo-f9-cycle）。由@ex:rquo-two-steps得$\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$。因此$(3)$是$\mathbb{Z}[i]$的一个极大理想。
:::

::: figure fig:rquo-f9-cycle {fig=a4-rquo-f9-cycle width=0.75}
$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$的八个非零元素排成一个圆，它们是$\beta = 1 + \alpha$的幂$\beta^k$。每个箭头表示乘以$\beta$。偶次幂$1$、$2\alpha$、$2$和$\alpha$是平方元。
:::

在$\mathbb{F}_5$上，$x^2 + 1 = (x - 2)(x + 2)$，所以$\mathbb{Z}[i]/(5)$不是域：因为$(2 + i)(2 - i) = 0$。含有25个元素的域来自$x^2 + 2$，它在$\mathbb{F}_5$中没有根。

::: example ex:rquo-f2-not-field (一个含零因子的商)
在$\mathbb{F}_2$上，$x^2 + 1 = (x + 1)^2$，因为$2x = 0$。在$\mathbb{F}_2[x]/(x^2 + 1)$中，类$\alpha + 1$不为零，但$(\alpha + 1)^2 = 0$。所以它是幂零元，商环不是整环。
:::

## 商中的计算

Go 包`examples/A4/fpoly`在$\mathbb{F}_p[x]$及其商环中进行计算。多项式是一个模$p$的系数切片，常数项在最前。$\mathbb{F}_p[x]/(f)$中的每个运算都用带余除法化简其结果。

::: algorithm alg:rquo-divmod (素域上的带余除法)
1. 设$m = \deg g$，设$u$为$g$的首项系数模$p$的逆元。
2. 令$q = 0$，$r = f$。
3. 当$\deg r \geq m$时
4. | 令$k = \deg r - m$，$a = u \cdot (\text{leading coefficient of } r)$
5. | 将$a x^k$加到$q$上，并将$r$替换为$r - a x^k g$
6. 返回$q$和$r$
:::

```go file=examples/A4/fpoly/fpoly.go region=divmod
for r.Deg() >= m {
    k := r.Deg() - m      // the degree of the next term of q
    a := r.Lead() * u % p // its coefficient
    qc[k] = a
    for j, b := range g.C { // r = r - a x^k g
        r.C[j+k] = mod(r.C[j+k]-a*b, p)
    }
    r.C = trim(r.C) // the term of degree k + m is now 0
}
```

每次循环都消去$r$的首项，因此$\deg r$减少，循环结束。最后得到$f = qg + r$与$\deg r < m$。例如，在$\mathbb{F}_3$上，该算法给出
$$ x^4 + 1 = (x^2 + 2)(x^2 + 1) + 2 . $$
所以在$\mathbb{F}_9$中我们有$\alpha^4 + 1 = 2$，这与$\alpha^4 = 1$一致。

::: algorithm alg:rquo-quotient-field ($\mathbb{F}_p[x]/(f)$中的逆元)
1. 对$a$和$f$运行扩展欧几里得算法，得到$d$、$s$和$t$，使$sa + tf = d$，且$d$为首一多项式
2. 如果 $\deg d \geq 1$
3. | 返回 "无逆元"：$d$是$a$和$f$的公因式
4. 返回$s$除以$f$的余数
:::

```go file=examples/A4/fpoly/quotient.go region=inverse
d, s, _ := ExtGCD(a, q.F) // s a + t f = d
if d.Deg() != 0 {
    return Poly{}, false // d is a factor of f of degree at least 1
}
return q.Reduce(s), true // d = 1, so s a = 1 modulo f
```

如果$d$的次数至少为1，那么$a$和$f / d$的次数都小于$\deg f$，且$a \cdot (f/d)$是$f$的倍数。所以$\bar a$是零因子。类型`Quotient`还会构建乘法表、求元素的阶，并检验该商环是否为域。

该软件包的测试检验了$\mathbb{F}_4$、$\mathbb{F}_8$、$\mathbb{F}_9$和$\mathbb{F}_{25}$的商环是域，并检验了$\mathbb{F}_2[x]/(x^2 + 1)$有零因子。它们还检验了@prop:rquo-irreducible-maximal在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上对每个次数不超过3的首一多项式$f$是否成立。

::: check chk:rquo-adjoin
1. $x^2 + 1$在$\mathbb{F}_7$上是否不可约？$\mathbb{Z}[i]/(7)$是否是一个域？
2. 在@ex:rquo-f8的$\mathbb{F}_8$中，用幂表计算$(\alpha + 1)(\alpha^2 + \alpha)$。
3. 在$\mathbb{Q}(\sqrt 2)$中，求$3 + \sqrt 2$的逆元。
4. $\mathbb{F}_3[x]/(x^3 + 2x + 1)$若是域，它有多少个元素？
:::
