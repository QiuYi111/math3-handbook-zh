---
title: 练习
---

::: exercise exr:rotn-rotation-of-rotation {level=1}
设$0 < \varepsilon \le 1/(8\pi)$和$F(x) = x + \frac14 + \varepsilon \sin 8\pi x$。

1. 证明$F$是圆同胚$f$的提升，并且$F(x + \frac14) = F(x) + \frac14$。
2. 计算$0$的轨道，并证明$\rho(F) = \frac14$。
3. 证明$\frac{1}{16}$不是$f$的周期点。由此推出$f$与旋转$R_{1/4}$不共轭，尽管这两个映射的旋转数相同。
:::

::: exercise exr:rotn-sine-lift {level=1}
设$F(x) = x + 0.1 \sin 2\pi x$。

1. 证明$F$是圆同胚$f$的提升，并求$f$在$[0, 1)$中的不动点。
2. 在不动点处计算$F'$，并判断哪个不动点是吸引的，哪个是排斥的。
3. 求$\rho(F)$，并按@prop:rotn-rational-limit描述每个$x$的$\omega(x)$。
:::

::: exercise exr:rotn-fixed-point {level=1}
设$F$是圆同胚的一个提升。

1. 证明 $\min_x (F(x) - x) \le \rho(F) \le \max_x (F(x) - x)$。
2. 证明：若对所有$x$都有$F(x) > x$，则$\rho(F) > 0$。（提示：$F(x) - x$的周期为$1$。）
3. 由第2部分和介值定理（@thm:intermediate-value）推出：$\rho(F) = 0$蕴含$F$有不动点。这是@thm:rotn-rational中$p/q = 0/1$的情形。
:::

::: exercise exr:rotn-arnold-half {level=2}
设$F_{\omega, K}$为阿诺德族@eq:rotn-arnold，其中$0 \le K \le 1$。

1. 证明$F_{1/2, K}(0) = \frac12$和$F_{1/2, K}(\frac12) = 1$，并推出$\rho(F_{1/2, K}) = \frac12$。
2. 设$S(x) = -x$。证明$S \circ F_{\omega, K} \circ S = F_{-\omega, K}$，并推出$\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$和$\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$。
3. 由此推出：舌形$T_{1/2}$关于直线$\omega = \frac12$对称，且$T_{2/3}$是$T_{1/3}$的镜像。
:::

::: exercise exr:rotn-rotations-conjugate {level=2}
1. 设$S(x) = -x$。证明$S \circ R_\alpha \circ S^{-1} = R_{-\alpha}$。
2. 设$h$是度为$-1$的圆同胚，$f$是圆同胚。证明$h \circ f \circ h^{-1}$是圆同胚，且其旋转数为$-\rho(f)$。（提示：写出$h = (h \circ S) \circ S$。）
3. 推出：$R_\alpha$和$R_\beta$通过某个圆同胚共轭，当且仅当$\beta \equiv \alpha$或$\beta \equiv -\alpha \pmod 1$。
:::

::: exercise exr:rotn-tongue-half {level=2}
设$k = K/2\pi$和$\omega = \frac12 + \delta$，并设$F = F_{\omega, K}$为阿诺德映射@eq:rotn-arnold。

1. 证明$F^2(x) - x - 1 = 2\delta + k \sin a - k \sin(a + 2\pi\delta + 2\pi k \sin a)$，其中$a = 2\pi x$。
2. 对$\delta$和$k$展开到二阶，并证明在去掉三阶及以上项后有$F^2(x) - x - 1 = 2\delta - 2\pi k \delta \cos a - \pi k^2 \sin 2a$。
3. 由@eq:rotn-locked推出：$\frac12$的台阶宽度在$K$的三阶以内为$K^2/4\pi$。与@alg:rotn-tongue在$K = \frac12$处求得的宽度$0.0195$作比较。
:::

::: exercise exr:rotn-composition {level=2}
设$F$和$G$是圆同胚的提升。

1. 假设$F \circ G = G \circ F$。证明$\rho(F \circ G) = \rho(F) + \rho(G)$。（提示：$(F \circ G)^n = F^n \circ G^n$，并两次使用@eq:rotn-error。）
2. 设$F(x) = x + 0.15 (1 - \cos 2\pi x)$和$G(x) = x + 0.15 (1 + \cos 2\pi x)$。证明两者都是旋转数为$0$的圆同胚的提升，且$\rho(F \circ G) > 0$。
3. 第2部分中的$F$和$G$可交换吗？
:::

::: exercise exr:rotn-pruefer-zeros {level=2}
设$p > 0$和$Q$连续，周期为$T > 0$，并设$F$是$(p y')' + Q y = 0$在@sec:rotn-homeomorphisms中定义的普吕弗映射。

1. 设$N(t)$为方程的一个解$y \ne 0$在$(0, t]$中的零点数。证明当$n \to \infty$时$N(nT)/n \to \rho(F)$，且该极限对所有解都相同。
2. 当$p = 1$、且$Q = c^2$为正的常数时，由$\sin(ct)$的零点求$\rho(F)$。
3. 证明当$Q \le 0$时$\rho(F) = 0$。（提示：由$(p y')' = -Q y$证明解$y \ne 0$至多有一个零点。）
:::

::: exercise exr:rotn-three-gaps {level=2}
设$\rho = \sqrt2 - 1 = [0; 2, 2, 2, \ldots]$，其收敛分母为$1, 2, 5, 12, \ldots$。

1. 计算$\| \rho \|$、$\| 2\rho \|$和$\| 5\rho \|$，保留四位小数。
2. 对于$2 \le N \le 7$，列出$j\rho \bmod 1$、$0 \le j < N$分出的弧长。检验@prop:rotn-three-distance，并验证：对最大的$q_k < N$，最短长度为$\| q\rho \|$。
3. 证明$0.2426 = \| \rho \| - \| 2\rho \|$和$\| 5\rho \| = \| \rho \| - 2 \| 2\rho \|$。根据递推关系$q_2 = 2q_1 + q_0$以及$q_k \rho - p_k$在@prop:rotn-closest-returns中的符号，解释第二个恒等式。
:::

::: exercise exr:rotn-inverse {level=2}
设$f$是一个圆同胚，其提升为$F$。

1. 证明$F^{-1}$是$f^{-1}$的提升，并且$\rho(F^{-1}) = -\rho(F)$。
2. 证明对每个$k \ge 1$都有$\rho(F^{-k}) = -k \rho(F)$，且在圆上$\rho(f^{-1}) = -\rho(f)$。
3. 证明$f$和$f^{-1}$的周期点相同，并验证这与@thm:rotn-rational一致。
:::

::: exercise exr:rotn-staircase-compute {level=2 compute=true}
使用`rotation`包中的函数`Tongue`（@alg:rotn-tongue）。

1. 对$(0, 1)$中满足$q \le 8$的每个分数$p/q$，计算$p/q$在$K = 1$处的步长宽度。再把$0$和$1$的步长加入$[0, 1]$内，每个步长的宽度为$K/2\pi$。在$[0, 1]$中，满足$q \le 5$的步长和满足$q \le 8$的步长分别占多大比例？
2. 对$K = \frac12$重复上题。
3. 将两个总和随$q$增大时的变化，与 Świątek 和 Arnold 在@sec:rotn-staircase中引用的结果进行比较。
:::

::: exercise exr:rotn-lean {level=2 lean=true}
Mathlib 用类型`CircleDeg1Lift`表示次数为$1$的圆映射的提升，用`CircleDeg1Lift.translationNumber`表示其平移数，用`CircleDeg1Lift.translate (Multiplicative.ofAdd α)`表示平移$\alpha$。请在 Lean 中证明：平移$\alpha$的平移数是$\alpha$，其$n$次幂的平移数是$n\alpha$。再证明：它与一个可逆提升共轭后，平移数仍为$\alpha$。
:::

::: exercise exr:rotn-semiconjugate-rho {level=3}
设$F$和$G$是圆同胚的提升，$H \colon \mathbb{R} \to \mathbb{R}$是连续不减的函数，满足$H(x + 1) = H(x) + 1$和$H \circ F = G \circ H$。

1. 证明对所有$x$成立$|H(x) - x - H(0)| < 1$。
2. 证明$\rho(F) = \rho(G)$。这是证明@prop:rotn-denjoy-example的一个步骤，该步骤使用了@prop:rotn-conjugacy，适用于仅单调的映射。
3. 如果$H$连续且满足$H(x + 1) = H(x) + 1$，但不单调，结论还成立吗？
:::

::: exercise exr:rotn-rational-alternate {level=3}
设$f$是一个$C^1$圆微分同胚，且$\rho(f) = p/q$为最简分数。假设$f$只有有限个周期点，并且$(f^q)'(x) \ne 1$在每个周期点处都成立。

1. 证明$(f^q)'$在周期轨道的所有点上取相同的值。
2. 对于提升$F$，设$g(x) = F^q(x) - x - p$，其中$\rho(F) = p/q$。证明$g$在$[0, 1)$中的零点恰好是周期点，并证明$g'$的符号在这个零点与下一个零点之间交替变化。
3. 由此推出：$f$的吸引周期轨道与排斥周期轨道在圆周上交替出现，而且两种轨道的个数相同。在@fig:rotn-periodic中验证这一点。
:::

::: exercise exr:rotn-order {level=3}
证明@prop:rotn-order在有理数情形下成立。设$\rho(F) = p/q$为最简分数，并且$F^q(x) = x + p$。

1. 证明$F^{n + q}(x) = F^n(x) + p$对所有$n$成立，因此每个点$F^n(x) + m$都等于某个$F^j(x) + m'$，其中$0 \le j < q$。
2. 设$y = F^{j}(x)$，$0 < k < q$，$m \in \mathbb{Z}$。证明$F^k(y) \ne y + m$。证明$F^k(y) < y + m$可推出$F^{qk}(y) < y + qm$，并由此推出$kp < qm$。用同样的方法证明$F^k(y) > y + m$可推出$kp > qm$。
3. 用$\le$代替$<$，推出@eq:rotn-order。由此推出，点$x_j = \pi(F^j(x))$（$0 \le j < q$）在圆周上按点$jp/q \bmod 1$的循环顺序排列。
:::

::: exercise exr:rotn-poincare-limit {level=3}
设$f$是旋转数为无理数$\rho$的圆同胚，$h$是@thm:rotn-poincare中的半共轭。设$E$是所有为弧的纤维$h^{-1}(t)$的内部之并，$\Omega$是$E$的补集。

1. 证明$f(E) = E$，且$E$是可数多个游荡区间之并。
2. 设$x \in \mathbb{S}$，$y \in \Omega$。证明$y \in \omega(x)$。（提示：$h$在$y$周围的任何开弧$U$上都不是常数，所以$h(U)$包含一个开弧，并且$h(x)$在$R_\rho$下的前向轨道是稠密的。）
3. 证明 $\omega(x) \subseteq \Omega$，因此对所有 $x$有 $\omega(x) = \Omega$。
4. 证明$\Omega$是闭集，没有孤立点，并且要么是整个圆周，要么没有内部。
:::

::: exercise exr:rotn-denjoy-source {level=4 source=denjoy1932}
Denjoy 关于环面微分方程所定义曲线的论文[@denjoy1932]中，既有他的定理，也有他的例子。

1. 找出 Denjoy 证明返回映射没有游荡区间时对导数所加的条件。把它与@thm:rotn-denjoy的假设作比较。
2. 找出他构造$C^1$的带游荡区间例子的方法。他是怎样选取插入弧的长度的？又是怎样使导数连续的？
3. Denjoy 研究的是环面上的流，而不是圆映射。把他关于积分曲线的一个命题改写成关于返回映射轨道的命题。
:::

::: exercise exr:rotn-arnold-source {level=4 source=arnold1961}
Arnold 关于小分母以及圆到自身映射的论文[@arnold1961]，研究了族$x \mapsto x + \omega + \varepsilon \sin 2\pi x$，以及它与旋转的解析共轭。

1. 找出参数平面上旋转数为有理数的区域的图形。Arnold 对这些区域在$\varepsilon = 0$附近的形状是怎么说的？
2. 找出他证明“接近旋转的解析映射可通过解析共轭化为该旋转”时对旋转数所加的条件。把这个条件与@sec:rotn-link-t1中的连分数联系起来。
3. Arnold 还证明了，当$\varepsilon$很小时，大多数$\omega$给出无理旋转数。这里的“大多数”是在什么意义下说的？
:::
