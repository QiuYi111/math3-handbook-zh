---
title: Artin-Rees 引理
---

设$N \subseteq M$。$N$从$M$继承的拓扑由子模$N \cap I^nM$给出。这是$N$的$I$-进拓扑吗？总有$I^nN \subseteq N \cap I^nM$，所以我们寻求另一方向、带指标平移的包含关系。证明把所有$I$的幂放入同一个环中。

## Rees 代数

::: definition def:acmp-rees-algebra (Rees 代数)
理想$I$的 **Rees 代数**是子环
$$ A[It] = \Big\{ \sum_{n} a_n t^n : a_n \in I^n \Big\} = A \oplus It \oplus I^2t^2 \oplus \cdots $$
，位于多项式环$A[t]$中。
:::

::: lean def:acmp-rees-algebra
:::

它对乘积封闭，因为$I^m I^n \subseteq I^{m+n}$。变量$t$记录$I$的幂（@fig:acmp-rees）。$\mathbb{Z}[(2)t]$中的元素$6t$属于次数$1$，而$6 = 6t^0$是另一个元素，属于次数$0$。元素$t$不在$\mathbb{Z}[(2)t]$中，因为$1 \notin (2)$。

::: figure fig:acmp-rees {fig=a7-acmp-rees width=0.7}
兰兰用$\mathbb{Z}$中关于$I = (2)$的里斯代数，按分次成分排成一列$I^nt^n$。第$n$行标出$I^n$中从$-8$到$8$的整数里各项的系数。乘以$2t$，就把每一行推到下一行。
:::

::: proposition prop:acmp-rees-noetherian (里斯代数是诺特环)
如果$A$是诺特环，且$I$是$A$的理想，则$A[It]$是诺特环。
:::

::: proof
设 $I = (a_1, \dots, a_s)$。$I^n$的每个元素都是$a\, a_{i_1} \cdots a_{i_n}$这类项的和，其中$a \in A$。因此，$A[It]$作为$A$-代数由$a_1t, \dots, a_st$生成，且满足$x_i \mapsto a_it$的映射$A[x_1, \dots, x_s] \to A[It]$是满射。由 A4，@cor:noeth-polynomials，环$A[x_1, \dots, x_s]$及其商环都是诺特环。
:::

::: lean prop:acmp-rees-noetherian
:::

对于$M$的$I$-滤过$(M_n)$，设$M^* = \bigoplus_{n \ge 0} M_nt^n$为有限和$\sum m_nt^n$组成的群，其中$m_n \in M_n$。赋值$(at^i)(mt^n) = (am)\,t^{i+n}$，并由$I^iM_n \subseteq M_{i+n}$保证其良定义，它成为$A[It]$上的一个模。

::: lemma lem:acmp-stable-finite (稳定是指有限生成。)
设$A$是诺特环，$M$是有限生成的$A$-模，$(M_n)$是$M$的一个$I$-滤过。则$(M_n)$稳定，当且仅当$M^*$是有限生成的$A[It]$-模。
:::

::: proof
由命题 A4@prop:noeth-fg-module，每个$M_n$都是有限生成的$A$-模。若对所有$n \ge c$都有$IM_n = M_{n+1}$，则$M_{n+c}t^{n+c} = (I^nt^n)(M_ct^c)$。所以$M_0, M_1t, \dots, M_ct^c$的有限生成集共同生成$M^*$。

反过来，设$M^*$是有限生成的。生成元的齐次部分也构成一个有限生成集，因此存在$c$，使得$M_0, \dots, M_ct^c$生成$M^*$。对$n \ge c$，比较次数为$n + 1$的项：
$$ M_{n+1} = \sum_{j=0}^{c} I^{n+1-j}M_j = I \sum_{j=0}^{c} I^{n-j}M_j \subseteq IM_n . $$
所以 $M_{n+1} = IM_n$。
:::

::: lean lem:acmp-stable-finite
:::

## 引理

::: theorem thm:acmp-artin-rees (Artin-Rees 引理)
设$A$为诺特环，$I$为理想，$M$为有限生成的$A$-模，$N \subseteq M$为子模。则$N$的滤过$(N \cap I^nM)$是一个稳定的$I$-滤过。因此存在$c \ge 0$，使得
$$ N \cap I^nM = I^{n-c}(N \cap I^cM) \qquad \text{for all } n \ge c , $$ {#eq:acmp-artin-rees}
特别地
$$ I^nN \subseteq N \cap I^nM \subseteq I^{n-c}N \qquad \text{for all } n \ge c . $$ {#eq:acmp-sandwich}
:::

::: proof
滤过$(I^nM)$是稳定的，所以由@lem:acmp-stable-finite，$M^* = \bigoplus I^nM\,t^n$是有限生成的$A[It]$-模。设$N^* = \bigoplus (N \cap I^nM)\,t^n$。因为$I^i(N \cap I^nM) \subseteq N \cap I^{i+n}M$，它在$A[It]$下封闭。因此它是$M^*$的子模。由@prop:acmp-rees-noetherian，环$A[It]$是诺特环，所以$N^*$是有限生成的（A4，@prop:noeth-fg-module）。由@lem:acmp-stable-finite和$N \cap I^cM \subseteq N$，有限生成模$N$的滤过$(N \cap I^nM)$是稳定的。这说明@eq:acmp-artin-rees成立，由此得到@eq:acmp-sandwich。
:::

::: lean thm:acmp-artin-rees
:::

这个命题就是**Artin-Rees 引理**。由@eq:acmp-sandwich，$N$从$M$继承的拓扑就是$N$上的$I$-进拓扑。我们把@eq:acmp-artin-rees中最小的$c$称为移位。

::: example ex:acmp-artin-rees (主理想的理想平移)
设$M = A = \mathbb{Z}$，$I = (2)$，$N = (12)$。则对$n \le 2$，有$N \cap I^n = (12)$；对$n \ge 2$，有$N \cap I^n = (3 \cdot 2^n) = I^{n-2}N$。移位是$c = 2$，即$2$在$12$中的指数（@fig:acmp-artin-rees）。现在设$A = k[x_1, \dots, x_m]$，$I = (x_1, \dots, x_m)$，$N = (f)$，其中$f \neq 0$的最低次项次数为$d$。乘积$gf$的最低次项是两个因子的最低次项之积，因为$A$是整环。因此，对$n \ge d$，$gf \in I^n$当且仅当$g \in I^{n-d}$，并且$N \cap I^n = I^{n-d}N$。移位就是$f$在原点处的阶。
:::

::: figure fig:acmp-artin-rees {fig=a7-acmp-artin-rees width=0.8}
$N = (12)$在$\mathbb{Z}$中关于$I = (2)$的两个滤过。左列显示诱导滤过$N \cap I^n$，右列显示滤过$I^nN$。从$n = 2$起，左列每一项都等于右列中高两格的项。
:::

两个假设都是必需的。取$M = \mathbb{Q}$作为$\mathbb{Z}$上的模，$I = (2)$，$N = \mathbb{Z}$。于是$I^nM = \mathbb{Q}$，所以对所有$n$都有$N \cap I^nM = \mathbb{Z}$，而这个滤过不稳定。这里$M$不是有限生成的。@ex:acmp-roots-of-x中出现了一个不是诺特环的环。

::: check chk:acmp-artin-rees
1. 求$N = (40)$在$\mathbb{Z}$中的移位$c$，分别取$I = (2)$和$I = (5)$。
2. 在$A = k[x, y]$中设$N = (y^2 - x^3)$，并设$I = (x, y)$。把$N \cap I^5$写成$I$的幂乘以$N$。
3. $k[x][t]$中哪些元素属于$I = (x)$的里斯代数？把它写成多项式环。
:::
