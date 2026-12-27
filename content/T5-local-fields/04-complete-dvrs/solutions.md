---
title: 答案与解法
---

## 自我检测

::: answer chk:lcdv-opening
1. 数字$8 = 1 + 7$的层次是$1$，取两次七次方把它移到层次$3$。所以答案是$3$。
2. $(1 + t^2)^{25} = 1 + t^{50}$的层次是$50$。数字$26 = 1 + 5^2$的层次是$2$，而$26^{25}$的层次是$4$。
3. $u^2 - 1 = (u - 1)(u + 1)$是两个连续偶数的乘积，其中一个是$4$的倍数。
:::

::: answer chk:lcdv-modules
1. $M$由一个元素生成，所以$M \cong \mathbb{Z}_p$，或$M \cong \mathbb{Z}/p^n$（其中$n \geq 1$）。
2. $\sum_j c_{ij}\pi^j$ 的和在 $\mathcal{O}_K$ 中收敛。
3. 由@ex:lcdv-gaussian，$e_K = 2$、$f = 1$和$q = 2$。
:::

::: answer chk:lcdv-teichmuller
1. $2^7 = 128 \equiv 30$和$3^7 = 2187 \equiv 31 \pmod{49}$。所以$[2] \equiv 30$和$[3] \equiv 31$。
2. 这些常数$a \in \mathbb{F}_9$。它们保持乘积，且位于自己的类中，所以$[a] = a$。
3. 元素$a$对于每个$n$，都必须在$k$中有$p^n$次方根。在$\mathbb{F}_p(s)$中，只有$\mathbb{F}_p$中的元素具有这个性质。
:::

::: answer chk:lcdv-equal
1. $\mathbb{Q}_p$中的域的特征为$0$。
2. 剩余域是$\mathbb{F}_4$，所以$K \cong \mathbb{F}_4((X))$，其中$P$对应于$X$。$t$的类的阶为$3$。所以$\lim t^{4^n}$是一个阶为$3$的元素。
3. 不能。若$\mathbb{Q}((X))$中$2$有一个平方根，它就位于$\mathbb{Q}[[X]]$中，且其常数项将是$2$的有理平方根。该完备化包含满足$\theta^2 = 2$的$\theta$。
:::

::: answer chk:lcdv-filtration
1. 两种情形下都是$q = 2$，所以指数是$1 \cdot 2^2 = 4$。
2. 这里$e = 2$，且$n = 1$是临界层次，此时$c = 1$。类$1$在$\mathbb{F}_3$中的像为$1^3 + 1 = 2 \neq 0$。所以层次恰好为$3$。直接计算得$(1 + \pi)^3 = 1 + 3\pi + 3\pi^2 + \pi^3 = 1 + 2\pi^3 + \pi^4$。
3. 取 $e = 1$ 和 $n = 1 > \frac1{p - 1}$（见 @lem:lcdv-p-power 的第二部分）。对于 $p = 2$，我们需要 $n = 2$。因此，$1 + 8\mathbb{Z}_2$ 的每个元素都是平方数，而 $1 + 4\mathbb{Z}_2$ 的元素并非都是平方数。
:::

::: answer chk:lcdv-logarithm
1. $\exp x$对应$x \in 3\mathbb{Z}_3$，$\log u$对应$u \in 1 + 3\mathbb{Z}_3$。
2. $x^n/n$项与$x = 7$的估值为$n$（当$n < 7$时），而至少为$6$（当$n \geq 7$时）。所以含$n \leq 3$的那三项就够了。
3. $\log 11 = 10 - 50 + \frac{1000}3 - \cdots \equiv 85 \pmod{125}$，因为从第三项起，所有项都被$125$整除。条件是$a\log 6 \equiv \log 11 \pmod{125}$，所以$55a \equiv 85$且$11a \equiv 17 \pmod{25}$。这得到$a \equiv 22$。事实上$6^{22} \equiv 11 \pmod{125}$。
:::

::: answer chk:lcdv-units
1. 我们有 $v_2(5^a - 1) = v_2(\log 5^a) = 2 + v_2(a)$。因此条件是 $16 \mid a$。
2. $d = 2$、$q = 3$和$p^r = 3$，所以$K^\times \cong \mathbb{Z} \times \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}_3^2$。
3. $(1 + t)^2(1 + t^3) = (1 + t^2)(1 + t^3) = 1 + t^2 + t^3 + t^5$，模 $t^4$ 这就是给定的元素。
:::

::: answer chk:lcdv-powers
1. 对$\mathbb{Q}_5$，它是$4 \cdot 4 = 16$。对$\mathbb{Q}_2$，我们有$\lvert 4 \rvert^{-1} = 4$和$\mu_4(\mathbb{Q}_2) = \{\pm1\}$，所以它是$4 \cdot 2 \cdot 4 = 32$。
2. $U_K^3$的指数是$\lvert \mu_3(\mathbb{Q}_p) \rvert/\lvert 3 \rvert_p$。它恰好为$1$当且仅当$p \equiv 2 \pmod 3$成立，其中包括$p = 2$。
3. $-1 \equiv 7 \pmod 8$属于$7$类。数字$\frac12 = 2 \cdot \frac14$属于$2$类，而$24 = 4 \cdot 6$属于$6$类。
:::

::: answer chk:lcdv-classification
1. $K$的特征是$0$且$p = 5$，其中$f = 2$且$e_K = 3$。因此$K$是$\mathbb{Q}_5$的次数为$6$的扩张。
2. 不对。完备域包含$\mathbb{Q}$，因此其特征为$0$。
3. 当$n \leq 9$时，$n - v_3(n)$都小于$10$；当$n = 10, 11, 12$时，它们为$10, 11, 11$。因此$T = 9$，且$g = 2$。
:::

## 练习题

::: solution exr:lcdv-teichmuller-seven
由@thm:lcdv-teichmuller的第2部分可知，$[3] \equiv 3^{49} \pmod{7^3}$。我们有$3^7 = 2187 \equiv 129 \pmod{343}$和$129^7 \equiv 325$。因此$[3] \equiv 325 = 3 + 4 \cdot 7 + 6 \cdot 7^2$。$3$类在$\mathbb{F}_7^\times$中的阶为$6$，且$3^3 \equiv -1$。所以$[3]^3 = [-1] = -1$。作为检验，$325 \equiv -18$，$18^2 = 324 \equiv -19$和$18 \cdot 19 = 342 \equiv -1$，故$(-18)^3 = -18 \cdot 324 \equiv 18 \cdot 19 \equiv -1 \pmod{343}$。
:::

::: solution exr:lcdv-ten
$\mathbb{Z}_3$中的单位$10 = 1 + 3^2$的层级为$2$。这里$e = 1$且$2 > \frac12$，因此每立方一次，层级增加$1$（@lem:lcdv-p-power）。指数是$n + 2$。

所以$3^{n + 2}$整除$10^{3^n} - 1$，且当$n \geq 1$时不整除$10^{3^{n - 1}} - 1$。$10$模$3^{n + 2}$的阶是$3^n$的因数，因此为$3^n$。这就是$\frac1{3^{n + 2}}$的十进制小数的循环节长度。例如$\frac1{27} = 0.037037\ldots$。
:::

::: solution exr:lcdv-squares-five
$2$类不是$\mathbb{F}_5$中的平方数。所以$1, 2, 5, 10$是@cor:lcdv-square-classes的代表元。我们有$-1 \equiv 2^2$，所以$-1$属于$1$类。单位$3$不是平方数，所以它属于$2$类。我们有$30 = 5 \cdot 6$和$6 \equiv 1$，所以$30$属于$5$类。数$\frac4{45} = 5^{-1}(\frac23)^2 = 5 \cdot (\frac2{15})^2$属于$5$类。
:::

::: solution exr:lcdv-cubes-seven
$\mathbb{F}_7^\times$有阶为$3$的元素，因此$\mu_3(\mathbb{Q}_7)$有三个元素，且$\lvert 3 \rvert_7 = 1$。指数是$3 \cdot 3 = 9$。$\mathbb{F}_7^\times$中的立方是$\pm1$，而$1, 2, 4$表示这些立方剩余类的代表元。所以代表元是$7^i \cdot \{1, 2, 4\}$，其中$i = 0, 1, 2$，即$1, 2, 4, 7, 14, 28, 49, 98, 196$。
:::

::: solution exr:lcdv-log-two
1. 对$\mathbb{Q}_2$，我们有$\frac e{p - 1} = 1$，所以$n = 2$在@thm:lcdv-log-exp的第2部分中符合条件。对数是一个双射$U^{(2)} \to \mathfrak{m}^2$。
2. 我们有$1 + 2\mathbb{Z}_2 = \{\pm1\} \times (1 + 4\mathbb{Z}_2)$和$\log(-1) = 0$。因此像又是$4\mathbb{Z}_2$，每个点的原像是一对$u, -u$。
:::

::: solution exr:lcdv-exp-p
$p^n/n!$项的估值为$n - \frac{n - s_p(n)}{p - 1} \geq n - \frac{n - 1}{p - 1}$。当$p \geq 5$且$n \geq 3$时，它至少为$n - \frac{n - 1}4 \geq \frac52$，因此至少为$3$。剩下的项满足$n \leq 2$。

当$p = 3$时，对$n = 1, \dots, 6$的估值为$1, 2, 2, 3, 4, 4$。当$n \geq 6$时，它们至少为$n - \frac{n - 1}2 \geq \frac72$。所以
$$ \exp(3) \equiv 1 + 3 + \frac92 + \frac{27}6 = 4 + 9 = 13 \pmod{27} . $$
$\frac{27}6$这一项要计入，这正是$p = 3$成为例外的原因。
:::

::: solution exr:lcdv-roots-of-unity
设$\zeta \in \mathbb{Q}_p$的阶为素数$l$。若$l \neq p$，则$\zeta$是阶与$p$互素的$p - 1$次单位根之一，因此$l$整除$p - 1$；而每个这样的$l$都对应一个阶为$l$的元素。若$l = p$，则由@cor:lcdv-p-roots可知$p - 1$整除$1$，因此$p = 2$且$\zeta = -1$。

在$\mathbb{Q}_2$中，奇数阶的单位根构成一个阶为$1$的群。阶为$2$的幂的单位根构成循环群。如果其中有阶为$4$的元素$i$，那么$-1$就会是$\mathbb{Q}_2$中的平方元，但$-1 \not\equiv 1 \pmod 8$。所以$\pm1$就是$\mathbb{Q}_2$中全部的单位根。在$\mathbb{Q}_3$中，阶与$3$互素的单位根有两个，但没有阶为$3$的单位根。所以又只剩$\pm1$。
:::

::: solution exr:lcdv-teichmuller-sum
1. $-1$类的阶为$2$，因为$p$是奇数。该类中的元素$-1 \in K$是阶与$p$互素的单位根，因此$[-1] = -1$且$[-a] = [-1][a] = -[a]$。在$\mathbb{Z}_5$中，我们有$[1] + [2] \equiv 1 + 7 = 8 \pmod{25}$和$[3] \equiv 18$。

2. $2$的类在$\mathbb{F}_7^\times$中的阶为$3$，所以$x = [2]$满足$x^2 + x + 1 = 0$。因此$1 + x = -x^2 = [-4] = [3]$。

3. 除以$[a]$，并令$x = [b/a]$。若$b/a$的阶为$3$，则$x$的阶也如此。如第 2 部分，$1 + x = -x^2 = [-(b/a)^2] = [1 + b/a]$，因为在$k$中$1 + b/a + (b/a)^2 = 0$。

反之，设$1 + x = y$，其中单位根$x$和$y = [1 + b/a]$。域$\mathbb{Q}(x)$是数域，且可嵌入$\mathbb{C}$。在那里$\lvert x \rvert = \lvert 1 + x \rvert = 1$。于是$1 = (1 + x)(1 + \bar x) = 2 + x + \bar x$，$x$的实部为$-\frac12$，而$x$是三次单位根且满足$x \neq 1$。所以$x$的阶为$3$，它的类$b/a$的阶也如此。
:::

::: solution exr:lcdv-binomial
1. 对整数$a \geq 0$，数$\binom an$是整数。多项式函数$a \mapsto \binom an$在$\mathbb{Z}_p$上连续，非负整数$a \geq 0$在$\mathbb{Z}_p$中稠密，而$\mathbb{Z}_p$在$\mathbb{Q}_p$中是闭集。所以$\binom an \in \mathbb{Z}_p$。如果$K$的特征为$p$，就取这个数在$\mathbb{F}_p \subset K$中的像。

设 $x = u - 1$。级数的各项至少具有估值 $n$，因此级数收敛。设 $a_j \geq 0$ 为满足 $a_j \to a$ 的整数。对每个 $N$，当 $n < N$ 时，数值 $\binom{a_j}n$ 收敛于 $\binom an$。因此，当 $j$ 足够大时，和式 $\sum_n \binom{a_j}nx^n = u^{a_j}$ 与 $\sum_n \binom anx^n$ 在模 $\pi^N$ 下同余。左边的和收敛于 $u^a$。

2. 取$a = \frac12$和$x = 5$，得$\binom a2 = -\frac18$，且从$n = 3$开始的各项都被$125$整除。所以$6^{1/2} \equiv 1 + \frac52 - \frac{25}8 \pmod{125}$。模$125$有$\frac52 = 5 \cdot 63 \equiv 65$和$\frac18 \equiv 47$，因此$-\frac{25}8 \equiv -1175 \equiv 75$。和为$141 \equiv 16$。确实，$16^2 = 256 \equiv 6 \pmod{125}$。
:::

::: solution exr:lcdv-finite-index
设$H \subseteq U_K$的指数为$m$。那么对一切$u \in U_K$都有$u^m \in H$。由@prop:lhen-powers，每个满足$\lvert u - 1 \rvert < \lvert m \rvert^2$的$u$都是$v^m$，其中$\lvert v - 1 \rvert < \lvert m \rvert \leq 1$，因此$v$是单位。所以$H$包含某个$U_K^{(n)}$，并且它是开集。对指数为$m$的$H \subseteq K^\times$，有$K^{\times m} \subseteq H$，且$K^{\times m}$是开集。
:::

::: solution exr:lcdv-finite-index-p
设$V$为$U_K^{(1)}$除以$p$次幂群的商。由@thm:lcdv-units-p知，它等于无限多个$\mathbb{F}_p$的乘积，因此是$\mathbb{F}_p$上的无限维向量空间。每个非零线性映射$V \to \mathbb{F}_p$的核的指数为$p$。线性映射可对基取任意值，因此存在不可数多个线性映射。每个核仅属于$p - 1$个非零映射，因此$U_K^{(1)}$中有不可数多个指数为$p$的子群。

一个开子群包含某个$U_K^{(n)}$。有限群$U_K^{(1)}/U_K^{(n)}$有有限多个子群。因此，开子群只有可数多个。所以存在某个指数为$p$的子群不是开子群。
:::

::: solution exr:lcdv-iwasawa-log
1. 设$x \in K^\times$满足$v_K(x) = n$，并设$M = e_K(q - 1)$。元素$x^{e_K}p^{-n}$是单位，因此$u = x^Mp^{-n(q - 1)}$是主单位。如果$\log_\lambda$存在，那么$M\log_\lambda(x) = n(q - 1)\lambda + \log u$。所以这样的映射至多有一个，即
$$ \log_\lambda(x) = \frac{n(q - 1)\lambda + \log(x^Mp^{-n(q - 1)})}M . $$
这个公式定义了一个同态，因为$x \mapsto n$是同态，$\log$也是同态。对$x \in U_K^{(1)}$，它给出$\frac1M\log(x^M) = \log x$。对$x = p$，我们有$n = e_K$和$u = p^Mp^{-M} = 1$，其值为$\lambda$。

2. $\log_0(x) = 0$表示$u$是单位根。因此$x$的某个正幂是$p$的幂。反过来，$x^s = p^r$且$s \geq 1$可推出$s\log_0(x) = r\log_0(p) = 0$。所以核由这样的$x$组成：其某个正幂属于$p^{\mathbb{Z}}$。

3. $\log_0(10) = \log_0(2) = \frac14\log 16$. 用$x = 15$可得$\log 16 \equiv 15 - \frac{225}2 \pmod{125}$，因为第三项$\frac{15^3}3 = 1125$以及所有后续项均可被$125$整除。模$25$时，这等于$15$。所以$\log_0(10) \equiv \frac{15}4 \equiv 15 \cdot 19 = 285 \equiv 10 \pmod{25}$。
:::

::: solution exr:lcdv-degree-p
1. Eisenstein准则的证明在$\mathbb{Z}_p$上同样成立。设$g$是$\mathbb{Z}_p$上的首一多项式，次数为$n \geq 1$，其余系数都能被$p$整除，常数项不能被$p^2$整除。若$g = g_1g_2$能分解为$\mathbb{Q}_p$上两个正次首一因式的乘积，则由乘法Gauss范数（@thm:labs-gauss-norm）可知，这两个因式的系数都属于$\mathbb{Z}_p$。模$p$时，两个因式都是$x$的幂。因此，两个常数项都能被$p$整除，它们的乘积能被$p^2$整除。这与前提矛盾。多项式$x^p - p$就具有这种形式。对$\alpha$，取$\alpha - 1$的多项式，即
$$ (y + 1)^p - 1 - p = y^p + \sum_{i = 1}^{p - 1} \binom piy^i - p . $$

2. 一个$\mathbb{Q}_p$上的同构把$\beta$映为$\mathbb{Q}_p(\alpha)$中的一个$p$次根$p$。于是我们假设$\beta \in \mathbb{Q}_p(\alpha)$。设$\zeta$的阶为$p$，设$F = \mathbb{Q}_p(\zeta)$和$r = [F : \mathbb{Q}_p]$。$F$的伽罗瓦群可嵌入$\mathbb{F}_p^\times$，所以$r$整除$p - 1$。$L = F(\alpha)$在$\mathbb{Q}_p$上的次数能同时被$p$和$r$整除，且不超过$pr$。所以$[L : F] = p$，并且$L$是$F$的伽罗瓦扩张，次数为$p$，且包含$\beta$。设$\sigma$是满足$\sigma(\alpha) = \zeta\alpha$的自同构。则$\sigma(\beta) = \zeta^j\beta$对某个$j$成立，于是$c = \beta\alpha^{-j}$被$\sigma$固定，从而属于$F$。它的$p$次幂是$c^p = p(1 + p)^{-j}$。由$F$到$\mathbb{Q}_p$的范数得
$$ N(c)^p = p^r(1 + p)^{-jr} . $$
左边的赋值能被$p$整除，右边的赋值是$r < p$，其中$r \geq 1$。这是矛盾。
:::

::: solution exr:lcdv-gaussian-units
1. 由@ex:lcdv-gaussian可知$e_K = 2$和$f = 1$，因此$q = 2$、$d = 2$和$U_K = U_K^{(1)}$。元素$i$的阶为$4$。阶为$8$的元素将是$x^4 + 1$的一个根。结合$x = y + 1$，得$y^4 + 4y^3 + 6y^2 + 4y + 2$，它在$\mathbb{Q}_2$上不可约（由艾森斯坦准则@exr:lcdv-degree-p）。因此该元素对$\mathbb{Q}_2$的次数为$4$，但$K$的次数为$2$。现在使用@thm:lcdv-units-zero。

2. $\mu_2(K) = \{\pm1\}$，且$\lvert 2 \rvert_K = \frac14$。指数为$2 \cdot 4 = 8$。由@prop:lhen-powers，每个满足$v_K(u - 1) > 2v_K(2) = 4$的$u$都是平方。

3. 临界级别是$\frac e{p - 1} = 2$。由@lem:lcdv-p-power可知，级别为$1$的单位的平方，其级别为$2$。级别为$2$的单位的平方，其级别至少是$5$，因为$a^2 + ca = a^2 + a$在$\mathbb{F}_2$上等于$0$。级别为$n \geq 3$的单位的平方，其级别为$n + 2 \geq 5$。所以平方的级别为$2$，或者至少为$5$。

单位$i$和$2 + i$的级别是$1$，因为$i - 1 = i\pi$和$2 + i - 1 = \pi$。乘积$i(2 + i) = -1 + 2i$的级别是$3$，因为$-2 + 2i = 2i(1 + i) = \pi^3$。数$5 = 1 + 4$的级别是$4$。级别为$4$的因子不会改变较低的级别。所以，从$i, 2 + i, 5$中任取若干个相乘，所得七个乘积的级别是$1, 1, 3, 4, 1, 1, 3$，而且它们都不是平方。因此，这三个元素构成$U_K$模平方的一个基，该群有$8$个元素。

$\mathbb{Z}_2$-模$U_K$是分离模，因为$u^{2^n} \to 1$一致成立。由@lem:lcdv-generators对环$\mathbb{Z}_2$的结果，元素$i, 2 + i, 5$生成该模。模去挠部分后，$U_K$是秩为$2$的自由模，由$2 + i$和$5$生成，所以它们构成该模的一组基。若$i^a(2 + i)^b5^c = 1$，则$b = c = 0$，进而$a = 0$。
:::

::: solution exr:lcdv-other-coefficient-field
1. 设$\varphi$把$g(s) \in \mathbb{Q}[s]$映为$g(s + t) \in k[[t]]$。对$g \neq 0$，常数项是$g(s) \neq 0$，所以$g(s + t)$是单位。于是$\varphi$延拓为域同态$k \to k[[t]]$，其像为$\mathbb{Q}(s + t)$。$\varphi(a)$的类是$a$。所以这个像是系数域，且包含$s + t$，它不是常数。

2. 设$k_0$是系数域，满足$s: k \to k_0$，设$a \in k$，并设$g$是它在$\mathbb{Q}$上的极小多项式。同构$s$在$\mathbb{Q}$上是恒等映射，所以$g(s(a)) = 0$。常数$a$是$g$在同一类中的根。这个根模$t$是单根。由@prop:lhen-newton中的唯一性，得$s(a) = a$。
:::

::: solution exr:lcdv-leopoldt
1. 每个$U_{F_v}/U_v^{(1)}$都是有限群，而$p$上至多有两个位置。所以$E_1$是从$E$到某个有限群的同态的核。

2. 实域$F$中的单位根是$\pm1$，所以$\varepsilon$不是单位根，它在$F_v$中的像也不是单位根。由@thm:lcdv-log-exp的第3部分，$\log\varepsilon \neq 0$。由狄利克雷定理（@thm:unth-dirichlet），群$E$的秩为$1$，所以$E_1$是$\{\pm1\}$的一个子群与$\varepsilon_0^{\mathbb{Z}}$的乘积，其中$\varepsilon_0 \neq \pm1$。从$\mathbb{Z}_p$到各$U_v^{(1)}$的乘积的映射$a \mapsto \varepsilon_0^a$是连续的，且其像是紧的。所以这个像是$\varepsilon_0^{\mathbb{Z}}$的闭包。该映射是单射，因为$\log(\varepsilon_0^a) = a\log\varepsilon_0$。所以$E_1$的闭包的秩为$1$。

3. 兰兰生成$\varepsilon_1, \varepsilon_2$在$E_1$中的一个有限指数子群。我们需要证明：若$a, b \in \mathbb{Z}_p$和$\varepsilon_1^a\varepsilon_2^b = 1$在$U_v^{(1)}$中对所有$v \mid p$成立，则$a = b = 0$。对整数$a, b$，这是成立的，因为$F$嵌入$F_v$。对$a, b \in \mathbb{Z}_p$，元素$\varepsilon_1^a\varepsilon_2^b$一般不在$F$中，它并不能说明$F$的单位。必须证明向量$(\log\varepsilon_i)_v$在$\mathbb{Q}_p$上线性无关。当$F$是$\mathbb{Q}$的阿贝尔扩张时，该猜想由$p$-进形式的贝克对数定理[@washington1997，第5章]所证实。截至2026年12月，一般情形尚无经过同行评审的证明。OpenAI于2026年12月8日的一篇预印本[@openai2026r]声称该猜想对所有数域和所有素数都成立，但本文并未使用这一结果。
:::

::: solution exr:lcdv-compute-index
我们需要$p$以及$K$的特征；对于特征$0$，还需要$d$、$q$，以及$p$次单位根群的阶$p^r$。于是$\lvert \mu_m(K) \rvert = \gcd(m, (q - 1)p^r)$，其指数为$m\lvert \mu_m(K) \rvert p^{dv_p(m)}$。对$\mathbb{Q}_2(i)$，有$q = 2$和$2^r = 4$。对$\mathbb{Q}_2(\sqrt5)$，有$q = 4$和$2^r = 2$。对$\mathbb{Q}_3(\sqrt{-3})$和$\mathbb{Q}_3(\sqrt3)$，有$q = 3$，并且$3^r$是$3$和$1$。

| $K$ | $m = 2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Q}_2$ | $8$ | $3$ | $32$ | $5$ | $24$ |
| $\mathbb{Q}_3$ | $4$ | $9$ | $8$ | $5$ | $36$ |
| $\mathbb{Q}_5$ | $4$ | $3$ | $16$ | $25$ | $12$ |
| $\mathbb{Q}_7$ | $4$ | $9$ | $8$ | $5$ | $36$ |
| $\mathbb{Q}_2(i)$ | $16$ | $3$ | $256$ | $5$ | $48$ |
| $\mathbb{Q}_2(\sqrt5)$ | $16$ | $9$ | $128$ | $5$ | $144$ |
| $\mathbb{Q}_3(\sqrt{-3})$ | $4$ | $81$ | $8$ | $5$ | $324$ |
| $\mathbb{Q}_3(\sqrt3)$ | $4$ | $27$ | $8$ | $5$ | $108$ |
| $\mathbb{F}_4((t))$ | $\infty$ | $9$ | $\infty$ | $5$ | $\infty$ |
| $\mathbb{F}_9((t))$ | $4$ | $\infty$ | $16$ | $5$ | $\infty$ |

由@prop:lhen-powers可知，若$N \geq 2v_p(m) + 1$，则$1 + p^N\mathbb{Z}_p$中的所有元素都是$m$次幂。所以，模$p^N$计数，并配上这个$N$，就是一种证明。函数`CountIndex`在`examples/T5/units`中完成了这一步。
:::

::: solution exr:lcdv-lean-dvr
```lean
import Mathlib.NumberTheory.Padics.PadicIntegers
import Mathlib.RingTheory.DiscreteValuationRing.Basic

theorem eq_unit_mul_pow {p : ℕ} [Fact p.Prime] {x : ℤ_[p]} (hx : x ≠ 0) :
    ∃ (n : ℕ) (u : ℤ_[p]ˣ), x = u * (p : ℤ_[p]) ^ n :=
  ⟨x.valuation, PadicInt.unitCoeff hx, PadicInt.unitCoeff_spec hx⟩

theorem padicInt_isDVR (p : ℕ) [Fact p.Prime] :
    IsDiscreteValuationRing ℤ_[p] := by
  apply IsDiscreteValuationRing.ofHasUnitMulPowIrreducibleFactorization
  refine ⟨p, PadicInt.irreducible_p, fun {x} hx => ?_⟩
  obtain ⟨n, u, h⟩ := eq_unit_mul_pow hx
  exact ⟨n, u, by rw [h, mul_comm]⟩
```
引理`PadicInt.unitCoeff_spec`把$x$按$p$的正确幂次相除。第二个定理给出了由单个不可约元素给出的定义：每个$x \neq 0$都是$p$的幂乘以一个单位。
:::
