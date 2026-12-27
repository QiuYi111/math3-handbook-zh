---
title: 幂级数与一个方程
---

## 级数的收敛性

::: lemma lem:padl-terms (趋于0的项)
级数 $a_0 + a_1 + a_2 + \cdots$ 在 $\mathbb{Q}_p$ 中收敛当且仅当 $a_n \to 0$。此时 $\bigl\lvert \sum a_n \bigr\rvert_p \leq \max_n \lvert a_n \rvert_p$。如果数 $b_{kj}$（其中 $k, j \geq 0$）满足 $\lvert b_{kj} \rvert_p \leq \varepsilon_{\max(k, j)}$，其中 $\varepsilon_n \to 0$，那么 $\sum_k\sum_j b_{kj} = \sum_j\sum_k b_{kj}$。
:::

::: proof
若级数收敛，则部分和的差 $a_n$ 趋于 $0$。反之，$\lvert a_m + \dots + a_n \rvert \leq \max(\lvert a_m \rvert, \dots, \lvert a_n \rvert)$，因此部分和是柯西序列。和的上界可同样推得。对于最后一条结论，两个双重和与有限和 $k, j < n$ 相差至多 $\max_{m \geq n}\varepsilon_m$，而它趋于 $0$。
:::

::: lean lem:padl-terms
:::

在实数范围内，调和级数表明这是错误的。因此，幂级数 $a_0 + a_1x + a_2x^2 + \cdots$ 若满足 $a_n \to 0$，就对每个 $x \in \mathbb{Z}_p$ 都收敛。它一致收敛，因而是 $\mathbb{Z}_p$ 上的连续函数。它最多能有多少个零点？次数为 $N$ 的多项式至多有 $N$ 个零点。对幂级数而言，最大的系数代替了次数。

::: theorem thm:padl-strassmann (斯特拉森) {lean="none: Mathlib does not have the theorem of Strassmann, whose proof needs Weierstrass preparation for power series"}
设 $f(x) = a_0 + a_1x + a_2x^2 + \cdots$，其中 $a_n \in \mathbb{Q}_p$、$a_n \to 0$，且并非所有 $a_n = 0$。设 $N$ 为满足 $\lvert a_N \rvert_p = \max_n \lvert a_n \rvert_p$ 的最后一个下标。则 $f(x)$ 在 $\mathbb{Z}_p$ 中至多有 $N$ 个零点。
:::

这是**斯特拉森定理**。最大值存在且 $N$ 有限，因为 $a_n \to 0$。证明对每个零点 $c$ 除以 $x - c$，如同对多项式一样。

::: proof
我们对 $N$ 进行归纳。若 $N = 0$，则对所有 $n \geq 1$ 和 $x \in \mathbb{Z}_p$ 都有 $\lvert a_0 \rvert > \lvert a_nx^n \rvert$。由 @eq:padl-isosceles 得 $\lvert f(x) \rvert = \lvert a_0 \rvert \neq 0$，因此没有零点。

设 $N \geq 1$，设 $c \in \mathbb{Z}_p$为零点。则
$$ f(x) = f(x) - f(c) = \sum_{n \geq 1} a_n(x^n - c^n) = (x - c)\sum_{n \geq 1}\sum_{j = 0}^{n - 1} a_nc^{n - 1 - j}x^j . $$
由@lem:padl-terms可知，我们可以先对$n$求和。因此$f(x) = (x - c)g(x)$，其中$g(x) = b_0 + b_1x + \cdots$和
$$ b_j = a_{j + 1} + a_{j + 2}c + a_{j + 3}c^2 + \cdots . $$ {#eq:padl-quotient}
因此 $\lvert b_j \rvert \leq \max_{n > j}\lvert a_n \rvert$，且 $b_j \to 0$。对于 $j = N - 1$，@eq:padl-quotient 的第一项大于其他各项，所以 $\lvert b_{N - 1} \rvert = \lvert a_N \rvert$。对于 $j \geq N$，有 $\lvert b_j \rvert < \lvert a_N \rvert$；对于 $j < N$，有 $\lvert b_j \rvert \leq \lvert a_N \rvert$。所以 $N - 1$ 是 $g(x)$ 的系数达到最大值的最后一个下标。由归纳法，$g(x)$ 至多有 $N - 1$ 个零点，且 $f(x)$ 的每个零点或是 $c$，或是 $g(x)$ 的零点。
:::

因此，在 $\mathbb{Z}_p$ 中有无穷多个零点的幂级数是 $0$。

::: pitfall pit:padl-last-index
“最后”这个词是必要的。对于$x - x^2$，$x$与$x^2$的系数绝对值相同$1$。因此$N = 2$，零点为$0$和$1$。
:::

## 方程 $x^2 + 7 = 2^n$

数字$1, 9, 25, 121$和$32761 = 181^2$是平方数，且它们各自都比某个$2$的幂小$7$。还有更多这样的例子吗？

::: theorem thm:padl-nagell (拉马努金与纳格尔) {lean="none: the proof uses the theorem of Strassmann, which Mathlib does not have"}
方程$x^2 + 7 = 2^n$恰好在 $n = 3, 4, 5, 7, 15$ 时有整数解 $x$ 和 $n$。这些解满足 $\lvert x \rvert = 1, 3, 5, 11, 181$。
:::

$\mathbb{Q}(\sqrt{-7})$中的算术把方程转化为一个数列问题。然后，$\mathbb{Q}_{11}$ 上的一个幂级数来计算解的个数。

::: proof
*第一部分：一个数列。* 我们需要 $2^n \geq 7$，所以 $n \geq 3$，而 $x$ 是奇数。设 $m = n - 2 \geq 1$ 和
$$ \alpha = \frac{1 + \sqrt{-7}}{2} , \quad \beta = \frac{1 - \sqrt{-7}}{2} , \quad \alpha + \beta = 1 , \quad \alpha\beta = 2 , \quad \alpha - \beta = \sqrt{-7} . $$ {#eq:padl-alpha}
设 $z = (x + \sqrt{-7})/2$，其共轭为 $z'$。它们是 $\mathbb{Q}(\sqrt{-7})$ 的整数，满足 $zz' = 2^m = \alpha^m\beta^m$ 和 $z - z' = \alpha - \beta$。若一个素理想整除 $z$ 和 $z'$，则它包含 $\sqrt{-7}$ 和 $2^m$，它们的范数 $7$ 和 $2^{2m}$ 互素。因此 $z$ 与 $z'$ 互素。数 $\alpha$ 和 $\beta$ 的范数为 $2$，且因为 $\alpha + \beta = 1$ 而互素。所以理想 $(z)$ 等于 $(\alpha)^m$ 或 $(\beta)^m$。单位是 $\pm1$（@sec:qfld-norm-euclidean），以及 $z = \pm\alpha^m$ 或 $z = \pm\beta^m$。于是 $z' = \pm\beta^m$ 或 $\pm\alpha^m$。在所有情形下都有 $\alpha^m - \beta^m = \pm(\alpha - \beta)$。所以
$$ u_m = \pm1 , \qquad \text{where } u_m = \frac{\alpha^m - \beta^m}{\alpha - \beta} . $$ {#eq:padl-um}
数 $u_m$ 满足 $u_0 = 0$、$u_1 = 1$ 和 $u_{m + 2} = u_{m + 1} - 2u_m$，因为 $\alpha$ 和 $\beta$ 是 $x^2 - x + 2$ 的根。数列从
$$ 0, 1, 1, -1, -3, -1, 5, 7, -3, -17, -11, 23, 45, -1, -91, \dots . $$ {#eq:padl-u-list}
我们看到，当 $m = 1, 2, 3, 5, 13$ 时 $\pm1$，即 $n = 3, 4, 5, 7, 15$。我们证明不存在其他情况。

*第二部分：模 $11$ 的余数。* 多项式 $x^2 - x + 2$ 模 $11$ 的根为 $7$ 和 $5$，且它们互不相同。由 @thm:padl-hensel 知，它在 $\mathbb{Z}_{11}$ 中有两个根。我们仍称它们为 $\alpha$ 和 $\beta$，且 $\alpha \equiv 7$、$\beta \equiv 5 \pmod{11}$。关于 $u_m$ 的公式对它们也成立。由费马小定理，$\alpha^{10} = 1 + A$ 和 $\beta^{10} = 1 + B$，其中 $A$ 和 $B$ 能被 $11$ 整除。所以 $u_m$ 模 $11$ 只依赖于 $m$ 模 $10$。当 $m = 0, \dots, 9$ 时，它的值为 $0, 1, 1, -1, -3, -1, 5, 7, -3, 5$。因此 $u_m = 1$ 要求 $m \equiv 1, 2 \pmod{10}$，而 $u_m = -1$ 要求 $m \equiv 3, 5 \pmod{10}$。

*第三部分：一个幂级数。* 设 $r \in \{1, 2, 3, 5\}$，从而 $u_r = \pm1$。对 $m = r + 10s$，方程 $u_m = u_r$ 化为 $f(s) = 0$，其中
$$ f(s) = \alpha^r(1 + A)^s - \beta^r(1 + B)^s - (\alpha^r - \beta^r) = \sum_{k \geq 1} \binom sk\bigl(\alpha^rA^k - \beta^rB^k\bigr) . $$ {#eq:padl-fs}
这里 $\binom sk = s(s - 1)\cdots(s - k + 1)/k!$ 是关于 $s$ 的多项式。由 T1 的 @thm:cheb-legendre-formula，$v_{11}(k!) \leq (k - 1)/10$ 对 $k \geq 1$ 成立。因此 @eq:padl-fs 中第 $k$ 项的所有系数都能被 $11^{k - \lfloor (k - 1)/10 \rfloor}$ 整除。由 @lem:padl-terms，我们可以按 $s$ 的幂对和重新排序。于是 $f(s) = c_1s + c_2s^2 + \cdots$ 是一个幂级数，且 $c_n \to 0$。含 $k \geq 2$ 的项能被 $11^2$ 整除，含 $k \geq 3$ 的项能被 $11^3$ 整除。记 $A = 11a$ 和 $B = 11b$，得到
$$ c_1 \equiv 11(\alpha^ra - \beta^rb) \pmod{11^2} , \qquad c_2 \equiv \tfrac{11^2}{2}(\alpha^ra^2 - \beta^rb^2) \pmod{11^3} . $$ {#eq:padl-c}

*第四部分：这些数。* 模 $121$ 的根是 $\alpha \equiv 106$ 和 $\beta \equiv 16$。由此得 $\alpha^{10} \equiv 78$ 和 $\beta^{10} \equiv 100$，所以 $a \equiv 7$ 和 $b \equiv 9 \pmod{11}$。对于 $r = 1, 2, 3, 5$，数 $\alpha^ra - \beta^rb \equiv 7 \cdot 7^r - 9 \cdot 5^r$ 模 $11$ 等于 $4, 8, 0, 6$。

对于 $r = 1, 2, 5$，系数 $c_1$ 不能被 $11^2$ 整除，而其后所有系数都能被整除。所以 @thm:padl-strassmann 中 $N = 1$，且 $s = 0$ 是唯一的零点。对于 $r = 3$，有 $c_1 \equiv 0 \pmod{11^2}$，且 $\alpha^3a^2 - \beta^3b^2 \equiv 2 \cdot 5 - 4 \cdot 4 \equiv 5 \not\equiv 0 \pmod{11}$。所以 $c_2$ 不能被 $11^3$ 整除，而其后所有系数都能被整除。因此 $N = 2$，且 $f(s)$ 至多有两个零点。它们是 $s = 0$ 和 $s = 1$，对应 $m = 3$ 和 $m = 13$。
:::

像 $u_m$ 这样的数列，在每个剩余类上都是某个 $\mathbb{Q}_p$ 上的幂级数，斯特拉森定理限制了它的零点。@exr:padl-skolem 把这一点推广到所有线性递推。

::: check chk:padl-series
1. 级数$\sum n!$在$\mathbb{Q}_p$中收敛吗？它在$\mathbb{R}$中收敛吗？
2. @thm:padl-strassmann 对 $f(x) = 3 + x + 3x^2 + 9x^3 + 27x^4 + \cdots$ 允许 $\mathbb{Z}_3$ 中有多少个零点？有零点吗？
3. 用 @eq:padl-u-list 从 $z = \pm\alpha^{13}$ 或 $\pm\beta^{13}$ 求出 $n = 15$ 时的 $x$。提示：$z + z' = x$。
:::
