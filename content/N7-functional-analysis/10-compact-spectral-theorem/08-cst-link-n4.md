---
title: 链接：Sturm-Liouville 问题
---

N4 第8章研究过正则 Sturm-Liouville 问题（@def:strm-regular），
$$ L y = -(p y')' + q y = \lambda w y \quad \text{on } [a, b] , $$
其分离边界条件为@eq:strm-conditions，并证明了特征函数是完备的（@thm:strm-expansion）。N4 曾允诺通过谱定理给出证明。本节就来给出这个证明，并证明极小-极大公式@eq:strm-minmax。本节中所有函数都是实函数。后面的章节不依赖本节。

## 格林算子 {#sec:cst-green-operator link=N4}

与 N4 一样，假设$\lambda_1 > 0$，把$q$平移$c w$即可做到。则$0$不是特征值，且带上述条件的问题$L y = w f$有格林函数$G(t, s) = G(s, t)$，它在$[a, b]^2$上连续。N4 把格林算子@eq:strm-green-operator记作$K$。这里我们记作$T_G f(t) = \int_a^b G(t, s) f(s) w(s) \, ds$，因为$K$是弦的算子。

设$L^2_w$是$L^2[a, b]$配以内积$\langle f, g \rangle_w = \int_a^b f g w$。由于$w > 0$连续，$L^2_w$是希尔伯特空间。映射$f \mapsto \sqrt{w} f$是从$L^2_w$到$L^2[a, b]$的酉算子，它把$T_G$变为以连续核$\sqrt{w(t)} G(t, s) \sqrt{w(s)}$为核的积分算子。所以$T_G$在$L^2_w$上是紧算子（@prop:cst-hs-compact）；又由于$G$对称，它是自伴的（@prop:strm-green-compact）。由同一命题，$T_G \varphi = \mu \varphi$且$\mu \ne 0$成立，当且仅当$\varphi$是$\lambda = 1/\mu$的特征函数。$L^2_w$中的特征函数都连续，因为对每个$f$，$T_G f$都连续。

$T_G$的核是$\{0\}$。设$T_G f = 0$，并设$y$属于$C^2$类且满足条件@eq:strm-conditions。则$g = L y / w$连续且$y = T_G g$，所以$\langle y, f \rangle_w = \langle g, T_G f \rangle_w = 0$。这些$y$包括$C^2$类中在$a$和$b$附近为零的函数，而它们是$L^2_w$中的稠密集。所以$f = 0$。

::: proposition prop:cst-sturm-liouville (Sturm-Liouville 问题与谱定理) {lean="none: Mathlib has no regular Sturm-Liouville problems and no Green function for them"}
设正则 Sturm-Liouville 问题满足$\lambda_1 > 0$，特征值为$\lambda_1 < \lambda_2 < \cdots$，特征函数为$\varphi_k$，且$\lVert \varphi_k \rVert_w = 1$。则：

1. $\varphi_k$构成$L^2_w$的一组完备标准正交系，且$\lambda_k \to \infty$；
2. 若$y$属于$C^2$类且满足@eq:strm-conditions，则$\sum_k \langle \varphi_k, y \rangle_w \varphi_k$在$[a, b]$上绝对且一致收敛到$y$。
:::

::: proof
第1部分：对$L^2_w$上的$T_G$应用@cor:cst-eigenbasis，其中$\ker T_G = \{0\}$。它的特征值是$\mu_k = 1/\lambda_k$，由 N4 知每个都是单的，且$\mu_k \to 0$。第2部分：设$g = L y / w$，于是$y = T_G g$且$\langle \varphi_k, y \rangle_w = \mu_k \langle \varphi_k, g \rangle_w$。取$g_t = G(t, \cdot)$，则$\langle \varphi_k, g_t \rangle_w = (T_G \varphi_k)(t) = \mu_k \varphi_k(t)$。所以@thm:cst-hilbert-schmidt-solution第1部分的证明可以原封不动地用于$L^2_w$，得到$\sum_k \mu_k \langle \varphi_k, g \rangle_w \varphi_k$绝对且一致收敛到$T_G g = y$。
:::

这就是@thm:strm-expansion，现在是对第1部分中的每个$f \in L^2_w$。问题$L y - \lambda w y = w f$是$y - \lambda T_G y = T_G f$，由$L^2_w$中的@thm:cst-spectral可知，若$\lambda$不是特征值，它恰有一个解。若$\lambda = \lambda_k$，它有解当且仅当$\langle \varphi_k, T_G f \rangle_w = \mu_k \langle \varphi_k, f \rangle_w$是$0$，也就是$f$在$L^2_w$中与$\varphi_k$正交。这就是@prop:bvp-solvability，即@thm:bvp-alternative的情形，看成@prop:fred-solvability。

## 一个例子

对于$-y'' + y = \lambda y$在$[0, 1]$中关于$y(0) = y(1) = 0$的格林函数是
$$ G(t, s) = \frac{\sinh(\min(t, s)) \, \sinh(1 - \max(t, s))}{\sinh 1} $$
由@exr:bvp-green-helmholtz可得。特征函数仍是$\sqrt2 \sin(n \pi t)$，其$\lambda_n = 1 + n^2 \pi^2$，所以$T_G$的特征值是$1/(1 + n^2 \pi^2)$。@fig:cst-green显示了$s$取三个值时$G(\cdot, s)$的图形。

::: figure fig:cst-green {fig=n7-cst-green width=0.6}
$-y'' + y$在$[0, 1]$上带条件$y(0) = y(1) = 0$的格林函数$G(t, s)$，画成关于$t$的函数，$s = 0.25, 0.5, 0.75$时为实线，$s = 0.5$时$K$的核$\min(t, s) - t s$为虚线。每条曲线在$t = s$处有一个尖角。
:::

## 极小-极大公式

现在设条件为$y(a) = y(b) = 0$，设$\mathcal{D}$为在$[a, b]$上连续且分段$C^1$的函数所构成的空间，这些函数在$a$和$b$处为零。N4（@thm:strm-rayleigh）的瑞利商为$R[y] = D(y, y) / \langle y, y \rangle_w$，其中
$$ D(y, z) = \int_a^b (p y' z' + q y z) . $$
对于$y \in \mathcal{D}$，分部积分得到$D(\varphi_k, y) = \lambda_k \langle \varphi_k, y \rangle_w$。因此，函数$\varphi_k / \sqrt{\lambda_k}$在$D$上是标准正交的，而对$D$应用贝塞尔不等式可得
$$ \sum_k \lambda_k \, \langle \varphi_k, y \rangle_w^2 \le D(y, y) , \qquad y \in \mathcal{D} . $$ {#eq:cst-energy-bessel}
这里$D$是$\mathcal{D}$上的内积，因为由@thm:strm-rayleigh，对$y \ne 0$有$D(y, y) \ge \lambda_1 \lVert y \rVert_w^2 > 0$。平移$q \to q + c w$把$R$和每个$\lambda_k$都移动$c$，因此@eq:strm-minmax与此无关。

::: proposition prop:cst-strm-minmax (N4的极小极大公式) {lean="none: Mathlib has no regular Sturm-Liouville problems, so their eigenvalues are not in Lean"}
设问题满足条件$y(a) = y(b) = 0$。则@eq:strm-minmax成立：$\lambda_k$是$R[y]$在$E \setminus \{0\}$上的最大值（在所有$k$维子空间$E \subseteq \mathcal{D}$中）的最小值。
:::

::: proof
设$E \subseteq \mathcal{D}$的维数为$k$。$k - 1$个线性条件$\langle \varphi_j, y \rangle_w = 0$（$j < k$）会留下某个满足$y \ne 0$的$y \in E$。在它上，@eq:cst-energy-bessel以及$L^2_w$中的帕塞瓦尔恒等式给出$D(y, y) \ge \lambda_k \sum_{j \ge k} \langle \varphi_j, y \rangle_w^2 = \lambda_k \lVert y \rVert_w^2$。因此，$E$上的最大值至少为$\lambda_k$。在$\varphi_1, \dots, \varphi_k$的张成空间中，有$R[y] = \sum_{j \le k} \lambda_j c_j^2 / \sum_{j \le k} c_j^2 \le \lambda_k$，其中$c_j = \langle \varphi_j, y \rangle_w$，并且在$\varphi_k$处取等号。
:::

所以，N4第7章和第8章的承诺得以实现。

::: check chk:cst-link-n4
1. 求 $T_G$ 对应于 $-y'' = \lambda y$（在 $[0, 2]$ 上且满足 $y(0) = y(2) = 0$）的特征值。
2. 在@prop:cst-strm-minmax中取由$y = t (1 - t)$张成的$E$，对应于$[0, 1]$上的$-y'' + y = \lambda y$。由此得到$\lambda_1$的什么界？它与$1 + \pi^2$相比如何？
:::
