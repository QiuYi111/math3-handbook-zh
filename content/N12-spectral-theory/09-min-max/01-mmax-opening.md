---
title: 猜测基态
---

设$A = -\frac{d^2}{dx^2} + x^4$作用在$L^2(\mathbb{R})$上，它是带势$V = x^4$的算子@thm:essp-confining。它的二次型在$Q(A) = \{ u \in H^1(\mathbb{R}) : x^2 u \in L^2 \}$上为$q(u) = \lVert u' \rVert^2 + \lVert x^2 u \rVert^2$，其谱是一列特征值。由@thm:qfrm-representation的第1部分，最低的特征值是
$$ \mu_1 = \inf \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in Q(A) , \ u \ne 0 \Big\} . $$
所以，$Q(A)$中的每一个试函数$u \ne 0$都给出上界$\mu_1 \le q(u) / \lVert u \rVert^2$，即$u$的雷利商。

::: example ex:mmax-gaussian (高斯试函数)
*四次振子。* 设$u_a(x) = e^{-a x^2/2}$，其中$a > 0$。分部积分得$\int x^{2j + 2} e^{-a x^2} \, dx = \frac{2j + 1}{2a} \int x^{2j} e^{-a x^2} \, dx$，所以$\lVert x u_a \rVert^2 = \frac{1}{2a} \lVert u_a \rVert^2$和$\lVert x^2 u_a \rVert^2 = \frac{3}{4a^2} \lVert u_a \rVert^2$。由于$u_a' = -a x u_a$，
$$ E(a) = \frac{q(u_a)}{\lVert u_a \rVert^2} = \frac{a}{2} + \frac{3}{4a^2} . $$
$E'(a) = \frac12 - \frac{3}{2a^3}$在$a = 3^{1/3}$处为零，此时$E = \frac34 \cdot 3^{1/3} \approx 1.0817$。@sec:krel-computing的真实值$\mu_1 = 1.0603620905$比它低$2$%。

*氢原子。* 设$H = -\Delta - 1/|x|$在$H^2(\mathbb{R}^3)$上（@ex:essp-hydrogen），且$u_a(x) = e^{-a |x|^2/2}$。用极坐标（@thm:cvar-polar），有$\lVert u_a \rVert^2 = (\pi/a)^{3/2}$、$\lVert \nabla u_a \rVert^2 = a^2 \lVert |x| u_a \rVert^2 = \frac{3a}{2} \lVert u_a \rVert^2$和$\int |u_a|^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-a r^2} \, dr = 2\pi / a$。所以
$$ \frac{\langle u_a, H u_a \rangle}{\lVert u_a \rVert^2} = \frac{3a}{2} - 2 \sqrt{\frac{a}{\pi}} , $$
它在$a = \frac{4}{9\pi}$处取最小值，其值为$-\frac{2}{3\pi} \approx -0.2122$。由@eq:qfrm-bottom，得$\inf \sigma(H) \le -0.2122$。由于$\sigma_{ess}(H) = [0, \infty)$，谱的下端是一个特征值。它是$-\frac14$，特征函数为$e^{-|x|/2}$（第10章）。高斯函数在$0$处和无穷远处形状不对，与它相差$15$%（@fig:mmax-opening）。
:::

还有三个问题。如果下方各特征值的特征函数未知，更高特征值是否也有类似的规则？如何得到下界？当本质谱从$0$开始，比如氢原子，其下方有多少个特征值？极小极大原理回答了第一个问题，Temple不等式回答了第二个问题，Glazman引理把第三个问题转化为寻找试探函数。

::: check chk:mmax-opening
1. 证明奇试探函数$x e^{-ax^2/2}$对$-\frac{d^2}{dx^2} + x^4$的雷利商为$\frac{3a}{2} + \frac{15}{4a^2}$，并求它的最小值。
2. 一个试探函数只能给出$\mu_1$的上界。应该选哪个$2$维子空间来给出$\mu_2 \le 3.85$，为什么？
:::
