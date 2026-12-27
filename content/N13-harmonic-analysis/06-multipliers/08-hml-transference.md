---
title: 从直线到圆
---

在环面上，乘子是一族有界的数$m(k)$，$k \in \mathbb{Z}^n$。对于三角多项式$P = \sum_k c_k e_k$，令
$$ \tilde T_m P = \sum_{k \in \mathbb{Z}^n} m(k) \, c_k \, e_k . $$ {#eq:hml-torus}
如果数值$m(k)$是符号在$\mathbb{R}^n$上的取值，那么$\mathbb{R}^n$的界限在环面上也成立。傅里叶级数无需新的证明。

::: theorem thm:hml-transference (传递) {lean="none: new; Mathlib has no multipliers on Lp"}
设$1 \le p \le \infty$和$m \in \mathcal{M}_p(\mathbb{R}^n)$。设函数$m$有界，且在每一点$k \in \mathbb{Z}^n$连续。则对所有三角多项式$P$
$$ \lVert \tilde T_m P \rVert_{L^p(\mathbb{T}^n)} \le \lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)} \lVert P \rVert_{L^p(\mathbb{T}^n)} . $$ {#eq:hml-transference}
因此，对$p < \infty$，算子$\tilde T_m$可以延拓到$L^p(\mathbb{T}^n)$，并保持相同的界。
:::

这是**乘子的传递**。环面上的多项式$P$是$\mathbb{R}^n$上的周期函数，但它不属于$L^p(\mathbb{R}^n)$。因此我们将其乘以一个宽的高斯函数。它的变换集中在整数$k$附近，且$c_k \ne 0$，而$m$在那里接近$m(k)$。这是唯一用到连续性的地方。证明中选取两个高斯函数，其宽度经过设计，使赫尔德不等式不产生损失。

::: proof
*$1 < p < \infty$的情形。* 设$g_\varepsilon(x) = e^{-\pi \varepsilon |x|^2}$，其中$\varepsilon > 0$。我们对所有三角多项式$P$和$Q$证明
$$ \lim_{\varepsilon \to 0} \varepsilon^{n/2} \int_{\mathbb{R}^n} T_m (P g_{\varepsilon / p}) \; \overline{Q g_{\varepsilon / p'}} \, dx = \int_{\mathbb{T}^n} \tilde T_m P \; \overline Q \, dx . $$ {#eq:hml-transfer-limit}
两边关于$P$和$\overline Q$都是线性的，故可设$P = e_k$和$Q = e_l$。由@thm:ftr-gaussian，$e_k g_{\varepsilon/p}$的变换为$(p/\varepsilon)^{n/2} e^{-\pi p |\xi - k|^2 / \varepsilon}$。我们有$p p' = p + p'$。因此由 Plancherel 定理，取极限前@eq:hml-transfer-limit的左边为
$$ \Big( \frac{p + p'}{\varepsilon} \Big)^{n/2} \int_{\mathbb{R}^n} m(\xi) \, e^{-\pi (p |\xi - k|^2 + p' |\xi - l|^2) / \varepsilon} \, d\xi . $$ {#eq:hml-transfer-integral}
对于$k = l$，它是$m$与一个以$k$为中心、总质量为$1$的高斯函数的平均值，其宽度趋于$0$。由于$m$有界且在$k$连续，极限为$m(k) = \int_{\mathbb{T}^n} m(k) e_k \overline{e_k} \, dx$。设$k \ne l$。由$p, p' > 1$和$|\xi - k|^2 + |\xi - l|^2 \ge \frac12 |k - l|^2$，指数的一半至多为$-\frac{\pi}{4\varepsilon} |k - l|^2$。另一半给出大小为$C \varepsilon^{n/2}$的积分。因此@eq:hml-transfer-integral趋于$0$，@eq:hml-transfer-limit的右边也趋于$0$。

接下来，对于每个在$\mathbb{T}^n$上的连续函数$h$，作为在$\mathbb{R}^n$上的周期函数，
$$ \lim_{\varepsilon \to 0} \varepsilon^{n/2} \int_{\mathbb{R}^n} h(x) \, e^{-\pi \varepsilon |x|^2} \, dx = \int_{\mathbb{T}^n} h \, dx . $$ {#eq:hml-gauss-mean}
对于$h = e_k$，左边是$\lim e^{-\pi |k|^2 / \varepsilon}$，当$k = 0$时为$1$，其余情形为$0$。三角多项式在$\mathbb{T}^n$上的连续函数中稠密（@thm:sw-complex），且两边都被$\sup |h|$界住。因此@eq:hml-gauss-mean对所有$h$成立。

由霍尔德不等式及$T_m$的界，
$$ \Big| \varepsilon^{\frac n2} \int T_m (P g_{\varepsilon / p}) \; \overline{Q g_{\varepsilon / p'}} \, dx \Big| \le \lVert m \rVert_{\mathcal{M}_p} \Big( \varepsilon^{\frac n2} \int |P|^p g_\varepsilon \, dx \Big)^{\frac1p} \Big( \varepsilon^{\frac n2} \int |Q|^{p'} g_\varepsilon \, dx \Big)^{\frac{1}{p'}} . $$
设$\varepsilon \to 0$。由@eq:hml-transfer-limit和@eq:hml-gauss-mean，$\tilde T_m P \, \overline Q$在$\mathbb{T}^n$上的积分的绝对值至多为$\lVert m \rVert_{\mathcal{M}_p} \lVert P \rVert_p \lVert Q \rVert_{p'}$。多项式$Q$在$L^{p'}(\mathbb{T}^n)$中稠密。这就得到@eq:hml-transference。

*$p = 1$和$p = \infty$的情形。* 由@prop:hml-rules的规则2和规则3，$\lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_{\mathcal{M}_p}$对所有$1 < q < \infty$成立。因此@eq:hml-transference对$q$成立，右边为$\lVert m \rVert_{\mathcal{M}_p}$。当$q \to p$时，有界函数$P$和$\tilde T_m P$在$L^q(\mathbb{T}^n)$中的范数趋于它们在$L^p(\mathbb{T}^n)$中的范数。
:::

::: example ex:hml-partial-sums (圆上的部分和)
部分和$S_N f = \sum_{|k| \le N} \hat f(k) e_k$满足：当$|k| \le N$时$m(k) = 1$，否则$m(k) = 0$。区间$(-N - \frac12, N + \frac12)$的指示函数在整数处取这些值，且其跃变点不在整数处。由@prop:hml-polygon和@thm:hml-transference，
$$ \lVert S_N f \rVert_{L^p(\mathbb{T})} \le N_p \, \lVert f \rVert_{L^p(\mathbb{T})} \qquad (N \ge 0, \; 1 < p < \infty) . $$ {#eq:hml-partial-sums}
该常数与$N$无关。对于$p = 4$，它等于$\cot \frac\pi8 = 1 + \sqrt2 = 2.4142$，而@thm:hht-partial-sums的证明给出$B_4 + 1 = 2 \cot \frac\pi8 + 1 = 5.8284$。
:::

::: corollary cor:hml-square-sums (正方形上的和) {lean="none: new; Mathlib has convergence of Fourier series in L2 only"}
设$1 < p < \infty$，对于$f \in L^p(\mathbb{T}^n)$，令$S_N f$为对满足$|k_i| \le N$（$i = 1, \dots, n$）的所有$k \in \mathbb{Z}^n$求和所得的$\hat f(k) e_k$。则$\lVert S_N f \rVert_p \le N_p^n \lVert f \rVert_p$，且当$N \to \infty$时，在$L^p(\mathbb{T}^n)$中有$S_N f \to f$。
:::

::: proof
立方体$(-N - \frac12, N + \frac12)^n$的指示函数的范数至多为$N_p^n$，由@prop:hml-polygon的第2部分可知。它在整数点连续，因此由@thm:hml-transference得到多项式的界。两边在$L^p(\mathbb{T}^n)$上连续，故对所有$f$成立。若$P$是多项式，则当$N$充分大时$S_N P = P$。因此$\limsup \lVert S_N f - f \rVert_p \le (N_p^n + 1) \lVert f - P \rVert_p$，且$P$可取为接近$f$。
:::

该证明对所有切口范数有界的形状都成立，例如多边形的伸缩形（@exr:hml-boxes）。对于圆盘$|k| \le N$，则需要圆盘在$\mathcal{M}_p(\mathbb{R}^2)$中的指示函数的范数。@fig:hml-square-disc展示了$N = 8$时的两组频率。

::: figure fig:hml-square-disc {fig=n13-hml-square-disc width=0.8}
在$\mathbb{Z}^2$中，正方形和圆盘上部分和的频率，其中$N = 8$。正方形有$289$个点，圆盘有$197$个点。
:::

::: check chk:hml-transference
1. 为什么该定理对如下函数$m$不成立：它在整数处等于$1$，在其他地方等于$0$？
2. 对于符号$\varepsilon_k$，设$m(k) = \varepsilon_k$，其中$k \in \mathbb{Z}$。当$L^p(\mathbb{T})$和$p \ne 2$时，$\tilde T_m$的范数对所有符号选择是否有界？
3. 如果我们在$0$附近适当地定义函数$m$，该定理对数值$m(k) = \operatorname{sgn} k$给出什么界？
:::
