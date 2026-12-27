---
title: 练习
---

::: exercise exr:stm-linear-sets {level=1}
求平面线性映射的稳定集和不稳定集，不动点为$0$，对应矩阵为
$$ \begin{pmatrix} 3 & 0 \\ 0 & \frac13 \end{pmatrix}, \qquad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} \frac12 & 0 \\ 0 & \frac13 \end{pmatrix} . $$
:::

::: exercise exr:stm-conjugate-sets {level=1}
1. 设$h$是同胚，满足$h \circ f = g \circ h$和$f(p) = p$。证明$h$将$f$下的$W^s(p)$映到$g$下的$W^s(h(p))$，并将$W^u(p)$映到$W^u(h(p))$。
2. 设 $f(x, y) = (2x, \, \frac12 y + x^2)$。求一个数 $c$，使得 $h(x, y) = (x, \, y - c x^2)$ 满足 $h \circ f = A \circ h$ 且 $A = \operatorname{diag}(2, \frac12)$。
3. 推导$f$的$0$的稳定集和不稳定集。
:::

::: exercise exr:stm-henon-tangents {level=1}
对于赫诺映射 $H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ 及其不动点 $p_+$，求 $DH(p_+)$ 的特征向量，给出 $W^s(p_+)$ 和 $W^u(p_+)$ 在 $p_+$ 处的切线方程。哪一条线更陡？
:::

::: exercise exr:stm-flow-sets {level=1}
对于系统 $x' = -x$、$y' = y + x^2$，求一个数 $c$，使得曲线 $y = c x^2$不变。证明它是 $0$的稳定流形，其不稳定流形是 $y$轴。
:::

::: exercise exr:stm-cone-check {level=1}
对于$\gamma > 0$设$C^u_\gamma = \{ (v_u, v_s) : |v_s| \le \gamma |v_u| \}$。

1. 证明$A = \operatorname{diag}(3, \frac12)$将$C^u_1$映射到$C^u_{1/6}$，且它使$C^u_1$中的每一个向量在欧几里得范数下至少被拉伸$\frac{3}{\sqrt2}$倍。
2. 找出满足此性质的最小$\gamma'$：行向量为$(3, 0.1)$和$(0.1, \frac12)$的矩阵将$C^u_1$映到$C^u_{\gamma'}$，所用范数为$\max(|v_u|, |v_s|)$。
:::

::: exercise exr:stm-invariance-maps {level=2}
1. 对于$f(x, y) = (2x, \, \frac12 y + x^3)$，写出形式为$y = \sigma(x)$的不稳定流形的不变方程，求出解$\sigma(x) = c x^3$，并验证该解即为整个不稳定集。
2. 对于$f(x, y) = (2x + y^2, \, \frac12 y)$，证明$x$轴是不变的，并求形式为$x = \tau(y)$的稳定流形。
:::

::: exercise exr:stm-linear-graph-transform {level=2}
设矩阵$A$的行向量为$(2, 0)$和$(1, \frac12)$。

1. 证明$A$将直线$y = s x$映到直线$y = s' x$上，且$s' = \frac12 + \frac14 s$。
2. 求$A^k$作用于$x$轴所得直线的斜率$s_k$的极限，以及它们收敛的速率。你找到了$A$的哪个特征向量？收敛速率与特征值有什么关系？
:::

::: exercise exr:stm-perron-flow {level=2}
对于@exr:stm-flow-sets中的系统，写出从$(\xi, y_0)$出发且在$t \ge 0$时有界的解$(x(t), y(t))$所满足的方程@eq:stm-perron-flow。求解它，并还原出稳定流形。
:::

::: exercise exr:stm-twisted {level=2}
设$J$为旋转$\frac\pi2$，$R(\phi)$为旋转$\phi$，$S(\theta)$为行向量为$(\cos\theta, \sin\theta)$和$(\sin\theta, -\cos\theta)$的反射。

1. 证明$R(-\phi) \, S(\theta) \, R(\phi) = S(\theta - 2\phi)$，且$R(\phi)$与$J$可交换。
2. 证明坐标 $(\tilde u, \tilde z) = R(-\theta/2)(u, z)$ 将 @eq:stm-twisted 变为 $\tilde u' = -0.2 \tilde u$，$\tilde z' = 0.1 \tilde z$。
3. 在@eq:stm-twisted中，用$J$替换$\frac12 J$，用$S(2\theta)$替换$S(\theta)$。证明此时该循环的乘子为正，且其流形是环域。
:::

::: exercise exr:stm-nonhyperbolic {level=2}
对于系统 $x' = x^2$、$y' = -y$，求平衡点 $0$的稳定集，并证明它不是流形。@thm:stm-stable-manifold-flows中的哪一个假设不成立？
:::

::: exercise exr:stm-pendulum-heteroclinic {level=2}
摆$\theta'' + \sin\theta = 0$在$(\theta, \theta')$平面上在$(\pm\pi, 0)$处有鞍点。

1. 证明$\theta(t) = 4 \arctan e^t - \pi$是一个解，且$\theta'(t) = 2 \operatorname{sech} t$，并证明该解当$t \to -\infty$时趋近$-\pi$，当$t \to \infty$时趋近$\pi$。
2. 由此推出$(0, 2)$是平面内摆的异宿点，也是圆柱面上摆的同宿点，这里$\theta$对$2\pi$取模。
:::

::: exercise exr:stm-center-family {level=2}
设 $x' = a x^3 + x y$, $y' = -y + x^2$，其中 $a$ 为实参数。

1. 求中心流形$y = h(x)$，精确到$4$次项，并求约化方程，精确到$5$次项。
2. 对于哪些$a$，原点是渐近稳定的？对于哪些，它是不稳定的？
3. 对于$a = -1$，证明抛物线$y = x^2$由平衡点组成。原点稳定吗？
:::

::: exercise exr:stm-pendulum-melnikov {level=3}
考虑受迫摆$\theta'' + \sin\theta = \varepsilon (\gamma \cos t - \delta \theta')$，其中$\gamma, \delta \ge 0$，它是满足$H(\theta, y) = \frac12 y^2 - \cos\theta$的哈密顿系统的扰动。

1. 利用@exr:stm-pendulum-heteroclinic和@thm:stm-melnikov的解来证明$M(t_0) = -8\delta + 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0$。你可以使用$\int_{\mathbb{R}} \operatorname{sech} t \cos t \, dt = \pi \operatorname{sech}\frac\pi2$。
2. 推导出对$\delta = 0$及每一个$\gamma > 0$，当$\varepsilon > 0$足够小时，这些流形相交是横截的。
3. 求阈值$\gamma/\delta$，使得当取值高于该阈值时，$M$只有单零点。
:::

::: exercise exr:stm-duffing-frequency {level=3}
在@ex:stm-duffing中，阈值@eq:stm-duffing-threshold取决于力的频率$\omega$。

1. 证明阈值在$\omega \to 0$和$\omega \to \infty$时趋近于$\infty$，并解释为何缓慢力和快速力均影响甚微。
2. 证明：当$x \tanh x = 1$对$x = \pi\omega/2$成立时阈值最小，并计算此$\omega$和最小阈值。
:::

::: exercise exr:stm-compute-henon {level=2 compute=true}
对于具有$a = 1.4$和$b = 0.3$的赫诺映射，使用@alg:stm-unstable，结合包`manifold`或自行编写程序，计算$W^u(p_+)$的两条分支，包含$s_0 = \pm 10^{-4}$、$h = 0.002$和$10$个部分。

1. 报告每条分支的点数和长度。从一段到下一段，长度以什么倍数增长？为什么？
2. 迭代$(0, 0)$的轨道共$1000$次，然后取接下来的$2000$个点。每个点到所计算曲线的距离是多少？
3. 如果将$f$代入$f \circ f$的位置运行算法，会发生什么问题？
:::

::: exercise exr:stm-lean {level=2 lean=true}
在 Lean 中于`ℝ × ℝ`上定义映射@eq:stm-parabola-map。证明$w(x, y) = y - x^2$以`ring`为参数满足$w \circ f = 2w$，推出抛物线$y = x^2$是不变的，并用关于$k$的归纳法证明迭代`f^[k]`满足$w(f^k(p)) = 2^k w(p)$。
:::

::: exercise exr:stm-hadamard {level=4 source=hadamard1901}
阿达马的笔记@hadamard1901构造了平面映射鞍点的 不变曲线。

1. 陈述阿达马对映射所提的假设，并与@thm:stm-unstable-manifold中的假设进行比较。
2. 他在哪一步迭代了曲线，并解释这如何是@def:stm-graph-transform的图形变换。
3. 阿达马也讨论了高维空间中的曲面。他关于这些曲面说了什么？本章的哪一部分证明了这一点？
:::

::: exercise exr:stm-perron-paper {level=4 source=perron1929}
佩龙的论文@perron1929研究$x' = Bx + g(t, x)$中趋近于$0$的解。

1. 阐述他关于这些解的主要定理：对$B$和$g$的假设，以及趋近于$0$的解的族的维数。
2. 他求解的积分方程是什么，并与@eq:stm-perron-flow进行比较。
3. 佩龙允许$g$依赖于$t$。在@thm:stm-stable-manifold-flows的证明中，哪一步在$g$依赖于$t$时仍然成立？结论会变成什么？
:::
