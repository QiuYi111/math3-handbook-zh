---
title: 利用嵌入表示范数和迹
---

A5 通过线性映射 $x \mapsto \alpha x$(A5, @def:fext-norm-trace) 定义了 $\alpha$ 的范数和迹。对数域，还有另一种描述方式：通过嵌入到 $\mathbb{C}$ 中。它立刻显示范数和迹在域塔中的行为，本卷其余部分就采用这种形式。

对于扩张$L/K$，我们记作$\operatorname{N}_{L/K}$和$\operatorname{Tr}_{L/K}$；当底域为$\mathbb{Q}$时，记作$\operatorname{N}$和$\operatorname{Tr}$。

## 公式

::: proposition prop:nrmd-embeddings (利用嵌入表示范数和迹)
设$K \subseteq L$为数域，且$r = [L : K]$，设$\tau \colon K \to \mathbb{C}$为一个嵌入。

1. 在 $L$ 到 $\mathbb{C}$ 的嵌入中，恰好有 $r$ 个 $\sigma_1, \dots, \sigma_r$ 延拓 $\tau$。对于 $\alpha \in L$，
$$ \tau\bigl(\operatorname{N}_{L/K}(\alpha)\bigr) = \sigma_1(\alpha) \cdots \sigma_r(\alpha) , \qquad \tau\bigl(\operatorname{Tr}_{L/K}(\alpha)\bigr) = \sigma_1(\alpha) + \dots + \sigma_r(\alpha) . $$ {#eq:nrmd-embeddings}
2. 如果$F \subseteq K$是另一个数域，则$\operatorname{N}_{L/F}(\alpha) = \operatorname{N}_{K/F}\bigl(\operatorname{N}_{L/K}(\alpha)\bigr)$和$\operatorname{Tr}_{L/F}(\alpha) = \operatorname{Tr}_{K/F}\bigl(\operatorname{Tr}_{L/K}(\alpha)\bigr)$。
3. 如果$\alpha \in \mathcal{O}_L$，那么$\operatorname{N}_{L/K}(\alpha)$和$\operatorname{Tr}_{L/K}(\alpha)$都在$\mathcal{O}_K$中。
:::

::: proof
*第一部分.* 写出 $L = K(\beta)$ (A5, @thm:sepn-primitive-element)，并令 $g(x)$ 为 $\beta$ 关于 $K$ 的最小多项式，次数为 $r$。将 $\tau$ 延拓到 $L$ 的嵌入对应于多项式 $\tau g$ 在 $\mathbb{C}$ 中的根，该多项式各项系数为 $\tau(c)$，即 $g$ 中系数 $c$ 的值（A5, @thm:splf-extension）。该多项式在 $\tau(K)$ 上不可约，特征为 $0$。因此它有 $r$ 个不同的根。

设$m(x)$是$\alpha$关于$K$的最小多项式，次数为$d$，设$s = r/d$为$L$关于$K(\alpha)$的次数。作为关于$\alpha$的乘法作用的向量空间，$L$是$s$个$K(\alpha)$的和。因此，该乘法的特征多项式为$m(x)^s$，由A5可知，@prop:fext-operator-minpoly。故$\tau(\operatorname{N}_{L/K}(\alpha))$是$\tau m$根的乘积，每个根出现$s$次，迹是这些根的和。$\tau m$的每一个根都是$\alpha$在恰好一个将$K(\alpha)$嵌入并扩展$\tau$的嵌入下的像。由上述计数可知，该嵌入可扩展到$s$个$L$的嵌入。因此，列表$\sigma_1(\alpha), \dots, \sigma_r(\alpha)$中每个根恰好出现$s$次。

*第二部分.* 设 $\rho$ 是 $F$ 的嵌入。我们先把第一部分应用于 $K/F$，再应用于 $L/K$。$\rho$ 作用下$\operatorname{N}_{K/F}(\operatorname{N}_{L/K}(\alpha))$的像是若干个数 $\sigma(\alpha)$ 的乘积。该乘积对所有延拓 $\rho$ 的 $\tau$ 取乘积，并对每个 $\tau$，对所有延拓 $\tau$ 的 $\sigma$ 取乘积。这些 $\sigma$ 正是所有延拓 $\rho$ 的 $L$ 的嵌入，每个恰好一次。因此该乘积为 $\rho(\operatorname{N}_{L/F}(\alpha))$，且 $\rho$ 是单射。迹也是如此，只是把乘积换成和。

*第 3 部分。* 每个 $\sigma_i(\alpha)$ 都是同一个首一整系数多项式的根，$\alpha$ 也是。此类数的和与积都在 $\mathbb{Z}$ 上整（A7，@prop:intx-tower）。因此，$\tau(\operatorname{N}_{L/K}(\alpha))$ 在 $\mathbb{Z}$ 上整；由于 $\tau$ 是单射，作为 $K$ 的元素的 $\operatorname{N}_{L/K}(\alpha)$ 也是单射。迹的情形同样如此。
:::

::: lean prop:nrmd-embeddings
:::

对于在 $\mathbb{Q}$ 上次数为 $n$、嵌入为 $\sigma_1, \dots, \sigma_n$ 的 $K$，这表示
$$ \operatorname{N}(\alpha) = \prod_{i=1}^n \sigma_i(\alpha) , \qquad \operatorname{Tr}(\alpha) = \sum_{i=1}^n \sigma_i(\alpha) , $$ {#eq:nrmd-absolute}
*$K$的整数，其范数和迹都在 $\mathbb{Z}$ 中*，因为$\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$。

::: example ex:nrmd-tower (分两步求范数)
设 $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$、$K = \mathbb{Q}(\sqrt 2)$ 和 $\alpha = 1 + \sqrt 2 + \sqrt 3$。固定 $\sqrt 2$ 的 $L$ 的嵌入把 $\sqrt 3$ 映到 $\sqrt 3$ 或 $-\sqrt 3$。所以
$$ \operatorname{N}_{L/K}(\alpha) = (1 + \sqrt 2)^2 - 3 = 2\sqrt 2 , \qquad \operatorname{N}(\alpha) = \operatorname{N}_{K/\mathbb{Q}}(2\sqrt 2) = -8 , $$
这与A5 中的@ex:fext-norms一致。对于迹，$\operatorname{Tr}_{L/K}(\alpha) = 2 + 2\sqrt 2$和$\operatorname{Tr}(\alpha) = 4$。

范数取决于数域。对于$\sqrt 2$，在$K$中是$-2$，在$L$中是$4$。
:::

## 具有给定范数的整数

对于$K = \mathbb{Q}(\sqrt 2)$和$\alpha = x + y\sqrt 2$在$\mathcal{O}_K = \mathbb{Z}[\sqrt 2]$中的情形，范数是$x^2 - 2y^2$。因此，范数满足$\lvert\operatorname{N}(\alpha)\rvert = m$的整数就是两条双曲线$x^2 - 2y^2 = m$和$x^2 - 2y^2 = -m$上的格点。在@fig:nrmd-norm-form中，$m = 1$、$2$和$7$对应的曲线上有点，它们之间也有没有点的曲线。例如，对于整数$x$和$y$，$x^2 - 2y^2$永远不等于$3$或$-3$。模3时，$x^2 + y^2 = 0$会推出$x = y = 0$，于是9会整除范数。

::: figure fig:nrmd-norm-form {fig=t2-nrmd-norm-form width=0.8}
曲线$\lvert x^2 - 2y^2\rvert = 1$、$2$和$7$及其格点$(x, y)$。点$(x, y)$代表 $\mathbb{Q}(\sqrt 2)$ 的整数$x + y\sqrt 2$。对应$m = 1$的曲线上的点是单位。
:::

$m = 1$的点是$1$、$1 + \sqrt 2$、$3 + 2\sqrt 2$及其他点，它们都是单位。这是一个普遍事实，也是范数找到单位的原因。

::: proposition prop:nrmd-units (单位满足范为 1 或 -1)
设$\alpha$是$\mathcal{O}_K$中的一个非零元素。

1. 数$\operatorname{N}(\alpha)/\alpha$在$\mathcal{O}_K$中。所以$\alpha$在$\mathcal{O}_K$中整除$\operatorname{N}(\alpha)$。
2. $\alpha$是$\mathcal{O}_K$的单位，当且仅当$\operatorname{N}(\alpha)$是$1$或$-1$。
:::

::: lean prop:nrmd-units
:::

证明是 @exr:nrmd-units。对于 $\alpha = 1 + \sqrt 2$，范数是 $-1$，逆是 $-(1 - \sqrt 2) = \sqrt 2 - 1$。在 $\mathbb{Q}(\sqrt[3]{2})$中，有 $\theta = \sqrt[3]{2}$，A5，@exr:fext-norm-cubic，得到范数
$$ \operatorname{N}(a + b\theta + c\theta^2) = a^3 + 2b^3 + 4c^3 - 6abc . $$ {#eq:nrmd-cubic-form}
所以$\theta - 1$是一个单位，因为它的范数是$-1 + 2 = 1$。它的逆是$1 + \theta + \theta^2$，由$(\theta - 1)(1 + \theta + \theta^2) = \theta^3 - 1 = 1$可知。

::: pitfall pit:nrmd-norm-one (范数1并不能构成单位。)
该命题针对$\mathcal{O}_K$的元素。$\mathbb{Q}(i)$中的数$(3 + 4i)/5$的范数为$1$，但它的迹为$\tfrac65$，因此它不是整数。

在次数为 3 的情况下，仅范数和迹都是整数还不够。设$\beta$为$x^3 + \tfrac12 x - 1$的一个根。该多项式不可约，因为$2x^3 + x - 2$没有有理根。$\beta$的范数是$1$，迹是$0$，但系数$\tfrac12$表明$\beta$不是整数。特征多项式的所有系数都必须属于$\mathbb{Z}$。
:::

::: check chk:nrmd-norm
1. 求$\operatorname{N}(2 - \sqrt 7)$和$\operatorname{Tr}(2 - \sqrt 7)$，分别在$\mathbb{Q}(\sqrt 7)$中和$\mathbb{Q}(\sqrt 7, i)$中。
2. $5 + 2\sqrt 6$是$\mathbb{Z}[\sqrt 6]$的单位吗？如果是，给出它的逆元。
3. 设$\alpha \in \mathcal{O}_K$在次数为$3$的域中范数为$6$。哪个整数是$6/\alpha$的范数？
4. 设$\theta = \sqrt[3]{2}$。数$1 + \theta$、$1 + \theta + \theta^2$和$1 - \theta^2$中，哪些是单位？
:::
