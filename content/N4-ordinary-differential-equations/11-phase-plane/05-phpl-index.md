---
title: 闭合曲线的指数
---

沿一条闭合曲线走一圈，观察场的方向。回到起点时，箭头方向与出发时相同，因此它转过了整数个整圈，这个整数称为曲线的索引。只要曲线不经过平衡点，曲线移动时索引不会改变。因此，索引能检测到曲线内部的平衡点，而@sec:phpl-equilibrium-index表明它也能检测到闭合轨道内部的平衡点。

在本节和下一节中，只要有助于理解，就把$\mathbb{R}^2$与$\mathbb{C}$视为同一个集合，并用$S^1$表示单位圆。一条闭合曲线是满足$\gamma(0) = \gamma(1)$的连续映射$\gamma \colon [0, 1] \to \mathbb{R}^2$。

## 连续的角度

$S^1$上一点的角度只确定到相差$2\pi$的整数倍为止。对于分段光滑曲线，N2 中@thm:winding-integer的证明通过角度场的线积分来构造连续角度。连续曲线也需要这样的角度，而下面的证明更简短。

::: lemma lem:phpl-lift (连续的角度)
设$u \colon [0, 1] \to S^1$连续，并设$\theta_0$是满足$u(0) = (\cos\theta_0, \sin\theta_0)$的数。存在唯一的连续映射$\theta \colon [0, 1] \to \mathbb{R}$，使得$\theta(0) = \theta_0$，且对所有$s$都有$u(s) = (\cos\theta(s), \sin\theta(s))$。
:::

::: proof
对$S^1$中的两点$v, w$，且$w \ne -v$，设$\angle(v, w) \in (-\pi, \pi)$为从$v$到$w$的角。它是叉积$v_1 w_2 - v_2 w_1$和点积$v \cdot w$的$\operatorname{atan2}$，且在$w \ne -v$处连续。映射$u$一致连续，所以存在$n$，当$|s - s'| \le 1/n$时$|u(s) - u(s')| < 2$。于是对这样的$s$，$u(s') \ne -u(s)$成立，$s'$。设$s_k = k/n$。对$s_k \le s \le s_{k+1}$定义$\theta(s) = \theta(s_k) + \angle(u(s_k), u(s))$，其中对$k = 0, 1, \dots, n - 1$逐步定义。这个$\theta$连续，并且是$u(s)$的一个角，因为将$u(s_k)$旋转$\angle(u(s_k), u(s))$得到$u(s)$。

如果$\theta$和$\tilde\theta$是两个这样的函数，那么$(\theta - \tilde\theta)/(2\pi)$是取整数值的连续函数，因此是常数，且在$s = 0$处等于$0$。
:::

::: definition def:phpl-index-curve (曲线的指数)
设$\gamma$是$W$中的一条闭合曲线，场$\mathbf{f}$在其上无零点。设$\theta$是$u = \mathbf{f} \circ \gamma / \lVert \mathbf{f} \circ \gamma \rVert$的一个连续角度。曲线$\gamma$关于$\mathbf{f}$的**指数**是
$$ I_{\mathbf{f}}(\gamma) = \frac{\theta(1) - \theta(0)}{2\pi} . $$ {#eq:phpl-index}
:::

::: lean def:phpl-index-curve
:::

由$u(1) = u(0)$可知，指数是整数。由@lem:phpl-lift中的唯一性，把$\theta_0$改变$2\pi k$会给所有$\theta$加上同一个$2\pi k$，因此指数与初始角度的选取无关。同样的定义给出$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$中任意闭合曲线$\alpha$关于原点的环绕数，其中$u = \alpha / \lVert \alpha \rVert$。所以$I_{\mathbf{f}}(\gamma)$是曲线$\mathbf{f} \circ \gamma$关于$\mathbf{0}$的环绕数；当这条曲线分段光滑时，由@thm:winding-integer的证明可知，它就是@def:winding-number的环绕数$w(\mathbf{f} \circ \gamma, \mathbf{0})$。@fig:phpl-index-curve展示了场$\mathbf{f}(z) = z^2$和单位圆的情形：当$\gamma$绕行一圈时，$\mathbf{f} \circ \gamma$绕行两圈，指数为$2$。

::: figure fig:phpl-index-curve {fig=n4-phpl-index-curve panels=2 width=1.0}
(a) 场$\mathbf{f}(x, y) = (x^2 - y^2, \, 2xy)$，即$z \mapsto z^2$，在单位圆上$16$个点处的值；这些点从$(1, 0)$开始逆时针编号。(b) 同样的箭头从原点画出，编号相同。当这些点绕圆走一圈时，箭头的尖端绕原点走两圈，所以该圆的指数是$2$。
:::

当$\gamma$是分段$C^1$曲线且$\mathbf{f}$属于$C^1$类时，由 N2 中曲线$\mathbf{f} \circ \gamma$的积分@eq:li-winding可得一个公式。记$F = f \circ \gamma$和$G = g \circ \gamma$。于是
$$ I_{\mathbf{f}}(\gamma) = \frac{1}{2\pi} \int_0^1 \frac{F G' - G F'}{F^2 + G^2} \, ds = \frac{1}{2\pi} \oint_\gamma \frac{f \, dg - g \, df}{f^2 + g^2} . $$ {#eq:phpl-index-integral}
在最后一种形式中，$df$和$dg$分别是$f$和$g$在$W$上的微分，而该积分是沿$\gamma$的 N2 中的线积分。

## 不变性

想象一个人牵着狗在树旁走动。如果狗绳比人到树的距离短，那么人绕树几圈，狗也绕树几圈。

::: lemma lem:phpl-dog (牵着绳子的狗)
设$\alpha$和$\beta$是$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$中的闭合曲线，且对所有$s$都有$\lVert \beta(s) - \alpha(s) \rVert < \lVert \alpha(s) \rVert$。则$\alpha$和$\beta$关于$\mathbf{0}$的环绕数相同。
:::

::: proof
用复数表示，设$w = \beta / \alpha = 1 + (\beta - \alpha)/\alpha$。于是$|w(s) - 1| < 1$，所以$w(s)$位于右半平面。它的主辐角$\arg w(s) \in (-\pi/2, \pi/2)$在$s$上连续，并且$\arg w(1) = \arg w(0)$，因为$w(1) = w(0)$。若$\theta$是$\alpha$的连续角度，则$\theta + \arg w$是$\beta = \alpha w$的连续角度。从$s = 0$到$s = 1$，两个角度的变化量相同。
:::

::: theorem thm:phpl-index-homotopy (指数不变)
设$F \colon [0, 1] \times [0, 1] \to \mathbb{R}^2 \setminus \{ \mathbf{0} \}$连续，且对所有$\lambda$都有$F(0, \lambda) = F(1, \lambda)$。则闭合曲线$F(\cdot, \lambda)$关于$\mathbf{0}$的环绕数与$\lambda$无关。特别地：

1. 若$H \colon [0, 1] \times [0, 1] \to W$连续，每个$H(\cdot, \lambda)$都是闭合曲线，且$\mathbf{f}$在$H$的像上无零点，则$I_{\mathbf{f}}(H(\cdot, 0)) = I_{\mathbf{f}}(H(\cdot, 1))$；
2. 若$\mathbf{f}$和$\mathbf{g}$是闭合曲线$\gamma$上无零点的连续向量场，且在$\gamma$的每一点处都不指向相反方向，则$I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$。
:::

::: proof
正方形是紧致的，所以$\lVert F \rVert$存在最小值$m > 0$，且$F$在整体上一致连续。选取$N$使得当$|\lambda - \mu| \le 1/N$成立时，有$\lVert F(s, \lambda) - F(s, \mu) \rVert < m$。由@lem:phpl-dog可知，曲线$F(\cdot, k/N)$和$F(\cdot, (k + 1)/N)$对每个$k$具有相同的环绕数，因此它们都具有相同的环绕数。

第 1 种情形取$F(s, \lambda) = \mathbf{f}(H(s, \lambda))$。第 2 种情形取$F(s, \lambda) = (1 - \lambda) \mathbf{f}(\gamma(s)) + \lambda \mathbf{g}(\gamma(s))$。它永远不为$\mathbf{0}$：如果有一个零点满足$0 < \lambda < 1$，那么$\mathbf{g}(\gamma(s))$就会是$\mathbf{f}(\gamma(s))$的负倍数。
:::

::: corollary cor:phpl-index-disc (非零指数需要一个平衡点)
设以$\mathbf{c}$为圆心、半径为$r$的闭圆盘$D$包含在$W$内，$\gamma(s) = \mathbf{c} + r(\cos 2\pi s, \sin 2\pi s)$是它的边界。若$I_{\mathbf{f}}(\gamma) \ne 0$，则$\mathbf{f}$在$D$内有一个零点。
:::

::: proof
如果$\mathbf{f}$在$D$中没有零点，那么$H(s, \lambda) = \mathbf{c} + (1 - \lambda) r (\cos 2\pi s, \sin 2\pi s)$满足@thm:phpl-index-homotopy的第 1 部分。曲线$H(\cdot, 1)$是常值曲线，所以它的角度也是常值。于是$I_{\mathbf{f}}(\gamma) = 0$。
:::

## 闭合等值线的指数

连续角度也补全了第三章中的结论：它对保守系统证明了@prop:phpl-period。

::: proposition prop:phpl-closed-level (闭合的等值曲线是一条轨道)
设$C \subset W$紧致且不变，并设$h \colon C \to S^1$是同胚。如果$C$不含平衡点，那么$C$是一条周期轨道。
:::

::: proof
设$\mathbf{x}$是$C$中的解。由@thm:exu-blowup可知它对所有时间都存在。在每个区间$[-n, n]$上应用@lem:phpl-lift，映射$h \circ \mathbf{x}$在$\mathbb{R}$上有连续的角度$\theta$。若$\mathbf{x}$不是周期的，则它是单射，因而$\theta$也是单射，因为角度相同就对应同一个点。在$\mathbb{R}$上连续且单射的函数严格单调，不妨设递增。若$\theta$有上界，则$\theta(t)$在$t \to \infty$时收敛，于是$\mathbf{x}(t)$收敛到$C$中的一点，该点是平衡点（@sec:phpl-nullclines），矛盾。若$\theta$无上界，则它取$\theta(0)$和$\theta(0) + 2\pi$两个值，于是$\mathbf{x}$不是单射，再次矛盾。所以$\mathbf{x}$是周期的。设$T$为它的最小周期。则$\theta$在$[0, T)$上单射，因而严格单调，所以$\theta(T) \ne \theta(0)$，并且$\theta(T) - \theta(0)$是$2\pi$的非零倍数。由介值定理，$\theta$取遍它们之间的所有值，因此轨道就是整个$C$。
:::

首积分等值集的一个连通分支如果是闭合曲线，并且像@prop:phpl-period的证明中那样与等值集的其余部分隔开，它就满足假设。

## 计算指数

程序无法直接追踪连续角度，但可以把小的转角相加。按顺序在曲线上取点$\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$，其中$\mathbf{p}_n = \mathbf{p}_0$，并把从$\mathbf{f}(\mathbf{p}_k)$到$\mathbf{f}(\mathbf{p}_{k+1})$的角度相加。如果相邻两点之间场的转角小于$\pi$，那么每一项都是连续角度的真实变化量，总和等于$2\pi$乘以指数。

::: algorithm alg:phpl-index (多边形的指数)
1. 输入：场$\mathbf{f}$和闭合曲线上按顺序排列的点$\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$
2. $S \leftarrow 0$
3. 对$k = 0, 1, \dots, n - 1$，令$\mathbf{p}_n = \mathbf{p}_0$：
4. $\quad$$\mathbf{a} \leftarrow \mathbf{f}(\mathbf{p}_k)$赋值给$\mathbf{b} \leftarrow \mathbf{f}(\mathbf{p}_{k+1})$；如果$\mathbf{a} = \mathbf{0}$，报错并停止
5. $\quad$ $\delta \leftarrow \operatorname{atan2}(a_1 b_2 - a_2 b_1, \, \mathbf{a} \cdot \mathbf{b})$；如果 $|\delta| > \pi/2$，停止并要求更多数据点
6. $\quad$ $S \leftarrow S + \delta$
7. 返回$S / (2\pi)$
:::

`phase`包中的函数`Index`实现该算法。

```go file=examples/N4/phase/phase.go region=index
n := len(pts)
total := 0.0
for k := 0; k < n; k++ {
    a := f(0, pts[k][:])
    b := f(0, pts[(k+1)%n][:])
    if a[0] == 0 && a[1] == 0 {
        return 0, ErrZero
    }
    cross := a[0]*b[1] - a[1]*b[0]
    dot := a[0]*b[0] + a[1]*b[1]
    turn := math.Atan2(cross, dot)
    if math.Abs(turn) > MaxTurn {
        return 0, ErrCoarse
    }
    total += turn
}
return total / (2 * math.Pi), nil
```

第 5 步的检验只是一种保护措施，并非证明。在相邻两点之间，场可能先转一圈、再回到几乎相同的方向，这时求和就会漏掉整圈的转动。当单位圆上取$64$个点时，对$z^2$，程序返回$2$；对鞍点$(x, -y)$，程序返回$-1$；对三个场$z$、$iz$和$-z$中的每一个，程序都返回$1$。

::: pitfall pit:phpl-index-coarse (点太少)
在单位圆上，场$z^5$在相邻两点之间转过$5 \cdot 2\pi/n$。取$n = 8$个点时，每次转角为$5\pi/4$，大于$\pi$，各主角之和给出$-3$，而不是$5$。第5步的检验就在这里让程序停止。取足够多的点，使场在相邻两点之间只转过很小的角度，并检查当$n$加倍时结果是否保持不变。
:::

::: check chk:phpl-index
1. 单位圆关于向量场$\mathbf{f}(z) = \bar z$的索引是多少，即$(x, -y)$？
2. 向量场$\mathbf{f}$在闭圆盘$D$上没有零点。它的边界圆的索引是多少？
3. 两个向量场$\mathbf{f}$和$\mathbf{g}$在闭曲线$\gamma$上满足$\mathbf{f} \cdot \mathbf{g} > 0$。为什么$I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$？
:::
