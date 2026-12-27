---
title: 当线性化失效时
---

前三节的定理都需要一个双曲平衡点。本节说明这个假设不能去掉。当线性化的特征值位于虚轴上时，更高阶的项决定会发生什么，而且同一个矩阵$A$可以与不同的行为相容。

## 一个不是中心的中心

::: proposition prop:lzn-center-fails (线性化在中心处不能决定行为) {lean="none: this library has only the equation of the radius and its solution, not the behaviour of the solutions for each sign of ε"}
对每一个$\varepsilon \in \mathbb{R}$，系统
$$ x' = -y + \varepsilon x (x^2 + y^2) , \qquad y' = x + \varepsilon y (x^2 + y^2) $$ {#eq:lzn-center-family}
在$\mathbf{0}$处的线性化是$\mathbf{y}' = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} \mathbf{y}$，是一个中心。在极坐标下它写作$r' = \varepsilon r^3$，$\theta' = 1$，从半径$r_0 > 0$出发的解满足
$$ r(t) = \frac{r_0}{\sqrt{1 - 2 \varepsilon r_0^2 t}} . $$ {#eq:lzn-center-radius}
所以对于$\varepsilon < 0$，当$t \to \infty$时每个解都趋近于$\mathbf{0}$。对于$\varepsilon > 0$，除$\mathbf{0}$外的每个解当$t \to -\infty$时趋近于$\mathbf{0}$，并且随着$t$增大而无界；对于$\varepsilon = 0$，每条轨道都是圆。
:::

::: proof
项$\varepsilon x(x^2 + y^2)$和$\varepsilon y(x^2 + y^2)$的次数为$3$，因此它们在$\mathbf{0}$处的导数为零，该处的雅可比矩阵就是所示矩阵。令$r^2 = x^2 + y^2$。则
$$ r r' = x x' + y y' = \varepsilon r^2 (x^2 + y^2) = \varepsilon r^4 , \qquad r^2 \theta' = x y' - y x' = x^2 + y^2 = r^2 , $$
所以当$r > 0$时$r' = \varepsilon r^3$，$\theta' = 1$。方程$r' = \varepsilon r^3$可分离：$(r^{-2})' = -2 r^{-3} r' = -2\varepsilon$，所以$r(t)^{-2} = r_0^{-2} - 2\varepsilon t$，即@eq:lzn-center-radius。对于$\varepsilon < 0$，它对所有$t \ge 0$都有定义，并且趋近于$0$。对于$\varepsilon > 0$，它对所有$t \le 0$都有定义，当$t \to -\infty$时趋近于$0$，当$t \to 1/(2\varepsilon r_0^2)$时趋近于$\infty$。对于$\varepsilon = 0$，它是常数。
:::

所以原点在$\varepsilon < 0$时是吸引的，在$\varepsilon > 0$时是排斥的，在$\varepsilon = 0$时是中心。这三种情形两两不共轭：共轭把趋近平衡点的解映射为趋近平衡点的解。@fig:lzn-center-spiral展示了两个螺旋。它们很慢：对于$\varepsilon < 0$，距离按$t^{-1/2}$衰减，比任何指数衰减都慢，所以@thm:lzn-attracting在这里不可能对任何速率$\mu > 0$成立。

::: figure fig:lzn-center-spiral {fig=n4-lzn-center-spiral width=0.8}
系统@eq:lzn-center-family中取$\varepsilon = -0.1$（左），初值为$(1.2, 0)$，时间$0 \le t \le 60$；以及取$\varepsilon = 0.1$（右），初值为$(0.3, 0)$，时间$0 \le t \le 54$。虚线圆表示初始半径。两幅图中的线性化是同一个中心。左图中，半径在$t = 60$时已降到$0.28$。右图中，半径在$t = 54$时增长到$1.8$，解在$t = 1/(2 \cdot 0.1 \cdot 0.09) \approx 55.6$处爆破。
:::

函数$V(x, y) = x^2 + y^2$检测这种差别。沿解有$V' = 2 r r' = 2\varepsilon r^4$，其符号与$\varepsilon$相同。一个沿解递减、并且在平衡点处有严格极小值的函数，就能证明该平衡点吸引，即使线性化给不出结论。第10章将其发展为李雅普诺夫函数法，它可以处理许多非双曲平衡点。

## 一个零特征值

零特征值也会带来同样的问题。在一维情形中，方程 $x' = -x^3$、$x' = x^3$ 和 $x' = x^2$ 在 $0$ 处的线性化都是 $y' = 0$。第一个吸引解，第二个排斥解，第三个则从左侧趋近并从右侧离开。对于 @ex:lzn-sir 中的 SIR 模型，每个点 $(S_0, 0)$ 都是平衡点，特征值为 $0$ 和 $\beta S_0 - \gamma$。特征值 $0$ 对应一条由平衡点组成的直线，该直线就是它的特征向量方向。在阈值 $S_0 < \rho$ 以下时，每个邻近的解都趋向于该直线上的某个平衡点，但一般不趋向于 $(S_0, 0)$ 本身。因此，该平衡点不具有吸引性，尽管没有特征值具有正实部。从 $(S_0, 0)$ 附近出发的解，最终会到达该直线上靠近它的其他点。

在非双曲平衡点处，系统发生微小变化也可能改变平衡点的数量或产生周期轨道。这些变化是下一节所讨论的分岔。

::: check chk:lzn-nonhyperbolic
1. 对于 $x' = -y - x^3$、$y' = x - y^3$，原点是否具有吸引性？请使用 $V = x^2 + y^2$。
2. 对于 @eq:lzn-center-family，当 $\varepsilon = 1$ 且 $r_0 = 1$ 时，解在何时会爆破？
3. 在平面上给出一个系统，其在$\mathbf{0}$处的线性化为$\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$，且$\mathbf{0}$是吸引的。
:::
