---
title: 答案与解法
---

## 自我检测

::: answer chk:qfld-opening
1. $61 = 4^2 + 5 \cdot 3^2$和$109 = 8^2 + 5 \cdot 3^2$。对于第二种形式，$(x, y) = (4, 1)$给出$32 + 8 + 3 = 43$，而$(x, y) = (-1, 5)$给出$2 - 10 + 75 = 67$。
2. $5 = 0^2 + 5 \cdot 1^2$取第一种值，$2 = 2 \cdot 1^2$取第二种值。其他型不取这些值：$x^2 + 5y^2 \neq 2$；而$2x^2 + 2xy + 3y^2 = 5$会给出$(2x + y)^2 + 5y^2 = 10$，它无解。
3. 上面$p$和$q$上方的素理想$\mathfrak{p}$和$\mathfrak{q}$不是主理想。该类群有两个类，所以$\mathfrak{p}\mathfrak{q}$是主理想，其生成元为$x + y\sqrt{-5}$，范数为$pq$。对于$21$，我们有$21 = 4^2 + 5 \cdot 1^2$。
:::

::: answer chk:qfld-character
1. $-24 = 4 \cdot (-6)$对应$\mathbb{Q}(\sqrt{-6})$，$21$对应$\mathbb{Q}(\sqrt{21})$，$60 = 4 \cdot 15$对应$\mathbb{Q}(\sqrt{15})$。其余的不是基本判别式：$-28 = 4 \cdot (-7)$，且$-7 \equiv 1 \pmod 4$；$-9$和$45$不是无平方因子数。
2. $-24 = (-3) \cdot 8$，$60 = (-3) \cdot 5 \cdot (-4)$和$-104 = 13 \cdot (-8)$。
3. 这里$d = 40 = 5 \cdot 8$。素数$2$分歧。对于$3$，两个因子都是$-1$，所以它分裂。对于$11$，我们有$\chi_5(11) = 1$和$\chi_8(11) = -1$，所以它是惰性的。当两个特征值相等时，素数分裂。这些是余数$1, 9, 31, 39$，其值为$1$；以及$3, 13, 27, 37$，其值为$-1$。
:::

::: answer chk:qfld-norm-euclidean
1. 商是$\frac58 - \frac58\sqrt{-7}$。整数$\kappa = \frac{1 - \sqrt{-7}}{2}$与之接近，并且$\kappa(1 + \sqrt{-7}) = 4$。因此余数是$1$，范数为$1$。
2. 点$\frac{1 + \sqrt{-5}}{2}$到所有整数的范数距离都至少为$\frac{1 + 5}{4} = \frac32$。该定理说明$\mathbb{Q}(\sqrt{-5})$不是范数欧几里得的，原因就是这个点。
3. 点$\frac{1 + \sqrt{-3}}{2}$到$0$、$1$、$\sqrt{-3}$和$1 + \sqrt{-3}$的距离均为$1$，其他所有元素都更远。该定理关于$\mathcal{O}_K$，此点位于$\mathcal{O}_K$。
:::

::: answer chk:qfld-forms
1. 这里$d = -104$和$a = 3$，$b = 2$，$c = (4 + 104)/12 = 9$。形式$[3, 2, 9]$已化简。
2. $[3, 4, 6] \sim [3, -2, 5]$由$k = -1$的平移得到，而$[3, -4, 6] \sim [3, 2, 5]$。这是两个不同的约化型。@eq:qfld-steps的第二步把$[5, 4, 5]$变为$[5, -4, 5]$。
3. 不超过$10$的值是$2, 3, 4, 6, 8, 9$。设$\mathfrak{p} = \mathbb{Z}2 + \mathbb{Z}\frac{1 + \sqrt{-23}}{2}$。数$\frac{3 + \sqrt{-23}}{2}$的范数是$8$，且不能被$2$整除，因此它生成$\mathfrak{p}^3$或$\mathfrak{p}'^3$。所以$\mathfrak{p}$类的立方是$1$，而$\mathfrak{p}'^2$的范数是$4$，且属于$\mathfrak{p}$类。
:::

::: answer chk:qfld-composition
1. $e = \gcd(2, 2, 0) = 2$，其中$u = 1$，$v = w = 0$。所以$A = 1$且$B \equiv 2 \cdot (-1)/2 \equiv 1 \pmod 2$。乘积是$[1, 1, 6]$，这正是相反型所要求的。
2. $e = 1$，其中$w = 1$、$A = 4$和$B \equiv (1 - 47)/2 = -23 \equiv 1 \pmod 8$。型$[4, 1, 3]$等价于$[3, -1, 4]$，后者是约化的。
3. 取$a_1 = a_2 = 1$、$B = 0$、$C = 5$，得$X = 4 \cdot 1 - 5 \cdot 1 \cdot 1 = -1$和$Y = 4 \cdot 1 + 1 \cdot 1 = 5$。确实，$1 + 5 \cdot 25 = 126$。
:::

::: answer chk:qfld-real
1. 对于$d = 24$，值$y = 1$给出$20$和$28$，$y = 2$给出$92$和$100 = 10^2$。所以$\varepsilon = 5 + 2\sqrt 6$。对于$d = 60$和$y = 1$，得到$56$和$64 = 8^2$。所以$\varepsilon = 4 + \sqrt{15}$。
2. 数$b$是奇数，且$b < \sqrt{13}$。对于$b = 1$，需要$ac = -3$和$\lvert a + c \rvert < 1$，这不可能。对于$b = 3$，有$ac = -1$。所以循环是$[1, 3, -1], [-1, 3, 1]$，乘积是$\bigl(\frac{3 + \sqrt{13}}{2}\bigr)^2$。这等于$\varepsilon^2 = \eta$，因为$\varepsilon$的范数是$-1$。
3. 不，因为$2$不是模$5$的平方数。第一个循环包含$[-1, 6, 1]$，所以$x^2 - 10y^2$取值$-1$，例如在$(3, 1)$时。第二个循环包含$[2, 4, -3]$和$[3, 4, -2]$，所以值$3$出现，例如在$(1, 1)$时。
:::

::: answer chk:qfld-genus
1. $-104 = 13 \cdot (-8)$有$t = 2$，所以有$2$个属，每个属有$6/2 = 3$个类。对于$-420$，有$t = 4$和$8$个属。
2. 型$x^2 + 21y^2$是主属中唯一的类。所以条件是$\chi_{-4}(p) = \chi_{-3}(p) = \chi_{-7}(p) = 1$，即$p \equiv 1 \pmod{12}$和$p \equiv 1, 2, 4 \pmod 7$。这些是剩余$1$、$25$和$37$。
3. 第一个方程中，$-bc = 35 \equiv 2$必须是模$3$的平方，但并非如此，因此没有非零解。对于$5x^2 + 7y^2 - 3z^2 = 0$，需要$21 \equiv 1$是模$5$的平方，$15 \equiv 1$是模$7$的平方，且$-35 \equiv 1$是模$3$的平方。所有条件都满足，且$(1, 1, 2)$是一个解。
:::

::: answer chk:qfld-limits
1. $71 = 2 \cdot 2^2 + 7 \cdot 3^2$，以及$127 = 1^2 + 14 \cdot 3^2$。
2. $8$模$71$的平方根是$\pm 24$。因此$x^2$可能是$23$或$-25$。两者都不是模$71$的平方。所以$71$不是$x^2 + 14y^2$。
3. 一个与 $20$ 互素的值是 $1$ 或 $9$ 模 $20$ 对于 $x^2 + 5y^2$，以及 $3$ 或 $7$ 对于 $2x^2 + 2xy + 3y^2$，由字符 $\chi_5$ 和 $\chi_{-4}$ 给出。该命题是关于一个族中的形式，而这些形式属于两个族。
:::

::: answer chk:qfld-euler
1. 这些值都是$17, 19, 23, 29, 37, 47, 59, 73, 89, 107, 127, 149, 173, 199, 227, 257$，所有的质数。这里$q = 17$和$q - 2 = 15$，所以$h(-67) = 1$。
2. 对于$41$的每个倍数$n$，该值都能被$41$整除。若素数$p$整除$n^2 + n + 41 = \operatorname{N}(n + \omega)$，则存在范数为$p$的理想，因为$p \nmid n + \omega$。它是主理想，因为$h(-163) = 1$。所以$4p = (2x + y)^2 + 163y^2$，其中$y \neq 0$；从而$p \geq 41$。
3. 当$n = 10$时，值为$121 = 11^2$；当$n = 11$时，值为$143 = 11 \cdot 13$。当$n = 12$时，值是素数$167$。
:::

## 练习题

::: solution exr:qfld-list
一个奇数$d \equiv 1 \pmod 4$必须是无平方因子的且不$1$。这给出了$-19, -15, -11, -7, -3, 5, 13, 17$对于域$\mathbb{Q}(\sqrt d)$。一个偶数$d = 4m$需要$\lvert m \rvert \leq 5$，无平方因子，$m \equiv 2, 3 \pmod 4$。这给出了$m = -5, -2, -1, 2, 3$和$d = -20, -8, -4, 8, 12$对于域$\mathbb{Q}(\sqrt m)$。所有基本判别式共有$13$个。
:::

::: solution exr:qfld-split-23
由@ex:qfld-chi-23可知，素数$2$和$3$分裂，$5$和$7$不分裂。对于$p = 2$和$b = 1$，有$(1 + 23)/8 = 3$，所以该型为$[2, 1, 3]$。对于$p = 3$和$b = 1$，有$(1 + 23)/12 = 2$，所以该型为$[3, 1, 2] \sim [2, -1, 3]$。共轭理想对应相反的型。
:::

::: solution exr:qfld-reduce
判别式是$121 - 140 = -19$。以$k = -1$平移得到$[7, -3, 1]$，交换得到$[1, 3, 7]$，再以$k = -1$平移得到$[1, 1, 5]$。它是约化的。第一次平移把$x$换成$x - y$。所以$7x^2 + 11xy + 5y^2$在$(-1, 1)$处的值等于$[7, -3, 1]$在$(0, 1)$处的值，即$1$。确实，$7 - 11 + 5 = 1$。
:::

::: solution exr:qfld-39
我们需要$a \leq \sqrt{13} < 4$和$b$为奇数。对于$b = \pm 1$，我们有$ac = 10$，由此得到$[1, 1, 10]$、$[2, 1, 5]$和$[2, -1, 5]$。对于$b = \pm 3$，我们有$ac = 12$与$a \geq 3$，由此得到$[3, 3, 4]$。所以$h(-39) = 4$。

$[2, 1, 5]$的类$C$的平方有$e = 1$、$w = 1$、$A = 4$和$B \equiv (1 - 39)/2 = -19 \equiv 5 \pmod 8$。这就是$[4, 5, 4] \sim [4, -3, 3] \sim [3, 3, 4]$。它不是主类，所以$C$的阶为$4$，类群是循环群。
:::

::: solution exr:qfld-norm-nine
由于$10 \equiv 1 \pmod 3$，有$(3) = \mathfrak{p}\mathfrak{p}'$，其中$\mathfrak{p} \neq \mathfrak{p}'$。范数为$9$的理想是$(3)$、$\mathfrak{p}^2$和$\mathfrak{p}'^2$。数$1 + \sqrt{10}$的范数是$-9$，且不能被$3$整除，所以它生成$\mathfrak{p}^2$或$\mathfrak{p}'^2$，其共轭生成另一个理想。单位$\varepsilon = 3 + \sqrt{10}$的范数是$-1$。所以$(1 + \sqrt{10})(3 + \sqrt{10}) = 13 + 4\sqrt{10}$是范数为$9$的生成元，而$13 - 4\sqrt{10}$生成共轭理想。

范数为$1$的单位是$\pm\eta^n$，其中$\eta = \varepsilon^2 = 19 + 6\sqrt{10}$。所以解由下式给出
$$ x + y\sqrt{10} = \pm 3\eta^n, \quad \pm(13 + 4\sqrt{10})\eta^n, \quad \pm(13 - 4\sqrt{10})\eta^n, \qquad n \in \mathbb{Z} . $$
例如$(13 - 4\sqrt{10})\eta = 7 + 2\sqrt{10}$，以及$49 - 40 = 9$。
:::

::: solution exr:qfld-six
这里$d = -24 = (-3) \cdot 8$。在约化型中，$a \leq \sqrt 8 < 3$和$b$都是偶数。这些型是$[1, 0, 6]$和$[2, 0, 3]$；对于$a = b = 2$，数$c = 28/8$不是整数。所以$h(-24) = 2$，有两个属，每个属有一个类。

由@cor:qfld-genus-primes，素数$p \nmid 24$能表示为$x^2 + 6y^2$当且仅当$\chi_{-3}(p) = \chi_8(p) = 1$。这意味着$p \equiv 1 \pmod 3$且$p \equiv \pm 1 \pmod 8$，即$p \equiv 1$或$7 \pmod{24}$。二次型$2x^2 + 3y^2$取那些两个值都为$-1$的素数：$p \equiv 2 \pmod 3$且$p \equiv \pm 3 \pmod 8$，即$p \equiv 5$或$11 \pmod{24}$。它也取素数$2$和$3$。
:::

::: solution exr:qfld-sqrt-three
整数是 $\mathbb{Z}[\sqrt 3]$。设 $\xi = r + s\sqrt 3 \in K$。选取整数 $x, y$，满足 $\lvert r - x \rvert \leq \frac12$ 和 $\lvert s - y \rvert \leq \frac12$，并令 $\kappa = x + y\sqrt 3$。然后
$$ -\frac34 \leq \operatorname{N}(\xi - \kappa) = (r - x)^2 - 3(s - y)^2 \leq \frac14 , $$
所以 $\lvert \operatorname{N}(\xi - \kappa) \rvert < 1$。
:::

::: solution exr:qfld-cycles-60
数 $b$是偶数，且 $b^2 < 60$。$\lvert ac \rvert = (60 - b^2)/4$在 $b = 2$ 时为 $14$，在 $b = 4$ 时为 $11$，在 $b = 6$ 时为 $6$。条件 $b > \lvert a + c \rvert$对 $14 = 1 \cdot 14 = 2 \cdot 7$ 和 $11 = 1 \cdot 11$ 不成立，对 $6 = 1 \cdot 6 = 2 \cdot 3$ 成立，因为 $5 < 6$ 且 $1 < 6$。所以共有八个约化形式。$[a, 6, c]$的右邻是 $[c, 6, a]$，因为当 $c \mid 6$ 时 $6 \equiv -6 \pmod{2c}$。循环为
$$ \begin{gathered} [1, 6, -6], [-6, 6, 1]; \qquad [-1, 6, 6], [6, 6, -1]; \\ [2, 6, -3], [-3, 6, 2]; \qquad [-2, 6, 3], [3, 6, -2] . \end{gathered} $$
所以 $h^+(60) = 4$。单位 $\varepsilon = 4 + \sqrt{15}$ 的范数为 $1$，因此 $h(60) = 2$。由于 $60 = (-3) \cdot 5 \cdot (-4)$ 有三个素因子，共有 $4$ 个属，每个属含一个类。
:::

::: solution exr:qfld-narrow
映射$[\mathfrak{a}]^+ \mapsto [\mathfrak{a}]$是从$\operatorname{Cl}^+(K)$到$\operatorname{Cl}(K)$的满同态。它的核由主理想$(\lambda)$的狭义类组成。如果 $\operatorname{N}(\lambda) > 0$，这类是 $1$。如果 $\operatorname{N}(\lambda) < 0$，那么 $(\lambda) = \lambda/\sqrt d \cdot (\sqrt d)$，且 $\operatorname{N}(\lambda/\sqrt d) = -\operatorname{N}(\lambda)/d > 0$，所以它是 $(\sqrt d)$ 的类。因此核是 $\{1, [(\sqrt d)]^+\}$。

$(\sqrt d)$的类是$1$，当且仅当这个理想有一个范数为正的生成元$u\sqrt d$，并带一个单位$u$。因为 $\operatorname{N}(u\sqrt d) = -d\operatorname{N}(u)$，这意味着存在范数为 $-1$ 的单位。所有单位都是 $\pm\varepsilon^k$，范数为 $\operatorname{N}(\varepsilon)^k$，所以这意味着 $\operatorname{N}(\varepsilon) = -1$。此时核有一个元素，且 $h^+(d) = h(d)$。否则核有两个元素，且 $h^+(d) = 2h(d)$。
:::

::: solution exr:qfld-lucky
每种情况中，$b$都是奇数，且 $\lvert b \rvert \leq a \leq \sqrt{\lvert d \rvert/3}$。当 $d = -43$ 时，有 $a \leq 3$，而 $ac = (b^2 + 43)/4$ 是 $11$ 或 $13$。当 $d = -67$ 时，有 $a \leq 4$，在 $\lvert b \rvert = 1, 3$ 时 $ac$ 是 $17$ 或 $19$。当 $d = -163$ 时，有 $a \leq 7$，而 $ac$ 是 $41, 43, 47$ 或 $53$。这些数都是质数，且 $a < c$，所以 $a = 1$。于是 $b = 1$，只有一个约化形式。

该定理指出，$n^2 + n + 11$在$0 \leq n \leq 9$时为质数，$n^2 + n + 17$在$0 \leq n \leq 15$时为质数，$n^2 + n + 41$在$0 \leq n \leq 39$时为质数。
:::

::: solution exr:qfld-composition
设 $s = (b_1 + b_2)/2$。数 $b_1, b_2, d$ 具有相同的奇偶性，因此 $s$ 和 $(b_1b_2 + d)/2$ 为整数。理想 $\mathfrak{a}_1\mathfrak{a}_2$ 在 $\mathbb{Z}$ 上由四个乘积生成。
$$ a_1a_2, \quad \frac{a_1b_2 + a_1\sqrt d}{2}, \quad \frac{a_2b_1 + a_2\sqrt d}{2}, \quad \frac{\frac{b_1b_2 + d}{2} + s\sqrt d}{2} . $$
由@prop:idfn-quadratic-ideals可知，这个理想等于 $c\bigl(\mathbb{Z}A + \mathbb{Z}\frac{B + \sqrt d}{2}\bigr)$，其中 $c, A \geq 1$ 和 $B$ 是整数。其元素中 $\frac{\sqrt d}{2}$ 的系数是 $c$ 的倍数。据前面的列表，它们是 $\gcd(a_1, a_2, s) = e$ 的倍数。所以 $c = e$。范数为 $e^2A = \operatorname{N}\mathfrak{a}_1\operatorname{N}\mathfrak{a}_2 = a_1a_2$，所以 $A = a_1a_2/e^2$。

我们将最后三个乘积与系数$u$、$v$、$w$结合，得到该元素
$$ \frac12\Bigl(ua_1b_2 + va_2b_1 + w\frac{b_1b_2 + d}{2}\Bigr) + e\frac{\sqrt d}{2} $$
它的元素中，系数为 $e$ 的是 $e\frac{B + \sqrt d}{2} + eAk$，其中 $k \in \mathbb{Z}$。比较系数可得 $B$ 模 $2A$ 的同余式。由 @ex:qfld-form-of-ideal 可知，这个理想的形状是 $[A, B, (B^2 - d)/(4A)]$，因为因子 $e > 0$ 有正范数，不改变狭义类。
:::

::: solution exr:qfld-order-two
$[a, b, c]$的类 $C$ 满足 $C^2 = 1$，当且仅当 $C = C^{-1}$，也就是 $[a, b, c] \sim [a, -b, c]$。若 $b = 0$，两个形式相等。若 $a = b$，取 $k = -1$ 的平移把 $[a, a, c]$ 变为 $[a, -a, c]$。若 $a = c$，交换把 $[a, b, a]$ 变为 $[a, -b, a]$。

反之，假设这三个条件都不成立。约化形式满足 $\lvert b \rvert = a$，则有 $b = a$，所以 $0 < \lvert b \rvert < a < c$。那么 $[a, -b, c]$ 也是约化形式，而且与它不同。由 @thm:qfld-reduced 可知，这两个形式不等价。
:::

::: solution exr:qfld-negative-unit
这里 $d = p$ 和 $t = 1$，所以由 @thm:qfld-genus 可知，只有一个含糊类，即单位元类。理想 $(\sqrt p)$ 的平方是 $(p)$，且 $\operatorname{N}(p) > 0$ 成立，因此其狭义类是含糊的。故 $(\sqrt p) = (u\sqrt p)$，其中 $u$ 是单位，且 $\operatorname{N}(u\sqrt p) = -p\operatorname{N}(u) > 0$。所以 $\operatorname{N}(u) = -1$。由 $u = \pm\varepsilon^k$，得到 $\operatorname{N}(\varepsilon) = -1$；再由 @prop:qfld-narrow 得到 $h^+(p) = h(p)$。不含阶为 $2$ 的元素的群，其阶为奇数，所以 $h(p)$ 为奇数。
:::

::: solution exr:qfld-principal-genus
我们有 $-56 = (-7) \cdot 8$，由 @ex:qfld-genus-56 可知，主类由 $x^2 + 14y^2$ 和 $2x^2 + 7y^2$ 的类组成。第二个型取值 $2$ 和 $7$。对素数 $p \nmid 56$，@cor:qfld-genus-primes 给出条件 $\chi_{-7}(p) = \chi_8(p) = 1$。这意味着 $p \equiv 1, 2, 4 \pmod 7$ 和 $p \equiv 1, 7 \pmod 8$。由中国剩余定理得到六个剩余类：$1, 9, 25$（对 $1$ 模 $8$）和 $15, 23, 39$（对 $7$ 模 $8$）。
:::

::: solution exr:qfld-5460
由 @prop:idfn-class-bound 知，每个类都包含一个 $\mathcal{O}_K$ 中的理想，其范数至多为 $\sqrt{1820} < 43$。该理想是若干范数至多为 $42$ 的素理想的乘积。因此，这些素理想生成类群。

素数 $2, 3, 5, 7, 13$ 是分歧的，它们的理想的平方为 $(p)$。$d$ 模 $11, 17, 19, 23, 29, 31, 41$ 的剩余为 $7, 14, 12, 14, 21, 27, 34$。这些剩余中没有平方数，因此这些素数是惰性的，其理想是主理想。剩下的素数是 $37$。由于 $4^2 + 5460 = 4 \cdot 37 \cdot 37$，存在型 $[37, 4, 37]$，且它属于 $37$ 上方的一个素理想。它是约化的，且满足 $a = c$，因此由 @exr:qfld-order-two 可知，它的类的阶至多为 $2$。共轭理想所在的类是其逆类。

所以类群由阶至多为 $2$ 的元素生成，并且每个类都是含糊的。由于 $t = 5$，由 @thm:qfld-genus 得到 $h(d) = 2^4 = 16$，共有 $16$ 个属。因此每个属包含一个类。
:::

::: solution exr:qfld-real-euclidean
*第1部分和第2部分。* 在两种情况下都有 $\mathcal{O}_K = \mathbb{Z}[\sqrt m]$。假设 $K$ 是范欧几里得域。对于 $\xi = \frac tm\sqrt m$，存在整数 $z, x$ 满足 $\bigl\lvert \operatorname{N}\bigl(z + (x - \frac tm)\sqrt m\bigr) \bigr\rvert < 1$。两边乘以 $m$，并令 $X = mx - t$。于是
$$ \lvert X^2 - mz^2 \rvert < m, \qquad X^2 - mz^2 \equiv t^2 \pmod m . $$
在第1部分中，与 $t^2$ 同类且绝对值小于 $m$ 的数是 $t^2 - 5m$ 和 $t^2 - 6m$。所以 $X^2 - t^2$ 等于 $m(z^2 - 5)$ 或 $m(z^2 - 6)$。模 $8$ 时，有 $t^2 \equiv 1$ 和 $X^2 \equiv 0, 1, 4$，所以左边是 $7$、$0$ 或 $3$。右边的 $z^2 - 5$ 是 $3$、$4$ 或 $7$，$z^2 - 6$ 是 $2$、$3$ 或 $6$。当 $m \equiv 3 \pmod 8$ 时，乘积为 $1, 4, 5$ 和 $6, 1, 2$。当 $m \equiv 7 \pmod 8$ 时，乘积为 $5, 4, 1$ 和 $6, 5, 2$。它们都不是 $0$、$3$ 或 $7$。矛盾。

在第2部分中，这些数是 $t^2 - 2m$ 和 $t^2 - 3m$，所以 $X^2 - t^2$ 是 $m(z^2 - 2)$ 或 $m(z^2 - 3)$。左边模 $8$ 仍是 $7$、$0$ 或 $3$。右边是偶数，所以它模 $8$ 必须为 $0$。但 $m \equiv 2 \pmod 4$，且 $z^2 - 2$ 和 $z^2 - 3$ 都不能被 $4$ 整除。矛盾。

*第3部分。* 长度大于 $2$ 的开区间包含一个奇整数。当 $m \geq 88$ 时，有 $\sqrt{6m} - \sqrt{5m} > 2$；当 $m \geq 40$ 时，有 $\sqrt{3m} - \sqrt{2m} > 2$。所以只剩下较小的 $m$。对 $m \equiv 3 \pmod 4$，取 $t = 9$ 对应 $15$，$t = 11$ 对应 $23$，$t = 13$ 对应 $31$，$t = 15$ 对应 $39, 43$，$t = 17$ 对应 $51, 55$，$t = 19$ 对应 $67, 71$，$t = 21$ 对应 $79, 83, 87$。对 $m \equiv 2 \pmod 4$，取 $t = 5$ 对应 $10$，$t = 7$ 对应 $22$，$t = 9$ 对应 $30, 34, 38$。剩下的无平方因子数是 $3, 7, 11, 19, 35, 47, 59$ 和 $2, 6, 14, 26$。

具有 $m = 14, 26, 35, 47, 59$ 的域需要用其他方法论证。对于其余具有 $m \equiv 2, 3 \pmod 4$ 的域，例如 $m = 2$ 和 $3$，可以证明它们是范欧几里得域。对于 $m = 2$，用 @exr:qfld-sqrt-three 的估计得到 $\lvert \operatorname{N}(\xi - \kappa) \rvert \leq \frac12$。我们不证明完整的列表 @eq:qfld-euclidean-list。在文献中，具有 $m = 97$ 的域曾在这个列表中存在了十年，直到 Barnes 和 Swinnerton-Dyer 在 1952 年将其排除 [@lemmermeyer1995]。
:::

::: solution exr:qfld-table
程序包`quadratic`中的函数`Fundamental`和`Reduced`完成这项工作。共有 $3043$ 个基本判别式。类数 $1$ 出现在 @thm:qfld-class-number-one 的 $9$ 个判别式中，类数 $2$ 出现在 @sec:qfld-euler 的 $18$ 个判别式中，类数 $3$ 出现在 $16$ 个判别式中，从 $-23$ 到 $-907$。最大的类数是 $139$，出现在 $d = -9239$ 处。
:::

::: solution exr:qfld-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.Tactic.Linarith

example (x : ℤ√(-5)) : IsUnit x ↔ x = 1 ∨ x = -1 := by
  rw [← Zsqrtd.norm_eq_one_iff' (by norm_num)]
  constructor
  · intro h
    rw [Zsqrtd.norm_def] at h
    have him : x.im = 0 := by
      by_contra hne
      have : 0 < x.im * x.im := mul_self_pos.mpr hne
      nlinarith [mul_self_nonneg x.re]
    have hre : (x.re - 1) * (x.re + 1) = 0 := by
      rw [him] at h
      linarith
    rcases mul_eq_zero.mp hre with h1 | h1
    · left
      ext
      · simp only [Zsqrtd.re_one]; linarith
      · simpa using him
    · right
      ext
      · simp only [Zsqrtd.re_neg, Zsqrtd.re_one]; linarith
      · simpa using him
  · rintro (rfl | rfl) <;> simp [Zsqrtd.norm_def]
```

单位 $x$ 的范数为 $1$，所以它的两个坐标满足 $x_1^2 + 5x_2^2 = 1$。如果第二个坐标 `x.im` 不是 $0$，那么它的平方至少为 $1$，两坐标平方之和至少为 $5$。所以第二个坐标为 $0$，且 $(x_1 - 1)(x_1 + 1) = 0$。
:::
