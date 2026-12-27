---
title: 答案与解法
---

## 自测

::: answer chk:padl-opening
1. $(4 + 7t)^2 - 2 \equiv 14 + 56t = 7(2 + 8t) \pmod{49}$，所以$t \equiv 5 \pmod 7$，且$x = 39$。下一步$39^2 - 2 = 1519 = 49 \cdot 31$，由$31 + 78t \equiv 0 \pmod 7$得到$t = 4$和$x = 39 + 4 \cdot 49 = 235$。这正是$49 - 10$和$343 - 108$。
2. 模$5$的平方是$0$、$1$和$4$。所以第一个同余式$x^2 \equiv 2 \pmod 5$已经没有解。
3. 部分和是$\frac{3^n - 1}{2}$。它与$-\frac12$相差$\frac{3^n}{2}$，所以和为$-\frac12$。
:::

::: answer chk:padl-absolute-values
1. $\lvert x \rvert_2 = \frac12$、$\lvert x \rvert_3 = \frac19$、$\lvert x \rvert_5 = 25$、$\lvert x \rvert_\infty = \frac{18}{25}$以及所有其他的项都是$1$。积是$\frac{1}{18} \cdot 25 \cdot \frac{18}{25} = 1$。
2. 幂$\lvert x \rvert_\infty^s$满足$\lvert 6 \rvert > 1$。所以绝对值是$\lvert x \rvert_p^s$，其中素数$p$整除$6$。$p = 2$取$s = 1$与$p = 3$取$3^{-s} = \frac12$都可能，所以位点不能确定。
3. 有限域的每个非零元素$x$都满足$x^m = 1$，对某个$m \geq 1$成立。所以$\lvert x \rvert^m = 1$，从而$\lvert x \rvert = 1$。
:::

::: answer chk:padl-field
1. $-\frac12 = \frac{1}{1 - 3} = 1 + 3 + 9 + \cdots$，所以各位数字都是$1$。加上$1$，得到$\frac12$，数字为$2, 1, 1, 1, \dots$。
2. $v_5\bigl(\frac{10}{3}\bigr) = 1$，$v_5\bigl(\frac{3}{10}\bigr) = -1$，$v_5\bigl(\frac79\bigr) = 0$。所以$\frac{10}{3}$在$\mathbb{Z}_5$中但不是单位，$\frac{3}{10}$不在$\mathbb{Z}_5$中，而$\frac79$是单位。
3. 球是$\{x : \lvert x - a \rvert_p \leq p^{-k}\}$，所以它是闭的。它也是$\{x : \lvert x - a \rvert_p < p^{-k + 1}\}$，因为值是$p$的幂。所以它是开的。它是$p$个球$a + jp^k + p^{k + 1}\mathbb{Z}_p$与$0 \leq j < p$的并集。
:::

::: answer chk:padl-hensel
1. 仅适用于$11$。我们使用@prop:padl-squares。数$5$不是模$3$或模$7$的平方数。在$\mathbb{Q}_5$中，它的赋值是奇数。模$11$时有$4^2 = 16 \equiv 5$。
2. $\lvert f(1) \rvert_2 = \frac{1}{16}$ 和 $\lvert f'(1) \rvert_2 = \lvert 2 \rvert_2 = \frac12$，所以 $t = \frac14$。在 $1$ 附近距离小于 $\frac12$ 的位置恰好有一个根。它到 $1$ 的距离是 $\frac{1}{16} : \frac12 = \frac18$，因此它是 $9$ 模 $16$。
3. 设 $u \equiv 1 + 9t \pmod{27}$ 和 $a = 1 + 3t$。则 $a^3 = 1 + 9t + 27t^2 + 27t^3 \equiv u \pmod{27}$。对于 $f(x) = x^3 - u$，有 $\lvert f(a) \rvert_3 \leq \frac{1}{27}$ 和 $\lvert f'(a) \rvert_3^2 = \lvert 3a^2 \rvert_3^2 = \frac19$。所以 @thm:padl-hensel 给出一个根。单位 $\pm(1 + 3t)$ 的立方是 $\pm1$ 模 $9$，因此 $4$ 不是立方数。
:::

::: answer chk:padl-series
1. 由T1的@thm:cheb-legendre-formula可知，估值$v_p(n!)$趋近于$\infty$。所以$n! \to 0$在$\mathbb{Q}_p$中成立，级数收敛。在$\mathbb{R}$中发散，因为各项至少为$1$。
2. 系数的绝对值是 $\frac13, 1, \frac13, \frac19, \dots$。因此 $N = 1$，且至多有一个零点。存在一个零点：方程 $f(x) = 0$ 是 $x = g(x)$，其 $g(x) = -(3 + 3x^2 + 9x^3 + \cdots)$。函数 $g$ 将 $\mathbb{Z}_3$ 映射到自身，且 $\lvert g(x) - g(y) \rvert_3 \leq \frac13\lvert x - y \rvert_3$。所以序列 $0, g(0), g(g(0)), \dots$ 是柯西序列，其极限是一个零点。
3. 我们有$x = z + z' = \pm(\alpha^{13} + \beta^{13})$。由$\alpha\beta = 2$可得$\alpha^m + \beta^m = u_{m + 1} - 2u_{m - 1}$，因为$(\alpha - \beta)(\alpha^m + \beta^m) = \alpha^{m + 1} - \beta^{m + 1} - \alpha\beta(\alpha^{m - 1} - \beta^{m - 1})$。当$m = 13$时，这等于$-91 - 2 \cdot 45 = -181$。所以$x = \pm181$。
:::

::: answer chk:padl-local-global
1. 素数$2$整除$6$和$10$。将$z$替换为$2z$，得到$3x^2 + 5y^2 - 30z^2 = 0$。素数$3$整除$3$和$30$，将$3y$替换为$y$，得到$x^2 + 15y^2 - 10z^2 = 0$。素数$5$整除$15$和$10$，将$5x$替换为$x$，得到$5x^2 + 3y^2 - 2z^2 = 0$。系数$5, 3, -2$是无平方因子且两两互素的。该方程有解$(1, 1, 2)$，所以第一个方程也有非零解。
2. 在$2$和在$3$。对于$p = 3$，数$-ab = -1$不是模$3$的平方。对于$p = 2$，设$(x, y, z)$是$\mathbb{Z}_2$中的一个解，其中包含一个单位。如果$z$是单位，则$3z^2 \equiv 3 \pmod 4$，但两个平方之和模$4$等于$0$、$1$或$2$。如果$z$是偶数，则$x^2 + y^2 \equiv 0 \pmod 4$，因此$x$和$y$都是偶数，矛盾。在$\mathbb{R}$以及所有其他素数中，存在非零解。
:::

::: answer chk:padl-places
1. 我们有 $\operatorname{N}(x) = 5$。所以 $(x)$是范数为 $5$的素元 $\mathfrak{p}$，且 $\lvert x \rvert_{\mathfrak{p}} = \frac15$。唯一的无穷点是复数型，给出 $\lvert 2 + i \rvert^2 = 5$。其他所有值都是 $1$，其乘积为 $1$。
2. 在$\mathbb{Q}_2$上有1个，因为$-1 \not\equiv 1 \pmod 8$。在$\mathbb{Q}_3$上有1个，因为$-1$模$3$不是平方数。在$\mathbb{Q}_5$上有2个，因为$-1 \equiv 2^2 \pmod 5$。这些是$\mathbb{Q}(i)$在$2$、$3$和$5$上方的素数个数。
3. 在$\mathbb{Q}_3$中存在$a$与$a^2 = -2$，因为$-2 \equiv 1 \pmod 3$。所以$x^4 + 1 = (x^2 - 1)^2 - a^2x^2 = (x^2 + ax - 1)(x^2 - ax - 1)$。两个因式都有判别式$a^2 + 4 = 2$，它在$\mathbb{Q}_3$中不是平方数。所以有两个次数为$2$的因式。由@prop:padl-roots-of-unity可知，域$\mathbb{Q}_{17}$包含$x^{16} = 1$的所有根，所以$x^4 + 1$有四个次数为$1$的因式。
:::

## 练习题

::: solution exr:padl-digits
由于 $2 \cdot 1 \equiv 7 \pmod 5$，第一位是 $1$，且 $(\frac72 - 1)/5 = \frac12$。然后 $\frac12 \equiv 3$，且 $(\frac12 - 3)/5 = -\frac12$。然后 $-\frac12 \equiv 2$，且 $(-\frac12 - 2)/5 = -\frac12$。所以各位数字是 $1, 3, 2, 2, 2, \dots$。检验：$1 + 3 \cdot 5 + 2 \cdot \frac{25}{1 - 5} = 16 - \frac{25}{2} = \frac72$。
:::

::: solution exr:padl-sizes
$50 = 2 \cdot 5^2$，所以 $\lvert 50 \rvert_5 = \frac{1}{25}$ 和 $\bigl\lvert \frac{3}{50} \bigr\rvert_5 = 25$。
:::

::: solution exr:padl-squares-seven
模$7$的非零平方是$1, 2, 4$。由@prop:padl-squares知，在$\mathbb{Q}_7$中只有$2$是平方数。
:::

::: solution exr:padl-geometric
部分和是$\frac{1 - 7^n}{1 - 7}$，且$7^n \to 0$。因此总和是$-\frac16$。由@thm:padl-expansion可知，它的每一位数字都是$1$。
:::

::: solution exr:padl-seventeen
由于$17 \equiv 1 \pmod 8$，存在单位$x_0 \in \mathbb{Z}_2$满足$x_0^2 = 17$。设$x$是整数，满足$x^2 \equiv 17 \pmod{2^k}$。则$x$是奇数，且$2^k$整除$(x - x_0)(x + x_0)$。两个因子都是偶数，它们的差$2x_0$不能被$4$整除。因此恰好一个因子能被$4$整除，另一个因子的赋值为$1$，而第一个因子能被$2^{k - 1}$整除。这意味着$x \equiv \pm x_0 \pmod{2^{k - 1}}$。反过来，这些$x$都是解。模$2^{k - 1}$的两个类不同，因为当$k \geq 3$时，$2^{k - 1}$不整除$2x_0$。每个类包含两个模$2^k$的类。因此共有四个解。
:::

::: solution exr:padl-factorials
我们有 $n \cdot n! = (n + 1)! - n!$。所以前 $n = m$ 项的部分和是 $(m + 1)! - 1$。由于 $m! \to 0$ 在 $\mathbb{Q}_p$ 中，极限是 $-1$。
:::

::: solution exr:padl-product
设$x = \pm\prod_p p^{k_p}$为因式分解，其中仅有有限个$k_p$不是$0$。则$\lvert x \rvert_p = p^{-k_p}$，当$k_p = 0$成立时为$1$，且为$\lvert x \rvert_\infty = \prod_p p^{k_p}$。它们的乘积为$1$。
:::

::: solution exr:padl-squares
设 $x = y^2$，其中包含 $y = p^mw$ 和一个单位 $w$。则 $k = 2m$ 为偶数且 $u = w^2$。对于奇数 $p$，$u$ 是模 $p$ 的平方。对于 $p = 2$，我们写出 $w = 1 + 2t$，且 $w^2 = 1 + 4t(t + 1) \equiv 1 \pmod 8$，因为 $t(t + 1)$ 为偶数。

反过来，设 $k = 2m$。只需证明 $u$是平方数，因为此时 $x = (p^m)^2u$也是平方数。设 $f(x) = x^2 - u$。当 $p$为奇数时，设 $a^2 \equiv u \pmod p$。则 $f'(a) = 2a$是一个单位，且 @thm:padl-hensel给出一个根。当 $p = 2$和 $u \equiv 1 \pmod 8$时，取 $a = 1$。则 $\lvert f(1) \rvert_2 \leq \frac18 < \frac14 = \lvert f'(1) \rvert_2^2$，同样存在一个根。

类的个数：$x$模平方的类由$k$模$2$和$u$的类决定。对于奇素数$p$，单位有$2$个类，因为模$p$的非零剩余中有一半是平方数。当$p = 2$时，两个单位的商模$8$等于$1$，当且仅当它们模$8$相同，所以有$4$个类，即$1, 3, 5, 7$的类。由此得到$4$和$8$个类。
:::

::: solution exr:padl-circle
设$x^2 + y^2 = 3$，并选取$m \geq 0$，使得$x' = 3^mx$和$y' = 3^my$属于$\mathbb{Z}_3$，且$m$尽可能小。则$x'^2 + y'^2 = 3^{2m + 1}$能被$3$整除。模$3$的平方数是$0$和$1$，因此$x'$和$y'$都能被$3$整除。如果$m \geq 1$，那么$m$就不是最小的。如果$m = 0$，那么$9$整除$x^2 + y^2 = 3$，矛盾。
:::

::: solution exr:padl-not-isomorphic
由中国剩余定理，存在整数$r$，它不能被$p$整除，且满足$pr \equiv 1 \pmod q$；当$q = 2$时满足$pr \equiv 1 \pmod 8$。令$n = pr$。由@prop:padl-squares知，$n$是$\mathbb{Q}_q$中的平方数。而它在$\mathbb{Q}_p$中不是平方数，因为$v_p(n) = 1$。域的同构将$1$映到$1$，从而将$n$映到$n$，并把平方数映到平方数。所以不存在这样的同构。
:::

::: solution exr:padl-periodic
设$x$的数字从第$k$位起是周期性的，周期为$m$。设$s$是前$k$位组成的整数，$t$是一个周期所对应的整数。则
$$ x = s + p^kt(1 + p^m + p^{2m} + \cdots) = s + \frac{p^kt}{1 - p^m} , $$
一个有理数。

反过来，设$x = \frac ab$，其中$a$、$b > 0$和$p \nmid b$是整数。设$x_0 = x$和$x_{i + 1} = (x_i - a_i)/p$，其中$a_i$是满足$a_i \equiv x_i \pmod p$的数字。则$a_0, a_1, \dots$是$x$的各位数字。由归纳法可知$bx_i$是整数：$bx_i - ba_i$是整数，它在$\mathbb{Z}_p$中被$p$整除，因此在$\mathbb{Z}$中被$p$整除。设$M = \max(\lvert a \rvert, b)$，取通常的绝对值。若$\lvert bx_i \rvert \leq M$，则$\lvert bx_{i + 1} \rvert \leq (M + (p - 1)b)/p \leq M$。所以整数$bx_i$只取有限多个值，存在$i < j$使$x_i = x_j$。每个$x_i$决定下一个数和数字$a_i$。因此，从第$i$位起，各位数字是周期性的。
:::

::: solution exr:padl-equivalent
假设第3部分成立，且设 $x \in F$。若 $\lvert x \rvert_1 > 1$，则 $\lvert 1/x \rvert_1 < 1$，因此 $\lvert x \rvert_2 > 1$。由于第一个绝对值不平凡，存在 $y$满足 $\lvert y \rvert_1 > 1$，然后得到 $\lvert y \rvert_2 > 1$。

设$x \neq 0$，设$t$为实数且满足$\lvert x \rvert_1 = \lvert y \rvert_1^t$。设$\frac mn > t$，其中$m$与$n > 0$为整数。则$\lvert x^ny^{-m} \rvert_1 < 1$。因此$\lvert x^ny^{-m} \rvert_2 < 1$，且$\lvert x \rvert_2 < \lvert y \rvert_2^{m/n}$。对于$\frac mn < t$，同样可得$\lvert x \rvert_2 > \lvert y \rvert_2^{m/n}$。所以$\lvert x \rvert_2 = \lvert y \rvert_2^t$具有相同的$t$。设$s = \log\lvert y \rvert_1/\log\lvert y \rvert_2 > 0$。则$\lvert x \rvert_1 = \lvert y \rvert_1^t = \lvert y \rvert_2^{st} = \lvert x \rvert_2^s$。数$s$与$x$无关。
:::

::: solution exr:padl-quadratic-extensions
一个二次扩张为$\mathbb{Q}_p$是$\mathbb{Q}_p(\sqrt d)$，其中$d \in \mathbb{Q}_p^\times$不是平方数。假设$\mathbb{Q}_p(\sqrt d)$包含$d'$的平方根，其中$d'$不是平方数，则$d' = (u + w\sqrt d)^2$含$u, w \in \mathbb{Q}_p$，因此$2uw = 0$。由于$d'$不是平方数，故$w \neq 0$且$u = 0$，并有$d' = dw^2$。反之，若$d' = dw^2$，则两个域相同。因此，二次扩张对应于$\mathbb{Q}_p^\times$模去非平方数的类，排除$1$的类。由@prop:padl-squares可知，当$p$为奇数时有$4 - 1 = 3$个，当$p = 2$为偶数时有$8 - 1 = 7$个。
:::

::: solution exr:padl-density
*整数。* 设 $x_p \in \mathbb{Z}_p$ 对于 $p \in S$，且设 $k \geq 1$。由 @prop:padl-ring 知存在整数 $c_p \equiv x_p \pmod{p^k}$。由中国剩余定理，存在整数 $c$，使得对所有 $p \in S$ 都有 $c \equiv c_p \pmod{p^k}$。因此对所有 $p \in S$ 有 $\lvert c - x_p \rvert_p \leq p^{-k}$。

有理数。设$x_\infty \in \mathbb{R}$，$x_p \in \mathbb{Q}_p$对于$p \in S$，以及$\varepsilon > 0$。设$D = \prod_{p \in S}p^m$满足$m$，且足够大，使得$Dx_p \in \mathbb{Z}_p$对所有$p \in S$成立。由第一部分可知，存在整数$c$，它接近$Dx_p$，使得$\lvert \frac cD - x_p \rvert_p < \varepsilon$对所有$p \in S$成立。设$N = \prod_{p \in S}p^k$满足$p^{-k} < \varepsilon$，对所有$p \in S$成立，并设$\ell$为不在$S$中的一个素数。对所有整数$i \geq 0$和$j$，数$Nj/\ell^i$在$\lvert Nj/\ell^i \rvert_p < \varepsilon$上对$p \in S$成立。对固定的$i$，这些数在实轴上的距离为$N/\ell^i$，当$i$足够大时，该距离小于$\varepsilon$。因此存在$j$，使得$y = \frac cD + \frac{Nj}{\ell^i}$满足$\lvert y - x_\infty \rvert_\infty < \varepsilon$。由强三角不等式得$\lvert y - x_p \rvert_p < \varepsilon$对所有$p \in S$成立。
:::

::: solution exr:padl-exponential
对于$x = 0$，级数收敛。设$x \neq 0$和$v = v_p(x)$。设$s_p(n)$为$n$在进制$p$下的各位数字之和。由T1的@thm:cheb-legendre-formula
$$ v_p\Bigl(\frac{x^n}{n!}\Bigr) = nv - \frac{n - s_p(n)}{p - 1} = n\Bigl(v - \frac{1}{p - 1}\Bigr) + \frac{s_p(n)}{p - 1} . $$
若$v > \frac{1}{p - 1}$，则其趋近于$\infty$。因此各项趋近于$0$，级数由@lem:padl-terms收敛。若$v \leq \frac{1}{p - 1}$，则对$n = p^k$而言，其值至多为$\frac{1}{p - 1}$，因为$s_p(p^k) = 1$。因此各项不趋近于$0$，级数发散。条件$v > \frac{1}{p - 1}$是$\lvert x \rvert_p < p^{-1/(p - 1)}$。对于奇数$p$，这意味着$x \in p\mathbb{Z}_p$；对于$p = 2$，这意味着$x \in 4\mathbb{Z}_2$。
:::

::: solution exr:padl-skolem
设$z_m$为包含元素$u_m, \dots, u_{m + d - 1}$的列向量。递推关系给出$z_{m + 1} = Az_m$，其中存在一个整数矩阵$A$，其前$d - 1$行实现元素的移位，最后一行是$(c_d, \dots, c_1)$。该矩阵的行列式为$\pm c_d \neq 0$。由$w = (1, 0, \dots, 0)$可得$u_m = wA^mz_0$。

设$p$为一个不整除$c_d$的奇素数。则$A$模$p$是有限群$\mathrm{GL}_d(\mathbb{F}_p)$中的一个元素。因此存在$M \geq 1$，使得$A^M = I + pB$成立，其中$B$是整数矩阵。令$0 \leq r < M$。对于$s \geq 0$，我们有
$$ u_{r + Ms} = wA^r(I + pB)^sz_0 = \sum_{k \geq 0}\binom sk p^kb_k , \qquad b_k = wA^rB^kz_0 \in \mathbb{Z} . $$
第$k$项是关于$s$的多项式，其系数为整数除以$k!$后再乘以$p^k$。对于$k \geq 1$，这些系数的赋值至少为$k - \frac{k - 1}{p - 1} \geq \frac k2$，因为$p \geq 3$。因此，根据@lem:padl-terms，我们可以按$s$的幂次对求和进行排序，如同在@thm:padl-nagell的证明中所示。结果是一个幂级数$f_r(s)$，其系数属于$\mathbb{Z}_p$，且趋于$0$，并且对所有整数$s \geq 0$成立$f_r(s) = u_{r + Ms}$。

若$f_r$的所有系数均为$0$，则$u_m = 0$对$\{r, r + M, r + 2M, \dots\}$中的所有$m$成立。否则@thm:padl-strassmann指出$f_r$仅有有限个零点，因此仅有有限个$m \equiv r \pmod M$具有$u_m = 0$。共有$M$个$r$的值，这证明了该命题。
:::

::: solution exr:padl-compute
`Root`除以@alg:padl-newton，再与$f(x) = x^2 - 2$、$a = 3$、$p = 7$和$n = 100$相乘，得到模$7^{100}$的根。从最低位开始的数字是：

| 数位 | | |
| --- | --- | --- |
| 0 到 19 | $3126121246$ | $6211021146$ |
| 20 到 39 | $1326635563$ | $4501630462$ |
| 40 到 59 | $4464244261$ | $3413142660$ |
| 60到79 | $3551120661$ | $1244423663$ |
| 80 到 99 | $6144221305$ | $6636114520$ |

数字$0, 1, \dots, 6$出现$7$、$20$、$16$、$12$、$17$、$7$和$21$次。该包对结果进行平方，并与$2$模$7^{100}$比较。
:::

::: solution exr:padl-lean
若$x$、$y$或$x + y$为$0$，则该命题成立。否则$\lvert x \rvert_p = p^{-v_p(x)}$，且$p$的幂在指数上是单调的。

```lean
import Mathlib.NumberTheory.Padics.PadicVal.Basic
import Mathlib.NumberTheory.Padics.PadicNorm

example (p : ℕ) [Fact p.Prime] (x y : ℚ) :
    padicNorm p (x + y) ≤ max (padicNorm p x) (padicNorm p y) := by
  rcases eq_or_ne x 0 with rfl | hx
  · simp
  rcases eq_or_ne y 0 with rfl | hy
  · simp
  rcases eq_or_ne (x + y) 0 with h | h
  · rw [h, padicNorm.zero]
    exact le_max_of_le_left (padicNorm.nonneg x)
  have hp : (1 : ℚ) ≤ p := by exact_mod_cast (Fact.out : p.Prime).one_lt.le
  have hv := padicValRat.min_le_padicValRat_add (p := p) h
  rw [padicNorm.eq_zpow_of_ne_zero h, padicNorm.eq_zpow_of_ne_zero hx,
    padicNorm.eq_zpow_of_ne_zero hy, le_max_iff]
  rcases min_le_iff.mp hv with h1 | h1
  · exact Or.inl (zpow_le_zpow_right₀ hp (neg_le_neg h1))
  · exact Or.inr (zpow_le_zpow_right₀ hp (neg_le_neg h1))
```
:::
