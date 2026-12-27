---
title: 强对偶性
---

当$d^* = p^*$时，问题具有**强对偶性**：由价格得到的最好下界就是问题的最优值。弱对偶性对每个问题都成立，但强对偶性不一定成立。本节证明它在有Slater点的凸问题中成立，并给出两个强对偶性不成立的例子。

## 图示

再看@thm:kkt-convex-slater的证明。它在数对$(u, t)$构成的空间中进行，其中的集合
$$ \mathcal{G} = \{ (u, t) \in \mathbb{R}^m \times \mathbb{R} : g(x) \le u \text{ and } f(x) \le t \text{ for some } x \} . $$
对一个约束，价格$\lambda \ge 0$给出斜率为$-\lambda$的直线$t + \lambda u = c$。值$q(\lambda) = \inf_x ( f(x) + \lambda g(x) )$是使$\mathcal{G}$位于该直线上或直线上方的最大$c$，所以$q(\lambda)$是这些直线中最高的那条与轴$u = 0$交点的纵坐标。对偶问题寻找与轴相交时纵坐标最高的直线。原问题的最优值$p^*$是$\mathcal{G}$在轴上的最低点。强对偶性是说，某条直线（或一列直线）能达到高度$(0, p^*)$。

当$\mathcal{G}$是凸函数时，支撑超平面定理给出过边界点$(0, p^*)$的一条直线，且所有$\mathcal{G}$都在这条直线之上。唯一的例外是竖直线，它没有斜率$-\lambda$。Slater条件给出一点$\mathcal{G}$，它严格位于轴的左侧；因此不存在一条过$(0, p^*)$的竖直线，使$\mathcal{G}$位于它的右侧。这就是@thm:kkt-convex-slater的证明，其结论是强对偶性。

## 定理

::: theorem thm:ldual-strong-duality (凸问题的强对偶性) {lean="none: Mathlib has no strong duality theorem for convex programs"}
设$f, g_1, \dots, g_m \colon \mathbb{R}^n \to \mathbb{R}$为凸函数，等式约束为$Ax = b$，其中$p \times n$矩阵$A$；又设存在$\bar x$满足$A \bar x = b$，且对所有$i$都有$g_i(\bar x) < 0$。若$p^*$有限，则$d^* = p^*$，且对偶问题有最优解对。
:::

::: proof
证明分四步，即@thm:kkt-convex-slater中的四个步骤，现在带上等式约束。

1. *等式更少。* 如果$A$的行线性相关，就逐行删去，直到剩下的行线性无关。可行集不变，因为$A \bar x = b$有解。较小问题的对偶解对，也是原问题的对偶解对：删去的行对应的价格取$0$，而$q$的值保持不变。因此，可以假设$A$的行线性无关。
2. *分离。* 三元组$(u, v, t)$组成的集合$\mathcal{G}$是凸集，因为这些三元组满足$g(x) \le u$、$Ax - b = v$和$f(x) \le t$，其中某个$x$；这是因为$g_i$和$f$是凸函数，$Ax - b$是仿射函数。它与使$(0, 0, s)$满足$s < p^*$的凸点集不相交。由@prop:cvxs-disjoint-separation，存在$(\lambda, \nu, \mu) \ne 0$，使得
$$ \langle \lambda, u \rangle + \langle \nu, v \rangle + \mu t \ge \mu p^* \quad \text{for all } (u, v, t) \in \mathcal{G} , $$
在$s \to p^*$之后，与@thm:kkt-convex-slater的第2步相同。由于$\mathcal{G}$在包含一个点的同时，还包含$u$和$t$分别更大的所有点，它也包含$\lambda \ge 0$和$\mu \ge 0$。
3. *不竖直。* 假设$\mu = 0$。点$\bar x$给出$(g(\bar x), 0, f(\bar x)) \in \mathcal{G}$，所以$\langle \lambda, g(\bar x) \rangle \ge 0$。结合$\lambda \ge 0$和$g(\bar x) < 0$，可得$\lambda = 0$。于是对所有$x$，有$\langle \nu, Ax - b \rangle \ge 0$。关于$x$的仿射函数若从下方有界，则必为常数，所以$A^{\mathsf T} \nu = 0$；又因$A$的行线性无关，得$\nu = 0$。这与$(\lambda, \nu, \mu) \ne 0$矛盾。所以$\mu > 0$。
4. *对偶最优解对。* 取$\lambda^* = \lambda / \mu \ge 0$和$\nu^* = \nu / \mu$。对每个$x$，点$(g(x), Ax - b, f(x))$属于$\mathcal{G}$，所以$\mathcal{L}(x, \lambda^*, \nu^*) \ge p^*$。因此$q(\lambda^*, \nu^*) \ge p^*$。由弱对偶性$q(\lambda^*, \nu^*) \le d^* \le p^*$，所以三者相等，$(\lambda^*, \nu^*)$是对偶最优解。
:::

这是本书的第二个里程碑。对有Slater点的凸问题，原问题的最小值等于对偶问题的最大值。第3章的乘子就是该对偶问题的解，因此可以改求解对偶问题来代替求解原问题。对于仿射不等式约束，严格不等式$g_i(\bar x) < 0$并不需要：只要有可行点就够[@boyd2004，第5.2.3节]。特别地，有有限值的线性规划总满足强对偶性，第5章用单纯形法证明了这一点。

## KKT条件等价于零间隙

有强对偶性时，最优解对就是第3章中的KKT点。下面结论的第1部分对任何函数可微的问题都成立，不论凸不凸。第2部分需要凸性。

::: proposition prop:ldual-kkt-gap (KKT条件与间隙)
设$f$、$g_i$和$h_j$在$\mathbb{R}^n$上可微。

1. 若$x^*$是原问题的最优解，$(\lambda^*, \nu^*)$是对偶问题的最优解，且$p^* = d^*$，则$x^*$是KKT点，其乘子为$(\lambda^*, \nu^*)$。
2. 若问题为凸问题，且$x^*$是以$(\lambda^*, \nu^*)$为乘子的KKT点，则$x^*$是原问题的最优解，$(\lambda^*, \nu^*)$是对偶问题的最优解，且$p^* = d^*$。
:::

::: proof
对于第1部分，链
$$ f(x^*) = q(\lambda^*, \nu^*) \le \mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*) + \sum_i \lambda^*_i g_i(x^*) \le f(x^*) $$
是等式。因此$\sum_i \lambda^*_i g_i(x^*) = 0$，这逐项给出互补松弛条件，且$x^*$使$\mathcal{L}(\cdot, \lambda^*, \nu^*)$在$\mathbb{R}^n$上取最小。由费马法则，其梯度在$x^*$处为$0$。可行性和$\lambda^* \ge 0$由假设成立。对于第2部分，@thm:kkt-sufficient的证明表明，$x^*$使$\mathcal{L}(\cdot, \lambda^*, \nu^*)$取最小值，其值为$f(x^*)$。所以$q(\lambda^*, \nu^*) = f(x^*)$，而@cor:ldual-certificate完成证明。
:::

::: lean prop:ldual-kkt-gap
:::

所以，对有Slater点的凸可微问题，这三种说法是等价的。点$x^*$与点对$(\lambda^*, \nu^*)$满足KKT条件。它们构成拉格朗日函数的鞍点。它们分别是原问题和对偶问题的最优解，且没有间隙。第9章和第10章分别基于这三种说法构建方法。

## 没有凸性或没有 Slater 点时，这个间隙可以为正。

没有凸性，或没有Slater点时，间隙可以为正。

::: proposition prop:ldual-positive-gap (两个具有正间隙的问题)
1. 问题“在$\mathbb{R}$中最小化$(x^2 - 1)^2 - 2x$，满足$x \le 0$”具有$p^* = 1$和$d^* = 0$。
2. 问题“在$D = \{ (x, y) : y > 0 \}$条件下最小化$e^{-x}$，满足$x^2 / y \le 0$”是凸问题，具有$p^* = 1$和$d^* = 0$。
:::

::: proof
1. 导数$f'(x) = 4x^3 - 4x - 2$在$x \le 0$时为负，因为$4x(x^2 - 1) \le \frac{8}{3\sqrt3} < 2$。所以$f$在$(-\infty, 0]$上递减，并且$p^* = f(0) = 1$。对于其对偶问题，
$$ q(\lambda) = \inf_x \big( (x^2 - 1)^2 + (\lambda - 2) x \big) \le \min \big( \lambda - 2, \ 2 - \lambda \big) = -\lvert \lambda - 2 \rvert , $$
由$x = 1$和$x = -1$可知。在$\lambda = 2$处，函数$(x^2 - 1)^2$的下确界为$0$。所以$d^* = q(2) = 0$。
2. 函数$x^2 / y$在$D$上是凸函数，因为它是$x^2$（@prop:cvxf-perspective）的透视函数。一个可行点有$x = 0$，所以$p^* = e^0 = 1$。对于$\lambda \ge 0$，取$x = t$和$y = t^3$满足$t \to \infty$。则$e^{-t} + \lambda / t \to 0$，且拉格朗日函数为正，所以$q(\lambda) = 0$和$d^* = 0$。
:::

::: lean prop:ldual-positive-gap
:::

@fig:ldual-gap展示了第一个问题。集合$\mathcal{G}$（此处为点对$(x, f(x))$的集合）不是凸集，最佳直线分别与轴两侧上的两个点相切。在第二个问题中，集合$\mathcal{G}$是凸集，但定义域内没有任何点满足$x^2 / y < 0$。集合$\mathcal{G}$没有延伸到轴的左侧，分离线是竖直的。

::: figure fig:ldual-gap {fig=c4-ldual-gap width=0.75}
$(u, t) = (x, (x^2 - 1)^2 - 2x)$在$-1.6 \le x \le 1.6$上的曲线，其中可行部分$u \le 0$用强调色标出。曲线在轴上的最低点是$(0, 1) = (0, p^*)$。虚线$t = -2u$在$u = -1$和$u = 1$处与曲线相切，并在$d^* = 0$处与轴相交。间隙为$1$。
:::

::: check chk:ldual-strong
对“最小化$x$，满足$x^2 \le 0$”，计算$q(\lambda)$对$\lambda > 0$的取值，并求出$d^*$。间隙是正的吗？是否存在对偶最优$\lambda$？
:::
