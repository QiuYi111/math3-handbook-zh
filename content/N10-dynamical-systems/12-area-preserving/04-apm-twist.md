---
title: 扭转映射
---

当$K = 0$时，映射$T_0(\theta, r) = (\theta + r, r)$保持每个圆$r = c$不变，并把它转过角度$c$。半径$r$越大，转得越快，所以径向线段一段比一段转得更斜。@fig:apm-twist展示了这一点，也表明小的$K$会使像弯曲，但不改变倾斜方向。

::: figure fig:apm-twist {fig=n10-apm-twist panels=2 width=1.0}
线段$V$从$(1, 0.4)$到$(1, 2.4)$，以及它在平面上的像$T_K V$和$T_K^2 V$。(a)~$K = 0$：像是直线，向右倾斜，第二个的倾斜度是第一个的两倍。(b)~$K = 0.97$：像是曲线，但沿每条曲线，角度仍随$r$增大，所以每条曲线与每条竖直线至多相交一次。
:::

::: definition def:apm-twist-map (扭映射)
设$I$是一个区间。圆柱面$\mathbb{S} \times I$上的**扭转映射**是一个保面积映射，它的提升$F(\theta, r) = (\theta', r')$在每一点都满足$\partial\theta' / \partial r > 0$。如果$I$是闭的，那么$F$也把$\mathbb{R} \times I$的每条边界线$r = c$映到自身。
:::

该条件说明$\theta'$沿每条径向线段增长，这正是@fig:apm-twist所展示的内容。

::: definition def:apm-standard-map (标准映射)
当$K \in \mathbb{R}$时，**标准映射**是$T_K$，它定义在@eq:apm-standard上，可以在圆柱面$\mathbb{S} \times \mathbb{R}$上，也可以在环面$\mathbb{S} \times \mathbb{S}$上。
:::

由@eq:apm-jacobian，$\partial\theta'/\partial r = 1$，所以$T_K$是圆柱面上的扭转映射。这个名字来自Chirikov[@chirikov1979]，他证明了许多系统在共振附近都可以化简为它。@fig:apm-standard展示了它的相图如何随$K$变化。

::: figure fig:apm-standard {fig=n10-apm-standard panels=3 width=1.0}
对于$K = 0.5$、$0.97$和$2$，环面上的标准映射。在$20$条$800$步的轨道中，切向量增长缓慢的那些轨道画成深色：其中$19$条、$11$条和$9$条。由$90$×$90$个格点组成的网格中，亮的格子被$(0.001, 0.001)$的轨道在$10^5$步内访问到。在$K = 0.5$时，这些格子占不到$5$%；在$K = 2$时，占一半以上。
:::

## 生成函数

两个角确定一段轨道。已知$\theta$和$\theta'$的升力，公式$T_K$可得出$r' = \theta' - \theta$和$r = \theta' - \theta - K\sin\theta$。
$$ h(\theta, \theta') = \tfrac12 (\theta' - \theta)^2 - K\cos\theta $$ {#eq:apm-standard-h}
这两个式子写成$r = -\partial_1 h(\theta, \theta')$和$r' = \partial_2 h(\theta, \theta')$，其中$\partial_1$和$\partial_2$是对两个变量的偏导数。具有这一性质的函数叫做该映射的生成函数。

::: theorem thm:apm-generating-function (生成函数)
设$h$在$C^2$类中，定义在一对变量$(x, x')$的开集上，且满足$\partial_1 \partial_2 h < 0$。假设$F(x, y) = (x', y')$由下式定义：
$$ y = -\partial_1 h(x, x') , \qquad y' = \partial_2 h(x, x') . $$ {#eq:apm-generating}

1. $\det DF = 1$，所以$F$在单射的范围内保面积，且$\partial x'/\partial y = -1/\partial_1\partial_2 h > 0$。
2. 序列$(x_k, y_k)$若对所有$k$都满足$y_k = -\partial_1 h(x_k, x_{k+1})$，则它是$F$的轨道，当且仅当
$$ \partial_2 h(x_{k-1}, x_k) + \partial_1 h(x_k, x_{k+1}) = 0 \quad \text{for every } k . $$ {#eq:apm-euler-lagrange}
:::

::: proof
1. 记$h_{ij}$为在$(x, x')$处的二阶导数。把$y = -\partial_1 h(x, x')$分别对$x$或$y$求导（另一个固定），得到$\partial x'/\partial y = -1/h_{12}$和$\partial x'/\partial x = -h_{11}/h_{12}$。再由$y' = \partial_2 h(x, x')$得到$\partial y'/\partial y = -h_{22}/h_{12}$和$\partial y'/\partial x = h_{12} - h_{11}h_{22}/h_{12}$。$DF$的行列式是
$$ \frac{h_{11}h_{22}}{h_{12}^2} + \frac{1}{h_{12}} \Big( h_{12} - \frac{h_{11}h_{22}}{h_{12}} \Big) = 1 . $$
2. 当$y_k = \partial_2 h(x_{k-1}, x_k)$时，这个序列构成一个轨道；它是@eq:apm-generating中从$k - 1$到$k$这一步的后半部分。由于$y_k = -\partial_1 h(x_k, x_{k+1})$，因此它就是@eq:apm-euler-lagrange。
:::

条件2说明，在每个$x_{a+1}, \dots, x_{b-1}$中，和$\sum_{k=a}^{b-1} h(x_k, x_{k+1})$具有一个临界点，且端点保持固定。因此，轨道是离散作用的临界点，如同力学中的变分原理。对于标准映射$\partial_1\partial_2 h = -1$，@eq:apm-euler-lagrange变为
$$ \theta_{k+1} - 2\theta_k + \theta_{k-1} = K\sin\theta_k , $$ {#eq:apm-lagrange}
摆方程的离散形式$\theta'' = K\sin\theta$。轨道是一列角度，半径随之由$r_k = \theta_k - \theta_{k-1}$给出。

## 周期轨道作为临界点

若对所有$k$都有$\theta_{k+q} = \theta_k + 2\pi p$和$r_{k+q} = r_k$成立，则提升轨道具有类型$p/q$，其中$q \ge 1$且$p$为整数。它在圆柱面上给出周期为$q$的周期轨道，沿该轨道角度完成$p$次转动。这类轨道是……的临界点。
$$ W(\theta_0, \dots, \theta_{q-1}) = \sum_{k=0}^{q-1} h(\theta_k, \theta_{k+1}) , \qquad \theta_q = \theta_0 + 2\pi p . $$ {#eq:apm-action}
确实，$h(\theta + 2\pi, \theta' + 2\pi) = h(\theta, \theta')$，所以$\partial W/\partial\theta_k = 0$在$k$处为@eq:apm-lagrange，对$k = 0$也是如此。

当每个$\theta_k$增加$2\pi$且$W \ge \frac12 \sum (\theta_{k+1} - \theta_k)^2 - q|K|$时，函数$W$保持不变，所以当角度分散开时，$W$趋于$+\infty$，并取得最小值。标准映射对每个$p$和每个$q \ge 1$都有类型为$p/q$的周期轨道。$W$还有第二个临界点，是鞍点，给出第二条轨道。当$K = 0.8$且类型为$1/3$时，最小值对应经过$\theta = 0$的轨道，该轨道是双曲型的；鞍点对应经过$\theta = \pi$的轨道，该轨道是椭圆型的（@fig:apm-birkhoff）。

`symplectic`包中的函数`PeriodicOrbit`通过在@eq:apm-lagrange上使用牛顿法来求这样的轨道，从角度$c + 2\pi pk/q$开始，其中$c = 0$或$c = \pi$。其矩阵是$W$的 Hessian 矩阵，为带角的三对角矩阵：对角线上是$2 + K\cos\theta_k$，其旁边是$-1$。

::: algorithm alg:apm-standard-map (标准映射的轨道)
1. 输入：$K$，起点$(\theta, r)$和步数$n$
2. $M \leftarrow I$；将$\theta$和$r$对$2\pi$取模
3. 重复$n$次：$M \leftarrow DT_K(\theta) \, M$乘@eq:apm-jacobian；$r \leftarrow r + K\sin\theta$；$\theta \leftarrow \theta + r$；将两者对$2\pi$取模，并记录$(\theta, r)$
4. 输出这些点，以及起点的$M = DT_K^n$；后者的行列式必须为$1$。
:::

函数`Orbit`按此算法进行。积$M$由链式法则等于$T_K^n$的导数，可用作算术运算的检验。

```go file=examples/N10/symplectic/symplectic.go region=standard
pts := make([][2]float64, 0, n+1)
M := Identity
theta, r = Mod2Pi(theta), Mod2Pi(r)
pts = append(pts, [2]float64{theta, r})
for k := 0; k < n; k++ {
    M = Jacobian(K, theta).Mul(M) // the chain rule
    theta, r = Standard(K, theta, r)
    theta, r = Mod2Pi(theta), Mod2Pi(r) // the map has period 2 pi in both
    pts = append(pts, [2]float64{theta, r})
}
return pts, M
```

当$K = 0.97$时，从$(1, 2)$出发走$50$步，$M$的最大元素大小为$8.58$，并且$\det M = 0.999999999999943$。行列式只因舍入而偏离$1$，因为每个因子的行列式都恰好是$1$。

::: check chk:apm-twist
1. $(\theta, r) \mapsto (\theta - r, r)$是否是@def:apm-twist-map意义下的扭映射？它的逆呢？
2. 求$T_0$的生成函数，以及$T_0$从@eq:apm-euler-lagrange得到的轨道。
3. 对$0 < K < 2\pi$，在圆柱面上求$T_K$的类型为$0/1$和$1/1$的轨道。
:::
