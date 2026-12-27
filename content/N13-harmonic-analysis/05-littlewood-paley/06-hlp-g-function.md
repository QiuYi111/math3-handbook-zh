---
title: 用泊松核代替截断
---

这些部分取决于$\Phi$的选择。泊松扩张$u(x, t) = P_t * f(x)$不依赖于任何选择。它保留了$f$中约到$\frac1t$的频率，而$t \, \partial_t u$显示了在尺度$t$上发生的变化。因此$t \, \partial_t u$可以充当一个部分，用连续尺度$t$代替$2^{-j}$。

::: definition def:hlp-g-function (函数 $g(f)$ 和面积积分) {lean="none: Mathlib has no Poisson extension to the half-space"}
设$f \in L^p(\mathbb{R}^n)$，$1 \le p < \infty$，且设$u$为其泊松扩张。对于$x \in \mathbb{R}^n$设
$$ g(f)(x) = \Big( \int_0^\infty |\partial_t u(x, t)|^2 \, t \, dt \Big)^{1/2} , \qquad Af(x) = \Big( \int_0^\infty \! \int_{|y - x| < t} |\partial_t u(y, t)|^2 \, t^{1-n} \, dy \, dt \Big)^{1/2} . $$ {#eq:hlp-g-function}
:::

导数$\partial_t u$是连续的，因此由Tonelli定理，二者都是取值于$[0, \infty]$的Borel函数。函数$g(f)(x)$在$x$上方的竖直线上取值为$\partial_t u$，面积积分$Af(x)$在$x$上方的锥内取值，该锥就是我们取非切向极限的锥。@fig:hlp-g-function说明了$t^{1/2} |\partial_t u|$。

::: figure fig:hlp-g-function {fig=n13-hlp-g-function width=0.95}
左：$f = 1_{[-1, 1]}$的泊松扩张$u(x, t)$。右：$t^{1/2} |\partial_t u(x, t)|$，颜色越深表示值越大。它在$f$的两个跳跃附近较大，在光曲线$x^2 = 1 + t^2$上为零。
:::

对于$p = 2$我们可以计算范数。$\partial_t u(\cdot, t)$的变换是$-2\pi |\xi| e^{-2\pi t |\xi|} \hat f(\xi)$。普朗歇尔定理和托内利定理给出
$$ \lVert g(f) \rVert_2^2 = \int |\hat f(\xi)|^2 \int_0^\infty 4 \pi^2 |\xi|^2 e^{-4\pi t |\xi|} \, t \, dt \, d\xi = \frac14 \lVert f \rVert_2^2 . $$ {#eq:hlp-g-l2}
在$\int (Af)^2 \, dx$中，我们先对$x$进行积分。集合$|x - y| < t$的测度为$\omega_n t^n$，所以$\lVert Af \rVert_2^2 = \omega_n \lVert g(f) \rVert_2^2$。

::: theorem thm:hlp-g-function (来自泊松扩展的范数) {lean="none: new; Mathlib has no Poisson extension to the half-space"}
1. 对于$f \in L^2(\mathbb{R}^n)$、$\lVert g(f) \rVert_2 = \frac12 \lVert f \rVert_2$和$\lVert Af \rVert_2 = \frac12 \sqrt{\omega_n} \, \lVert f \rVert_2$。
2. 对$1 < p < \infty$，存在仅依赖于$n$和$p$的$c, C > 0$，使得
$$ c \lVert f \rVert_p \le \lVert g(f) \rVert_p \le C \lVert f \rVert_p , \qquad c \lVert f \rVert_p \le \lVert Af \rVert_p \le C \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R}^n)) . $$ {#eq:hlp-g-norms}
:::

现在，各部分构成的列表是$t$的函数，或是$t$与锥内一点的函数。我们将积分替换为有限和，使用@lem:hlp-vector，然后取极限。

::: proof
第一部分已在上文证明。

*核函数。* 设$k = \partial_t P_t |_{t=1}$。由$P_t(x) = t^{-n} P_1(\frac xt)$，有$t \, \partial_t P_t = k_t$。由@eq:hmx-poisson，有$|k(x)| \le c (1 + |x|)^{-n-1}$和$|\nabla k(x)| \le c (1 + |x|)^{-n-2}$。对$|z| \le 1$，设$k^z(x) = k(x + z)$。因子$1 + |x|$不超过$2(1 + |x + z|)$，因此$k^z$满足同样的界，只需将$c$取得更大。我们得到$t \, \partial_t u(x + tz, t) = f * k^z_t(x)$。在锥内令$y = x + tz$，
$$ g(f)(x)^2 = \int_0^\infty |f * k^0_t(x)|^2 \, \frac{dt}{t} , \qquad Af(x)^2 = \int_0^\infty \! \int_{|z| < 1} |f * k^z_t(x)|^2 \, dz \, \frac{dt}{t} . $$ {#eq:hlp-g-kernel}

*$Af$的上界。* 设$0 < a < b$。取$N$，满足$h = \frac1N \log \frac ba \le 1$，并令$t_i = a e^{ih}$（对$1 \le i \le N$）。将$\mathbb{R}^n$划分为边长为$\frac1N$的立方体，令$z_1, \dots, z_L$为其中位于单位球内的立方体的中心。则$L N^{-n} \le \omega_n$。我们对核函数应用@lem:hlp-vector：
$$ K_{i,l} = (h N^{-n})^{1/2} \, k^{z_l}_{t_i} \qquad (1 \le i \le N, \ 1 \le l \le L) . $$
设 $m(s) = 2\pi s e^{-2\pi s}$，因此 $|\hat{k^z_t}(\xi)| = m(t|\xi|)$。对于 $t_{i-1} \le t \le t_i$，有 $t \le t_i \le et$。所以 $m(t_i |\xi|) \le 2 \pi e \, t|\xi| \, e^{-2\pi t|\xi|}$和$t_i (t_i + |x|)^{-n-2} \le e \, t (t + |x|)^{-n-2}$。由于 $h = \int_{t_{i-1}}^{t_i} \frac{dt}{t}$，对 $i$ 的求和变为积分：
$$ \sum_{i,l} |\hat K_{i,l}(\xi)|^2 \le \omega_n \int_0^\infty 4\pi^2 e^2 \, t^2 |\xi|^2 e^{-4\pi t|\xi|} \, \frac{dt}{t} = \frac{e^2 \omega_n}{4} , $$ {#eq:hlp-g-symbols}
$$ \sum_{i,l} |\nabla K_{i,l}(x)|^2 \le \omega_n \int_0^\infty \frac{c^2 e^2 \, t^2}{(t + |x|)^{2n+4}} \, \frac{dt}{t} = C |x|^{-2n-2} . $$ {#eq:hlp-g-gradients}
因此勒梅纳的假设成立，其中的常数只依赖于$n$，不依赖于$a$、$b$和$N$。

固定$x$。由Hölder不等式和控制收敛定理，$f * k^z_t(x)$关于$(t, z)$在$a \le t \le b$和$|z| \le 1$下连续。因此当$N \to \infty$时，和式$\sum_{i,l} |f * K_{i,l}(x)|^2$收敛到$Af(x)^2$所对应的积分中关于$a < t < b$的部分。Fatou引理给出这一部分的界。当$a \to 0$和$b \to \infty$时，这些部分增大到$Af(x)^2$，单调收敛定理给出$\lVert Af \rVert_p \le C \lVert f \rVert_p$。对$g(f)$，我们只用$z = 0$，不对$l$求和。

*下界。* 设$f \in L^2 \cap L^p$，设$h$为简单函数，在有限测度集外为$0$，设$v$为其泊松扩张。由@eq:hlp-g-l2及极化，
$$ \int f \, \overline h \, dx = 4 \int \! \int_0^\infty \partial_t u \, \overline{\partial_t v} \, t \, dt \, dx \le 4 \int g(f) \, g(h) \, dx \le 4 C \lVert g(f) \rVert_p \lVert h \rVert_{p'} , $$ {#eq:hlp-g-duality}
其中第一个$\le$是左边绝对值，最后一个$p'$是上界。因此$\lVert f \rVert_p \le 4C \lVert g(f) \rVert_p$由@lem:hip-converse得出。对所有$f \in L^p$，由密度性可得结论，如同@thm:hlp-sharp的证明，因为$g(f_1 + f_2) \le g(f_1) + g(f_2)$。$Af$的证明与$\frac{4}{\omega_n}$中替换为$4$相同。
:::

在每一点$g(f)(x) \le C_n Af(x)$，由调和函数$\partial_t u$的平均值性质。许多书用$u$的完整梯度代替$\partial_t u$；参见[@stein1970，第IV章]。

::: check chk:hlp-g-function
1. 对$s > 0$，计算$\int_0^\infty 4\pi^2 s^2 e^{-4\pi s t} \, t \, dt$。
2. 求$g(f_\lambda)$，其中$f_\lambda(x) = f(\lambda x)$，$\lambda > 0$。
3. $g(f)$的公式对带界的$f$也有意义。对$n = 1$和一切$x$，求$g(\operatorname{sgn})(x)$。
:::
