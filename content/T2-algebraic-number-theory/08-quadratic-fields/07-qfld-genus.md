---
title: 亏格理论
---

一类形式可以取很多值，而同余看不全它们。本节找出这一类中同余能看到的部分。第一个工具是一个关于二次型的定理。它在T1中陈述过，但当时只证明了一个方向。

## 勒让德定理

::: theorem thm:qfld-legendre (勒让德条件已足够) {lean="none: the theorem of Legendre on ternary quadratic equations needs a lattice argument of Minkowski with many congruences, which Mathlib does not have"}
设$a$、$b$、$c$为非零的平方自由整数，两两互素，且不全同号。假设$-bc$是模$\lvert a \rvert$的平方，$-ca$是模$\lvert b \rvert$的平方，$-ab$是模$\lvert c \rvert$的平方。则方程$ax^2 + by^2 + cz^2 = 0$有非全零的整数解。
:::

条件的必要性属于@thm:dio-legendre。

::: proof
这些条件在重新排列系数或改变所有符号时不会发生变化。因此设$a > 0$和$b, c < 0$。设$f = ax^2 + by^2 + cz^2$。

*一种特殊情形。* 若$b = c = -1$，则$-1$是模$a$的平方。所以没有素数$q \equiv 3 \pmod 4$整除$a$，由@thm:sqs-two-squares得$a = y^2 + z^2$。其解为$(1, y, z)$。从现在起设$bc \neq 1$。

*线性形式。* 设$p$是整除$a$的素数，且设$k^2 \equiv -bc \pmod p$。则
$$ bf \equiv (by)^2 + bcz^2 \equiv (by - kz)(by + kz) \pmod p , $$
且$b$模$p$可逆。所以当$p \mid L_p(x, y, z)$时$p \mid f(x, y, z)$，于是有整系数的线性形式$L_p(x, y, z)$满足此式。同样，对整除$b$或$c$的素数，我们找到$L_p$。数$abc$平方自由。所以若对所有$p \mid abc$有$p \mid L_p(x, y, z)$，则$abc \mid f(x, y, z)$。

*盒子。* 考虑具有
$$ 0 \leq x \leq \sqrt{bc}, \qquad 0 \leq y \leq \sqrt{\lvert ca \rvert}, \qquad 0 \leq z \leq \sqrt{\lvert ab \rvert} . $$
它们的个数大于$\sqrt{bc}\sqrt{\lvert ca \rvert}\sqrt{\lvert ab \rvert} = abc$。对所有$p \mid abc$，值$L_p$模$p$的余数只有$\prod p = abc$种可能。所以有两个不同的点具有相同的余数。它们的差$(x, y, z) \neq 0$满足$abc \mid f(x, y, z)$，且
$$ x^2 \leq bc, \qquad y^2 \leq \lvert ca \rvert, \qquad z^2 \leq \lvert ab \rvert . $$

*大小。* 数字$bc > 1$是无平方因子的，所以$x^2 < bc$和$f \leq ax^2 < abc$。另一方面$f \geq by^2 + cz^2 \geq -2abc$。相等需要$y^2 = \lvert ca \rvert$和$z^2 = \lvert ab \rvert$。这些数都是无平方因子的，所以$a = 1$和$b = c = -1$，而我们已经排除了这种情况。因此$f = 0$或$f = -abc$。在第一种情况下问题得证。在第二种情况下我们使用恒等式
$$ a(xz + by)^2 + b(yz - ax)^2 + c(z^2 + ab)^2 = (z^2 + ab)(f + abc) . $$ {#eq:qfld-legendre-identity}
右边是$0$。若$z^2 + ab \neq 0$，这就是解。若$z^2 = -ab$，则平方自由的数$-ab$等于$1$，所以$a = 1$且$b = -1$，而$(1, 1, 0)$是解。
:::

## 一个类的不变量

设$d = d_1 \cdots d_t$为基本判别式，配以其素判别式。下一个引理说明了这些同余的由来。

::: lemma lem:qfld-norm-character (元素的范数) {lean="none: the lemma is stated through prime discriminants, which Mathlib does not have"}
设$\gamma \in \mathcal{O}_K$的范数$n > 0$与$d$互素，则对所有$i$有$\chi_{d_i}(n) = 1$。
:::

::: proof
我们有$4n = x^2 - dy^2$。若对奇素数$q$有$d_i = q^*$，则$4n \equiv x^2 \pmod q$，所以$\left(\frac nq\right) = 1$。设$d = 4m$。则$n = x^2 - my^2$为奇数。若$m \equiv 3 \pmod 4$，则$d_i = -4$，且$x$、$y$中有一个为偶数，所以$n \equiv 1 \pmod 4$。若$m$为偶数，则$x$为奇数。当$y$为偶数时，得到$n \equiv 1 \pmod 8$。当$y$为奇数时，得到$n \equiv 1 - m \pmod 8$。若$d_i = 8$，则$m/2 \equiv 1 \pmod 4$且$1 - m \equiv -1$，从而$\chi_8(-1 + 8k) = 1$。若$d_i = -8$，则$m/2 \equiv -1 \pmod 4$且$1 - m \equiv 3$，从而$\chi_{-8}(3) = 1$。
:::

判别式$d$的每个形式$f$都有与$d$互素的正值。事实上，对每个素数$p \mid d$，$f(1, 0) = a$、$f(0, 1) = c$和$f(1, 1) = a + b + c$中有一个与$p$互素，因为$f$是本原的。由中国剩余定理，存在$(x, y)$，使$f(x, y)$与$d$互素。我们可以给$x$和$y$加上$d$的倍数，从而使$f(x, y) > 0$，因为满足$f > 0$的向量包含任意大小的圆盘。

设$C$为一个狭义类，设$n$是$C$的这样一个取值。我们定义
$$ \psi_i(C) = \chi_{d_i}(n), \qquad i = 1, \dots, t . $$ {#eq:qfld-genus-characters}
由@lem:qfld-values，取值$n$是$C$中$\mathcal{O}_K$的理想的范。若$\mathfrak{a}$和$\mathfrak{b}$是两个这样的理想，则$\mathfrak{a}\mathfrak{b}' = (\gamma)$，其中$\operatorname{N}(\gamma) = \operatorname{N}\mathfrak{a}\operatorname{N}\mathfrak{b} > 0$。因此由引理$\chi_{d_i}(\operatorname{N}\mathfrak{a}) = \chi_{d_i}(\operatorname{N}\mathfrak{b})$，且$\psi_i$是良定义的。它是从$\operatorname{Cl}^+(K)$到$\{1, -1\}$的同态。所有$\psi_i(C)$的乘积是$\chi_d(\operatorname{N}\mathfrak{a})$。这等于$1$，因为$\operatorname{N}\mathfrak{a}$是分裂素数$p$的乘积与惰性素数的平方的乘积。

::: definition def:qfld-genus (属) {lean="none: the genus characters act on the classes of binary quadratic forms, which Mathlib does not have"}
判别式为$d$的两类形式，若所有$\psi_i$在它们上取值相同，则属于同一属。**一个形式的属**是与它的类同属的所有类的集合。**主属**是主形式的属，即满足对所有$i$$\psi_i(C) = 1$的类的群。一个**歧义类**是满足$C^2 = 1$的狭义类$C$。
:::

::: theorem thm:qfld-genus (高斯属定理) {lean="none: the proof uses the genus characters of forms and the theorem of Legendre, and Mathlib has neither"}
设$d$为基本判别式，设$t$为整除$d$的素数个数。

1. 主属是$\operatorname{Cl}^+(K)$中平方$C^2$的群。
2. 恰好有$2^{t-1}$个模糊类。
3. 共有$2^{t-1}$个属，每个属有$h^+(d)/2^{t-1}$个类。所有乘积为$1$的符号向量$(\psi_1, \dots, \psi_t)$都会出现。
:::

::: proof
*第1部分。* 平方在每个$\psi_i$的核中。反过来，设对每个$i$都有$\psi_i(C) = 1$。取$\mathcal{O}_K$的一个理想$\mathfrak{a}$，它属于$C$，其中$n = \operatorname{N}\mathfrak{a}$与$d$互素，并写成$n = n_0s^2$，其中$n_0$无平方因子。设$K = \mathbb{Q}(\sqrt m)$，其中$m$无平方因子。我们把@thm:qfld-legendre用于
$$ X^2 - mY^2 - n_0Z^2 = 0 . $$
这些系数无平方因子，两两互素，且不全同号。我们需要$n_0$是模$\lvert m \rvert$的平方。对奇素数$q \mid m$，这即$\chi_{q^*}(n) = 1$；模$2$时一切都是平方，中国剩余定理把各素数合在一起。我们还需要$m$是模$n_0$的平方。素数$p \mid n_0$整除$\operatorname{N}\mathfrak{a}$的奇次幂，所以它不是惰性的。它不整除$d$，所以它分裂，且$m$是模$p$的平方。

所以存在解。在该解中$Z \neq 0$，因为$m$不是平方数。于是$\gamma = s(X + Y\sqrt m)/Z$的范为$n$，且$\mathfrak{b} = \gamma^{-1}\mathfrak{a}$是$C$中范为$1$的理想。在它的分解中，惰性素数和分歧素数的指数为$0$；对每个分裂素数，$\mathfrak{p}$和$\mathfrak{p}'$的指数之和为$0$。所以对理想$\mathfrak{c}$有$\mathfrak{b} = \mathfrak{c}/\mathfrak{c}'$。$\mathfrak{c}'$的类与$\mathfrak{c}$的类互逆。因此$C = ([\mathfrak{c}]^+)^2$。

*第 2 部分.* 对$d = -3$和$d = -4$，有$t = 1$和$h(d) = 1$，所以设$d \neq -3, -4$。设$\mathfrak{r}_1, \dots, \mathfrak{r}_t$为分歧素数，其中$\mathfrak{r}_i^2 = (p_i)$。它们的类是歧义类。于是得到同态
$$ (\mathbb{Z}/2)^t \to \{\text{ambiguous classes}\}, \qquad (e_1, \dots, e_t) \mapsto [\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}]^+ . $$ {#eq:qfld-ambiguous}
我们证明它是满射，并且它的核的阶为$2$。

设$C = [\mathfrak{a}]^+$是歧义类。由于$\mathfrak{a}'$在$C^{-1} = C$中，有$\mathfrak{a}' = \lambda\mathfrak{a}$，其中$\operatorname{N}(\lambda) > 0$；取范得$\operatorname{N}(\lambda) = 1$。若$\lambda \neq -1$，令$\mu = 1 + \lambda$；若$\lambda = -1$，令$\mu = \sqrt d$。由$\lambda\lambda' = 1$得$\mu = \lambda\mu'$。所以$(\mu\mathfrak{a})' = \mu'\lambda\mathfrak{a} = \mu\mathfrak{a}$。若$\operatorname{N}(\mu) < 0$，把$\mu$换成$\sqrt d\,\mu$。这会改变范的符号，而理想仍是自身的共轭。所以$C$包含一个理想$\mathfrak{b} = \mathfrak{b}'$。在它的分解中，$\mathfrak{p}$与$\mathfrak{p}'$的指数相等。因此$\mathfrak{b} = r\,\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}$，其中有理数$r > 0$且$e_i \in \{0, 1\}$，并且$C$在像中。

对核，设$\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t} = (\beta)$且$\operatorname{N}(\beta) > 0$。则$(\beta') = (\beta)$，所以有$\beta' = u\beta$，其中单位$u$的范为$1$。我们可以把$\beta$乘以范为$1$的单位$v$，于是$u$乘以$v'/v = v^{-2}$。对$d < 0$，有$u = \pm 1$。对$d > 0$，有$u\beta^2 = \operatorname{N}(\beta) > 0$，所以$u$是$\eta$的幂，并且能得到$u = 1$或$u = \eta$。所以$u$有两种情况。若$\beta$和$\beta_1$属于同一个$u$，则$\beta/\beta_1$与其共轭相等，因而是有理数。两个不同分歧素数的乘积不能相差一个有理因子，所以$\beta$和$\beta_1$给出同一向量$(e_i)$。因此核至多有两个元素。

它除$0$外还有第二个元素。对$d < 0$，令$\beta = \sqrt d$；对$d > 0$，令$\beta = 1 + \eta'$，它有$\beta' = \eta\beta$和$\operatorname{N}(\beta) = 2 + \eta + \eta' > 0$。两种情形都有$(\beta) = (\beta')$，所以如上$(\beta) = r\,\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}$，且$(e_i)$在核中。若所有$e_i$都为$0$，则有$\beta = rv$，其中单位$v$的范为$1$，因为$\operatorname{N}(\beta) > 0$，且$\beta'/\beta = v^{-2}$。但$\beta'/\beta$是$-1$或$\eta$，而两者都不是$K$中范为$1$的单位的平方。

*第 3 部分.* 在有限阿贝尔群中，满足$C^2 = 1$的元素个数等于平方群的指数，因为两者都对应映射$C \mapsto C^2$。所以由第 1、2 部分，主属的指数为$2^{t-1}$。各属是它的陪集。它们的符号向量互不相同，且乘积为$1$；这样的向量有$2^{t-1}$个。
:::

## 一个属中的素数

::: corollary cor:qfld-genus-primes (同余关系决定什么) {lean="none: the proof uses the theorem of Gauss on genera, which Mathlib does not have"}
设$p$是不整除$d$的素数。若$\chi_d(p) = -1$，判别式为$d$的形式不取$p$。若$\chi_d(p) = 1$，则$p$恰是一个属中某个形式的取值。这个属满足对所有$i$都有$\psi_i = \chi_{d_i}(p)$。
:::

::: proof
若$p$惰性，则没有范为$p$的理想。若$p$分裂，则$p = \operatorname{N}\mathfrak{p}$，且由@lem:qfld-values得到取$p$的形式。对每个这样的形式，按定义有$\psi_i(C) = \chi_{d_i}(p)$。
:::

::: corollary cor:qfld-five (形式为$x^2 + 5y^2$的素数) {lean="none: the proof uses the theorem of Gauss on genera, which Mathlib does not have"}
设$p$是不整除$20$的素数。则$p = x^2 + 5y^2$有解当且仅当$p \equiv 1$或$9 \pmod{20}$，而$p = 2x^2 + 2xy + 3y^2$有解当且仅当$p \equiv 3$或$7 \pmod{20}$。
:::

::: proof
这里$-20 = 5 \cdot (-4)$，所以$t = 2$，共有两个属。由于$h(-20) = 2$，每个属有一个类。主属包含满足$\chi_5(p) = \chi_{-4}(p) = 1$的素数，即$p \equiv \pm 1 \pmod 5$和$p \equiv 1 \pmod 4$。另一属包含满足$\chi_5(p) = \chi_{-4}(p) = -1$的素数，即$p \equiv \pm 2 \pmod 5$和$p \equiv 3 \pmod 4$。
:::

只要每个属只有一个类，同样成立。对$d = -84$，有$t = 3$，所以有四个属，且$h(-84) = 4$。因此@ex:qfld-group-84的四个形式各有自己的模$84$剩余。对$d = 12$，两个属分别由$x^2 - 3y^2$和$3y^2 - x^2$的类组成。第一个形式取素数$p \equiv 1 \pmod{12}$，第二个形式取素数$p \equiv 11 \pmod{12}$。

::: example ex:qfld-genus-56 (有两个类的两个属)
设$d = -56 = (-7) \cdot 8$。该群是阶为$4$的循环群，由$C$的类生成，即$[3, 2, 5]$。平方是$1$和$C^2$。所以主属由$[1, 0, 14]$和$[2, 0, 7]$组成，另一个属由$[3, 2, 5]$和$[3, -2, 5]$组成。取值$3$给出$\psi_1(C) = \left(\frac 37\right) = -1$和$\psi_2(C) = \chi_8(3) = -1$，这是必然的。@fig:qfld-genus显示该群。
:::

::: figure fig:qfld-genus {fig=t2-qfld-genus width=0.9}
$d = -56$的两个属中的类群。每个属下方列出其形式所取的素数模$56$的剩余。箭头表示乘以$[3, 2, 5]$的类。
:::

::: check chk:qfld-genus
1. $d = -104$和$d = -420$各有多少个属？对$d = -104$，每个属有多少个类？
2. 哪些模$84$的剩余类包含不整除$84$的素数$p = x^2 + 21y^2$？
3. 用@thm:qfld-legendre判断$3x^2 + 5y^2 = 7z^2$和$5x^2 + 7y^2 = 3z^2$是否有非零解。
:::
