---
title: 答案与解法
---

## 自我检测

::: answer chk:lunr-opening
1. $-1 \equiv 7 \pmod 8$，所以$\sqrt{-1}$在满足$d = 7$的域中。$-2 = 2 \cdot (-1)$与$14$同类。
2. 不成立。设$x = \sqrt7 + \sqrt3$和$y = \sqrt7 - \sqrt3 = x - 2\sqrt3$。则$v(x) + v(y) = 2$。若$v(x) \neq 1$，则$v(y) = \min(v(x), 1)$，其和不是$2$。所以$v(x) = 1$，且$\frac x2$是单位。
3. 只有$\mathbb{Q}_p(\sqrt\varepsilon)$。$\sqrt\varepsilon$所在的类不在$\mathbb{F}_p$中。在另外两个域中$v(\sqrt p) = \frac12$，所以$e = 2$、$f = 1$。
:::

::: answer chk:lunr-unramified
1. 约化为$x^3 + x + 1$，它在$\mathbb{F}_2$中没有根，因此不可约。该扩张是无分歧扩张，剩余域为$\mathbb{F}_8$，次数为$3$，对每个根$a$，整数环都是$\mathbb{Z}_2[a]$。
2. $\bar g(x)$的根必须是单根。这由牛顿迭代法保证了根的存在，并且表明不同的根属于不同的类。
3. 模$7$的立方是$0, 1, 6$。所以$x^3 - 2$模$7$不可约，该扩张是次数为$3$的无分歧扩张。它是伽罗瓦扩张，因为剩余域的扩张$\mathbb{F}_{343}/\mathbb{F}_7$是伽罗瓦扩张。
:::

::: answer chk:lunr-local
1. $2$模$7$、$11$和$15$的阶分别是$3$、$10$和$4$。
2. 是的，数$2$不是模$5$的平方，因此扩张是次数为$2$的无分歧扩张。范群的指数为$2$，平方群的指数为$4$。每个平方$x^2$都是$x$的范。
3. $\varphi$保持$1 + \pi$不变。但$(1 + \pi)^q \equiv 1 \pmod{\pi^2}$，因为$p$整除内部的二项式系数。所以$(1 + \pi)^q \neq 1 + \pi$。
:::

::: answer chk:lunr-maximal
1. $L$包含$\sqrt{-1}$和$L_0 = \mathbb{Q}_3(\sqrt{-1})$。$L$的次数为$4$，且$e \geq 2$。
2. 域$L = K_n$在$K$上是伽罗瓦的。所以$[LM : M] = [L : L \cap M]$，它整除$[L : K]$。
3. 例如，对所有$j$，在$K_{2^j}$上为恒等映射，而对所有奇数$n$，在$K_n$上等于$\varphi$的那个元素。具有第一种性质的幂$\varphi^i$，对所有$j$都有$2^j \mid i$，所以$i = 0$。
:::

::: answer chk:lunr-eisenstein
1. 只有第一个。第二个中$v(9) = 2$，第三个中常数项是单位。对第三个，令$x = y - 1$。则$(y - 1)^3 - 3(y - 1) + 1 = y^3 - 3y^2 + 3$是艾森斯坦多项式。
2. 估值$v_M(a_0) = e(M/K)$必须等于$1$。所以它恰好在$e(M/K) = 1$时是$M$上的艾森斯坦多项式。
3. 由$\Pi^3 - 2\Pi + 2 = 0$得$2 = \Pi(2 - \Pi^2)$。所以$\frac2\Pi = 2 - \Pi^2$。
:::

::: answer chk:lunr-tame
1. 这里 $g = \gcd(4, 2) = 2$。在 $2$类中，每类有 $2$个域，共有 $4$个子域。这些域都不是伽罗瓦域，因为每个域都有一个不同的共轭域。
2. $7$整除$2^f - 1$，所以$3$整除$f$。
3. 它给出了$u$的类中的元素$w \in U_K$。如果$\ell$大于$k$，那么$u$的类不必落在$k$中。
:::

::: answer chk:lunr-finite
1. 最小值中的项$i = n$是$n - 1 + n\,v_K(n)$。当且仅当$v_K(ia_i) > v_K(n)$对$1 \leq i < n$成立时，它恰好是最小的一项。一个例子是$x^n - \pi$。
2. $\mathbb{Q}_2(i)$的次数是$2$，所以有$2^4 - 1 = 15$个。
3. 对于$x^3 + 3x^2 + 3$，项为$3 \cdot 1 + 1 = 4$和$3 \cdot 1 + 2 = 5$，所以$d(L) = 4$。对于$x^3 - 3$，仅剩项$5$。
:::

::: answer chk:lunr-cyclotomic
1. $45 = 9 \cdot 5$，所以 $e = \varphi(9) = 6$。$3$对$5$的阶是$4$，所以 $f = 4$。
2. $2$对$15$的阶是$4$。因此每个根生成一个次数为$4$的域，而$\Phi_{15}(x)$，次数为$8$，有两个因式。
3. $\zeta^3$的阶为$3$，所以$1 - \zeta^3$是$\mathbb{Q}_3(\zeta_3)$的一个素元。其赋值为$\frac12$。
:::

::: answer chk:lunr-computing
1. 三个项的估值分别为$6$、$4$和$5$，因此$v_L = 4$。我们有$\Pi^2 \cdot \Pi^2 = \Pi^4 = 2\Pi$。
2. 在$\mathbb{Q}_2(\sqrt[3]2)$中，剩余域是$\mathbb{F}_2$，且$h(0) = 1$与$h(1) = 3$都是单位。因此所有类都被消去，没有根。在$\mathbb{Q}_7$中，类$2$和$4$分别有$h(2) = 7$和$h(4) = 21$，对应的单位是$h'(2) = 5$和$h'(4) = 9$。因此有两个根。
3. 缺失的和是$\frac29$。满足$d(L) = 5$的类的和为$\frac19$，因此剩下$\frac19$。这是一个循环域，其中$d(L) = 4$。其他可能的和，$1$和$\frac13$，都太大了。
:::

## 练习题

::: solution exr:lunr-zeta-eight
对于$p = 2$，该扩张是完全分歧的，其中$e = 4$、$f = 1$（@thm:lunr-cyclotomic）。对于奇数$p$，有$e = 1$，且$f$是$p$模$8$的阶：$3^2 \equiv 7^2 \equiv 1$，因此对$p = 3$和$p = 7$有$f = 2$。对于$p = 17 \equiv 1$，有$f = 1$，所以$\zeta_8 \in \mathbb{Q}_{17}$。
:::

::: solution exr:lunr-sqrt-three
迹是$6$，范数是$9 - 3 = 6$。所以$3 + \sqrt3$是艾森斯坦多项式$x^2 - 6x + 6$的一个根，由@thm:lunr-eisenstein可知它是素元。我们有$(3 + \sqrt3)^2 = 12 + 6\sqrt3 = 6(2 + \sqrt3)$。因此$u = \frac1{3(2 + \sqrt3)} = \frac{2 - \sqrt3}3$。$2 - \sqrt3$的范数是$1$，所以$u$是单位。
:::

::: solution exr:lunr-seven
模$7$的非零平方剩余是$1, 2, 4$。

- 单位$-1 \equiv 6$、$3$和$5$都不是平方。这三个域都是无分歧的二次扩张。
- $50 \equiv 1$是平方，且$98 = 2 \cdot 7^2$也是平方，因为$2$是平方。这两个域都是$\mathbb{Q}_7$。
- $7$和$14$具有奇数的赋值，因此这些域是分歧的。商$2$是$\mathbb{Q}_7$中的平方，所以它们相等。
:::

::: solution exr:lunr-five
数$1$是平方，而$2$模$5$不是平方。因此$d = 2$。单位根是$\zeta = \frac{-1 + \sqrt{-3}}2$。我们有$-\frac32 \equiv 1 \pmod 5$，所以$-3 = 2c^2$，其中$c \in \mathbb{Z}_5$、$c \equiv 1 \pmod 5$。模$25$下，$2$的逆是$13$，所以$c^2 \equiv -39 \equiv 11$。取$c = 1 + 5s$，得$1 + 10s \equiv 11$，所以$s = 1$且$c \equiv 6$。然后$\zeta = a + b\sqrt2$，其中$a = -\frac12 \equiv 12$且$b = \frac c2 \equiv 3 \pmod{25}$。

检查：$\zeta^2 + \zeta + 1 = 0$需要$a^2 + 2b^2 + a + 1 \equiv 144 + 18 + 12 + 1 = 175 \equiv 0 \pmod{25}$。
:::

::: solution exr:lunr-zeta-twelve
由@cor:lunr-cyclotomic：

- $p = 2$：$12 = 4 \cdot 3$，$e = \varphi(4) = 2$，且$f = 2$是$2$模$3$的阶；
- $p = 3$：$12 = 3 \cdot 4$，$e = \varphi(3) = 2$，且$f = 2$是$3$模$4$的阶；
- $p = 5$：$e = 1$，以及$5^2 \equiv 1 \pmod{12}$给出$f = 2$。

所以在$\mathbb{Q}_5$上有两个次数为$2$的因式。设$c \in \mathbb{Z}_5$，其中$c^2 = -1$。则
$$ (x^2 - cx - 1)(x^2 + cx - 1) = (x^2 - 1)^2 - c^2x^2 = x^4 - x^2 + 1 . $$
:::

::: solution exr:lunr-cyclotomic-norm
1. 设$N = p^{n - m}$。由@thm:lunr-cyclotomic可知，域$\mathbb{Q}_p(\zeta)$在$F = \mathbb{Q}_p(\zeta_{p^m})$上的次数为$N$。多项式$x^N - \zeta^N$的系数在$F$中，因为$\zeta^N$的阶为$p^m$，并且它有根$\zeta$。因此它是$\zeta$在$F$上的最小多项式。$1 - \zeta$的范数是它在$1$处的值，即$1 - \zeta^N$。
2. 设$m = p^sm'$，且$p \nmid m'$。则$m' > 1$，因为$m$有一个不同于$p$的素因子。数$1 - \zeta$是整的。若它不是单位，则$\zeta$的类是$1$。所以$\zeta^{p^s}$的类也是$1$。但$\zeta^{p^s}$的阶是$m' > 1$，与$p$互素，且$x^{m'} - 1$模$p$可分离。因此不同的根有不同的类，而$\zeta^{p^s} = 1$，矛盾。
:::

::: solution exr:lunr-coprime-roles
$L \cap M$作为$M$的一部分，在$K$上是无分歧的。由@prop:lext-tower可知，其余数次数整除$f(L/K) = 1$。所以它的次数是$1$。

对于复合域，我们有$e(LM/K) \geq e(L/K) = n$和$f(LM/K) \geq f(M/K) = r$。因此$[LM : K] = e(LM/K)f(LM/K) \geq nr$。复合域的次数至多为$nr$。所以这些都是等式。由塔法则，有$f(LM/M) = 1$和$e(LM/L) = 1$。由@prop:lunr-composite可知，扩张$LM/L$是无分歧的，它也给出可分离的剩余扩张。
:::

::: solution exr:lunr-cubic-seven
模$7$的立方剩余是$0, 1, -1$。所以$x^3 - 2$和$x^3 - 5$模$7$不可约，且都给出次数为$3$的无分歧扩张。我们有$-\frac52 \equiv 1 \pmod 7$，因为$5 \equiv -2$。所以$-\frac52 = c^3$，其中$c \in \mathbb{Z}_7$；选取根后得$\sqrt[3]5 = -c\sqrt[3]2$。

$7$与$14 = 2 \cdot 7$的扩张不同：由@cor:lunr-tame-count的证明可知，它们仅当$2$是立方时才是同构的，而这不成立。

有一个无分歧扩张，有$e = 3$个完全分歧扩张。总数为$4$。由于$\gcd(3, 6) = 3$，它们都是伽罗瓦扩张。
:::

::: solution exr:lunr-quartic-five
这里$e = 4$，$q = 5$，且$g = \gcd(4, 4) = 4$。由@cor:lunr-tame-count可知，有$4$个类，每个类对应一个域。它们是$L_u = \mathbb{Q}_5(\sqrt[4]{5u})$，其中$u = 1, 2, 3, 4$，因为单位的四次方模$5$是$1$。域$\mathbb{Q}_5$包含阶为$4$的单位根。所以$L_u$包含$x^4 - 5u$的所有根，并且是伽罗瓦扩张。它的群是$I$，由@prop:lunr-tame-group可知它是循环群。

次数为$4$的完全分歧循环扩张有一个二次子域，这里是$\mathbb{Q}_5(\sqrt{5u})$。它包含$\sqrt5$当且仅当$u$模$5$是平方，所以对$u = 1$和$u = 4$成立。由@prop:lunr-zeta-p可知，域$\mathbb{Q}_5(\zeta_5)$由$\sqrt[4]{-5}$生成，且$-1 \equiv 4$。所以它是$L_4$。
:::

::: solution exr:lunr-hidden-part
1. 第一个域包含$\frac{\sqrt{-3}}{\sqrt3} = \sqrt{-1}$（相差一个符号），而$\mathbb{Q}_3(\sqrt{-1})$是无分歧的。第二个域包含$\sqrt{21}$和$21 \equiv 5 \pmod 8$，所以这是域$\mathbb{Q}_2(\sqrt5)$。两种情形下都有$e \geq 2$，且次数为$4$。所以这些是最大的无分歧扩张。
2. 由@prop:lunr-quadratic可知，这两个域是$K(\sqrt\pi)$和$K(\sqrt{\varepsilon\pi})$。复合域包含$\sqrt\varepsilon$，所以$f \geq 2$。又有$e \geq 2$，且次数为$4$。对$\mathbb{Q}_2$这不成立：$\mathbb{Q}_2(\sqrt2, \sqrt3)$包含$2$、$3$和$6$对应的二次域，它们都不是无分歧的。所以$f = 1$且$e = 4$。
:::

::: solution exr:lunr-count-tame
设$L$的次数为$n$，次数为$f$，且设$e = \frac nf$。则$L_0 = K_f$，其中$K = \mathbb{Q}_p$，且$L$是$K_f$的次数为$e$的完全分歧扩张。反之，$K_f$在$\bar{\mathbb{Q}}_p$中的每个次数为$e$的完全分歧扩张都是$\mathbb{Q}_p$的次数为$n$的扩张，且满足$L_0 = K_f$。由于$e$与$p$互素，由@cor:lunr-tame-count可知共有$e$个。对所有$f \mid n$求和得$\sum_{e \mid n} e = \sigma(n)$。

对于$n = 2$和奇数$p$，得到$3$，如@prop:lunr-quadratic所示。
:::

::: solution exr:lunr-tame-splitting
1. 设$\zeta$是阶为$e$的单位根，$\Pi$是$x^e - \pi$的根。则$M = K(\zeta, \Pi)$，且由@cor:lunr-each-degree可知$K(\zeta) = K_r$是无分歧的，次数为$r$。多项式$x^e - \pi$是$K_r$上的艾森斯坦多项式。所以$[M : K] = er$，这就是群的阶。对$\sigma \in \operatorname{Gal}(M/K)$，有$\sigma(\zeta) = \zeta^c$，其中$c$是$q$的幂，且$\sigma(\Pi) = \zeta^b\Pi$。所以$\sigma(\zeta^j\Pi) = \zeta^{cj + b}\Pi$。作用在指数$j$上给出一个到映射群$j \mapsto cj + b$的同态。它是单射，因为根生成$M$。该群也有$er$个元素，因为$q$模$e$的阶为$r$。
2. 映射$j \mapsto j + 1$和$j \mapsto qj$可交换当且仅当$q \equiv 1 \pmod e$。此时$r = 1$，且该群是阶为$e$的循环群。所以它是阿贝尔群当且仅当$e$整除$q - 1$。
:::

::: solution exr:lunr-not-complete
$K^{ur}$是$F_n = K_{n!}$在$n \geq 1$上的并集，因为当$m \leq n$时$K_m \subseteq K_{n!}$成立。每个$F_n$都是$K$的有限扩张，所以是完备的。因此它在$K^{ur}$中是闭的。它不含任何圆盘：设$x \in F_n$，并假设对所有满足$\lvert y \rvert < \rho$的$y \in K^{ur}$都有$x + y \in F_n$。那么$F_n$包含所有这些$y$。$K^{ur}$中的每个元素都是这样的$y$除以$\pi$的某次幂，所以$F_n = K^{ur}$。这不对，因为当$n \geq 1$时$K_{(n + 1)!}$更大。

所以$K^{ur}$是可数个没有内点的闭集之并。非空的完备度量空间不能表示成这样（@cor:cplt-baire）。因此$K^{ur}$不完备。
:::

::: solution exr:lunr-degree-p
群$(\mathbb{Z}/p^2)^\times$是阶为$p(p - 1)$的循环群。所以它恰好有一个阶为$p - 1$的子群。这个子群属于唯一的次数为$p$的子域$L$。作为完全分歧扩张的一部分，它是完全分歧的。

对于$p = 3$，设$\zeta$的阶为$9$和$\theta = \zeta + \zeta^{-1}$。则$\theta^3 = \zeta^3 + \zeta^{-3} + 3\theta = -1 + 3\theta$。因此$\theta$是$x^3 - 3x + 1$的一个根，而$\theta + 1$是$(x - 1)^3 - 3(x - 1) + 1 = x^3 - 3x^2 + 3$的一个根。这是一个艾森斯坦多项式，所以$\theta$的次数为$3$。由@eq:lunr-d-formula可知，各项对$i = 2$为$3 \cdot 1 + 1 = 4$，对$i = 3$为$3 \cdot 1 + 2 = 5$。所以$d(L) = 4$。
:::

::: solution exr:lunr-mass-tame
1. 设$\Pi$为一个根，且$L = K(\Pi)$。在$\Pi^n = -a_0 - a_1\Pi - \dots - a_{n - 1}\Pi^{n - 1}$中，除首项外，其余各项都满足$v_L \geq n + 1$。因此$\Pi^n = -a_0w$，其中$w \in U_L^{(1)}$。因为$n$与$q$互素，所以$w = z^n$，其中$z \in U_L$（@prop:lhen-powers）。因此$(\Pi/z)^n = -a_0$。多项式$x^n + a_0$是艾森斯坦多项式，它的一个根在$L$中。所以$L$由这个根生成。
2. 由@cor:lunr-tame-count可知，$L$的类只取决于单位$-\frac{a_0}\pi$在$k^\times/k^{\times n}$中的类。这个群有$\gamma = \gcd(n, q - 1)$个元素，每个元素在系数$a_0$中出现的比例都是$\frac1\gamma$。$L$的自同构个数等于$x^n + a_0$在$L$中的根的个数，即$\gamma$。又有$d(L) = n - 1$。所以比例是$\frac1{\lvert \operatorname{Aut}(L/K) \rvert}q^0$，正如所断言的那样。每一类有$\frac n\gamma$个子域，质量公式的每一项都是$1$。所以总和是$\gamma \cdot \frac n\gamma = n$。
:::

::: solution exr:lunr-mass-two
如果$q$是奇数，则有两个分歧的二次扩张，二者都满足$d(L) = 1$。总和为$1 + 1 = 2$。现在设$q$为偶数，且$e = v_K(2) \geq 1$。

1. 多项式$x^2 - \pi u$是艾森斯坦多项式。由@eq:lunr-d-formula$d(L) = 2e + 1$。
2. 设$\Pi = \frac{\sqrt c - 1}{\pi^j}$。则$(1 + \pi^j\Pi)^2 = c$给出
$$ \Pi^2 + \frac2{\pi^j}\Pi - \pi u = 0 . $$
这里 $v_K(2/\pi^j) = e - j \geq 1$。因此这是一个艾森斯坦多项式，且 $d(L) = \min(2(e - j), 2e + 1) = 2(e - j)$。
3. 我们计算各层上的平方。对于$x \in \mathcal{O}_K$和$a \geq 0$，$1 + \pi^ax$的平方是$1 + 2\pi^ax + \pi^{2a}x^2$。中间项的赋值至少为$e + a$。

*第$2j$层，$0 < j < e$。* 当$a = j$时，有$2a < e + a$。所以平方模$\pi^{2j + 1}$等于$1 + \pi^{2j}x^2$。映射$x \mapsto x^2$在$k$上是满射。所以$U_K^{(2j)}$中的每个元素都是某个平方乘以$U_K^{(2j + 1)}$中的元素，且$G_{2j} = G_{2j + 1}$。对$j = 0$也同样成立，因为$k^\times$中的每个元素都是平方。

*第$2j + 1$层，$j < e$。* 设$w^2 \in U_K^{(1)}$，其中$w$是单位。映射$x \mapsto x^2$在$k$上是单射，所以$w \in U_K^{(1)}$。如果$w \neq 1$，则$w = 1 + \pi^ax$，其中$a \geq 1$，且$x$是单位。如果$a < e$，则$w^2$恰好位于第$2a$层。如果$a \geq e$，则它在$U_K^{(2e)}$中。所以$U_K^{(2j + 1)}$中的平方已经在$U_K^{(2j + 2)}$中。因此$G_{2j + 1}/G_{2j + 2} \cong U_K^{(2j + 1)}/U_K^{(2j + 2)}$有$q$个元素。

*第$2e$层。* 由@prop:lhen-powers，$U_K^{(2e + 1)}$的所有元素都是平方，所以$G_{2e + 1}$是平凡的。设$2 = \pi^e\eta$。$1 + \pi^ex$的平方是$1 + \pi^{2e}(x^2 + \eta x)$。映射$x \mapsto x^2 + \eta x$在$k$上是加性的，其核有$2$个元素，所以其像的指数为$2$。由上一步，$U_K^{(2e)}$中的平方满足$a \geq e$。所以$G_{2e}$有两个元素。

*计数。* 所以$G_{2j + 1}$有$2q^{e - j}$个元素，其中有$2q^{e - j} - 2q^{e - j - 1} = 2q^{e - j - 1}(q - 1)$个类在$G_{2j + 1}$中而不在$G_{2j + 2}$中。由第2部分，它们给出满足$d(L) = 2(e - j)$的完全分歧域。单位类共有$2q^e$个。所以也有$2q^e$个形如$\pi u$的类，满足$d(L) = 2e + 1$。$G_{2e}$中非平凡的那个类必为不分歧扩张，因为恰好有一个类给出不分歧扩张。所有$q^{-(d(L) - 1)}$的和为
$$ 2q^e \cdot q^{-2e} + \sum_{j = 0}^{e - 1} 2q^{e - j - 1}(q - 1) \cdot q^{1 - 2(e - j)} = 2q^{-e} + 2(q - 1)\sum_{s = 1}^{e} q^{-s} = 2q^{-e} + 2(1 - q^{-e}) = 2 . $$
:::

::: solution exr:lunr-compute-cubic
对每个$p$，程序都遍历模$p$的足够高次幂的艾森斯坦多项式，并为每一类保留一个多项式。有$s$个自同构的类包含$\frac ns$个子域。

*三次扩张。* 对$\mathbb{Q}_2$和$\mathbb{Q}_5$，有一类，由$x^3 - p$给出，有一个自同构，且$d(L) = 2$。三个子域各给出项$1$，总和为$3$。对$\mathbb{Q}_3$，有@ex:lunr-cubic-three的九个类，共有$6 + 6 + 9 = 21$个子域。质量公式成立，因为$6 \cdot \frac13 + 6 \cdot \frac19 + 9 \cdot \frac1{27} = 3$。连同不分歧扩张，对$p = 2, 3, 5$，$\bar{\mathbb{Q}}_p$中有$4$个、$22$个和$4$个次数为$3$的子域。

*$\mathbb{Q}_2$的四次扩张。* 共有$48$类。下表按自同构的个数对这些类分类。

| 指数$d(L)$ | $1$个自同构的类 | $2$个自同构的类 | $4$个自同构的类 | 子域 | 质量的一部分 |
| --- | --- | --- | --- | --- | --- |
| $4$ | $1$ | $0$ | $0$ | $4$ | $2$ |
| $6$ | $1$ | $2$ | $0$ | $8$ | $1$ |
| $8$ | $2$ | $2$ | $4$ | $16$ | $\frac12$ |
| $9$ | $0$ | $8$ | $0$ | $16$ | $\frac14$ |
| $10$ | $0$ | $8$ | $0$ | $16$ | $\frac18$ |
| $11$ | $0$ | $12$ | $8$ | $32$ | $\frac18$ |

每一行的子域个数都与@ex:lunr-quartic-two一致，总数为$92$，最后一列的和为$4$。
:::

::: solution exr:lunr-lean-cube-roots
```lean
open Polynomial

theorem no_root_int (z : ℤ_[2]) : z ^ 2 + z + 1 ≠ 0 := by
  intro h
  have hz : (PadicInt.toZMod z) ^ 2 + PadicInt.toZMod z + 1 = 0 := by
    simpa using congrArg (PadicInt.toZMod (p := 2)) h
  generalize PadicInt.toZMod z = w at hz
  revert w
  decide

theorem no_root (x : ℚ_[2]) : x ^ 2 + x + 1 ≠ 0 := by
  intro h
  have hx : ‖x‖ ≤ 1 := by
    by_contra hlt
    have hlt : 1 < ‖x‖ := lt_of_not_ge hlt
    have h1 : ‖x + 1‖ ≤ ‖x‖ :=
      (Padic.nonarchimedean x 1).trans (by simp [hlt.le])
    have h2 : ‖x‖ ^ 2 = ‖x + 1‖ := by
      rw [← norm_pow, show x ^ 2 = -(x + 1) by linear_combination h, norm_neg]
    nlinarith
  exact no_root_int ⟨x, hx⟩ (Subtype.ext h)

theorem irreducible_cube_roots : Irreducible (X ^ 2 + X + 1 : ℚ_[2][X]) := by
  have hd : (X ^ 2 + X + 1 : ℚ_[2][X]).natDegree = 2 := by compute_degree!
  refine Polynomial.irreducible_of_degree_le_three_of_not_isRoot (by simp [hd]) ?_
  intro x hx
  exact no_root x (by simpa using hx)
```
域上次数为$2$的多项式如果没有根，就是不可约的。若根$x$在$\mathbb{Q}_2$中，它会在$\mathbb{Z}_2$中，因为由$\lvert x \rvert > 1$得$\lvert x^2 + x + 1 \rvert = \lvert x \rvert^2$。$x$的约化会在$\mathbb{F}_2$中是$x^2 + x + 1$的根，而这是不存在的。
:::
