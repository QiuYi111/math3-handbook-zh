---
title: Berlekamp–Welch 算法
---

本节中码为$\operatorname{RS}_q[n, k]$，点为$\alpha_1, \dots, \alpha_n$，字母从1到$n$编号。发送的词为$c_i = f(\alpha_i)$，其中$\deg f < k$；接收到的词为$y$。

假设多项式$E \ne 0$在所有错误点处为零。那么对所有$i$有$y_i E(\alpha_i) = f(\alpha_i) E(\alpha_i)$：在正确点处$y_i = f(\alpha_i)$，在错误点处两边都为0。乘积$fE$是关于未知系数的二次式。我们给它取新名$N$，并忘记它是乘积。于是这些方程是线性的。

**Berlekamp–Welch 算法**求解这些方程。它寻找$\mathbb{F}_q$上的多项式$E$和$N$，满足
$$ N(\alpha_i) = y_i E(\alpha_i) \quad (1 \le i \le n), \qquad E \text{ monic of degree } t, \quad \deg N < t + k . $$ {#eq:bwd-welch}
这些是$n$个线性方程，未知数为$N$的$t + k$个系数和$E$的$t$个低次项系数。由于$2t + k \le n$，方程的个数不少于未知数的个数。

::: proposition prop:bwd-welch-solvable (有一个解)
若$w \le t$，则方程组@eq:bwd-welch有解。
:::

::: proof
设$I$为$w$个错误位置的集合。取$E = x^{t-w} \prod_{i \in I} (x - \alpha_i)$和$N = fE$。则$E$是次数为$t$的首一多项式，且$\deg N < k + t$。如上所述，各方程成立。
:::

::: lean prop:bwd-welch-solvable
:::

::: theorem thm:bwd-welch (Berlekamp 与 Welch)
设$1 \le k \le n$和$t = \lfloor (n - k)/2 \rfloor$。设$\deg f < k$，并假设在至多$t$个下标$i$处有$y_i \ne f(\alpha_i)$。则方程组@eq:bwd-welch的每个解$(E, N)$都满足$N = fE$。所以$f = N/E$。
:::

::: proof
设$P = N - fE$。它的次数小于$t + k$。在每个正确点处（共$n - w$个），有$P(\alpha_i) = y_i E(\alpha_i) - f(\alpha_i) E(\alpha_i) = 0$。因为$2t \le n - k$，我们有$n - w \ge n - t \ge t + k$。所以$P$的根多于其次数所允许的个数，因此由@thm:pring-roots得$P = 0$。
:::

::: lean thm:bwd-welch
:::

::: proposition prop:bwd-welch-locator (E 的零点)
设$w \le t$，并设$I$为错误位置的集合。方程组@eq:bwd-welch的解是满足如下条件的对$(E, fE)$：
$$ E = E_1 \prod_{i \in I} (x - \alpha_i) , \qquad E_1 \text{ monic of degree } t - w . $$
所以$E$在每一个错误点上都为零，共有$q^{t-w}$个解。
:::

::: proof
设$(E, N)$为一个解。在错误点$y_i E(\alpha_i) = N(\alpha_i) = f(\alpha_i) E(\alpha_i)$处有$y_i \ne f(\alpha_i)$，因此$E(\alpha_i) = 0$。所以$E$能被乘积（@thm:pring-roots）整除，商为首一多项式，次数为$t - w$。反之，每一个这样的$E$都能给出一个解，如同证明@prop:bwd-welch-solvable所示。
:::

::: lean prop:bwd-welch-locator
:::

对于$w = t$，解是唯一的，且$E$的零点就是错误点（@fig:bwd-welch）。对于$w < t$，因子$E_1$是任意的，因此$E$的零点并不能证明有错。

::: figure fig:bwd-welch {fig=d5-bwd-welch width=0.95}
@fig:bwd-opening的词，其中$f = x^2 + 5x + 3$。多项式$E = (x - 1)(x - 4)(x - 6)$在错误点（阴影）处为0。在这些点处$f$和$y$不同，但乘积$yE$和$fE$处处相等。
:::

::: algorithm alg:bwd-welch (Berlekamp 与 Welch)
1. 输入：互不相同的点$\alpha_1, \dots, \alpha_n$、维数$k \ge 1$和词$y$
2. $t \leftarrow \lfloor (n - k)/2 \rfloor$
3. 用高斯消元法求解@eq:bwd-welch；若无解，报告失败
4. 将$N$除以$E$；若余数不是0或$\deg(N/E) \ge k$，则报错
5. $c \leftarrow$ 的值为 $N/E$；若 $d(y, c) > t$，则报告失败
6. $N/E$ 和 $c$
:::

::: lean alg:bwd-welch
:::

步骤3、4和5中的检验在$w > t$时很重要。此时系统可能无解，$E$可能不能整除$N$，或$N/E$可能属于另一个码字。通过这些检验，该算法是一个有限距离译码器：如果某个码字到$y$的距离不超过$t$，则该定理适用于它。任何该方程组的解均可接受。

高斯消元法解$n$个方程需$O(n^3)$次运算，在$\mathbb{F}_q$中进行。该方法适用于任意点，且无需循环结构。

::: example ex:bwd-welch (七元素域上的两个错误)
取 $\operatorname{RS}_7[6, 2]$与点 $1, 3, 2, 6, 4, 5$。它们是幂 $3^0, \dots, 3^5$，以及 $t = 2$。消息 $f = x + 2$的码字是 $(3, 5, 4, 1, 6, 0)$。我们收到 $y = (3, 6, 4, 1, 2, 0)$。写出 $E = x^2 + E_1 x + E_0$和 $N = N_3 x^3 + N_2 x^2 + N_1 x + N_0$。点 1 给出方程 $N_0 + N_1 + N_2 + N_3 = 3(E_0 + E_1 + 1)$。六个方程的解是 $E = x^2 + 5$和 $N = x^3 + 2x^2 + 5x + 3$。这里 $E = (x - 3)(x - 4)$，所以第二和第五个字母错误。除法得到 $N = (x + 2)E$。
:::

::: check chk:bwd-welch
1. 在@ex:bwd-welch中，若$y$本身就是码字，则该系统的解有多少个？
2. $E$和$N$是什么？对于$t = 0$而言？
3. @thm:bwd-welch的证明中为何需要点互不相同？
:::
