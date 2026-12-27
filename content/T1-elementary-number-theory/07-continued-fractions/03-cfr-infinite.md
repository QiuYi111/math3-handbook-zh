---
title: 无限连分数
---

设$x$为无理数。由@prop:cfr-rational-finite，它的展开永不终止，因此对每个$n \geq 0$都有收敛分数$p_n/q_n$。由于$n \geq 1$时$a_n \geq 1$，递推式给出$q_n \geq q_{n-1} + q_{n-2}$，所以$q_n \geq F_{n+1}$是斐波那契数。分母至少呈指数增长。

## 收敛分数的误差

::: theorem thm:cfr-error (收敛分数的误差)
设$x$为无理数，其收敛分数为$p_n/q_n$。则对$n \geq 0$，
$$
x - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}, \qquad\text{so}\qquad \frac{1}{q_n (q_n + q_{n+1})} < \left| x - \frac{p_n}{q_n} \right| < \frac{1}{q_n q_{n+1}} \leq \frac{1}{q_n^2} .
$$
:::

::: proof
由@thm:cfr-recurrence与$t = x_{n+1}$，得$x = [a_0; \dots, a_n, x_{n+1}] = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$。所以
$$
x - \frac{p_n}{q_n} = \frac{p_{n-1} q_n - p_n q_{n-1}}{q_n (x_{n+1} q_n + q_{n-1})} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}
$$
由@prop:cfr-determinant可得。由于$a_{n+1} < x_{n+1} < a_{n+1} + 1$，数$x_{n+1} q_n + q_{n-1}$严格介于$q_{n+1}$与$q_{n+1} + q_n$之间。最后，$q_{n+1} \geq q_n$。
:::

所以$p_n/q_n \to x$，我们记作$x = [a_0; a_1, a_2, \dots]$。符号$(-1)^n$表明，收敛分数交替地位于$x$的下方和上方。@fig:cfr-convergents-line对$\sqrt 2$展示了这一点，@fig:cfr-error则展示了$\pi$的误差。

::: figure fig:cfr-convergents-line {fig=t1-cfr-convergents-line width=0.75}
$\sqrt 2 = [1; 2, 2, 2, \dots]$的收敛分数$1, \frac32, \frac75, \frac{17}{12}, \frac{41}{29}, \dots$相对于$n$的变化。偶数项位于$\sqrt 2$下方，奇数项位于上方，且差距迅速缩小。
:::

::: proposition prop:cfr-alternating (收敛分数上下交替)
对于无理数$x$，偶数收敛项递增，奇数收敛项递减，且
$$
\frac{p_0}{q_0} < \frac{p_2}{q_2} < \frac{p_4}{q_4} < \cdots < x < \cdots < \frac{p_5}{q_5} < \frac{p_3}{q_3} < \frac{p_1}{q_1} .
$$
:::

::: proof
由@prop:cfr-determinant，$p_n/q_n - p_{n-2}/q_{n-2} = (-1)^n a_n/(q_n q_{n-2})$，当$n$为偶数时为正，当$n$为奇数时为负。由@thm:cfr-error，$x - p_n/q_n$的符号与$(-1)^n$相同。
:::

::: figure fig:cfr-error {fig=t1-cfr-error width=0.95}
$n = 0, \dots, 12$的误差$|\pi - p_n/q_n|$（橙色）与界$1/q_n^2$（蓝色），采用对数刻度。在$n = 3$处，下一个部分商为$a_4 = 292$，所以$q_4 \approx 292\, q_3$，收敛分数$355/113$远优于$1/q_3^2$。
:::

反过来，任意整数序列$a_0$，$a_1, a_2, \dots \geq 1$都是恰好一个无理数的展开式。该序列的偶数项和奇数项收敛分数从两侧逼近同一个数$x$，而$x$的展开恰好还原出$a_n$[@hardy2008, 第10章]。因此，无限简单连分数与无理数一一对应。

## 黄金比

最简单的无限展开所有项都是$a_n = 1$。其值$\varphi = [1; 1, 1, \dots]$满足$\varphi = 1 + 1/\varphi$，所以$\varphi^2 = \varphi + 1$，且$\varphi = (1 + \sqrt 5)/2$，即黄金比。取$a_n = 1$时，递推式就是斐波那契递推式，所以$p_n = F_{n+2}$，$q_n = F_{n+1}$，收敛分数为$\frac11, \frac21, \frac32, \frac53, \frac85, \dots$。行列式恒等式变为卡西尼恒等式$F_{n+2} F_n - F_{n+1}^2 = (-1)^{n+1}$。对$1/\varphi = (\sqrt 5 - 1)/2 = [0; 1, 1, 1, \dots]$也一样成立，只是收敛分数上下颠倒。@fig:cfr-farey把它们放在所有分母较小的分数之中。

::: figure fig:cfr-farey {fig=t1-cfr-farey width=0.95}
$[0, 1]$中分母$q \leq 8$的所有分数，各自放在高度$q$处，以及$(\sqrt 5 - 1)/2$的收敛分数$\frac01, \frac11, \frac12, \frac23, \frac35, \frac58$连成的路径。从$\frac11$起，每个收敛分数都是在其高度及以上所有分数中，离直线最近的那个。
:::

同样，$\sqrt 2 + 1 = 2 + (\sqrt 2 - 1) = 2 + 1/(\sqrt 2 + 1)$，所以$\sqrt 2 + 1 = [2; 2, 2, \dots]$，$\sqrt 2 = [1; 2, 2, 2, \dots]$。$\sqrt 2$的收敛分数$p_n/q_n$满足$p_n^2 - 2 q_n^2 = (-1)^{n+1}$：$1 - 2 = -1$，$9 - 8 = 1$，$49 - 50 = -1$，以此类推。第8章从这里开始。

::: check chk:cfr-infinite
1. 求$\sqrt 2 - 1$与$1/\sqrt 2$的展开式。
2. 用@thm:cfr-error给出$|\sqrt 2 - 41/29|$的上界和下界。
3. $\sqrt 2$的收敛分数$1, \frac32, \frac75, \frac{17}{12}$中，哪些大于$\sqrt 2$？
:::
