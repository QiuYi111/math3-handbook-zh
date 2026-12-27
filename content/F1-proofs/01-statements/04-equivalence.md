---
title: 逻辑等价
---

比较关于某一天的两句话：“不是又冷又下雨”和“不冷，或者不下雨”。用$p$表示“天冷”，用$q$表示“下雨”，它们分别是$\neg(p \wedge q)$和$\neg p \vee \neg q$。下面并排给出它们的真值表：

| $p$ | $q$ | $p \wedge q$ | $\neg(p \wedge q)$ | $\neg p$ | $\neg q$ | $\neg p \vee \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| T | T | T | F | F | F | F |
| T | F | F | T | F | T | T |
| F | T | F | T | T | F | T |
| F | F | F | T | T | T | T |

第四列和最后一列在每一行都相同。所以无论$p$和$q$说的是什么，也无论它们的真值是什么，这两个公式的真值都相同。它们是同一个命题的两种写法。

::: definition def:logical-equivalence (逻辑等价)
两个公式$A$和$B$，如果在含有它们所有字母的真值表的每一行中真值都相同，就称为**逻辑等价**。这时我们写作$A \equiv B$。
:::

符号$\equiv$不是连接词。$A \Leftrightarrow B$是一个公式，它在某些行中为真，可能在其他行中为假；$A \equiv B$是对这两个公式的断言，它说明$A \Leftrightarrow B$在每一行中都为真。逻辑等价是代数恒等式（如$(a + b)^2 = a^2 + 2ab + b^2$）在逻辑中的对应形式，该恒等式对所有数$a$和$b$成立。

::: proposition prop:de-morgan-logic (德摩根定律)
设$p$和$q$为命题。则
$$ \neg(p \wedge q) \equiv \neg p \vee \neg q \qquad\text{and}\qquad \neg(p \vee q) \equiv \neg p \wedge \neg q . $$
:::

::: proof
本节开头的表格证明了第一定律。对于第二定律：

| $p$ | $q$ | $p \vee q$ | $\neg(p \vee q)$ | $\neg p$ | $\neg q$ | $\neg p \wedge \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| T | T | T | F | F | F | F |
| T | F | T | F | F | T | F |
| F | T | T | F | T | F | F |
| F | F | F | T | T | T | T |

第四列和最后一列在每一行都相同。
:::

::: lean prop:de-morgan-logic
:::

用文字说明：否定“且”时，要否定两部分，并把“且”改成“或”；否定“或”时，要否定两部分，并把“或”改成“且”。“$x \ge 1$ 且 $x \le 2$”的否定是“$x < 1$ 或 $x > 2$”。“这个数是偶数或质数”的否定是“这个数是奇数且不是质数”。

## 逻辑定律

德摩根定律是一小组等价关系中的两条。我们经常使用这组等价关系。每一条都可以用同样的方法，通过表格来检验。

::: proposition prop:stmt-laws (逻辑定律)
设$p$、$q$和$r$为命题。

1. 双重否定：$\neg\neg p \equiv p$
2. 交换律：$p \wedge q \equiv q \wedge p$和$p \vee q \equiv q \vee p$。
3. 结合律：$(p \wedge q) \wedge r \equiv p \wedge (q \wedge r)$和$(p \vee q) \vee r \equiv p \vee (q \vee r)$。
4. 分配律：$p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)$和$p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$。
5. 幂等律：$p \wedge p \equiv p$和$p \vee p \equiv p$。
:::

::: proof
1. 当$p$为真时，$\neg p$为假，$\neg\neg p$为真。当$p$为假时，$\neg p$为真，$\neg\neg p$为假。在两行中，$\neg\neg p$的值等于$p$。
2. $\wedge$和$\vee$的定义以相同方式处理其两个部分：“两者都为真”和“至少一个为真”并不依赖于顺序。
3. 第一条定律的每一边都恰好当$p$、$q$、$r$三者都为真时为真。第二条定律的每一边都恰好当三者都为假时为假。
5. 当两个部分都为真时，$p \wedge p$为真，也就是当$p$为真时。当至少有一个部分为真时，$p \vee p$为真，也就是当$p$为真时。

对于分配律（第4部分），第一条定律有下面的表格，三个字母共有八行：

| $p$ | $q$ | $r$ | $q \vee r$ | $p \wedge (q \vee r)$ | $p \wedge q$ | $p \wedge r$ | $(p \wedge q) \vee (p \wedge r)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T | T | T | T | T | T | T | T |
| T | T | F | T | T | T | F | T |
| T | F | T | T | T | F | T | T |
| T | F | F | F | F | F | F | F |
| F | T | T | T | F | F | F | F |
| F | T | F | T | F | F | F | F |
| F | F | T | T | F | F | F | F |
| F | F | F | F | F | F | F | F |

第五列和最后一列一致。第二条定律也有一个同样大小的表格，练习@exr:stmt-second-distributive要求你写出这个表格。
:::

分配律看起来像数的一条定律$a(b + c) = ab + ac$，其中$\wedge$相当于乘法，$\vee$相当于加法。但逻辑中有两条分配律，而数只有一条：对大多数数来说，$a + bc = (a + b)(a + c)$是假命题。

两条规则让我们可以在更大的公式中使用定律。这两条规则成立，因为每个定律在所有行中都成立，无论其字母的真值如何。

::: remark rem:stmt-substitution (在公式中使用一个定律)
1. 在逻辑等价中，我们可以把任意一个字母替换成任意公式；替换时，该字母出现的每个位置都要换成同一个公式。例如，在德摩根第一定律中，用$\neg r$代替$q$，得到$\neg(p \wedge \neg r) \equiv \neg p \vee \neg\neg r$。
2. 若$A \equiv B$，且$A$是更大公式的一部分，则可将该部分替换为$B$，新公式与原公式等价。例如，$\neg\neg r \equiv r$，所以$\neg p \vee \neg\neg r \equiv \neg p \vee r$。
3. 若$A \equiv B$和$B \equiv C$，则$A \equiv C$。因此我们可以写出一条链$A \equiv B \equiv C \equiv \dots$，并读出第一个和最后一个公式。
:::

## 其他形式的蕴涵

蕴含有两种不带箭头的形式。第三章的许多证明都用到了这两种形式。

::: proposition prop:implication-as-or (把蕴含写成“或”)
设$p$和$q$为命题。则$p \Rightarrow q \equiv \neg p \vee q$。
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $\neg p$ | $\neg p \vee q$ |
| --- | --- | --- | --- | --- |
| T | T | T | F | T |
| T | F | F | F | F |
| F | T | T | T | T |
| F | F | T | T | T |

第三列与最后一列在每一行中都相同。
:::

该命题说明了@sec:if-then所表达的承诺：“不下雨，或者我带伞”。由它以及逻辑法则，我们得到蕴含命题的否定。我们将步骤以链条形式写出，并在每一步的右侧注明理由。第一步使用了@prop:implication-as-or。

::: example ex:stmt-negate-implication (蕴含式的否定)
$$ \begin{aligned} \neg(p \Rightarrow q) &\equiv \neg(\neg p \vee q) && \text{implication as an or} \\ &\equiv \neg\neg p \wedge \neg q && \text{De Morgan's law} \\ &\equiv p \wedge \neg q && \text{double negation.} \end{aligned} $$
“如果下雨，我就带伞”的否定是“下雨且我不带伞”，这是@fig:stmt-promise-cases中破坏承诺的一种情况。蕴含命题的否定不是蕴含命题。
:::

现在交换$p \Rightarrow q$的两个部分，并且两部分都取否定。结果就是蕴涵$p \Rightarrow q$的**逆否命题**$\neg q \Rightarrow \neg p$。“如果下雨，我就带伞”的逆否命题是“如果我没带伞，就没有下雨”。它换一种说法表达了同样的意思：只要伞留在家里，就说明当时没有下雨，因为下雨却不带伞是不可能的。

::: proposition prop:contrapositive (一个蕴含及其逆否命题)
设$p$和$q$为命题。则$p \Rightarrow q \equiv \neg q \Rightarrow \neg p$。
:::

::: proof
我们通过一系列法则来证明，其中@fig:stmt-equivalence-chain画出。这里“蕴含作为或”指的是@prop:implication-as-or：
$$ \begin{aligned} p \Rightarrow q &\equiv \neg p \vee q && \text{implication as an or} \\ &\equiv q \vee \neg p && \text{commutative law} \\ &\equiv \neg\neg q \vee \neg p && \text{double negation} \\ &\equiv \neg q \Rightarrow \neg p && \text{implication as an or.} \end{aligned} $$
最后一步是从右到左使用@prop:implication-as-or，其中$\neg q$代替$p$，$\neg p$代替$q$（@rem:stmt-substitution）。
:::

::: figure fig:stmt-equivalence-chain {fig=f1-equivalence-chain width=1}
@prop:contrapositive的证明为一条链条。每条箭头代表一条法则，每个公式与前一个公式等价，因此第一个公式与最后一个公式等价。
:::

一个由一系列法则构成的证明无需表格，它说明了两个公式为何一致。一个表格检查每一行，无需任何推理。两者都是完整的证明。对于包含许多字母的公式，链式证明更简洁：含有五个字母的表格需要32行。

::: proposition prop:stmt-iff-two-implications (一个充要条件可以看作两个蕴含关系。)
设$p$和$q$为命题。则$p \Leftrightarrow q \equiv (p \Rightarrow q) \wedge (q \Rightarrow p)$。
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $q \Rightarrow p$ | $(p \Rightarrow q) \wedge (q \Rightarrow p)$ | $p \Leftrightarrow q$ |
| --- | --- | --- | --- | --- | --- |
| T | T | T | T | T | T |
| T | F | F | T | F | F |
| F | T | T | F | F | F |
| F | F | T | T | T | T |

最后两列在每一行都相同。
:::

这是第三章证明“$p$当且仅当$q$”的一种方法：我们先证明$p \Rightarrow q$，然后证明$q \Rightarrow p$。

::: pitfall pit:stmt-four-implications
一个蕴含式$p \Rightarrow q$有三个相关命题：逆命题$q \Rightarrow p$、逆否命题$\neg q \Rightarrow \neg p$和否命题$\neg p \Rightarrow \neg q$。只有逆否命题与蕴含式等价。否命题是逆命题的逆否命题，因此它等价于逆命题。对于整数：“如果$n$能被4整除，则$n$是偶数”为真，其逆否命题“如果$n$是奇数，则$n$不能被4整除”也为真。其逆命题“如果$n$是偶数，则$n$能被4整除”以及其否命题“如果$n$不能被4整除，则$n$是奇数”在$n = 6$处均不成立。
:::

::: pitfall pit:stmt-negate-and-carelessly
“$p$且$q$”的否定不是“非$p$且非$q$”。“这个数是偶数且大于10”的否定是“这个数是奇数或不超过10”。数4使原命题为假，但它不是奇数。
:::

::: check chk:stmt-equivalence
1. 否定“$x > 0$和$y > 0$”对于实数$x$和$y$，不使用“不”字。
2. 写出“如果一个整数以5结尾，那么它能被5整除”的逆否命题和逆命题。这两个命题中哪个是真的？
3. 通过一系列定律证明 $\neg(p \vee \neg q) \equiv \neg p \wedge q$。
4. $p \Rightarrow q$是否等价于$\neg p \Rightarrow \neg q$？给出一个真值表的一行来判断。
:::
