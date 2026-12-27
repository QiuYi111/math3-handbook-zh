---
title: 无理旋转数
---

当旋转数$\rho$为无理数时，不存在周期点，且@prop:rotn-order说明每条轨道都像旋转$R_\rho$的轨道一样排列在圆上。庞加莱得出结论：该映射是通过单调坐标变换所看到的旋转，此变换可能将某些弧段压缩为点。本节证明了这一定理，并在登诺伊之后表明，这种压缩确实可能发生。

## 轨道的顺序

@fig:rotn-order将阿诺德族中一个映射的轨道，与具有相同旋转数的旋转下$0$的轨道作比较。点的间距不同，但它们在圆上的顺序相同。

::: figure fig:rotn-order {fig=n10-rotn-order panels=2 width=1.0}
(a)$0$在$f_{\omega, K}$下的轨道的前$12$个点$x_0, \ldots, x_{11}$，其中$K = 0.9$、$\omega = 0.6084$，用二分法求得，使旋转数精确到四位小数为$\rho = (\sqrt5 - 1)/2 = 0.6180$。(b)$0$在$R_\rho$下的轨道的前$12$个点$j\rho \bmod 1$。每个点标有其下标$j$。从$0$开始沿圆读，两幅图中的下标顺序相同。
:::

## 庞加莱分类

::: theorem thm:rotn-poincare (庞加莱分类)
设$f$为圆同胚，其旋转数$\rho$为无理数。

1. 存在连续映射$h \colon \mathbb{S} \to \mathbb{S}$，次数为$1$，有非减提升，使得$h \circ f = R_\rho \circ h$。所以$f$半共轭于旋转$R_\rho$。
2. 若$f$的某个轨道稠密，则$h$是同胚，且$f$共轭于$R_\rho$。
3. 集合$\Omega = \omega(x)$对所有$x \in \mathbb{S}$都相同。它要么是整个圆，要么是一个没有孤立点、没有内部的闭集，即康托尔集。
:::

::: proof
1. 固定一个提升$F$，满足$\rho(F) = \rho$，并取一点$x \in \mathbb{R}$。取$A = \{ F^n(x) + m : n, m \in \mathbb{Z} \}$和$B = \{ n\rho + m : n, m \in \mathbb{Z} \}$。由@prop:rotn-order，映射$H(F^n(x) + m) = n\rho + m$是$A$到$B$的良定义递增双射。集合$B$在$\mathbb{R}$中稠密，因为由@thm:orb-irrational-rotation，$0$在$R_\rho$下的轨道稠密。将$H$延拓到$\mathbb{R}$上。
$$ H(y) = \sup \{ H(a) : a \in A, \ a \le y \} . $$
于是$H$非减，且$H(y + 1) = H(y) + 1$，因为$A + 1 = A$。假设$H$在点$y$处跳跃，且$H(y^-) < H(y^+)$。这两个值之间的开区间含$B$中的无穷多个点，所以有一点$b = H(a) \ne H(y)$。若$a < y$，则$b \le H(y^-)$；若$a > y$，则$b \ge H(y^+)$；两者都不成立。所以$H$连续。由于$F(A) = A$，且对$a \in A$有$H(F(a)) = H(a) + \rho$，
$$ H(F(y)) = \sup \{ H(F(a)) : a \in A, \ F(a) \le F(y) \} = \sup \{ H(a) : a \le y \} + \rho = H(y) + \rho . $$
所以$H \circ F = H + \rho$，且$H$是映射$h$的提升，满足$h \circ f = R_\rho \circ h$，依据@lem:rotn-lift中的论证。
2. 如果$\pi(x)$的轨道是稠密的，那么$A$在$\mathbb{R}$中是稠密的。对于$y < y'$，它们之间有$a < a'$个在$A$中的点，且$H(y) \le H(a) < H(a') \le H(y')$。因此$H$是严格递增的，且$h$是一个同胚。如果另一个轨道，即$\pi(x')$的轨道，是稠密的，那么将$x'$代入$x$的位置，同样的证明仍然成立。
3. @exr:rotn-poincare-limit给出了证明概要，其中用到下面游荡区间的概念。
:::

半共轭的每个纤维$h^{-1}(t)$是一个点或一个闭弧，因为$H$非减。设$J = h^{-1}(t)$为一段弧。它的像$f^n(J) = h^{-1}(t + n\rho)$位于$R_\rho$的轨道上互不相同的点$t + n\rho$之上，所以两两不相交。

::: definition def:rotn-wandering-interval (游荡区间)
圆同胚$f$的开弧$I \subseteq \mathbb{S}$称为**游荡区间**，如果弧$f^n(I)$（$n \in \mathbb{Z}$）两两不相交。
:::

每一个纤维$h$中属于弧的部分，其内部是一个漂移区间。反之，一个漂移区间$I$不会两次与稠密轨道相交，因此其上的点没有稠密轨道，集合$\Omega$（第3部分）是所有漂移区间的并集的补集。要么不存在漂移区间：此时每个轨道都是稠密的，且$f$与$R_\rho$共轭。要么存在漂移区间：此时$\Omega$是一个康托尔集，没有任何轨道是稠密的，且$h$将每个漂移区间压缩为一个点。在第二种情形下，$\Omega$中各点的轨道在$\Omega$中稠密，其他轨道则通过间隙趋近于$\Omega$。

对于具有有理旋转数的映射，吸引周期轨道与排斥周期轨道之间的弧段也可能包含漂移区间。这一概念在$\rho$为无理数时尤为重要。

## Denjoy 的例子

第二种情形能否发生？Denjoy 的回答是肯定的，他构造性地将一个旋转的轨道“撑开”。固定一个无理数 $\alpha$ 和正数 $\ell_n$、$n \in \mathbb{Z}$，满足 $L = \sum_n \ell_n < 1$。在每个点 $n\alpha$（属于 $0$ 的轨道）处把圆剪开，并在此插入一条长度为 $\ell_n$ 的弧 $I_n$。然后在新弧之外的部分将结果按因子 $1 - L$ 压缩，得到一个长度仍为 $1$ 的圆。于是，把 $n\alpha$ 映到 $(n + 1)\alpha$ 的旋转给出一个映射，它把每个 $I_n$ 映到 $I_{n+1}$。

::: proposition prop:rotn-denjoy-example (Denjoy 的例子)
对于每一个无理数$\alpha$，都存在一个圆同胚$f$，满足$\rho(f) = \alpha$，并且它有一个游荡区间。其集合$\Omega$是一个康托尔集。若当$|n| \to \infty$时$\ell_{n+1}/\ell_n \to 1$，则该映射$f$可以选为$C^1$微分同胚。
:::

::: proof
对于$\theta \in [0, 1)$设
$$ g(\theta) = (1 - L) \theta + \sum \{ \ell_n : 0 \le \{ n\alpha \} < \theta \} , $$
其中$\{ \cdot \}$是小数部分。函数$g$严格递增，并在$\theta = \{ n\alpha \}$处跳跃$\ell_n$，从$g(\theta^-)$跳到从右侧取到的值$g(\theta^-) + \ell_n$。令$I_n$为这两个值之间的开区间。弧$I_n$互不相交，总长度为$L$。在$g$的像的闭包$C$上，用$f(g(\theta)) = g(\theta + \alpha)$定义$f$，其中自变量模$1$；并在每个$I_n$上把它定义为映到$I_{n+1}$的递增仿射映射。映射$f$递增且满射，所以是圆周同胚。每个$I_n$都是游荡区间，因为$f^k(I_n) = I_{n+k}$。

映射$\theta \mapsto g(\theta)$由一个非减连续映射$h$反演，该映射在每个$\overline{I_n}$上为常数，且满足$h \circ f = R_\alpha \circ h$。因此$\rho(f) = \rho(R_\alpha) = \alpha$成立，依据是@prop:rotn-conjugacy中关于仅单调（@exr:rotn-semiconjugate-rho）的度为$1$的映射的论证。集合$\Omega$是所有$I_n$的并集的补集；由于$0$在$R_\alpha$下的轨道稠密，该并集没有内部。对于$C^1$版本，把$I_n$上的仿射映射换成这样的微分同胚：其导数在两端为$1$，在内部接近$\ell_{n+1}/\ell_n$。条件$\ell_{n+1}/\ell_n \to 1$使导数在$\Omega$的点处连续。细节从略，见[@denjoy1932]。
:::

长度$\ell_n = c/((|n| + 2)(|n| + 3))$对小的$c > 0$满足该条件。@fig:rotn-denjoy展示了黄金比例$\alpha = (\sqrt5 - 1)/2$的构造，@fig:rotn-semiconjugacy展示了半共轭$h$，这是一个在每个插入弧上呈平坦阶梯的函数，类似于 N3 中的康托尔函数（@prop:bv-cantor-function）。

::: figure fig:rotn-denjoy {fig=n10-rotn-denjoy panels=2 width=1.0}
$\alpha = (\sqrt5 - 1)/2$的 Denjoy 构造，取$\ell_n = c/((|n| + 2)(|n| + 3))$和$c = \frac35$，使得$L = \frac12$。（a）圆上画成粗弧的弧$I_n$，其中$|n| \le 8$，$|n| \le 4$的那些标为$n$；该映射把$I_n$映到$I_{n+1}$。（b）映射$f$在$[0, 1)$上的图像，在每个$I_n$上是斜率为$\ell_{n+1}/\ell_n$的仿射映射，其中$|n| \le 40$。
:::

::: figure fig:rotn-semiconjugacy {fig=n10-rotn-semiconjugacy panels=1 width=0.6}
@fig:rotn-denjoy中 Denjoy 例子的半共轭$h$，满足$h \circ f = R_\alpha \circ h$。它在每个游荡区间$I_n$上为常数，取值为$\{ n\alpha \}$，并且只在康托尔集$\Omega$上递增。阶梯画的是$|n| \le 40$的那些；它们占据了$[0, 1]$长度的$\frac12 - \frac{2c}{43} = 0.47$。
:::

Denjoy 的例子无法再进一步光滑化。@sec:rotn-denjoy表明，具有无理旋转数的$C^2$微分同胚没有游荡区间。

::: check chk:rotn-irrational
1. 具有$\rho = \sqrt2 - 1$的圆同胚能否有满足$f^5(x) = x$的点$x$？
2. 设$f$与旋转$R_\rho$共轭，且$\rho$为无理数。为什么$f$的每条轨道都是稠密的？
3. 在 Denjoy 的例子中，对于$I_0$中的点$x$，$\omega(x)$是什么？
:::
