---
title: 完美域
---

在$\mathbb{F}_p(t)$上，不可约多项式可能有重根。这种情形从不发生的域，就是伽罗瓦理论无需可分性条件即可运用的域。

::: definition def:sepn-perfect (完美域)
一个域$K$称为**完美域**，当其中每一个不可约多项式在$K[x]$中都是分离的。
:::

::: lean def:sepn-perfect
:::

由@thm:sepn-char-zero可知，每个特征0的域都是完美域。在特征$p$下，@ex:sepn-xp-t从一个没有$p$次根的元素$t$构造了一个不可分离多项式。这是它唯一可能失败的方式。

::: theorem thm:sepn-perfect-fields (哪些域是完美的)
1. 每一个特征为0的域都是完美的。
2. 特征为$p > 0$的域$K$是完美域，当且仅当$K$的 Frobenius 映射$\operatorname{Fr}(a) = a^p$是满射，也就是$K$的每个元素都是$p$次幂。
3. 每一个有限域都是完美的。
:::

::: proof
1. 这是@thm:sepn-char-zero的第二部分。

2. 假设$\operatorname{Fr}$是满射，并设$f \in K[x]$不可约且不可分离。由@prop:sepn-inseparable-form得$f = \sum_k b_kx^{kp}$。选取$c_k \in K$使$c_k^p = b_k$。$K[x]$的$p$次幂映射是环同态（@prop:idom-frobenius-hom），所以
$$ f = \sum_k c_k^p(x^k)^p = \Bigl(\sum_k c_kx^k\Bigr)^p . $$
那么$f$是一个$p$次幂，其中$p \geq 2$，因此它不可约，矛盾。所以$K$是完美域。

接下来假设某个$a \in K$不是$p$次幂。在@ex:sepn-xp-t的论证中，把$a$放在$t$的位置，可说明$x^p - a$不可约。若存在一个次数为$k$、满足$1 \leq k \leq p - 1$的首一因式，它就会使$x^p - a$的一个根$\beta$落在$K$中，从而$a = \beta^p$。由于$x^p - a$的导数为0，它不可分离，所以$K$不是完美域。

3. 有限域具有素数特征 $p$。由 @prop:idom-frobenius-hom，第3部分可知，其弗罗贝尼乌斯映射是满射，第2部分适用。
:::

::: lean thm:sepn-perfect-fields
:::

所以$\mathbb{F}_p$、$\mathbb{F}_4$、$\mathbb{F}_9$以及每一个有限域都是完美的，而$\mathbb{F}_p(t)$不是，因为$t$没有$p$次方根。A4 从另一侧也得到了同样的事实，在@pit:idom-frobenius-not-onto中：$\mathbb{F}_p(t)$的弗罗贝尼乌斯映射遗漏了$t$。

::: example ex:sepn-f3-cubic (有限域上的三次多项式)
在$\mathbb{F}_3$上，多项式$f = x^3 - x + 1$的导数是$3x^2 - 1 = -1$。所以无论$f$是否不可约，它都可分离。事实上，因为$f(0) = f(1) = f(2) = 1$，它在$\mathbb{F}_3$中没有根，所以它不可约。由@thm:sepn-perfect-fields可知，无需计算$f'$就能知道它的根互不相同。
:::

## 扩张塔中的可分性

设$K \subseteq E \subseteq L$为$L/K$的代数元素。从$K$到$E$的过渡只能使一个元素变得可分离。

::: proposition prop:sepn-tower (扩张塔中的可分性)
设$K \subseteq E \subseteq L$是域，且$L/K$是代数扩张。

1. 如果$\alpha \in L$关于$K$可分离，那么$\alpha$关于$E$可分离。
2. 如果$L/K$是可分离的，则$L/E$和$E/K$都是可分离的。
:::

::: proof
1. 最小多项式$m_{\alpha, K}$属于$E[x]$，且以$\alpha$为根，因此$m_{\alpha, E}$整除它。在$m_{\alpha, K}$的一个分裂域中，$m_{\alpha, E}$的根是$m_{\alpha, K}$的根的一部分。具有互异根的多项式的因式也具有互异根。

2. $L$中的每一个元素对$K$可分离，因此也对$E$可分离（由第1部分）。$E$中的每一个元素位于$L$中，因此它对$K$可分离。
:::

::: lean prop:sepn-tower
:::

逆命题也成立：如果$L/E$和$E/K$可分离，那么$L/K$也可分离。第1部分不能证明这一点，因为$L$中某元素在$K$上的最小多项式，比它在$E$上的最小多项式次数更高。@cor:sepn-separable-tower在@sec:sepn-embeddings中通过计数嵌入证明了这一点。

::: pitfall pit:sepn-perfect-not-all (完美是基域的一个性质)
那$\mathbb{F}_p(t)$不是完美的，并不意味着它的每一个扩张都是不可分离的。对于奇数$p$的扩张$\mathbb{F}_p(t)(\sqrt{t})$是可分离的，因为$x^2 - t$的导数为$2x$，且与之互素。可分离性是每个元素的性质，只有完美域能保证所有代数扩张都具有可分离性。
:::

::: check chk:sepn-perfect
1. $\mathbb{F}_2(t^2)$是完美域吗？找出一个它上的不可约不可分多项式。
2. 证明$x^{p^n} - x$在$\mathbb{F}_p$上可分离，$x^4 + x + 1$在$\mathbb{F}_2$上可分离。
3. 设 $\alpha = \sqrt[3]{2}$ 和 $E = \mathbb{Q}(\sqrt[3]{2})$。比较 $m_{\alpha, \mathbb{Q}}$ 和 $m_{\alpha, E}$。
:::
