---
title: 练习
---

::: exercise exr:spub-abs-momentum-domain {level=1}
设 $P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$ 为 $H^1(\mathbb{R})$ 上的动量，如 @ex:spub-momentum 中所述。证明：对 $u \in H^1(\mathbb{R})$，$D(|P|) = H^1(\mathbb{R})$ 和 $\lVert |P| u \rVert = \lVert P u \rVert$ 成立；$H^2(\mathbb{R})$ 上的 $|P|^2 = P^2 = -\frac{d^2}{dx^2}$ 成立；以及 $|P| \ne P$ 成立。$|P|$ 是否是局部算子，即 $u = 0$ 的每个开区间上都有 $|P| u = 0$？用一个支集紧含于 $(0, 1)$ 内的光滑函数 $u \ne 0$ 进行检验，并利用 $L^2$ 中函数的傅里叶变换：若支集紧致，则可延拓为整函数。
:::

::: exercise exr:spub-zero-projection {level=1}
设 $f = \chi_{\{0\}}$。证明对 $\mathbb{R}^n$ 上的 $-\Delta$，$f(-\Delta) = 0$ 成立。对于 @ex:spub-periodic 中的周期算子 $-\Delta_{\mathrm{per}}$，证明 $f(-\Delta_{\mathrm{per}})$ 是到常数函数上的投影，且 $u \mapsto \int_0^1 u$。用 @prop:spub-spectrum-support 解释这一差异。
:::

::: exercise exr:spub-hermite-measure {level=1}
设 $\bar H$ 是 @prop:spub-oscillator 中的振子，其归一化埃尔米特函数为 $e_n$。求 $e_n$ 关于 $\bar H$ 及关于 $u = e_0 + 2 e_1$ 的谱测度。计算 $\lVert e^{-t\bar H} u \rVert$ 和 $\langle u, \bar H u \rangle$，并求 $e_n$ 关于 $\bar H^2 - 1$ 的谱测度。
:::

::: exercise exr:spub-resolvent {level=1}
设 $A$ 是自伴算子，其投影值测度为 $E$，并设 $z \notin \sigma(A)$。证明 $(A - z)^{-1} = \int (\lambda - z)^{-1} \, dE(\lambda)$ 和 $\lVert (A - z)^{-1} \rVert = 1/\operatorname{dist}(z, \sigma(A))$。由此推出：对非实数 $z$，有 $\lVert (A - z)^{-1} \rVert \le 1/|\operatorname{Im} z|$。
:::

::: exercise exr:spub-integral-rules {level=2}
证明 @prop:spub-integral 的第4部分。先证明：如 @eq:spub-measure-change 所示，对 $x \in D_g$ 上的 $\mu_{I(g) x}$，它关于 $\mu_x$ 的密度是 $|g|^2$，并推出 $x \in D(I(f) I(g))$ 当且仅当 $x \in D_g \cap D_{fg}$。证明：对 $x \in D_f$ 以及每一个 $y$，$\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$ 成立。在 $L^2(\mathbb{R})$ 上给出一个例子：满足 $f g = 1$ 时 $I(f) I(g) \ne I(f g)$ 成立；再给一个满足 $f + g = 0$ 的例子，其中 $I(f) + I(g) \ne I(f + g)$ 成立。
:::

::: exercise exr:spub-spectrum-support {level=2}
不用乘法形式证明 @prop:spub-spectrum-support 的第1部分。若 $\lambda$ 在 $E$ 的支集之外，证明 $\int (\lambda - t)^{-1} \, dE(t)$ 有界，并且是 $\lambda - A$ 的逆。若 $\lambda$ 在支集之内，取 $E((\lambda - \frac1n, \lambda + \frac1n))$ 的值域中的单位向量 $x_n$，并证明 $\lVert (A - \lambda) x_n \rVert \le \frac1n$。
:::

::: exercise exr:spub-bounded-support {level=2}
证明：自伴算子$A$有界，当且仅当它的投影值测度$E$有有界支集，且此时$\lVert A \rVert = \sup \{ |\lambda| : \lambda \in \operatorname{supp} E \}$。由此推出：对于无界自伴算子$A$的凯莱变换$V$，有$1 \in \sigma(V)$，尽管$1$从来不是$V$的特征值。
:::

::: exercise exr:spub-eigenvalue-sequence {level=2}
设 $(\lambda_n)$ 是实数，满足 $|\lambda_n| \to \infty$。在 $\ell^2$ 上构造一个具有紧预解式的自伴算子 $A$。它的特征值（按重数计）是 $\lambda_n$。描述 $D(A)$，并证明 $A$ 无界且 $D(A) \ne \ell^2$。当 $\lambda_n = n$ 时，找一个不在 $D(A)$ 中的向量，它属于 $D(A^{1/2})$（由泛函演算对 $A \ge 0$ 定义）。
:::

::: exercise exr:spub-gaussian-rn {level=2}
求 $u(x) = e^{-\pi |x|^2}$ 在 $-\Delta$ 上关于 $\mathbb{R}^n$ 的谱测度。证明其在 $(0, \infty)$ 上具有密度 $\frac{|S^{n-1}|}{4\pi} (\frac{\sqrt\lambda}{2\pi})^{n-1} \lambda^{-1/2} e^{-\lambda/2\pi}$，其中 $|S^{n-1}|$ 为单位球的表面积，且其质量为 $2^{-n/2}$。验证 $n = 1$ 给出 @eq:spub-gaussian-density，并求出 $\int \lambda \, d\mu_u = \lVert \nabla u \rVert^2$。
:::

::: exercise exr:spub-positive {level=3}
称自伴算子$A$为正算子，记作$A \ge 0$，如果对所有$x \in D(A)$都有$\langle x, A x \rangle \ge 0$。证明$A \ge 0$当且仅当$\sigma(A) \subset [0, \infty)$。证明正算子$A$恰有一个正的自伴算子$B$满足$B^2 = A$，即$B = \int \sqrt\lambda \, dE(\lambda)$。当$H^2(\mathbb{R})$时，求$A = -\frac{d^2}{dx^2}$对应的$B$。对于$T$闭且稠密定义的$A = T^* T$，承认$A$是自伴的且$D(A)$是$T$的核心，证明$D(B) = D(T)$且$\lVert B x \rVert = \lVert T x \rVert$。
:::

::: exercise exr:spub-joint-two {level=3}
用另一条路径给出@thm:spub-joint关于两个算子的证明。对于强交换的$A_1$和$A_2$，令$B_k = h(A_k)$，其中$h(t) = t/\sqrt{1 + t^2}$，并证明$N = B_1 + i B_2$是有界正规算子。把@thm:spbd-normal用于$N$，通过$(h, h)$的逆映射将其投影值测度从开正方形$(-1, 1)^2$移到$\mathbb{R}^2$，并证明两个边缘测度分别是$E_{A_1}$和$E_{A_2}$。
:::

::: exercise exr:spub-heat-limit {level=3}
设$A \ge 0$自伴。证明对每个$x$，当$t \to \infty$时$e^{-tA} x \to E(\{0\}) x$，其中$E(\{0\})$是到$\ker A$上的投影。证明该收敛在范数意义下成立，当且仅当$0$不是$\sigma(A)$的极限点。对于$\mathbb{R}^n$上的$-\Delta$，证明对每个$u$都有$e^{t\Delta} u \to 0$，而对所有$t$都有$\lVert e^{t\Delta} \rVert = 1$，并求出$u = e^{-\pi |x|^2}$的收敛速率。
:::

::: exercise exr:spub-neumann {level=3}
设$(J_+ u)(x) = 2^{-1/2} u(|x|)$，它把$L^2(0, \infty)$酉地映到$L^2(\mathbb{R})$中的偶函数上，又设$A_N = J_+^{-1} (-\frac{d^2}{dx^2}) J_+$作用在$J_+^{-1}(H^2(\mathbb{R}) \cap \{ \text{even} \})$上。证明$A_N$是满足$u'(0) = 0$的$-u''$，余弦变换$(C u)(k) = \sqrt{2/\pi} \int_0^\infty u(x) \cos(kx) \, dx$在$L^2(0, \infty)$上是酉的，且$A_N = C^{-1} M_{k^2} C$。求$A_N$的热核，并与@chk:spub-examples的狄利克雷核比较。
:::

::: exercise exr:spub-compact-resolvent-proof {level=3}
给出@thm:spub-compact-resolvent的第二个证明。证明自伴算子$A$有紧预解式，当且仅当对每个$r > 0$，$E((-r, r))$都是有限秩的。对一个方向，使用$E((-r, r)) = R(i) \, g(A)$，其中$g(\lambda) = (i - \lambda) \chi_{(-r, r)}(\lambda)$是有界函数。对另一个方向，用$R(i) E((-r, r))$在范数下逼近$R(i)$。由此推出该定理的两个方向。
:::

::: exercise exr:spub-nelson {level=4 source=nelson1959}
设$X$是$\sqrt z$的黎曼面去掉分支点：把沿$(-\infty, 0]$割开的两个平面交叉粘合，赋以面积测度。平面上每条不经过$0$的水平线和竖直线，都提升为$X$中的两条线，每条都是$\mathbb{R}$的一个副本。设$A$和$B$是$-i \frac{d}{ds}$沿这些水平线和竖直线的限制，其中每条线上的变换按@ex:spub-momentum定义。那么$A$和$B$是自伴的，$e^{isA}$和$e^{itB}$分别把函数沿水平线移动$s$、沿竖直线移动$t$。设$D$是$X$中的紧支光滑函数。证明$A = -i \partial_x$和$B = -i \partial_y$在$D$上作用，二者都把$D$映入自身，并且对$u \in D$有$A B u = B A u$。设$u \in D$支集在某一页的点$(1, \frac12)$附近。证明$e^{2iA} e^{iB} u$和$e^{iB} e^{2iA} u$在同一页的点$(-1, -\frac12)$附近不同，因为从该点出发的两条路径分别从分支点的两侧经过。由此推出$A$和$B$不强交换。
:::

::: exercise exr:spub-stieltjes {level=4 source=stone1932}
本题给出@thm:spub-spectral的第二个证明。设$A$自伴，且对$\operatorname{Im} z > 0$有$F_x(z) = \langle x, (A - z)^{-1} x \rangle$。

1. 证明$F_x$是全纯的，且$\operatorname{Im} F_x(z) = \operatorname{Im} z \, \lVert (A - z)^{-1} x \rVert^2 > 0$、$|F_x(z)| \le \lVert x \rVert^2 / \operatorname{Im} z$，以及当$y \to \infty$时$-i y F_x(i y) \to \lVert x \rVert^2$。
2. 利用这类函数的赫尔格洛茨表示（可承认此结论），得到一个质量为$\lVert x \rVert^2$的正测度$\mu_x$，满足$F_x(z) = \int (t - z)^{-1} \, d\mu_x(t)$，并证明斯蒂尔切斯反演公式：$\frac12 \mu_x([a, b]) + \frac12 \mu_x((a, b)) = \lim_{\varepsilon \to 0} \frac1\pi \int_a^b \operatorname{Im} F_x(\lambda + i \varepsilon) \, d\lambda$。
3. 通过极化定义$E(\Omega)$，使$\langle y, E(\Omega) x \rangle = \mu_{y, x}(\Omega)$，并利用预解式恒等式证明$E$是投影值测度且$A = \int \lambda \, dE(\lambda)$。

最后，证明对任意自伴算子$A$的投影值测度$\frac12 (E([a, b]) + E((a, b))) x = \lim_{\varepsilon \to 0} \frac{1}{2\pi i} \int_a^b (R(\lambda - i\varepsilon) - R(\lambda + i\varepsilon)) x \, d\lambda$，即斯通公式。
:::

::: exercise exr:spub-compute-density {level=2 compute=true}
对于`examples/N12/functionalcalculus`的函数`SpectralMeasure`，计算长度为$L = 40$、取$N = 512$的盒子中$u = e^{-\pi x^2}$的原子和权重。原子为$\lambda_k = 4\pi^2 k^2 / L^2$，而$\pm k$给出同一个原子。用$2 w_k / (\lambda_{k + 1/2} - \lambda_{k - 1/2})$估算$\lambda_k$处的密度，取$\lambda_{k \pm 1/2} = 4\pi^2 (k \pm \frac12)^2 / L^2$，并与@eq:spub-gaussian-density在$k = 1, \dots, 100$处的值比较。然后将由权重得到的$\mu_u([0, \lambda_{K + 1/2}])$与$K = 1, \dots, 100$的精确值$\frac{1}{\sqrt 2} \operatorname{erf} \sqrt{\lambda_{K + 1/2} / 2\pi}$比较。解释为什么分箱为$[\frac{j}{10}, \frac{j+1}{10})$的直方图会失效。
:::

::: exercise exr:spub-lean-cayley {level=2 lean=true}
对实数$t$，用 Lean 和 Mathlib 证明凯莱变换$(t - i)/(t + i)$的范数为$1$：对`t : ℝ`陈述`‖((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)‖ = 1`。将其化归为分子与分母的`Complex.normSq`，二者都等于$t^2 + 1$，最后用`field_simp`完成证明。
:::

## 讨论

- 向同学解释为什么$f(\lambda) = \lambda$给出$A$的全部情况，以及为什么$f$一旦无界就需要定义域。
- @thm:spub-spectral将测度从圆移到直线。讨论圆上的点$1$对$A$意味着什么，以及为什么它没有质量。
- 讨论@sec:spub-computing中的盒算子是否是直线上$-\frac{d^2}{dx^2}$的好模型：它的谱是离散的，但对高斯函数，$f(A_L) u$接近$f(A) u$。
- 项目：在$(0, \pi)$上计算常数函数$1$的热流@alg:spub-sine-calculus，取$m = 64, 128, 256$，并比较@ex:spub-heat-interval的级数在小$t$时的性态。
