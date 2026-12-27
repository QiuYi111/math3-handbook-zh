---
title: 多项式的互反律
---

由@prop:lpos-quadratic，$P$在$F(\sqrt g)$中的行为取决于一个问题：$g$模$P$是否为平方？对于固定的$g$和许多$P$，这看起来像许多各自独立的计算。互反律把它变成一次模$g$的计算。本节中$q$为奇数。

## 符号

::: definition def:lpos-symbol (多项式的二次符号)
设$a \in A$，并设$P$首一且不可约。若$P \mid a$，我们设$\left(\frac aP\right) = 0$；否则，若$a$模$P$是平方，则设为$1$，若不是，则设为$-1$。对于首一多项式$b = P_1 \cdots P_r$，设其首一不可约因式（可以相同），我们定义
$$ \left(\frac ab\right) = \prod_{i = 1}^r \left(\frac a{P_i}\right) , \qquad \left(\frac a1\right) = 1 . $$ {#eq:lpos-jacobi}
:::

::: lean def:lpos-symbol
:::

群$(A/P)^\times$是阶为$\lvert P \rvert - 1$的循环群。因此有欧拉判别法
$$ \left(\frac aP\right) \equiv a^{(\lvert P \rvert - 1)/2} \pmod P , $$ {#eq:lpos-euler}
并且这个符号对$a$是乘性的。由定义，它对$b$也是乘性的，且只依赖于$a$模$b$的类。对于$c \in \mathbb{F}_q^\times$，若$c$是$\mathbb{F}_q$中的平方，则设$\chi(c) = 1$，否则设$\chi(c) = -1$。

$-1$的补充律涉及常数。取$d = \deg P$，我们有$\frac{q^d - 1}2 = \frac{q - 1}2(1 + q + \dots + q^{d - 1})$和$c^q = c$。所以
$$ \left(\frac cb\right) = \chi(c)^{\deg b} \qquad (c \in \mathbb{F}_q^\times) , $$ {#eq:lpos-constant}
先是对$b = P$，然后对所有首一$b$。常数模任何偶次$P$都是平方。$2$没有补充律的类比。

## 互反律

::: theorem thm:lpos-reciprocity (多项式的互反律) {lean="none: Mathlib has quadratic reciprocity only for the integers"}
设$q$为奇数，$P$和$Q$是$\mathbb{F}_q[t]$中不同的首一不可约多项式。则
$$ \left(\frac PQ\right)\left(\frac QP\right) = (-1)^{\frac{q - 1}2\deg P\deg Q} . $$ {#eq:lpos-reciprocity}
:::

::: proof
计划是把符号写成结式$\operatorname{Res}(P, Q)$的幂。交换结式的两个变元时，结式只改变符号。

设$d = \deg P$，$\beta$是$P$在$\mathbb{F}_q$的一个代数闭包中的根。则$A/(P) \cong \mathbb{F}_q(\beta)$，且$Q$的类映射到$Q(\beta)$。$P$的根是$\beta, \beta^q, \dots, \beta^{q^{d - 1}}$，且$Q(\beta)^{q^i} = Q(\beta^{q^i})$，因为$Q$的系数在$\mathbb{F}_q$中。所以在这个域中，由欧拉判别法得
$$ \left(\frac QP\right) = Q(\beta)^{\frac{q^d - 1}2} = \Bigl( \prod_{i = 0}^{d - 1} Q(\beta^{q^i}) \Bigr)^{\frac{q - 1}2} = \operatorname{Res}(P, Q)^{\frac{q - 1}2} . $$ {#eq:lpos-resultant}
最后一步是对首一$P$用@def:splf-resultant。同样地，$\left(\frac PQ\right) = \operatorname{Res}(Q, P)^{\frac{q - 1}2}$。结式的乘积公式表明
$$ \operatorname{Res}(P, Q) = \prod_{P(\beta) = 0}\ \prod_{Q(\gamma) = 0} (\beta - \gamma) = (-1)^{\deg P\deg Q}\operatorname{Res}(Q, P) . $$
所以两个符号相差因子$(-1)^{\frac{q - 1}2\deg P\deg Q}$。这在$\mathbb{F}_q$中成立，而那里$1 \neq -1$。
:::

我们称其为**多项式互反律**。在$\mathbb{Z}$中，符号为$(-1)^{\frac{p - 1}2 \cdot \frac{\ell - 1}2}$（@thm:rcp-reciprocity）。数$\frac{p - 1}2$被$\frac{q - 1}2\deg P$取代，模$2$它等于$\frac{\lvert P \rvert - 1}2$。所以两个律形式相同，但$\mathbb{Z}$的证明没有一个如此简短。

::: corollary cor:lpos-jacobi (一般首一多项式的互反律) {lean="none: the proof needs the reciprocity law for polynomials, which this library has not stated yet"}
设$a, b \in A$首一且没有公因式。则$\left(\frac ab\right)\left(\frac ba\right) = (-1)^{\frac{q - 1}2\deg a\deg b}$。
:::

::: proof
两边对$a$和对$b$都是乘性的，因为次数是相加的。对于不可约的$a$和$b$，这正是定理。
:::

::: example ex:lpos-symbols (手动算两个符号)
设$q = 3$，所以$\frac{q - 1}2 = 1$且$\chi(-1) = -1$。

1. 模 $t + 1$得 $t \equiv -1$，因此 $\left(\frac t{t + 1}\right) = \chi(-1) = -1$。模 $t$得 $t + 1 \equiv 1$，因此 $\left(\frac{t + 1}t\right) = 1$。乘积为 $-1 = (-1)^{1 \cdot 1 \cdot 1}$。
2. 我们像计算最大公因式一样计算$\left(\frac{t^2 + 1}{t^3 - t + 1}\right)$。次数$2$和$3$决定符号$+$。模$t^2 + 1$，多项式$t^3 - t + 1$等于$t + 1$。次数$2$和$1$也决定符号$+$，且$t^2 + 1$在$t = -1$处的值为$2 = -1$。所以
$$ \left(\frac{t^2 + 1}{t^3 - t + 1}\right) = \left(\frac{t^3 - t + 1}{t^2 + 1}\right) = \left(\frac{t + 1}{t^2 + 1}\right) = \left(\frac{t^2 + 1}{t + 1}\right) = \chi(-1) = -1 . $$
这与@ex:lpos-two-cubics一致，其中$t^2 + 1$是惰性的。
:::

@fig:lpos-reciprocity列出了$\mathbb{F}_3$上所有低次数数对的符号。

::: figure fig:lpos-reciprocity {fig=t5-lpos-reciprocity width=0.8}
$\left(\frac PQ\right)$ 表示$\mathbb{F}_3$上次数为$1$和$2$的首一不可约多项式的符号。$P$表示行，$Q$表示列。除了次数为$1$和$1$的区块外，该表是对称的。在该区块的对角线上，符号会改变。
:::

::: pitfall pit:lpos-jacobi (符号 1 并不代表一个平方。)
至于$\mathbb{Z}$中的雅可比符号，若$b$可约，则$\left(\frac ab\right) = 1$并不意味着$a$是模$b$的平方。取$q = 3$，$a = -1$，$b = t(t + 1)$。该符号为$(-1)(-1) = 1$。但$-1$不是模$t$的平方。
:::

::: check chk:lpos-reciprocity
1. 设$q \equiv 1 \pmod 4$。此时定理怎么说？
2. 在$\mathbb{F}_5$上计算$\left(\frac{t^2 + t + 1}{t}\right)$和$\left(\frac t{t^2 + t + 1}\right)$。$t^2 + t + 1$ 是否不可约？
3. 对于$\mathbb{F}_3$上的哪些$P$，$t$是模$P$的平方？用$P(0)$和$\deg P$回答。
:::
