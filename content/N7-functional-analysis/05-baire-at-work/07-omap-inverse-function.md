---
title: 反函数定理
---

N3的逆函数定理要求一个可逆的导数$D f(a)$，这是一个具有有界逆的双射。N3的笔记曾承诺，双射就足够了。在例子中，通常很容易解线性方程$D f(a) h = k$，但很难对解进行有界估计。

::: corollary cor:omap-inverse-function (导数可逆的逆函数定理)
设$X$和$Y$为巴拿赫空间，$U \subseteq X$为开集，$f \colon U \to Y$为$C^1$映射，且设$a \in U$。若$D f(a)$是从$X$到$Y$的双射，则$f$在$a$处有$C^1$局部反函数（@def:bder-local-inverse）。
:::

::: proof
$D f(a)$是巴拿赫空间之间的有界双射，因此由@thm:omap-bounded-inverse可知其逆有界。所以$D f(a)$可逆，于是@thm:bder-inverse-function适用。
:::

::: lean cor:omap-inverse-function
:::

同样地，牛顿法（@thm:bder-newton）在$f$的零点$p$附近收敛，只要$D f(p)$是双射且$D f$满足利普希茨条件。

## 一个非线性Volterra方程

设$X = C[0, 1]$配备最大范数，设$(V f)(x) = \int_0^x f$为作用于连续函数上的Volterra算子@def:bop-volterra。则$\lVert V f \rVert_\infty \le \lVert f \rVert_\infty$。我们求解
$$ u + V(u^2) = g , \qquad \text{that is,} \qquad u(x) + \int_0^x u(t)^2 \, dt = g(x) , $$ {#eq:omap-volterra-equation}
其中给定$g \in C[0, 1]$。设$F(u) = u + V(u^2)$。则$F(a + h) - F(a) = h + 2 V(a h) + V(h^2)$，且$\lVert V(h^2) \rVert_\infty \le \lVert h \rVert_\infty^2$。所以$F$可微，并且
$$ D F(a) h = h + 2 V(a h) , $$
以及$\lVert D F(a) - D F(b) \rVert \le 2 \lVert a - b \rVert_\infty$。所以$F$是$C^1$，且$D F$是利普希茨的。

为证明$D F(a)$是双射，取$k \in C[0, 1]$，寻找满足$h + 2 V(a h) = k$的$h$。设$w = V(a h)$。则$h = k - 2 w$，且$w$满足线性微分方程$w' = a h = a (k - 2 w)$，初始条件为$w(0) = 0$。当$A = V a$时，它的唯一解是
$$ w(x) = \int_0^x e^{-2 (A(x) - A(t))} \, a(t) \, k(t) \, dt . $$
反过来，这个$w$属于$C^1$，且$w(0) = 0$、$w' = a (k - 2 w)$，所以$h = k - 2 w$连续，并有$V(a h) = w$、$h + 2 V(a h) = k$。若$k = 0$，同一定方程给出$w = 0$和$h = 0$。所以对每个$a \in C[0, 1]$，$D F(a)$是双射。我们不需要对它的逆加界。由@cor:omap-inverse-function可知，对每个$a$以及每个接近$F(a)$的$g$，方程@eq:omap-volterra-equation恰有一个接近$a$的解$u$，且$u$以$C^1$的方式依赖于$g$。

## 该定理是局部的

该推论在每个点处给出$F$的局部反函数，但$F$仍不是满射。设$g(x) = -3 x$，并设$u \in C[0, 1]$满足@eq:omap-volterra-equation。则$u = g - V(u^2)$属于$C^1$，且$u(0) = 0$、$u' = -3 - u^2$。函数$v = \arctan(u / \sqrt3)$满足$v(0) = 0$，并且
$$ v' = \frac{\sqrt3 \, u'}{3 + u^2} = -\sqrt3 , $$
所以$v(x) = -\sqrt3 \, x$，且$u(x) = -\sqrt3 \tan(\sqrt3 \, x)$。但$|v| < \frac{\pi}{2}$，而$\sqrt3 > \frac{\pi}{2}$，所以$v(1)$不可能是$-\sqrt3$。因此不存在连续解，且$g$不在$F$的值域中。微分方程的解在$x = \pi / (2 \sqrt3) \approx 0.907$处趋于$-\infty$。$C[0, 1]$的每个点都有一个邻域，$F$将其一一映到某个开集上，但这些开集不能覆盖$C[0, 1]$。对满足$c > 0$的$g(x) = -c x$，同样的论证表明，解存在当且仅当$\sqrt{c} < \frac{\pi}{2}$，即$c < \pi^2 / 4 \approx 2.47$时。@fig:omap-blowup给出了$c = 1, 2, 3$的解。

::: figure fig:omap-blowup {fig=n7-omap-blowup width=0.6}
$u(x) = -\sqrt{c} \tan(\sqrt{c} \, x)$的解满足$u' = -c - u^2$，且具有$u(0) = 0$。对于$c = 1$和$c = 2$，它们在$[0, 1]$上连续，并满足$u + V(u^2) = -c x$。对于$c = 3$，解在位于$x = \pi / (2 \sqrt3)$的虚线之前趋于$-\infty$。
:::

该推论没有说明邻域有多大。在$a = 0$附近，可以直接论证得到邻域的大小。此时$F(0) = 0$，$D F(0) = I$，方程变成$u = \Phi(u)$，其中$\Phi(u) = g - V(u^2)$。设$\lVert g \rVert_\infty < \frac14$，设$R = 2 \lVert g \rVert_\infty$，设$\bar B$为以$0$为中心、半径为$R$的闭球。对于$u, w \in \bar B$，
$$ \lVert \Phi(u) \rVert_\infty \le \lVert g \rVert_\infty + R^2 \le R , \qquad \lVert \Phi(u) - \Phi(w) \rVert_\infty \le \lVert u + w \rVert_\infty \lVert u - w \rVert_\infty \le 2 R \lVert u - w \rVert_\infty , $$
且$2 R < 1$。球$\bar B$是完备的，因此由@thm:cmap-banach可知，该方程在$\bar B$中恰有一个解。上面的函数$g(x) = -3 x$的范数为$3$，远在该球之外。

## 牛顿法

从$u_k$出发的牛顿一步可解$D F(u_k)(u_{k+1} - u_k) = g - F(u_k)$。把$u_k + 2 V(u_k^2)$加到等式两边，再把项$V(u_k^2)$移到左边，得到线性 Volterra 方程
$$ u_{k+1} + V(2 u_k u_{k+1} - u_k^2) = g . $$
在网格上，梯形法则把它化成从左到右的一次遍历。$x_i$处的方程只含$x_0, \dots, x_i$处的值。因此，每个网格步只需解一个一元线性方程，其系数为$1 + \tau \, a(x_i)$；当$\tau \lVert a \rVert_\infty < 1$时，它不等于$0$。

::: algorithm alg:omap-newton (Volterra 方程的牛顿法)
1. 给定$g$，网格步数$m$和牛顿迭代步数
2. 令$\tau = 1/m$，$x_i = i \tau$和$u_0 = 0$
3. 对每个牛顿迭代步，令$a = u_k$，并在网格点上计算$v = u_{k+1}$：
4. | 令$v(x_0) = g(0)$
5. | 对$i = 1, \dots, m$，把$\int_0^{x_i} (2 a v - a^2)$用它的梯形和代替，然后解关于$v(x_i)$的线性方程
6. 返回迭代值$u_0, u_1, \ldots$
:::

```go file=examples/N7/baire/baire.go region=newton
tau := 1 / float64(m)
a := make([]float64, m+1) // u_0 = 0
iterates := [][]float64{a}
for k := 0; k < steps; k++ {
    u := make([]float64, m+1)
    u[0] = g(0)
    sum := 0.0 // the trapezoid sum of 2 a u - a^2 up to the last point
    for i := 1; i <= m; i++ {
        f0 := 2*a[i-1]*u[i-1] - a[i-1]*a[i-1]
        sum += tau / 2 * f0
        // u_i + sum + (tau/2)(2 a_i u_i - a_i^2) = g(x_i)
        u[i] = (g(float64(i)*tau) - sum + tau/2*a[i]*a[i]) / (1 + tau*a[i])
        sum += tau / 2 * (2*a[i]*u[i] - a[i]*a[i])
    }
    iterates = append(iterates, u)
    a = u
}
return iterates
```

对于$g(x) = x/2$，方程就是$u(0) = 0$和$u' = \frac12 - u^2$。它的解是$u(x) = \tanh(x/\sqrt2)/\sqrt2$。第一步得到$u_1 = g$。取$m = 16000$，对$k = 0, 1, 2, 3$中的$\lVert u_k - u \rVert_\infty$，误差依次为$0.4305$、$0.0695$、$6.66 \cdot 10^{-4}$和$3.07 \cdot 10^{-8}$。正确数字的位数大致每步翻倍，正如@thm:bder-newton所预测的；直到网格误差起主导作用。@fig:omap-newton展示了各迭代值和误差。

::: figure fig:omap-newton {fig=n7-omap-newton width=0.95}
用牛顿法解$u + V(u^2) = x/2$。左图：第一次迭代值$u_1 = x/2$和真解$u(x) = \tanh(x/\sqrt2)/\sqrt2$。右图：误差$\lVert u_k - u \rVert_\infty$按对数尺度画出，呈二次下降。
:::

::: check chk:omap-inverse-function
1. 求$D G(a)$在$C[0, 1]$上对$G(u) = u + V(u^3)$的表达式。
2. 对于常数$a = c$，用$w$的公式解$h + 2 c V h = k$得$h$。
3. @cor:omap-inverse-function的证明在哪里用到了$Y$的完备性？
:::
