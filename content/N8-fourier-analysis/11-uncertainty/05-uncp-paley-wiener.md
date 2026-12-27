---
title: 帕利-维纳定理
---

由@prop:uncp-compact-support，一侧的紧支集给出另一侧的整函数，且其增长有界。帕利和维纳对$L^2(\mathbb{R})$证明了逆命题：整函数的增长决定了支集。

::: definition def:uncp-exponential-type (指数型)
设$\tau \ge 0$。一个**指数型整函数**$\tau$是整函数$F$，使得对每个$\varepsilon > 0$，都存在常数$K_\varepsilon$，满足
$$ |F(z)| \le K_\varepsilon \, e^{(\tau + \varepsilon)|z|} \qquad (z \in \mathbb{C}) . $$ {#eq:uncp-type}
:::

::: lean def:uncp-exponential-type
:::

因此类型$\tau$是指类型至多为$\tau$。函数$e^{i\tau z}$、$\sin \tau z$和$\cos \tau z$的类型都是$\tau$，多项式的类型为$0$，而$e^{z^2}$没有类型。

::: theorem thm:uncp-paley-wiener (帕利-维纳定理) {lean="none: Mathlib has no Paley-Wiener theorem"}
设$f \in L^2(\mathbb{R})$和$M \ge 0$。下列条件等价。

1. 对几乎每个满足$|\xi| > M$的$\xi$，有$\hat f(\xi) = 0$。
2. 存在一个指数型为$2\pi M$的整函数$F$，使得对几乎每个$x \in \mathbb{R}$都有$f(x) = F(x)$。

在这种情况下，$|F(x + iy)| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$对所有实数$x, y$成立。
:::

这是**帕利-维纳定理**。按第7.6节（@def:psum-band-limited）的说法，带限于$[-M, M]$、$M > 0$的函数，就是直线上的平方可积函数，它们都能延拓为类型$2\pi M$的整函数。最后的界比@eq:uncp-type更强：它不含$\varepsilon$，并用$|y|$代替了$|z|$。

::: proof
从1到2：我们把$F$写成积分。从2到1：我们沿虚轴用积分计算$\hat f$，在虚轴上$e^{-2\pi i x \xi}$衰减。

从1到2。函数$\hat f$在$L^2(\mathbb{R})$中，而在$[-M, M]$外为$0$，所以可积。由@eq:psum-band-inverse，$f$几乎处处与下式相等：
$$ F(z) = \int_{-M}^{M} \hat f(\xi) \, e^{2\pi i z \xi} \, d\xi . $$ {#eq:uncp-pw-integral}
由@prop:uncp-compact-support应用于$\hat f(-\xi)$，可知$F$是整函数。Cauchy-Schwarz 不等式给出界$|F(x + iy)| \le e^{2\pi M |y|} \int_{-M}^M |\hat f| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$，所以$F$的类型为$2\pi M$。

从2到1。设$\alpha > 2\pi M$，并设$|F(z)| \le K e^{\alpha |z|}$。我们来证明：对几乎每个$\xi > \frac{\alpha}{2\pi}$都有$\hat f(\xi) = 0$。对$w \in \mathbb{C}$定义
$$ \Phi(w) = \int_0^\infty F(x) \, e^{-wx} \, dx \ \ (\operatorname{Re} w > 0) , \qquad \Psi(w) = -i \int_0^\infty F(-is) \, e^{iws} \, ds \ \ (\operatorname{Im} w > \alpha) . $$ {#eq:uncp-pw-rays}
第一个积分收敛，因为$F \in L^2(\mathbb{R})$；第二个积分收敛，因为$|F(-is) e^{iws}| \le K e^{(\alpha - \operatorname{Im} w) s}$。两个函数都是全纯的：在$[0, n]$上的积分全纯（@prop:cif-integral-holomorphic），且局部一致收敛（@thm:cif-weierstrass）。

设$\operatorname{Re} w \ge \beta$和$\operatorname{Im} w \ge \beta$满足$\beta > \alpha$。由柯西定理，$F(z) e^{-wz}$在以$0$、$R$、$-iR$为顶点的四分之一圆盘边界上的积分等于$0$。在其弧$z = R e^{-i\varphi}$上，$0 \le \varphi \le \frac\pi2$，且
$$ \operatorname{Re}(wz) = R ( \operatorname{Re} w \cos\varphi + \operatorname{Im} w \sin\varphi ) \ge \beta R . $$
所以圆弧段的贡献至多为$\frac{\pi R}{2} K e^{(\alpha - \beta) R} \to 0$。两条半径给出$\Phi(w) = \Psi(w)$。由恒等定理，对$\operatorname{Re} w > 0$和$\operatorname{Im} w > \alpha$有$\Phi = \Psi$。以$0$、$-R$、$-iR$为顶点的四分之一圆盘同理给出：对$\operatorname{Re} w < 0$和$\operatorname{Im} w > \alpha$有$\int_{-\infty}^0 F(x) \, e^{-wx} \, dx = -\Psi(w)$。

设$t > \alpha$和$\varepsilon > 0$，取$w = \varepsilon + it$和$w = -\varepsilon + it$。则
$$ \int_{\mathbb{R}} f(x) \, e^{-\varepsilon |x|} e^{-itx} \, dx = \Psi(\varepsilon + it) - \Psi(-\varepsilon + it) = 2 \int_0^\infty F(-is) \, e^{-ts} \sin(\varepsilon s) \, ds . $$ {#eq:uncp-pw-jump}
由于$|\sin \varepsilon s| \le \varepsilon s$，右边至多为$2 \varepsilon K \int_0^\infty s \, e^{-(t - \alpha)s} \, ds = \frac{2 \varepsilon K}{(t - \alpha)^2}$。所以对$f_\varepsilon(x) = f(x) e^{-\varepsilon|x|}$，当$\varepsilon \to 0$时，对每个$\xi > \frac{\alpha}{2\pi}$都有$\hat f_\varepsilon(\xi) \to 0$。另一方面，由控制收敛定理，$f_\varepsilon \to f$在$L^2(\mathbb{R})$中成立，所以$\hat f_\varepsilon \to \hat f$在$L^2(\mathbb{R})$中成立。$L^2$中的收敛推出依测度收敛（@prop:lsp-modes），所以存在一个序列几乎处处收敛（@prop:lsp-riesz-subsequence），从而$\hat f = 0$在$(\frac{\alpha}{2\pi}, \infty)$上几乎处处成立。

由于$\alpha > 2\pi M$是任意的，所以在$(M, \infty)$上几乎处处有$\hat f = 0$。对$F(-z)$用同样的论证，可覆盖$(-\infty, -M)$。
:::

由反演可知，两边互换后定理仍成立：只要$\hat f$能延拓为指数型$2\pi R$的整函数，$f \in L^2(\mathbb{R})$就在$[-R, R]$之外几乎处处等于$0$。这是@prop:uncp-compact-support关于$L^2(\mathbb{R})$的逆命题。

::: example ex:uncp-sinc (带限函数的增长)
函数$f(x) = \frac{\sin \pi x}{\pi x}$的变换为$\mathbf{1}_{[-1/2, 1/2]}$，因此$M = \frac12$，其类型为$\pi$。在虚轴上$F(iy) = \frac{\sinh \pi y}{\pi y}$，且
$$ \ln F(iy) = \pi y - \ln(2\pi y) + \ln(1 - e^{-2\pi y}) \qquad (y > 0) . $$
斜率趋近于$\pi = 2\pi M$。函数$\frac{\sin 2\pi x}{2\pi x}$具有$M = 1$，其斜率$2\pi$（@fig:uncp-paley-wiener）。
:::

::: figure fig:uncp-paley-wiener {fig=n8-uncp-paley-wiener width=0.95}
左图：$\frac{\sin \pi x}{\pi x}$和$\frac{\sin 2\pi x}{2\pi x}$（虚线），频率最高的是$M = \frac12$和$M = 1$。右图：$\ln F(iy)$对两者均成立，斜率的虚线为$2\pi M$至$0$。在$y = 2$处，数值为$3.752$和$9.342$，低于$2\pi$和$4\pi$。
:::

对分布也有一个版本，由施瓦茨给出。设$R \ge 0$。在$\mathbb{R}$上的缓增分布$T$的支撑集（@sec:lcvx-distributions）包含于$[-R, R]$，当且仅当$\hat T$能延拓为整函数$F$，且存在$K$和$N$，使$|F(z)| \le K (1 + |z|)^N e^{2\pi R |\operatorname{Im} z|}$成立。我们不证明它；参见[@hormander1983, 定理 7.3.1]。

::: check chk:uncp-paley-wiener
1. 找出最小的$\cos^2 \pi z$类型。
2. 设 $f(x) = e^{-\pi x^2}$。为何它没有带限？
3. 函数$\cos 2\pi x$能延拓为类型为$2\pi$的整函数。为什么@thm:uncp-paley-wiener不适用于它？
:::
