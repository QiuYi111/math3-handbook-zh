---
title: CM域
---

域$\mathbb{Q}(\sqrt2)$和$\mathbb{Q}(\sqrt2, i)$的次数分别为$2$和$4$，但两者单位秩均为$1$。较大的域具有更多的单位根。它是否含有无限阶的新单位？本节比较两个此类域的单位。

::: definition def:unth-cm (CM域)
一个**CM域**是具有没有实嵌入且是某个完全实域$K^+$的度为$2$的扩张的数域$K$。
:::

::: lean def:unth-cm
:::

每个虚二次域都是CM域，其中$K^+ = \mathbb{Q}$。这两个字母代表*复乘法*，这一理论始于椭圆曲线，虚二次域就在其中出现。设$K^+$的次数为$m$，那么$K$的次数为$2m$，符号差为$(0, m)$。因此两个域的单位秩都是$m - 1$。

写出$K = K^+(\sqrt\delta)$与$\delta \in K^+$。由于$K$没有实嵌入，$\delta$在$K^+$的每一个嵌入下为负。设$c$是$K$关于$K^+$的自同构，且满足$c(\sqrt\delta) = -\sqrt\delta$。对于$K$的每一个嵌入$\sigma$，数$\sigma(\sqrt\delta)$是纯虚数，且$\sigma(K^+) \subset \mathbb{R}$。所以
$$ \sigma(c(\alpha)) = \overline{\sigma(\alpha)} \qquad \text{for all } \alpha \in K \text{ and all } \sigma . $$ {#eq:unth-conjugation}
在CM域中，复共轭因此是一个自同构，在每个嵌入下都相同。我们把$c(\alpha)$记为$\bar\alpha$。域$K^+$是所有满足$\bar\alpha = \alpha$的$\alpha$组成的集合，因此它由$K$确定。我们称$K^+$为$K$的*实子域*。

::: proposition prop:unth-cm (CM域的单位)
设$K$为一个CM域，且设$E = \mathcal{O}_K^{\times}$和$E^+ = \mathcal{O}_{K^+}^{\times}$。

1. 对于每一个$u \in E$，商$u/\bar u$是一个单位根。
2. 指数$[E : \mu_KE^+]$是$1$或$2$。它等于$2$当且仅当存在某个$u \in E$，使得$u/\bar u$在$\mu_K$中不是平方。
:::

::: lean prop:unth-cm
:::

证明是 @exr:unth-cm。第一部分是克罗内克定理，因为 $u/\bar u$在每一个嵌入下的绝对值为 $1$。第二部分研究从 $E$到 $\mu_K$的同态 $u \mapsto u/\bar u$。因此，除一个因子 $2$外，所有单位都来自实子域和单位根。一般情况下，并非如此。域 $\mathbb{Q}(\sqrt2, \sqrt3)$的单位秩为 $3$，而 $\mathbb{Q}(\sqrt2)$的单位秩为 $1$。

该命题也比较了调节子，也就是单位的对数嵌入行列式。一个$K^+$的单位在$\operatorname{Log}_{K^+}$中的坐标是$\log\lvert\sigma_i(u)\rvert$，在$\operatorname{Log}_K$中的坐标是$2\log\lvert\sigma_i(u)\rvert$。因此，$K^+$的基本单位在$K$中的行列式为$2^{m-1}R_{K^+}$，而@eq:unth-index给出
$$ R_K = \frac{2^{m-1}}{[E : \mu_KE^+]}\,R_{K^+} . $$ {#eq:unth-cm-regulator}

::: example ex:unth-zeta-5 ($\mathbb{Q}(\zeta_5)$的单位)
设$\zeta = \zeta_5$，$K = \mathbb{Q}(\zeta)$。那么$\mathcal{O}_K = \mathbb{Z}[\zeta]$（@ex:nrmd-cyclotomic），且$\mu_K = \{\pm\zeta^k\}$。事实上，$\mu_K$的阶是$10$的倍数，而欧拉函数在这阶上的取值整除$4$（@prop:nfld-roots-of-unity），并且只有$10$具有这个性质。数$\zeta + \zeta^{-1} = (\sqrt5 - 1)/2$是实数，所以$K^+ = \mathbb{Q}(\sqrt5)$。

设$u$为单位。我们断言$u/\bar u$是$\zeta^k$而非$-\zeta^k$。设$\lambda = 1 - \zeta$。它的范数是$x^4 + x^3 + x^2 + x + 1$在$1$处的值，即$5$。将$u = g(\zeta)$写成$g \in \mathbb{Z}[x]$。模$\lambda$有$\zeta \equiv 1$，因此$u \equiv g(1) \equiv \bar u$。若$u = -\zeta^k\bar u$，则$u \equiv -u$和$2u \equiv 0$模$\lambda$成立。但$u$是单位，而$\mathcal{O}_K/(\lambda)$有$5$个元素，故$2u \not\equiv 0$。

因此 $u = \zeta^k\bar u$。选择 $j$ 满足 $2j \equiv k \pmod 5$。那么 $\zeta^{-j}u$ 等于其共轭，所以它是实单位。$\mathbb{Q}(\sqrt5)$ 的单位是 $\pm\varphi^l$，其中包含黄金比 $\varphi = (1 + \sqrt5)/2$。确实，一个单位 $(a + b\sqrt5)/2 > 1$ 满足 $a, b \geq 1$，所以 $\varphi$ 是最小的一个。我们已找到 $K$ 的所有单位，且 @fig:unth-cm 列出了一些例子：
$$ u = \pm\zeta^j\varphi^l , \qquad 0 \leq j \leq 4, \quad l \in \mathbb{Z} . $$
指数是$1$，且$R_K = 2\log\varphi = 0.962\ldots$。
:::

::: figure fig:unth-cm {fig=t2-unth-cm width=0.6}
复平面中$\mathbb{Q}(\zeta_5)$的单位。每个单位由一个实单位$\varphi^l$（画在正实轴上）和一个旋转$36^\circ$的倍数组成。这些圆对应$l = -1, 0, 1, 2$，圆弧表示从$\varphi$到$1 + \zeta_5$的旋转。
:::

图使用了一个嵌入。另一个嵌入将$\varphi$映射为$-1/\varphi$，因此它交换了大圆和小圆。该论证仅利用了$\mathcal{O}_K = \mathbb{Z}[\zeta]$以及$\lambda$具有奇数范数这两个事实。因此，它对$\mathbb{Q}(\zeta_p)$中的每一个奇素数$p$都成立：每个单位都是根单位乘以一个实单位。第九章利用这一结论来研究费马方程。

::: example ex:unth-zeta-12 (指数为2的CM域)
设$\zeta = \zeta_{12}$和$K = \mathbb{Q}(\zeta) = \mathbb{Q}(\sqrt3, i)$，满足$K^+ = \mathbb{Q}(\sqrt3)$。$\zeta$的最小多项式是$x^4 - x^2 + 1$，在$x = 1$处取值为$1$。所以$u = 1 - \zeta$的范数是$1$，且它是单位元。我们计算
$$ \frac u{\bar u} = \frac{1 - \zeta}{1 - \zeta^{-1}} = -\zeta = \zeta^7 . $$
群 $\mu_K$由 $\zeta$生成，阶为 $12$，理由同 @ex:unth-zeta-5，且 $\zeta^7$在其中不是平方元。因此指数为 $2$。其原因可见于 $u^2 = -\zeta\,u\bar u = -\zeta(2 - \sqrt3)$。单位 $2 - \sqrt3$在 $K^+$中不是平方元，但在乘以一个单位根后，成为 $K$中的平方元。
:::

::: check chk:unth-cm
1. 下列哪些数域$\mathbb{Q}(\sqrt{-5})$、$\mathbb{Q}(\sqrt[4]2)$、$\mathbb{Q}(\zeta_7)$和$\mathbb{Q}(\sqrt2, \sqrt{-3})$是CM域？找出这些域的$K^+$。
2. 把单位$1 + \zeta_5$写成$\pm\zeta_5^j\varphi^l$。
3. 计算 $R_K$ 对于 $K = \mathbb{Q}(\zeta_{12})$。
:::
