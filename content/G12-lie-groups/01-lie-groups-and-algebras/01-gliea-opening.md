---
title: 两个微小旋转
---

A9 把$I$附近两个小矩阵的对易子展开到二阶（@prop:lalg-group-commutator）。这里的新内容是四次转动的精确公式，它对所有角度都成立。

把盒子放在桌上。先绕$x$轴转$t$，再绕$y$轴转$t$，然后绕$x$轴反向转$t$，最后绕$y$轴反向转$t$。这些轴都固定在房间里。盒子最后会回到原来的位置吗？

设$X = \hat{e}_1$、$Y = \hat{e}_2$、$Z = \hat{e}_3$分别为$\mathfrak{so}(3)$的关于三个坐标轴的矩阵。由@prop:lgp-so3-cross得$[X, Y] = Z$。绕$x$和$y$各转$t$的角度，分别对应$R_x(t) = e^{tX}$和$R_y(t) = e^{tY}$（@prop:lgp-rodrigues）。第一次转动在最右边，所以四次转动合起来是
$$ P(t) = R_y(-t) \, R_x(-t) \, R_y(t) \, R_x(t) . $$ {#eq:gliea-four-turns}

::: proposition prop:gliea-four-turns (四个转弯的角度) {lean="none: the statement uses the angle of a rotation of space, which this library has not defined yet"}
当$0 \le t \le \pi$时，$P(t)$是绕某条轴转过某个角度的旋转，
$$ \theta(t) = 4 \arcsin\big( \sin^2 \tfrac{t}{2} \big) $$ {#eq:gliea-angle}
关于某条轴，$P(t) = I - t^2 [X, Y] + t^3 S(t)$与$S(t)$在$0 \le t \le 1$内有界。
:::

::: proof
令$c = \cos \frac t2$、$s = \sin \frac t2$、$p = c + s\mathbf{i}$、$q = c + s\mathbf{j}$。由@thm:lgp-su2-so3得$R_x(t) = \rho(p)$和$R_y(t) = \rho(q)$，所以$P(t) = \rho(\bar q \bar p q p)$。现在
$$ pq = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} + s^2 \mathbf{k} , \qquad qp = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} - s^2 \mathbf{k} . $$
$\bar q \bar p q p = \overline{pq} \, qp$的实部是$pq$与$qp$在$\mathbb{R}^4$中的内积。它等于$c^4 + 2c^2s^2 - s^4 = 1 - 2s^4$，因为$(c^2 + s^2)^2 = 1$。另一方面，由@thm:lgp-su2-so3，旋转角$\theta$所对应元素的实部为$\cos \frac\theta2 = 1 - 2\sin^2\frac\theta4$。所以对$0$与$2\pi$之间的$\theta$，有$\sin\frac\theta4 = s^2$。

对于第二个结论，在@prop:lalg-group-commutator中把$X$和$Y$换成$-Y$和$-X$。二次项是$[-Y, -X] = [Y, X] = -[X, Y]$。
:::

由于$\sin^2\frac t2 = \frac{t^2}{4} - \frac{t^4}{48} + \cdots$，角度为$\theta(t) = t^2 - \frac{t^4}{12} + \cdots$。@fig:gliea-commutator把它与$t^2$作了比较。

::: figure fig:gliea-commutator {fig=g12-gliea-commutator width=0.85}
四次转动的总角度$\theta(t)$与每次转动的角度$t$（实线）之比，以及抛物线$t^2$（虚线），均以度为单位。当$t$较小时，两条曲线重合。当$t = 90^\circ$时，角度为$120^\circ$，而抛物线给出$141.4^\circ$。
:::

::: example ex:gliea-four-turns (小转与四分之一转)
对于$t = 0.1$，@eq:gliea-angle得出$\theta = 0.00999$，即$0.5725^\circ$。积
$$ R_y(-0.1) \, R_x(-0.1) \, R_y(0.1) \, R_x(0.1) $$
旋转向量（轴乘以角度）为$(0.0005, -0.0005, -0.00997)$。它接近$-[X, Y]/100$的向量$(0, 0, -0.01)$。因此盒子大约转半度，并且绕竖直轴反向转动。

当$t = 90^\circ$时，有$\sin^2 45^\circ = \frac12$和$\theta = 4 \cdot 30^\circ = 120^\circ$。乘积映射为$e_1 \mapsto -e_2$、$e_2 \mapsto e_3$、$e_3 \mapsto -e_1$。它是绕对角线$(1, -1, -1)$的三分之一整圈旋转，而这条对角线远离竖直轴。
:::

::: pitfall pit:gliea-moving-axes
如果坐标轴固定在盒内并随盒子一起转动，那么每次新的转动都在右边。乘积变成$R_x(t) R_y(t) R_x(-t) R_y(-t) = I + t^2[X, Y] + \cdots$，盒子便绕竖直轴正向转动。括号里符号出错，常常就是这种顺序改变引起的。
:::

例题的两部分提出了两个不同的问题。李代数具有括号运算，而括号运算描述了微小旋转的效果。它能否反映大旋转的效果呢？第二章给出了第一个问题的答案：在$e$附近，括号运算决定了整个乘积。第四章给出了第二个问题的答案：剩下的部分是群作为空间的形状。本章为这两个问题做准备。它收集了我们将研究的群，并展示如何从群过渡到其李代数，再由李代数回到关于群的事实。

::: check chk:gliea-opening
1. 不用公式求$t = 180^\circ$时的$P(t)$，并与@eq:gliea-angle比较。
2. 箱子因$t = 60^\circ$而旋转的角度是多少？
3. 如果盒子最多旋转一度，那么$t$最大可以是多少？
:::
