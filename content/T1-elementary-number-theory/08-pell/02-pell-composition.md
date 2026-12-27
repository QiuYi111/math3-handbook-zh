---
title: 解的组合
---

婆罗摩笈多的发现是一个恒等式。展开两边可以验证它。

::: proposition prop:pell-composition (婆罗摩笈多的组合法则)
对所有 $x, y, u, v$ 和 $d$，
$$
(x^2 - d y^2)(u^2 - d v^2) = (xu + dyv)^2 - d(xv + yu)^2 .
$$
所以若$(x, y)$是$x^2 - d y^2 = k$的解，且$(u, v)$是$u^2 - d v^2 = k'$的解，则$(xu + dyv, xv + yu)$是右端为$kk'$的方程的解。
:::

对$d = -1$，这就是@prop:sqs-brahmagupta中两平方数之和的恒等式。把$x^2 - 2y^2 = 1$的解$(3, 2)$与自身组合，得到$(9 + 8, 6 + 6) = (17, 12)$；再组合一次，得到$(99, 70)$。所以一个解给出无穷多个解。

## 形式为$x + y\sqrt d$的数

这个恒等式在数环$\mathbb{Z}[\sqrt d]$中更为清晰，该环由整数$x + y\sqrt d$和$x$、$y$构成。由于$\sqrt d$是无理数，$x$和$y$由该数决定。$\alpha = x + y\sqrt d$的共轭是$\alpha' = x - y\sqrt d$，其范数为
$$
N(\alpha) = \alpha \alpha' = x^2 - d y^2 .
$$
共轭保持和与积，所以$(\alpha\beta)' = \alpha'\beta'$。然后$N(\alpha\beta) = \alpha\beta\alpha'\beta' = N(\alpha) N(\beta)$，这再次由@prop:pell-composition得到：$(x + y\sqrt d)(u + v\sqrt d) = (xu + dyv) + (xv + yu)\sqrt d$。

所以佩尔方程的一个解是一个数$\alpha \in \mathbb{Z}[\sqrt d]$，满足$N(\alpha) = 1$。它的逆是$\alpha^{-1} = \alpha'$，仍在$\mathbb{Z}[\sqrt d]$中。两个解的乘积仍是一个解，且$1 = 1 + 0\sqrt d$是一个解。所以这些解在乘法下构成一个群：即$\mathbb{Z}[\sqrt d]$中范数为1的数。

对$d = 2$，解$3 + 2\sqrt 2$在平面上作用如下：
$$
(x, y) \mapsto (3x + 4y, 2x + 3y),
$$
即乘以$3 + 2\sqrt 2$的矩阵。它保持$x^2 - 2y^2$不变，所以它沿双曲线$x^2 - 2y^2 = 1$移动其上的格点。@fig:pell-composition显示了$(1, 0)$的轨道。逆映射$(x, y) \mapsto (3x - 4y, -2x + 3y)$把它反向运行。

::: figure fig:pell-composition {fig=t1-pell-composition width=0.7}
乘以$3 + 2\sqrt 2$把$x^2 - 2y^2 = 1$的每个格点移到右支上的下一个格点：$(17, -12) \to (3, -2) \to (1, 0) \to (3, 2) \to (17, 12)$。
:::

## 正负与大小

四个数$\pm x \pm y\sqrt d$是$\alpha$、$\alpha'$、$-\alpha$和$-\alpha'$，它们都有相同的范数。对$N(\alpha) = 1$，有$\alpha' = 1/\alpha$。所以对$\alpha \ne \pm 1$，四个数中恰好有一个至少为1。$(x, y)$的符号模式由$\alpha$的大小决定。

::: lemma lem:pell-sizes (大小与符号)
设$\alpha = x + y\sqrt d$且$N(\alpha) = 1$。则$\alpha > 1$当且仅当$x > 0$与$y > 0$。
:::

::: proof
若$x, y > 0$，则$\alpha > x \geq 1$。反之，设$\alpha > 1$。则$0 < \alpha' = 1/\alpha < 1$。所以$x = (\alpha + \alpha')/2 > 0$且$y = (\alpha - \alpha')/(2\sqrt d) > 0$。
:::

在正数解中，$x = \sqrt{1 + d y^2}$随$y$增大而增大。因此，$\alpha = x + y\sqrt d$也随$y$增大而增大，$\alpha$的大小顺序与$y$的顺序相同。

::: check chk:pell-composition
1. 将$(2, 1)$与自身复合（即取它的幂），得到$d = 3$，并验证结果。
2. 求 $(3 + 2\sqrt 2)^{-1}$ 和 $(3 + 2\sqrt 2)^3$。
3. 将方程$x^2 - 2y^2 = -1$的解$(1, 1)$与自身复合。它满足什么方程？
:::
