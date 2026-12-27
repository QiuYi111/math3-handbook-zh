---
title: 光滑分解
---

我们现在把$\mathbb{R}^n$上的函数分成若干部分，每部分对应一个频率倍频程。尖锐的切割$1_{\{2^j \le |\xi| < 2^{j+1}\}}$其核衰减缓慢，在高维情形下，当$p \ne 2$时，它在$L^p$上甚至无界（第12章）。所以我们用相互重叠的光滑函数来切割。

令 $\eta(s) = e^{-1/s}$ 对应 $s > 0$，且 $\eta(s) = 0$ 对应 $s \le 0$。我们固定定义在 $\mathbb{R}^n$ 上的 Schwartz 函数 $\Phi$，其变换为
$$ \hat\Phi(\xi) = \frac{\eta(2 - |\xi|)}{\eta(2 - |\xi|) + \eta(|\xi| - 1)} , \qquad \text{and} \quad \hat\psi(\xi) = \hat\Phi(\xi) - \hat\Phi(2\xi) . $$ {#eq:hlp-cutoff}
所以$\hat\Phi$是光滑且径向的，取值于$[0, 1]$。它在$|\xi| \le 1$处为$1$，在$|\xi| \ge 2$处为$0$，且$\hat\psi \ge 0$在$\frac12 \le |\xi| \le 2$之外为$0$。$\Phi$和$\psi$都是实数且为偶函数。我们仅使用这些性质，因此只要满足这些条件的其他选择都会得到具有不同常数的相同定理。

::: definition def:hlp-pieces (片段) {lean="none: Mathlib has no Littlewood-Paley decomposition"}
对于$f \in L^p(\mathbb{R}^n)$与$1 \le p \le \infty$及$j \in \mathbb{Z}$，设
$$ \Delta_j f = f * \psi_{2^{-j}} , \qquad \Delta_{<j} f = f * \Phi_{2^{1-j}} . $$ {#eq:hlp-pieces}
族$(\Delta_j f)_{j \in \mathbb{Z}}$是$f$的**利特伍德-帕莱伊分解**。
:::

$\Delta_j$的符号是$\hat\psi(2^{-j} \xi)$，它位于$2^{j-1} \le |\xi| \le 2^{j+1}$中。$\Delta_{<j}$的符号是$\hat\Phi(2^{1-j} \xi)$。当$|\xi| \le 2^{j-1}$时它为$1$，当$|\xi| \ge 2^j$时它为$0$。对$i \le k < j$求和时，前几个符号相消（望远镜求和）：
$$ \sum_{k=i}^{j-1} \hat\psi(2^{-k} \xi) = \hat\Phi(2^{1-j} \xi) - \hat\Phi(2^{1-i} \xi) . $$ {#eq:hlp-telescope}
对于$\xi \ne 0$，当$j \to \infty$和$i \to -\infty$（@fig:hlp-partition）时，右边趋近于$1 - 0$。

::: figure fig:hlp-partition {fig=n13-hlp-partition width=0.95}
在对数尺度上，$\hat\psi(2^{-j} \xi)$表示$j = 0, \dots, 4$的符号，$\Delta_{<0}$的符号用虚线表示。在每个点$\xi \ne 0$处，至多有两个符号不为$0$，所有符号之和为$1$。
:::

与$\psi_t$和$\Phi_t$的卷积在每个$x$处有定义，并且光滑。核是施瓦茨函数，因此@thm:hmx-majorant给出一个只依赖于$n$的常数$C$，使得
$$ |\Delta_j f(x)| + |\Delta_{<j} f(x)| \le C \, Mf(x) \qquad \text{for all } j \text{ and } x . $$ {#eq:hlp-pieces-maximal}

::: proposition prop:hlp-decomposition (各部分相加) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
设 $f \in L^p(\mathbb{R}^n)$ 与 $1 \le p \le \infty$。

1. $\Delta_{<j} f - \Delta_{<i} f = \sum_{k=i}^{j-1} \Delta_k f$ 处处适用，对于 $i < j$。
2. $\Delta_{<j} f \to f$ 几乎处处成立于 $j \to \infty$，且在 $L^p$ 中若 $p < \infty$ 成立。因此 $f = \Delta_{<0} f + \sum_{j \ge 0} \Delta_j f$ 几乎处处成立。
3. 若$p < \infty$，则$\Delta_{<j} f \to 0$在$j \to -\infty$上处处成立，且在$L^p$中若$1 < p < \infty$。所以$f = \sum_{j \in \mathbb{Z}} \Delta_j f$几乎处处在$p < \infty$上成立，且在$L^p$中于$1 < p < \infty$成立。
:::

::: proof
*第一部分.* 由@eq:hlp-telescope和@thm:ftr-inversion得$\Phi_{2^{1-j}} - \Phi_{2^{1-i}} = \sum_k \psi_{2^{-k}}$。取与$f$的卷积。

*第二部分.* 如$\int \Phi \, dx = \hat\Phi(0) = 1$和$|\Phi| \le C P_1$利用泊松核，我们有
$$ |f * \Phi_t(x) - f(x)| \le \int |\Phi_t(x - z)| \, |f(z) - f(x)| \, dz \le C \int P_t(x - z) \, |f(z) - f(x)| \, dz . $$
@thm:hmx-fatou第2部分的证明表明，在$f$的每个勒贝格点处，最后一个积分当$t \to 0$时趋于$0$。当$p < \infty$时，闵可夫斯基积分不等式给出$\lVert f * \Phi_t - f \rVert_p \le \int |\Phi(y)| \, \lVert f(\cdot - ty) - f \rVert_p \, dy$。由@prop:lsp-translation和控制收敛定理，这趋于$0$。

*第三部分.* 现在 $t = 2^{1-j} \to \infty$。由霍尔德不等式 $|f * \Phi_t(x)| \le \lVert f \rVert_p \lVert \Phi_t \rVert_{p'} = t^{-n/p} \lVert f \rVert_p \lVert \Phi \rVert_{p'} \to 0$。令 $1 < p < \infty$。对于 $g \in C_c(\mathbb{R}^n)$，@cor:hip-young给出 $\lVert g * \Phi_t \rVert_p \le \lVert g \rVert_1 \lVert \Phi_t \rVert_p = t^{-n/p'} \lVert g \rVert_1 \lVert \Phi \rVert_p \to 0$。由于 $C_c(\mathbb{R}^n)$在 $L^p$中稠密，且 $\lVert f * \Phi_t \rVert_p \le \lVert \Phi \rVert_1 \lVert f \rVert_p$对所有 $t$成立，因此该极限对每一个 $f \in L^p$也成立。
:::

第3部分的极限可能在端点处失效。对于$f = 1$，所有$\Delta_j f$都是$0$，因为$\int \psi \, dx = \hat\psi(0) = 0$。因此，对于有界函数，我们需要下部部分$\Delta_{<0} f$。对于$f \in L^1$，每个$\Delta_j f$的积分是$0$，所以对$\mathbb{Z}$求和不可能在$L^1$中收敛到$f$，如果$\int f \, dx \ne 0$。

::: example ex:hlp-sign (跳跃的组成部分)
设$n = 1$，$f = \operatorname{sgn}$。由于$\int \psi \, dx = 0$，
$$ \Delta_j \operatorname{sgn}(x) = G(2^j x) , \qquad G(x) = \int \operatorname{sgn}(x - y) \psi(y) \, dy = 2 \int_{-\infty}^x \psi(y) \, dy . $$ {#eq:hlp-sign}
所有片段形状相同，上确界也相同，对我们的$\psi$来说为$0.4149$。函数$G$是奇函数，且是施瓦茨函数。所以$\Delta_j \operatorname{sgn}$集中在$0$附近，尺度为$2^{-j}$，而在固定的$x \ne 0$处，各片段衰减得比$2^{-j}$的任何幂都快。
:::

这些片段显示了$f$在何处不光滑。@fig:hlp-pieces展示了一个有尖点的函数。在那一点，各片段的大小为$2^{-j}$。

::: figure fig:hlp-pieces {fig=n13-hlp-pieces width=0.95}
一个周期为$1$的函数，在$x = \frac14$处有拐角，在$x = \frac34$处有跳跃（左图）；以及它在$j = 2, \dots, 6$时的各片段（右图），每个片段单独成行，使用相同刻度。从一行到下一行，跳跃处的片段变窄，但高度保持在$0.21$附近。
:::

## 平方函数

这些部分不正交，但对$p = 2$来说，这影响不大。在每个$\xi \ne 0$处，至多有两个符号不等于$0$，它们分别是$s$和$1 - s$，其中$s \in [0, 1]$。所以
$$ \frac12 \le \sum_{j \in \mathbb{Z}} \hat\psi(2^{-j} \xi)^2 \le 1 \qquad (\xi \ne 0) . $$ {#eq:hlp-sum-of-squares}

::: definition def:hlp-square-function (平方函数) {lean="none: Mathlib has no Littlewood-Paley decomposition"}
**平方函数**的$f \in L^p(\mathbb{R}^n)$、$1 \le p \le \infty$是$Sf(x) = \big( \sum_{j \in \mathbb{Z}} |\Delta_j f(x)|^2 \big)^{1/2} \in [0, \infty]$。
:::

它是一个博雷尔函数，因为这些部分是连续的。根据普朗歇尔定理和@eq:hlp-sum-of-squares
$$ \frac12 \lVert f \rVert_2^2 \le \lVert Sf \rVert_2^2 \le \lVert f \rVert_2^2 . $$ {#eq:hlp-l2}

::: theorem thm:hlp-littlewood-paley (Littlewood-Paley 定理) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
设 $1 < p < \infty$。常数 $C$仅依赖于 $n$。

1. 对$f \in L^p(\mathbb{R}^n)$，有$\lVert Sf \rVert_p \le C \max(p, p') \lVert f \rVert_p$；对$f \in L^1(\mathbb{R}^n)$和$\alpha > 0$，有$|\{Sf > \alpha\}| \le \frac C\alpha \lVert f \rVert_1$。
2. 若$f_j \in L^p(\mathbb{R}^n)$且仅有有限个$f_j$不是$0$，则
$$ \Big\lVert \sum_j \Delta_j f_j \Big\rVert_p \le C \max(p, p') \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-dual}
3. 对$f \in L^p(\mathbb{R}^n)$，有$\lVert f \rVert_p \le C \max(p, p') \lVert Sf \rVert_p$。
:::

这是**Littlewood-Paley定理**。从$f$到列表$(\Delta_j f)_j$的映射是一个取值于希尔伯特空间的单个积分算子。第一部分是它的有界性，第二部分是伴随算子的有界性，第三部分是因为各部分相加等于$f$。

::: lemma lem:hlp-vector (核函数列表) {lean="none: new; Mathlib has no singular integrals"}
设$K_1, \dots, K_N \in C^1(\mathbb{R}^n)$有界且可积，并假设对$\xi \in \mathbb{R}^n$和$x \ne 0$，
$$ \sum_{i=1}^N |\hat{K_i}(\xi)|^2 \le A^2 , \qquad \Big( \sum_{i=1}^N |\nabla K_i(x)|^2 \Big)^{1/2} \le A \, |x|^{-n-1} . $$ {#eq:hlp-vector-hypothesis}
则$T f = (f * K_1, \dots, f * K_N)$满足$\lVert \, |Tf| \, \rVert_p \le C A \max(p, p') \lVert f \rVert_p$，对$f \in L^p(\mathbb{R}^n)$、$1 < p < \infty$成立；且对$f \in L^1(\mathbb{R}^n)$，有$|\{|Tf| > \alpha\}| \le \frac{CA}{\alpha} \lVert f \rVert_1$。这里$C$只依赖于$n$，不依赖于$N$。
:::

::: proof
设$\mathcal{H}_1 = \mathbb{C}$，$\mathcal{H}_2 = \mathbb{C}^N$，且设$K = (K_1, \dots, K_N)$。由普朗歇尔定理得$\lVert Tf \rVert_2 \le A \lVert f \rVert_2$。若$|x| > 2|y|$，则对所有满足$0 \le s \le 1$的 s，有$|x - sy| \ge \frac12 |x|$，并且
$$ |K(x - y) - K(x)| \le |y| \sup_{0 \le s \le 1} \Big( \sum_i |\nabla K_i(x - sy)|^2 \Big)^{1/2} \le 2^{n+1} A \, |y| \, |x|^{-n-1} . $$
$|x| > 2|y|$上的积分至多为$2^n n \omega_n A$，依据是@prop:cvar-power-integrable。核函数$K(-x)$满足相同的界。所以 Hörmander 条件对$K(x - y)$和$K(y - x)$成立，于是由@thm:hcz-vector可知，对$f \in L^2 \cap L^p$或$f \in L^1 \cap L^2$两种情况，两个结论都成立。

设$f \in L^p$，其中$1 \le p < \infty$；又设$f_m = f$，其中当$|x| \le m$且$|f(x)| \le m$时取该式，其余情形取$f_m = 0$。则$f_m \in L^1 \cap L^\infty$成立，且$f_m \to f$在$L^p$中成立。由 Hölder 不等式，对每个$x$，有$Tf_m(x) \to Tf(x)$，因为$K_i \in L^{p'}$。当$p > 1$时，Fatou 引理给出$f$的界。当$p = 1$时，注意到$1_{\{|Tf| > \alpha\}} \le \liminf_m 1_{\{|Tf_m| > \alpha\}}$，再用一次 Fatou 引理。
:::

::: proof (@thm:hlp-littlewood-paley的证明)
*第一部分.* 我们把引理应用于核函数$\psi_{2^{-j}}$，其中$|j| \le J$。第一个条件是@eq:hlp-sum-of-squares，取$A = 1$。第二个条件由$\nabla \psi_{2^{-j}}(x) = 2^{j(n+1)} (\nabla \psi)(2^j x)$和$|\nabla \psi(y)| \le c \min(1, |y|^{-n-2})$得到。和的平方根不超过各数之和，因此@eq:hlp-vector-hypothesis中的根不超过
$$ c \sum_{2^j \le 1/|x|} 2^{j(n+1)} + c \sum_{2^j > 1/|x|} 2^{-j} |x|^{-n-2} \le 4c \, |x|^{-n-1} . $$ {#eq:hlp-gradient-sum}
因此，对有限和$|j| \le J$，结论成立，且常数与$J$无关。当$J \to \infty$时，这些和递增趋于$(Sf)^2$，由单调收敛定理，第一部分得证。

*第二部分.* 左边属于$L^p$。设$h$是简单函数，在一个有限测度集之外为$0$，且$\lVert h \rVert_{p'} \le 1$。由于$\psi$是偶函数，Fubini 定理给出$\int (\Delta_j f_j) h \, dx = \int f_j \, \Delta_j h \, dx$。对关于$j$的和用 Cauchy-Schwarz 不等式，再用 Hölder 不等式和第一部分（取$p'$），得到
$$ \Big| \int \sum_j (\Delta_j f_j) \, h \, dx \Big| \le \int \Big( \sum_j |f_j|^2 \Big)^{1/2} Sh \, dx \le C \max(p, p') \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$
现在 @lem:hip-converse 证明了 @eq:hlp-dual。

*第三部分.* 设$\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$。在$\hat\psi(2^{-j} \xi)$的支集上，$\tilde\Delta_j$的符号为$1$，因为在那里只有这三个符号不等于$0$。所以$\Delta_j f = \tilde\Delta_j \Delta_j f$。由@prop:hlp-decomposition，这些函数
$$ f_J = \sum_{|j| \le J} \Delta_j f = \sum_{i=-1}^{1} \, \sum_{|j| \le J} \Delta_{j+i} \Delta_j f $$ {#eq:hlp-reproduce}
当$J \to \infty$时，在$L^p$中收敛于$f$。对每个$i$，第二部分把内层和控制在$C \max(p, p') \lVert Sf \rVert_p$以内。因此$\lVert f_J \rVert_p \le 3C \max(p, p') \lVert Sf \rVert_p$，对$f$也一样。
:::

@fig:hlp-square比较$|f|$和$Sf$。在$f$的各项相加或抵消的地方，$Sf$只看它们的大小。

::: figure fig:hlp-square {fig=n13-hlp-square width=0.95}
函数$|f|$（左）和$Sf$（右），其中$f(x) = \cos 2\pi x + \cos 8\pi x + \cos 32\pi x$在$[-1, 1]$上，在$f = 0$之外。三个频率处在不同的倍频程上，而$Sf$在$0$处没有高度为$3$的峰。比值$\lVert Sf \rVert_2 / \lVert f \rVert_2$是$0.978$。由@eq:hlp-l2知，它介于$0.707$和$1$之间。
:::

各部分的相位无关紧要。设$|\varepsilon_j| \le 1$。对$f_j = \varepsilon_j \tilde\Delta_j f$用第二部分，再用第一部分，得对所有$J$，
$$ \Big\lVert \sum_{|j| \le J} \varepsilon_j \Delta_j f \Big\rVert_p \le C \max(p, p')^2 \lVert f \rVert_p . $$ {#eq:hlp-signs}
由控制收敛定理，$\sum_{|j| > J} |\Delta_j f|^2$的平方根在$L^p$中趋于$0$。同样，对一切$j \in \mathbb{Z}$求和也在$L^p$中收敛，且有同样的界。因此，把每一部分乘以一个有界数的算子，在$L^p$上对$1 < p < \infty$有界。对单个指数前面的数，这一点不成立。

::: check chk:hlp-decomposition
1. $e^{2\pi i \xi \cdot x}$出现在$|\xi| = 2^j$的哪些部分，以及出现在$|\xi| = 3$的哪些部分？
2. 证明：当$|i - j| \ge 2$时，有$\Delta_i \Delta_j = 0$。
3. 由$p = \infty$的例子$f = 1$可知，定理的第三部分不成立。设$n = 1$，并设$f(x) = |x|^{ib}$，其中$b$是实数。证明$|\Delta_j f(0)|$与$j$无关。由此对第一部分和$p = \infty$可得什么结论？
:::
