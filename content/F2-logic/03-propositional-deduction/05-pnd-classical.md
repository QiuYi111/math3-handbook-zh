---
title: 经典推理
---

@sec:pnd-and-implies和@sec:pnd-or-negation的规则推不出每一个重言式。正如我们将看到的，它们能推出$\neg \neg (p \vee \neg p)$，但推不出$p \vee \neg p$。缺少的规则是F1中的反证法：要证明$A$，就假设“非$A$”，并推导出矛盾。

## 规则 RAA

**归谬法**，简称RAA，从在假设$\neg \varphi$下推出$\bot$的推导中得出$\varphi$，并消去该假设：
$$ \dfrac{\begin{matrix} [\neg \varphi]^{n} \\ \vdots \\ \bot \end{matrix}}{\varphi}\ \mathrm{RAA}^{n} $$
与对同一前提应用${\to}\mathrm{I}$相比：那条规则得到$\neg \varphi \to \bot$，也就是$\neg \neg \varphi$。RAA更进一步，从$\neg \neg \varphi$到$\varphi$。规则${\bot}\mathrm{E}$是RAA不解除任何假设的情形。@fig:pnd-rule-chart把RAA归入$\bot$那一行，但它不是任何联结词的引入规则。

::: proposition prop:pnd-excluded-middle (排中律)
对每个公式 $\varphi$, $\vdash \varphi \vee \neg \varphi$。
:::

::: proof
先假设$[\neg (\varphi \vee \neg \varphi)]^1$。由$[\varphi]^2$经${\vee}\mathrm{I}$得到$\varphi \vee \neg \varphi$，再结合假设1，经${\to}\mathrm{E}$得到$\bot$。因此，经${\to}\mathrm{I}^2$得到$\neg \varphi$，经${\vee}\mathrm{I}$得到$\varphi \vee \neg \varphi$。再次利用假设1，我们得到$\bot$，$\mathrm{RAA}^1$又给出$\varphi \vee \neg \varphi$。@fig:pnd-raa的左树就是$\varphi = p$的这个推导。
:::

::: lean prop:pnd-excluded-middle
:::

::: figure fig:pnd-raa {fig=f2-pnd-raa width=0.95}
两棵树具有相同的上部结构，该结构由假设 $\neg (p \vee \neg p)$ 推导出 $\bot$。左图：RAA 使树以 $p \vee \neg p$ 结束。右图：${\to}\mathrm{I}$ 使树以 $\neg \neg (p \vee \neg p)$ 结束。右图未使用 RAA。
:::

::: proposition prop:pnd-double-negation (双重否定)
对每个公式 $\varphi$, $\vdash \neg \neg \varphi \to \varphi$。
:::

::: proof
$$ \dfrac{\dfrac{\dfrac{[\neg \neg \varphi]^1 \quad [\neg \varphi]^2}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{\neg \neg \varphi \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-double-negation
:::

::: proposition prop:pnd-peirce (皮尔士定律)
对于所有公式$\varphi$和$\psi$，$\vdash ((\varphi \to \psi) \to \varphi) \to \varphi$。
:::

::: proof
假设$[(\varphi \to \psi) \to \varphi]^1$和$[\neg \varphi]^2$。由$[\varphi]^3$和$[\neg \varphi]^2$得到$\bot$，再经${\bot}\mathrm{E}$得到$\psi$，然后经${\to}\mathrm{I}^3$得到$\varphi \to \psi$。在假设1下，${\to}\mathrm{E}$给出$\varphi$；在假设2下，它给出$\bot$。然后$\mathrm{RAA}^2$给出$\varphi$，${\to}\mathrm{I}^1$给出该公式：
$$ \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad \dfrac{[(\varphi \to \psi) \to \varphi]^1 \quad \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad [\varphi]^3}{\bot}\ {\to}\mathrm{E}}{\psi}\ {\bot}\mathrm{E}}{\varphi \to \psi}\ {\to}\mathrm{I}^3}{\varphi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{((\varphi \to \psi) \to \varphi) \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-peirce
:::

皮尔士定律只含有联结词$\to$，但它的推导仍然需要$\bot$和RAA。第4章将表明，它的每个推导都要用到RAA。

## 直觉逻辑

::: definition def:pnd-intuitionistic (直觉推导)
不使用规则RAA的推导是直觉主义的。如果存在$\varphi$的一个直觉主义推导，且其未解除假设中的公式都在$\Gamma$中，我们就记作$\Gamma \vdash_{\mathrm{i}} \varphi$。除RAA之外的九条规则构成的系统是**直觉主义逻辑**，加上RAA的系统是经典逻辑。
:::

::: lean def:pnd-intuitionistic
:::

每一个直觉主义推导都是一个推导，因此$\Gamma \vdash_{\mathrm{i}} \varphi$蕴含$\Gamma \vdash \varphi$。@sec:pnd-and-implies和@sec:pnd-or-negation的推导是直觉主义的，@fig:pnd-raa的右树也是直觉主义的：$\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$。逆命题不成立：$\nvdash_{\mathrm{i}} p \vee \neg p$，且$\nvdash_{\mathrm{i}} \neg \neg p \to p$。这些是关于所有直觉主义推导的事实，第4章用三个真值的表代替两个真值来证明它们。

为什么会有人放弃RAA？把一个推导看作一种构造。一个关于$\varphi \vee \psi$、没有未解除假设的直觉主义推导，可以转化为关于$\varphi$的推导或关于$\psi$的推导，并且能看出是哪一个。在第6章的逻辑中，关于$\exists x\, P(x)$的推导同样能给出一个$x$，其中带有$P(x)$。RAA打破了这一点。@fig:pnd-raa中关于$p \vee \neg p$的推导并不说明哪一边成立；它只表明$\neg (p \vee \neg p)$会导致$\bot$。在数学中，用反证法证明某个对象存在，可能无法找到它。

差异在 Lean 中很重要（F4）。Lean 自身的逻辑在不含公理`Classical.choice`时是直觉主义的。定理`Classical.em : p ∨ ¬p`使用了该公理，Lean 会标记每一个依赖该公理的定理。@sec:pnd-lean展示了本章规则在 Lean 中的表述形式。Lean 的定理`Classical.not_not`说明$\neg \neg p$与$p$等价，这是@prop:pnd-double-negation的对应版本。但两者是不同的陈述：Lean 的定理是关于 Lean 中的命题，而本章的陈述是关于公式的推导。

::: check chk:pnd-classical
1. 推导$\vdash \neg \neg \neg \varphi \to \neg \varphi$，不使用反证法。
2. 推导$\neg \varphi \to \psi \vdash \neg \psi \to \varphi$。哪一步需要反证法？
3. 一个推导使用了${\bot}\mathrm{E}$，但没有使用反证法。它是直觉主义的吗？
:::
