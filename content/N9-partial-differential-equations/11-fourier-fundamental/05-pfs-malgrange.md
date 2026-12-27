---
title: 每一个常系数方程
---

## 离开零点

符号的零点位于实点$\xi$上。乘以指数函数可使算子远离这些零点（@fig:pfs-shift）。对$\lambda \in \mathbb{R}$、$\eta \in \mathbb{R}^n$以及分布$T$，乘积法则给出$\partial_l (e^{\lambda\eta \cdot x} T) = e^{\lambda\eta \cdot x} (\partial_l + \lambda\eta_l) T$。反复使用，得到
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = e^{\lambda\eta \cdot x} \, P(\partial + \lambda\eta) T . $$ {#eq:pfs-shift}
$P(\partial + \lambda\eta)$的符号是$P(2\pi i\xi + \lambda\eta)$。一般地，它对每个$\lambda$仍有零点，但这些零点构成测度为$0$的集合。瓦格纳不取@wagner2009的倒数，而取模为$1$的商$\overline{P}/P$，这会留下误差；他把$\lambda$的若干个值组合起来，使误差相互抵消。

::: lemma lem:pfs-weights (权重)
设$\lambda_0, \dots, \lambda_m$为互不相同的实数，令$a_j = \prod_{l \ne j} \frac{1}{\lambda_j - \lambda_l}$，其中$0 \le l \le m$。则当$q = 0, \dots, m - 1$时$\sum_{j=0}^m a_j \lambda_j^q = 0$成立，并且$\sum_{j=0}^m a_j \lambda_j^m = 1$成立。
:::

::: proof
设$Q$为次数不超过$m$的多项式。则$Q(\lambda) = \sum_j Q(\lambda_j) \prod_{l \ne j} \frac{\lambda - \lambda_l}{\lambda_j - \lambda_l}$成立，因为两边次数都不超过$m$，且在$m + 1$个点上相等。右边$\lambda^m$项的系数是$\sum_j a_j Q(\lambda_j)$。取$Q(\lambda) = \lambda^q$。
:::

::: lean lem:pfs-weights
:::

## 定理

::: theorem thm:pfs-malgrange (Malgrange-Ehrenpreis 定理) {lean="none: Mathlib 没有 Malgrange-Ehrenpreis 定理，也没有算子 P(D) on distributions"}
设$P$是$n$元复系数多项式，且不是零多项式。则$P(\partial)$有基本解$E \in \mathcal{D}'(\mathbb{R}^n)$。

设$m$是$P$的次数，$P_m = \sum_{|\alpha| = m} a_\alpha z^\alpha$。选取$\eta \in \mathbb{R}^n$使$P_m(\eta) \ne 0$，再取互不相同的实数$\lambda_0, \dots, \lambda_m$，以及@lem:pfs-weights的权重$a_j$。那么
$$ E = \frac{1}{\overline{P_m(2\eta)}} \sum_{j=0}^m a_j \, e^{\lambda_j \eta \cdot x} \, T_j , \qquad \hat T_j(\xi) = \frac{\overline{P(2\pi i\xi + \lambda_j\eta)}}{P(2\pi i\xi + \lambda_j\eta)} , $$ {#eq:pfs-wagner}
是一个基本解。
:::

第一个命题是**Malgrange-Ehrenpreis 定理**，N7 陈述了它但没有证明（@thm:lcvx-malgrange-ehrenpreis）。对零多项式它不成立，因为$0 \ne \delta$。

::: proof
计划：$P(\partial)$中对应项$j$是关于$\lambda_j$的多项式，权重会消去它的低次项。

*第1步：非零多项式在$\mathbb{R}^n$上的零点集测度为$0$。* 当$n = 1$时，零点只有有限个。当$n > 1$时，按$\xi_n$的幂次整理这个多项式。其中某个系数是关于$\xi_1, \dots, \xi_{n-1}$的非零多项式。由归纳法，它只在$\mathbb{R}^{n-1}$的一个零测集上等于$0$。对其余每个$(\xi_1, \dots, \xi_{n-1})$，零点$\xi_n$只有有限个，由富比尼定理可得测度为$0$。特别地，存在$\eta$使得$P_m(\eta) \ne 0$。

*第二步：分母。* 固定 $\lambda \in \mathbb{R}$。函数 $p(\xi) = P(2\pi i\xi + \lambda\eta)$是关于 $\xi$的多项式。其次数为 $m$的部分是 $(2\pi i)^m P_m(\xi)$，因此 $p$不是零多项式，其零点的测度为 $0$。

*第3步：公式有意义。* 由第2步，商式$\bar p/p$几乎处处有定义。它可测，且模为$1$。因此它是缓增分布（@prop:tdis-examples），也是一个缓增分布的变换（@thm:tdis-isomorphism），其中$T_j \in \mathcal{S}'(\mathbb{R}^n)$。由于$e^{\lambda_j\eta \cdot x}$光滑，$e^{\lambda_j\eta \cdot x} T_j$是分布。一般情况下它不是缓增的。

*第4步：一项。* 固定 $j$，写出 $\lambda = \lambda_j$ 和 $T = T_j$。由 @eq:pfs-symbol 知，$P(\partial + \lambda\eta)T$ 的变换几乎处处为 $p \cdot \frac{\bar p}{p} = \bar p$。令 $\overline P$ 为系数是 $P$ 的共轭的多项式。由于 $\xi$、$\lambda$ 和 $\eta$ 为实数，故 $\bar p(\xi) = \overline P(-2\pi i\xi + \lambda\eta)$。这是 $\overline P(-\partial + \lambda\eta)$ 的符号，且 $\hat\delta = 1$。因此 $P(\partial + \lambda\eta)T = \overline P(\lambda\eta - \partial)\delta$。

由@eq:pfs-shift，$P(\partial)(e^{\lambda\eta \cdot x}T) = e^{\lambda\eta \cdot x} \, \overline P(\lambda\eta - \partial)\delta$。我们将指数移到右边。根据分布的乘积法则$e^{\lambda\eta \cdot x} (\lambda\eta_l - \partial_l) S = (2\lambda\eta_l - \partial_l)(e^{\lambda\eta \cdot x} S)$，对每个分布$S$。另外$e^{\lambda\eta \cdot x} \delta = \delta$。因此
$$ P(\partial) \big( e^{\lambda\eta \cdot x} T \big) = \overline P(2\lambda\eta - \partial) \delta . $$ {#eq:pfs-one-term}

*第5步：求和。* 右边是关于 $\lambda$ 的次数不超过 $m$ 的多项式，其系数是分布。幂次 $\lambda^m$ 只来自 $\overline{a_\alpha} (2\lambda\eta)^\alpha$ 中满足 $|\alpha| = m$ 的项。因此其系数为 $\overline{P_m(2\eta)} \, \delta$，其中包含 $P_m(2\eta) = 2^m P_m(\eta) \ne 0$。我们将其乘以 $a_j$，并对 $j$ 求和。根据 @lem:pfs-weights，仅保留 $\lambda^m$ 的系数。因此得到 $P(\partial)E = \delta$。
:::

::: figure fig:pfs-shift {fig=n9-pfs-shift width=0.75}
算子$\frac{d^2}{dx^2} + 1$，取$\eta = 1$。当$\xi$取遍$\mathbb{R}$时，点$s = 2\pi i\xi + \lambda$沿竖直线$\operatorname{Re} s = \lambda$移动。直线$\lambda = 0$包含$s^2 + 1$的两个零点$\pm i$。三条直线$\lambda = 1, 2, 3$避开了这两个零点，它们的权重分别是$\frac12$、$-1$和$\frac12$。
:::

::: example ex:pfs-wagner (瓦格纳关于直线上两个算子的公式)
设$\eta = 1$，且所有$\lambda_j$为正数。对于$\lambda > 0$和$s = 2\pi i\xi + \lambda$，函数$\frac1s$是$H(x)e^{-\lambda x}$的变换。

取$P(\partial) = \frac{d}{dx}$，其中$m = 1$且$\overline{P_1(2)} = 2$。于是$\bar s = 2\lambda - s$，且$\bar s/s = -1 + \frac{2\lambda}{s}$。因此$e^{\lambda x} T = -\delta + 2\lambda H(x)$。权重消去$-\delta$，再由@eq:pfs-wagner得到$E = \frac12 \cdot 2H = H$。

取$P(\partial) = \frac{d^2}{dx^2} + 1$，其中$m = 2$且$\overline{P_2(2)} = 4$。$s^2 + 1$的共轭是$(2\lambda - s)^2 + 1$，所以商为$1 + \frac{4\lambda^2 - 4\lambda s}{s^2 + 1}$。函数$\frac{1}{s^2 + 1}$和$\frac{s}{s^2 + 1}$分别是$e^{-\lambda x} H(x) \sin x$和$e^{-\lambda x} H(x) \cos x$的变换。因此$e^{\lambda x} T = \delta + 4\lambda^2 H(x) \sin x - 4\lambda H(x) \cos x$。只有$\lambda^2$保留下来，且$E = H(x) \sin x$。这就是@ex:pfs-oscillator的解。

如果所有$\lambda_j$都是负数，我们会得到$-H(-x) \sin x$。因此，结果取决于$\lambda_j$的选择。
:::

由@prop:lcvx-solve可知，每个方程$P(\partial)u = f$（其中$P \ne 0$且$f \in C_c^\infty(\mathbb{R}^n)$）在$\mathbb{R}^n$上都有光滑解。该解不一定是缓增的。已知缓增基本解总是存在的，这是赫尔曼德@hormander1958和武卡谢维奇@lojasiewicz1959的一个较难的定理，我们不多加使用。对于变系数情形，该定理不成立，甚至在阶数为$1$时就不成立（@exr:pfs-lewy1957）。

::: algorithm alg:pfs-wagner (瓦格纳公式中的权重)
输入：互不相同的实数$\lambda_0, \dots, \lambda_m$。输出：权重$a_0, \dots, a_m$。

1. 对每个$j$，从$a_j = 1$开始，对每个$l \ne j$除以$\lambda_j - \lambda_l$。
2. 验证$\sum_j a_j\lambda_j^q$在$q < m$时为$0$，在$q = m$时为$1$（精确到舍入误差）。
:::

```go file=examples/N9/fourier/fourier.go region=wagner
// Weights returns the numbers a_j, the product of 1/(x_j - x_l) over l != j.
func Weights(x []float64) []float64 {
    a := make([]float64, len(x))
    for j := range x {
        a[j] = 1
        for l := range x {
            if l != j {
                a[j] /= x[j] - x[l]
            }
        }
    }
    return a
}
```

这些权重符号不同且可能很大，因此数值$\lambda_j$不应彼此接近。

::: check chk:pfs-malgrange
1. @eq:pfs-wagner对$m = 0$给出什么，即$P = c \ne 0$？
2. 对于$P(\partial) = \partial_t^2 - \Delta$在$\mathbb{R}^n \times \mathbb{R}$上的情况，我们可以取$\eta = (e_1, 1)$吗？给出一个被允许的$\eta$。
3. 证明中为何使用系数为常数这一条件？
:::
