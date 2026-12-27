---
title: 整数环
---

$\mathbb{Q}$中的整数，就是系数为整数的首一多项式的有理根：这样某个根写成最简分数时，分母为$1$。A7把这一性质推广为任意环扩张的定义。我们沿用这个定义。

::: definition def:nfld-ring-of-integers (整数环)
设$K$是数域。$K$的**整数环**$\mathcal{O}_K$是$\mathbb{Z}$在$K$中的整数闭包。它的元素是满足$g(\alpha) = 0$的$\alpha \in K$，其中$g \in \mathbb{Z}[x]$是某个首一多项式。我们称它们为$K$中的整数。
:::

::: lean def:nfld-ring-of-integers
:::

若一个复数是$\mathbb{Z}[x]$中某个首一多项式的根，通常称它为代数整数。所以由上一节的多项式可知，$\sqrt 2$、$i$、$\zeta_5$和$\sqrt 2 + \sqrt 3$都是代数整数。$\alpha$的这一性质与包含它的域$K$无关。为避免混淆，$\mathbb{Z}$中的元素也称为有理整数。

从定义本身看不出两个整数的和仍是整数。对$\sqrt 2 + \sqrt[3]{2}$来说，我们需要一个首一多项式，而@exr:nfld-resultant-sum找到了一个次数为$6$的。A7的理论同时处理所有数对：由A7，@prop:intx-tower，$K$中对$\mathbb{Z}$为整数的元素构成$K$的一个子环。所以$\mathcal{O}_K$是一个环。

## 判别法

以$\alpha$为根的多项式有很多。只看其中一个就够了。

::: proposition prop:nfld-minimal-polynomial (最小多项式决定)
数域$K$中的元素$\alpha$属于$\mathcal{O}_K$，当且仅当它在$\mathbb{Q}$上的最小多项式系数都是整数。
:::

::: proof
若$m_\alpha \in \mathbb{Z}[x]$，则$m_\alpha$是系数为整数、以$\alpha$为根的首一多项式，所以$\alpha \in \mathcal{O}_K$。反之，$\mathbb{Z}$是唯一分解整环，因此是整闭的（A7，@prop:intx-ufd-normal）。于是由A7，@lem:intx-minpoly，对$\mathbb{Z}$为整数的元素，其最小多项式属于$\mathbb{Z}[x]$。
:::

::: lean prop:nfld-minimal-polynomial
:::

@exr:nfld-minpoly不用A7，借助高斯引理证明了第二部分。这个命题给出了程序可以执行的判别法：按@alg:nfld-arithmetic求出$m_\alpha$，再看它的分母。对$\alpha = \sqrt 2/2$，其最小多项式是$x^2 - \tfrac12$，所以$\alpha$不是整数。

::: proposition prop:nfld-fractions (整数与分数)
设$K$是一个数域。

1. $\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$.
2. 每个$\alpha \in K$都能写成$\beta/m$，其中$\beta \in \mathcal{O}_K$，$m$是正整数。所以$K$是$\mathcal{O}_K$的分式域，并且对某个$\theta \in \mathcal{O}_K$有$K = \mathbb{Q}(\theta)$。
3. $K$中对$\mathcal{O}_K$为整数的元素，都在$\mathcal{O}_K$中。
4. $\mathcal{O}_K$的每个非零理想都含有一个正整数。
:::

::: proof
1. $c \in \mathbb{Q}$的最小多项式是$x - c$，所以该命题是@prop:nfld-minimal-polynomial。
2. 第一个命题就是A7，@lem:intx-denominators，取$A = \mathbb{Z}$的情形；如果其中的整数为负，就取它的相反数。如果$K = \mathbb{Q}(\alpha)$且$\alpha = \beta/m$，那么$K = \mathbb{Q}(\beta)$。
3. 这是A7，@prop:intx-tower的第4部分，用于$\mathbb{Z} \subseteq \mathcal{O}_K \subseteq \mathcal{O}_K[\alpha]$。
4. 设$\beta \neq 0$属于理想$I$，其最小多项式为$x^d + a_1x^{d-1} + \dots + a_d$。所有$a_i$都属于$\mathbb{Z}$，并且$a_d \neq 0$，因为该多项式不可约且$\beta \neq 0$。于是$a_d = -\beta(\beta^{d-1} + a_1\beta^{d-2} + \dots + a_{d-1})$属于$\beta\mathcal{O}_K \subseteq I$，$\lvert a_d \rvert$也是如此。
:::

::: lean prop:nfld-fractions
:::

::: pitfall pit:nfld-monic (看最小多项式，而不是看分母的大小)
数字$(1 + \sqrt 5)/2$是整数，尽管它的形式带有分母。数字$(1 + \sqrt 3)/2$不是整数，尽管它看起来一样。系数为整数但非首一的多项式不能说明任何问题：$\tfrac12$是$2x - 1$的根。而一个系数中含有分数的首一多项式，也不能证明$\alpha$不是整数。数字$1$是$(x - 1)(x - \tfrac12)$的根。只有最小多项式能作出判断。
:::

命题的第1部分解释了“整数”一词的由来：一个有理数若在更大的数域中是整数，那么它在旧意义下就是整数。依据第3部分，$\mathcal{O}_K$中没有任何遗漏。

## 二次域

每个二次域都是$\mathbb{Q}(\sqrt d)$，其中$d \neq 0, 1$为平方自由整数。A7，@prop:intx-quadratic，求出了它的整数。

::: example ex:nfld-quadratic (二次域的整数)
设$d \neq 0, 1$。则$\mathbb{Q}(\sqrt d)$的整数环是$\mathbb{Z} + \mathbb{Z}\omega$，其中
$$ \omega = \begin{cases} \sqrt d & \text{if } d \equiv 2, 3 \pmod 4, \\ (1 + \sqrt d)/2 & \text{if } d \equiv 1 \pmod 4. \end{cases} $$ {#eq:nfld-omega}
所以$\mathbb{Z}[i]$、$\mathbb{Z}[\sqrt{-2}]$、$\mathbb{Z}[\sqrt{-5}]$和$\mathbb{Z}[\sqrt{10}]$都是整数环。因为$-26 \equiv 2 \pmod 4$，所以$\mathbb{Z}[\sqrt{-26}]$也是整数环，这回答了@sec:nfld-opening的第一个问题。对于$d = -23 \equiv 1 \pmod 4$，整数是$a + b(1 + \sqrt{-23})/2$，而$\omega$是$x^2 - x + 6$的根。
:::

对于$d \equiv 1 \pmod 4$，环$\mathbb{Z}[\sqrt d]$太小了。@fig:nfld-rings以$d = -3$为例说明了这一点：有一半的整数缺失了。@fig:nfld-lattices展示了当$d < 0$时整数格点的两种形状：矩形，以及行错开半个单位的形状。

::: figure fig:nfld-rings {fig=t2-nfld-rings width=0.75}
$\mathbb{Q}(\sqrt{-3})$的整数，其中$\omega = (1 + \sqrt{-3})/2$。实心点是$\mathbb{Z}[\sqrt{-3}]$，空心点是它遗漏的整数。$\mathbb{Z}[\sqrt{-3}]$的阴影格子的面积是边长为$1$和$\omega$的格子面积的两倍。
:::

::: figure fig:nfld-lattices {fig=t2-nfld-lattices width=0.95}
复平面上的$\mathbb{Q}(\sqrt{-5})$和$\mathbb{Q}(\sqrt{-23})$的整数，按同一比例画出，并分别画出@eq:nfld-omega的基$1, \omega$对应的格子。
:::

## 一个隐藏的立方整数

在$\mathbb{Q}(\sqrt[3]{2})$和$\mathbb{Q}(\sqrt[3]{10})$中，形如$u + v\theta + w\theta^2$的数（其中$u, v, w \in \mathbb{Z}$）都是整数。还有别的整数吗？

::: example ex:nfld-cbrt10 (分母为3的整数)
设$\theta = \sqrt[3]{10}$、$b = (1 + \theta + \theta^2)/3$。由@ex:nfld-cbrt10-inverse可得$b = 3/(\theta - 1)$，所以$\theta = 1 + 3/b = (b + 3)/b$。两边立方得$(b + 3)^3 = 10b^3$，即$9b^3 - 9b^2 - 27b - 27 = 0$，所以$b$是下面方程的根：
$$ x^3 - x^2 - 3x - 3 . $$
所以$b$是$\mathbb{Q}(\sqrt[3]{10})$的整数，尽管它的分母不为1。
:::

数$b$与环$\mathbb{Z}[\theta]$生成一个更大的环。它们的乘积是
$$ b\theta = b + 3, \qquad b^2 = b + 2 + \theta, \qquad \theta^2 = 3b - 1 - \theta . $$ {#eq:nfld-cbrt10-products}
第一个由$b(\theta - 1) = 3$得出。将$b^3 - b^2 - 3b - 3 = 0$除以$b$，得$b^2 = b + 3 + 3/b$，以及$3/b = \theta - 1$。第三个就是$b$的定义。所以，形如$u + v\theta + wb$的、其中$u, v, w$为整数的和，构成一个环$R$。作为群，$R$包含$\mathbb{Z}[\theta]$，指数为$3$：数$u + v\theta + wb$属于$\mathbb{Z}[\theta]$当且仅当$3 \mid w$。@fig:nfld-cubic-integer画出了这两个格点。

::: figure fig:nfld-cubic-integer {fig=t2-nfld-cubic-integer width=0.95}
数$u + v\theta + w\theta^2$（属于$\mathbb{Q}(\sqrt[3]{10})$）画成点$(u, v, w)$。左图：$\mathbb{Z}[\theta]$的一个格子，以及环$R$在其对角线上新增的两个点$b$和$2b$。右图：相同的点沿$w$轴方向看。实心点是$\mathbb{Z}[\theta]$，每个新增点旁边标出其坐标$w$的小数部分。
:::

$R$是否包含该域的所有整数？我们需要一个方法，来判断一组整数是否已经完整。第二章建立了这个方法，并证明$R$就是$\mathbb{Q}(\sqrt[3]{10})$的整个整数环，而且$\mathbb{Q}(\sqrt[3]{2})$没有$\mathbb{Z}[\sqrt[3]{2}]$之外的整数。

::: check chk:nfld-integers
1. $\sqrt 7/2$、$(3 + \sqrt{-7})/2$和$(1 + i)/\sqrt 2$中哪些是代数整数？
2. 在由$1 + \sqrt{-5}$生成的$\mathbb{Z}[\sqrt{-5}]$的理想中，找出一个正整数。
3. 将$b\theta^2$写成$u + v\theta + wb$的形式，使用@ex:nfld-cbrt10的记号。
:::
