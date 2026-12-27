---
title: 长时间：维纳与RAGE
---

向量的谱类型决定它长时间如何运动。设$A$为自伴算子，其谱子空间$\mathcal{H}_{pp}$、$\mathcal{H}_{ac}$和$\mathcal{H}_{sc}$属于@thm:spbd-spectral-subspaces，这些结论逐字适用于无界算子$A$。令$\mathcal{H}_c = \mathcal{H}_{ac} \oplus \mathcal{H}_{sc} = \mathcal{H}_{pp}^\perp$为连续子空间，因此$x \in \mathcal{H}_c$当且仅当$\mu_x$没有原子。所有这些子空间都约化$A$，所以$e^{-itA}$把每个子空间映入自身。$x$的回归振幅是
$$ \langle x, e^{-itA} x \rangle = \int e^{-it\lambda} \, d\mu_x(\lambda) , $$ {#eq:ston-return}
$\mu_x$的傅里叶变换，由@eq:spub-unbounded-norm和极化得到。对特征向量，其模是常数；对@ex:ston-free-gaussian的归一化高斯函数，它是$|1 + 2\pi i t|^{-1/2} \to 0$。维纳定理取时间平均。

::: theorem thm:ston-wiener (维纳关于原子的定理)
设$A$为自伴算子且$x \in \mathcal{H}$。则
$$ \lim_{T \to \infty} \frac1T \int_0^T |\langle x, e^{-itA} x \rangle|^2 \, dt = \sum_{\lambda \in \mathbb{R}} \mu_x(\{ \lambda \})^2 . $$ {#eq:ston-wiener}
特别地，$x \in \mathcal{H}_c$当且仅当时间平均趋近于$0$。
:::

这是**维纳关于原子的定理**：傅里叶变换可以找出原子。

::: proof
写出$\mu = \mu_x$，一个有限测度。然后
$$ |\langle x, e^{-itA} x \rangle|^2 = \int e^{-it\lambda} \, d\mu(\lambda) \int e^{it\lambda'} \, d\mu(\lambda') = \iint e^{-it(\lambda - \lambda')} \, d\mu(\lambda) \, d\mu(\lambda') . $$
被积函数有界且连续，且$\mu \times \mu$有限，所以由@thm:fub-fubini的富比尼定理（$[0, T] \times \mathbb{R}^2$）可得
$$ \frac1T \int_0^T |\langle x, e^{-itA} x \rangle|^2 \, dt = \iint k_T(\lambda - \lambda') \, d\mu(\lambda) \, d\mu(\lambda') , \qquad k_T(u) = \frac1T \int_0^T e^{-itu} \, dt . $$
现在$|k_T| \le 1$，$k_T(0) = 1$；对$u \ne 0$，$k_T(u) = (1 - e^{-iTu})/(iTu)$，所以$|k_T(u)| \le 2/(T|u|) \to 0$。由控制收敛定理（@thm:mct-dominated），积分趋于$(\mu \times \mu)(\Delta)$，其中$\Delta = \{ \lambda = \lambda' \}$是对角集。由托内利定理（@thm:fub-tonelli），$(\mu \times \mu)(\Delta) = \int \mu(\{ \lambda' \}) \, d\mu(\lambda')$。函数$\mu(\{ \lambda' \})$只在可数个原子点上不为零，所以积分为$\sum_\lambda \mu(\{ \lambda \})^2$。这个和为零，当且仅当$\mu_x$没有原子。
:::

在$\mathcal{H}_{ac}$上，还有更强的结论。

::: proposition prop:ston-ac-decay (在绝对连续子空间上的衰减)
设$x \in \mathcal{H}_{ac}$，$y \in \mathcal{H}$。则当$|t| \to \infty$时，$\langle y, e^{-itA} x \rangle \to 0$。
:::

证明见@exr:ston-ac-decay，用到Radon-Nikodym定理（@thm:radn-radon-nikodym）和Riemann-Lebesgue引理（@thm:ftr-riemann-lebesgue）。在$\mathcal{H}_{sc}$上结论可能不成立，例如Cantor测度。

::: example ex:ston-oscillator-returns (振子返回)
设$\bar H$为@prop:spub-oscillator的振子，特征值为$2\pi(2n + 1)$，厄米函数为$e_n$，并设$x = (e_0 + e_1)/\sqrt2$。则$\mu_x = \frac12 \delta_{2\pi} + \frac12 \delta_{6\pi}$，且
$$ |\langle x, e^{-it\bar H} x \rangle|^2 = \frac14 |e^{-2\pi i t} + e^{-6\pi i t}|^2 = \frac14 |1 + e^{-4\pi i t}|^2 = \cos^2(2\pi t) . $$
它的时间平均趋于$\frac14 + \frac14$，且在每个$t \in \frac12 \mathbb{Z}$处返回$1$。@fig:ston-wiener比较了三种情形。
:::

::: figure fig:ston-wiener {fig=n12-ston-wiener width=0.95}
(a) $|\langle x, e^{-itA} x \rangle|^2$ 为 @ex:ston-oscillator-returns 的振子向量和 $-d^2/dx^2$ 下的归一化高斯分布。 (b) 它们的时间平均值分别趋近于 $\frac12$ 和 $0$，以及在 $\bar H \oplus (-d^2/dx^2)$ 下由 $\frac12(e_0 + e_1) \oplus 2^{-1/4} e^{-\pi x^2}$ 与 $L^2(\mathbb{R}) \oplus L^2(\mathbb{R})$ 构成的混合向量的平均值，该值趋近于 $\frac18$。
:::

## RAGE 定理

对于通常的哈密顿量，$\chi_R (1 + H)^{-1}$是紧集，其中$\chi_R$是半径为$R$的球的指示函数。将RAGE定理应用于$D(H)$，并由密度扩展后可知，处于$\mathcal{H}_c$中的态在时间平均意义下离开每一个球，而处于$\mathcal{H}_{pp}$中的态则保持在紧集中。

::: theorem thm:ston-rage (RAGE 定理)
设$A$为自伴算子，$K$为紧算子。

1. 对于$x \in \mathcal{H}_c$，
$$ \lim_{T \to \infty} \frac1T \int_0^T \lVert K e^{-itA} x \rVert^2 \, dt = 0 . $$ {#eq:ston-rage}
2. 对于$x \in \mathcal{H}_{pp}$，轨道$\{ e^{-itA} x : t \in \mathbb{R} \}$具有紧闭包。
:::

**RAGE定理**的名字源自Ruelle、Amrein、Georgescu和Enss。

::: proof
第一部分。设$U(t) = e^{-itA}$，设$P_c$为投影到$\mathcal{H}_c$的运算。设$y \in \mathcal{H}$。由于$U(t) x \in \mathcal{H}_c$，极化恒等式$\langle w, B v \rangle = \frac14 \sum_{k = 0}^{3} i^k \langle v + i^k w, B (v + i^k w) \rangle$以$w = P_c y$和$v = x$为输入给出
$$ |\langle y, U(t) x \rangle|^2 \le \frac14 \sum_{k = 0}^3 |\langle v_k, U(t) v_k \rangle|^2 , \qquad v_k = x + i^k P_c y \in \mathcal{H}_c . $$
由@thm:ston-wiener可知，每一项的时间平均值趋于$0$。这是@eq:ston-rage对$K = \langle y, \cdot \rangle z$一阶秩的情形，同样适用于有限秩$K = \sum_{j=1}^m \langle y_j, \cdot \rangle z_j$，因为$\lVert K v \rVert^2 \le m \sum_j |\langle y_j, v \rangle|^2 \lVert z_j \rVert^2$。对于紧算子$K$，@prop:fred-finite-rank-limit给出一个有限秩$F$，具有$\lVert K - F \rVert \le \varepsilon$，且$\lVert K v \rVert^2 \le 2 \lVert F v \rVert^2 + 2 \varepsilon^2 \lVert v \rVert^2$将上界限制为$2 \varepsilon^2 \lVert x \rVert^2$。

第二部分是@exr:ston-rage-pp。
:::

对于$H = -d^2/dx^2$，$\chi_R (1 + H)^{-1}$的核是$\frac12 \chi_R(x) e^{-|x - y|}$，其平方具有积分$\frac R2$，因此它是紧致的（@prop:cst-hs-compact）。

::: example ex:ston-sech-well (一个有单束缚态的井)
设$H_V = H + V$在$L^2(\mathbb{R})$上，满足$H = -\frac{d^2}{dx^2}$和$V = -2 \operatorname{sech}^2 x$。势能有界且为实数，因此$H_V$在$H^2(\mathbb{R})$上是自伴算子：由@prop:sadj-sum-product的第3部分可知，$(H + V)^* = H^* + V = H + V$。由于$\operatorname{sech}'' = \operatorname{sech} - 2 \operatorname{sech}^3$，函数$\psi = \operatorname{sech}(x)/\sqrt2$，其范数为$1$，满足$H_V \psi = -\psi$。我们引用第12章中的两个事实，其中$H$称为$H_0$，$H_V$称为$H$：$\mathcal{H}_{pp}$由$\psi$（@prop:scat-sech-bound-state）张成，且$\mathcal{H}_c = \mathcal{H}_{ac}$（@thm:scat-agmon-kato-kuroda）。

轨道$e^{it} \psi$使质量$\tanh R$处于$[-R, R]$。对于$x \in \mathcal{H}_c$，质量$\lVert \chi_R e^{-itH_V} x \rVert^2$在时间平均意义下趋于$0$：$\chi_R (H_V + 3)^{-1} = \chi_R (H + 3)^{-1} (I - V (H_V + 3)^{-1})$如上所述是紧集，而对于$x \in D(H_V) \cap \mathcal{H}_c$，一个稠密集，$\chi_R e^{-itH_V} x = \chi_R (H_V + 3)^{-1} e^{-itH_V} (H_V + 3) x$，因此@thm:ston-rage成立。由于$\lVert \chi_R e^{-itH_V} (x - x') \rVert \le \lVert x - x' \rVert$，一致逼近在每一点$x \in \mathcal{H}_c$处都通过极限。@fig:ston-rage展示了两种状态。
:::

::: figure fig:ston-rage {fig=n12-ston-rage width=0.95}
(a) 包裹物$e^{-x^2/2 + 2ix}$在去除其沿$\psi$的分量并归一化后的密度，于$t = 0$、$2$和$4$处，以及四分之一的势能（虚线）。(b) 在$[-5, 5]$处的$\psi$与包裹物的质量，通过@sec:ston-computing的分裂步法计算得出。
:::

::: check chk:ston-rage
1. 设$x = \frac{1}{\sqrt3}(e_0 + e_1 + e_2)$为@ex:ston-oscillator-returns的振子。求@eq:ston-wiener中时间平均的极限。
2. 证明@eq:ston-rage对$K = I$和每一个$x \ne 0$不成立，并解释这为何不违背@thm:ston-rage。
:::
