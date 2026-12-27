---
title: 积分的应用
---

本节从三个方面使用黎曼-斯蒂尔切斯积分。第一，无论分布如何，都把随机量的均值写成一个积分。第二，通过分部积分把和式化为积分。第三，证明第二中值定理，用它来估计振荡积分的界。

## 随机量的均值

在概率论中，随机量$X$有分布函数$F(x) = \Pr(X \le x)$。函数$F$递增，右连续，并且在每个$x$处跳跃$\Pr(X = x)$，对应的概率为$\Pr(X = x) > 0$。假设$X$的取值在$[a, b]$内，选取$a' < a$，使$F(a') = 0$成立，并使$a$处的跳跃落在区间内部。函数$g(X)$的均值为
$$ \mathrm{E}\, g(X) = \int_{a'}^{b} g(x) \, dF(x) , $$ {#eq:bv-mean}
其中$g$连续。和式$\sum g(t_i) \Delta F_i$给接近$t_i$的值赋予权重$\Pr(x_{i-1} < X \le x_i)$，即$X$落入该分段的概率。这就是均值的含义。

概率论教材中的两种情形，正是@sec:bv-stieltjes的两种情形。若$X$以概率$q_1, \dots, q_k$取值$y_1, \dots, y_k$，则$F$是阶梯函数，由@prop:bv-step-integrator得到$\mathrm{E}\, g(X) = \sum_j g(y_j) q_j$。若$F$有连续导数$\rho$，即$X$的密度，则由@prop:bv-smooth-integrator得到$\mathrm{E}\, g(X) = \int g(x) \rho(x) \, dx$。一个积分同时包含这两种情形以及它们之间的混合情形。

::: example ex:bv-mixed-distribution (一个混合分布)
抛一枚均匀硬币。若出现正面，令$X = 0$；若出现反面，令$X$为从$[0, 1]$中按均匀密度随机选取的一点。则当$x < 0$时$F(x) = 0$，当$0 \le x < 1$时$F(x) = \frac12 (1 + x)$，且当$x \ge 1$时$F(x) = 1$（见@fig:bv-distribution）。在$[-1, 1]$上，积分器$F$是阶梯函数$\frac12 \mathbb{1}_{[0, 1]}$与函数$\frac12 \max(0, x)$之和。第二个函数在$0$处不光滑，因此用@prop:bv-rs-additive在该处分割区间。利用阶梯部分得到
$$ \mathrm{E}\, X = \int_{-1}^{1} x \, dF = 0 \cdot \tfrac12 + \int_0^1 x \cdot \tfrac12 \, dx = \tfrac14 , \qquad \mathrm{E}\, X^2 = \int_0^1 x^2 \cdot \tfrac12 \, dx = \tfrac16 . $$
:::

::: figure fig:bv-distribution {fig=n3-bv-distribution width=0.7}
@ex:bv-mixed-distribution的分布函数$F$。它在$0$处跳跃$\frac12$，即出现正面的概率；然后以斜率$\frac12$上升，到$x = 1$处达到$1$。实心点表示$F$右连续。
:::

`stieltjes`程序（算法@alg:bv-rs-sum）计算$\mathrm{E}\, X$和$\mathrm{E}\, X^2$的和，在$[-1, 2]$上取$30000$个等距分段。取左端点、中点和右端点作标签时，它们与$\frac14$、$\frac16$的差不超过$10^{-4}$（见@exr:bv-compute）。

## 分部求和法

阿贝尔分部求和，就是用阶梯积分器作的分部积分。

::: proposition prop:bv-abel-summation (阿贝尔求和公式)
设$a_1, a_2, \dots$为实数，设$A(x) = \sum_{n \le x} a_n$，且设$f$在$[1, N]$上具有连续导数。则
$$ \sum_{n = 1}^{N} a_n f(n) = A(N) f(N) - \int_1^N A(x) f'(x) \, dx . $$ {#eq:bv-abel}
:::

::: proof
函数$A$在$[1, N]$上是阶梯函数，在每个整数$n \ge 2$处跳跃$a_n$。由@prop:bv-step-integrator得$\int_1^N f \, dA = \sum_{n = 2}^{N} a_n f(n)$，因为约定$A(1^-) = A(1)$去掉了$1$处的跳跃。由@thm:bv-parts和$A(1) = a_1$，
$$ \sum_{n = 2}^{N} a_n f(n) = A(N) f(N) - a_1 f(1) - \int_1^N A \, df . $$
阶梯函数$A$黎曼可积，所以由@prop:bv-smooth-integrator得$\int_1^N A \, df = \int_1^N A f' \, dx$。在两边加上$a_1 f(1)$。
:::

::: lean prop:bv-abel-summation
:::

::: example ex:bv-harmonic (调和数)
取$a_n = 1$和$f(x) = 1/x$。然后$A(x) = \lfloor x \rfloor$，再结合$\{x\} = x - \lfloor x \rfloor$，公式@eq:bv-abel给出
$$ H_N = \sum_{n = 1}^{N} \frac1n = 1 + \int_1^N \frac{\lfloor x \rfloor}{x^2} \, dx = 1 + \ln N - \int_1^N \frac{\{x\}}{x^2} \, dx . $$
由于$0 \le \{x\}/x^2 \le 1/x^2$，最后一个积分当$N \to \infty$趋于无穷时趋近于一个极限，且在$N$之后的部分至多为$\int_N^\infty x^{-2} \, dx = 1/N$。所以
$$ 0 \le H_N - \ln N - \gamma \le \frac1N , \qquad \gamma = 1 - \int_1^\infty \frac{\{x\}}{x^2} \, dx . $$
这就是@cor:euler-constant中的欧拉常数，现在有了公式和误差界。计算得$H_{10} - \ln 10 = 0.6264$和$\gamma = 0.5772$，二者之差$0.0492$小于$\frac1{10}$。
:::

## 第二中值定理

N1 证明了：对连续的$f$和$g \ge 0$，有$\int_a^b f g = f(\xi) \int_a^b g$（见@prop:ri-weighted-mean-value）。第二中值定理不再要求$g$的符号，而是要求$f$单调。

::: proposition prop:bv-second-mean-value (第二中值定理)
设$f$在$[a, b]$上单调，且$g$连续，则存在$\xi \in [a, b]$使得
$$ \int_a^b f g \, dx = f(a) \int_a^\xi g \, dx + f(b) \int_\xi^b g \, dx . $$ {#eq:bv-second-mean-value}
:::

::: proof
设$f$递增，并设$G(x) = \int_a^x g$，它有连续导数$g$（见@cor:ftc-continuous）。由@thm:monotone-integrable函数$f$可积，所以由@prop:bv-smooth-integrator和@thm:bv-parts得到
$$ \int_a^b f g \, dx = \int_a^b f \, dG = f(b) G(b) - \int_a^b G \, df . $$
由@prop:bv-rs-bound的第 3 部分，存在$\xi$，使$\int_a^b G \, df = G(\xi) (f(b) - f(a))$。于是右边是$f(a) G(\xi) + f(b) (G(b) - G(\xi))$，即@eq:bv-second-mean-value。若$f$递减，则对$-f$应用这一结论，再乘上$-1$。
:::

例如，设 $1 \le a < b$。函数 $1/x$ 是递减的，且 $\sin$ 在任意区间上的积分都位于 $[-2, 2]$ 内。所以
$$ \Big| \int_a^b \frac{\sin x}{x} \, dx \Big| = \Big| \frac1a \int_a^\xi \sin x \, dx + \frac1b \int_\xi^b \sin x \, dx \Big| \le \frac{2}{a} + \frac{2}{b} \le \frac{4}{a} . $$
当$a \to \infty$时，这个界趋于$0$。因此由柯西准则，广义积分$\int_1^\infty \sin(x)/x \, dx$收敛，尽管$\int_1^\infty |\sin(x)|/x \, dx$发散。

::: check chk:bv-uses
1. 一枚骰子出现$1, \dots, 6$的概率相等。写出其分布函数$F$，并计算$\int_0^6 x \, dF$。
2. 使用@eq:bv-abel与$a_n = (-1)^{n+1}$证明$\sum_{n = 1}^{N} (-1)^{n+1}/n$与$\int_1^N A(x)/x^2 \, dx$的差至多为$1/N$，其中$A(x)$是$1$或$0$。
3. 检查 @eq:bv-second-mean-value 在 $f(x) = x$ 和 $g = 1$ 上关于 $[0, 1]$ 的值，并求出 $\xi$。
:::
