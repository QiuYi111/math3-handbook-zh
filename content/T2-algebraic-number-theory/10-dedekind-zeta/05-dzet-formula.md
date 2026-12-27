---
title: 类数公式
---

我们把范数为$m$的理想个数$a_m$放进一个狄利克雷级数。上一节的计数给出了它的极点，这是本卷的里程碑。

## 一个域的齐特函数

::: definition def:dzet-zeta (戴德金ζ函数)
数域$K$的**戴德金ζ函数**是狄利克雷级数
$$ \zeta_K(s) = \sum_{\mathfrak{a}} \frac{1}{(\operatorname{N}\mathfrak{a})^s} = \sum_{m=1}^{\infty} \frac{a_m}{m^s} , $$
其中$\mathfrak{a}$遍历$\mathcal{O}_K$的非零理想，$a_m$是范数为$m$的理想个数。
:::

::: lean def:dzet-zeta
:::

由@thm:dzet-ideal-count，存在常数$C'$使得$a_1 + \dots + a_m = I_K(m) \leq C'm$。所以该级数在$\operatorname{Re} s > 1$时收敛，而且是绝对收敛，因为$a_m \geq 0$。当$K = \mathbb{Q}$时，它就是ζ函数$\zeta(s)$。

::: proposition prop:dzet-euler (欧拉乘积) {lean="none: Mathlib has no Euler product over the prime ideals for the Dedekind zeta function, and the proof is long"}
当$\operatorname{Re} s > 1$时
$$ \zeta_K(s) = \prod_{\mathfrak{p}} \frac{1}{1 - (\operatorname{N}\mathfrak{p})^{-s}} , $$
其中$\mathfrak{p}$遍历$\mathcal{O}_K$的非零素理想。乘积绝对收敛，且$\zeta_K(s) \neq 0$。
:::

@exr:dzet-euler要求证明。至于$\zeta(s)$，这个乘积用一句话说明了：每个理想都以唯一的方式写成素理想的乘积。我们把一个素数$p$之上的所有素理想收集起来。如果它们的剩余次数为$f_1, \dots, f_g$，那么它们合起来给出该因子。
$$ \prod_{i=1}^{g} \frac{1}{1 - p^{-f_is}} . $$ {#eq:dzet-local-factor}
这个函数$\zeta_K$一次就包含了所有素数的数$f_i$。指数$e_i$看不出来，但$g$和$f_i$能看出来。

## 里程碑

::: theorem thm:dzet-class-number-formula (解析类数公式)
设$K$为数域，次数为$n$，签名为$(r_1, r_2)$。函数$\zeta_K$可以延拓为半平面$\operatorname{Re} s > 1 - \frac1n$上的亚纯函数。它在该半平面上唯一的极点位于$s = 1$，是单极点，且
$$ \lim_{s \to 1}\,(s - 1)\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2}h_KR_K}{w_K\sqrt{\lvert d_K\rvert}} . $$ {#eq:dzet-class-number-formula}
这是**解析类数公式**。
:::

::: proof
前$m$个$\zeta_K$的系数之和为$I_K(m)$。由@thm:dzet-ideal-count可知存在一个常数$C$，使得
$$ \lvert I_K(m) - h_K\kappa_Km\rvert \leq C\,m^{1-1/n} \qquad \text{for all } m \geq 1 . $$
这里$0 \leq 1 - \frac1n < 1$。因此对@thm:dzet-tauberian-easy取$c = h_K\kappa_K$和$b = 1 - \frac1n$，条件成立。数$h_K\kappa_K$是正的，它就是@eq:dzet-class-number-formula的右边。
:::

::: lean thm:dzet-class-number-formula
:::

@fig:dzet-parts展示了每个因子的来源。左边由素理想构成。右边包含域的不变量，这些见第1章至第7章。

::: figure fig:dzet-parts {fig=t2-dzet-parts width=0.95}
$\zeta_K$在$s = 1$处的留数所分解出的因子，以及每个因子的含义和它所在的章节。
:::

::: example ex:dzet-residues (五个留数)
1. 对于$K = \mathbb{Q}$，我们有$r_1 = 1$、$r_2 = 0$、$w_K = 2$和$h_K = R_K = d_K = 1$。留数是$2/2 = 1$，本应如此。
2. 对于判别式为$d$的虚二次域，留数是$\dfrac{2\pi h}{w\sqrt{\lvert d\rvert}}$。对于基本单位为$\varepsilon > 1$的实二次域，留数是$\dfrac{4h\log\varepsilon}{2\sqrt d} = \dfrac{2h\log\varepsilon}{\sqrt d}$。
3. 对于$\mathbb{Q}(\sqrt5)$，我们有$\varepsilon = (1 + \sqrt5)/2$和$h = 1$。留数是$2\log\varepsilon/\sqrt5 = 0.4304\ldots$（@fig:dzet-pole）。
4. 对于$\mathbb{Q}(\sqrt{-23})$，我们有$h = 3$，留数是$3\pi/\sqrt{23} = 1.965\ldots$。
5. 对于$\mathbb{Q}(\sqrt[3]7)$，我们有$h = 3$（@ex:fcls-cbrt-7）、$R_K = 2.441\ldots$（@ex:unth-pure-cubics）和$d_K = -1323$。留数是$2\pi \cdot 3 \cdot 2.441\ldots/\sqrt{1323} = 1.265\ldots$。对于$\mathbb{Q}(\sqrt[3]2)$，留数是$0.8146\ldots$。
:::

::: figure fig:dzet-pole {fig=t2-dzet-pole width=0.8}
$K = \mathbb{Q}(\sqrt5)$的函数$\zeta_K(s)$在实数$s > 1$上的图像，以及曲线$0.4304/(s - 1)$（虚线）。当$s$接近$1$时，两者的差保持有界。
:::

## 公式能做什么

该公式把类数和调节子联系在一起。乘积$h_KR_K$是无需理想类和单位的极限：
$$ h_KR_K = \frac{w_K\sqrt{\lvert d_K\rvert}}{2^{r_1}(2\pi)^{r_2}}\,\lim_{X \to \infty}\frac{I_K(X)}{X} . $$ {#eq:dzet-hr}
这由@thm:dzet-ideal-count得出。如果我们知道$K$的单位，那么可以从素数的分解得到$h_K$。

::: example ex:dzet-cbrt7-class (类数来自$\mathbb{Q}(\sqrt[3]7)$的计数)
假设我们知道$R_K = 2.441\ldots$，但不知道$h_K$。由筛法可得$I_K(10^5) = 126490$，其中$K = \mathbb{Q}(\sqrt[3]7)$。因此留数约为$1.2649$，再由@eq:dzet-hr得$h_K \approx \frac{\sqrt{1323}}{2\pi R_K} \cdot 1.2649 = 2.9997$。类数是整数，所以应为$3$，这与第6章一致。在得到$X = 10^5$处误差的界之前，这个计算还不算证明。我们证明中的误差界远远不够。
:::

::: pitfall pit:dzet-one-number (一个方程，两个未知数)
留数给出的是乘积$h_KR_K$，而不是两个因子。对于虚二次域，$R_K = 1$，公式可求出$h_K$。对于实二次域，同样的乘积可能来自大的类数和小的单位，也可能来自类数$1$和大单位。要把两者分开，我们需要第7章中的单位，或者至少是$R_K$的一个倍数。
:::

它在另一方面也有用。无论是什么域，留数都是正的。下一节将由此得出：在每一条可能包含素数的等差数列中，都有无穷多个素数。

::: check chk:dzet-formula
1. 计算$\zeta_K$在$K = \mathbb{Q}(i)$和$K = \mathbb{Q}(\sqrt2)$处的留数。
2. 写出$K = \mathbb{Q}(i)$和$p = 2, 3, 5$的因式@eq:dzet-local-factor。
3. 设$K$为满足$a^3 + a^2 - 2a - 1 = 0$的域。这里$d_K = 49$、$R_K = 0.525\ldots$和$h_K = 1$。求留数。为什么它不含$\pi$？
:::
