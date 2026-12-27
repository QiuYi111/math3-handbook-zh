---
title: 判别式的符号与剩余
---

本章的一些判别式是$-23$、$-107$、$-108$、$-300$、$-503$、$125$和$2869$。模$4$时，它们全是$0$或$1$。这两个事实都不是偶然的。

## 符号

设$r_1$为$K$的实嵌入个数，$r_2$为复嵌入的配对个数，因此有$n = r_1 + 2r_2$。

::: proposition prop:nrmd-sign (判别式的符号) {lean="none: this library has it only for the discriminant of the field, not for every basis"}
对于$w_1, \dots, w_n$关于$K$在$\mathbb{Q}$上的每一组基，$\operatorname{disc}(w_1, \dots, w_n)$的符号是$(-1)^{r_2}$。特别地，这也就是$d_K$的符号。
:::

@exr:nrmd-sign要求证明。想法见@prop:nrmd-square：复共轭会置换矩阵$(\sigma_i(w_j))$的行，且交换每一对复数的两行。

判别式能提供关于根的信息。对于一个首一不可约多项式 $f(x)$，若其有一个根 $a$，则数 $\operatorname{disc} f$ 和 $d_K$ 符号相同，因为它们的商是平方数。具有负判别式的三次域有一个实嵌入，而具有正判别式的三次域有三个实嵌入。多项式 $x^5 - x - 1$ 的判别式为 $2869 > 0$，因此 $r_2$ 为偶数。它有一个实根，所以 $r_2 = 2$。

## 模 4 的余数

对于二次域 $d_K \equiv 0$ 或 $1 \pmod 4$，由 @eq:nrmd-quadratic 给出。在任何次数下都成立。

::: theorem thm:nrmd-stickelberger (Stickelberger关于判别式的定理) {lean="none: Mathlib does not have the theorem of Stickelberger that a discriminant is 0 or 1 modulo 4, whose proof splits the determinant into even and odd permutations"}
设$w_1, \dots, w_n$是$K$关于$\mathbb{Q}$的基，且由$K$的整数构成。则
$$ \operatorname{disc}(w_1, \dots, w_n) \equiv 0 \text{ or } 1 \pmod 4 . $$
特别是 $d_K \equiv 0$ 或 $1 \pmod 4$。
:::

这是**斯蒂克尔伯格判别定理**。证明将行列式分解为它的偶部和奇部。

::: proof
设 $D = \det(\sigma_i(w_j))$，于是由 @prop:nrmd-square 有 $D^2 = \operatorname{disc}(w_1, \dots, w_n)$。行列式的公式是对 $\{1, \dots, n\}$ 的排列 $\pi$ 求和，偶排列取正号，奇排列取负号。设
$$ P = \sum_{\pi \text{ even}} \prod_{i=1}^{n} \sigma_i(w_{\pi(i)}) , \qquad N = \sum_{\pi \text{ odd}} \prod_{i=1}^{n} \sigma_i(w_{\pi(i)}) , $$ {#eq:nrmd-even-odd}
其中空和为 $0$。则 $D = P - N$。

设 $M \subset \mathbb{C}$ 是 $\mathbb{Q}$ 的有限伽罗瓦扩张，包含所有域 $\sigma_i(K)$，例如由 $K$ 的本原元的最小多项式的所有根生成的域。取其伽罗瓦群中的 $\tau$。映射 $\tau\sigma_1, \dots, \tau\sigma_n$ 是 $K$ 的 $n$ 个不同的嵌入，因此它们是按另一种顺序排列的 $\sigma_i$。所以 $\tau$ 置换矩阵 $(\sigma_i(w_j))$ 的各行。若这个行置换是偶的，则 $\tau(P) = P$ 和 $\tau(N) = N$。若是奇的，则 $\tau(P) = N$ 和 $\tau(N) = P$。两种情况下 $\tau$ 都固定 $P + N$ 和 $PN$。

这对所有 $\tau$ 都成立，所以 $P + N$ 和 $PN$ 属于 $\mathbb{Q}$。它们也是代数整数的乘积之和，因而是代数整数。作为代数整数的有理数属于 $\mathbb{Z}$（A7，@prop:intx-ufd-normal）。所以 $P + N$ 和 $PN$ 属于 $\mathbb{Z}$，且
$$ \operatorname{disc}(w_1, \dots, w_n) = (P - N)^2 = (P + N)^2 - 4PN \equiv (P + N)^2 \pmod 4 . $$
整数的平方模 $4$ 为 $0$ 或 $1$。
:::

::: example ex:nrmd-even-odd (次数 2 和 3 的情形)
对于$1, \sqrt5$，矩阵的行是$(1, \sqrt5)$和$(1, -\sqrt5)$。因此有$P = -\sqrt5$和$N = \sqrt5$，加上$P + N = 0$、$PN = -5$和$D^2 = 20$。对于$1, \omega$与$\omega = \frac{1 + \sqrt5}{2}$，我们有$P + N = 1$和$PN = -1$，以及$D^2 = 1 + 4 = 5$。

对于 $x^3 - x - 1$ 的根的幂 $1, a, a^2$，设其根为 $a_1, a_2, a_3$，
$$ P = a_2a_3^2 + a_3a_1^2 + a_1a_2^2 , \qquad N = a_3a_2^2 + a_1a_3^2 + a_2a_1^2 . $$
这里 $P + N = (a_1 + a_2 + a_3)(a_1a_2 + a_1a_3 + a_2a_3) - 3a_1a_2a_3 = 0 \cdot (-1) - 3 = -3$。由于 $D^2 = -23$，得到 $PN = (9 + 23)/4 = 8$。
:::

这个定理可以快速检验计算结果。在某些情况下，它还能确定指数。假设有 $\operatorname{disc}(w_1, \dots, w_n) = 4m$，其中 $m \equiv 2$ 或 $3 \pmod 4$。设 $\Lambda$ 是由这组基张成的群，且设它的指数为偶数 $2j$。由 @thm:nrmd-index，有 $4m = (2j)^2d_K$，所以 $m = j^2d_K$。若 $j$ 为偶数，则 $4 \mid m$，这不成立。若 $j$ 为奇数，则 $j^2 \equiv 1$ 且 $m \equiv d_K \equiv 0$ 或 $1 \pmod 4$，这也不成立。因此指数为奇数。

::: example ex:nrmd-quick (由余数决定的指数)
多项式 $x^3 - x - 2$ 没有整数根，因此不可约。它的判别式是 $4 - 108 = -104 = 4 \cdot (-26)$，且 $-26 \equiv 2 \pmod 4$。所以指数是奇数。它的平方整除 $104 = 2^3 \cdot 13$，所以指数是 $1$，且该域的判别式为 $-104$。

对于 $x^3 - x - 4$，判别式是 $4 - 432 = -428 = 4 \cdot (-107)$，且 $-107 \equiv 1 \pmod 4$。该定理对两种情况都不能作出判断。此处指数为 $2$，因为 $(a + a^2)/2$ 是整数。其特征多项式为 $x^3 - x^2 - 3x - 2$。
:::

@fig:nrmd-stickelberger 展示了由 $x^3 + ax + b$ 给出且满足 $\lvert a\rvert, \lvert b\rvert \le 5$ 的三次域的判别式。共有 $42$ 个不同的判别式，从 $-1175$ 到 $473$。余数为 $2$ 和 $3$ 的行是空的。

::: figure fig:nrmd-stickelberger {fig=t2-nrmd-stickelberger width=0.9}
由 $x^3 + ax + b$ 给出且满足 $\lvert a\rvert, \lvert b\rvert \le 5$ 的三次域的 $42$ 个判别式，按模 $4$ 的余数分成四行。其中两行是空的。
:::

::: pitfall pit:nrmd-converse (逆命题为假。)
并非每个模$4$同余于$0$或$1$的整数都是某个数域的判别式。正如第五章所证，数$1$只是$\mathbb{Q}$的判别式，数$4$不是任何数域的判别式。在二次情形下，不允许出现$d = 1$的@eq:nrmd-quadratic情形；三次或更高次时，第五章的界给出$\lvert d_K\rvert > 12$。数$-23$是某个三次域的判别式，也是$\mathbb{Q}(\sqrt{-23})$的判别式。
:::

::: check chk:nrmd-stickelberger
1. $\mathbb{Q}(\sqrt[5]{2})$的判别式符号是什么？
2. 一个次数为4的数域的判别式是$-275$。它有多少个实嵌入？
3. 多项式的一个根$a$满足$\operatorname{disc}(1, a, a^2) = -152 = 4 \cdot (-38)$。$a$的指数是多少？
4. 求$x^3 + bx + c$的根的各幂$1, a, a^2$的$P + N$。
:::
