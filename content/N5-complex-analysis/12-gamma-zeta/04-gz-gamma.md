---
title: 伽马函数
---

N1 用欧拉积分（@def:gamma-function）为实数$x > 0$定义了伽马函数，并证明了$\Gamma(n + 1) = n!$（@prop:gamma-factorial）。本节引入复数自变量，将$\Gamma$延拓至整个复平面，除了整数$n \le 0$。

## 复数参数的欧拉积分

对于$t > 0$和$z \in \mathbb{C}$设$t^{z - 1} = e^{(z - 1) \ln t}$。则$|t^{z - 1}| = t^{x - 1}$满足$x = \operatorname{Re} z$。因此对于$\operatorname{Re} z > 0$的反常积分
$$ \Gamma(z) = \int_0^\infty t^{z - 1} e^{-t} \, dt $$ {#eq:gz-euler-integral}
绝对收敛，并且在实轴上与@def:gamma-function一致。

::: proposition prop:gz-gamma-holomorphic (欧拉积分是全纯的)
@eq:gz-euler-integral的函数$\Gamma$在半平面$\operatorname{Re} z > 0$上全纯。它在那里满足$\Gamma(z + 1) = z \Gamma(z)$，并且$\Gamma(\bar z) = \overline{\Gamma(z)}$。
:::

::: proof
设 $\Gamma_n(z) = \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt$。被积函数在 $(t, z)$上连续，在 $z$上全纯，因此 $\Gamma_n$是整函数，由 @prop:cif-integral-holomorphic可知。固定 $0 < a < b$。在条带 $a \le \operatorname{Re} z \le b$上，
$$ |\Gamma(z) - \Gamma_n(z)| \le \int_0^{1/n} t^{a - 1} \, dt + \int_n^\infty t^{b - 1} e^{-t} \, dt , $$
且两个积分都趋于 $0$。因此 $\Gamma_n \to \Gamma$在每条这样的带域上一致成立，且 $\Gamma$由 @thm:cif-weierstrass可知是全纯的。对 $[\frac1n, n]$进行分部积分得
$$ \int_{1/n}^{n} t^{z} e^{-t} \, dt = \Big[ -t^{z} e^{-t} \Big]_{1/n}^{n} + z \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt , $$
边界项在$\operatorname{Re} z > 0$处趋于$0$。这是$\Gamma(z + 1) = z \Gamma(z)$。$t^{z - 1}$的共轭是$t^{\bar z - 1}$，因为$\ln t$是实数，从而得到最后一个恒等式。
:::

::: lean prop:gz-gamma-holomorphic
:::

值$\Gamma(\frac12)$来自高斯积分（@thm:gaussian-integral）。代换$t = u^2$得到
$$ \Gamma\big( \tfrac12 \big) = \int_0^\infty t^{-1/2} e^{-t} \, dt = 2 \int_0^\infty e^{-u^2} \, du = \sqrt\pi . $$ {#eq:gz-gamma-half}

## 续篇

::: theorem thm:gz-gamma-continuation (伽马函数的延拓)
函数$\Gamma$可唯一延拓为在$\mathbb{C} \setminus \{0, -1, -2, \dots\}$上的全纯函数。该延拓满足$\Gamma(z + 1) = z \Gamma(z)$，对其中所有$z$及每个整数$n \ge 0$成立。
$$ \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n)} , \qquad \operatorname{Re} z > -n - 1 . $$ {#eq:gz-gamma-shift}
:::

::: proof
对每个$n \ge 0$，当去掉点$0, -1, \dots, -n$后，式@eq:gz-gamma-shift的右边在半平面$\operatorname{Re} z > -n - 1$上是全纯的。由$\Gamma(z + 1) = z \Gamma(z)$，连续应用$n + 1$次后，它在$\operatorname{Re} z > 0$上等于$\Gamma$。由于恒等定理，式$n$与$n + 1$在公共定义域上一致，因为该定义域连通且包含右半平面。因此，它们共同定义了$\mathbb{C} \setminus \{0, -1, -2, \dots\}$上的一个全纯函数。恒等式$\Gamma(z + 1) = z \Gamma(z)$在右半平面上成立，所以它在整个连通定义域上也成立。任何其他解析延拓都由恒等定理与这个函数一致。
:::

::: lean thm:gz-gamma-continuation
:::

该定理利用函数方程，越过半平面的边界。积分本身在$\operatorname{Re} z \le 0$时发散，因此在那里给不出信息，但函数方程可以。

::: proposition prop:gz-gamma-residues (伽马函数的极点)
每一个点$-n$，其中$n \ge 0$为整数，都是$\Gamma$的单极点，其中
$$ \operatorname{Res}(\Gamma, -n) = \frac{(-1)^n}{n!} . $$
所以$\Gamma$是$\mathbb{C}$上的亚纯函数。
:::

::: proof
由@eq:gz-gamma-shift，在$-n$附近有$(z + n) \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n - 1)}$。右边在$-n$处全纯，取值为$\frac{\Gamma(1)}{(-n)(-n + 1) \cdots (-1)} = \frac{(-1)^n}{n!}$。它不是$0$，所以该极点是一阶极点，留数由@prop:res-simple-pole得出。
:::

::: lean prop:gz-gamma-residues
:::

## 伽马函数的图像

@fig:gz-gamma-real展示了$\Gamma$在实数轴上的情况。在两个极点之间符号保持不变，且从一个区间到下一个区间符号交替，如@eq:gz-gamma-shift所示。转折值随着$x \to -\infty$而变得很小。

::: figure fig:gz-gamma-real {fig=n5-gz-gamma-real width=0.52}
伽马函数在实数轴上的图像，极点位于$0, -1, -2, -3, -4$（虚线表示）。两个极点之间，图像有一个转折点：$(-0.504, -3.545)$、$(-1.573, 2.302)$、$(-2.611, -0.888)$和$(-3.635, 0.245)$。在正半轴上，最小值在$(1.462, 0.886)$处。
:::

在复平面上，$|\Gamma|$在极点附近很大，远离实轴时很小。由@eq:gz-euler-integral，当$x > 0$时有$|\Gamma(x + iy)| \le \Gamma(x)$。@fig:gz-gamma-modulus展示了$|\Gamma|$的等值线。

::: figure fig:gz-gamma-modulus {fig=n5-gz-gamma-modulus width=0.6}
等高线 $|\Gamma(z)| = c$ 对应 $c = \frac12, 1, 2, 4$ 在矩形 $-4.5 \le \operatorname{Re} z \le 3.5$、$|\operatorname{Im} z| \le 2$ 上。曲线 $|\Gamma| = 1$（带重音）经过 $1$ 和 $2$。空心点是极点 $0, -1, -2, -3, -4$，大等高线用小环包围。
:::

::: check chk:gz-gamma
1. 由@eq:gz-gamma-half计算$\Gamma(-\frac12)$和$\Gamma(-\frac32)$。
2. 求$\Gamma$在$-3$处的留数。
3. 证明 $\Gamma(x) > 0$ 对于 $x > 0$，并求 $\Gamma$ 在 $(-3, -2)$ 上的符号。
:::
