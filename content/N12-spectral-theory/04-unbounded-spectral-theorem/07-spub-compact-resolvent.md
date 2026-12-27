---
title: 紧预解式
---

@prop:spub-oscillator的谐振子表现得像一个矩阵，有特征向量组成的正交归一基，特征值趋于无穷。本节通过预解式来刻画这类算子；这正是证明有界区域上的微分算子的特征函数构成一组基的通常方法。

::: definition def:spub-compact-resolvent (紧预解式)
若对某个$z \in \rho(A)$，$R(z) = (z - A)^{-1}$是紧的，就称自伴算子$A$具有**紧预解式**。
:::

则对每个$w \in \rho(A)$，$R(w)$都是紧的，因为预解式恒等式$R(z) - R(w) = (w - z) R(z) R(w)$给出$R(w) = R(z) ( I - (w - z) R(w) )$。

::: theorem thm:spub-compact-resolvent (紧预解式与特征向量)
设$A$是无限维希尔伯特空间$\mathcal{H}$中的自伴算子。以下条件等价。

1. $A$具有紧预解式。
2. $\mathcal{H}$有一组完备正交归一序列$(e_n)$满足$A e_n = \lambda_n e_n$，其中每个特征值重数有限，且$|\lambda_n| \to \infty$。

则$\sigma(A) = \{ \lambda_n : n \ge 1 \}$，谱中每一点都是特征值，并且对每个博雷尔函数$f$都有$f(A) u = \sum_n f(\lambda_n) \langle e_n, u \rangle e_n$，其中$D(f(A)) = \{ u : \sum_n |f(\lambda_n)|^2 |\langle e_n, u \rangle|^2 < \infty \}$。
:::

::: proof
1推出2。设$k(\lambda) = (1 + \lambda^2)^{-1}$，$K = k(A) = R(i) R(-i)$，这里用到@prop:spub-integral的第3部分以及@prop:spub-commuting-resolvents的证明中的公式$R(z) = \int (z - \lambda)^{-1} \, dE$。$K$是紧的自伴算子，并且是单射：$\lVert K x \rVert^2 = \int k^2 \, d\mu_x$为零当且仅当$\mu_x = 0$。由@thm:cst-spectral，$\mathcal{H}$是以$\ker(K - \kappa)$为特征值（$\kappa \ne 0$）的特征子空间的正交和，每个都是有限维的，且特征值$\kappa$趋于$0$。对$\kappa \in (0, 1]$，令$\beta = (\kappa^{-1} - 1)^{1/2}$。把@prop:spub-spectrum-support第2部分的论证用于$K - \kappa = \int (k - \kappa) \, dE$，可知$\ker(K - \kappa)$是$E(k^{-1}(\kappa)) = E(\{ \beta, -\beta \})$的值域；由@prop:spub-spectrum-support第2部分，它等于$\ker(A - \beta) \oplus \ker(A + \beta)$。$A$的这些有限维特征子空间各自的正交归一基合在一起，就构成特征向量组成的完备正交归一序列。每个特征值$\pm \beta$的重数有限；又因为$\kappa \to 0$，而每个$\kappa$只在有限多个$n$处出现，所以$|\lambda_n| \to \infty$。

*2 推出 *1。设 $U u = (\langle e_n, u \rangle)_n$，是将 $\ell^2$单位映射到 $M$的映射，且 $\lambda_n$在最大定义域上的乘法算子为 $u \in D(A)$。对于 $\langle e_n, A u \rangle = \langle A e_n, u \rangle = \lambda_n \langle e_n, u \rangle$、$A \subset U^{-1} M U$，有 $(U^{-1} M U)^* = U^{-1} M U \subset A^* = A$。两者均为自伴算子，因此相等：@ex:spub-diagonal。由 @eq:spub-unitary-invariance和 $f(A) u = \sum_n f(\lambda_n) \langle e_n, u \rangle e_n$可知，$R(i) u = \sum_n (i - \lambda_n)^{-1} \langle e_n, u \rangle e_n$，如所声称。特别地，$\varepsilon > 0$时，仅有有限多个 $n$满足 $|i - \lambda_n|^{-1} \ge \varepsilon$，因此部分和是有限秩算子，且在范数下收敛于 $R(i)$，故 $R(i)$是紧算子。

关于谱的结论由@prop:spub-spectrum-support得到，因为$\sum_n \delta_{\lambda_n}$的支撑集是闭集$\{ \lambda_n \}$。
:::

振子由定理知其预解式是紧的，而$-\Delta$在$\mathbb{R}^n$上不是：其谱$[0, \infty)$根本没有特征值。

::: example ex:spub-dirichlet-interval (区间上的狄利克雷算子)
设$A_D$为@ex:sadj-dirichlet在$L^2(0, 1)$上的算子。该公式给出$A_D^{-1} f = \int_0^1 G(x, t) f(t) \, dt$与格林函数$G(x, t) = \min(x, t) (1 - \max(x, t))$。$G$连续，因此$A_D^{-1}$是希尔伯特-施密特算子（@thm:cst-hilbert-schmidt-kernel），由@prop:cst-hs-compact知它是紧算子，且$A_D$具有紧预解式，满足$z = 0$。特征向量满足$-u'' = \lambda u$与$u(0) = u(1) = 0$，所以它是$\sin k\pi x$的倍数，且满足$\lambda = (k\pi)^2$。由@thm:spub-compact-resolvent，函数$\sqrt 2 \sin k\pi x$、$k \ge 1$构成完备正交归一序列，这是正弦级数完备性的第二个证明。
:::

::: example ex:spub-periodic (周期算子)
设$P_0 = -i \frac{d}{dx}$满足$u(1) = u(0)$，$A_\theta$为@ex:sadj-momentum-theta的算子，满足$\theta = 0$。用常数变易法解$i u' + z u = f$与$u(1) = u(0)$，当$z \notin 2\pi \mathbb{Z}$时得
$$ R(z) f(x) = -i \int_0^1 e^{iz(x - t)} \Big( \frac{e^{iz}}{1 - e^{iz}} + \chi_{\{ t < x \}} \Big) f(t) \, dt , $$
这是一个具有有界核的积分算子，因此是紧算子。特征向量满足$-i u' = \lambda u$与$u(1) = u(0)$，所以它们是$e^{2\pi i k x}$、$\lambda = 2\pi k$，其中$k \in \mathbb{Z}$，且构成完备正交归一系。那么$-\Delta_{\mathrm{per}} = P_0^2 = \int \lambda^2 \, dE_{P_0}$就是周期算子$-u''$，其中$u$和$u'$是周期函数，它是周期拉普拉斯算子$\Delta_{\mathrm{per}}$的相反数。它的特征值为$4\pi^2 k^2$，当$k \ge 1$时重数为$2$，特征向量为$e^{\pm 2\pi i k x}$；由定理知它具有紧预解式。
:::

同样的论证也适用于紧区间上、带有分离边界条件或周期边界条件的每个正则 Sturm-Liouville 算子。其预解式是具有连续核的积分算子，因此有一组正交归一特征函数基。

::: example ex:spub-heat-interval (区间上的热算子)
在$L^2(0, \pi)$上，尺度变换$x \mapsto x/\pi$将@ex:spub-dirichlet-interval变成狄利克雷算子$A$，其特征值为$k^2$，特征向量为$\sqrt{2/\pi} \sin kx$。由@thm:spub-compact-resolvent，当$t > 0$时，
$$ e^{-tA} u(x) = \int_0^\pi p_t(x, y) u(y) \, dy , \qquad p_t(x, y) = \frac{2}{\pi} \sum_{k \ge 1} e^{-k^2 t} \sin kx \sin ky . $$
级数一致收敛，因为$\sum e^{-k^2 t} < \infty$，所以可以把求和移到积分外。当$u = 1$时，由$\langle \sin kx, 1 \rangle = (1 - (-1)^k)/k$与$e^{-tA} 1 = \frac{4}{\pi} \sum_{k \text{ odd}} k^{-1} e^{-k^2 t} \sin kx$。当$t = 0$时，这是常数$1$的傅里叶正弦级数，它在$L^2$中收敛，但不一致收敛。当$t$较大时，第一项$\frac{4}{\pi} e^{-t} \sin x$占主导。一般地，$\lVert e^{-tA} \rVert = e^{-t}$即最低特征值处的取值。
:::

::: pitfall
离散特征值并不足够。当$A$具有紧预解式时，作用在$\ell^2(\mathcal{H})$上的算子$A \oplus A \oplus \cdots$与$A$有相同的特征值，每个特征值都有无穷重数，而它的预解式不是紧的。还需要$|\lambda_n| \to \infty$：在$\ell^2$上乘以$1/n$的乘法算子有单特征值，但在$i$处的预解式不是紧的，因为$(i - 1/n)^{-1} \to -i \ne 0$。
:::

::: check chk:spub-compact-resolvent
1. 证明：无限维空间上的有界自伴算子永远没有紧预解式。
2. 对于周期算子，求$e^{t \Delta_{\mathrm{per}}} u$及其在$t \to \infty$时的极限。
:::
