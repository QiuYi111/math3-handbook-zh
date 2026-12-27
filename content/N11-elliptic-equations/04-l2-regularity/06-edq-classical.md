---
title: 终于有了经典解
---

## 论证就此闭合

N9 要求找一个$C^2$类函数，满足在$U$中$-\Delta u = f$，在$\partial U$上$u = g$。对大多数区域，它无法判断是否存在一个直到边界都光滑的函数。现在我们能判断了。设$C^\infty(\bar U)$为$C^\infty(U)$中所有各阶导数都能连续延拓到$\bar U$的函数组成的集合。

::: corollary cor:edq-classical (带光滑数据的狄利克雷问题)
设$U$有界，边界属于$C^\infty$类。设$L$的系数属于$C^\infty(\bar U)$类，$u = 0$是$Lu = 0$在$H_0^1(U)$中的唯一弱解。对任意$f, G \in C^\infty(\bar U)$，恰好存在一个$u \in C^\infty(\bar U)$满足
$$ Lu = f \ \text{ in } U , \qquad u = G \ \text{ on } \partial U . $$ {#eq:edq-classical}
当$L = -\Delta$且$f = 0$时，它就是边界值为$G$的佩龙解。
:::

::: proof
*存在性。* 由@prop:ewk-dirichlet-data，存在$Lu = f$的弱解$u \in H^1(U)$，满足$z = u - G \in H_0^1(U)$。则$z$是$Lz = f - LG$的弱解，且右端属于$C^\infty(\bar U)$。所以由@cor:edq-smooth得$z \in C^\infty(\bar U)$，再由@thm:esb-trace-kernel得$z = 0$在$\partial U$上成立。因此$u = z + G$满足@eq:edq-classical，因为对光滑函数，弱方程就是原来的方程。

*唯一性。* 两个解的差由@prop:esb-zero-boundary属于$H_0^1(U)$，并由@prop:ewk-classical是$Lz = 0$的弱解。所以它是$0$。当$L = -\Delta$且$f = 0$时，函数$u$在$\bar U$上调和的、连续的，且在$\partial U$上等于$G$。所以由@thm:pgn-perron，它就是佩龙解。
:::

唯一性条件对$b = 0$、$c \ge 0$（@thm:ewk-existence）成立。第5章去掉了对$b$的条件。如果数据的导数只有有限阶存在，那么$u$的导数也只有有限阶存在。若$\partial U$属于$C^{k+2}$类，且$f \in H^k(U)$、$k > \frac n2$，则由@thm:esm-embedding，解在直到边界处属于$C^2$类。这个计数是浪费的。第6章只从$f \in C^{0,\gamma}(\bar U)$和$C^{2,\gamma}$类的边界就得到$u \in C^{2,\gamma}(\bar U)$，其中$0 < \gamma < 1$。

## 光滑区域的格林函数

N9 推出了公式@eq:pgn-green-solution，
$$ u(x) = \int_U G(x, y) f(y) \, dy - \int_{\partial U} g(y) \, \partial_\nu G(x, y) \, dS(y) , $$
其前提是：格林函数中的解$u$和修正项$h_x$必须直到边界之外都属于$C^2$类。对于光滑区域，我们可以去掉这个前提。

修正项$h_x$是$U$中满足在$\partial U$上取值为$\Phi(y - x)$的调和函数，其中$\Phi$现在是 N9 的基本解，而不是@sec:edq-boundary的映射。对固定的$x \in U$，设$\eta \in C_c^\infty(U)$在$x$附近等于$1$。则函数$y \mapsto (1 - \eta(y)) \, \Phi(y - x)$属于$C^\infty(\bar U)$，且有相同的边界值。所以由@cor:edq-classical得$h_x \in C^\infty(\bar U)$；如果$f$和$g$光滑，$u$也一样。N9 的证明只用了格林第二恒等式。由@cor:esb-green，该恒等式对$\bar U$上$C^2$类的函数成立。所以该公式对每个具有光滑边界的有界区域和所有光滑数据都成立。

::: example ex:edq-square (正方形不光滑)
设$U = (0, 1)^2$，并设$u$是$-\Delta u = 1$的弱解，满足在$\partial U$上$u = 0$。除边界外，所有数据都尽可能光滑。假设$u$在$\bar U$上属于$C^2$类。在下边$u(x_1, 0) = 0$，所以那里$\partial_{11} u = 0$；在左边$\partial_{22} u = 0$，理由相同。在角点处两者都是$0$，所以那里$-\Delta u = 0$。但$-\Delta u = 1$在$U$中成立。所以$u$在$\bar U$上不属于$C^2$类。

在$U$内部，函数是光滑的。它在每条开边处也光滑到边界，因为我们的证明是局部的。下一节将证明$u \in H^2(U)$。角点破坏了$C^2$的界，但不破坏$H^2$的界。
:::

::: check chk:edq-classical
1. 在@ex:edq-square中，用$f = \sin \pi x_1 \sin \pi x_2$代替$f = 1$。$u$在$\bar U$上属于$C^\infty$类吗？
2. 设$U$为单位圆盘，$f = 1$，边界值为零。求$u$，并验证推论。
3. 为什么边界值$G$要定义为$\bar U$上的函数，而不只是$\partial U$上的？
:::
