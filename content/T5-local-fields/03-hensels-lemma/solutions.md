---
title: 答案与解法
---

## 自我检测

::: answer chk:lhen-opening
1. 根是$42, 44, 169$模$256$，所以模$8$时，它们是$2$、$4$和$1$。解$0$和$6$不是某个根的约化。
2. 根据$x^2$的系数，根的和是$-1$，而且$255 \equiv -1 \pmod{256}$。
3. 模 $2$时是 $1$，模 $4$时是 $1$和 $3$，模 $8$时则无，因为模 $8$的平方数是 $0, 1, 4$。所以 $x^2 - 5$在 $\mathbb{Z}_2$中没有根。
:::

::: answer chk:lhen-factorization
1. 用$s, t$表示后续数字时，$(x^2 + 7 + 25s)(x^2 + 18 + 25t)$需要$s + t \equiv -1$和$18s + 7t \equiv -5 \equiv 0 \pmod 5$，因为$126 = 1 + 5 \cdot 25$。这得到$s = 2$、$t = 2$和$(x^2 + 57)(x^2 + 68)$。
2. 我们有 $x^2 - 6 \equiv (x - 1)(x + 1)$。因此 $x^2 - 6 = (x - \rho)(x + \rho)$，其中 $\rho \equiv 1 \pmod 5$ 且 $\rho^2 = 6$。对于 $x^2 - 5 \equiv x^2$，唯一的互素因式分解都带一个常数因子，定理没有给出新内容。
3. 于是$g$是$\mathcal{O}$中的单位，且$h = g^{-1}f$。这无需定理即可成立。
:::

::: answer chk:lhen-ends
1. 中间系数最大，因此该多项式可分解。根的绝对值分别为$\lvert 14/3 \rvert = \frac17$和$\lvert 3/7 \rvert = 7$，所以它们不同。
2. $\lvert f(0) \rvert > 1$，且没有其他系数的绝对值更大。
3. 不。我们有$\lvert \frac13 \rvert_3 = 3$，两端的系数绝对值分别为$1$和$\frac13$。
:::

::: answer chk:lhen-roots
1. 四个都对。导数$2a - 1$始终是单位，$a^2 - a + 4$始终是偶数。起点$0$和$2$给出偶的根，该根模$4$等于$0$。根的和是$1$，所以$1$和$3$给出模$4$等于$1$的根。
2. 残差域是 $\mathbb{F}_9$，所以有 $8$。
3. $1 + \mathfrak{m}$中的每一个元素都是立方数，因为$3$是单位。单位只有在它在$\mathbb{F}_4^\times$中的类是立方数时才是立方数。该群的阶为$3$，因此只有$1 + \mathfrak{m}$中的单位是立方数。
:::

::: answer chk:lhen-several
1. 行列式是 $2x^2 - 2y^2$，它在 $(1, 2)$ 处的值为 $-6$，是一个单位。两个多项式在该点的值分别是 $0$ 和 $-5$。所以 @thm:lhen-several 在 $\lvert J \rvert = 1$ 下适用，且该零点是唯一满足 $\lVert \xi - (1, 2) \rVert < 1$ 的点。
2. 它是$(-2 + 3)^2 = 1$。因此，这两个因子对每个素数而言互素，并且在$\mathbb{Z}_5$上以唯一方式提升。
3. 误差是 $c$，结式是 $2$。条件是 $\lvert c \rvert < \frac14$，所以 $c \in 8\mathbb{Z}_2$。
:::

::: answer chk:lhen-congruences
1. 模 $3$ 有 $4$ 个零点 $(0, \pm1)$ 和 $(\pm1, 0)$，且它们都是光滑的。于是这些数是 $4$、$12$ 和 $36$。
2. 由$4 \mid x^2 - 2y^2$可知$x$是偶数，接着$4 \mid 2y^2$，并且$y$是偶数。由@prop:lhen-compactness可知该方程只有零解$(0, 0)$，因此$2$不是$\mathbb{Q}_2$中的平方数。
3. 导数$2x$在每个零点处为$0$模$2$，因此没有光滑零点。
:::

::: answer chk:lhen-henselian
1. 是的。极大理想是 $0$，约化不改变任何东西。
2. 取 $x^2 - 17$ 和 $a = 1$。然后得到 $\lvert -16 \rvert_2 = \frac1{16} < \frac14 = \lvert 2 \rvert_2^2$，但 $17$ 不是 $\mathbb{Q}$ 中的平方数。
3. $\mathbb{F}_7^\times$中的平方项是$1, 2, 4$。因此$A$包含$2$和$15 \equiv 1$的平方根，不包含$3$。
:::

::: answer chk:lhen-computing
1. 我们需要$2^{10} = 1024 \geq 1000$，所以需要$10$步。逐步证明需要$999$。
2. 它不可约。因子在$\mathbb{Z}$上的次数既是一些$2, 3$之和，也是一些$1, 4$之和。只有$0$和$5$同时满足。
3. 模 $5$ 得 $x^4 - 1 = (x - 1)(x + 1)(x - 2)(x + 2)$。乘积 $(x - 1)(x - 2) \equiv x^2 + 2x + 2$ 和 $(x + 1)(x + 2) \equiv x^2 - 2x + 2$ 是在 $\mathbb{Z}$ 上的因式。
:::

## 练习题

::: solution exr:lhen-root-minus-one
我们有 $5^2 = 25 = -1 + 2 \cdot 13$。在 $x = 5 + 13s$条件下，模 $13^2$的条件是 $2 + 10s \equiv 0 \pmod{13}$，因此得到 $s = 5$和 $x = 70$。下一步 $70^2 + 1 = 4901 = 29 \cdot 13^2$，而 $29 + 140s \equiv 0 \pmod{13}$得出 $s = 1$和 $x = 239$。现在 $239^2 + 1 = 57122 = 2 \cdot 13^4$，所以下一个数字是 $0$。一个根是
$$ 5 + 5 \cdot 13 + 1 \cdot 13^2 + 0 \cdot 13^3 + \cdots . $$
另一个是它在模$13^4$下的相反数$28561 - 239 = 28322 = 8 + 7 \cdot 13 + 11 \cdot 13^2 + 12 \cdot 13^3$。
:::

::: solution exr:lhen-cubes-seven
数$7$不是立方，因为它的阶$1$不能被$3$整除。单位$u$是立方，当且仅当它在$\mathbb{F}_7^\times$中的类是立方，因为$x^3 - \bar u$的根是单根。那里的立方是$\pm1$。所以$6 \equiv -1$和$8 = 2^3$是立方，而$2$不是。
:::

::: solution exr:lhen-factor-three
模 $3$得 $x^3 - x = x(x - 1)(x + 1)$。这些因子互素。我们在每一类中寻找模 $27$的根。在 $0, 3, 6$ 处的值是 $6, 30, 216$ 和 $216 = 8 \cdot 27$，所以 $6$ 是模 $27$ 的一个根。同样地，我们找到 $25$ 和 $23$。和是 $54 \equiv 0$，正如它应当的那样，并且
$$ x^3 - x + 6 \equiv (x - 6)(x - 25)(x - 23) \equiv (x - 6)(x + 2)(x + 4) \pmod{27} . $$
:::

::: solution exr:lhen-no-simple-root
取 $f(x) = x^2 - 17$。模 $2$ 它等于 $(x + 1)^2$。它在 $\mathbb{Q}$ 上不可约，并且在 $\mathbb{Z}_2$ 中有根，因为 $\lvert 17 - 1 \rvert_2 < \lvert 2 \rvert_2^2$（@prop:lhen-powers）。
:::

::: solution exr:lhen-artin-schreier
$\mathbb{Q}_2$的一个根位于$\mathbb{Z}_2$中，因为该多项式是首一的，且系数属于$\mathbb{Z}_2$。对于每一个$x \in \mathbb{Z}_2$，数$x^2 + x$是偶数。因此，一个根迫使$a$为偶数。如果$a$是偶数，则其约化为$x(x + 1)$，有两个单根，且这两个根均可提升。

多项式有根当且仅当它的判别式$1 - 4a$是平方。因此，形式为$1 - 4a$的单位是平方当且仅当$a$是偶数，也就是该单位模$8$等于$1$。模$4$等于$3$的单位在模$4$下不是平方。这就给出了$\mathbb{Z}_2$的单位中的平方，而无需除以$2$。
:::

::: solution exr:lhen-not-integral
设 $g(y) = y^nf(1/y)/a_0 = y^n + \frac{a_1}{a_0}y^{n - 1} + \dots + \frac{a_{n - 1}}{a_0}y + \frac1{a_0}$。它不可约，因为 $g(y)$ 的因式分解会得到 $f(x)$。它的常数项在 $p\mathbb{Z}_p$ 中。由 @cor:lhen-ends 的第2部分可知，$g(y) \in \mathbb{Z}_p[y]$。将 $\bar g = y^rh_1$ 写成 $h_1(0) \neq 0$ 和 $r \geq 1$ 的形式。若 $r < n$，则 @thm:lhen-factorization 给出一个次数为 $r$ 的因式。因此 $\bar g = y^n$，且 $\lvert a_i/a_0 \rvert < 1$ 对于 $1 \leq i \leq n - 1$ 成立。

一个例子是$f(x) = x^3 + p^{-1}x^2 + p^{-2}x + p^{-4}$，带有$g(y) = y^3 + p^2y^2 + p^3y + p^4$。一个次数为$3$且没有根的多项式是不可约的。设$g(y) = 0$，令$s$为$y \in \mathbb{Q}_p$的阶。四项的阶分别为$3s$、$2 + 2s$、$3 + s$和$4$。对于$s \leq 1$，第一项小于其他各项；对于$s \geq 2$，最后一项较小。因此该和不等于$0$。
:::

::: solution exr:lhen-quartic-every-prime
在 $\mathbb{Q}$ 上对 $(x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2$ 在 $2$ 处使用 Eisenstein 判别法。模 $2$ 有 $x^4 + 1 = (x^2 + 1)^2$。设 $p$ 为奇数。如果 $-1$ 和 $2$ 不是模 $p$ 的平方，则它们的乘积 $-2$ 是平方。因此存在一个 $r$，使得 $r^2 = -1$、$2$ 或 $-2$，且在三种情况下
$$ x^4 + 1 = (x^2 + r)(x^2 - r) , \quad (x^2 + rx + 1)(x^2 - rx + 1) , \quad (x^2 + rx - 1)(x^2 - rx - 1) . $$
:::

::: solution exr:lhen-hyperbola
模 $p$ 时，该方程为 $xy = 0$，有 $2p - 1$ 个零点。导数为 $y$ 和 $x$，因此除 $(0, 0)$ 外所有零点都是光滑的。对于 $n \geq 2$，没有零点落在 $(0, 0)$ 上，因为此时 $xy$ 可被 $p^2$ 整除，而 $p$ 不是。所以由 @prop:lhen-smooth 可知，模 $p^n$ 下有 $2(p - 1)p^{n - 1}$ 个零点。该规则在 $(0, 0)$ 处失效，它上方有 $0$ 个零点，而不是 $p$ 个。
:::

::: solution exr:lhen-roots-power-series
它们是 $\mathbb{F}_q^\times$ 的元素。设 $\zeta^n = 1$，其中 $n = p^rm$ 且 $p \nmid m$。则 $(\zeta^m - 1)^{p^r} = \zeta^n - 1 = 0$，因此 $\zeta^m = 1$。由 @prop:lhen-roots-of-unity 可知，阶与 $p$ 互素的单位根恰好有 $q - 1$ 个。$q - 1$ 个常数就是这样的根。
:::

::: solution exr:lhen-accuracy
1. 由 @prop:lhen-newton，$\lvert \xi - a \rvert = \lvert f(a) \rvert/\lvert 2a \rvert = \lvert 2a \rvert\,t$。这就是 $n = 0$ 时的断言。这一步是 $a_{n + 1} = \frac12(a_n + u/a_n)$，其中 $u = \xi^2$，所以
$$ a_{n + 1} - \xi = \frac{(a_n - \xi)^2}{2a_n} . $$
我们有 $\lvert a_n - a \rvert < \lvert 2a \rvert \leq \lvert a \rvert$，所以 $\lvert a_n \rvert = \lvert a \rvert$。由归纳法得 $\lvert \xi - a_{n + 1} \rvert = \lvert 2a \rvert^2t^{2^{n + 1}}/\lvert 2a \rvert$。
2. 这里 $f(3) = 7$，$f'(3) = 6$，所以 $t = \frac17$，$\lvert \xi - a_n \rvert = 7^{-2^n}$。我们需要 $2^n \geq 100$，所以需要 $7$ 步。它们恰好给出 $128$ 个数字。第一步得到 $\frac{11}6$，其中 $(\frac{11}6)^2 - 2 = \frac{49}{36}$。
:::

::: solution exr:lhen-selmer-small
*素数 $2$.* 代入 $y = 0$, $z = 1$。方程 $3x^3 + 5 = 0$在模 $2$下有简单根 $1$。

*质数 $5$。* 令 $z = 0$，$y = 1$。模 $5$ 时，方程 $3x^3 + 4 = 0$ 有根 $3$，因为 $3 \cdot 27 + 4 = 85$。导数 $9 \cdot 9$ 模 $5$ 不为 $0$。

*质数$3$.* 代入$x = 0$，$z = 1$。对于$f(y) = 4y^3 + 5$和$a = 7$，我们有$f(7) = 1377 = 3^4 \cdot 17$和$f'(7) = 12 \cdot 49$。因此$\lvert f(7) \rvert_3 = 3^{-4} < 3^{-2} = \lvert f'(7) \rvert_3^2$，而@prop:lhen-newton给出一个根。

这个方程也有实数零点，且 $z = 0$，$x^3 = -\frac43y^3$。塞尔默证明，除了 $(0, 0, 0)$ 之外，它没有有理零点 [@selmer1951]。
:::

::: solution exr:lhen-selmer-large
由@prop:lhen-smooth可知，只需找到一个模$p$的零点，且该零点不同于$(0, 0, 0)$。若$x \neq 0$存在，则导数$9x^2$不为$0$，且$y$与$z$相似。

若$p \equiv 2 \pmod 3$，则$3$与$p - 1$互素，且$\mathbb{F}_p$中的每一个元素都是立方数。取$y = 1$、$z = 0$和$x^3 = -\frac43$。

设 $p \equiv 1 \pmod 3$，$n = \frac{p - 1}3$。假设两个系数 $3, 4, 5$ 位于 $C_0$ 的同一个陪集中，例如 $a$ 和 $b$。则 $-b/a$ 是立方，因为 $-1 = (-1)^3$。所以 $ax^3 + b = 0$ 有解，第三个坐标为 $0$。

现在设三个系数位于不同的陪集。我们需要 $u \in C_0$，$v \in C_1$，$w \in C_2$，且 $u + v + w = 0$。这样每一项都是系数乘以一个立方。除以 $u$，并用 $-1 \in C_0$。所以需要 $v \in C_1$，使 $v + 1 \in C_2$。

设$N_{ij}$为具有$v + 1 \in C_j$的$v \in C_i$的个数，下标对$3$取模。映射$v \mapsto -1 - v$给出$N_{ij} = N_{ji}$。映射$v \mapsto 1/v$给出$N_{ij} = N_{-i, j - i}$，因为$1 + \frac1v = \frac{v + 1}v$。所以
$$ N_{11} = N_{20} = N_{02} , \qquad N_{10} = N_{01} . $$
$N_{0j}$ 对 $j$ 求和为 $n - 1$，因为 $v = -1$ 被排除；而 $N_{1j}$ 的和为 $n$。所以
$$ N_{12} = n - N_{01} - N_{02} = N_{00} + 1 \geq 1 . $$
:::

::: solution exr:lhen-factor-digits
令 $G = g - g^*$，$H = h - h^*$。$g$ 和 $g^*$ 的次数相等，所以 $\deg G < \deg g$。我们有
$$ f - f^* = gH + h^*G . $$
设 $c$ 是 $G$ 或 $H$ 中绝对值最大的系数。情形 $c = 0$ 是平凡的。方程给出 $\lVert f - f^* \rVert \leq \lvert c \rvert$。假设不等式是严格的。除以 $c$ 并约化。用 $G_1, H_1 \in k[x]$ 表示 $G/c$ 和 $H/c$ 的约化，且两者不同时为 $0$，得到 $\bar gH_1 = -\bar hG_1$。由于 $\bar g$ 和 $\bar h$ 互素，$\bar g$ 整除 $G_1$。由次数 $G_1 = 0$，进而 $H_1 = 0$，矛盾。

所以 $f$ 模 $\pi^m$ 确定两个因式系数的全部 $m$ 位数字。它不能确定更多，因为下一位上 $g$ 的变化只改变 $f$ 的下一位。
:::

::: solution exr:lhen-liouville
设 $f(x) \in \mathbb{Z}[x]$ 非零，次数为 $d$，且 $f(\xi) = 0$；设 $C$ 为其系数绝对值之和。整数 $s_N$ 两两不同，所以当 $N$ 充分大时 $f(s_N) \neq 0$。在 $\mathbb{Z}_p$ 中，数 $s_N - \xi$ 整除 $f(s_N) - f(\xi) = f(s_N)$。所以 $p^{(N + 1)!}$ 整除 $f(s_N)$，且
$$ p^{(N + 1)!} \leq \lvert f(s_N) \rvert \leq C s_N^d \leq C(2p^{N!})^d $$
其中 $\mathbb{R}$ 取通常的绝对值。所以 $(N + 1)! - dN! = N!\,(N + 1 - d)$ 有界，这是不对的。
:::

::: solution exr:lhen-algebraic-series
1. $\mathbb{Q}((t))$ 中在 $\mathbb{Q}(t)$ 上代数的元素构成域 $K_0$，且 $t \in K_0$。环 $A$ 是它的赋值环，值群为 $\mathbb{Q}((t))$，剩余域为 $\mathbb{Q} \subset A$。设 $f(x) \in A[x]$ 为首一多项式，模 $t$ 有单根。它可提升为完备环 $\mathbb{Q}[[t]]$ 中的根。这个根在 $K_0$ 上代数，因此在 $\mathbb{Q}(t)$ 上代数，并属于 $A$。
2. 多项式 $x^2 - (1 + t)$ 模 $t$ 有单根 $1$，所以在 $A$ 中有根。假设 $e(t)$ 是代数元，它在 $\mathbb{Q}(t)$ 上的最小多项式为 $x^d + c_{d - 1}x^{d - 1} + \dots + c_0$。令 $x = e(t)$，并对 $e' = e$ 求导。再减去方程本身的 $d$ 倍。得到
$$ \sum_{i < d} \bigl( c_i' + (i - d)c_i \bigr)e^i = 0 . $$
次数 $d$ 是最小的，所以所有系数都是 $0$，且 $c_0' = dc_0$。这里 $c_0 \neq 0$，因为 $e \neq 0$。对于两个多项式的商，求导后分子与分母的次数差比原函数的小，否则导数为 $0$。所以 $c_0' = dc_0$ 不可能。
3. $t$ 中的多项式属于 $A$，$e(t)$ 的部分和收敛到 $e(t) \notin A$。第二个证明同 @prop:lhen-algebraic：$\mathbb{Q}(t)$ 可数，所以 $A$ 可数。环 $\mathbb{Q}[[t]]$ 不可数，而 $A$ 在其中稠密。
:::

::: solution exr:lhen-near-polynomials
*化为整系数。* 对 $f(x)$ 的每个系数 $a_i$，选择 $r \geq 0$，使 $p^{r(n - i)}a_i \in \mathbb{Z}_p$。当 $\lVert f - g \rVert \leq 1$ 时，这对 $g(x)$ 也成立。多项式 $p^{rn}f(x/p^r)$ 和 $p^{rn}g(x/p^r)$ 的根都乘以 $p^r$，它们的距离至多为 $\lVert f - g \rVert$。所以令 $f, g \in \mathbb{Z}_p[x]$。则 $\mathbb{Q}_p$ 中的所有根都在 $\mathbb{Z}_p$ 内。

*在根附近。* 设 $\xi_1, \dots, \xi_s$ 为 $f(x)$ 在 $\mathbb{Z}_p$ 中的根，设 $B_i$ 为圆盘 $\lvert x - \xi_i \rvert < \lvert f'(\xi_i) \rvert$。由 @prop:lhen-newton 可知，$\xi_i$ 是 $f(x)$ 在 $B_i$ 中的唯一根。两个相交的圆盘必嵌套，所以 $B_i$ 互不相交。设 $\delta$ 为最小的 $\lvert f'(\xi_i) \rvert$（若 $s = 0$ 则取 $1$），并令 $\lVert f - g \rVert < \delta^2$。则 $\lvert g'(\xi_i) \rvert = \lvert f'(\xi_i) \rvert \geq \delta$，$\lvert g(\xi_i) \rvert < \delta^2$。所以 $g(x)$ 在 $B_i$ 中恰有一个根。

*远离根处。* 集合 $\mathbb{Z}_p$ 去掉圆盘 $B_i$ 后是闭集，所以紧。若它为空，就完成了。否则 $\lvert f(x) \rvert$ 在它上面有最小值 $\mu > 0$。当 $\lVert f - g \rVert < \mu$ 时，多项式 $g(x)$ 在那里没有根。所以 $\varepsilon = \min(\delta^2, \mu)$ 就够了。

多项式$x^2$有一个根。在该根附近，$x^2 - p^{2r}$有两个根，而$x^2 - p^{2r + 1}$没有根。
:::

::: solution exr:lhen-no-compactness
1. $a \in C_m$ 是否成立只取决于 $a$ 模 $t$。所以 $C_m$ 及其补集都是类的并集，二者都是开集。没有整数对所有 $m$ 都满足 $\geq m$，所以交集为空。因此 $\mathcal{O}$ 不紧。在证明中，集合 $Z_m$ 仍是闭集、非空且嵌套，但模 $t^m$ 的类有无穷多个，最后一步失效。
2. 多项式$f$和$f'$在$\mathbb{Q}((t))$上互素。乘以一个公分母后，得到$u, v \in \mathcal{O}[x]$和一个非零的$c \in \mathcal{O}$，满足$uf + vf' = c$。选择$m$使得$\lvert t \rvert^m < \lvert c \rvert^2$，并选择$a \in \mathcal{O}$使得$\lvert f(a) \rvert \leq \lvert t \rvert^m$。于是$\lvert u(a)f(a) \rvert < \lvert c \rvert$，因此$\lvert f'(a) \rvert \geq \lvert v(a)f'(a) \rvert = \lvert c \rvert$。现在$\lvert f(a) \rvert < \lvert c \rvert^2 \leq \lvert f'(a) \rvert^2$，而@prop:lhen-newton给出一个根。
:::

::: solution exr:lhen-two-absolute-values
假设$K$不是可分闭域。则存在一个首一不可约可分多项式$g(x) \in K[x]$，其次数为$n \geq 2$。域$K$是无限的，因为它具有非平凡绝对值。设$h(x) = (x - c_1) \cdots (x - c_n)$，其中$c_i \in K$互不相同。我们对每个系数应用弱逼近（@thm:labs-weak-approximation）。对每个$\varepsilon > 0$，存在一个次数为$n$的首一多项式$f(x) \in K[x]$，满足
$$ \lVert f - g \rVert_1 < \varepsilon , \qquad \lVert f - h \rVert_2 < \varepsilon . $$

*第二个绝对值*。如同@exr:lhen-near-polynomials所示，我们将$x$替换为$x/b$，使用合适的$b \in K^\times$，并假设$h, f$的系数属于$\mathcal{O}_2$。我们有$h(c_1) = 0 \neq h'(c_1)$。如果$\varepsilon$很小，则$\lvert f'(c_1) \rvert_2 = \lvert h'(c_1) \rvert_2$且$\lvert f(c_1) \rvert_2 < \lvert f'(c_1) \rvert_2^2$。由@thm:lhen-henselian的第3部分可知，$f(x)$有一个根$\eta \in K$。

*第一个绝对值。* 再次我们可以假设 $g, f$ 的系数在 $\mathcal{O}_1$ 中。由于 $f(x)$ 是首一多项式，因此 $\eta \in \mathcal{O}_1$，且 $\lvert g(\eta) \rvert_1 = \lvert (g - f)(\eta) \rvert_1 < \varepsilon$。如同在 @exr:lhen-no-compactness 中，存在一个方程 $ug + vg' = c \neq 0$，其系数在 $u, v \in \mathcal{O}_1[x]$ 中。对于 $\varepsilon \leq \lvert c \rvert_1^2$，它给出 $\lvert g(\eta) \rvert_1 < \lvert g'(\eta) \rvert_1^2$。所以 $g(x)$ 在 $K$ 中有一个根，由 @thm:lhen-henselian 的第3部分可知。但 $g(x)$ 是不可约的，且次数至少为 $2$，矛盾。

域$\mathbb{Q}_p$不是可分闭域，因为$x^2 - p$不可约。所以，在相差等价的意义下，$p$进赋值是唯一使$\mathbb{Q}_p$完备的非平凡非阿基米德绝对值。阿基米德绝对值也不可能存在。由@thm:labs-archimedean可知，该域将同构于$\mathbb{R}$或$\mathbb{C}$。前者没有$1 - 4p$的平方根，后者有$x^2 - p$的根。施密特证明了该定理对完备域成立[@schmidt1933]。
:::

::: solution exr:lhen-compute-degree-twelve
模$3$、$5$和$7$时，约化有重因式。模$11$时没有重因式，它是$5$个不可约因式的乘积，次数分别为$1, 2, 2, 3, 4$：
$$ (x + 6)(x^2 + 4x + 8)(x^2 + x + 4)(x^3 - x + 3)(x^4 + x^2 + x + 2) . $$
这里$M = 30$，因此$\mathbb{Z}$上因式的所有系数都小于$32^{12} = 2^{60}$。我们需要$11^n > 2^{61}$，而$n = 18$是第一个满足条件的$n$。我们逐个检验提升后的因式。最后两个因式的提升结果仍为$x^3 - x + 3$和$x^4 + x^2 + x + 2$，且都能整除该多项式。前三个因式的提升结果中，系数至少$18$位。例如，第一个是
$$ x - 681982148453077202 , $$
它的常数项不能整除$30$。所以这三个因子中没有一个是$\mathbb{Z}$上的因式。如果它们的乘积有真因式，那么其中一个因子或另外两个因子的乘积就是该因式。在这两种情况下，三个因子中的一个都会整除。因此，只需进行$5$次检验，第三个因子就是商：
$$ (x^3 - x + 3)(x^4 + x^2 + x + 2)(x^5 + 2x^3 - x^2 + 5) . $$
:::

::: solution exr:lhen-lean-simple-root
Mathlib 中的定理`hensels_lemma`对$\mathbb{Z}_p$来说就是@prop:lhen-newton。它讨论的是`Polynomial.aeval`，在这里就是`Polynomial.eval`。

```lean
import Mathlib.NumberTheory.Padics.Hensel

open Polynomial

theorem simple_root_lifts (p : ℕ) [Fact p.Prime] (f : Polynomial ℤ_[p]) (a : ℤ_[p])
    (h0 : ‖f.eval a‖ < 1) (h1 : ‖f.derivative.eval a‖ = 1) :
    ∃ z : ℤ_[p], f.eval z = 0 ∧ ‖z - a‖ < 1 := by
  have h : ‖f.aeval a‖ < ‖f.derivative.aeval a‖ ^ 2 := by
    simpa [Polynomial.coe_aeval_eq_eval, h1] using h0
  obtain ⟨z, hz, hza, -⟩ := hensels_lemma h
  refine ⟨z, ?_, ?_⟩
  · simpa [Polynomial.coe_aeval_eq_eval] using hz
  · simpa [Polynomial.coe_aeval_eq_eval, h1] using hza
```
:::
