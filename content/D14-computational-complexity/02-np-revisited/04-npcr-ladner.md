---
title: Ladner定理
---

设$\mathrm{P} \neq \mathrm{NP}$。属于$\mathrm{NP}$、既不属于$\mathrm{P}$也不是NP完全的集合，称为**NP 中间集**。R. E. Ladner在1975年证明了这样的集合存在[@ladner1975]。

填充可以改变一个集合的难度。如果每个含$n$个字母的公式后面都写$2^n$个1，就有足够的时间尝试所有赋值，填充后的集合属于$\mathrm{P}$。如果只写$n^5$个1，填充后的集合仍是NP完全的。我们希望找到一个介于两者之间的填充量，使集合两者都不是。有一个函数一边构造集合，一边观察集合，从而找到这个填充量。

::: theorem thm:npcr-ladner (兰兰) {lean="none: not in Mathlib"}
若$\mathrm{P} \neq \mathrm{NP}$，则存在一个NP中间集。
:::

这是**Ladner定理**。为证明它，我们给每个公式$\varphi$填充$n = |\varphi| \geq 1$个字母，即补上$n^{H(n)}$个1：
$$ S = \{ \varphi \, 0 \, 1^{n^{H(n)}} : \varphi \in \mathrm{SAT}, \ |\varphi| = n \} . $$ {#eq:npcr-ladner-set}
$H(n)$保持不变，而填充是多项式可计算的。当$H$增大时，它超过每个多项式。函数$H$监视$P_1, P_2, \dots$中的机器@prop:tihi-clocked-list，这些机器恰好判定$\mathrm{P}$中的集合。每当下一台机器在$S$上出错时，它就增加$1$。

## 函数H

想象一个永不终止的过程$\Pi$。它分阶段运行$i = 1, 2, 3, \dots$。在第$i$阶段，它按长度顺序遍历所有词$w$，并比较两个答案：$P_i$是否接受$w$，以及$w \in S$是否成立。如果两个答案不同，第$i$阶段结束，第$i + 1$阶段开始。对于第二个答案，$\Pi$找到$w$中最后一个$0$，取它前面的词$\varphi$，按下面的定义计算$H(|\varphi|)$，数出其中1的个数，并尝试$\varphi$的所有赋值。关于$H$的较早值的提问记为$\Pi$的一步。我们定义
$$ H(n) = \text{the stage in which } \Pi \text{ is after } n \text{ steps.} $$ {#eq:npcr-ladner-h}

这不是循环定义，尽管$\Pi$计算$S$，而$S$又用$H$来定义。因为$\Pi$必须先写下$w$。在前$n$步内，它只能写出满足$|w| \leq n$的词$w$，因此只会询问$k < n$的$H(k)$。于是各值$H(0), H(1), H(2), \dots$被逐个定义出来。

::: lemma lem:npcr-ladner-h (H的性质) {lean="none: not in Mathlib"}
1. $H$是不减的，且$H(0) = 1$。
2. 有一台机器能在关于$n$的多项式时间内，从$1^n$计算出$H(n)$。
3. $S \in \mathrm{NP}$.
4. $H$有界，当且仅当$S \in \mathrm{P}$。
:::

::: proof
1. $\Pi$的阶段号永不下降。

2. 按此顺序计算$H(0), H(1), \dots, H(n)$，并把它们存入表格。对于$H(k)$，执行$\Pi$的$k$步。当$\Pi$需要$H$的较早值时，就从表格中取出该值。因此，这$k$步的模拟时间是关于$k$和表格大小的多项式。对$k \leq n$的求和是关于$n$的多项式。

3. 给定$w$，找出最后一个$0$，它前面的词$\varphi$，以及它后面1的个数$e$。计算$h = H(|\varphi|)$，将$e$与$|\varphi|^h$比较；一旦结果超过$e$，乘法就停止。然后猜想$\varphi$的一种赋值并验证它。所有这些所需的时间关于$|w|$是多项式的。

4. 如果$H$有界，那么$\Pi$会永远停留在某个阶段$i$。所以$P_i$和$S$在所有词上一致，且$S \in \mathrm{P}$。反之，设$S \in \mathrm{P}$。那么有某台$P_i$判定$S$。所以，如果$\Pi$到达第$i$阶段，该阶段就永不结束，且对所有$n$都有$H(n) \leq i$。
:::

::: proof (属于@thm:npcr-ladner的)
设$\mathrm{P} \neq \mathrm{NP}$。已知$S \in \mathrm{NP}$，我们排除两种情况。

*情形1：$S \in \mathrm{P}$。* 那么$H$有界且不减。所以存在$h$和$n_0$，使得对一切$n \geq n_0$都有$H(n) = h$。把$\varphi$映射到$\varphi \, 0 \, 1^{|\varphi|^h}$的函数可在多项式时间内计算。当$|\varphi| \geq n_0$时，其值属于$S$当且仅当$\varphi \in \mathrm{SAT}$；而长度更短的公式只有有限多个，可存入表格。所以$\mathrm{SAT} \in \mathrm{P}$，矛盾。

*情形2：$S$是NP完全的。* 那么$S \notin \mathrm{P}$，因为$\mathrm{P} \neq \mathrm{NP}$。由引理，$H$无界，又因为它是非减的，所以它趋于无穷。存在从$\mathrm{SAT}$到$S$的多项式时间归约$f$，所以对某个$k \geq 1$以及所有满足$n = |\varphi|$的$\varphi$，都有$|f(\varphi)| \leq n^k + k$。

我们用$f$把公式变短。给定$\varphi$，计算$f(\varphi)$，检查它是否形如$\psi \, 0 \, 1^{m^{H(m)}}$，其中$m = |\psi| \geq 1$。若不是，则$\varphi \notin \mathrm{SAT}$。若是，则$\varphi \in \mathrm{SAT}$当且仅当$\psi \in \mathrm{SAT}$。$\psi$有多长？取$m_0 \geq 2$，使得对所有$m \geq m_0$都有$H(m) \geq 2k$。若$m \geq m_0$，则$m^{2k} \leq m^{H(m)} < |f(\varphi)| \leq n^k + k$。由此对一切$n \geq n_1$得到$m < n$，其中$n_1 \geq m_0$是常数，因为当$n$很大时$n^{2k} < n^k + k$不成立。若$m < m_0$，则$m < n$也成立。

所以对满足$|\varphi| \geq n_1$的公式，公式$\psi$比$\varphi$短。重复这一步，直到长度小于$n_1$，然后查一张有限表。在长度不超过$n$的公式上最多进行$n$轮。因此$\mathrm{SAT} \in \mathrm{P}$，矛盾。
:::

如果$\mathrm{P} = \mathrm{NP}$，集合$S$仍然存在，但它属于$\mathrm{P}$，且$H$停在某个值上。该证明可相对化，因为它只是运行机器并尝试赋值，或是在$\mathrm{SAT}$的位置上尝试机器的路径。

::: example ex:npcr-ladner (小模型中H的首次跳跃)
跳跃的真实位置太大，无法计算。因此我们取一个模型，用回文串代替$\mathrm{SAT}$。机器$P_i$接受满足以下条件的词$v \, 0 \, 1^{|v|}$：$v$是回文串且$1 \leq |v| < i$，不接受别的词。我们让$\Pi$用$2^l$步来比较长度为$l$的词的答案。

*阶段1。* $P_1$不接受任何词。$S$的第一个词是$001$，因为$0$是回文串且$1^{H(1)} = 1$。长度不超过两个字母的词共需$1 + 4 + 16 = 21$步，而$000$和$001$各需$8$步。所以第$1$阶段在$37$步后结束，且$H(37) = 2$。

*阶段$i$。* 只要$i < 37$，$P_i$的第一个错误就在$0^i \, 0 \, 1^i$上。它前面是所有更短的词，以及长度为$2i + 1$的$2^i - 1$个词。所以该阶段需要
$$ \sum_{l=0}^{2i} 2^l \cdot 2^l + 2^i \cdot 2^{2i+1} = \frac{4^{2i+1} - 1}3 + 2^{3i+1} $$ {#eq:npcr-ladner-cost}
步。对$i = 1, 2, 3, 4$，这些步数分别是$37$、$469$、$6485$和$95\,573$。所以$H$在$n = 37$、$506$、$6991$和$102\,564$处跳跃，如同@fig:npcr-ladner-steps所示。
:::

::: figure fig:npcr-ladner-steps {fig=d14-npcr-ladner-steps width=0.85}
@ex:npcr-ladner模型中的函数$H$。$n$轴是对数刻度。
:::

这一构造还有更多结论：在两个可判定集$A \le_p B$与$B \not\le_p A$之间，若$A$非空且不是所有词的集合，则存在第三个集合（@exr:npcr-density）。还存在彼此不可归约的中间集（@exr:npcr-incomparable）。U. Schöning在1982年[@schoening1982]发现了这些构造背后的普遍定理，参见@exr:npcr-uniform-diagonal。

::: check chk:npcr-ladner
1. 哪些公式属于$S$，且后面恰好跟着$25$个1，若$H(5) = 2$且$H(25) = 3$？
2. 在情况2中，为什么$f(\varphi)$能在多项式时间内算出以及$H(m) \geq 1$这些还不够？
3. 让$P_1$凭运气判定$S$。那么$H$是什么？
:::
