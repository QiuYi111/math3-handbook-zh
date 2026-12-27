---
title: 练习
---

::: exercise exr:cif-integrals {level=1}
计算下列各积分，其中圆周取逆时针方向。

1. $\oint_{|\zeta| = 2} \frac{\zeta e^\zeta}{\zeta - 1} \, d\zeta$.
2. $\oint_{|\zeta| = 1} \frac{\sin \zeta}{\zeta^4} \, d\zeta$.
3. $\oint_{|\zeta| = 3} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$和$\oint_{|\zeta| = 3/2} \frac{d\zeta}{(\zeta - 1)(\zeta - 2)}$。
:::

::: exercise exr:cif-radii {level=1}
求每个函数的泰勒级数在给定点处的收敛半径，不必计算系数。

1. $\tan z$在$0$处的泰勒级数。
2. $1/(1 + z + z^2)$在$1$处的泰勒级数。
3. $1/(z^2 + 4)$在$1 + i$处的泰勒级数。
:::

::: exercise exr:cif-estimates-examples {level=1}
1. 设$f$为整函数，且在圆$|z| = 2$上满足$|f(z)| \le 10$。估计$|f'''(0)|$的大小。
2. 设$f$在整个复平面上解析，且对所有$z$有$|f(z)| \le e^{|z|}$。证明对每个$n \ge 1$有$|f^{(n)}(0)| \le n! \, e^n / n^n$。
:::

::: exercise exr:cif-growth {level=2}
设$f$为整函数，且对所有$z$有$|f(z)| \le 1 + |z|^{3/2}$。证明：存在常数$a$和$b$，使得$f(z) = a + bz$成立，并且$|a| \le 1$成立。
:::

::: exercise exr:cif-uniqueness {level=2}
判断是否存在在$\mathbb{D}$上全纯的函数$f$具有所给性质，并求出所有这样的函数。

1. $f(1/n) = 1/n^2$ 对所有 $n \ge 2$。
2. $f(1/(2n)) = f(1/(2n - 1)) = 1/n$ 对所有 $n \ge 2$。
3. $|f(1/n)| \le e^{-n}$ 对所有 $n \ge 2$。
:::

::: exercise exr:cif-max-disc {level=2}
求$|f|$在闭单位圆盘上的最大值和最小值，以及取得最大值和最小值的点，分别就$f(z) = z^2 - 1$和$f(z) = e^{z^2}$求解。
:::

::: exercise exr:cif-series {level=2}
设 $S = \{ z : |\operatorname{Im} z| < \ln 2 \}$。证明 $F(z) = \sum_{n = 1}^{\infty} 2^{-n} \sin(nz)$在 $S$上是全纯的，并将 $F'$表示为级数。提示：$|\sin(x + iy)| \le \cosh y \le e^{|y|}$。
:::

::: exercise exr:cif-zeta-series {level=2}
对于$n \ge 1$和$z \in \mathbb{C}$设$n^{-z} = e^{-z \ln n}$。证明$\zeta(z) = \sum_{n \ge 1} n^{-z}$在半平面$\operatorname{Re} z > 1$上是全纯的，并且$\zeta'(z) = -\sum_{n \ge 2} (\ln n) \, n^{-z}$成立。
:::

::: exercise exr:cif-real-part-bounded {level=2}
1. 设$f$为整函数，且对所有$z$有$\operatorname{Re} f(z) \le 0$。证明$f$是常数。
2. 设$f$为整函数，且存在某个圆盘$D(w, \delta)$内不含$f$的任何值。证明$f$为常数。
:::

::: exercise exr:cif-periodic {level=2}
设$f$为整函数，且对所有$z$有$f(z + 1) = f(z)$和$f(z + i) = f(z)$。证明$f$是常数。第13章研究允许有极点的双周期函数。
:::

::: exercise exr:cif-coefficients-compute {level=2 compute=true}
函数$f(z) = 1/(1 - z - z^2)$的泰勒系数为$a_n = F_{n + 1}$，即斐波那契数$1, 1, 2, 3, 5, \dots$；它的极点是$(-1 \pm \sqrt 5)/2$。

1. 用@alg:cif-coefficients函数（Go）取$a = 0$，计算$a_{10}$和$a_{20}$：$r = 0.3$、$0.5$、$0.6$时分别取$N = 32$、$64$、$128$。与$F_{11} = 89$和$F_{21} = 10946$作比较。
2. 请根据@eq:cif-aliasing解释：为什么$a_{10}$和$a_{20}$的相对误差几乎相同，以及为什么取$\varphi = (1 + \sqrt 5)/2$时该相对误差约为$(r \varphi)^N$。
:::

::: exercise exr:cif-lean {level=2 lean=true}
用 Lean 和 Mathlib 证明 Liouville 定理：若整函数$f \colon \mathbb{C} \to \mathbb{C}$对所有$z$满足$\|f(z)\| \le M$，则它为常数。然后陈述正次数复系数多项式的代数基本定理，并用 Mathlib 引理`Complex.exists_root`证明它。
:::

::: lean exr:cif-lean
:::

::: exercise exr:cif-mean-square {level=3}
设$f(z) = \sum_n a_n z^n$在$D(0, R)$上全纯，且$0 < r < R$。

1. 证明 Gutzmer 公式$\frac{1}{2\pi} \int_0^{2\pi} |f(r e^{it})|^2 \, dt = \sum_{n = 0}^{\infty} |a_n|^2 r^{2n}$。
2. 由此推出$|a_n| r^n \le \max_{C(0, r)} |f|$，这是@thm:cif-estimates的第二种证明。
3. 推导最大模原理：若$|f(0)| \ge |f(z)|$对所有$|z| < R$成立，则$f$为常数。
:::

::: exercise exr:cif-poisson {level=3}
设$f$在闭单位圆盘的一个邻域内全纯，且满足$|z| < 1$。证明
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) \, \frac{1 - |z|^2}{|e^{it} - z|^2} \, dt . $$
提示：在柯西公式中加上$f(\zeta) \bar z/(1 - \bar z \zeta)$的积分，该积分为$0$。第8章将此公式用于调和函数。
:::

::: exercise exr:cif-real-on-real {level=3}
设$f$在整个复平面上解析且在实轴上为实值。证明对所有$z$有$f(\bar z) = \overline{f(z)}$，且$f$在每个实点处的泰勒系数均为实数。
:::

::: exercise exr:cif-polynomial-bound {level=3}
设$p$是次数为$n$的多项式，且在圆$|z| = 1$上满足$|p(z)| \le M$。证明$|z| \ge 1$时$|p(z)| \le M |z|^n$成立。提示：对$z^n p(1/z)$应用最大模原理。
:::

::: exercise exr:cif-general-derivatives {level=3}
设$U$和$\Gamma$如@thm:cif-general-formula所述，且$f$在$U$上全纯。证明对$z \in U \setminus \Gamma^*$和$k \ge 0$，
$$ n(\Gamma, z) f^{(k)}(z) = \frac{k!}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z)^{k + 1}} \, d\zeta . $$
:::

::: exercise exr:cif-dixon-lemma {level=4 source=dixon1971}
设$U$、$\Gamma$、$f$和$g$如@thm:cif-general-formula的证明所示，且设$h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$。

1. 证明$g$在每个紧集$K \subseteq U$上关于$\Gamma^* \times K$一致连续，并由此推得$h$连续。
2. 交换对$\Gamma$的积分与对$U$中三角形边界的积分的次序，并推出$h$全纯，而不使用@prop:cif-integral-holomorphic。
3. 说明@thm:cif-general-formula的逆命题：若$\oint_\Gamma f = 0$对每一个在$U$上全纯的$f$成立，则$n(\Gamma, a) = 0$对每个$a \notin U$成立。
:::
