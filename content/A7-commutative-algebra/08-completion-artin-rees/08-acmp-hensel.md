---
title: 开根
---

开头部分在$\mathbb{Z}_5$中逐位求解了$x^2 = -1$。在完备局部环中，这对每个单根都有效。牛顿法$a \mapsto a - f(a)/f'(a)$甚至每一步都使正确数字的位数加倍。

设$f = \sum c_jx^j$是环$A$上的多项式，$f' = \sum jc_jx^{j-1}$是它的导数。二项式定理给出
$$ f(a + h) = f(a) + f'(a)h + g\,h^2 \qquad \text{for } a, h \in A , $$ {#eq:acmp-taylor}
其中元素$g \in A$依赖于$a$和$h$。不需要除以$2$。

::: proposition prop:acmp-hensel (完备局部环的 Hensel 引理)
设$A$为极大理想是$\mathfrak{m}$的完备局部环，设$f \in A[x]$，且$a \in A$满足
$$ f(a) \in \mathfrak{m} \qquad \text{and} \qquad f'(a) \notin \mathfrak{m} . $$
则恰有一个$b \in A$满足$f(b) = 0$且$b \equiv a \pmod{\mathfrak{m}}$。
:::

::: proof
令$a_0 = a$，$a_{n+1} = a_n - f(a_n)/f'(a_n)$。我们用归纳法证明$a_n \equiv a \pmod{\mathfrak{m}}$和$f(a_n) \in \mathfrak{m}^{2^n}$。当$n = 0$时成立。假设对$n$成立。则$f'(a_n) \equiv f'(a) \not\equiv 0 \pmod{\mathfrak{m}}$，所以$f'(a_n)$是单位，$a_{n+1}$有定义。这一步$h = -f(a_n)/f'(a_n)$属于$\mathfrak{m}^{2^n}$。因此$a_{n+1} \equiv a \pmod{\mathfrak{m}}$，并且由@eq:acmp-taylor
$$ f(a_{n+1}) = f(a_n) + f'(a_n)h + gh^2 = gh^2 \in \mathfrak{m}^{2^{n+1}} . $$
由于$a_{n+1} - a_n \in \mathfrak{m}^{2^n}$且$A$完备，存在$b \in A$，对所有$n$满足$b \equiv a_n \pmod{\mathfrak{m}^{2^n}}$。则对所有$n$有$f(b) \equiv f(a_n) \equiv 0 \pmod{\mathfrak{m}^{2^n}}$，所以$f(b) \in \bigcap \mathfrak{m}^n = 0$。

为证唯一性，设$f(b) = f(b') = 0$，$b \equiv b' \equiv a \pmod{\mathfrak{m}}$，令$h = b' - b \in \mathfrak{m}$。由@eq:acmp-taylor得$0 = h(f'(b) + gh)$。第二个因子不在$\mathfrak{m}$中，所以它是单位，因此$h = 0$。
:::

::: lean prop:acmp-hensel
:::

这里$a$模$\mathfrak{m}$是$f$在剩余域上的单根。许多书对首一多项式$f$叙述此引理，但证明并未用到这一点。对$\mathbb{Z}_p$而言，这就是经典的 Hensel 引理。条件$f'(a) \notin \mathfrak{m}$很重要：$x^2 - 5$在模$5$下有根$0$，但在$\mathbb{Z}_5$中没有根。该引理还展示了环与其完备化之间的差别。在$\mathbb{Z}_{(5)}$中，多项式$x^2 + 1$模$5$有单根$2$，但没有根。

::: algorithm alg:acmp-newton (模$p^n$的牛顿法)
输入：系数在$\mathbb{Z}$中的多项式$f$，素数$p$，整数$a$满足$f(a) \equiv 0$和$f'(a) \not\equiv 0 \pmod p$，以及$n \ge 1$。输出：模$p^n$下$f$的根$b$，满足$b \equiv a \pmod p$。

1. 令$e = 1$为正确数字的个数。
2. 当$e < n$时，把$e$替换为$\min(2e, n)$，把$a$替换为$a - f(a)f'(a)^{-1} \bmod p^e$。
3. 返回$a \bmod p^n$。
:::

```go file=examples/A7/completion/completion.go region=newton
for e := 1; e < n; { // a is a root modulo p^e
    e = min(2*e, n)
    q := new(big.Int).Exp(p, big.NewInt(int64(e)), nil)
    y, d := Eval(f, a, q)
    d.ModInverse(d, q)              // f'(a) is a unit modulo p, so modulo q as well
    a.Sub(a, y.Mul(y, d)).Mod(a, q) // the Newton step a - f(a)/f'(a)
}
```

::: example ex:acmp-newton (两个平方根)
对于$f = x^2 + 1$和$p = 5$，从$a = 2$开始。第一步在模$25$下成立：$f(2) = 5$，$f'(2) = 4$，且$4 \cdot 19 = 76 \equiv 1$，所以$a = 2 - 5 \cdot 19 = -93 \equiv 7$。第二步在模$625$下成立：$f(7) = 50$，$14^{-1} \equiv 134$，所以$a = 7 - 50 \cdot 134 = -6693 \equiv 182$。两步得到四位数字，第三步得到八位（@fig:acmp-newton）。对于$f = x^2 - 2$和$p = 7$，根$3$提升到模$7^2$的$10$，并提升到模$7^3$的$108$，因为$108^2 - 2 = 34 \cdot 7^3$。
:::

::: figure fig:acmp-newton {fig=a7-acmp-newton width=0.85}
从模$5$的根$2$出发，用牛顿法求$x^2 + 1$。每行显示$a_n$的五进制数字，最低位在右边。正确数字以阴影标出。其个数每一步翻倍：$1$，$2$，$4$，$8$。
:::

该引理给出了完备环中的新元素。在$k$满足$2 \neq 0$的$k[[x]]$中，多项式$T^2 - (1 + x)$模$(x)$有单根$1$。所以$1 + x$在$k[[x]]$中有平方根，这正是@ex:acmp-quotient所需的。在$\mathbb{Z}_p$中，多项式$x^{p-1} - 1$模$p$有$p - 1$个单根。所以$\mathbb{Z}_p$含有$x^{p-1} - 1$的$p - 1$个不同根，一个对应每个非零剩余类。

## Cohen 结构定理

有多少个完备局部环？Cohen 证明，幂级数环的商环包含了所有诺特的情形[@cohen1946]。设$A$是极大理想为$\mathfrak{m}$、剩余域为$k$的完备诺特局部环，且$\mathfrak{m}$由$n$个元素生成。

1. 若$A$含域，则$A$含一个域，它同构地映到$k$上，且$A \cong k[[x_1, \dots, x_n]]/J$，其中$J$是理想。
2. 若$A$不含域，则$k$的特征为$p > 0$。存在极大理想为$(p)$、剩余域为$k$的完备离散赋值环$W$，且$A \cong W[[x_1, \dots, x_n]]/J$，其中$J$是理想。

完备离散赋值环是极大理想为主理想的完备局部整环，不是域。对$k = \mathbb{F}_p$有$W = \mathbb{Z}_p$。第10章研究离散赋值环，第11章研究正则局部环。若$A$是维数为$n$的正则局部环且含域，并选好$n$个生成元，则$J = 0$且$A \cong k[[x_1, \dots, x_n]]$。@exr:acmp-cohen证明了第一部分在$k$的特征为$0$的情形。那里 Hensel 引理在$A$中找到那个域。一般情形需要更多内容，本书不予证明。

::: check chk:acmp-hensel
1. $2$、$6$和$11$中哪些是$\mathbb{Z}_5$中的平方？
2. 将 $x^3 - 6$ 模 $5$ 的根 $1$ 提升为模 $25$ 的根。
3. $x^4 - 1$在$\mathbb{Z}_5$中有多少个根，它们对$5$取模是多少？
:::
