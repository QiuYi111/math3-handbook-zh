---
title: 光滑非线性系统
---

## 系数的跳跃是否是原因？

在德吉奥吉的例子中，系数在$0$处有奇点，解也在同一位置是奇异的。具有光滑系数的线性系统其解也是光滑的，由@thm:esy-linear可知。但在实际应用中，系数依赖于解，例如导热系数依赖于温度。因此，它们的光滑性与解的光滑性相同。

在单个方程方面，第九章解决了这个问题：解是霍尔德连续的，因此系数也是霍尔德连续的，然后@thm:esc-divergence适用。对于系统而言，这个论证没有第一步。在同一时期，吉乌斯蒂和米兰达发现了一个系统，说明了这一点[@giustimiranda1968]。

::: proposition prop:esy-giusti-miranda (一个光滑系统具有奇解)
设 $n = N \ge 3$，对于 $z \in \mathbb{R}^n$ 设
$$ B(z) = I + \frac{4}{n - 2} \, \frac{z \otimes z}{1 + |z|^2} , \qquad A(z) \xi = \xi + (B(z) : \xi) \, B(z) . $$ {#eq:esy-gm-system}
$A$的系数是$z$的有界且光滑函数，且$A$满足Legendre条件，其中包含$a_0 = 1$。函数$u(x) = \frac{x}{|x|}$属于$H^1(B_1; \mathbb{R}^n)$，且是弱解。
$$ \operatorname{div} \big( A(u) \nabla u \big) = 0 \qquad \text{in } B_1 . $$ {#eq:esy-gm-equation}
:::

@exr:esy-giusti-miranda-proof要求证明。这是上一节中$\gamma = 1$的计算。在$z = u(x)$处有$|z| = 1$，因此得到$B(u(x)) = I + \frac{2}{n-2} \, \omega \otimes \omega$。对于矩阵$pI + q \, \omega \otimes \omega$代替$B$，通量的散度为$0$当且仅当
$$ 1 + p^2 = (n - 2) \, p q . $$ {#eq:esy-gm-condition}
选择$p = 1$得到$q = \frac{2}{n-2}$。因子$\frac{1}{1 + |z|^2}$在单位球面上是$\frac12$，并且对所有其他$z$保持系数有界且光滑。@fig:esy-hedgehog展示了解。

::: figure fig:esy-hedgehog {fig=n11-esy-hedgehog width=0.95}
域 $u = \frac{x}{|x|}$。（a）在通过 $0$ 的平面上：所有箭头的长度为 $1$。（b）该平面上的第一个分量 $u^1 = \cos\theta$ 作为角度 $\theta$ 的函数。它在围绕 $0$ 的每一个小圆上都取相同的值，因此 $u$ 在 $0$ 处无极限。
:::

::: example ex:esy-hedgehog-energy (刺猬的能量)
设 $n = 3$。由 @eq:esy-dg-gradient结合 $\gamma = 1$得 $\nabla u = \frac1r (I - \omega \otimes \omega)$和 $|\nabla u|^2 = \frac{2}{r^2}$。所以
$$ \int_{B_r} |\nabla u|^2 \, dx = \int_0^r \frac{2}{s^2} \, 4\pi s^2 \, ds = 8\pi r . $$ {#eq:esy-hedgehog-energy}
球的能量$B_r$转化为$0$，但速度不超过$r$。对于梯度有界的函数，其能量最多为$C r^3$。
:::

## 一个奇点，而不是一个奇异理论

在两个例子中，解都是光滑的，除了一个点之外。坏点能否填满一条线、一个表面，或整个球体？下一节将回答这类形式为@eq:esy-gm-equation的系统的问题：这些坏点构成一个很小的集合。

兰兰与本的论文从积分 $\int \big( |\nabla v|^2 + (B(v) : \nabla v)^2 \big) \, dx$出发。若其在 $u$处的导数为 $0$，则 $u$满足 @eq:esy-gm-equation，且多出一项，该项来自 $v$中 $B(v)$的导数。对于 $u = \frac{x}{|x|}$，此项也为 $0$：对于 $|z| = 1$，$B$在 $z$处沿方向 $h$的导数是 $h \otimes z + z \otimes h$与 $z \otimes z$的组合，而两者均与 $I - z \otimes z$的乘积为 $0$。因此，光滑变分积分具有奇点临界点。

@thm:edg-smooth 对于系统也没有对应情形。具有光滑且均匀凸性的 $G$ 的积分 $\int G(\nabla v) \, dx$ 可能存在不光滑的极小值。Šverák 和 Yan 发现了这类不具 Lipschitz 连续性的极小值 [@sverakyan2002]。Mooney 和 Savin 在低维情况下给出了相关例子 [@mooneysavin2016]。

::: check chk:esy-giusti-miranda
1. 计算 $|\nabla u|^2$ 在 $u = \frac{x}{|x|}$ 中的 $\mathbb{R}^n$。在哪个 $n$ 中，$B_1$ 的能量是有限的？
2. 验证矩阵$B$的@prop:esy-giusti-miranda是否满足@eq:esy-gm-condition。
3. 找出一个上界 $a_1$，使得它对所有 $z$ 成立，且适用于系统 @eq:esy-gm-system。
:::
