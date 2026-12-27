---
title: 前面的常数
---

本节在 N6 的各个和前面乘一个常数。它还定义一种只用球来定义的测度。

## 具有常数的豪斯多夫测度

$\mathbb{R}^n$中半径为$r$的球，体积是$\omega_n r^n$，其中$\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$。这个公式对每个实数$s \ge 0$都有意义，所以我们设
$$ \omega_s = \frac{\pi^{s/2}}{\Gamma(\frac s2 + 1)} , \qquad \text{for example} \quad \omega_0 = 1 , \quad \omega_1 = 2 , \quad \omega_2 = \pi , \quad \omega_3 = \tfrac{4\pi}{3} . $$ {#eq:hcov-omega}
现在，直径为$d$的集合被赋予直径为$d$的球的体积，即$\omega_s 2^{-s} d^s$。

::: definition def:hcov-hausdorff (豪斯多夫测度配合常数)
设 $s \ge 0$、$0 < \delta \le \infty$ 和 $A \subset \mathbb{R}^n$。设
$$ \mathcal{H}^s_\delta(A) = \inf \Big\{ \frac{\omega_s}{2^s} \sum_j (\operatorname{diam} U_j)^s : A \subset \bigcup_j U_j , \ \operatorname{diam} U_j \le \delta \Big\} , \qquad \mathcal{H}^s(A) = \sup_{\delta > 0} \mathcal{H}^s_\delta(A) , $$ {#eq:hcov-hausdorff}
其中$U_j$是$\mathbb{R}^n$的可数多个非空子集，且$(\operatorname{diam} U)^0 = 1$。数$\mathcal{H}^s_\infty(A)$是$A$的$s$维“内容”。
:::

所以 $\mathcal{H}^s$等于 @def:haus-measure乘以 $\omega_s 2^{-s}$。*从这里开始 $\mathcal{H}^s$始终是一个常数。* 因子的变化不会影响关于零测集、无限测度或维度的陈述。特别是我们保留以下事实。

- $\mathcal{H}^s_\delta$和$\mathcal{H}^s$是外测度，每一个贝尔集对$\mathcal{H}^s$都是可测的，闭集$U_j$已足够（@thm:haus-properties）。
- 若$f$在$A$上关于$L$满足利普希茨条件，则$\mathcal{H}^s(f(A)) \le L^s \, \mathcal{H}^s(A)$(@prop:haus-lipschitz)，且$\mathcal{H}^s(rA) = r^s \, \mathcal{H}^s(A)$对$r > 0$(@prop:haus-scaling)成立。
- $\mathcal{H}^0$是计数测度，因为 $\omega_0 = 1$（@prop:haus-counting）。

当$s = 1$时，常数为$\omega_1 / 2 = 1$，一切不变：$\mathcal{H}^1$就是直线上的长度（@prop:haus-lebesgue-line）。当$s = 2$时，常数为$\pi/4$，即直径为$1$的圆盘面积。@fig:hcov-constant给出了其他$s$值的情形。

::: figure fig:hcov-constant {fig=n20-hcov-constant width=0.8}
$0 \le s \le 6$时的常数$\omega_s 2^{-s}$。当$s$是整数时，它是直径为$1$的球的体积。在$s = 0$和$s = 1$处都等于$1$，而它们之间不超过$1.039$。此后它迅速下降。
:::

::: example ex:hcov-cantor-value (康托集)
设$C$为中三分之一康托集，$s = \log 2 / \log 3 = 0.6309$。N6 的测度给出$C$的值在$\frac12$和$1$之间（@prop:haus-cantor），而@exr:haus-hausdorff表明它是$1$。加上常数后得到$\mathcal{H}^s(C) = \omega_s 2^{-s} = 1.0351$。
:::

## 球的覆盖

如果一个覆盖只能使用球，会发生什么变化？

::: definition def:hcov-spherical (球面豪斯多夫测度)
设$s \ge 0$、$0 < \delta \le \infty$和$A \subset \mathbb{R}^n$。设$\mathcal{S}^s_\delta(A)$是$\omega_s \sum_j r_j^s$对$A$的所有可数闭球覆盖取下确界，这些覆盖由满足$2 r_j \le \delta$的闭球$\overline{B}(x_j, r_j)$组成。$A$的**球面豪斯多夫测度**是$\mathcal{S}^s(A) = \sup_{\delta > 0} \mathcal{S}^s_\delta(A)$。
:::

中心点不必位于$A$。@thm:haus-properties的证明完全相同，因此$\mathcal{S}^s$是一个外测度且是贝尔集上的测度。

::: proposition prop:hcov-spherical (两种度量的比较)
对每一个$s \ge 0$和每一个$A \subset \mathbb{R}^n$，都有$\mathcal{H}^s(A) \le \mathcal{S}^s(A) \le 2^s \, \mathcal{H}^s(A)$。
:::

::: proof
一个半径为$r$的闭球，其直径为$2r$，电荷为$\omega_s 2^{-s} (2r)^s = \omega_s r^s$。因此，对于$\mathcal{H}^s_\delta$，任意由球构成的覆盖都允许，且总和相同。这是第一个不等式。

对第二个不等式，设$\varepsilon > 0$，并设非空集合$U_j$满足$d_j = \operatorname{diam} U_j \le \frac\delta2$且覆盖$A$。选取$x_j \in U_j$。若$d_j > 0$，则$U_j \subset \overline{B}(x_j, d_j)$，这个球的直径至多为$\delta$，它的电荷为$\omega_s d_j^s = 2^s \cdot \omega_s 2^{-s} d_j^s$。若$d_j = 0$，则$U_j = \{ x_j \}$。当$s > 0$时，取一个以$x_j$为中心、电荷低于$2^{-j} \varepsilon$的球。当$s = 0$时，这个球和这个点的电荷都是$1$。对$j$求和，得到$\mathcal{S}^s_\delta(A) \le 2^s \, \mathcal{H}^s_{\delta/2}(A) + \varepsilon$。先令$\varepsilon \to 0$，再令$\delta \to 0$。
:::

所以两个测度有相同的零测集，也有相同的无穷测度集。因子$2^s$并不是最好的。由@exr:hcov-jung，直径为$d$的集合包含在半径为$d \sqrt{n/(2n+2)}$的球内，这把$2^s$换成了$\big( \frac{2n}{n+1} \big)^{s/2}$。当$s = n$时根本不需要因子，如第1.4节所示。

::: check chk:hcov-normalized
1. 计算$s = 2$和$s = 3$时的$\omega_s 2^{-s}$。一个点的$\mathcal{H}^2$和$\mathcal{H}^3$各是多少？
2. 设$A$是一个有两个点且距离为$1$的集合。求$\delta < 1$的$\mathcal{H}^0(A)$、$\mathcal{H}^0_\delta(A)$，以及$\mathcal{H}^0_\infty(A)$。
3. N6 用不含常数项的方式定义了$\mathcal{H}^s$。下列陈述中哪些发生了变化：$\mathcal{H}^s(A) = 0$、$\mathcal{H}^s(A) < \infty$、$\mathcal{H}^s(A) \le 1$、$\dim_H A = s$？
:::
