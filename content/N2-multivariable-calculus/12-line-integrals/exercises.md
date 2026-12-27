---
title: 练习
---

::: exercise exr:li-scalar-practice {level=1}
计算关于弧长的线积分。

1. $\int_{\boldsymbol{\gamma}} (x + y) \, ds$，其中$\boldsymbol{\gamma}$是从$(1, 0)$到$(0, 1)$的线段。
2. $\int_{\boldsymbol{\gamma}} z \, ds$，其中 $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$对应于 $0 \le t \le 2\pi$。这是沿螺旋线具有密度 $z$的细 wire 的质量。
3. $\int_{\boldsymbol{\gamma}} x \, ds$，其中$\boldsymbol{\gamma}$是$y = x^2$从$(0, 0)$到$(1, 1)$的图像。
:::

::: exercise exr:li-vector-practice {level=1}
计算从$(0, 0)$到$(1, 1)$沿下列三条曲线的$\int_{\boldsymbol{\gamma}} x^2 \, dx + xy \, dy$。该场$(x^2, xy)$是保守场吗？

1. 线段 $(t, t)$, $0 \le t \le 1$。
2. 抛物线 $(t, t^2)$, $0 \le t \le 1$。
3. 沿$x$轴至$(1, 0)$，再向上至$(1, 1)$。
:::

::: exercise exr:li-work-helix {level=1}
计算力 $\mathbf{F}(x, y, z) = (-y, x, z)$ 沿螺旋线 $(\cos t, \sin t, t)$ 所做的功，其中路径为 $0 \le t \le 2\pi$。然后计算同一螺旋线从 $t = 2\pi$ 返回到 $t = 0$ 所做的功。
:::

::: exercise exr:li-closed-practice {level=1}
判断哪些场在$\mathbb{R}^2$上是闭的。对每个闭场，求一个势函数。

1. $(2x + y, \, x + 2y)$.
2. $(y^2, \, 2xy + 1)$.
3. $(xy, \, xy)$.
4. $(e^x \cos y, \, -e^x \sin y)$.
:::

::: exercise exr:li-potential-space {level=2}
设 $\mathbf{F}(x, y, z) = (2xz + y, \, x, \, x^2 + 1)$。

1. 证明$\mathbf{F}$在$\mathbb{R}^3$上是闭的，并通过逐个坐标积分求一个势函数。
2. 再用@eq:li-poincare和$\mathbf{c} = \mathbf{0}$求势函数。
3. 计算力$\mathbf{F}$沿曲线$(t, 2t^2, 3t^3)$、$0 \le t \le 1$所做的功。
:::

::: exercise exr:li-central-work {level=2}
设$\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$定义在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上。这是两个同号电荷之间的斥力，用适当的单位表示。

1. 用@prop:li-central求一个势函数。
2. 计算向量场$\mathbf{F}$沿从$(1, 0, 0)$到$(0, 3, 4)$的曲线（不经过原点）所做的功。
3. 一个电荷从距离原点 1 移动到距离原点 $R$。求所做的功及其当 $R \to \infty$ 时的极限。
:::

::: exercise exr:li-ellipse-circulation {level=2}
设$\boldsymbol{\gamma}(t) = (a\cos t, b\sin t)$，$0 \le t \le 2\pi$，其中$a, b > 0$，沿椭圆绕一周。

1. 计算 $\oint_{\boldsymbol{\gamma}} x \, dy$ 和 $\oint_{\boldsymbol{\gamma}} -y \, dx$。
2. 计算 $\frac12 \oint_{\boldsymbol{\gamma}} x \, dy - y \, dx$，并将其与椭圆的面积进行比较。
3. $\oint_{\boldsymbol{\gamma}} x \, dx$是什么？用@thm:gradient-theorem来解释答案。
:::

::: exercise exr:li-estimate {level=2}
1. 设$\mathbf{F}(x, y) = (\sin(xy), \, \cos(x + y))$，设$C$是单位圆。证明$\big| \oint_C \mathbf{F} \cdot d\mathbf{r} \big| \le 2\sqrt2\,\pi$，其中@prop:li-rules。
2. 给出一个场和一条曲线，使@prop:li-rules中的界$ML$取等号。
3. 设$\boldsymbol{\gamma}_n$为以点$\mathbf{p}$为中心、半径为$1/n$的圆，设$\mathbf{F}$在$\mathbf{p}$附近连续。证明$\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r} \to 0$当$n \to \infty$时成立。为何这对角度场和$\mathbf{p} = \mathbf{0}$不成立？
:::

::: exercise exr:li-wire-helix {level=2}
设$\mathbf{B}$是@rem:li-wire中的场。

1. 计算向量场$\mathbf{B}$沿螺旋线$(\cos t, \sin t, t)$、$0 \le t \le 4\pi$的线积分。
2. 设$V$为$\mathbb{R}^3$去掉半平面$\{(x, 0, z) : x \le 0\}$。证明$\mathbf{B}$在$V$上是保守场，并以@prop:li-angle-potential的角$\theta(x, y)$为势函数。
3. 第一小题中的螺线从$(1, 0, 0)$开始，到$(1, 0, 4\pi)$结束，且$\theta$在两个端点处的值均为0。为什么这不违背@thm:gradient-theorem？
:::

::: exercise exr:li-compute {level=2 compute=true}
使用`examples/N2/lineint`中的函数`Polyline`（它计算@eq:li-polyline），以及函数`Winding`（它把该函数作用在角度场$\mathbf{A}_{\mathbf{p}}$上，再除以$2\pi$）。

1. 对于旋转场$(-y, x)$和经过单位圆上$m$个等间距点的闭合多边形，计算$m = 10, 100, 1000$的估计值。证明该和的精确值为$m \sin(2\pi/m)$，且误差接近$-(2\pi)^3 / (6m^2)$。
2. 在@fig:li-winding-number所示的蚶线上取2000个点，并计算这些点围绕$\mathbf{p}_1 = (0.25, 0)$、$\mathbf{p}_2 = (1, 0)$和$\mathbf{p}_3 = (-0.6, 0)$的绕数。
3. 蚶线经过原点。如果一条弦的中点恰好是点$\mathbf{p}$，程序会返回什么结果？@pit:li-winding-on-curve对此有何说明？
:::

::: exercise exr:li-flow-no-cycle {level=3}
设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}$属于$C^1$类，设$\boldsymbol{\gamma} \colon I \to U$是$\nabla f$在开区间$I$上的流线。

1. 证明 $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2$。因此 $f$沿其梯度的每条流线增长。
2. 假设对于$I$中的两个点$a < b$，有$\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$。证明$\boldsymbol{\gamma}$在$[a, b]$上为常数。
3. 旋转场具有闭合的流线，这些流线是围绕原点的圆。第二部分对这个场说了什么？
:::

::: exercise exr:li-winding-constant {level=3}
设$\boldsymbol{\gamma}$是位于$\mathbb{R}^2$内的分段光滑闭曲线，其轨迹为$K$，长度为$L$。

1. 证明当$\mathbf{u}, \mathbf{v} \in \mathbb{R}^2$非零时，$\lVert \mathbf{u} / \lVert \mathbf{u} \rVert^2 - \mathbf{v} / \lVert \mathbf{v} \rVert^2 \rVert = \lVert \mathbf{u} - \mathbf{v} \rVert / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$成立，并由此推导出$\lVert \mathbf{A}(\mathbf{u}) - \mathbf{A}(\mathbf{v}) \rVert$的相同上界。
2. 设 $\mathbf{p}_0 \notin K$，设 $d > 0$为点 $\mathbf{p}_0$到点 $K$的距离。证明 $|w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / (\pi d^2)$对 $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$成立。
3. 由此可得：在一个不与$K$相交的道路连通集上，对所有点$\mathbf{p}$，$w(\boldsymbol{\gamma}, \mathbf{p})$都相同。
4. 设$K$位于圆盘$B(\mathbf{0}, \rho)$内。证明：对于每个点$\mathbf{p}$，如果有一条$K$之外的路径把它连接到圆盘外的一点，则$w(\boldsymbol{\gamma}, \mathbf{p}) = 0$。
:::

::: exercise exr:li-dog-leash {level=3}
一个人沿着闭合曲线$\boldsymbol{\delta} \colon [a, b] \to \mathbb{R}^2$绕树行走，他的狗则沿着闭合曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$行走。树位于原点，绳子长度小于人到树的距离：
$$ \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert < \lVert \boldsymbol{\delta}(t) \rVert \quad \text{for all } t . $$
两条曲线都是分段光滑的，且具有相同的划分。证明：$w(\boldsymbol{\gamma}, \mathbf{0}) = w(\boldsymbol{\delta}, \mathbf{0})$：狗绕树的次数等于人的次数。
:::

::: exercise exr:li-punctured-plane {level=3}
设$\mathbf{F}$为定义在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上的闭场，且设$c = \frac{1}{2\pi} \oint_C \mathbf{F} \cdot d\mathbf{r}$，其中$C$为逆时针方向的单位圆。证明$\mathbf{F} - c\mathbf{A}$在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上是保守的。因此，除梯度外，平面上去掉一点的每一个闭场都是角度场的倍数。
:::

::: exercise exr:li-gradient-lean {level=3 lean=true}
在 Mathlib 中，`fderiv ℝ f x`是$f$在$x$处的全导数（作为线性映射），`deriv γ t`是曲线的速度，`integral_eq_sub_of_hasDerivAt`是牛顿-莱布尼茨定理。在平面中为一条$C^1$类曲线证明@thm:gradient-theorem，并用 Lean 完成：
```lean
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a)
```
被积函数`fderiv ℝ f (γ t) (deriv γ t)`是$\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$。
:::

::: lean exr:li-gradient-lean
:::

::: exercise exr:li-fta {level=4 source=gauss1799}
本题用绕数证明代数基本定理。高斯在他1799年的博士论文@gauss1799中给出了该定理的第一个长期以来被接受的证明。他追踪了多项式的实部和虚部都为零的两条平面曲线，并证明它们必定相交。下面的证明用本章关于曲线绕点的语言，采用了同样的思想。

把$\mathbb{C}$与$\mathbb{R}^2$等同起来。设$p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_1 z + a_0$是复系数多项式，且$n \ge 1$，并假设对所有$z$都有$p(z) \ne 0$。对$\rho \ge 0$，令$\boldsymbol{\gamma}_\rho(t) = p(\rho e^{it})$，$0 \le t \le 2\pi$，其中该曲线是$C^1$类闭曲线，且不经过$\mathbf{0}$。

1. 证明 $w(\boldsymbol{\gamma}_0, \mathbf{0}) = 0$。
2. 证明$\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$在$[0, \infty)$上连续，因此它是常数。
3. 设 $\rho > 1 + |a_0| + \dots + |a_{n-1}|$ 和 $\boldsymbol{\delta}(t) = \rho^n e^{int}$。证明 $|p(\rho e^{it}) - \rho^n e^{int}| < \rho^n$，并利用 @exr:li-dog-leash 证明 $w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$。
4. 可得$p$有根。
:::

## 说一说

- 在@ex:li-two-paths中，起点和终点相同的两条路径给出不同的线积分；而对于梯度场，所有路径都给出相同的值。说一说这两种情况各自的一个物理实例，例如沿山坡向上走和把箱子推过粗糙的地面。
- 一个场可以在某个集合上是闭的，却在该集合上不是保守场。和朋友讨论一下，这是由集合的哪个性质造成的；为什么环形区域和去掉一点的平面具有这个性质，而星形区域没有。
- 绕数是一个积分，但它总是整数。找一个日常生活中被定义为和或极限、但只能取整数值的量，并加以比较。
- 用一张山地徒步地图上标有等高线的图，向一个已经知道微积分基本定理的人讲解梯度定理，如图@fig:li-gradient-contours所示。
- 一个小项目：用手指在平板上或用手操作鼠标画一条闭合曲线，保存这些点，并用`Winding`计算它绕若干点的绕数。把这些点及其绕数标注出来，如图@fig:li-winding-number所示。
