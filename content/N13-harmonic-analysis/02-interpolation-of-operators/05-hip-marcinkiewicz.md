---
title: 马尔钦凯维奇定理
---

最大函数$M$满足$\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$，并在$L^1$上具有弱界。它不是线性的，且在$L^1$上没有强界，因此@thm:hip-riesz-thorin对其无言。但它具有一种较弱的性质。

::: definition def:hip-sublinear (亚线性算子) {lean="none: Mathlib states this property inside single theorems and has no name for it"}
设$T$把$X$上可测函数构成的线性空间$D$映到$Y$上的可测函数。若对一切$f, g \in D$和一切标量$c$，都有$|T(f + g)| \le |Tf| + |Tg|$和$|T(cf)| = |c| \, |Tf|$几乎处处成立，则称$T$是**次线性的**。
:::

每个线性算子都是次线性的。可数多个线性算子的上确界$\sup_j |T_j f|$若几乎处处有限，也是次线性的。

::: theorem thm:hip-marcinkiewicz (马尔钦凯维奇插值定理) {lean="none: new; the Carleson project has a version, but Mathlib does not"}
设$\mu$和$\nu$是$\sigma$-有限的，设$1 \le p_0 \le q_0 \le \infty$和$1 \le p_1 \le q_1 \le \infty$，并设$q_0 \ne q_1$。设$T$是$L^{p_0}(\mu) + L^{p_1}(\mu)$上的次线性算子，是弱$(p_0, q_0)$型，常数为$M_0$，也是弱$(p_1, q_1)$型，常数为$M_1$。对$0 < \theta < 1$，设$p$和$q$如@eq:hip-theta中所述。则
$$ \lVert Tf \rVert_q \le C \, M_0^{1 - \theta} M_1^{\theta} \, \lVert f \rVert_p \quad (f \in L^p(\mu)) , \qquad C = 2 \bigg( \frac{q \, r_0}{|q - q_0|} + \frac{q \, r_1}{|q - q_1|} \bigg)^{1/q} , $$ {#eq:hip-marcinkiewicz}
其中$r_j = \frac{q_j}{p_j}$，并略去指数为$q_j = \infty$的项。
:::

如同开头所述，我们在高度 $A$（@fig:hip-marcinkiewicz）处截取 $f$，并为每部分使用一个弱界。不同之处在于，$A$ 依赖于我们测量 $Tf$ 的高度 $\alpha$。

::: figure fig:hip-marcinkiewicz {fig=n13-hip-marcinkiewicz width=0.95}
函数$f(x) = x^{-1/2}$定义在$(0, 6)$上，在高度$A = 1$处截断。大部分$g$无界，但只在$(0, 1)$上不为零，其积分为$2$。小部分$h$至多为$A$。
:::

::: proof
*归一化。* 我们可以假设$M_0, M_1 > 0$：取更大的常数也可以，最后再让它们趋于$M_j$。将$T$换成$sT$，将$\nu$换成$c \nu$，其中$s, c > 0$。这会把弱常数$M_j$变为$s c^{1/q_j} M_j$，并把$T$的范数从$L^p$变为$L^q$，乘以因子$s c^{1/q}$。由于$q_0 \ne q_1$，我们可以先选$c$，再选$s$，使$s c^{1/q_j} M_j = 1$对$j = 0, 1$成立。于是$s c^{1/q} = M_0^{\theta - 1} M_1^{-\theta}$。所以只需对$M_0 = M_1 = 1$以及$\lVert f \rVert_p = 1$证明该定理。

由于$q$严格介于$q_0$和$q_1$之间，所以它有限，$p \le q$也有限。对$|Tf|^q$应用分层公式，并记@def:hmx-distribution的分布函数为$d_{Tf}(\alpha) = \nu\{ |Tf| > \alpha \}$，得
$$ \lVert Tf \rVert_q^q = q \int_0^\infty \alpha^{q-1} d_{Tf}(\alpha) \, d\alpha = 2^q \, q \int_0^\infty \alpha^{q-1} d_{Tf}(2\alpha) \, d\alpha . $$ {#eq:hip-layer}

*$p_0 = p_1$的情形。* 这里$p = p_0$，且$d_{Tf}(\alpha) \le \min(\alpha^{-q_0}, \alpha^{-q_1})$。若某个$q_j = \infty$，则$|Tf| \le 1$，且对$\alpha \ge 1$有$d_{Tf}(\alpha) = 0$。在@eq:hip-layer的第一种形式中沿$\alpha = 1$截断，得到$\lVert Tf \rVert_q^q \le \frac{q}{|q - q_0|} + \frac{q}{|q - q_1|}$，不含指数为无穷的$q_j$项。这至多为$C^q$，因为$r_j \ge 1$。

*截断。* 现在设$p_0 < p_1$；否则交换两个端点。对$\alpha > 0$，令$A = \alpha^\sigma$，其中实数$\sigma \ne 0$待定，在下面选取。令$g = f$在$|f| > A$处，其余处为$g = 0$，并令$h = f - g$。置
$$ G_0(\alpha) = \int_{\{|f| > A\}} |f|^{p_0} \, d\mu \le A^{p_0 - p} , \qquad G_1(\alpha) = \int_{\{|f| \le A\}} |f|^{p_1} \, d\mu \le A^{p_1 - p} \quad (p_1 < \infty) . $$
这两个界成立，因为在$G_j$的集合上$|f|^{p_j} \le A^{p_j - p} |f|^p$，且$\lVert f \rVert_p = 1$。所以$g \in L^{p_0}$和$h \in L^{p_1}$。由$|Tf| \le |Tg| + |Th|$得
$$ d_{Tf}(2\alpha) \le d_{Tg}(\alpha) + d_{Th}(\alpha) . $$ {#eq:hip-split}

*$q_0, q_1 < \infty$的情形。* 那么$p_1 < \infty$。弱型估计给出$d_{Tg}(\alpha) \le \alpha^{-q_0} G_0(\alpha)^{r_0}$和$d_{Th}(\alpha) \le \alpha^{-q_1} G_1(\alpha)^{r_1}$。所以由@eq:hip-split得$d_{Tf}(2\alpha) \le \alpha^{-q_0} G_0(\alpha)^{r_0} + \alpha^{-q_1} G_1(\alpha)^{r_1}$。函数$G_j$关于$\alpha$单调，所以可测。我们需要$G_j$的一次幂。由于$r_j \ge 1$和$G_j \le A^{p_j - p}$，有$G_j^{r_j} \le A^{(p_j - p)(r_j - 1)} G_j$。因此由托内利定理，
$$ \int_0^\infty \alpha^{q-1-q_0} G_0(\alpha)^{r_0} \, d\alpha \le \int_X |f|^{p_0} \int_{\{ \alpha : \, \alpha^\sigma < |f| \}} \alpha^{e_0 - 1} \, d\alpha \, d\mu , \qquad e_0 = q - q_0 + \sigma (p_0 - p)(r_0 - 1) . $$
我们希望结果形如$\int |f|^p \, d\mu = 1$的倍数。若$\sigma > 0$，内层积分在$(0, |f|^{1/\sigma})$上；若$\sigma < 0$，则在$(|f|^{1/\sigma}, \infty)$上。当$e_0$与$\sigma$同号时，它等于$\frac{1}{|e_0|} |f|^{e_0/\sigma}$。所以需要$e_0 = \sigma (p - p_0)$，这意味着$q - q_0 = \sigma r_0 (p - p_0)$。此时$e_0 = \frac{q - q_0}{r_0}$与$\sigma$同号，积分值为$\frac{r_0}{|q - q_0|}$。同样，含$G_1$的积分至多为
$$ \int_X |f|^{p_1} \int_{\{ \alpha : \, \alpha^\sigma \ge |f| \}} \alpha^{e_1 - 1} \, d\alpha \, d\mu = \frac{r_1}{|q - q_1|} , \qquad \text{if} \quad q - q_1 = \sigma \, r_1 \, (p - p_1) . $$
对$\sigma$的两个条件合起来说明
$$ \sigma = \frac{q}{p} \cdot \frac{\frac{1}{q_j} - \frac1q}{\frac{1}{p_j} - \frac1p} \qquad (j = 0, 1) . $$ {#eq:hip-sigma}
这两个商相等，因为三点$(\frac1p, \frac1q)$和$(\frac{1}{p_j}, \frac{1}{q_j})$共线。所以存在满足两式的$\sigma$，且$\sigma \ne 0$，因为$q_0 \ne q_1$。由@eq:hip-layer及$d_{Tf}(2\alpha)$的界，得$\lVert Tf \rVert_q^q \le 2^q q \big( \frac{r_0}{|q - q_0|} + \frac{r_1}{|q - q_1|} \big) = C^q$。

*$q_1 = \infty$的情形。* 我们仍从@eq:hip-sigma取$\sigma$。对$j = 1$，它给出$\sigma = \frac{p_1}{p_1 - p}$；且当$p_1 = \infty$时$\sigma = 1$。所以当$p_1 < \infty$时$\lVert h \rVert_{p_1} \le A^{(p_1 - p)/p_1} = \alpha$，当$p_1 = \infty$时$|h| \le A = \alpha$。故$|Th| \le \alpha$几乎处处成立，且$d_{Th}(\alpha) = 0$。含$G_0$的项同前，因为$q_0 < \infty$。

*$q_0 = \infty$的情形。* 现在@eq:hip-sigma在$j = 0$时给出$\sigma = -\frac{p_0}{p - p_0}$，所以$\lVert g \rVert_{p_0} \le A^{(p_0 - p)/p_0} = \alpha$和$d_{Tg}(\alpha) = 0$。含$G_1$的项同前，因为$q_1 < \infty$，所以$p_1 < \infty$。
:::

这是**马尔钦克维奇插值定理**。它允许使用弱估计、次线性算子和实数标量。代价是常数$C$以及条件$p_j \le q_j$。

## 常数的大小

在端点附近，$C$的增长方式为$|q - q_j|^{-1/q}$。如果该端点处没有强界，它一定趋于$\infty$。对于端点$(1, 1)$和$(2, 2)$，常数为
$$ C(p) = 2 \Big( \frac{p}{p - 1} + \frac{p}{2 - p} \Big)^{1/p} \qquad (1 < p < 2) . $$
@fig:hip-constant说明了这一点。它在$p = 1.1$处为$19.469$，在$p = \frac43$处为$7.6673$。傅里叶变换的端点是$(1, \infty)$和$(2, 2)$。在$p = \frac43$处，该定理给出它的常数为$2 \cdot 2^{1/4} = 2.3784$；而在直线上，真正的常数是$0.9367$。

::: figure fig:hip-constant {fig=n13-hip-constant width=0.7}
端点$(1, 1)$和$(2, 2)$的常数$C(p)$。最小值$6.5275$出现在$p = 1.567$。
:::

::: example ex:hip-maximal (最大函数)
算子$M$是次线性的。它是弱型$(1, 1)$的算子，常数为$3^n$（@thm:ldiff-maximal-inequality）；它也是$(\infty, \infty)$型算子，常数为$1$。这里$r_0 = 1$，省略了第二项，且$1 - \theta = \frac1p$。因此，当$1 < p < \infty$时，有$\lVert Mf \rVert_p \le 2 (3^n p')^{1/p} \lVert f \rVert_p$，这就是@prop:ldiff-maximal-lp的估计。

$p \to 1$时增长的量级是正确的。在直线上，令$f = 1_{[-1, 1]}$。当$|x| > 1$时，以$x$为中心的最优区间会到达$[-1, 1]$的远端，因此$Mf(x) = \frac{1}{1 + |x|}$。由此得到$\lVert Mf \rVert_p^p \ge 2 \int_1^\infty (1 + x)^{-p} \, dx = \frac{2^{2-p}}{p - 1}$，而$\lVert f \rVert_p^p = 2$。参见@exr:hip-maximal。
:::

## 假设

::: example ex:hip-limits (去掉假设条件后会出现什么错误)
*指数相等，即$q_0 = q_1$。* 在$(0, 1)$上设$Tf(y) = y^{-1/q} \int_0^1 f \, dx$，其中$1 \le q < \infty$。由于$\lVert y^{-1/q} \rVert_{q,\infty} = 1$且$|\int f| \le \lVert f \rVert_p$，因此对每个$p \ge 1$，$T$都是弱型$(p, q)$的算子。但$y^{-1/q}$不属于$L^q$，所以对任何$p$，$T$都不是$(p, q)$型算子。

*指数的 $q_j < p_j$。在 $(0, \infty)$ 中令 $Tf(x) = x^{-1/s} f(x)$ 与 $1 < s < \infty$。对于 $s' \le p < \infty$，令 $\frac1r = \frac1p + \frac1s$。那么 $T$ 对每个这样的 $p$ 是弱型 $(p, r)$，但对任何 $(p, r)$ 都不是该类型。下面第三个问题要求给出证明。*
:::

::: check chk:hip-marcinkiewicz
1. 一个次线性算子具有弱型$(1, 1)$和弱型$(3, 3)$，即分别属于这两个弱型。对于哪些$p$，它是$(p, p)$型算子？
2. 一个亚线性算子是弱类型 $(1, 2)$ 且为类型 $(2, \infty)$，两者均有常数 $1$。求 $p$、$q$ 和 $C$ 在 $\theta = \frac12$ 处的值。
3. 证明@ex:hip-limits中的最后一条结论。针对弱型估计，在$x^{-1/s} > t$处截断，并在$(e, \infty)$上应用$f(x) = x^{-1/p} (\log x)^{-1/r}$。
:::
