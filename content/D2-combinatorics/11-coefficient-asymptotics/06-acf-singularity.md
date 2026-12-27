---
title: 奇点分析
---

## 标准尺度 {#sec:acf-singularity-link link=N1}

本节把本章与N1的二项级数和伽马函数联系起来。卡塔兰级数在它的主奇点$1/4$处有一个平方根，没有极点。它的系数带有因子$n^{-3/2}$，而$m$阶极点给出$n^{m-1}$。这两种情形属于同一族：幂函数$(1 - z)^{-\alpha}$。由N1的二项级数（@thm:binomial-series），对$\lvert z \rvert < 1$，
$$ (1 - z)^{-\alpha} = \sum_{n \ge 0} \binom{n + \alpha - 1}{n} z^n , \qquad \binom{n + \alpha - 1}{n} = \frac{\alpha (\alpha + 1) \cdots (\alpha + n - 1)}{n!} . $$ {#eq:acf-scale-coefficients}

::: theorem thm:acf-standard-scale (标准尺度)
设$\alpha$是除$0, -1, -2, \dots$以外的实数。那么
$$ [z^n] \, (1 - z)^{-\alpha} \sim \frac{n^{\alpha - 1}}{\Gamma(\alpha)} . $$ {#eq:acf-standard-scale}
当$\alpha = 0, -1, -2, \dots$时，该函数是多项式，当$n > -\alpha$时它的系数为0。
:::

::: proof
我们只对整数和奇整数的一半证明该定理；本章用到的是这些情形。设$c_n(\alpha)$为系数。由@eq:acf-scale-coefficients，
$$ \frac{c_n(\alpha + 1)}{c_n(\alpha)} = \frac{\alpha + n}{\alpha} \sim \frac{n}{\alpha} . $$
由于$\Gamma(\alpha + 1) = \alpha \Gamma(\alpha)$，若定理对$\alpha$成立，则它对$\alpha + 1$成立；反过来，当$\alpha \ne 0$时也成立。当$\alpha = 1$时，系数都是1，且$\Gamma(1) = 1$。所以定理对$\alpha = 1, 2, 3, \dots$成立。当$\alpha = \tfrac12$时，系数是$\binom{2n}{n}/4^n$，由斯特林公式（@thm:stirling）得
$$ \binom{2n}{n} = \frac{(2n)!}{(n!)^2} \sim \frac{\sqrt{4\pi n} \, (2n/e)^{2n}}{2\pi n \, (n/e)^{2n}} = \frac{4^n}{\sqrt{\pi n}} . $$
所以$c_n(\tfrac12) \sim n^{-1/2}/\sqrt\pi$，而$\Gamma(\tfrac12) = \sqrt\pi$由N1得到。向上、向下各移动1，可以得到所有$\alpha = \tfrac12 + k$，其中$k$为整数。一般情形用到伽马函数的性质$\Gamma(n + \alpha)/\Gamma(n + 1) \sim n^{\alpha - 1}$，其中$c_n(\alpha) = \Gamma(n + \alpha)/\bigl(\Gamma(\alpha) \, \Gamma(n + 1)\bigr)$。
:::

::: lean thm:acf-standard-scale
:::

最常用的情形是$\alpha = -\tfrac12$。这里$\Gamma(-\tfrac12) = \Gamma(\tfrac12)/(-\tfrac12) = -2\sqrt\pi$，所以
$$ [z^n] \sqrt{1 - z} \sim -\frac{1}{2\sqrt\pi \, n^{3/2}} . $$ {#eq:acf-sqrt}
@fig:acf-scale画出了这一尺度。若在$n$和系数都用对数刻度，则每个$\alpha$对应一条斜率为$\alpha - 1$的直线。奇点在$\rho$处而非1处时，系数会乘以$\rho^{-n}$，因为$[z^n] f(z/\rho) = \rho^{-n} [z^n] f(z)$。

::: figure fig:acf-scale {fig=d2-acf-scale width=0.9}
$(1 - z)^{-\alpha}$的系数绝对值，当$\alpha = -\tfrac12, \tfrac12, 1, 2, 3$取$n$从1到1000时，在对数尺度上的图像。每组系数都接近一条斜率为$\alpha - 1$的直线，虚线为$n^{\alpha - 1}/\lvert \Gamma(\alpha) \rvert$。$\alpha = -\tfrac12$的系数为负，且按$n^{-3/2}$衰减。
:::

::: proposition prop:acf-catalan (卡塔兰数)
$C_n \sim 4^n / \bigl(\sqrt\pi \, n^{3/2}\bigr)$.
:::

::: proof
由D1，$C(z) = \bigl(1 - \sqrt{1 - 4z}\bigr)/(2z)$，所以$C_n = -\tfrac12 [z^{n+1}] \sqrt{1 - 4z}$。由@eq:acf-sqrt，其中把$z$换成$4z$，于是
$$ C_n \sim \frac12 \cdot \frac{4^{n+1}}{2\sqrt\pi \, (n + 1)^{3/2}} \sim \frac{4^n}{\sqrt\pi \, n^{3/2}} . $$
:::

::: lean prop:acf-catalan
:::

$C_n$与公式的比值，在$n = 5$时为$0.81$，在$n = 10$时为$0.90$，在$n = 100$时为$0.99$，如@fig:acf-catalan所示。它趋近于1，趋近方式为$1 - \frac{9}{8n}$，所以误差是相对的$O(1/n)$，与二项式系数的情况相同。

## 转移

卡塔兰函数是一个精确的平方根。莫茨金函数则不是：$\sqrt{1 - 2z - 3z^2} = \sqrt{1 + z} \sqrt{1 - 3z}$，其中因子$\sqrt{1 + z}$在$z = 1/3$附近解析，但不是常数。在奇点附近，这类函数有展开式
$$ A(z) = c_0 + c_1 (1 - z/\rho)^{1/2} + c_2 (1 - z/\rho) + c_3 (1 - z/\rho)^{3/2} + \cdots , $$
且每一项的系数都来自@thm:acf-standard-scale。整数次幂项是多项式，对大的$n$没有贡献。使这种逐项分析成立的是P. Flajolet和A. Odlyzko的**传递定理**[@flajoletodlyzko1990]。它要求$A$在一个比圆盘稍大的区域上解析，这个区域是一个[Delta域]{.idx}：圆盘$\lvert z \rvert < R$，其中$R > \rho$，并去掉从$\rho$沿实轴向外延伸的细楔形。在这样的区域上，平方根有单值。

::: theorem thm:acf-transfer (平方根的传递) {lean="none: Delta domains and Hankel contours, long"}
设$A$在$\rho > 0$处的Delta域上解析，并假设当$z \to \rho$在此域中时，
$$ A(z) = c_0 + c_1 \sqrt{1 - z/\rho} + O(1 - z/\rho) . $$
则
$$ [z^n] A(z) = -\frac{c_1}{2\sqrt\pi} \, \rho^{-n} n^{-3/2} \bigl(1 + O(n^{-1/2})\bigr) . $$ {#eq:acf-transfer}
如果$O$项能进一步展开为$\sqrt{1 - z/\rho}$的幂级数，则误差为$O(1/n)$。
:::

这里先给出定理，不作证明。它是弗拉若莱和奥德利兹科定理在$\alpha = -\tfrac12$时的特例。把函数在$\rho$附近按$(1 - z/\rho)$的幂展开，展开式的每一项都能转换成系数渐近展开式中的一项。证明要沿着 Δ 区域边界附近的路径积分，属于复分析（N5）的内容。这种方法叫**奇点分析**。先找出起主导作用的奇点，在每个奇点附近展开函数，再用@thm:acf-standard-scale逐项读出系数。

::: example ex:acf-motzkin (Motzkin 数列)
由@eq:smb-motzkin，$M(z) = \bigl(1 - z - \sqrt{1 + z} \sqrt{1 - 3z}\bigr)/(2z^2)$。奇点是$1/3$和$-1$，因此$\rho = 1/3$，增长率为3。在$1/3$附近，$\sqrt{1 + z} \to 2/\sqrt3$且$1/(2z^2) \to 9/2$，所以
$$ M(z) = c_0 - 3\sqrt3 \, \sqrt{1 - 3z} + O(1 - 3z) , $$
并且@thm:acf-transfer给出$M_n \sim \dfrac{3\sqrt3}{2\sqrt\pi} \, 3^n n^{-3/2}$。$M_n$与这一形式的比值在$n = 10$处为$0.80$，在$n = 100$处为$0.98$。
:::

同样的步骤可得@eq:smb-schroeder的施罗德数，其中$\rho = 3 - 2\sqrt2$，增长率为$3 + 2\sqrt2 \approx 5.83$，见@exr:acf-schroeder。@fig:acf-catalan把这三个数列与其渐近形式作了比较。

::: figure fig:acf-catalan {fig=d2-acf-catalan width=0.9}
每项计数与其渐近形式$C \rho^{-n} n^{-3/2}$的比值，对卡塔兰数、莫茨金数、施罗德数和$n$取到200，在对数尺度的$n$上画出。三条曲线用不同颜色标出，都从下方趋近于1，误差量级为$1/n$。卡塔兰数和施罗德数的曲线几乎重合。
:::

第七章的无标号根树没有闭式解。它们的级数$H(z)$满足$H = z \exp\bigl(H(z) + \sum_{k \ge 2} H(z^k)/k\bigr)$；由@eq:smb-rooted-trees可知，含$k \ge 2$的项在更大的圆盘上解析。奇点来自方程$H = z e^{H} \cdot E(z)$的解：在$\rho$处隐函数定理失效，该点有平方根奇点。G. 波利亚在1937年证明了$h_n \sim C \rho^{-n} n^{-3/2}$[@polya1937]，R. 奥特在1948年求出了常数[@otter1948]：
$$ \frac1\rho \approx 2.955765 , \qquad C \approx 0.439924 . $$
$h_n$与这一形式的比值，在$n = 10$时为$1.015$，在$n = 100$时为$1.001$。第12章用拉格朗日反演研究这类方程。

::: check chk:acf-singularity-link
1. 求$(1 - 4z)^{-1/2}$中$\binom{2n}{n}$及$[z^n](1 - z)^{-3/2}$的渐近形式。
2. 求$\sqrt{1 - 2z}/(1 - z)$的系数的渐近形式。哪个奇点占主导地位？
3. 证明$\Gamma(-\tfrac12) = -2\sqrt\pi$，并求$[z^n](1 - z)^{3/2}$的渐近表达式。
:::
