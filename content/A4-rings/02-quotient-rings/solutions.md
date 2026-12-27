---
title: 答案与解法
---

## 自我检测

::: answer chk:rquo-quotients
1. $100 = 14 \cdot 7 + 2$和$45 = 6 \cdot 7 + 3$，所以乘积是$\bar 2 \cdot \bar 3 = \bar 6$。
2. 由$\alpha^2 = -1$和$\alpha^3 = -\alpha$，该类为$-\alpha - 2 + 3 = 1 - \alpha$。
3. $(2 + i)^2 = 3 + 4i$，其代表是$0 + 1 \cdot i = i$。
4. 类$0 + 2\mathbb{Z}$和$2 + 2\mathbb{Z}$相等。当$b = \tfrac12$时，规则对第一类给出$0 + 2\mathbb{Z}$，对第二类给出$1 + 2\mathbb{Z}$，而$1 \notin 2\mathbb{Z}$。
:::

::: answer chk:rquo-first
1. 在$0$处取值把$\mathbb{Q}[x]$满射到$\mathbb{Q}$上，其核是$(x)$。所以$\mathbb{Q}[x]/(x) \cong \mathbb{Q}$。
2. 是的，由于$2^2 = 4 \equiv -1 \pmod 5$，所以@ex:rquo-gaussian-z5的证明可以用$2$代替$3$。核是$(2 - i)$，因为$a + bi = -b(2 - i) + (a + 2b)$和$5 = (2 - i)(2 + i)$。
3. $x^2 - x = x(x - 1)$在$0$和$1$处为零。
:::

::: answer chk:rquo-correspondence
1. 每个整除18的$d$对应一个理想$(\bar d)$：$d = 1, 2, 3, 6, 9, 18$，分别有$18, 9, 6, 3, 2, 1$个元素。
2. $(\bar 6) = (\bar 2)$在$\mathbb{Z}/20$中，因为$\gcd(6, 20) = 2$。它对应$2\mathbb{Z}$。
3. $(\mathbb{Z}/30)/(\bar 6) \cong \mathbb{Z}/6$.
4. 整数$n = 3(c + di)$需要$d = 0$，所以$S \cap I = 3\mathbb{Z}$。而$S + I = \{a + 3di\}$是所有满足$3 \mid b$的$a + bi$组成的集合。
:::

::: answer chk:rquo-prime-maximal
1. $(4)$不是，因为$2 \cdot 2 \in (4)$。$(7)$是素理想且是极大理想。$(0)$是素理想但不是极大理想。
2. $\mathbb{Q}[x]/(x) \cong \mathbb{Q}$是一个域，因此$(x)$在$\mathbb{Q}[x]$中是极大理想。在$\mathbb{Z}[x]$中，商环是$\mathbb{Z}$，所以$(x)$在那里不是极大理想。
3. 由@exr:rquo-primes-zn可知，它们是$(\bar 2)$和$(\bar 3)$。
4. 是的，映射 $f \mapsto \overline{f(0)}$ 到 $\mathbb{F}_3$ 的核是 $(3, x)$，如 @ex:rquo-zx-chain 所示。
:::

::: answer chk:rquo-zorn
1. $(2)$、$(3)$和$(5)$，每一个对应$60$的一个质因数。共有三个。
2. 在证明$a - b \in U$时：如果$U$中的两个元素落在$\mathcal{C}$的不同理想里，就产生矛盾。
3. 不。它位于$M_0$中，函数$f(t) = t$在$M_0$中但不在理想内，因为$f(1) = 1$。所以$M_0$是一个包含它的极大理想，$M_1$也是如此。
:::

::: answer chk:rquo-adjoin
1. $\mathbb{F}_7$中的平方项是$0, 1, 2, 4$，因此$x^2 + 1$没有根且不可约。如同@ex:rquo-two-steps所示，$\mathbb{Z}[i]/(7) \cong \mathbb{F}_7[x]/(x^2 + 1)$是一个域。
2. $\alpha + 1 = \alpha^3$和$\alpha^2 + \alpha = \alpha^4$，所以乘积是$\alpha^7 = 1$。
3. $(3 + \sqrt 2)(3 - \sqrt 2) = 7$，所以逆元是$(3 - \sqrt 2)/7$。
4. 这个多项式在$0$、$1$和$2$处取值为1，因此它是不可约的，该域有$3^3 = 27$个元素。
:::

::: answer chk:rquo-linear
1. $T^2(x, y) = T(y, 2x) = (2x, 2y)$，所以$T^2 = 2I$。由于$T$不是$I$的倍数，因此$m_T = x^2 - 2$。它在$\mathbb{Q}$上不可约，所以$\mathbb{Q}[T] \cong \mathbb{Q}(\sqrt 2)$是一个域。
2. 不是。$m_T = x(x - 1)$不是不可约多项式，且$T(T - I) = 0$，但$T \neq 0$且$T \neq I$。
:::

## 练习题

::: solution exr:rquo-tables-z2x
1. 将系数对 2 取模，并去掉 $x^2$的倍数：每一类包含某些 $a + bx$，且具有 $a, b \in \{0, 1\}$。$(2, x^2)$的元素中，$1$和 $x$的系数均为偶数，因此这四个类彼此不同。
2. 和是$a$与$b$模2的加法，因此每个元素都是自身的相反数。对于乘法，有$\alpha^2 = 0$、$\alpha(1 + \alpha) = \alpha$和$(1 + \alpha)^2 = 1 + 2\alpha + \alpha^2 = 1$。元素$1$是单位元，$0$乘以任何元素都得到$0$。
3. 单位是 $1$ 和 $1 + \alpha$。唯一的零因子是 $\alpha$，因为 $\alpha \cdot \alpha = 0$。幂零元是 $0$ 和 $\alpha$。
4. 两者都不是。在$R$中，$1 + 1 = 0$，但在$\mathbb{Z}/4$中不成立。而$R$含有非零的幂零元，但域中不含非零幂零元。
:::

::: solution exr:rquo-x2-plus-1
- $\mathbb{R}[x]$：是极大理想，因为商环是$\mathbb{C}$（@ex:rquo-complex）。
- $\mathbb{C}[x]$：不是极大理想。$x^2 + 1 = (x - i)(x + i)$，且$(\alpha - i)(\alpha + i) = 0$。
- $\mathbb{F}_2[x]$: 不是极大元。$x^2 + 1 = (x + 1)^2$，且$\alpha + 1$是一个零因子（@ex:rquo-f2-not-field）。
- $\mathbb{F}_3[x]$：极大理想（@ex:rquo-f9）。
- $\mathbb{F}_5[x]$：不是极大理想。$x^2 + 1 = (x - 2)(x + 2)$，且$(\alpha - 2)(\alpha + 2) = 0$。
:::

::: solution exr:rquo-order-zi-3
理想$(n)$是$n(c + di) = nc + ndi$的集合。所以$a + bi$和$a' + b'i$属于同一类，当且仅当$n$同时整除$a - a'$和$b - b'$。将$a$和$b$分别除以$n$取余数：这样得到一个模$0 \leq a, b \leq n - 1$的代表元，且同一类中的两个代表元相等。共有$n \cdot n$个这样的代表元。对于$n = 3$，它们是阴影方块中的九个点。
:::

::: solution exr:rquo-zx-mod-x
1. 在$a$处的取值映射将$\mathbb{Z}[x]$满射到$\mathbb{Z}$。由于$x - a$是首一多项式，所以可以在$\mathbb{Z}$上做带余除法：$f = q \cdot (x - a) + f(a)$。因此$f(a) = 0$当且仅当$f \in (x - a)$，由同态基本定理得$\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$。
2. $x$所在的类$\alpha$不为零，但$\alpha^2 = 0$。这些类是$a + b\alpha$，其中$a, b \in \mathbb{Z}$，以及$(a + b\alpha)^k = a^k + k a^{k-1} b \alpha$。因此$a + b\alpha$是幂零元当且仅当$a = 0$。幂零元是$b\alpha$。
3. 不是。$x^2 - x = x(x - 1)$，所以$\alpha(\alpha - 1) = 0$；两个因式都不为零，因为$x^2 - x$不能整除一次非零多项式。
:::

::: solution exr:rquo-primes-zn
由@thm:rquo-correspondence可知，$\mathbb{Z}/n$的理想是$(\bar d)$，具有$d \mid n$，$d \geq 1$。由@prop:rquo-third-isomorphism可知，$(\mathbb{Z}/n)/(\bar d) \cong \mathbb{Z}/d$。由@thm:rquo-prime-maximal可知，$(\bar d)$是素理想的当且仅当$\mathbb{Z}/d$是整环，是极大理想的当且仅当$\mathbb{Z}/d$是域。由@cor:rquo-zn-field可知，两者同时成立当且仅当$d$是素理想。对于$n = 60$，其素理想为$(\bar 2)$、$(\bar 3)$和$(\bar 5)$。
:::

::: solution exr:rquo-zi-mod-1-plus-i
在$\mathbb{F}_2$中，有$1^2 = 1 = -1$，所以$\bar 1$起$i$的作用。加法是显然的。对于乘法，$\varphi$作用在$(a + bi)(c + di)$上得到$\overline{ac - bd + ad + bc}$，而根据$(a + b)(c + d) = ac + ad + bc + bd$，两者相差$2bd$，它是偶数。该映射是满射，因为$\varphi(1) = \bar 1$。

核中包含 $1 + i$。反之，设 $a + b$为偶数。则 $a - b$也是偶数，记为 $2k$，且
$$ a + bi = b(1 + i) + (a - b) = b(1 + i) + (1 + i)(1 - i)k . $$
所以核是$(1 + i)$，且$\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$。由于$\mathbb{F}_2$是域，所以$(1 + i)$是极大理想。
:::

::: solution exr:rquo-build-f8
1. 多项式$x^3 + x^2 + 1$在$0$和$1$处取值为1，且次数为3，因此它是不可约的。由@thm:rquo-adjoin-root可知，$K$是一个有$2^3 = 8$个元素的域。
2. 以$\beta^3 = \beta^2 + 1$：$\beta^0 = 1$，$\beta$，$\beta^2$，$\beta^3 = \beta^2 + 1$，$\beta^4 = \beta^2 + \beta + 1$，$\beta^5 = \beta + 1$，$\beta^6 = \beta^2 + \beta$，和$\beta^7 = \beta^3 + \beta^2 = 1$。七个幂互不相同，所以$\beta$的阶为7。
3. $\gamma = \alpha^2 + 1 = \alpha^6$。则$\gamma^2 = \alpha^{12} = \alpha^5$且$\gamma^3 = \alpha^{18} = \alpha^4$。所以$\gamma^3 + \gamma^2 + 1 = (\alpha^2 + \alpha) + (\alpha^2 + \alpha + 1) + 1 = 0$。因此，在$\gamma$处求值会消去$x^3 + x^2 + 1$；由@prop:rquo-universal可知，这给出从$K$到某环的同态，满足$\beta \mapsto \gamma$。由于$K$是域，所以该同态是单射；又因为两个域都有八个元素，所以它是满射。
:::

::: solution exr:rquo-third-proof
商映射$\pi : R \to R/I$是满射，所以由@prop:rquo-image-preimage可知$J/I = \pi(J)$是理想。商映射$R \to R/J$消去$I$，因为$I \subseteq J$。由@prop:rquo-universal可知，它给出同态$\psi : R/I \to R/J$，满足$\psi(a + I) = a + J$。该同态是满射。其核是所有满足$a \in J$的$a + I$的集合，即$J/I$。由@thm:rquo-first-isomorphism得$(R/I)/(J/I) \cong R/J$，其中$(a + I) + J/I \mapsto a + J$。
:::

::: solution exr:rquo-preimage-prime
1. 设$P$是$S$中的素数，且$Q = \varphi^{-1}(P)$。由@prop:rquo-image-preimage可知它是理想。它不是$R$，因为$\varphi(1) = 1 \notin P$。若$ab \in Q$，则$\varphi(a)\varphi(b) \in P$，所以$\varphi(a) \in P$或$\varphi(b) \in P$，即$a \in Q$或$b \in Q$。
2. 映射$R \to S \to S/M$是满射，核为$\varphi^{-1}(M)$。因此$R/\varphi^{-1}(M) \cong S/M$是域，由@thm:rquo-prime-maximal可知$\varphi^{-1}(M)$是极大理想。
3. 在$i$处的取值是一个同态$\mathbb{Z}[x] \to \mathbb{Z}[i]$。理想$(2 + i)$是素理想，因为$\mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5$是整环。所讨论的集合是它的原像。
:::

::: solution exr:rquo-prime-maximal-proof
1. $M + (a)$是一个包含$M$和$a \notin M$的理想，因此它不是$M$，而是$R$，因为$M$是极大的。所以$1 = m + ra$，且$\bar r \bar a = \bar 1$在$R/M$中成立。此外$\bar 1 \neq \bar 0$，因为$M \neq R$。因此每个非零类都有逆元，且$R/M$是一个域。
2. 因为$R/M$是域，所以$\bar 1 \neq \bar 0$，因此$M \neq R$。类$\bar a$不为零，所以存在$b$，使得$\bar a \bar b = \bar 1$，即$ab - 1 \in M \subseteq J$。由于$ab \in J$，我们得到$1 \in J$和$J = R$。所以$M$是极大的。
:::

::: solution exr:rquo-finite-prime-maximal
1. 若$P$是有限交换环$R$中的素理想，则$R/P$是有限整环。由@exr:rng-finite-domain可知它是域，所以$P$是极大理想。
2. $P = \{0\} \times \mathbb{Z}$是映射$(a, b) \mapsto a$的核，该映射将$\mathbb{Z} \times \mathbb{Z}$满射到$\mathbb{Z}$。商环$\mathbb{Z}$是整环但不是域，所以$P$是素理想但不是极大理想。
:::

::: solution exr:rquo-sum-quotient
1. $I + J$是包含$I$的理想。$J$的像是所有满足$b \in J$的$b + I$组成的集合。由于对$a \in I$有$a + b + I = b + I$，所以它也是$I + J$中元素的类组成的集合，即$(I + J)/I$。现在对$I \subseteq I + J$应用@prop:rquo-third-isomorphism。
2. 取$\mathbb{Z}$中的$I = (m)$和$J = (n)$。由贝祖等式$(m) + (n) = (\gcd(m, n))$，及第一部分可知结论成立。
3. 先消去$x^2 + 1$得到$\mathbb{Z}[i]/(i - 2) = \mathbb{Z}[i]/(2 - i)$。先消去$x - 2$，由@exr:rquo-zx-mod-x得到$\mathbb{Z}$，且$x^2 + 1$变为$5$，所以结果是$\mathbb{Z}/5$。因此$\mathbb{Z}[i]/(2 - i) \cong \mathbb{Z}/5$。复共轭将$(2 + i)$映到$(2 - i)$上，这与@ex:rquo-gaussian-z5相符。
:::

::: solution exr:rquo-2x-not-principal
假设$(2, x) = (g)$。则存在某个$h$使$2 = gh$。在$\mathbb{Z}[x]$中次数相加，所以$g$是常数，且它整除2：$g \in \{\pm 1, \pm 2\}$。若$g = \pm 1$，则$(2, x) = \mathbb{Z}[x]$，但$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$不是零环（@ex:rquo-zx-chain）。若$g = \pm 2$，则对某个$k \in \mathbb{Z}[x]$有$x = 2k$，但右边$x$的系数是偶数。因此$(2, x)$不是主理想。
:::

::: solution exr:rquo-kronecker
1. 系数模$p$约化，将$\mathbb{Z}[x]$满射到$\mathbb{F}_p[x]$，核为$(p)$，并将$(p, f)$满射到$(\bar f)$。由@exr:rquo-sum-quotient得$\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$。由@thm:rquo-adjoin-root可知，这是含有$p^n$个元素的域，所以$(p, f)$是极大理想。
2. 用$p$代替3，重复@ex:rquo-two-steps。
3. 对于$p = 2$，$x^2 + 1 = (x + 1)^2$。设$p \equiv 1 \pmod 4$和$m = (p - 1)/2$，它是偶数。将$k$与$p - k \equiv -k$配对于$(p - 1)!$中：
$$ -1 \equiv (p - 1)! \equiv \prod_{k = 1}^{m} k(-k) = (-1)^m (m!)^2 = (m!)^2 \pmod p . $$
所以$m!$是$x^2 + 1$的一个根，而该多项式不是不可约的。令$p \equiv 3 \pmod 4$，并假设$a^2 = -1$在$\mathbb{F}_p$中。那么$a^4 = 1$且$a^2 \neq 1$，所以$a$在$\mathbb{F}_p^{\times}$中的阶为 4。由拉格朗日定理，4 整除$p - 1$，但$p - 1 \equiv 2 \pmod 4$。因此不存在根，而一个没有根的二次多项式是不可约的。
4. $(p)$是极大的当且仅当$\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$是一个域，当且仅当$x^2 + 1$在$\mathbb{F}_p$上不可约，当且仅当$p \equiv 3 \pmod 4$。
:::

::: solution exr:rquo-primes-zx
1. $P \cap \mathbb{Z}$在包含映射$\mathbb{Z} \to \mathbb{Z}[x]$下的原像是$P$，所以由@exr:rquo-preimage-prime可知它是素理想。
2. 设$J \neq (0)$，且$g \in J$是次数最小的非零元。对于$f \in J$，作带余除法：$f = qg + r$，其中$\deg r < \deg g$或$r = 0$。于是$r = f - qg \in J$，所以由$g$的最小性得$r = 0$。因此$J = (g)$。
3. $P$包含$(p)$，所以由@thm:rquo-correspondence，它对应$\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$的一个素理想。由第 2 部分，该理想是某个$\bar g$的$(\bar g)$，我们取它为舍一的或零。若$\bar g = 0$，则$P = (p)$。否则$\mathbb{F}_p[x]/(\bar g)$是整环，所以由@prop:rquo-irreducible-maximal，$\bar g$是不可约的。把$\bar g$提升为$f$中的舍一的$\mathbb{Z}[x]$。于是$P$是$(\bar g)$的原像，即$(p, f)$。由@exr:rquo-kronecker，理想$(p, f)$是极大的。理想$(p)$不是极大的，因为$\mathbb{F}_p[x]$不是域。
4. 设$a$为$f$的首项系数，设$p$为一个不整除$a$的素数。则$\bar f$在$\mathbb{F}_p[x]$中次数至少为1，因此不是单位，且$\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$不是零环。所以$(p, f)$是真理想。它包含$P = (f)$，且更大，因为$p \notin P$由于$P \cap \mathbb{Z} = (0)$。所以$P$不是极大理想。
:::

::: solution exr:rquo-compute-tables
兰兰用`fpoly`，本用`NewQuotient(f)`构建环，小金提供两个表，用`Tables`检验每一个非零元素是否有逆元，并用`IsField`进行测试。

1. $x^2 + 1$的商环在$p = 3, 7, 11$时是域，在$p = 2, 5, 13$时不是域。正如@exr:rquo-kronecker所证明的，这些是满足$p \equiv 3 \pmod 4$的素数。
2. 只有$x^3 + x + 1$和$x^3 + x^2 + 1$构成域。其余六个有$0$或$1$为根。
:::
