---
title: 练习
---

::: exercise exr:egr-sphere-symbols {level=1}
设$\mathbf{x}(u, v) = r(\cos v\cos u, \cos v\sin u, \sin v)$是半径为$r$的球面的坐标图，其中$-\pi/2 < v < \pi/2$。

1. 求 $E$、$F$、$G$，并证明唯一不为零的克里斯托费尔符号是 $\Gamma^2_{11} = \sin v\cos v$ 和 $\Gamma^1_{12} = -\tan v$。
2. 证明@eq:egr-gauss可得$K = 1/r^2$。
3. 再用@eq:egr-orthogonal求一次$K$。
:::

::: exercise exr:egr-half-plane-symbols {level=1}
设半平面$v > 0$上有$E = G = 1/v^2$和$F = 0$，如@ex:egr-half-plane。

1. 求六个克里斯托费尔符号。
2. 验证 @eq:egr-gauss 是否得到 $K = -1$。
3. 证明度量 $du^2 + e^{2u}\,dv^2$ 在 $\mathbb{R}^2$ 上具有 $K = -1$。证明代换 $w = e^{-u}$ 可将其变为 $(dv^2 + dw^2)/w^2$ 在 $w > 0$ 上的形式。
:::

::: exercise exr:egr-parabolic {level=1}
设$\mathbf{x}(u, v) = (u^2 - v^2, 2uv, 0)$为坐标图，其中$u > 0$，它是平面一个开集上的坐标图。

1. 证明 $E = G = 4(u^2 + v^2)$ 和 $F = 0$。
2. 求六个克里斯托费尔符号。它们为零吗？
3. 用@eq:egr-isothermal证明$K = 0$。
:::

::: exercise exr:egr-torus-brioschi {level=2}
设$E = (A + R\cos v)^2$、$F = 0$、$G = R^2$是@eq:gmap-torus中环面的度量，其中$A > R > 0$。

1. 使用@eq:egr-orthogonal求出$K$，并与@eq:gcv-torus比较。
2. 再用@eq:egr-brioschi求一次$K$。展开两个行列式，可得$K = -\varphi''/(\varphi G)$，其中$\varphi(v) = A + R\cos v$。
3. 托勒斯上的哪些圆满足$K = 0$？用@thm:egr-theorema-egregium证明：托勒斯上任何与圆$v = 0$相交的开集，都不局部等距于平面的开集。
:::

::: exercise exr:egr-codazzi-revolution {level=2}
设$\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$，其中$\varphi > 0$，$\varphi'^2 + \psi'^2 = 1$，如@prop:gcv-revolution。

1. 证明坐标图的法向量满足$e = -\varphi\psi'$、$f = 0$和$g = \varphi''\psi' - \varphi'\psi''$。
2. 在@ex:egr-revolution下，证明@eq:egr-codazzi的第一行就是方程$\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$。它为什么成立？
3. 证明@eq:egr-codazzi的第二行说明了$0 = 0$。
:::

::: exercise exr:egr-flat-metrics {level=2}
对每个度量，只根据该度量证明$K = 0$。再验证坐标图实现了它。

1. $E = 1$，$F = \cos\alpha$，$G = 1$，其中$0 < \alpha < \pi$为常数；坐标图为$(u + v\cos\alpha, \ v\sin\alpha, \ 0)$。
2. $E = 1$，$F = 0$，$G = u^2$，其中$u > 0$；圆锥的坐标图为$u\big(\sin a\cos(v/\sin a), \ \sin a\sin(v/\sin a), \ \cos a\big)$，其中$0 < a < \pi/2$为常数。
3. $E = G = e^{2u}$，$F = 0$，坐标图为$(e^u\cos v, \ e^u\sin v, \ 0)$。
:::

::: exercise exr:egr-log-helicoid {level=2}
本题用第6章的公式验证@prop:egr-same-k-not-isometric。

1. 曲面$S_1$是$h(x, y) = \frac12\log(x^2 + y^2)$的图像。用@prop:gcv-graph证明：在$r = \sqrt{x^2 + y^2}$对应的点上，$K = -1/(1 + r^2)^2$。
2. 对螺旋面坐标图$\mathbf{y}$，证明$e = g = 0$和$f = -1/\sqrt{1 + u^2}$，并用@thm:gcv-formulas求$K$。
3. 求曲线$v = 0$在两个曲面上从$u = 1$到$u = 2$的长度。$\sqrt{1 + u^2}/u$的一个原函数是$\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)$。@prop:egr-same-k-not-isometric的证明表明，局部等距会将这条曲线映到螺旋面的一条曲线$v = b$上，且两者的$u$范围相同。为什么这不可能？
:::

::: exercise exr:egr-isothermal-gauss {level=3}
设$E = G = \lambda$和$F = 0$，并设$a = \lambda_u/(2\lambda)$和$b = \lambda_v/(2\lambda)$。

1. 证明 $\Gamma^1_{11} = \Gamma^2_{12} = a$、$\Gamma^2_{22} = \Gamma^1_{12} = b$、$\Gamma^1_{22} = -a$ 和 $\Gamma^2_{11} = -b$。
2. 证明@eq:egr-gauss的左边等于$a_u + b_v$。这就无需布里奥希公式即可证明@eq:egr-isothermal。
3. 证明对每一个$\lambda$，式@eq:egr-gauss-f成立。
4. 求单位圆盘上度量$4(du^2 + dv^2)/(1 - u^2 - v^2)^2$的$K$，并与@ex:egr-sphere-stereo比较。
:::

::: exercise exr:egr-gradient-k {level=3}
$K$的梯度是切向量$\nabla K$，使得对每个切向量$\mathbf{w}$，都有$\langle \nabla K, \mathbf{w} \rangle = dK(\mathbf{w})$。

1. 在坐标图中证明
$$ \lVert \nabla K \rVert^2 = \frac{G K_u^2 - 2F K_u K_v + E K_v^2}{EG - F^2} , $$
并推出$\lVert \nabla K \rVert$是内在性质。
2. 在@prop:egr-same-k-not-isometric的两个曲面上，计算$\lVert \nabla K \rVert^2$作为$u$的函数。
3. 利用这一结果，给出另一个证明：没有开集$S_1$局部等距于开集$S_2$。
:::

::: exercise exr:egr-constant-principal {level=3}
设$\mathbf{x}$是坐标图，满足$F = f = 0$（如@ex:egr-codazzi-lines），并假设$k_1 = e/E$是常数$c \ne 0$，且在所有点处$k_2 \ne k_1$。

1. 证明 $E_v = 0$。
2. 证明沿每条曲线$v = v_0$，$\mathbf{x} + \mathbf{N}/c$为常数。
3. 更换$u$，使$E = 1$。证明沿每条曲线$v = v_0$，$\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$，其中$\mathbf{m}$是第2部分中的常点。由此推出这些曲线是半径为$1/\lvert c \rvert$的圆弧。
4. @eq:gmap-torus的托勒斯上哪个主曲率是常数？第3部分给出的是哪些圆？
:::

::: exercise exr:egr-normal-mixed {level=3}
本题证明@thm:egr-codazzi之后的断言：$\mathbf{N}$的混合导数不会给出新内容。

1. 用$\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$、$\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$和@eq:egr-frame证明
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_u \rangle = f_u - e_v + e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} . $$
2. 用同样的方法求$\langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle$。
3. 证明在每个坐标图中$\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = \langle \mathbf{N}_{vu}, \mathbf{N} \rangle$。推出$\mathbf{N}_{uv} = \mathbf{N}_{vu}$等价于@eq:egr-codazzi。
:::

::: exercise exr:egr-gauss1827 {level=4 source=gauss1827}
高斯在其《Disquisitiones》第11节[@gauss1827]中，用坐标$p$、$q$把线元写成$ds^2 = E\,dp^2 + 2F\,dp\,dq + G\,dq^2$。他由下式求出曲率度量$k$：
$$ \begin{aligned} 4(EG - F^2)^2\,k &= E\big( E_qG_q - 2F_pG_q + G_p^2 \big) + G\big( E_pG_p - 2E_pF_q + E_q^2 \big) \\ &\quad + F\big( E_pG_q - E_qG_p - 2E_qF_q + 4F_pF_q - 2F_pG_p \big) - 2(EG - F^2)\big( E_{qq} - 2F_{pq} + G_{pp} \big) , \end{aligned} $$
其中下标表示偏导数。在第12节中，他得出结论：如果一个曲面展开到任意另一个曲面上，那么每一点的曲率度量保持不变。他称之为"theorema egregium"（绝妙定理）。

1. 对于$F = 0$，公式与@thm:egr-orthogonal证明中的公式相同。
2. 取$p = u$和$q = v$，展开@eq:egr-brioschi中的两个行列式，并证明$4(EG - F^2)^2$乘以@eq:egr-brioschi的右边，就是高斯公式的右边。
3. 高斯还在第12节中指出：曲面上的图形的积分曲率，在曲面展开时不变。用@thm:egr-theorema-egregium证明这一点。
:::

::: exercise exr:egr-brioschi1852 {level=4 source=brioschi1852}
在1852年发表的一封致托尔托利尼的信[@brioschi1852]中，布里奥希写道，他一直在研究行列式的性质。他发现，关于两个行列式乘积的定理给出了高斯对主曲率半径倒数乘积$1/(R_1R_2)$的表达式。他从下式出发：
$$ \frac{1}{R_1R_2} = \frac{DD_1 - D'^2}{(EG - F^2)^2} , $$
其中$D$、$D'$和$D_1$的行依次是$\mathbf{x}_{uu}$、$\mathbf{x}_{uv}$、$\mathbf{x}_{vv}$，之后各接$\mathbf{x}_u$和$\mathbf{x}_v$。

1. 证明$D = \sqrt{EG - F^2}\,e$、$D' = \sqrt{EG - F^2}\,f$和$D_1 = \sqrt{EG - F^2}\,g$，并证明布里奥希的起点就是$K$的@eq:gcv-formulas。
2. 把他的公式用于图像$(x, y, h(x, y))$，得到$K$的@prop:gcv-graph。
3. @thm:egr-brioschi的证明需要差值$\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$。设$s = (u + v)/\sqrt2$和$t = (u - v)/\sqrt2$。比较平面坐标图$(s, t, 0)$和圆柱坐标图$(\cos s, \sin s, t)$。证明它们的$E$、$F$、$G$相同，$\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle$不同，而上述差值相同。
:::

::: exercise exr:egr-codazzi1868 {level=4 source=codazzi1868}
在1868年论文的第二部分[@codazzi1868]中，科达齐用坐标曲线的方向余弦写出了曲面上的条件。最后他取正交坐标曲线。他说，这种情形的方程，正是他用来解决巴黎科学院1860年奖题（关于可展曲面）的方程。他还说，邦内特已在1863年11月16日的一篇短文中给出了带几何证明的这些方程。

1. 用@eq:egr-christoffel-orthogonal把$F = 0$时的@eq:egr-codazzi写成
$$ \begin{aligned} e_v - f_u &= \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{E_u}{E} - \frac{G_u}{G} \Big) , \\ g_u - f_v &= \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{G_v}{G} - \frac{E_v}{E} \Big) . \end{aligned} $$
2. 取$f = 0$，得到@ex:egr-codazzi-lines的两个方程。
3. 设坐标图满足$F = f = 0$，且主曲率$k_1 = e/E$和$k_2 = g/G$为常数，$k_1 \ne k_2$。证明$E_v = G_u = 0$，并用@eq:egr-orthogonal推出$k_1k_2 = 0$。哪些曲面有这样的坐标图？
:::

::: exercise exr:egr-bonnet1867 {level=4 source=bonnet1867}
邦内特关于能弯曲到给定曲面的曲面的论文第二部分发表于1867年[@bonnet1867]。他在其中证明：当两个基本形式满足高斯方程以及科达齐-迈纳尔迪方程时，它们（在空间中的位置不计的情况下）唯一确定一个曲面。本题求出具有平面第一基本形式、第二基本形式满足$f = g = 0$的曲面。

1. 设$E = G = 1$、$F = 0$、$f = g = 0$和$e = e(u, v)$在一个圆盘上。证明@eq:egr-gauss成立，且@eq:egr-codazzi成立当且仅当$e$仅依赖于$u$。
2. 设$e = c$，其中$c \ne 0$为常数。写出方程组@eq:egr-frame-system。证明$\mathbf{x}_v$是常单位向量，且$\mathbf{x}_u$满足$\mathbf{x}_{uuu} = -c^2\mathbf{x}_u$。推出该曲面是半径为$1/\lvert c \rvert$的圆柱面的一部分。
3. 设$e = e(u)$。证明该曲面是在与单位向量$\mathbf{b}$正交的平面内、沿单位速度且曲率为$\lvert e(u) \rvert$的平面曲线$\boldsymbol{\gamma}$所作的柱面$\boldsymbol{\gamma}(u) + v\mathbf{b}$。当$e(u) = u$时，该曲线是回旋曲线（clothoid），其曲率与弧长成正比。
:::

::: exercise exr:egr-brioschi-compute {level=2 compute=true}
使用包`examples/G3/surface`中的`Metric`、`Induced`、`BrioschiK`和`Ellipsoid`。

1. 对半平面度量$E = G = 1/v^2$，$F = 0$，求`BrioschiK`在$(0, v)$处取$v = 1$、$0.1$、$0.01$时的误差，步长为$h = 10^{-3}$和$10^{-4}$。证明误差约为$3(h/v)^2$，且步长取$h = 10^{-3}v$时，三个点的误差相同。为什么误差只依赖于$h/v$？
2. 设$\mathbf{x}$为`Ellipsoid(3, 2, 1)`，坐标图为$(3\cos v\cos u, 2\cos v\sin u, \sin v)$。在$(0.3, 0.5)$处，对$h_1 \in \{10^{-3}, 10^{-5}, 10^{-7}\}$和$h_2 \in \{10^{-2}, 10^{-3}, 10^{-4}\}$计算`BrioschiK(Induced(x, h1), 0.3, 0.5, h2)`，并与@exr:gcv-level-set的公式给出的精确值比较。哪一对步长最好？用度量的舍入误差$\varepsilon/h_1$和除以$h_2^2$来解释误差。
:::

::: exercise exr:egr-lean {level=2 lean=true}
@thm:egr-gauss-equation的证明用了两个魏因加滕系数的恒等式，@thm:egr-orthogonal的证明则用$F = 0$展开两个行列式。完成证明。写出$D = EG - F^2$，并用@thm:gmap-weingarten表示系数$a_{ij}$。策略`field_simp`和`ring`以及引理`Matrix.det_fin_three`会有帮助。

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  sorry

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  sorry
```
:::

::: lean exr:egr-lean
:::
