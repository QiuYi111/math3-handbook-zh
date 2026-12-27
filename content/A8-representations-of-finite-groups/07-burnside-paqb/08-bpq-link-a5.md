---
title: 循环域
---

## 循环域 {#sec:bpq-a5-link link=A5}

本节将本章与A5章节联系起来，其余部分不依赖于此内容。

第七节第四部分特意回避了伽罗瓦理论。有了它，同伴会更清晰。设 $\zeta = e^{2\pi i/n}$。由 A5，@thm:cycl-galois-group，$\mathbb{Q}(\zeta)$关于$\mathbb{Q}$的伽罗瓦群由满足$\sigma_j(\zeta) = \zeta^j$的自同构$\sigma_j$构成，其中$j$与$n$互素。证明依赖于 A5，@thm:cycl-irreducible：循环多项式$\Phi_n$在$\mathbb{Q}$上不可约。

对于$\alpha = c(\zeta)$与$c \in \mathbb{Q}[x]$，其伴随$c(\zeta^j)$是$\sigma_j(\alpha)$。因此它仅依赖于$\alpha$，而不依赖于$c$的选择。然后@lem:bpq-galois-average说明，每个$\sigma_j$所确定的数属于$\mathbb{Q}$。这是整个群的伽罗瓦理论的基本定理。@prop:bpq-primitive-sums的和是$\Phi_n$根的幂和。它们是整数，因为$\Phi_n$具有整数系数（由A5，@thm:cycl-integer-coeffs）。

伽罗瓦理论也简化了@lem:bpq-average。如果$\alpha$是某个首一多项式$f \in \mathbb{Z}[x]$的根，那么每个$\sigma_j(\alpha)$也是该根，因为$\sigma_j$保持$f$的系数不变。因此，只要一个伴矩阵是代数整数，其余所有伴矩阵也都是代数整数。@thm:bpq-class-lemma的证明只需依赖$\alpha = \chi(g)/\chi(1)$，而无需涉及$g^j$的类。多项式$P(x) = \prod_j(x - \sigma_j(\alpha))$是乘法作用于$\alpha$在$\mathbb{Q}(\zeta)$上的特征多项式，其常数项是$\pm N(\alpha)$，即$\alpha$的范数。证明指出，一个非零代数整数，其范数的绝对值不超过$1$，则其范数为$\pm 1$。

多项式$P(x)$也是$\alpha$的最小多项式的幂。如果$\alpha$是代数整数，由@prop:bpq-rational可知其最小多项式具有整数系数，因此$P(x)$也具有整数系数。所以测试@alg:bpq-central-character失败当且仅当该值不是代数整数。在没有伽罗瓦理论的情况下，我们只知道通过测试可证明其整性。

$A_5$表显示了这些事实。这里$n = 5$，而$\sigma_2$将$\sqrt{5} = 2\zeta + 2\zeta^4 + 1$送到$2\zeta^2 + 2\zeta^3 + 1 = -\sqrt{5}$。因此$\sigma_2$交换$\varphi$和$1 - \varphi$，并交换行$\chi_3$与$\chi_3'$。中心人物$\omega_{\chi_3}$在$5$-循环的两个类上取值$4\varphi = 2 + 2\sqrt{5}$和$4(1 - \varphi) = 2 - 2\sqrt{5}$。这些是$x^2 - 4x - 16$的两个根，且$P(x) = (x^2 - 4x - 16)^2$的次数为$4 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$。平均值$\chi_3(g)/3 = \varphi/3$的最小多项式是$x^2 - \frac{1}{3}x - \frac{1}{9}$，因为$\varphi(1 - \varphi) = -1$。所以$\varphi/3$不是代数整数。这并不违背@thm:bpq-class-lemma：该类有$12$个元素，且$\gcd(12, 3) = 3$。
