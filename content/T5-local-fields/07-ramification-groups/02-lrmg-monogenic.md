---
title: 一个整数的生成元
---

在开头时，只需考察一个元素，因为 $\mathcal{O}_L = \mathbb{Z}_2[\Pi]$。我们现在证明一般情况下只需考察一个元素。

::: theorem thm:lrmg-monogenic (一个生成元) {lean="none: the proof needs the largest unramified subfield and Eisenstein generators, which Mathlib does not have"}
设$K$为完备域，配备离散赋值，设$L/K$为其有限扩张，其残差扩张$\ell/k$为分离的。则存在元素$x \in \mathcal{O}_L$，满足$\mathcal{O}_L = \mathcal{O}_K[x]$。
:::

::: proof
设 $e = e(L/K)$ 和 $f = f(L/K)$。扩张 $\ell/k$ 是有限且可分的，因此 $\ell = k(\alpha)$ 对某个 $\alpha$ 成立。设 $h \in \mathcal{O}_K[X]$ 为次数为 $f$ 的首一多项式，其约化形式 $\bar h(X)$ 是 $\alpha$ 的最小多项式。选取 $a \in \mathcal{O}_L$ 属于类 $\alpha$。则 $\overline{h(a)} = \bar h(\alpha) = 0$，所以 $v_L(h(a)) \geq 1$。

班级中有一个$x$在$\alpha$里，具有$v_L(h(x)) = 1$。若$v_L(h(a)) = 1$，则取$x = a$；否则，令$\Pi$为$L$的单位元，且$x = a + \Pi$。由泰勒公式
$$ h(a + \Pi) \equiv h(a) + h'(a)\Pi \equiv h'(a)\Pi \pmod{\Pi^2} . $$
$h'(a)$类是$\bar h'(\alpha)$，这不是$0$，因为$\alpha$在$k$上可分离。所以$h'(a)$是单位，且$v_L(h(x)) = 1$。

*这个$x$是一个生成元。* 元素$h(x)$是$L$的一个单位化元素，而$x$的幂的$1, \alpha, \dots, \alpha^{f - 1}$类构成$\ell$关于$k$的一组基。根据@thm:lext-ef的第2部分，这些元素
$$ x^ih(x)^j , \qquad 0 \leq i < f , \quad 0 \leq j < e , $$ {#eq:lrmg-basis}
兰兰、本和小金是$\mathcal{O}_L$关于$\mathcal{O}_K$的一组基。它们都位于$\mathcal{O}_K[x]$中。
:::

证明并不需要$L/K$是可分的或伽罗瓦的。在两种纯情形中，我们已经知道生成元：在不裂情形下，是一个单位，其类生成$\ell$（@thm:lunr-unramified）；在完全裂情形下，是任一统一生成元（@thm:lunr-eisenstein）。该定理将它们合并为一个元素。

::: example ex:lrmg-monogenic (一个混合扩张的生成元)
设$K = \mathbb{Q}_3$和$L = \mathbb{Q}_3(i, \sqrt3)$带$i^2 = -1$。这里$e = 2$、$f = 2$和$\ell = \mathbb{F}_9 = \mathbb{F}_3(\alpha)$属于类$\alpha$的$i$。我们取$h(X) = X^2 + 1$。对于$a = i$，有$h(a) = 0$，所以$a$不是生成元：$\mathbb{Z}_3[i]$只是未分岔部分的整数环。我们取$x = i + \sqrt3$。然后
$$ h(x) = (i + \sqrt3)^2 + 1 = 3 + 2i\sqrt3 , \qquad v_L(h(x)) = 1 . $$
所以 $\mathcal{O}_L = \mathbb{Z}_3[i + \sqrt3]$。$x$的最小多项式由 $x^2 - 2 = 2i\sqrt3$得出。它是
$$ (x^2 - 2)^2 + 12 = x^4 - 4x^2 + 16 . $$
模 $3$ 这是 $(x^2 + 1)^2$，即 $\bar h(x)^e$。这总是成立的，因为 $x$ 的所有共轭元素的类都是 $\alpha$ 的共轭。
:::

::: pitfall pit:lrmg-monogenic (一个元素不够使用)
需要两个假设。

*域必须是完备的。* 数域的整数环不一定有幂基。在德迪金的三次域中，每个索引都是偶数，因为$2$完全分解（@prop:ramk-no-power-basis）。在$2$处的三个完满处都没有问题：每个都是$\mathbb{Q}_2$。

*残差扩张必须是可分离的。* 设$k = \mathbb{F}_p(s, t)$含两个变量$s, t$，设$\ell = k(\sqrt[p]s, \sqrt[p]t)$，取$K = k((u))$和$L = \ell((u))$。则$f(L/K) = p^2$。$p$次幂作用于$\ell$中的每个元素均落在$k$中，因此$\ell$中任一元素对$k$的次数不超过$p$。若$\mathcal{O}_L = \mathcal{O}_K[x]$，则$x$的类将在$\ell$上生成$k$。所以不存在这样的$x$。
:::

对于局部域，其剩余域是有限的，且其每一个有限扩张都是可分的。因此，@thm:lrmg-monogenic对局部域的每一个有限扩张成立，也适用于特征$p$的情况。

从现在开始，我们用一个生成元来度量自同构。

::: lemma lem:lrmg-one-element (一个量的度量) {lean="none: the proof is long and is left to a later pass"}
设$L/K$为有限的伽罗瓦扩张，其群为$G$，且设$\mathcal{O}_L = \mathcal{O}_K[x]$。则对$\sigma \in G$和$y \in \mathcal{O}_L$
$$ v_L(\sigma(y) - y) \geq v_L(\sigma(x) - x) . $$ {#eq:lrmg-one-element}
:::

::: proof
设 $y = r(x)$ 与 $r \in \mathcal{O}_K[X]$。则 $\sigma(y) - y = r(\sigma(x)) - r(x)$。对每一项，$\sigma(x) - x$ 整除 $\sigma(x)^j - x^j$ 在 $\mathcal{O}_L$ 中。所以 $\sigma(x) - x$ 整除 $\sigma(y) - y$。
:::

::: check chk:lrmg-monogenic
1. $\mathcal{O}_L = \mathbb{Z}_3[i\sqrt3]$是否为$L$域中的@ex:lrmg-monogenic？它是$\mathbb{Z}_3[i + 3]$吗？
2. 求整数环$\mathbb{Q}_2(\zeta_3, \sqrt2)$ over $\mathbb{Z}_2$的生成元。
3. 设$\ell/k$可分离且$e(L/K) = 1$。证明@thm:lrmg-monogenic的过程中，哪一步是不必要的？
:::
