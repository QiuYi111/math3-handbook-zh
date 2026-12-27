---
title: 旋转指数
---

沿一条闭曲线走一圈，观察你面朝的方向。回到起点时，你面朝的方向和出发时相同，所以这个方向转过了整数个整圈。这个整数就是旋转指数。本节用角函数来定义旋转指数，证明它不依赖于所做的选择，并说明曲线经过正则曲线变形时，旋转指数不变。

## 闭曲线及其指数

闭正则曲线$\boldsymbol{\gamma} : [a, b] \to \mathbb{R}^2$若属$C^k$类，是指其以周期$b - a$延拓到$\mathbb{R}$后属$C^k$类。当$k = 1$时，这意味着$\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$且$\boldsymbol{\gamma}'(a) = \boldsymbol{\gamma}'(b)$。它的单位切向量$\mathbf{T} = \boldsymbol{\gamma}'/\lVert \boldsymbol{\gamma}' \rVert$在$[a, b]$上连续，所以由@thm:gpc-lifting知它有角函数$\theta$。由于$\mathbf{e}(\theta(b)) = \mathbf{T}(b) = \mathbf{T}(a) = \mathbf{e}(\theta(a))$，差$\theta(b) - \theta(a)$是$2\pi$的整数倍。

::: definition def:gpc-rotation-index (旋转指数)
设闭合正则平面曲线$\boldsymbol{\gamma}$在$[a, b]$上属于$C^1$类，则**旋转指数**是整数
$$ n_{\boldsymbol{\gamma}} = \frac{\theta(b) - \theta(a)}{2\pi} , $$
其中$\theta$是$\boldsymbol{\gamma}$的角函数。
:::

::: lean def:gpc-rotation-index
:::

::: theorem thm:gpc-rotation-integer (旋转数的性质)
设$\boldsymbol{\gamma}$是在$[a, b]$上属于$C^1$类的闭正则平面曲线。

1. 整数$n_{\boldsymbol{\gamma}}$与角度函数的选择无关。
2. 在满足$h' > 0$的重参数化$t = h(u)$下，它不变；在反向$u \mapsto \boldsymbol{\gamma}(a + b - u)$下，它改变符号。
3. 它不依赖于起点：从$c$到$c + (b - a)$的同一曲线具有相同的索引。
4. 若$\boldsymbol{\gamma}$属于$C^2$类，长度为$L$，且$\boldsymbol{\beta}$是它的弧长参数化，则
$$ n_{\boldsymbol{\gamma}} = \frac{1}{2\pi} \int_0^L \kappa_s(s)\,ds . $$ {#eq:gpc-index-integral}
:::

::: proof
1. 两个角函数相差一个常数，它在$\theta(b) - \theta(a)$中抵消。

2. 若$\tilde{\boldsymbol{\gamma}} = \boldsymbol{\gamma} \circ h$，其中$h' > 0$，则$\tilde{\boldsymbol{\gamma}}' = h'\,(\boldsymbol{\gamma}' \circ h)$的单位切向量是$\mathbf{T} \circ h$，所以$\theta \circ h$是$\tilde{\boldsymbol{\gamma}}$的角函数。它在两端取值相同。反向曲线的单位切向量为$-\mathbf{T}(a + b - u) = \mathbf{e}(\theta(a + b - u) + \pi)$，所以它的角度改变$\theta(a) - \theta(b)$。

3. 将$\boldsymbol{\gamma}$周期性地延拓至$\mathbb{R}$，并取$\mathbb{R}$上的角度函数$\theta$，由@thm:gpc-lifting后的注记可知。函数$t \mapsto \theta(t + b - a) - \theta(t)$是连续的，且取值于$2\pi\mathbb{Z}$，因此它是常数。它在$t = c$处的值是$2\pi$倍的$c$的索引，而在$t = a$处的值是$2\pi n_{\boldsymbol{\gamma}}$。

4. 由第2部分可知，可使用$\boldsymbol{\beta}$，且由@prop:gpc-angle-derivative知其角度函数具有$\theta' = \kappa_s$。从$0$积分到$L$。
:::

积分@eq:gpc-index-integral是切线的总有向旋转量。有些书籍将其作为旋转指数的定义。这仅适用于$C^2$类曲线，而通过角度函数定义则只需$C^1$。

## 作为环绕数的旋转指数

N2用小金环绕数测量了一条闭合曲线绕某点转多少圈，所用的是@def:winding-number的环绕数。旋转指数也是环绕数，是速度曲线$\boldsymbol{\gamma}'$的环绕数。由于$\boldsymbol{\gamma}$是正则的，该速度曲线从不经过$\mathbf{0}$。

::: proposition prop:gpc-winding-tangent (作为绕数的旋转指数)
对于一条$C^2$类的闭合正则平面曲线$\boldsymbol{\gamma}$，有$n_{\boldsymbol{\gamma}} = w(\boldsymbol{\gamma}', \mathbf{0})$。
:::

::: proof
曲线$\boldsymbol{\gamma}' = (x', y')$是闭合的，且属于$C^1$类。由@eq:li-winding可知，
$$ w(\boldsymbol{\gamma}', \mathbf{0}) = \frac{1}{2\pi} \int_a^b \frac{x'y'' - y'x''}{x'^2 + y'^2}\,dt = \frac{1}{2\pi} \int_a^b \kappa_s\, \lVert \boldsymbol{\gamma}' \rVert\,dt , $$
由@eq:gpc-signed-formula可知。取$ds = \lVert \boldsymbol{\gamma}' \rVert\,dt$，最后一个积分变为$\int_0^L \kappa_s\,ds$，再由@eq:gpc-index-integral即可完成证明。
:::

@thm:winding-integer在N2中的证明通过积分构造了$\boldsymbol{\gamma}(t) - \mathbf{p}$的角度函数。该方法需要沿一条$C^1$类的曲线进行积分，因此命题要求$\boldsymbol{\gamma}$属于$C^2$类。提升定理只需连续性。

::: example ex:gpc-index-examples (圆、八字形和蚶线)
圆$(\cos kt, \sin kt)$，$0 \le t \le 2\pi$，绕行$k$圈。其角度函数为$kt + \pi/2$，所以其指数为$k$，对每个整数$k \ne 0$都成立。

八字形$\boldsymbol{\gamma}(t) = (\sin t, \sin t\cos t)$，$0 \le t \le 2\pi$，有$\boldsymbol{\gamma}'(t) = (\cos t, \cos 2t) \ne \mathbf{0}$。设$R(x, y) = (-x, y)$为关于$y$轴的反射。则$\boldsymbol{\gamma}(t + \pi) = R\boldsymbol{\gamma}(t)$，所以第二个环是第一个环的镜像。若$\theta$是$[0, \pi]$上的角度函数，则$R\,\mathbf{e}(\alpha) = \mathbf{e}(\pi - \alpha)$表明$\pi - \theta(t - \pi)$是$[\pi, 2\pi]$上的角度函数。这两部分在$t = \pi$处相差$2\pi$的整数倍，我们在第二部分加上这个倍数。于是后半部分转过$-(\theta(\pi) - \theta(0))$，前半部分转过$\theta(\pi) - \theta(0)$，指数为$0$。

蚶线$\boldsymbol{\gamma}(t) = (\tfrac12 + \cos t)(\cos t, \sin t)$（见@fig:li-winding-number）用复数记号最简单，此时$\boldsymbol{\gamma} = \tfrac12 e^{it} + \tfrac12(e^{2it} + 1)$。于是
$$ \boldsymbol{\gamma}'(t) = i e^{2it}\big(1 + \tfrac12 e^{-it}\big) . $$
乘积的角度等于各因子角度之和。第一个因子的角度函数是$2t + \pi/2$。第二个因子在以$1$为中心、半径为$\tfrac12$的圆盘内，所以它的主辐角连续，且在$t = 0$和$t = 2\pi$处的值相同。因此指数为$2$。@exr:gpc-epicycle-proof用同样的方法处理了一整族曲线。@fig:gpc-rotation展示了八字形、一条简单曲线、蚶线和第四条曲线及其指数。
:::

::: figure fig:gpc-rotation {fig=g3-gpc-rotation width=1.0}
四条闭合曲线，其旋转指数分别为$0$、$1$、$2$和$-1$：八字形、一条非凸的简单曲线、蚶线$r = \frac12 + \cos t$，以及顺时针方向的曲线$e^{-it} + 0.4\,e^{2it}$。箭头表示参数的方向。
:::

## 正则同伦

旋转指数在曲线变形过程中保持不变，只要曲线在整个变形过程中始终保持闭合且正则。

两条闭正则曲线$\boldsymbol{\gamma}_0$和$\boldsymbol{\gamma}_1$在$[a, b]$上的一个[正则同伦]{.idx}，是指一族$[a, b]$上的$C^1$类闭正则曲线$\boldsymbol{\gamma}_u$，$0 \le u \le 1$。映射$(u, t) \mapsto \boldsymbol{\gamma}_u(t)$和$(u, t) \mapsto \boldsymbol{\gamma}_u'(t)$在$[0, 1] \times [a, b]$上必须连续。例如，$\boldsymbol{\gamma}_u(t) = (\cos t, (1 + u)\sin t)$把圆变形为椭圆。

::: proposition prop:gpc-homotopy-invariant (正则同伦下的索引)
由正则同伦连接的两条闭合正则曲线，旋转指数相同。
:::

::: proof
映射$\boldsymbol{\varphi}(u, t) = \boldsymbol{\gamma}_u'(t)/\lVert \boldsymbol{\gamma}_u'(t) \rVert$在矩形$K = [0, 1] \times [a, b]$上连续，该矩形是紧致且凸的。由@thm:gpc-lifting可知，它在$K$上有角度函数$\Theta$。对每一个$u$，$t \mapsto \Theta(u, t)$是$\boldsymbol{\gamma}_u$的角度函数。因此$u \mapsto (\Theta(u, b) - \Theta(u, a))/2\pi$在$[0, 1]$上连续且取整数值，并由介值定理知其为常数。
:::

因此，指数为$0$的八字形，不能通过正则曲线变形为指数为$1$的圆。在把其中一个变形为另一个的过程中，某条曲线必定有某点满足$\boldsymbol{\gamma}_u' = \mathbf{0}$，例如尖点。反过来也成立。我们不加证明地陈述这一点。

::: theorem thm:gpc-whitney-graustein (惠特尼-格劳斯坦)
$[a, b]$上两条$C^1$类的闭合正则平面曲线，可通过正则同伦相连，当且仅当它们的旋转指数相同@whitney1937。
:::

惠特尼的论文还计算了唯一自交只有简单交叉的曲线的指数，用每个交叉点及其符号来计算（@exr:gpc-whitney-paper）。

::: check chk:gpc-rotation-index
1. 求椭圆$(3\cos t, -\sin t)$，$0 \le t \le 2\pi$的旋转指数。
2. 一条$C^2$类、长度为$10$的闭合曲线处处有$\kappa_s \le 0.5$。证明它的旋转指数至多为$0$。
3. 为什么圆族$\boldsymbol{\gamma}_u(t) = (u\cos t, u\sin t)$，$0 \le u \le 1$不是正则同伦？
:::
