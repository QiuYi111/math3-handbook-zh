---
title: 预解式意义下的收敛
---

无界算子不在范数意义下收敛，但其预解式可以收敛。这里$A_n$和$A$是自伴的，预解式分别为$R_n(z)$和$R(z)$。

::: definition def:krel-norm-resolvent (范数预解收敛)
若对每一个$z \in \mathbb{C} \setminus \mathbb{R}$都有$\lVert R_n(z) - R(z) \rVert \to 0$，就称$A_n \to A$在范数预解意义下成立。这称为**范数预解收敛**。
:::

::: definition def:krel-strong-resolvent (强预解收敛)
若对每一个$z \in \mathbb{C} \setminus \mathbb{R}$和每一个$x \in \mathcal{H}$都有$R_n(z) x \to R(z) x$，就称$A_n \to A$在强预解意义下成立。这称为**强预解收敛**。
:::

范数预解收敛蕴含强预解收敛。对范数意义而言，$z = i$已足够：若$\lVert R_n(i) - R(i) \rVert \to 0$，则在@eq:krel-resolvent-at-i中$W_n(z) \to W(z)$按范数收敛，所以$W_n(z)^{-1} \to W(z)^{-1}$，进而$R_n(z) \to R(z)$。因此@thm:krel-stability是关于范数预解收敛的定理。

对于自伴算子，$A$，$\lVert R(z) x \rVert^2 = \int |z - t|^{-2} \, d\mu_x(t)$（@prop:spub-integral）得出$\lVert R(z) \rVert \le 1 / \operatorname{dist}(z, \sigma(A))$。

::: theorem thm:krel-spectral-continuity (极限情况下的谱)
1. 若$A_n \to A$在强预解意义下成立且$\lambda \in \sigma(A)$，则存在$\lambda_n \in \sigma(A_n)$，使$\lambda_n \to \lambda$成立。
2. 若$A_n \to A$在范数预解意义下成立且$\lambda \in \mathbb{R} \setminus \sigma(A)$，则存在$\delta > 0$，使得对所有充分大的$n$都有$(\lambda - \delta, \lambda + \delta) \cap \sigma(A_n) = \emptyset$。所以，每个满足$\lambda_{n_k} \in \sigma(A_{n_k})$的数列，其极限都在$\sigma(A)$中。
:::

::: proof
*第一部分.* 若不然，则存在一个$\delta > 0$和一个子列（仍记为$A_n$），使得$\operatorname{dist}(\lambda, \sigma(A_n)) \ge \delta$。令$0 < \eta < \delta / \sqrt2$，$z = \lambda + i\eta$。则$\lVert R_n(z) \rVert \le (\delta^2 + \eta^2)^{-1/2} < \delta^{-1}$。由@prop:spub-spectrum-support，$\lambda$在$A$的谱投影测度$E$的支撑中，所以有单位向量$x$满足$E((\lambda - \eta, \lambda + \eta)) x = x$。它所对应的测度$\mu_x$集中在$(\lambda - \eta, \lambda + \eta)$上，而在那里$|z - t|^2 \le 2\eta^2$，所以
$$ \lVert R(z) x \rVert^2 = \int |z - t|^{-2} \, d\mu_x(t) \ge \frac{1}{2\eta^2} > \frac{1}{\delta^2} . $$
但 $\lVert R(z) x \rVert = \lim_n \lVert R_n(z) x \rVert \le \delta^{-1}$，矛盾。

*第二部分.* 令$2\delta = \operatorname{dist}(\lambda, \sigma(A))$，$I = [\lambda - \delta, \lambda + \delta]$。对$t \in I$，@eq:krel-resolvent-at-i的预解式$W(t)$在$t$上连续且可逆，所以$\lVert W(t)^{-1} \rVert \le M$在$I$上成立。由于$\lVert W_n(t) - W(t) \rVert \le |t - i| \, \lVert R_n(i) - R(i) \rVert \to 0$在$I$上一致成立，当$n$足够大时，对所有$t \in I$，$W_n(t)$都可逆，且由@eq:krel-resolvent-at-i可得$I \subset \rho(A_n)$。若$\lambda_{n_k} \to \lambda \notin \sigma(A)$，则当$k$足够大时，该结论不成立。
:::

因此，取极限时，谱不能突然变大；在范数意义下，谱也不能突然变小。在强意义下，谱可以突然变小，如下例所示。

强收敛很容易验证。设$D$是$A$的核心，且对所有充分大的$n$，每个$\varphi \in D$都属于$D(A_n)$，并且$A_n \varphi \to A \varphi$。对$z \notin \mathbb{R}$和$y = (A - z) \varphi$，
$$ R_n(z) y - R(z) y = R_n(z) \big( (A - z) \varphi - (A_n - z) \varphi \big) = R_n(z) (A - A_n) \varphi \to 0 , $$ {#eq:krel-core-test}
因为$\lVert R_n(z) \rVert \le 1 / |\operatorname{Im} z|$（由@prop:sadj-resolvent-bound）。由于$D$是核心且$\operatorname{ran}(A - z) = \mathcal{H}$，这些$y$是稠密的；同样的界对每个$x$都给出$R_n(z) x \to R(z) x$。

::: example ex:krel-boxes (会生长的盒子)
设$A = -\frac{d^2}{dx^2}$作用在定义域$H^2(\mathbb{R})$上，且$\sigma(A) = [0, \infty)$。对$L > 0$，令$H_L$为$(-L, L)$（@def:qfrm-dirichlet-laplacian）在$L^2(-L, L)$上的狄利克雷拉普拉斯算子，并在$L^2(\mathbb{R} \setminus (-L, L))$上取$-1$倍的恒等算子。由$a = 2L$的@ex:qfrm-box，平移$L$后得
$$ \sigma(H_L) = \{ -1 \} \cup \Big\{ \Big( \frac{k \pi}{2L} \Big)^2 : k \ge 1 \Big\} . $$
对支集包含在$(-L, L)$中的$\varphi \in C_c^\infty(\mathbb{R})$，有$H_L \varphi = -\varphi'' = A \varphi$。$C_c^\infty(\mathbb{R})$是$A$的核心（@prop:ubd-laplacian-core），所以当$L \to \infty$时，由@eq:krel-core-test可得$H_L \to A$在强预解意义下成立。按@thm:krel-spectral-continuity第一部分的要求，本征值填满$[0, \infty)$（@fig:krel-convergence）：它们在$\lambda$附近的间隙约为$\pi \sqrt\lambda / L$。但对每个$L$和$-1 \notin \sigma(A)$，$-1 \in \sigma(H_L)$，所以由第二部分可知，收敛不是范数意义下的。
:::

::: figure fig:krel-convergence {fig=n12-krel-convergence width=0.95}
(a) 当$L = 1, 2, 4, 8$时，$H_L$在$[-1.5, 10]$中的谱（@ex:krel-boxes）。本征值填满$[0, \infty)$，而点$-1$保留下来。(b) $\lVert R_L(i) \varphi - R(i) \varphi \rVert$的误差：在$\varphi = e^{-x^2}$处取$L$，用步长$0.01$的有限差分法计算，采用对数坐标。它按$e^{-cL}$衰减，因为$R(i)\varphi$指数衰减。
:::

::: proposition prop:krel-strong-functions (在强收敛下的函数)
若$A_n \to A$在强预解意义下成立，则对每个有界连续函数$f \colon \mathbb{R} \to \mathbb{C}$和每个$x \in \mathcal{H}$，都有$f(A_n) x \to f(A) x$。
:::

@exr:krel-strong-functions证明了这一点。借助$f(t) = e^{-ist}$可得$e^{-isA_n} x \to e^{-isA} x$：@thm:ston-stone的酉群也强收敛。

::: check chk:krel-convergence
1. 令$A_n = n I$。证明$R_n(i) \to 0$按范数成立，且$0$不是自伴算子的预解式。
2. 在@ex:krel-boxes中，取$\varphi \in C_c^\infty(\mathbb{R})$，其支撑在$(-1, 1)$上。对于哪些$L$，有$(H_L - A) \varphi = 0$？
:::
