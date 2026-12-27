---
title: 答案与解法
---

## 自我检测

::: answer chk:idom-domains
1. $\mathbb{Z}/9$不是整环，因为$3 \cdot 3 = 0$。$\mathbb{Z}/11$是整环，因为$11$是素数。在$\mathbb{Z}[x]/(x^2)$中，$x$的类$\alpha$不是零，但$\alpha \cdot \alpha = 0$。在$\mathbb{Q} \times \mathbb{Q}$中，$(1, 0)(0, 1) = (0, 0)$。所以只有$\mathbb{Z}/11$是整环。
2. 取$c = 4$、$a = 0$和$b = 3$。那么$ac = 0$且$bc = 12 = 0$。
3. $4x$对于$x = 1, 2, 3$的值是$4, 8, 1$。因此$4^{-1} = 3$。
4. $x^2 + x = x(x + 1)$即$0$在$x = 0, 2, 3, 5$处的取值。这些是一个次数为$2$的多项式的四个根，但$\mathbb{Z}/6$不是整环，所以@prop:idom-roots不适用。
:::

::: answer chk:idom-quadratic
1. $(2 + \sqrt 3)(5 - 2\sqrt 3) = 10 - 4\sqrt 3 + 5\sqrt 3 - 6 = 4 + \sqrt 3$。范数分别为$4 - 3 = 1$、$25 - 12 = 13$和$16 - 3 = 13$，乘积的范数为$1 \cdot 13 = 13$。
2. 我们需要$a^2 + 5b^2 = 9$。然后是$b = 0$和$a = \pm 3$，或者$b = \pm 1$和$a = \pm 2$。元素是$\pm 3$和$\pm 2 \pm \sqrt{-5}$，共六个。
3. $N(3 + 2\sqrt 2) = 9 - 8 = 1$，所以逆元是共轭$3 - 2\sqrt 2$。由于$(1 + \sqrt 2)^2 = 3 + 2\sqrt 2$，逆元是$(1 + \sqrt 2)^{-2}$。
4. 不。若$3 = (1 + \sqrt{-5})y$，则$9 = 6N(y)$，但$6$不能整除$9$。
:::

::: answer chk:idom-characteristic
1. 特征分别是$3$、$6$和$3$。对于最后一个环，$3 \cdot 1$属于理想$(3)$，但$1$和$2$不属于，因为$1/3$和$2/3$不是高斯整数。
2. 不，因为$10$不是质数（@thm:idom-characteristic）。由于$10a = 0$，$25a = 5a + 2 \cdot 10a = 5a$。
3. 没有含$15$个元素的域，因为$15$不是素数的幂（@cor:idom-finite-domain-size）。有一个含$49$个元素的域：在$\mathbb{F}_7$中的平方数是$0, 1, 2, 4$，所以$x^2 - 3$在$\mathbb{F}_7$中没有根，而$\mathbb{F}_7[x]/(x^2 - 3)$是域。
:::

::: answer chk:idom-frobenius
1. 由@eq:idom-freshman得$(a + b)^3 = a^3 + b^3$。在特征$2$下，$(a + b)^4 = \big((a + b)^2\big)^2 = (a^2 + b^2)^2 = a^4 + b^4$。
2. 由@cor:idom-fermat得$3^{13} \equiv 3 \pmod{13}$。由于$2^3 = 8 \equiv 1 \pmod 7$，我们得到$2^{100} = (2^3)^{33} \cdot 2 \equiv 2 \pmod 7$。
3. $\operatorname{Fr}(2 + \alpha) = 2 - \alpha = 2 + 2\alpha$因为$\operatorname{Fr}^2$是恒等式，所以$(1 + \alpha)^9 = \operatorname{Fr}^2(1 + \alpha) = 1 + \alpha$。
4. 映射$x \mapsto x^2$不是环同态，因为$(1 + 1)^2 = 4$，但$1^2 + 1^2 = 2$。映射$x \mapsto x^3$是$\mathbb{Z}/6$的恒等映射，因为$x^3 - x = (x - 1)x(x + 1)$是三个连续整数的乘积，所以是$6$的倍数。因此它是环同态，尽管$6$不是素数。
:::

::: answer chk:idom-fractions
1. 当$3a = b$时，称数对$(a, b)$与$(1, 3)$相关。这适用于$(2, 6)$、$(-1, -3)$和$(5, 15)$，但不适用于$(3, 1)$。
2. $\dfrac{1}{x} + \dfrac{1}{x + 1} = \dfrac{2x + 1}{x^2 + x}$，并且$\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2} = \dfrac{x(x + 1)}{x^2(x + 1)} = \dfrac{1}{x}$。
3. $\dfrac{2 + i}{1 + i} = \dfrac{(2 + i)(1 - i)}{2} = \dfrac32 - \dfrac12 i$，并且$\dfrac{1}{1 + \sqrt 2} = \dfrac{1 - \sqrt 2}{-1} = -1 + \sqrt 2$。
:::

::: answer chk:idom-universal
1. 是的，核中的一个多项式$f \neq 0$会以$\pi$为根。因此$\Phi$存在，它将$(x^2 + 1)/(x - 3)$映射到$(\pi^2 + 1)/(\pi - 3)$。
2. 这个映射不是一一的：它把$x - 2 \neq 0$映到$0$。扩张中会把$1/(x - 2)$映到$0$的逆元。
3. $\mathbb{Q}(\sqrt{-5})$是数$r + s\sqrt{-5}$构成的域，其中$r$和$s$是有理数；它由@cor:idom-smallest-field和@sec:idom-fractions的计算得到。
:::

::: answer chk:idom-localization
1. $3$的幂组成的集合、$\{1\} \cup 2\mathbb{Z}$以及奇数集都是乘法集。第二个集合包含$0$，所以它给不出分式环。集合$\{1, 2, 3\}$不是乘法集，因为$2 \cdot 2 = 4$不在其中。
2. 这个分数已化为最简形式，且$3 \mid 21$，因此它不在$\mathbb{Z}_{(3)}$中。它在$\mathbb{Z}_{(5)}$中，因为$5 \nmid 21$。它不是单位，因为$5 \mid 10$（@prop:idom-local）。
3. $\tfrac{18}{5} = 3^2 \cdot \tfrac25$，其中$k = 2$，单位是$\tfrac25$。
:::

## 练习题

::: solution exr:idom-is-domain
1. $\mathbb{Z}/15$不是整环，因为$3 \cdot 5 = 0$。由@prop:idom-zn-domain知，$\mathbb{Z}/13$是整环。
2. 不是整环：常数$2$和$2$都非零，且$2 \cdot 2 = 0$。
3. 不是整环：$(1, 0)(0, 1) = (0, 0)$。
4. 是整环。该集合包含$1$，且$(a + 2bi)(c + 2ei) = (ac - 4be) + 2(ae + bc)i$，所以它是域$\mathbb{C}$的子环。域的子环没有零因子。
5. 不是整环：对角元素分别为$1, 0$和$0, 1$的两个对角矩阵，其乘积为零矩阵$0$。
:::

::: solution exr:idom-char-product
1. 在$\mathbb{Z}/4 \times \mathbb{Z}/6$中，$n(1, 1) = (0, 0)$当且仅当$4 \mid n$且$6 \mid n$，所以特征是$12$。同理，$\mathbb{Z}/5 \times \mathbb{Z}/5$的特征是$5$。在$\mathbb{Z} \times \mathbb{Z}/2$中，对$n \neq 0$，$n \cdot 1 \neq 0$在$\mathbb{Z}$中成立，所以其特征是$0$。
2. $\mathbb{Z} \to R$的核是$m\mathbb{Z}$，所以$k \cdot 1_R = 0$当且仅当$m \mid k$。因此$k(1_R, 1_S) = 0$当且仅当$m \mid k$且$n \mid k$。满足条件的最小正整数$k > 0$是$\operatorname{lcm}(m, n)$。
3. 都没有，因为在任意两个非零环的直积中都有$(1, 0)(0, 1) = 0$。
:::

::: solution exr:idom-units-sqrt-minus-two
这里 $N(a + b\sqrt{-2}) = a^2 + 2b^2$。

1. 范数为$1$需要$b = 0$且$a = \pm 1$。单位是$\pm 1$。
2. 范数为$2$的有$\pm \sqrt{-2}$。范数为$3$的有$\pm 1 \pm \sqrt{-2}$。范数为$6$需要$b = \pm 1$且$a^2 = 4$，所以有$\pm 2 \pm \sqrt{-2}$。
3. $\sqrt{-2}\,(1 - \sqrt{-2}) = \sqrt{-2} - (-2) = 2 + \sqrt{-2}$。同样，$2 - \sqrt{-2} = -\sqrt{-2}\,(1 + \sqrt{-2})$。还有$2 = -(\sqrt{-2})^2$和$3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$。因此，$6$的两种因式分解都分解成相同的四个因子$\sqrt{-2}$、$\sqrt{-2}$、$1 + \sqrt{-2}$和$1 - \sqrt{-2}$，仅相差一个单位$-1$。在$\mathbb{Z}[\sqrt{-5}]$中没有范数为$2$或$3$的元素。所以范数分别为$4$、$9$和$6$的$2$、$3$和$1 \pm \sqrt{-5}$都不能再分解为更小的因子，因而$6$的两种因式分解仍然不同。
:::

::: solution exr:idom-norm-mult
1. 左边是$a^2c^2 - da^2e^2 - db^2c^2 + d^2b^2e^2$。右边是
$$ a^2c^2 + 2dabce + d^2b^2e^2 - d(a^2e^2 + 2abce + b^2c^2) , $$
而项$\pm 2dabce$相互抵消。两边相等。
2. $(1 + 2i)(2 + 3i) = -4 + 7i$和$(1 + 2i)(2 - 3i) = 8 + i$的范数都是$5 \cdot 13 = 65$。因此$65 = 4^2 + 7^2 = 8^2 + 1^2$。
3. $(3 + \sqrt 2)^2 = 11 + 6\sqrt 2$的范数是$7 \cdot 7 = 49$。因此$u = 11$和$v = 6$：$121 - 72 = 49$。
:::

::: solution exr:idom-sqrt3-units
1. $N(2 + \sqrt 3) = 4 - 3 = 1$，所以$2 + \sqrt 3$是一个单位，其逆元为$2 - \sqrt 3$。由于$2 + \sqrt 3 > 1$，它的幂次逐渐增大，因此都是不同的单位。
2. $a^2 - 3b^2 \equiv a^2 \pmod 3$，且模$3$的平方是$0$和$1$。由于$-1 \equiv 2 \pmod 3$，没有任何元素具有范数$-1$。
3. 令$\varepsilon = 2 + \sqrt 3$。设$v = a + b\sqrt 3$是一个满足$v > 1$的单位。由第2部分，$v\bar v = 1$，所以$0 < \bar v < 1$。如同@prop:idom-sqrt2-units中那样，$2a = v + \bar v > 0$和$2b\sqrt 3 = v - \bar v > 0$。所以$a, b \geq 1$，而$a^2 = 1 + 3b^2 \geq 4$给出$a \geq 2$。于是$v \geq 2 + \sqrt 3 = \varepsilon$。@prop:idom-sqrt2-units证明的第二部分现在可以逐字套用：每个单位都是$\pm \varepsilon^n$。
:::

::: solution exr:idom-finite-char
1. $m$是$1$在群$(R, +)$中的阶，它是最小的满足$m \cdot 1 = 0$的$m > 0$，所以$m = \operatorname{char} R$。由拉格朗日定理，$m$整除$n$。
2. 设$q$是整除$n$的素数。由@thm:act-cauchy，存在$a \neq 0$属于$R$，满足$q \cdot a = 0$。那么$(q \cdot 1)a = 0$且$a \neq 0$，所以$q \cdot 1 = 0$，因为$R$是整环。因此$p \mid q$，且$q = p$。$n$的每个素因子都是$p$，所以$n$是$p$的幂。
3. 由@exr:idom-char-product知，$\mathbb{Z}/6 \times \mathbb{Z}/2$有$12$个元素，特征是$\operatorname{lcm}(6, 2) = 6$。
:::

::: solution exr:idom-frac-gaussian
1. 集合$\mathbb{Q}(i)$包含$0$和$1$，且对加法、取负和乘法封闭。对$r + si \neq 0$，其逆元$(r - si)/(r^2 + s^2)$在$\mathbb{Q}(i)$中。因此它是$\mathbb{C}$的子域。设$m \geq 1$是$r$和$s$的公分母。取整数$a$和$b$，则$r + si = (a + bi)/m$。包含映射$\mathbb{Z}[i] \to \mathbb{Q}(i)$是一一的，所以$\Phi$存在且是一一的。它把$x/y$映到该复数$x/y$，所以是满射。
2. $\dfrac{3 + 4i}{1 - 2i} = \dfrac{(3 + 4i)(1 + 2i)}{5} = \dfrac{-5 + 10i}{5} = -1 + 2i$。所以$1 - 2i$整除$3 + 4i$，且$3 + 4i = (1 - 2i)(-1 + 2i)$。另外，$\dfrac{2 + i}{1 + i} = \dfrac32 - \dfrac12 i$不是高斯整数，所以$1 + i$不整除$2 + i$。范数也能说明这一点：$2 \nmid 5$。
:::

::: solution exr:idom-frac-x2
1. $R$包含$1$。偶多项式的和与相反数仍是偶的，且$x^{2i}x^{2j} = x^{2(i + j)}$。所以$R$是整环$F[x]$的子环，因此是整环。
2. 设$x = f/g$，其中$f, g \in R$且$g \neq 0$。则$f = xg \neq 0$。但$\deg f$是偶数，而$\deg(xg) = 1 + \deg g$是奇数。这不可能。
3. 若$h = f/g$，其中$f, g \in R$，则$h(-x) = f(-x)/g(-x) = f/g = h$。反之，设$h = f/g$且$h(-x) = h(x)$。令$G = g(x)g(-x)$和$H = f(x)g(-x)$。则$G \neq 0$、$h = H/G$和$G(-x) = G(x)$。又因$H = hG$，所以$H(-x) = h(-x)G(-x) = H(x)$。满足$P(-x) = P(x)$的多项式，对每个奇次幂的系数$c$都有$c = -c$。由于在$F$中$2 \neq 0$，所以$c = 0$。因此在$R$中$G$和$H$，且$h \in L$。

在特征$2$下，每个$h$都满足$h(-x) = h(x)$，但$x \notin L$。所以对$F$的这个条件是必要的。
:::

::: solution exr:idom-zp-ideals
1. 设$I \neq (0)$是理想。由@eq:idom-zp-form，$I$的每个非零元素都是含一个单位$u$的$p^k u$。取$k$最小的一个。那么$p^k = (p^k u)u^{-1} \in I$，所以$p^k\mathbb{Z}_{(p)} \subseteq I$。每个非零元素$p^j v$\(\in\)$I$都有$j \geq k$，所以它等于$p^k \cdot p^{j - k}v$。于是$I = p^k\mathbb{Z}_{(p)}$。数$k$是唯一的：对$l > k$，$p^k = p^l c$给出$c = 1/p^{l - k}$，而它不在$\mathbb{Z}_{(p)}$中。
2. 每个理想都是$(0)$或$(p^k)$，因此是主理想。当$k \leq l$时，$(p^l) \subseteq (p^k)$，所以任意两个理想都可比。
3. 将$\mathbb{Z}$映射到商群$n \mapsto n + M$，并满足$M = p\mathbb{Z}_{(p)}$。该映射是满射。对于$a/b$与$p \nmid b$，取$c$与$bc \equiv 1 \pmod p$。则$a/b - ac = a(1 - bc)/b$属于$M$。核是所有满足$n$与$n \in M$的元素，即$p\mathbb{Z}$。由@thm:rquo-first-isomorphism可知，商群同构于$\mathbb{Z}/p$，是一个含$p$个元素的域。
:::

::: solution exr:idom-universal-localization
1. 若$\Phi$存在，则$\Phi(a/s)\varphi(s) = \Phi(a/s)\Phi(s/1) = \Phi(a/1) = \varphi(a)$，因此$\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$。这证明了唯一性。对于存在性，就把这个公式当作定义。若$a/s = b/t$，则$at = bs$，因此$\varphi(a)\varphi(t) = \varphi(b)\varphi(s)$。乘以$\varphi(s)^{-1}\varphi(t)^{-1}$可得同一个值。$\Phi$保持和与积的证明就是@thm:idom-universal证明中的计算，只需把$\varphi(b)^{-1}$换成$\varphi(s)^{-1}$。
2. 对于$S = R \setminus \{0\}$，$S^{-1}R = \operatorname{Frac} R$。当$T$是域且$\varphi$是单射时，每个满足$s \neq 0$的$\varphi(s)$都是$T$中的非零元素，因此是单位。
3. 唯一的同态$\mathbb{Z} \to \mathbb{Z}/5$是$n \mapsto \bar n$（@prop:rng-from-z）。由于$\bar 2$有逆$\bar 3$，第1部分恰好给出一个同态，即$m/2^k \mapsto \overline{m \cdot 3^k}$。若存在同态$\Phi : \mathbb{Z}[\tfrac12] \to \mathbb{Z}/4$，则会得到$\Phi(\tfrac12) \cdot \bar 2 = \bar 1$。但对每个$y$，$\bar 2 \cdot y$都是$\bar 0$或$\bar 2$。
:::

::: solution exr:idom-frobenius-onto
1. 由@prop:idom-frobenius-hom可知，$\operatorname{Fr}$是单射。有限集到自身的单射是满射。所以$F$中每个$y$都恰好是某个$x$的$x^p$。在$\mathbb{F}_9$中，当$a = 0$且$b = -1 = 2$时，$\operatorname{Fr}(a + b\alpha) = a - b\alpha$等于$\alpha$。所以$\alpha$的立方根是$2\alpha$。验证：$(2\alpha)^3 = 8\alpha^3 = 2 \cdot (-\alpha) = \alpha$。
2. 设$x = (f/g)^p$，其中$f, g \in \mathbb{F}_p[x]$且$g \neq 0$。则$f^p = xg^p$。左边的次数是$p \deg f$，是$p$的倍数。右边的次数是$1 + p\deg g$，除以$p$时余数为$1$。这不可能。
3. $\operatorname{Fr}$是从域到环的同态，因此是单射（@prop:rng-hom-from-field）。由第2部分可知，$x$不在它的像中。
:::

::: solution exr:idom-finite-ideals
1. 这些理想$(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$不可能全都不同。所以对某个$n < m$，$(a^n) = (a^m)$。于是$(a^{n+1})$介于它们之间，因此$(a^n) = (a^{n+1})$。
2. $a^n \in (a^{n+1})$，所以对某个$r$，$a^n = ra^{n+1}$。于是$a^n(1 - ra) = 0$。由于在整环中$a^n \neq 0$，因此$ra = 1$。所以每个非零元素都是单位，$R$是域。
3. $\mathbb{Z}/4$只有三个理想$(0)$、$(2)$和$\mathbb{Z}/4$，而$2$不是单位。它不是整环，不满足第2部分的要求。
:::

::: solution exr:idom-subrings-q
1. 由@thm:bezout可知，存在整数$u$和$v$，满足$ua + vb = 1$。则$1/b = u \cdot (a/b) + v$，且该值属于$A$。
2. $S$包含$1$，而$P$中两个素数的乘积仍是这样的乘积。因此$S$是乘法集，且$0 \notin S$。若$s = p_1 \cdots p_r$且每个$p_j \in P$，则$1/s = (1/p_1) \cdots (1/p_r) \in A$，所以$a/s \in A$。反之，设$a/b \in A$为最简形式且$b > 0$。由第1部分可知$1/b \in A$。对每个素数$p \mid b$，有$1/p = (b/p) \cdot (1/b) \in A$，因此$p \in P$。所以$b \in S$且$a/b \in S^{-1}\mathbb{Z}$。
3. 每个素数集$P$都给出环$S^{-1}\mathbb{Z}$，而它的素数集又是$P$。事实上，若$1/q = a/s$且$s \in S$，则$s = qa$，所以素数$q$整除$s$，由@thm:euclid-lemma得$q \in P$。所以$A \mapsto P$是一一对应。空集给出$\mathbb{Z}$，全体素数给出$\mathbb{Q}$，除$3$外的全体素数给出$\mathbb{Z}_{(3)}$。
:::

::: solution exr:idom-gauss-fermat
1. 对$k$归纳。当$k = 1$时显然成立。当$k \geq 2$时，由@eq:idom-freshman及$a = a_1 + \dots + a_{k-1}$和$b = a_k$可得$(a_1 + \dots + a_k)^p = (a_1 + \dots + a_{k-1})^p + a_k^p$。然后应用归纳假设。
2. 在$\mathbb{Z}/p$中运算。对$a$项，$\bar a = \bar 1 + \dots + \bar 1$，所以由第1部分得$\bar a^p = \bar 1^p + \dots + \bar 1^p = \bar a$。
3. 设 $c = p!/(e_1! \cdots e_k!)$，且满足 $e_1 + \dots + e_k = p$，每个 $e_j < p$。则 $c \cdot e_1! \cdots e_k! = p!$，且 $p$整除 $p!$。每个 $e_j!$都是小于 $p$的正整数的乘积，所以 $p$不能整除它，由 @thm:euclid-lemma。因此 $p \mid c$。高斯由此推导出第一部分，无需我们的归纳法 [@gauss1801，第51节]。
4. 共有$a^p$个字符串，其中$a$个只用一个字母。循环移位$\sigma$把最后一个字母移到最前面，而$\sigma^p$是恒等变换。因此群$\langle \sigma \rangle$的阶是$1$或$p$，每个轨道有$1$或$p$个元素。被$\sigma$固定的字符串所有字母都相同。所以其余$a^p - a$个字符串分成每$p$个一组的轨道，从而有$p \mid a^p - a$。
:::

::: solution exr:idom-pell
1. 范数为$1$的元素是单位（@prop:idom-units-norm），而$x^2 - dy^2 = 1$恰好说明$N(x + y\sqrt d) = 1$。由@prop:idom-norm-multiplicative可知，$N$是从单位群到$\{1, -1\}$的同态。它的核（即范数为$1$的单位）是指数为$1$或$2$的子群。
2. $\pm u$与$\pm u^{-1}$之中有一个大于$1$，所以存在大于$1$的单位。如同@prop:idom-sqrt2-units，一个单位$a + b\sqrt d > 1$具有$a, b \geq 1$。位于任一单位之下的这样的元素只有有限多个。因此存在最小的单位$\varepsilon > 1$。@prop:idom-sqrt2-units证明的第二部分给出了单位$\pm \varepsilon^n$。
3. 大于$1$的单位满足$a = \sqrt{db^2 \pm 1}$，所以$b$越大，单位也越大。因此使$7b^2 + 1$或$7b^2 - 1$为平方数的最小$b \geq 1$对应的单位$\varepsilon$也是最小的。对$b = 1, 2$，得到$8, 6, 29, 27$，都不是平方数。对$b = 3$，$7 \cdot 9 + 1 = 64 = 8^2$。所以$\varepsilon = 8 + 3\sqrt 7$的范数为$1$。由于$a^2 - 7b^2 \equiv a^2 \pmod 7$，而模$7$的平方剩余是$0, 1, 2, 4$，所以没有范数为$-1 \equiv 6$的元素。
4. $29718^2 = 883159524$，且$61 \cdot 3805^2 = 61 \cdot 14478025 = 883159525$，所以$N(\varepsilon) = -1$。于是$N(\varepsilon^n) = (-1)^n$，因此范数为$1$且大于$1$的单位是$\varepsilon^{2m}$，其中$m \geq 1$。最小的是
$$ \varepsilon^2 = 1766319049 + 226153980\sqrt{61} , $$
所以$x = 1766319049$和$y = 226153980$。
:::

::: solution exr:idom-units-compute
1. `FundamentalUnit(100000)`给出$\varepsilon = 1 + \sqrt 2$、$2 + \sqrt 3$、$2 + \sqrt 5$、$5 + 2\sqrt 6$、$8 + 3\sqrt 7$和$18 + 5\sqrt{13}$。`Units(100000)`返回$58$、$38$、$38$、$22$、$18$和$14$个单位。对每个单位$u$，反复用`Div`除以$\varepsilon$或$\bar\varepsilon$，最终得到$\pm 1$，所以$u = \pm \varepsilon^n$。
2. $\varepsilon$的范数依次是$-1$、$1$、$-1$、$1$、$1$和$-1$。所以当$d = 2, 5, 13$时，有范数为$-1$的单位；当$d = 3, 6, 7$时，没有。
3. `Factorizations`给出
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}), \qquad 9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5}), $$
$$ 14 = 2 \cdot 7 = (3 + \sqrt{-5})(3 - \sqrt{-5}), \qquad 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
这四个数都有不止一种因式分解，而$21$有三种。
:::
