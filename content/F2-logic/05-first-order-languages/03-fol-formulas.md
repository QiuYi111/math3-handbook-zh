---
title: 公式、自由变量和约束变量
---

项表示对象。公式对项作陈述。最简单的公式说两个项相等，或者说一个关系在某些项之间成立。第一章的联结词和两个量词构造出其余的公式。本节定义公式，证明每个公式只有一种读法，并把公式中的变量分为自由变量和约束变量。

## 公式

::: definition def:fol-formula (一阶公式)
设 $\mathcal{L}$ 为一种语言。$\mathcal{L}$ 的*原子公式*是以下形式之一的字符串：

1. $\bot$;
2. 对于$\mathcal{L}$中的项$t_1$和$t_2$，形如$= t_1 t_2$；
3. 对于$\mathcal{L}$中的一个$n$元关系符号$R$和$\mathcal{L}$中的项$t_1, \dots, t_n$，形如$R t_1 \cdots t_n$。

*公式的构造序列*是一个有限的字符串序列$\sigma_1, \dots, \sigma_m$，其中每个$\sigma_k$属于下列之一：原子公式，$\neg \sigma_i$，对某个二元联结词$\circ$形的$(\sigma_i \circ \sigma_j)$，或者$\forall x \, \sigma_i$或$\exists x \, \sigma_i$，其中$i, j < k$。**一阶公式**（简称公式）是$\mathcal{L}$的某个公式构造序列的最后一个字符串。
:::

::: lean def:fol-formula
:::

公式是像@def:plf-formula中的命题公式一样构建的，但有两个变化。原子公式现在是带有关系符号或$=$的项的字符串，取代了命题变量。此外还有两条新规则：如果$\varphi$是一个公式，且$x$是一个变量，那么$\forall x \, \varphi$和$\exists x \, \varphi$也是公式。量词$\forall x$读作“对每个$x$”，而$\exists x$读作“存在一个$x$使得”，如F1（@def:universal-quantifier，@def:existential-quantifier）。注意，对于每个$\forall x \, \varphi$，$\varphi$都是一个公式，即使$x$在$\varphi$中不出现。

如同项一样，我们用通常的记法书写原子公式：$t_1 = t_2$表示$= t_1 t_2$，$R(t_1, \dots, t_n)$表示$R t_1 \cdots t_n$，而$t_1 < t_2$表示一个不是字母的二元关系符号。我们省略最外层的括号，如第一章所示。在$\neg$或量词之后，我们按照通常记法在原子公式外加上括号，并写作$\neg (x = y)$和$\forall x \, (x < y)$，以便读者清楚地看到原子公式的结束位置。

::: example ex:fol-formulas (算术公式)
在$\mathcal{L}_{\mathrm{ar}}$中，官方字符串$\forall x \, \exists y \, {<} x y$是一个公式，通过构造序列${<} x y$、$\exists y \, {<} x y$、$\forall x \, \exists y \, {<} x y$得到。通常记作$\forall x \, \exists y \, (x < y)$。该公式
$$
\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))
$$
指出一个乘积是$0$仅当一个因子是$0$。字符串$x + y$、$\forall x$、$\exists 0 \, (0 = 0)$和$S(x < y)$不是公式。第一个是项，第二个没有主干，第三个量化了一个常量符号，第四个将函数符号应用于一个公式。
:::

## 公式的唯一可读性

一个公式必须仅以一种方式来理解，这样才能使后文通过递归定义的部分成立。证明利用原子公式的项的唯一可读性，以及对其余部分的直接归纳法。

::: proposition prop:fol-formula-readability (公式的唯一可读性)
1. 如果一个公式是另一个公式的初始段，则这两个公式相等。
2. 每个公式恰好属于以下五种形式之一：原子式、$\neg \psi$、$(\psi \circ \chi)$、$\forall x \, \psi$或$\exists x \, \psi$。公式$\psi$和$\chi$、连接词$\circ$以及变量$x$都由该公式唯一确定，原子公式中的项和符号也唯一确定。
:::

::: proof
1. 设$\varphi$是$\psi$的一个初始段。我们对$\varphi$的长度，即较短的字符串，进行强归纳。两个字符串以相同的符号开始，且第一个符号由定义决定其形式。

   - 如果是$\bot$，那么$\varphi = \psi = \bot$。
   如果是关系符号$R$，则$\varphi = R t_1 \cdots t_n$和$\psi = R u_1 \cdots u_n$，且$t_1$与$u_1$中有一个是另一个的初始段。因此由@cor:fol-term-no-prefix得$t_1 = u_1$，同理可得$t_2 = u_2$，一直到$t_n = u_n$。所以$\varphi = \psi$。符号$=$对应情形$n = 2$。
   如果是$\neg$，则$\varphi = \neg \varphi'$和$\psi = \neg \psi'$，且$\varphi'$是$\psi'$的初始段，并比$\varphi$短。由归纳假设，$\varphi' = \psi'$。
   如果是量词，那么两个字符串的第二个符号是同一个变量$x$，其论证与$\neg$相同。
   如果是$($，则$\varphi = (\varphi_1 \circ \varphi_2)$和$\psi = (\psi_1 \circ' \psi_2)$。$\varphi_1$与$\psi_1$中有一个是另一个的初始段，且较短的一个比$\varphi$短。对较短的一个应用归纳假设，得$\varphi_1 = \psi_1$。所以$\circ = \circ'$，且$\varphi_2 )$是$\psi_2 )$的初始段。接着，$\varphi_2$与$\psi_2$中有一个是另一个的初始段，和前面一样，得$\varphi_2 = \psi_2$。

2. 第一个符号决定形式。各部分的确定步骤与第1部分相同。如果$(\varphi_1 \circ \varphi_2) = (\psi_1 \circ' \psi_2)$，则$\varphi_1$和$\psi_1$中有一个是另一个的初始段，因此由第1部分可知二者相等，其余部分随之成立。
:::

因此，每个公式只有一棵形成树，用公式上的递归来定义是可行的，其证明见@thm:plf-recursion-formulas。子公式的定义与@def:plf-subformula相同，只是增加条款$\operatorname{Sub}(\forall x \, \psi) = \{\forall x \, \psi\} \cup \operatorname{Sub}(\psi)$；$\exists$同理。*量词深度*$\operatorname{qd}(\varphi)$对原子公式是$0$，对$\forall x \, \psi$和$\exists x \, \psi$是$\operatorname{qd}(\psi) + 1$，连接词不改变它：$\operatorname{qd}(\neg \psi) = \operatorname{qd}(\psi)$和$\operatorname{qd}((\psi \circ \chi)) = \max(\operatorname{qd}(\psi), \operatorname{qd}(\chi))$。对公式的归纳法从原子情形出发，再对每个连接词和每个量词各推进一步，就能证明关于所有公式的命题。

## 自由出现与约束出现

在$\forall x \, (x < y)$中，变量$x$和$y$扮演不同的角色。该公式说的是关于$y$的事：每个元素都小于$y$。它对某个特定的$x$什么也没说，$\forall z \, (z < y)$说的也是同一件事。F1 把这里的$x$称为约束变量。在一个公式中，一个变量可以出现多次，同一个变量也可以在一处被约束、在另一处不被约束，所以我们分类的是变量出现，而不是变量本身。

::: definition def:fol-free-occurrence (自由出现与约束出现)
量词$\forall x$或$\exists x$在公式$\varphi$中的出现，会开始一个$\varphi$的子公式$\forall x \, \psi$或$\exists x \, \psi$，$\psi$是这个出现的作用域。如果变量$x$在$\varphi$中的出现位于$\varphi$的子公式$\forall x \, \psi$或$\exists x \, \psi$中，并且其中约束的是同一个变量$x$，那么这个出现是*约束的*；否则它是**自由出现**。集合$\operatorname{FV}(\varphi)$是$\varphi$中具有自由出现的变量所成的集合。
:::

按这个定义，紧跟在$\forall$后面的$x$本身也是受约束的。项$t$中$x$的出现，在包含$t$的原子公式中是自由的，因为原子公式没有量词。集合$\operatorname{FV}$具有递归结构，证明和程序都使用它。

::: lemma lem:fol-free-variables (用递归来求自由变量)
对原子公式，$\operatorname{FV}(\bot) = \varnothing$，$\operatorname{FV}(t_1 = t_2) = \operatorname{var}(t_1) \cup \operatorname{var}(t_2)$和$\operatorname{FV}(R(t_1, \dots, t_n)) = \operatorname{var}(t_1) \cup \dots \cup \operatorname{var}(t_n)$。对其他形式，
$$
\operatorname{FV}(\neg \psi) = \operatorname{FV}(\psi), \quad \operatorname{FV}((\psi \circ \chi)) = \operatorname{FV}(\psi) \cup \operatorname{FV}(\chi), \quad \operatorname{FV}(\forall x \, \psi) = \operatorname{FV}(\exists x \, \psi) = \operatorname{FV}(\psi) \setminus \{x\} .
$$
:::

::: proof
原子公式没有量词，所以其中每个变量出现都是自由的。$\neg \psi$除$\neg \psi$本身以外的子公式就是$\psi$的子公式，而$\neg \psi$不以量词开头，所以一个出现在$\psi$中的出现是$\neg \psi$中的自由出现，当且仅当它是$\psi$中的自由出现。$(\psi \circ \chi)$也一样。在$\forall x \, \psi$中，每个$x$的出现都在子公式$\forall x \, \psi$中，因此是受约束的。变量$y \neq x$的一个出现位于$\forall x \, \psi$的子公式$\forall y \, \theta$中，当且仅当它位于$\psi$的这种子公式中。
:::

::: definition def:fol-sentence (语句)
**语句**是没有自由变量出现的公式，也就是说，是满足$\operatorname{FV}(\sigma) = \varnothing$的公式$\sigma$。
:::

::: lean def:fol-sentence
:::

语句$\forall x \, \exists y \, (x < y)$对一个结构作出一个或真或假的断言。公式$\exists y \, (x < y)$对元素$x$作出断言，对有些元素为真，对另一些元素为假。这样，含自由变量的公式充当F1的谓词，语句则充当陈述。

::: example ex:fol-free-bound (一个变量既自由又约束)
设$\varphi$为$\forall x \, R(x, y) \to \exists y \, R(x, y)$，在语言$\{c, f, R\}$中。第一部分中第一个$\forall$后面的$x$，以及$x$在$R(x, y)$中的那个，是受约束的。第一部分中的$y$是自由的。第二部分中$\exists$后面的$y$，以及$y$在$R(x, y)$中的那个，是受约束的，而$x$是自由的。所以$\operatorname{FV}(\varphi) = \{x, y\}$，并且两个变量也都有约束出现。@fig:fol-free-bound标出了每一次出现。
:::

::: figure fig:fol-free-bound {fig=f2-fol-free-bound width=0.9}
公式$\forall x \, R(x, y) \to \exists y \, R(x, y)$及其中的变量出现。每条弧线把一个约束出现与约束它的量词连起来。自由出现——第一部分中的$y$和第二部分中的$x$——没有弧线。
:::

像@ex:fol-free-bound这样的公式是合法的，但很难读。写公式时，我们尽量让每个变量要么只作自由变量用，要么只作约束变量用，并且每个变量只被约束一次。@prop:fol-renaming表明，约束变量总能改名，所以这样做没有损失。

我们把公式$\varphi$写作$\varphi(x_1, \dots, x_n)$，以表示$\operatorname{FV}(\varphi) \subseteq \{x_1, \dots, x_n\}$，其中变量$x_1, \dots, x_n$互不相同。这个记号并不表示每个$x_i$都在$\varphi$中自由出现。在示例包 examples/F2/fol 中，函数`FreeVars`用@lem:fol-free-variables的递归来计算$\operatorname{FV}(\varphi)$；对于@ex:fol-free-bound中的公式，它按首次自由出现的顺序返回列表$y, x$。

::: check chk:fol-formulas
1. 把$\forall x \, (R(x, c) \to \exists y \, \neg R(f(y), x))$写成官方形式，并列出它的子公式。
2. 求$\exists x \, (x < y) \wedge \forall y \, (y < x)$的$\operatorname{FV}$，并标出每个$x$和$y$的出现是自由的还是约束的。
3. 下列哪些是语句：$\forall x \, (x = x)$，$\forall x \, (x = y)$，$\exists y \, \forall x \, (x = y)$，$0 < S(0)$？
:::
