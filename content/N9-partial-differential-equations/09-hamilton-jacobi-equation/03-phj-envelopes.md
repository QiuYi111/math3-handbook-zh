---
title: 包络
---

对线性方程，我们可以把已知解相加，构造出新解。对非线性方程，相加不起作用，但还有其他办法。方程@eq:phj-general只含函数$u$在某一点的函数值和斜率。取一族解。若一个函数在每一点都与该族中某个成员有相同的函数值和相同的斜率，那么它也是解。

::: proposition prop:phj-envelope (解的包络是解) {lean="none: needs the chain rule with the condition on the derivative in the parameter, a computation not done here"}
设$N \subseteq \mathbb{R}^n$和$A \subseteq \mathbb{R}^m$是开集，$u(x; a)$是$N \times A$上的$C^1$类函数。对每个$a \in A$，设$u(\cdot; a)$在$N$上满足$F(\nabla u, u, x) = 0$。设$\phi \colon N \to A$是$C^1$类函数，且
$$ \frac{\partial u}{\partial a_k}(x; \phi(x)) = 0 \qquad (x \in N, \; 1 \le k \le m) . $$ {#eq:phj-envelope}
那么$v(x) = u(x; \phi(x))$是同一方程的$C^1$解。在每一点$x$处，$v$与$a = \phi(x)$为$u(\cdot; a)$时有相同的函数值和梯度。
:::

::: proof
由链式法则，$v_{x_i}(x) = u_{x_i}(x; \phi(x)) + \sum_k u_{a_k}(x; \phi(x)) \, (\phi_k)_{x_i}(x)$，而这个和是$0$。所以当$a = \phi(x)$时$\nabla v(x) = \nabla u(x; a)$，且$F(\nabla v, v, x) = F(\nabla u(x; a), u(x; a), x) = 0$。
:::

函数$v$是**解的包络**。如果$u(\cdot; \cdot)$是$C^2$类的，且在@eq:phj-envelope成立的某一点处，$a$的二阶导数矩阵可逆，那么隐函数定理给出该点附近的$\phi$。

如果光滑族在某点关于$a$取到最大值或最小值，且该点在$A$内部，那么它关于$a$的导数为$0$。例如，平面波前$x_1 \cos \theta + x_2 \sin \theta$满足$|\nabla u| = 1$，当$x \ne 0$时，它们关于$\theta$的最大值$|x|$也满足。所以，一族解的最小值往往也是解。公式@sec:phj-hopf-lax正是这样一个最小值。

## 克莱罗方程

这个方程
$$ u = xu' + f(u') $$ {#eq:phj-clairaut}
对于一元函数，若其具有$f$类$C^1$，则称为克劳尔方程。对每个数$a$，直线$u = ax + f(a)$都是解，我们只需代入$u' = a$即可立刻看出。条件@eq:phj-envelope是$x + f'(a) = 0$。

::: example ex:phj-clairaut (抛物线的切线)
设 $f(a) = -\frac{a^2}{4}$。直线为 $u = ax - \frac{a^2}{4}$，条件给出 $a = 2x$。包络线为 $u = 2x^2 - x^2 = x^2$。这些直线是该抛物线的切线，如 @fig:phj-envelope所示。方程 $u = xu' - \frac14 u'^2$是 $(u' - 2x)^2 = 4(x^2 - u)$。因此，在抛物线下方的某点处，恰好有两个通过该点的解，即两条切线；在抛物线上方则无解。
:::

::: figure fig:phj-envelope {fig=n9-phj-envelope width=0.7}
当$a = -3, -\frac52, \dots, 3$时，直线$u = ax - \frac{a^2}{4}$都是$u = xu' - \frac14 u'^2$的解，再加上它们的包络$u = x^2$。每条直线都在点$x = \frac a2$处与包络有相同的函数值和相同的斜率。
:::

一个解也可以先沿抛物线走一段，再沿切线离开。这个函数是$C^1$类的，并且处处满足方程。所以，抛物线上某点的值不能唯一确定一个$C^1$解。在那里，我们不能从@eq:phj-clairaut解出$u'$，因为$F_p = x + f'(p)$恰好在包络上为$0$。

除了直线和包络线之外，没有其他$C^2$解。@eq:phj-clairaut的导数是$(x + f'(u'))u'' = 0$。当第一个因子不是$0$时，$u'$为常数，$u$是一条直线。

在更多变量的情形，平面族$u(x; a) = a \cdot x + f(a)$满足$u = x \cdot \nabla u + f(\nabla u)$，它的包络给出弯曲的解（@exr:phj-clairaut-plane）。

::: check chk:phj-envelopes
1. 求直线$u = ax + \frac1a$的包络，其中$a > 0$，$x > 0$。它满足哪个方程？
2. 函数$u(x, t; a) = ax - \frac{a^2}{2}t$满足$u_t + \frac12 (u_x)^2 = 0$。求它们在$t > 0$时的包络。
:::
