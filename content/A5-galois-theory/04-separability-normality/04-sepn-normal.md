---
title: 正规扩张
---

域$\mathbb{Q}(\sqrt[3]{2})$位于$\mathbb{R}$中。它包含$x^3 - 2$的一个根，却缺少另外两个非实根。自同构必须把$\sqrt[3]{2}$映为域中$x^3 - 2$的一个根，所以只有一个选择，$\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q})$是平凡的（@ex:splf-cbrt2-trivial）。正规扩张就是不会出现这种情况的扩张。

::: definition def:sepn-normal (正常扩张)
代数扩张$L/K$称为**正规扩张**，若$K[x]$中每个在$L$里有根的不可约多项式，都在$L$上完全分裂。
:::

::: lean def:sepn-normal
:::

换句话说，对每个元素$\alpha \in L$，域$L$包含$m_\alpha$的所有根。@fig:sepn-normal展示了2的立方根相对于两个域的情况。

::: figure fig:sepn-normal {fig=a5-sepn-normal width=0.95}
$x^3 - 2$的三个根$\theta = \sqrt[3]{2}$、$\omega\theta$、$\omega^2\theta$在复平面上的位置。左图：$\mathbb{Q}(\sqrt[3]{2})$位于实轴上，只含$\theta$，所以它在$\mathbb{Q}$上不是正规的。右图：$\mathbb{Q}(\sqrt[3]{2}, \omega)$包含全部三个根。
:::

## 正常意味着分裂域

图的右侧是一个分裂域，这并非偶然。

::: theorem thm:sepn-normal-splitting (正规扩张是分裂域。)
有限扩张$L/K$是正规的，当且仅当$L$是$K$上某个多项式$f \in K[x]$的分裂域。
:::

::: proof
假设$L/K$是正常的。有限扩张由有限个元素生成，即$L = K(\alpha_1, \dots, \alpha_n)$（@prop:fext-finite-generated）。令$f = m_{\alpha_1}\cdots m_{\alpha_n}$。每个$m_{\alpha_i}$在$L$中都有根$\alpha_i$，因此它在$L$上分裂，$f$（@prop:splf-split-factors）也是如此。域$L$是在$K$上由$\alpha_i$生成的，因此它由$f$的根生成。于是$L$是$f$的分裂域。

假设$L$是$f$关于$K$的分裂域。设$g \in K[x]$是不可约多项式，且有根$\beta \in L$。设$M$是$g$关于$L$的分裂域，且设$\beta' \in M$是$g$的任一根。我们证明$\beta' \in L$。

由 @thm:splf-extension 可知，存在一个保持 $K$ 不变并将 $\beta$ 映射到 $\beta'$ 的同构 $\tau \colon K(\beta) \to K(\beta')$。域 $L$ 是 $f$ 关于 $K(\beta)$ 的分裂域，因为它包含 $\beta$ 且由 $f$ 的根生成。同样地，$L(\beta')$ 是 $f$ 关于 $K(\beta')$ 的分裂域。由于 $\tau$ 保持 $f$ 的系数不变，@thm:splf-uniqueness 将 $\tau$ 扩展为同构 $L \to L(\beta')$。因此 $[L : K(\beta)] = [L(\beta') : K(\beta')]$。

兰兰和本关于$K(\beta)$与$K(\beta')$在$K$上的次数均为$\deg g$（@thm:fext-degree-minpoly）。根据塔法则$[L : K] = [L(\beta') : K]$。由于$L \subseteq L(\beta')$，塔法则给出$[L(\beta') : L] = 1$，因此$\beta' \in L$。$g$的每一个根都位于$L$中，且$g$在$L$上分裂。
:::

::: lean thm:sepn-normal-splitting
:::

::: example ex:sepn-normal-examples (正规与非正规)
1. $\mathbb{Q}(\sqrt 2, \sqrt 3)$是$(x^2 - 2)(x^2 - 3)$的分裂域，所以它在$\mathbb{Q}$上正规。
2. $\mathbb{Q}(\sqrt[3]{2}, \omega)$是$x^3 - 2$的分裂域，所以它在$\mathbb{Q}$上正规。
3. $\mathbb{Q}(\sqrt[3]{2})$在$\mathbb{Q}$上不正规：不可约多项式$x^3 - 2$在其中有根$\sqrt[3]{2}$，但在其上不完全分裂。
4. 每个次数为2的扩张$L/K$都是正规的。取$\alpha \in L$不在$K$中。则$L = K(\alpha)$，$m_\alpha = x^2 + bx + c$。它的另一个根是$-b - \alpha$，位于$L$中。所以$L$是$m_\alpha$的分裂域。
5. 有限域$\mathbb{F}_{p^n}$是$x^{p^n} - x$在$\mathbb{F}_p$上的分裂域，如第五章所示，因此它对$\mathbb{F}_p$是正规的。
:::

## 正规扩张的塔

设$K \subseteq E \subseteq L$。若$L/K$正规，则$L/E$正规：$L$是同一个$f$在$E$上的分裂域。但$E/K$不一定正规。在$\mathbb{Q} \subset \mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{Q}(\sqrt[3]{2}, \omega)$中，上层在$\mathbb{Q}$上正规，而中间层不正规。

正规性也不会在塔结构中向上传递。@fig:sepn-not-transitive展示了一个每一层次数均为2的塔，因此根据@ex:sepn-normal-examples的第4部分，每一层都是正规的，但整个结构却不是。

::: example ex:sepn-not-transitive (正规以上的扩张不一定正规)
设$\alpha = \sqrt[4]{2}$为其正实根，考虑$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\alpha)$。由于$\alpha^2 = \sqrt 2$，每一步的次数至多为2。多项式$x^4 - 2$由艾森斯坦判别法在2处不可约，因此$[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$，每一步的次数恰好为2。两步都正规。但$x^4 - 2$的根为$\pm\alpha$和$\pm i\alpha$，而$\mathbb{Q}(\alpha) \subset \mathbb{R}$不包含$i\alpha$。所以$\mathbb{Q}(\alpha)/\mathbb{Q}$不正规。
:::

::: figure fig:sepn-not-transitive {fig=a5-sepn-not-transitive width=0.8}
塔$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$。每一步的次数都是2且正规，但次数为4的扩张不正规。添上$i$得到$\mathbb{Q}(\sqrt[4]{2}, i)$，即$x^4 - 2$的分裂域，次数为8，在$\mathbb{Q}$上正规。
:::

## 正规闭包

一个有限扩张若不是正规的，则可嵌入到一个正规的扩张中，且存在最小的这样的扩张。

::: definition def:sepn-normal-closure (正规闭包)
设$L/K$为有限扩张。扩张$L/K$的一个**正规闭包**是$L$的扩张$M$，使得$M/K$正规，且不存在域$N$满足$L \subseteq N \subsetneq M$且$K$正规。
:::

::: lean def:sepn-normal-closure
:::

为了构造它，写出$L = K(\alpha_1, \dots, \alpha_n)$，并令$M$为$L$上$f = m_{\alpha_1}\cdots m_{\alpha_n}$的分裂域，其中$K$是极小多项式。这些$\alpha_i$是$f$的根中的一部分，因此$M$在$K$上由$f$的根生成。于是$M$是$f$在$K$上的分裂域，并由@thm:sepn-normal-splitting知它是正规的。若$L \subseteq N \subseteq M$且$N/K$是正规的，则每个$m_{\alpha_i}$在$\alpha_i$中都有根$N$，因此它在$N$上分裂。于是$N$包含$f$的每一个根，并且$N = M$.

由@thm:splf-uniqueness可知，$L/K$的两个正规闭包在保持$L$不变的情况下是同构的。对于$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$，其正规闭包为$\mathbb{Q}(\sqrt[3]{2}, \omega)$，次数为6。Mathlib中将正规闭包表示为`IntermediateField.normalClosure`，位于给定的正规扩张内。

::: check chk:sepn-normal
1. $\mathbb{Q}(\sqrt[4]{2}, i)$ 是否在 $\mathbb{Q}(i)$ 上正规？$\mathbb{Q}(i)$ 是否在 $\mathbb{Q}$ 上正规？
2. $\mathbb{Q}(\omega)$在$\mathbb{Q}$上正规吗？其中$\omega = e^{2\pi i/3}$。
3. 求$\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$的正规闭包。
:::
