---
title: 代数元与超越元
---

数$\sqrt[3]{2}$是$x^3 - 2$的根，域$\mathbb{Q}(\sqrt[3]{2})$有由三个元素组成的基$1, \sqrt[3]{2}, \sqrt[3]{4}$。数$\pi$不是任何非零有理多项式的根，且$\mathbb{Q}(\pi)$的次数为无穷。本节说明，只有这两种情形，并且在第一种情形下，一个多项式决定整个域。

## 代入映射

设$L/K$为一个扩张，且$\alpha \in L$。代入映射
$$ \operatorname{ev}_\alpha \colon K[x] \to L, \qquad f \mapsto f(\alpha), $$
是一个环同态，它的像是@sec:fext-adjoin的环$K[\alpha]$。它的核是在$\alpha$处取值为零的多项式构成的理想。环$K[x]$是主理想整环（A4，@cor:ufd-polynomial-field），所以这个核是$(0)$，或者是$(m)$，其中$m$是次数至少为 1 的多项式，并且可以取为首一多项式。@fig:fext-evaluation展示了这个映射。

::: figure fig:fext-evaluation {fig=a5-fext-evaluation width=0.9}
代入映射$f \mapsto f(\alpha)$，从$K[x]$到$L$，其中$\alpha$是代数元。在$\alpha$处取值为零的多项式构成理想$(m)$，在左图中用阴影标出。每个类$f + (m)$对应右图中像空间$K(\alpha)$里的一个元素，所以$K[x]/(m) \cong K(\alpha)$。
:::

::: definition def:fext-algebraic (代数元与超越元)
设$L/K$为一个扩张，且$\alpha \in L$。当存在非零的$f \in K[x]$使得$f(\alpha) = 0$时，称$\alpha$在$K$上是**代数的**；否则称它在$K$上是**超越的**。
:::

::: lean def:fext-algebraic
:::

::: definition def:fext-minimal-polynomial (一个元素的最小多项式)
设$\alpha$在$K$上是代数的。元素$\alpha$在$K$上的**最小多项式**是生成$\operatorname{ev}_\alpha$的核的首一多项式$m_\alpha$。当需要指明域时，我们写作$m_{\alpha, K}$。代数元$\alpha$在$K$上的**次数**为$\deg m_\alpha$。
:::

::: lean def:fext-minimal-polynomial
:::

所以$m_\alpha(\alpha) = 0$，并且每个满足$f(\alpha) = 0$的$f \in K[x]$都是$m_\alpha$的倍数。“代数”和“超越”总是相对于某个域而言。在$\mathbb{Q}$上代数的复数，就是校本卷中所说的代数数。每个$\alpha \in K$在$K$上都是代数的，且$m_\alpha = x - \alpha$；而$\pi$在$\mathbb{R}$上是代数的，尽管它在$\mathbb{Q}$上是超越的。

::: proposition prop:fext-minpoly-unique (识别最小多项式)
设$\alpha$关于$K$是代数的。

1. $m_\alpha$在$K$上不可约。
2. 如果$f \in K[x]$是首一且不可约的，且$f(\alpha) = 0$，则$f = m_\alpha$。
3. $m_\alpha$是具有$\alpha$为根的首一多项式，且次数最低。
:::

::: proof
1. 假设$m_\alpha = gh$，其中$g$，并且$h$都是次数较低的多项式。则在域$L$中有$g(\alpha)h(\alpha) = 0$，所以$g(\alpha) = 0$或$h(\alpha) = 0$。于是$m_\alpha$整除$g$或$h$，而二者次数较低且非零。这是不可能的。
2. $f$在核中，所以$m_\alpha$整除$f$。由于$f$不可约且$m_\alpha$不是常数，因此$f = c\,m_\alpha$，其中$c \in K$；又因为两者都是首一的，所以$c = 1$。
3. 每一个非零多项式，若具有根$\alpha$，则是$m_\alpha$的倍数，因此其次数至少为$\deg m_\alpha$。
:::

::: lean prop:fext-minpoly-unique
:::

第二部分是求最小多项式的常用方法：猜一个以$\alpha$为根的首一多项式，再证明它不可约。

::: example ex:fext-cbrt2-degree (2 的立方根)
由艾森斯坦判别法（取$p = 2$，见 A4，@thm:irrt-eisenstein），多项式$x^3 - 2$在$\mathbb{Q}$上不可约。它是首一的，并且以$\sqrt[3]{2}$为根，所以它是$\sqrt[3]{2}$在$\mathbb{Q}$上的最小多项式，且$\sqrt[3]{2}$的次数为 3。同样地，对每个$n \geq 1$，$x^n - 2$都不可约，所以$\sqrt[n]{2}$在$\mathbb{Q}$上的次数为$n$。
:::

::: example ex:fext-minpoly-examples (更多的最小多项式)
1. $i$在$\mathbb{Q}$上的最小多项式是$x^2 + 1$，在$\mathbb{C}$上是$x - i$。同一个元素在不同的域上，最小多项式可以不同。
2. $\omega = e^{2\pi i/3}$在$\mathbb{Q}$上的最小多项式是$x^2 + x + 1$：$\omega$是它的根，而它没有有理根。它的次数是2，所以不可约。
3. $\sqrt 2 + \sqrt 3$在$\mathbb{Q}$上的最小多项式是$x^4 - 10x^2 + 1$。对$\theta - \sqrt 2 = \sqrt 3$两边平方，得$\theta^2 - 2\sqrt 2\theta - 1 = 0$；再对$\theta^2 - 1 = 2\sqrt 2\theta$两边平方，得$\theta^4 - 10\theta^2 + 1 = 0$。@exr:fext-sqrt23-minpoly证明了该多项式不可约。
4. $x$在$\mathbb{F}_4$中的$\alpha$类，其关于$\mathbb{F}_2$的最小多项式是$x^2 + x + 1$。
:::

## K(α) 的结构

::: theorem thm:fext-simple-structure (简单代数扩张的结构)
设$L/K$是扩张，$\alpha \in L$在$K$上是代数元，最小多项式为$m$，次数为$n$。则：

1. $K[\alpha] = K(\alpha)$;
2. 映射$K[x]/(m) \to K(\alpha)$，$f + (m) \mapsto f(\alpha)$，是域的同构；
3. 元素$1, \alpha, \dots, \alpha^{n-1}$是$K(\alpha)$在$K$上的一组基。
:::

::: proof
映射 $\operatorname{ev}_\alpha$ 的核是 $(m)$，像为 $K[\alpha]$。由环的同态基本定理（A4，@thm:rquo-first-isomorphism），它给出一个同构 $K[x]/(m) \to K[\alpha]$。多项式 $m$ 由 @prop:fext-minpoly-unique 不可约，因此 $K[x]/(m)$ 是一个域（A4，@prop:rquo-irreducible-maximal）。所以 $K[\alpha]$ 是一个域。它包含 $K$ 和 $\alpha$，且包含 $K$ 和 $\alpha$ 的每一个子域，因此 $K[\alpha] = K(\alpha)$。这证明了第1和第2部分。第3部分由 $K[x]/(m)$ 的基 $1, x, \dots, x^{n-1}$（A4，@thm:rquo-adjoin-root）得出，该同构将其映射到 $1, \alpha, \dots, \alpha^{n-1}$。
:::

::: lean thm:fext-simple-structure
:::

::: theorem thm:fext-degree-minpoly (K(α) 的次数)
设$L/K$为扩张，且$\alpha \in L$。

1. 如果$\alpha$是$K$上的代数元，则$[K(\alpha) : K] = \deg m_\alpha$。
2. $\alpha$在$K$上是代数元，当且仅当$[K(\alpha) : K]$有限。
:::

::: proof
1. 这是@thm:fext-simple-structure的第三部分。
2. 如果$\alpha$是代数元，由第1部分可知，次数有限。如果$[K(\alpha) : K] = n$有限，则这$n + 1$个元素$1, \alpha, \dots, \alpha^n$在$K$上线性相关。一个满足$c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$、且某个$c_i \neq 0$的线性关系，就是一个以$\alpha$为根的非零多项式。
:::

::: lean thm:fext-degree-minpoly
:::

元素$\alpha$的次数与扩张$K(\alpha)/K$的次数相同。该定理还说明，同一个不可约多项式的两个根生成的域是同构的。例如$\mathbb{Q}(\sqrt[3]{2})$和$\mathbb{Q}(\omega\sqrt[3]{2})$都同构于$\mathbb{Q}[x]/(x^3 - 2)$，尽管前者位于$\mathbb{R}$中，后者不在其中。第二章研究这些同构。

## 超越元

::: proposition prop:fext-transcendental (添加一个超越元)
设$t \in L$在$K$上是超越的。则$K[t] \cong K[x]$，且映射$f(x)/g(x) \mapsto f(t)/g(t)$给出同构$K(t)$≅$K(x)$（有理函数域）。特别地，$[K(t) : K] = \infty$。
:::

::: proof
$\operatorname{ev}_t$的核是$(0)$，所以$\operatorname{ev}_t$是从$K[x]$到$K[t]$的同构。当$g \neq 0$时，我们有$g(t) \neq 0$，所以可以用$f/g \mapsto f(t)/g(t)$在$K(x)$上定义映射。它是良定义的：若$f/g = f'/g'$，则$fg' = f'g$，所以$f(t)g'(t) = f'(t)g(t)$。它是域同态，所以由@prop:fext-hom-injective可知它是单射。由@prop:fext-adjoin-quotients可知，它的像是$K(t)$。
:::

::: lean prop:fext-transcendental
:::

埃尔米特于1873年证明了$e$在$\mathbb{Q}$上是超越数[@hermite1873]，林德曼于1882年对$\pi$作出了相同的证明[@lindemann1882]。他们的证明用到分析方法，超出本章范围。第11章证明了数$\sum_{k \geq 1} 10^{-k!}$是超越数，并且几乎所有实数都是超越数，意思是代数数组成一个可数集。

::: pitfall pit:fext-root-not-minpoly (以它为根的多项式不一定是最小多项式)
数$\alpha = 1 + i$是首一多项式$x^4 + 4$的根，但$\alpha$在$\mathbb{Q}$上的次数是2，不是4。该多项式分解为$x^4 + 4 = (x^2 - 2x + 2)(x^2 + 2x + 2)$，且$m_\alpha = x^2 - 2x + 2$。在把一个多项式称为最小多项式之前，先证明它不可约。
:::

::: check chk:fext-algebraic
1. 求$\sqrt 5$关于$\mathbb{Q}$及关于$\mathbb{Q}(\sqrt 5)$的最小多项式。
2. $\sqrt[5]{3}$在$\mathbb{Q}$上的次数是多少？
3. $\sqrt 2$是否是$\mathbb{Q}(\pi)$上的代数元？$\pi$是否是$\mathbb{Q}(\pi^2)$上的代数元？
4. 给出$\mathbb{Q}(\sqrt[4]{2})$在$\mathbb{Q}$上的一组基。
:::
