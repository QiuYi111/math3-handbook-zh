---
title: 高斯范数
---

## 最大的项

现在让常数域本身也有一个绝对值，就像$\mathbb{Q}_2$一样。多项式应该有多大？我们先定出$x$有多大，然后取最大项的大小。

设$K$为一个非阿基米德赋值域，$r > 0$为一个实数。对于$g = a_0 + a_1x + \dots + a_nx^n \in K[x]$我们定义
$$ \lVert g \rVert_r = \max_{0 \leq i \leq n} \lvert a_i \rvert r^i . $$ {#eq:labs-gauss-norm}
对于$r = 1$，我们记$\lVert g \rVert$，即系数的最大大小。

::: example ex:labs-gauss-two ($2x^2 + x + 2$的范数)
设$K = \mathbb{Q}_2$，$g = 2x^2 + x + 2$。三个项的大小分别为$\frac12$、$r$和$\frac{r^2}{2}$。所以
$$ \lVert g \rVert_r = \begin{cases} \frac12 & \text{if } r \leq \frac12 , \\ r & \text{if } \frac12 \leq r \leq 2 , \\ \frac{r^2}{2} & \text{if } r \geq 2 . \end{cases} $$
在$r = \frac12$处，项$2$和$x$大小相等，而在$r = 2$处，项$x$和$2x^2$大小相等。对于其他所有$r$，恰好有一个项是最大的。在对数尺度上，范数是一条由三个直线段组成的链，其斜率为$0$、$1$、$2$（@fig:labs-gauss-norm）。
:::

::: figure fig:labs-gauss-norm {fig=t5-labs-gauss-norm width=0.8}
$2x^2 + x + 2$在$\mathbb{Q}_2$上的高斯范数。横轴：$\log_2 r$。纵轴：$\log_2$，即各项大小$-1$、$\log_2 r$和$2\log_2 r - 1$。范数是粗的上边缘，顶点在$r = \frac12$和$r = 2$。
:::

两个顶点有特定含义。设$\xi$是$g$在$\mathbb{Q}_2$或更大赋值域中的零点。三个项之和为$0$，不可能恰好有一个最大项。所以$\lvert \xi \rvert$等于$\frac12$或$2$。两种情况都会出现：判别式$-15$模$8$等于$1$，所以它在$\mathbb{Q}_2$中是平方（@prop:padl-squares）。两个零点的积为$1$，和为$-\frac12$，其大小为$2$，所以它们的大小分别为$2$和$\frac12$。第五章把这一思想变成一种方法，即牛顿多边形。

## 范数是乘性的

::: theorem thm:labs-gauss-norm (高斯范数)
设$K$为一个非阿基米德赋值域，且$r > 0$。

1. 对所有$g, h \in K[x]$，有$\lVert gh \rVert_r = \lVert g \rVert_r \lVert h \rVert_r$和$\lVert g + h \rVert_r \leq \max(\lVert g \rVert_r, \lVert h \rVert_r)$。因此$\bigl\lVert \frac gh \bigr\rVert_r = \frac{\lVert g \rVert_r}{\lVert h \rVert_r}$是$K(x)$上定义良好的非阿基米德绝对值。它延拓了$K$的绝对值，并且$\lVert x \rVert_r = r$。
2. 设$\lvert f \rvert'$是$K(x)$上的一个非阿基米德绝对值，它延拓了$K$的绝对值，且满足$\lvert x \rvert' \leq r$。则对所有$g \in K[x]$，有$\lvert g \rvert' \leq \lVert g \rVert_r$。
3. 对于$r = 1$，$K(x)$的剩余域是$k(\bar x)$，其中$k$是$K$的剩余域，且$\bar x$关于$k$是超越的。
:::

::: lean thm:labs-gauss-norm
:::

这个绝对值是半径$r$的**高斯范数**。只有乘积法则需要一个想法。$gh$中某个系数里的乘积可能相互抵消。所以我们找一个系数，其中一项乘积大于其余所有乘积。

::: proof
1. 求和的规则源于每个系数的强三角不等式。对于$g = 0$或$h = 0$，乘积法则成立。设$g = \sum a_ix^i$和$h = \sum b_jx^j$非零。每个乘积满足$\lvert a_ib_j \rvert r^{i + j} \leq \lVert g \rVert_r \lVert h \rVert_r$，因此$\lVert gh \rVert_r \leq \lVert g \rVert_r \lVert h \rVert_r$。

对于另一个方向，设$m$是满足$\lvert a_m \rvert r^m = \lVert g \rVert_r$的最小指标，设$n$是满足$\lvert b_n \rvert r^n = \lVert h \rVert_r$的最小指标。$x^{m + n}$在$gh$中的系数是所有满足$i + j = m + n$的$a_ib_j$之和。若$(i, j) \neq (m, n)$，则$i < m$或$j < n$。所以两个因子$\lvert a_i \rvert r^i$、$\lvert b_j \rvert r^j$中有一个比范数小，且
$$ \lvert a_ib_j \rvert r^{m + n} < \lVert g \rVert_r \lVert h \rVert_r = \lvert a_mb_n \rvert r^{m + n} . $$
这个和只有一个最大项。由@eq:padl-isosceles可知其大小为$\lvert a_mb_n \rvert$。所以$\lVert gh \rVert_r \geq \lVert g \rVert_r \lVert h \rVert_r$。

若$\frac gh = \frac{g_1}{h_1}$，则$gh_1 = g_1h$，乘积法则表明范数之比相同。对于和，我们把两个分数写成同一分母$h$。然后$\bigl\lVert \frac{g + g_1}{h} \bigr\rVert_r \leq \max\bigl(\bigl\lVert \frac gh \bigr\rVert_r, \bigl\lVert \frac{g_1}{h} \bigr\rVert_r\bigr)$。

2. 由强三角不等式，$\lvert g \rvert' \leq \max_i \lvert a_i \rvert (\lvert x \rvert')^i \leq \lVert g \rVert_r$。

3. 设$f \in K(x)$，且$\lVert f \rVert \leq 1$。记$f = \frac gh$，把$g$和$h$除以$h$的一个最大系数。于是$\lVert h \rVert = 1$和$\lVert g \rVert \leq 1$。所以两者的系数都在$\mathcal{O}_K$中，我们可以把它们约化为$\bar g, \bar h \in k[\bar x]$，且$\bar h \neq 0$。商$\bar f = \frac{\bar g}{\bar h} \in k(\bar x)$只依赖于$f$，因为$gh_1 = g_1h$推出$\bar g\bar h_1 = \bar g_1\bar h$。映射$f \mapsto \bar f$是到$k(\bar x)$上的环同态。它的核由$\bar g = 0$给出，即由$\lVert f \rVert < 1$给出。
:::

该定理允许$K$上取平凡绝对值。这时$\lVert g \rVert_r$是满足$a_i \neq 0$的最大$r^i$。对于$r < 1$，这是$K(x)$的位置$x$；对于$r > 1$，是位置$\infty$；对于$r = 1$，是平凡的。对于满足$\lvert x \rvert_p$的$K = \mathbb{Q}$，每个半径$r > 0$对应$\mathbb{Q}(x)$的一个位置。它们是在同一个素数$p$上方的不可数多个位置。

## 高斯引理一句话表述

设$R$是唯一分解整环，分式域为$K$。对$R$中的素元$\pi$，设$\lVert g \rVert$为$\pi$-进绝对值的高斯范数。对$g \in R[x]$，这个范数就是$g$的容量的$\pi$-进大小（@def:pring-content）。所以对所有$\pi$都成立的乘积法则表明$\operatorname{cont}(gh)$和$\operatorname{cont}(g)\operatorname{cont}(h)$相伴（@prop:pring-content-product）。特别地，两个本原多项式的乘积是本原的，这就是@thm:pring-gauss-lemma。

::: corollary cor:labs-monic-factors (首一因子的系数在整环中)
设$K$为非阿基米德赋值域，设$g \in \mathcal{O}_K[x]$为首一多项式，设$g = g_1g_2$以首一多项式$g_1, g_2 \in K[x]$为因子。则$g_1$与$g_2$的系数属于$\mathcal{O}_K$。
:::

::: proof
首一多项式有一个系数为$1$，所以$\lVert g_1 \rVert \geq 1$和$\lVert g_2 \rVert \geq 1$。乘积为$\lVert g \rVert = 1$。所以两个范数都是$1$。
:::

::: lean cor:labs-monic-factors
:::

::: pitfall pit:labs-max-points (范数并不是最大值)
对于$x_0 \in \mathcal{O}_K$，有$\lvert g(x_0) \rvert \leq \lVert g \rVert$，但这个上界未必能达到。在$\mathbb{Q}_2$上，多项式$g = x^2 - x$满足$\lVert g \rVert = 1$。对于$x_0 \in \mathbb{Z}_2$，数$x_0(x_0 - 1)$是偶数，所以所有值的大小至多为$\frac12$。原因在于$\bar g = \bar x^2 - \bar x$不是零，但在$\mathbb{F}_2$上恒为零。如果剩余域是无限的，则存在$x_0 \in \mathcal{O}_K$使得$\lvert g(x_0) \rvert = \lVert g \rVert$。
:::

::: check chk:labs-gauss-norm
1. 计算$\lVert 6x^3 + x + 4 \rVert_r$，其中在$\mathbb{Q}_2$上取$r = \frac14$、$1$和$4$。
2. 对于哪些$r$，这个多项式中有两个项同时取最大大小？
3. 第一部分证明中的哪一步，在$\mathbb{Q}$的通常绝对值下失效？用$g = h = x + 1$和$r = 1$检验。
:::
