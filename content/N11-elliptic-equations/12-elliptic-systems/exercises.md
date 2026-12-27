---
title: 练习
---

$U \subset \mathbb{R}^n$是开集，$n \ge 2$，且若无其他说明，系数为实的、有界的且可测的。字母$\omega = \frac{x}{|x|}$和$r = |x|$的含义与@sec:esy-counterexample相同。

::: exercise exr:esy-count {level=1}
设 $n = N = 3$，设 $A$ 是 $3 \times 3$ 矩阵的线性映射。

1. 有多少个系数 $A_{ij}^{\alpha\beta}$？
2. 如果对所有$\xi$和$\eta$都有$A \xi : \eta = \xi : A \eta$，我们能自由选择其中多少个？
3. 在弹性体中，$A \xi$是一个只依赖于$\operatorname{sym} \xi$的对称矩阵，且所考虑的形式是对称的。材料有多少个自由参数？在@eq:esy-lame-coefficients中还剩多少个？
:::

::: exercise exr:esy-rotation-part {level=1}
1. 设 $w \in \mathbb{R}^3$ 和 $u(x) = w \times x$。求 $\nabla u$、$e(u)$ 和 $\sigma(u)$。
2. 在平面上设$u(x) = R x - x$，其中$R$是角度为$\theta$的旋转。求$e(u)$。$\theta = \frac\pi2$的值对@eq:esy-strain有何说明？
:::

::: exercise exr:esy-rank-one {level=1}
1. 证明 $\det(p \otimes q) = 0$ 对于 $p, q \in \mathbb{R}^2$。
2. 证明每一个行列式为$0$的$2 \times 2$矩阵具有形式$p \otimes q$。
3. 这两个事实说明了@prop:esy-separate的哪种形式$|\xi|^2 + t \det \xi$？对于哪些矩阵，它不依赖于$t$？
:::

::: exercise exr:esy-hedgehog-power {level=1}
将$u = \frac{x}{|x|}$代入$\mathbb{R}^n$，$n \ge 3$。计算$\int_{B_r} |\nabla u|^2 \, dx$和$E(0, r)$的@eq:esy-scaled-energy。用@eq:esy-hedgehog-energy检验结果，并计算$n = 4$，其中$\omega_4 = \frac{\pi^2}{2}$。
:::

::: exercise exr:esy-separate-proof {level=2}
证明 @prop:esy-separate。

1. 证明$|\det \xi| \le \frac12 |\xi|^2$，并找出使等号成立的矩阵。
2. 证明三个部分。第三部分从$u \in C_c^\infty(U; \mathbb{R}^2)$开始。
:::

::: exercise exr:esy-rigid {level=2}
刚体运动是这样的场$u(x) = b + Wx$：它满足$b \in \mathbb{R}^n$，其中的$W$是反对称矩阵。

1. 证明每个刚体运动都满足$e(u) = 0$。
2. 证明：对光滑的$u$和所有$i, j, k$，有$\partial_i \partial_j u^k = \partial_i e_{jk} + \partial_j e_{ik} - \partial_k e_{ij}$，其中$e = e(u)$。
3. 设$U$连通，且$u \in H^1(U; \mathbb{R}^n)$满足$e(u) = 0$。证明$u$是刚体运动。
4. 所有刚体运动构成的空间的维数是多少？
:::

::: exercise exr:esy-korn-sharp {level=2}
设 $U \ne \emptyset$。

1. 求 $u \in C_c^\infty(U; \mathbb{R}^n)$、$u \ne 0$，在 @eq:esy-korn中取等号。
2. 证明：对于某个$u \in C_c^\infty(U; \mathbb{R}^n)$，比值$\int |\nabla u|^2 \, dx \, / \int |e(u)|^2 \, dx$可以取到$[1, 2]$中的每一个值，且不能取其他值。
:::

::: exercise exr:esy-triangular {level=2}
设$U$有界，设$a$和$b$是满足@eq:ewk-elliptic的矩阵，设$c$为任意有界的$n \times n$矩阵。考虑关于$u = (u^1, u^2)$的系统
$$ -\operatorname{div}(a \nabla u^1) = f^1 , \qquad -\operatorname{div}(c \nabla u^1 + b \nabla u^2) = f^2 . $$

1. 对每个$f \in L^2(U; \mathbb{R}^2)$，无论$c$多大，都存在且仅存在一个弱解$u \in H_0^1(U; \mathbb{R}^2)$。
2. 当$c$较大时，Legendre 条件可能不成立。找出一个数$K > 0$，使$(u^1, \frac1K u^2)$对应的方程组满足该条件。
3. 设$f = 0$。证明$u^1$在$U$的紧子集上是 Hölder 连续的。若$a$的元素是 Hölder 连续的，证明$u^2$也具有同样的性质。
:::

::: exercise exr:esy-density-curve {level=2}
设$S$为@lem:esy-density-set的集合。

1. 设$g(x) = |x|^{-a}$在$B_1 \subset \mathbb{R}^n$上，关于$0 < a < n$。对于哪些$s$，有$S = \{0\}$？
2. 设$g(x) = |x_2|^{-a}$在$B_1 \subset \mathbb{R}^2$上，且满足$0 < a < 1$。对于哪些$s \in [0, 2)$，$S$是线段$\{ x_2 = 0 \}$？与引理比较。
3. 设$\Gamma \subset U$是一条正长度的曲线。证明不存在$g \in L^1(U)$、$g \ge 0$，在$\Gamma$的每一点$x$处具有$\limsup_{r \to 0} \frac1r \int_{B_r(x)} g \, dy > 0$。
:::

::: exercise exr:esy-giusti-miranda-proof {level=3}
设$n = N \ge 3$、$u(x) = \omega$和$B = p I + q \, \omega \otimes \omega$，其中实数$p$和$q$。

1. 计算当$x \ne 0$时通量$\nabla u + (B : \nabla u) B$及其散度，并推导@eq:esy-gm-condition。
2. 证明 @prop:esy-giusti-miranda。
:::

::: exercise exr:esy-plancherel {level=3}
设$A$为常数。

1. 设$U$非空，且对所有$u \in C_c^\infty(U; \mathbb{R}^N)$都有@eq:esy-garding-constant成立。证明$A$满足 Legendre–Hadamard 条件，其中的系数为$a_0$。用$u(x) = \zeta(x) \, p \cos(k q \cdot x)$和$k \to \infty$进行检验。
2. 设$A$为弹性映射@eq:esy-lame-coefficients。当$u \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$时，利用 Plancherel 定理计算$\int A \nabla u : \nabla u \, dx$。不使用@thm:esy-garding证明其至少为$\min(\mu, \lambda + 2\mu) \int |\nabla u|^2 \, dx$。
:::

::: exercise exr:esy-no-maximum {level=3}
设$\mu > 0$、$\lambda + 2\mu > 0$和$\lambda + \mu \ne 0$。对于一个数$k$，设
$$ u(x) = (1 - |x|^2) \, e_1 + k \, x_1 \, (0, x_2, \dots, x_n) . $$

1. 对于哪些$k$，$u$满足@eq:esy-elasticity且具有$f = 0$？
2. 证明$u^1$在$B_1$中没有最大值原理。
3. 设 $n \ge 3$ 和 $(n - 2) \lambda > 2\mu$。证明 $|u(0)|$ 大于 $|u|$ 在 $\partial B_1$ 上的最大值。
4. $\lambda + \mu = 0$会发生什么？
:::

::: exercise exr:esy-diagonal {level=3}
设矩阵$a$在$U$中满足@eq:ewk-elliptic，且设$u \in H^1(U; \mathbb{R}^N)$在$U$中对$\alpha = 1, \dots, N$满足$\operatorname{div}(a \nabla u^\alpha) = 0$。

1. 对于$\varepsilon > 0$设$v = \sqrt{\varepsilon^2 + |u|^2}$。证明若$U$有界，则$v \in H^1(U)$成立，且$-\operatorname{div}(a \nabla v) \le 0$在弱意义下成立。将方程$\alpha$与$\varphi \, \frac{u^\alpha}{v}$相乘进行检验。
2. 证明$|u|$也是一个亚解，并由此得出$\sup_{B_{R/2}} |u| \le C \, m_2(|u|, B_R)$，其中常数与$N$无关。
3. 设$U$有界，且$|u| \le K$在$\partial U$上成立。证明$|u| \le K$在$U$中成立。
4. 这个证明在哪里使用了所有方程都有相同的矩阵$a$？
:::

::: exercise exr:esy-harmonic-map {level=3}
1. 设 $u \in H^1(U; \mathbb{R}^N)$ 满足 $|u| = 1$ 和 $\varphi \in C_c^\infty(U; \mathbb{R}^N)$。证明 $u_t = \frac{u + t\varphi}{|u + t\varphi|}$ 在 $t = 0$ 处满足 $\frac{d}{dt} \int |\nabla u_t|^2 \, dx = 2 \int \nabla u : \nabla \psi \, dx$，其中 $\psi = \varphi - (u \cdot \varphi) u$，且积分在 $\varphi$ 的支撑集上进行。推导 @eq:esy-harmonic-map。
2. 证明 $u = \frac{x}{|x|}$ 对 $x \ne 0$ 满足 $-\Delta u = |\nabla u|^2 \, u$。
3. 设 $n = 3$。证明 $\frac{x}{|x|}$ 在 $B_1$ 中是一个弱调和映射。
:::

::: exercise exr:esy-degiorgi {level=4 source=degiorgi1968}
设$n = N \ge 3$和$B = pI + q \, \omega \otimes \omega$，其中$p$和$q$为实数。

1. 对于哪些$p$、$q$和$\gamma < \frac n2$，$x \, |x|^{-\gamma}$是$\operatorname{div} \big( \nabla u + (B : \nabla u) B \big) = 0$在$B_1$中的弱解？
2. 设 $p = K (n - 2)$ 和 $q = Kn$，其中 $K > 0$。证明每个指数 $\gamma \in (0, \frac n2)$ 恰好属于一个 $K$。对于哪些 $K$，解是无界的？
3. 这个解族中，无界解对应的$\frac{a_1}{a_0}$可以小到什么程度？与@rem:esy-close比较。
4. 阅读德吉奥吉的论文。他写的是哪个变分积分？他将其与哪个正则性定理作了比较？
:::

::: exercise exr:esy-giusti-miranda-paper {level=4 source=giustimiranda1968b}
设$A(x, z)$如@thm:esy-partial所述。本题证明了@lem:esy-small-energy中的一步，无需@lem:esy-meyers。设$0 < \tau < \frac14$，并假设存在球$B_{R_k}(x_k) \subset U$和解$u_k$满足$R_k \to 0$、$\varepsilon_k^2 = E(x_k, R_k) \to 0$、$\varepsilon_k > 0$，但不满足$E(x_k, \tau R_k) > K \tau^2 \varepsilon_k^2$，其中$E$属于$u_k$。

1. 设$m_k$为$u_k$在$B_{R_k}(x_k)$上的平均值，并设$v_k(y) = \frac{1}{\varepsilon_k} \big( u_k(x_k + R_k y) - m_k \big)$。$v_k$在$B_1$中解的是哪个方程组？计算$\int_{B_1} |\nabla v_k|^2 \, dy$。
2. 证明$v_k$的一个子列在$L^2(B_1)$中收敛于函数$v$，且$v$满足系数为常数的方程组。
3. 若$K$很大，则可导出矛盾；这一界限仅依赖于$n$、$N$、$a_0$和$a_1$。
4. 阅读 Giusti 和 Miranda 的论文。他们假设哪个量很小，得到了哪种奇点集的测度？
:::

::: exercise exr:esy-residual-compute {level=2 compute=true}
1. 在德吉奥吉的系统中，对$n = 3$、$4$、$5$以及$1$与$\frac n2$之间的若干个$p$，计算$x \, |x|^{-p}$的残差@alg:esy-residual，再将其乘以$|x|^{1+p}$。它位于$\gamma$的哪一侧，指向远离$0$的方向？
2. 用二分法求$\gamma$，不使用公式@eq:esy-dg-exponent。
3. 将$B$替换为$\frac12 B$和$2B$，再求出指数。哪些解是无界的？
:::

::: exercise exr:esy-lean-exponent {level=2 lean=true}
在 Lean 中证明：满足$s > 0$和$s^2 = (2n - 2)^2 + 1$的数$\gamma = \frac n2 \big( 1 - \frac1s \big)$满足$\gamma (n - \gamma) \big( (2n-2)^2 + 1 \big) = n^2 (n-1)^2$。这里$n$可以是任意实数。
:::

## 讨论

1. 弹性方程不满足勒让德条件，它们描述的是实际物体。你认为“椭圆”应以何种条件来定义？这适用于什么目的？
2. 有一个定理指出，解在零测度集合之外是光滑的。这对计算机器零件应力的工程师来说够吗？你还会想了解这个集合的其他信息吗？
3. 德吉奥吉先证明了一个定理，然后找到了一个例子来说明它的局限性。接下来你会用这种方式检验哪一个定理？

项目：使用具有一个自由边的弹性板程序。保持右侧节点自由，用恒定力向右拉拽它们，并绘制变形后的板，如@fig:esy-opening所示。将中间处的厚度与平面问题中的泊松比进行比较。
