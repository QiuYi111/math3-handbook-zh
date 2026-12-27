---
title: 对数函数的图像
---

对于固定的底数$b$，每个正数$x$都有对数$\log_b x$。所以对数是$x$的函数，它有图像。本节把它的图像画成$b^x$的图像关于直线对称的镜像。

## 对数作为反函数

::: definition def:logd-function (对数函数)
设 $b > 0$ 与 $b \ne 1$。以 $b$ 为底的**对数函数**是函数 $x \mapsto \log_b x$，其定义域为所有数 $x > 0$。
:::

由@thm:expf-shape知，函数$f(x) = b^x$是一一对应的；由@thm:expf-range知，它的值域是所有正数的集合。所以$f$有反函数$f^{-1}$，其定义域是所有正数（@def:finv-inverse）。当$y > 0$时，$f^{-1}(y)$是满足$b^x = y$的数$x$，它就是$\log_b y$。所以对数函数是指数函数的反函数。

::: theorem thm:logd-inverse (对数是幂运算的逆运算。)
设 $b > 0$与 $b \ne 1$，且设 $f(x) = b^x$。则对每一个 $x > 0$，有 $f^{-1}(x) = \log_b x$，且：

1. $\log_b$的定义域是所有正数的集合；
2. $\log_b$的值域是所有实数组成的集合；
3. $y = \log_b x$的图像关于直线$y = x$是对称的，是$y = b^x$图像的镜像；
4. 当$b > 1$时，函数$\log_b$递增；当$0 < b < 1$时，它递减。
:::

::: proof
第一条就是上面的论证。$f^{-1}$的定义域是$f$的值域，由@thm:expf-range知，这个值域是所有正数的集合。$f^{-1}$的值域是$f$的定义域，即全体实数：每个实数$t$都是对数$\log_b b^t$（@prop:logd-cancel）。第3部分见@thm:finv-mirror。对于第4部分，当$b > 1$时，$f$递增（@thm:expf-shape）；当$0 < b < 1$时，它递减。递增或递减函数的反函数有同样的性质（@prop:finv-increasing）。
:::

@fig:logd-mirror显示了以2为底时的镜像。$2^x$的图像上的点$(3, 8)$对应$\log_2 x$的图像上的点$(8, 3)$。点$(0, 1)$对应点$(1, 0)$。$2^x$在左端的水平渐近线$y = 0$变成图像底部的竖直直线$x = 0$。

::: figure fig:logd-mirror {fig=s18-logd-mirror width=0.6}
$y = 2^x$与$y = \log_2 x$的图像关于虚线$y = x$对称。第一个图像上的点$(0, 1)$、$(1, 2)$和$(2, 4)$分别对应第二个图像上的点$(1, 0)$、$(2, 1)$和$(4, 2)$。
:::

第4部分对不等式很有用。当$b > 1$且$0 < u < v$时，有$\log_b u < \log_b v$；当$0 < b < 1$时，不等号方向相反。例如，$\log_2 5 < \log_2 8 = 3$，$\log_{1/2} 5 > \log_{1/2} 8 = -3$。

## 渐近线与增长缓慢

::: proposition prop:logd-asymptote (沿y轴向下，缓慢向上)
设$b > 1$，并设$n$是整数。那么对每个满足$0 < x < b^{-n}$的$x$，有$\log_b x < -n$；对每个$x > b^n$，有$\log_b x > n$。
:::

::: proof
设$0 < x < b^{-n}$。因为$\log_b$递增（@thm:logd-inverse），所以$\log_b x < \log_b b^{-n} = -n$。同样，$x > b^n$给出$\log_b x > \log_b b^n = n$。
:::

所以靠近$y$轴时，$\log_b x$的图像会低于任何数。$y$轴是图像的竖直渐近线，而且只能从右侧靠近，因为定义域不包含$x \le 0$（参见@def:rfn-vertical）。在右侧，图像会升到任何数之上，所以没有水平渐近线。但它上升得很慢。要达到高度$n$，$\log_2 x$的图像必须延伸到$x = 2^n$。@fig:logd-slow表明，在$x = 1024$处，$\log_2 x$才等于10。常用对数要到一百万时才等于6。

::: figure fig:logd-slow {fig=s18-logd-slow width=1}
对数增长缓慢。(a) $y = \log_2 x$在$0 < x \le 1100$上的图像。它在$x = 1024$处才达到高度10。(b) 靠近$y$轴时，同一图像陡峭下降，经过$\left(\frac{1}{2}, -1\right)$和$\left(\frac{1}{16}, -4\right)$。它在$x = \frac{1}{1024}$处降到$-10$。
:::

::: pitfall pit:logd-ceiling
一个学生看着@fig:logd-slow说：“$\log_2 x$的图像变平了，所以它始终低于某个上限，比如12。”这是错的。由@prop:logd-asymptote知，对每个$x > 2^{12} = 4096$，都有$\log_2 x > 12$；对每个高度也一样。增长缓慢不等于有上限。
:::

## 对数函数族

@fig:logd-family展示了以2、$e$、10和$\frac{1}{2}$为底的对数图。所有图形都经过$(1, 0)$，因为$\log_b 1 = 0$，并经过$(b, 1)$，因为$\log_b b = 1$。较大的底数会使$x > 1$的图像更平缓。

::: figure fig:logd-family {fig=s18-logd-family width=0.85}
$y = \log_2 x$、$y = \ln x$、$y = \log x$和$y = \log_{1/2} x$的图像都经过$(1, 0)$。$\log_{1/2} x$的图像是$\log_2 x$图像关于$x$轴的镜像。
:::

::: proposition prop:logd-flip (底数为 1/b 的对数)
设$b > 0$且$b \ne 1$。那么对每个$x > 0$，有$\log_{1/b} x = -\log_b x$。
:::

::: proof
令$t = -\log_b x$。由@prop:logd-cancel得$\left(\frac{1}{b}\right)^t = b^{-t} = b^{\log_b x} = x$。所以$t$是把$\frac{1}{b}$变成$x$的指数，即$t = \log_{1/b} x$。
:::

所以$\log_{1/b} x$的图像是$\log_b x$的图像关于 x 轴反射得到的@thm:tr-mirror-x。特别地，底数在0到1之间的每个对数函数都递减，定义域、值域和渐近线相同。

## 平移后的图像

S17 中的变换对对数图像的作用和其他图像一样。$y = \log_2 (x - 3)$的图像是把$\log_2 x$的图像向右平移3得到的。它的定义域是$x > 3$，竖直渐近线是直线$x = 3$。

::: example ex:logd-shift
求$g(x) = \log_2 (x - 3) + 1$的定义域、渐近线和图像上的两个点。

对数要求$x - 3 > 0$，所以定义域是$x > 3$，渐近线是直线$x = 3$。当$x = 4$时，$g(4) = \log_2 1 + 1 = 1$。当$x = 7$时，$g(7) = \log_2 4 + 1 = 3$。该图像是把$\log_2 x$的图像向右平移3、向上平移1得到的（@fig:logd-shift）。它在何处与$x$轴相交？需要$\log_2 (x - 3) = -1$，所以有$x - 3 = \frac{1}{2}$和$x = 3.5$。
:::

::: figure fig:logd-shift {fig=s18-logd-shift width=0.85}
$y = \log_2 x$的图像与移动后的图像$y = \log_2 (x - 3) + 1$，以及渐近线$x = 3$。点$(1, 0)$和$(4, 2)$移动到$(4, 1)$和$(7, 3)$。移动后的图像交$x$轴于$x = 3.5$。
:::

::: check chk:logd-graphs
1. 给出$y = \log_5 x$的定义域和值域。其图像经过哪个高度为1的点？
2. $\log_3 10$和$\log_3 9$哪个更大？$\log_{1/3} 10$和$\log_{1/3} 9$哪个更大？
3. 求$y = \log (x + 2)$的定义域和渐近线。
4. 求满足$\log_2 x > 20$的$x$。
:::
