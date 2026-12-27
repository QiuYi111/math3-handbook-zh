---
title: 练习
---

::: exercise exr:msf-helicoid {level=1}
设$\mathbf{x}(u, v) = (v\cos u, \ v\sin u, \ cu)$，其中$c \ne 0$，这是螺旋面的直纹坐标图。

1. 证明 $E = v^2 + c^2$、$F = 0$ 和 $G = 1$。
2. 求单位法向量，并证明$e = g = 0$和$f = c/\sqrt{v^2 + c^2}$，两者可以相差同一个符号。
3. 证明$H = 0$和$K = -c^2/(v^2 + c^2)^2$。$\lvert K \rvert$在哪一点最大？
:::

::: exercise exr:msf-catenoid-isothermal {level=1}
设$\mathbf{x}(u, z) = \big( a\cosh(z/a)\cos u, \ a\cosh(z/a)\sin u, \ z \big)$，其中$a > 0$。

1. 求$E$、$F$和$G$，并证明该坐标图仅在$a = 1$时为等温坐标图。
2. 填入$z = av$。证明新图表具有$E = G = a^2\cosh^2 v$和$F = 0$。
3. 对于哪种变化$z = \zeta(v)$，一般旋转曲面的坐标图@eq:msf-revolution是等温的？将条件写成关于$\zeta$的微分方程。
:::

::: exercise exr:msf-scherk-graph {level=1}
设$h$为正方形$Q = (-\pi/2, \pi/2)^2$上的谢尔克函数@eq:msf-scherk。

1. 证明 $h(y, x) = -h(x, y)$ 和 $h(-x, y) = h(x, -y) = h(x, y)$。
2. 证明$h = 0$在$Q$的两条对角线上都成立，因此该图形包含两条直线。求原点处的切平面。
3. 求$h(x, y)$当$(x, y)$趋近于每条边的中点，以及沿对角线趋近于一个顶点时的极限。
:::

::: exercise exr:msf-catenoid-harmonic {level=2}
1. 证明$\mathbf{c}(u, v) = (\cosh v\cos u, \ \cosh v\sin u, \ v)$的三个坐标是调和的。
2. 圆柱图$(\cos u, \sin u, v)$是等温的。求$\Delta\mathbf{x}$和$H$，并验证@eq:msf-laplace。
3. 设$\mathbf{x}$为绕$z$轴旋转、第三坐标为$z = \zeta(v)$的旋转曲面的一个等温坐标图。证明$\mathbf{x}$是极小曲面当且仅当$\zeta$是仿射函数，并用@exr:msf-catenoid-isothermal再次求出所有旋转极小曲面。
:::

::: exercise exr:msf-catenoid-data {level=2}
设$w = u + iv$，并设$\mathbf{c}$为@exr:msf-catenoid-harmonic的悬链面坐标图。

1. 证明@eq:msf-phi的$\mathbf{c}$等于$\phi = (-\sin w, \ \cos w, \ -i)$，其中$\sin w$和$\cos w$由其幂级数给出。
2. 设$\phi$满足@eq:msf-isotropic，且$\phi_1 - i\phi_2 \ne 0$。证明由$f = \phi_1 - i\phi_2$和$g = \phi_3/f$经@eq:msf-weierstrass可还原出$\phi$。
3. 证明悬链面具有$f = -ie^{-iw}$和$g = e^{iw}$，且@eq:msf-normal给出$\mathbf{c}$的一个单位法向量。
4. @prop:msf-curvature-data的证明只用到$\partial_u g = g'$和$\partial_v g = ig'$，而它们对$g = e^{iw}$也成立。由@eq:msf-curvature求悬链面的$K$，并求其总曲率。
:::

::: exercise exr:msf-critical-distance {level=2}
1. 证明$\tau(t) = t/\cosh t$在$[0, t^*]$上递增，在$[t^*, \infty)$上递减，其中$t^*$是$t\tanh t = 1$的正根。求$\tau(0)$，并求$\tau$在无穷处的极限。
2. 推导出@sec:msf-plateau中关于经过半径为$1$、高度为$\pm c$的两个环的悬链面个数的结论。
3. 两个半径为$R$的环相距$\ell$。仅当$\ell \le 2c^* R \approx 1.3255 \, R$成立时，才存在一个悬链面连接它们。
4. 在$c = c^*$处，两个悬链面相交。证明$a^* = c^*/t^*$满足$a^* = 1/\cosh t^*$，并求腰部半径$a^*$。
:::

::: exercise exr:msf-graph-equation {level=2}
设$h$在开集$V$上光滑，且满足$p = h_x$、$q = h_y$、$W = \sqrt{1 + p^2 + q^2}$，令$M$为@eq:msf-minimal-equation的左侧。

1. 证明 $W^3 \big( \partial_x(p/W) + \partial_y(q/W) \big) = M$。
2. 设$D$为一个圆盘，且$\overline D \subseteq V$，设$\psi$在$D$的边界附近光滑且满足$0$，且$J(s) = \iint_D \sqrt{1 + (h_x + s\psi_x)^2 + (h_y + s\psi_y)^2} \, dx \, dy$。证明$J'(0) = -\iint_D \psi \operatorname{div}(\nabla h / W) \, dx \, dy$。
3. 推导：对所有这样的$\psi$，$J'(0) = 0$成立，当且仅当$h$在$D$上的图像是极小曲面。与@cor:msf-critical比较：本题使用了哪些变分？
:::

::: exercise exr:msf-catenoid-proof {level=3}
本题证明@thm:msf-catenoid的主要步骤，不涉及解的唯一性。

1. 设$\rho > 0$在某个区间上满足$\rho\rho'' = 1 + \rho'^2$。证明$\rho/\sqrt{1 + \rho'^2}$为常数。
2. 称这个常数为$a$。证明$a > 0$，并在该区间上证明$\rho' = \pm\sqrt{\rho^2 - a^2}/a$。
3. 证明$\rho = a$在至多一个点上成立。在该点附近将变量分离，并证明$\rho = a\cosh((z - b)/a)$在整个区间上成立。
4. 证明平面$z = 0$与悬链面无法拼接成一个连通的旋转极小曲面，且该论证不依赖于证明中的第二步。
:::

::: exercise exr:msf-no-compact-proof {level=3}
本题通过曲率给出@thm:msf-no-compact的证明。

1. 设$S$为紧集，设$\mathbf{p}_0 \in S$到原点的距离最大，为$R$。证明在$\mathbf{p}_0$处的切平面垂直于$\mathbf{p}_0$。
2. 设$\alpha$是$S$中速度为1的曲线，且$\alpha(0) = \mathbf{p}_0$。利用$\lVert \alpha(s) \rVert^2 \le R^2$证明$\langle \alpha''(0), \mathbf{p}_0 \rangle \le -1$。
3. 推导：对于$\mathbf{p}_0$处的法向量$N = -\mathbf{p}_0/R$，所有法曲率都至少为$1/R$，且$K(\mathbf{p}_0) \ge 1/R^2$。
4. 以@prop:msf-nonpositive结束。
:::

::: exercise exr:msf-gauss-map-proof {level=3}
设$\mathbf{x}$是由Weierstrass数据$(f, g)$给出的曲面，并令$N = \boldsymbol{\sigma} \circ g$如@sec:msf-gauss-map。本题不用主曲率，就在这些曲面上证明@thm:msf-gauss-map-conformal。

1. 证明映射$(u, v) \mapsto (\operatorname{Re} g, \operatorname{Im} g)$把所有长度乘以$\lvert g' \rvert$，并在$g' \ne 0$处保持角度。
2. 证明作为$(u, v)$上的映射，$N \circ \mathbf{x}$是共形的，其因子为$2\lvert g' \rvert/(1 + \lvert g \rvert^2)$；且$\mathbf{x}$是共形的，其因子为$\lambda$。
3. 推导出@eq:msf-gauss-conformal，其中$-K$等于两个因子之商的平方。
4. 证明$N$会反转定向：切平面的基$dN(\mathbf{x}_u)$、$dN(\mathbf{x}_v)$相对于基$\mathbf{x}_u$、$\mathbf{x}_v$具有相反的定向，这里以$N$为参照。
:::

::: exercise exr:msf-associate-isometry {level=3}
设$\mathbf{x}$为开圆盘上的等温极小坐标图，其$\phi$由@eq:msf-phi给出，并设$\mathbf{x}_t$为其关联族，如@prop:msf-associate-family所述。记$e$、$f$、$g$为$\mathbf{x}$的第二基本形式的系数，$e_t$、$f_t$、$g_t$为$\mathbf{x}_t$的第二基本形式的系数。

1. 证明 $\langle \partial_u \phi, N \rangle = e - if$，并证明 $g = -e$。
2. 推导出$e_t - if_t = e^{it}(e - if)$。对于共轭曲面，即$t = \pi/2$的情形，证明$e_{\pi/2} = f$和$f_{\pi/2} = -e$。
3. 证明$\mathbf{x}$的曲率线是共轭曲面的渐近线，反之亦然。
4. 对@eq:ffm-family中的悬链面和螺旋面验证第3部分：螺旋面上的哪些曲线对应于悬链面的子午线和纬线？
:::

::: exercise exr:msf-lagrange-source {level=4 source=lagrange1760}
阅读拉格朗日1760年关于给定边界的最小面积曲面的论文中的有关部分[@lagrange1760]。他把面积写成$\iint \sqrt{1 + p^2 + q^2} \, dx \, dy$，其中$p = h_x$、$q = h_y$、$W = \sqrt{1 + p^2 + q^2}$，并把面积取临界值的条件写成一个微分形式满足的条件。

1. 证明@exr:msf-graph-equation的散度形式$\partial_x (p/W) + \partial_y (q/W) = 0$说明形式$(q \, dx - p \, dy)/W$是闭的。与拉格朗日文中的条件作比较。
2. 拉格朗日只找到了平面。证明$h(x, y) = \arctan(y/x)$在半平面$x > 0$上满足@eq:msf-minimal-equation，并指出它的图像是什么。
3. 解释为什么$h$不能延拓为$\mathbb{R}^2$去掉原点上的解，并与@thm:msf-bernstein作比较。
:::

::: exercise exr:msf-meusnier-source {level=4 source=meusnier1785}
Meusnier于1785年证明悬链面和螺旋面是极小曲面[@meusnier1785]。他对悬链面的论证用到了轮廓曲线的曲率半径。

1. 对于悬链线$r = a\cosh(z/a)$，证明在某一点处的曲率半径等于该点到轴线的法线段长度。
2. 用Meusnier定理说明：曲面沿纬线方向的法曲率等于这个长度的倒数，并推导出$k_1 = -k_2$。
3. 设$h(x, y) = F(r)$，其中$r = \sqrt{x^2 + y^2}$。证明当且仅当$(rF'/\sqrt{1 + F'^2})' = 0$时，该图形是极小曲面，并对$r > a$求出$F(r) = a\operatorname{arcosh}(r/a)$。
:::

::: exercise exr:msf-douglas-source {level=4 source=douglas1931}
Douglas于1931年通过极小化一个比面积更简单的泛函解决了Plateau问题[@douglas1931]。对于从闭圆盘到$\mathbb{R}^3$的映射$\mathbf{x}$，令$D(\mathbf{x}) = \frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$。

1. 证明 $A(\mathbf{x}) \le D(\mathbf{x})$，当且仅当 $E = G$ 和 $F = 0$ 几乎处处成立。
2. 证明对每个圆盘的共形微分同胚$m$，有$D(\mathbf{x} \circ m) = D(\mathbf{x})$；而面积对所有微分同胚都相同。
3. Douglas固定了圆周上三个点的像。解释为什么第2部分的不变性使得这一条件成为必要，以及为什么如果每个曲面都有等温坐标，则$D$的极小化子是等温的。
:::

::: exercise exr:msf-costa-source {level=4 source=costa1984}
阅读Costa 1984年的论文[@costa1984]，以及Jorge和Meeks的公式[@jorge1983]。具有有限总曲率的完备极小曲面是一个紧致曲面$\overline M$，其亏格为$\gamma$，并去掉$r$个点，这些点称为它的端。每个端有重数$I_j \ge 1$，且对于无自交的端有$I_j = 1$。Jorge和Meeks证明了
$$ \iint K \, dA = 2\pi \Big( 2 - 2\gamma - \sum_{j=1}^r (I_j + 1) \Big) . $$

1. 对平面、悬链面和Enneper曲面验证该公式，其中Enneper曲面的端具有重数$3$。
2. 证明一个无自交的曲面的总曲率为$-4\pi(\gamma + r - 1)$，并求其高斯映射的次数为@sec:msf-gauss-map。
3. Costa曲面的亏格为$1$，有三个无自交的端。求其总曲率和其高斯映射的度数。
:::

::: exercise exr:msf-relax-compute {level=3 compute=true}
设框架为函数$x^2 - y^2$在正方形$[-1, 1]^2$边界上的图像。

1. 证明调和函数$x^2 - y^2$具有这些边界值，并且它不满足@eq:msf-minimal-equation。
2. 以$n = 16$、$32$和$64$运行`Relax`，从$0$内部开始，直到最大变化小于$10^{-10}$。求结果与$x^2 - y^2$的最大差值，以及差值出现的位置。
3. 利用框架的对称性，可证明最小图具有 $h(0, 0) = 0$ 和 $h(y, x) = -h(x, y)$。
4. 部分2的差值随着$n$增大是否收敛？结果对差值的误差有何说明？
:::

::: exercise exr:msf-lean {level=2 lean=true}
@thm:msf-catenoid的证明验证了悬链线满足$\rho\rho'' = 1 + \rho'^2$，且在$\cosh^2 - \sinh^2 = 1$中成立，该恒等式在Mathlib中记为`Real.cosh_sq_sub_sinh_sq`。完成对恒等式的证明以及$\rho'$的公式推导。

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  sorry
```

第一部分是$\rho\rho''$的展开形式，因为$\rho'' = \cosh(z/a)/a$。Mathlib 中也把调和函数表示为`InnerProductSpace.HarmonicOnNhd`。在 Mathlib 中，除了这些之外，@thm:msf-harmonic还需要什么条件？
:::

::: lean exr:msf-lean
:::
