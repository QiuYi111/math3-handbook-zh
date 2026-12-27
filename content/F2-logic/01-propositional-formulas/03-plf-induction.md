---
title: 公式的形式归纳与递归
---

上一节的所有证明都走同一条路：先检查原子公式，然后证明该命题从$\psi$传递到$\neg \psi$，并从$\psi$和$\chi$传递到$(\psi \circ \chi)$。本节把这种模式确立为一条证明原则。与它配套的是一条定义原则。要在所有公式上定义一个函数，先给出它在原子公式上的值，再说明$\neg \psi$和$(\psi \circ \chi)$的值如何由各部分的值得到。公式在@sec:plf-valuations下的真值，就是我们用这种方法定义的第一个函数。

## 对公式的归纳

::: theorem thm:plf-induction-formulas (对公式的归纳)
设$P$为公式的性质。假设：

1. $P(\alpha)$对每个原子公式$\alpha$成立；
2. 对于每一个公式$\psi$，如果$P(\psi)$，则$P(\neg \psi)$。
3. 对所有公式$\psi$和$\chi$，以及每个二元联结词$\circ$，若$P(\psi)$且$P(\chi)$，则$P((\psi \circ \chi))$。

则对每个公式$\varphi$，$P(\varphi)$成立。
:::

::: proof
设$Q(n)$表示：$P(\varphi)$对每个长度为$n$的公式$\varphi$成立。我们用强归纳法（@thm:strong-induction）对所有$n \geq 1$证明$Q(n)$。设$\varphi$的长度为$n$，并假设$Q(m)$对所有$m < n$成立。根据@lem:plf-forms，$\varphi$是原子公式，或是$\neg \psi$，或是$(\psi \circ \chi)$，其中$\psi$和$\chi$都比$\varphi$短。在第一种情况下，由假设1得$P(\varphi)$。在另外两种情况下，归纳假设给出$P(\psi)$和$P(\chi)$，再由假设2或假设3得$P(\varphi)$。
:::

::: lean thm:plf-induction-formulas
:::

使用这条定理的证明，称为**对公式的归纳**证明。假设1是基础情形，假设2和假设3是归纳步骤，分别对应构造公式的两种方式。@lem:plf-parenthesis-count的证明就是这样一个证明，只是写成了对长度的归纳。

::: example ex:plf-length (公式的长度)
设$\varphi$中含有$b$个二元连接词，并含有$m$个$\neg$。我们证明$\varphi$含有$b + 1$个原子公式，长度为$4b + m + 1$。

基础情形。原子公式满足$b = m = 0$，它有一个原子公式，长度为1。

$\neg$的情形。若$\psi$有$b$个二元连接词和$m$个否定词，则$\neg \psi$有$b$个二元连接词和$m + 1$个否定词。它与$\psi$含有相同的原子公式，即有$b + 1$个，长度为$(4b + m + 1) + 1 = 4b + (m + 1) + 1$。

$\circ$的情形。设$\psi$有$b_1$个二元连接词和$m_1$个否定词，$\chi$有$b_2$个二元连接词和$m_2$个否定词。则$(\psi \circ \chi)$有$b = b_1 + b_2 + 1$个二元连接词和$m = m_1 + m_2$个否定词。它的原子公式有$(b_1 + 1) + (b_2 + 1) = b + 1$个，长度为$(4b_1 + m_1 + 1) + (4b_2 + m_2 + 1) + 3 = 4b + m + 1$。
:::

## 对公式的递归

对公式的递归定义，给每个原子公式规定一个值，并为每个连接词规定一条规则。F1的递归定理（@thm:recursion-theorem）对自然数做了同样的事：自然数从0出发，由一个运算——后继——构造出来。公式则由许多原子公式通过五个运算构造出来：一个是一元运算，四个是二元运算。

::: theorem thm:plf-recursion-formulas (对公式的递归)
设$X$是一个集合。设$a$是从原子公式到$X$的函数，设$g_\neg \colon X \to X$，并对每个二元连接词$\circ$设$g_\circ \colon X \times X \to X$。那么，恰有一个从公式到$X$的函数$F$，使得对所有公式$\psi$、$\chi$和每个二元连接词$\circ$，都有
$$ F(\alpha) = a(\alpha) \text{ for } \alpha \text{ atomic}, \qquad F(\neg \psi) = g_\neg(F(\psi)), \qquad F((\psi \circ \chi)) = g_\circ(F(\psi), F(\chi)) . $$ {#eq:plf-recursion}
:::

::: proof
唯一性。设$F$和$F'$都满足@eq:plf-recursion。通过公式归纳，对每个$\varphi$有$F(\varphi) = F'(\varphi)$。两者在原子公式上与$a$一致。如果它们在$\psi$和$\chi$上相等，则方程给出$\neg \psi$和$(\psi \circ \chi)$相同的值。

存在性。对每个$n \geq 1$，我们定义一个函数$F_n$，它定义在长度至多为$n$的公式上，对这些公式满足@eq:plf-recursion，并且$F_{n}$是$F_{n-1}$的延拓。令$F_1 = a$，因为长度为1的公式就是原子公式。设已知$F_{n-1}$，并设$\varphi$的长度为$n \geq 2$。根据@thm:plf-unique-readability，$\varphi$恰好是某个$\psi$的$\neg \psi$，或恰好是某个三元组$\psi$、$\circ$、$\chi$的$(\psi \circ \chi)$，且这些部分都比$\varphi$短。所以，在第一种情况下可令$F_n(\varphi) = g_\neg(F_{n-1}(\psi))$，在第二种情况下可令$F_n(\varphi) = g_\circ(F_{n-1}(\psi), F_{n-1}(\chi))$。对更短的公式，令$F_n = F_{n-1}$。现在对$n$的$\varphi$，定义$F(\varphi) = F_n(\varphi)$。由于各$F_n$互为延拓，所以$F$满足@eq:plf-recursion。
:::

::: lean thm:plf-recursion-formulas
:::

唯一可读性曾被用于存在性的证明，而这正是关键所在。$\varphi$的各个部分必须是唯一的，否则“各部分的值”便没有意义。下一个例子将展示缺少它会带来什么问题。

::: example ex:plf-recursion-fails (一个失败的递归定义)
构造不含括号的字符串：每个变量是一个这样的字符串；如果$\sigma$和$\tau$是这样的字符串，那么$\sigma \wedge \tau$和$\sigma \vee \tau$也是。试着用$F(p) = 1$、$F(q) = 1$、$F(r) = 0$、$F(\sigma \wedge \tau) = \min(F(\sigma), F(\tau))$和$F(\sigma \vee \tau) = \max(F(\sigma), F(\tau))$定义一个值$F$。字符串$p \vee q \wedge r$是取$\sigma = p$和$\tau = q \wedge r$时的形如$\sigma \vee \tau$的字符串，所以$F$必须给它赋$\max(1, 0) = 1$。它也是取$\sigma = p \vee q$和$\tau = r$时的形如$\sigma \wedge \tau$的字符串，所以$F$必须给它赋$\min(1, 0) = 0$。没有函数能同时满足这两个等式。
:::

这类定义称为「公式上的递归定义」。本书中我们反复使用以下三个定义。

::: definition def:plf-subformula (子公式，长度，深度，变量)
公式$\varphi$的**子公式**集合$\operatorname{Sub}(\varphi)$按递归定义：
$$ \operatorname{Sub}(\alpha) = \{\alpha\}, \quad \operatorname{Sub}(\neg \psi) = \{\neg \psi\} \cup \operatorname{Sub}(\psi), \quad \operatorname{Sub}((\psi \circ \chi)) = \{(\psi \circ \chi)\} \cup \operatorname{Sub}(\psi) \cup \operatorname{Sub}(\chi) . $$
深度$d(\varphi)$由$d(\alpha) = 0$、$d(\neg \psi) = d(\psi) + 1$和$d((\psi \circ \chi)) = \max(d(\psi), d(\chi)) + 1$定义。$\varphi$的变量集合$\operatorname{var}(\varphi)$由$\operatorname{var}(p) = \{p\}$、$\operatorname{var}(\bot) = \varnothing$、$\operatorname{var}(\neg \psi) = \operatorname{var}(\psi)$和$\operatorname{var}((\psi \circ \chi)) = \operatorname{var}(\psi) \cup \operatorname{var}(\chi)$定义。
:::

::: lean def:plf-subformula
:::

每一个都是@thm:plf-recursion-formulas的一个实例。对于$\operatorname{Sub}$，集合$X$是所有公式的有限集合组成的集合，而$g_\circ(A, B) = \{(\psi \circ \chi)\} \cup A \cup B$。这个$g_\circ$也依赖于$\psi$和$\chi$；关于一个定理（其值取自有序对）的结论涵盖了这种情况（@exr:plf-recursion-parts）。在树中，$\varphi$的子公式就是各棵子树对应的字符串，每个节点一个；深度是从根到叶的最长路径的长度。长度是符号的个数，和前面一样；根据@ex:plf-length，长度也可以递归地给出。

::: example ex:plf-subformulas (公式的子公式)
设 $\varphi = (\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$。其树在 @fig:plf-subformulas中有 10 个节点，每个节点对应一个子公式。变量 $p$和$q$各自标记两个叶节点，因此 $\varphi$有 8 个子公式：
$$ \varphi, \quad \neg (p \wedge q), \quad (p \wedge q), \quad (\neg p \vee \neg q), \quad \neg p, \quad \neg q, \quad p, \quad q . $$
深度为 3，长度为 16，且$\operatorname{var}(\varphi) = \{p, q\}$。
:::

::: figure fig:plf-subformulas {fig=f2-plf-subformulas width=0.9}
$(\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$的树，每个节点标注其子树所对应的子公式。阴影部分的子树是子公式$\neg (p \wedge q)$。叶子$p$和$q$各自出现两次，因此10个节点对应8个子公式。
:::

关于已定义函数的证明，用对公式的归纳法进行。例如，若$\psi \in \operatorname{Sub}(\varphi)$，则$\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$。固定$\psi$，对$\varphi$用归纳法证明命题“若$\psi \in \operatorname{Sub}(\varphi)$，则$\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$”。当$\varphi$是原子公式时，有$\psi = \varphi$。当$\varphi = \neg \varphi_1$时，要么$\psi = \varphi$，要么$\psi \in \operatorname{Sub}(\varphi_1)$；在后一种情形下，由归纳假设得$\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi_1) \subseteq \operatorname{Sub}(\varphi)$。二元情形同理。

在Lean中，@eq:plf-recursion的等式对归纳类型而言是根据定义成立的，正如F4所解释的那样。对于字符串来说，上述定理使得这些等式成立。

::: check chk:plf-induction
1. 列出$((p \to q) \to (\neg p \vee r))$的子公式，给出它的深度和长度。
2. 检查 @ex:plf-length 在 $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$ 上。
3. 递归地定义$n(\varphi)$为$\varphi$中$\neg$出现的次数。
:::
