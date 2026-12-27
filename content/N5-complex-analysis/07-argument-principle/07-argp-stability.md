---
title: 稳定性
---

线性微分方程 $y''' + a y'' + b y' + c y = 0$ 的解为 $e^{\lambda t}$，其中 $\lambda$ 是 $p(z) = z^3 + a z^2 + b z + c$ 的每一个根。当所有根的实部均为负时，其所有解在 $t \to \infty$ 下趋于 $0$。工程师称这样的多项式是稳定的。论证原理可根据 $p$ 在虚轴上的取值判断稳定性，而无需计算根。

## 沿虚轴的幅角变化

::: proposition prop:argp-imaginary-axis (沿虚轴的辐角) {lean="none: needs a continuous argument along the axis and a sum over the zeros; the proof is long"}
设$p$为一个次数为$n$的多项式，其在虚轴上无零点，有$L$个零点位于左半平面，有$R$个零点位于右半平面（按重数计）。当$y$从$-\infty$变化到$\infty$时，$p(iy)$的一个连续幅角增加$\pi (L - R)$。
:::

::: proof
$p(z) = c \prod_j (z - z_j)$. 乘积的辐角等于各因子辐角之和，因此只需考虑一个因子$iy - z_j$与$z_j = x_j + i y_j$。其实部为$-x_j$，符号固定。若$x_j < 0$，点$iy - z_j$沿垂直线$\operatorname{Re} = -x_j > 0$向上移动，方向从$-i$到$i$，辐角增加$\pi$。若$x_j > 0$，该直线位于$0$左侧，辐角减少$\pi$。
:::

该命题是关于半圆盘 $\{ |z| < \rho, \operatorname{Re} z < 0 \}$ 的辐角原理在极限 $\rho \to \infty$ 下的陈述：在大半圆上，$p$ 的辐角变化约为 $n\pi$。因此，当 $p(iy)$ 的辐角增加 $n \pi$（最大可能值）时，一个次数为 $n$ 的多项式是稳定的。此时，虚轴的像必须以最快的速度逆时针绕 $0$ 旋转。

::: example ex:argp-two-cubics (一个稳定的立方体和一个不稳定的立方体)
三次多项式$p(z) = z^3 + 2z^2 + 2z + 1 = (z + 1)(z^2 + z + 1)$的零点为$-1$和$(-1 \pm i\sqrt 3)/2$，全在左半平面。在虚轴上，$p(iy) = (1 - 2y^2) + i (2y - y^3)$。三次多项式$q(z) = z^3 + z^2 + z + 2$有一个零点在$-1.35$附近，另两个零点的实部为$0.18$。在虚轴上，$q(iy) = (2 - y^2) + i (y - y^3)$。@fig:argp-nyquist画出了这两条像曲线。$p(iy)$的辐角变化为$3\pi$，$q(iy)$的辐角变化为$\pi (1 - 2) = -\pi$。
:::

::: figure fig:argp-nyquist {fig=n5-argp-nyquist width=1}
(a) 曲线$p(iy)$，$-1.6 \le y \le 1.6$为稳定三次多项式$p(z) = z^3 + 2z^2 + 2z + 1$对应的曲线。它逆时针经过$0$。(b) 曲线$q(iy)$对应$q(z) = z^3 + z^2 + z + 2$，它在右半平面有两个零点。它顺时针经过$0$。
:::

对于稳定三次多项式，实部$1 - 2y^2$和虚部$2y - y^3$的零点沿轴交替出现：$y = 0$、$y^2 = 1/2$、$y^2 = 2$。曲线每次穿过坐标轴时，都按逆时针方向进入下一个象限。对于$q$，实部零点$y^2 = 2$和虚部零点$y^2 = 1$的顺序不对。对于实系数三次多项式$z^3 + a z^2 + b z + c$，实部$c - a y^2$在$y^2 = c/a$处为零，虚部$by - y^3$在$y = 0$和$y^2 = b$处为零。正确的顺序要求$0 < c/a < b$，由此得到经典法则：三次多项式稳定当且仅当$a$、$b$和$c$都为正，且$ab > c$。

## 劳斯–赫尔维茨准则

对于实系数多项式$p(z) = a_0 z^n + a_1 z^{n - 1} + \dots + a_n$，若$a_0 > 0$成立，则赫尔维茨矩阵是$n \times n$矩阵$H$，其元素为$h_{ij} = a_{2j - i}$，其中当$k < 0$或$k > n$时，令$a_k = 0$。当$n = 3$时，
$$ H = \begin{pmatrix} a_1 & a_3 & 0 \\ a_0 & a_2 & 0 \\ 0 & a_1 & a_3 \end{pmatrix} . $$

::: theorem thm:argp-routh-hurwitz (鲁斯–赫尔维茨准则的陈述) {lean="none: the criterion of Routh and Hurwitz is not in Mathlib; the book gives no proof"}
实系数多项式$p(z) = a_0 z^n + \dots + a_n$满足$a_0 > 0$时，其零点全部位于左半平面，当且仅当它的赫尔维茨矩阵的所有顺序主子式$\Delta_1, \dots, \Delta_n$都为正。
:::

对于三次多项式，$\Delta_1 = a_1$，$\Delta_2 = a_1 a_2 - a_0 a_3$，$\Delta_3 = a_3 \Delta_2$。当$a_0 = 1$时，三个条件变为$a_1 > 0$、$a_1 a_2 > a_3$和$a_3 > 0$，即上述法则。对于@ex:argp-two-cubics中的$p$，$\Delta = (2, 3, 3)$；对于$q$，$\Delta_2 = 1 - 2 < 0$。证明利用斯图姆序列，通过计算$p(iy)$经过其实部和虚部零点时的辐角变化来进行。注释部分介绍了这段历史。

## 奈奎斯特准则

在反馈回路中，一个增益为$G(s)$的放大器，其输出被反馈至输入端。当$1 + G$在闭合右半平面无零点时，回路是稳定的。大半圆盘上的辐角原理将这一条件简化为一个图像。

::: theorem thm:argp-nyquist (奈奎斯特准则，表述如下：) {lean="none: the criterion of Nyquist is not in Mathlib; the book gives no proof"}
设$G$是有理函数，在$\operatorname{Re} s \ge 0$中无极点，且在$\infty$处有有限极限，且该极限不等于$-1$。那么，$1 + G$在$\operatorname{Re} s \ge 0$中无零点，当且仅当闭曲线$G(iy)$（$-\infty \le y \le \infty$）不经过$-1$，且不绕$-1$卷绕。
:::

曲线$G(iy)$是开环的频率响应，工程师不需要$G$的公式就能测量它。

::: check chk:argp-stability
1. $z^3 + 3z^2 + 3z + 1$稳定吗？$z^3 + z^2 + 2z + 3$稳定吗？
2. 使用@prop:argp-imaginary-axis证明：当$b$和$c$为实数时，$z^2 + bz + c$稳定当且仅当$b > 0$和$c > 0$。
3. 当实数$k$取何值时，$z^3 + 2z^2 + 3z + k$稳定？
:::
