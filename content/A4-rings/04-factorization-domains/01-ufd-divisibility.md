---
title: 整环中的整除性
---

在本章中，$R$始终是整环：一个具有$1 \neq 0$且没有零因子的交换环。@prop:idom-cancellation满足消去律：若$ab = ac$且$a \neq 0$，则$b = c$。我们经常使用它。

## 约数与理想

对于$R$中的$a$和$b$，当且仅当存在$R$中的某个$c$使$a = bc$时，我们说$b$整除$a$，并记作$b \mid a$。这是整数上F1定义的推广，其中$R$取代了$\mathbb{Z}$。每个单位都整除每个元素，因为$a = u(u^{-1}a)$。能整除$1$的元素恰好是单位。

整除是关于主理想的一个陈述。回想一下，$(a) = \{ra : r \in R\}$是$a$的所有倍数组成的集合。

::: proposition prop:ufd-divides-ideal (用理想包含表示整除)
对于$a$和$b$在$R$中，$b \mid a$当且仅当$(a) \subseteq (b)$。
:::

::: proof
如果$a = bc$，那么每个$a$的倍数$ra = (rc)b$都是$b$的倍数，因此$(a) \subseteq (b)$。反之，如果$(a) \subseteq (b)$，则$a \in (b)$，所以$a = cb$对于某个$c$成立。
:::

::: lean prop:ufd-divides-ideal
:::

一个除数对应一个更大的理想。在$\mathbb{Z}$、$2 \mid 6$和$(6) \subseteq (2)$中：6的倍数是2的倍数的一部分。起初看起来包含关系方向错误，因此可读作“$(6)$是较小的集合”。

## 关联元素

::: definition def:ufd-associates (关联元素)
$R$的两个元素$a$和$b$是**相伴元**，记作$a \sim b$，当且仅当$a = ub$对$R$的一个单位$u$成立。
:::

::: lean def:ufd-associates
:::

关系$\sim$是等价关系，因为单位构成一个群。相伴元彼此整除：$a = ub$和$b = u^{-1}a$。

::: proposition prop:ufd-associates-ideal (关联元与理想)
在整环$R$中，对于$a$和$b$，下列条件等价：$a \sim b$；$a \mid b$和$b \mid a$；$(a) = (b)$。
:::

::: proof
我们证明了相伴元彼此整除，且由@prop:ufd-divides-ideal可知第二、第三个条件相同。假设$a = bc$和$b = ad$，则有$a = adc$。若$a = 0$，则有$b = ad = 0$和$a = 1 \cdot b$。若$a \neq 0$，消去得$dc = 1$，因此$c$是单位元，且$a \sim b$成立。
:::

::: lean prop:ufd-associates-ideal
:::

证明使用了消去法。在有零因子的环中，一个理想两个生成元未必是相伴元，但本章不涉及这样的环。

::: example ex:ufd-associates (三个环中的相伴元)
1. 在$\mathbb{Z}$中，单位是$\pm 1$，所以$n$的相伴元是$n$和$-n$。每个非零类恰好有一个正元素。
2. 在$F[x]$中，若域为$F$，则单位是所有非零常数（A2，第五章）。因此，$f$的相伴元是$cf$与$c \neq 0$的乘积。每个非零类恰好包含一个首一元。
3. 在$\mathbb{Z}[i]$中，单位是$1$、$i$、$-1$和$-i$（@prop:idom-units-norm）。因此，$z$有四个关联项$z$、$iz$、$-z$和$-iz$。乘以$i$会使平面旋转四分之一圈，所以这四个关联项围绕$0$形成一个正方形（@fig:ufd-associates）。恰好其中一个位于第$\operatorname{Re} z > 0$象限$\operatorname{Im} z \geq 0$。
:::

::: figure fig:ufd-associates {fig=a4-ufd-associates width=0.75}
$3 + 2i$在$\mathbb{Z}[i]$中的四个相伴元：$3 + 2i$、$i(3 + 2i) = -2 + 3i$、$-3 - 2i$和$2 - 3i$。它们是中心为$0$的正方形的四个顶点。阴影象限中恰好包含每个非零高斯整数的一个相伴元。
:::

在这些环中，我们为每个相伴类选取一个标准形式：正整数、首一多项式、阴影象限中的高斯整数。于是，“因式分解在相伴意义下是唯一的”这句话就变成“分解为标准形式的因式分解，除去前面的单位因子外是唯一的”。

## 最大公约数

::: definition def:ufd-gcd (最大公约数)
设$a$和$b$是$R$中的元素。当$d \mid a$且$d \mid b$，并且$a$和$b$的每个公因数$c$都整除$d$时，$R$中的元素$d$是$a$和$b$的**最大公因数**。
:::

::: lean def:ufd-gcd
:::

这里的“最大”指的是“对整除而言的最大”，而非“数值上最大”。如果$d$和$d'$都是最大公因数，则$d \mid d'$和$d' \mid d$也成立，因此$d \sim d'$由@prop:ufd-associates-ideal得出。所以最大公因数在相伴元的意义下是唯一的，我们用$\gcd(a, b)$表示其中任何一个。在$\mathbb{Z}$中，$\gcd(12, 18)$是$6$或$-6$，F1选择正数那个。

定义并没有说最大公因数一定存在，在某些整环中它确实不存在。

::: example ex:ufd-no-gcd (两个没有最大公因数的元素)
在$\mathbb{Z}[\sqrt{-5}]$中，设$a = 6$，$b = 2(1 + \sqrt{-5})$。由$6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$可知，$2$和$1 + \sqrt{-5}$都整除$a$和$b$。假设$d$是$a$和$b$的最大公因数。我们用范数$N(x + y\sqrt{-5}) = x^2 + 5y^2$，它是乘性的（@prop:idom-norm-multiplicative）。

- $d$整除$6$和$2 + 2\sqrt{-5}$，所以$N(d)$整除$N(6) = 36$和$N(2 + 2\sqrt{-5}) = 24$。因此$N(d)$整除12。
- $2 \mid d$和$(1 + \sqrt{-5}) \mid d$，所以$4 \mid N(d)$和$6 \mid N(d)$。因此12整除$N(d)$。

因此 $N(d) = 12$。但 $x^2 + 5y^2 = 12$在整数范围内无解：$y = 0$得出 $x^2 = 12$，$y = \pm 1$得出 $x^2 = 7$，而 $\lvert y \rvert \geq 2$给出范数至少为20。所以 $6$和 $2 + 2\sqrt{-5}$没有最大公因数。
:::

后续章节将证明，在本章的良环中存在最大公因数，且在主理想整环中，它们满足贝祖恒等式。

::: check chk:ufd-divisibility
1. 列出$2 - i$在$\mathbb{Z}[i]$中的共线点，并找出位于第$\operatorname{Re} z > 0$、$\operatorname{Im} z \geq 0$象限的那个点。
2. 在$\mathbb{Z}[i]$中，$1 + i$能整除$3 + 5i$吗？$2 + i$能整除它吗？
3. 在$\mathbb{Q}[x]$中，哪些元素是$2x^2 - 4$的相伴元？哪一个是最小多项式？
4. 证明在$\mathbb{Z}[i]$中，$(1 + i) = (1 - i)$成立。
:::
