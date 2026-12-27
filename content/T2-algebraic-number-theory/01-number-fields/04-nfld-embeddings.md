---
title: 嵌入
---

数域$K$的*嵌入*是域同态$\sigma \colon K \to \mathbb{C}$。它是单射（A5，@prop:fext-hom-injective），并且固定每个有理数，因为$\sigma(1) = 1$。所以嵌入把$K$看作$\mathbb{C}$的一个子域。下面我们来数一数这些情形，并把它们放在一起看。

::: proposition prop:nfld-embeddings (数域的嵌入)
设$K = \mathbb{Q}(\theta)$是次数为$n$的数域，$f$是$\theta$的最小多项式。

1. $f$有$n$个不同的根$\theta_1, \dots, \theta_n$在$\mathbb{C}$中。对每一个$i$，都存在唯一的嵌入$\sigma_i$将$K$映射到$\sigma_i(\theta) = \theta_i$，且$\sigma_1, \dots, \sigma_n$都是$K$的所有嵌入。
2. 设$\alpha \in K$的最小多项式为$m_\alpha$，次数为$d$。则
$$ \prod_{i=1}^{n} (x - \sigma_i(\alpha)) = m_\alpha(x)^{n/d} . $$ {#eq:nfld-char-poly}
:::

::: proof
1. 多项式$f$在特征为$0$的域上不可约，所以没有重根（A5，@thm:sepn-char-zero），并且在$\mathbb{C}$中有$n$个不同的根。对每个$i$，$\mathbb{Q}[x]$上的映射$u(x) \mapsto u(\theta_i)$把$f$映射到$0$。由@eq:nfld-presentation可知，它给出一个同态$\sigma_i \colon K \to \mathbb{C}$，满足$\sigma_i(\theta) = \theta_i$。只要知道$\sigma(\theta)$，嵌入$\sigma$就确定了，因为$\sigma(u(\theta)) = u(\sigma(\theta))$对$u \in \mathbb{Q}[x]$成立。由于$f(\sigma(\theta)) = \sigma(f(\theta)) = 0$，值$\sigma(\theta)$必为$\theta_i$之一。
2. 设$P(x)$为左边的乘积。将$\alpha = u(\theta)$用$u \in \mathbb{Q}[x]$表示。则$P(x) = \prod_i (x - u(\theta_i))$关于$f$的根是对称的，因此其系数属于$\mathbb{Q}$（A5，@cor:splf-symmetric-roots）。每个$\sigma_i(\alpha)$是$P$的根，也是$m_\alpha$的根，因为$m_\alpha(\sigma_i(\alpha)) = \sigma_i(m_\alpha(\alpha)) = 0$。设$g$为$P$在$\mathbb{Q}[x]$中的一个首一不可约因式。它与$m_\alpha$有公共根，且两者均不可约，所以$g = m_\alpha$。则$P$是$m_\alpha$的幂，度数给出指数$n/d$。
:::

::: lean prop:nfld-embeddings
:::

$m_\alpha$在$\mathbb{C}$中的根是$\alpha$的共轭。根据第2部分，$\sigma_1(\alpha), \dots, \sigma_n(\alpha)$是$\alpha$的共轭，每个$n/d$次。特别地，$K = \mathbb{Q}(\alpha)$成立当且仅当$\sigma_i(\alpha)$两两不同。@eq:nfld-char-poly中的多项式也是$K$上乘以$\alpha$的特征多项式。为看清这一点，取$K$在$\mathbb{Q}(\alpha)$上的一组基。则$K$是$n/d$个$\mathbb{Q}(\alpha)$的直和，在每个副本上特征多项式是$m_\alpha$（A5，@prop:fext-operator-minpoly）。因此$\alpha$的迹和范数是
$$ \operatorname{Tr}(\alpha) = \sum_{i=1}^{n} \sigma_i(\alpha), \qquad \operatorname{N}(\alpha) = \prod_{i=1}^{n} \sigma_i(\alpha) . $$ {#eq:nfld-trace-norm}
第二章将这两个数付诸实践。

@fig:nfld-conjugates展示了三个生成数域的数的共轭。

::: figure fig:nfld-conjugates {fig=t2-nfld-conjugates width=1}
三个复数在复平面上的共轭。左图：$\sqrt[3]{2}$，有一个实数共轭和一对位于同一圆上的复数共轭。中图：$\zeta_5$，四个共轭点位于单位圆上。右图：$\sqrt 2 + \sqrt 3$，有四个实数共轭$\pm\sqrt 2 \pm \sqrt 3$。
:::

对于$K = \mathbb{Q}(\sqrt[3]{2})$，第一个嵌入的像是实轴上的$K$。另外两个嵌入的像是域$\mathbb{Q}(\zeta_3\sqrt[3]{2})$和$\mathbb{Q}(\zeta_3^2\sqrt[3]{2})$，它们含有非实数。

## 实嵌入与复嵌入

如果$\sigma$是$K$的嵌入，那么$\overline{\sigma}$也是嵌入，并且满足$\overline{\sigma}(\alpha) = \overline{\sigma(\alpha)}$。有$\overline{\sigma} = \sigma$当且仅当$\sigma(K) \subset \mathbb{R}$。这时$\sigma$称为*实嵌入*。其余的嵌入称为复嵌入，它们成对出现：$\sigma, \overline{\sigma}$。

::: definition def:nfld-signature (符号)
设$r_1$是数域$K$的实嵌入个数，$r_2$是复嵌入的对数。则数对$(r_1, r_2)$是数域$K$的**符号**，且
$$ r_1 + 2r_2 = n . $$ {#eq:nfld-signature}
**全实数域**是满足$r_2 = 0$的数域，*全复数域*是满足$r_1 = 0$的数域。
:::

::: lean def:nfld-signature
:::

这个定义不需要用到本原元。但可以从本原元看出：$\sigma_i$是实的当且仅当$\theta_i$是实的，因为$\sigma_i(K) = \mathbb{Q}(\theta_i)$。所以对$\theta$的任意选取，$r_1$都是$f$的实根个数。@fig:nfld-signature展示了怎样从图中读出它。

::: figure fig:nfld-signature {fig=t2-nfld-signature width=0.95}
$x^3 - 2$的图像有一个实根，$x^3 - 3x + 1$的图像有三个实根。这两个多项式所定义的域，符号分别为$(1, 1)$和$(3, 0)$。
:::

::: example ex:nfld-signature (符号)
1. 二次域$\mathbb{Q}(\sqrt d)$在$d > 0$时的符号是$(2, 0)$，在$d < 0$时的符号是$(0, 1)$。这就是*实二次域*和*虚二次域*。
2. 多项式$x^3 - 2$递增，且有一个实根，所以$\mathbb{Q}(\sqrt[3]{2})$的符号为$(1, 1)$。
3. 设$f(x) = x^3 - 3x + 1$。值$f(-2) = -1$、$f(-1) = 3$、$f(1) = -1$和$f(2) = 3$表明，在区间$(-2, -1)$、$(-1, 1)$和$(1, 2)$中各有一个根。数$\pm 1$不是根，所以在$\mathbb{Q}$上不可约，其中$f$。其域是全实数域，符号为$(3, 0)$。
4. 对$m \geq 3$，没有本原$m$次单位根是实数。所以$\mathbb{Q}(\zeta_m)$是全复数域，符号为$(0, \varphi(m)/2)$。
:::

一个域不可能既完全实又完全复，正如$\mathbb{Q}(\sqrt[3]{2})$所示。对于奇数次$n$，@eq:nfld-signature给出$r_1 \geq 1$：奇数次的域有一个实嵌入。

## 在直线上稠密，在平面上离散

只有一个实嵌入，无法很好地刻画$\mathbb{Q}(\sqrt 2)$的整数。数$\varepsilon = \sqrt 2 - 1$属于$\mathbb{Z}[\sqrt 2]$，介于$0$和$1$之间，所以它的各次幂都是$\mathbb{Z}[\sqrt 2]$中的元素，并且趋于$0$。每个长度大于$\varepsilon^k$的区间都含有$\varepsilon^k$的一个有理整数倍。所以满足$a, b \in \mathbb{Z}$的数$a + b\sqrt 2$在直线上稠密。

现在同时使用两个嵌入，把$\alpha = a + b\sqrt 2$画成平面上的点。
$$ (s, t) = (\sigma_1(\alpha), \sigma_2(\alpha)) = (a + b\sqrt 2,\; a - b\sqrt 2) $$ {#eq:nfld-two-embeddings}
在平面上。由$a = (s + t)/2$和$b = (s - t)/(2\sqrt 2)$可知，平面的一个有界部分包含有限个这些点。它们构成一个基为$(1, 1)$、$(\sqrt 2, -\sqrt 2)$的格点。若$\alpha$在第一个轴上接近$0$，则它在第二个轴上相距甚远。例如，$\varepsilon^3 = 5\sqrt 2 - 7 \approx 0.071$，其共轭是$-7 - 5\sqrt 2 \approx -14.071$。

@fig:nfld-real-dense展示了两张图片的组合。

::: figure fig:nfld-real-dense {fig=t2-nfld-real-dense width=0.8}
$a + b\sqrt 2$的数值由$a, b \in \mathbb{Z}$画出，由@eq:nfld-two-embeddings完成。平面上的点构成一个格点。线下的标记是上方所画点的第一坐标，更多的格点会使得这条线变得密集。
:::

这个想法适用于每个数域：当我们使用所有嵌入时，整数构成一个格点。这是第五章“数的几何”中的起点。接下来的章节所需更少：只需一个$\mathcal{O}_K$的基，以及有限多个整数的所有共轭都在给定圆盘内的事实。

::: check chk:nfld-embeddings
1. $1 + \sqrt 2$在$\mathbb{Q}(\sqrt 2)$中的共轭是什么？当$K = \mathbb{Q}(\sqrt 2, \sqrt 3)$时，数$\sigma_i(1 + \sqrt 2)$分别是什么？
2. 求$\mathbb{Q}(\sqrt 2, i)$的符号(signature)。
3. 一个域的次数为$5$。由@eq:nfld-signature，哪些符号(signature)是可能的？
:::
