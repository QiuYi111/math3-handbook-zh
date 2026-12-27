---
title: 自同构能把素元移动多远？
---

设$\zeta$是阶为$8$的单位根，且$L = \mathbb{Q}_2(\zeta)$。由@thm:lunr-cyclotomic，这个域在$\mathbb{Q}_2$上是次数为$4$的完全分歧扩张，且$\Pi = \zeta - 1$是素元。我们使用赋值$v_L$，满足$v_L(\Pi) = 1$。所以$v_L(2) = 4$。

伽罗瓦群有四个元素 $\sigma_1, \sigma_3, \sigma_5, \sigma_7$，具有 $\sigma_a(\zeta) = \zeta^a$。$\sigma_a$将 $\Pi$移动多远？我们有
$$ \sigma_a(\Pi) - \Pi = \zeta^a - \zeta = \zeta(\zeta^{a - 1} - 1) . $$ {#eq:lrmg-opening}
对于$a = 3$这是$\zeta(\zeta^2 - 1)$。数$i = \zeta^2$满足$(i - 1)^2 = -2i$，所以$v_L(i - 1) = 2$。对于$a = 7$我们得到$\zeta(\zeta^6 - 1)$，而$\zeta^6 = -i$给出相同的估值$2$。对于$a = 5$我们有$\zeta^4 = -1$，所以差值是$-2\zeta$，其估值为$4$。

所以$\sigma_5$比$\sigma_3$和$\sigma_7$更接近单位元。@fig:lrmg-opening显示了$\zeta$的四个共轭作为一棵树的端点。

::: figure fig:lrmg-opening {fig=t5-lrmg-opening width=0.95}
$x^4 + 1$在$\mathbb{Q}_2(\zeta_8)$中的四个根。两根在它们差的赋值$v_L$水平上分离。每对根在$\{\zeta, \zeta^5\}$和$\{\zeta^3, \zeta^7\}$中分别于水平$4$上分离，两对根在水平$2$上分离。所有四个根属于类$1$，因为它们在模$\Pi$下相等。
:::

这些数对其他元素的$\sigma_a$说了什么？每个$y \in \mathcal{O}_L$是$\Pi$上的一个多项式，系数在$\mathbb{Z}_2$中。因此$\sigma_a(y) - y$能被$\sigma_a(\Pi) - \Pi$整除。故$\sigma_3$和$\sigma_7$在环$\mathcal{O}_L/\Pi^2$上是恒等映射，而在$\mathcal{O}_L/\Pi^3$上不是。自同构$\sigma_5$在$\mathcal{O}_L/\Pi^4$上是恒等映射，而在$\mathcal{O}_L/\Pi^5$上不是。

与一个 tame 扩张相比。对于 $L = \mathbb{Q}_3(\sqrt3)$ 和 $\Pi = \sqrt3$，自同构将 $\Pi$ 映射到 $-\Pi$。差值 $-2\Pi$ 具有估值 $1$，因此 $\sigma$ 在 $\mathcal{O}_L/\Pi^2$ 上不是恒等映射。一个无挠扩张更远地偏离这种情况：弗罗贝尼乌斯自同构会移动残差域中的元素。

所以群 $G = \operatorname{Gal}(L/K)$具有一系列子群。第一个子群包含在残差域上平凡的自同构，下一个子群包含在模 $\Pi^2$下平凡的自同构，依此类推。链越往后变为平凡，分岔就越深。本章研究这一系列子群。四个问题引导我们前行。

1. 链的商群是什么？答案表明$G$是可解群（@sec:lrmg-quotients）。
2. 链在域$M$与$K \subseteq M \subseteq L$下的行为如何？子群$\operatorname{Gal}(L/M)$的情况很简单。对于商群，数值必须改变（@sec:lrmg-herbrand）。
3. 链对从$L$到$K$（@sec:lrmg-norm-index）的范数说了什么？
4. 如何从一个多项式（@sec:lrmg-computing）中找出链？

这个群本身可以隐藏差异。域$\mathbb{Q}_2(\sqrt5, \sqrt3)$具有与$\mathbb{Q}_2(\zeta_8)$相同的群$\mathbb{Z}/2 \times \mathbb{Z}/2$。但它的链并不相同，因为它包含无分歧域$\mathbb{Q}_2(\sqrt5)$。

::: check chk:lrmg-opening
1. 计算 $v_L(\sigma(\Pi) - \Pi)$ 对于 $L = \mathbb{Q}_2(\sqrt2)$、$\Pi = \sqrt2$ 和自同构 $\sigma \neq 1$ 的值。
2. 设 $L = \mathbb{Q}_2(\zeta_8)$。求 $v_L(\sigma_a(\Pi) - \Pi)$ 对于 $a = 3, 5, 7$ 的和，并与 $v_L(g'(\Pi))$ 对于 $\Pi$ 的最小多项式 $g(x)$ 进行比较。
3. $\sigma_3\sigma_7$比$\sigma_3$更接近单位元吗？
:::
