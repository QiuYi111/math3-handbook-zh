---
title: 答案与解法
---

## 自测

::: answer chk:pring-polynomials
1. 在$\mathbb{Z}[x]$中，乘积是$2 + 9x + 7x^2 + 12x^3$，次数为$3$。在$(\mathbb{Z}/6)[x]$中，它是$2 + 3x + x^2$，次数为$2$，因为$12 = 0$和$9 = 3$。在$(\mathbb{Z}/3)[x]$中，它是$2 + x^2$，次数为$2$。
2. $1 + 3x$是一个单位：$(1 + 3x)(1 - 3x) = 1 - 9x^2 = 1$在$(\mathbb{Z}/9)[x]$中。
3. $x^2 - 2$在核中，因为$(\sqrt 2)^2 - 2 = 0$。$x - 2$不在核中，因为$\sqrt 2 - 2 \neq 0$。
:::

::: answer chk:pring-division
1. $x^3 + 2x + 5 = (x - 2)(x^2 + 2x + 6) + 17$。余式为$f(2) = 8 + 4 + 5 = 17$，正如@prop:pring-factor-theorem所说。
2. $3x^3 + x = 3x(x^2 + 1) - 2x = 3x(x^2 + 1) + 2x$，所以 $q = 3x$ 和 $r = 2x$。
3. 根是 $2$、$4$、$8$ 和 $10$，因为 $4$、$16$、$64$ 和 $100$ 都是 $4$ 模 $12$。然后 $x^2 - 4 = (x - 2)(x - 10) = (x - 4)(x - 8)$，因为两个乘积在 $(\mathbb{Z}/12)[x]$ 中都是 $x^2 - 12x + 20 = x^2 + 8$ 和 $x^2 - 12x + 32 = x^2 + 8$，且 $8 = -4$。
:::

::: answer chk:pring-several
1. $(x + y)^3 - (x - y)^3 = 6x^2 y + 2y^3$，总次数为$3$。
2. 有 $10$: $x^3, y^3, z^3$，六个单项式 $x^2 y, x^2 z, y^2 x, y^2 z, z^2 x, z^2 y$，和 $xyz$。
3. $x^2 + xy = x(x + y)$在$(x, y)$中。$1 + xy$不在其中，因为$(x, y)$的每一个元素的常数项都是$0$。
:::

::: answer chk:pring-content
1. $15x^3 - 25x + 10 = 5(3x^3 - 5x + 2)$，和 $-8x^2 - 12 = -4(2x^2 + 3)$。
2. 乘以$9$得到$6x^2 + 4x - 18 = 2(3x^2 + 2x - 9)$。所以$\tfrac23 x^2 + \tfrac49 x - 2 = \tfrac29 (3x^2 + 2x - 9)$。
3. 在$\mathbb{Q}[x]$中，每个非零多项式都是本原的，因为$2$是单位。在$\mathbb{Z}[x]$中并非如此，因为它的内容是$2$。
:::

::: answer chk:pring-gauss-lemma
1. 两个内容分别为$2$和$5$，所以根据@prop:pring-content-product，乘积的内容是$10$。
2. $8x^2 + 2x - 3$的根是$\tfrac12$和$-\tfrac34$，所以$\tfrac14(8x^2 + 2x - 3) = (2x - 1)(x + \tfrac34)$。将第二个因式乘以$4$以消去$\tfrac14$：$8x^2 + 2x - 3 = (2x - 1)(4x + 3)$。
3. 在$\mathbb{Z}[x]$、$3x + 6 = 3(x + 2)$中，两个因子都不是单位，因此它不可约。在$\mathbb{Q}[x]$中，它的次数为$1$，因此它不可约。
:::

::: answer chk:pring-ufd
1. $6x^2 - 6 = 2 \cdot 3 \cdot (x - 1)(x + 1)$.
2. $3$不可约（属于@prop:pring-irreducibles的第一类），$3x + 1$也是如此（属于第二类）。$3x = 3 \cdot x$和$3x + 3 = 3(x + 1)$则不是。
3. 把$x - y$看作$\mathbb{Q}[x]$上的、以$y$为变量的多项式，它的系数是$x$和$-1$，因此它是本原的。它的次数是$1$，所以它在$\mathbb{Q}(x)$上不可约，于是由@prop:pring-irreducible-over-fraction-field可知它在$\mathbb{Q}[x][y]$中也不可约。
:::

::: answer chk:pring-rational-roots
1. 候选人是$\pm 1$和$\pm \tfrac12$。由于$2x^3 + x^2 - 2x - 1 = (2x + 1)(x^2 - 1)$，根是$1$、$-1$和$-\tfrac12$。
2. 这个多项式是首一的，因此有理根是整数，且整除$1$。在$1$和$-1$处的函数值分别是$3$和$-1$，所以没有有理根。
3. $\sqrt[3]{5}$是首一多项式$x^3 - 5$的一个根。如果有有理根，它一定是整除$5$的整数，而$\pm 1$、$\pm 5$中没有一个数的立方等于$5$。
:::

## 练习题

::: solution exr:pring-degree-z6
1. $(2x + 1)(3x + 2) = 6x^2 + 7x + 2 = x + 2$，次数为$1 < 1 + 1$。$(3x^2 + 1)(2x + 3) = 6x^3 + 9x^2 + 2x + 3 = 3x^2 + 2x + 3$，次数为$2 < 2 + 1$。
2. $(2x)(3x) = 6x^2 = 0$。同样地，$(2x + 2)(3x + 3) = 6(x + 1)^2 = 0$。
3. 公式$\deg fg = \deg f + \deg g$要求首项系数的乘积非零，因此要求整环。在$\mathbb{Z}/6$中，$2 \cdot 3 = 0$。
:::

::: solution exr:pring-divide-monic
1. $x^5 - 3x^3 + 2x + 7 = (x^2 + 2x - 1)(x^3 - 2x^2 + 2x - 6) + 16x + 1$。乘积是$x^5 - 3x^3 - 14x + 6$，再加上$16x + 1$就得到被除式。
2. 在$(\mathbb{Z}/5)[x]$中，$x^4 + 1 = (x^2 + 2)(x^2 + 3)$，余式为$0$。所以$x^4 + 1$在$\mathbb{F}_5$上可约，尽管它在那里没有根：由费马小定理，对每个$a \neq 0$都有$a^4 = 1$，所以$a^4 + 1 = 2$，而$0^4 + 1 = 1$。
:::

::: solution exr:pring-content-compute
1. $18x^4 - 12x^2 + 30 = 6(3x^4 - 2x^2 + 5)$. $-14x^3 + 21x - 35 = -7(2x^3 - 3x + 5)$，选取符号使得原始部分的首项系数为正。$20x^3 - 30x^2 + 45x = 5(4x^3 - 6x^2 + 9x)$。
2. 乘以 $12$ 得到 $9x^2 - 6x + 10$，其为本原式。所以 $\tfrac34 x^2 - \tfrac12 x + \tfrac56 = \tfrac1{12}(9x^2 - 6x + 10)$。
:::

::: solution exr:pring-rational-roots-find
对于$2x^4 - x^3 - 8x^2 + x + 6$，候选者是$\pm 1, \pm 2, \pm 3, \pm 6, \pm \tfrac12, \pm \tfrac32$。根为$1$、$-1$、$2$和$-\tfrac32$，以及
$$ 2x^4 - x^3 - 8x^2 + x + 6 = (x - 1)(x + 1)(x - 2)(2x + 3) . $$
对于$3x^3 - x^2 + 3x - 1$，候选者是$\pm 1, \pm \tfrac13$，唯一的根是$\tfrac13$。因式分解得$3x^3 - x^2 + 3x - 1 = (3x - 1)(x^2 + 1)$。因式$x^2 + 1$是次数为$2$的本原因式，且无有理根，因此不可约。所有因式均为次数为$1$的本原因式或在$\mathbb{Q}$上不可约，因此两种因式分解均为不可约因式的乘积，依据是@prop:pring-irreducibles。
:::

::: solution exr:pring-units-z4
1. $(1 + 2x)^2 = 1 + 4x + 4x^2 = 1$，所以 $1 + 2x$是其自身的逆元。
2. 把$f = a_0 + n$写成含$n = a_1 x + a_2 x^2$的形式。$n^2$的所有系数都是$4$的倍数，所以$n^2 = 0$。由于$a_0^2 = 1$，有$f = a_0(1 + m)$，其中$m = a_0 n$且$m^2 = 0$。于是$(1 + m)(1 - m) = 1$，所以$f$是单位。这样的多项式共有$2 \cdot 2 \cdot 2 = 8$个。
3. @prop:pring-units假设$R$是整环，而$\mathbb{Z}/4$不是整环，因为$2 \cdot 2 = 0$。
:::

::: solution exr:pring-roots-z15
1. 根是 $1$、$4$、$11$ 和 $14$，因为 $1$、$16$、$121$ 和 $196$ 都是 $1$ 模 $15$。然后 $x^2 - 1 = (x - 1)(x - 14) = (x - 4)(x - 11)$，因为 $x^2 - 15x + 44 = x^2 - 1$ 在 $(\mathbb{Z}/15)[x]$ 中。
2. $15 \mid a^2 - 1$当且仅当$3 \mid a^2 - 1$且$5 \mid a^2 - 1$，也就是当且仅当$a \equiv \pm 1 \pmod 3$且$a \equiv \pm 1 \pmod 5$。符号的四种取法给出四个根：$1$对应$(1, 1)$，$4$对应$(1, -1)$，$11$对应$(-1, 1)$，$14$对应$(-1, -1)$。
3. $\mathbb{Z}/15$不是整环，因为$3 \cdot 5 = 0$。
:::

::: solution exr:pring-content-product
1. $fg = 36x^3 + 78x^2 + 54x + 12$，内容为$6 = 2 \cdot 3 = \operatorname{cont}(f) \operatorname{cont}(g)$。
2. 由@prop:pring-content-product、$\operatorname{cont}(f) \operatorname{cont}(g) \sim \operatorname{cont}(fg)$，可知其为单位。单位的约数仍是单位，因此两者均为单位。
3. 设$p$为素数，$m = \deg g$，并设$i$是满足$p \nmid a_i$的最小指标。$x^{i + m}$在$fg$中的系数是$\sum_k a_k b_{i + m - k}$。含$k < i$的项被$p$整除，含$k > i$的项是$0$，因为当$j > m$时$b_j = 0$，而含$k = i$的项是$a_i b_m = a_i$。所以$p$不能整除这个系数。
:::

::: solution exr:pring-x4-plus-1
1. 这个多项式是首一的，因此有理根是$\pm 1$，而$(\pm 1)^4 + 1 = 2$。
2. 由第一部分可知，不存在次数为$1$或$3$的因式。若$x^4 + 1 = GH$在$\mathbb{Q}[x]$中以两个次数为$2$的因式表示，则第一部分的@prop:pring-irreducible-over-fraction-field给出$x^4 + 1 = gh$在$\mathbb{Z}[x]$中的形式，其具有$\deg g = \deg h = 2$。首项系数相乘得$1$，因此它们均为$1$或均为$-1$。在第二种情况下，将$g$和$h$替换为$-g$和$-h$。
3. 然后 $bd = 1$，$a + c = 0$，$b + d + ac = 0$ 和 $ad + bc = 0$。所以 $b = d = \pm 1$，$c = -a$ 和 $a^2 = b + d = \pm 2$。没有整数的平方是 $2$ 或 $-2$。所以 $x^4 + 1$ 在 $\mathbb{Q}[x]$ 中不可约，且由于它是本原的，在 $\mathbb{Z}[x]$ 中也不可约。
:::

::: solution exr:pring-two-x
1. 一个元素$2g + xh$的常数项为$2g(0)$，是偶数。反之，若$f$的常数项为$2c$，则$f = 2c + x \cdot \tfrac{f - 2c}{x}$，且$\tfrac{f - 2c}{x}$属于$\mathbb{Z}[x]$。
2. 设 $(2, x) = (d)$。则 $d \mid 2$，所以 $\deg d = 0$ 和 $d \in \{\pm 1, \pm 2\}$。若 $d = \pm 1$，则 $1 \in (2, x)$，与第1部分矛盾。若 $d = \pm 2$，则 $2 \mid x$，这是假的。
3. 映射$f \mapsto f(0) \bmod 2$是$\mathbb{Z}[x]$到$\mathbb{F}_2$的同态，并且由第1部分可知其核为$(2, x)$。由@thm:rquo-first-isomorphism$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$可知，这是一个域，因此$(2, x)$是极大的（@thm:rquo-prime-maximal）。
:::

::: solution exr:pring-evaluation-kernel
1. 除以首一多项式 $x - 3$：$f = (x - 3)q + f(3)$。所以 $f(3) = 0$ 恰好当 $x - 3$ 整除 $f$，且核为 $(x - 3)$。像为 $\mathbb{Z}$，不是域。
2. 除以$x^2 + 1$：得$f = (x^2 + 1)q + a + bx$，其中$a, b \in \mathbb{Z}$，并且$f(i) = a + bi$。这个式子等于$0$当且仅当$a = b = 0$，所以核是$(x^2 + 1)$。像 是$\mathbb{Z}[i]$，它不是域，因为$2$没有逆元。
3. 除以$x^2 - 2$：$f(\sqrt 2) = a + b\sqrt 2$与$a, b \in \mathbb{Q}$。若$b \neq 0$，则$\sqrt 2 = -a/b$是有理数，这为假。所以$f(\sqrt 2) = 0$当且仅当$a = b = 0$，且核是$(x^2 - 2)$。像$\{a + b\sqrt 2\}$是一个域，因为$x^2 - 2$在$\mathbb{Q}$上不可约，所以核是极大的（@cor:ufd-polynomial-field）。
:::

::: solution exr:pring-gauss-proof
$x^{i + j}$在$fg$中的系数是$\sum_k a_k b_{i + j - k}$。对于$k < i$，$p \mid a_k$。对于$k > i$，指数$i + j - k$小于$j$，所以$p \mid b_{i + j - k}$。剩余项是$a_i b_j$，且由欧几里得引理可知$p \nmid a_i b_j$，因为$p$是素数。所以$p$不能整除该和。该证明利用了$p$是素元这一性质。@sec:pring-gauss-lemma中的证明则以$\mathbb{Z}/(p)$是整环的形式使用了相同性质。上述论证即是$(\mathbb{Z}/(p))[x]$是整环的证明，其中将最简项替换为首项。
:::

::: solution exr:pring-ufd-proof
1. 高斯引理出现在三个地方。@prop:pring-content-product表明一个素常数在$\mathbb{Z}[x]$中仍是素的。@lem:pring-divides-primitive将$\mathbb{Q}[x]$中的除法化归为$\mathbb{Z}[x]$。@prop:pring-irreducible-over-fraction-field将$\mathbb{Z}[x]$中次数为正的不可约元与$\mathbb{Q}[x]$中的不可约元对应起来。因式分解的存在性仅依赖于次数和内容。
2. 作为$y$上的$R = F[x]$的多项式，$y^2 - x^3$是首一的，因此是本原的。它在$y$中次数为$2$，所以它在$K = F(x)$上可约的充要条件是它在$K$中有根$r$。由@cor:pring-rational-roots、$r \in F[x]$及$r^2 = x^3$可得$2 \deg r = 3$，这不可能成立。因此$y^2 - x^3$在$K$上不可约，且在$F[x][y]$上也可约，由@prop:pring-irreducible-over-fraction-field可知。
3. $x^3 y - x y^3 = xy(x^2 - y^2) = x \cdot y \cdot (x - y)(x + y)$。每个因子的总次数都是$1$，所以在一个分解中必有一个因子总次数为$0$，即非零常数，也就是单位。因此每个因子都是不可约的。
:::

::: solution exr:pring-pid-field
1. 映射$f \mapsto f(0)$是$R[x]$到$R$的同态。用首一多项式$x$除法得到$f = xq + f(0)$，因此其核为$(x)$，而@thm:rquo-first-isomorphism给出$R[x]/(x) \cong R$。
2. 由于$R$是整环，$(x)$是素理想（@thm:rquo-prime-maximal），所以$x$是素元（@prop:ufd-prime-ideal），因而不可约。在PID中，@prop:ufd-pid-irreducible-maximal说明$(x)$是极大理想。所以$R \cong R[x]/(x)$是域。
3. 若$R$是域，则$R[x]$是PID，依据@cor:ufd-polynomial-field。第二部分给出了逆命题。
4. 取 $(a, x)$。设 $(a, x) = (d)$。则 $d \mid a$，所以 $\deg d = 0$ 且 $d \in R$。又 $d \mid x$，所以 $x = d h$，比较首项系数可知 $d$ 是一个单位。因此 $1 \in (a, x)$，设为 $1 = ag + xh$。常数项得 $1 = a g(0)$，所以 $a$ 是一个单位，与 $a$ 的选取矛盾。
:::

::: solution exr:pring-nilpotent-units
1. 设 $a^N = 0$。则 $(1 + a)(1 - a + a^2 - \cdots + (-a)^{N - 1}) = 1 - (-a)^N = 1$。
2. 在交换环中，nilpotent 元素的和仍是 nilpotent 元素：若$u^s = 0$和$v^t = 0$，由二项式定理可知，$(u + v)^{s + t}$中的每一项都包含$u^s$或$v^t$。因此$h = a_1 x + \dots + a_n x^n$在$R[x]$中是 nilpotent 的。则$f = a_0(1 + a_0^{-1} h)$，且$a_0^{-1} h$是 nilpotent 的，所以$f$是单位（由第1部分）。
3. 设 $g = b_0 + \dots + b_m x^m$与 $fg = 1$，且设 $n \geq 1$。常数项得 $a_0 b_0 = 1$。对于 $0 \leq r \leq m$，$fg$中$x^{n + m - r}$的系数为 $0$，因为 $n + m - r \geq n \geq 1$。
$$ a_n b_{m - r} + a_{n - 1} b_{m - r + 1} + \dots + a_{n - r} b_m = 0 , $$
以 $a_k = 0$表示 $k < 0$。乘以 $a_n^r$。由归纳法，每一项 $a_n^r b_{m - s}$与 $s < r$满足 $a_n^{r - s - 1} (a_n^{s + 1} b_{m - s}) = 0$。因此 $a_n^{r + 1} b_{m - r} = 0$。对于 $r = m$，这等于 $a_n^{m + 1} b_0 = 0$，且 $b_0$是单位，故 $a_n^{m + 1} = 0$。那么 $f - a_n x^n$是单位加上一个幂零元素，因此是单位，其次数小于 $n$。对 $n$进行归纳，其系数 $a_1, \dots, a_{n - 1}$均为幂零元素。
4. 在$\mathbb{Z}/4$中，单位是$1$和$3$，nilpotent 元素是$0$和$2$。这给出了@exr:pring-units-z4的单位。
:::

::: solution exr:pring-gauss-art42
1. 设$f$和$g$是关于$\mathbb{Q}[x]$的首一多项式，且满足$fg \in \mathbb{Z}[x]$。将$f = c f_1$和$g = d g_1$表示为关于$c, d \in \mathbb{Q}$和$f_1$的多项式，其中$g_1$在$\mathbb{Z}[x]$中为本原多项式（@prop:pring-content-fraction）。则$fg = cd \, f_1 g_1$，且由@thm:pring-gauss-lemma知$f_1 g_1$为本原多项式。此外，$fg$为首一多项式，故为本原多项式。@prop:pring-content-fraction中的唯一性给出$cd = \pm 1$。设$\alpha$和$\beta$分别为$f_1$和$g_1$的首项系数。则$c \alpha = 1$和$d \beta = 1$，因此$\alpha \beta = \pm 1$。两者均为$\pm 1$，故$c = \pm 1$和$d = \pm 1$，且$f = \pm f_1$和$g = \pm g_1$属于$\mathbb{Z}[x]$。
2. 设$f$在$\mathbb{Z}[x]$中是首一的，且$f = GH$在$\mathbb{Q}[x]$中。将$G$除以其最高次项系数，并将$H$乘以该系数，使得$G$和$H$均为首一多项式。高斯的结论给出$G, H \in \mathbb{Z}[x]$。这是@prop:pring-irreducible-over-fraction-field中关于首一$f$的部分1，部分2可由此推导，如文中所述。对于一个非首一的原始$f$，高斯的陈述不能直接应用，需借助内容定理。
3. 概略而言，高斯取一个能整除分母的素数$p$，并找出每个因式分母中$p$的最高次幂。然后他找到乘积中一个系数，使得该乘积的分母保持这两个幂的乘积。清除分母后，这就是@exr:pring-gauss-proof的最小指数项。
:::

::: solution exr:pring-lagrange
1. 高斯将同余式除以$x - a$得到一个根$a$，并证明每个其他根$b$都是商式的根，因为$(b - a) q(b) \equiv 0$和$p \nmid b - a$推出$p \mid q(b)$。这是@thm:pring-roots的证明，其定义域$\mathbb{F}_p$以同余式形式表示。
2. 将@eq:pring-fermat-product除以$x$：得$x^{p - 1} - 1 = \prod_{a \neq 0} (x - a)$在$\mathbb{F}_p[x]$中。常数项给出$-1 = (-1)^{p - 1} (p - 1)!$。对于奇数$p$，有$(-1)^{p - 1} = 1$，因此$(p - 1)! \equiv -1 \pmod p$。对于$p = 2$，有$1! = 1 \equiv -1 \pmod 2$。
3. 多项式$x^2 - 1$在模$8$下有四个根$1, 3, 5, 7$，在模$15$下有四个根$1, 4, 11, 14$。出错的步骤是消去：模$8$下，$(3 - 1)(3 + 1) = 8 \equiv 0$成立，但$2$和$4$都不是$0$。
:::

::: solution exr:pring-content-compute-go
1. 用`New`和随机系数配对，乘以`Mul`，并将乘积的`Content`与两个部分的乘积进行比较。该包装的检验`TestGaussLemma`会执行此操作，且在所有情况下检查均成立。
2. 在每组$N$中进行包含200000个多项式的计算时，原始多项式的比例约为$0.958$对于$N = 10$，约为$0.963$对于$N = 100$，约为$0.964$对于$N = 1000$。当$N$较小时，系数往往较小且有公因数，随着$N$的增长，该比例趋于极限。
3. 根是 $\tfrac{k + 1}{k}$ 对于 $k = 1, \dots, 8$，即 $\tfrac98, \tfrac87, \dots, \tfrac32, 2$。这里 $a_0 = 9!$ 有 $160$ 个正因数，$a_8 = 8!$ 有 $96$ 个，因此搜索至多测试 $2 \cdot 160 \cdot 96 = 30720$ 个分数，gcd 测试后更少。
:::
