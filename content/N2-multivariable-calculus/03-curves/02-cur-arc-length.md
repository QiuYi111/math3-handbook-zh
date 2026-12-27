---
title: 弧长
---

曲线有多长？对于线段，答案是它两端点之间的距离。对于多边形，我们把各边长度相加。对于弯曲的曲线，我们用顶点落在曲线上的多边形来近似它，并取最好的近似。

## 内接多边形

设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为一条曲线，设$P$为$[a, b]$的划分$a = t_0 < t_1 < \dots < t_m = b$，如 N1（@def:mesh）所述。点$\boldsymbol{\gamma}(t_0), \dots, \boldsymbol{\gamma}(t_m)$是一个内接于该曲线的多边形的顶点，该多边形的长度为
$$ \ell(\boldsymbol{\gamma}, P) = \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert . $$ {#eq:cur-polygon-length}

如果我们在$t_{i-1}$和$t_i$之间添加一个点$u$，那么从$\boldsymbol{\gamma}(t_{i-1})$到$\boldsymbol{\gamma}(t_i)$的边就变成了经过$\boldsymbol{\gamma}(u)$的两条边。根据三角不等式，这两条新边的总长度至少等于原来的边长。因此，包含$P$所有点的细化$Q$的划分$P$会得到$\ell(\boldsymbol{\gamma}, Q) \ge \ell(\boldsymbol{\gamma}, P)$。更细的多边形更紧密地贴近曲线，且长度更长，如@fig:cur-inscribed-polygons所示。

::: figure fig:cur-inscribed-polygons {fig=n2-inscribed-polygons width=0.95}
内接于摆线@eq:cur-cycloid一个拱形的多边形，边数分别为 2、4、8，各边对应的参数间隔相等。它们的长度约为 7.45、7.82 和 7.95。每次细化都使多边形变长，这些长度最终增大到@ex:cur-cycloid-length的弧长 8。
:::

::: definition def:arc-length (弧长)
曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$的**弧长**为
$$ L(\boldsymbol{\gamma}) = \sup_P \ell(\boldsymbol{\gamma}, P) , $$
即对所有划分$P$的$[a, b]$取下确界所得的上确界。若$L(\boldsymbol{\gamma})$有限，则称该曲线是**可求长的**。
:::

::: lean def:arc-length
:::

划分$\{a, b\}$给出$L(\boldsymbol{\gamma}) \ge \lVert \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a) \rVert$：没有哪条曲线比连接其两端点的线段更短。对于$[0, 1]$上的线段$\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$，内接多边形的每一条边就是该线段上一段$(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$。所以每个$\ell(\boldsymbol{\gamma}, P)$都等于$\lVert \mathbf{q} - \mathbf{p} \rVert$，这就是该线段的长度。

::: proposition prop:cur-length-additive (弧长的可加性)
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为一条曲线，设$a < c < b$。则曲线$\boldsymbol{\gamma}$在$[a, b]$上的长度等于其在$[a, c]$和$[c, b]$上的长度之和。
:::

::: proof
$[a, c]$的划分$P_1$和$[c, b]$的划分$P_2$合起来构成$[a, b]$的一个划分$P$，并且满足$\ell(\boldsymbol{\gamma}, P) = \ell(\boldsymbol{\gamma}, P_1) + \ell(\boldsymbol{\gamma}, P_2)$。我们先对$P_1$取上确界，再对$P_2$取上确界，得到曲线在$[a, b]$上的长度至少等于这个和。对于另一个不等式，设$P$是$[a, b]$的一个划分，并向其中加入点$c$。这不会使多边形变短。新的划分可以拆成$[a, c]$的划分$P_1$和$[c, b]$的划分$P_2$。因此，$\ell(\boldsymbol{\gamma}, P)$不超过这两个长度之和，其上确界也不超过。
:::

::: lean prop:cur-length-additive
:::

## 光滑曲线的长度

对于$C^1$类曲线，长度是一个积分。我们先要一个不等式。连续函数$\mathbf{f} \colon [a, b] \to \mathbb{R}^n$的积分是由各坐标积分组成的向量$\int_a^b \mathbf{f} = \big( \int_a^b f_1, \dots, \int_a^b f_n \big)$。积分是线性的，而 N1 的基本定理（@thm:ftc-second）逐坐标给出：$C^1$类曲线满足$\int_a^b \boldsymbol{\gamma}' = \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a)$。

::: lemma lem:cur-integral-norm (积分的范数)
设$\mathbf{f} \colon [a, b] \to \mathbb{R}^n$为连续函数，则
$$ \Big\lVert \int_a^b \mathbf{f}(t) \, dt \Big\rVert \le \int_a^b \lVert \mathbf{f}(t) \rVert \, dt . $$
:::

::: proof
设$\mathbf{v} = \int_a^b \mathbf{f}$。若$\mathbf{v} = \mathbf{0}$，则无需证明。否则，由积分的线性性质和柯西-施瓦茨不等式@eq:rn-cauchy-schwarz可得
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot \int_a^b \mathbf{f} = \int_a^b \mathbf{v} \cdot \mathbf{f}(t) \, dt \le \int_a^b \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}(t) \rVert \, dt = \lVert \mathbf{v} \rVert \int_a^b \lVert \mathbf{f}(t) \rVert \, dt , $$
其中两个积分之间的不等号来自积分的单调性（@thm:integral-properties）。再两边除以$\lVert \mathbf{v} \rVert > 0$。
:::

::: lean lem:cur-integral-norm
:::

::: theorem thm:arc-length-integral (弧长作为积分)
$C^1$类曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$是可求长的，其长度等于其速率（速度的大小）的积分：
$$ L(\boldsymbol{\gamma}) = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:cur-arc-length}
:::

::: proof
记$I = \int_a^b \lVert \boldsymbol{\gamma}' \rVert$。由于速率是连续的（@thm:continuous-integrable），该积分存在。

首先证明$L(\boldsymbol{\gamma}) \le I$。令$P$为划分。在每一段上，由基本定理和@lem:cur-integral-norm可得
$$ \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert = \Big\lVert \int_{t_{i-1}}^{t_i} \boldsymbol{\gamma}'(t) \, dt \Big\rVert \le \int_{t_{i-1}}^{t_i} \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$
对$i$求和得$\ell(\boldsymbol{\gamma}, P) \le I$。这对每个$P$都成立，所以$L(\boldsymbol{\gamma}) \le I$，从而该曲线是可求长的。

接下来，$L(\boldsymbol{\gamma}) \ge I$。设$\varepsilon > 0$。速度$\boldsymbol{\gamma}'$在紧集$[a, b]$上连续，因此由@thm:uniform-continuity-rn知其一致连续。取$\delta > 0$，使得当$|t - u| < \delta$时有$\lVert \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(u) \rVert < \varepsilon$。设$P$为细度小于$\delta$的分割，并记$\Delta t_i = t_i - t_{i-1}$。在子区间$[t_{i-1}, t_i]$上写成$\boldsymbol{\gamma}'(t) = \boldsymbol{\gamma}'(t_i) + (\boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i))$并积分：
$$ \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) = \Delta t_i \, \boldsymbol{\gamma}'(t_i) + \int_{t_{i-1}}^{t_i} \big( \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i) \big) \, dt . $$
由@lem:cur-integral-norm，最后一个积分的范数至多为$\varepsilon \Delta t_i$。所以由反向三角不等式得$\lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert \ge \lVert \boldsymbol{\gamma}'(t_i) \rVert \Delta t_i - \varepsilon \Delta t_i$。再对$i$求和：
$$ L(\boldsymbol{\gamma}) \ge \ell(\boldsymbol{\gamma}, P) \ge \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}'(t_i) \rVert \, \Delta t_i - \varepsilon (b - a) . $$
这个和是速率的一个黎曼和（@def:riemann-sum）。当$P$的细度趋于 0 时，该和趋于$I$（@thm:riemann-sums-converge），并且对每个这样的$P$，上述不等式仍然成立。因此，对每个$\varepsilon > 0$都有$L(\boldsymbol{\gamma}) \ge I - \varepsilon(b - a)$，于是$L(\boldsymbol{\gamma}) \ge I$。
:::

::: lean thm:arc-length-integral
:::

公式@eq:cur-arc-length说明距离是速率的积分。对于运动的点，这正是我们预期的结果：在很短的时间$dt$内，该点大约移动了$\lVert \boldsymbol{\gamma}'(t) \rVert \, dt$。这个证明也解释了为什么用多边形计算是有效的。一条短弦近似等于速度乘以时间步长；由于速度是一致连续的，误差随着细度趋于 0 而趋于 0。

::: example ex:cur-cycloid-length (螺旋线、摆线和函数图像的长度)
1. 螺旋线$(r\cos t, r\sin t, ct)$（$0 \le t \le 2\pi$）旋转一周的速率恒为$\sqrt{r^2 + c^2}$，因此其长度为$2\pi\sqrt{r^2 + c^2}$。如果把圆柱沿一条直线剪开并展平，这一圈就变成直角三角形的斜边，两条直角边分别为$2\pi r$和$2\pi c$。
2. 摆线@eq:cur-cycloid的一个拱形在$0 \le t \le 2\pi$上的速率为$2\sin(t/2)$，因此其长度为
$$ \int_0^{2\pi} 2\sin\tfrac{t}{2} \, dt = \Big[ -4\cos\tfrac{t}{2} \Big]_0^{2\pi} = 8 . $$
该拱形的长度是轮子半径的 8 倍，比轮子滚过的距离$2\pi$略大。
3. $f \in C^1([a, b])$的图像是一条速度为$\sqrt{1 + f'(t)^2}$的曲线$(t, f(t))$，因此其长度为$\int_a^b \sqrt{1 + f'(t)^2} \, dt$。对于$f(t) = \tfrac{2}{3} t^{3/2}$在$[0, 3]$上的部分，速度为$\sqrt{1 + t}$，长度为$\big[ \tfrac{2}{3}(1 + t)^{3/2} \big]_0^3 = \tfrac{14}{3}$。
:::

很少有速率的积分能写成闭式。椭圆$(2\cos t, \sin t)$的速率为$\sqrt{4\sin^2 t + \cos^2 t}$，它的长度$9.6884482205\dots$是一个椭圆积分，无法用初等函数表示。于是我们用 N1 的求积法则，或用内接多边形来计算长度。

::: algorithm alg:arc-length (用多边形求弧长，以及用辛普森法则求弧长)
1. 给定$[a, b]$上的曲线$\boldsymbol{\gamma}$，其速率$v = \lVert \boldsymbol{\gamma}' \rVert$，以及偶数$m$
2. 设定$h = (b - a)/m$、$p = 0$和$\mathbf{x} = \boldsymbol{\gamma}(a)$
3. 当$i = 1, \ldots, m$时
4. | 集合 $\mathbf{y} = \boldsymbol{\gamma}(a + ih)$，将 $\lVert \mathbf{y} - \mathbf{x} \rVert$ 加到 $p$，并设置 $\mathbf{x} = \mathbf{y}$
5. 设$s$为$[a, b]$上用$m$个小区间（@alg:simpson）对$v$做辛普森法则所得的值。
6. 返回多边形的长度 $p$ 和积分 $s$
:::

多边形长度$p$总是不超过真实长度。对$C^2$类曲线，其误差按$h^2$衰减，因为长度为$h$的一小段弧，其弦比该段弧短一个量级为$h^3$的量。对光滑速度用辛普森法则，误差为$h^4$阶。对于椭圆，Go测试打印$m$、多边形长度及其误差，然后是辛普森值及其误差：

```text
m=8  9.4498195444  2.4e-01  9.7646514975  7.6e-02
m=16  9.6263503568  6.2e-02  9.6913221492  2.9e-03
m=32  9.6728923825  1.6e-02  9.6884601615  1.2e-05
m=64  9.6845578547  3.9e-03  9.6884482212  6.2e-10
```

每加一条线，多边形误差约缩小为原来的四分之一。辛普森法的误差下降得更快，因为椭圆的速度是光滑且周期的。计算多边形长度的函数如下。

```go file=examples/N2/arclength/arclength.go region=polygon
h := (b - a) / float64(m)
p := 0.0
x := gamma(a)
for i := 1; i <= m; i++ {
    y := gamma(a + float64(i)*h)
    p += dist(x, y)
    x = y
}
return p
```

## 一条没有长度的曲线

一条连续曲线不必是可求长的。当曲线快速振荡时，其多边形的长度可以无界增长。

::: example ex:cur-non-rectifiable (一条无限长的曲线)
设 $\boldsymbol{\gamma}(t) = (t, \, t\sin(1/t))$，其中 $0 < t \le 1$，且 $\boldsymbol{\gamma}(0) = (0, 0)$。由于 $|t\sin(1/t)| \le t$，曲线在 0 处连续，作为复合函数在其他点也连续。其轨迹在直线 $y = t$ 和 $y = -t$ 之间摆动，如图 @fig:cur-non-rectifiable 所示。

取时刻 $t_k = 2/((2k + 1)\pi)$，其中 $\sin(1/t_k) = \pm 1$，符号交替。则 $\boldsymbol{\gamma}(t_k)$ 和 $\boldsymbol{\gamma}(t_{k+1})$ 的第二坐标分别为 $\pm t_k$ 和 $\mp t_{k+1}$，所以它们之间的边长大于 $t_k$。时刻划分 $0 < t_m < \dots < t_1 < 1$ 所得多边形的长度至少为
$$ \sum_{k=1}^{m-1} t_k = \frac{2}{\pi} \sum_{k=1}^{m-1} \frac{1}{2k + 1} , $$
它随着$m$趋于无穷，如同调和级数。所以$L(\boldsymbol{\gamma}) = \infty$。曲线在每一个$t > 0$处可导，但$\boldsymbol{\gamma}'$在0附近无界，且@thm:arc-length-integral不适用。
:::

::: figure fig:cur-non-rectifiable {fig=n2-non-rectifiable width=0.8}
曲线$(t, t\sin(1/t))$，其中$0 \le t \le 0.4$，夹在虚线$y = \pm t$之间。圆点是时刻$t_k = 2/((2k + 1)\pi)$处曲线与直线相切的点。过这些点的多边形长度无限，尽管它位于有界区域内。
:::

::: check chk:cur-arc-length
1. 求曲线$(e^t\cos t, e^t\sin t)$在$0 \le t \le 1$范围内的长度。
2. 证明：对每个划分$P$，当$\boldsymbol{\gamma}$是线段时$\ell(\boldsymbol{\gamma}, P) \le L(\boldsymbol{\gamma})$取等号，并举出一条曲线使它在$P = \{a, b\}$时严格成立。
:::
