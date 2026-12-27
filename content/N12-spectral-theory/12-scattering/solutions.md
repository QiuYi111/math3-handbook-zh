---
title: 答案与解法
---

## 自我检测

::: answer chk:scat-opening
1. 取$u = \operatorname{sech}^\lambda x$，则$u'' = (\lambda^2 - (\lambda^2 + \lambda) \operatorname{sech}^2 x) u$，所以$-u'' - \operatorname{sech}^2 x \, u = -\lambda^2 u + (\lambda^2 + \lambda - 1) \operatorname{sech}^2 x \, u$；当$\lambda^2 + \lambda = 1$时，最后一项为零。
2. 在$t = 120$时，波包中最慢的部分（波数接近$0$）尚未到达或离开势井，质量约为$3 \cdot 10^{-9}$的束缚态部分仍留在井中。盒子更大且取$t = 200$时，计算值为$0.73758$（@ex:scat-packet）。
:::

::: answer chk:scat-wave-operators
1. $\langle \psi, \Omega(t) \varphi \rangle = \langle e^{-itH} \psi, e^{-itH_0} \varphi \rangle = e^{itE} \langle \psi, e^{-itH_0} \varphi \rangle$. 由于 $H_0 = -\Delta$ 的谱是纯绝对连续的，$e^{-itH_0} \varphi \to 0$ 是弱的，因此极限 $\langle \psi, \Omega_\pm \varphi \rangle$ 等于 $0$。
2. $\Omega_+^* \Omega_+ = I$，因为$\Omega_+$是等距算子。$\Omega_+ \Omega_+^*$是到$\operatorname{ran} \Omega_+$上的投影，只有当$\Omega_+$是满射时它才是$I$，所以当$H$有特征值时它不是。
:::

::: answer chk:scat-cook
1. 不。$\int_1^\infty t^{-1/2} \, dt$发散，所以这个估计不能推出@eq:scat-cook；若波包的傅里叶支撑是紧集且不含$0$附近，它在有界集上衰减得更快，一维情形正是这样处理的。
2. 不：$\int_{|x| > 1} |x|^{-2} \, dx = 4\pi \int_1^\infty dr = \infty$。
:::

::: answer chk:scat-completeness
1. 是。此时$\mathcal{H}_{ac}(H) = \mathcal{H}$，所以两个值域都是$\mathcal{H}$，而到$\mathcal{H}$上的等距算子就是酉算子。
2. $H - H_0 = V$是乘法算子，它只有在$0$时才是紧算子，因此它从来不是迹类算子。
:::

::: answer chk:scat-scattering-operator
1. $\lVert S \rVert \le \lVert \Omega_+^* \rVert \lVert \Omega_- \rVert = 1$，且$S^* = \Omega_-^* \Omega_+^{**} = \Omega_-^* \Omega_+$。
2. $S = \Omega_+^* \Omega_+ = I$.
:::

::: answer chk:scat-one-dimension
1. $|t|^2 = \frac{4k^2}{4k^2 + \alpha^2} = \frac{4}{8} = \frac12$.
2. $e^{ikx} (-ik) e^{-ikx} - ik e^{ikx} e^{-ikx} = -2ik$.
:::

::: answer chk:scat-resonances
1. $k_2^2 = 33.10 - 1.53i$，所以$E_r = 33.10$，且$\Gamma = 3.06$；这个峰的宽度是第一个峰的七倍。
2. 自伴算子$H$的特征值是实数。在极点$k$处，若$\operatorname{Im} k < 0$，则解$f_+ = e^{ikx}$向右按$e^{|\operatorname{Im} k| x}$增长，因此它不在$L^2$中。
:::

::: answer chk:scat-computing
1. $\cos^2 \kappa h + \kappa \sin \kappa h \cdot \frac{\sin \kappa h}{\kappa} = \cos^2 \kappa h + \sin^2 \kappa h = 1$，这是关于$\kappa$的整函数恒等式，所以对虚数$\kappa$也成立。
2. 由@eq:scat-breit-wigner可知，$1/|t|^2$接近关于$E$的二次多项式，因此拟合为线性最小二乘法。$|t|^2$本身是一个有理函数。
:::

## 练习题

::: solution exr:scat-free
对每个$t$都有$e^{itH_0} e^{-itH_0} = I$，所以两个极限都是$I$，且$S = I^* I = I$。
:::

::: solution exr:scat-delta-unitarity
$|2ik - \alpha|^2 = 4k^2 + \alpha^2$，所以$|t|^2 = \frac{4k^2}{4k^2 + \alpha^2}$和$|r|^2 = \frac{\alpha^2}{4k^2 + \alpha^2}$，它们相加得$1$。
:::

::: solution exr:scat-square-barrier
@ex:scat-square-well的匹配条件只用到内部的$q^2 = k^2 - V$，$V_0$只通过$q^2 - k^2$的平方进入结果。所以取$q = \sqrt{k^2 - V_0}$时，$|t|^{-2} = 1 + \frac{V_0^2 \sin^2 (2qa)}{4k^2 q^2}$。当$2qa = n\pi$时，势垒是透明的，此时$E = V_0 + \frac{n^2\pi^2}{4a^2}$，其中$n \ge 1$。在势垒以下，$q = i\kappa$，且$\sin^2$变为$\sinh^2$，所以$|t|^2 < 1$。
:::

::: solution exr:scat-gaussian
设 $a = 1 + 2it$ 和 $u = a^{-1/2} e^{-x^2/(2a)}$。则 $u_t = i a^{-3/2} (x^2/a - 1) e^{-x^2/(2a)}$ 和 $u_{xx} = a^{-3/2} (x^2/a - 1) e^{-x^2/(2a)}$，所以 $iu_t + u_{xx} = 0$，且 $u(0) = \varphi$。由薛定谔方程的唯一性（@thm:ston-stone），得 $u(t) = e^{-itH_0} \varphi$。由于 $\operatorname{Re}(1/a) = 1/(1 + 4t^2)$，有 $|u|^2 = (1 + 4t^2)^{-1/2} e^{-x^2/(1 + 4t^2)}$ 和 $\lVert u(t) \rVert_\infty = (1 + 4t^2)^{-1/4}$。包络的宽度为 $\sqrt{1 + 4t^2}$，上确界保持在 $(2|t|)^{-1/2}$ 以下并趋近于它。这是在一维情形下的色散估计 $(4\pi |t|)^{-1/2} \lVert \varphi \rVert_1$，此上界是紧的。
:::

::: solution exr:scat-unitary-change
由函数演算，$e^{itUHU^*} = U e^{itH} U^*$，所以$e^{itUHU^*} e^{-itUH_0U^*} = U \Omega(t) U^*$。由于$U$和$U^*$都是等距算子，$U \Omega(t) U^* \psi$收敛当且仅当$\Omega(t) U^* \psi$收敛，且$U^*$是满射。
:::

::: solution exr:scat-commutes
设$\hat g(\lambda) = \int g(s) e^{is\lambda} \, ds$。由函数演算与 Fubini 定理，$\hat g(H) x = \int g(s) e^{isH} x \, ds$作为 Bochner 积分成立，$H_0$也一样。由@thm:scat-intertwining的第 2 部分，得$\hat g(H) \Omega = \int g(s) \Omega e^{isH_0} \, ds = \Omega \hat g(H_0)$。函数族$\hat g$包含 Schwartz 空间，而后者在一致范数下在$C_0(\mathbb{R})$中稠密。设$\mathcal{M}$是满足$f(H) \Omega = \Omega f(H_0)$的有界 Borel 函数$f$的集合。它是一个向量空间。它对有界逐点极限封闭：若$f_n \to f$逐点收敛且$\sup_n \sup_\lambda |f_n(\lambda)| < \infty$，则由@prop:ston-calculus-rules的第 3 部分得$f_n(H) \to f(H)$、$f_n(H_0) \to f(H_0)$强收敛，并且$\Omega$有界。一致极限也是有界逐点极限，所以$C_0(\mathbb{R}) \subseteq \mathcal{M}$，从而$1 = \lim_n e^{-\lambda^2/n}$属于$\mathcal{M}$。对$a < b$，函数$\min(1, n \operatorname{dist}(\lambda, \mathbb{R} \setminus (a, b)))$属于$C_c(\mathbb{R})$并递增到$\chi_{(a, b)}$，所以$\chi_{(a, b)} \in \mathcal{M}$。满足$\chi_B \in \mathcal{M}$的集合$B$构成 Dynkin 系：$\chi_{\mathbb{R}} = 1$、$\chi_{B^c} = 1 - \chi_B$，且对两两不交的$B_k$，$\sum_k \chi_{B_k}$的部分和被$1$所界。开区间与$\emptyset$构成生成 Borel 集的 π 系，所以由@thm:salg-pi-lambda，对每个 Borel 集$B$有$\chi_B \in \mathcal{M}$。由线性性，$\mathcal{M}$包含简单函数；而每个有界 Borel 函数都是简单函数的一致极限，所以$\mathcal{M}$包含所有这些函数。由$f = \chi_B$、$E_H(B) \Omega_\pm = \Omega_\pm E_{H_0}(B)$并取伴随，得$\Omega_+^* E_H(B) = E_{H_0}(B) \Omega_+^*$。所以$S E_{H_0}(B) = \Omega_+^* E_H(B) \Omega_- = E_{H_0}(B) S$。于是$\mu_{Sx}(B) = \lVert S E_{H_0}(B) x \rVert^2 \le \mu_x(B)$，故当$x \in D(H_0)$时$\int \lambda^2 \, d\mu_{Sx} < \infty$。
:::

::: solution exr:scat-pole-bound
当$x < 0$时，$f_+ = a e^{ikx} + b e^{-ikx}$，其中$a + b = 1$，且$ik(a - b) = ik - \alpha$，所以对每个$k \ne 0$都有$a = \frac{2ik - \alpha}{2ik}$和$b = \frac{\alpha}{2ik}$。在$k = i|\alpha|/2$处，$2ik = -|\alpha| = \alpha$，所以$a = 0$，$b = 1$；当$x < 0$时$f_+ = e^{-ikx} = e^{|\alpha| x/2}$，当$x > 0$时$e^{ikx} = e^{-|\alpha| x/2}$。这是$e^{-|\alpha| |x|/2}$，它属于$L^2$，也在$H_\alpha$的定义域内，且$H_\alpha f_+ = k^2 f_+ = -\frac{\alpha^2}{4} f_+$。当$\alpha > 0$时，极点位于$k = -i\alpha/2$，在$x > 0$时$f_+ = e^{\alpha x/2}$增长。
:::

::: solution exr:scat-constant
$e^{it(H_0 + c)} e^{-itH_0} = e^{itc} I$，因为$H_0$和$H_0 + c$可交换。若$\varphi \ne 0$，则当$t \to \pm\infty$时，$e^{itc} \varphi$没有极限。在@thm:scat-cook的情形，$\lVert V e^{-itH_0} \varphi \rVert = |c| \lVert \varphi \rVert$不可积。势能必须在无穷远处趋于$0$，自由运动与真实运动才能彼此接近。
:::

::: solution exr:scat-transport
$V$有界，所以$H$在$H^1(\mathbb{R})$上是自伴的。在$x - t$为常数的直线上，$u(t, x) = e^{-i \int_{x - t}^x V} \varphi(x - t)$满足$u_t + u_x = -iVu$，即满足$iu_t = H u$，其中$\varphi \in H^1$；而且该映射是酉算子，所以它是$e^{-itH}$。于是$(e^{itH} e^{-itH_0} \varphi)(x) = e^{i \int_x^{x + t} V} \varphi(x)$。对每个$x$，相位趋于$e^{i \int_x^{\pm\infty} V}$；由控制收敛定理可得强极限。这些强极限是酉算子，因而是完备的，且$S = \Omega_+^* \Omega_- = e^{-i \int_x^\infty V - i \int_{-\infty}^x V} = e^{-i \int_{\mathbb{R}} V}$。运动只改变相位，而且每个态的相位变化量相同。
:::

::: solution exr:scat-factorization
1. $A^* = -\frac{d}{dx} + \tanh x$。于是$A^* A u = -u'' - (\tanh x)' u + \tanh^2 x \, u = -u'' + (1 - 2 \operatorname{sech}^2 x) u$和$A A^* u = -u'' + (\tanh x)' u + \tanh^2 x \, u = -u'' + u$。
2. 在光滑函数上，$H A^* = A^* A A^* - A^* = A^* (H_0 + 1) - A^* = A^* H_0$。所以$A^* e^{\pm ikx} = (\tanh x \mp ik) e^{\pm ikx}$是方程的解，其中势为$V$。在$\pm\infty$处归一化，得到$f_+ = \frac{\tanh x - ik}{1 - ik} e^{ikx}$和$f_- = \frac{\tanh x + ik}{ik - 1} e^{-ikx}$。
3. $\overline{f_-} = \frac{\tanh x - ik}{-ik - 1} e^{ikx}$，所以$f_+ = \frac{-1 - ik}{1 - ik} \overline{f_-}$精确成立。因此$b = 0$，$r = 0$，且$t = \frac{1 - ik}{-1 - ik} = \frac{k + i}{k - i}$。$Au = 0$即$u' = -\tanh x \, u$，所以$u = c \operatorname{sech} x$，且$Hu = A^* A u - u = -u$。
:::

::: solution exr:scat-chain-rule
$e^{itA} e^{-itC} = \Omega_{AB}(t) \Omega_{BC}(t)$，其中记号是显然的，并且
$$ \lVert \Omega_{AB}(t) \Omega_{BC}(t) \varphi - \Omega_{AB} \Omega_{BC} \varphi \rVert \le \lVert \Omega_{BC}(t) \varphi - \Omega_{BC} \varphi \rVert + \lVert (\Omega_{AB}(t) - \Omega_{AB}) \Omega_{BC} \varphi \rVert \to 0 , $$
因为$\lVert \Omega_{AB}(t) \rVert = 1$。对于第二部分，令$\Omega' = \operatorname*{s-lim} e^{itB} e^{-itA} P_{ac}(A)$。同样的估计给出$\Omega_+(A, B) \Omega' = \operatorname*{s-lim} e^{itA} e^{-itA} P_{ac}(A) = P_{ac}(A)$，所以每个$\psi \in \mathcal{H}_{ac}(A)$都等于$\Omega_+(A, B) \Omega' \psi$并落在值域中。另一个包含关系是@thm:scat-intertwining的第4部分。
:::

::: solution exr:scat-cook-power
1. 在一维情形，$e^{-itH_0}(e^{ibx} g)(x) = e^{ibx - ib^2 t} (e^{-itH_0} g)(x - 2bt)$，因为两边解同一个方程且初值相同。对每个坐标应用@exr:scat-gaussian，模为$s^{-3/2} e^{-|x - a - 2bt|^2/(2s^2)}$。
2. 设 $\gamma = \min(\beta, \frac54)$，所以 $1 < \gamma$ 和 $2\gamma < 3$。则
$$ \lVert V e^{-itH_0} \varphi_{a, b} \rVert^2 \le C^2 s^{-3} \int (1 + |x|)^{-2\gamma} e^{-|x - c|^2/s^2} \, dx \le C^2 s^{-3} \int |x|^{-2\gamma} e^{-|x|^2/s^2} \, dx , $$
用 $c = a + 2bt$。第二步使用 $(1 + |x|)^{-2\gamma} \le |x|^{-2\gamma} = w(x)$，将高斯分布移到中心。写出 $e^{-|x - c|^2/s^2} = \int_0^1 \chi_{\{e^{-|x - c|^2/s^2} > \lambda\}}(x) \, d\lambda$。对于 $0 < \lambda < 1$，每个集合都是球 $B(c, \rho)$，其中 $\rho = s \sqrt{\ln(1/\lambda)}$；同样的公式取 $c = 0$ 得到具有相同半径的球 $B(0, \rho)$。现在看 $\int_{B(c, \rho)} w \le \int_{B(0, \rho)} w$：集合 $B(c, \rho) \setminus B(0, \rho)$ 和 $B(0, \rho) \setminus B(c, \rho)$ 的测度相等，前者上 $w \le \rho^{-2\gamma}$，后者上 $w \ge \rho^{-2\gamma}$。Tonelli 定理（@thm:fub-tonelli）结合 $x$ 和 $\lambda$ 得出第二步。代换 $x = sy$ 得到 $s^{3 - 2\gamma} \int |y|^{-2\gamma} e^{-|y|^2} \, dy$，该值有限，因为 $2\gamma < 3$。因此范数至多为 $C' s^{-\gamma} \le C' |2t|^{-\gamma}$。
3. 若$f \perp \varphi_{a, b}$对所有$b$成立，则$f(x) e^{-|x - a|^2/2}$的傅里叶变换为零，因此$f = 0$：$\varphi_{a, b}$的张成空间$\mathcal{D}$是稠密的，且包含于$H^2$。$V$有界，故$H$在$D(H_0)$上为自伴算子。由2及三角不等式，@eq:scat-cook在$\mathcal{D}$上成立，且@thm:scat-cook适用。
:::

::: solution exr:scat-step-barrier
1. $u$与$u'$在$x_0$处的连续性，结合$\rho = \kappa_2/\kappa_1$与$E_j^\pm = e^{\pm i\kappa_j x_0}$，给出
$$ \begin{pmatrix} A_1 \\ B_1 \end{pmatrix} = \frac12 \begin{pmatrix} (1 + \rho) E_2^+ / E_1^+ & (1 - \rho) E_2^- / E_1^+ \\ (1 - \rho) E_2^+ / E_1^- & (1 + \rho) E_2^- / E_1^- \end{pmatrix} \begin{pmatrix} A_2 \\ B_2 \end{pmatrix} . $$
2. 取 $(A_1, B_1) = (1, r)$、$(A_2, B_2) = (t, 0)$、$x_0 = 0$ 和 $\rho = \kappa/k$：$1 = \frac12 (1 + \rho) t$ 与 $r = \frac12 (1 - \rho) t$，因此 $t = \frac{2k}{k + \kappa}$ 和 $r = \frac{k - \kappa}{k + \kappa}$。$A e^{i\kappa x}$ 的流 $\operatorname{Im}(\bar u u')$ 为 $\kappa |A|^2$，所以透射比例为 $\frac{\kappa}{k} |t|^2 = \frac{4k\kappa}{(k + \kappa)^2} = 1 - |r|^2$。
3. 在 $-a$ 和 $a$ 处步骤的乘积的条目 $M_{11} = e^{2ika} (\cos 2qa - \frac{i}{2} (\frac{q}{k} + \frac{k}{q}) \sin 2qa)$ 为该项，其中 $q = \sqrt{k^2 - V_0}$。所以 $|t|^{-2} = |M_{11}|^2 = 1 + \frac14 (\frac{q}{k} - \frac{k}{q})^2 \sin^2 2qa = 1 + \frac{V_0^2 \sin^2 2qa}{4k^2 q^2}$。
:::

::: solution exr:scat-resonance-strength
取平方根：$1 - \frac{2ik}{\alpha} = \pm e^{ikd}$。令 $z = kd$，并令 $w = \frac{2}{\alpha d}$，在 $n\pi$ 附近寻找 $z$，符号取 $(-1)^n$。然后按主对数有 $z = n\pi + \frac1i \log(1 - izw)$；当 $w$ 很小时，右端在 $n\pi$ 附近是压缩映射，因此有唯一不动点。展开得 $\frac1i \log(1 - izw) = -zw - \frac{i}{2} z^2 w^2 + O(w^3)$，故 $z (1 + w) = n\pi - \frac{i}{2} n^2 \pi^2 w^2 + O(w^3)$，这就是公式。当 $\alpha = 20$ 和 $d = 1$ 时，它给出 $k_1 = 2.856 - 0.049i$、$k_2 = 5.712 - 0.197i$ 和 $k_3 = 8.568 - 0.444i$，与精确值 $2.862 - 0.036i$、$5.755 - 0.133i$ 和 $8.696 - 0.266i$ 对比。下一项是 $(n\pi w)^3$ 阶的，因此展开需要 $n\pi \ll \alpha d$。
:::

::: solution exr:scat-cook1957
1. $\int e^{-2|x|} |x|^{-2} \, dx = 4\pi \int_0^\infty e^{-2r} \, dr = 2\pi$。令 $1/|x| = g + h$，其中 $g \in L^2$，$h \in L^r$，且 $2 \le r \le 3$。在 $\{|x| > 1\}$ 上，其中 $1/|x| < 1$，按 $|g| \ge \frac{1}{2|x|}$ 或 $|h| \ge \frac{1}{2|x|}$ 分块：于是 $\int_{|x| > 1} |x|^{-r} \le 4 \int |g|^2 + 2^r \int |h|^r < \infty$，这里用到该处的 $|x|^{-r} \le |x|^{-2}$。但 $\int_{|x| > 1} |x|^{-r} = \infty$ 对 $r \le 3$ 也成立。
2. 由于$p > 2$，$\int |u|^p \le \lVert u \rVert_\infty^{p - 2} \int |u|^2$，所以$\lVert u \rVert_p \le \lVert u \rVert_\infty^{1 - 2/p} \lVert u \rVert_2^{2/p}$，且$1 - \frac2p = \frac2r$。对于$u = e^{-itH_0} \varphi$，@eq:scat-dispersive以及单位性得到$\lVert u \rVert_p \le (4\pi |t|)^{-3/r} \lVert \varphi \rVert_1^{2/r} \lVert \varphi \rVert_2^{1 - 2/r}$。由霍尔德不等式，$\lVert V u \rVert_2 \le \lVert V \rVert_r \lVert u \rVert_p$，因为$\frac12 = \frac1r + \frac1p$。因此对于施瓦茨空间$\varphi$，$\lVert V e^{-itH_0} \varphi \rVert$至多是常数乘以$|t|^{-3/r}$，在$|t| \ge 1$上可积，因为$3/r > 1$。$V \in L^2 + L^\infty$，所以@thm:krel-kato使$H$在$H^2$上自伴，且@thm:scat-cook成立。
:::

::: solution exr:scat-enss1978
1. 将 $\psi$ 替换为 $E_H([a, b]) \psi$，其中 $0 < a < b$；这样的向量在 $\mathcal{H}_c(H)$ 中稠密，因为 $0$ 不是特征值。$\chi_{[-R, R]} E_H([a, b])$ 是紧算子，所以 @thm:ston-rage 对每个 $R$ 给出 $\frac1T \int_0^T \lVert \chi_{[-R, R]} e^{-itH} \psi \rVert^2 \, dt \to 0$，取对角线子列可得 $t_n$ 满足 $\lVert \chi_{[-n, n]} e^{-it_n H} \psi \rVert < \frac1n$。
2. 令 $\psi_n = e^{-it_n H} \psi$，令 $\eta$ 将傅里叶变换截断到 $a' \le |\xi| \le b'$，其中 $0 < a'$，只差一个小误差。将 $\psi_n$ 的远部分按 $x$ 分成与动量同号的部分（出射）和异号的部分（入射）。一个动量大小至少为 $2\pi a'$ 的自由波包，从 $x > R$ 出发向右运动，在时刻 $s > 0$ 时与 $[-1, 1]$ 的距离至少约为 $R + c|s|$。它在那里的尾部为 $(R + |s|)^{-2}$ 阶，可由对相位分部积分得到。所以当 $R \to \infty$ 时 $\int_0^\infty \lVert V e^{-isH_0} \varphi^{out} \rVert \, ds \to 0$，并且与 @thm:scat-cook 的证明中一样，$\lVert \Omega_+ \varphi^{out} - \varphi^{out} \rVert \to 0$。对 $\varphi^{in}$ 和 $s < 0$ 同样成立。
3. $\lVert \varphi^{in}_n \rVert^2 = \langle \varphi^{in}_n, \psi_n \rangle + o(1) = \langle e^{it_n H} \varphi^{in}_n, \psi \rangle + o(1)$，并且由2，$e^{it_n H} \varphi^{in}_n$接近于$e^{it_n H_0} \varphi^{in}_n$，一个到原点的距离至少为$c t_n$的波包，它弱收敛于$0$。所以$\varphi^{in}_n \to 0$，并且$\psi_n$与$o(1)$的距离不超过$\varphi^{out}_n$，而它与$o(1)$的距离不超过$\operatorname{ran} \Omega_+$。该范围是闭的，并且在由$e^{-itH}$通过@thm:scat-intertwining的作用下不变，$\psi$到它的距离等于$\psi_n$到它的距离，后者趋于$0$。因此$\mathcal{H}_c(H) \subset \operatorname{ran} \Omega_+$：波动算子是完备的，并且$H$没有奇异连续谱。
:::

::: solution exr:scat-compute
当$10^5$取$k$在$[1.5, 3.5]$中的值时，对$\alpha = 10$，得$20$和$40$，对$E_r = 7.074$、$8.199$和$8.959$，得$\Gamma = 1.165$、$0.414$和$0.1264$，对$P = 0.995$、$0.9995$和$0.99996$。极点$k_1 = 2.6459 - 0.1067i$、$2.8619 - 0.0360i$和$2.9930 - 0.0106i$分别给出$E_r = \operatorname{Re} k_1^2 = 6.989$、$8.189$和$8.958$，以及$\Gamma = -2 \operatorname{Im} k_1^2 = 1.129$、$0.412$和$0.126$。$E_r$的误差从$0.085$降至$0.001$，随着极点趋近实轴，正如@eq:scat-breit-wigner所预测。
:::

::: solution exr:scat-lean
```lean
import Mathlib

theorem delta_unitarity (α k : ℝ) (hk : 0 < k) :
    α ^ 2 / (4 * k ^ 2 + α ^ 2) + 4 * k ^ 2 / (4 * k ^ 2 + α ^ 2) = 1 := by
  have h : 4 * k ^ 2 + α ^ 2 ≠ 0 := by positivity
  field_simp
  ring
```

`positivity`说明 `hk` 推出分母为正，而 `field_simp` 用 `h` 消去分母。剩下的就是多项式恒等式，由 `ring` 完成证明。

该代码已用 Lean 4.36.0 和 Mathlib 检查。
:::
