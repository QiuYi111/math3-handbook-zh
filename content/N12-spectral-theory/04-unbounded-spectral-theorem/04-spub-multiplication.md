---
title: 函数演算与乘积形式
---

::: definition def:spub-functional-calculus (函数演算)
设$A$为自伴算子，其投影值测度为$E$。对于博雷尔函数$f \colon \mathbb{R} \to \mathbb{C}$，在$D(f(A)) = \{ x : \int |f|^2 \, d\mu_x < \infty \}$上定义$f(A) = \int f \, dE$。映射$f \mapsto f(A)$称为**自伴算子的函数演算**。
:::

由 @prop:spub-integral 可知，$f(A)$ 是闭的、正规的，满足 $f(A)^* = \overline f(A)$，并且当 $f$ 为实数时是自伴的。当 $f$ 有界时，它也有界，且 @thm:spbd-borel-calculus 的规则成立，证明与原来相同：$f \mapsto f(A)$ 是乘法性的 $*$ 映射，逐点有界的极限给出强极限。取 $f(\lambda) = \lambda$ 时，由 @thm:spub-spectral 得到 $A$。由 @prop:spub-integral 的第4部分及归纳法，$A^k = \int \lambda^k \, dE$ 在 $D(A^k) = \{ x : \int \lambda^{2k} \, d\mu_x < \infty \}$ 上成立，因此对每个多项式 $p$，$p(A) = \int p \, dE$ 成立。此外，若 $f = g$ 只在集合 $N$ 上有例外，且 $E(N) = 0$，则 $f(A) = g(A)$。

函数演算在酉映射 $U \colon \mathcal{H} \to \mathcal{K}$ 下不变：$\Omega \mapsto U E(\Omega) U^{-1}$ 是一个投影值测度，它关于 $\lambda$ 的积分是 $U A U^{-1}$，因此由唯一性，它就是 $U A U^{-1}$ 的测度，且
$$ f(U A U^{-1}) = U f(A) U^{-1} . $$ {#eq:spub-unitary-invariance}

::: example ex:spub-multiplication-pvm (乘法算子的函数)
设$(X, \mu)$为一个$\sigma$-有限测度空间，$g$是定义在$X$上的实可测函数。则$M_g$是自伴算子（@ex:sadj-multiplication-adjoint），且对每个博雷尔函数$f$，有$E_{M_g}(\Omega) = M_{\chi_\Omega \circ g}$和$f(M_g) = M_{f \circ g}$，在最大定义域上成立。事实上，$G(\Omega) = M_{\chi_\Omega \circ g}$是一个投影值测度（由$L^2(X, \mu)$中的控制收敛定理可得），且对简单函数$f$有$\int f \, dG = M_{f \circ g}$，因而由一致极限，对有界函数$f$也成立。$u$的谱测度是$\mu^G_u(\Omega) = \int_{g^{-1}(\Omega)} |u|^2 \, d\mu$，所以$\int |f|^2 \, d\mu^G_u = \int |f \circ g|^2 |u|^2 \, d\mu$，且$\int f \, dG$的定义域就是$M_{f \circ g}$的最大定义域。在其上，截断$(f_n \circ g) u$在$L^2$中收敛于$(f \circ g) u$，由控制收敛定理可得。取$f(\lambda) = \lambda$，得$\int \lambda \, dG = M_g$，故由唯一性得$G = E_{M_g}$。
:::

取@eq:spub-unitary-invariance时，这就是@sec:spub-opening的函数演算：由@eq:spub-laplacian-line，对每个博雷尔函数$f$，有$f(-\frac{d^2}{dx^2}) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$。动量的情形也相同。

::: example ex:spub-momentum (动量的谱投影)
设 $P = -i \frac{d}{dx}$ 在 $H^1(\mathbb{R})$ 上。由 @sec:sadj-examples，$P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$，故 $E_P(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(2\pi\xi)} \mathcal{F}$ 且 $f(P) = \mathcal{F}^{-1} M_{f(2\pi\xi)} \mathcal{F}$。投影 $\chi_{(-\infty, 0)}(P)$ 保持负频率：其值域由满足 $\hat u = 0$ 在 $(0, \infty)$ 上的 $u \in L^2(\mathbb{R})$ 组成。例如 $v(x) = (1 + i x)^{-1}$ 有 $\hat v(\xi) = 2\pi e^{2\pi\xi} \chi_{(-\infty, 0)}(\xi)$，因为 $\int_{-\infty}^0 2\pi e^{2\pi \xi (1 + i x)} \, d\xi = (1 + i x)^{-1}$。所以 $\chi_{(-\infty, 0)}(P) v = v$，且 $\chi_{(-\infty, 0)}(P) \overline v = 0$。$|P|$ 是乘子 $2\pi |\xi|$，$\operatorname{sgn}(P)$ 是乘子 $\operatorname{sgn} \xi$，由于 $E_P(\{0\}) = 0$ 而是酉的，它们给出极分解 $P = \operatorname{sgn}(P) \, |P|$，且 $P^2 = |P|^2 = -\frac{d^2}{dx^2}$ 在 $H^2(\mathbb{R})$ 上。
:::

可分空间上的每个自伴算子都能这样表示为乘法算子。证明借助有界函数$h(t) = t / \sqrt{1 + t^2}$归结到第三章：它把$\mathbb{R}$一一映射到$(-1, 1)$，其逆为$s / \sqrt{1 - s^2}$。令$\tilde h \colon \mathbb{R} \to \mathbb{R}$在$(-1, 1)$上取此逆，在其余处取$0$，于是$\tilde h \circ h$是恒等映射。

::: theorem thm:spub-multiplication-form (乘法形式)
设$\mathcal{H}$可分，$A$是$\mathcal{H}$上的自伴算子。则存在有限测度空间$(X, \mu)$、定义在$X$上的实可测函数$g$，以及酉算子$W \colon L^2(X, \mu) \to \mathcal{H}$，使得$W^{-1} A W = M_g$在最大定义域$\{ u : g u \in L^2(X, \mu) \}$上成立。于是对每个博雷尔函数$f$，有$W^{-1} f(A) W = M_{f \circ g}$。
:::

::: proof
$B = h(A)$是有界的、自伴的，因为$h$是实值的且满足$|h| < 1$。由@thm:spbd-multiplication-form可知，存在有限测度空间$(X, \mu)$、有界实可测函数$k$以及酉算子$W$，使得$W^{-1} B W = M_k$成立。

@lem:spub-image 的像 $h_* E_A$ 是支撑在 $[-1, 1]$ 中的投影值测度，且 $\int s \, d(h_* E_A)(s) = \int h \, dE_A = B$。由 @thm:spbd-spectral 中的唯一性，$h_* E_A = E_B$。由于 $\tilde h \circ h$ 是恒等映射，@lem:spub-image 给出 $E_A = \tilde h_* E_B$ 和 $A = \int \lambda \, dE_A(\lambda) = \int \tilde h \, dE_B = \tilde h(B)$。由 @ex:spub-multiplication-pvm 和 @eq:spub-unitary-invariance，$W^{-1} \tilde h(B) W = M_{\tilde h \circ k}$。所以 $g = \tilde h \circ k$ 成立。最后的陈述由 @ex:spub-multiplication-pvm 得出。
:::

在乘法形式下，$E(\Omega)$ 变为乘以 $\chi_{g^{-1}(\Omega)}$，$W u$ 的谱测度是 $|u|^2 \mu$ 在 $g$ 下的像。@fig:spub-multiplication 表示 $-\frac{d^2}{dx^2}$，其中 $X = \mathbb{R}$ 为勒贝格测度，$W = \mathcal{F}^{-1}$，$g(\xi) = 4\pi^2 \xi^2$。这个 $\mu$ 不是有限的，而 @ex:spub-multiplication-pvm 允许这样；证明使 $\mu$ 变为有限，代价是 $X$ 不够明确。

::: figure fig:spub-multiplication {fig=n12-spub-multiplication width=0.95}
$-\frac{d^2}{dx^2} = \mathcal{F}^{-1} M_{4\pi^2 \xi^2} \mathcal{F}$ 在 $u(x) = e^{-\pi x^2}$ 下的两边。(a) 位置空间中的 $u$ 和 $-u'' = (2\pi - 4\pi^2 x^2) e^{-\pi x^2}$。(b) $\hat u(\xi) = e^{-\pi \xi^2}$ 和 $4\pi^2 \xi^2 e^{-\pi \xi^2}$：算子只做乘法。
:::

::: proposition prop:spub-spectrum-support (谱与支撑集)
设$A$为自伴算子，其投影值测度为$E$。

1. $\sigma(A)$是$E$的支撑集。如果$W^{-1} A W = M_g$如@thm:spub-multiplication-form所示，则是$g$的本质范围。
2. $\lambda$是$A$的特征值当且仅当$E(\{\lambda\}) \ne 0$，且$E(\{\lambda\})$是投射到$\ker(A - \lambda)$上的正交投影。
:::

::: proof
*第2部分。* 由@prop:spub-integral的第3部分，$A - \lambda = \int (t - \lambda) \, dE(t)$，所以对$x \in D(A)$，由@eq:spub-unbounded-norm得$\lVert (A - \lambda) x \rVert^2 = \int (t - \lambda)^2 \, d\mu_x(t)$。当且仅当$\mu_x$集中在$\{ \lambda \}$上时它为零，即$\mu_x(\mathbb{R} \setminus \{\lambda\}) = \lVert x - E(\{\lambda\}) x \rVert^2 = 0$。而每个满足$E(\{\lambda\}) x = x$的$x$都属于$D(A)$，因为此时$\int t^2 \, d\mu_x = \lambda^2 \lVert x \rVert^2$。

*第1部分，对可分的 $\mathcal{H}$。* 从 @thm:spub-multiplication-form 中取 $W$ 和 $g$。由 @ex:spub-multiplication-pvm，$W^{-1} E((\lambda - \varepsilon, \lambda + \varepsilon)) W$ 是乘以 $\{ |g - \lambda| < \varepsilon \}$ 的指示函数的乘法算子，当且仅当该集合是 $\mu$-零测集时它等于 $0$。所以 $\lambda$ 在 $E$ 的支撑集外，当且仅当它在 $g$ 的本质值域外（@def:ubd-essential-range）。由 @thm:ubd-multiplication-spectrum，$g$ 的本质值域是 $\sigma(M_g)$，且由于酉等价保持谱，$\sigma(M_g) = \sigma(A)$。
:::

@exr:spub-spectrum-support证明了对任意$\mathcal{H}$的第1部分，其中$(\lambda - t)^{-1}$如@prop:spbd-support后的注记所述。@def:spbd-spectral-types的谱类型可以沿用：$\mathcal{H}_{pp}$、$\mathcal{H}_{ac}$和$\mathcal{H}_{sc}$由谱测度定义，@thm:spbd-spectral-subspaces的证明给出了分解。要说明这三者能约化$A$，还需要新的一步。设$P$为其中一个子空间上的投影。对值域中的$x$，$E(\Omega) x$的谱测度是$\chi_\Omega \mu_x$，与$\mu_x$同类型。所以有界自伴算子$E(\Omega)$把$P$的值域映入自身，并与$P$交换；$R(i) = \int (i - t)^{-1} \, dE(t)$也如此。对$D(A)$中的$x = R(i) y$，有$P x = R(i) P y \in D(A)$和$(i - A) P x = P y = P (i - A) x$，所以$P A \subset A P$。

::: check chk:spub-multiplication
1. 对$P = -i \frac{d}{dx}$，把$E_P([0, 2\pi])$和$e^{i s P}$表示为傅里叶乘子，并求$u \in L^2(\mathbb{R})$下的$(e^{i s P} u)(x)$。
2. 设$A$为自伴算子，且满足$\sigma(A) = \{ 0 \}$。证明$A = 0$。
:::
