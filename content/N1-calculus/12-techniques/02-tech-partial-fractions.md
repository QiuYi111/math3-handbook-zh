---
title: 部分分式
---

有理函数是两个多项式的商 $P/Q$。在学校里，你会做分数加法：$\frac{4/3}{x - 1} + \frac{5/3}{x + 2} = \frac{3x + 1}{(x - 1)(x + 2)}$。部分分式则相反。它把一个有理函数拆成几个简单的部分，每个简单部分在表中都有原函数。@fig:tech-partial-fractions展示了本例的拆分。

::: figure fig:tech-partial-fractions {fig=n1-partial-fractions width=1}
有理函数$f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$（深色）及其两个简单部分$\frac{4/3}{x - 1}$和$\frac{5/3}{x + 2}$（浅色和虚线）。每个部分有一个极点，而$f$有两个极点。在每个$x$处，$f$的高度是两个部分高度之和；在$x = 3$处，它等于$\frac23 + \frac13 = 1$。
:::

## 举例说明该方法

将$f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$拆分，我们寻找数字$A$和$B$，使其
$$ \frac{3x + 1}{(x - 1)(x + 2)} = \frac{A}{x - 1} + \frac{B}{x + 2} \quad\text{for all } x \ne 1, -2 . $$
我们乘以 $(x - 1)(x + 2)$，得到 $3x + 1 = A(x + 2) + B(x - 1)$，它对 $x \ne 1, -2$ 成立。两个多项式如果在无穷多个点处相等，就处处相等，所以这对所有 $x$ 都成立。在 $x = 1$ 处得到 $4 = 3A$，在 $x = -2$ 处得到 $-5 = -3B$。所以 $A = \tfrac43$，$B = \tfrac53$。这个技巧有个名字，叫“覆盖法”：$A$ 是把 $f$ 中的因子 $(x - 1)$ 盖住后，在 1 处取的值。现在表给出，例如，
$$ \int_2^4 \frac{3x + 1}{(x - 1)(x + 2)} \, dx = \Big[ \tfrac43 \ln(x - 1) + \tfrac53 \ln(x + 2) \Big]_2^4 = \tfrac43 \ln 3 + \tfrac53 \ln \tfrac32 \approx 2.1406 . $$

## 定理

一个实系数二次多项式$x^2 + px + q$在没有实根时是不可约的，即当$p^2 < 4q$时。配方得$x^2 + px + q = (x + p/2)^2 + d^2$，其中$d = \sqrt{q - p^2/4} > 0$。该二次多项式有两个复根$z = -p/2 \pm i d$，它们都不是实数。

::: theorem thm:partial-fractions (部分分式)
设$P$和$Q$为实系数多项式，其中$\deg P < \deg Q$，且$Q$的首项系数为1。假设
$$ Q(x) = (x - a_1)^{m_1} \cdots (x - a_r)^{m_r} \, (x^2 + p_1 x + q_1)^{n_1} \cdots (x^2 + p_s x + q_s)^{n_s} , $$
其中$a_i$是互不相同的实数，$x^2 + p_j x + q_j$是互不相同的不可约二次多项式。则存在实数$A_{ik}$、$B_{jk}$和$C_{jk}$，使得
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{r} \sum_{k=1}^{m_i} \frac{A_{ik}}{(x - a_i)^k} + \sum_{j=1}^{s} \sum_{k=1}^{n_j} \frac{B_{jk} x + C_{jk}}{(x^2 + p_j x + q_j)^k} $$ {#eq:tech-partial-fractions}
对所有满足$Q(x) \ne 0$的$x$成立。
:::

::: lean thm:partial-fractions
:::

::: proof
我们对$Q$的次数进行归纳。若$\deg Q = 0$，则$Q = 1$和$P = 0$，空和成立。设$\deg Q \ge 1$，并假设该命题对所有次数更小的分母成立。

情形1：$Q$有一个实因式。写出$Q = (x - a)^m R$，其中$a = a_1$、$m = m_1$，而$R$是其他因式的乘积，因此$R(a) \ne 0$。令$A = P(a)/R(a)$。则多项式$P - AR$在$a$处为零，由多项式除法，$P - AR = (x - a) P_1$，其中$P_1$是多项式。因此
$$ \frac{P}{Q} = \frac{A R}{(x - a)^m R} + \frac{P - A R}{(x - a)^m R} = \frac{A}{(x - a)^m} + \frac{P_1}{(x - a)^{m-1} R} . $$
这里 $\deg(P - AR) \le \max(\deg P, \deg R) < \deg Q$，所以 $\deg P_1 < \deg Q - 1$，这是新分母 $(x - a)^{m-1} R$ 的次数。由归纳假设，最后一项具有形式 @eq:tech-partial-fractions。

情形2：$Q$只有二次因式。写出$Q = S^n R$，其中$S = x^2 + p_1 x + q_1$、$n = n_1$，而$R$是其他因式的乘积。设$z = -p_1/2 + i d$为$S$的一个复根，且$d > 0$。首先，若实系数多项式$T$满足$T(z) = 0$，则它是$S$的倍数。事实上，用$S$除$T$：$T = S U + \alpha x + \beta$，其中$\alpha$和$\beta$为实数。于是$\alpha z + \beta = 0$。取虚部得$\alpha d = 0$，所以$\alpha = 0$，进而$\beta = 0$。其次，$R(z) \ne 0$。事实上，$R(z)$是其他二次因式$S_j$在$S_j(z)$处的值的乘积。若$S_j(z) = 0$，则$S_j$是$S$的倍数。两者次数都为2，首项系数都为1，所以$S_j = S$，这是错的。设$w = P(z)/R(z)$，这是一个复数。因为$z$的虚部为$d \ne 0$，存在实数$B$和$C$使$B z + C = w$：取$B = \operatorname{Im} w / d$和$C = \operatorname{Re} w - B \operatorname{Re} z$。于是实系数多项式$P - (Bx + C) R$在$z$处为零，所以它是$S P_1$，其中$P_1$是实系数多项式。如同情形1，
$$ \frac{P}{Q} = \frac{B x + C}{S^n} + \frac{P_1}{S^{n-1} R} , $$
以及$\deg P_1 < \deg Q - 2$，即$S^{n-1} R$的次数。归纳假设完成了证明。
:::

这些数$A_{ik}$、$B_{jk}$和$C_{jk}$是唯一的。实际计算时，你可以用覆盖法、比较系数，或代入$x$的值来求。若$\deg P \ge \deg Q$，先做除法：$P = Q U + P_0$，其中$\deg P_0 < \deg Q$，所以$P/Q = U + P_0/Q$，而多项式$U$可由幂法则求出原函数。定理假设$Q$是实一次因式和不可约二次因式的乘积。每个实系数多项式都有这样的因式分解。这由代数基本定理得出：每个非常数多项式都有复根。复分析卷证明了这一定理。

## 简单部分的积分

简单部分有两类。对第一类，表给出，在每个不含$a$的区间上，
$$ \int \frac{dx}{x - a} = \ln \lvert x - a \rvert , \qquad \int \frac{dx}{(x - a)^k} = -\frac{1}{(k - 1)(x - a)^{k-1}} \quad (k \ge 2) . $$
这里$\int f$不带上下限，表示$f$的一个原函数。对第二类，写出$S = x^2 + px + q = (x + p/2)^2 + d^2$，并把分子拆为$Bx + C = \tfrac B2 (2x + p) + (C - \tfrac{Bp}{2})$。因为$S' = 2x + p$，第一项是$\tfrac B2 S'/S^k$，由@sec:tech-table的规则2和规则3积分：当$k = 1$时为$\tfrac B2 \ln S$，当$k \ge 2$时为$\tfrac B2 S^{1-k}/(1 - k)$。对第二项，代换$u = (x + p/2)/d$给出
$$ \int \frac{dx}{S^k} = \frac{1}{d^{2k-1}} \int \frac{du}{(1 + u^2)^k} . $$
对于$k = 1$，这是$\frac1d \arctan \frac{x + p/2}{d}$。对于$k \ge 2$，分部积分使$k$降一阶（@exr:tech-quadratic-recursion）。

::: corollary cor:tech-rational-antiderivative (有理函数的原函数)
设$P/Q$为有理函数，其中$Q$如@thm:partial-fractions所述。在每个不含$Q$的零点的区间上，它有一个原函数，这个原函数是以下各项的和：一个有理函数；$\ln \lvert x - a \rvert$和$\ln(x^2 + px + q)$的倍数；$\arctan$与线性函数的倍数。
:::

::: example ex:tech-repeated-factor (重复因式)
分解 $\frac{1}{x(x + 1)^2} = \frac{A}{x} + \frac{B}{x + 1} + \frac{C}{(x + 1)^2}$。在 0 处用覆盖法得 $A = 1/(0 + 1)^2 = 1$。在 $-1$ 处，盖住 $(x + 1)^2$，得到 $C = 1/(-1) = -1$。对于 $B$，乘以 $x(x + 1)^2$ 后比较 $x^2$ 的系数：$0 = A + B$，所以 $B = -1$。在 $x = 1$ 处检验：$1 - \tfrac12 - \tfrac14 = \tfrac14 = \frac{1}{1 \cdot 4}$。所以
$$ \int_1^2 \frac{dx}{x (x + 1)^2} = \Big[ \ln x - \ln(x + 1) + \frac{1}{x + 1} \Big]_1^2 = \ln \tfrac43 - \tfrac16 \approx 0.1210 . $$
:::

::: example ex:tech-quadratic-factor (不可约二次因式)
二次多项式$x^2 + 2x + 5 = (x + 1)^2 + 4$没有实根。拆分分子：$x + 3 = \tfrac12 (2x + 2) + 2$。然后
$$ \int_0^1 \frac{x + 3}{x^2 + 2x + 5} \, dx = \tfrac12 \big[ \ln(x^2 + 2x + 5) \big]_0^1 + 2 \Big[ \tfrac12 \arctan \frac{x + 1}{2} \Big]_0^1 = \tfrac12 \ln \tfrac85 + \frac\pi4 - \arctan \tfrac12 \approx 0.5568 . $$
这里 $d = 2$，代换 $u = (x + 1)/2$ 给出因子 $\tfrac12$。值 $\arctan \tfrac12 \approx 0.4636$ 来自第16章。
:::

有些积分经代换后变为有理函数的积分。对于$\int_0^4 \frac{dx}{1 + \sqrt x}$，令$x = u^2$，其中$u \in [0, 2]$，由@thm:substitution得$dx = 2u \, du$。该积分变为
$$ \int_0^2 \frac{2u}{1 + u} \, du = \int_0^2 \Big( 2 - \frac{2}{1 + u} \Big) du = 4 - 2 \ln 3 \approx 1.8028 . $$

::: pitfall pit:tech-improper-fraction
定理需要$\deg P < \deg Q$。对$\frac{x^2}{x^2 - 1}$来说，尝试$\frac{A}{x - 1} + \frac{B}{x + 1}$会失败，因为当$x \to \infty$时，这个和趋于0，而$\frac{x^2}{x^2 - 1}$趋于1。先做除法：$\frac{x^2}{x^2 - 1} = 1 + \frac{1}{x^2 - 1} = 1 + \frac{1/2}{x - 1} - \frac{1/2}{x + 1}$。
:::

::: check chk:tech-partial-fractions
1. 将 $\frac{1}{x^2 - 4}$ 分解为部分分式。
2. 计算 $\int_3^5 \frac{dx}{x^2 - 4}$。
3. @thm:partial-fractions对$\frac{x}{(x^2 + 1)^2}$给出什么形式？它的原函数是什么？
:::
