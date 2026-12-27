---
title: 轻推一下
---

哪些图形在微小变化后仍能保持？每个图形能否变成保持不变的一个？本节看三个小例子，并为本章确定用语。

## 一条切线

抛物线$y = x^2$在$p = (1/2, 1/4)$处的切线斜率为$1$，所以它与$x$轴的夹角是$45°$。把它绕$p$旋转角度$\theta$，其中$0 < |\theta| < 90°$。新直线的斜率是$t = \tan(45° + \theta)$，除非$\theta = 45°$。在这条直线上有$y - 1/4 = t (x - 1/2)$，在抛物线上有$y - 1/4 = (x - 1/2)(x + 1/2)$。所以公共点满足$x = 1/2$或$x = t - 1/2$。当$\theta \neq 0$时，有$t \neq 1$，所以两个点不同。当$\theta = 5°$时，斜率约为$1.1918$，第二个点有$x \approx 0.6918$。当$\theta = 0.1°$时，第二个点有$x \approx 0.5035$。在$p$处，两条曲线现在成$|\theta|$角相交。所以对每个角度$\theta \neq 0$，无论多小，直线在$p$处都与抛物线横截。

对$\theta = 45°$，直线是竖直的，与抛物线横截，且只有一个公共点。当$\theta$接近$45°$时，第二个点沿抛物线逃向无穷远。所以，如果有点可以逃逸，计数可以在横截位置之间变化。对于紧流形上的映射和一个为闭子集的子流形$Z$，只要路径上的所有映射都与$Z$横截（@cor:trnv-constant-count），计数就保持不变。

## 一个水平集及其临界点

设$f(x, y) = xy$，定义在$\mathbb{R}^2$上。水平集$f^{-1}(0)$是两条坐标轴的并集，它不是子流形。有两种要求在$f$附近改进函数的方式，它们给出不同的回答。

*我们能否使$0$成为正则值？* 能。$f + \varepsilon$的临界点只有$(0, 0)$，其值为$\varepsilon$。当$\varepsilon \neq 0$时，数$0$是$f + \varepsilon$的正则值，水平集$xy = -\varepsilon$是双曲线。

*我们能否去掉临界点？* 不行，一阶导数小的微小改动做不到。设$g$是光滑函数，在闭单位圆盘$D^2$上满足$|\nabla g - \nabla f| \leq 1$。令
$$ G(x, y) = \Bigl( x - \frac{\partial g}{\partial y}(x, y), \ y - \frac{\partial g}{\partial x}(x, y) \Bigr) . $$
由于$\nabla f = (y, x)$，向量$G(x, y)$的长度为$|\nabla g - \nabla f| \leq 1$。所以$G$把$D^2$映入自身，由布劳威尔定理（@thm:fgrp-brouwer），它就没有不动点，在该点$\nabla g = 0$。所以$g$在圆盘内有临界点。

这两个问题分别是横截性的两个条件。第一个关于$f \colon \mathbb{R}^2 \to \mathbb{R}$和子流形$\{0\}$。第二个关于对$(f, df)$以及满足$df = 0$的集合。由@sec:trnv-generic可知，$f$已经满足第二个条件。

## 本章用语

所有流形都是光滑、Hausdorff 且第二可数的。字母$M$、$N$和$P$表示无边界流形，$X$表示可能有边界$\partial X$的流形。对$x \in \partial X$，切空间$T_xX$仍是维数为$\dim X$的向量空间，并包含维数为$\dim X - 1$的子空间$T_x(\partial X)$。对$X$上的映射$f$，我们用$\partial f$表示它在$\partial X$上的限制。

设$Z \subseteq N$是无边界的嵌入子流形。光滑映射$f \colon X \to N$在点$x$处与$Z$横截，如果$f(x) \notin Z$，或者如果
$$ df_x(T_xX) + T_{f(x)}Z = T_{f(x)}N . $$ {#eq:trnv-transverse-at}
如果这在每个$x \in X$处都成立，就说它与$Z$横截，记为$f \pitchfork Z$。若$X$无边界，这就是@def:pou-transverse。浸没与每个$Z$都横截。若$\dim X < \operatorname{codim} Z$，则$f \pitchfork Z$意味着$f(X)$不与$Z$相交。

::: example ex:trnv-planes (四维空间中的两个平面)
设$P$为$\mathbb{R}^4$中由点$(x_1, x_2, 0, 0)$构成的平面，设$Q$由$(\mathbf{a}, \mathbf{b})$和$(\mathbf{c}, \mathbf{d})$张成，其中$\mathbf{a}, \mathbf{b}, \mathbf{c}, \mathbf{d} \in \mathbb{R}^2$。两个平面恰好张成$\mathbb{R}^4$，当且仅当以$\mathbf{b}$和$\mathbf{d}$为列的$2 \times 2$矩阵$D$可逆。此时两平面横截，且仅相交于$\mathbf{0}$。若$D$奇异，则两平面交于一条直线或重合，且不横截。把$D$换成$D + sI$。其行列式是$s$的$2$次多项式，因此对每个小的$s \neq 0$，它不为$0$。

在$\mathbb{R}^3$中，两个不同且都经过$\mathbf{0}$的平面总交于一条直线。三维空间的图景掩盖了这样的事实：在四维中，两个曲面通常只交于一点。
:::

::: pitfall pit:trnv-crossing (斜交还不够)
在$\mathbb{R}^3$中，两条以直角相交的直线看起来是横截的。但它们的方向只张成一个平面，所以它们不是横截的。在$\mathbb{R}^3$中，两条曲线横截，当且仅当它们不相交。这个条件要求两个切空间合起来填满周围的空间，而不是要求它们不同。
:::

::: check chk:trnv-opening
1. 对于哪些斜率$t$，过点$(0, 0)$且斜率为$t$的直线与曲线$y = x^3$横截？
2. 设$f(x) = x^2$在$\mathbb{R}$上。求一个在$f$附近无零点的函数，并解释为何不存在一个在$[-1, 1]$上满足$|g' - f'| < 1$的函数$g$，使其无临界点。
3. 设$Z$是$\mathbb{R}^5$内的一个平面，且$f \colon S^2 \to \mathbb{R}^5$是光滑的。$f \pitchfork Z$说明了什么？
:::
