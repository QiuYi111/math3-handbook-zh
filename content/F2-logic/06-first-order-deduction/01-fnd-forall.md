---
title: 全称量词的规则
---

在F1中，我们用陈述“对所有$x$，$P(x)$”时，把它应用于某个对象：如果所有数都有某种性质，那么$7$也有这种性质。我们取一个任意的$x$，证明$P(x)$对它成立，来证明这样的陈述。本节把这两个步骤变成规则。规则中的公式是第一阶语言$\mathcal{L}$的公式，与第五章一样，第三章的规则保持不变。

::: definition def:fnd-forall-rules (全称量词的规则)
设$\varphi$为一个公式，$x$为一个变量，$t$为一个项。

1. 规则${\forall}\mathrm{E}$由$\forall x \, \varphi$推出$\varphi[t/x]$，其中项$t$可以在$\varphi$中代入$x$。
2. 如果$x$在前提$\varphi$的推导中的任何开放假设里都不自由，那么规则${\forall}\mathrm{I}$由$\varphi$推出$\forall x \, \varphi$。

$$ \dfrac{\forall x \, \varphi}{\varphi[t/x]}\ {\forall}\mathrm{E} \qquad \dfrac{\varphi}{\forall x \, \varphi}\ {\forall}\mathrm{I} $$
这两条规则都不消去假设。
:::

::: lean def:fnd-forall-rules
:::

规则${\forall}\mathrm{E}$就是把@cor:fol-instance当作规则来读的第一部分。它的条件是必需的。在语言$\{<\}$中，项$y$不能在$\exists y \, (x < y)$中代入$x$，随意替换得到的公式$(\exists y \, (x < y))[y/x]$是$\exists y \, (y < y)$。这样，从关于自然数的真句子$\forall x \, \exists y \, (x < y)$就会推出假句子$\exists y \, (y < y)$。要用${\forall}\mathrm{E}$处理这样的项，先重命名约束变量：$\forall x \, \exists z \, (x < z)$可由$\forall x \, \exists y \, (x < y)$推出（@prop:fnd-renaming），并且$y$在它可以代入$x$。

规则${\forall}\mathrm{I}$需要一种新的条件：一种关于该步骤之上整个推导的条件。

::: definition def:fnd-eigenvariable (特征变量条件)
在从$\varphi$到$\forall x \, \varphi$的${\forall}\mathrm{I}$步骤中，变量$x$是该步骤的*特征变量*。该步骤的**特征变量条件**说：$x$在$\varphi$的推导中的任何开放假设里都不自由。规则${\exists}\mathrm{E}$属于@sec:fnd-exists，它也有同一种条件，也叫特征变量条件。
:::

::: lean def:fnd-eigenvariable
:::

这个条件是“任意”的形式化表达。一个开放假设中若$x$自由出现，它就说了关于$x$的事情，所以只要这个假设还在生效，$x$就不是任意的。该条件只看前提的推导中仍然开放的假设。在当前步骤上方被规则消去的假设不算，在当前步骤下方被规则消去的假设要算。

::: example ex:fnd-forall-and (量词下的合取式)
@fig:fnd-opening推出$\vdash \forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$。步骤${\forall}\mathrm{E}$使用的就是项$x$本身，此时$\varphi[x/x] = \varphi$。在步骤${\forall}\mathrm{I}$中，唯一的开放假设是$\forall x \, (P(x) \wedge Q(x))$，而$x$在其中是约束的。所以条件成立，尽管下方的规则${\to}\mathrm{I}^1$稍后会消去这个假设。
:::

::: example ex:fnd-swap (两个全称量词可以交换顺序。)
$\forall x \, \forall y \, R(x, y) \vdash \forall y \, \forall x \, R(x, y)$:
$$ \dfrac{\dfrac{\dfrac{\dfrac{\forall x \, \forall y \, R(x, y)}{\forall y \, R(x, y)}\ {\forall}\mathrm{E}}{R(x, y)}\ {\forall}\mathrm{E}}{\forall x \, R(x, y)}\ {\forall}\mathrm{I}}{\forall y \, \forall x \, R(x, y)}\ {\forall}\mathrm{I} $$
${\forall}\mathrm{E}$的两个步骤使用的就是项$x$和$y$。开放假设是一个句子，所以${\forall}\mathrm{I}$的两个步骤都满足各自的条件。
:::

## 一个错误的推导

@fig:fnd-faulty-forall展示了没有条件时会出什么错。${\forall}\mathrm{I}$的第一步由$P(x)$推出$\forall x \, P(x)$，而此时$P(x)$是一个开放假设。这就是论证“假设$x$具有性质$P$；因为$x$是任意的，所以每个元素都具有$P$”。树的其余部分是正确的，最后以句子$\forall x \, (P(x) \to \forall x \, P(x))$结束。这个句子在论域为$\{0, 1\}$、且$P = \{0\}$的结构中是假的：对于$x = 0$，$P(0)$这部分为真，而$\forall x \, P(x)$为假。

::: figure fig:fnd-faulty-forall {fig=f2-fnd-faulty-forall width=0.95}
左：一棵违反特征变量条件的树。在标为${\forall}\mathrm{I}$的着色步骤中，假设$P(x)$是开放的，且$x$在其中自由。底部的第二个${\forall}\mathrm{I}$步骤是正确的，因为那里没有开放假设。右：一个有两个元素的结构，结论在其中为假；填满的元素属于$P$。
:::

所以，没有这个条件的演算会推出某个结构使其为假的句子。@sec:fnd-soundness的可靠性定理表明，带有这个条件的演算不会推出这样的句子。推导中的自由变量代表一个固定但未知的元素，就像证明中的名称一样。只有当没有任何开放假设谈到它时，才能得出该断言对所有元素都成立的结论。

${\forall}\mathrm{I}$的一步也可以量化一个在前提中不自由的变量。由$P(c)$出发，规则给出$\forall x \, P(c)$，它在每个结构中与$P(c)$相同。只要$x$在开放假设中不自由，条件就成立；这里$x$甚至可以不出现在任何公式中。

::: check chk:fnd-forall
1. 推导$\vdash \forall x \, P(x) \to P(f(c))$，并说明项${\forall}\mathrm{E}$的作用。
2. 这棵树是推导吗？从哪些假设出发？$\dfrac{\dfrac{\forall x \, R(x, x)}{R(y, y)}\ {\forall}\mathrm{E}}{\forall y \, R(y, y)}\ {\forall}\mathrm{I}$
3. 为什么${\forall}\mathrm{E}$不能由$\forall x \, \exists y \, R(x, y)$得到$\exists y \, R(y, y)$？
:::
