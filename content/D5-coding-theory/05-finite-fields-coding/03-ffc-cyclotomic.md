---
title: 分圆陪集与 x^n - 1 的因式
---

在第六章中，一个在旋转下封闭的码属于$x^n - 1$除以$\mathbb{F}_q$的因式。因此我们需要不可约因式及其根。

本节设$n \ge 1$且$\gcd(n, q) = 1$。否则根会不互异：若$q$是$p$的幂，且$n = p n'$，则$x^n - 1 = (x^{n'} - 1)^p$。@exr:ffc-repeated-roots讨论这种情况。

## 陪集

::: definition def:ffc-cyclotomic-coset (分圆陪集)
设$\gcd(n, q) = 1$。模$n$下，含$s$的$q$的**分圆陪集**是集合
$$ K_s = \{ s, qs, q^2 s, \dots \} \subseteq \mathbb{Z}/n\mathbb{Z} . $$
:::

::: lean def:ffc-cyclotomic-coset
:::

许多书写作$C_s$，但本卷中$C$表示一个码。乘以$q$是$\mathbb{Z}/n\mathbb{Z}$上的一个置换，这些陪集就是该置换的循环。因此它们构成了$\mathbb{Z}/n\mathbb{Z}$的一个划分。它们不是某个子群的陪集。

::: algorithm alg:ffc-cosets (分圆陪集)
1. 输入：$q$ 和 $n$，满足 $\gcd(n, q) = 1$
2. 对于$s = 0, \dots, n - 1$，若$s$未标注：
3. | $i \leftarrow s$, $K \leftarrow$ 空列表
4. | 当$i$未被标记时：标记$i$，将$i$追加到$K$，$i \leftarrow q i \bmod n$
5. | 输出 $K$
:::

::: lean alg:ffc-cosets
:::

::: example ex:ffc-cosets (2 模 15 和 23 的陪集)
模15时，2有五个分圆陪集；模23时，2有三个分圆陪集：$\{0\}$、$K_1$和$K_5$（@fig:ffc-cosets）。
:::

::: figure fig:ffc-cosets {fig=d5-ffc-cosets width=1}
模 15（左）和模 23（右）的余数在圆上显示。每条闭合路径都表示乘以 2 的过程，因此构成一个循环余类。
:::

## $x^n - 1$的根

$q$对$n$的阶是满足$q^m \equiv 1 \pmod n$的最小$m \ge 1$。对于$n = 1$，它是1。

::: proposition prop:ffc-xn-splits (多项式分解的地方) {lean="none: needs an element of order n in the extension field and the subfields of a finite field for the order of q modulo n; the proof is long"}
设$\gcd(n, q) = 1$，并设$m$是$q$模$n$的阶。对$k \ge 1$，$x^n - 1$在$\mathbb{F}_{q^k}$上能分解成一次因式，当且仅当$m$整除$k$。此时，$\mathbb{F}_{q^k}$中有一个阶为$n$的元素$\alpha$，并且
$$ x^n - 1 = \prod_{i=0}^{n-1} (x - \alpha^i) . $$ {#eq:ffc-xn-linear}
:::

::: proof
$m$整除$k$，当且仅当$n$整除$q^k - 1$。此时设$g$是$\mathbb{F}_{q^k}^\times$的一个生成元。那么$\alpha = g^{(q^k - 1)/n}$的阶为$n$。$\alpha$的$n$个幂是$x^n - 1$的互异根，因此由@thm:pring-roots可得该乘积。

反过来，设$x^n - 1$在$\mathbb{F}_{q^k}$上完全分解。它的导数$n x^{n-1}$的根只有0；当$n = 1$时它没有根，因为域中$n \ne 0$。所以$x^n - 1$的根都是单根（@thm:sepn-multiple-root），共有$n$个。这些根构成$\mathbb{F}_{q^k}^\times$的一个子群，因此$n$整除$q^k - 1$。
:::

## 每个陪集对应一个因子

在$\mathbb{F}_{q^m}$中固定一个阶为$n$的元素$\alpha$，设$M_s$是$\alpha^s$在$\mathbb{F}_q$上的极小多项式。

::: proposition prop:ffc-coset-degree (度数是陪集的大小。) {lean="none: needs the minimal polynomials of the powers of an element of order n and their conjugates under the Frobenius map; the proof is long"}
$M_s$的根是$\alpha^i$，其中$i \in K_s$，每个只出现一次。所以$\deg M_s = |K_s|$。这个数就是$q$模$n/\gcd(n, s)$的阶，并且它整除$m$。
:::

::: proof
$\alpha^s$在$\mathbb{F}_q$上的共轭元是$\alpha^{s}, \alpha^{qs}, \alpha^{q^2 s}, \dots$。由于$\alpha$的阶为$n$，其中两个共轭元相等，当且仅当它们的指数模$n$同余。因此第一个结论成立，即@eq:ffc-minpoly。$K_s$的大小就是使$s(q^d - 1) \equiv 0 \pmod n$成立的最小$d \ge 1$。这个同余式说明$n/\gcd(n, s)$整除$q^d - 1$。它对于$d = m$成立，因此最小的$d$整除$m$。
:::

::: theorem thm:ffc-xn-factor (x^n - 1 的因式分解) {lean="none: rests on prop:ffc-coset-degree"}
设$S$包含$q$模$n$的每个分圆陪集中的一个元素。则
$$ x^n - 1 = \prod_{s \in S} M_s , $$
且$M_s$是$\mathbb{F}_q$上的互异的首一不可约多项式。因此不可约因式的个数等于余类的个数。
:::

::: proof
这些陪集构成了指数集合$0, \dots, n - 1$的一个划分。按陪集将@eq:ffc-xn-linear的一次因式分组。由@prop:ffc-coset-degree可知，一个陪集$K_s$中各因式的乘积为$M_s$。极小多项式不可约，而不同陪集得到的多项式没有公共根。
:::

A5将分圆多项式$\Phi_n$模素数$q$分解为$\varphi(n)/e$个次数为$e$的因子，其次数为$q$模$n$的阶（@thm:cycl-mod-q）。这里的定理还给出了每个因子的根，而编码需要这些根。

::: example ex:ffc-xn (三个因式分解)
1. 模7时，2的分圆陪集是$\{0\}$、$\{1, 2, 4\}$和$\{3, 6, 5\}$。若$\alpha^3 = \alpha + 1$在$\mathbb{F}_8$中，则$M_1 = x^3 + x + 1$和$M_3 = x^3 + x^2 + 1$。所以在$\mathbb{F}_2$上，$x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$。
2. 2 模 23 的阶是 11。在$\mathbb{F}_2$上，$x^{23} - 1$是 $x + 1$、$x^{11} + x^9 + x^7 + x^6 + x^5 + x + 1$和$x^{11} + x^{10} + x^6 + x^5 + x^4 + x^2 + 1$的乘积。
3. 模11时，3的分圆陪集是$\{0\}$、$\{1, 3, 9, 5, 4\}$和$\{2, 6, 7, 10, 8\}$。在$\mathbb{F}_3$上，$x^{11} - 1$是$x - 1$、$x^5 + x^4 - x^3 + x^2 - 1$和$x^5 - x^3 + x^2 - x - 1$的乘积。
:::

长度为23和11的是两个戈拉伊码。第六章从次数为11和5的因式出发构建这些码。

::: check chk:ffc-cyclotomic
1. 求$x^5 - 1$在$\mathbb{F}_2$、$\mathbb{F}_4$和$\mathbb{F}_{11}$上的不可约因式的次数。
2. 对于哪些与$q$互素的$n$，$q$模$n$的所有分圆陪集的大小都是 1？
:::
