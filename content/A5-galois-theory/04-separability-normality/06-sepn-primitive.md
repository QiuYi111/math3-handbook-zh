---
title: 本原元定理
---

第一章指出$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$（@prop:fext-sqrt2-sqrt3）。由两个元素生成的域，原来可以由一个元素生成。本节说明，对有限可分离扩张，这总是成立。单扩张最便于处理，因为$K(\gamma) \cong K[x]/(m_\gamma)$（@thm:fext-simple-structure）。

设$L/K$是扩张。满足$L = K(\gamma)$的元素$\gamma \in L$称为$L/K$的**本原元**。

## 定理

::: theorem thm:sepn-primitive-element (本原元定理)
每个有限可分离扩张$L/K$都有本原元。更精确地说，设$L = K(\alpha, \beta)$有限，$\beta$在$K$上可分离，且$K$无限。则除有限多个$c \in K$以外，都有$L = K(\alpha + c\beta)$。
:::

::: lean thm:sepn-primitive-element
:::

这就是**本原元定理**。第二部分只要求$\beta$可分离；$\alpha$可以是任何代数元。

::: proof
设$K$有限。则$L$有限，由 A3、@prop:fab-field-cyclic，其非零元素群$L^\times$是循环群。取$L^\times$的生成元$\gamma$，则$L = K(\gamma)$，因为$L$的每个非零元素都是$\gamma$的幂。

设$K$无限，$L = K(\alpha, \beta)$，其中$\beta$可分离。设$f = m_\alpha$，$g = m_\beta$定义在$K$上，并设$M$是$L$的扩张，使$f$和$g$在其上分裂。设$\alpha = \alpha_1, \dots, \alpha_r$是$f$在$M$中的根，$\beta = \beta_1, \dots, \beta_s$是$g$的根。由于$g$可分离，它们互不相同。对$j \neq 1$和每个$i$，方程$\alpha_i + c\beta_j = \alpha + c\beta$至多有一个解$c$，即
$$ c = \frac{\alpha_i - \alpha}{\beta - \beta_j} . $$
所以至多有$r(s - 1)$个坏元素$c \in K$。由于$K$无限，可以选取$c \in K$避开所有这些元素。

令$\gamma = \alpha + c\beta$，$E = K(\gamma)$，所以$E \subseteq L$。多项式$h(x) = f(\gamma - cx)$的系数在$E$中。它有根$\beta$，因为$h(\beta) = f(\alpha) = 0$。对$j \neq 1$，由$c$的选取，$\gamma - c\beta_j$不是任何一个$\alpha_i$，所以$h(\beta_j) \neq 0$。因此$\beta$是$h$和$g$在$M$中的唯一公共根。由于$g$有互异根，在$M[x]$中$\gcd(h, g) = x - \beta$。

$h$和$g$都在$E[x]$中，由@thm:sepn-multiple-root的第2部分，它们在$E[x]$和$M[x]$中的最大公因式相同。所以$x - \beta \in E[x]$，且$\beta \in E$。于是$\alpha = \gamma - c\beta \in E$，且$L = K(\alpha, \beta) \subseteq E$。因此$L = K(\gamma)$。

最后设$L/K$有限且可分离，$K$无限。写成$L = K(\alpha_1, \dots, \alpha_n)$，其中每个$\alpha_i$都可分离。使用第2部分$n - 1$次，得$K(\alpha_1, \alpha_2) = K(\gamma_2)$，再得$K(\gamma_2, \alpha_3) = K(\gamma_3)$，依此类推，最后得$L = K(\gamma_n)$。
:::

这个证明是构造性的。$c$的坏值就是使两个数$\alpha_i + c\beta_j$相等的值。@fig:sepn-primitive把$\sqrt 2$和$\sqrt 3$的这些数画成$c$中的直线。

::: figure fig:sepn-primitive {fig=a5-sepn-primitive width=0.95}
四个值$\pm\sqrt 2 \pm c\sqrt 3$画成$c$中的直线，垂直高度作了压缩。对应$\sqrt 3$同号的直线互相平行。它们交于$c = 0$和$c = \pm\sqrt{2/3} \approx \pm 0.816$。在$c = 1$处四个值互不相同，所以$\sqrt 2 + \sqrt 3$有四个共轭元，次数为4。
:::

::: example ex:sepn-sqrt23-primitive (Q(√2, √3) 的本原元)
设 $\alpha = \sqrt 2$ 和 $\beta = \sqrt 3$。坏值满足 $\alpha_i + c\beta_j = \sqrt 2 + c\sqrt 3$ 且 $\beta_j = -\sqrt 3$。它们是 $c = 0$，对应 $\alpha_i = \sqrt 2$，以及 $c = -\sqrt 2/\sqrt 3$，对应 $\alpha_i = -\sqrt 2$。后者是无理数。因此每一个非零 $c \in \mathbb{Q}$ 都成立，且 $\gamma = \sqrt 2 + \sqrt 3$ 是一个本原元。它的最小多项式是 $x^4 - 10x^2 + 1$（@ex:fext-minpoly-sqrt23）。

这个证明也告诉我们如何从$\gamma$恢复$\sqrt 2$和$\sqrt 3$。这里$\gamma^3 = 11\sqrt 2 + 9\sqrt 3$，所以
$$ \sqrt 2 = \tfrac12(\gamma^3 - 9\gamma) , \qquad \sqrt 3 = \tfrac12(11\gamma - \gamma^3) . $$
:::

一个本原元能看见每一个中间域。如果$K \subseteq E \subseteq K(\gamma)$，则最小多项式$m_{\gamma, E}$整除$m_{\gamma, K}$，而@exr:sepn-artin表明$E$是由其系数在$K$上生成的。@fig:sepn-primitive-lattice用这种方式标记了$\mathbb{Q}(\sqrt 2, \sqrt 3)$的中间域格。由于$m_{\gamma, K}$只有有限多个首一因式，简单扩张只有有限多个中间域。

::: figure fig:sepn-primitive-lattice {fig=a5-sepn-primitive-lattice width=0.95}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$的中间域，每个域都标有$\gamma = \sqrt 2 + \sqrt 3$在该域上的最小多项式。每个多项式在$L$上整除$x^4 - 10x^2 + 1$，且其系数生成该域：$\sqrt 2$对应$x^2 - 2\sqrt 2x - 1$，$\sqrt 3$对应$x^2 - 2\sqrt 3x + 1$，$\sqrt 6$对应$x^2 - (5 + 2\sqrt 6)$。
:::

::: example ex:sepn-cbrt2-omega-primitive (Q(∛2, ω) 的本原元)
设$\theta = \sqrt[3]{2}$和$L = \mathbb{Q}(\theta, \omega)$，次数为6。尝试$\gamma = \theta + \omega$，取$c = 1$。$L$（@prop:splf-cbrt2-s3）的六个自同构将$\gamma$映射到$\omega^a\theta + \omega^b$，其中$a \in \{0, 1, 2\}$且$b \in \{1, 2\}$。这六个值互不相同。若$\omega^a\theta + \omega^b = \omega^{a'}\theta + \omega^{b'}$且$a \neq a'$，则$\theta \in \mathbb{Q}(\omega)$，这不可能，因为$3 \nmid 2$。所以$a = a'$，进而$b = b'$。每个值都是$m_\gamma$（@prop:splf-roots-permuted）的根，因此$m_\gamma$的次数为6，且$L = \mathbb{Q}(\gamma)$。

要找$m_\gamma$，注意$(\gamma - \omega)^3 = 2$。将$(x - \omega)^3 - 2$乘以其共轭$(x - \omega^2)^3 - 2$。利用$(x - \omega)(x - \omega^2) = x^2 + x + 1$和$(x - \omega)^3 + (x - \omega^2)^3 = 2x^3 + 3x^2 - 3x - 2$，我们得到
$$ m_\gamma = (x^2 + x + 1)^3 - 2(2x^3 + 3x^2 - 3x - 2) + 4 = x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9 . $$
:::

## 寻找 c

在$\mathbb{Q}$上，这个证明给出一个搜索办法：尝试$c = 1, 2, 3, \dots$，当$\alpha + c\beta$的次数为$[L : \mathbb{Q}]$时停止。这个程序利用第一章中的`numfield`，由$\gamma$的幂之间第一个线性相关关系计算出最小多项式。

::: algorithm alg:sepn-primitive-search (寻找本原元)
1. 对于$c = 1, 2, \dots$：
2. | $\gamma \gets \alpha + c\beta$ 在 $\mathbb{Q}[x, y]/(f(x), g(y))$
3. | $m \gets$ $\gamma$的最小多项式
4. | 若 $\deg m = \deg f \cdot \deg g$: 返回 $c$ 和 $m$
:::

```go file=examples/A5/separable/separable.go region=primitive
m, n, err := SumMinPoly(f, g, c)
if err != nil {
    return 0, nil, err
}
if m.Degree() == n { // [Q(gamma) : Q] = [Q(alpha, beta) : Q]
    return c, m, nil
}
```

该算法假设$[L : \mathbb{Q}] = \deg f \cdot \deg g$，这在次数互素时成立，本节的例子也满足。对于$\sqrt 2$和$\sqrt 3$，以及对于$\sqrt[3]{2}$和$\omega$，它在$c = 1$处停止，所得多项式如上所示。理论表明，至多有$r(s - 1)$个$c$的取值会失败，因此搜索最多尝试$r(s - 1) + 1$次就会结束。

## 不满足可分性时

该定理对不可分扩张不成立。最小的例子需要两个变量。

::: proposition prop:sepn-no-primitive (一个没有原始元的扩张) {lean="none: the statement is about the field of rational functions in two variables over F_p, and the degree computation in Lean is long and left to a later pass"}
设$L = \mathbb{F}_p(s, t)$是$\mathbb{F}_p$上两个变量的有理函数域，且$K = \mathbb{F}_p(s^p, t^p)$。则$[L : K] = p^2$，且对每一个$\gamma \in L$都有$L \neq K(\gamma)$。
:::

::: proof
每一个$\gamma \in L$都有$\gamma^p \in K$。事实上，$\gamma = a/b$，其中$a, b \in \mathbb{F}_p[s, t]$，且$\gamma^p = a^p/b^p$。$p$次幂映射是环同态（@prop:idom-frobenius-hom），并且保持$\mathbb{F}_p$不变。所以$a^p$和$b^p$是$s^p$和$t^p$的多项式。因此$\gamma$是$x^p - \gamma^p \in K[x]$的根，且$[K(\gamma) : K] \leq p$。

接下来，$[L : K] = p^2$。域$L = K(s, t)$作为$K$上的向量空间由$p^2$个单项式$s^it^j$张成，其中$0 \leq i, j < p$，因为$s^p, t^p \in K$。这些单项式线性无关。假设$\sum c_{ij}s^it^j = 0$，其中$c_{ij} \in K$不全为零。两边同乘一个公分母，可以取每个$c_{ij} \in \mathbb{F}_p[s^p, t^p]$。在$c_{ij}s^it^j$中的每个单项式$s^at^b$，模$p$都有$a \equiv i$和$b \equiv j$。因此不同$(i, j)$对应的项无法相互抵消，于是每个$c_{ij}s^it^j$都为零，矛盾。

所以每一个$K(\gamma)$的次数最多为$p < p^2 = [L : K]$，且没有$\gamma$是原始元。
:::

这里$s$是$x^p - s^p = (x - s)^p$的根，所以$L/K$不可分，定理不适用。斯坦因茨证明：有限扩张有本原元，当且仅当它只有有限多个中间域（@exr:sepn-steinitz）。该命题的扩张有无穷多个中间域，即域$K(s + ct)$，其中$c \in K$（@exr:sepn-infinitely-many）。Mathlib 将该定理表述为`Field.exists_primitive_element`。

::: check chk:sepn-primitive
1. 对于$\alpha = \sqrt 2$和$\beta = \sqrt 5$，哪些$c \in \mathbb{Q}$不能使$\alpha + c\beta$成为本原元？
2. 通过计算$\gamma^3$（其中$\gamma = \sqrt 2 + \sqrt 3$）来证明$\sqrt 2 \in \mathbb{Q}(\sqrt 2 + \sqrt 3)$。
3. 在@prop:sepn-no-primitive中以$p = 2$为基域，$s + t$关于$K$的最小多项式是什么？
:::
