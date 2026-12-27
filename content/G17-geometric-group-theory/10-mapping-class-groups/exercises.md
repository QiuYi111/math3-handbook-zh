---
title: 练习
---

::: exercise exr:mcgs-slopes {level=1}
计算环面上斜率$\frac12, \frac34$、$\frac25, -\frac13$和$\frac58, \frac35$的几何相交数。
:::

::: exercise exr:mcgs-diagonal-twist {level=1}
设$c$是环面上斜率为$\frac11$的曲线。根据@eq:mcgs-transvection计算$T_c$的矩阵，再根据$c = T_a(b)$用@eq:mcgs-conjugation重新计算一次。
:::

::: exercise exr:mcgs-finite-order {level=1}
下列矩阵$\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$、$\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$和$\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$中，哪些具有有限阶？它们的阶数是多少？
:::

::: exercise exr:mcgs-regions {level=1}
$S_2$上的两条紧致曲线相交$n \geq 1$次，并把曲面分割成圆盘。共有多少个圆盘？证明每个圆盘有偶数条边，至少有$4$条，且$n \geq 3$。当$n = 4$时，所有圆盘的边数之和是多少？
:::

::: exercise exr:mcgs-conjugation {level=2}
设$f \colon S \to S$是反转定向的同胚。证明$fT_af^{-1} = T_{f(a)}^{-1}$。找出环面的一个反射，使得你可以用矩阵验证这个结论。
:::

::: exercise exr:mcgs-conjugate-twists {level=2}
设$i(a, b) = 1$。不借助@prop:mcgs-change证明$T_a$与$T_b$共轭。借助@lem:mcgs-connected推出，当$g \geq 1$时，所有关于非分离曲线的扭动在$\operatorname{Mod}(S_g)$中共轭。
:::

::: exercise exr:mcgs-orders {level=2}
证明$\mathrm{SL}(2, \mathbb{Z})$中元素的有限阶为$1, 2, 3, 4$和$6$。把每种阶的一个元素写成$T_a$与$T_b$的乘积。
:::

::: exercise exr:mcgs-pants {level=2}
一条裤子$R$是一个有两个洞的圆盘。证明$\operatorname{Mod}(R) \cong \mathbb{Z}^3$，它由关于三个边界圆圈$d_0, d_1, d_2$的扭动生成。*提示*：你可以使用这样一个事实：在$R$中从$d_0$到$d_1$的嵌入弧是唯一的，这里的唯一指在端点沿圆圈滑动的痕同伦意义下唯一。
:::

::: exercise exr:mcgs-free {level=3}
设$a, b$为满足$n = i(a, b) \geq 2$的曲线。用乒乓论证证明$T_a$和$T_b$是一个自由群的一组基。*提示：* 利用满足$i(c, a) > i(c, b)$的曲线$c$的同痕类，以及满足$i(c, a) < i(c, b)$的曲线的同痕类。
:::

::: exercise exr:mcgs-centre {level=3}
证明当$g \geq 3$时，$\operatorname{Mod}(S_g)$的中心是平凡的。使用一组不相交的曲线把$S_g$剪成若干条裤子，并使用@exr:mcgs-pants。
:::

::: exercise exr:mcgs-braids {level=3}
设$D$是单位圆盘，其内部有$n$个标记点$P$（是开圆盘，所以也就是平面）。证明$\operatorname{Mod}(D)$同构于@prop:covr-braids上的辫群$B_n = \pi_1(\operatorname{UConf}_n(\operatorname{int} D), P)$。可以用以下事实：对$n$点集的回路$P_t$，存在$D$上的同胚$h_t$，它们固定边界，并满足$h_0 = \mathrm{id}$和$h_t(P) = P_t$。对于连续族的回路，这些同胚可以连续地选取。
:::

::: exercise exr:mcgs-humphries {level=4 source=humphries1979}
设$g \geq 3$。把利克里希定理视为已知：关于$a_1, \dots, a_g$、$b_1, \dots, b_g$、$c_1, \dots, c_{g-1}$的扭动生成$\operatorname{Mod}(S_g)$，其中$a_i, b_i$如@fig:mcgs-curves所示，$c_i$如@fig:mcgs-chain所示。曲线$b_i, c_i, b_{i+1}$共同围成一条裤子。证明关于所有$a_i$、所有$c_i$、$b_1$和$b_2$的扭动已经足够。*提示*：找出关于$a_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}$的扭动的一个乘积$h$，使得$h(b_i) = b_{i+2}$。
:::

::: exercise exr:mcgs-growth {level=2 compute=true}
从带有一个标记点的环面上的曲线$a$开始。应用$1000$次随机选择的一种映射$T_a, T_a^{-1}, T_b, T_b^{-1}$。追踪曲线在$\mathbb{Z}^2$中的类，并在每次$100$步后打印$i(\cdot, a)$的数字位数。增长是指数的吗？
:::

::: exercise exr:mcgs-lean {level=2 lean=true}
陈述并用 Lean 证明$T_a$和$T_b$在@eq:mcgs-torus-twists中关于$\mathbb{Z}$的辫子关系，以及$(T_aT_b)^6 = 1$。
:::
