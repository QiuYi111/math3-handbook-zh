---
title: 圆的同胚
---

第1章表明，圆上的映射可以提升到直线上，并有一个整数度。本节研究度为$1$的圆上同胚。它们的提升是直线上与平移$1$可交换的递增映射。我们会遇到阿诺德族、受迫振子模型，以及作为圆映射的 N4 的 Prüfer 角。

## 度为1的提升

我们沿用@sec:orb-circle中的记号。圆周记作$\mathbb{S} = \mathbb{R}/\mathbb{Z}$，投影为$\pi \colon \mathbb{R} \to \mathbb{S}$。圆周上的连续映射$f$有一个提升$F$，满足$\pi \circ F = f \circ \pi$（@prop:orb-lift-exists），且$F(x + 1) = F(x) + \deg f$（@def:orb-degree）。同胚的度数为$1$或$-1$，反射$x \mapsto -x$的度数为$-1$。

::: definition def:rotn-circle-homeomorphism (圆周同胚)
**圆周同胚**是度数为$1$的同胚$f \colon \mathbb{S} \to \mathbb{S}$。
:::

度数$1$说明$f$保持定向：当$x$沿圆周按正向绕行一圈时，$f(x)$也绕行一圈。每个度数为$-1$的同胚，都是先做一个圆周同胚，再接上反射；所以这样约定不会损失什么。本章中“圆周同胚”一词总是指度数为$1$的情形。下一个引理刻画提升。

::: lemma lem:rotn-lift (圆周同胚的提升)
1. 设$F$是圆周同胚$f$的一个提升。那么$F$是$\mathbb{R}$上递增的同胚，且$F(x + 1) = F(x) + 1$。对任意整数$n$和$m$，映射$F^n$是$f^n$的提升，且$F^n(x + m) = F^n(x) + m$。
2. 反之，设$F \colon \mathbb{R} \to \mathbb{R}$连续且递增，满足$F(x + 1) = F(x) + 1$。那么$F$是某个圆周同胚的提升。
:::

::: proof
1. 方程$F(x + 1) = F(x) + 1$就是@eq:orb-degree中取$d = 1$的情形。设$F(x) = F(y)$，则$f(\pi(x)) = f(\pi(y))$，所以$\pi(x) = \pi(y)$，又$y = x + k$，其中$k$是某个整数。于是$F(y) = F(x) + k$，所以$k = 0$。由介值定理（@thm:intermediate-value），$\mathbb{R}$上的连续单射必严格单调。因为$F(x + 1) > F(x)$，所以映射$F$递增。它在$\pm\infty$处趋于$\pm\infty$，所以是满射；又因为单调且满射，它的逆连续。由$f \circ \pi \circ F^{-1} = \pi \circ F \circ F^{-1} = \pi$得到$\pi \circ F^{-1} = f^{-1} \circ \pi$，所以$F^{-1}$是$f^{-1}$的提升。提升的复合是复合的提升，因此对$F^n$的结论可由归纳得到。
2. 定义$f(\pi(x)) = \pi(F(x))$。它是良定义的，因为对每个整数$k$都有$F(x + k) = F(x) + k$。它连续，因为$\pi$连续且是开映射。$F^{-1}$具有与$F$相同的性质，同样地定义了$f$的逆。所以$f$是同胚，其提升为$F$，度数为$1$。
:::

$f$的提升是$F + k$，其中$k \in \mathbb{Z}$。对提升$F$和任意$n \ge 1$，函数$F^n(x) - x$以$1$为周期，因为$F^n(x + 1) - (x + 1) = F^n(x) - x$。它衡量点$x$在直线上经过$n$步后被移动了多远，所以我们称它为$F^n$的*位移*。

@fig:rotn-lift展示了提升$F(x) = x + 0.2 + 0.1 \sin 2\pi x$。它的图像是在$x + 0.2$的图像上叠加了周期性的波纹。位移$F(x) - x$的值都在$[0.1, 0.3]$内，所以这个映射把每个点向前移动，至少转过$0.1$圈，至多转过$0.3$圈。

::: figure fig:rotn-lift {fig=n10-rotn-lift panels=2 width=1.0}
圆周同胚及其提升。(a)$[0, 2]$上的提升$F(x) = x + 0.2 + 0.1 \sin 2\pi x$，虚线为$y = x$。它递增，因为$F'(x) \ge 1 - 0.2\pi = 0.37$，且$F(x + 1) = F(x) + 1$。(b) 圆周上的映射$f$，画成$[0, 1)$上的$F(x) \bmod 1$，在$F$越过$1$处有一个跳跃，位于$x = 0.8720$。
:::

每个旋转$R_\alpha$都是圆周同胚，其提升为$x + \alpha$。当$2\pi |b| \le 1$时，提升为$x + a + b \sin 2\pi x$的映射也是圆周同胚。它的导数$1 + 2\pi b \cos 2\pi x$为$\ge 0$，在每个长为$1$的区间内至多在一个点处为零，所以提升递增。可微且逆也可微的圆周同胚称为*圆周微分同胚*。它的提升处处满足$F' > 0$。

## 阿诺德族

振荡器，比如心肌细胞、摆钟或萤火虫，按自己的节奏走完一个周期。设$x \in \mathbb{S}$为它的相位，即已完成周期所占的比例。按固定时间间隔敲击振荡器。两次敲击之间，相位固定前进$\omega$；每次敲击使相位改变一个量，这个量取决于敲击到来时的相位。于是敲击时刻的相位遵循一个圆周映射。最简单的偏移选择是$\sin 2\pi x$的倍数。

::: definition def:rotn-arnold-family (阿诺德族)
对于$\omega \in \mathbb{R}$和$0 \le K \le 1$，设
$$ F_{\omega, K}(x) = x + \omega + \frac{K}{2\pi} \sin 2\pi x . $$ {#eq:rotn-arnold}
这些提升所对应的圆周映射$f_{\omega, K}$构成**阿诺德族**。
:::

导数$F_{\omega, K}'(x) = 1 + K \cos 2\pi x$至少为$1 - K \ge 0$。它只在点$x \equiv \frac12$处为零，且只在$K = 1$时成立。所以$F_{\omega, K}$递增，由@lem:rotn-lift知每个$f_{\omega, K}$都是圆周同胚。当$K < 1$时，导数处处为正，$f_{\omega, K}$是微分同胚。当$K = 1$时，逆映射在$\frac12$的像点处不可微，斜率为无穷大，所以$f_{\omega, 1}$是同胚，但不是微分同胚。当$K > 1$时，提升在$\frac12$附近递减，映射不再是单射。参数$\omega$只模$1$起作用：$f_{\omega + 1, K} = f_{\omega, K}$，而提升每步多增加$1$。当$K = 0$时，该族就是旋转族。

振荡器每次敲击平均走完多少个周期？没有敲击时，答案是$\omega$。有敲击时，答案是@sec:rotn-rotation-number的旋转数。@sec:rotn-staircase表明，在$\omega$的整段区间上它是有理数：振荡器会锁定到敲击的节奏上。

## 普鲁弗角作为圆周映射

圆周同胚也来自微分方程。设$p > 0$和$Q$是周期为$T > 0$的连续函数，取方程$(p y')' + Q y = 0$的解的普鲁弗角，如N4的@def:strm-pruefer中那样。它满足方程
$$ \theta' = \frac{\cos^2 \theta}{p(t)} + Q(t) \sin^2 \theta $$
方程@eq:strm-pruefer，其右端关于$\theta$的周期为$\pi$，关于$t$的周期为$T$。设$\Theta(s)$是满足$\theta(0) = s$的解在$t = T$处的值，并令$F(x) = \Theta(\pi x)/\pi$。

映射$F$连续，因为解连续地依赖于初值。它递增：由唯一性，两个解不会相交，所以保持先后次序，如@lem:strm-angle-comparison中那样。只要$\theta$满足微分方程，函数$\theta + \pi$也满足，所以$\Theta(s + \pi) = \Theta(s) + \pi$，且$F(x + 1) = F(x) + 1$。由@lem:rotn-lift，$F$是某个圆周同胚的提升，称为该方程的*普鲁弗映射*。因为系数以$T$为周期，迭代$F^n$把$\theta(0)/\pi$映到$\theta(nT)/\pi$。由N4可知，当$\theta$越过$\pi$的整数倍时，解$y$恰好为零；并且角向上越过每一层，且只越过一次。所以$y$在$(0, nT]$上的零点个数与$(\theta(nT) - \theta(0))/\pi = F^n(x) - x$相差至多$1$。普鲁弗映射记录了解的振荡次数，而@exr:rotn-pruefer-zeros把它变成每个周期的平均零点数。

::: check chk:rotn-homeomorphisms
1. 提升$x + \frac12 \sin 2\pi x$、$x + \frac{1}{2\pi} \cos 2\pi x$和$2x$中，哪些是圆周同胚的提升？
2. 设$F$是具有$F(0) = 0.3$的圆同胚的提升。$F(2)$和$F^{-1}(1.3)$是什么？
3. 对于哪个$\omega$，阿诺德家族的映射$f_{\omega, 1}$将$0$映射到$0$？
:::
