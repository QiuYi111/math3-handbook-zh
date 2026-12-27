---
title: 次数为p的扩张
---

本节中$K = \mathbb{F}_q((t))$，其中$q = p^f$。当$n$与$p$互素时，$\bar K$中次数为$n$的扩张只有有限多个（@thm:lunr-finitely-many）。现在我们考虑次数为$p$的情形，定理对此没有说明。

## 不可分离扩张

::: proposition prop:lpos-inseparable (一个不可分离扩张) {lean="none: the proof is long and is left to a later pass"}
域$K$在$\bar K$中恰有一个不可分离扩张，次数为$p$。它是$K(\sqrt[p]t) = \mathbb{F}_q((\sqrt[p]t))$，由$K$中所有元素的$p$次根构成。
:::

::: proof
设$L/K$不可分离，次数为$p$。$L$中的可分元素构成一个域$L_s$，其次数整除$p$。它不是$L$，所以$L_s = K$。对$y \in L$，某个幂$y^{p^m}$在$K$上可分，所以它在$K$中。若$m$是满足条件的最小数，则$x^{p^m} - y^{p^m}$在$K$上不可约，且$p^m \leq p$。所以对$y \in L$，$y^p \in K$。因此$L \subseteq K^{1/p}$，即$K$中元素的$p$次根构成的域。

$\mathbb{F}_q$的每一个元素都是$p$次幂。因此$(\sum a_it^i)^{1/p} = \sum a_i^{1/p}(\sqrt[p]t)^i$，且$K^{1/p} = \mathbb{F}_q((\sqrt[p]t))$。该域在$K$上的次数为$p$，因为$x^p - t$是艾森斯坦多项式。所以$L = K^{1/p}$。
:::

完美域没有不可分离扩张，而$K$在这方面已尽可能接近完美。新域仍然是$\mathbb{F}_q$上的洛朗级数域。

## 循环扩张

对于$y \in \bar K$，记$\wp(y) = y^p - y$。在特征$p$下，这是加法群的同态，其核为$\mathbb{F}_p$。由@prop:kumm-artin-schreier，$K$的次数为$p$的循环扩张是域$K(y)$，其中$\wp(y) = a$，而$a \in K$不在$\wp(K)$中。满足$b \in K$的元素$y + b$生成同一个域，并属于$a + \wp(b)$。所以我们为$K/\wp(K)$的每个类找一个简单的代表元。

固定元素$c_0 \in \mathbb{F}_q$，满足$\operatorname{Tr}_{\mathbb{F}_q/\mathbb{F}_p}(c_0) = 1$。对于$q = p$，取$c_0 = 1$。$K$中的元素若形如
$$ a = jc_0 + \sum_{m > 0,\ p \nmid m} a_mt^{-m} , \qquad 0 \leq j < p , \quad a_m \in \mathbb{F}_q , $$ {#eq:lpos-reduced}
其中只有有限个$a_m \neq 0$，

::: theorem thm:lpos-artin-schreier (次数为$p$的循环扩张) {lean="none: Mathlib has no Artin-Schreier theory for Laurent series fields"}
设$K = \mathbb{F}_q((t))$。

1. $K/\wp(K)$的每个类中恰有一个简化元素。
2. 对于简化元素$a, b \neq 0$，方程$y^p - y = a$与$y^p - y = b$给出同一个域，当且仅当对某个$i \in \mathbb{F}_p^\times$，有$b = ia$。
3. 设$a \neq 0$是简化的，$L = K(y)$满足$y^p - y = a$。若$a = jc_0$，则$L/K$非分歧。若$a$有一个$m > 0$阶极点，则$L/K$完全分歧，唯一的分歧跳跃为$m$，且
$$ d(L/K) = (p - 1)(m + 1) . $$ {#eq:lpos-different}
:::

::: proof
*第一部分：存在性。* 我们从左到右逐项消去$a = \sum_{i \geq -N} a_it^i$中的项。

- 设$m > 0$和$a_{-pm} \neq 0$。我们选取满足$c^p = a_{-pm}$的$c \in \mathbb{F}_q$。那么$a - \wp(ct^{-m})$中$a_{-pm}t^{-pm}$位置上的项变成$ct^{-m}$。其他项不变。经过有限步后，没有任何极项的阶数能被$p$整除。
- $b = \sum_{i > 0} a_it^i$部分在$\wp(K)$中。对于$z = -\sum_{n \geq 0} b^{p^n}$：它收敛，因为$v_K(b^{p^n}) \geq p^n$，且$\wp(z) = -\sum_{n \geq 1} b^{p^n} + \sum_{n \geq 0} b^{p^n} = b$。
- 设$j$是$a_0$的迹。则$a_0 - jc_0$的迹为$0$。由希尔伯特定理90的加法形式（@thm:kumm-hilbert90），它是某个$z \in \mathbb{F}_q$的$z - z^p$，因此它等于$\wp(-z)$。

*第一部分，唯一性。* 两个约化元素之差形如$b = jc_0 + \sum b_mt^{-m}$，其中$p \nmid m$，$j$是整数。假设$b = \wp(y)$，其中$y \in K$。若$v_K(y) < 0$，则$v_K(b) = p\,v_K(y)$为负且能被$p$整除。但$b$没有这种阶数的极点。因此$v_K(y) \geq 0$，且$b = jc_0$。设$\bar y$为$y$在$\mathbb{F}_q$中的类。则$jc_0 = \bar y^p - \bar y$的迹为$0$。所以$p \mid j$且$b = 0$。

*第二部分。* 由第一部分知，约化元素$a \neq 0$不在$\wp(K)$中，所以由@prop:kumm-artin-schreier，$K(y)$是次数为$p$的循环扩张。若$b = ia$，则$iy$是$x^p - x - b$的一个根。现在设$L = K(y) = K(z)$，$\wp(y) = a$，$\wp(z) = b$。设$\sigma$是满足$\sigma(y) = y + 1$的自同构。则$\sigma(z) = z + i$，$i \in \mathbb{F}_p$，且$i \neq 0$，因为$z \notin K$。所以$z - iy$被$\sigma$固定，位于$K$中，且$b - ia = \wp(z - iy)$。元素$ia$等价于一个约化元素，其极点项为$ia_mt^{-m}$，常数项为$(ij \bmod p)c_0$。在特征$p$下，它就是$ia$本身。由唯一性得$b = ia$。

*第三部分。* 设$a = jc_0$。它的迹不是$0$，所以$x^p - x - a$在$\mathbb{F}_q$中没有根。由@prop:kumm-artin-schreier，它在$\mathbb{F}_q$上不可约。$y$的类是它的一个根，因此剩余次数为$p$，剩余扩张可分。

设$a$有$m > 0$阶极点，并设$e = e(L/K)$。则$v_L(y) < 0$，且$p\,v_L(y) = v_L(a) = -em$。由于$p \nmid m$，得$p \mid e$。所以$e = p$且$v_L(y) = -m$。存在整数$r$和$s$，使$-mr + ps = 1$，且$\Pi = y^rt^s$是一致化元。设$\sigma(y) = y + i$，$i \in \mathbb{F}_p^\times$。则
$$ \frac{\sigma(\Pi)}\Pi = \Bigl( 1 + \frac iy \Bigr)^r = 1 + \frac{ri}y + \cdots , $$ {#eq:lpos-break}
接下来的项都能被$y^{-2}$整除。进一步$p \nmid r$，因为$-mr \equiv 1 \pmod p$。所以$\frac{\sigma(\Pi)}\Pi$在$U_L^{(m)}$中而不在$U_L^{(m + 1)}$中。根据@prop:lrmg-lower的第6部分，每个$\sigma \neq 1$都在$G_m$中而不在$G_{m + 1}$中。因此$m$是唯一的分歧跳跃。希尔伯特公式（@thm:ldif-hilbert）中$m + 1$项$p - 1$，而它等于@eq:lpos-different。
:::

::: example ex:lpos-three-right-sides (三条直角边)
设$K = \mathbb{F}_2((t))$。元素$t^{-1}$和$t^{-3}$都是约化的。因此$y^2 + y = t^{-1}$的分歧跳跃为$1$，指数为$2$；而$y^2 + y = t^{-3}$的分歧跳跃为$3$，指数为$4$。元素$t^{-2}$不是约化的。我们有$\wp(t^{-1}) = t^{-2} + t^{-1}$，所以$t^{-2}$等价于$t^{-1}$。方程$y^2 + y = t^{-2}$给出第一个域，其中$y + t^{-1}$取代了$y$。更长的约化过程见@fig:lpos-reduction。
:::

::: figure fig:lpos-reduction {fig=t5-lpos-reduction width=0.95}
$a = t^{-6} + t^{-4} + t^{-1} + 1$在$\mathbb{F}_2$上的约化。每一步中，一个偶数阶的极点项移到其一半阶数处。两个相等的项相消。结果是$t^{-3} + 1$。因此分歧跳跃为$3$，尽管$a$有$6$阶极点。
:::

::: pitfall pit:lpos-break (极点的阶数不一定是分歧跳跃)
$a$的极点阶数只有当它与$p$互素时才是分歧跳跃。对于$a = t^{-p^2}$，约化元素是$t^{-1}$，分歧跳跃为$1$。在非完美剩余域上，系数$a_{-pm}$可能没有$p$次根。这时约化会提前终止，定理不成立。
:::

::: corollary cor:lpos-infinitely-many (无穷多个扩张) {lean="none: the proof needs the classification of Artin-Schreier extensions, which this library has not stated yet"}
域$K$在$\bar K$中有无穷多个次数为$p$的循环扩张。对每个满足$p \nmid m$的$m \geq 1$，都有一个扩张的分歧跳跃为$m$。
:::

::: proof
元素$t^{-m}$是约化的，不同的$m$给出不同的分歧跳跃。
:::

在$\mathbb{Q}_p$的有限扩张$K$上，这种情况不会发生。设$L/K$是完全分歧、次数为$p$的循环扩张，分歧跳跃为$m$。由希尔伯特公式和@thm:ldif-exponent的界可得
$$ (p - 1)(m + 1) = d(L/K) \leq p - 1 + v_L(p) = p - 1 + pe_K , \qquad \text{so} \qquad m \leq \frac{p\,e_K}{p - 1} . $$ {#eq:lpos-break-bound}
当$K = \mathbb{Q}_p$且$p$为奇数时，只剩下$m = 1$；而当$K = \mathbb{Q}_2$时，分歧跳跃为$1$和$2$。若$e_K$增大，则上界趋于无穷大。在特征$p$下，有$e_K = v_K(p) = \infty$，没有上界。在@fig:lpos-breaks中，两种情形并列。

::: figure fig:lpos-breaks {fig=t5-lpos-breaks width=0.95}
$p = 2$、$3$和$5$时，次数为$p$的完全分歧循环扩张的分歧跳跃。实心方块是在$\mathbb{Q}_p$上的分歧跳跃，空心圆是在$\mathbb{F}_p((t))$上的分歧跳跃。这些圆无限延伸，并略去$p$的倍数。$\mathbb{Q}_2$的分歧跳跃$2$是$p$的倍数。
:::

同样的方程在整体域$F = \mathbb{F}_q(t)$上也表现出新的行为。$F$由$y^p - y = t$生成的扩张在每个$P$处都不分歧，因为模$P$时，多项式$x^p - x - t$的导数为$-1$，且没有重根。在$\infty$处，元素$t = (1/t)^{-1}$是约化的，分歧跳跃为$1$。因此，一个素位就足以产生分歧扩张；借助$y^p - y = t^m$和$p \nmid m$，有无限多个次数为$p$的扩张，它们只在$\infty$处分歧。对与数域类比时的情形，@thm:ldif-finite排除了这种可能。

::: check chk:lpos-artin-schreier
1. 将$t^{-9} + t^{-3} + 2$在$\mathbb{F}_3((t))$上化为约化形式。它的分歧跳跃和不同指数是多少？
2. $\mathbb{F}_3((t))$有多少个次数为$3$、分歧跳跃不超过$m \leq 2$的循环扩张？未分歧的那个也算在内。
3. $\mathbb{F}_p((t))$由$y^p - y = t^{-1} + t$生成的扩张是否等于由$y^p - y = t^{-1}$生成的扩张？
:::
