---
title: 练习
---

::: exercise exr:cfr-expand-rationals {level=1}
将$355/113$、$89/55$和$-17/5$展开为连分数，并列出每一者的收敛项。
:::

::: exercise exr:cfr-sqrt-small {level=1}
展开 $\sqrt 3$ 和 $\sqrt 7$，使用 @prop:cfr-sqrt-algorithm 的递推关系。列出它们的连分数近似值 $p/q$，并用 $q < 50$ 计算每一项的 $p^2 - d q^2$。
:::

::: exercise exr:cfr-linear {level=1}
利用$43/19$的连分数近似值求解$43x - 19y = 5$的所有整数解。然后求解$89x + 55y = 1$的所有整数解。
:::

::: exercise exr:cfr-value {level=2}
求$[1; \overline{2, 3}]$的值，形式为$(P + \sqrt d)/Q$。
:::

::: exercise exr:cfr-constant {level=2}
设$a \geq 1$为一个整数。证明$[a; a, a, \dots] = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$。哪些$a$的值使得$\varphi$和$1 + \sqrt 2$成立？
:::

::: exercise exr:cfr-sqrt-families {level=2}
设$a \geq 1$为一个整数。证明$\sqrt{a^2 + 1} = [a; \overline{2a}]$和$\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$。找出与$\sqrt{a^2 - 1}$相似的公式，其中包含$a \geq 2$。
:::

::: exercise exr:cfr-between {level=2}
设$p_n/q_n$和$p_{n+1}/q_{n+1}$是$x$的相邻收敛项，且$p/q$与$q \geq 1$严格位于它们之间。证明$q > q_{n+1}$。其中分母最小的分数是哪一个？
:::

::: exercise exr:cfr-reverse {level=2}
设 $a_0 \geq 1$。证明 $p_n/p_{n-1} = [a_n; a_{n-1}, \dots, a_0]$ 对于 $n \geq 0$ 和 $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1]$ 对于 $n \geq 1$。用 $n = 3$ 验证 $67/29$。
:::

::: exercise exr:cfr-periods {level=2 compute=true}
使用`Sqrt`计算每个非平方数$d \leq 10^5$的周期长度$\sqrt d$。其中有多少个周期长度是奇数？哪个$d$的周期最长？
:::

::: exercise exr:cfr-best-converse {level=3}
设$x$为无理数。证明$x$的每一个最佳逼近都是$x$的收敛。$p_0/q_0$是否总是最佳逼近？
:::

::: exercise exr:cfr-two-consecutive {level=3}
设$x$为无理数。证明两个相邻的收敛项$p_n/q_n$和$p_{n+1}/q_{n+1}$中，至少有一个满足$|x - p/q| < 1/(2q^2)$。利用$x$位于它们之间。
:::

::: exercise exr:cfr-gauss-measure {level=3}
设$x$是落在$(0, 1)$内的一个随机数，满足$P(x \leq t) = \log_2(1 + t)$对于$0 \leq t \leq 1$。证明$1/x - \lfloor 1/x \rfloor$具有相同的分布。然后证明$P(\lfloor 1/x \rfloor = k) = \log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$。说明这符合@prop:cfr-gauss-kuzmin。
:::

::: exercise exr:cfr-hurwitz-proof {level=4 source=hurwitz1891}
证明@prop:cfr-hurwitz的第一个断言：$x$的三个相邻渐近分数中，至少有一个满足$|x - p/q| < 1/(\sqrt 5\, q^2)$。假设$p_n/q_n$和$p_{n+1}/q_{n+1}$都不满足。证明$\lambda = q_{n+1}/q_n$满足$\lambda + 1/\lambda \leq \sqrt 5$，从而$\lambda < \varphi$。然后证明$p_{n+2}/q_{n+2}$也不可能不满足。Hurwitz 本人的证明使用了 Farey 分数。
:::

::: exercise exr:cfr-galois {level=4 source=galois1829}
分四步证明@prop:cfr-galois。第一步，若$x$是既约的，则$x_1$也是既约的。第二步，若$x$是既约的，则$a_0 = \lfloor -1/x_1' \rfloor$，所以$x_1$固定$x$。第三步，把它与@thm:cfr-lagrange-periodic结合。第四步，对$x = [\overline{a_0; \dots, a_{k-1}}]$，证明$x'$是$q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$在$(-1, 0)$中的一个根，并把倒序周期对应的矩阵乘积转置@sec:cfr-convergents。
:::

::: exercise exr:cfr-niven {level=4 source=niven1947}
兰兰证明$\pi$是无理数。假设$\pi = a/b$，其中$a$和$b$为正整数。令$f(x) = x^n (a - bx)^n/n!$和$F = f - f'' + f^{(4)} - \cdots + (-1)^n f^{(2n)}$。证明$f$及其所有导数在0和$\pi$处都取整数值。证明$\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$。然后说明，当$n$充分大时，该积分严格位于0和1之间。
:::
