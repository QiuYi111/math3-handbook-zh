---
title: 同构的延拓
---

@sec:splf-roots 发现了一个同构 $\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$，将 $\theta = \sqrt[3]{2}$ 映射到 $\omega\theta$。它保持 $\mathbb{Q}$ 不变，并将 $x^3 - 2$ 的一个根移动到另一个根。本节使这一构造具有普遍性。它从基域的一个同构 $\sigma \colon K \to K'$ 开始，该同构不必是恒等映射。

## 多项式与同构

设$\sigma \colon K \to K'$是域的同构。对$f = \sum a_i x^i \in K[x]$定义
$$ f^\sigma = \sum \sigma(a_i)\, x^i \in K'[x] . $$
映射$f \mapsto f^\sigma$是环同态$K[x] \to K'[x]$，它扩展了$\sigma$，并将$x$映射到$x$（A4，@prop:pring-universal）。它的逆是$g \mapsto g^{\sigma^{-1}}$，因此是一个环同构。它保持次数和首项系数，并将不可约多项式映射为不可约多项式，因为$f^\sigma$的因式分解被拉回为$f$的因式分解。对于$\sigma$，有$f^\sigma = f$。

::: theorem thm:splf-extension (将同构延拓到单扩张)
设$\sigma \colon K \to K'$是域的同构。设$\alpha$在$K$上代数，其最小多项式为$m$，且$\alpha'$是$m^\sigma$在$K'$的一个扩张中的根。则存在唯一的同构
$$ \tau \colon K(\alpha) \to K'(\alpha') $$
满足$\tau(c) = \sigma(c)$（对所有$c \in K$）且$\tau(\alpha) = \alpha'$。此外，设$M$是$K'$的一个扩张。在$K$上与$\sigma$一致的同态$K(\alpha) \to M$，一一对应于$m^\sigma$在$M$中的不同根。因此，这样的同态至多有$\deg m = [K(\alpha) : K]$个。
:::

::: proof
多项式$m^\sigma$是首一的、不可约的，并且有根$\alpha'$。因此，它是$\alpha'$在$K'$上的最小多项式（@prop:fext-minpoly-unique）。现在复合三个同构：
$$ K(\alpha) \longrightarrow K[x]/(m) \longrightarrow K'[x]/(m^\sigma) \longrightarrow K'(\alpha') . $$
第一个是$f + (m) \mapsto f(\alpha)$的逆，第三个是$g + (m^\sigma) \mapsto g(\alpha')$（@thm:fext-simple-structure）。中间一个是$f + (m) \mapsto f^\sigma + (m^\sigma)$。它定义良好，且是双射，因为$f \mapsto f^\sigma$是环同构，把理想$(m)$映到$(m^\sigma)$。复合映射$\tau$把$c \in K$映到$\sigma(c)$，把$\alpha$映到$\alpha'$。

$K(\alpha)$的每个元素都可以写成$\sum_{i<n} c_i\alpha^i$，其中$c_i \in K$。一个与$\sigma$在$K$上一致的同态$\rho$将它映到$\sum \sigma(c_i)\rho(\alpha)^i$。因此，值$\rho(\alpha)$决定了$\rho$，这就证明了$\tau$是唯一的。这个值是$m^\sigma$的根，因为$0 = \rho(m(\alpha)) = m^\sigma(\rho(\alpha))$。反过来，由第一部分，$m^\sigma$在$M$中的每个根$\alpha'$都给出一个这样的同态。因此，这些同态一一对应于$m^\sigma$在$M$中的不同根，且根至多有$\deg m^\sigma = \deg m$个。
:::

::: lean thm:splf-extension
:::

@fig:splf-extend把这个定理画成一个正方形。竖线表示包含关系，水平箭头下方是$\sigma$，上方是它的延拓$\tau$。

::: figure fig:splf-extend {fig=a5-splf-extend width=0.8}
把$\sigma \colon K \to K'$延拓到$\tau \colon K(\alpha) \to K'(\alpha')$。$\alpha$的最小多项式$m$映到$m^\sigma$，而$\alpha$可以映到$m^\sigma$的任意根$\alpha'$。每个$\alpha'$的选择恰好给出一个$\tau$。
:::

::: example ex:splf-cbrt2-embeddings (Q(∛2) 的三个映射)
设$K = K' = \mathbb{Q}$，$\sigma$为恒等映射，$\alpha = \theta = \sqrt[3]{2}$，$M = \mathbb{C}$。多项式$m^\sigma = x^3 - 2$在$\mathbb{C}$中有三个互异的根，因此恰好有三个同态$\mathbb{Q}(\theta) \to \mathbb{C}$。它们把$\theta$分别映到$\theta$、$\omega\theta$和$\omega^2\theta$。只有第一个的像包含在$\mathbb{R}$中。取$M = \mathbb{R}$时只有一个同态，因为$x^3 - 2$只有一个实根。
:::

::: example ex:splf-sqrt2-sqrt3-extend (延拓一个共轭)
设$K = K' = \mathbb{Q}(\sqrt 2)$，$\sigma$为共轭映射$a + b\sqrt 2 \mapsto a - b\sqrt 2$。它是同构，因为$\sqrt 2$和$-\sqrt 2$都是$x^2 - 2$的根（关于$\mathbb{Q}$用@thm:splf-extension）。$\sqrt 3$在$K$上的最小多项式是$x^2 - 3$，因为$\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$，且$(x^2 - 3)^\sigma = x^2 - 3$。它的根$\pm\sqrt 3$给出$\sigma$到$\mathbb{Q}(\sqrt 2, \sqrt 3)$的两个延拓：
$$ \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto \sqrt 3 \qquad\text{and}\qquad \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto -\sqrt 3 . $$
连同$K$上恒等映射的两个延拓，共得到四个固定$\mathbb{Q}$的映射$\mathbb{Q}(\sqrt 2, \sqrt 3) \to \mathbb{Q}(\sqrt 2, \sqrt 3)$。@sec:splf-automorphisms说明没有其他的。
:::

::: pitfall pit:splf-root-of-image (像必须是像多项式的根)
根$\alpha'$必须是$m^\sigma$的根，而不是$m$的根。设$K = \mathbb{Q}(\sqrt 2)$，$\sigma$为共轭映射，$\alpha$是$m = x^2 - \sqrt 2$的根。则$m^\sigma = x^2 + \sqrt 2$。$\sigma$的延拓必须把$\alpha$映到$-\sqrt 2$的一个平方根，而不是$\pm\alpha$。如果令$\alpha \mapsto \alpha$，就会得到$\sigma(\sqrt 2) = \sigma(\alpha^2) = \alpha^2 = \sqrt 2$，矛盾。
:::

::: check chk:splf-extend
1. 有多少个同态 $\mathbb{Q}(\sqrt[4]{2}) \to \mathbb{C}$？其中像在 $\mathbb{R}$中的有多少个？
2. 设$\sigma$是$\mathbb{C}$上的复共轭，且$f = x^2 - ix - 1$。计算$f^\sigma$。
3. 有多少个同态$\mathbb{F}_4 \to \mathbb{F}_4$固定$\mathbb{F}_2$？
:::
