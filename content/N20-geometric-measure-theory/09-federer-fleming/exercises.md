---
title: 练习
---

$S$是平面上的单位圆，$D$是闭单位圆盘，均取通常的方向。“填充”指具有紧支撑、边界为给定边界的整系数流。

::: exercise exr:fefl-short {level=1}
对于$k \ge 1$设$T_k = \sum_{j=1}^k [\![(0, \frac jk), (\frac1k, \frac jk)]\!]$。

1. 计算 $\mathbf{M}(T_k)$ 和 $\mathbf{M}(\partial T_k)$。
2. 求弱极限$T$。它位于哪个集合上？$\vec{T}$是什么？
3. $T$是否可求长？@thm:fefl-closure的哪个界不成立？
:::

::: exercise exr:fefl-triangle {level=1}
设$\Delta$是$\mathbb{R}^3$中平面$x_3 = 0$上的三角形，面积为$a$；设$T$是$\partial [\![\Delta]\!]$的一个填充。

1. 证明 $\mathbf{M}(T) \ge a$。
2. 证明：若$\operatorname{supp} T$不在该平面内，则$\mathbf{M}(T) > a$。考察$T \llcorner x_3^2$。
:::

::: exercise exr:fefl-segment {level=1}
令$p \ne q$代入$\mathbb{R}^n$。找出一个使$[\![p, q]\!]$成立的校准条件。哪些具有常数系数的形式具有这一性质？
:::

::: exercise exr:fefl-polygon {level=1}
设$P_k$为$S$上的正多边形，有$k$个顶点，方向取$S$的方向。证明$\mathbf{F}_{\mathbb{Z}}([\![S]\!] - [\![P_k]\!]) \to 0$。计算$k = 6$时的上界和$\mathbf{M}([\![S]\!] - [\![P_k]\!])$。
:::

::: exercise exr:fefl-curve-grid {level=2}
设$T$是平面内从$a$到$b$的曲线，长度为$\ell$，取边长为$\varepsilon$的方格网。手工证明@thm:fefl-deformation对$T$成立。把曲线切成若干段，每段长度至多为$\varepsilon$；把每个切点移到最近的网格顶点，再沿网格边连接这些顶点。在$T = P + \partial R + S$中求出$\mathbf{M}(P)$、$\mathbf{M}(R)$和$\mathbf{M}(S)$的具体上界。
:::

::: exercise exr:fefl-centers {level=2}
设$u$在立方体$[-\frac12, \frac12]^n$中均匀分布，且$\lambda = 2 \max_i |u_i|$。这就是$m = n - 1$时$\lambda$的@eq:fefl-retraction。

1. 证明对于$n = 2$，$\frac1\lambda$的均值是$2$。
2. 证明$\lambda^{-(n-1)}$的均值为$n$。
3. $\lambda^{-n}$的平均值是多少？这说明把维度为$n$的流推到立方体边界时会发生什么？
:::

::: exercise exr:fefl-dust {level=2}
设$T_k$是从点$(\frac ik, \frac jk)$出发、沿方向$e_1$的$k^2$条长度为$k^{-2}$的线段之和，其中$1 \le i, j \le k$。计算$\mathbf{M}(T_k)$和$\mathbf{M}(\partial T_k)$，并求弱极限。为什么这不与@thm:fefl-closure矛盾？
:::

::: exercise exr:fefl-annulus {level=2}
设$S_1$和$S_2$是以$0$为圆心、半径分别为$1$和$2$的圆，位于$\mathbb{R}^3$中的平面$x_3 = 0$内，均取逆时针方向。

1. 求$[\![S_2]\!] - [\![S_1]\!]$的质量最小的填充，并证明它是唯一的。它的支撑集有一个洞。
2. 对$[\![S_2]\!] + [\![S_1]\!]$做同样的事。
:::

::: exercise exr:fefl-hull {level=2}
设$T$是维度$m \ge 1$的质量极小的流，$C$是$\operatorname{supp} \partial T$的凸包。假设$\operatorname{supp} T \not\subset C$。

1. 找一个单位向量$e$和一个数$a$，使得$f(x) = \langle e, x \rangle - a$在$C$上不超过$0$，且在$\lVert T \rVert(\{f > 0\}) > 0$上满足（相应不等式）。
2. 设$p(x) = x - \max(f(x), 0) \, e$。比较$\mathbf{M}(p_\# T)$与$\mathbf{M}(T)$，并证明$\nabla^E f = 0$在$E \cap \{f > 0\}$上几乎处处成立。
3. 用$T$关于$f$的切片，找出一个质量更小的填充。由此可得什么？
:::

::: exercise exr:fefl-catenoid {level=2 compute=true}
对$h = 0.5, 1, 1.1, 1.2, 1.3$列出$c$和面积@eq:fefl-catenoid的表格，其中$c$取$c \cosh \frac{h}{2c} = 1$的较大解。求猫皮面和两个圆盘面积相等的距离，以及解存在的最大距离。
:::

::: exercise exr:fefl-omega {level=2}
1. 计算$\frac12 \Omega^2$在$\mathbb{C}^2$中和$\mathbb{C}^3$中的值。求第二种形式的欧几里得范数，并与余质量比较。
2. 计算它在由$\partial_{x_1}, \partial_{y_1}, \partial_{x_2}, \cos \alpha \, \partial_{y_2} + \sin \alpha \, \partial_{x_3}$张成的平面上的值$\mathbb{C}^3$。
:::

::: exercise exr:fefl-lines {level=2}
设$D_1 = \{(z, 0) : |z| \le 1\}$和$D_2 = \{(0, w) : |w| \le 1\}$都是$\mathbb{C}^2$中的集合，并赋予自然定向。证明$[\![D_1]\!] + [\![D_2]\!]$和$[\![D_1]\!] - [\![D_2]\!]$是最小质量解。支撑是否在$0$附近构成一个曲面？
:::

::: exercise exr:fefl-code {level=2 compute=true}
设$c$为边长为$2$的立方体在同一个顶点处相交的三个面的和，其定向取立方体边界上的定向。用程序计算$c + Dy$的最小质量。再用三个投影手工证明这个值。
:::

::: exercise exr:fefl-unimodular {level=2}
设矩阵$D$的元素为$0$、$1$和$-1$，且每行至多有一个$1$、至多有一个$-1$。证明$D$是全幺模的。再证明：对每个非奇异的方阵子块$A$和每个整数向量$b$，$Ax = b$都有整数解。
:::

::: exercise exr:fefl-closure-one {level=3}
在$m = 1$的情形下，用曲线、不用切片证明@thm:fefl-closure。

1. 证明：维数为$1$、重数为整数的网格链$P$，是至多$\frac12 \mathbf{M}(\partial P)$条路径和若干闭路径之和。所有长度之和应为$\mathbf{M}(P)$。
2. 用@thm:fefl-deformation把$T_j$替换为网格链。按长度递减的顺序给第$j$条链的闭路径编号，并用 Arzelà–Ascoli 定理（@thm:asc-arzela-ascoli）对每条路径取极限。
3. 证明：去掉前$N$条闭路径后，其余闭路径对形式$\omega$的贡献，当$N \to \infty$时趋于$0$，且关于$j$一致。
:::

::: exercise exr:fefl-two-fillings {level=3}
对$h > 0$，设$S_h$为@ex:fefl-circles中定向相反的圈。

1. 设$T$是$S_h$的填充，具有最小质量，且满足$\mathbf{M}(T) < 2\pi$。证明：对几乎每个$t \in (0, h)$，都有$\langle T, x_3, t \rangle \ne 0$。
2. 设$g(s) = \lVert T \rVert( \{ |x_3 - \frac h2| < s \} )$。用@thm:fefl-isoperimetric证明：对$0 < s < \frac h2$，有$g(s) \ge \delta s^2$，其中常数$\delta > 0$不依赖于$h$和$T$。
3. 证明存在最小的$h$，使得两个圆盘的质量最小。再证明：对这个$h$，圈$S_h$有两种不同的最小质量填充。
:::

::: exercise exr:fefl-lean {level=3 lean=true}
设$A$是元素为整数的全幺模方阵，且行列式不为$0$。在 Lean 中证明$A^{-1}$的元素都是$0$、$1$或$-1$。使用`Matrix.IsTotallyUnimodular`。
:::

::: exercise exr:fefl-lagrangian {level=4 source=harveylawson1982}
在$\mathbb{C}^m = \mathbb{R}^{2m}$中，设$\phi$为$dz_1 \wedge \dots \wedge dz_m$的实部。证明$\phi$是一个校准。证明一个有向的$m$维平面$V$的值为$1$当且仅当$V = U(\mathbb{R}^m)$在给定方向下成立，其中$U$是行列式为$1$的酉矩阵。
:::

## 谈一谈

1. 肥皂膜、纸模型和整电流可以有相同的边界。它们各自把什么算作面积？
2. 校准用一个形式证明最小值。关于流量、割或价格，你在哪里见过其他这类证明？
3. 既然实数在计算机上更容易处理，为什么整数对取极限有帮助？

项目：在边长为$3$的立方体的棱上选一条闭路径。用程序求它的最佳填充，打印出形式$w$，并把两者都画出来。然后把这条路径的金属丝模型浸入肥皂水，进行比较。
