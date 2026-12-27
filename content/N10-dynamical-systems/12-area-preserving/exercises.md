---
title: 练习
---

::: exercise exr:apm-symplectic-test {level=1}
下列矩阵中哪些
$$ \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}, \quad \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} $$
是辛矩阵？用@prop:apm-trace求出每个辛矩阵的类型。
:::

::: exercise exr:apm-pi-type {level=1}
对每个$K > 0$，求标准映射$T_K$的不动点$(\pi, 0)$的类型。当$K$越过$4$时，它的特征值会发生什么变化？
:::

::: exercise exr:apm-circle-two {level=1}
求半径为$1$的圆中台球的全部周期为$2$的轨道。在坐标$(s, \alpha)$下，计算其中一个轨道处$B^2$的导数，并判断它的类型。
:::

::: exercise exr:apm-inverse {level=2}
求标准映射$T_K$的逆映射，验证它的雅可比行列式为$1$，并证明它满足$\partial\theta'/\partial r < 0$，因此向相反方向扭转。
:::

::: exercise exr:apm-origin {level=2}
求不动点$(0, 0)$处$DT_K$的特征值，并求它在$K > 0$时和$-4 < K < 0$时的类型。
:::

::: exercise exr:apm-pendulum {level=2}
设$\varphi_t$是单摆$\theta' = v$、$v' = -\sin\theta$的流。

1. 证明$\varphi_t$对每一个$t$都保持面积。
2. 求固定点$(0, 0)$和$(\pi, 0)$处的$D\varphi_t$，并判断它们的类型。
3. 证明$\varphi_t$没有吸引不动点。
:::

::: exercise exr:apm-flip {level=2}
设$K > 0$。证明：当且仅当$K > 4$时，$T_K$的提升有类型为$0/2$的轨道，其角度为$\theta_k = \pi + (-1)^k u$、$u \in (0, \pi)$；并且此时$4u = K\sin u$。与@exr:apm-pi-type比较。
:::

::: exercise exr:apm-joachimsthal {level=2}
设$A = \operatorname{diag}(1/a^2, 1/b^2)$，设$x$位于椭圆$\langle Ax, x \rangle = 1$上，并设$v$是满足$\langle Ax, v \rangle < 0$的单位向量。

1. 证明从$x$出发沿$v$的弦终止于$x' = x + \tau v$，且$\tau = -2\langle Ax, v \rangle / \langle Av, v \rangle$，并证明$\langle Ax', v \rangle = -\langle Ax, v \rangle$。
2. 椭圆在$x'$处的法线为$Ax'$。证明反射后的速度$v'$满足$\langle Ax', v' \rangle = -\langle Ax', v \rangle$，并由此得出$J$沿每条轨道保持不变。
:::

::: exercise exr:apm-ellipse-two {level=2}
1. 证明椭圆$x_1^2/a^2 + x_2^2/b^2 = 1$（$a > b$）的两条轴是周期为$2$的轨道，并且没有别的这类轨道。
2. @thm:apm-billiard-two-periodic中哪条是直径，哪条是最窄的弦？根据@fig:apm-billiard-phase，哪条是椭圆型的？
:::

::: exercise exr:apm-ellipse-compute {level=2 compute=true}
按@alg:apm-billiard的写法写出椭圆$x_1^2/4 + x_2^2 = 1$的台球映射。跟踪@fig:apm-ellipse的轨道弹跳$1000$次，检验$J$的变化小于$10^{-12}$，并检验每条弦与@prop:apm-ellipse-caustic的焦散线。程序包`symplectic`给出$J = -0.439989324241$和$-0.681119179680$。在椭圆和体育场中，对相隔$10^{-10}$的两个轨道重复这一过程。
:::

::: exercise exr:apm-lean {level=2 lean=true}
在Lean中证明标准映射的雅可比矩阵`!![1 + K * Real.cos θ, 1; K * Real.cos θ, 1]`的行列式为$1$，用到`Matrix.det_fin_two_of`和`ring`。
:::

::: exercise exr:apm-eigenvalues-proof {level=3}
证明@thm:apm-eigenvalues的第1和第2部分对每一个$m$成立。对于第2部分，比较$M$与$M^{-1} = J^{-1} M^{\mathsf T} J$的特征多项式。
:::

::: exercise exr:apm-recurrence-flow {level=3}
设$f$是$\mathbb{R}^n$上满足$\det Df = 1$的微分同胚，并把有界约当可测集$D$映入自身。

1. 证明@thm:apm-recurrence对于$f$成立，其中体积代替面积。
2. 设$X$是$\mathbb{R}^n$上的$C^1$类向量场，满足$\operatorname{div} X = 0$，其流把$D$映入自身。利用@thm:dep-liouville证明，按约当容量的意义，$D$中几乎每一点都会返回自身附近。
:::

::: exercise exr:apm-generating-converse {level=3}
设$F(x, y) = (x', y')$是$C^2$类映射，满足$\partial x'/\partial y > 0$，于是在每一点附近，$y$和$y'$都是$(x, x')$的函数。

1. 证明：在每一点附近存在函数$h$，满足$y = -\partial_1 h$和$y' = \partial_2 h$，当且仅当$-\partial y/\partial x' = \partial y'/\partial x$。
2. 证明这成立当且仅当$\det DF = 1$。这是@thm:apm-generating-function的逆命题。
:::

::: exercise exr:apm-period-three {level=3}
设$\Gamma$为@def:apm-billiard的表格。

1. 证明：内接于$\Gamma$且周长最大的三角形，是周期为$3$的轨道，并且绕台面一周。
2. 对圆求出这些三角形，以及沿它们不变的角$\alpha$。
:::

::: exercise exr:apm-greene-compute {level=3 compute=true}
用牛顿法在@eq:apm-lagrange上，对$\theta = \pi$，计算$T_K$的类型为$F_{n-1}/F_n$的轨道，其中$F_n$为直到$377$的斐波那契数，并求它们的残数@eq:apm-residue。检查@sec:apm-kam中的表，并用二分法求出使类型为$144/233$的轨道的残数为$0.25$的$K$值。
:::

::: exercise exr:apm-last-geometric {level=4 source=birkhoff1913a}
阅读伯克霍夫的庞加莱最后几何定理证明。

1. 证明中在哪一点使用了$F$保持面积？
2. 给出圆环$\mathbb{S} \times [0, 1]$的一个同胚，它把两个边界圆周向相反方向旋转，如@rem:apm-poincare-birkhoff所示，并且没有不动点。
:::

::: exercise exr:apm-chirikov {level=4 source=chirikov1979}
在$r = 0$附近，标准映射接近单摆$H = \frac12 r^2 + K\cos\theta$的时间1映射。

1. 证明这个单摆的分界线达到$|r| = 2\sqrt K$。
2. 在$r = 2\pi$附近情况相同。证明当$K > \pi^2/4$时，两个分界区域重叠，并与Greene的值$0.9716$比较。阅读Chirikov如何改进这一估计。
:::
