---
title: 韦伊序列
---

特征向量满足$(A - \lambda) x = 0$。谱中的一个点只需要存在满足$(A - \lambda) x$很小的向量，而本质谱中的一个点则需要在不同方向上存在无穷多个这样的向量。

::: definition def:essp-weyl-sequence (韦伊序列)
设$A$为自伴算子且$\lambda \in \mathbb{R}$。$\lambda$的**韦伊序列**是$D(A)$中的正交归一序列$(x_n)$，满足$\lVert (A - \lambda) x_n \rVert \to 0$。$\lambda$的**奇异韦伊序列**是单位向量序列$x_n \in D(A)$，满足$x_n \rightharpoonup 0$和$\lVert (A - \lambda) x_n \rVert \to 0$。
:::

一个正交归一序列弱收敛于$0$，因为由贝塞尔不等式（@prop:hilb-bessel）可知$\sum_n |\langle y, x_n \rangle|^2 \le \lVert y \rVert^2$。所以每一个韦伊序列都是奇异韦伊序列。下个定理的名称“韦伊准则”是标准的；它并非用于判断N8的等分布。

::: theorem thm:essp-weyl-criterion (韦伊准则)
设$A$为自伴算子且$\lambda \in \mathbb{R}$。

1. $\lambda \in \sigma(A)$当且仅当存在单位向量$x_n \in D(A)$满足$\lVert (A - \lambda) x_n \rVert \to 0$。
2. 下列条件等价：(a)$\lambda \in \sigma_{ess}(A)$；(b)存在$\lambda$的韦伊序列；(c)存在$\lambda$的奇异韦伊序列。
:::

::: proof
设$I_n = (\lambda - \frac1n, \lambda + \frac1n)$。向量$x \in \operatorname{ran} E(I_n)$满足$\mu_x(\mathbb{R} \setminus I_n) = 0$。因此$x \in D(A)$，再由@eq:spub-unbounded-norm。
$$ \lVert (A - \lambda) x \rVert^2 = \int_{I_n} (t - \lambda)^2 \, d\mu_x(t) \le \frac{1}{n^2} \lVert x \rVert^2 . $$ {#eq:essp-small-interval}

*第一部分。*若$\lambda \in \rho(A)$，则对$x \in D(A)$有$\lVert x \rVert = \lVert R(\lambda) (\lambda - A) x \rVert \le \lVert R(\lambda) \rVert \lVert (A - \lambda) x \rVert$，所以对单位向量而言，$\lVert (A - \lambda) x_n \rVert$不可能趋于$0$。若$\lambda \in \sigma(A)$，则由@prop:spub-spectrum-support得$E(I_n) \ne 0$。由@eq:essp-small-interval可知，单位向量$x_n \in \operatorname{ran} E(I_n)$满足$\lVert (A - \lambda) x_n \rVert \le \frac1n$。

*(a) 推出 (b)。*由@prop:essp-characterization可知，每个$\operatorname{ran} E(I_n)$都是无限维的。因此可以选取一个与$x_1, \ldots, x_{n-1}$正交的单位向量$x_n \in \operatorname{ran} E(I_n)$。于是$(x_n)$是正交归一的，且$\lVert (A - \lambda) x_n \rVert \le \frac1n$。

由上面的贝塞尔不等式可得 *(b) 推出 (c)*。

*(c) 推出 (a)。*设$(x_n)$是奇异韦伊序列。由第1部分得$\lambda \in \sigma(A)$。假设$\lambda \in \sigma_d(A)$。由@prop:essp-characterization可知，存在$\varepsilon > 0$使得$P = E((\lambda - \varepsilon, \lambda + \varepsilon))$的秩有限。设$e_1, \ldots, e_m$是$\operatorname{ran} P$的一组正交归一基。于是$P x_n = \sum_k \langle e_k, x_n \rangle e_k \to 0$，因为$x_n \rightharpoonup 0$。另一方面，在$(\lambda - \varepsilon, \lambda + \varepsilon)$外有$|t - \lambda| \ge \varepsilon$，所以
$$ \lVert (A - \lambda) x_n \rVert^2 \ge \int_{|t - \lambda| \ge \varepsilon} (t - \lambda)^2 \, d\mu_{x_n}(t) \ge \varepsilon^2 \lVert (I - P) x_n \rVert^2 . $$
所以$(I - P) x_n \to 0$也成立，并且$1 = \lVert x_n \rVert \le \lVert P x_n \rVert + \lVert (I - P) x_n \rVert \to 0$，矛盾。因此$\lambda \in \sigma_{ess}(A)$。
:::

第1部分说明，自伴算子的谱由近似特征值组成，就像有界算子中的@def:sptr-approximate那样。第2部分是这一判据最常用的形式：要把$\lambda$放入$\sigma_{ess}$，就构造近似满足方程、并且向无穷远处移动或振荡越来越快的检验函数。

::: example ex:essp-cutoff-waves (在较大尺度上被截断的波)
设$H_0 = -\frac{d^2}{dx^2}$定义在$H^2(\mathbb{R})$上，$\lambda = k^2$满足$k \ge 0$。固定实数$\varphi \in C_c^\infty(-1, 1)$，使其满足$\lVert \varphi \rVert = 1$，并令
$$ u_n(x) = L_n^{-1/2} \varphi \Big( \frac{x - c_n}{L_n} \Big) e^{ikx} , \qquad L_n = 2^n , \quad c_n = 4^n . $$
于是$\lVert u_n \rVert = 1$，且$u_n$在$(4^n - 2^n, 4^n + 2^n)$之外为零。这些开区间互不相交，因为$4^{n+1} - 2^{n+1} \ge 4^n + 2^n$，所以$(u_n)$是正交归一的。取$g_n(x) = \varphi((x - c_n)/L_n)$，
$$ (H_0 - k^2) u_n = -L_n^{-1/2} (g_n'' + 2ik \, g_n') e^{ikx} , \qquad \lVert (H_0 - k^2) u_n \rVert \le \frac{2k \lVert \varphi' \rVert}{L_n} + \frac{\lVert \varphi'' \rVert}{L_n^2} \to 0 , $$
因为$\lVert L_n^{-1/2} g_n' \rVert = L_n^{-1} \lVert \varphi' \rVert$和$\lVert L_n^{-1/2} g_n'' \rVert = L_n^{-2} \lVert \varphi'' \rVert$。所以$(u_n)$是$k^2$的韦伊序列（@fig:essp-weyl-sequence）。因此$[0, \infty) \subset \sigma_{ess}(H_0)$。又因为$\langle u, H_0 u \rangle = \lVert u' \rVert^2 \ge 0$，所以也有$\sigma(H_0) \subset [0, \infty)$，这就再次证明了$\sigma_{ess}(H_0) = [0, \infty)$，而无需使用傅里叶变换。
:::

::: figure fig:essp-weyl-sequence {fig=n12-essp-weyl-sequence width=0.95}
(a) 当$k = 2$时，@ex:essp-cutoff-waves中$u_1$、$u_2$和$u_3$的实部，以及隆起$\varphi(x) = c \, e^{-1/(1 - x^2)}$：隆起更宽、更低，并且越来越靠外。(b) 在对数尺度下，范数$\lVert (H_0 - k^2) u_n \rVert$随$L_n = 2^n$的变化。它像$4 \lVert \varphi' \rVert / L_n$那样下降，如虚线所示。
:::

::: check chk:essp-weyl-sequences
1. 为什么序列$u_n$（对所有$n$都有$c_n = 0$）不是韦伊序列？它是奇异韦伊序列吗？
2. 设$A$有无穷重特征值$\lambda$。给出$\lambda$的一个韦伊序列。
:::
