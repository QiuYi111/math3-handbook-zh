---
title: 练习
---

::: exercise exr:ell-periods-orders {level=1}
求下列椭圆函数在$\Lambda$下的阶：(a) $\wp^2$；(b) $\wp'^2$；(c) $\wp(2z)$；(d) $\frac{1}{\wp - e_1}$；(e) $\wp(z) + \wp(z + \frac{\omega_1}{2})$。每种情形都给出基本平行四边形内的极点。
:::

::: exercise exr:ell-laurent {level=1}
对正方形晶格$\mathbb{Z} + \mathbb{Z} i$，利用@chk:ell-differential-equation中的$g_2 = 4 e_1^2 \approx 189.07$和$G_6 = 0$，写出$\wp$在$0$处的洛朗级数，写到含$z^4$的项为止。估计$\wp(0.1)$，并用@exr:ell-g8估计下一项的界。
:::

::: exercise exr:ell-real-cubics {level=1}
对每个三次曲线计算$g_2^3 - 27 g_3^2$，判断它是否定义一条椭圆曲线，并画出它的实点：(a) $y^2 = 4x^3 - 4x$；(b) $y^2 = 4x^3 - 4$；(c) $y^2 = 4x^3$。对 (c)，求奇点，并证明$t \mapsto (t^{-2}, -2t^{-3})$将$\mathbb{C} \setminus \{ 0 \}$映射到该曲线的其余点上。
:::

::: exercise exr:ell-half-period-shift {level=2}
证明
$$ \wp \left( z + \frac{\omega_1}{2} \right) - e_1 = \frac{(e_1 - e_2)(e_1 - e_3)}{\wp(z) - e_1} . $$
比较两边的零点和极点，并在$z = \frac{\omega_2}{2}$处求值。
:::

::: exercise exr:ell-duplication {level=2}
利用@eq:ell-duplication和@eq:ell-wp-second证明
$$ \wp(2z) = \frac{\wp^4 + \frac12 g_2 \wp^2 + 2 g_3 \wp + \frac{1}{16} g_2^2}{4 \wp^3 - g_2 \wp - g_3} , \qquad \wp = \wp(z) . $$
利用@exr:ell-periods-orders检查两边的阶。
:::

::: exercise exr:ell-agm-quadratic {level=2}
证明@eq:ell-agm-quadratic。对$a = \sqrt 2$和$b = 1$，证明$a_n - b_n \le 8 \, (\frac{\sqrt2 - 1}{8})^{2^n}$，并求多少步能使$M(\sqrt 2, 1)$精确到$100$位数字。
:::

::: exercise exr:ell-pendulum-90 {level=2}
一个单摆摆到$\theta_0 = 90^\circ$。用手算、@eq:ell-agm的方法计算$M(1, \frac{1}{\sqrt 2})$到六位数字，然后计算$K(\frac{1}{\sqrt 2})$和比值$T/T_0$。给出当$L = 1$ m、$g = 9.81$ m/s² 时的$T$和$T_0$。
:::

::: exercise exr:ell-g8 {level=2}
比较@eq:ell-wp-second两边$z^4$的系数，并证明$G_8 = \frac37 G_4^2$。说明每个$G_{2k}$（$k \ge 4$）都是关于$G_4$和$G_6$的有理系数多项式。
:::

::: exercise exr:ell-j-real {level=2}
(a) 证明$g_2(\bar\Lambda) = \overline{g_2(\Lambda)}$和$g_3(\bar\Lambda) = \overline{g_3(\Lambda)}$，其中$\bar\Lambda$表示共轭的集合。(b) 证明：对虚轴上的$\tau$以及对$\operatorname{Re} \tau = \pm \frac12$有$\bar\Lambda_\tau = \Lambda_\tau$；对$|\tau| = 1$有$\bar\Lambda_\tau = \tau^{-1} \Lambda_\tau$。(c) 由此推出$j$在$F$的边界上和虚轴上取实值。
:::

::: exercise exr:ell-legendre {level=3}
设$\zeta(z) = \frac1z + \sum_{\omega \ne 0} \left( \frac{1}{z - \omega} + \frac{1}{\omega} + \frac{z}{\omega^2} \right)$，即*魏尔斯特拉斯ζ函数*。（a）证明级数在$\mathbb{C} \setminus \Lambda$上局部一致收敛，并且$\zeta' = -\wp$。（b）证明$\zeta(z + \omega_k) - \zeta(z)$是常数$\eta_k$，对$k = 1, 2$成立。（c）取$\operatorname{Im}(\omega_2/\omega_1) > 0$，将$\zeta$沿如@fig:ell-parallelogram-contour所示的平行四边形积分，并证明勒让德关系$\eta_1 \omega_2 - \eta_2 \omega_1 = 2\pi i$。（d）推得$\wp$不存在椭圆原函数。
:::

::: exercise exr:ell-period-group {level=3}
设 $G$ 是 $\mathbb{C}$ 的一个离散子群。证明 $G$ 等于 $\{ 0 \}$，即一个群 $\mathbb{Z} \omega$ 与 $\omega \ne 0$ 的组合，或是一个晶格。（取模长最小的 $\omega_1 \in G \setminus \{ 0 \}$。若为 $G \not\subseteq \mathbb{R}\omega_1$，则取模长最小的 $\omega_2 \in G \setminus \mathbb{R}\omega_1$，并证明在由 $\omega_1$ 和 $\omega_2$ 张成的平行四边形内，存在一个 $G$ 的点，该点为顶点。）
:::

::: exercise exr:ell-rectangle {level=3}
设$\omega_1 > 0$和$\omega_2 \in i\mathbb{R}$满足$\operatorname{Im} \omega_2 > 0$，且设$R$为顶点为$0$、$\frac{\omega_1}{2}$、$\frac{\omega_1 + \omega_2}{2}$、$\frac{\omega_2}{2}$的开矩形。证明$\wp$将$R$一一映射到下半平面。使用$\wp(\bar z) = \overline{\wp(z)}$、$\wp(-z) = \wp(z)$以及$\wp$的顺序。与@alg:conf-schwarz-christoffel中矩形到半平面的映射进行比较。
:::

::: exercise exr:ell-group-law {level=4 source=mckeanmoll1997}
(a) 证明@eq:ell-group-law在@thm:ell-addition未涵盖的三种情形下也成立：$w \equiv z$时的切线、$w \equiv -z$时的竖直线，以及$w \equiv 0$。(b) 由此推出，弦的作法使$E$构成阿贝尔群。(c) 在$y^2 = 4x^3 - 4x + 4$上取$P = (0, 2)$和$Q = (1, 2)$。用弦作法的公式分别计算$(P + P) + Q$和$P + (P + Q)$，并验证二者相等。
:::

::: exercise exr:ell-lemniscate {level=4 source=abel1827b}
双纽线$(x^2 + y^2)^2 = x^2 - y^2$从原点到距原点$r$的点的弧长为$u = \int_0^r \frac{dt}{\sqrt{1 - t^4}}$。将$[0, \frac{\varpi}{2}]$上的反函数记为$r = \operatorname{sl}(u)$，其中$\varpi$来自@exr:conf-lemniscate。(a) 代入$t = s^{-1/2}$，证明$\operatorname{sl}(u)^2 = 1/\wp(u)$，其中$\wp$满足$g_2 = 4$和$g_3 = 0$。(b) 证明此$\wp$的格为$\mathbb{Z}\varpi + \mathbb{Z} i\varpi$，且$\varpi = \pi / M(\sqrt2, 1)$。(c) 利用@exr:ell-duplication证明$\operatorname{sl}(\frac{\varpi}{4})^2 = \sqrt 2 - 1$。于是，将第一象限的弧平分的点可用直尺和圆规作出。
:::

::: exercise exr:ell-wp-compute {level=2 compute=true}
运行@alg:ell-wp的程序，取$\omega_1 = 1$、$\omega_2 = 0.4 + 1.1i$和$z = 0.3 + 0.2i$，并取$n = 25, 50, 100, 200$。用相同的截断值计算$g_2$和$g_3$，并输出$|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$。它随$n$以多快的速度减小？验证$\wp'$在三个半周期处几乎为零。
:::

::: exercise exr:ell-lean {level=2 lean=true}
在 Mathlib 中，一个格由一个`PeriodPair`类型的`L`给出，而`L.weierstrassP`和`L.derivWeierstrassP`分别是$\wp$和$\wp'$。证明$\wp$是偶数，并如@prop:ell-distinct-roots的证明中那样证明$\wp'(\frac{\omega_1}{2}) = 0$。使用`PeriodPair.weierstrassP_neg`、`PeriodPair.derivWeierstrassP_neg`和`PeriodPair.derivWeierstrassP_add_coe`。
:::

::: lean exr:ell-lean
:::
