---
title: 共形映射
---

设 $\gamma_1$ 和 $\gamma_2$ 为经过点 $a$ 的两条曲线，其在 $\gamma_1(0) = \gamma_2(0) = a$ 处的速度分别为非零的 $v_1 = \gamma_1'(0)$ 和 $v_2 = \gamma_2'(0)$。在点 $a$ 处，从 $\gamma_1$ 到 $\gamma_2$ 的角度等于从 $v_1$ 到 $v_2$ 的角度，即为 $\frac{v_2}{v_1}$ 的一个幅角。这是一个模 $2\pi$ 的数，并带有符号：从 $\gamma_2$ 到 $\gamma_1$ 的角度为其相反数。

## 保角映射

设$U \subseteq \mathbb{C}$为开集，设$f \colon U \to \mathbb{C}$在$a$处作为$\mathbb{R}^2$的映射可微。其导数是实线性映射$Df(a)$，其雅可比矩阵为其矩阵。由链式法则可知，曲线$f \circ \gamma_j$在$f(a)$处的速度为$Df(a) v_j$。因此，当线性映射$Df(a)$保持向量间的夹角时，点$a$处的夹角得以保持。

::: definition def:conf-conformal (共形映射)
设 $U \subseteq \mathbb{C}$ 为开集。函数 $f \colon U \to \mathbb{C}$ 在 $a \in U$ 处是 *共形的*，当且仅当 $f$ 在 $a$ 处作为 $\mathbb{R}^2$ 的映射可微，且线性映射 $Df(a)$ 可逆。此外，对于所有非零的 $v_1, v_2 \in \mathbb{C}$，从 $Df(a) v_1$ 到 $Df(a) v_2$ 的角度等于从 $v_1$ 到 $v_2$ 的角度。一个在 $U$ 上的 **共形映射** 是指在 $U$ 上每一点都共形的函数。
:::

::: lean def:conf-conformal
:::

定义中的角度具有符号。保持每个角度大小但反转其符号的映射，例如$z \mapsto \bar z$，在此意义上不是共形的。有些书籍称这样的映射为反共形的。

::: theorem thm:conf-holomorphic-conformal (解析函数是共形的。)
设$U$为开集，设$f \colon U \to \mathbb{C}$在$a \in U$处作为$\mathbb{R}^2$的映射可导，且$Df(a)$可逆。则$f$在$a$处共形，当且仅当$f$在$a$处复可导。此时$f'(a) \ne 0$，且$Df(a)$是乘以$f'(a)$，即一个旋转角度为$\arg f'(a)$后接一个缩放因子为$|f'(a)|$的变换。
:::

::: proof
$L = Df(a)$。若$f$在$a$处复可微，则$L v = f'(a) v$对所有$v$（@thm:hol-cauchy-riemann）成立，且$f'(a) \ne 0$因为$L$是可逆的。于是$\frac{L v_2}{L v_1} = \frac{v_2}{v_1}$，因此角度被保持。

反过来，设$L$保持角度，并令$w = L(1) \ne 0$。从$1$到$i$的角度是$\frac{\pi}{2}$，所以$\frac{L(i)}{w}$的辐角为$\frac{\pi}{2}$，且$L(i) = t i w$对于某个$t > 0$成立。从$1$到$1 + i$的角度是$\frac{\pi}{4}$。由于$L(1 + i) = w (1 + ti)$，数$1 + ti$的辐角为$\frac{\pi}{4}$，因此$t = 1$。于是$L(x + iy) = x w + y i w = w (x + iy)$对于实数$x$和$y$成立。所以$L$是乘以$w$的运算，且$f$在$a$处复可微，其导数为$f'(a) = w$（@def:hol-complex-differentiable）。
:::

::: lean thm:conf-holomorphic-conformal
:::

一个全纯函数在其导数不为 $0$ 的每一点都是共形的。@fig:conf-angles 展示了映射 $z \mapsto z^2$ 在 $a = 1 + 0.5i$ 附近的像。经过 $a$ 的两条直线映射为经过 $a^2$ 的两条抛物线，且这两条抛物线在相同的角度相交。

::: figure fig:conf-angles {fig=n5-conf-angles width=0.66 panels=2}
(a) 过 $a = 1 + 0.5i$ 的水平线以及过 $a$ 且与 $\frac{\pi}{3}$ 成角度的直线。 (b) 它们在 $z \mapsto z^2$ 下的像，是经过 $a^2 = 0.75 + i$ 的抛物线。它们在 $a^2$ 处的切线方向分别为 $\arg f'(a) = 0.464$ 和 $0.464 + \frac{\pi}{3}$，因此在 $\frac{\pi}{3}$ 处相交。
:::

在$f'$的零点处，角度不被保持。若$f(z) - f(a)$在$a$处有阶数为$m \ge 2$的零点，则$f(z) - f(a) = (z - a)^m g(z)$满足$g(a) \ne 0$（@prop:cif-factor）。一条离开$a$的方向为$v$的曲线，变为一条离开$f(a)$的方向为$g(a) v^m$的曲线，且在$a$处每一个角度都被乘以$m$。对于$z \mapsto z^2$在$0$处的情况，两轴之间的角度$\frac{\pi}{2}$变为正实轴与负实轴之间的角度$\pi$。

## 共形等价

共形映射不必是单射的：指数函数在$\mathbb{C}$上是共形的，且具有周期$2\pi i$。要比较两个区域，我们需要一个同时也是双射的映射。

::: definition def:conf-equivalent (共形等价)
两个区域 $U$ 和 $V$ 是**共形等价**的，如果存在一个双射的全纯映射 $f \colon U \to V$，使得对所有 $z \in U$ 都有 $f'(z) \ne 0$。这样的映射称为 $U$ 到 $V$ 的共形映射。将 $U$ 映射到自身的共形映射称为 $U$ 的一个*自同构*。
:::

::: lean def:conf-equivalent
:::

第七章证明了解析函数的导数没有零点，因此条件$f' \ne 0$由其他条件推出。这里我们将其保留在定义中。

::: proposition prop:conf-inverse (反函数是全纯的)
设$f \colon U \to V$是将$U$共形映射到$V$的映射。则$f^{-1} \colon V \to U$是全纯的，且$(f^{-1})'(f(z)) = \frac{1}{f'(z)}$。因此，共形等价是对称的，并且是传递的，因为共形映射的复合仍是共形的。
:::

::: proof
设 $b = f(a)$。导数 $f'$连续（@cor:cif-smooth），所以 $f$作为 $\mathbb{R}^2$上的映射属于类 $C^1$，而 $Df(a)$是乘以 $f'(a) \ne 0$的运算，该运算可逆。由反函数定理（@thm:inverse-function）知，$f$在 $b$附近有 $C^1$逆，且该逆为 $f^{-1}$，因为 $f$是单射。其在 $b$处的导数是 $Df(a)$的逆，即乘以 $\frac{1}{f'(a)}$的运算。一个实线性映射若为复数乘法，则满足柯西-黎曼方程，因此 $f^{-1}$在 $b$处关于复变量是复可微的，其导数为 $\frac{1}{f'(a)}$。
:::

::: lean prop:conf-inverse
:::

::: example ex:conf-plane-disc (平面与圆盘)
平面 $\mathbb{C}$ 与单位圆盘 $\mathbb{D}$ 不共形等价。一个全纯映射 $f \colon \mathbb{C} \to \mathbb{D}$ 是有界的整个函数，因此由利奥维尔定理（@thm:cif-liouville）可知它是常数，且不是双射。然而 $z \mapsto \frac{z}{1 - |z|}$ 是 $\mathbb{D}$ 到 $\mathbb{C}$ 的一个同胚。
:::

本章找出半平面、带状区域、扇形、半圆盘及多边形到圆盘的显式映射。第十章证明黎曼映射定理：每一个非$\mathbb{C}$的单连通区域都与$\mathbb{D}$共形等价。

::: check chk:conf-conformal
1. $f(z) = z^3 - 3z$在何处共形？在不共形的点处，它如何倍乘角度？
2. $f(z) = z |z|^2$ 在 $1$ 处是否共形？使用其导数作为 $\mathbb{R}^2$ 上的映射。
3. 证明带状区域$\{ z : 0 < \operatorname{Im} z < \pi \}$与上半平面共形等价，共形映射为@prop:cps-exp-strip。
:::
