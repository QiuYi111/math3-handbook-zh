---
title: 一维
---

设$V$为实数且有界，满足$\int (1 + |x|) |V(x)| \, dx < \infty$，在$H^2(\mathbb{R})$上满足$H = -\frac{d^2}{dx^2} + V$，由@thm:krel-kato-rellich知其为自伴算子。固定$k > 0$。在远处$V$很小，因此解满足
$$ -u'' + V u = k^2 u $$ {#eq:scat-ode}
看起来是 $e^{ikx}$ 和 $e^{-ikx}$ 的组合。两个解的 Wronskian $W(f, g) = f g' - f' g$ 是常数，因为由 $W' = f g'' - f'' g = 0$ 和 @eq:scat-ode，以及 $W(e^{ikx}, e^{-ikx}) = -2ik$。

::: definition def:scat-coefficients (乔斯解与系数)
**兰兰解**是方程$f_\pm(x, k)$的解，其中@eq:scat-ode满足$f_\pm - e^{\pm ikx} \to 0$和$f_\pm' \mp ik e^{\pm ikx} \to 0$作为$x \to \pm\infty$。写出$f_+ = a \overline{f_-} + b f_-$。**透射系数**是$t(k) = 1/a$，**反射系数**是$r(k) = b/a$。
:::

兰兰解存在且唯一。$f_+$解Volterra方程$f_+(x) = e^{ikx} - \int_x^\infty \frac{\sin k(x - y)}{k} V(y) f_+(y) \, dy$，该方程通过迭代法求解，因为$V \in L^1$[@teschl2014]。由于$V$为实数，$\overline{f_-}$是满足$\overline{f_-} \approx e^{ikx}$于$-\infty$的解，且$W(\overline{f_-}, f_-) = -2ik \ne 0$，因此$f_-$与$\overline{f_-}$构成一组基，$a$、$b$存在。解$\psi = t f_+ = \overline{f_-} + r f_-$满足
$$ \psi(x) \approx e^{ikx} + r(k) e^{-ikx} \quad (x \to -\infty) , \qquad \psi(x) \approx t(k) e^{ikx} \quad (x \to \infty) . $$
一个波 $e^{ikx}$ 从左边传来；其中 $t$ 穿透过去，$r$ 反射回来。

::: proposition prop:scat-unitarity (概率的守恒性)
$|a| \ge 1$，因此$t$和$r$被定义，且$|r(k)|^2 + |t(k)|^2 = 1$。
:::

::: proof
在$+\infty$，$W(\overline{f_+}, f_+) = W(e^{-ikx}, e^{ikx}) = 2ik$；韦朗斯基行列式为常数，因此此式处处成立。也$\overline{f_+} = \bar a f_- + \bar b \overline{f_-}$。由于$W(f, f) = 0$和$W(f_-, \overline{f_-}) = 2ik$，
$$ 2ik = W(\bar a f_- + \bar b \overline{f_-}, \, a \overline{f_-} + b f_-) = 2ik \, (|a|^2 - |b|^2) . $$
所以 $|a|^2 = 1 + |b|^2 \ge 1$，除以 $|a|^2$得 $1 = |t|^2 + |r|^2$。
:::

点相互作用$H_\alpha$的@prop:krel-delta情形是$V = \alpha \delta$。其解是在$0$两侧的$e^{\pm ikx}$的组合，于$0$处连续，并满足$u'(0+) - u'(0-) = \alpha u(0)$。因此$f_+ = e^{ikx}$适用于$x > 0$，$f_- = e^{-ikx}$适用于$x < 0$，定义成立。

::: proposition prop:scat-delta (点相互作用)
对于$H_\alpha$、$t(k) = \dfrac{2ik}{2ik - \alpha}$和$r(k) = \dfrac{\alpha}{2ik - \alpha}$。
:::

::: proof
令 $\psi = e^{ikx} + r e^{-ikx}$ 对应 $x < 0$，且 $\psi = t e^{ikx}$ 对应 $x > 0$。连续性给出 $1 + r = t$。跃变条件给出 $ikt - ik(1 - r) = \alpha t$。结合 $r = t - 1$，此式变为 $t (2ik - \alpha) = 2ik$，然后得到 $r = t - 1 = \alpha / (2ik - \alpha)$。由于 $\alpha$ 和 $k$ 为实数，故有 $2ik - \alpha \ne 0$。
:::

::: example ex:scat-delta (δ势垒)
由@prop:scat-delta可知，在能量$E = k^2$处，无论$\alpha$的正负号，均有$|t|^2 = \frac{4k^2}{4k^2 + \alpha^2} = \frac{E}{E + \alpha^2/4}$成立，且满足$|r|^2 = \frac{\alpha^2}{4k^2 + \alpha^2}$（@fig:scat-delta）。慢波被反射，快波穿透，半波在$E = \alpha^2/4$处透射。$t$的公式继续延伸至$k \in \mathbb{C}$，并在$k = -i\alpha/2$处出现极点。对于$\alpha < 0$，极点位于$i|\alpha|/2$，此时$e^{ikx} = e^{-|\alpha| x/2}$衰减：它是@ex:krel-delta-bound-state的束缚态（@exr:scat-pole-bound）。
:::

::: figure fig:scat-delta {fig=n12-scat-delta width=0.95}
$|t(k)|^2$（实线）和$|r(k)|^2$（虚线）表示点相互作用中$\alpha = 1$对$k$的影响。它们在$k = \frac12$相交，此时能量为$\alpha^2/4$，二者之和为$1$。
:::

::: example ex:scat-square-well (无限深方势阱)
设$V = -V_0$在$(-a, a)$，其余部分在$0$，满足$V_0 > 0$，且$q = \sqrt{k^2 + V_0}$。将$u$与$u'$在$\pm a$处匹配，如@alg:scat-transfer所示，得
$$ |t(k)|^{-2} = 1 + \frac{V_0^2 \sin^2 (2qa)}{4 k^2 q^2} . $$
所以井是透明的，$|t| = 1$，当且仅当$2qa = n\pi$，即在能量$E_n = \frac{n^2 \pi^2}{4a^2} - V_0 > 0$处，井能容纳整数个半波长（@fig:scat-square-well）。它们之间$|t|^2$出现凹陷，且随着$k \to 0$趋于$0$，除非$\sin 2qa = 0$存在。
:::

::: figure fig:scat-square-well {fig=n12-scat-square-well width=0.95}
$|t|^2$的平方阱中，$V_0 = 5$和$a = 1$与能量$E = k^2$的关系。点标记了透明的能量$E_2 = 4.87$、$E_3 = 17.21$和$E_4 = 34.48$。
:::

::: proposition prop:scat-reflectionless (无反射井)
对于 $V = -2 \operatorname{sech}^2 x$及每一个 $k > 0$，
$$ f_+(x, k) = e^{ikx} \, \frac{k + i \tanh x}{k + i} , \qquad r(k) = 0 , \qquad t(k) = \frac{k + i}{k - i} . $$
:::

::: proof
设 $u = e^{ikx} (k + i \tanh x)$。则 $u' = ik u + i e^{ikx} \operatorname{sech}^2 x$，并结合 $(\operatorname{sech}^2 x)' = -2 \operatorname{sech}^2 x \tanh x$，
$$ u'' = -k^2 u - 2k e^{ikx} \operatorname{sech}^2 x - 2i e^{ikx} \operatorname{sech}^2 x \tanh x = -k^2 u - 2 \operatorname{sech}^2 x \, u . $$
所以$u$解了@eq:scat-ode。当$x \to \infty$、$\tanh x \to 1$和$\operatorname{sech}^2 x \to 0$时，$u / (k + i)$具有$f_+$的渐近行为。当$x \to -\infty$、$\tanh x \to -1$时，$g = f_+ - \frac{k - i}{k + i} \overline{f_-}$是满足$g, g' \to 0$于$-\infty$的解。写出$g = c_1 \overline{f_-} + c_2 f_-$，函数$c_1 e^{ikx} + c_2 e^{-ikx}$及其导数趋于$0$，这迫使$c_1 = c_2 = 0$。因此$a = \frac{k - i}{k + i}$和$b = 0$。
:::

::: example ex:scat-sech (双曲余割平方势阱)
$-2 \operatorname{sech}^2 x$在任何能量下均无反射，且$|t| = 1$。它依然起作用：$t$具有相位$2 \arctan(1/k)$，因此透射包络比自由情况下的早到达。在$k = i$处，公式给出$f_+(x, i) = \frac12 \operatorname{sech} x$，这是一个特征值为$k^2 = -1$的本征函数，在$t$的极点处。势阱$-a \operatorname{sech}^2 x$与$a \ne n(n + 1)$发生反射（@fig:scat-reflectionless）。公式背后的因子分解是@exr:scat-factorization，而@prop:scat-sech-bound-state表明$-1$是唯一的特征值。
:::

::: figure fig:scat-reflectionless {fig=n12-scat-reflectionless width=0.95}
$|t(k)|^2$的水井 $-a \operatorname{sech}^2 x$ 对 $k$ 的计算，基于在 $[-20, 20]$ 上的转移矩阵，对应于 $a = 1$（虚线）、$a = 2$（实线）和 $a = 2.5$（点线）。对于 $a = 2$，它在每一个 $k$ 都是 $1$。
:::

::: proposition prop:scat-sech-bound-state (双曲正割平方势阱的束缚态)
设 $H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$ 在 $H^2(\mathbb{R})$ 上。则 $-1$ 是 $H$ 的唯一特征值，它是单重的，其特征空间由 $\operatorname{sech} x$ 张成。
:::

::: proof
设 $A = \frac{d}{dx} + \tanh x$，使得 $A^* = -\frac{d}{dx} + \tanh x$。由于 $(\tanh x)' = \operatorname{sech}^2 x = 1 - \tanh^2 x$，直接计算可得 $A^* A = H + 1$ 和 $A A^* = H_0 + 1$（在 $u \in H^2$ 上以及在 $H^2 = \{ v \in H^1 : A^* v \in H^1 \}$ 上，使用弱导数，因为 $\tanh x$ 是光滑的且有有界导数）。由 $(\operatorname{sech} x)' = -\operatorname{sech} x \tanh x$，$A \operatorname{sech} x = 0$，所以 $H \operatorname{sech} x = -\operatorname{sech} x$，并且 $\operatorname{sech} x \in H^2$。现在设 $Hu = Eu$，其中 $u \in H^2$。则 $Au \in H^1$ 和 $A^* (Au) = (H + 1) u = (E + 1) u \in H^1$，所以 $(Au)' = \tanh x \, Au - (E + 1) u \in H^1$ 和 $Au \in H^2$。由 $A A^* (Au) = (E + 1) Au$ 可得 $H_0 (Au) = E \, Au$。$H_0$ 的谱是纯绝对连续的（@prop:spub-laplacian），所以 $H_0$ 没有特征值，并且 $Au = 0$。于是 $(u \cosh x)' = \cosh x \, Au = 0$，所以 $u \in \mathbb{C} \operatorname{sech} x$，而 $E = -1$，因为 $u \ne 0$。
:::

$t$的相位也计入束缚态。莱文森针对径向问题发现了这一计数方法[@levinson1949b]；在直线上，其表述如下。

::: theorem thm:scat-levinson (莱文森定理)
设 $N$ 是 $H$ 的负特征值的个数，设 $\arg t$ 在 $(0, \infty)$ 上连续，且满足 $\arg t(k) \to 0$（当 $k \to \infty$ 时）。若 $t(k) \to 0$（当 $k \to 0$ 时），则 $\arg t(0+) = \pi (N - \frac12)$；否则 $\arg t(0+) = \pi N$。
:::

对于点相互作用，当 $\alpha < 0$ 时 $\arg t(0+)$ 为 $\frac\pi2$，当 $\alpha > 0$ 时它为 $-\frac\pi2$；而对于 $-2 \operatorname{sech}^2 x$，当 $t(0) = -1$ 时它是 $\pi$。

::: check chk:scat-one-dimension
1. 求点相互作用在 $\alpha = 2$ 时的 $|t(1)|^2$。
2. 验证 $W(e^{ikx}, e^{-ikx}) = -2ik$。
:::
