---
title: 存在量词的规则
---

要证明“存在一个$x$，具有$P(x)$”，F1给出一个对象，并说明它具有该性质。要使用这样的陈述，F1说“令$c$为一个具有$P(c)$的元素”，对$c$进行推理，并得出一个不提及$c$的结论。规则${\exists}\mathrm{I}$是第一步，${\exists}\mathrm{E}$是第二步。

::: definition def:fnd-exists-rules (存在量词的规则)
设$\varphi$和$\psi$为公式，$x$为变量，$t$为项。

1. 规则${\exists}\mathrm{I}$由$\varphi[t/x]$推出$\exists x \, \varphi$，其中项$t$可以在$\varphi$中代入$x$。
2. 规则${\exists}\mathrm{E}$有两个前提$\exists x \, \varphi$和$\psi$，以及结论$\psi$。在第二个前提的推导中，它消去带标签$n$的开放假设$\varphi$。它的特征变量是$x$，特征变量条件说：$x$在$\psi$中不自由，并且在$\psi$的推导中的其他任何开放假设里也不自由。

$$ \dfrac{\varphi[t/x]}{\exists x \, \varphi}\ {\exists}\mathrm{I} \qquad \dfrac{\exists x \, \varphi \quad \begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\psi}\ {\exists}\mathrm{E}^{n} $$
:::

::: lean def:fnd-exists-rules
:::

规则${\exists}\mathrm{I}$是@cor:fol-instance的第二部分，把它当作规则来读。项$t$是见证。在${\exists}\mathrm{E}$中，特征变量$x$扮演 F1 中名称$c$的角色。假设$\varphi$说明$x$是一个见证，而条件是说这个名称是新的：没有其他开放假设提到$x$，结论$\psi$也没有提到它。第一个前提$\exists x \, \varphi$是大前提，它的推导中可能有开放假设使$x$自由出现；条件并不检查这些假设。

@fig:fnd-exists-elim用方框画出这条规则，框住第二个前提的推导。方框内，$x$是见证，我们可以随意多次使用$\varphi$。方框外，任何内容都不能依赖$x$的选择。这是@sec:pnd-checking中行式布局里的方框，特征变量写在方框顶端。

::: figure fig:fnd-exists-elim {fig=f2-fnd-exists-elim width=0.95}
规则${\exists}\mathrm{E}$写成“令$x$为见证”。上方是@ex:fnd-exists-and的推导，第二个前提的推导用方框框住；特征变量$x$只能在方框内自由出现，方框内假设$[P(x) \wedge Q(x)]^1$成立。下方是同一证明的行式写法，方框由“令$x$使得”打开，并在第 6 行之前关闭。
:::

::: example ex:fnd-exists-and (同一个见证用了两次)
$\exists x \, (P(x) \wedge Q(x)) \vdash \exists x \, P(x) \wedge \exists x \, Q(x)$:
$$ \dfrac{\exists x \, (P(x) \wedge Q(x)) \qquad \dfrac{\dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{P(x)}\ {\wedge}\mathrm{E}}{\exists x \, P(x)}\ {\exists}\mathrm{I} \quad \dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{Q(x)}\ {\wedge}\mathrm{E}}{\exists x \, Q(x)}\ {\exists}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\wedge}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\exists}\mathrm{E}^1 $$
${\exists}\mathrm{I}$的两个步骤都用了见证$x$。条件${\exists}\mathrm{E}$成立：结论中$x$是约束出现的，而两个叶$P(x) \wedge Q(x)$是该规则消去的前提。
:::

逆命题不成立。由$\exists x \, P(x)$和$\exists x \, Q(x)$我们可以各自取一个见证，但这两个见证必须用不同的名称。如果我们对$x$中的两处都使用${\exists}\mathrm{E}$，那么内层步骤的推导中就含有外层步骤的开放假设$P(x)$，它的条件不成立。宇宙为$\{0, 1\}$、解释为$P = \{0\}$和$Q = \{1\}$的结构表明，不存在这样的推导：它满足$\exists x \, P(x) \wedge \exists x \, Q(x)$而不满足$\exists x \, (P(x) \wedge Q(x))$。

::: example ex:fnd-exists-faulty (见证不能逃出方框)
这棵树
$$ \dfrac{\exists x \, P(x) \qquad [P(x)]^1}{P(x)}\ {\exists}\mathrm{E}^1 $$
它不是推导，因为$x$在结论中自由出现。如果它是推导，${\forall}\mathrm{I}$会推出$\exists x \, P(x) \vdash \forall x \, P(x)$，因为$x$在开放假设$\exists x \, P(x)$中不自由出现。在解释为$\{0, 1\}$和$P = \{0\}$的结构中，这就会从真句子推出假句子。
:::

一个结构的宇宙不是空的，这些规则也与此一致。由$\forall x \, P(x)$，用项$x$应用规则${\forall}\mathrm{E}$得到$P(x)$，用项$x$应用${\exists}\mathrm{I}$得到$\exists x \, P(x)$。所以$\forall x \, P(x) \vdash \exists x \, P(x)$；这个推导把变量$x$当作元素来用。在空宇宙中（第五章排除了空宇宙），该假设为真而结论为假。

::: check chk:fnd-exists
1. 推导$R(c, c) \vdash \exists x \, R(x, c)$和$R(c, c) \vdash \exists x \, R(x, x)$。写出${\exists}\mathrm{I}$每一步的公式$\varphi$和项$t$。
2. 推导$\exists x \, \forall y \, R(x, y) \vdash \exists x \, R(x, x)$，并验证${\exists}\mathrm{E}$的条件。
3. 在@ex:fnd-exists-and中，把两个被消去的假设以及${\exists}\mathrm{I}$步骤上方的公式中的$x$都改写成$z$。结果是一个推导吗？
:::
