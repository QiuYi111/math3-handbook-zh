---
title: 共轭
---

两个映射可以是同一个映射，只是坐标不同。于是关于其中一个映射轨道的每个结论，都对应于另一个映射轨道的一个结论。本节把这个想法讲清楚，并说明帐篷映射、参数为$\mu = 4$的逻辑斯蒂映射和倍增映射在这个意义下几乎是同一个映射。

## 共轭映射

::: definition def:orb-conjugacy (共轭)
设$f \colon X \to X$和$g \colon Y \to Y$为度量空间上的连续映射。若同胚$h \colon X \to Y$满足
$$ h \circ f = g \circ h $$ {#eq:orb-conjugacy}
则称它是从$f$到$g$的**映射共轭**，此时$f$和$g$是共轭映射。若从$X$到$Y$的连续映射$h$满足@eq:orb-conjugacy，则称它是从$f$到$g$的**半共轭**。
:::

方程@eq:orb-conjugacy说明映射的方块图可交换：先从$X$经$h$到$Y$，再经$g$走一步，与先经$f$走一步，再经$h$，结果相同。所以$g = h \circ f \circ h^{-1}$，而$g$就是坐标$y = h(x)$下写出的$f$。由归纳法，对所有$n \ge 0$有$h \circ f^n = g^n \circ h$，因为$h \circ f^{n+1} = h \circ f \circ f^n = g \circ h \circ f^n$。N4 对流使用同样的想法：用一个拓扑共轭把一个流的轨道映为另一个流的轨道。当存在从$f$到$g$的半共轭时，称$g$是$f$的因子。此时$g$是$f$的简化副本，其中$X$的一些点被合并了。

::: theorem thm:orb-conjugacy-keeps (共轭保持什么)
设$h$是$f \colon X \to X$到$g \colon Y \to Y$的共轭，且设$x \in X$。则：

1. $h$将$x$的正向轨道映射到$h(x)$的正向轨道上；
2. $x$是$f$的素周期为$n$的周期点，当且仅当$h(x)$是$g$的周期点，并且$h$把$\operatorname{Per}_n(f)$一一映到$\operatorname{Per}_n(g)$上；
3. $h(\omega(x)) = \omega(h(x))$;
4. 若$p$是$f$的不动点，则它是吸引的或排斥的，当且仅当$h(p)$对$g$是吸引的或排斥的；
5. $x$的正向轨道在$X$中是稠密的，当且仅当$h(x)$的正向轨道在$Y$中是稠密的。
:::

::: proof
对于1，对所有$n$有$h(f^n(x)) = g^n(h(x))$。对于2，由于$h$是一一映射，$f^n(x) = x$成立当且仅当$h(f^n(x)) = h(x)$成立，即$g^n(h(x)) = h(x)$。所以$x$和$h(x)$有相同的周期，也有相同的最小周期。对于5，同胚把一个集合的闭包映为其像的闭包，因此把稠密集映为稠密集，其逆映射也是如此。第3和第4部分是@exr:orb-conjugacy-keeps。
:::

共轭只是一个同胚，不必保持导数。$(0, \infty)$中的映射$x \mapsto 2x$和$x \mapsto 3x$通过幂映射（@exr:orb-power-conjugacy）共轭，尽管它们的导数不同。若$h$是微分同胚，则循环的乘子保持不变。事实上，在周期为$n$的点$x$处对$h \circ f^n = g^n \circ h$求导，得到
$$ h'(x) \, (f^n)'(x) = (g^n)'(h(x)) \, h'(x) , $$
并且 $h'(x) \ne 0$。因此，光滑共轭是一种更强的关系，一个这样的乘数就可以证明两个映射不是光滑共轭的。

一个半共轭保持的性质较少。它把轨道映成轨道，把周期点映成周期点，但素周期可能下降，因为一个轨道中的两个点可能有相同的像。它把稠密轨道映成稠密轨道，因为$h(\overline{A}) \subseteq \overline{h(A)}$，且$h$是满射的。

## 帐篷映射与逻辑斯蒂映射

::: proposition prop:orb-tent-logistic (帐篷函数与逻辑斯蒂函数)
映射$h(x) = \sin^2(\pi x / 2)$是从帐篷映射$T$到逻辑斯蒂映射$L(x) = 4x(1 - x)$在$[0, 1]$上的共轭。
:::

::: proof
函数$h$从$h(0) = 0$递增到$h(1) = 1$，所以它是$[0, 1]$上的同胚。对每个$\theta$，
$$ L(\sin^2 \theta) = 4 \sin^2 \theta \cos^2 \theta = \sin^2(2\theta) . $$
取$\theta = \pi x / 2$，得到$L(h(x)) = \sin^2(\pi x)$。当$x \le \frac12$时，有$h(T(x)) = \sin^2(\pi x)$。当$x \ge \frac12$时，有$h(T(x)) = \sin^2(\pi (1 - x)) = \sin^2(\pi x)$。所以$h \circ T = L \circ h$。
:::

@fig:orb-tent-logistic画出了三个映射，并追踪一个点绕单位正方形运动。由@thm:orb-conjugacy-keeps，关于帐篷映射的一切结论都可以搬到$L$上。由@sec:orb-periodic，$L$恰有$2^n$个周期为$n$的周期点，各有相同数量的素周期为$n$的点$2, 2, 6, 12, 30, 54, \ldots$，并且它们在$[0, 1]$中稠密。它们就是$h(x)$，其中$x$是$T$的周期点。例如，$T$的不动点$\frac23$映到$h(\frac23) = \sin^2(\pi/3) = \frac34$，后者是$L$的不动点$1 - 1/\mu$。$T$的$2$周期轨道$\{ \frac25, \frac45 \}$映到$L$的$2$周期轨道$\{ \sin^2(\pi/5), \sin^2(2\pi/5) \} = \{ 0.3455, 0.9045 \}$。我们从未解过次数为$4$的方程$L^2(x) = x$。

::: figure fig:orb-tent-logistic {fig=n10-orb-tent-logistic panels=3 width=1.0}
@prop:orb-tent-logistic的共轭。(a) 帐篷映射$T$。(b) 同胚$h(x) = \sin^2(\pi x / 2)$。(c) 逻辑斯蒂映射$L(x) = 4x(1 - x)$。点$x = 0.3$映到$T(x) = 0.6$，再映到$h(x) = 0.2061$；然后映到$L(h(x)) = h(T(x)) = 0.6545$。
:::

$L$的轨道也继承了帐篷映射的不稳定性。帐篷映射会把很小的距离加倍，而$h$在远离两端处只会把距离改变一个有界的倍数。所以$L$的两个邻近轨道会迅速分离，如@fig:orb-opening的(c)图所示，其中$\mu = 3.9$很接近$4$。

## 圆上的倍增映射作为覆叠

帐篷映射是圆上倍增映射的一个因子。设$k(x) = 1 - |2x - 1|$，把$T$的公式看作从圆$\mathbb{R}/\mathbb{Z}$到$[0, 1]$的映射。它在圆上连续，因为当$x \to 1$时$k(x) \to 0 = k(0)$，并且$k(x) = k(1 - x)$，所以除$0$和$\frac12$外，它是二对一的。

::: example ex:orb-tent-factor
我们验证$k \circ D = T \circ k$在$[0, 1)$上成立。当$x \le \frac12$时，两边都是$T(2x)$。当$x > \frac12$时，有$D(x) = 2x - 1$和$k(x) = 2 - 2x = 1 - (2x - 1)$，并且$T(1 - y) = T(y)$。所以$k$是从$D$到$T$的半共轭，它把点$x$和$1 - x$合并。与$h$复合后，得到从$D$到$L$的半共轭$x \mapsto h(k(x)) = \sin^2(\pi x)$。
:::

在平面上，圆是单位圆，倍增映射是$z \mapsto z^2$，它把角度加倍。映射$\sin^2(\pi x) = \frac12 (1 - \cos 2\pi x)$把角度为$2\pi x$的点投影到水平轴上并重新缩放。恒等式$\cos 2\phi = 2 \cos^2 \phi - 1$说明$z^2$的投影只依赖于$z$的投影，这就是半共轭。倍增映射比$L$更容易研究，因为它的二进制数字会移位（@eq:orb-doubling-binary）。第8章将用符号动力学把这一点讲清楚。

对$x^2 + 1$使用牛顿法，其实也是变相的倍增映射。它的映射是$N(x) = \frac12 (x - 1/x)$，而恒等式
$$ N(\cot \theta) = \frac{\cot^2 \theta - 1}{2 \cot \theta} = \cot 2\theta $$
说明$x = \cot(\pi \theta)$把$N$变成$\theta$的加倍。图@fig:orb-newton的(b)展示了一条轨道，它在直线上游走，不会稳定下来。@exr:orb-newton-doubling把这一恒等式变成共轭。

::: check chk:orb-conjugacy
1. 利用$T$的不动点$0$和$\frac23$，以及$h$，求$L$的不动点。
2. $x \mapsto 2x$在$\mathbb{R}$上与$x \mapsto x/2$共轭吗？（提示：比较两个映射的不动点$0$。）
3. $[0, 1]$上两个共轭的映射有相同数目的不动点。两个由半共轭联系起来的映射也是这样吗？
:::
