---
title: 例外情况
---

哪些数会使这些定理失效？二次无理数是指满足$A x^2 + B x + C = 0$的无理数$x$，其中$A \ne 0$、$B$和$C$都是整数。由@exr:gkm-quadratic可知，这些数恰好是从某一位开始循环的数。因此，它们的数字有界，所有大于该界的数字出现的频率都是$0$。所以，没有二次无理数的频率满足@cor:gkm-frequencies。

::: example ex:gkm-e (数 e)
$e - 2$的数字是$1, 2, 1, \ 1, 4, 1, \ 1, 6, 1, \dots$ [@euler1744]。前$3N$位数字的乘积是$2 \cdot 4 \cdots 2N = 2^N N!$。由$N! \ge (N/3)^N$可知，它们的几何平均值至少为$(\frac{2N}{3})^{1/3}$，且趋近于$\infty$。对于$10$、$100$和$1000$位数字，其值分别为$1.473$、$2.943$和$6.270$。我们有$q_n \ge a_1 a_2 \cdots a_n$由@eq:gkm-recurrence得出。因此$\frac1n \log q_n \to \infty$也成立。接着由$\frac1n \log m(I_n) \to -\infty$和@eq:gkm-length可得，证明@thm:gkm-lochs中的上界给出$\frac{d_n}{n} \to 0$。因此$e$是第6.5节所有定理的例外。
:::

::: definition def:gkm-badly-approximable (难以逼近的数)
无理数$x$如果存在一个$c > 0$，使得$\lvert x - \frac pq \rvert \ge \frac{c}{q^2}$对所有分数$\frac pq$都成立，就称为**难以逼近的数**。
:::

::: proposition prop:gkm-badly-approximable (有界数字)
一个无理数是难以逼近的数，当且仅当它的数字有界。难以逼近的数构成的集合的测度为$0$。
:::

::: proof
我们可以取$x \in X$。设$\lvert x - \frac pq \rvert \ge \frac{c}{q^2}$对所有分数成立。由@eq:gkm-error可得$\frac{1}{a_{n+1} q_n^2} > \frac{c}{q_n^2}$，所以对每个$n \ge 0$都有$a_{n+1} < \frac1c$。反过来，设$a_n \le M$对所有$n \ge 1$成立。由@eq:gkm-error可知，每个渐近分数都有$\lvert x - \frac{p_n}{q_n} \rvert \ge \frac{1}{(M + 2) q_n^2}$。分数$\frac pq$若已约分且不是渐近分数，则由@lem:gkm-legendre可知$\lvert x - \frac pq \rvert \ge \frac{1}{2q^2}$。所以$c = \frac{1}{M + 2}$可取。

由 @thm:gkm-borel-bernstein 与 $b_n = M + 1$ 几乎每个 $x$ 都有一个数字大于 $M$。因此，各位数字不超过 $M$ 的数构成一个零集。对 $M$ 取并集。
:::

因此，所有二次无理数都是难以逼近的，而$e$不是。这个零测集不可数：每一组取值于$1$和$2$的数字序列都给出集合中的一个数。

对大多数著名数，什么都还没有被证明。还不知道$\pi$的数字是否有界；对于每一个次数大于$2$的实代数数，这个问题也都尚未解决（见综述[@shallit1992]）。$\sqrt[3]{2}$的前$9782$位数字看起来像随机数的数字（@exr:gkm-cube-root）。但计算只能给出有限位数字，而改变任何有限位数字都不会影响本章的所有极限。所以，没有任何计算能证明或否定一个数服从这一规律。

::: check chk:gkm-exceptions
1. $\frac1n \log q_n$在$x = [0; 1, 1, 1, \dots]$处的极限是什么？
2. $\sqrt 3$、$e$和$\frac{1 + \sqrt 5}{2}$中哪些是难以逼近的数？
3. 找出一个数字无界的数，使得数字$1$出现的频率为$1$。
:::
