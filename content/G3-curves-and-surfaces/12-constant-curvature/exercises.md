---
title: 练习
---

::: exercise exr:ccs-pseudosphere-curvature {level=1}
设$\mathbf{x}(v, \lambda) = \big( \sin v\cos\lambda, \ \sin v\sin\lambda, \ \cos v + \log\tan\frac{v}{2} \big)$，其中$\pi/2 < v < \pi$，这是在曳物线参数下的伪球面@def:ccs-pseudosphere。

1. 证明$E = \cot^2 v$、$F = 0$和$G = \sin^2 v$。
2. 证明$\mathbf{N} = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ -\sin v)$是单位法向量，且$e = \cot v$、$f = 0$和$g = -\sin v\cos v$。
3. 求$K$，不用@prop:ccs-pseudosphere中的弧长。
:::

::: exercise exr:ccs-tractrix-length {level=1}
1. 证明曳物线@eq:ccs-tractrix从尖点到$\boldsymbol{\beta}(v)$的弧长为$\lvert \log\sin v \rvert$。
2. 求上半部分中从尖点到满足$x = \frac12$的点的弧长和高度$z$。
3. 在上半部分，设$s$为从尖点起的长度，$z$为高度。证明当$v \to \pi$时，$s - z \to 1 - \log 2$。
:::

::: exercise exr:ccs-pseudosphere-area {level=1}
1. 证明伪球面的面积为$2\pi$。
2. 伪球面和轴围成一个旋转体。证明它的体积为$\pi/3$。
3. 把这两个数与半径为$1$的半球的两个数作比较。
:::

::: exercise exr:ccs-half-circles {level=2}
本题不用@thm:ccs-hyperbolic-geodesics的证明，而是从$\mathbb{H}$的等距变换求出它的测地线。

1. 证明$u = 0$、$v = e^t$是@eq:ccs-hyperbolic-geodesics的解。
2. 证明反演$z \mapsto z/\lvert z \rvert^2$把半直线$u = 1$映到半圆弧$\lvert z - \frac12 \rvert = \frac12$、$v > 0$上。
3. 等距变换把测地线变成测地线。利用这一点和@thm:ccs-hyperbolic-curvature的等距变换，证明每条半圆弧$(u - a)^2 + v^2 = r^2$、$v > 0$都含有一条测地线。
:::

::: exercise exr:ccs-distance {level=2}
1. 设$\boldsymbol{\alpha}$是位于$\mathbb{H}$内、从$(0, 1)$到$(0, 2)$的一条分段光滑曲线。证明其长度至少为$\log 2$，且当且仅当它是竖直线段时取等号。因此，两点间的距离为$\log 2$。
2. 求从$(0, 1)$到$(2, 1)$的测地线弧长，并与两点间的水平线段长度进行比较。
:::

::: exercise exr:ccs-spindle-axis {level=2}
设$S$为一个正则曲面，它包含$z$轴上的点$\mathbf{p}$，并且假设：在$\mathbf{p}$附近，$S$去掉$\mathbf{p}$后，是以$z$轴为旋转轴的旋转曲面，且满足$K = 1$。

1. 证明$S$在$\mathbf{p}$处的切平面是水平的。利用关于轴的旋转，这些旋转将$S$映射到自身。
2. 证明$\varphi = C\cos s$中的轮廓@thm:ccs-revolution在$\mathbf{p}$处满足$\lvert \varphi' \rvert \to 1$，并由此得出$C = 1$。
3. 因此，满足$K = 1$且与$1$的点都是正则点的旋转曲面，只有球面的各个部分。为什么纺锤曲面的顶点不是正则点？与@prop:rsf-cone比较。
:::

::: exercise exr:ccs-angle-sum {level=2}
设$T$是$\mathbb{H}$中的测地三角形，顶点为$A = (0, 1)$、$B = (0, 2)$和$C = (1, 1)$。

1. 求经过每两个顶点的测地线。
2. 证明$A$和$B$处的角分别为$\arctan 2$，$C$处的角为$\arccos\frac45$。
3. 利用@prop:ccs-hyperbolic-area求$T$的面积，并证明它等于$\arctan\frac{7}{24}$。
:::

::: exercise exr:ccs-minding-explicit {level=3}
本题把满足$K = -1$的@thm:ccs-revolution曲面写成$\mathbb{H}$的若干部分，正如@thm:ccs-minding所说必须如此。

1. 双曲面型的度量为$ds^2 + C^2\cosh^2 s\,d\theta^2$。设$t = C\theta$和$z = e^t(\tanh s + i\operatorname{sech} s)$。证明$\lvert dz \rvert^2/v^2 = ds^2 + \cosh^2 s\,dt^2$。因此映射$(s, \theta) \mapsto z$是局部等距嵌入到$\mathbb{H}$中的。
2. 描述经线和纬线的像。证明该映射在$0 \le \theta < 2\pi$上是一一对应的，并且伸缩变换$z \mapsto e^{2\pi C}z$把$\theta = 0$和$\theta = 2\pi$的像联系起来。
3. 抛物型的度量为$ds^2 + C^2\sinh^2 s\,d\theta^2$。求一个到$\mathbb{H}$的局部等距映射，使其使用关于$(0, 1)$的测地极坐标。当$C$取哪些值时，该映射在$0 \le \theta < 2\pi$上是一一对应的？
:::

::: exercise exr:ccs-codazzi-lines {level=3}
1. 由@thm:egr-codazzi的柯达齐-马因达方程结合$F = f = 0$推导出@eq:ccs-codazzi-lines，然后推导出@eq:ccs-ev-gu。
2. 在@fig:ccs-hilbert-lemma的环面上，利用曲率线给出的坐标图$(\bar u, \bar v) = (v, u)$，检验@eq:ccs-ev-gu，其中$\mathbf{x}_{\bar u}$具有$k_1 = 1$的方向。
3. 在单位球面上，每个点处$k_1$取最大值，$k_2$取最小值，且$K = 1$。定理@thm:ccs-hilbert-lemma的哪个假设不成立？
:::

::: exercise exr:ccs-net-angles {level=3}
设$\mathbf{x}$为@thm:ccs-chebyshev中的坐标图，且$R = [u_1, u_2] \times [v_1, v_2]$位于其定义域内。写出$\theta_{ij} = \theta(u_i, v_j)$，并设$\mathbf{x}(R)$的面积为$A$。

1. 证明四边形$\mathbf{x}(R)$在各顶点$\mathbf{x}(u_1, v_1)$、$\mathbf{x}(u_2, v_1)$、$\mathbf{x}(u_2, v_2)$和$\mathbf{x}(u_1, v_2)$处的内角分别为$\theta_{11}$、$\pi - \theta_{21}$、$\theta_{22}$和$\pi - \theta_{12}$。
2. 使用@prop:ccs-net-area证明四个角的和为$2\pi + A$。与平面四边形内角和进行比较。
3. 使用@thm:lgb-gauss-bonnet和局部高斯-博内定理，求得$\mathbf{x}(R)$边界上测地曲率的积分。
:::

::: exercise exr:ccs-sine-gordon-gauss {level=3}
本题从框架方程出发证明@thm:ccs-sine-gordon，而不使用布里奥希公式。设$\mathbf{x}$为满足@eq:ccs-chebyshev-metric、$e = g = 0$和$f = \sin\theta$的坐标图。

1. 证明$\mathbf{x}_{uu} \cdot \mathbf{x}_u = 0$和$\mathbf{x}_{uu} \cdot \mathbf{x}_v = -\theta_u\sin\theta$，并推导@eq:ccs-frame中$\mathbf{x}_{uu}$的公式。用同样的方法推导$\mathbf{N}_u$的公式。
2. 在标架$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$中计算$(\mathbf{x}_{uu})_v$和$(\mathbf{x}_{uv})_u$。比较它们沿$\mathbf{x}_v$的分量，并证明$\theta_{uv} = \sin\theta$。
:::

::: exercise exr:ccs-pseudosphere-net {level=3}
设$\mathbf{x}(s, \lambda)$为伪球面的坐标图@eq:ccs-chart，具有$\varphi = e^{-s}$，且设$V = e^s$。

1. 纬线$k_p = \psi'/\varphi$有法曲率$k_m = -1/k_p$。证明渐近曲线满足$d\lambda/ds = \pm 1/\sqrt{1 - e^{-2s}}$，且它们是曲线$\lambda = c \pm \operatorname{arcosh} V$。
2. 证明从边界到纬线$V$的渐近曲线弧长为$\operatorname{arcosh} V$，并与子午线成角$\alpha$，满足$\sin\alpha = 1/V$。
3. 设$u = -\frac12(\operatorname{arcosh} V + \lambda)$和$v = -\frac12(\operatorname{arcosh} V - \lambda)$。证明$u$和$v$分别是两个族的弧长，$u + v = -\operatorname{arcosh} V < 0$，且网的角$\theta = 2\alpha$等于@ex:ccs-kink的折角$4\arctan e^{u + v}$。
4. 利用@thm:egr-bonnet-unique证明：折角所在曲面（在刚体运动意义下）就是伪球面。
:::

::: exercise exr:ccs-compute-net {level=3 compute=true}
在两条直线$u = 0$和$v = 0$上取$\theta = \pi/2$。

1. 形如$\theta = g(uv)$的解满足@eq:ccs-sine-gordon，当且仅当$z g''(z) + g'(z) = \sin g(z)$；并证明$g(0) = \pi/2$推出$g'(0) = 1$。
2. 运行 `Goursat`，代入 $a_i = b_j = \pi/2$、$h = 0.01$ 和 $n = 150$。求出 $\theta(1, 1)$，并找出对角线 $u = v$上 $\theta$达到 $\pi$的点。
3. 运行 `Surface`于正方形 $[0, 1.2]^2$。说明两条位于坐标轴上的边的像为互相垂直的直线，并用 @eq:ccs-frame加以解释。验证 $K$接近 $-1$，使用 `Curvature`。
:::

::: exercise exr:ccs-lean {level=2 lean=true}
@prop:ccs-net-area的证明最后归结为$(0, \pi)$中四个角的不等式，而@ex:ccs-kink用半角公式处理了$\sin\theta$。请补全这两个结论的证明。引理`Real.sin_two_mul`指出：$\sin(2x) = 2\sin x\cos x$。

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  sorry
```

上界使用哪些假设，下界使用哪些假设？
:::

::: lean exr:ccs-lean
:::

::: exercise exr:ccs-minding-source {level=4 source=minding1839}
阅读明丁1839年的论文@minding1839及其关于常曲率曲面的评注。他提出的问题是：两个曲面何时能相互展开，即何时存在它们之间的等距变换？他认为，具有相同常曲率的两个曲面可以以无穷多种方式相互展开。用@thm:ccs-minding解释这一结论：选择$\bar p$和$L$时有多少个自由参数？明丁还给出了常负曲率的旋转曲面。请把它们与@thm:ccs-revolution中的三种类型对应起来。
:::

::: exercise exr:ccs-beltrami-source {level=4 source=beltrami1868}
阅读贝尔特拉米1868年的论文@beltrami1868。他在圆盘$u^2 + v^2 < a^2$中使用坐标，其中每条测地线都是一条弦；他求出了距离测地线为$\delta$的点处的洛巴切夫斯基平行角$\Delta$，其中$\tan\frac{\Delta}{2} = e^{-\delta/R}$。

1. 取$R = 1$。在$\mathbb{H}$中，令$\gamma$为满足$u^2 + v^2 = 1$的半圆，并令$P = (0, e^\delta)$，其中$\delta > 0$。证明：沿竖直线，$P$到$\gamma$的距离为$\delta$。
2. 求经过$P$并趋向$\gamma$的端点$(1, 0)$的测地线，证明它与满足$\tan\Delta\sinh\delta = 1$的竖直线成角$\Delta$。证明这就是贝尔特拉米公式。
3. 贝尔特拉米说，追迹线的旋转曲面仅对应于他的圆盘的一部分，且该曲面上的每个点都对应于这一部分中的无穷多个点。用@ex:ccs-pseudosphere-map解释这两个说法。
:::

::: exercise exr:ccs-liebmann-source {level=4 source=liebmann1899}
李勃曼称他的定理是球面的一个新性质@liebmann1899。明丁曾问：球面能否弯曲？也就是说，能否通过一族曲面变形，使其中任意两个曲面都等距？

1. 用@thm:ccs-liebmann证明半径为$1$的球面无法弯曲。该证明使用了第七章的哪个定理？
2. 证明球面的一小块可以弯曲，具体可用@ex:ccs-spindle中的纺锤形和鼓包。
3. 利用@thm:gcv-compact-elliptic证明：不存在具有常曲率$K \le 0$的紧致曲面。因此，球面是仅有的平直（常曲率）紧致曲面。
:::

::: exercise exr:ccs-hilbert-source {level=4 source=hilbert1901}
阅读希尔伯特1901年的论文@hilbert1901。他证明了：空间中没有具有常负曲率且无奇点的解析曲面，并给出了李勃曼定理的一个新证明。

1. 证明@thm:ccs-hilbert中哪些步骤使用了比第一基本形式更多的信息？哪一个步骤导致该定理对像$\mathbb{H}$这样的抽象曲面不成立？
2. @thm:ccs-hilbert的证明不使用幂级数。那么，它需要用曲面的什么假设来代替解析性？
3. 伪球面有边界。证明一条子午线经有限长度便到达边界，再结合@thm:ccs-hopf-rinow得出伪球面不完备。利用@exr:ccs-pseudosphere-net中的主曲率，证明不存在包含伪球面带边曲面的任何正则曲面满足$K = -1$。
:::

::: exercise exr:ccs-flat-torus-source {level=4 source=borrelli2012}
阅读 Borrelli、Jabrane、Lazarus 和 Thibert 的论文@borrelli2012。平坦的正方形环面是抽象曲面$\mathbb{R}^2/\mathbb{Z}^2$，其中$ds^2 = du^2 + dv^2$。

1. 证明$\mathbb{R}^3$中的紧致正则曲面都不等距于平坦环面。该论文中的嵌入为何不与这一结论矛盾？
2. 构造从一个短映射开始，每次褶皱都会在度量中增加一项$c\,\ell^2$，其中$\ell$是$du$和$dv$及$c > 0$的线性形式。为何一次褶皱无法修正形式为$\varepsilon(du^2 + dv^2)$的缺陷？作者为何要在多个方向上进行褶皱？
3. 论文摘要将嵌入称为一种既$C^1$又具有分形性质的结构。这两个词描述了极限表面的哪些特性？
:::
