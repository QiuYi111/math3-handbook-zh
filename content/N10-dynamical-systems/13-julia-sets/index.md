---
title: 复动力系统：Julia集与Mandelbrot集
---

取一个复数$c$，并迭代映射$z \mapsto z^2 + c$从$z = 0$开始。对于$c = -1$，轨道是$0, -1, 0, -1, \ldots$，对于$c = i$则是$0, i, -1 + i, -i, -1 + i, \ldots$。两者均保持有界。对于$c = -0.8 + 0.4i$，轨道在第七步离开半径为$2$的圆盘，之后趋向无穷远。所有轨道保持有界的复数$c$构成曼德博集合$M$，即图@fig:jul-opening左侧的暗色区域。

::: figure fig:jul-opening {fig=n10-jul-opening panels=1 width=1.0}
左图：在$c$平面上的 Mandelbrot 集$M$，即求所有满足$|f_c^{40}(0)| \le 2$的$c$组成的集合，其中$f_c(z) = z^2 + c$。右图：四个标记参数对应的填充 Julia 集$K_c$，以较小尺度显示。1：$c = -1$，称为"巴西利亚大教堂"。2：兔子，$c \approx -0.1226 + 0.7449i$。3：$c = i$，一棵没有内部的树。其参数位于$M$的一条丝状结构上，这条丝太细，网格中看不到。4：$c = -0.8 + 0.4i$，位于$M$外，此时$K_c$化为尘埃。
:::

对每个固定的$c$，都可以对每个起点$z$提出同样的问题。轨道有界的点构成填充 Julia 集$K_c$，它的边界是 Julia 集$J_c$。@fig:jul-opening的右侧画出了四个这样的集合。前三个是连通的，它们的参数在$M$内。第四个是一团尘埃，它的参数在$M$外。这并非偶然。对每个$c$，当$c \in M$时，集合$K_c$是连通的；当$c \notin M$时，它是 Cantor 集。所以，$M$是 Julia 集的地图：它记录哪些 Julia 集连在一起。

本章从逃逸半径讲起。它把"有界"变成计算机可以检验的条件。两个参数$c = 0$和$c = -2$对应的 Julia 集可以精确求出：一个是圆，一个是线段。在这些集合上，映射分别是前几章讲过的倍增映射和逻辑斯蒂映射。然后介绍吸引周期和$J_c$（即 Mandelbrot 集）的性质，以及把 Julia 集分为连通集和 Cantor 集的定理。最后一节用复分析中的正规族来证明前面各节只作陈述的内容。

## 学习目标

学完本章后，你可以：

- 将任意二次多项式化为形式 $z^2 + c$，并利用逃逸半径判断轨道是否无界；
- 定义$K_c$和$J_c$，证明它们是非空的、紧致的且完全不变的，并通过逃逸时间法和逆迭代法绘制它们。
- 精确求出$c = 0$和$c = -2$时的$J_c$，并把其上的映射与倍增映射和逻辑斯蒂映射联系起来。
- 求$z^2 + c$的不动点和周期为$2$的点，以及它们的乘子，并证明排斥周期点都在$J_c$中；
- 定义逃逸率，并求出$c = 0$和$c = -2$的精确值；
- 证明$M$位于半径为$2$的圆盘内，求出主心形及周期为$2$的圆盘，并证明$M \cap \mathbb{R} = [-2, \frac14]$。
- 证明对于$|c| \ge 3$，集合$K_c$是一个康托集，在其上$z^2 + c$与移位映射共轭。

## 先决条件

你需要从A1第8章了解复数、它们的模以及极坐标形式。从N2和G1中需要掌握紧集（@thm:heine-borel）、连通集（@def:tcon-connected）以及集合的边界（@def:tsp-boundary）。从N3中需要了解康托尔集（@def:cpt-cantor-set）、嵌套紧集（@cor:cpt-nested-compact）、平均值不等式（@thm:bder-mean-value）以及切比雪夫多项式（@def:sw-chebyshev-polynomial）。从本卷中需要了解不动点、周期点以及共轭关系（@def:orb-attracting-point、@def:orb-periodic-point、@def:orb-conjugacy）、倍增映射（@prop:orb-doubling-periodic）、逻辑斯蒂族（@def:logi-logistic-map、@thm:logi-feigenbaum）以及移位映射（@def:symb-shift、@thm:symb-logistic）。复分析仅在最后一节中使用，内容与N5一致。
