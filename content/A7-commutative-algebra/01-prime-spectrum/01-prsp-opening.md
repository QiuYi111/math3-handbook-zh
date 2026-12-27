---
title: 环的点
---

从环$\mathbb{C}[x]$开始。$\mathbb{C}[x]$的每个理想都是主理想（A4，@cor:ufd-polynomial-field），且$\mathbb{C}$上的不可约多项式次数为$1$。因此，$\mathbb{C}[x]$的素理想（A4，@def:rquo-prime-ideal）是理想$(0)$和理想$(x - a)$（其中$a \in \mathbb{C}$）。理想$(x - a)$是求值映射$f \mapsto f(a)$的核，因此是极大理想，而$f$在$\mathbb{C}[x]/(x - a) \cong \mathbb{C}$中的像是数$f(a)$。所以点$a$就是理想$(x - a)$，$f$在该点的值是$f$模这个理想所得的类。

环$\mathbb{Z}$的行为与此相同。它的素理想是$(0)$和$(p)$（$p$取遍素数），以及$\mathbb{Z}/(p) = \mathbb{F}_p$。整数$n$在$(p)$处的值是$n \bmod p$。因此，$n$在$(p)$处为零，当且仅当$p$整除$n$；而$12$在$(2)$和$(3)$处为零，且只在这两处为零。在点$(0)$处，$n$的值就是$n$本身，它属于$\mathbb{Z} \subseteq \mathbb{Q}$，且只有$0$在该点为零。同一个整数的值落在不同的域里，即$\mathbb{F}_p$和$\mathbb{Q}$。

为什么要保留不是极大理想的点$(0)$？环同态$\varphi : A \to B$会把$B$的素理想拉回为$A$的素理想（A4，@exr:rquo-preimage-prime），但可能把极大理想拉回为非极大理想。包含映射$\mathbb{Z} \to \mathbb{Q}$把$\mathbb{Q}$的极大理想$(0)$拉回为$(0)$。所以我们把素理想都当作点。这样，每个环同态都给出点之间的反向映射。

::: definition def:prsp-spectrum (素谱)
设$A$是交换环。$A$的**素谱**是$A$的所有素理想组成的集合$\operatorname{Spec} A$。我们称其元素为$\operatorname{Spec} A$的点，记作$\mathfrak{p}$、$\mathfrak{q}$，或当素理想为极大理想时记作$\mathfrak{m}$。$f \in A$在$\mathfrak{p}$处的值是$f$在环$A/\mathfrak{p}$中的像$f(\mathfrak{p})$，这个值要在$A/\mathfrak{p}$的分式域中理解。元素$f$在$\mathfrak{p}$处为零，当且仅当$f(\mathfrak{p}) = 0$，也就是$f \in \mathfrak{p}$。
:::

::: lean def:prsp-spectrum
:::

$A/\mathfrak{p}$的分式域是$\mathfrak{p}$处的剩余域。在极大理想$\mathfrak{m}$处，它就是域$A/\mathfrak{m}$本身（A4，@thm:rquo-prime-maximal）。本章中所有环都是交换环，且$1$。零环没有素理想，因此它的谱是空集。其他每个环都有极大理想（A4，@prop:rquo-maximal-exists），因此它的谱非空。

@fig:prsp-spec-z把$\operatorname{Spec}\mathbb{Z}$画成一列点，每个素数对应一个点，另有一个点$(0)$散布在这条线上。@fig:prsp-spec-cx把$\operatorname{Spec}\mathbb{C}[x]$画成复直线，外加一个点$(0)$。第 1.4 节说明了$(0)$为何与众不同：点$(0)$的闭包是整个谱，所以我们称它为一般点。目前只需注意：$f$在$(0)$处为零，当且仅当$f = 0$。

::: figure fig:prsp-spec-z {fig=a7-prsp-spec-z width=0.9}
$\operatorname{Spec}\mathbb{Z}$：每个素数对应一个闭点$(p)$，还有一般点$(0)$，画作笼罩整条线的一团云。整数$12$在标出的两个点$(2)$和$(3)$处为零。
:::

::: figure fig:prsp-spec-cx {fig=a7-prsp-spec-cx width=0.8}
$\operatorname{Spec}\mathbb{C}[x]$：每个$a \in \mathbb{C}$对应一个闭点$(x - a)$，画作复数平面，还有一般点$(0)$。多项式$x^2 + 1$在标出的两个点$(x - i)$和$(x + i)$处为零。
:::

一个元素并不总是由其值唯一确定。这是与函数的第一个区别。

::: example ex:prsp-dual-numbers (只有一个点的环)
设$k$为一个域，$A = k[x]/(x^2)$。记$\varepsilon$为$x$的类。素理想$\mathfrak{p}$包含$\varepsilon^2 = 0$，因此也包含$\varepsilon$。理想$(\varepsilon)$是极大的，因为$A/(\varepsilon) \cong k$。所以$\operatorname{Spec} A$是单点$(\varepsilon)$，且$a + b\varepsilon$在此点的值为$a \in k$。元素$\varepsilon$在每个点上的值均为$0$，但$\varepsilon \neq 0$。第1.2节表明，所有值均为$0$的元素恰好是幂零元素。
:::

## $\mathbb{Z}[x]$的点

现在来看$A = \mathbb{Z}[x]$。这里列出了一些素理想；@exr:prsp-dim-zx证明了这个列表是完整的。

- 理想$(0)$，因为$\mathbb{Z}[x]$是整环。
- 每个素数$p$的理想$(p)$，因为$\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$是整环。
- 理想$(f)$，其中$f \in \mathbb{Z}[x]$是任意正次数的不可约多项式，例如$(x)$或$(x^2 + 1)$。$\mathbb{Z}[x]$是唯一分解整环，所以不可约元素生成素理想。
- 理想$(p, f)$，其中$p$是素数，$f \in \mathbb{Z}[x]$是首一多项式，且其在模$p$下的约化$\bar{f}$不可约。这里$\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar{f})$是含$p^{\deg f}$个元素的域，所以$(p, f)$是极大理想。

由对应定理（A4，@thm:rquo-correspondence），含有素数$p$的素理想是$\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$的素理想的原像。它们是$(p)$，以及理想$(p, f)$。Mumford 把它们画成$\operatorname{Spec}\mathbb{Z}$中点$(p)$上方的一条竖直线，即$p$上的纤维，如图@fig:prsp-opening所示。在这条线上，$(p)$是一般点，理想$(p, f)$是闭点。

正次数的多项式$g \in \mathbb{Z}[x]$给出一条曲线，即包含$g$的所有素理想组成的集合。若$p$不能整除$g$的每个系数，则曲线与$p$上的纤维交于点$(p, f)$，其中$\bar{f}$是$\bar{g}$的不可约因式。取$g = x^2 + 1$。

- 模$2$，$x^2 + 1 = (x + 1)^2$，所以曲线只与$2$上的纤维交于一点$(2, x + 1)$，且这个平方使曲线在该点与纤维相切。
- 模$3$，$x^2 + 1$没有根，因此不可约，曲线只与纤维交于一点$(3, x^2 + 1)$，剩余域为$\mathbb{F}_9$。
- 模$5$，$x^2 + 1 = (x - 2)(x - 3)$，曲线与纤维交于两点$(5, x - 2)$和$(5, x - 3)$。
- 模$7$，$x^2 + 1$没有根，曲线只与纤维交于一点$(7, x^2 + 1)$。

这就是素数在高斯整数中的三种行为，因为$\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$。素数$2$分歧，$3$和$7$仍是素数，而$5 = (2 + i)(2 - i)$分裂。第 10 章会再讨论这一点。

对小的$p$，搜索首一多项式对$\bar{g}$的因式分解，就能找到这些点。

::: algorithm alg:prsp-fibre-zx ($\operatorname{Spec}\mathbb{Z}[x]$的某个纤维中曲线的点)
输入：多项式$g \in \mathbb{Z}[x]$和素数$p$。输出：包含$g$的闭点$(p, f)$，每个点连同$\bar{f}$在$\bar{g}$中的重数；或者报告$p$整除$g$的每个系数。

1. 将$g$的系数对$p$取模，得到$h$。若$h = 0$，则报告纤维上的每一个点都包含$g$，并停止。
2. 将$h$乘以其首项系数的逆，使得$h$成为首一多项式。
3. 对$d = 1, 2, \dots$依次进行，只要$2d \le \deg h$成立，并对$\mathbb{F}_p$上每个次数为$d$的首一多项式$f$：只要余数不是$0$，就用$f$除$h$；若除的次数为正，就记下$f$和这个次数。
4. 若最后$\deg h > 0$，则记下$h$，重数为$1$。
:::

记下的每个$f$都是不可约的，因为所有次数更小的因式在搜索到$f$时都已从$h$中除尽。同样，第 4 步得到的$h$没有次数不超过$\frac12\deg h$的因式，所以也是不可约的。搜索对$\deg g = n$至多尝试$p + p^2 + \dots + p^{n/2}$个除式。

```go file=examples/A7/spec/spec.go region=fibre-zx
h := reduce(f, p)
if h.Deg() < 0 {
    return nil, false // f is 0 modulo p
}
c := inverse(h[h.Deg()], p)
for i := range h {
    h[i] = h[i] * c % p // make h monic; a unit does not change the ideal (p, f)
}
var out []Factor
for d := 1; 2*d <= h.Deg(); d++ {
    for k := 0; k < pow(p, d); k++ {
        g := monic(d, k, p) // every monic g of degree d, in turn
        m := 0
        for {
            q, r := divmod(h, g, p)
            if r.Deg() >= 0 {
                break
            }
            h, m = q, m+1
        }
        if m > 0 { // g has no factor of smaller degree left in h, so g is irreducible
            out = append(out, Factor{G: g, Mult: m})
        }
    }
}
if h.Deg() > 0 { // what is left has no factor of degree at most half its own, so it is irreducible
    out = append(out, Factor{G: h, Mult: 1})
}
return out, true
```

`examples/A7/spec/spec_test.go`中的测试对$x^2 + 1$和$p = 2, 3, 5, 7, 13$运行这个算法。它把系数写在$\{0, \dots, p - 1\}$中，所以对模$5$的$x - 2$，它打印$x + 3$。

::: check chk:prsp-opening
1. 在$\operatorname{Spec}\mathbb{Z}$的哪些点上$60$为零？它在$(7)$处的值是多少？
2. 列出$13$上的纤维中位于$x^2 + 1$的曲线上的$\operatorname{Spec}\mathbb{Z}[x]$的点。
3. $(x^2 + 1)$是$\operatorname{Spec}\mathbb{R}[x]$的一个点吗？它是$\operatorname{Spec}\mathbb{C}[x]$的一个点吗？
:::
