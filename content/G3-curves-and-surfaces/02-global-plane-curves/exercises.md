---
title: 练习
---

::: exercise exr:gpc-ellipse-vertices {level=1}
设$a > b > 0$。求逆时针运行的椭圆$x^2/a^2 + y^2/b^2 = 1$的有向曲率的最大值与最小值，以及其四个顶点处的密切圆半径。对于哪个椭圆，最大值是最小值的$4$倍？
:::

::: exercise exr:gpc-limacon-index {level=1}
用@ex:gpc-index-examples的方法，求蚶形线$(b + \cos t)(\cos t, \sin t)$、$0 \le t \le 2\pi$在$b = 2$时的旋转指数。画出$b = \frac12$和$b = 2$时的曲线，并标出切线水平的点。
:::

::: exercise exr:gpc-rounded-triangle {level=1}
设$P$为一个凸多边形，周长为$p$，面积为$a$，设$C_\rho$为到$P$距离不超过$\rho > 0$的所有点的集合的边界。它由与$P$各边平行的线段以及在各个顶点处半径为$\rho$的圆弧组成。

1. 通过累加各圆弧的夹角，证明$C_\rho$是$C^1$类的凸曲线，总曲率为$2\pi$。
2. 证明$C_\rho$的长度为$p + 2\pi\rho$，且围成的面积为$a + p\rho + \pi\rho^2$。
3. 验证当$P$为单位正方形时，不等式$C_\rho$成立。
:::

::: exercise exr:gpc-reflection-sign {level=2}
设$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$是平面的刚体运动，其中$Q$是正交$2 \times 2$矩阵。

1. 证明 $QJ = (\det Q)\,JQ$。
2. 证明曲线 $M \circ \boldsymbol{\beta}$ 的有向曲率为 $(\det Q)\,\kappa_s$。
3. 证明一条闭合曲线与其镜像的旋转指数相反。
:::

::: exercise exr:gpc-rectangle-ratio {level=2}
1. 证明一个边长为$a$和$b$的矩形具有等周比$\pi ab/(a + b)^2$，且当为正方形时该比值最大。
2. 证明：长度为$L$、围成面积为$A$的闭合曲线，不在任何半径小于$\sqrt{A/\pi}$的圆盘内，而在某个半径为$L/2$的圆盘内。
:::

::: exercise exr:gpc-closed-condition {level=2}
设$\kappa$是周期为$L$的连续函数，设$\boldsymbol{\beta}$是由@eq:gpc-rebuild定义的曲线，其中$s_0 = 0$。

1. 若$\boldsymbol{\beta}$以周期$L$闭合，则$\int_0^L \kappa\,ds$是$2\pi$的倍数。
2. 用$\kappa = 0$说明，第1部分中的条件并不能使$\boldsymbol{\beta}$闭合。
3. $\boldsymbol{\beta}$以周期$L$闭合当且仅当$\int_0^L \kappa\,ds = 2\pi n$，其中$n$为整数且$\int_0^L \mathbf{e}(\theta(s))\,ds = \mathbf{0}$。
4. 设 $\kappa(s) = 1 + c\cos s$，并设 $\lvert c \rvert < 1$ 和 $L = 2\pi$。证明 $\boldsymbol{\beta}$ 仅在 $c = 0$ 时闭合。使用 @lem:gpc-moment 和 @thm:gpc-four-vertex。
:::

::: exercise exr:gpc-parallel-curve {level=2}
设$\boldsymbol{\beta}$为长度为$L$、有向曲率为$\kappa_s$的卵形线，且设$r > 0$。距离为$r$的平行曲线为$\boldsymbol{\beta}_r = \boldsymbol{\beta} - r\,J\mathbf{T}$，位于卵形线外部。

1. 证明$\boldsymbol{\beta}_r$是正则曲线，速度为$1 + r\kappa_s$，有向曲率为$\kappa_s/(1 + r\kappa_s)$。
2. 证明$\boldsymbol{\beta}_r$的长度为$L + 2\pi r$。
3. 对于哪个$r$，内平行曲线$\boldsymbol{\beta} + r\,J\mathbf{T}$是正则的？
:::

::: exercise exr:gpc-curvature-bound {level=2}
1. 一条空间中的闭合曲线处处具有 $\kappa \le 1/R$。证明其长度至少为 $2\pi R$。
2. 一条闭合平面曲线属于$C^2$类，其旋转数为$n \ne 0$和$\lvert \kappa_s \rvert \le 1/R$。证明其长度至少为$2\pi R\lvert n \rvert$。
3. 证明两个界限均可达到。
:::

::: exercise exr:gpc-epicycle-proof {level=3}
设$k \ne 1$为整数，且$k \ne 0$，设$a > 0$满足$a\lvert k \rvert \ne 1$，且设$\boldsymbol{\gamma}(t) = e^{it} + a\,e^{ikt}$用复数表示法，对$0 \le t \le 2\pi$。

1. 证明$\boldsymbol{\gamma}$是正则的。
2. 其旋转指数为$1$若$a\lvert k \rvert < 1$，为$k$若$a\lvert k \rvert > 1$。
3. 哪一个索引对应$e^{-it} + 0.4\,e^{2it}$，是@fig:gpc-rotation的第四条曲线？
:::

::: exercise exr:gpc-hemisphere-sharp {level=3}
1. 找一条$S^2$上属于$C^1$类、长度为$2\pi$的闭合曲线，它不包含在任何开半球内。
2. 证明：一个闭合曲线位于$S^2$上，当且仅当它与每一个大圆相交，此时该曲线不包含于任何开半球面中。由此可得，一个位于$S^2$上的闭合曲线若与每一个大圆相交，则其长度至少为$2\pi$。
3. 用数值方法计算闭合空间曲线$(\cos t, \sin t, c\sin 2t)$在$c = 0.1$和$c = 1$时的总曲率，并与$2\pi$比较。
:::

::: exercise exr:gpc-wirtinger {level=3}
设$f(s) = \sum_{k=-N}^{N} c_k e^{iks}$和$g(s) = \sum_{k=-N}^{N} d_k e^{iks}$为具有复系数的三角多项式。

1. 展示帕塞瓦尔公式 $\frac{1}{2\pi}\int_0^{2\pi} \overline{f}\,g\,ds = \sum \overline{c_k}\,d_k$。
2. 证明魏尔廷格不等式：若$c_0 = 0$，则$\int_0^{2\pi} \lvert f' \rvert^2\,ds \ge \int_0^{2\pi} \lvert f \rvert^2\,ds$，当且仅当$f = c_1 e^{is} + c_{-1}e^{-is}$时取等。
3. 胡尔维茨证明了第1部分的公式对所有有界、可积且周期为$2\pi$的函数成立，其中求和换成傅里叶系数级数[@hurwitz1902，第1号]。假定这一结论成立。设$z(s) = x(s) + iy(s)$是$C^1$类、以单位速度运动、长度为$2\pi$的正向简单闭合曲线，其傅里叶系数为$c_k$。证明$z'$的系数为$ikc_k$，$\sum k^2\lvert c_k \rvert^2 = 1$，并且面积为$A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds = \pi\sum k\lvert c_k \rvert^2$。
4. 得出$A \le \pi$，它对$L = 2\pi$而言是@eq:gpc-isoperimetric，且仅当为圆时取等号。这是胡尔维茨的证明。
:::

::: exercise exr:gpc-limacon-vertices {level=3}
1. 设$\boldsymbol{\gamma}(t) = r(t)(\cos t, \sin t)$，其具有类$C^2$的$r > 0$。证明其有向曲率是$(r^2 + 2r'^2 - rr'')/(r^2 + r'^2)^{3/2}$。
2. 推导@eq:gpc-limacon-curvature，并推导@sec:gpc-four-vertex中的$d\kappa_s/dt$公式。
3. 证明对于$b > 2$，蚶线是一个有恰好四个顶点的卵形曲线，并求出这些顶点。对于$1 < b < 2$会怎样？
:::

::: exercise exr:gpc-rotation-compute {level=2 compute=true}
使用程序@alg:gpc-rotation-index在曲线$e^{it} + a\,e^{3it}$上对$a = 0.2$、$0.3$和$0.5$进行处理，采样点数为$2000$。将计算得到的索引与@exr:gpc-epicycle-proof对比。然后找出程序在多少个点（$100$）时首次出现失败，该失败发生在$a$附近的值，并说明原因。
:::

::: exercise exr:gpc-lean {level=2 lean=true}
具有$\kappa_s = 1$的圆在弧长$2\pi$之后闭合，其总曲率为$2\pi$。在Mathlib中，`∫ s in a..b, f s`是`f`在$[a, b]$上的积分，且`Real.pi`等于$\pi$。完成对该陈述背后三个积分的证明。

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  sorry
```

前两个积分与@eq:gpc-rebuild有何关系？
:::

::: lean exr:gpc-lean
:::

::: exercise exr:gpc-hopf-paper {level=4 source=hopf1935}
阅读霍普夫关于乌尔拉夫定理（Umlaufsatz）的论文第1号和第2号内容[@hopf1935]。霍普夫证明了对于以某点为中心的星形集上的映射，存在提升。将他的证明与@thm:gpc-lifting的证明进行比较，并说明他的三角形以及从最低点出发的部分如何与@thm:gpc-hopf的证明相吻合。霍普夫将该定理归功于谁？他将首次明确陈述并给出证明的荣誉授予了谁？
:::

::: exercise exr:gpc-whitney-paper {level=4 source=whitney1937}
阅读惠特尼的论文[@whitney1937]。陈述他关于只含简单自交点的曲线的定理1和定理2，并说明定理2如何得出@thm:gpc-hopf。在八字形和@ex:gpc-index-examples中的蚶形曲线上检验定理2。
:::

::: exercise exr:gpc-hurwitz-paper {level=4 source=hurwitz1902}
阅读 Hurwitz 的论文 [@hurwitz1902] 的第 2 号和第 6 号内容。用@exr:gpc-wirtinger中的记号，将公式$L^2$和面积$F$表示为傅里叶系数的函数。他的第 2 号内容的证明适用于哪些曲线？第 6 号内容又补充了什么？
:::

::: exercise exr:gpc-four-vertex-survey {level=4 source=deturck2006}
阅读 DeTurck、Gluck、Pomerleano 和 Vick 的调查报告@deturck2006第1至第3节。解释 Osserman 对四顶点定理的证明：为何曲线至少与它的最小外接圆在两个点或一段弧上相交，以及每一段如何给出两个顶点？将其使用圆的方法与证明@thm:gpc-four-vertex中使用直线的方法进行比较。
:::
