---
title: 答案与解法
---

## 自我检测

::: answer chk:lpos-opening
1. 有$3^3 = 27$个元素。现在$t^3 + t = t(t^2 + 1)$，且$t^2 + 1$是不可约元。根据中国剩余定理，有$(3 - 1)(9 - 1) = 16$个单位。
2. 由唯一分解，$f = ct^n$，其中$c \in \mathbb{F}_5^\times$，$n \in \mathbb{Z}$。类似地有$\pm5^n$。
3. 例如 $a = t^p$。$\sum a_it^i$ 的导数是 $\sum ia_it^{i - 1}$。当 $a_i = 0$ 对所有满足 $p \nmid i$ 的 $i$ 成立时，它恰好是 $0$。因此，这些是 $t^p$ 中的多项式。
:::

::: answer chk:lpos-places
1. 在$\mathbb{F}_5$上我们有 $t^3 + t = t(t^2 + 1) = t(t + 2)(t + 3)$。所以 $t$、$t + 2$、$t + 3$和$\infty$是分歧的。
2. $g$的素因子只能是$t$，且其次数必须为奇数。所以$g = ct$。不计平方因子，$c$有两种选择，得到$F(\sqrt t)$和$F(\sqrt{ct})$，其中$c$不是平方。
3. @thm:lext-tensor 要求 $x^2 - g$ 是可分的。$x^2 - u$ 中的 Hensel 引理要求 $2$ 在剩余域中不为 $0$。当 $q$ 为偶数时，两者都不成立。
:::

::: answer chk:lpos-artin-schreier
1. $t^{-9}$项移至$t^{-3}$，得到$2t^{-3}$。此式再移至$2t^{-1}$。约化形式为$2t^{-1} + 2$。断裂点为$1$，指数为$2 \cdot 2 = 4$。
2. 满足$m \leq 2$的约化元素为$j + a_1t^{-1} + a_2t^{-2}$，共有$27$个。我们舍去$0$。元素$a$和$-a$生成相同的域。因此共有$\frac{26}2 = 13$个扩张。
3. 是的。元素$t$只含$t$的正幂，因此它属于$\wp(K)$，且两边的右端属于同一类。
:::

::: answer chk:lpos-reciprocity
1. 然后 $\frac{q - 1}2$ 是偶数，且 $\left(\frac PQ\right) = \left(\frac QP\right)$ 对所有 $P$ 和 $Q$ 成立。
2. 模 $t$时，该多项式为 $1$，因此第一个符号是 $1$。互反律在 $q = 5$处给出符号 $+$，所以第二个符号也是 $1$。判别式为 $1 - 4 = -3 = 2$，且 $2$不是模 $5$的平方。因此 $t^2 + t + 1$不可约。
3. 对于 $P \neq t$ 我们有 $\left(\frac tP\right) = (-1)^{\deg P}\left(\frac Pt\right) = (-1)^{\deg P}\chi(P(0))$。在 $\mathbb{F}_3$ 中，右边为 $1$ 当且仅当 $P(0) = (-1)^{\deg P}$。对于 $P = t$，$t$ 的类是 $0$，这是一个平方。
:::

::: answer chk:lpos-zeta
1. $N_1 = 2$，$N_2 = 1$。由$8 = 2 + 3N_3$得$N_3 = 2$，其中多项式为$t^3 + t + 1$和$t^3 + t^2 + 1$。由$16 = 2 + 2 + 4N_4$得$N_4 = 3$。
2. 由@eq:lpos-count，$nN_n = q^n - \sum dN_d$，其中求和取遍除数$d < n$。此处$0 \leq dN_d \leq q^d$，且$d \leq \frac n2$。当$j \leq \frac n2$时，幂$q^j$的和至多为$2q^{n/2}$，因为$q \geq 2$。若$q^{n/2} > 2$，左边为正。其余情形为$n = 1$和$q^n = 4$时$n = 2$，此时$N_1 = q$且$N_2 = 1$。
3. 对于 $g = t$，$L$ 的次数最多为 $0$，因此是 $L(u, t) = 1$。对于 $g = c$，其符号由 @eq:lpos-constant 得到 $(-1)^{\deg a}$，再得到 $L(u, c) = \sum q^n(-u)^n = \frac1{1 + qu}$。这不是一个多项式。
:::

::: answer chk:lpos-carlitz
1. 我们有 $C_{t^2}(x) = t(tx + x^3) + (tx + x^3)^3 = t^2x + (t + t^3)x^3 + x^9$。所以 $C_{t^2 + 1}(x) = (t^2 + 1)x + t(t^2 + 1)x^3 + x^9 \equiv x^9$模 $t^2 + 1$。
2. 由$C_P(x) = (t - c)x + x^q$可知，$\Lambda_P$由$0$以及$x^{q - 1} = -(t - c)$的$q - 1$个根组成。域$F(\Lambda_P) = F(\sqrt[q - 1]{-(t - c)})$是一个 Kummer 扩张，因为$\mathbb{F}_q$包含了$q - 1$次单位根。
3. 积是 $\lambda^3(t + \lambda)(t + 1 + \lambda) = \lambda^3(\lambda^2 + \lambda + t^2 + t) = \lambda^3(\lambda^2 + \lambda + P + 1)$。加上 $\lambda^3 = P(\lambda + 1)$ 后，变成 $P$ 倍
$$ (\lambda + 1)(\lambda^2 + \lambda + P + 1) = \lambda^3 + P\lambda + P + 1 = 1 . $$
所以乘积是 $P$。
:::

::: answer chk:lpos-c2
1. 非零元素的平方为 $1$。因此，若各项中没有一个非零，或三个都非零，则和为 $0$。这给出 $1 + 8 = 9$ 个零点，且 $9$ 能被 $3$ 整除。
2. 这个条件是$3(3N + 5) < 10(N + 1)$，所以$N > 5$，而$N = 6$就足够了。
3. 形式$N_{\ell/k}(x) - ay^d$有$d + 1 > d$个变量，因此存在非平凡零点$(x, y)$。若$y = 0$，则$N_{\ell/k}(x) = 0$且$x = 0$，矛盾。所以$y \neq 0$，而$a$是$\frac xy$的范数。
:::

::: answer chk:lpos-terjanian
1. 这些值是$-1$、$1 - 2 = -1$、$3 + 3 - 3 = 3$和$-1 + 3 - 3 = -1$。它们都模$4$同余于$3$。
2. 在$\mathbb{Q}_2$上它没有零点。我们已证明，在每个奇数项所在点处，$f \not\equiv 0 \pmod 4$。在$\mathbb{R}$上它有一个零点：在非零点处，$f$的值为$-1$和$3$。我们用一条不经过$0$的路径连接这两个点，并应用介值定理。
3. 不对。次数为$2$的形式$x_1^2 + \dots + x_n^2$对每个$n$都只有平凡零点。
:::

::: answer chk:lpos-computing
1. $t^{-8}$项移至$t^{-4}$并在那里抵消。$t^{-6}$项移至$t^{-3}$。结果是$t^{-5} + t^{-3}$，断裂点为$5$，指数为$6$。
2. 次数$2$和$3$给出符号$+$。模$t^2 + t + 2$时有$t^2 = 2t + 1$和$t^3 = 2t^2 + t = 2t + 2$，因此另一个多项式变为$4t + 3 = t$。次数$1$和$2$再次给出符号$+$。模$t$时，多项式$t^2 + t + 2$是$2$，且$\chi(2) = -1$。因此该符号为$-1$。
3. 解的个数是 $5 + a_1$。因此最大的数是 $9$，最小的数是 $1$。
:::

## 练习题

::: solution exr:lpos-reduce
$t^{-4}$项移至$t^{-2}$并在那里抵消。$t$项属于$\wp(K)$。因此约化形式为$0$，方程的根在$K$中。

对于$z = \sum_{n \geq 0} t^{2^n}$我们有$z^2 = z - t$，所以$z^2 + z = t$。再进一步$\wp(t^{-2}) = t^{-4} + t^{-2}$。因此解为$y = t^{-2} + t + t^2 + t^4 + t^8 + \cdots$和$y + 1$。
:::

::: solution exr:lpos-splitting
$t^2 + 2$在$0, 1, 2, 3, 4$处的值为$2, 3, 1, 1, 3$。$\mathbb{F}_5^\times$中的平方是$1$和$4$。因此，$t - 2$和$t - 3$处分裂，而$t$、$t - 1$和$t - 4$是惰性的。次数为偶数，且首项系数为$1$，所以$\infty$分裂。次数为$1$的素位都不是分歧的，因为不存在根。

系数$a_1$是符号的和，$2 - 3 = -1$。$L$的次数最多为$1$。所以$L(u, t^2 + 2) = 1 - u$，与@prop:lpos-zeta的第2部分一致。
:::

::: solution exr:lpos-symbol
*互反性。* 模 $t^2 + t + 2$ 有 $t^2 + 1 \equiv -t - 1 = -(t + 1)$。常数 $-1$ 是模一个偶次多项式的平方。次数 $1$ 和 $2$ 给出符号 $+$。在 $t = -1$ 处，$t^2 + t + 2$ 的值为 $2$，且 $\chi(2) = -1$。因此该符号为 $-1$。

*含九个元素的域。* 设 $t^2 = 2t + 1$。则 $t^2 + 1 = 2t + 2$。它的平方是 $t^2 + 2t + 1 = t + 2$，此式的平方是 $t^2 + 4t + 4 = 3t + 2 = -1$。所以四次方是 $-1$，由欧拉准则可知该符号为 $-1$。
:::

::: solution exr:lpos-ct2
由$C_{t^{n + 1}}(x) = t\,C_{t^n}(x) + C_{t^n}(x)^q$得
$$ \begin{aligned} C_{t^2}(x) &= t^2x + (t + t^q)x^q + x^{q^2} , \\ C_{t^3}(x) &= t^3x + (t^2 + t^{q + 1} + t^{2q})x^q + (t + t^q + t^{q^2})x^{q^2} + x^{q^3} . \end{aligned} $$
对于$q = 2$我们加上$C_t(x) = tx + x^2$和$x$。结合$P = t^3 + t + 1$，这得到
$$ C_P(x) = Px + (t^4 + t^3 + t^2 + 1)x^2 + (t^4 + t^2 + t)x^4 + x^8 . $$
内项系数是$(t + 1)P$和$tP$。
:::

::: solution exr:lpos-count
1. 次数为$2$的可分扩张是循环的。对于$p = 2$，唯一的$i \in \mathbb{F}_2^\times$是$1$。因此由@thm:lpos-artin-schreier可知，这些扩张对应于约化元素$a \neq 0$。若间隙至多为$m$，则常数有两种选择，每个不超过$m$的奇数阶也有两种选择。这些阶的个数是$\lceil \frac m2 \rceil$。因此共有$2^{1 + \lceil m/2 \rceil} - 1$个扩张。
2. 对于偶数$m$不存在。对于奇数$m$，$t^{-m}$的系数为$1$，常数及其他$\frac{m - 1}2$个系数是自由的。这给出了$2^{(m + 1)/2}$个扩张。
3. 指数是 $d(L) = m + 1$ 乘以 @eq:lpos-different，因此该项是 $2^{-(d(L) - 1)} = 2^{-m}$。所有奇数 $m$ 的和是
$$ \sum_{m \text{ odd}} 2^{\frac{m + 1}2} \cdot 2^{-m} = \sum_{m \text{ odd}} 2^{\frac{1 - m}2} = 1 + \frac12 + \frac14 + \dots = 2 . $$
:::

::: solution exr:lpos-two-types
多项式$x^p - t$是艾森斯坦多项式，因此$K(\Pi)$完全分歧，次数为$p$，且$\Pi$是一致化元。元素$t^{-1}$已约化，因此$K(y)$完全分歧，次数为$p$，间隙为$1$。其中$v_L(y) = -1$，且$\Pi' = \frac1y$是一致化元。

- *自同构。* 在$K(\Pi)$中，多项式$x^p - t = (x - \Pi)^p$只有一个根。因此，关于$K$的自同构只有恒等映射。域$K(y)$是循环域，且有$p$个自同构。
- *迹.* $K(\Pi)/K$不可分离，因此迹是映射 $0$。$K(y)/K$可分离，因此迹在 $K$上是线性的，而非在 $0$上是线性的。它的像为 $K$。
- *幂级数。* 在第一个域中，$t = \Pi^p$。在第二个域中，$t = \frac1{y^p - y} = \frac{\Pi'^p}{1 - \Pi'^{p - 1}} = \Pi'^p(1 + \Pi'^{p - 1} + \Pi'^{2(p - 1)} + \cdots)$。

这两个域都同构于$\mathbb{F}_p((X))$。它们在$K$上不同构，因为其中一个在$K$上可分，而另一个不可分。区别仅在于嵌入$K$的级数不同。$\Pi^p$的导数是$0$，而第二个级数的导数不是。
:::

::: solution exr:lpos-minus-one
1. $-1 = 1 = 1^2$，所以 $s = 1$。
2. 由Hensel引理，$-1$在$K$中是平方，当且仅当它在$\mathbb{F}_q$中是平方。条件$q \equiv 1 \pmod 4$成立，于是$s = 1$。设$q \equiv 3 \pmod 4$。由@cor:lpos-common-zero，存在$x, y, z \in \mathbb{F}_q$，不全为$0$，满足$x^2 + y^2 + z^2 = 0$。由于$-1$不是平方，$z \neq 0$。因此对某个$a, b \in \mathbb{F}_q$有$a^2 + b^2 = -1$，其中有一个不为$0$，设为$a$。将$b$提升为任意$b' \in \mathcal{O}_K$，由Hensel引理，$-1 - b'^2$在$K$中是平方。所以$s = 2$。
3. 一个值为 $-1$ 的三个平方之和会给出 $x^2 + y^2 + z^2 + w^2$ 在 $\mathbb{Q}_2$ 中的非平凡零，从而在 $\mathbb{Z}_2^4$ 中得到一个本原零。模 $8$ 的平方是 $0$、$1$ 和 $4$。奇数项的个数必须是偶数。当有两项奇数时，和模 $8$ 为 $2$ 或 $6$，当有四项奇数时，和为 $4$。因此模 $8$ 和 $s \geq 4$ 均不存在本原零。数 $-7$ 模 $8$ 等于 $1$，因此为 $-7 = w^2$ 加上 $w \in \mathbb{Z}_2$。然后是 $-1 = 4 + 1 + 1 + w^2$，以及 $s = 4$。
4. 设$\zeta = \zeta_3$。则$-1 = \zeta + \zeta^2 = (\zeta^2)^2 + \zeta^2$，因为$\zeta^4 = \zeta$。若$-1$是平方，该域将是$\mathbb{Q}_2(i)$。但此域在$\mathbb{Q}_2$上分歧，而$\mathbb{Q}_2(\zeta_3)$不分歧。所以$s = 2$。
:::

::: solution exr:lpos-l-small
根据@prop:lpos-zeta的第一部分，$L$的次数最多为$\deg g - 1$，常数项是$1$。对于次数$1$的情况，得到$L(u, g) = 1$。对于次数$2$的情况，该多项式的形式为$1 + a_1u$，且能被$1 - \chi(c)u$整除。因此$L(u, g) = 1 - \chi(c)u$。

解的个数是$1 + \chi(g(x))$的和，即为$q + a_1 = q - \chi(c)$。
:::

::: solution exr:lpos-carlitz-infinity
我们有$C_t(x) = tx + x^q$，所以$\lambda^{q - 1} = -t$。因此$F(\lambda) = F(\sqrt[q - 1]{-t})$，且它也等于$\mathbb{F}_q(\lambda)$。对于$q = 2$，它是$F$。一般地，多项式$x^{q - 1} + t$在$t$处是艾森斯坦多项式，所以$t$完全分歧。

在$\infty$处，元素$\frac1t$是一个统一生成元，且$\frac1\lambda$是$x^{q - 1} + \frac1t$的根。这是一个关于$F_\infty$的艾森斯坦多项式。因此，$\infty$完全分岔，其分岔指数为$e = q - 1$。它与$p$互素，故分岔是良分岔的。整个伽罗瓦群$\mathbb{F}_q^\times$包含$\lambda \mapsto c\lambda$，属于地方$\infty$。

对于$\mathbb{Q}(\zeta_p)$且$p$为奇数时，实数点的群由恒等变换和共轭$\zeta \mapsto \zeta^{-1}$组成。在$(\mathbb{Z}/p)^\times$中，这表现为$\{\pm1\}$。在两种情况下，我们得到环的单位元，即$\mathbb{Z}^\times$和$A^\times$。
:::

::: solution exr:lpos-warning
1. $z$的范数是其共轭$z^{q^i} = \sum x_j\omega_j^{q^i}$与$0 \leq i < d$的乘积。这是$d$个关于$x_j$的线性形式的乘积，是一个次数为$d$的型。它的系数在$a \mapsto a^q$下不变，因此属于$\mathbb{F}_q$。$z \neq 0$的范数不是$0$，所以仅有平凡零点。
2. 范数映射$\mathbb{F}_{q^d}^\times \to \mathbb{F}_q^\times$是$z \mapsto z^{(q^d - 1)/(q - 1)}$，且是满射，因为$\mathbb{F}_{q^d}^\times$是阶为$q^d - 1$的循环群。因此有$\frac{q^d - 1}{q - 1} = 1 + q + \dots + q^{d - 1}$个零点。这等于$1$模$p$。这里次数$d$等于变量的个数，所以@thm:lpos-chevalley-warning中的假设不能减弱。
3. 我们将变量分成大小为$d_1, \dots, d_m$的块，并把$f_i$取为第$i$块中变量的$\mathbb{F}_{q^{d_i}}$的范数形式。如果所有$f_i$都为$0$，则所有块都为$0$。
:::

::: solution exr:lpos-frobenius
1. 模$Q$，多项式$C_P(x)$的导数为$P \not\equiv 0$。因此在$\ell$的代数闭包中，它有$q^d$个不同的零点，其中$d = \deg P$。在$M$中，我们有$C_P(x) = \prod (x - \lambda)$，其中$\lambda \in \Lambda_P$。我们在$w$处约化，$\lambda$的类就是这些零点。所以它们互不相同。
2. 由@lem:lpos-carlitz的第3部分对$Q$可得$C_Q(\lambda) \equiv \lambda^{\lvert Q \rvert}$在$w$处。由$\varphi$的选择也可得$\varphi(\lambda) \equiv \lambda^{\lvert Q \rvert}$。$\varphi(\lambda)$和$C_Q(\lambda)$均在$\Lambda_P$中且属于同一类。由第1部分可知二者相等。所以$\varphi = \sigma_Q$。
3. 位置$Q$不分歧，因此保持$w$的自同构群同构于$\operatorname{Gal}(\ell/(A/Q))$（@thm:lext-decomposition）。它由$\varphi$生成，阶为$f$。由@thm:lpos-carlitz，$\sigma_Q$的阶等于$Q$在$(A/P)^\times$中的阶。所以$Q$上方的所有位置都有$f = 1$，当且仅当$Q \equiv 1 \pmod P$。这是$\mathbb{Q}(\zeta_p)$中素数$\ell \equiv 1 \pmod p$的类比。
:::

::: solution exr:lpos-reciprocity-again
1. 模$P$的每个非零类都可唯一地写成$cb$，其中恰有一个$c \in \mathbb{F}_q^\times$和一个次数小于$d$的首一$b$。设$s = \frac{q^d - 1}{q - 1}$为这些$b$的个数。$C_P(x)$的非零零点为$c\,C_b(\lambda)$。由@eq:lpos-carlitz-eisenstein，它们的乘积是$P$，因为次数$q^d - 1$是偶数。所有$c \in \mathbb{F}_q^\times$的乘积是$-1$。因此
$$ P = \prod_{c, b} c\,C_b(\lambda) = (-1)^sw^{q - 1} . $$
现在 $s = 1 + q + \dots + q^{d - 1}$ 有 $d$ 个奇数项，所以 $(-1)^s = (-1)^d$。因此 $w^{q - 1} = (-1)^dP = P^*$，且 $w^{(q - 1)/2}$ 是 $P^*$ 的平方根。
2. 多项式$P^*$在$F$中不是平方。因此$\sigma \mapsto \frac{\sigma(\sqrt{P^*})}{\sqrt{P^*}}$是$\operatorname{Gal}(M/F)$到$\{\pm1\}$的同态，且为满射。该群同构于$(A/P)^\times$，它是阶为偶数的循环群。映射$b \mapsto \left(\frac bP\right)$也是到$\{\pm1\}$的满同态，且仅有其一。
3. 设$\varphi = \sigma_Q$及$Q$上某处的剩余域$\ell$如@exr:lpos-frobenius所述。在$\ell$中我们有
$$ \varphi(\sqrt{P^*}) \equiv (\sqrt{P^*})^{\lvert Q \rvert} = (P^*)^{\frac{\lvert Q \rvert - 1}2}\sqrt{P^*} \equiv \left(\frac{P^*}Q\right)\sqrt{P^*} . $$
$\sqrt{P^*}$的类不是$0$，且$1 \neq -1$在$\ell$中。因此结合第2部分得$\left(\frac QP\right) = \left(\frac{P^*}Q\right)$。由@eq:lpos-constant，得$\left(\frac{(-1)^d}Q\right) = \chi(-1)^{d\deg Q}$，且$\chi(-1) = (-1)^{\frac{q - 1}2}$。所以$\left(\frac QP\right) = (-1)^{\frac{q - 1}2\deg P\deg Q}\left(\frac PQ\right)$，这就是互反律。
:::

::: solution exr:lpos-power-classes
1. 设$m < n$与$p$互素，并假设$\frac{1 + t^m}{1 + t^n} = z^p$。左边是$1 + t^m + \cdots$。因此$z$是常数项为$1$的单位，且$z = 1 + at^k + \cdots$，其中$a \neq 0$和$k \geq 1$。于是$z^p = 1 + a^pt^{pk} + \cdots$，且$m = pk$。这是矛盾。因此满足$p \nmid m$的元素$1 + t^m$属于不同的类。
2. 设$m < n$。间隙至少为$1$，因此两个扩张都完全分歧。由@thm:lrmg-norm-index，群$N_{L/K}(L^\times)$包含$U_K^{(m + 1)}$，因而包含$U_K^{(n)}$。群$N_{M/K}(M^\times)$不包含$U_K^{(n)}$。
3. 由@cor:lpos-infinitely-many，对于每个满足$p \nmid m$的$m \geq 1$，都存在间隙为$m$的扩张。这些范数群的指数为$p$，且由第2部分知它们各不相同。$\mathbb{Q}_p^\times$中指数为$p$的子群都包含$\mathbb{Q}_p^{\times p}$。由@cor:lcdv-units-qp，对奇素数$p$，该商是$\mathbb{F}_p$上的向量空间，维数为$2$；对$p = 2$则维数为$3$。因此，当$p$为奇素数时，指数为$p$的子群有$p + 1$个；当$p = 2$时，有$7$个。
:::

::: solution exr:lpos-global-lang
1. 设$f$是关于$n > d^2$个变量的次数为$d$的型。我们将其乘以一个公分母。则系数是次数至多为某个$r$的多项式。若$x_i$是次数至多为$N$的多项式，则$f(x)$是关于$t$的次数至多为$dN + r$的多项式。因此$f(x) = 0$由$dN + r + 1$个关于$n(N + 1)$个系数的次数为$d$的方程组成。当$N$充分大时，有$d(dN + r + 1) < n(N + 1)$，而@cor:lpos-common-zero给出一个非平凡零点。
2. 设$f$的系数在$\mathbb{F}_q[[t]]$中。对$m \geq 1$，将$f$的系数在$t^{m - 1}$之后全部置零，得到型$f_m$。由第1部分，它在$F$中有非平凡零点；当$f_m = 0$时，这是平凡零点。把该零点乘以$t$的幂。它在$\mathbb{F}_q[[t]]^n$中就是本原的。它是$f$模$t^m$的本原零点。现在，@prop:lhen-compactness给出$f$的非平凡零点。
3. 例如$(x^2 + y^2) + t(z^2 + w^2)$。这里，$-1$不是$\mathbb{F}_3$中的平方。由@ex:lpos-sharp取$u = -1$，该型在$\mathbb{F}_3((t))$中只有平凡零点，因此在$\mathbb{F}_3(t)$中也只有平凡零点。
:::

::: solution exr:lpos-nine
1. 该扩张是无分歧的，次数为$3$，因此对$z \in L^\times$有$v_p(N(z)) = 3v_L(z)$，并且它能被$3$整除。设
$$ f = N(x_1, x_2, x_3) + pN(x_4, x_5, x_6) + p^2N(x_7, x_8, x_9) . $$
三个项的赋值是$\infty$，或分别属于模$3$的类$0$、$1$和$2$。所以各有限赋值互不相同，和的赋值就是其中最小的一个。只有当三个范数全为$0$时，和才为$0$，也就是仅在平凡零点处成立。所以，三次型$9 = 3^2$个变量是不够的。
2. 我们有$\theta^3 = -\theta - 1$。$a + b\theta + c\theta^2$的范数是乘以该元素的线性变换的行列式。在基$1, \theta, \theta^2$下，基向量的像为
$$ a + b\theta + c\theta^2 , \qquad -c + (a - c)\theta + b\theta^2 , \qquad -b - (b + c)\theta + (a - c)\theta^2 . $$
行列式是 $a^3 - b^3 + c^3 + ab^2 + ac^2 - 2a^2c - bc^2 + 3abc$。
3. 设$L/K$是无分歧的，次数为$d$；$N$是$L$关于$K$的一组基的范数形式。则$\sum_{i = 0}^{d - 1} \pi^iN(x_{i1}, \dots, x_{id})$的次数为$d$，有$d^2$个变量。各项的赋值属于不同类$i$模$d$，或者为$\infty$。所以只有平凡零点。
:::

::: solution exr:lpos-weil-cubic
1. 首一多项式次数为$1$的是$t - x$，和$\left(\frac g{t - x}\right) = \chi(g(x))$。
2. 我们写$\psi(b) = \left(\frac bg\right)$，并对类$r$写$G(r) = \sum_b \psi(b)e(c_2(rb))$，所以$G = G(1)$。对单位$r$，把$b$换成$r^{-1}b$，得到$G(r) = \psi(r)G$。设$r$能被$g$的一个素因子$P$整除。如同@prop:lpos-zeta的证明中一样，存在单位$h$，使$h \equiv 1$模$\frac gP$，且$\psi(h) = -1$。于是$rh \equiv r$模$g$。把$b$换成$hb$，得到$G(r) = -G(r) = 0$。

设$E$为模$g$的单位个数。因此$\sum_r \lvert G(r) \rvert^2 = E\lvert G \rvert^2$。另一方面，这个和是
$$ \sum_{b, b'} \psi(b)\psi(b')\sum_r e(c_2(r(b - b'))) . $$
对于$b \neq b'$，映射$r \mapsto c_2(r(b - b'))$是线性的，且不恒为$0$：若$b - b'$的余式次数为$j \leq 2$，则$r = t^{2 - j}$给出非零值。所以内层和为$0$。对于$b = b'$，内层和为$q^3$。故$E\lvert G \rvert^2 = Eq^3$，且$\lvert G \rvert = q^{3/2}$。

现在按$c = c_2(b)$把类$b$排序。对于$c = 0$，$\psi(b)$在$\deg b \leq 1$上的和为$0$：把$b$换成$c'b$，其中$c'$是一个不是平方的常数，且$\psi(c') = \chi(c')^3 = -1$。对于$c \neq 0$，我们有$b = ca$，其中$a$是次数为$2$的首一多项式，且$\psi(b) = \chi(c)\psi(a)$。所以
$$ G = \Bigl( \sum_{c \in \mathbb{F}_q^\times} \chi(c)e(c) \Bigr) \cdot \sum_{\substack{a \text{ monic} \\ \deg a = 2}} \left(\frac ag\right) . $$
由次数$3$和$2$的互反律，第二个因子是$a_2$。第一个因子是关于$\mathbb{F}_q$的高斯和。用$\mathbb{F}_q$代替$A/(g)$做同样的计算，可得其绝对值为$\sqrt q$。所以$\lvert a_2 \rvert = q$，且$\alpha\beta = a_2$。
3. 设$A_k = \mathbb{F}_{q^k}[t]$，且设$P \in A$是次数为$n$的首一不可约多项式。设$m = \gcd(n, k)$。在$A_k$中，多项式$P$是$m$个不同的不可约多项式$P'$的乘积，每个的次数为$\frac nm$。$P'$的剩余域在$A/(P)$上的次数为$\frac km$。$A/(P)$中不是平方的元素变成平方，当且仅当该次数为偶数。所以$\left(\frac g{P'}\right) = z^{k/m}$，且$z = \left(\frac gP\right)$。Euler 乘积中在$u^k$处、与$P'$有关的因子合起来是
$$ \bigl( 1 - z^{k/m}u^{kn/m} \bigr)^{-m} = \prod_{\omega^k = 1} \bigl( 1 - z(\omega u)^n \bigr)^{-1} , $$
因为$\omega^n$在满足$x^{k/m} = 1$的单位根上取遍$m$次。对所有$P$取乘积，表明$\mathbb{F}_{q^k}$上的 L 函数在$u^k$处的值为
$$ \prod_{\omega^k = 1} L(\omega u, g) = \prod_{\omega^k = 1} (1 - \alpha\omega u)(1 - \beta\omega u) = (1 - \alpha^ku^k)(1 - \beta^ku^k) . $$
4. 由第 1 部分和第 3 部分，$\mathbb{F}_{q^k}$中的解的个数为$q^k - (\alpha^k + \beta^k)$。所以对一切$k$，有$\lvert \alpha^k + \beta^k \rvert \leq Cq^{k/2}$。设$\lvert \alpha \rvert \geq \lvert \beta \rvert$，并假设$\lvert \alpha \rvert > \sqrt q$。由于$\lvert \alpha\beta \rvert = q$，我们有$\lvert \beta \rvert < \sqrt q$。于是对一切$k$，有$\lvert \alpha \rvert^k \leq Cq^{k/2} + \lvert \beta \rvert^k \leq (C + 1)q^{k/2}$。当$k$很大时，这不成立。所以$\lvert \alpha \rvert \leq \sqrt q$，而$\lvert \alpha\beta \rvert = q$给出$\lvert \alpha \rvert = \lvert \beta \rvert = \sqrt q$。于是$\lvert \alpha^k + \beta^k \rvert \leq 2q^{k/2}$，所以$C = 2$是可能的。任意常数的粗略界就足以得到精确结果，因为它在所有域$\mathbb{F}_{q^k}$上成立。
:::

::: solution exr:lpos-compute-l
1. 有$7^3 - 7^2 = 294$个多项式，且总是$a_2 = 7$个。

| 值 $a_1$ | $0$ | $\pm1$ | $\pm2$ | $\pm3$ | $\pm4$ | $\pm5$ |
| --- | --- | --- | --- | --- | --- | --- |
| 每个符号对应的$g$的个数 | $42$ | $28$ | $42$ | $21$ | $28$ | $7$ |

韦伊的界是$\lvert a_1 \rvert \leq 2\sqrt7 = 5.29\dots$，并且最大的可能整数$5$确实取到。

2. 带有$32$个不同 L 函数的多项式有$3^5 - 3^4 = 162$个。总有$a_3 = 3a_1$和$a_4 = 9$。系数$a_1$从$-3$到$3$，而$a_2$从$-2$到$7$。这些关系表明
$$ L(u, g) = 9u^4 L\Bigl( \frac1{3u}, g \Bigr) . $$
所以，若$u$是零点，则$\frac1{3u}$也是零点。这个映射把圆$\lvert u \rvert = 3^{-1/2}$映到自身，且在圆上它就是复共轭。这些关系并不能表明零点都在圆上。程序可以对这$32$个多项式逐一检验。
:::

::: solution exr:lpos-lean
```lean
import Mathlib.FieldTheory.ChevalleyWarning
import Mathlib.RingTheory.MvPolynomial.Homogeneous

open MvPolynomial

theorem exists_nontrivial_zero {K σ : Type*} [Field K] [Fintype K]
    [Fintype σ] {d : ℕ} (f : MvPolynomial σ K)
    (hf : f.IsHomogeneous d) (hd : d ≠ 0) (h : d < Fintype.card σ) :
    ∃ x : σ → K, x ≠ 0 ∧ eval x f = 0 := by
  classical
  obtain ⟨p, hp⟩ := CharP.exists K
  have h0 : eval (0 : σ → K) f = 0 := by
    rw [MvPolynomial.eval_zero]
    exact hf.coeff_eq_zero (by simpa using hd.symm)
  have hdvd : p ∣ Fintype.card { x : σ → K // eval x f = 0 } :=
    char_dvd_card_solutions p (lt_of_le_of_lt hf.totalDegree_le h)
  have hprime : p.Prime :=
    (CharP.char_is_prime_or_zero K p).resolve_right (CharP.char_ne_zero_of_finite K p)
  by_contra hne
  have hone : Fintype.card { x : σ → K // eval x f = 0 } = 1 := by
    rw [Fintype.card_eq_one_iff]
    refine ⟨⟨0, h0⟩, fun y => Subtype.ext ?_⟩
    by_contra hy
    exact hne ⟨y.1, hy, y.2⟩
  rw [hone] at hdvd
  exact hprime.one_lt.ne' (Nat.dvd_one.mp hdvd)
```
如果$0$是唯一的零点，那么零点的个数是$1$。由 Chevalley–Warning 定理，这个数能被素数$p$整除。
:::
