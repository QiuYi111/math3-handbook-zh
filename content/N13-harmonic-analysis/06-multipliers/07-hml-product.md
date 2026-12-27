---
title: 几个参数
---

热方程$\partial_t u - \Delta u = f$在$\mathbb{R}^n \times \mathbb{R}$上的解具有其自身的量纲：$t$与$x$的平方成正比。我们考察其在平面上的符号。

::: example ex:hml-heat ($\partial_1^2 (\partial_t - \Delta)^{-1}$的符号)
设 $n = 1$，并设 $\xi_1$ 和 $\tau$ 为 $x$ 和 $t$ 的频率。算子 $\partial_1^2 (\partial_t - \partial_1^2)^{-1}$ 的符号是
$$ \frac{-4\pi^2 \xi_1^2}{2\pi i \tau + 4\pi^2 \xi_1^2} = - m(\xi_1, \xi_2) , \qquad m(\xi) = \frac{\xi_1^2}{\xi_1^2 + i \xi_2} , \quad \xi_2 = \frac{\tau}{2\pi} . $$ {#eq:hml-heat}
依规则4，$\tau$中的尺度变化保持范数不变。函数$m$在$0$、$|m| \le 1$和$m(\lambda \xi_1, \lambda^2 \xi_2) = m(\xi)$之外光滑，对$\lambda > 0$（@fig:hml-heat）。因此$\partial_1 m(\lambda, \lambda^2) = \lambda^{-1} \partial_1 m(1, 1)$，且$|\partial_1 m(1, 1)| = \big| \frac{2i}{(1 + i)^2} \big| = 1$。此时$|\xi| = \lambda \sqrt{1 + \lambda^2}$。故$|\xi| \, |\partial_1 m| = \sqrt{1 + \lambda^2}$无界。米哈伊林条件@eq:hml-mikhlin不成立。
:::

::: figure fig:hml-heat {fig=n13-hml-heat width=0.62}
$m = \xi_1^2 / (\xi_1^2 + i\xi_2)$的模：白色接近$0$，最深的颜色接近$1$。等值线是抛物线。在虚线抛物线$\xi_2 = \xi_1^2$上，模为$\frac{1}{\sqrt2}$，导数$\partial_1 m$的模为$\frac{1}{|\xi_1|}$，当$|\xi_1|$较大时远大于$\frac{1}{|\xi|}$。
:::

但$\xi_1 \partial_1 m$是有界的，因为它在$0$之外连续，并具有与$m$相同的不变性。因此$\xi_1$乘以因子$2$只引起$m$的有界变化，$\xi_2$也是如此。我们需要一个定理，能对每个变量按其自身的尺度分别处理。$|\xi|$的八度带让位于二进矩形（@fig:hml-octaves）。

::: figure fig:hml-octaves {fig=n13-hml-octaves width=0.92}
左：平面上的八度带，其中$1 \le |\xi| < 2$被涂色。右：二进矩形。第一象限中涂色的两个是$2 \le \xi_1 < 4$、$1 \le \xi_2 < 2$，第三象限中涂色的是$\frac14 \le |\xi_1| < \frac12$、$2 \le |\xi_2| < 4$。
:::

这里的二进区间是指集合$[2^j, 2^{j+1})$或$(-2^{j+1}, -2^j]$，其中$j \in \mathbb{Z}$；二进矩形是二进区间的乘积$I_1 \times \dots \times I_n$。对于$\beta \in \{0, 1\}^n$，导数$\partial^\beta$在每个变量中的阶数至多为一。我们记$d\xi_\beta$为$d\xi_i$与$\beta_i = 1$的乘积，记$I_\beta$为$I_i$与$\beta_i = 1$的乘积。

::: theorem thm:hml-product (兰兰在$\mathbb{R}^n$) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
设 $1 < p < \infty$。设 $m$ 是 $\mathbb{R}^n$ 上的函数，满足 $|m| \le A$。假设在所有 $\xi_i \ne 0$ 的集合上，导数 $\partial^\beta m$ 对所有 $\beta \in \{0, 1\}^n$ 都存在且连续。并假设对所有 $\beta \ne 0$∈$\{0, 1\}^n$及所有二进矩形
$$ \int_{I_\beta} |\partial^\beta m(\xi)| \, d\xi_\beta \le A \qquad \text{for all } \xi_i \in I_i \text{ with } \beta_i = 0 . $$ {#eq:hml-product-condition}
则 $m \in \mathcal{M}_p(\mathbb{R}^n)$，且 $\lVert m \rVert_{\mathcal{M}_p} \le C_{p,n} A$。若对所有 $\beta \in \{0, 1\}^n$、所有 $\xi$ 及所有$\xi_i \ne 0$，都有 $|\xi^\beta \partial^\beta m(\xi)| \le A$，则对另一常数 $C_{p,n}$ 此结论也成立。
:::

最后一句成立是因为 $\int_{I_i} |\xi_i|^{-1} d\xi_i = \log 2$。证明仿照 @thm:hml-marcinkiewicz 的证明，作两处修改：平方函数必须为每个矩形分配一个部分，且各步骤来自混合导数的积分。第一处修改是对每个变量分别应用一维分块，并使用随机符号的乘积。

对于$j \in \mathbb{Z}^n$，设$D_j$是定义在集合$2^{j_i} \le |\xi_i| < 2^{j_i + 1}$、$i = 1, \dots, n$上，符号为$1$的算子，其余区域为$0$。该集合由$2^n$个二进制矩形构成。

::: lemma lem:hml-rectangles (矩形的平方函数) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
设 $1 < p < \infty$。存在仅依赖于 $p$ 和 $n$ 的 $c, C > 0$，使得
$$ c \lVert f \rVert_p \le \Big\lVert \Big( \sum_{j \in \mathbb{Z}^n} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le C \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) . $$ {#eq:hml-rectangles}
:::

::: proof
*随机符号。* 我们将 @def:hlp-rademacher 的拉德马赫函数按 $\mathbb{Z}$ 编号。对于 $j \in \mathbb{Z}^n$ 和 $t \in [0, 1)^n$，令 $r_j(t) = r_{j_1}(t_1) \cdots r_{j_n}(t_n)$。这些函数在 $L^2([0, 1)^n)$ 中是标准正交的。令 $F = \sum_j a_j r_j$ 为有限和。我们断言
$$ \Big( \sum_j |a_j|^2 \Big)^{1/2} = \lVert F \rVert_2 \le B \lVert F \rVert_1 , \qquad B = B_4^{2n} , $$ {#eq:hml-signs}
常数 $B_4$ 取自 @thm:hlp-khinchin。首先，$\lVert F \rVert_4 \le B_4^n \lVert F \rVert_2$。对于 $n = 1$，这是Khinchin不等式。对于 $n > 1$，写出 $F = \sum_l r_l(t_1) G_l(t_2, \dots, t_n)$。在 $t_1$ 中应用Khinchin不等式，在 $L^2([0, 1)^{n-1})$ 中应用三角不等式，得到
$$ \lVert F \rVert_4^4 \le B_4^4 \int \Big( \sum_l |G_l|^2 \Big)^2 \le B_4^4 \Big( \sum_l \lVert G_l \rVert_4^2 \Big)^2 , $$
我们用数学归纳法证明$G_l$。现在霍尔德不等式给出$\lVert F \rVert_2 \le \lVert F \rVert_1^{1/3} \lVert F \rVert_4^{2/3} \le B_4^{2n/3} \lVert F \rVert_1^{1/3} \lVert F \rVert_2^{2/3}$，即@eq:hml-signs。

*上界。* 固定 $J$。对于 $1 \le i \le n$ 和 $s \in [0, 1)$，令 $R^{(i)}_s$ 为如下算子：在 $2^l \le |\xi_i| < 2^{l+1}$、$|l| \le J$ 上其符号为 $r_l(s)$，在所有其他 $\xi_i$ 上为 $0$。在直线@thm:hlp-sharp上得到
$$ c_p \lVert R_s h \rVert_p \le \Big\lVert \Big( \sum_{|l| \le J} |r_l(s) D_l h|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert h \rVert_p . $$
所以依规则4，算子 $R^{(i)}_s$ 在 $L^p(\mathbb{R}^n)$ 上的范数至多为 $E = C_p / c_p$。乘积 $R^{(1)}_{t_1} \cdots R^{(n)}_{t_n}$ 等于 $\sum_j r_j(t) D_j$，其中求和取遍所有 $j$，且对每个 $i$ 满足 $|j_i| \le J$。由 @eq:hml-signs 及 $t$ 中的霍尔德不等式
$$ \int_{\mathbb{R}^n} \Big( \sum_j |D_j f|^2 \Big)^{p/2} dx \le B^p \int_{[0, 1)^n} \int_{\mathbb{R}^n} \Big| \sum_j r_j(t) D_j f(x) \Big|^p dx \, dt \le B^p E^{np} \lVert f \rVert_p^p . $$
令 $J \to \infty$，并应用单调收敛定理。

*下界。* 设 $f \in L^2 \cap L^p$，并设 $h$ 是简单函数，在一个有限测度的集合外等于 $0$。$D_j$ 的符号是若干互不相交集合的指示函数，这些集合几乎覆盖整个 $\mathbb{R}^n$。所以
$$ \Big| \int f \, \overline h \, dx \Big| = \Big| \sum_j \int D_j f \, \overline{D_j h} \, dx \Big| \le \int \Big( \sum_j |D_j f|^2 \Big)^{1/2} \Big( \sum_j |D_j h|^2 \Big)^{1/2} dx . $$
由霍尔德不等式以及 $p'$ 和 $h$ 的上界，此式被 $C \lVert (\sum_j |D_j f|^2)^{1/2} \rVert_p \lVert h \rVert_{p'}$ 控制。由 @lem:hip-converse 即得结论。
:::

::: proof (@thm:hml-product的证明)
*准备。* 几乎处处 $m$ 等于它在 $2^n$ 个卦限上的限制之和。单个坐标的反射保持范数和假设。因此可以假设 $m = 0$ 在 $(0, \infty)^n$ 之外成立。对于矩形 $R$，令 $S_R$ 是符号为 $1_R$ 的算子。我们需要 @lem:hlp-intervals 对边与坐标轴平行的有界矩形 $R_1, \dots, R_N$ 成立：
$$ \Big\lVert \Big( \sum_l |S_{R_l} f_l|^2 \Big)^{1/2} \Big\rVert_p \le C \, \Big\lVert \Big( \sum_l |f_l|^2 \Big)^{1/2} \Big\rVert_p , $$ {#eq:hml-rectangle-list}
其中 $C$ 只依赖于 $p$ 和 $n$。这由逐次应用一元引理（每次固定其他变量）并利用Tonelli定理即得。

*单个矩形。* 设 $R = I_1 \times \dots \times I_n$，其中 $I_i = [a_i, b_i)$、$a_i = 2^{j_i}$、$b_i = 2a_i$。在 $R$ 的闭包上，$\partial^\beta m$ 连续。对每个变量应用微积分基本定理，得到对 $\xi \in R$：
$$ m(\xi) = \sum_{\beta \in \{0, 1\}^n} \int_{\{\eta_\beta : \, a_i \le \eta_i \le \xi_i\}} \partial^\beta m(\eta_\beta, a) \, d\eta_\beta . $$ {#eq:hml-mixed}
这里$(\eta_\beta, a)$的坐标是$\eta_i$，其中$\beta_i = 1$和$a_i$是$\beta_i = 0$，而$\beta = 0$项为$m(a)$。数字$\xi_i$仅通过切口$\eta_i \le \xi_i$进入。因此，作为$\xi \in R$的函数，$\beta$项是$\eta_\beta$上的积分，即$\partial^\beta m(\eta_\beta, a)$乘以指示函数。
$$ R(\beta, \eta_\beta) = \{\xi \in R : \xi_i \ge \eta_i \text{ if } \beta_i = 1\} . $$

*简单符号。* 设 $k \ge 1$。将 $I_\beta$ 的闭包分成 $2^{k|\beta|}$ 个相等的小盒 $Q$，在每个小盒中选一点 $\eta_Q$，使 $|\partial^\beta m(\cdot, a)|$ 在该点处取最小值。对 $\xi \in R$，令
$$ m_k(\xi) = \sum_\beta \sum_Q \partial^\beta m(\eta_Q, a) \, |Q| \, 1_{R(\beta, \eta_Q)}(\xi) , \qquad \sum_\beta \sum_Q |\partial^\beta m(\eta_Q, a)| \, |Q| \le 2^n A . $$ {#eq:hml-mixed-steps}
第二个公式成立是因为选择了$\eta_Q$和@eq:hml-product-condition。我们对所有$i$的矩形采用$|j_i| \le k$，其余地方设为$m_k = 0$。和式$m_k(\xi)$是@eq:hml-mixed的黎曼和，因此在$(0, \infty)^n$的每一点上都满足$m_k \to m$。根据规则5，只需将$\lVert m_k \rVert_{\mathcal{M}_p}$控制在$CA$的范围内。

*所有矩形。* 在每个$R$上都有$m_k = \sum_l \delta_{R,l} 1_{R_l}$，其中$R_l \subset R$且$\sum_l |\delta_{R,l}| \le 2^n A$。这是@eq:hml-steps，但用$2^n A$代替了$2A$。设$f_R = S_R f$和$g_R = S_R T_{m_k} f$。如同在@eq:hml-weights中，Cauchy-Schwarz 不等式和@eq:hml-rectangle-list给出
$$ \Big\lVert \Big( \sum_R |g_R|^2 \Big)^{1/2} \Big\rVert_p \le 2^n A C \, \Big\lVert \Big( \sum_R |f_R|^2 \Big)^{1/2} \Big\rVert_p . $$
设$F$的变换为$1_{(0, \infty)^n} \hat f$。符号$m_k$是有限个割的和，因此$T_{m_k} f \in L^2 \cap L^p$由@prop:hml-polygon得出。对于$R$，其数值为$j$，有$D_j F = f_R$和$D_j T_{m_k} f = g_R$。所以@lem:hml-rectangles对$T_{m_k} f$和$F$成立，并结合同一命题中的$\lVert F \rVert_p \le C \lVert f \rVert_p$，得$\lVert T_{m_k} f \rVert_p \le CA \lVert f \rVert_p$。
:::

对于$n \le 2$，条件@eq:hml-mikhlin蕴含@thm:hml-product的最后一个条件，因为$|\xi_i| \le |\xi|$且$[\frac n2] + 1 = n$。对于$n \ge 3$，两个定理互不包含。Mikhlin 定理只需要$[\frac n2] + 1$阶导数，但每一阶导数至多是$|\xi|^{-|\beta|}$的常数倍。@thm:hml-product需要$n$阶导数，每个变量各一阶，但只需$|\xi^\beta \partial^\beta m|$有界。

对于@ex:hml-heat的符号$m$，函数$\xi_1 \partial_1 m$、$\xi_2 \partial_2 m$和$\xi_1 \xi_2 \partial_1 \partial_2 m$在$(\xi_1, \xi_2) \mapsto (\lambda \xi_1, \lambda^2 \xi_2)$下不变，且在$0$之外连续。因此，它们被其在紧曲线$\xi_1^4 + \xi_2^2 = 1$上的取值所界住。由@thm:hml-product可知，$m$是$1 < p < \infty$的乘子，"
$$ \lVert \partial_1^2 u \rVert_p \le C_p \lVert \partial_t u - \partial_1^2 u \rVert_p , \qquad \lVert \partial_t u \rVert_p \le (1 + C_p) \lVert \partial_t u - \partial_1^2 u \rVert_p $$ {#eq:hml-heat-estimate}
对于$u \in \mathcal{S}(\mathbb{R}^2)$。@exr:hml-heat论述$\mathbb{R}^n \times \mathbb{R}$。

::: check chk:hml-product
1. $m(\xi) = \operatorname{sgn}(\xi_1) \operatorname{sgn}(\xi_2)$是否被@thm:hml-product覆盖？是否被@thm:hml-mikhlin覆盖？
2. $m(\xi) = \operatorname{sgn}(\xi_1 - \xi_2)$是否满足@thm:hml-product的条件？它是乘子吗？
3. 在曲线$\xi_1^4 + \xi_2^2 = 1$上，求$\lambda$，使得$\xi = (1, 0)$和$\xi = (0, 4)$时取值为$(\lambda \xi_1, \lambda^2 \xi_2)$。
:::
