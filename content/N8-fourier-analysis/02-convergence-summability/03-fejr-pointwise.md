---
title: 某点处的收敛性
---

本节的结果基于第一章的黎曼-勒贝格引理：对可积的$g$，当$|n| \to \infty$时$\hat g(n) \to 0$。取$\hat g(\pm n)$时，它给出当$N \to \infty$时$\int_{-\pi}^{\pi} g(t) \sin Nt \, dt \to 0$和$\int_{-\pi}^{\pi} g(t) \cos Nt \, dt \to 0$。

## 局部化

正弦的加法公式把$D_N$的闭式拆开：
$$ D_N(t) = \frac{\sin Nt \cos \frac{t}{2} + \cos Nt \sin \frac{t}{2}}{\sin \frac{t}{2}} = \sin Nt \cot \frac{t}{2} + \cos Nt , \qquad 0 < |t| \le \pi . $$ {#eq:fejr-dirichlet-split}

::: proposition prop:fejr-localization (局部化) {lean="none: Mathlib has no Dirichlet kernel and no localization principle"}
1. 设$g$在$[-\pi, \pi]$和$0 < \delta \le \pi$上可积，则$\int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt \to 0$当$N \to \infty$成立。
2. 设$f$和$g$在圆上可积，且在包含$\theta$的开区间上相等。则当$N \to \infty$时$S_N f(\theta) - S_N g(\theta) \to 0$。
:::

::: proof
第一部分：设$G(t) = g(t) \cot \frac{t}{2}$在$\delta \le |t| \le \pi$时成立，设$G(t) = 0$在$|t| < \delta$时成立，并设$g_\delta$为$g$乘以$\delta \le |t| \le \pi$的示性函数。在该集合上$|\cot \frac{t}{2}| \le 1/\sin \frac{\delta}{2}$，所以$G$可积。由@eq:fejr-dirichlet-split可得，
$$ \int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt = \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \int_{-\pi}^{\pi} g_\delta(t) \cos Nt \, dt , $$
由黎曼-勒贝格引理，两个积分都趋于$0$。

第二部分：取$\delta \in (0, \pi]$，使$f = g$在$(\theta - \delta, \theta + \delta)$上成立，并设$h = f - g$。由@prop:fejr-dirichlet-formula可得，
$$ S_N f(\theta) - S_N g(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} h(\theta - t) D_N(t) \, dt = \frac{1}{2\pi} \int_{\delta \le |t| \le \pi} h(\theta - t) D_N(t) \, dt , $$
因为当$|t| < \delta$时$h(\theta - t) = 0$。把第一部分用于$t \mapsto h(\theta - t)$，可知这个积分趋于$0$。
:::

第二部分是**黎曼局部化原理**[@riemann1867]。@fig:fejr-localization以方波$w$和在$(\frac{\pi}{4}, \frac{3\pi}{4})$上为$1$、其余地方为$0$的函数$g$为例展示了该原理。

::: figure fig:fejr-localization {fig=n8-fejr-localization width=0.95}
(a) 方波$w$和函数$g$，后者在$(\frac{\pi}{4}, \frac{3\pi}{4})$上等于$1$，其中$S_{20} w$、$S_{20} g$。在$\frac{\pi}{2}$附近，两个函数一致。(b) 对于$N = 20$和$N = 80$，差$S_N w - S_N g$。在$\frac{\pi}{2}$附近，它趋于$0$；在远离跳跃处，它趋于$w - g$。
:::

## 迪尼判别法

由于$D_N$是偶函数，用代换$t \mapsto -t$把@prop:fejr-dirichlet-formula在$[-\pi, 0]$上的积分折算到$[0, \pi]$上。由$\frac{1}{2\pi} \int_0^\pi D_N = \frac12$，对每个数$c$都有
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi \varphi(t) D_N(t) \, dt , \qquad \varphi(t) = f(\theta + t) + f(\theta - t) - 2c . $$ {#eq:fejr-symmetric}

::: theorem thm:fejr-dini (迪尼判别法) {lean="none: Mathlib has no Dini test for pointwise convergence of Fourier series"}
设$f$在圆上可积，设$\theta$为一点，$c$为一个数，且$\varphi$如@eq:fejr-symmetric所述。若
$$ \int_0^\pi \frac{|\varphi(t)|}{t} \, dt < \infty , $$
则当$N \to \infty$时$S_N f(\theta) \to c$。
:::

::: proof
在$(0, \pi]$上，$\sin \frac{t}{2} \ge \frac{t}{\pi}$，所以$|\cot \frac{t}{2}| \le \frac{\pi}{t}$。在$0 < t \le \pi$上令$G(t) = \varphi(t) \cot \frac{t}{2}$，在$[-\pi, 0]$上令$G = 0$。由假设$\int |G| \le \pi \int_0^\pi |\varphi(t)|/t \, dt < \infty$，所以$G$可积。令$\varphi_+$在$(0, \pi]$上等于$\varphi$，在$[-\pi, 0]$上等于$0$；它可积，因为$f$可积。由@eq:fejr-symmetric和@eq:fejr-dirichlet-split可得，
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \frac{1}{2\pi} \int_{-\pi}^{\pi} \varphi_+(t) \cos Nt \, dt , $$
由黎曼-勒贝格引理，两个积分都趋于$0$。
:::

这是**迪尼判别法**[@dini1880]。对于$c = f(\theta)$，当$f$在$\theta$处是利普希茨连续的，即存在$|f(\theta + t) - f(\theta)| \le K |t|$对所有$|t| \le \eta$，其中某些$K$和$\eta > 0$。于是$|\varphi(t)|/t \le 2K$在$(0, \eta]$上成立，在$[\eta, \pi]$上商式至多为$|\varphi(t)|/\eta$，该值可积。因此级数收敛于$f(\theta)$，其中$f$是可导的。

::: example ex:fejr-pointwise-waves (方波与锯齿波)
在点$\theta \in (0, \pi)$处，方波$w$在$\theta$附近为常数，所以当$c = 1$时，在$t = 0$附近有$\varphi = 0$。由迪尼判别法得$S_N w(\theta) \to 1$。对$\theta \in (-\pi, 0)$，极限为$-1$。在$\theta = 0$处，当$0 < t < \pi$时$w(t) + w(-t) = 0$，所以当$c = 0$时$\varphi = 0$。在$\theta = \pi$处，当$0 < t < \pi$时$w(\pi + t) = -1$和$w(\pi - t) = 1$都成立，所以$c = 0$仍然适用。

在$(-\pi, \pi)$上，锯齿波$v(\theta) = \theta$在每个$\theta \in (-\pi, \pi)$处都是利普希茨的，常数$K = 1$，所以$S_N v(\theta) \to \theta$。在$\theta = \pi$处，当$0 < t < \pi$时$v(\pi + t) + v(\pi - t) = (t - \pi) + (\pi - t) = 0$。因此两个级数处处收敛于左右极限的平均值。在$\theta = \frac{\pi}{2}$处，@eq:fejr-sawtooth-sum给出莱布尼茨级数$2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$。
:::

## 狄利克雷-若尔当判别法

第二个测试要求在$\theta$附近有界变差。其证明需要对$D_N$在区间上的积分进行估计。

::: lemma lem:fejr-dirichlet-integrals (狄利克雷核的积分有界) {lean="none: Mathlib has no Dirichlet kernel"}
数 $M = \sup \big\{ \big| \int_a^b D_N(t) \, dt \big| : N \ge 0, \ 0 \le a \le b \le \pi \big\}$是有限的。
:::

::: proof
首先，对$0 \le \alpha \le \beta$有$\big| \int_\alpha^\beta \frac{\sin u}{u} \, du \big| \le 3$。$[\alpha, \beta]$落在$[0, 1]$中的部分使积分至多增加$1$，因为$|\sin u| \le u$。在满足$A \ge 1$的部分$[A, B]$上，分部积分给出
$$ \int_A^B \frac{\sin u}{u} \, du = \frac{\cos A}{A} - \frac{\cos B}{B} - \int_A^B \frac{\cos u}{u^2} \, du , $$
它的绝对值至多为$\frac1A + \frac1B + (\frac1A - \frac1B) = \frac2A \le 2$。

接着，在$(0, \pi]$上设$h(t) = \frac{1}{\sin(t/2)} - \frac{2}{t}$。它是连续的，且当$t \to 0$时$h(t) = \frac{t/2 - \sin(t/2)}{(t/2) \sin(t/2)} \to 0$，因为分子至多为$(t/2)^3/6$。所以存在数$H$，使$|h| \le H$在$(0, \pi]$上成立。现在$D_N(t) = \frac{2 \sin((N + \frac12) t)}{t} + h(t) \sin \big( (N + \frac12) t \big)$，作代换$u = (N + \frac12) t$得到
$$ \Big| \int_a^b D_N(t) \, dt \Big| \le 2 \Big| \int_{(N + \frac12) a}^{(N + \frac12) b} \frac{\sin u}{u} \, du \Big| + \pi H \le 6 + \pi H . $$
:::

::: theorem thm:fejr-jordan (狄利克雷-若尔当判别法) {lean="none: Mathlib has no Dirichlet-Jordan test for functions of bounded variation"}
设$f$在圆上为实值且可积，且$f$在$[\theta - \eta, \theta + \eta]$上关于某个$\eta \in (0, \pi]$具有有界变差。则单侧极限$f(\theta+)$和$f(\theta-)$存在，且
$$ S_N f(\theta) \to \tfrac12 \big( f(\theta+) + f(\theta-) \big) \qquad (N \to \infty) . $$
:::

::: proof
由@thm:bv-jordan可知，$f$在$[\theta - \eta, \theta + \eta]$上是一个常数与两个递增函数之差的差（即常数加上两个递增函数之差：取一个递增函数减去另一个）。单调函数有单侧极限，所以$f(\theta\pm)$存在。令$c = \frac12 (f(\theta+) + f(\theta-))$，并令$\varphi$如@eq:fejr-symmetric所述。

第1步：$\varphi$的一个分解。在$(0, \eta]$上，$\varphi$是$t \mapsto f(\theta + t)$与$t \mapsto f(\theta - t)$之和再减去一个常数，因此它在该区间上有界变差，并且当$t \to 0+$时$\varphi(t) \to 0$。令$\varphi(0) = 0$；在一点处改变函数值，不会使变差变为无穷大，也不会改变积分@eq:fejr-symmetric。由@thm:bv-jordan应用于$[0, \eta]$，可得$\varphi = p - n$，其中$p$与$n$递增，且满足$p(0) = n(0) = 0$。极限$p(0+)$与$n(0+)$存在且相等，因为$\varphi(0+) = 0$；记它们为$d$。在$(0, \eta]$上令$\psi_1 = p - d$和$\psi_2 = n - d$，并令$\psi_1(0) = \psi_2(0) = 0$。则$\psi_1$与$\psi_2$在$[0, \eta]$上递增且非负，当$t \to 0+$时趋于$0$，并且$\varphi = \psi_1 - \psi_2$。

第2步：$0$附近的积分。设$\psi$在$[0, \delta]$上递增，且满足$0 \le \psi \le \varepsilon$。对$0 \le s < \varepsilon$，集合$E_s = \{ t \in [0, \delta] : \psi(t) > s \}$要么为空集，要么是右端点为$\delta$的区间，因为$\psi$是递增的。写出$\psi(t) = \int_0^\varepsilon \mathbf{1}_{E_s}(t) \, ds$。被积函数$\mathbf{1}_{E_s}(t) D_N(t)$在$[0, \delta] \times [0, \varepsilon]$上可测，且被$2N + 1$所界，因此由富比尼定理得
$$ \Big| \int_0^\delta \psi(t) D_N(t) \, dt \Big| = \Big| \int_0^\varepsilon \Big( \int_{E_s} D_N(t) \, dt \Big) ds \Big| \le \varepsilon M , $$
由@lem:fejr-dirichlet-integrals得$M$。

第3步：取极限。令$\varepsilon > 0$。由第1步，存在$\delta \in (0, \eta]$，满足$\psi_1(\delta) \le \varepsilon$和$\psi_2(\delta) \le \varepsilon$。将第2步应用于$\psi_1$以及$[0, \delta]$上的$\psi_2$，得$\big| \frac{1}{2\pi} \int_0^\delta \varphi D_N \big| \le \frac{\varepsilon M}{\pi}$。按$0$将$\varphi$延拓到$[-\pi, 0)$。@prop:fejr-localization的第1部分给出$\int_\delta^\pi \varphi D_N \to 0$。因此由@eq:fejr-symmetric，对每个$\varepsilon > 0$都有$\limsup_N |S_N f(\theta) - c| \le \frac{\varepsilon M}{\pi}$。
:::

这是**狄利克雷-约尔当检验法**。狄利克雷于1829年证明了这个检验法，适用于只有有限个极大值、极小值和跳跃点的函数[@dirichlet1829]；约尔当于1881年把它推广到有界变差函数，当时他提出了这一概念[@jordan1881]。对于复值函数$f$，分别对它的实部和虚部应用这一检验法。

::: check chk:fejr-pointwise
1. 设$f = 0$在$(-1, 1)$上，并以任意可积的方式延拓到圆周上。那么$\lim_N S_N f(0)$是什么？
2. 在@thm:fejr-dini的证明中，哪里用到了假设？哪里只用到$f$的可积性？
3. 函数$f = 1$在$[0, \pi)$上，$f = 0$在$[-\pi, 0)$上，合起来是有界变差的。它的傅里叶级数在$0$处、在$\frac{\pi}{2}$处和在$\pi$处分别收敛到什么？
:::
