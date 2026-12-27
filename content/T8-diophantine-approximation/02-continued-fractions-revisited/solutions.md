---
title: 答案与解法
---

## 自测

::: answer chk:dcfr-opening
1. $\sqrt2$的完全商$x_1 = [2; 2, 2, \dots] = 1 + \sqrt2$就是这个数$1 + \sqrt2$本身。以$(1, 1)$和$(0, 1)$为行的矩阵把$\sqrt2$变为它。
2. 以$(1, 5)$和$(0, 1)$为行的矩阵给出$\xi + 5$。以$(0, 1)$和$(1, 0)$为行的矩阵给出$1/\xi$，其行列式为$-1$。
3. 需要把$P/Q$展开为$(-1)^{m-1} = PQ' - P'Q$。两种展开式的长度相差 1，所以恰好一个有正确的符号。
:::

::: answer chk:dcfr-constant
1. 其尾部是黄金比例的尾部，所以$k(\xi) = 1/\sqrt5$。
2. 上极限不依赖于有限多个部分商，所以仍是$k(\xi) = 1/\sqrt5$。$100$这一项给出一个良好的分数，仅此一个。
3. 部分商$2, 4, 6, \dots$无界。由@cor:dcfr-bounded知常数为$0$。
:::

::: answer chk:dcfr-spectrum
1. 第一个数与$\varphi$等价，所以其值为$\sqrt5$。第二个数是$(2X - 1)^2 = 8$的一个根。它是形式$f(x, y) = 4x^2 - 4xy - 7y^2$，其中$D = 128$。该形式在$(2, 1)$处取值为$1$，所以$m(f) = 1$且$1/k(\xi) = \sqrt{128} = 11.31\ldots$。数$\sqrt2 + \frac12$不等价于$\sqrt2$。
2. 若对无穷多个$n$有$a_{n+1} \geq 4$，则对这些$n$有$x_{n+1} > 4$，且$1/k(\xi) \geq 4$。
3. 界$q_n/q_{n-1} < 3$用到了$a_n \leq 2$，而这只在从某处开始之后成立。
:::

::: answer chk:dcfr-markov
1. 它们是$(1, 2, 5)$，因为$3\cdot2\cdot5 - 29 = 1$；然后$(2, 29, 169)$，因为$3\cdot2\cdot29 - 5 = 169$；还有$(5, 29, 433)$，因为$3\cdot5\cdot29 - 2 = 433$。
2. 路径是 $(5, 29, 433)$, $(2, 5, 29)$, $(1, 2, 5)$, $(1, 1, 2)$, $(1, 1, 1)$。
3. 我们有$9 - \frac{4}{25} = \frac{221}{25}$，所以这个数是$\frac{\sqrt{221}}{5}$。它是周期$2, 2, 1, 1$的值。
4. 证明的做法是：取环上高度最大的点，并说明它的两个邻点高度都更低。若高度相等，两个邻点只是不高于它，就不会产生矛盾。
:::

::: answer chk:dcfr-e
1. 由部分商$2, 1, 2, 1, 1$得到$2$、$3$、$\frac83$、$\frac{11}{4}$、$\frac{19}{7}$。
2. 由$g(x) = x(x-1)$得到$g(0) = g(1) = 0$、$g'(0) = -1$、$g'(1) = 1$和$g'' = 2$。因此$Q = -z + 2$和$P = z + 2$，逼近式为$\frac{2+z}{2-z}$。在$z = 1$处它为$3$，即对应于$A_1$的渐近分数。
3. 证明只表明$q_je - p_j \to 0$。无限连分数的值是无理数，所以该定理证明了$e$是无理数。
:::

::: answer chk:dcfr-exponent
1. 我们有$\log a_{n+1} = 2\log(n+1)$，并且对大的$n$，在某个$c > 0$时有$\log q_n \geq cn$。所以$\mu(\xi) = 2$。部分商无界，所以$k(\xi) = 0$。
2. 它是$-\log(2.668\cdot10^{-7})/\log113 = 15.137/4.727 = 3.202$。
3. 商$\log a_{n+1}/\log q_n = q_n\log2/\log q_n$趋近于$\infty$，所以$\mu(\xi) = \infty$。
:::

::: answer chk:dcfr-three-distances
1. 这些点是$0$、$0.6180$、$0.2361$、$0.8541$、$0.4721$，对应于$k = 0, 1, 2, 3, 4$。所以$r = 2$和$s = 3$，其中$\alpha = 0.2361$，$\beta = 0.1459$。有三段弧长为$\alpha$，两段弧长为$\beta$。这里$N = r + s$。
2. 我们有$r = 5$和$s = 8$。由于$5 \leq 6 < 8$，下一个索引是$6 + 5 - 8 = 3$。
3. 它是$n = 2$和$j = 1$，因为$\max(5,\ 2 + 5) < 10 \leq 2 + 2\cdot5$。
:::

::: answer chk:dcfr-small
1. 我们有$\frac38 = [0; 2, 1, 2]$，并且总有$z(q) \geq 2$，因为$a_n \geq 2$。所以$z(8) = 2$。对$q = 10$，这些分数是$\frac1{10} = [0; 10]$、$\frac3{10} = [0; 3, 3]$、$\frac7{10} = [0; 1, 2, 3]$和$\frac9{10} = [0; 1, 9]$。所以$z(10) = 3$。
2. 对于$n = 3$我们有$\frac{F_2}{F_3} = \frac12 = [0; 2]$。由$\frac{F_n}{F_{n+1}} = \frac{1}{1 + F_{n-1}/F_n}$可得$\frac{F_{n-1}}{F_n} = [0; 1, \dots, 1, 2]$对所有$n \geq 3$成立。
3. 连分数$[0; a_1, a_2, \dots]$当$a_1$增大时变小，当$a_2$增大时变大，以此交替下去。所以最小的是$x = [0; 4, 1, 4, 1, \dots]$，最大的是$y = [0; 1, 4, 1, 4, \dots]$。由$x = \frac{1+x}{5+4x}$得$4x^2 + 4x - 1 = 0$和$x = \frac{\sqrt2-1}{2}$。于是$y = \frac{1}{1+x} = 2\sqrt2 - 2$。
:::

## 练习题

::: solution exr:dcfr-matrix-product
$$ \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 3 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 4 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 7 & 2 \\ 3 & 1 \end{pmatrix}\begin{pmatrix} 4 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 30 & 7 \\ 13 & 3 \end{pmatrix} . $$
它的值是$\frac{30}{13}$，前一个渐近分数是$\frac73$。行列式为$90 - 91 = -1$，即三个行列式$-1$的乘积。
:::

::: solution exr:dcfr-root-three
我们有$\sqrt3 = [1; 1, 2, 1, 2, \dots]$。周期是$1, 2$，由@ex:dcfr-constants得$1/k(\sqrt3) = \sqrt{12}$。所以$k(\sqrt3) = \frac{1}{\sqrt{12}} = 0.2886\ldots$。
:::

::: solution exr:dcfr-neighbors
新项是$3\cdot1\cdot5 - 13 = 2$、$3\cdot1\cdot13 - 5 = 34$和$3\cdot5\cdot13 - 1 = 194$。所以邻项是$(1, 2, 5)$、$(1, 13, 34)$和$(5, 13, 194)$。
:::

::: solution exr:dcfr-seven-points
对$k = 1, \dots, 6$，$\{k\xi\}$的值分别为$0.4142$、$0.8284$、$0.2426$、$0.6569$、$0.0711$、$0.4853$。所以$r = 5$和$s = 2$，其中$\alpha = 0.0711$和$\beta = 0.1716$。由于$r + s = N$，共有两种长度：$7 - 5 = 2$段弧长为$0.0711$，$7 - 2 = 5$段弧长为$0.1716$。
:::

::: solution exr:dcfr-hurwitz
将$u_n = q_{n-1}/q_n$代入$n \geq 0$，并使用$u_0 = 0$。对于$n \geq 1$，递推关系给出$1/u_n = a_n + u_{n-1}$。利用$x_n = a_n + 1/x_{n+1}$可得
$$ S_{n-1} = x_n + u_{n-1} = \frac{1}{u_n} + \frac{1}{x_{n+1}}, \qquad S_n = x_{n+1} + u_n . $$
假设$S_{n-1}, S_n, S_{n+1}$都至多为$\sqrt5$。则$0 < \frac{1}{x_{n+1}} \leq \sqrt5 - \frac{1}{u_n}$和$0 < x_{n+1} \leq \sqrt5 - u_n$。两个不等式的乘积是
$$ 1 \leq \Bigl(\sqrt5 - \frac{1}{u_n}\Bigr)(\sqrt5 - u_n) = 6 - \sqrt5\Bigl(u_n + \frac{1}{u_n}\Bigr) . $$
所以$u_n + 1/u_n \leq \sqrt5$，即$u_n^2 - \sqrt5u_n + 1 \leq 0$。这个多项式的根是$\frac{\sqrt5 \pm 1}{2}$，而$u_n$是有理数，所以$u_n > \frac{\sqrt5-1}{2}$。对$S_n$和$S_{n+1}$作同样论证得$u_{n+1} > \frac{\sqrt5-1}{2}$，所以$1/u_{n+1} < \frac{\sqrt5+1}{2}$。于是$a_{n+1} = 1/u_{n+1} - u_n < \frac{\sqrt5+1}{2} - \frac{\sqrt5-1}{2} = 1$，矛盾。

所以对无穷多个$n$有$S_n > \sqrt5$，且$1/k(\xi) = \limsup S_n \geq \sqrt5$。
:::

::: solution exr:dcfr-negative
以$(-1, 0)$和$(0, 1)$为行的矩阵行列式为$-1$，它把$\xi$变为$-\xi$。设$x_1 = [a_1; a_2, \dots]$和$x_2 = [a_2; a_3, \dots]$。则
$$ -\xi = -a_0 - \frac{1}{x_1} = (-a_0 - 1) + \frac{x_1 - 1}{x_1} = (-a_0 - 1) + \cfrac{1}{1 + \cfrac{1}{x_1 - 1}} . $$
若$a_1 \geq 2$，则$x_1 - 1 = [a_1 - 1; a_2, \dots]$和$-\xi = [-a_0 - 1; 1, a_1 - 1, a_2, a_3, \dots]$。若$a_1 = 1$，则$x_1 - 1 = 1/x_2$和$-\xi = [-a_0 - 1; 1 + a_2, a_3, \dots]$。两种情形下，尾部都是$\xi$的尾部，正如塞尔特定理所述。
:::

::: solution exr:dcfr-root-thirteen
取 $\xi = [3; 3, 3, \dots] = \frac{3+\sqrt{13}}{2}$。周期是 $3$，矩阵的行是 $(3, 1)$ 和 $(1, 0)$。所以 $t = 3$、$s = 1$ 和 $D = 9 + 4 = 13$。由 @prop:dcfr-period 得 $1/k(\xi) = \sqrt{13}$。
:::

::: solution exr:dcfr-coprime
假设素数$p$整除三元组中的两个项。由方程$p$可知，它整除第三项的平方，因此$p$整除这三个项。由于新项的形式为$3xy - z$，故$p$整除每一个相邻三元组的所有项。由@thm:dcfr-markov-tree知，一条相邻三元组路径最终到达$(1, 1, 1)$。因此$p$整除$1$，矛盾。
:::

::: solution exr:dcfr-edges
对于$n = 1$，三元组是$(1, 1, 2)$和$(2, 1, 5)$。假设$(1, F_{2n-1}, F_{2n+1})$是一个三元组。其具有新中间项的邻接三元组是$(1, F_{2n+1}, 3F_{2n+1} - F_{2n-1})$。由于$F_{2n} = F_{2n+1} - F_{2n-1}$，
$$ F_{2n+3} = F_{2n+2} + F_{2n+1} = 2F_{2n+1} + F_{2n} = 3F_{2n+1} - F_{2n-1} . $$
对于佩尔数，将$P_{2n-1}$替换为$3\cdot2\cdot P_{2n+1} - P_{2n-1}$。由于$2P_{2n} = P_{2n+1} - P_{2n-1}$，
$$ P_{2n+3} = 2P_{2n+2} + P_{2n+1} = 5P_{2n+1} + 2P_{2n} = 6P_{2n+1} - P_{2n-1} . $$
因此，两个命题均可通过数学归纳法证明。
:::

::: solution exr:dcfr-first-integral
设 $J_k = \int_0^1x^ke^x\,dx$。则 $J_0 = e - 1$，且由分部积分得 $J_k = e - kJ_{k-1}$。所以 $J_1 = 1$，$J_2 = e - 2$，$J_3 = 6 - 2e$ 和 $J_4 = 9e - 24$。因此 $A_1 = J_2 - J_1 = e - 3$ 和
$$ A_2 = \tfrac12(J_4 - 2J_3 + J_2) = \tfrac12(14e - 38) = 7e - 19 . $$
$A_2$的被积函数在$(0, 1)$内为正，且至多为$\frac12\cdot\frac{1}{16}e$。因此$0 < 7e - 19 \leq \frac{e}{32}$。左边得到$e > \frac{19}{7}$。右边得到$\frac{223}{32}e \leq 19$，所以$e \leq \frac{608}{223} = 2.72645\ldots$。
:::

::: solution exr:dcfr-square
数$\xi$也是无理数。设$0 < \nu < \mu(\xi)$。存在无穷多个$p/q$，其形式为最简分数且满足$0 < \lvert\xi - p/q\rvert < q^{-\nu} \leq 1$。对于每一个$q$，都只有有限个$p$，因此$q$是无界的。然后
$$ 0 < \Bigl\lvert\xi^2 - \frac{p^2}{q^2}\Bigr\rvert = \Bigl\lvert\xi - \frac pq\Bigr\rvert\,\Bigl\lvert\xi + \frac pq\Bigr\rvert < (2\lvert\xi\rvert + 1)\,(q^2)^{-\nu/2} . $$
左边不等于$0$，因为$\xi^2$是无理数。分数$p^2/q^2$已化为最简形式。对于每个$\nu' < \frac\nu2$，当$q$足够大时，右边小于$(q^2)^{-\nu'}$。因此$\mu(\xi^2) \geq \frac\nu2$对所有$\nu < \mu(\xi)$成立，这就是所要证的结论。
:::

::: solution exr:dcfr-moebius
把$\Delta = ad - bc$和$\eta = \frac{a\xi+b}{c\xi+d}$放在一起。数$\eta$是无理数，且$\xi = \frac{d\eta-b}{-c\eta+a}$的行列式为$\Delta$。因此只需证明$\mu(\eta) \geq \mu(\xi)$，因为我们可以交换这两个数。

设 $1 < \nu < \mu(\xi)$。存在无穷多个 $p/q$（最简形式），满足 $0 < \lvert\xi - p/q\rvert < q^{-\nu}$，且对它们有 $q \to \infty$。令 $P = ap + bq$ 和 $Q = cp + dq$。则 $Q = q(c\xi + d) + c(p - q\xi)$，且 $p - q\xi \to 0$ 因为 $\nu > 1$。所以当 $q$ 足够大时，有 $\lvert Q\rvert \leq C_1q$，且 $\lvert Q\rvert \geq C_2q$ 与 $C_2 > 0$ 成正比。常数依赖于 $\xi$ 和 $a, b, c, d$。计算得
$$ \eta - \frac PQ = \frac{(a\xi+b)Q - (c\xi+d)P}{(c\xi+d)Q} = \frac{\Delta(q\xi - p)}{(c\xi+d)Q} . $$
所以 $0 < \lvert\eta - P/Q\rvert \leq C_3q^{-\nu} \leq C_4\lvert Q\rvert^{-\nu}$。设 $Q'$为 $P/Q$在最简形式下的分母。则 $Q' \leq \lvert Q\rvert$，因此误差最多为 $C_4(Q')^{-\nu}$。这些误差不是 $0$，且趋于 $0$，因此出现无穷多个不同的分数，且 $Q' \to \infty$因为 $\eta$是无理数。对于 $\nu' < \nu$，当 $Q'$足够大时，有 $C_4(Q')^{-\nu} < (Q')^{-\nu'}$。所以 $\mu(\eta) \geq \nu'$，因而 $\mu(\eta) \geq \mu(\xi)$。
:::

::: solution exr:dcfr-e-quotient
方程 $C_n = B_n - A_n$对所有 $n \geq 0$成立。对于 $n \geq 1$，将 $C_{n-1} = -A_n - B_{n-1}$与 $C_{n-1} = B_{n-1} - A_{n-1}$相加。得到 $2C_{n-1} = -A_n - A_{n-1}$。现在
$$ A_{n+1} = -B_n - C_n = A_n - 2B_n = A_n + 4nA_n - 2C_{n-1} = (4n+2)A_n + A_{n-1} . $$
$A_n$的被积函数在$(0, 1)$中符号为$(-1)^n$。因此$y_n = -A_n/A_{n-1}$在$n \geq 1$时为正。将递推式除以$A_n$得到$\frac{1}{y_n} = 4n + 2 + y_{n+1}$。所以$0 < y_n < 1$对所有$n \geq 1$成立，且$1/y_n$的整数部分是$4n + 2$。因此$y_1 = [0; 6, 10, 14, \dots]$。最后$A_0 = e - 1$和$A_1 = e - 3$，所以
$$ 2 + y_1 = 2 + \frac{3 - e}{e - 1} = \frac{e+1}{e-1} . $$
:::

::: solution exr:dcfr-third
$\xi$与$\varphi$也不等价，且与$\sqrt2$也不等价。若$a_n \geq 3$无限次发生，则$1/k(\xi) \geq 3$成立。否则，从某处开始，该列表由$1$和$2$交替出现，如同在@thm:dcfr-first-two的证明中一样，二者均无限次发生。因此，该列表由$1$的段落和$2$的段落交替构成。在每一个$2$处，和$S_n$等于$2$加上两侧各一个数$[0; \dots]$。所有估计均针对大的$n$，因此逆向列表足够长。

*长度为$2$的 run 无穷多次出现。* 在此处，两侧都是$[0; 1, \dots] > \frac12$。所以$S_n > 3$。

*长度为$1$的 run 无穷多次出现。* 取它旁边的$2$。一侧是$[0; 1, 2, \dots] > [0; 1, 2] = \frac23$，另一侧至少是$[0; 2, \dots] > \frac13$。所以$S_n > 3$。

两种情形下都有$1/k(\xi) \geq 3$。其余情形下，从某处开始，所有 run 的长度至少为二。

*长度为$1$的 run 无穷多次出现，每次长度至少为三。* 取它旁边的$2$。一侧是$[0; 1, 1, w]$，其中$1 < w < 2$。这等于$\frac{w+1}{2w+1} > \frac35$。另一侧是$[0; 2, v]$，其中$v = [2; \dots] > 2$或$v = [1; 1, w'] > \frac32$。因此另一侧大于$\frac{1}{2 + 2/3} = \frac38$，故$S_n > 2 + \frac35 + \frac38 = 2.975$。

*长度为$2$的 run 无穷多次出现，每次长度至少为三。* 取它旁边的$2$，它紧挨一个$1$的 run。在$1$的一侧有$[0; 1, 1, w]$，其中$w = [1; \dots] < 2$或$w = [2; 2, \dots] < \frac52$。因此这一侧大于$\frac{5/2 + 1}{5 + 1} = \frac{7}{12}$。另一侧是$[0; 2, 2, \dots] > [0; 2, 2] = \frac25$。所以$S_n > 2 + \frac{7}{12} + \frac25 = 2.983\ldots$。

最后一种情形下，从某处开始，所有 run 的长度都是二。则$\xi$等价于$[\overline{2; 2, 1, 1}]$，且由@ex:dcfr-constants得$1/k(\xi) = \sqrt{221}/5 = 2.9732\ldots$。其他所有值都至少为$2.975$，$\sqrt5$和$\sqrt8$除外。
:::

::: solution exr:dcfr-uncountable
设$r_1 < r_2 < \dots$为正整数，设$\xi$具有$a_0 = 0$，然后将块$2, 2$由$r_1$分隔，接着是$r_2$，然后是$r_3$个项$1$，依此类推。不同的序列对应不同的数，且存在不可数多个正整数的递增序列。

在$1$的位置，有$S_n < 1 + 1 + 1 = 3$。在$2$的位置，一侧是$2$后接一长段$1$，另一侧是一长段$1$。这些 run 的长度趋于$\infty$，所以两侧趋于
$$ [0; 2, 1, 1, 1, \dots] = \frac{1}{2 + 1/\varphi} = \frac{1}{1 + \varphi} = \frac{1}{\varphi^2} \qquad\text{and}\qquad [0; 1, 1, 1, \dots] = \frac1\varphi . $$
它们的和是$1$，因为$\varphi + 1 = \varphi^2$。所以沿着$2$的位置，$S_n \to 3$。因此$\limsup S_n = 3$且$k(\xi) = \frac13$。
:::

::: solution exr:dcfr-prime-power
数$m$出现在某个三元组中。若它不是最大项，就沿树向下走。下方的相邻三元组替换最大项，因此仍含$m$；经过有限步后，$m$成为最大项。所以这样的三元组至少有一个。

由@exr:dcfr-coprime知，三元组的各个数之间无成对公因数。设$p = 2$，令$(a, b, m)$为一个最大项为$m$的三元组。则$a$与$b$为奇数，故$a^2 + b^2 \equiv 2 \pmod 4$。但$m$整除$a^2 + b^2 = m(3ab - m)$。所以$m = 2$且$a = b = 1$。

现在设$p$为奇数，设$(a, b, m)$和$(a', b', m)$是两个最大项为$m$的三元组。没有一项$a, b, a', b'$能被$p$整除。在$a^2b'^2 - a'^2b^2$中插入$a^2 = 3abm - m^2 - b^2$和$a'^2 = 3a'b'm - m^2 - b'^2$。这样得到
$$ (ab' - a'b)(ab' + a'b - 3mbb') = m^2(b^2 - b'^2) . $$
交换$a'$和$b'$，便得到
$$ (aa' - bb')(aa' + bb' - 3mba') = m^2(b^2 - a'^2) . $$
假设$p$不能整除$ab' - a'b$也不能整除$aa' - bb'$。由于$p$能整除两边的右边部分和$m$，因此它也能整除$ab' + a'b$和$aa' + bb'$。于是$b(a'^2 - b'^2) = a'(ab' + a'b) - b'(aa' + bb')$能被$p$整除，所以$p$能整除$a'^2 - b'^2$。它也能整除$a'^2 + b'^2 = m(3a'b' - m)$。因此$p$能整除$2a'^2$，产生矛盾。

所以$p$整除两个差之一。假设它整除$ab' - a'b$。则它不整除$ab' + a'b$，否则它也整除$2ab'$。因此$m^2 = p^{2n}$整除$ab' - a'b$。两个乘积都介于$1$和$m^2$之间，所以差的绝对值小于$m^2$。这个差是$0$，且$ab' = a'b$。由于$a, b$没有公因数，且$a', b'$也没有公因数，故$a = a'$且$b = b'$。若$p$整除$aa' - bb'$，同样的论证给出$a = b'$且$b = a'$。两种情形下，三元组至多只差顺序。Zhang 在[@zhang2007]中给出了初等证明。
:::

::: solution exr:dcfr-table
表的前几行如下所示。

| $d$ | $\sqrt d$的周期 | $D$ | $\min s_i$ | $1/k(\sqrt d)$ |
| --- | --- | --- | --- | --- |
| $2$ | $2$ | $8$ | $1$ | $2.8284$ |
| $3$ | $1, 2$ | $12$ | $1$ | $3.4641$ |
| $5$ | $4$ | $20$ | $1$ | $4.4721$ |
| $6$ | $2, 4$ | $96$ | $2$ | $4.8990$ |
| $7$ | $1, 1, 1, 4$ | $252$ | $3$ | $5.2915$ |
| $8$ | $1, 4$ | $32$ | $1$ | $5.6569$ |

所有$43$对于$d \leq 50$的值都与$1/k(\sqrt d) = 2\sqrt d$一致，且包`examples/T8/spectrum`会测试这些值。证明采用形式为$f(x, y) = x^2 - dy^2$的表达式，其根为$\sqrt d$，判别式为$4d$，且该判别式不是完全平方数。该表达式具有整数系数，且在除$(0, 0)$之外的所有整数点上均不为$0$。由于$f(1, 0) = 1$，故有$m(f) = 1$。由@prop:dcfr-form得$k(\sqrt d) = \frac{1}{\sqrt{4d}}$。
:::

::: solution exr:dcfr-lean
这个方程给出$z(3xy - z) = x^2 + y^2$，因此新的项是正数。如果它至少为$y$，那么$(z - y)(3xy - z - y) \geq 0$。这说明了$x^2 + 2y^2 \geq 3xy^2 \geq 3y^2$，与$x < y$相矛盾。

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

example (x y z : ℤ) (hx : 0 < x) (hxy : x < y) (hyz : y < z)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 3 * x * y * z) :
    x ^ 2 + y ^ 2 + (3 * x * y - z) ^ 2 = 3 * x * y * (3 * x * y - z) ∧
      0 < 3 * x * y - z ∧ 3 * x * y - z < y := by
  have hy : 0 < y := hx.trans hxy
  have hz : 0 < z := hy.trans hyz
  have hprod : z * (3 * x * y - z) = x ^ 2 + y ^ 2 := by linarith [h]
  refine ⟨by linarith [h], ?_, ?_⟩
  · have hpos : 0 < z * (3 * x * y - z) := by
      rw [hprod]
      positivity
    exact (mul_pos_iff_of_pos_left hz).1 hpos
  · by_contra hle
    have h1 : 0 ≤ (z - y) * (3 * x * y - z - y) :=
      mul_nonneg (by linarith) (by linarith)
    have h2 : x ^ 2 < y ^ 2 := by nlinarith
    have h3 : 0 ≤ (x - 1) * y ^ 2 := mul_nonneg (by linarith) (sq_nonneg y)
    nlinarith
```
:::
