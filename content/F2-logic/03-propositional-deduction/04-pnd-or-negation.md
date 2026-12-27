---
title: 析取、假值与否定
---

## 析取

要证明“$A$或$B$”，只需证明二者之一。要用“$A$或$B$”来证明目标$C$，就要把$C$证明两次：一次在假设$A$下，一次在假设$B$下。这就是F1中的分情况证明。规则${\vee}\mathrm{E}$有三个前提：一个析取式，从第一种情况推出的$\chi$，以及从第二种情况推出的$\chi$。它用两个标签解除对这两种情况的假设。
$$ \dfrac{\varphi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\psi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\varphi \vee \psi \quad \begin{matrix} [\varphi]^{m} \\ \vdots \\ \chi \end{matrix} \quad \begin{matrix} [\psi]^{n} \\ \vdots \\ \chi \end{matrix}}{\chi}\ {\vee}\mathrm{E}^{m, n} $$
标签$m$只解除第二前提中的$\varphi$，$n$只解除第三前提中的$\psi$。第一前提中的假设$\varphi$不会被这一步解除。

::: example ex:pnd-or-cases (分情况证明)
@fig:pnd-or-elim由$(p \wedge q) \vee (p \wedge r)$推导出$p$。在每种情况中，${\wedge}\mathrm{E}$都得到$p$，${\vee}\mathrm{E}^{1, 2}$把两种情况合起来。未解除的假设是$\{((p \wedge q) \vee (p \wedge r), 0)\}$。
:::

::: figure fig:pnd-or-elim {fig=f2-pnd-or-elim width=0.7}
分情况证明。析取式位于左侧。每种情况都有自己的分支，各有自己的假设和标签，最后都以同一个公式$p$结束。规则${\vee}\mathrm{E}^{1, 2}$解除第一分支中的$[p \wedge q]^1$和第二分支中的$[p \wedge r]^2$。
:::

::: example ex:pnd-or-commute (析取可交换)
$$ \dfrac{p \vee q \quad \dfrac{[p]^1}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{[q]^2}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2} $$
所以 $p \vee q \vdash q \vee p$。第二个 ${\vee}\mathrm{I}$使用规则的左形式，第一个使用右形式。
:::

## 假

公式$\bot$在每种赋值下都为假，且没有任何规则引入它。我们通过消去规则得到$\bot$，最常由${\to}\mathrm{E}$从$\varphi$和$\varphi \to \bot$得出。使用$\bot$时，我们可以推出任何公式：
$$ \dfrac{\bot}{\varphi}\ {\bot}\mathrm{E} $$
这条规则称为“假言推出”：从矛盾可以推出任何结论。它成立，因为没有任何赋值能使前提为真。

## 否定与等价

我们把$\neg \varphi$读作$\varphi \to \bot$。这样否定就不需要新规则了。要证明$\neg \varphi$，就假设$\varphi$并推导出$\bot$：这就是${\to}\mathrm{I}$，有些书称之为${\neg}\mathrm{I}$。由$\neg \varphi$和$\varphi$，经${\to}\mathrm{E}$可以得到$\bot$，这条规则也称为${\neg}\mathrm{E}$。这种读法与真值表一致，因为在每种赋值下$\varphi \to \bot$和$\neg \varphi$的真值相同。同样，$\varphi \leftrightarrow \psi$表示$(\varphi \to \psi) \wedge (\psi \to \varphi)$，因此它的规则就是$\wedge$和$\to$的规则。

::: example ex:pnd-negation (含否定的三个推导)
1. $\vdash \varphi \to \neg \neg \varphi$。假设$[\varphi]^1$和$[\neg \varphi]^2$；由${\to}\mathrm{E}$得到$\bot$；由${\to}\mathrm{I}^2$得到$\neg \neg \varphi$，再由${\to}\mathrm{I}^1$得出该公式。
2. $\neg \varphi \vdash \varphi \to \psi$。由$[\varphi]^1$和$\neg \varphi$经${\to}\mathrm{E}$得到$\bot$，再经${\bot}\mathrm{E}$得到$\psi$，然后经${\to}\mathrm{I}^1$得到$\varphi \to \psi$。
3. $\vdash \neg (\varphi \wedge \neg \varphi)$。由$[\varphi \wedge \neg \varphi]^1$经${\wedge}\mathrm{E}$得到$\varphi$和$\neg \varphi$，再经${\to}\mathrm{E}$得到$\bot$，然后经${\to}\mathrm{I}^1$得出该公式。
:::

@fig:pnd-opening的推导是这种含否定的推导：它由$p \to q$和$\neg q$出发，借助假设$p$和两步${\to}\mathrm{E}$推导出$\neg p$。这是F1中逆否命题（@prop:contrapositive）的一个方向。

::: example ex:pnd-de-morgan-or (德摩根定律)
$\neg (\varphi \vee \psi) \vdash \neg \varphi \wedge \neg \psi$. 对于 $\neg \varphi$：由 $[\varphi]^1$ 通过 ${\vee}\mathrm{I}$ 得到 $\varphi \vee \psi$，再由 $\neg (\varphi \vee \psi)$ 通过 ${\to}\mathrm{E}$ 得到 $\bot$，然后由 ${\to}\mathrm{I}^1$ 得到 $\neg \varphi$。同样地，我们得到 $\neg \psi$，而 ${\wedge}\mathrm{I}$ 将它们连接起来：
$$ \dfrac{\dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\varphi]^1}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 \qquad \dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\psi]^2}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \psi}\ {\to}\mathrm{I}^2}{\neg \varphi \wedge \neg \psi}\ {\wedge}\mathrm{I} $$
德摩根的其他三个定律见于@prop:pnd-de-morgan。其中一条需要@sec:pnd-classical的规则。
:::

::: check chk:pnd-or-negation
1. 推导$p \vdash \neg \neg (p \vee q)$。
2. 推导$\varphi \vee \psi, \neg \varphi \vdash \psi$。哪个规则处理情况$\varphi$？
3. 在${\vee}\mathrm{E}^{1, 1}$中，两种情况都使用了标签1。这符合@def:pnd-derivation的规定吗？
:::
