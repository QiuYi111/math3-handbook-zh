---
title: 分式环
---

域$\mathbb{Q}$对每一个非零整数进行取倒数。我们也可以仅对部分整数取倒数。由整数$a$和$k \geq 0$构成的分数$a/2^k$形成一个环：两个这样的分数相加或相乘，结果仍然是一个这样的分数。由整数$b$为奇数的分数$a/b$也构成一个环。这些环位于$\mathbb{Z}$与$\mathbb{Q}$之间。本节是对此构造的初步了解，A7将为所有交换环发展这一构造。

## 乘法集

一组分母必须对乘积封闭，因为$\frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st}$。

::: definition def:idom-multiplicative-set (乘法集)
设$R$是交换环。$R$的一个**乘法集**是$R$的子集$S$，满足$1 \in S$，且对所有$s$、$t$∈$S$，有$st \in S$。
:::

::: lean def:idom-multiplicative-set
:::

::: example ex:idom-multiplicative-sets (乘法集)
1. 元素$f$的幂$1, f, f^2, \dots$。当$f = 2$时，在$\mathbb{Z}$中，这些就是数$2^k$。
2. 集合$R \setminus \{0\}$，当$R$是整环时。这正是整环的定义。
3. 素理想$P$的补集$R \setminus P$。因为$P \neq R$，它包含$1$。如果$s, t \notin P$，那么$st \notin P$，这是由素理想的定义。
4. 对于一个素数$p$，不能被$p$整除的整数。这是前一个例子中的情况$P = p\mathbb{Z}$。
5. $R^{\times}$的单位群。
:::

## 环 S⁻¹R

其余部分中，$R$是一个定义域，$S$是一个乘法集，且满足$0 \notin S$。我们将$S$中的分母纳入域$\operatorname{Frac} R$中。

::: definition def:idom-ring-of-fractions (分式环)
设$R$是整环，$S$是$R$的一个乘法集，且$0 \notin S$。$R$在分母取自$S$时的**分式环**是以下集合
$$ S^{-1}R = \Big\{ \frac{a}{s} : a \in R, \ s \in S \Big\} \subseteq \operatorname{Frac} R . $$
:::

::: lean def:idom-ring-of-fractions
:::

::: proposition prop:idom-ring-of-fractions (分式环仍是一个环)
集合$S^{-1}R$是$\operatorname{Frac} R$的一个子环，包含$R$，且$S$中的每一个元素都是$S^{-1}R$的单位。
:::

::: proof
它包含$1 = 1/1$，并且对$R$中每个$a$，都包含$a = a/1$。对$a/s$和$b/t$在$S^{-1}R$中，
$$ \frac{a}{s} - \frac{b}{t} = \frac{at - bs}{st}, \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} , $$
且$st \in S$。所以由@prop:rng-subring-test，$S^{-1}R$是子环。对$S$中的$s$，$1/s$在$S^{-1}R$中，且$s \cdot (1/s) = 1$。
:::

::: lean prop:idom-ring-of-fractions
:::

分式环是整域，因为它是域的子环。它的分式域仍是$\operatorname{Frac} R$，因为对满足$b \neq 0$的每个$a/b$，都是$a$与$b$在$S^{-1}R$中的商。

::: example ex:idom-rings-of-fractions (分式环)
1. 取$S = \{1, 2, 4, \dots\}$，可得$\mathbb{Z}$中分母为$a/2^k$的分数构成的环$\mathbb{Z}[\tfrac12]$。它的单位是满足$k \in \mathbb{Z}$的数$\pm 2^k$。
2. 取$S = \mathbb{Z} \setminus p\mathbb{Z}$，可得由$a/b$组成且满足$p \nmid b$的分数环$\mathbb{Z}_{(p)}$。当$p = 3$时，它包含$\tfrac12$和$\tfrac57$，但不包含$\tfrac13$。
3. $S = R \setminus \{0\}$给出$S^{-1}R = \operatorname{Frac} R$。
4. $S = R^{\times}$给出$S^{-1}R = R$，因为$a/u = au^{-1}$已包含于$R$中。
5. 对于素理想$P$的$R$，$S = R \setminus P$给出环$R_P$，即$R$在$P$处的局部化。因此$\mathbb{Z}_{(p)}$是$\mathbb{Z}$在$p\mathbb{Z}$处的局部化。
:::

@fig:idom-tower展示了$\mathbb{Z}$与$\mathbb{Q}$之间的$\mathbb{Z}_{(3)}$，旁边是两个整域及其分式域。@fig:idom-localization展示了$\mathbb{Z}_{(3)}$中小分母的分数。

::: figure fig:idom-tower {fig=a4-idom-tower width=0.9}
左：在$\mathbb{Z} \subset \mathbb{Z}_{(3)} \subset \mathbb{Q}$中。中：在$\mathbb{Z}[i] \subset \mathbb{Q}(i)$中。右：在$F[x] \subset F(x)$中。每个盒子里的元素，其下方的环都不包含。阴影盒子是域。
:::

::: figure fig:idom-localization {fig=a4-idom-localization width=0.9}
分数$a/b$在$[0, 2]$中化为最简形式，分母为$b = 1, \dots, 9$的行是$b$。填点位于$\mathbb{Z}_{(3)}$。空点位于行$b = 3, 6, 9$中，不在此处。
:::

## 环 Z_(p)

环$\mathbb{Z}_{(p)}$是$\mathbb{Q}$之后最简单的分数环。它的理想容易列出。$\mathbb{Z}_{(p)}$中每个非零元素都可表示为$a/b$，且处于最简形式，其中$p \nmid b$。我们可以将$a = p^k a'$写成$k \geq 0$与$p \nmid a'$的形式，然后
$$ \frac{a}{b} = p^k \cdot \frac{a'}{b} . $$ {#eq:idom-zp-form}
第二个因子是一个$\mathbb{Z}_{(p)}$单位，其逆元为$b/a'$。

::: proposition prop:idom-local (整数环 Z_p 有一个极大理想。)
设$p$是素数。$\mathbb{Z}_{(p)}$的单位是$a/b$中满足$p \nmid a$的最简分数。非单位组成的集合$M = p\mathbb{Z}_{(p)}$是一个理想，而且是$\mathbb{Z}_{(p)}$唯一的极大理想。
:::

::: proof
若$p \nmid a$，则$b/a$在$\mathbb{Z}_{(p)}$中，并且是$a/b$的逆。若$p \mid a$且$(a/b)(c/e) = 1$满足$p \nmid e$，则$ac = be$，于是$p$整除$be$，由欧几里得引理得$p \mid b$或$p \mid e$。这与前面的条件矛盾。所以非单位要么是$0$，要么是@eq:idom-zp-form中满足$k \geq 1$的元素，它们组成集合$M = p\mathbb{Z}_{(p)}$。这个集合是主理想。理想$I \neq \mathbb{Z}_{(p)}$不含单位，所以$I \subseteq M$。因此$M$是极大理想，且凡不等于整个环的理想都包含于$M$。所以$M$是唯一的极大理想。
:::

::: lean prop:idom-local
:::

具有恰好一个极大理想的交换环称为局部环。局部化$R_P$总是局部环，其极大理想为$P R_P$，如A7所示。@exr:idom-zp-ideals表明$\mathbb{Z}_{(p)}$的理想构成一条链。
$$ \mathbb{Z}_{(p)} \supset p\mathbb{Z}_{(p)} \supset p^2\mathbb{Z}_{(p)} \supset \dots \supset (0) . $$
在$\mathbb{Z}$中，每个素数都给出一个极大理想。在$\mathbb{Z}_{(p)}$中，其他素数都变成了单位，只剩下$p$。局部化保留一个素数，其余的都抹去。A7 正是利用这一点，逐个素数地研究一个环。

::: check chk:idom-localization
1. 下面这些集合中，哪些$\mathbb{Z}$的乘法集？$\{1, 3, 9, 27, \dots\}$、$\{1\} \cup 2\mathbb{Z}$、奇整数、$\{1, 2, 3\}$。
2. $\tfrac{10}{21}$是否在$\mathbb{Z}_{(3)}$中？在$\mathbb{Z}_{(5)}$中呢？它是否是这两个环中的单位元？
3. 把$\tfrac{18}{5}$写成$\mathbb{Z}_{(3)}$中@eq:idom-zp-form的形式$p^k u$。
:::
