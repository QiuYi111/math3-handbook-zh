---
title: 答案与解法
---

## 自我检测

::: answer chk:res-residues
1. 两个极点都是一阶极点，@eq:res-simple-pole在$\pm 1$处给出$\frac{z}{2z}$，所以两个留数都是$\frac12$。
2. 这里$\frac{e^z}{z^2} = \frac{1}{z^2} + \frac{1}{z} + \frac12 + \dots$，所以留数是$1$。
3. $z^3 \cdot \frac{1}{4!} z^{-4}$这一项给出留数$\frac{1}{24}$。在$\infty$处，$\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$，所以留数是$-1$。
:::

::: answer chk:res-theorem
1. 在$\pm i$处的留数是$\frac{1}{2i}$和$-\frac{1}{2i}$，所以积分是$0$。
2. $\sin z$的零点是$k\pi$，其中仅有$0$位于圆盘内。留数为$\frac{1}{\cos 0} = 1$，积分值为$2\pi i$。
3. 当$|z|$很大时，$\frac{z^2}{z^3 + 1} = \frac1z - \frac{1}{z^4} + \dots$，所以$\infty$处的留数是$-1$。三个有限留数之和为$1$，每个都是$\frac{a^2}{3a^2} = \frac13$。
:::

::: answer chk:res-trigonometric
1. 用@eq:res-circle-substitution则积分变为$\oint_{C(0, 1)} \frac{2 \, dz}{z^2 + 6iz - 1}$。
2. 极点为$i(-3 \pm 2\sqrt2)$，其中只有$i(-3 + 2\sqrt2)$位于圆盘内。这里$F = \frac{2i}{z^2 + 6iz - 1}$在该点处的留数为$\frac{2i}{4\sqrt2 \, i} = \frac{1}{2\sqrt2}$，积分值为$\frac{2\pi}{2\sqrt2} = \frac{\pi}{\sqrt2}$。
3. 被积函数在$\theta \mapsto 2\pi - \theta$下对称，因此其值为@ex:res-two-plus-cos的一半，$\frac{\pi}{\sqrt3}$。
:::

::: answer chk:res-rational
1. $2i$处的留数是$\frac{1}{4i}$，积分值为$\frac{2\pi i}{4i} = \frac{\pi}{2}$。
2. 分子与分母的次数相等，且积分发散，因为被积函数趋于 $1$。
3. 两部分得到$\ln \varepsilon - \ln 2$和$-\ln \varepsilon$，所以值为$-\ln 2$。
:::

::: answer chk:res-fourier
1. 在$S_R$上，$|z + i| \ge R - 1$，因此$M(R) \le \frac{1}{R - 1}$，且上界为$\frac{\pi}{2(R - 1)}$。
2. 函数$\frac{\sin z}{z}$没有极点，所以留数定理给不出信息；并且$|\sin z|$在$S_R$上以$\frac12 e^{R \sin \theta}$的量级增长，所以弧段积分不趋于$0$。
3. 这里 $\xi = 2$ 在 @eq:res-gaussian-fourier 中，其值为 $\sqrt\pi \, e^{-1}$。
:::

::: answer chk:res-branch
1. 这里 $i = e^{i\pi/2}$，所以 $i^{1/2} = e^{i\pi/4}$。在切口下方，$\arg z \to 2\pi$，所以 $z^{1/2} \to 2 e^{i\pi} = -2$。
2. 当$a \le 0$时，积分在$0$处发散；当$a \ge 1$时，积分在$\infty$处发散。证明中，两个圆周上的积分趋于$0$，恰好当$0 < a < 1$时。
3. 其值为 $\frac{\pi}{\sin(\pi/3)} = \frac{2\pi}{\sqrt3}$。
:::

::: answer chk:res-sums
1. 由@eq:res-simple-pole和$\cot(2\pi i) = -i \coth 2\pi$，留数为$\frac{\pi \cot 2\pi i}{4i} = -\frac{\pi \coth 2\pi}{4}$。
2. $\frac{1}{n^2}$在$n = 0$处没有定义，而$f$在该处有极点。该极点贡献的留数是$-\frac{\pi^2}{3}$。
3. $z^3$的系数为$-\frac{\pi^4}{45}$。它是$\frac{\pi \cot \pi z}{z^4}$在$0$处的留数。
:::

::: answer chk:res-fresnel
1. 在辐角为$\frac{\pi}{4}$的射线上，$z^2 = i t^2$，于是$e^{-z^2}$变成菲涅尔被积函数$e^{-it^2}$。
2. 函数$\cos 2\theta$在该处有二阶导数$-4 \cos 2\theta \le 0$，因此它是凹的，并且位于从$(0, 1)$到$(\frac{\pi}{4}, 0)$的弦的上方。
3. 在射线$z = it$上得到$e^{-z^2} = e^{t^2}$；靠近$\theta = \frac{\pi}{2}$时，弧上被积函数的模为$e^{-R^2 \cos 2\theta}$，接近$e^{R^2}$。因此积分不收敛。
:::

## 解法

::: solution exr:res-compute-residues
1. 极点是 $-1$ 和 $-2$。@eq:res-simple-pole 在 $-1$ 处给出 $\frac{-1}{-1 + 2} = -1$，在 $-2$ 处给出 $\frac{-2}{-2 + 1} = 2$。
2. 该极点是$2$阶极点，@eq:res-higher-pole给出$e^z$在$1$处的导数，即$e$。
3. 该函数是偶函数，所以它在$0$处的洛朗级数只含偶次幂，留数为$0$。
4. 这里 $\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$，所以 $c_{-1} = 1$，在 $\infty$ 处的留数是 $-1$。
:::

::: solution exr:res-trig-a
1. 这里 $F(z) = \frac{2}{z^2 + 2az + 1}$，其根为 $-a \pm \sqrt{a^2 - 1}$。根 $\alpha = -a + \sqrt{a^2 - 1}$ 位于圆盘内，留数为 $\frac{2}{2\alpha + 2a} = \frac{1}{\sqrt{a^2 - 1}}$。因此积分值为 $\frac{2\pi}{\sqrt{a^2 - 1}}$。
2. 两个实根的乘积是$1$，且它们不同，因此一个的模小于$1$，另一个的模大于$1$。
3. 在积分号下求导，得到 $-\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2} = \frac{d}{da} \frac{2\pi}{\sqrt{a^2 - 1}}$，所以该积分为 $\frac{2\pi a}{(a^2 - 1)^{3/2}}$。
:::

::: solution exr:res-rational-integrals
1. 由 @sec:res-residues 可知，在 $i$ 处的留数为 $-\frac{i}{4}$，并且 $2\pi i \cdot (-\frac{i}{4}) = \frac{\pi}{2}$。
2. $\frac{z^2}{1 + z^4}$在$a_k$处的留数是$\frac{a_k^2}{4a_k^3} = \frac{1}{4a_k}$。利用$\frac{1}{a_0} + \frac{1}{a_1} = e^{-i\pi/4} + e^{-3i\pi/4} = -i\sqrt2$，积分值为$2\pi i \cdot \frac{-i\sqrt2}{4} = \frac{\pi}{\sqrt2}$。
3. 上半平面的极点是 $b_k = e^{i\pi(2k+1)/6}$，其中 $k = 0, 1, 2$，留数为 $-\frac{b_k}{6}$，如 @ex:res-quartic 所示。留数之和为 $-\frac{2i}{6}$，因为 $b_0 + b_1 + b_2 = 2i$。因此，沿 $\mathbb{R}$ 的积分是 $\frac{2\pi}{3}$，沿 $(0, \infty)$ 的积分是 $\frac{\pi}{3}$。
:::

::: solution exr:res-principal-values
1. 被积函数是奇函数，所以 $\int_{-R}^{R} = 0$。但 $\int_0^R \frac{x^3 \, dx}{1 + x^4} = \frac14 \ln(1 + R^4) \to \infty$。
2. 两段的积分分别为 $\ln \varepsilon - \ln 1$ 和 $\ln 2 - \ln \varepsilon$，所以积分值为 $\ln 2$。
3. 用$u = x - 1$即可得到$\operatorname{PV} \int_{-1}^{2} \frac{du}{u} = \ln 2$。
:::

::: solution exr:res-x-sin-x
1. 对 $\frac{z e^{iz}}{z^2 + 1}$ 积分。在 $i$ 处的留数为 $\frac{i e^{-1}}{2i} = \frac{1}{2e}$，所以 $\int_{-\infty}^{\infty} \frac{x e^{ix}}{x^2 + 1} \, dx = \frac{\pi i}{e}$，其虚部为 $\frac{\pi}{e}$。由 Jordan 引理，弧段积分趋于 $0$，因为 $\frac{|z|}{|z^2 + 1|} \le \frac{R}{R^2 - 1} \to 0$。
2. 这里 $M(R)$ 大约是 $\frac1R$，所以 $R M(R)$ 不趋于 $0$。Jordan 引理只需要 $M(R) \to 0$。
3. $\frac{e^{iz}}{z^2 + 4}$ 在 $2i$ 处的留数为 $\frac{e^{-2}}{4i}$，所以积分值为 $\frac{\pi}{2e^2}$。
:::

::: solution exr:res-cube-root
1. 作代换 $x = t^{1/2}$，并用 $dx = \frac12 t^{-1/2} dt$，积分化为 $\frac12 \int_0^\infty \frac{t^{-1/3}}{1 + t} \, dt$，它就是 @eq:res-keyhole 中取 $a = \frac23$ 的情形。其值为 $\frac12 \cdot \frac{\pi}{\sin(2\pi/3)} = \frac{\pi}{\sqrt3}$。
2. 跳跃因子是 $e^{2\pi i/3}$。在 $i = e^{i\pi/2}$ 处的留数为 $\frac{e^{i\pi/6}}{2i}$，在 $-i = e^{3i\pi/2}$ 处的留数为 $\frac{e^{i\pi/2}}{-2i} = -\frac12$。由 @prop:res-keyhole，圆周积分的极限为 $0$。因此 $(1 - e^{2\pi i/3}) I = \pi e^{i\pi/6} - \pi i = \pi (\frac{\sqrt3}{2} - \frac{i}{2})$。由于 $1 - e^{2\pi i/3} = \frac32 - \frac{\sqrt3}{2} i = \sqrt3 (\frac{\sqrt3}{2} - \frac{i}{2})$，得到 $I = \frac{\pi}{\sqrt3}$。
:::

::: solution exr:res-sum-n2-plus-1
1. 由@eq:res-sum-b与$b = 1$，得$1 + 2 \sum_{n \ge 1} \frac{1}{n^2 + 1} = \pi \coth \pi$。
2. 同样地，$\sum_{n \ge 1} \frac{1}{n^2 + b^2} = \frac{\pi b \coth \pi b - 1}{2b^2}$。令 $w = \pi b$，则 $w \coth w = 1 + \frac{w^2}{3} + O(w^4)$，所以右边趋于 $\frac{\pi^2}{6}$。由 $\frac{1}{n^2}$，可用 M 检验知左边趋于 $\sum \frac{1}{n^2}$。
3. 极点 $\pm \frac12$ 不是整数。$\frac{\pi \cot \pi z}{4z^2 - 1}$ 在 $\frac12$ 处的留数为 $\frac{\pi \cot(\pi/2)}{4} = 0$，在 $-\frac12$ 处的留数相同。所以 $\sum_{n \in \mathbb{Z}} \frac{1}{4n^2 - 1} = 0$，即 $-1 + 2\sum_{n \ge 1} \frac{1}{4n^2 - 1} = 0$。由部分分式分解得 $\frac{1}{4n^2 - 1} = \frac12 \big( \frac{1}{2n - 1} - \frac{1}{2n + 1} \big)$，其和 telescoping 到 $\frac12$。
:::

::: solution exr:res-rational-sum-zero
1. 函数$\frac{1}{P}$在$z_k$处的留数为$\frac{1}{P'(z_k)}$，在$\infty$处的留数为$0$，因为$n \ge 2$。
2. 函数 $\frac{z^{n-1}}{P(z)}$ 的留数为 $\frac{z_k^{n-1}}{P'(z_k)}$。当 $|z|$ 很大时，它等于 $\frac{1}{cz} + O(z^{-2})$，所以在 $\infty$ 处的留数为 $-\frac1c$，再由 @eq:res-sphere-sum 得到该结论。
3. 对于$z^2 - 1$：$\frac12 - \frac12 = 0$和$\frac12 + \frac12 = 1$。对于$z^3 - 1$，其根为$\omega^k$：$\sum \frac{1}{3\omega^{2k}} = 0$和$\sum \frac{\omega^{2k}}{3\omega^{2k}} = 1$。
:::

::: solution exr:res-sector-cubic
1. 内部唯一的极点是 $e^{i\pi/3}$，留数为 $\frac{1}{3 e^{2i\pi/3}}$。在弧上，$|f| \le \frac{1}{R^3 - 1}$，弧长为 $\frac{2\pi R}{3}$，所以弧上的积分趋于 $0$。
2. 在第二条边上 $z^3 = t^3$，所以它贡献 $-e^{2\pi i/3} I$。因此 $(1 - e^{2\pi i/3}) I = \frac{2\pi i}{3 e^{2\pi i/3}}$，且 $I = \frac{2\pi i}{3 (e^{2\pi i/3} - e^{4\pi i/3})} = \frac{2\pi i}{3 i\sqrt3} = \frac{2\pi}{3\sqrt3}$。
3. 被积函数是偶函数，所以积分值为 $\frac{4\pi}{3\sqrt3}$。
:::

::: solution exr:res-prove-residue-theorem
1. 对于 $w \notin U$，由于 $w$ 在每个圆盘之外，有 $n(\Gamma, w) = 0$ 和 $n(C(a_j, r), w) = 0$。对于 $w = a_i$，有 $n(\Gamma_0, a_i) = n(\Gamma, a_i) - n(\Gamma, a_i) = 0$，因为以 $a_i$ 为圆心的圆在 $a_i$ 处的绕数为 $1$，而其他圆在该处的绕数为 $0$。
2. 函数 $f$ 在开集 $U \setminus S$ 上全纯，且 $\Gamma_0$ 是其中的一个闭链。由第 1 部分和 @thm:cint-general，有 $\oint_{\Gamma_0} f \, dz = 0$。
3. 所以 $\oint_\Gamma f \, dz = \sum_j n(\Gamma, a_j) \oint_{C(a_j, r)} f \, dz = 2\pi i \sum_j n(\Gamma, a_j) \operatorname{Res}(f, a_j)$。
:::

::: solution exr:res-prove-jordan
1. 函数$h(\theta) = \sin \theta - \frac{2\theta}{\pi}$是凹函数，因为$h'' = -\sin \theta \le 0$，且$h(0) = h(\frac{\pi}{2}) = 0$。凹函数位于其弦的上方，所以$h \ge 0$。
2. 由对称性及第一部分可知，$\int_0^\pi e^{-R \sin \theta} \, d\theta \le 2\int_0^{\pi/2} e^{-2R\theta/\pi} \, d\theta = \frac{\pi}{R} (1 - e^{-R}) < \frac{\pi}{R}$。
3. 对于$a < 0$和下半圆$z = R e^{-i\theta}$，$0 \le \theta \le \pi$，我们有$|e^{iaz}| = e^{a R \sin \theta} = e^{-|a| R \sin \theta}$。@thm:res-jordan-lemma的证明给出$|\int f(z) e^{iaz} \, dz| \le \frac{\pi}{|a|} M(R)$。
:::

::: solution exr:res-prove-keyhole
1. 取 $\varepsilon$ 小于所有极点的模长，取 $R$ 大于所有极点的模长。钥匙孔围道在每个极点处的绕数均为 $1$，两条边贡献 $(1 - e^{2\pi i a}) \int_\varepsilon^R x^{a-1} R(x) \, dx$。在 $C(0, R)$ 上，被积函数不超过 $K R^{a-2}$，积分不超过 $2\pi K R^{a-1} \to 0$。在 $C(0, \varepsilon)$ 上，$R$ 有界于 $K'$，积分不超过 $2\pi K' \varepsilon^a \to 0$。
2. 在上边缘 $z = x + i\delta$，在下边缘 $z = x - i\delta$。幂函数在闭上半平面去掉 $0$ 后连续，边界值为 $x^{a-1}$；下半平面也有类似结论。在 $[\varepsilon, R]$ 上一致收敛，所以积分收敛。$C(0, R)$ 和 $C(0, \varepsilon)$ 靠近割线的短弧长度趋于 $0$。
3. 极点 $-1 = e^{i\pi}$ 的阶为 $2$。由 @eq:res-higher-pole，留数是 $z^{a-1}$ 在 $-1$ 处的导数，等于 $(a - 1) e^{i\pi(a-2)} = (a - 1) e^{i\pi a}$。所以积分值为 $\frac{2\pi i (a - 1) e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{2\pi i (a - 1)}{-2i \sin \pi a} = \frac{(1 - a)\pi}{\sin \pi a}$。
:::

::: solution exr:res-zeta-four
1. 这里 $\frac{\sin w}{w} = 1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots$，其倒数是 $1 + \frac{w^2}{6} + \frac{7w^4}{360} + \dots$。乘以 $\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$ 得到 $w \cot w = 1 - \frac{w^2}{3} - \frac{w^4}{45} - \dots$。代入 $w = \pi z$，再除以 $z$。
2. 留数就是 $\pi \cot \pi z$ 中 $z^3$ 的系数，即 $-\frac{\pi^4}{45}$。
3. 由 @thm:res-series-sum，$\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$，其一半为 $\frac{\pi^4}{90}$。
:::

::: solution exr:res-small-arc
1. 在 $c$ 附近，将 $f = \frac{b}{z - c} + g$ 写成 $|g| \le K$ 的形式。第一项贡献 $\int_{\theta_0}^{\theta_0 + \alpha} i b \, dt = i\alpha b$，第二项至多贡献 $\alpha \varepsilon K$。
2. 在实轴极点处用小的上半圆绕开，沿 $[-R, R]$ 积分，再用 $S_R$ 封闭。这些上半圆顺时针方向，由第 1 部分，取 $\alpha = \pi$，每段在极限中贡献 $-\pi i \operatorname{Res}$。留数定理和弧段估计给出该公式。
3. 在 $i$ 处的留数为 $-\frac{1 - i}{4}$，在 $1$ 处的留数为 $\frac12$。该公式给出 $2\pi i \cdot (-\frac{1 - i}{4}) + \frac{\pi i}{2} = -\frac{\pi}{2}$。由 $\frac{1}{(x - 1)(x^2 + 1)} = \frac{1}{2(x - 1)} - \frac{x + 1}{2(x^2 + 1)}$，第一项的主值为 $0$，奇部 $\frac{x}{x^2 + 1}$ 给出 $0$，而 $\frac{1}{x^2 + 1}$ 给出 $\pi$。所以积分值为 $-\frac{\pi}{2}$。
:::

::: solution exr:res-gamma-reflection
1. $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty s^{a-1} t^{-a} e^{-s - t} \, ds \, dt$。令 $s = tx$，则 $ds = t \, dx$，内层积分变为 $\int_0^\infty t^{a-1} x^{a-1} t^{-a} e^{-t(1 + x)} t \, dx$。
2. $t$ 的幂相互抵消。由非负函数的 Fubini 定理，可以先对 $t$ 积分：$\int_0^\infty e^{-t(1 + x)} \, dt = \frac{1}{1 + x}$。所以乘积为 $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$。
3. 利用$a = \frac12$、$\Gamma(\frac12)^2 = \pi$和$\Gamma(\frac12) > 0$，代入$s = x^2$得$\Gamma(\frac12) = \int_0^\infty s^{-1/2} e^{-s} \, ds = 2 \int_0^\infty e^{-x^2} \, dx = \sqrt\pi$，这与高斯积分一致。
:::

::: solution exr:res-mitrinovic
1. 在竖直边上，$|\sin \pi z| = \cosh \pi y \ge 1$。在水平边上，$|\sin \pi z| \ge \sinh(\pi |y|) \ge \sinh \frac{\pi}{2} > 1$。函数$\frac{\pi}{\sin \pi z}$在$n$（@ex:res-cot）处的留数为$(-1)^n$，@thm:res-series-sum的证明成立。
2. 取 $f = \frac{1}{z^2 + 1}$。则 $\frac{\pi}{(z^2 + 1) \sin \pi z}$ 在 $i$ 处的留数为 $\frac{\pi}{2i \sin(i\pi)} = \frac{\pi}{2i \cdot i \sinh \pi} = -\frac{\pi}{2\sinh \pi}$，在 $-i$ 处的留数也相同。所以和为 $\frac{\pi}{\sinh \pi} \approx 0.2720$。
3. 设 $R(z) = \frac{1}{(z + 1)(z + 2)}$。在下边沿上，$(\log z)^2 = (\ln x + 2\pi i)^2$，因此边沿贡献 $\int_0^\infty (4\pi^2 - 4\pi i \ln x) R(x) \, dx$，圆弧在极限中贡献 $0$。$(\log z)^2 R$的留数在 $-1$ 处为 $(i\pi)^2 = -\pi^2$，在 $-2$ 处为 $-(\ln 2 + i\pi)^2$，其和为 $-(\ln 2)^2 - 2\pi i \ln 2$。乘以 $2\pi i$ 后得到 $4\pi^2 \ln 2 - 2\pi i (\ln 2)^2$。实部给出 $\int R = \ln 2$，虚部给出 $4\pi \int R \ln x = 2\pi (\ln 2)^2$。
:::

::: solution exr:res-quadrature-compute
1. 误差按几何速率下降，其中 $N$。最近的其他极点与 $e^{i\pi/4}$ 的距离为 $\sqrt2$，误差约为 $(\frac{1/2}{\sqrt2})^N$，因此 $N = 32$ 的误差小于 $10^{-12}$。
2. 由分部积分，尾部为 $2 \int_L^\infty \frac{\cos x}{1 + x^2} \, dx \approx -\frac{2\sin L}{L^2}$。因此各误差的量级分别为 $10^{-2}$、$10^{-4}$ 和 $10^{-6}$，其符号由 $\sin L$ 决定；而用细网格的辛普森法则带来的误差要小得多。
3. 级数在第 $N$ 项之后的尾部约为 $\frac{2}{N}$，所以部分和收敛缓慢，而 $N = 10^4$ 只能给出约四位有效数字。这些值分别为 $2\pi \coth \frac{\pi}{2} \approx 6.851$、$\pi \coth \pi \approx 3.153$ 和 $\frac{\pi}{2} \coth 2\pi \approx 1.571$。
:::

::: solution exr:res-lean
1. 在 Lean 中，$1/0 = 0$，因此当 $n = 0$ 时该项为 $0$，不改变和。
2. 以及 3。该引理同时给出这两个命题。

```lean
import Mathlib

open Real

example : ∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6 := hasSum_zeta_two.tsum_eq

example : HasSum (fun n : ℕ => 1 / ((n : ℝ) + 1) ^ 2) (π ^ 2 / 6) := by
  have h := hasSum_zeta_two
  rw [← hasSum_nat_add_iff' 1] at h
  simpa using h
```

引理 `hasSum_nat_add_iff'` 将求和的起点后移，并减去前几项。这里首项为 $0$，而 `simpa` 将其去掉。
:::
