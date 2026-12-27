---
title: 分式域
---

配套书籍用整数构造了有理数。有理数是整数对$(a, b)$的等价类，其中满足$b \neq 0$；两个数对$(a, b)$和$(c, d)$表示同一个有理数，当$ad = bc$（@def:rat-pair）。该构造只用了交换环的规则和消去律。因此它适用于每一个整环，并给出一个包含该整环的域。

## 数对之间的关系

设$R$为整环，令$R^{*} = R \setminus \{0\}$。在满足$b \neq 0$的数对$(a, b)$的集合$R \times R^{*}$上，令
$$ (a, b) \sim (c, d) \quad \text{when} \quad ad = bc . $$

::: proposition prop:idom-pairs-relation (这个关系是一个等价关系)
关系$\sim$是$R \times R^{*}$上的等价关系。
:::

::: proof
它是自反的，因为$ab = ba$；也是对称的，因为$ad = bc$推出$cb = da$。对于传递性，设$ad = bc$和$cf = de$。将第一个等式乘以$f$，并利用第二个：$adf = bcf = bde$。所以$d(af - be) = 0$。由于$d \neq 0$，且$R$是整环，因此$af = be$，且$(a, b) \sim (e, f)$。
:::

::: lean prop:idom-pairs-relation
:::

这是配套书籍的证明，一字不差。它超出环的规则的唯一一步是消去$d$。没有这一步，关系就不具有传递性。在$\mathbb{Z}/6$中，允许第二个分量非零的所有数对。于是$(1, 1) \sim (3, 3)$，因为$1 \cdot 3 = 1 \cdot 3$，且$(3, 3) \sim (3, 1)$，因为$3 \cdot 1 = 3 \cdot 3 = 3$。但$(1, 1) \not\sim (3, 1)$，因为$1 \cdot 1 \neq 1 \cdot 3$。@fig:idom-pairs展示了两种情况下的数对。

::: figure fig:idom-pairs {fig=a4-idom-pairs width=0.95}
左图：满足$b \neq 0$的整数对$(a, b)$，横向为$b$，纵向为$a$。类$\tfrac12$是由直线$0$上标记的点$(1, 2)$、$(2, 4)$、$(3, 6)$及其相反数构成的集合。右图：$\mathbb{Z}/6$中满足$b \neq 0$的数对$(a, b)$。阴影格子中是与$(3, 3)$相关的数对。其中$(1, 1)$和$(3, 1)$被圈出：它们彼此不相关。
:::

我们用$\frac{a}{b}$或$a/b$表示$(a, b)$的等价类。所以$a/b = c/d$当且仅当$ad = bc$。特别地，对每个$c \neq 0$都有$a/b = ac/bc$。

## 运算

在这些类上，我们定义通常的和与积：
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:idom-frac-ops}
这里$bd \neq 0$，因为$R$是整环，所以右边是$R \times R^{*}$中数对的类。这是我们需要整环的第二个地方。

这些运算定义良好：结果不依赖于所选的数对。设$a/b = a'/b'$，于是$ab' = a'b$。对于乘积，$ac \cdot b'd = a'c \cdot bd$，因为两边都等于$ab'cd$。对于和，
$$ (ad + bc)b'd = ab'd^2 + bb'cd = a'bd^2 + bb'cd = (a'd + b'c)bd . $$
$(a, b)$和$(a', b')$的结果一致。同样的论证也适用于第二组。

::: definition def:idom-field-of-fractions (分式域)
设$R$为整环。$R$的**分式域**是集合$\operatorname{Frac} R$，由类$a/b$构成，其中$a, b \in R$且$b \neq 0$，其运算为@eq:idom-frac-ops。
:::

::: lean def:idom-field-of-fractions
:::

::: theorem thm:idom-fraction-field (分数域是一个域)
设$R$是整环。

1. $\operatorname{Frac} R$是一个域，具有零$0/1$和单位$1/1$。
2. 映射$\iota : R \to \operatorname{Frac} R$、$\iota(a) = a/1$是单射环同态。
3. $\operatorname{Frac} R$的每个元素都由某个$a$和$R$中满足$b \neq 0$的【b】表示为$\iota(a)\iota(b)^{-1}$。
:::

::: proof
1. 交换环的规则对这些类成立，因为每条规则都是关于$a, b, c, d, e, f$的表达式之间的恒等式。例如，分配律两边都化为$(acf + ade)/(bdf)$，用到的是消去因子$b$的$a/b = ac/bc$。这些验证与@prop:rat-pair-field-ops相同，只是用$R$代替了$\mathbb{Z}$。其次，$1/1 \neq 0/1$，因为$1 \cdot 1 \neq 0 \cdot 1$。设$a/b \neq 0/1$。则$a \neq 0$，所以$b/a$是一个类，且$(a/b)(b/a) = ab/ba = 1/1$。因此$\operatorname{Frac} R$是域。
2. 由@eq:idom-frac-ops、$a/1 + c/1 = (a + c)/1$和$(a/1)(c/1) = ac/1$，以及$\iota(1) = 1/1$。若$a/1 = 0/1$，则$a \cdot 1 = 0 \cdot 1$，因此$a = 0$。所以$\iota$的核是$0$。
3. $a/b = (a/1)(1/b)$，并且$1/b$是$b/1$的逆元。
:::

::: lean thm:idom-fraction-field
:::

与有理数一样，我们把$a$等同于$a/1$。于是$R$是$\operatorname{Frac} R$的子环，而$a/b = ab^{-1}$是这个域中的商。

## 例子

::: example ex:idom-fraction-fields (分式域)
1. $\operatorname{Frac} \mathbb{Z} = \mathbb{Q}$。这就是配套书籍中的构造。
2. 若$F$是域，则$\operatorname{Frac} F = F$。确实，每个类$a/b$等于$(ab^{-1})/1$，因为$a \cdot 1 = b \cdot ab^{-1}$。
3. 对域$F$，$\operatorname{Frac} F[x]$是多项式商$f/g$构成的域$F(x)$，其中从$g \neq 0$。当$F = \mathbb{R}$时，这些就是中学里的有理函数，看作形式商。A2 见过$\mathbb{Q}(x)$和$\mathbb{F}_p(x)$。
4. $\operatorname{Frac} \mathbb{Z}[x] = \mathbb{Q}(x)$也成立，因为$f/g = (mf)/(mg)$，而公分母$m$可以消去系数中的全部分数。
:::

对二次整数环，其分式域有具体的形式。设$x$和$y \neq 0$属于$\mathbb{Z}[\sqrt d]$。则$x/y = x\bar y/N(y)$，如@sec:idom-quadratic所示，且$N(y)$是非零整数。因此每个商都具有形式$r + s\sqrt d$，其中$r$和$s$是有理数。

::: example ex:idom-gaussian-fractions (域 Q(i))
设$\mathbb{Q}(i)$为满足$r, s \in \mathbb{Q}$的复数$r + si$的集合。它是$\mathbb{C}$的一个子域：它对乘积封闭，且$(r + si)^{-1} = (r - si)/(r^2 + s^2)$。任意两个高斯整数的商都属于它。例如，
$$ \frac{1 + 2i}{3 - i} = \frac{(1 + 2i)(3 + i)}{(3 - i)(3 + i)} = \frac{1 + 7i}{10} = \frac{1}{10} + \frac{7}{10}i . $$
反过来，对$r$和$s$的一个公分母$m$，有$r + si = (a + bi)/m$。所以$\mathbb{Q}(i)$是由商$x/y$组成的集合，其中$x$、$y$在$\mathbb{Z}[i]$中，而$\operatorname{Frac} \mathbb{Z}[i]$是$\mathbb{Q}(i)$的一个副本。@sec:idom-universal精确地说明了这一点，@exr:idom-frac-gaussian证明了它。同样，$\operatorname{Frac} \mathbb{Z}[\sqrt 2]$是实数域$\mathbb{Q}(\sqrt 2)$的一个副本，其中的实数形如$r + s\sqrt 2$，$r$和$s$均为有理数。
:::

@fig:idom-tower在@sec:idom-localization中画出了三对这样的环：$\mathbb{Z}$在$\mathbb{Q}$中、$\mathbb{Z}[i]$在$\mathbb{Q}(i)$中以及$F[x]$在$F(x)$中。

::: pitfall pit:idom-frac-needs-domain (只有整环才有分式域。)
含有零因子的环不能是域的一部分，因为域的子环是整环。因此，对于$\mathbb{Z}/6$这一构造必定失败，且在两个地方失败：关系不具备传递性，且两个分母的乘积$bd$可能为$0$。@sec:idom-localization仅保留部分分母，从而避免了这两个问题。
:::

::: check chk:idom-fractions
1. 在$\operatorname{Frac} \mathbb{Z}$中，$(2, 6)$、$(-1, -3)$、$(5, 15)$和$(3, 1)$中哪些与$(1, 3)$等价？
2. 在$\mathbb{Q}(x)$中，计算$\dfrac{1}{x} + \dfrac{1}{x + 1}$和$\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2}$。
3. 写出$\dfrac{2 + i}{1 + i}$和$\dfrac{1}{1 + \sqrt 2}$的形式$r + si$和$r + s\sqrt 2$。
:::
