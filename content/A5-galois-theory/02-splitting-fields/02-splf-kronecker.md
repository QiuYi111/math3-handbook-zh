---
title: 克罗内克的构造
---

在$\mathbb{Q}$上，多项式的根已经存在于$\mathbb{C}$中，只需选出一个子域。在$\mathbb{F}_2$上，或在抽象域$K$上，没有$\mathbb{C}$可找。克罗内克的构造在没有现成根时造出一个根。A4 证明了这一点（@cor:rquo-root-exists）。设$f \in K[x]$的次数至少为1，$p$是$f$的不可约因式。那么$K[x]/(p)$是包含$K$的一个域，$x$的类在其中是$f$的根。它在$K$上的次数是$\deg p \le \deg f$。

要得到所有根，就重复这个构造。添加一个根$\alpha_1$。在$K(\alpha_1)$上，因式定理分出$x - \alpha_1$，商式次数少1。再添加商式的一个根，继续下去。@fig:splf-kronecker显示了这些域构成的链。

::: figure fig:splf-kronecker {fig=a5-splf-kronecker width=0.95}
次数为$n$的多项式$f$的克罗内克构造。每一步都添加$f$剩余部分的一个根。从$K_{i-1}$到$K_i = K_{i-1}(\alpha_i)$的一步，剩余多项式的次数为$n - i + 1$，所以这一步的次数至多为$n - i + 1$。这些次数相乘，至多为$n!$。
:::

::: theorem thm:splf-existence (含全部根的域的存在性)
设$f \in K[x]$的次数为$n \geq 1$。存在扩域$L/K$，使得$f$在$L$上分解为$f = c(x - \alpha_1) \cdots (x - \alpha_n)$和$L = K(\alpha_1, \dots, \alpha_n)$。对每个这样的$L$，都有$[L : K] \le n!$。
:::

::: proof
归纳于 $n$。对于 $n = 1$，$f = c(x - \alpha_1)$ 与 $\alpha_1 \in K$，以及 $L = K$ 成立。设 $n \geq 2$。由 A4，@cor:rquo-root-exists，存在一个扩张 $K_1 = K(\alpha_1)$，使得 $f$ 在其中有一个根 $\alpha_1$，且满足 $[K_1 : K] \le n$。由因式定理，$f = (x - \alpha_1)g$ 是一个以 $g \in K_1[x]$ 为根、次数为 $n - 1$ 的多项式。对 $g$ 在 $K_1$ 上进行归纳，存在一个扩张 $L = K_1(\alpha_2, \dots, \alpha_n)$，使得 $g$ 在其中分解为 $c(x - \alpha_2) \cdots (x - \alpha_n)$。于是 $f$ 在 $L$ 上分裂，且 $L = K(\alpha_1, \dots, \alpha_n)$。

为证明这个上界，设$L = K(\alpha_1, \dots, \alpha_n)$是任意的这样的域，并设$K_i = K(\alpha_1, \dots, \alpha_i)$。在$K_{i-1}$上，多项式$f_i = f/(c(x - \alpha_1) \cdots (x - \alpha_{i-1}))$的次数为$n - i + 1$，且$\alpha_i$是它的根。所以$[K_i : K_{i-1}] = \deg m_{\alpha_i, K_{i-1}} \le n - i + 1$。由塔定律（A2，@thm:fld-tower），
$$ [L : K] = \prod_{i=1}^{n} [K_i : K_{i-1}] \le n(n-1)\cdots 1 = n! . $$
:::

::: lean thm:splf-existence
:::

证明不需要根已经存在的域。每个 $K_i$ 都是关于 $K_{i-1}$ 的多项式环的商环，因此该构造在 $\mathbb{Q}$、$\mathbb{F}_p$ 和 $\mathbb{F}_p(t)$ 上都成立。

::: example ex:splf-kronecker-cbrt2 (Kronecker 的构造法用于 x³ − 2)
在$\mathbb{Q}$上，多项式$x^3 - 2$不可约，因此第一步是$K_1 = \mathbb{Q}[x]/(x^3 - 2)$，次数为3。称$x$在其中的类为$t$。在$K_1$上，
$$ x^3 - 2 = (x - t)(x^2 + tx + t^2) . $$
域$K_1$与$\mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{R}$在$t \mapsto \sqrt[3]{2}$下同构，且@sec:splf-roots证明了该二次多项式在此域中无根。因此它在$K_1$上不可约，且$K_2 = K_1[x]/(x^2 + tx + t^2)$在$K_1$上的次数为2。在$K_2$中，该二次多项式分解，故$K_3 = K_2$。次数为$3 \cdot 2 \cdot 1 = 6 = 3!$，且定理的上界被达到。
:::

::: example ex:splf-kronecker-f2 (Kronecker 在 𝔽₂ 上的构造)
在$\mathbb{F}_2$上，多项式$x^2 + x + 1$不可约。第一步得到$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$，其中$x$的类为$\alpha$。于是$x^2 + x + 1 = (x - \alpha)(x - \alpha - 1)$，所以第二步的次数为1，且$[L : \mathbb{F}_2] = 2 = 2!$。对于$x^3 + x + 1$在$\mathbb{F}_2$上，第一步次数为3，第二步次数为1：若$\beta$是一个根，则$\beta^2$和$\beta^4 = \beta^2 + \beta$也是根。所以上界$3! = 6$远远没有达到。第5章解释了原因：在有限域上，一个根总是给出其他所有的根。
:::

::: pitfall pit:splf-factor-first (附上一个不可约因式的根)
环$K[x]/(f)$只有当$f$是不可约的时才是域。对于$f = (x^2 - 2)(x^2 - 3)$，环$\mathbb{Q}[x]/(f)$有零因子：$x^2 - 2$和$x^2 - 3$的类是非零的，但它们的乘积为零。克罗内克的构造首先选取$f$的一个不可约因式$p$，然后形成$K[x]/(p)$。
:::

::: check chk:splf-kronecker
1. 利用$(a + b)^2 = a^2 + b^2$，验证：只要$\beta$是$x^3 + x + 1$在$\mathbb{F}_2$上的根，$\beta^2$也是。
2. 在$\mathbb{Q}$上，对$f = (x^2 - 2)(x^3 - 2)$作 Kronecker 构造，第一步的次数$[K_1 : K]$可能是多少？
3. 构造一个$\mathbb{Q}$上的四次多项式，使它的构造中每一步的次数都是1。
:::
