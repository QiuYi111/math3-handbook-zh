---
title: 主理想整环
---

第一章证明了$\mathbb{Z}$的每个理想都是主理想（@thm:rng-ideals-of-z）。证明方法是取一个绝对值最小的非零元素，然后把其他元素都除以它。同样的证明在每个欧几里得整环中都成立。

::: definition def:ufd-pid (主理想整环)
**主理想整环**（PID）是每个理想都是主理想的整环：每个理想$I$都可写成$(d)$，其中$d$是$R$中的某个元素。
:::

::: lean def:ufd-pid
:::

::: theorem thm:ufd-euclidean-pid (欧几里得整环是主理想整环)
每个欧几里得整环都是主理想整环。
:::

::: proof
设$I$是欧几里得整环$R$的理想。若$I = \{0\}$，则$I = (0)$。否则，在$I$中选取$d \neq 0$，使$\delta$最小。于是$(d) \subseteq I$。对$I$中的$a$作除法：$a = qd + r$，其中$r = 0$或$\delta(r) < \delta(d)$。此时$r = a - qd$属于$I$，所以若是$\delta(r) < \delta(d)$，就会与$d$的选取矛盾。因此$r = 0$，即$a \in (d)$。所以$I = (d)$。
:::

::: lean thm:ufd-euclidean-pid
:::

所以$\mathbb{Z}$、$F[x]$和$\mathbb{Z}[i]$都是主理想整环。每个理想都由其中任一个“最小”的非零元素生成：最小的正整数、次数最低的多项式、范数最小的高斯整数。

::: example ex:ufd-not-pid (三个不是主理想整环的整环)
1. 在$\mathbb{Z}[x]$中，理想$(2, x)$不是主理想（@exr:rquo-2x-not-principal）。
2. 在域$F$上的环$F[x, y]$中，理想$(x, y)$不是主理想。若它有生成元，则该生成元会整除$x$和$y$，因此它必为非零常数，于是该理想包含$1$。但$(x, y)$中每个元素的常数项都是$0$。
3. 在$\mathbb{Z}[\sqrt{-5}]$中，理想$P = (2, 1 + \sqrt{-5})$不是主理想。若$P = (d)$，则$d$整除$2$和$1 + \sqrt{-5}$，所以$N(d)$整除4和6，且$N(d)$为1或2。没有元素的范数为2，因此$d = \pm 1$和$P$是整个环。但映射$a + b\sqrt{-5} \mapsto \overline{a + b}$是映射到$\mathbb{F}_2$的环同态，将$2$和$1 + \sqrt{-5}$分别映射到$\bar 0$和$1$至$\bar 1$。所以$1 \notin P$。
:::

第3部分的映射是同态，因为$\sqrt{-5}$映射到$\bar 1$，且$(\sqrt{-5})^2 = -5$映射到$\bar 1 = \bar 1^2$。@sec:ufd-failure回到理想$P$。

## 主理想整环中的最大公因数和贝祖等式

在PID中，最大公因数来源于一个理想，无需任何算法。

::: proposition prop:ufd-pid-bezout (主理想整环中的最大公因数)
设$R$为主理想整环，$a$和$b$是$R$中的元素。设$d$是理想$(a, b) = \{sa + tb : s, t \in R\}$的生成元。那么$d$是$a$和$b$的最大公因数，且对某些$s$和$t$∈$R$，有$d = sa + tb$。
:::

::: proof
因为$d \in (a, b)$，所以对某些$s$和$t$，有$d = sa + tb$。因为$a \in (d)$和$b \in (d)$，$d$整除$a$和$b$。如果$c$整除$a$和$b$，那么$c$整除$sa + tb = d$。
:::

::: lean prop:ufd-pid-bezout
:::

所以「$\gcd(a, b) = 1$」表示$(a, b) = R$：某个组合$sa + tb$等于$1$。这样的$a$和$b$称为互质，如F1中那样。

## 主理想整环中的不可约元素

在主理想整环中，不可约元素的表现类似于$\mathbb{Z}$中的素数。

::: proposition prop:ufd-pid-irreducible-maximal (主理想整环中的不可约元素)
设$R$为主理想整环，$p$是$R$中的不可约元素。则$(p)$是极大理想。因此$(p)$是素理想，$p$是素元，且$R/(p)$是域。
:::

::: proof
由于$p$不是单位，$(p) \neq R$。设$J$是满足$(p) \subseteq J \subseteq R$的理想。则对某个$d$，有$J = (d)$，且$p \in (d)$，所以$p = dc$。由于$p$不可约，$d$或$c$是单位。若$d$是单位，则$J = R$。若$c$是单位，则$d = c^{-1}p$，且$J = (p)$。所以$(p)$是极大理想。由@prop:rquo-maximal-is-prime，它是素理想，因此由@prop:ufd-prime-ideal，$p$是素元，并由@thm:rquo-prime-maximal，$R/(p)$是域。
:::

::: lean prop:ufd-pid-irreducible-maximal
:::

所以在主理想整环中，对元素而言，“不可约”和“素”意思相同；由不可约元$p$生成的理想$(p)$是极大理想。@exr:ufd-pid-prime-maximal表明主理想整环的每个非零素理想都具有这种形式。对于多项式环，由此得到以下结论。

::: corollary cor:ufd-polynomial-field (F[x] 的理想)
设$F$为域。则$F[x]$是主理想整环。它的非零素理想是形如$(f)$的理想，其中$f$不可约；它们都是极大理想，并且每个恰有一个首一生成元。
:::

::: proof
$F[x]$是欧几里得环，所以由@thm:ufd-euclidean-pid可知它是主理想整环。非零理想$(f)$是素理想，当且仅当$f$是素元（@prop:ufd-prime-ideal）；而由@prop:ufd-prime-irreducible和@prop:ufd-pid-irreducible-maximal，这又当且仅当$f$不可约。于是$(f)$是极大理想。$(f)$的生成元是满足$c \neq 0$的相伴元$cf$，其中恰有一个是首一的。
:::

::: lean cor:ufd-polynomial-field
:::

这与@prop:rquo-irreducible-maximal一致；该结论指出，$F[x]/(f)$是域当且仅当$f$不可约。

## 没有欧几里得函数的主理想整环

并非每个主理想整环都是欧几里得整环。标准的例子是环
$$ \mathbb{Z}\Bigl[\tfrac{1 + \sqrt{-19}}{2}\Bigr] = \Bigl\{ a + b \, \tfrac{1 + \sqrt{-19}}{2} : a, b \in \mathbb{Z} \Bigr\} . $$
莫茨金在1949年证明它根本没有欧几里得函数@motzkin1949。要证明它的每个理想都是主理想，需要一个比带余除法更弱的判别准则。坎波利给出了这两个事实的简短证明@campoli1988，而@exr:ufd-motzkin沿用了莫茨金的论证。我们陈述这一结论，但不使用它。

::: check chk:ufd-pid
1. 求$\mathbb{Z}$中理想$(4, 6)$的一个生成元，以及$\mathbb{Q}[x]$中理想$(x^2 - 1, x^2 - 3x + 2)$的一个生成元。
2. 求$\mathbb{Z}[i]$中理想$(5, 3 + i)$的一个生成元。
3. $\mathbb{Z}[i]/(3)$是域吗？$\mathbb{Z}[i]/(5)$是域吗？
4. 证明每个域都是主理想整环。域中哪些元素是不可约元？
:::
