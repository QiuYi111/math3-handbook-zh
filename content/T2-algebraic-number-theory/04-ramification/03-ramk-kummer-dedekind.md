---
title: 改为分解多项式
---

理想是一组数的集合，素理想是对这一集合的一个条件。要找出$p$上方的所有素理想，我们希望少做一些工作。如果$\mathcal{O}_K = \mathbb{Z}[a]$，那么$K$中位于$p$上方的素理想，是从$\mathbb{Z}[a]$到有限域的某个同态的核，而这个同态把$a$映到某个多项式模$p$的一个根。因此$p$上方的素理想就是某个多项式的因式。本节把这一点说精确，并考察当$\mathbb{Z}[a]$小于$\mathcal{O}_K$时，其中哪些部分仍然成立。

## 导子

::: definition def:ramk-conductor (导子)
设$R$是数域$K$中的一个序。序$R$的**导子**是
$$ \mathfrak{f} = \{x \in \mathcal{O}_K : x\mathcal{O}_K \subseteq R\} . $$ {#eq:ramk-conductor}
:::

::: lean def:ramk-conductor
:::

导子是$\mathcal{O}_K$的一个理想，且包含于$R$，因为$1 \in \mathcal{O}_K$。$\mathcal{O}_K$的每个包含于$R$的理想都包含于$\mathfrak{f}$。所以$\mathfrak{f}$是其中最大的。它包含指数$[\mathcal{O}_K : R]$，所以它不是$0$。在二次域中，当$R = \mathbb{Z} + m\mathcal{O}_K$时，导子是$m\mathcal{O}_K$。导子汇集了$R$与$\mathcal{O}_K$不同的那些素数，正如下一引理所述。

::: lemma lem:ramk-conductor (远离导子) {lean="none: the equivalence for the primes away from the conductor needs a localization argument that Mathlib does not have"}
设$R$是$K$中的一个序，指数为$m = [\mathcal{O}_K : R]$，并设$p$是素数。下列条件等价：

1. $p$不能整除$m$；
2. $K$中位于$p$上方的素数都不整除$R$的导子；
3. 映射$R/pR \to \mathcal{O}_K/p\mathcal{O}_K$是同构。
:::

::: proof
若 1 成立，则$1 = sm + tp$，其中$s, t$为整数。位于$p$上方且整除$\mathfrak{f}$的素理想包含$p$和$m \in \mathfrak{f}$，因此包含$1$。这是不可能的，故 2 成立。

如果 2 成立，则$p\mathcal{O}_K$与$\mathfrak{f}$互素。因此得$\mathcal{O}_K = p\mathcal{O}_K + \mathfrak{f} \subseteq p\mathcal{O}_K + R$，且第 3 条中的映射是满射。两个环都有$p^n$个元素，因为$R$与$\mathcal{O}_K$的秩均为$n$。所以该映射是同构。

若 3 成立，则$\mathcal{O}_K = p\mathcal{O}_K + R$。因此，乘以$p$把有限群$\mathcal{O}_K/R$映到自身。有限集到自身的满射是单射，所以这个群没有阶为$p$的元素。由柯西定理（A3），$p$不整除它的阶$m$。
:::

## 定理

设$K = \mathbb{Q}(a)$，其中$a \in \mathcal{O}_K$；设$f(x)$为$a$的最小多项式，并设$p$是素数。横线表示多项式模$p$的约化。在$\mathbb{F}_p[x]$中分解$\bar f(x)$，并把各因子提升为整系数首一多项式$h_1(x), \dots, h_r(x)$：
$$ \bar f(x) = \bar h_1(x)^{e_1} \cdots \bar h_r(x)^{e_r} , \qquad \bar h_i(x) \text{ irreducible and different.} $$ {#eq:ramk-factors}

::: theorem thm:ramk-kummer-dedekind (库默尔与戴德金)
假设$p$不能整除索引$[\mathcal{O}_K : \mathbb{Z}[a]]$。那么这些理想
$$ \mathfrak{p}_i = (p, h_i(a)) , \qquad i = 1, \dots, r , $$ {#eq:ramk-kd-primes}
是$K$上方的$p$上方素理想，且彼此不同。$\mathfrak{p}_i$的分歧指数是$e_i$，剩余次数是$h_i(x)$的次数。所以
$$ p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_r^{e_r} , \qquad \operatorname{N}\mathfrak{p}_i = p^{\deg h_i} . $$ {#eq:ramk-kd}
:::

::: lean thm:ramk-kummer-dedekind
:::

这是**库默尔-戴德金定理**。证明从一个同构读出素数，从一次计数读出指数。

::: proof
*第一步。* 用首一多项式$f(x)$做带余除法，可得$\mathbb{Z}[a] \cong \mathbb{Z}[x]/(f(x))$。由@lem:ramk-conductor得到环的同构
$$ \mathcal{O}_K/p\mathcal{O}_K \cong \mathbb{Z}[a]/p\mathbb{Z}[a] \cong \mathbb{F}_p[x]/(\bar f(x)) , $$ {#eq:ramk-kd-ring}
在该同构下，$a$的类对应于$x$的类。

*第二步。* $K$中位于$p$上方的素理想对应于$\mathcal{O}_K/p\mathcal{O}_K$的极大理想。环$\mathbb{F}_p[x]$是主理想整环，所以$\mathbb{F}_p[x]/(\bar f(x))$的极大理想由不可约因子$\bar h_i(x)$的类生成，每个$i$对应一个。$\mathcal{O}_K$中对应于$\bar h_i(x)$的理想由$p$和$h_i(a)$生成。它的剩余域是$\mathbb{F}_p[x]/(\bar h_i(x))$，有$p^{\deg h_i}$个元素。这就证明了除指数外的全部结论。

*步骤3.* 由@eq:ramk-factors可知，存在一个整数系数的多项式$u(x)$和
$$ f(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r} + p\,u(x) . $$ {#eq:ramk-remainder}
在$x = a$处，左边是$0$。因此，数字$h_i(a)^{e_i}$的乘积位于$p\mathcal{O}_K$中。理想$\mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_r^{e_r}$由某些因子是$p$的乘积以及这个乘积本身生成。因此它包含于$p\mathcal{O}_K$中。它的范数是$p^{\sum e_i\deg h_i} = p^n$，因为$\bar f(x)$的次数是$n$。$p\mathcal{O}_K$的范数也是$p^n$。所以这两个理想相等。
:::

::: pitfall pit:ramk-index
关于指数的假设是必要的。模$2$有$x^2 - 5 \equiv (x + 1)^2$，但$2$在$K = \mathbb{Q}(\sqrt5)$中不分歧。$\sqrt5$的指数是$2$。数$\omega = (1 + \sqrt5)/2$的指数是$1$，它的多项式$x^2 - x - 1$模$2$不可约。所以$2$是惰性的。
:::

对于域$K \subseteq L = K(a)$，同样的证明也成立：用$\mathcal{O}_K$代替$\mathbb{Z}$，用素数$\mathfrak{p}$代替$p$，只要$\mathfrak{p}$上方没有素理想整除$\mathcal{O}_K[a]$在$\mathcal{O}_L$中的导子。我们不需要这种形式。

## 二次域

::: proposition prop:ramk-quadratic (二次域中的素数) {lean="none: Mathlib has no computation of the discriminant of a quadratic field and no splitting law in such a field"}
设$d \neq 0, 1$无平方因子，$K = \mathbb{Q}(\sqrt d)$，$p$是素数。则$p$在$K$中分歧，当且仅当$p$整除$d_K$。若$p$不整除$d_K$，则：

1. 一个奇数$p$在$d$是模$p$的平方时完全分解，当$d$不是模$p$的平方时为 inert；
2. $p = 2$在$d \equiv 1 \pmod 8$时完全分解，在$d \equiv 5 \pmod 8$时是惰性的。
:::

::: proof
$\sqrt d$ 的指数是 $1$ 或 $2$（@ex:nfld-quadratic）。对于奇数的 $p$，我们使用模 $p$ 的 $x^2 - d$。当 $p \mid d$ 时它是 $x^2$，否则它有两个不同的根或者没有根。奇数 $p$ 整除 $d$ 当且仅当它整除 $d_K$，即 $d$ 或 $4d$。对于 $p = 2$ 和 $d \equiv 2, 3 \pmod 4$，$\sqrt d$ 的指数是 $1$，而 $x^2 - d$ 是模 $2$ 的 $x^2$ 或 $(x + 1)^2$。这里 $2$ 整除 $d_K = 4d$。对于 $d \equiv 1 \pmod 4$，我们使用带多项式 $x^2 - x + (1 - d)/4$ 的 $\omega = (1 + \sqrt d)/2$。当 $d \equiv 1 \pmod 8$ 时，这是模 $2$ 的 $x(x + 1)$。当 $d \equiv 5 \pmod 8$ 时，它是 $x^2 + x + 1$，它在 $\mathbb{F}_2$ 中没有根。这里 $d_K = d$ 是奇数。
:::

## 一个三次域和分圆域

::: example ex:ramk-cbrt2 (2 的立方根的域)
设$\theta = \sqrt[3]{2}$和$K = \mathbb{Q}(\theta)$，则$\mathcal{O}_K = \mathbb{Z}[\theta]$（@ex:nrmd-cube-root-10）。该定理适用于每一个$p$。

- 模 $5$、$x^3 - 2 \equiv (x + 2)(x^2 + 3x + 4)$，第二个因子无根。因此 $(5) = \mathfrak{p}\mathfrak{q}$ 与 $\mathfrak{p} = (5, \theta + 2)$ 的范数为 $5$，$\mathfrak{q} = (5, \theta^2 + 3\theta + 4)$ 的范数为 $25$。
- 模 $7$而言，立方数是 $0, 1, 6$。所以 $x^3 - 2$没有根，且没有根的三次多项式是不可约的。因此 $7$是不变的，且 $(7)$的范数是 $343$。
- 模 $31$而言，数 $2$是立方数，因为 $4^3 = 64 \equiv 2$。根为 $4$、$7$和$20$，所以 $31$完全分解。
- 模 $2$时，多项式为 $x^3$，模 $3$时为 $(x + 1)^3$。因此 $2$ 和 $3$ 完全分岔：$(2) = (\theta)^3$ 和 $(3) = (3, \theta + 1)^3$。数 $\theta + 1$ 的范数为 $3$，所以 $(3) = (\theta + 1)^3$。

@fig:ramk-factors展示了前三个素数。理想$\mathfrak{p}$有一个生成元，因为$\operatorname{N}(1 + \theta^2) = 1 + 4 = 5$，且范数为$5$的理想只有一个。
:::

::: figure fig:ramk-factors {fig=t2-ramk-factors width=0.95}
左边：$x^3 - 2$对$5$、$7$和$31$的因式。右边：$\mathbb{Z}[\sqrt[3]{2}]$在这几个数上的素因式。一个次数为$f$的因式对应一个范数为$p^f$的素因式。
:::

::: example ex:ramk-zeta5 (单位五次根)
设$\zeta = \zeta_5$和$K = \mathbb{Q}(\zeta)$，满足$\mathcal{O}_K = \mathbb{Z}[\zeta]$（@ex:nrmd-cyclotomic）。我们分解$\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$。

- 模$2$、$3$和$7$时它不可约，所以这些素数都是惰性的，$f = 4$。
- 模$5$时它是$(x - 1)^4$，因为$x^5 - 1 \equiv (x - 1)^5$。所以$5$完全分歧，$(5) = (5, \zeta - 1)^4$。
- 模$11$时它的根是$3$、$4$、$5$和$9$，即$\mathbb{F}_{11}^\times$中阶为$5$的元素。所以$11$完全分解。
- 模$19$时它是$(x^2 + 5x + 1)(x^2 + 15x + 1)$，所以有两个素理想满足$f = 2$。

$p$模$5$的阶：当$p = 2, 3, 7$时为$4$，当$p = 11$时为$1$，当$p = 19$时为$2$。所有这些情况下都等于$f$。@sec:ramk-frobenius证明这不偶然。
:::

## 算法

该程序在信任各因子之前需要一个判别，下一节会证明它（@thm:ramk-criterion）。它用了@eq:ramk-remainder中的多项式$u(x)$。

::: algorithm alg:ramk-factor (一个素数上的素理想) {lean="none: Mathlib has no executable factorization of polynomials over the integers modulo p"}
输入：整数$a$的最小多项式$f(x)$，其中$K = \mathbb{Q}(a)$；以及素数$p$。输出：@thm:ramk-kummer-dedekind给出的对$h_i(x), e_i$，或者指出$p$整除$a$的指数。

```go file=examples/T2/splitting/splitting.go region=factor
// Over returns the primes (p, H(a)) over p with their exponents E. The
// residue degree is the degree of H. It returns ok = false when p divides
// the index of a, and then the list says nothing.
func Over(f Poly, p int64) (list []Factor, ok bool) {
    list = Factorize(f, p)
    prod := Poly{1}
    for _, c := range list {
        for range c.E {
            prod = prod.Mul(c.H) // with integer coefficients
        }
    }
    u := f.Sub(prod)
    for i := range u {
        u[i] /= p // exact
    }
    for _, c := range list {
        if _, r := u.DivMod(c.H, p); c.E > 1 && len(r) == 0 {
            return nil, false
        }
    }
    return list, true
}
```
:::

函数`Factorize`依次除以次数为$1, 2, \dots$的首一多项式，对于较小的$p$和较小的次数而言，这种方法足够快速。当$p$较大时，则使用$x$对$f(x)$的幂模运算，如A5，@alg:cgal-patterns。

::: check chk:ramk-kummer-dedekind
1. $2, 3, 5, 7, 11$ 中哪些素数在 $\mathbb{Q}(\sqrt{-7})$ 中完全分裂，哪些惰性（inert），哪些分歧（ramified）？
2. 证明 $x^3 - 2 \equiv (x + 4)(x^2 + 7x + 5) \pmod{11}$，并给出 $\mathbb{Q}(\sqrt[3]{2})$中位于 $11$上方的素理想及其范数。
3. $\mathbb{Z}[2i]$在$\mathbb{Z}[i]$中的导子是什么？
:::
