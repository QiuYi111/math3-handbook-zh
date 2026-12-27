---
title: $\pi$不是刘维尔数
---

分数能多接近$\pi$？对$\pi^2$，一个二重积分给出好的分数。我们使用
$$ \zeta(2) = \sum_{n=1}^{\infty}\frac{1}{n^2} = \frac{\pi^2}{6} = \iint_{[0,1]^2}\frac{dx\,dy}{1-xy} . $$ {#eq:dliu-zeta-integral}
和在N5中计算（@prop:res-basel）。积分在角点$(1, 1)$处是瑕积分，N2计算了它（@exr:mult-basel）。在本节中，$d_n$是$1, 2, \dots, n$的最小公倍数，且
$$ \delta = \Bigl(\frac{\sqrt5-1}{2}\Bigr)^5 = 0.0901\ldots, \qquad \log\frac1\delta = 2.4060\ldots $$

::: theorem thm:dliu-beukers (布克斯크为$\zeta(2)$构造的分数) {lean="none: not in Mathlib"}
对$n \geq 1$，令$b_n = \sum_{k=0}^{n}\binom nk^2\binom{n+k}k$。存在有理数$a_n$，满足$d_n^2a_n \in \mathbb{Z}$，且
$$ \bigl\lvert b_n\zeta(2) - a_n\bigr\rvert^{1/n} \to \delta \quad (n \to \infty), \qquad 1 \leq b_n \leq \varphi\,\delta^{-n}, \qquad \varphi = \frac{1+\sqrt5}{2} . $$
$b_n\zeta(2) - a_n$这个数具有$(-1)^n$的符号，因此它不是$0$。
:::

::: proof
函数。设
$$ P_n(x) = \frac{1}{n!}\frac{d^n}{dx^n}\bigl(x^n(1-x)^n\bigr) = \sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}kx^k . $$ {#eq:dliu-legendre}
这是一个勒让德多项式，已移至$[0, 1]$。设
$$ I_n = \iint_{[0,1]^2}\frac{P_n(x)(1-y)^n}{1-xy}\,dx\,dy . $$ {#eq:dliu-beukers}
被积函数的绝对值至多是一个常数乘以$\frac{1}{1-xy}$，所以这个瑕积分存在。

值。设$r, s \geq 0$。对$K \geq 1$，$x^ry^s\frac{1-(xy)^K}{1-xy}$在正方形上的积分是$\sum_{k<K}\frac{1}{(k+r+1)(k+s+1)}$。由@eq:dliu-zeta-integral，其余部分至多为$\iint\frac{(xy)^K}{1-xy} = \zeta(2) - \sum_{k<K}\frac{1}{(k+1)^2}$，且趋于$0$。所以
$$ \iint_{[0,1]^2}\frac{x^ry^s}{1-xy}\,dx\,dy = \sum_{k=0}^{\infty}\frac{1}{(k+r+1)(k+s+1)} . $$
对$r = s$，这是$\zeta(2) - \sum_{i=1}^{r}\frac{1}{i^2}$。对$r > s$，这是望远镜和，值为$\frac{1}{r-s}\sum_{i=s+1}^{r}\frac1i$；对$r < s$，交换$r$和$s$。若$r, s \leq n$，则$i$和$\lvert r-s\rvert$都整除$d_n$。所以$d_n^2$乘以每个有限和都是整数。现在把$P_n(x)(1-y)^n$展开成幂级数。满足$r = s = k$的项的系数是$(-1)^k\binom nk\binom{n+k}k \cdot (-1)^k\binom nk$。它们合起来给出$b_n\zeta(2)$减去一个有理数。因此$I_n = b_n\zeta(2) - a_n$，其中$d_n^2a_n \in \mathbb{Z}$。

大小。对固定的$y \in [0, 1)$，关于$x$分部积分$n$次。边界项为$0$，因为$x^n(1-x)^n$在$0$和$1$处有$n$阶零点。$\frac{1}{1-xy}$的$n$阶导数是$\frac{n!\,y^n}{(1-xy)^{n+1}}$。所以
$$ I_n = (-1)^n\iint_{[0,1]^2}w(x, y)^n\frac{dx\,dy}{1-xy}, \qquad w(x, y) = \frac{x(1-x)y(1-y)}{1-xy} . $$ {#eq:dliu-positive-integral}
被积函数在正方形内部为正，由此得到符号。

$w$的最大值。设$xy = v^2$，其中$0 < v < 1$。则$x + y \geq 2v$，所以$(1-x)(1-y) = 1 - (x+y) + v^2 \leq (1-v)^2$，且
$$ w(x, y) \leq \frac{v^2(1-v)^2}{1-v^2} = \frac{v^2(1-v)}{1+v} . $$
右边的对数导数是$\frac2v - \frac{2}{1-v^2}$。它在$1 - v^2 = v$的根$v_0 = \frac{\sqrt5-1}{2}$处由正变负。在那里$1 - v_0 = v_0^2$，且$1 + v_0 = 1/v_0$，所以最大值是$v_0^5 = \delta$，并且$w$在$x = y = v_0$处取到它。

极限。由@eq:dliu-positive-integral，$\lvert I_n\rvert \leq \delta^n\zeta(2)$。对于另一个方向，设$0 < \eta < \delta$。因为$w$连续，所以在$(v_0, v_0)$附近的一个小正方形上$w > \delta - \eta$。设$E$是它的面积。当$\frac{1}{1-xy} \geq 1$时，得到$\lvert I_n\rvert \geq (\delta-\eta)^nE$。所以$\lvert I_n\rvert^{1/n}$至多为$\delta\,\zeta(2)^{1/n}$，至多为$(\delta-\eta)E^{1/n}$。$n \to \infty$的极限是$\delta$和$\delta - \eta$，而$\eta$是任意的。

*分母。* 设 $t > 1$ 和 $u = t^{-2}$。在三个正项和的乘积中，只保留$k$相等的项：
$$ b_n = \sum_{k=0}^{n}\binom nkt^k \cdot \binom nkt^k \cdot \binom{n+k}ku^k \leq (1+t)^n(1+t)^n(1-u)^{-n-1} . $$
对$t = \varphi$，有$1 + t = \varphi^2$和$1 - u = 1/\varphi$。所以$b_n \leq \varphi^{4n}\varphi^{n+1} = \varphi\,\delta^{-n}$。项$k = 0$给出$b_n \geq 1$。
:::

@fig:dliu-beukers说明了为什么对于大的$n$，只有$w$的最大值才重要。

::: figure fig:dliu-beukers {fig=t8-dliu-beukers width=0.95}
单位正方形上的被积函数$w^n/(1-xy)$，其中$n = 1$和$n = 5$。图中的曲线是该函数最小上界的等值线$0.2$、$0.4$、$0.6$和$0.8$。当$n = 1$时，这个上界的值在角点$(1, 1)$处取到。当$n$很大时，质量集中在$(v_0, v_0)$附近，其中$v_0 = 0.618\ldots$
:::

::: example ex:dliu-zeta-fractions (最初的分数)
数$b_0, \dots, b_4$为$1, 3, 19, 147, 1251$。当$n = 1, \dots, 4$时，分数$a_n/b_n$为
$$ \frac53, \qquad \frac{125}{76}, \qquad \frac{8705}{5292}, \qquad \frac{10975}{6672} . $$
它们与$\zeta(2) = 1.644934\ldots$的距离约为$0.022$、$0.00020$、$0.0000017$和$0.000000014$。每步大约多准确两个小数位。
:::

## 最小公倍数

数字$a_n$不是整数，而$d_n^2$使其成为整数。$d_n$有多大？根据定义，$\log d_n = \psi(n)$与切比雪夫函数$\psi(x) = \sum_{p^k \leq x}\log p$（@def:cheb-theta-psi，@exr:cheb-lcm）有关。

::: lemma lem:dliu-lcm (切比雪夫上界) {lean="none: Mathlib has only weaker bounds for the functions of Chebyshev"}
存在一个绝对常数$C$，使得对所有实数$x \geq 2$
$$ \psi(x) \leq 1.1056\,x + C\log^2x . $$
特别是 $d_n \leq e^{1.1056n + C\log^2n}$ 对于 $n \geq 2$。
:::

::: proof
对于$x > 0$设$T(x) = \log(\lfloor x\rfloor!)$。在$\lfloor x\rfloor!$中，素数$p$的指数为$\sum_k\lfloor x/p^k\rfloor$（@thm:cheb-legendre-formula）。由于$\lfloor x/p^k\rfloor$统计了具有$p^k \leq x/j$的$j \geq 1$，我们得到$T(x) = \sum_{j \geq 1}\psi(x/j)$。切比雪夫的组合是
$$ T(x) - T\bigl(\tfrac x2\bigr) - T\bigl(\tfrac x3\bigr) - T\bigl(\tfrac x5\bigr) + T\bigl(\tfrac x{30}\bigr) = \sum_{j=1}^{\infty}\varepsilon_j\,\psi\bigl(\tfrac xj\bigr) . $$ {#eq:dliu-chebyshev}
这里，$\varepsilon_j$等于$1$减去$j$的素因子$2, 3, 5$的个数；若$30 \mid j$，再加上$1$。它只取决于$j$模$30$的余数。当$j = 1, 7, 11, 13, 17, 19, 23, 29$时，它为$1$；当$j = 6, 10, 12, 15, 18, 20, 24, 30$时，它为$-1$；对其余的$j \leq 30$，它为$0$。所以非零的符号交替出现：$j = 1$处取$1$，$6$处取$-1$，$7$处取$1$，$10$处取$-1$，依此类推。函数$\psi$不递减。因此，@eq:dliu-chebyshev中的和至少为$\psi(x) - \psi(x/6)$。

对于$T$的大小设为$y \geq 1$，并将$\sum_{k \leq y}\log k$与$\int_1^y\log u\,du = y\log y - y + 1$进行比较。它们的差至多为$\log y$，所以$\lvert T(y) - y\log y + y\rvert \leq 1 + \log y$。设$x \geq 30$，并将其用于五个项中。由于$1 - \frac12 - \frac13 - \frac15 + \frac1{30} = 0$，项$x\log x$和$x$相互抵消。这留下
$$ \psi(x) - \psi\bigl(\tfrac x6\bigr) \leq A_0x + 5(1+\log x), \qquad A_0 = \frac{\log2}2 + \frac{\log3}3 + \frac{\log5}5 - \frac{\log30}{30} = 0.92129\ldots $$

这对每一个实数$x \geq 30$都成立。当该数至少为$30$时，将其应用于$x, x/6, x/36, \dots$。最多有$1 + \log x$步，最后的数小于$30$。将这些不等式相加：
$$ \psi(x) \leq A_0x\Bigl(1 + \frac16 + \frac1{36} + \dots\Bigr) + 5(1+\log x)^2 + \psi(30) . $$
几何级数的和为$\frac65$，且$\frac65A_0 = 1.10555\ldots < 1.1056$。当$x \geq 2$时，其余各项至多为$C\log^2x$；当$2 \leq x < 30$时，$\psi(x) \leq \psi(30)$也至多为这个数。
:::

根据质数定理 $\frac1n\log d_n \to 1$。@fig:dliu-lcm与此相符，但我们的证明并不需要它。

::: figure fig:dliu-lcm {fig=t8-dliu-lcm width=0.85}
$\frac1n\log d_n$的值对应$n \leq 400$，在切比雪夫常数$0.92129$和$1.10555$之间的线段上。最大值为$1.0388\ldots$，出现在$n = 113$处。
:::

## $\pi^2$的指数

::: theorem thm:dliu-pi-squared (一个量度$\pi^2$) {lean="none: not in Mathlib"}
数 $\pi^2$是无理数，且 $\mu(\pi^2) \leq 24.7$。
:::

::: proof
*整数。* 我们需要一个基底 $r$ 作为上下界。$d_n^2$ 的大小并不确切已知，因此我们将其填满。设 $D = 2.2112$ 和
$$ k_n = \bigl\lceil e^{Dn}/d_n^2\bigr\rceil, \qquad e^{Dn} \leq k_nd_n^2 \leq e^{Dn} + d_n^2 . $$
由@lem:dliu-lcm，$d_n^2 \leq e^{Dn + 2C\log^2n}$，可知$k_nd_n^2 = e^{Dn(1+o(1))}$。数字$k_nd_n^2b_n$和$k_nd_n^2a_n$是整数。

*引理.* 写出 $\Lambda = \log(1/\delta) = 2.40605\ldots$ 由 @thm:dliu-beukers，
$$ \bigl\lvert k_nd_n^2b_n\zeta(2) - k_nd_n^2a_n\bigr\rvert = e^{-(\Lambda-D)n(1+o(1))}, \qquad k_nd_n^2b_n \leq e^{(\Lambda+D)n(1+o(1))} . $$
由于$D < \Lambda$，@lem:dliu-sequence适用于$r = e^{-(\Lambda-D)}$和$R = e^{\Lambda+D}$。所以$\zeta(2)$是无理数，且
$$ \mu(\zeta(2)) \leq 1 + \frac{\Lambda+D}{\Lambda-D} = 24.695\ldots $$

从$\zeta(2)$到$\pi^2$。若$\lvert\zeta(2) - \frac pq\rvert > cq^{-\nu}$对所有$p$和$q \geq 1$成立，则$\lvert\pi^2 - \frac pq\rvert = 6\lvert\zeta(2) - \frac{p}{6q}\rvert > 6c\,(6q)^{-\nu}$。因此由@prop:dliu-measure-exponent得$\mu(\pi^2) \leq \mu(\zeta(2))$。
:::

@fig:dliu-two-bounds展示了$\zeta(2)$的无理数性，无需借助引理。如果$\zeta(2)$的分母是$q$，那么对于每一个$n$，$d_n^2\lvert b_n\zeta(2) - a_n\rvert$至少为$1/q$。但它的值趋向于$0$。

::: figure fig:dliu-two-bounds {fig=t8-dliu-two-bounds width=0.85}
$d_n^2\lvert b_n\zeta(2) - a_n\rvert$的对数对于$n \leq 24$（点），其上界为$\log(d_n^2\delta^n\zeta(2))$，若$\zeta(2)$的分母为$q = 1000$，则下界为$-\log q$。在$n = 10$处，上界小于$-\log q$，这是不可能的。
:::

::: corollary cor:dliu-pi-measure (一个量度$\pi$) {lean="none: not in Mathlib"}
数 $\pi$不是刘维尔数，且 $\mu(\pi) \leq 49.4$。
:::

::: proof
设 $\nu > 24.7$。由 @prop:dliu-measure-exponent可知，存在 $c > 0$，对所有 $P$ 和 $Q \geq 1$均有 $\lvert\pi^2 - P/Q\rvert > cQ^{-\nu}$。取 $p/q$，满足 $\lvert\pi - p/q\rvert < 1$。则 $\lvert\pi + p/q\rvert < 8$，且有 $P = p^2$ 和 $Q = q^2$。
$$ \Bigl\lvert\pi - \frac pq\Bigr\rvert = \frac{\lvert\pi^2 - p^2/q^2\rvert}{\lvert\pi + p/q\rvert} > \frac{c}{8q^{2\nu}} . $$
对于其他分数，误差至少为$1$。因此，$\pi$对每个$\nu > 24.7$和$\mu(\pi) \leq 49.4$的无理数度量指数为$2\nu$。
:::

::: remark rem:dliu-pnt (利用素数定理)
素数定理在T1中未加证明（@rem:cheb-pnt）。它给出$d_n = e^{n(1+o(1))}$。然后$d_n^2b_n$和$d_n^2a_n$无需因子$k_n$，而$D = 2$给出$\mu(\pi^2) \leq 1 + \frac{\Lambda+2}{\Lambda-2} \leq 11.86$。$\pi$本身的最好已发表界是$\mu(\pi) \leq 7.1033$，由Zeilberger和Zudilin [@zeilbergerzudilin2020]得到。2026年的一篇预印本声称$\mu(\pi) = 2$[@openai2026h]。该结果未经同行评审。
:::

::: check chk:dliu-zeta-two
1. 为什么@thm:dliu-pi-squared的证明需要$\lvert I_n\rvert^{1/n}$的极限，而不仅仅是一个上界？
2. 由@eq:dliu-beukers结合$P_1(x) = 1 - 2x$计算$I_1 = 3\zeta(2) - 5$。
3. 为何$2 \cdot 1.1056 < 2.4060$很重要？
:::
