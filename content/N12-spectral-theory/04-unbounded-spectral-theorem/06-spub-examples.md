---
title: 例子
---

## 整个空间上的拉普拉斯算子

::: proposition prop:spub-laplacian (拉普拉斯算子)
设$A = -\Delta$定义在$H^2(\mathbb{R}^n)$上。对$[0, \infty)$上的每个博雷尔函数$f$，
$$ E_A(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(4\pi^2 |\xi|^2)} \mathcal{F} , \qquad f(A) = \mathcal{F}^{-1} M_{f(4\pi^2 |\xi|^2)} \mathcal{F} , $$ {#eq:spub-laplacian-calculus}
$u$的谱测度是$\mu_u(\Omega) = \int_{\{ 4\pi^2 |\xi|^2 \in \Omega \}} |\hat u(\xi)|^2 \, d\xi$，其谱$[0, \infty)$纯绝对连续：$\mathcal{H}_{ac} = L^2(\mathbb{R}^n)$。
:::

::: proof
由@prop:sadj-laplacian的证明可知$A = \mathcal{F}^{-1} M_g \mathcal{F}$和$g(\xi) = 4\pi^2 |\xi|^2$，而@eq:spub-laplacian-calculus可由@ex:spub-multiplication-pvm和@eq:spub-unitary-invariance推出。$\mu_u$的公式即普朗歇尔定理。设$N \subseteq [0, \infty)$为勒贝格零测集。在极坐标（@thm:cvar-polar）下，$\{ \xi : 4\pi^2 |\xi|^2 \in N \}$的测度是$\int_0^\infty \chi_N(4\pi^2 r^2) r^{n-1} \, dr$的常数倍。代入变换$s = 4\pi^2 r^2$，它是$(0, \infty)$上的光滑双射，就把这个积分变成零测集$N$上的积分。因此$E_A(N) = 0$，并且每个$\mu_u$都绝对连续。
:::

结合$f(\lambda) = e^{-t\lambda}$、$e^{-it\lambda}$和$(\lambda + 1)^{-1}$，@eq:spub-laplacian-calculus给出@thm:fpde-heat的热半群$e^{t\Delta}$、@thm:fpde-schrodinger的薛定谔群$e^{it\Delta}$以及预解式$(1 - \Delta)^{-1}$，其乘子分别为$e^{-4\pi^2 t |\xi|^2}$、$e^{-4\pi^2 i t |\xi|^2}$和$(1 + 4\pi^2 |\xi|^2)^{-1}$。

::: example ex:spub-gaussian (高斯的谱测度)
设$n = 1$，$u(x) = e^{-\pi x^2}$，则由@thm:ftr-gaussian得$\hat u(\xi) = e^{-\pi \xi^2}$。对$0 \le a < b$，集合$\{ \xi : a < 4\pi^2 \xi^2 < b \}$由关于$0$对称的两个区间组成。用$\lambda = 4\pi^2 \xi^2$作代换，其中$d\xi = d\lambda / (4\pi \sqrt \lambda)$在$\xi > 0$上成立，即得
$$ \mu_u((a, b)) = 2 \int_{\sqrt a / 2\pi}^{\sqrt b / 2\pi} e^{-2\pi \xi^2} \, d\xi = \int_a^b \frac{e^{-\lambda / 2\pi}}{2\pi \sqrt \lambda} \, d\lambda . $$ {#eq:spub-gaussian-density}
所以$\mu_u$在$(0, \infty)$上有密度$e^{-\lambda/2\pi} / (2\pi \sqrt\lambda)$（@fig:spub-gaussian）。取$\lambda = 2\pi s$时，其总质量为$(2\pi)^{-1/2} \int_0^\infty s^{-1/2} e^{-s} \, ds = (2\pi)^{-1/2} \sqrt\pi = 1/\sqrt 2$，即$\lVert u \rVert^2 = \int e^{-2\pi x^2} \, dx$。它的各阶矩为$\int \lambda^k \, d\mu_u = (2\pi)^{k - 1/2} \, \Gamma(k + \frac12)$，全都有限，因此对每个$k$都有$u \in D(A^k)$。密度在$0$处按$\lambda^{-1/2}$发散：在一维情形下，低能部分占的权重很大。
:::

::: figure fig:spub-gaussian {fig=n12-spub-gaussian width=0.95}
$-\frac{d^2}{dx^2}$在$u = e^{-\pi x^2}$下的谱测度。(a) 密度$e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$，以及同一测度的直方图；该直方图由$[-20, 20)$上$u$的$512$点离散傅里叶变换算出。(b) 分布函数$\mu_u([0, \lambda])$，它上升至$1/\sqrt 2$。
:::

## 半直线

在$L^2(0, \infty)$上，算子$-\frac{d^2}{dx^2}$需要在$0$处给定边界条件。奇延拓$(J u)(x) = 2^{-1/2} \operatorname{sgn}(x) \, u(|x|)$是$L^2(0, \infty)$到$L^2(\mathbb{R})$中奇函数空间的酉映射。乘子$4\pi^2 \xi^2$是偶函数，所以$-\frac{d^2}{dx^2}$在$H^2(\mathbb{R})$上把奇函数映为奇函数，而它在奇函数空间中的限制是自伴的。令$A_D^{+} = J^{-1} (-\frac{d^2}{dx^2}) J$定义在$D(A_D^{+}) = J^{-1} (H^2(\mathbb{R}) \cap \{ \text{odd} \})$上，即带狄利克雷条件$u(0) = 0$的算子$-u''$，这是因为$H^2(\mathbb{R})$中的奇函数连续且在$0$处为零。对奇函数$v = J u$，有$\hat v(\xi) = -2^{1/2} i \int_0^\infty u(x) \sin(2\pi x \xi) \, dx$，因此取$k = 2\pi \xi$时，该变换就是正弦变换
$$ (S u)(k) = \sqrt{\frac{2}{\pi}} \int_0^\infty u(x) \sin(k x) \, dx , \qquad k > 0 . $$ {#eq:spub-sine-transform}
由$v$的普朗歇尔定理，$S$在$L^2(0, \infty)$上是酉算子，而@eq:spub-unitary-invariance给出$A_D^{+} = S^{-1} M_{k^2} S$和$f(A_D^{+}) = S^{-1} M_{f(k^2)} S$。所以$\sigma(A_D^{+}) = [0, \infty)$是纯绝对连续的。函数$\sin(k x)$起着特征函数的作用（@fig:spub-halfline）：它们满足$-u'' = k^2 u$和$u(0) = 0$，但不在$L^2(0, \infty)$中。

::: figure fig:spub-halfline {fig=n12-spub-halfline width=0.95}
带狄利克雷条件的半直线。(a) $k = \frac12, 1, 2$时的函数$\sin(kx)$：每个都在$0$处为零并满足$-u'' = k^2 u$，但都不是平方可积的。(b) $u(x) = x e^{-x^2/2}$及其正弦变换$(S u)(k) = k e^{-k^2/2}$，两者是同一个函数。
:::

每个$u \in L^2(0, \infty)$都是这些函数的叠加：$u(x) = \sqrt{2/\pi} \int_0^\infty (S u)(k) \sin(k x) \, dk$；而$e^{-tA_D^{+}} u$是同一叠加，只是带上因子$e^{-t k^2}$。例如$u(x) = x e^{-x^2/2}$时$S u = u$：这只需对$\int_0^\infty e^{-x^2/2} \cos(k x) \, dx = \sqrt{\pi/2} \, e^{-k^2/2}$关于$k$求导。诺伊曼条件$u'(0) = 0$来自偶函数与余弦变换（@exr:spub-neumann）。

## 谐振子

::: proposition prop:spub-oscillator (谐振子)
设$H = -\frac{d^2}{dx^2} + 4\pi^2 x^2$作用在$\mathcal{S}(\mathbb{R})$上，设$e_n$为@thm:plch-hermite-basis的归一化埃尔米特函数。则$H$本质自伴，其闭包$\bar H$以$e_n$为特征向量，对应特征值$\lambda_n = 2\pi(2n + 1)$。其谱$\sigma(\bar H) = \{ 2\pi(2n + 1) : n \ge 0 \}$是纯点谱，并且有$f(\bar H) u = \sum_{n \ge 0} f(\lambda_n) \langle e_n, u \rangle e_n$，其中定义域$D(f(\bar H)) = \{ u : \sum |f(\lambda_n)|^2 |\langle e_n, u \rangle|^2 < \infty \}$。
:::

::: proof
由两次分部积分，$H$在$\mathcal{S}(\mathbb{R})$上对称，而$H e_n = \lambda_n e_n$可由@prop:uncp-oscillator得到。设$U u = (\langle e_n, u \rangle)_{n \ge 0}$，它是$L^2(\mathbb{R})$到$\ell^2$上的酉映射，定义由@thm:plch-hermite-basis给出；又设$T = U^{-1} M U$，其中$M$在$\ell^2$中的最大定义域上乘以$\lambda_n$。$T$是自伴的。对$u \in \mathcal{S}(\mathbb{R})$，有$\langle e_n, H u \rangle = \langle H e_n, u \rangle = \lambda_n \langle e_n, u \rangle$，故$U u \in D(M)$且$U H u = M U u$。因此$\bar H \subset T$。反过来，设$u \in D(T)$且$u_N = \sum_{n < N} \langle e_n, u \rangle e_n \in \mathcal{S}(\mathbb{R})$。则$u_N \to u$且$H u_N = \sum_{n < N} \lambda_n \langle e_n, u \rangle e_n \to T u$，所以$u \in D(\bar H)$且$\bar H u = T u$。因此$\bar H = T$是自伴的。由@ex:spub-diagonal和@eq:spub-unitary-invariance得$E_{\bar H}(\Omega) u = \sum_{\lambda_n \in \Omega} \langle e_n, u \rangle e_n$，这就给出了$f(\bar H)$的公式。该测度的支集是闭集$\{ \lambda_n \}$，而由@prop:spub-spectrum-support，每个$\lambda_n$都是特征值。
:::

$u$的谱测度是$\sum_n |\langle e_n, u \rangle|^2 \delta_{\lambda_n}$。对高斯函数$u = e^{-\pi x^2} = 2^{-1/4} e_0$，它是落在$2^{-1/2} \delta_{2\pi}$处的单点测度；而对$-\frac{d^2}{dx^2}$，同一个$u$的谱测度是分布型的@eq:spub-gaussian-density。@fig:spub-oscillator画出了各能级。算子$-\frac{d^2}{dx^2} + x^2$在@ex:sadj-oscillator中，经尺度变换$x \mapsto x / \sqrt{2\pi}$后等于$\bar H$的$(2\pi)^{-1}$倍，其特征值为$2n + 1$。

::: figure fig:spub-oscillator {fig=n12-spub-oscillator width=0.8}
谐振子$-\frac{d^2}{dx^2} + 4\pi^2 x^2$。势$4\pi^2 x^2$，能级$2\pi(2n + 1)$（$n = 0, \dots, 4$），以及每个能级上的埃尔米特函数$e_n$，其振幅放大四倍。各能级等间距，间距为$4\pi$。
:::

::: check chk:spub-examples
1. 利用$\sin a \sin b = \frac12 (\cos(a - b) - \cos(a + b))$和$\int_0^\infty e^{-tk^2} \cos(k y) \, dk = \frac12 \sqrt{\pi / t} \, e^{-y^2/4t}$，把半直线上的狄利克雷算子$e^{-tA_D^{+}}$写成积分算子。
2. 求谐振子的$e^{-t \bar H} u$和$\lVert e^{-t \bar H} \rVert$，以及当$t \to \infty$时$e^{2\pi t} e^{-t \bar H} u$的极限。
:::
