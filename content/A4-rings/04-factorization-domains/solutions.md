---
title: 答案与解法
---

## 自我检测

::: answer chk:ufd-divisibility
1. 这些相伴元是$2 - i$、$i(2 - i) = 1 + 2i$、$-2 + i$和$-1 - 2i$。位于第一象限的是$1 + 2i$。
2. 是：$(3 + 5i)/(1 + i) = (3 + 5i)(1 - i)/2 = 4 + i$。否：$N(2 + i) = 5$不能整除$N(3 + 5i) = 34$。
3. 对$c \in \mathbb{Q}$，$c \neq 0$，相伴元是$c(2x^2 - 4)$。首一多项式是$x^2 - 2$。
4. $1 - i = -i(1 + i)$，且$-i$是单位，因此这两个元素是相伴元，并生成相同的理想（@prop:ufd-associates-ideal）。
:::

::: answer chk:ufd-irreducible
1. $5 = (2 + i)(2 - i)$，是两个非单位的乘积，所以$5$不是不可约元。$N(1 + 2i) = 5$是素数，所以$1 + 2i$是不可约元：若它可分解，就必有一个因子的范数为1，而范数为1的因子是单位。
2. $(\sqrt{-5})^2 = -5 \equiv 0$，所以映射$a + b\sqrt{-5} \mapsto a \bmod 5$是到$\mathbb{Z}/5$上的环同态。它的核是$(\sqrt{-5})$：如果$a = 5c$，那么$a + b\sqrt{-5} = \sqrt{-5}\,(b - c\sqrt{-5})$。所以商环是域$\mathbb{Z}/5$，该理想是素理想，$\sqrt{-5}$是素元，从而是不可约元（@prop:ufd-prime-irreducible）。
3. 若$x = fg$，则次数给出一个常数因子$c$，且$c$整除系数$1$，所以$c = \pm 1$是单位。因此$x$是不可约元。但$2x = 2 \cdot x$包含两个非单位，因为$2$不是$\mathbb{Z}[x]$中的单位。
4. $a^2 + 5b^2 = 9$给出$\pm 3$和$\pm 2 \pm \sqrt{-5}$。只有$\pm 3$是$3$的相伴元，因为单位是$\pm 1$。所以$9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$。
:::

::: answer chk:ufd-euclidean
1. $(7 + 5i)(2 - 3i)/13 = (29 - 11i)/13$，四舍五入为$q = 2 - i$。然后$r = 7 + 5i - (2 - i)(2 + 3i) = 7 + 5i - (7 + 4i) = i$，其中包含$N(r) = 1 \leq 13/2$。
2. $5 = 2(3 + i) + (-1 - 2i)$，以及 $3 + i = (-1 + i)(-1 - 2i)$。所以最大公约数是 $-1 - 2i$，或在第一象限为 $1 + 2i$。
3. 不能。$1 = 0 \cdot 2 + 1 = 1 \cdot 2 + (-1)$，而且两个余数的范数都是$1 \leq 4/2$。
4. 将$1$除以$b$：得$1 = qb + r$与$r = 0$，或$\delta(r) < \delta(b)$。第二种情况不可能，因为$\delta(b)$是最小的。所以$qb = 1$。
:::

::: answer chk:ufd-pid
1. $(4, 6) = (2)$，因为$2 = 6 - 4$。由于$x^2 - 1 = (x - 1)(x + 1)$和$x^2 - 3x + 2 = (x - 1)(x - 2)$，最大公约数是$x - 1$，理想是$(x - 1)$。
2. 由@chk:ufd-euclidean的答案可知，$5$与$3 + i$的最大公因数是$1 + 2i$，所以理想是$(1 + 2i)$。
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$是一个有9个元素的域（@ex:rquo-two-steps）。$\mathbb{Z}[i]/(5)$不是域，因为$(2 + i)(2 - i) = 0$中有两个非零因子的乘积为零。
4. 一个域$F$只有理想$0 = (0)$和$F = (1)$，且这两个理想都是主理想。每个非零元素都是单位，因此没有不可约元素。
:::

::: answer chk:ufd-ufd
1. $-360 = (-1) \cdot 2^3 \cdot 3^2 \cdot 5$.
2. 在$\mathbb{Q}$上和$\mathbb{R}$上，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，因为$x^2 + 1$没有实根。在$\mathbb{C}$上，$x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$。
3. $72 = 2^3 \cdot 3^2$有五个质因数，因此一条链最多有五个步骤：$(72) \subset (36) \subset (18) \subset (9) \subset (3) \subset (1)$。
4. $x^3 - x = x(x - 1)(x + 1)$和$x^3 + x^2 = x^2(x + 1)$。最小的指数得到$\gcd = x(x + 1) = x^2 + x$。
:::

::: answer chk:ufd-gaussian
1. $5 = (2 + i)(2 - i)$，$7$是高斯素数，因为$7 \equiv 3 \pmod 4$，且$13 = (3 + 2i)(3 - 2i)$。
2. $N(4 + i) = 17$是质数，所以$4 + i$是高斯质数。$6 = -i (1 + i)^2 \cdot 3$不是。
3. $N(3 + 4i) = 25$，和 $(2 + i)^2 = 3 + 4i$。
4. $29 = 5^2 + 2^2$，且在$29$上的素因子是$5 + 2i$和$5 - 2i$。
:::

::: answer chk:ufd-failure
1. 将$a + b\sqrt{-5}$映射到$a - b \bmod 3$。这是一个满同态至$\mathbb{F}_3$，因为$(-1)^2 = 1 \equiv -5 \pmod 3$。它将$3$和$1 + \sqrt{-5}$映射到$0$，因此其核包含$Q$。它不将$1$映射到$0$，所以$1 \notin Q$。
2. $-2\omega = -2 \cdot \tfrac{-1 + \sqrt{-3}}{2} = 1 - \sqrt{-3}$.
3. $a^2 + 3b^2 = 1$推出$b = 0$和$a = \pm 1$。所以单位是$\pm 1$。
4. $x^8 = x^2 \cdot x^2 \cdot x^2 \cdot x^2 = x^2 \cdot x^3 \cdot x^3$。第一个乘积有四个因子，第二个乘积有三个因子。
:::

## 练习题

::: solution exr:ufd-associates-zi
1. $3 + 2i$的相伴元是$3 + 2i$、$-2 + 3i$、$-3 - 2i$、$2 - 3i$。$4 - i$的相伴元是$4 - i$、$1 + 4i$、$-4 + i$、$-1 - 4i$。
2. 都不是。$3 + i$的相伴元是$3 + i$、$-1 + 3i$、$-3 - i$、$1 - 3i$。给出的四个数是共轭元$3 - i$的相伴元。
3. $-(-5 - 2i) = 5 + 2i$.
:::

::: solution exr:ufd-3-prime-zi
由@ex:rquo-two-steps、$\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$，且这是域，因为$x^2 + 1$在$\mathbb{F}_3$中无根。所以$(3)$是素理想，且$3$是素数。数$5$不是素数：它整除$(2 + i)(2 - i) = 5$，但它不整除任一因子，因为$(2 \pm i)/5 \notin \mathbb{Z}[i]$。
:::

::: solution exr:ufd-gcd-algorithm
$(4 + 7i)(2 + i)/5 = (1 + 18i)/5$约等于$4i$，且$4 + 7i = 4i(2 - i) + (-i)$。然后$2 - i = (1 + 2i)(-i) + 0$。因此最大公约数是$-i$，是一个单位，其正规形式为$1$。由第一步得$-i = (4 + 7i) - 4i(2 - i)$。乘以$i$：$1 = i(4 + 7i) + 4(2 - i)$。所以$s = i$和$t = 4$，这是`ExtGCD`的输出。
:::

::: solution exr:ufd-sqrt-minus-two
1. 写出$a/b = x + y\sqrt{-2}$与$x, y \in \mathbb{Q}$。设$m$和$k$为整数，满足$|x - m| \leq \tfrac12$和$|y - k| \leq \tfrac12$，且$q = m + k\sqrt{-2}$。则$N(a/b - q) \leq \tfrac14 + 2 \cdot \tfrac14 = \tfrac34$，且$r = a - qb$有$N(r) = N(b) N(a/b - q) \leq \tfrac34 N(b)$。
2. $3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$和$11 = (3 + \sqrt{-2})(3 - \sqrt{-2})$，其范数为素数的因子$3$和$11$，这些因子不可约（@exr:ufd-norm-prime）。也$2 = -(\sqrt{-2})^2$，因此$6 = -(\sqrt{-2})^2 (1 + \sqrt{-2})(1 - \sqrt{-2})$。
3. $a^2 + 2b^2 = 1$推出$b = 0$和$a = \pm 1$。由于$-(1 - \sqrt{-2}) \neq 1 + \sqrt{-2}$，$3$的两个因子不是相伴元。
:::

::: solution exr:ufd-3-sqrt-minus-five
1. $3$的因式分解若包含非单位因子，则会有两个范数为$3$的因子，但$a^2 + 5b^2 = 3$无解。因此$3$是不可约的。它整除$9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$，却不能整除任一因子，因为$\tfrac23 \notin \mathbb{Z}$。所以$3$不是素元。
2. 映射$a + b\sqrt{-5} \mapsto a + b \bmod 2$是一个环同态，其像为$\mathbb{F}_2$，因为$1^2 = 1 \equiv -5 \pmod 2$。它的核$K$是集合$a \equiv b \pmod 2$，且包含$2$和$1 + \sqrt{-5}$，所以$P \subseteq K$。反之，若$a \equiv b$，则$a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$且$a - b$为偶数，因此它属于$P$。同样地，$Q$是$a + b\sqrt{-5} \mapsto a - b \bmod 3$的核，$Q' = \{a \equiv -b \pmod 3\}$是$a + b\sqrt{-5} \mapsto a + b \bmod 3$的核。商环分别为$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_3$。
3. $QQ'$由$9$、$3(1 - \sqrt{-5})$、$3(1 + \sqrt{-5})$和$(1 + \sqrt{-5})(1 - \sqrt{-5}) = 6$生成。它们都是$3$的倍数，并且$3 = 9 - 6 \in QQ'$。所以$QQ' = (3)$。接下来，$PQ$由$6$、$2(1 + \sqrt{-5})$、$3(1 + \sqrt{-5})$和$(1 + \sqrt{-5})^2$生成。它们都是$1 + \sqrt{-5}$的倍数，并且$1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in PQ$。最后，$PQ'$由$6$、$2(1 - \sqrt{-5})$、$3(1 + \sqrt{-5}) = (1 - \sqrt{-5})(-2 + \sqrt{-5})$和$6$生成。它还包含$3(1 - \sqrt{-5})$，因为$1 - \sqrt{-5} \in P$和$3 \in Q'$。所以$1 - \sqrt{-5} = 3(1 - \sqrt{-5}) - 2(1 - \sqrt{-5}) \in PQ'$，并且$PQ' = (1 - \sqrt{-5})$。
:::

::: solution exr:ufd-associate-of-prime
1. 因为$u$是单位，$up$非零且不是单位，当且仅当$p$是。如果$up = ab$，则$p = (u^{-1}a)b$，所以$u^{-1}a$或$b$是单位，于是$a$或$b$是单位。如果$p$是素数且$up \mid ab$，则$p \mid ab$，所以$p \mid a$，设为$a = pc$。则$a = (up)(u^{-1}c)$，所以$up \mid a$。
2. 设$p = ac$。则$p \mid ac$，所以$p \mid a$或$p \mid c$。若$p \mid a$，则$(a) \subseteq (p)$，所以$(a) = (p)$。若$c = pd$，则$p = apd$，消去得$1 = ad$。则$a$是单位且$(a) = R$。所以$p$是不可约元：若$p = ac$且$a$不是单位，则$(a) = (p)$，所以$a = pv$，而$p = pvc$给出$vc = 1$。
:::

::: solution exr:ufd-pid-prime-maximal
设$I \neq 0$为一个素理想。由于$R$是PID，故$I = (p)$包含$p \neq 0$。那么$p$是素理想（@prop:ufd-prime-ideal），因此它是不可约的（@prop:ufd-prime-irreducible），且$(p)$是极大理想（@prop:ufd-pid-irreducible-maximal）。在$\mathbb{Z}[x]$中，理想$(x)$是素理想但不是极大理想，因为$\mathbb{Z}[x]/(x) \cong \mathbb{Z}$是整环但不是域。
:::

::: solution exr:ufd-lcm
1. $d \mid a$和$d \mid b$，因为$\min(e_j, f_j) \leq e_j, f_j$。设$c$为一个公因式，并对其进行因式分解。$c$的每一个不可约因式都整除$a$，因此它是素因式，并且是某个$p_j$的倍数。所以$c = w \prod p_j^{g_j}$，且由于$c$乘以$a/c$的一个因式是$a$的一个因式分解，唯一性给出$g_j \leq e_j$。同样地，$g_j \leq f_j$成立。所以$g_j \leq \min(e_j, f_j)$，且$c \mid d$。
2. 同样的论证用公倍数的因式分解$c$可得$g_j \geq \max(e_j, f_j)$，所以$m \mid c$。而$m$是公倍数。
3. $\min(e, f) + \max(e, f) = e + f$，所以 $dm = \prod p_j^{e_j + f_j} = (uv)^{-1} ab$。
:::

::: solution exr:ufd-norm-prime
1. 设 $N(\alpha) = p$。则 $\alpha \neq 0$，且 $\alpha$不是单位，因为单位的范数为1（@prop:idom-units-norm）。若 $\alpha = \beta\gamma$，则 $N(\beta)N(\gamma) = p$，因此一个因子的范数为1，是单位。
2. 元素$3$属于$\mathbb{Z}[i]$，它是不可约元（@thm:ufd-gaussian-primes），且$N(3) = 9$。
3. 若分解为非单位因数，则必有一个因子的范数为$2$或$3$，而$a^2 + 5b^2$既不取这两个值。
:::

::: solution exr:ufd-factor-length
1. 非零非单位元的范数至少为2，且$a^2 + 5b^2 \neq 2, 3$。
2. 若$a$是不可约元，则结论成立。否则$a = bc$可写为非单位元的乘积，且$N(b), N(c) < N(a)$至少为4。由归纳法可知$b$和$c$都是不可约元的乘积，因此$a$也是不可约元的乘积。一个由$n$个不可约元构成的乘积，其范数至少为$4^n$，所以$n \leq \log_4 N(a)$。
3. $N(6) = 36 < 4^3$，因此$6$的因式分解有两个因子，其范数分别为$4$和$9$，或$6$和$6$。范数为4的元素是$\pm 2$，范数为6的元素是$\pm 1 \pm \sqrt{-5}$，范数为9的元素是$\pm 3$和$\pm 2 \pm \sqrt{-5}$。所以因式分解为$2 \cdot 3$和$(1 + \sqrt{-5})(1 - \sqrt{-5})$。对于$9$，$N(9) = 81$，将$81$写成范数至少为4的数的乘积，唯一的方式是$9 \cdot 9$。所以因式分解为$3 \cdot 3$和$(2 + \sqrt{-5})(2 - \sqrt{-5})$。
:::

::: solution exr:ufd-gaussian-primes-quotient
1. 核包含$p = \pi\bar\pi$，但它不是$\mathbb{Z}$，因为$1 \notin (\pi)$。所以它是$p\mathbb{Z}$。设$\pi = a + bi$。若$p \mid b$，则$p \mid a$也成立，因为$p \mid a^2 + b^2$，从而得到$p^2 \mid N(\pi) = p$，这是不可能的。所以$b$在模$p$下可逆，逆元为$b'$。在商环$bi \equiv -a$中，有$i \equiv -ab'$，且每个类$x + yi$都是整数$x - yab'$所在的类。所以该映射是满射，且$\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$。
2. 由@prop:ufd-gaussian-mod-p可知，商是$\mathbb{F}_q[x]/(x^2 + 1)$。由@lem:ufd-minus-one-square可知，$x^2 + 1$在$\mathbb{F}_q$中无根，因此不可约，且商是一个域。其元素是$q^2$个类$a + b\alpha$。
3. 由@thm:ufd-gaussian-primes可知，$\pi$是某个素范数元素或某个素数$q \equiv 3 \pmod 4$的相伴元。相伴元生成相同的理想，且它们的范数相等。
:::

::: solution exr:ufd-zx-not-pid
1. $2$在$\mathbb{Z}[x]$中的因数是$\pm 1$和$\pm 2$，而$\pm 2$不能整除$x$。因此公因数只有单位元，$1$是一个最大公因数。但$2s + xt$的常数项是偶数$2s(0)$，所以它永远不等于$1$。
2. 由@chk:ufd-irreducible的答案知，$x$不可约。商环$\mathbb{Z}[x]/(x) \cong \mathbb{Z}$是整环但不是域，所以$(x)$是素理想但不是极大理想。
3. 按次数来看，$x$的因式是非零常数及其与$x$的乘积，以及$x \nmid y$。所以$x$与$y$的公因式是单位元，以及$\gcd(x, y) = 1$。若$(x, y) = (d)$，则$d$整除$x$和$y$，所以$d$是单位元，且$(x, y)$是整个环。但$(x, y)$中的每个元素的常数项都是$0$。
:::

::: solution exr:ufd-semigroup-ring
1. $R$的单位也是$\mathbb{Z}[x]$的单位，因此是$\pm 1$。在$\mathbb{Z}[x]$中，$x^n$的因式是$\pm x^k$，其中$0 \leq k \leq n$。在$R$中缺少指数$1$。所以在$R$中由$x^2 = fg$推出$f = \pm 1$或$g = \pm 1$，由$x^3 = fg$推出指数$0$和$3$，因为$3 = 2 + 1$需要$x$。
2. 由第1部分可知，这些是分解为不可约元的因式分解，分别有三个和两个因式。
3. $x^n$在$R$中的因式是$\pm x^k$，其中$k \neq 1$且$n - k \neq 1$。所以$x^5$与$x^6$的公因式是$\pm x^k$，其中$k \in \{0, 2, 3\}$。最大公因数必是其中之一，能被$x^2$和$x^3$都整除。但$x^3 \nmid x^2$和$x^2 \nmid x^3$是$R$中的元素，$x^2$和$x^3$不能整除$1$。所以不存在最大公因数。
:::

::: solution exr:ufd-eisenstein-integers
1. 由于$\omega^2 = -1 - \omega$，乘积$(a + b\omega)(c + d\omega) = (ac - bd) + (ad + bc - bd)\omega$在$R$中。又有$\bar\omega = \omega^2 \in R$、$\omega + \bar\omega = -1$和$\omega\bar\omega = 1$，所以$(a + b\omega)(a + b\bar\omega) = a^2 - ab + b^2$。单位的范数为1，而$4N = (2a - b)^2 + 3b^2 = 4$给出$(a, b) = (\pm 1, 0)$、$\pm(0, 1)$或$\pm(1, 1)$。这些分别是$\pm 1$、$\pm\omega$和$\pm(1 + \omega) = \mp\omega^2$。
2. $R$中的点是边长为1的等边三角形平面密铺的顶点。三角形中的任一点到某个顶点的距离不超过$1/\sqrt 3 < 1$。所以对$b \neq 0$存在$q \in R$使$|a/b - q| < 1$，且$r = a - qb$满足$N(r) = N(b)\,|a/b - q|^2 < N(b)$。
3. $(1 - \omega)^2 = 1 - 2\omega + \omega^2 = -3\omega$，所以 $-\omega^2 (1 - \omega)^2 = 3\omega^3 = 3$。$2$的一个因数的范数为 2，而 $(2a - b)^2 + 3b^2 = 8$无解，因此 $2$不可约，且由于 $R$是主理想整环，故为素元。最后，$(3 + \omega)(3 + \omega^2) = 9 + 3(\omega + \omega^2) + 1 = 7$。
:::

::: solution exr:ufd-sum-two-squares-n
1. $a^2 + b^2 = N(a + bi)$.
2. 高斯素数的范数是$2$、形如$p \equiv 1 \pmod 4$的素数，以及形如$q \equiv 3 \pmod 4$的素数的平方$q^2$。若$n = N(\alpha)$，分解$\alpha$；范数是乘性的，所以$q$整除$n$的幂次都是偶数。反之，若$n = 2^a \prod p^{b} \prod q^{2c}$，写$p = \pi_p \bar\pi_p$。则$n = N\bigl((1 + i)^a \prod \pi_p^{b} \prod q^{c}\bigr)$。
3. $65 = (2 + i)(2 - i)(3 + 2i)(3 - 2i)$。乘积$(2 + i)(3 + 2i) = 4 + 7i$和$(2 + i)(3 - 2i) = 8 - i$给出$65 = 4^2 + 7^2 = 8^2 + 1^2$。其他选择给出这两个数的共轭元和相伴元。
:::

::: solution exr:ufd-kummer
1. 由@exr:ufd-3-sqrt-minus-five的解答可知，三个检验给出环到域的映射的核$P$、$Q$和$Q'$。所以每个都是素理想，这些检验是素性检验。
2. 这样的$\gamma$会给出$(\gamma) = P$，但$P$不是主理想（@sec:ufd-failure）。
3. $P^2 = (2)$和$P^3 = 2P$不包含$2$，因为$1 \notin P$。对于$Q$，由第4部分得$Q^2 = (2 - \sqrt{-5})$。指数为：对于$2$，是$(2, 0, 0)$；对于$3$，是$(0, 1, 1)$；对于$1 + \sqrt{-5}$，是$(1, 1, 0)$；对于$1 - \sqrt{-5}$，是$(1, 0, 1)$，顺序为$\mathfrak p$、$\mathfrak q$、$\mathfrak q'$。例如，$1 + \sqrt{-5} \notin Q^2$，因为$(1 + \sqrt{-5})/(2 - \sqrt{-5}) = (-3 + 3\sqrt{-5})/9 \notin R$。$2 \cdot 3$和$(1 + \sqrt{-5})(1 - \sqrt{-5})$都给出指数$(2, 1, 1)$，所以两者都是$\mathfrak p^2 \mathfrak q \mathfrak q'$。
4. $P^2 = (2)$由@ex:ufd-ideal-factorization得出。$Q^2$由$9$、$3(1 + \sqrt{-5})$和$(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$生成。这些是$(2 - \sqrt{-5})$倍的$2 + \sqrt{-5}$、$-1 + \sqrt{-5}$和$-2$。反之$2 - \sqrt{-5} = 9 - 3(1 + \sqrt{-5}) + (1 + \sqrt{-5})^2$。因此$Q^2 = (2 - \sqrt{-5})$，且通过共轭得到$Q'^2 = (2 + \sqrt{-5})$。
:::

::: solution exr:ufd-motzkin
1. $\theta$是$x^2 - x + 5$的根，所以$\theta + \bar\theta = 1$，$\theta\bar\theta = 5$，且$N(\alpha) = \alpha\bar\alpha$是乘性的。由于$4N(a + b\theta) = (2a + b)^2 + 19b^2$，值$4$、$8$和$12$迫使$b = 0$，进而有$4a^2 = 4$、$8$或$12$。所以单位元是$\pm 1$，且没有范数为2或3的元素。
2. 用$u$除$a$：得到$a = qu + r$，其中$r = 0$或$\delta(r) < \delta(u)$。在第二种情形，由$u$的选取，$r$不是非零非单位元，所以$r$是单位，$\pm 1$。
3. 所以$R/(u)$最多有$0$、$1$和$-1$这三个类，并且$1 \neq 0$在那里成立。$2$的类是三者的一个。它不是$1$，所以它是$0$，且$u \mid 2$，或者它是$-1$，且$u \mid 3$。由第1部分可知，$2$和$3$是不可约的，因为真因子的范数会是2或3。所以是$u \sim 2$或$u \sim 3$。
4. $R = \mathbb{Z} \oplus \mathbb{Z}\theta$，以及$(2) = 2\mathbb{Z} \oplus 2\mathbb{Z}\theta$。所以$R/(2)$有4个类$a + b\theta$，其中$a, b \in \{0, 1\}$。同样地，$R/(3)$有9个元素。两者都多于3个元素，与第3部分矛盾。因此不存在欧几里得函数。
:::

::: solution exr:ufd-factor-compute
1. `FactorInt`给出
   - $2025 + 1000i = -(1 + 2i)^2 (2 + i)^2 (81 + 40i)$，其中$N(81 + 40i) = 8161$；
   - $10^6 + i = -i\,(3 + 8i)(11 + 4i)(9999 + 100i)$，由$10^{12} + 1 = 73 \cdot 137 \cdot 99990001$；
   - $12345 + 6789i = -i\,(1 + i) \cdot 3 \cdot (926 + 3189i)$，其中$N(926 + 3189i) = 11027197$。

   每种情况下，`Product`都能还原该数。
2. 这些计数为$167$、$1232$、$9601$和$78438$。$x / \ln x$的值约为$145$、$1086$、$8686$和$72382$。这个比值从$1.15$降到$1.08$。至于$\mathbb{Z}$中的素数，比值趋于1，但很慢。
3. 这样的素数共有39175个，它们全都通过了检验。在我们的测试机上，用一个核心大约需要一秒。
:::
