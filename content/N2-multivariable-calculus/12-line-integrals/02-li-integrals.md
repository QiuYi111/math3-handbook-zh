---
title: 线积分
---

一根细金属丝的质量，是沿曲线对弧长的积分；金属丝的密度随点变化。力沿曲线所做的功，是力在运动方向上分量的积分。这就是本节的两种线积分：第一种对函数积分，第二种对向量场积分。

## 分段光滑曲线

正方形的边界是一条有四个顶点的闭合曲线，在顶点处没有切向速度。我们希望沿此类曲线积分，因此允许有限个顶点。

::: definition def:piecewise-smooth-curve (分段光滑曲线)
一条曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$称为**分段光滑曲线**，如果它连续，且存在一个划分$a = t_0 < t_1 < \dots < t_k = b$，使得$\boldsymbol{\gamma}$在每个区间$[t_{i-1}, t_i]$上属于类$C^1$，并在端点处有单侧导数。我们也称它为分段$C^1$。若$\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$，则称该曲线为**闭合曲线**。
:::

::: lean def:piecewise-smooth-curve
:::

$C^1$类曲线是分段光滑的，取$k = 1$即可。由若干线段依次连接而成的折线是分段光滑的。正方形$[0, 1]^2$的边界，从$(0, 0)$出发沿逆时针方向走，是沿四条线段构成的闭合曲线；例如在$[0, 4]$上，当$0 \le t \le 1$时$\boldsymbol{\gamma}(t) = (t, 0)$，当$1 \le t \le 2$时$\boldsymbol{\gamma}(t) = (1, t - 1)$，依此类推。

两种运算可从旧曲线构造出新曲线。

- $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$的反向曲线是$-\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$、$(-\boldsymbol{\gamma})(t) = \boldsymbol{\gamma}(a + b - t)$。它具有相同的轨迹，从$\boldsymbol{\gamma}$的末端运行到其起点。
- 如果$\boldsymbol{\gamma}_1 \colon [a, b] \to \mathbb{R}^n$的终点是$\boldsymbol{\gamma}_2 \colon [c, d] \to \mathbb{R}^n$的起点，那么连接后的曲线$\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2$先沿着$\boldsymbol{\gamma}_1$，再沿着$\boldsymbol{\gamma}_2$。在$[a, b + d - c]$上，当$t \le b$时，它是$\boldsymbol{\gamma}_1(t)$；当$t \ge b$时，它是$\boldsymbol{\gamma}_2(t - b + c)$。

反向曲线及分段光滑曲线的连接曲线都是分段光滑的。

## 函数的线积分

将电线切成短段。从$\boldsymbol{\gamma}(t_{i-1})$到$\boldsymbol{\gamma}(t_i)$的一段长度接近$\lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$，质量接近$f(\boldsymbol{\gamma}(t_i)) \lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$，其中$f$为密度。这些质量的总和是下个定义中积分的黎曼和。

::: definition def:line-integral-scalar (弧长的线积分)
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为分段光滑曲线，其分割为$t_0 < \dots < t_k$，且$f$是在包含$\boldsymbol{\gamma}$轨迹的集合上的连续函数。$f$沿$\boldsymbol{\gamma}$对弧长的**线积分**是
$$ \int_{\boldsymbol{\gamma}} f \, ds = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} f(\boldsymbol{\gamma}(t)) \, \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:li-scalar}
:::

::: lean def:line-integral-scalar
:::

每个被积函数在其闭区间上都连续，因此每个积分都存在。更细的划分，即在$\boldsymbol{\gamma}$光滑的更多点处进行划分，得到的和相同，因为区间上的积分等于其各部分积分之和。对于$f = 1$，曲线积分等于$\boldsymbol{\gamma}$的长度，由@thm:arc-length-integral在每一段上得出。符号$ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$表示弧长元素。

若$f \ge 0$，线积分就是一段围栏的面积。它的底是$\boldsymbol{\gamma}$在$(x, y)$平面上的轨迹，高直到$f$的图像（@fig:li-fence）。

::: figure fig:li-fence {fig=n2-line-integral-fence width=0.6}
函数对弧长的线积分相当于一段篱笆的面积。篱笆立在半径为 2 的四分之一圆弧$\boldsymbol{\gamma}$上，高到$f(x, y) = 1 + \frac{xy}{4}$。宽度为$\Delta s$的细条，面积约为$f \, \Delta s$。整段篱笆的面积为$\pi + 1$（@ex:li-fence）。
:::

::: example ex:li-fence (篱笆的面积)
设$\boldsymbol{\gamma}(t) = (2\cos t, 2\sin t)$（$0 \le t \le \frac{\pi}{2}$），且$f(x, y) = 1 + \frac{xy}{4}$。则$\lVert \boldsymbol{\gamma}'(t) \rVert = \lVert (-2\sin t, 2\cos t) \rVert = 2$，$f(\boldsymbol{\gamma}(t)) = 1 + \cos t \sin t$。所以
$$ \int_{\boldsymbol{\gamma}} f \, ds = \int_0^{\pi/2} (1 + \cos t \sin t) \cdot 2 \, dt = \pi + 2 \Big[ \tfrac12 \sin^2 t \Big]_0^{\pi/2} = \pi + 1 . $$
:::

::: example ex:li-semicircle-wire (电线的质心)
一根密度恒定的细丝沿单位圆的上半圆放置，$\boldsymbol{\gamma}(t) = (\cos t, \sin t)$（$0 \le t \le \pi$）。其质心坐标为$\bar x = \frac{1}{L} \int_{\boldsymbol{\gamma}} x \, ds$和$\bar y = \frac{1}{L} \int_{\boldsymbol{\gamma}} y \, ds$，其中$L = \pi$是长度。这里$\lVert \boldsymbol{\gamma}'(t) \rVert = 1$，所以$\int_{\boldsymbol{\gamma}} y \, ds = \int_0^\pi \sin t \, dt = 2$，$\bar y = \frac{2}{\pi} \approx 0.64$。由对称性，$\bar x = 0$。半圆盘的质心更低，高度为$\frac{4}{3\pi} \approx 0.42$，因为半圆盘的质量更靠近轴线。
:::

## 向量场的线积分

一个恒定力$\mathbf{F}$将粒子沿从$\mathbf{p}$到$\mathbf{q}$的线段移动，做功为$\mathbf{F} \cdot (\mathbf{q} - \mathbf{p})$。如果力发生变化且路径是曲线，则在时间$t_0 < t_1 < \dots < t_m$处将曲线分割。在一小段路径上，力几乎不变，位移为$\boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \approx \boldsymbol{\gamma}'(t_i)(t_i - t_{i-1})$。因此，功近似为
$$ \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \big( \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \big) \approx \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \boldsymbol{\gamma}'(t_i) \, (t_i - t_{i-1}) , $$
这是积分$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$的一个黎曼和。

::: definition def:line-integral-vector (向量场的线积分)
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为分段光滑曲线，其分割为$t_0 < \dots < t_k$，且设$\mathbf{F}$为定义在包含$\boldsymbol{\gamma}$轨迹的开集$U$上的连续向量场。$\mathbf{F}$沿$\boldsymbol{\gamma}$的线积分是
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt . $$ {#eq:li-vector}
如果$\mathbf{F}$是力，那么线积分是$\mathbf{F}$沿$\boldsymbol{\gamma}$所做的功。
:::

::: lean def:line-integral-vector
:::

无歧义时，我们用$\int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$表示这个和。在平面中，设$\mathbf{F} = (P, Q)$，$\boldsymbol{\gamma} = (x, y)$，则被积函数是$P x' + Q y'$，我们写作
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:li-plane}
$dx$和$dy$代表$x'(t) \, dt$和$y'(t) \, dt$。在空间中我们以同样的方式书写$\int_{\boldsymbol{\gamma}} P \, dx + Q \, dy + R \, dz$。

这两个线积分是相关的。如果$\boldsymbol{\gamma}$是正则的，其单位切向量是$\mathbf{T} = \boldsymbol{\gamma}' / \lVert \boldsymbol{\gamma}' \rVert$，且$\mathbf{F}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = (\mathbf{F} \cdot \mathbf{T}) \lVert \boldsymbol{\gamma}' \rVert$。所以
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds , $$ {#eq:li-tangential}
对$\mathbf{F}$的切向部分关于弧长作线积分。

向量场的线积分方法有四个步骤。

1. 把曲线写成$\boldsymbol{\gamma}(t)$，$a \le t \le b$；有拐角时，分段写出。
2. 计算速度 $\boldsymbol{\gamma}'(t)$。
3. 将$\boldsymbol{\gamma}(t)$代入$\mathbf{F}$，形成点积$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$。
4. 对这个关于$t$的函数从$a$到$b$积分，再把各段相加。

如果第4步在初等函数中没有原函数，计算机可以用辛普森法则（@def:simpson-rule）来计算。下面的 Go 函数接收向量场、曲线及其速度，并对第3步的被积函数应用该法则。

```go file=examples/N2/lineint/lineint.go region=simpson
g := func(t float64) float64 {
    F, v := f(gamma(t)), dgamma(t)
    return F.X*v.X + F.Y*v.Y
}
h := (b - a) / float64(n)
s := g(a) + g(b)
for k := 1; k < n; k++ {
    w := 2.0
    if k%2 == 1 {
        w = 4
    }
    s += w * g(a+float64(k)*h)
}
return s * h / 3
```

::: example ex:li-opening (开头图中的功)
在@fig:li-work-along-curve中，设$\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$，$\boldsymbol{\gamma}(t) = (t, \sin t)$（$0 \le t \le 2\pi$）。则$\boldsymbol{\gamma}'(t) = (1, \cos t)$，$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sin t + 0.4 + 0.6 \cos t$。$\sin t$和$\cos t$在一个完整周期上的积分都是 0，所以
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (\sin t + 0.4 + 0.6\cos t) \, dt = 0.8\pi \approx 2.51 . $$
被积函数在两个接近$t = 2.95$和$t = 5.39$的零点之间为负，即曲线的虚线部分。
:::

::: example ex:li-circle (在单位圆周围)
设$\boldsymbol{\gamma}(t) = (\cos t, \sin t)$（$0 \le t \le 2\pi$），则$\boldsymbol{\gamma}'(t) = (-\sin t, \cos t)$。对旋转场$(-y, x)$，被积函数是$\sin^2 t + \cos^2 t = 1$，所以
$$ \int_{\boldsymbol{\gamma}} -y \, dx + x \, dy = 2\pi . $$
对径向场$(x, y)$，被积函数是$-\cos t \sin t + \sin t \cos t = 0$，线积分为 0。旋转场始终沿圆周方向推，而径向场与圆周垂直。
:::

::: example ex:li-two-paths (两条端点相同的路径)
设$\mathbf{F}(x, y) = (y^2, x)$。沿从$(0, 0)$到$(1, 1)$的线段$\boldsymbol{\gamma}_1(t) = (t, t)$，
$$ \int_{\boldsymbol{\gamma}_1} y^2 \, dx + x \, dy = \int_0^1 (t^2 + t) \, dt = \frac13 + \frac12 = \frac56 . $$
沿同两点之间的抛物线$\boldsymbol{\gamma}_2(t) = (t, t^2)$，有$dx = dt$和$dy = 2t \, dt$，所以
$$ \int_{\boldsymbol{\gamma}_2} y^2 \, dx + x \, dy = \int_0^1 (t^4 + 2t^2) \, dt = \frac15 + \frac23 = \frac{13}{15} . $$
两个值不同。一般来说，线积分依赖于路径，不只依赖于端点。@sec:li-conservative会找出只依赖端点的场。
:::

::: proposition prop:li-rules (线积分的规则)
设$\mathbf{F}$和$\mathbf{G}$是定义在开集$U$上的连续向量场，设$c \in \mathbb{R}$，且设$\boldsymbol{\gamma}$、$\boldsymbol{\gamma}_1$和$\boldsymbol{\gamma}_2$是位于$U$内的分段光滑曲线。

1. $\int_{\boldsymbol{\gamma}} (\mathbf{F} + c\mathbf{G}) \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} + c \int_{\boldsymbol{\gamma}} \mathbf{G} \cdot d\mathbf{r}$.
2. 如果$\boldsymbol{\gamma}_1$结束于$\boldsymbol{\gamma}_2$开始之处，则$\int_{\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} + \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$。
3. 如果$\lVert \mathbf{F} \rVert \le M$在$\boldsymbol{\gamma}$的轨迹上，且$L$是$\boldsymbol{\gamma}$的长度，则$\big| \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \big| \le M L$。
:::

::: proof
第1部分是积分在每一段上的线性性质。第2部分，连接后的曲线在$[a, b + d - c]$上，在$[a, b]$上是$\boldsymbol{\gamma}_1$，在$[b, b + d - c]$上是$t \mapsto \boldsymbol{\gamma}_2(t - b + c)$。第二段区间上的积分，经由平移$u = t - b + c$，等于$\boldsymbol{\gamma}_2$在$[c, d]$上的积分，该平移满足$du = dt$。第3部分，由柯西-施瓦茨不等式得$|\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)| \le M \lVert \boldsymbol{\gamma}'(t) \rVert$。在每一段上积分再相加。由@thm:arc-length-integral，各段上$\lVert \boldsymbol{\gamma}' \rVert$的积分之和为$L$。
:::

::: lean prop:li-rules
:::

## 由点确定的曲线

一条 GPS 轨迹或绘图程序的输出，会把曲线给成一列点$\mathbf{p}_0, \mathbf{p}_1, \dots, \mathbf{p}_m$，而没有公式。这时我们用依次连接这些点的折线代替曲线，并取每条弦中点处的向量场值：
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \approx \sum_{k=0}^{m-1} \mathbf{F}\Big( \frac{\mathbf{p}_k + \mathbf{p}_{k+1}}{2} \Big) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) . $$ {#eq:li-polyline}
这就是每条弦上的中点法则。用 Go 语言写为：

```go file=examples/N2/lineint/lineint.go region=polyline
s := 0.0
for k := 0; k+1 < len(p); k++ {
    d := Vec{p[k+1].X - p[k].X, p[k+1].Y - p[k].Y}
    m := Vec{(p[k].X + p[k+1].X) / 2, (p[k].Y + p[k+1].Y) / 2}
    F := f(m)
    s += F.X*d.X + F.Y*d.Y
}
return s
```

对旋转场和单位圆上$m$个等距点，该法则恰好给出$m \sin(2\pi/m)$，因为每条弦都垂直于过其中点的半径。对$m = 10, 100, 1000$，误差约为$-0.41$、$-0.0041$和$-0.000041$。点数增加到十倍，误差就减为原来的百分之一，与一维的中点法则相同。@exr:li-compute把同一个函数用于计算绕数。

::: pitfall pit:li-ds-or-dr
两个线积分的积分元素不同。在$\int_{\boldsymbol{\gamma}} f \, ds$中，元素是$ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$，它有范数但没有方向。在$\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$中，元素是向量$d\mathbf{r} = \boldsymbol{\gamma}'(t) \, dt$，它没有范数。常见错误是把$\lVert \boldsymbol{\gamma}' \rVert$代入第二个积分，或在第一个积分中漏掉它。
:::

::: check chk:li-integrals
1. 沿从 $(0, 0)$ 到 $(3, 4)$ 的线段计算 $\int_{\boldsymbol{\gamma}} x \, ds$。
2. 沿单位圆逆时针走一圈，计算$\int_{\boldsymbol{\gamma}} y \, dx - x \, dy$。
3. 计算力$\mathbf{F}(x, y, z) = (x, y, z)$沿螺旋线$(\cos t, \sin t, t)$（$0 \le t \le 2\pi$）所做的功。
:::
