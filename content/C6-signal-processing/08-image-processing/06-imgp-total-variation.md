---
title: 保持边缘
---

噪声在各处的差异都很大，而只含少数物体的图像只在轮廓处有大的差异。所以我们寻找一个接近数据、且各差异大小之和较小的图像。

::: definition def:imgp-total-variation (离散总变差)
对于一幅图像$u$，具有$M$行和$N$列，设$(Du)[i, j] \in \mathbb{R}^2$为前向差分的数对。
$$ \big( u[i, j+1] - u[i, j], \; u[i+1, j] - u[i, j] \big) . $$
第一个在最后一列取$0$，第二个在最后一行取$0$。$u$的**离散总变差**是
$$ \operatorname{TV}(u) = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} |(Du)[i, j]| . $$ {#eq:imgp-tv}
:::

::: lean def:imgp-total-variation
:::

对一行来说，这是$|u[j+1] - u[j]|$之和，如@def:bv-variation所示。高度为$h$的阶跃，总变差为$h$；两端相同的任何单调斜坡也是如此。所以这一度量不偏爱斜坡。平方和则会偏爱它：由$n$个相等部分组成的斜坡，其平方和为$n \cdot (\frac hn)^2 = \frac{h^2}{n}$。

参数为$\lambda > 0$时，对$f$的**总变差去噪**是一个问题：
$$ \min_u \; \tfrac12 \lVert u - f \rVert^2 + \lambda \operatorname{TV}(u) . $$ {#eq:imgp-rof}
Rudin、Osher 和 Fatemi 在 1992 年提出了它，形式为带约束的变分问题[@rudinosherfatemi1992]。对偶性将其转化为一个光滑问题。

设$D^{\mathsf T}$是线性映射$D \colon \mathbb{R}^{M \times N} \to (\mathbb{R}^2)^{M \times N}$的转置。若对所有$i, j$都有$|p[i, j]| \le 1$，则称向量场$p$$p[i,j] \in \mathbb{R}^2$是*容许的*。

::: theorem thm:imgp-chambolle (总变分去噪的对偶问题) {lean="none: the dual of total variation denoising needs convex duality for a problem in finite dimension with the projection onto a product of discs, which Mathlib does not give in this form"}
设$f$为一幅图像，$\lambda > 0$。

1. 问题@eq:imgp-rof有且仅有一个解$u^*$。它是$u^* = f - \lambda D^{\mathsf T} p^*$，其中$p^*$是使下式取值最小的任意容许场：
$$ F(p) = \tfrac12 \lVert f - \lambda D^{\mathsf T} p \rVert^2 . $$ {#eq:imgp-dual}
2. 所以 $u^* = f - P(f)$，其中 $P$是投影到紧凸集 $\{ \lambda D^{\mathsf T} p : p \text{ admissible} \}$上的正交投影。
3. 若$u = f - \lambda D^{\mathsf T} p$具有可容许的$p$，且$p[i,j] \cdot (Du)[i,j] = |(Du)[i,j]|$对所有$i, j$成立，则$u = u^*$。
:::

::: proof
@eq:imgp-rof中的目标函数连续且严格凸，并且在$\lVert u \rVert \to \infty$时趋于$\infty$。因此它有且仅有一个极小值点$u^*$。我们对$\frac12 \lVert u - f \rVert^2 + g(Du)$应用@thm:ldual-fenchel，取$g(z) = \lambda \sum |z[i,j]|$。第一项的共轭是$\frac12 \lVert w \rVert^2 + \langle w, f \rangle$。共轭$g^*(y)$在$|y[i,j]| \le \lambda$都成立时为$0$，否则为$\infty$。记$y = -\lambda p$。对偶问题是最大化
$$ -\tfrac12 \lVert \lambda D^{\mathsf T} p \rVert^2 + \langle \lambda D^{\mathsf T} p, f \rangle = \tfrac12 \lVert f \rVert^2 - \tfrac12 \lVert f - \lambda D^{\mathsf T} p \rVert^2 $$
（在容许的$p$上取值）。容许场构成紧集，所以存在最大点$p^*$，且它是最小问题$F$的一个极小值点。对每个这样的$p^*$，@eq:ldual-fenchel-kkt中的第一个条件就是$-\lambda D^{\mathsf T} p^* = u^* - f$。这就是第1部分。

第2部分中的集合是紧凸集在线性映射下的像，因此它紧且凸。由第1部分，$\lambda D^{\mathsf T} p^*$是这个集合中离$f$最近的点。

第3部分：设$v$为任意图像。由$\mathbb{R}^2$中的柯西-施瓦茨不等式得$\operatorname{TV}(v) \ge \sum p[i,j] \cdot (Dv)[i,j] = \langle D^{\mathsf T} p, v \rangle$，当$v = u$时取等号。所以$\lambda \operatorname{TV}(v) \ge \lambda \operatorname{TV}(u) + \langle f - u, v - u \rangle$。加上恒等式$\frac12 \lVert v - f \rVert^2 = \frac12 \lVert u - f \rVert^2 + \langle u - f, v - u \rangle + \frac12 \lVert v - u \rVert^2$。由该等式可知，目标函数在$v$处的值不小于它在$u$处的值。
:::

图像的平均值被保持：$D$把常数图像映射到$0$，所以$D^{\mathsf T} p$的各分量之和为$0$。

::: example ex:imgp-step (不带噪声的台阶)
设$f = (0, 0, 0, 0, 4, 4, 4, 4)$为一行图像，且$\lambda = 2$。我们猜测解是台阶，位置不变。在一行中，$p$的第二分量不起作用，下面只列出第一分量。场$p = (\frac14, \frac12, \frac34, 1, \frac34, \frac12, \frac14, 0)$是容许的。它的最后一项是$0$，因为没有差分用到它。取$p[-1] = 0$时，$(D^{\mathsf T} p)[j] = p[j-1] - p[j]$在左半部分为$-\frac14$，在右半部分为$\frac14$。所以
$$ u = f - 2 D^{\mathsf T} p = (0.5, 0.5, 0.5, 0.5, 3.5, 3.5, 3.5, 3.5) . $$
它唯一的差分是$3$，位于$p = 1$处。由@thm:imgp-chambolle的第3部分可知，这就是解。台阶的位置不变，高度$4$减少了$1$。
:::

对于高度为$h$、左侧有$m_1$个像素、右侧有$m_2$个像素的台阶，同一个场也适用。若$\lambda (\frac{1}{m_1} + \frac{1}{m_2}) \le h$，左侧升高$\frac{\lambda}{m_1}$，右侧降低$\frac{\lambda}{m_2}$。当$\lambda$更大时，同一个场乘以$\frac{h}{\lambda} \big( \frac{1}{m_1} + \frac{1}{m_2} \big)^{-1} < 1$是容许的，并给出常数平均值。因此由第3部分可知，这个平均值就是解。

## 求解该问题

函数$F$凸且光滑，其梯度为$-\lambda D u$，其中$u = f - \lambda D^{\mathsf T} p$。梯度的Lipschitz常数为$\lambda^2 \lVert D \rVert^2 \le 8 \lambda^2$，因为$\lVert D \rVert \le \sqrt 8$（@exr:imgp-gradient-norm）。到容许场集合上的投影，会把每个长度超过$1$的向量除以它的长度。因此@def:prox-fista适用，步长为$\frac{1}{8\lambda^2}$。

::: algorithm alg:imgp-chambolle (总变分去噪)
输入：图像$f$，有$m$行和$n$列；参数$\lambda$，取值为`l`；以及步数`steps`。`Diff`为$D$，`DiffT`为$D^{\mathsf T}$。场$p$和$q$都从$0$开始。

```go file=examples/C6/imaging/variation.go region=chambolle
primal := func(x, y Image) Image { // u = f - l D^T p
    v := DiffT(x, y)
    return New(m, n, func(i, j int) float64 { return f[i][j] - l*v[i][j] })
}
t := 1.0
for step := 0; step < steps; step++ {
    dx, dy := Diff(primal(qx, qy))
    next := (1 + math.Sqrt(1+4*t*t)) / 2
    for i := range px {
        for j := range px[i] {
            x := qx[i][j] + dx[i][j]/(8*l)
            y := qy[i][j] + dy[i][j]/(8*l)
            r := math.Max(1, math.Hypot(x, y))
            x, y = x/r, y/r // the projection onto the unit disc
            qx[i][j] = x + (t-1)/next*(x-px[i][j])
            qy[i][j] = y + (t-1)/next*(y-py[i][j])
            px[i][j], py[i][j] = x, y
        }
    }
    t = next
}
return primal(px, py)
```
:::

设$p_k$是经过$k$步之后的场，且$u_k = f - \lambda D^{\mathsf T} p_k$。起点$p_0 = 0$到$p^*$的距离至多为$\sqrt{MN}$，因此由@thm:prox-fista-rate可得
$$ F(p_k) - F(p^*) \le \frac{16 \, \lambda^2 M N}{(k+1)^2} , \qquad \lVert u_k - u^* \rVert \le \frac{\sqrt{32} \, \lambda \sqrt{MN}}{k + 1} . $$ {#eq:imgp-rate}
第二个界由第一个界推出。由于$u^* = f - P(f)$，有$\langle u^*, u_k - u^* \rangle \ge 0$，所以有$\frac12 \lVert u_k - u^* \rVert^2 \le \frac12 \lVert u_k \rVert^2 - \frac12 \lVert u^* \rVert^2$。对@ex:imgp-step中的台阶，均方误差的平方根在$10$步后为$0.157$，在$50$步后为$0.0026$。该界给出$1.03$和$0.222$。

@fig:imgp-total-variation展示了该方法在一幅含两个平面图形的图像上的效果。

::: figure fig:imgp-total-variation {fig=c6-imgp-total-variation width=0.9}
值为$1$的圆盘和值为$0.5$的角形，加上$0.2$的噪声；宽度为$0.8$的高斯滤波；以及取$\lambda = 0.2$的总变分去噪。
:::

高斯滤波器的均方误差平方根为$0.101$。宽度$0.8$是从$0.6$到$2$的八个宽度中最好的。总变分去噪的误差为$0.044$。总变分从含噪图像的$1510$降到$164$，而干净图像的总变分是$163$。但是，平滑渐变的图像会出现小的阶梯，细小纹理也会随噪声一起丢失。

::: check chk:imgp-total-variation
1. 计算图像的$\operatorname{TV}$，该图像除一个内部像素值为$1$外，其余部分为$0$。
2. 若$f$为常数，@eq:imgp-rof的解是什么？
3. 一个台阶有$m_1 = 10$，$m_2 = 40$，高度为$1$。当$\lambda = 2$时，它缩短多少？
:::
