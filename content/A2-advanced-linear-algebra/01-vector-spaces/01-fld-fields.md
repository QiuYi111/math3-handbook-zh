---
title: 域
---

A1在第4.7节中定义了域（@def:field）。它是一个集合$F$，带有加法和乘法，遵循通常的运算规则，并且每个非零元素都有逆元。A1中的域是$\mathbb{Q}$、$\mathbb{R}$、$\mathbb{C}$和$\mathbb{F}_2$。本节为每个素数构造一个有限域，并讨论$\mathbb{Q}$与$\mathbb{C}$之间的某些域。然后考察一个能区分两类域的数值，即特征。

## 模 n 的整数

固定一个整数$n \ge 2$。两个整数在模$n$下同余，当且仅当它们的差是$n$的倍数（@def:congruence）。每个整数恰好同余于其中一个余数$0, 1, \dots, n - 1$。设$\mathbb{Z}/n\mathbb{Z}$为这些余数的集合。对两个余数进行加法或乘法运算时，将它们作为整数相加或相乘，然后保留结果的余数。对于$n = 5$，我们得到$3 + 4 = 2$和$3 \cdot 4 = 2$，因为$7$和$12$都留下余数2。

域的运算法则中不涉及逆元的部分在$\mathbb{Z}/n\mathbb{Z}$中成立。它们在$\mathbb{Z}$中也成立，且和或积的余数仅取决于各项的余数（F1，第9章）。余数0是零，1是单位元，$a \neq 0$的负数是$n - a$。只有逆元可能失效，下一定理说明了它们何时失效。

::: theorem thm:fld-fp-field (模 n 的整数)
集合$\mathbb{Z}/n\mathbb{Z}$是一个域，当且仅当$n$是质数。
:::

::: proof
首先假设$n$不是素数，那么可以写成$n = ab$，其中$1 < a, b < n$。于是$a$和$b$都是$\mathbb{Z}/n\mathbb{Z}$中的非零元素，并且$ab = 0$。如果$a$有逆元$c$，那么$b = (ca)b = c(ab) = c \cdot 0 = 0$，这不可能。所以$a$没有逆元，因此$\mathbb{Z}/n\mathbb{Z}$不是域。

现在假设$n = p$是质数，设$a$是$1, \dots, p - 1$中的一个。$p$的正因数只有1和$p$，且$p$不能整除$a$，所以$\gcd(a, p) = 1$。贝祖等式（@thm:bezout）给出整数$s$和$t$，满足$sa + tp = 1$。模$p$而言，这表示$sa = 1$，因此$s$的余数是$a$的逆元。
:::

::: lean thm:fld-fp-field
:::

对于素数$p$，我们记$\mathbb{F}_p$为域$\mathbb{Z}/p\mathbb{Z}$。@fig:fld-f5-tables展示了$\mathbb{F}_5$的两个表格。加法表的每一行都恰好包含每个元素一次，因为$x \mapsto a + x$具有逆元$x \mapsto x - a$。乘法表的每一行$a \neq 0$也是如此，这另一种形式地表达了逆元的存在：1在每一行中恰好出现一次。

::: figure fig:fld-f5-tables {fig=a2-fld-f5-tables width=0.9}
这个领域$\mathbb{F}_5$。（a）第$a$行和第$b$列的和$a + b$。（b）第$ab$的积。每个数值都有自己的颜色。除（b）中0所在的行外，每一行都恰好包含每个数值一次，而（b）中每个非零行的1（已圈出）表示逆元：$2 \cdot 3 = 1$和$4 \cdot 4 = 1$。
:::

@thm:fld-fp-field的证明同时给出了求逆元的方法，而且这个方法适用于任意模$n$。F1中的扩展欧几里得算法找出$s$和$t$，使$sa + tn = \gcd(a, n)$成立，我们只保留$s$。当$\gcd(a, n) = 1$时，$s$的余就是$a$模$n$的逆元。当$n = p$为素数时，这对从1到$p - 1$的每个$a$都成立。算法保持两个余数$r_0$和$r_1$，以及数$s_0$、$s_1$，满足$r_i \equiv s_i a \pmod n$。开始时$r_0 = n = 0 \cdot a$，$r_1 = a = 1 \cdot a$。每一步把这一对数替换为$r_1$和余数$r_0 - qr_1$，并对$s_0$和$s_1$作同样的组合，使关系式保持成立。

::: algorithm alg:fld-inverse-mod-p (模 n 的逆元)
1. 设$(r_0, r_1) = (n, a)$，$(s_0, s_1) = (0, 1)$
2. 当$r_1 \neq 0$时
3. | 设$q$为$r_0$除以$r_1$的商
4. | 将$(r_0, r_1)$替换为$(r_1, r_0 - qr_1)$，并将$(s_0, s_1)$替换为$(s_1, s_0 - qs_1)$
5. 如果$r_0 \neq 1$，报告$a$没有逆元
6. 返回$s_0$除以$n$的余数
:::

::: lean alg:fld-inverse-mod-p
:::

```go file=examples/A2/field/field.go region=inverse
r0, r1 := n, ((a%n)+n)%n     // remainders
s0, s1 := int64(0), int64(1) // r_i = s_i a modulo n
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    s0, s1 = s1, s0-q*s1
}
if r0 != 1 { // r0 is gcd(a, n)
    return 0, ErrNotInvertible
}
return ((s0 % n) + n) % n, nil
```

::: example ex:fld-inverse-3-mod-7 (3 在七元素域中的逆元)
取$n = 7$，$a = 3$。余数是$7, 3, 1, 0$，商依次是$2$和$3$。系数依次是$s_0 = 0$、$s_1 = 1$，接着是$0 - 2 \cdot 1 = -2$，然后是$1 - 3 \cdot (-2) = 7$。循环在$r_0 = 1$、$s_0 = -2$时停止，所以逆元是$-2 \equiv 5$。验证：$3 \cdot 5 = 15 = 2 \cdot 7 + 1$。
:::

如同F1所示，步骤数量最多是$n$位数的常数倍，因此即使模数百位数的素数，逆元的计算也十分便宜。

## 复数中的域

域的一个子集如果包含0和1，并且对四种运算封闭，那么它本身就是一个域，称为子域。下面两个例子在本章中还会用到。

::: example ex:fld-q-sqrt2 (数 a + b√2 构成的域)
设$\mathbb{Q}(\sqrt{2})$为全体实数$a + b\sqrt{2}$组成的集合，其中$a$、$b$都属于$\mathbb{Q}$。该集合对加法和乘法封闭：
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
对于$a + b\sqrt{2} \neq 0$的倒数，将分子和分母同时乘以$a - b\sqrt{2}$：
$$ \frac{1}{a + b\sqrt{2}} = \frac{a}{a^2 - 2b^2} - \frac{b}{a^2 - 2b^2}\sqrt{2} . $$ {#eq:fld-inverse-sqrt2}
分母不为零。如果$a^2 = 2b^2$且$b \neq 0$，那么$(a/b)^2 = 2$，于是$\sqrt{2}$是有理数，而F1已经证明这是不可能的。所以$\mathbb{Q}(\sqrt{2})$是$\mathbb{R}$的子域。例如，$1/(1 + \sqrt{2}) = -1 + \sqrt{2}$。
:::

::: example ex:fld-rational-functions (有理函数)
设$F$为一个域，令$F[x]$为系数在$F$中的所有多项式$a_0 + a_1x + \dots + a_nx^n$组成的集合。它不是域，因为$x$在它里面没有逆元。系数在$q \neq 0$中的多项式的商$p/q$构成一个域$F(x)$，即有理函数域。两个商$p/q$与$r/s$在$ps = qr$时相等；它们的加法和乘法与分数的加法和乘法一样。在$F(x)$中，$x$的逆元是$1/x$。
:::

## 特征

在$\mathbb{F}_2$中有$1 + 1 = 0$，在$\mathbb{F}_5$中有$1 + 1 + 1 + 1 + 1 = 0$。在$\mathbb{Q}$中，若干个1的和永远不为零。对正整数$m$，记$m \cdot 1$为$m$个$1$的和。

::: definition def:fld-characteristic (特征)
域$F$的**特征**$\operatorname{char} F$是使$m \cdot 1 = 0$成立的最小正整数$m$。如果不存在这样的$m$，特征就是0。
:::

::: lean def:fld-characteristic
:::

所以$\operatorname{char} \mathbb{F}_p = p$，而$\mathbb{Q}$、$\mathbb{R}$、$\mathbb{C}$、$\mathbb{Q}(\sqrt{2})$和$\mathbb{Q}(x)$的特征都是0。域$\mathbb{F}_p(x)$是无限域，但它的特征是$p$。

::: proposition prop:fld-char-prime (其特征是 0 或一个质数)
一个域的特征是0或素数。如果$\operatorname{char} F = p > 0$，那么对$F$中的每个$a$，都有$p \cdot a = 0$。
:::

::: proof
设$m = \operatorname{char} F > 0$。因为$1 \cdot 1 = 1 \neq 0$，所以$m \ge 2$。如果$m = ab$且$1 < a, b < m$，那么由分配律得$(a \cdot 1)(b \cdot 1) = m \cdot 1 = 0$。在域中，两个元素的乘积为零，只有当其中一个为零时才可能，因为可以对另一个元素乘它的逆元。所以$a \cdot 1 = 0$或$b \cdot 1 = 0$，这两种情况都与$m$是最小值矛盾。因此$m$是素数。最后，$p \cdot a = (p \cdot 1)a = 0$。
:::

::: lean prop:fld-char-prime
:::

在特征2时，规则$1 + 1 = 0$给出$a + a = 0$和$-a = a$，对每个$a$成立，因此减法就是加法。这就是A1中的编码只需一次运算就能完成位的加减的原因。它也使一些要除以2的证明失效。在$\mathbb{R}$上，每个矩阵都是对称矩阵与反对称矩阵之和，即$A = \frac12(A + A^{\mathsf T}) + \frac12(A - A^{\mathsf T})$；但在$\mathbb{F}_2$上，没有分数$\frac12$。

::: pitfall pit:fld-char-not-size (特征不是元素个数)
一个特征为$p$的域不必有$p$个元素，也不必是有限域。域$\mathbb{F}_2(x)$是无限域，其特征为2。@sec:fld-change-of-field表明，特征为$p$的有限域有$p^n$个元素，其中$n$为某正整数，而@exr:fld-four-elements构造了一个含四个元素的域。它不是$\mathbb{Z}/4\mathbb{Z}$，后者不是一个域。
:::

倍数$m \cdot 1$构成域中最小的部分。在特征$p$时，它们是$0, 1, \dots, (p - 1) \cdot 1$，加法和乘法与模$p$的余数相同，因此它们在$F$中构成$\mathbb{F}_p$的一个副本。在特征0时，它们构成$\mathbb{Z}$的一个副本，而商$(m \cdot 1)(k \cdot 1)^{-1}$构成$\mathbb{Q}$的一个副本。

::: definition def:fld-prime-field (素域)
域$F$的**素域**是由商$(m \cdot 1)(k \cdot 1)^{-1}$组成的集合，其中$m$、$k$都是整数，且$k \cdot 1 \neq 0$。它是$F$的最小子域：当$\operatorname{char} F = p$时，它是$\mathbb{F}_p$的副本；当$\operatorname{char} F = 0$时，它是$\mathbb{Q}$的副本。
:::

::: lean def:fld-prime-field
:::

每个子域都包含1，因此也包含所有这些商，这就是素域是最小子域的原因。所以每个域都包含$\mathbb{F}_p$或$\mathbb{Q}$的一个副本，@sec:fld-change-of-field利用这一点来数有限域的元素的个数。

::: check chk:fld-fields
1. 在$\mathbb{F}_7$中，计算$5 + 4$、$5 \cdot 4$、$-3$和$3^{-1}$。
2. 求$1 + \sqrt{2}$与$3 - 2\sqrt{2}$在$\mathbb{Q}(\sqrt{2})$中的逆元。
3. 为什么$2$在$\mathbb{Z}/6\mathbb{Z}$中没有逆元？$\mathbb{Z}/6\mathbb{Z}$中的哪些元素有逆元？
:::
