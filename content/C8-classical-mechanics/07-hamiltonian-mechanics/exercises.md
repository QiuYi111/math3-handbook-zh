---
title: 练习
---

::: exercise exr:hmec-polar {level=1}
质量为$m$的质点在平面中运动，势能为$U(r)$。从极坐标下的$L$开始。求$p_r$、$p_\theta$和$H$，并写出哈密顿方程。哪个动量是常数？
:::

::: exercise exr:hmec-shifted-quadratic {level=1}
设 $a > 0$。求 $f(v) = \frac12av^2 + bv$ 在 $\mathbb{R}$ 上的勒让德变换。再次进行变换并比较结果。
:::

::: exercise exr:hmec-natural {level=1}
由能量函数$E = \sum v^i\,\partial L/\partial v^i - L$证明：对自然系统，$H = T + U$。然后求$E$在$L = T_2 + T_1 - U$下的值，其中$T_2$是关于$v$的二次型，$T_1$关于$v$线性。
:::

::: exercise exr:hmec-half-time {level=1}
对阻尼摆$q' = p$、$p' = -\sin q - 0.2p$，经过多长时间，一个状态区域的面积变成初始值的一半？答案是否依赖于所选的区域？
:::

::: exercise exr:hmec-involution {level=2}
设$f \colon \mathbb{R} \to \mathbb{R}$是$C^2$类函数，且$f'' > 0$，并设$f'$取遍所有实数。定义$g(p) = pv - f(v)$，其中$f'(v) = p$。用求导证明$g'(p) = v$和$g''(p) = 1/f''(v)$。再证明：对$g$用同一公式，得到$f$。
:::

::: exercise exr:hmec-charge {level=2}
写出@eq:hmec-magnetic的哈密顿方程，其中势可能依赖$t$。证明由它们得到$m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$。
:::

::: exercise exr:hmec-levels {level=2}
描述柱面$T^*S^1$上所有实数$E$对应的集合$\{\frac12p^2 - \cos q = E\}$。每个集合含几条轨道？
:::

::: exercise exr:hmec-linear {level=2}
设$S$是常值对称$2n \times 2n$矩阵。求$H$，使哈密顿方程为$\mathbf{x}' = JS\mathbf{x}$。证明$\operatorname{tr}(JS) = 0$，并证明流$e^{tJS}$的行列式为$1$。
:::

::: exercise exr:hmec-linear-term {level=2}
设$L = \frac12\lvert v\rvert^2 + A(q) \cdot v$在$\mathbb{R}^n$上，其中$A \colon \mathbb{R}^n \to \mathbb{R}^n$是光滑映射。求勒让德映射和$H$。证明沿运动有$q'' = (DA^{\mathsf T} - DA)q'$。如果$A = \nabla\chi$，运动是什么？
:::

::: exercise exr:hmec-scaling {level=2}
设$H = \frac12(p^2 + \nu^2q^2)$，其中$\nu > 0$。求$a > 0$，使$F(q, p) = (aq, p/a)$把$H$的运动变成$\frac12\nu(q^2 + p^2)$的运动。求能量为$E$的轨道内部的面积，并与周期比较。
:::

::: exercise exr:hmec-equations {level=3}
用微分证明@thm:hmec-hamilton-equations的第1部分和第3部分。由$H = \sum p_iv^i - L$在变量$(t, q, v)$中计算$dH$，其中$p_i$表示$\partial L/\partial v^i$。再把它与变量$(t, q, p)$中的$dH$比较。
:::

::: exercise exr:hmec-recurrence {level=3}
证明：对体积为$1$的环面$D = \mathbb{R}^d/\mathbb{Z}^d$，以及满足$\lvert \det D\Phi\rvert = 1$的$C^1$类单射$\Phi \colon D \to D$，@thm:hmec-poincare-recurrence成立。然后设$\Phi(x) = x + \alpha$是平移。证明：对每个$x$，都存在$k_1 < k_2 < \cdots$，使$\Phi^{k_i}(x) \to x$。
:::

::: exercise exr:hmec-liouville {level=3}
设$H(t, q, p)$在$\mathbb{R} \times G$上光滑，$G \subseteq \mathbb{R}^{2n}$是开集。设$X(t)$是$\Phi_{t,s}$在点$z$处的导数。写出变分方程（@def:dep-variational），其中矩阵$S(t)$由$H$的二阶导数构成。证明$X^{\mathsf T}JX = J$和$\det X = 1$，并由此推出紧致若尔当可测集情形的@thm:hmec-liouville第2部分。
:::

::: exercise exr:hmec-damped {level=3}
用更强的形式证明@prop:hmec-damped。设$X(t) = D\Phi_t(z)$是系统@eq:hmec-damped的解。证明$X^{\mathsf T}JX = e^{-ct}J$，即$\Phi_t^*\,\omega = e^{-ct}\omega$。由此推出体积的因子。
:::

::: exercise exr:hmec-liouville1838 {level=4 source=liouville1838}
刘维尔研究了一个阶数为$n$的方程$x^{(n)} = P(t, x, x', \dots, x^{(n-1)})$。它的解$x(t; a_1, \dots, a_n)$含有$n$个常数。设$u(t)$是以$\partial x^{(i-1)}/\partial a_k$为第$i$行第$k$列元素的行列式。

1. 证明$u' = u\,\partial P/\partial x^{(n-1)}$，其中$P$的导数沿解求。
2. 若$P$不包含$x^{(n-1)}$，则$u$为常数；若常数是$x, x', \dots, x^{(n-1)}$在时刻$t_0$的取值，则$u = 1$。
3. 设$mq'' = F(t, q)$。由此推出：这些运动保持$q$与$p = mq'$所成平面内的面积。
:::

::: exercise exr:hmec-poincare1890 {level=4 source=poincare1890}
在其关于三体问题的论文中，庞加莱把体积为$0$的状态集合称为例外集合。取$D$和$\Phi$如@thm:hmec-poincare-recurrence，设$K \subseteq D$为一个闭立方体。设$A$为满足$x \in K$且对所有$k \ge 1$都有$\Phi^k(x) \notin K$的点的集合。

1. 证明集合$A, \Phi(A), \Phi^2(A), \dots$两两不相交。
2. 证明$A$的每个紧致若尔当可测子集的体积为$0$。
3. 设 $h \ge 1$。证明满足 $\Phi^k(x) \notin K$ 对所有 $k \ge h$ 的点集 $x \in K$ 也具有相同性质。
:::

::: exercise exr:hmec-compute {level=2 compute=true}
将圆的 $2000$ 点关于 $(0, 1.4)$ 以半径 $0.5$ 沿 $q' = p$、$p' = -\sin q$ 的流动运动到时间 $5$。计算多边形的面积，并验证其与 $\pi/4$ 到 $10^{-4}$ 一致。然后加入摩擦项 $-0.2p$，并与 $e^{-1}\pi/4$ 比较。
:::

::: exercise exr:hmec-lean {level=2 lean=true}
在 Mathlib 中，群 `Matrix.symplecticGroup`由矩阵 $A$构成，且满足 $AJA^{\mathsf T} = J$。用 Lean 证明这样的实矩阵的行列式是单位元。对于 $2 \times 2$个元素满足 $A^{\mathsf T}JA = J$的矩阵，其行列式为 $1$。
:::
