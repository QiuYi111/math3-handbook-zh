---
title: 有理函数与亚纯函数
---

增长速率是@eq:acf-shape的第一部分。对于有理函数，D1中的部分分式给出完整公式。同样的思路也适用于最近奇点是分母零点的函数。

::: definition def:acf-dominant-singularity (主要奇点)
设$A(z) = \sum a_n z^n$的收敛半径为$R$，且$0 < R < \infty$。$A$的**主导奇点**是一个点$\zeta$，满足$\lvert \zeta \rvert = R$，并且$A$不能延拓为$\zeta$周围任何圆盘上的解析函数。
:::

::: lean def:acf-dominant-singularity
:::

对于一个最简形式的有理函数$P/Q$，其奇点是$Q$的根，这些根是$A$的极点，其中主导奇点是绝对值最小的根。对于系数非负的级数，$R$本身是主导奇点，依据@thm:acf-pringsheim。

## 有理函数

::: theorem thm:acf-rational-asymptotics (有理函数) {lean="none: needs partial fractions over `ℂ`"}
设$A(x) = P(x)/Q(x)$，其中$P$，且$Q$无公共根，且$Q(0) \ne 0$。设$\rho$为$Q$的绝对值最小的根，重数为$m$，并假设$Q$中其他绝对值为$\lvert \rho \rvert$的根的重数小于$m$。写出$Q(x) = (1 - x/\rho)^m Q_1(x)$。然后
$$ a_n = \frac{P(\rho)}{Q_1(\rho) \, (m - 1)!} \, n^{m-1} \rho^{-n} \bigl( 1 + O(1/n) \bigr) . $$ {#eq:acf-rational}
对于单根，$m = 1$，其中常数为$P(\rho)/Q_1(\rho) = -P(\rho)/\bigl(\rho \, Q'(\rho)\bigr)$。
:::

::: proof
通过部分分式（@rem:gf-partial-fractions），
$$ A(x) = E(x) + \sum_{\zeta} \sum_{k=1}^{m_\zeta} \frac{c_{\zeta, k}}{(1 - x/\zeta)^k} , $$
其中$E$是多项式，$\zeta$取遍$Q$的所有根$m_\zeta$（按重数重复）。由@eq:gf-negative-powers，$(1 - x/\zeta)^{-k}$中$x^n$的系数为$\binom{n + k - 1}{k - 1} \zeta^{-n}$。这是关于$n$的$k - 1$次多项式，首项系数为$1/(k - 1)!$，再乘以$\zeta^{-n}$。所以，含$\zeta = \rho$和$k = m$的项为$c_{\rho, m} \, n^{m-1} \rho^{-n} / (m - 1)! \cdot (1 + O(1/n))$。其余各项都不超过$O(n^{m-2} \lvert \rho \rvert^{-n})$：要么它在$n$中的次数更小，要么它的根$\zeta$满足$\lvert \zeta \rvert > \lvert \rho \rvert$，此时$\lvert \zeta \rvert^{-n} n^{k} = O(\lvert \rho \rvert^{-n} / n)$。求$c_{\rho, m}$时，把部分分式乘以$(1 - x/\rho)^m$，再令$x \to \rho$。除$c_{\rho, m}$外，其余各项都趋于0；左边趋于$(1 - x/\rho)^m A(x) = P(x)/Q_1(x) \to P(\rho)/Q_1(\rho)$。当$m = 1$时，$Q = (1 - x/\rho) Q_1$在$\rho$处的导数为$Q'(\rho) = -Q_1(\rho)/\rho$。
:::

@fig:acf-poles显示了三个分母的根。第一个是$x/(1 - x - x^2)$，它的根是$1/\varphi \approx 0.618$和$-\varphi$。取$\rho = 1/\varphi$，则$P(\rho) = \rho$，$Q'(\rho) = -1 - 2\rho = -\sqrt5$，所以常数为$1/\sqrt5$，从而$F_n = \varphi^n/\sqrt5 + O(\varphi^{-n})$。误差非常小，所以对所有$n \ge 0$，$F_n$都是最接近$\varphi^n / \sqrt5$的整数。

::: figure fig:acf-poles {fig=d2-acf-poles width=1.0}
图中共有三个分母的根，均画在复平面上，单位圆用虚线表示。彩色圆圈标出决定增长的根。左图：$1 - x - x^2$，有一个主导根在$1/\varphi$。中图：$(1 - x)(1 - x^2)(1 - x^3)$，所有根都在单位圆上；1处的三重根靠重数胜出。右图：$1 - 4x^2 + x^4$，有两个主导根$\pm 0.518$，且当$n$为奇数时，系数为0。
:::

中图对应把$n$分成 1、2、3 的部分的拆分数，其生成函数为$1/\bigl((1 - x)(1 - x^2)(1 - x^3)\bigr)$。它的所有极点都在单位圆上：$1$（3重），$-1$（2重），以及1的两个立方根$e^{\pm 2\pi i/3}$。根1的重数最大，所以它胜出。这里$Q_1(x) = (1 + x)(1 + x + x^2)$满足$Q_1(1) = 6$，由@eq:acf-rational得$n^2/12$。精确的计数就是最接近$(n + 3)^2/12$的整数；@eq:acf-rational中的因子$1 + O(1/n)$不能省略。

右图的分母是关于$x^2$的多项式。它是@eq:tfm-domino-3n中$3 \times n$条带的骨牌铺法数的分母。它的两个主导根$\pm\rho$重数相同，所以不能直接用该定理。当$n$为奇数时，两项$c \rho^{-n}$和$c' (-\rho)^{-n}$相互抵消；当$n$为偶数时，它们相加。一般地，多个主导奇点会带来周期性的因子。合适的办法是写成$A(x) = B(x^2)$，或者把所有主导奇点的贡献加起来。

## 亚纯函数

一个函数在圆盘上是[亚纯]{.idx}的，如果它除了某些孤立点外都在该圆盘上解析；这些孤立点都能写成$f(z)/(z - \zeta)^m$的形式，其中$f$解析，且$f(\zeta) \ne 0$。这样的点称为$m$阶极点。解析函数的商是亚纯函数，极点在分母的零点处。下一个定理处理一个单极点，证明用到半径一节的 Link 部分陈述的两个结论。

::: theorem thm:acf-meromorphic (一个单极点) {lean="none: needs Cauchy estimates for the remainder; long"}
设$A(z)$在圆盘$\lvert z \rvert < R'$上解析，但在点$\rho$（其中有$0 < \lvert \rho \rvert < R'$）处例外，并设当$z \to \rho$时，$(1 - z/\rho) A(z)$趋于一个数$c \ne 0$。那么，对于每个满足$\lvert \rho \rvert < r < R'$的$r$，有
$$ a_n = c \, \rho^{-n} + O(r^{-n}) . $$ {#eq:acf-meromorphic}
:::

::: proof
函数$B(z) = A(z) - c/(1 - z/\rho)$在圆盘$\lvert z \rvert < R'$上解析，可能仅在$\rho$处例外。$\rho$附近，它等于$\bigl((1 - z/\rho) A(z) - c\bigr) / (1 - z/\rho)$，且分子解析，在$\rho$处为零。由事实2，分子在$\rho$附近是$z - \rho$的幂级数，没有常数项。因此商也是$z - \rho$的幂级数，且$B$可延拓为$\rho$处的解析函数。由“链接”节关于半径的事实2，$B$的级数收敛半径至少为$R'$。所以由@thm:acf-growth-radius，其系数的增长率至多为$1/R'$，且对每个$r < R'$，它们都是$O(r^{-n})$。$c/(1 - z/\rho)$的系数为$c \rho^{-n}$。
:::

误差项比主项小得多，呈指数级。$R'$由下一个极点确定，误差的大小也由它确定。该定理可推广到路径上有多个极点的情况：每个阶数为$m$的极点会增加一个形如@eq:acf-rational的项，误差则来自下一个奇点。

::: proposition prop:acf-surjections (有序集划分) {lean="none: rests on thm:acf-meromorphic"}
$[n]$的有序集划分的个数$a_n$满足
$$ \frac{a_n}{n!} = \frac{1}{2 (\log 2)^{n+1}} + O(r^{-n}) $$
对每个$r < \lvert \log 2 + 2\pi i \rvert \approx 6.3213$成立。所以$a_n \sim n! / \bigl( 2 (\log 2)^{n+1} \bigr)$。
:::

::: proof
由@eq:lbl-fubini，$\sum a_n z^n / n! = 1/(2 - e^z)$。函数$e^z$处处解析，所以$A$除$e^z = 2$处外都解析，即$z_k = \log 2 + 2 \pi i k$处不解析，其中$k$为整数。最近的是$z_0 = \log 2 \approx 0.6931$，接下来是$z_{\pm 1}$，距离为$R' = \sqrt{(\log 2)^2 + 4\pi^2} \approx 6.3213$。在$\log 2$附近，$2 - e^z = 2 - 2 e^{z - \log 2} = -2(z - \log 2) + O\bigl((z - \log 2)^2\bigr)$，所以
$$ (1 - z/\log 2) A(z) = \frac{-(z - \log 2)/\log 2}{2 - e^z} \to \frac{1}{2 \log 2} . $$
@thm:acf-meromorphic与$c = 1/(2 \log 2)$结合得到公式。
:::

@fig:acf-surjections说明了这个公式有多精确。每走一步，相对误差约缩小为原来的$\log 2 / 6.32 \approx 0.11$，这与后续极点的预测一致。在$n = 10$时，公式与真值相差$5 \cdot 10^{-11}$；将其四舍五入，对所有$n \le 16$都恰好得到精确的$a_n$。

::: figure fig:acf-surjections {fig=d2-acf-surjections width=0.9}
$n!/\bigl(2 (\log 2)^{n+1}\bigr)$作为$[n]$的有序集划分数近似值，其相对误差（对数尺度），$n$从1取到20。数据点落在一条斜率约为$\log_{10} 0.1097 \approx -0.96$的彩色直线上，这是$\log 2 \pm 2 \pi i$这对极点所预测的。误差的符号呈周期约为$4.3$的$+, +, -, -$模式，因为这两个复极点绕着圆周转。
:::

::: proposition prop:acf-derangements (错位排列) {lean="none: this library has only the limit, not the error term and the nearest integer"}
$[n]$的错排数$D_n$对每个$r > 1$都满足$D_n / n! = e^{-1} + O(r^{-n})$，且对$n \ge 1$，$D_n$是$n!/e$的最近整数。
:::

::: proof
由@cor:lbl-derangements-egf，$\sum D_n z^n/n! = e^{-z}/(1 - z)$。此函数在$z = 1$处不解析，其中$(1 - z) A(z) \to e^{-1}$。@thm:acf-meromorphic对每个$R' > 1$成立。对于第二个结论，$D_n/n! = \sum_{k=0}^{n} (-1)^k / k!$，因此$\lvert D_n - n!/e \rvert = n! \, \bigl\lvert \sum_{k > n} (-1)^k / k! \bigr\rvert < n!/(n + 1)! = 1/(n + 1)$，因为符号交替且各项递减。对于$n \ge 1$，其值至多为$\tfrac12$。
:::

这些例子展示了本章的第二个原理。主导奇点的位置决定@eq:acf-shape中的$K$，其性质决定因子$n^\beta$：单极点给出$n^0$，阶数为$m$的极点给出$n^{m-1}$。@sec:acf-singularity表明平方根给出$n^{-3/2}$。当完全没有奇点时，例如$e^z$，后两节用鞍点来代替它。

::: check chk:acf-poles
1. 求$1/\bigl((1 - x)^2 (1 - 2x)\bigr)$和$1/(1 - 2x)^2$的系数的渐近形式。
2. 将$[n]$满射到$[2]$的映射有$2^n - 2$个。@thm:acf-rational-asymptotics的哪一部分给出$2^n$，哪一部分给出$-2$？
3. 求$1/(1 - x^3)$和$1/\bigl((1 - x^3)(1 - 2x)\bigr)$的主导奇点。
:::
