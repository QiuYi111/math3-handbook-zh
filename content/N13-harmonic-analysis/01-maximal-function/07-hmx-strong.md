---
title: 矩形
---

如果变量具有不同的量纲，适合于均值的自然集合不再是球，而是边长不同的矩形。我们取边与坐标轴平行的开矩形 $R = I_1 \times \dots \times I_n$，其边由任意有界的开区间 $I_i$构成。

对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$的**强最大函数**是
$$ M_s f(x) = \sup_{R \ni x} \frac{1}{|R|} \int_R |f(y)| \, dy . $$ {#eq:hmx-strong-maximal}
一个围绕$x$的细长矩形，无法被与$x$相当大小的球所包含，因此不存在类似@eq:hmx-two-means的界。

## 一次一个坐标

我们先在$y_1$取平均，再在$y_2$取平均，依此类推，并在每一步对直线应用最大值定理。对于一个博雷尔函数$g : \mathbb{R}^n \to [0, \infty]$，令
$$ M^{(i)} g(x) = \sup_{a < x_i < b} \frac{1}{b - a} \int_a^b g(x_1, \dots, x_{i-1}, t, x_{i+1}, \dots, x_n) \, dt . $$ {#eq:hmx-coordinate}
这是每条平行于第$i$轴的直线上的非中心最大函数。

::: theorem thm:hmx-strong (强最大值定理) {lean="none: Mathlib has no strong maximal function"}
设 $1 < p < \infty$ 和 $f \in L^p(\mathbb{R}^n)$。则
$$ \lVert M_s f \rVert_p \le C_p^n \, \lVert f \rVert_p , \qquad C_p = 2 (2p')^{1/p} . $$ {#eq:hmx-strong-bound}
:::

::: proof
*一个坐标。* 函数$M^{(i)} g$是博雷尔函数。事实上，区间$(a, b)$围绕$x_i$是具有有理端点的递增区间的并集，因此我们只需取有理数$a < b$。对于固定的$a < b$，积分式@eq:hmx-coordinate关于其他坐标是博雷尔函数，这由托内利定理可知，条件$a < x_i < b$描述了一个博雷尔集。可数多个博雷尔函数的上确界仍是博雷尔函数。

在直线上，未中心化的最大函数满足弱估计，常数为$2$，由@eq:hmx-uncentred-line给出。因此，在高度$\frac\alpha2$处的截断，如同@thm:hmx-radon第3部分中将$2$代入$N_n$，得到$\lVert \widetilde{M} h \rVert_p \le C_p \lVert h \rVert_p$对$h \in L^p(\mathbb{R})$成立。对于$h \notin L^p(\mathbb{R})$，右边为无穷大。在每条平行于$i$轴的直线上应用此结果，取$p$次幂，并对其他坐标积分。Tonelli定理给出对每个Borel函数$g \ge 0$，有$\lVert M^{(i)} g \rVert_p \le C_p \lVert g \rVert_p$。

*所有坐标。* 一个在零测集上的$f$变化不会改变矩形上的平均值，因此我们可以取$f$为Borel集。设$x \in R = I_1 \times \dots \times I_n$。对所有$y_2, \dots, y_n$，函数$|f(y_1, y_2, \dots, y_n)|$在$y_1 \in I_1$上的平均值至多为$M^{(1)}|f|(x_1, y_2, \dots, y_n)$。该上界在$y_2 \in I_2$上的平均值至多为$M^{(2)} M^{(1)} |f| (x_1, x_2, y_3, \dots, y_n)$。经过$n$步后，函数$|f|$在$R$上的平均值至多为$M^{(n)} \cdots M^{(1)} |f|(x)$。所以
$$ M_s f \le M^{(n)} \cdots M^{(1)} |f| , $$ {#eq:hmx-iterate}
且用常数$C_p$对$n$进行估计可得该定理。函数$M_s f$是博雷尔函数，因为$\{M_s f > \alpha\}$是若干个开矩形的并集。
:::

::: corollary cor:hmx-strong-differentiation (矩形法求导) {lean="none: the proof needs the strong maximal theorem, which this library has not stated yet"}
设$1 < p \le \infty$，并设$f$为$\mathbb{R}^n$上的可测函数，且对每个紧集$K$都有$f \in L^p(K)$。则对几乎每个$x$，当开矩形$R$的直径趋于$0$时，$f$在包含$R \ni x$且边平行于坐标轴的开矩形上的平均值都趋于$f(x)$。
:::

::: proof
如同证明@cor:hmx-differentiation一样，我们可以假设$f \in L^p(\mathbb{R}^n)$满足$p < \infty$。令$\Lambda f(x)$为$\frac{1}{|R|} \int_R |f - f(x)| \, dy$在$R \ni x$和$\operatorname{diam} R \to 0$上的上确界。对于$g \in C_c(\mathbb{R}^n)$，再次有$\Lambda f \le M_s(f - g) + |f - g|$。由@thm:hmx-strong及马尔可夫不等式，$\{\Lambda f > 2\alpha\}$位于测度至多为$\alpha^{-p}(C_p^{np} + 1) \lVert f - g \rVert_p^p$的集合中。这样的$g$在$L^p(\mathbb{R}^n)$（@thm:lsp-dense）中是稠密的，因此对每个$\alpha$而言，这是一个零测集。
:::

## 单位正方形

在$p = 1$处，迭代在第一步后失效，因为$M^{(1)}|f|$不可积。损失是真实的。令$f = 1_{[0, 1]^2}$。$f$在$I_1 \times I_2$上的平均值是块$1_{[0, 1]}$两个部分平均值的乘积，因此$M_s f(x_1, x_2) = m(x_1) \, m(x_2)$且$m = \widetilde{M} 1_{[0, 1]}$。根据第1.1节，$m = 1$在$[0, 1]$上成立，$m(t) = \frac1t$对$t > 1$成立，且$m(t) = \frac{1}{1 - t}$对$t < 0$成立。此外，$|\{m > \beta\}| = \frac2\beta - 1$对$0 < \beta < 1$成立。令$0 < \alpha < 1$。对于固定的$x_2$且满足$m(x_2) > \alpha$，满足$x_1$且$m(x_1) > \alpha / m(x_2)$的集合长度为$\frac{2 m(x_2)}{\alpha} - 1$。我们对满足$m(x_2) > \alpha$的集合积分，该集合长度为$\frac2\alpha - 1$：
$$ |\{M_s f > \alpha\}| = \frac2\alpha \Big( 1 + 2 \int_1^{1/\alpha} \frac{dt}{t} \Big) - \Big( \frac2\alpha - 1 \Big) = 1 + \frac4\alpha \log \frac1\alpha . $$ {#eq:hmx-square}
所以$\alpha \, |\{M_s f > \alpha\}|$在$\alpha \to 0$上增长类似于$4 \log \frac1\alpha$，而$\lVert f \rVert_1 = 1$。不存在类型为$(1, 1)$的弱界。@fig:hmx-strong展示了三个集合。沿轴线远处它们变得细薄，但可延伸至$\frac1\alpha$。

::: figure fig:hmx-strong {fig=n13-hmx-strong width=0.95}
单位正方形以及$M_s 1_{[0,1]^2}$大于$\frac12$、$\frac14$和$\frac18$的区域。这些区域的面积分别为$6.55$、$23.18$和$67.54$。每个区域的边界由四段双曲线弧和四段长度为$1$的线段组成。
:::

兰兰（Jessen）、马辛基维茨（Marcinkiewicz）和齐格蒙德（Zygmund）证明：若$|f| (\log^+ |f|)^{n-1}$在有界集上可积，则矩形上的平均值几乎处处收敛 [@jessen1935]。由@thm:hmx-llogl，每多取一次对数，就能多迭代一步。这里不证明该定理。

## 所有方向

如果矩形也可以旋转呢？对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^2)$，设$M_a f(x)$为所有包含$x$的平面开矩形中，$|f|$的平均值的上确界，这些矩形的边可以处于任意方向。

::: proposition prop:hmx-all-directions (各个方向上的矩形) {lean="none: Mathlib has no maximal function over rectangles in all directions"}
对于$1 \le p \le 2$，不存在常数$C$使得$\lVert M_a f \rVert_p \le C \lVert f \rVert_p$对所有$f \in L^p(\mathbb{R}^2)$成立。事实上$\lVert M_a f \rVert_p = \infty$若$f$是单位圆盘的指示函数。
:::

::: proof
设$|x| \ge 2$。把平面旋转，使$x = (|x|, 0)$成立。开矩形$(-1, |x| + 1) \times (-1, 1)$包含$x$和单位圆盘，其面积为$2(|x| + 2) \le 4|x|$。所以$M_a f(x) \ge \frac{\pi}{4|x|}$。由@prop:cvar-power-integrable和缩放可知，若$p \le 2$，则$|x|^{-p}$在$\{|x| > 2\}$上的积分为无穷大。
:::

这个圆盘对$p > 2$没有说明。在那里答案仍然是否，因为每一个$p < \infty$。第12章用许多细长矩形在一小部分区域重叠来展示这一点。

::: check chk:hmx-strong
1. 求点$(4, \frac12)$处的$M_s 1_{[0, 1]^2}$和$M_c 1_{[0,1]^2}$，其中$M_c$是中心方形上的最大函数。
2. 点$(\frac52, 3)$是否属于集合@fig:hmx-strong对于$\alpha = \frac18$？以及对于$\alpha = \frac14$？
3. @thm:hmx-strong 的证明中使用了 $p > 1$。
:::
