---
title: 从 H 到 L
---

沿特征线，$u$的值以速率$p \cdot DH(p) - H(p)$增长，速度为$q = DH(p)$。为了得到$u$的公式，我们需要把这个速率写成速度$q$的函数。对于$H = \frac12 |p|^2$，这个速率是$\frac12 |q|^2$。

设$H \colon \mathbb{R}^n \to \mathbb{R}$为凸且[超线性]{.idx}，这意味着
$$ \frac{H(p)}{|p|} \to \infty \qquad \text{as } |p| \to \infty . $$ {#eq:phj-superlinear}
函数
$$ L(q) = \max_{p \in \mathbb{R}^n} \big( p \cdot q - H(p) \big) $$ {#eq:phj-lagrangian}
这是$H$的拉格朗日函数。在凸分析中，它被称为$H$的凸共轭或勒让德变换。由定义立即得到
$$ p \cdot q \le H(p) + L(q) \qquad \text{for all } p, q \in \mathbb{R}^n . $$ {#eq:phj-young}

固定$n = 1$和$q$时，$p \cdot q - H(p)$是斜率为$q$且过原点的直线在$H$的图像上方的高度。这个高度的最大值在图像斜率为$q$处取到。如果把这条直线向下平移$L(q)$，它就从下方与图像相切，并与纵轴交于$-L(q)$。@fig:phj-duality展示了这一情形。

::: figure fig:phj-duality {fig=n9-phj-duality width=0.65}
$H(p) = \frac12 p^2 + \frac18 p^4$的图像与过原点、斜率为$q = \frac32$的直线。直线在图像上方的最大高度为$L(q) = \frac78$，在$p = 1$处取到。在这一点与图像相切的平行线与纵轴交于$-L(q)$。
:::

::: example ex:phj-powers (幂)
设 $H(p) = \frac{|p|^a}{a}$，其中 $a > 1$，并设 $b$ 是满足 $\frac1a + \frac1b = 1$ 的数。固定 $|p| = r$ 时，乘积 $p \cdot q$ 不超过 $r|q|$；当 $p$ 指向 $q$ 的方向时取等号。函数 $r|q| - \frac{r^a}{a}$ 在 $r^{a - 1} = |q|$ 处取得最大值。由此得到 $L(q) = r^a \big( 1 - \frac1a \big) = \frac{|q|^b}{b}$，因为 $r^a = |q|^{a/(a - 1)} = |q|^b$。所以 @eq:phj-young 就是杨不等式。当 $a = 2$ 时，有 $L = H$。
:::

::: proposition prop:phj-duality (L 决定 H) {lean="none: Mathlib has no Legendre transform of a convex superlinear function with the duality H = L*"}
设$H \colon \mathbb{R}^n \to \mathbb{R}$为凸且超线性的函数。

1. 对每个$q$，@eq:phj-lagrangian中的最大值都存在，且$L$是凸且超线性的函数。
2. 每一个$p$都对应一个$q$，对所有$r \in \mathbb{R}^n$成立$H(r) \ge H(p) + q \cdot (r - p)$。
3. 每个 $p$ 对应一个 $H(p) = \max_{q \in \mathbb{R}^n} \big( p \cdot q - L(q) \big)$。
:::

::: proof
首先，$\mathbb{R}^n$上的凸函数在每个球$|p| \le R$上都是利普希茨连续的，所以$H$连续。立方体$[-R - 1, R + 1]^n$包含球$|p| \le R + 1$，并且在立方体上，$H$不超过它在顶点处的最大值$M$。由凸性，$H(p) \ge 2H(0) - H(-p) \ge 2H(0) - M$在这些顶点处成立。所以在这些点上$|H| \le M'$成立。对于满足$p \ne r$的$|p|, |r| \le R$，把从$p$经过$r$的线段延长$1$。沿这条直线，$H$的差商增大，因此$\frac{H(r) - H(p)}{|r - p|} \le 2M'$。

第一部分：固定$q$时，当$|p| \to \infty$时，$p \cdot q - H(p) \le |p| \big( |q| - \frac{H(p)}{|p|} \big) \to -\infty$。因此大球外的函数值都小于$0$处的值，连续函数取得最大值。对于满足$0 \le \lambda \le 1$的$q = (1 - \lambda)q_1 + \lambda q_2$，对每个$p$，
$$ p \cdot q - H(p) = (1 - \lambda)(p \cdot q_1 - H(p)) + \lambda(p \cdot q_2 - H(p)) \le (1 - \lambda)L(q_1) + \lambda L(q_2) , $$
所以$L$是凸的。设$M > 0$和$q \ne 0$。取$p = M\frac{q}{|q|}$，得到$L(q) \ge M|q| - \max_{|p| = M} H(p)$。所以$\liminf_{|q| \to \infty} \frac{L(q)}{|q|} \ge M$，而$M$是任意的。

第二部分：如果$H$在$p$处可微，那么$q = DH(p)$成立（见@prop:ext-convex-tangent）。一般情况下，设$H_\varepsilon(r) = \int \varphi_\varepsilon(y) H(r - y) \, dy$，取磨光核$\varphi$和$0 < \varepsilon \le 1$。这个函数光滑，并且是凸函数的平均值，所以它是凸的。因此$H_\varepsilon(r) \ge H_\varepsilon(p) + q_\varepsilon \cdot (r - p)$成立，其中$q_\varepsilon = DH_\varepsilon(p)$。在$p$附近，所有$H_\varepsilon$有相同的利普希茨常数，所以向量$q_\varepsilon$有界。它们的一个序列收敛到某个向量$q$（见@thm:bolzano-weierstrass-rn）。由于$H$连续，对每个$r$，$H_\varepsilon(r) \to H(r)$成立，而不等式在取极限后仍然成立。

第三部分：由@eq:phj-young，对所有$q$，$H(p) \ge p \cdot q - L(q)$成立。设$q$为第二部分中的向量。则对所有$r$，$q \cdot r - H(r) \le q \cdot p - H(p)$成立，所以$L(q) = q \cdot p - H(p)$。这就是$H(p) = p \cdot q - L(q)$。
:::

如果$H$在$p$可导，则
$$ H(p) + L(q) = p \cdot q \quad \text{if and only if} \quad q = DH(p) , $$ {#eq:phj-equality}
因为$p \cdot q - H(p)$是$p$的凹函数，最大值在临界点处取得。所以$L(DH(p)) = p \cdot DH(p) - H(p)$就是$u$沿@eq:phj-lines的增长率，这正是我们想要的。对于非凸的$H$，第三部分不成立，因为它的右边关于$p$是凸的。

::: check chk:phj-duality
1. 求$L$，其中$H(p) = \frac12 |p|^2 + b \cdot p$，$b \in \mathbb{R}^n$固定。
2. 在存在的地方，求$L$对应的$H(p) = e^p$（$n = 1$）。为什么它对所有$q$都不存在？
:::
