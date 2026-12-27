---
title: 答案与解法
---

## 自我检测

::: answer chk:lqfm-opening
1. 例如$(1, 3, 1)$，因为$1 + 9 = 10 \equiv 3 \pmod 7$。$x$和$y$都是单位，所以我们可以修正其中任何一个。如果保留$y = 3$和$z = 1$，那么$x^2 = -6 \equiv 1 \pmod 7$在$\mathbb{Z}_7$中有根。
2. 设$(x, y, z)$是$\mathbb{Z}_3$中的一个本原零点。则$x^2 + y^2 \equiv 0 \pmod 3$，所以$3$整除$x$和$y$，且$9$整除$3z^2$。于是$3 \mid z$，矛盾。对$p = 2$，取$y = 2$和$z = 1$。则$x^2 = -3 - 4 = -7$有解。
3. 正文中关于$p > 3$的论证在$p$不整除$2 \cdot 15$时成立。所以只有$2$、$3$和$5$可能是坏位。素数$3$是坏位，证明与$3z^2$相同。素数$5$不是坏位，因为$-1$在$\mathbb{Q}_5$中是平方数，从而得到$z = 0$的零点。在$\mathbb{R}$上有零点。坏位的个数是偶数，所以$2$也是坏位。
:::

::: answer chk:lqfm-forms
1. 形式$\langle 1, 1, -1 \rangle$在每个域上都包含$\langle 1, -1 \rangle \cong H$。它的秩为$3$，所以两种情况下的指数都是$1$。形式$\langle 1, 2, 3 \rangle$在$\mathbb{R}$上是正定的，所以指数为$0$。在$\mathbb{Q}_5$上它有零点$(1, 1, \sqrt{-1})$，指数为$1$。
2. $Q \cong H^m \perp Q_0$的秩为$2m + n_0 = n$，其中$n_0 \geq 0$是$Q_0$的秩。由$d(H) = -1$可知，得$d(Q) = (-1)^m d(Q_0)$。
3. 前两个型是等价的，因为$\langle 2, 3 \rangle$表示$2 + 3 = 5$，且其判别式模平方类为$6 = 5 \cdot 30$。型$\langle 2, 3 \rangle$不表示$1$：$2x^2 + 3y^2 = z^2$在$\mathbb{Z}_3$中的本原零点满足$2x^2 \equiv z^2 \pmod 3$。因此$3$整除$x$和$z$，进而也整除$y$。所以它不等价于$\langle 1, 6 \rangle$。
:::

::: answer chk:lqfm-unimodular
1. 我们问$-2$是否是平方数。它模$3$为$1$：是。它模$5$为$3$：否。它模$7$为$5$：否。它模$11$为$9$：是。
2. $\langle 1, 1, 5 \rangle$是各向同性的，因为$-1$模$5$是平方数。对$\langle 1, 2, 5 \rangle$，两部分是$\langle 1, 2 \rangle$和$\langle 1 \rangle$，而$-2 \equiv 3$不是平方数。所以它是各向异性的。对$\langle 1, 2, 5, 5 \rangle$，第二部分$\langle 1, 1 \rangle$是各向同性的，所以该型是各向同性的。
3. 该型表示$c$当且仅当$\langle 1, 1, -c \rangle$是各向同性的。数$-1$模$7$不是平方数，所以$\langle 1, 1 \rangle$在$\mathbb{F}_7$上是各向异性的。如果$v_7(c)$是偶数，则（模平方）得到一个秩为$3$的单位型，它是各向同性的。如果$v_7(c)$是奇数，两部分秩为$2$和$1$，且都是各向异性的。所以答案是：所有赋值$c$为偶数的数。
:::

::: answer chk:lqfm-symbol
1. 如果$a + b = c^2$且$c \neq 0$，那么$(1, 1, c)$是解。三个和是$2 + 7 = 9$、$-3 + 7 = 4$和$5 - 1 = 4$。所以三个符号都是$1$。
2. $N_3 = \{1, 5, 6, 14\}$不包含$3$和$7$。所以$(3, 3) = -1$和$(3, 7) = -1$。由@eq:lqfm-rules得$(6, 6) = (6, -1) = (6, 7) = (2, 7)(3, 7)$。由于$7 \in N_2$，这等于$1 \cdot (-1) = -1$。
3. 对$a = 1$，所有类$b$都是好的，对其他每个类则有一半是好的。对$N = 4$，这是$16$对中有$4 + 3 \cdot 2 = 10$对。对$\mathbb{Q}_2$，这是$64$对中有$8 + 7 \cdot 4 = 36$对。
:::

::: answer chk:lqfm-formulas
1. 在$\mathbb{Q}_2$上：$(2, 5) = (-1)^{o(5)} = -1$。对$(6, 10)$，取$u = 3$和$w = 5$，指数为$0 + o(5) + o(3) = 2$，所以符号为$1$。又$(-1, 15) = -1$，因为两个单位模$4$都是$3$。在$\mathbb{Q}_3$上：$(2, 5) = 1$，$(6, 10) = \left(\frac{10}3\right) = 1$和$(-1, 15) = \left(\frac{-1}3\right) = -1$。在$\mathbb{Q}_5$上：$(2, 5) = \left(\frac25\right) = -1$，$(6, 10) = \left(\frac65\right) = 1$和$(-1, 15) = \left(\frac{-1}5\right) = 1$。
2. $(p, p)_p = (p, -1)_p = \left(\frac{-1}p\right)$等于$1$，恰好当$p \equiv 1 \pmod 4$。另外$(p, p)_2 = (-1)^{e(p)}$，符号相同。
3. 由@eq:lqfm-ternary取$c = -5$，符号为$(5, 10)_v$。在$\infty$处为$1$。在$2$处为$(-1)^{o(5)} = -1$，其中$5 = 5$和$10 = 2 \cdot 5$。在$5$处为$\left(\frac{-1}5\right)\left(\frac25\right) = -1$。所以坏位是$2$和$5$。
:::

::: answer chk:lqfm-hasse
1. 判别式是 $105$。在 $\mathbb{Q}_2$ 上有 $105 \equiv 1 \pmod 8$，因此 $d = 1$。符号是 $(3, 7) = -1$，另一项是 $1$，所以 $\varepsilon = -1$。在 $\mathbb{Q}_3$ 上有 $105 = 3 \cdot 35$，且 $35 \equiv -1$，因此 $d = -3$。这里 $(3, 5) = -1$、$(3, 7) = 1$和 $\varepsilon = -1$。在 $\mathbb{Q}_5$ 上有 $105 = 5 \cdot 21$，所以 $d = 5$。这里 $(3, 5) = -1$和 $(5, 7) = -1$，所以 $\varepsilon = 1$。
2. $H^m = \langle 1, \dots, 1, -1, \dots, -1 \rangle$有$\varepsilon = (-1, -1)^{m(m - 1)/2}$。在$\mathbb{Q}_2$上这是$1, -1, -1, 1$。
3. 对于奇数 $n$，模平方有 $d(cQ) = c^nd(Q) = c\,d(Q)$。当且仅当类 $c = d(Q)$ 时，这为 $1$。
:::

::: answer chk:lqfm-classification
1. 对于$\langle 1, 1, 7 \rangle$我们有$d = -1$和$\varepsilon = 1 = (-1, 1)$：是的。对于$\langle 3, 3, 3 \rangle$我们有$d = 3$、$\varepsilon = (3, 3)^3 = -1$和$(-1, -3) = (7, 5) = 1$：不是。对于$\langle 1, 1, 1, 5 \rangle$我们有$d = 5 \neq 1$：是的。对于$\langle 1, 1, 2, 2 \rangle$我们有$d = 1$和$\varepsilon = (2, 2) = 1 \neq (-1, -1)$：不是。
2. 两者都有 $d = 6$。不变量是 $\varepsilon = (2, 3)$ 和 $\varepsilon = 1$。由于 $(2, 3)_2 = (2, 3)_3 = -1$ 和 $(2, 3)_5 = 1$，这些形式只在 $\mathbb{Q}_5$ 上等价。
3. 这里 $d = 1$ 且 $\varepsilon = (3, 3) = -1$，但 $(-1, -1) = 1$。所以这种形式是各向异性的，缺失的类是 $-d = -1$。
:::

::: answer chk:lqfm-quaternion
1. 对于 $v = 2$ 和 $v = 3$，由 @ex:lqfm-three-minus-one。
2. $N(2 + i + 3j) = 4 - 5 - 18 = -19$，所以水平为 $0$。$N(3 + i + 2j) = 9 - 5 - 8 = -4$，所以水平为 $2$。
3. 范数是秩为 $4$ 的形式。由 @cor:lqfm-values，它表示每个 $c \in K^\times$。
:::

::: answer chk:lqfm-computing
1. 在$p = 3$处，我们有$\alpha = 4$和$\beta = 2$。两者均为偶数，因此不需要Legendre符号，其值为$1$。在$p = 5$处，我们有$\alpha = 0$和$\beta = 1$。需要一个Legendre符号，即$\left(\frac{1134}5\right) = \left(\frac45\right) = 1$。在$p = 7$处，我们有$\alpha = 1$和$\beta = 0$。需要一个Legendre符号，即$\left(\frac{45}7\right) = \left(\frac37\right) = -1$。
2. 由 $y = 0$ 和 $z = 1$ 可知，我们需要 $x^2 = -3 \equiv 4 \pmod 7$。先从 $x = 2$ 出发，代入 $x = 2 + 7t$。模 $49$ 得 $4 + 28t \equiv -3$，所以 $4t \equiv -1 \pmod 7$ 且 $t = 5$。这个零点是模 $49$ 的 $(37, 0, 1)$。确实有 $37^2 + 3 = 1372 = 28 \cdot 49$。
3. 向量 $(1, 1)$ 有 $2 + 6 = 8 \equiv 0 \pmod 8$，且两个坐标都是单位。但 $\langle 2, 6 \rangle$ 是各向异性的，因为 $-12$ 模平方等于 $-3$，而 $-3 \equiv 5 \pmod 8$ 在 $\mathbb{Q}_2$ 中不是平方。
:::

## 练习题

::: solution exr:lqfm-six-fifteen
只有 $2$、$3$、$5$ 和 $\infty$ 能给出 $-1$。两个数都是正数，所以 $(6, 15)_\infty = 1$。在 $2$ 处，我们有 $6 = 2 \cdot 3$，且 $15$ 是单位。指数是 $e(3)e(15) + o(15) = 1 + 0$，所以符号是 $-1$。在 $3$ 处，我们有 $6 = 3 \cdot 2$ 和 $15 = 3 \cdot 5$。符号是 $(-1)^1\left(\frac23\right)\left(\frac53\right) = -(-1)(-1) = -1$。在 $5$ 处，符号是 $\left(\frac65\right) = 1$。所以有两个符号是 $-1$，分别在 $2$ 和 $3$。
:::

::: solution exr:lqfm-two-three-five
第一个方程有有理零点$(1, 1, 1)$。因此它在每个域上都有一个零点。

对于 $2x^2 + 3y^2 = z^2$，符号是 $(2, 3)_v$。在 $2$ 处是 $(-1)^{o(3)} = -1$。在 $3$ 处是 $\left(\frac23\right) = -1$。在 $5$ 处，两个数都是单位，符号是 $1$。所以这个方程在 $\mathbb{Q}_5$ 上有解，在 $\mathbb{Q}_2$ 和 $\mathbb{Q}_3$ 上无解。
:::

::: solution exr:lqfm-invariants-three
$d = 6$，且 $\varepsilon = (1, 2)(1, 3)(2, 3) = \left(\frac23\right) = -1$。有解的条件是 $\varepsilon = (-1, -6)$。这个符号是 $\left(\frac{-1}3\right) = -1$。所以该形式是各向同性的。我们可以直接看到：$-2 \equiv 1 \pmod 3$ 是平方，而 $(\sqrt{-2}, 1, 0)$ 是解。
:::

::: solution exr:lqfm-steinberg
对于 $z^2 = ax^2 - ay^2$，我们取 $(x, y, z) = (1, 1, 0)$。对于 $z^2 = ax^2 + (1 - a)y^2$，我们取 $(1, 1, 1)$。

设 $s = a + b \neq 0$。则 $\frac as + \frac bs = 1$，所以 $1 = \left( \frac as, \frac bs \right)$。模平方 $\frac1s$ 是 $s$。所以 $1 = (as, bs) = (a, b)(s, ab)(s, s) = (a, b)(s, -ab)$，因为 $(s, s) = (s, -1)$。这就是结论。
:::

::: solution exr:lqfm-forms-five
由 @prop:lqfm-finite 可知，有两个类，其判别式分别为 $d = 1$ 和 $d = 2$。它们是 $\langle 1, 1 \rangle$ 和 $\langle 1, 2 \rangle$。

由于 $-1 = 2^2$，第一个形式等价于 $H = xy$。方程 $xy = 0$ 有 $9$ 个解，而对每个 $c \neq 0$，方程 $xy = c$ 有 $4$ 个解。验证：$9 + 4 \cdot 4 = 25$。

第二形式$-2 = 3$不是平方数，因此该形式仅在$(0, 0)$处为$0$。该形式为$x^2 - 3y^2$，是具有$25$个元素的域的$24$非零元素到$\mathbb{F}_5^\times$的范同态，由@prop:lqfm-finite给出。因此每个$c \neq 0$有$6$个解。验证：$1 + 4 \cdot 6 = 25$。
:::

::: solution exr:lqfm-two-squares
数 $a$ 由 $\langle 1, 1 \rangle$ 表示，当且仅当 $\langle a, a \rangle$ 表示 $1$，即 $(a, a) = (a, -1) = 1$。

- $p \equiv 1 \pmod 4$：数 $-1$ 是平方，所以每个 $a \in \mathbb{Q}_p^\times$ 都是两个平方之和。
- $p \equiv 3 \pmod 4$：我们有 $(a, -1) = (-1)^{v_p(a)}$。所以 $a$ 是两个平方之和，当且仅当 $v_p(a)$ 是偶数。
- $p = 2$：对于 $a = 2^mu$，我们有 $(a, -1) = (-1)^{e(u) + m\,o(-1)} = (-1)^{e(u)}$。所以条件是 $u \equiv 1 \pmod 4$。
:::

::: solution exr:lqfm-real
1. 在 $\mathbb{C}$ 上，每个 $b$ 都是平方，所以总有 $(a, b) = 1$。该定理成立，因为每个 $a$ 都是平方。在 $\mathbb{R}$ 上，方程 $z^2 = ax^2 + by^2$ 在 $a > 0$ 或 $b > 0$ 时有解：取 $(1, 0, \sqrt a)$ 或 $(0, 1, \sqrt b)$。如果两者都为负，则无解。所以当且仅当 $a, b < 0$ 时，有 $(a, b) = -1$。这是双乘性的。当 $a < 0$ 时，正数群 $N_a$ 的指数为 $2$。所以该定理对 $\mathbb{R}$ 也成立。
2. 负数对的数量也计入，所以 $\varepsilon = (-1)^{s(s - 1)/2}$。同时 $d = (-1)^s$。当 $s \equiv 0, 1, 2, 3 \pmod 4$ 时，数对 $(d, \varepsilon)$ 依次为 $(1, 1)$、$(-1, 1)$、$(1, -1)$、$(-1, -1)$。所以它模 $4$ 决定 $s$。由于 $0 \leq s \leq n$，三个不变量只有在 $n \leq 3$ 时才完全决定类。当 $n = 4$ 时，值 $s = 0$ 和 $s = 4$ 具有相同的不变量。
:::

::: solution exr:lqfm-infinitely-many
对于 $n = 2$，由 @prop:lqfm-isotropic 得 $Q \cong H$。$xy$ 的零点是 $(1, 0)$ 和 $(0, 1)$ 的倍数。

对于 $n \geq 3$，我们有 $Q \cong H \perp Q'$，其中 $Q'$ 秩为 $n - 2 \geq 1$ 且非退化。所以存在 $w$ 满足 $c = Q'(w) \neq 0$。对于 $t \in K^\times$，向量 $\left( t, -\frac ct, w \right)$ 是零向量。这种向量中，只要 $t$ 不同，就彼此不成倍数，因为它们的最后一部分都是 $w \neq 0$。由于 $K$ 是无限的，所以有无穷多个。
:::

::: solution exr:lqfm-ones-threes
两种形式的秩都是 $2$，且 $d = 1$。哈塞不变量是 $1$ 和 $(3, 3) = (3, -1)$。由 @ex:lqfm-three-minus-one 知，第二个形式在 $p = 2$ 和 $p = 3$ 处为 $-1$，在所有其他 $p$ 处为 $1$。所以当且仅当 $p \neq 2, 3$ 时，两种形式等价。
:::

::: solution exr:lqfm-quaternary-three
取 $Q = \langle 1, 1, 3, 3 \rangle$。设 $\mathbb{Z}_3^4$ 中的向量是原始向量，满足 $x^2 + y^2 + 3(z^2 + w^2) = 0$。则 $x^2 + y^2 \equiv 0 \pmod 3$。因为 $-1$ 不是模 $3$ 的平方，所以 $x$ 和 $y$ 都能被 $3$ 整除。所以 $z^2 + w^2 \equiv 0 \pmod 3$，且 $z$ 和 $w$ 也都能被 $3$ 整除，矛盾。

这里 $d = 9 = 1$。唯一不等于 $1$ 的符号是 $(3, 3) = -1$，所以 $\varepsilon = -1$。但在 $\mathbb{Q}_3$ 上，$(-1, -1) = 1$。所以 $\varepsilon \neq (-1, -1)$，正如定理所知。
:::

::: solution exr:lqfm-cancellation-integers
1. 设 $Q = x^2 + y^2 - z^2$，其双线性形式为 $B$。取 $e = (1, 0, 1)$、$f = (0, 1, -1)$ 和 $g = (1, -1, 1)$。则 $Q(e) = Q(f) = 0$ 且 $Q(g) = 1$。也有 $B(e, f) = 1$ 且 $B(e, g) = B(f, g) = 0$。所以 $Q(xe + yf + zg) = 2xy + z^2$。行向量为 $e, f, g$ 的矩阵的行列式是 $-1$。
2. $2xy$ 在所有整数处的值都是偶数，但 $x^2 - y^2$ 在 $(1, 0)$ 处的值是 $1$。在 $\mathbb{Z}$ 上等价的形式有相同的值。
3. 交换变量，得 $x^2 + y^2 - z^2 \cong (x^2 - y^2) \perp z^2$。所以 $2xy \perp \langle 1 \rangle$ 和 $(x^2 - y^2) \perp \langle 1 \rangle$ 等价，但不能约去 $\langle 1 \rangle$。
:::

::: solution exr:lqfm-gaussian
1. 这个空间的维数是 $2 + 2 = 4$，所以只需证明这四个类线性无关。假设 $s = 5^ai^b\eta^c\pi^d$ 是平方，其指数为 $0$ 或 $1$。平方的赋值是偶数，所以 $d = 0$。平方的范数在 $\mathbb{Q}_2$ 中是平方。$5$、$i$ 和 $\eta$ 的范数分别是 $25$、$1$ 和 $9 + 4 = 13$。因为 $13 \equiv 5 \pmod 8$ 不是平方，所以 $c = 0$。现在设 $(x + yi)^2 = x^2 - y^2 + 2xyi$，其中 $x, y \in \mathbb{Q}_2$。如果此式为 $5$，则 $xy = 0$，于是 $5$ 或 $-5$ 在 $\mathbb{Q}_2$ 中是平方，但这是错的。如果它是 $i$ 或 $5i$，则 $x = \pm y$，且 $2x^2 = \pm1$ 或 $2x^2 = \pm5$。左边的赋值是奇数，右边是单位。所以 $a = b = 0$。
2. $K$ 的剩余域是 $\mathbb{F}_2$，因为 $K/\mathbb{Q}_2$ 是分歧的。域 $\mathbb{Q}_2(\sqrt5)$ 包含 $x^2 + x + 1$ 的一个根 $\zeta$，而 $\mathbb{F}_2$ 中不含该根。因此，$K(\sqrt5) = K(\zeta)$ 是 $K$ 的非分歧二次扩张。根据 @prop:lunr-norm-units，它的范数是具有偶赋值的元素，以及 $(5, b) = (-1)^{v_K(b)}$。其次，$(a, a) = (a, -1) = 1$，因为 $-1 = i^2$ 是一个平方。
3. 如果存在$x, y$使得$ax^2 + by^2 = 1$，则$(a, b) = 1$。由$\pi = 1 - i^3$可得$i \cdot i^2 + \pi \cdot 1^2 = 1$，因此$(i, \pi) = 1$。由$\pi^2 = 2i$可得$i\pi^3 = -2\pi = -2 - 2i$，所以确实$\eta = 1 - i\pi^3$。于是$i\pi \cdot \pi^2 + \eta \cdot 1^2 = 1$且$(i\pi, \eta) = 1$。因此$(i, \eta) = (\pi, \eta)$。现在$i$不是平方，所以存在类$b$满足$(i, b) = -1$。但$(i, 5) = (i, i) = (i, \pi) = 1$。因此$(i, \eta) = -1$，$(\pi, \eta) = -1$也成立。

| 符号 | 带 $5$ | 带 $i$ | 带 $\eta$ | 带 $\pi$ |
| --- | --- | --- | --- | --- |
| 第行$5$ | $1$ | $1$ | $1$ | $-1$ |
| 第行$i$ | $1$ | $1$ | $-1$ | $1$ |
| 第行$\eta$ | $1$ | $-1$ | $1$ | $-1$ |
| 第行$\pi$ | $-1$ | $1$ | $-1$ | $1$ |
:::

::: solution exr:lqfm-nine-variables
将$Q_1$和$Q_2$乘以$t$的某个幂，使所有系数都在$\mathcal{O} = \mathbb{F}_q[[t]]$中。由@prop:lhen-compactness的第2部分，只需对每个$r \geq 1$，寻找一个模$t^r$的本原公共零点。

固定$r$。模$t^r$时，我们可以取次数不超过$r - 1$的多项式作为系数。我们寻找满足$x_i = \sum_{j < m}x_{ij}t^j$和$x_{ij} \in \mathbb{F}_q$的零点。这些是$9m$个未知量。$Q_1(x)$是关于$t$的次数不超过$2(m - 1) + r - 1$的多项式。它的$2m + r - 2$个系数是关于$x_{ij}$的二次型或零。$Q_2$也是如此。所有次数之和不超过$2 \cdot 2 \cdot (2m + r - 2) = 8m + 4r - 8$。若$m > 4r - 8$，则这个和小于$9m$。对这样的$m \geq 1$，该定理给出一个公共零点$x \neq 0$，其坐标是多项式。

我们将$x$除以能整除所有坐标的$t$的最高次幂。结果是一个本原公共零点，是$Q_1$和$Q_2$模$t^r$的公共零点。
:::

::: solution exr:lqfm-class-count
由@cor:lcdv-square-classes，共有$N = 2^{d + 2}$个平方类。@prop:lqfm-existence给出秩$1$的$2^{d + 2}$个类、秩$2$的$2^{d + 3} - 1$个类，以及秩$n \geq 3$的$2^{d + 3}$个类。

由@cor:lqfm-anisotropic，各向异性类的数量是$N + 2(N - 1) + N + 1 = 4N - 1 = 2^{d + 4} - 1$。对$\mathbb{Q}_2$，这是$8 + 14 + 8 + 1 = 31$。
:::

::: solution exr:lqfm-other-convention
新因式是 $(a_i, a_i) = (a_i, -1)$，它们的乘积是 $(-1, a_1 \cdots a_n) = (-1, d)$。

*和。* 我们有$(-1, d(Q \perp Q')) = (-1, d(Q))(-1, d(Q'))$。因此$\tilde\varepsilon(Q \perp Q') = \tilde\varepsilon(Q)\,\tilde\varepsilon(Q')\,(d(Q), d(Q'))$，与之前的规则相同。

*零点。* 对$n = 2$，条件仍是$d = -1$，与之前一样，于是$\tilde\varepsilon = (-1, -1)$。对$n = 3$，条件$\varepsilon = (-1, -d)$变为$\tilde\varepsilon = (-1, -d)(-1, d) = (-1, -1)$。对$n = 4$，条件是$d \neq 1$或$\tilde\varepsilon = (-1, -1)$，因为当$d = 1$时$\tilde\varepsilon = \varepsilon$。
:::

::: solution exr:lqfm-even-clifford
设$Q \cong \langle a, b, c \rangle$，其正交基为$e_1, e_2, e_3$。乘积$abc$是平方，所以将$e_3$乘以一个因子后，可取$abc = 1$。在克利福德代数$e_1^2 = a$中，$e_2^2 = b$，$e_3^2 = c$，不同的$e_i$反交换。偶部分的基为$1, e_1e_2, e_2e_3, e_1e_3$。

令$u = e_1e_2$，$w = e_2e_3$。则$u^2 = -ab$，$w^2 = -bc$。又$uw = e_1e_2^2e_3 = b\,e_1e_3$，且$wu = e_2e_3e_1e_2 = e_3e_1e_2^2 = -b\,e_1e_3$。因此$wu = -uw$。由@lem:csa-quaternion-maps存在同态$\mathsf A_{-ab, -bc} \to \operatorname{Cl}^0(Q)$。左端的代数是单代数，两边维数都是$4$。因此$\operatorname{Cl}^0(Q) \cong \mathsf A_{-ab, -bc}$。

由@eq:lqfm-quaternion-norm，它在纯四元数上的范数是$\langle ab, bc, ab^2c \rangle \cong \langle ab, bc, ac \rangle$。因为$abc = 1$，这在平方意义下是$\langle c, a, b \rangle \cong Q$，总范数为$\langle 1 \rangle \perp Q$。

由@lem:lqfm-quaternion-norm，$\operatorname{Cl}^0(Q) \cong \operatorname{Cl}^0(Q')$当且仅当$\langle 1 \rangle \perp Q \cong \langle 1 \rangle \perp Q'$。由@thm:lqfm-cancellation，这等价于$Q \cong Q'$。
:::

::: solution exr:lqfm-compute-random
`examples/T5/hilbert`中的函数`Invariants`给出该类的信息。用测试文件中的随机数`TestRandomForms`，我们得到下表：

| $d$的值 | $1$ | $3$ | $5$ | $7$ | $2$ | $6$ | $10$ | $14$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 包含$\varepsilon = 1$的形式 | $47$ | $84$ | $31$ | $80$ | $55$ | $63$ | $49$ | $61$ |
| 包含$\varepsilon = -1$的形式 | $79$ | $61$ | $92$ | $52$ | $54$ | $63$ | $70$ | $59$ |

所有$16$个类都出现，$1000$个形式中有$583$个是各向同性的。

*期望份额。* 随机整数具有偶数$2$进赋值的概率为$\frac12 + \frac18 + \dots = \frac23$。四个单位类出现的频率相同。因此，类$1, 3, 5, 7$的每一个概率为$\frac16$，类$2, 6, 10, 14$的每一个概率为$\frac1{12}$。对$8^3$组类求和，得到每类形式的份额。对$1, 3, 5, 7$中的$d$，各向同性类的份额为$\frac1{12}$，各向异性类的份额为$\frac5{108}$。对$2, 6, 10, 14$中的$d$，份额分别为$\frac1{16}$和$\frac{25}{432}$。因此，各向同性形式的份额为$4 \cdot \frac1{12} + 4 \cdot \frac1{16} = \frac7{12}$，即$1000$中约$583$个。
:::

::: solution exr:lqfm-lean-three-squares
```lean
import Mathlib.NumberTheory.Padics.RingHoms

theorem one_add_ne (b c : ℤ_[2]) : 1 + b ^ 2 + c ^ 2 ≠ 0 := by
  intro h
  have h' := congrArg (PadicInt.toZModPow 2) h
  simp only [map_add, map_one, map_pow, map_zero] at h'
  revert h'
  generalize PadicInt.toZModPow 2 b = u
  generalize PadicInt.toZModPow 2 c = v
  revert u v
  decide

theorem all_zero (x y z : ℚ_[2]) (hy : ‖y‖ ≤ ‖x‖) (hz : ‖z‖ ≤ ‖x‖)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) : x = 0 ∧ y = 0 ∧ z = 0 := by
  by_cases hx : x = 0
  · subst hx
    simp only [norm_zero, norm_le_zero_iff] at hy hz
    exact ⟨rfl, hy, hz⟩
  · have h1 : ‖y / x‖ ≤ 1 := by
      rw [norm_div]; exact div_le_one_of_le₀ hy (norm_nonneg x)
    have h2 : ‖z / x‖ ≤ 1 := by
      rw [norm_div]; exact div_le_one_of_le₀ hz (norm_nonneg x)
    have e : 1 + (y / x) ^ 2 + (z / x) ^ 2 = 0 := by
      field_simp
      linear_combination h
    exact absurd (Subtype.ext e) (one_add_ne ⟨y / x, h1⟩ ⟨z / x, h2⟩)

example (x y z : ℚ_[2]) (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) :
    x = 0 ∧ y = 0 ∧ z = 0 := by
  rcases le_total ‖y‖ ‖x‖ with a | a
  · rcases le_total ‖z‖ ‖x‖ with b | b
    · exact all_zero x y z a b h
    · obtain ⟨hz, hx, hy⟩ := all_zero z x y b (a.trans b) (by linear_combination h)
      exact ⟨hx, hy, hz⟩
  · rcases le_total ‖z‖ ‖y‖ with b | b
    · obtain ⟨hy, hx, hz⟩ := all_zero y x z a b (by linear_combination h)
      exact ⟨hx, hy, hz⟩
    · obtain ⟨hz, hx, hy⟩ := all_zero z x y (a.trans b) b (by linear_combination h)
      exact ⟨hx, hy, hz⟩
```
第一个引理检验模$4$的$16$对剩余类。第二个引理除以最大的坐标$x$。其余步骤是选择这个坐标。
:::
