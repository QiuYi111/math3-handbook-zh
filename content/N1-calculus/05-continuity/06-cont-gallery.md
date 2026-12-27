---
title: 函数图谱
---

将连续函数描绘为一笔画成的图像，是中学阶段函数的一个良好指引。带有$\varepsilon$和$\delta$的定义允许许多更奇特的函数，本节展示其中三个例子。每个例子以不同方式检验该定义，且之后书中会再次出现。

第一个是@ex:cont-sequential-no-limit中的狄利克雷函数：当$x$是有理数时$D(x) = 1$，当$x$是无理数时$D(x) = 0$。@fig:cont-dirichlet试着把它画出来。一幅图只能显示有限个点，因此只画出了两条虚线。真正的图像在两条线上都看不出间隙，因为每个区间里两种点都有。

::: figure fig:cont-dirichlet {fig=n1-dirichlet width=0.8}
$[0, 1]$上的狄利克雷函数：在有理数处（这里是分母不超过30的分数）取值为1，在无理数处（这里是$\sqrt2$的120个倍数，约化到$[0, 1]$内）取值为0。每个区间里两条线上都有点，所以该函数在任何点都没有极限。
:::

::: proposition prop:cont-dirichlet (狄利克雷函数处处不连续。)
狄利克雷函数在每个实数处都不连续。
:::

::: proof
@ex:cont-sequential-no-limit给出：对每个$a$，存在有理数列$x_n \to a$和无理数列$y_n \to a$，使得$D(x_n) = 1$、$D(y_n) = 0$对所有$n$成立。两个常数数列中至多有一个趋于$D(a)$，因此@cor:cont-sequential不成立。
:::

::: lean prop:cont-dirichlet
:::

将$D$乘以$x$，所得函数$x D(x)$仅在一点 0 处连续，其他地方均不连续（@exr:cont-one-point）。稍作改变，就得到一个在许多点上连续的函数。将每个有理数$x$写成最简分数$p/q$，其中$q \ge 1$，并定义**托马函数**为
$$ T(x) = \begin{cases} 1/q & \text{if } x = p/q \text{ in lowest terms}, \\ 0 & \text{if } x \text{ is irrational}. \end{cases} $$
所以$T(0) = T(1) = 1$，$T(\tfrac12) = \tfrac12$，$T(\tfrac13) = T(\tfrac23) = \tfrac13$，$T(\tfrac{7}{10}) = \tfrac1{10}$。@fig:cont-thomae说明了为什么这个图像被称为爆米花函数。大值很少：在任何水平线$\varepsilon$之上，区间$[0, 1]$中只有有限个点。

::: figure fig:cont-thomae {fig=n1-thomae width=0.8}
在$[0, 1]$上的托马函数，画出了分母不超过 40 的分数点。在虚线水平$\varepsilon = \tfrac15$之上只有七个点，即满足$q \le 4$的分数（画得较大）。在除这七个点以外的任何$a$附近，所有值都低于$\varepsilon$。
:::

::: proposition prop:cont-thomae (托马函数)
对每个实数$a$，$\lim_{x \to a} T(x) = 0$。所以$T$在每个无理数处连续，在每个有理数处不连续。
:::

::: proof
该函数的周期为1，因为$p/q$和$p/q + 1 = (p + q)/q$在最简形式下分母相同。因此只需取$a$与$0 < a < 1$；其他点只需作微小调整。设$\varepsilon > 0$，并选择一个整数$m$满足$1/m < \varepsilon$。在$[0, 1]$中分母为$q \le m$的分数是有限个，至多有$2 + 3 + \dots + (m + 1)$个。在这些不同于$a$的分数中，必有一个最接近$a$，其距离为$\delta > 0$。每个$x \ne a$满足$|x - a| < \delta$要么是无理数，其值为$T(x) = 0$，要么是分母为$q > m$的分数，其值为$T(x) = 1/q < 1/m < \varepsilon$。所以$|T(x) - 0| < \varepsilon$，极限为0。

如果$a$是无理数，那么$T(a) = 0$等于极限，且$T$在$a$处连续。如果$a = p/q$是有理数，那么$T(a) = 1/q > 0$与极限不同，且$T$在$a$处有可去间断点。
:::

托马函数在无理数处连续，在其他地方不连续。相反的情况不可能出现：不存在在有理数处连续、在无理数处不连续的函数。这是@exr:cont-thomae-volterra，属于第 4 级。

第三个函数振荡，但振幅越来越小。它用到$\sin$，第 16 章会给出定义；这里只需知道$\sin$在$\mathbb{R}$上有定义，且$|\sin t| \le 1$。令
$$ g(x) = x \sin(1/x) \text{ for } x \ne 0 , \qquad g(0) = 0 . $$
@fig:cont-x-sin-inv-x中的图像在点$1/(k\pi)$处与坐标轴相交，且在 0 附近无限多次相交。它在 0 附近无限多次与直线$y = x$和$y = -x$相交，此时$\sin(1/x) = \pm 1$，并且它从不离开这两条直线之间的区域。

::: figure fig:cont-x-sin-inv-x {fig=n1-x-sin-inv-x width=0.8}
$x \sin(1/x)$的图像（第 16 章定义了$\sin$）位于虚线$y = x$和$y = -x$之间。0 附近的振荡有无穷多次，但其幅度随$|x|$减小，所以函数在 0 处连续，值为 0。
:::

::: example ex:cont-x-sin (逐渐消失的振荡)
由于$|\sin(1/x)| \le 1$，有$-|x| \le g(x) \le |x|$。两个界都趋于 0，所以由@prop:cont-squeeze得$\lim_{x \to 0} g(x) = 0 = g(0)$，且$g$在 0 处连续。在$x \ne 0$处，由@thm:continuity-algebra和@thm:composition-continuous可知它连续，只要第 16 章证明了$\sin$连续。比较@ex:cont-sequential-no-limit中的$\sin(1/x)$：它在 0 处没有极限，所以无论 0 处取什么值，都不能使它连续。因子$x$把振荡压到了 0。
:::

这一族函数在后面的章节中还会出现。第 7 章表明$x \sin(1/x)$在 0 处不可导，而$x^2 \sin(1/x)$在 0 处可导。第 10 章表明托马函数有黎曼积分，而狄利克雷函数没有。这两个事实都源于同一个区别：$T$除少数点外都很小，而$D$从不接近同一个值。

::: pitfall pit:cont-pen-picture
“不抬笔就能画出图像”这一图景在两个方向上都可能误导人。托马函数在每个无理数处连续，但它的图像没有任何一段能用笔画出来。而$1/x$在$\mathbb{R} \setminus \{0\}$上是连续函数，它的图像却需要两笔才能画出。连续性是在每个点上的性质，由$\varepsilon$和$\delta$定义。对于区间上的函数，笔画图景与连续性相符；第 6 章证明了图景中仍然成立的那部分：介值定理。
:::

::: check chk:cont-gallery
1. 计算$T(0.75)$、$T(\tfrac{6}{9})$和$T(\sqrt2 - 1)$。
2. 对于$\varepsilon = \tfrac14$，找出一个在@prop:cont-thomae的证明中当$a = 1/\sqrt2 \approx 0.7071$时可用的$\delta$。
3. $x^2 D(x)$在 0 处连续吗？在 1 处连续吗？
:::
