---
title: 公式作为对象
---

像$(p \wedge q) \Rightarrow \neg r$这样的F1公式是一种模式：将陈述句代入$p$、$q$和$r$的位置，就能得到一个陈述句。在本书中，公式是指有限个符号组成的字符串，是一种我们可以计数、切割和比较的东西，就像我们处理数字一样。本节确定了这些符号，并说明哪些字符串是公式。

## 符号

::: definition def:plf-propositional-variable (命题变量与符号)
**命题变量**是符号$p_0, p_1, p_2, \dots$，每个自然数对应一个。其余符号是常量$\bot$，联结词$\neg$、$\wedge$、$\vee$、$\to$和$\leftrightarrow$，以及两个括号$($和$)$。*字符串*是由符号组成的有限序列。
:::

::: lean def:plf-propositional-variable
:::

我们也将$p$、$q$和$r$作为命题变量。每个变量仅是一个符号：$p_{12}$是一个符号，并非三个。常量$\bot$，读作“假”，表示一个固定的假命题。连接词$\to$是F1中的“如果……那么”，F1将其写作$\Rightarrow$；此处引入新箭头的原因如下所述。一个字符串具有长度，即其符号的个数，两个字符串相等当且仅当它们长度相同，且在每个位置上的符号也相同。字符串$\sigma\tau$是$\sigma$接在$\tau$之后，而$\sigma$是$\sigma\tau$的一个*前缀*；当$\tau$不为空时，称为真前缀。

变量集合是可数的（F1，第10.3节）。后续一些章节需要更多的变量，而本章的所有结论对任意变量集合均成立，证明方法相同。

## 公式

一个公式是由变量和$\bot$通过连接词、一步步构建而成的字符串。构建步骤的列表是证明该字符串为公式的证书。

::: definition def:plf-formula (公式)
构造序列是有限个字符串$\sigma_1, \dots, \sigma_n$的序列，其中每个$\sigma_k$具有下列形式之一：

1. 一个命题变量，或$\bot$；
2. $\neg \sigma_i$，其中$i < k$；
3. $(\sigma_i \wedge \sigma_j)$、$(\sigma_i \vee \sigma_j)$、$(\sigma_i \to \sigma_j)$或$(\sigma_i \leftrightarrow \sigma_j)$，其中$i, j < k$。

一个字符串是**命题公式**，或简称公式，当它是某个构造序列的最后一个字符串时。形式为1的公式是*原子公式*。
:::

::: lean def:plf-formula
:::

二元联结词附带一对括号，而$\neg$没有括号。我们用$\circ$表示四种二元联结词中的任意一种，因此形式3是$(\sigma_i \circ \sigma_j)$。

::: example ex:plf-construction (一种构造步骤序列)
@fig:plf-opening中的字符串$((p \wedge q) \to \neg r)$是公式，因为下面就是它的构造序列
$$ p, \quad q, \quad (p \wedge q), \quad r, \quad \neg r, \quad ((p \wedge q) \to \neg r) . $$
每条字符串都是一个变量，或者由列表中更早出现的字符串构成。这个序列不是唯一的：$r, \neg r, p, q, (p \wedge q), ((p \wedge q) \to \neg r)$也成立，任何在序列中加入额外字符串的序列同样有效。
:::

构造序列中的每个字符串都是公式，因为从开头到该字符串的这一段本身也是构造序列。由此得到关于公式形式的第一个结论。

::: lemma lem:plf-forms (四种形式)
每个公式$\varphi$是变量，或$\bot$，或$\neg \psi$（其中$\psi$是公式），或$(\psi \circ \chi)$（其中$\psi$和$\chi$是公式，$\circ$是二元联结词）。在后两种情况下，$\psi$和$\chi$都比$\varphi$短。
:::

::: proof
取一个以$\varphi$结尾的构造序列。最后一个字符串属于@def:plf-formula中情形 1、2 或 3 之一。情形 2 中，它是$\neg \sigma_i$，而$\sigma_i$是公式，因为$\sigma_1, \dots, \sigma_i$是构造序列。情形 3 同理，只是涉及两个字符串。$\neg \psi$比$\psi$多一个符号，而$(\psi \circ \chi)$比$\psi$和$\chi$合起来的符号数多三个。
:::

::: lean lem:plf-forms
:::

反过来也成立：变量和$\bot$是公式；如果$\psi$和$\chi$是公式，那么$\neg \psi$和$(\psi \circ \chi)$也是公式。把$\psi$的一个构造序列与$\chi$的一个构造序列接起来，再在末尾添上新字符串。所以，公式正是这三条规则产生的字符串。换句话说，公式集合是包含所有原子公式、且在这些规则下封闭的最小字符串集合（@exr:plf-smallest-set）。

这条引理还能说明某个字符串不是公式。字符串$(p)$以左括号开头，所以它只能是$(\psi \circ \chi)$的形式，但其中没有二元联结词。字符串$p \wedge q$不止一个符号，却以变量开头，所以四种形式它都不属于。

::: example ex:plf-not-formulas (不是公式的字符串)
这些字符串都不是公式：$\neg$，$p q$，$(p \wedge q$，$(p \wedge q \vee r)$，$(\neg p)$，$)p($。看$(p \wedge q \vee r)$：如果它是$(\psi \circ \chi)$，那么联结词$\circ$要么是$\wedge$，要么是$\vee$。若$\circ = \wedge$，则$\chi = q \vee r$；若$\circ = \vee$，则$\psi = p \wedge q$。按上面的论证，这两种结果都不是公式。
:::

括号让字符串变长了。当我们书写公式时，省略最外层的一对括号，并将$p \wedge q$写作$(p \wedge q)$，将$(p \wedge q) \to \neg r$写作$((p \wedge q) \to \neg r)$。我们不省略其他任何括号。这是一种关于书写方式的约定，而公式本身仍保留所有括号。当符号的数量重要时，我们会完整地写出公式。

## 对象语言与元语言

本书同时使用两种语言，并有助于将它们区分开来。公式是*对象语言*中的字符串，即我们所研究的语言。关于公式的陈述则属于*金属言*，它是带有F1数学内容的英语。“$(p \to q)$是一个公式”是关于对象语言中字符串的金属言陈述。@fig:plf-object-meta展示了这两层结构。

::: figure fig:plf-object-meta {fig=f2-plf-object-meta width=0.95}
两层结构。下层：对象语言的公式、字符串。上层：关于公式的陈述，属于元语言。F1中的双箭头$\Rightarrow$仅出现在上层，位于陈述之间；在公式内部，箭头是$\to$。
:::

这是两个箭头的原因。在公式内部，我们写$\to$，它是对象语言的符号。在元语言的陈述之间，我们写$\Rightarrow$和$\Leftrightarrow$，如F1，并依照F1的规则对它们进行推理。因此，“$\varphi$是重言式 $\Rightarrow$ $\neg \varphi$不可满足”是关于公式的陈述，而$(p \to \neg \neg p)$是一个公式。

希腊字母$\varphi$、$\psi$和$\chi$是元语言中对公式的名称，而$\Gamma$和$\Delta$是公式集合的名称。它们不是对象语言的符号。当我们书写$(\varphi \wedge \psi)$时，指的是由左括号、字符串$\varphi$、符号$\wedge$、字符串$\psi$以及右括号组成的字符串。像$p$这样的字母出现在显示公式中，是对象语言中的变量。

这种划分并非个人偏好。在第11章中，一个算术公式会通过将字符串编码为数字，来说明公式的性质。如果分不清一个公式所说的内容与我们关于它所说的话，哥德尔的论证甚至无法表述。

在Lean和F4中，公式构成一个归纳类型，因此公式从一开始就是一棵树。我们之所以使用字符串，是因为证明检查器和读者都读取文本；而从文本得到树，正是需要下功夫的地方。

::: check chk:plf-formulas
1. 写出$(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$的构造序列。
2. 下列字符串中哪些是公式：$\neg \neg p$、$(\neg p)$、$(p \to (q \to p))$、$((p \vee q)$？
3. 「$(p \to q)$是一个公式」是一个公式，还是元语言的陈述？
:::
