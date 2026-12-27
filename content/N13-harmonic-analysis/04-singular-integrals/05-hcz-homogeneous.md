---
title: 齐次核
---

设$\Omega$是定义在球面$S^{n-1}$上的函数，且设$K(x) = \Omega(x / |x|) \, |x|^{-n}$。则对$r > 0$有$K(rx) = r^{-n} K(x)$。由极坐标
$$ \int_{r < |x| < R} K(x) \, dx = \log \frac Rr \int_{S^{n-1}} \Omega \, d\sigma . $$
所以@eq:hcz-cancel成立仅当$\Omega$的均值为$0$，此时对所有$r$和$R$，积分等于$0$。若再有$\Omega$连续可微，则$\nabla K(rx) = r^{-n-1} \nabla K(x)$成立。因此$|\nabla K(x)| \le A |x|^{-n-1}$，且@thm:hcz-main以极限$L = 0$适用。对于这些核，我们可以计算$T$的乘子。如同第3章，我们称它为$T$的符号。

::: proposition prop:hcz-symbol (齐次核的符号) {lean="none: new; Mathlib has multipliers of tempered distributions, but no symbol of a singular kernel"}
设$\Omega$是$S^{n-1}$上的有界贝尔函数，且$\int \Omega \, d\sigma = 0$。对$\xi \ne 0$和$\omega = \xi / |\xi|$，令
$$ m(\xi) = \int_{S^{n-1}} \Omega(\theta) \Big( \log \frac{1}{|\omega \cdot \theta|} - \frac{i \pi}{2} \operatorname{sgn}(\omega \cdot \theta) \Big) d\sigma(\theta) . $$ {#eq:hcz-symbol}
积分$\int_{\varepsilon < |x| < R} K(x) e^{-2\pi i x \cdot \xi} dx$的绝对值至多为$C_n \sup |\Omega|$，且当$\varepsilon \to 0$和$R \to \infty$时趋于$m(\xi)$。对于$f \in L^2(\mathbb{R}^n)$，截断$T_{\varepsilon,R} f$和$T_\varepsilon f$在$L^2$中收敛到乘子为$m$的算子。
:::

::: proof
设$s = \omega \cdot \theta$、$a = 2\pi \varepsilon |\xi|$和$b = 2\pi R |\xi|$。在极坐标中，取$t = 2\pi r |\xi|$，该积分是
$$ \int_{S^{n-1}} \Omega(\theta) \int_a^b e^{-its} \, \frac{dt}{t} \, d\sigma(\theta) = \int_{S^{n-1}} \Omega(\theta) \int_a^b \big( e^{-its} - \cos t \big) \, \frac{dt}{t} \, d\sigma(\theta) , $$
因为$\Omega$的均值为$0$。在球面上，使$s = 0$成立的集合的测度为$0$。设$s \ne 0$。内层积分的实部为
$$ \int_{a|s|}^{b|s|} \frac{\cos u}{u} \, du - \int_a^b \frac{\cos u}{u} \, du = \int_{a|s|}^a \frac{\cos u}{u} \, du - \int_{b|s|}^b \frac{\cos u}{u} \, du . $$
右边的两个积分都至多为$\log \frac{1}{|s|}$。当$a \to 0$时，第一个趋于$\log \frac{1}{|s|}$，因为$\cos u \to 1$。当$b \to \infty$时，由分部积分，第二个趋于$0$。虚部为$-\operatorname{sgn}(s) \int_{a|s|}^{b|s|} \frac{\sin u}{u} \, du$。由@prop:res-dirichlet-integral可知，它被常数$C$有界，并趋于$-\frac\pi2 \operatorname{sgn}(s)$。

所以内层积分至多为$2 \log \frac{1}{|s|} + C$。它在球面上可积。由$\sigma$的旋转不变性，可取$\omega = e_1$，则
$$ \frac1n \int_{S^{n-1}} \log \frac{1}{|\theta_1|} \, d\sigma(\theta) \le \int_{|x| < 1} \log \frac{1}{|x_1|} \, dx \le 2^{n-1} \int_{-1}^1 \log \frac{1}{|t|} \, dt = 2^n , $$
第一步用到$r < 1$时的$\log \frac{1}{r |\theta_1|} \ge \log \frac{1}{|\theta_1|}$。由控制收敛定理得到界和极限。由Plancherel定理和控制收敛定理，$T_{\varepsilon,R} f$在$L^2$中收敛。由于对$R \to \infty$，在每一点有$T_{\varepsilon,R} f \to T_\varepsilon f$，Fatou引理给出$T_\varepsilon f$的相同极限。
:::

该符号在射线上为常数，即$m(r\xi) = m(\xi)$。偶的$\Omega$只见到对数，奇的$\Omega$只见到符号。

::: example ex:hcz-symbol ($(x_1^2 - x_2^2) / |x|^4$的符号)
在平面中设$\theta = (\cos \varphi, \sin \varphi)$和$\Omega(\theta) = \cos 2\varphi$，因此$K(x) = \frac{x_1^2 - x_2^2}{|x|^4}$。设$\omega = (\cos \psi, \sin \psi)$和$t = \varphi - \psi$。则$\omega \cdot \theta = \cos t$和$\cos 2\varphi = \cos 2t \cos 2\psi - \sin 2t \sin 2\psi$。含$\sin 2t$的项关于$t$是奇的，因此给出$0$。分部积分给出
$$ m(\xi) = -\cos 2\psi \int_{-\pi}^\pi \cos 2t \, \log |\cos t| \, dt = -\cos 2\psi \int_{-\pi}^\pi \sin^2 t \, dt = -\pi \, \frac{\xi_1^2 - \xi_2^2}{|\xi|^2} . $$ {#eq:hcz-symbol-example}
核旋转时，其符号也随之旋转。旋转$45$度使$x_1^2 - x_2^2$变为$2 x_1 x_2$，因此$\frac{x_1 x_2}{|x|^4}$的符号为$-\pi \frac{\xi_1 \xi_2}{|\xi|^2}$。这就证明了$T_{12}$的核为@eq:hcz-mixed-kernel。又$\frac{\xi_1^2}{|\xi|^2} = \frac12 + \frac12 \cdot \frac{\xi_1^2 - \xi_2^2}{|\xi|^2}$，所以$T_{11}$等于$\frac12 I$加上核为$-\frac{1}{2\pi} K$的奇异积分。
:::

## 奇核

对于奇的$\Omega$，存在一个证明$L^p$上界的论证，完全不用光滑性。在极坐标中，沿方向$\theta$的射线上的积分与沿方向$-\theta$的射线上的积分合起来，就是一条直线上的希尔伯特变换。@fig:hcz-rotations说明了同一方向的直线如何铺满平面。

::: figure fig:hcz-rotations {fig=n13-hcz-rotations width=0.95}
左：过$x$且方向为$\theta$的直线，截去直线上的点$x - t\theta$中满足$|t| < \varepsilon$的那些点。右：对固定的$\theta$，平面是若干平行直线的并集，每条直线对应一个与$\theta$正交的$x'$。在每条直线上，$H_{\theta,\varepsilon}$是关于变量$s$的$x = x' + s\theta$的截断希尔伯特变换。
:::

::: theorem thm:hcz-rotations (旋转法) {lean="none: new; Mathlib has no singular integrals"}
设$\Omega \in L^1(S^{n-1})$为奇数，$\Omega(-\theta) = -\Omega(\theta)$，设$K(x) = \Omega(x / |x|) |x|^{-n}$和$1 < p < \infty$。对于$f \in L^p(\mathbb{R}^n)$和$\varepsilon > 0$，积分$T_\varepsilon f(x)$几乎对所有$x$绝对收敛，且$T_\varepsilon f$在$L^p$中对$\varepsilon \to 0$收敛。极限$Tf$满足
$$ \lVert Tf \rVert_p \le \frac\pi2 \, \lVert H \rVert_p \int_{S^{n-1}} |\Omega| \, d\sigma \ \lVert f \rVert_p , $$ {#eq:hcz-rotations}
其中$\lVert H \rVert_p$是希尔伯特变换在$L^p(\mathbb{R})$上的范数。
:::

::: proof
一个方向。对于单位向量$\theta$，令
$$ H_{\theta,\varepsilon} f(x) = \frac1\pi \int_{|t| > \varepsilon} f(x - t\theta) \, \frac{dt}{t} . $$
写成$x = x' + s\theta$，其中$x' \cdot \theta = 0$，且$f_{x'}(s) = f(x' + s\theta)$。由托内利定理，对几乎每一个$x'$有$f_{x'} \in L^p(\mathbb{R})$，且$H_{\theta,\varepsilon} f(x) = (H_\varepsilon f_{x'})(s)$。对@eq:hcz-hilbert的$p$次幂在$x'$上积分，得到$\lVert H_{\theta,\varepsilon} f \rVert_p \le h_p \lVert f \rVert_p$。在$x'$中应用控制收敛定理，并利用上界$(2 h_p)^p \lVert f_{x'} \rVert_p^p$，
$$ \lVert H_{\theta,\varepsilon} f - H_{\theta,\varepsilon'} f \rVert_p \to 0 , \qquad \lim_{\varepsilon \to 0} \lVert H_{\theta,\varepsilon} f \rVert_p = \Big( \int \lVert H f_{x'} \rVert_p^p \, dx' \Big)^{1/p} \le \lVert H \rVert_p \lVert f \rVert_p . $$ {#eq:hcz-direction}

闵可夫斯基积分不等式。设$G$是关于$x$和$\theta$的博雷尔函数，且$\mu$是球面上的有限测度。则
$$ \Big\lVert \int |G(\cdot, \theta)| \, d\mu(\theta) \Big\rVert_p \le \int \lVert G(\cdot, \theta) \rVert_p \, d\mu(\theta) . $$ {#eq:hcz-minkowski}
设右边为有限值。对于$h \ge 0$，只要$\lVert h \rVert_{p'} \le 1$，托内利定理和霍尔德不等式就把$h \int |G| \, d\mu$的积分控制在右边以内。取$h$为$1_E$的倍数，这说明该函数在每个有限测度集$E$上可积。现在使用@lem:hip-converse。

所有方向。函数$\frac{1}{|t|} 1_{\{|t| > \varepsilon\}}$属于$L^{p'}(\mathbb{R})$。所以由霍尔德不等式有$\int_{|t| > \varepsilon} |f(x - t\theta)| \frac{dt}{|t|} \le C \lVert f_{x'} \rVert_p$，而这个关于$x$的函数在半径为$\rho$的球的$L^p$范数至多为$C (2\rho)^{1/p} \lVert f \rVert_p$。由@eq:hcz-minkowski，取$d\mu = |\Omega| d\sigma$，则$|\Omega(\theta)| \, |f(x - t\theta)| \frac{1}{|t|}$在$\theta$和$|t| > \varepsilon$上的积分对几乎每一个$x$有限。因此极坐标和富比尼定理给出，先取$\theta$、再取$-\theta$为变量，
$$ T_\varepsilon f(x) = \int_{S^{n-1}} \Omega(\theta) \int_\varepsilon^\infty f(x - r\theta) \, \frac{dr}{r} \, d\sigma = - \int_{S^{n-1}} \Omega(\theta) \int_\varepsilon^\infty f(x + r\theta) \, \frac{dr}{r} \, d\sigma . $$
两个形式的平均值是
$$ T_\varepsilon f(x) = \frac\pi2 \int_{S^{n-1}} \Omega(\theta) \, H_{\theta,\varepsilon} f(x) \, d\sigma(\theta) . $$ {#eq:hcz-rotation-formula}
由@eq:hcz-minkowski，$\lVert T_\varepsilon f - T_{\varepsilon'} f \rVert_p \le \frac\pi2 \int |\Omega| \, \lVert H_{\theta,\varepsilon} f - H_{\theta,\varepsilon'} f \rVert_p \, d\sigma$。此式依控制收敛定理趋于$0$，故极限$Tf$存在。同样地，$\lVert T_\varepsilon f \rVert_p \le \frac\pi2 \int |\Omega| \, \lVert H_{\theta,\varepsilon} f \rVert_p \, d\sigma$，且@eq:hcz-direction在极限下给出@eq:hcz-rotations。
:::

这是**旋转法**。对于偶次$\Omega$，两条射线会给出一条直线上的核$\frac{1}{|t|}$，其无界。解决方法是将偶次算子写成两个奇次算子之和，下一节对$T_{ij}$即如此处理。

::: check chk:hcz-homogeneous
1. 计算 @eq:hcz-symbol 对于 $n = 1$ 和 $\Omega(\pm 1) = \pm \frac1\pi$。
2. 证明符号$m$在@eq:hcz-symbol中，关于球面的平均值为$0$。那么哪个算子的符号是$1$？
3. 兰兰的@thm:hcz-rotations的证明在哪里用到了$\Omega$是奇函数？
:::
