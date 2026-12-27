---
title: 合取与蕴含
---

@fig:pnd-rule-chart的每条规则都说明，F1中的一个证明如何使用或生成某一形式的陈述。如果一条规则的结论中含有某个连接词，并由各部分构造出带该连接词的公式，它就是该连接词的**引入规则**。如果一条规则的前提（主前提）中含有某个连接词，并由它推出结论，它就是该连接词的**消去规则**。本节讨论$\wedge$和$\to$。

## 合取

要证明“$A$且$B$”，就分别证明$A$和$B$。有了“$A$且$B$”，可以使用$A$，也可以使用$B$。这就是$\wedge$的三条规则：
$$ \dfrac{\varphi \quad \psi}{\varphi \wedge \psi}\ {\wedge}\mathrm{I} \qquad \dfrac{\varphi \wedge \psi}{\varphi}\ {\wedge}\mathrm{E} \qquad \dfrac{\varphi \wedge \psi}{\psi}\ {\wedge}\mathrm{E} $$
它们都不消去假设。

::: example ex:pnd-and-commute (合取的交换律)
从唯一假设$p \wedge q$，我们推出$q \wedge p$：
$$ \dfrac{\dfrac{p \wedge q}{q}\ {\wedge}\mathrm{E} \qquad \dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E}}{q \wedge p}\ {\wedge}\mathrm{I} $$
假设$p \wedge q$出现两次，是两个叶子，都以标签0保持开放。所以$p \wedge q \vdash q \wedge p$。
:::

## 蕴含

在F1中证明“若$A$则$B$”时，我们假设$A$并证明$B$；此后，假设$A$不再有效。规则${\to}\mathrm{I}$正是这样做的，标签说明了它消去哪个假设。要使用“若$A$则$B$”，我们证明$A$，再得出结论$B$：这就是F1中的假言推理（modus ponens），即规则${\to}\mathrm{E}$。
$$ \dfrac{\begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\varphi \to \psi}\ {\to}\mathrm{I}^{n} \qquad \dfrac{\varphi \to \psi \quad \varphi}{\psi}\ {\to}\mathrm{E} $$
在${\to}\mathrm{I}$中，点代表对$\psi$的推导，该规则消去其中每个带标签$n$的开放假设$\varphi$。${\to}\mathrm{I}$的前提还可以有别的开放假设，它们仍然开放。

::: example ex:pnd-h1 (第一个希尔伯特公理)
对任意公式$\varphi$和$\psi$，都有$\vdash \varphi \to (\psi \to \varphi)$：
$$ \dfrac{\dfrac{[\varphi]^1}{\psi \to \varphi}\ {\to}\mathrm{I}^2}{\varphi \to (\psi \to \varphi)}\ {\to}\mathrm{I}^1 $$
规则${\to}\mathrm{I}^2$不消去假设$\psi$，因为它没有开放假设。这是@fig:pnd-discharge中的右树，其中$p$和$q$分别换成了$\varphi$和$\psi$。这与论证相符：假设$\varphi$；那么在任意进一步的假设$\psi$下，$\varphi$都成立。
:::

::: example ex:pnd-h2 (第二个希尔伯特公理)
对任意公式$\varphi$、$\psi$和$\chi$，都有$\vdash (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$。假设$\varphi \to (\psi \to \chi)$，标上标签1；假设$\varphi \to \psi$，标上标签2；假设$\varphi$，标上标签3。应用${\to}\mathrm{E}$三次，得到$\chi$：
$$ \dfrac{\dfrac{[\varphi \to (\psi \to \chi)]^1 \quad [\varphi]^3}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \to \psi]^2 \quad [\varphi]^3}{\psi}\ {\to}\mathrm{E}}{\chi}\ {\to}\mathrm{E} $$
接着${\to}\mathrm{I}^3$推出$\varphi \to \chi$，${\to}\mathrm{I}^2$推出$(\varphi \to \psi) \to (\varphi \to \chi)$，${\to}\mathrm{I}^1$推出该公式。假设$\varphi$用了两次，表现为两个标签相同的叶子，${\to}\mathrm{I}^3$把两个都消去。@sec:pnd-checking中的@fig:pnd-checker画出了整棵树。
:::

@ex:pnd-h1和@ex:pnd-h2中的两个公式，是@sec:pnd-hilbert中希尔伯特系统的前两条公理。在自然演绎中，它们不是公理，而是可以推导出的公式，并且推导很短。

## 合取与蕴含的综合运用

::: example ex:pnd-curry (两个前提还是一个合取式)
对任意$\varphi$、$\psi$和$\chi$，都有$\varphi \to (\psi \to \chi) \vdash (\varphi \wedge \psi) \to \chi$：
$$ \dfrac{\dfrac{\dfrac{\varphi \to (\psi \to \chi) \quad \dfrac{[\varphi \wedge \psi]^1}{\varphi}\ {\wedge}\mathrm{E}}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \wedge \psi]^1}{\psi}\ {\wedge}\mathrm{E}}{\chi}\ {\to}\mathrm{E}}{(\varphi \wedge \psi) \to \chi}\ {\to}\mathrm{I}^1 $$
逆命题$(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$是@chk:pnd-and-implies。在程序中，从一种形式转换到另一种形式的步骤称为柯里化。
:::

我们如何找到这样的推导？从下往上进行。要推导一个蕴含式$\alpha \to \beta$，假设$\alpha$并赋予一个新的标签，然后推导$\beta$。要推导一个合取式，需分别推导其各个部分。当目标是原子或$\bot$时，查看前提，对其中一个使用消去规则。在@ex:pnd-curry中，目标$(\varphi \wedge \psi) \to \chi$是一个蕴含式，因此假设$\varphi \wedge \psi$。目标$\chi$是假设$\varphi \to (\psi \to \chi)$的结束，因此进行两次消去，两个前提$\varphi$和$\psi$来自$\varphi \wedge \psi$，由${\wedge}\mathrm{E}$得到。

紧接着引入再立即消去同一连接词，是一种迂回。例如，对${\wedge}\mathrm{I}$中$\varphi$和$\psi$的导出，接着得到${\wedge}\mathrm{E}$到$\varphi$，最终又回到了最初导出的$\varphi$。每个消去规则只是把引人规则所放入的内容取出来，不多也不少。没有迂回的导出在证明论（F13）中被研究，它们是@sec:pnd-hilbert的序算子演算的起点。

::: check chk:pnd-and-implies
1. 推导$(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$。
2. 推导$\vdash (\varphi \wedge \psi) \to \varphi$和$\vdash \varphi \to (\varphi \wedge \varphi)$。
3. @fig:pnd-rule-chart中哪些规则是消去规则？每个消去规则的主前提是什么？
:::
