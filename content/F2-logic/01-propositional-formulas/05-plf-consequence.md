---
title: 可满足性与逻辑后果
---

F1 对公式提了两个问题：公式在其真值表的每一行都为真吗？在所有前提为真的行里，结论都为真吗？本节对公式集合（可能是无穷集）提出同样的问题。结果是，这两个问题其实是同一个问题，即关于可满足性的问题。

## 可满足集合

::: definition def:plf-satisfiable (可满足的)
设$\Gamma$为一组公式。真值指派$v$*满足*$\Gamma$，当且仅当对每个$\varphi \in \Gamma$都有$\overline{v}(\varphi) = 1$。若存在真值指派满足它，则集合$\Gamma$是**可满足的**，否则不可满足。若集合$\{\varphi\}$可满足，则公式$\varphi$可满足。
:::

::: lean def:plf-satisfiable
:::

由$p = q = r = 1$，集合$\{p \to q, \ q \to r, \ p\}$是可满足的。集合$\{p, \neg p\}$则不是。一个公式不可满足，当且仅当它在 F1 的意义下是矛盾式，即在其真值表的每一行都为假。无穷集合能否不可满足，而它的每个有限子集都可满足？第四章证明这不可能：一个公式集合可满足，当且仅当它的每个有限子集都可满足。这就是命题逻辑的紧致性定理。

## 结果

::: definition def:plf-consequence (语义蕴含)
设$\Gamma$是公式集合，$\varphi$是一个公式。若每个满足$\Gamma$的真值赋值也都满足$\varphi$，则称$\varphi$是$\Gamma$的**逻辑推论**，记作$\Gamma \models \varphi$。我们把$\{\psi_1, \dots, \psi_n\} \models \varphi$记作$\psi_1, \dots, \psi_n \models \varphi$，把$\varnothing \models \varphi$记作$\models \varphi$。
:::

::: lean def:plf-consequence
:::

因为每个赋值都满足$\varnothing$，所以语句$\models \varphi$说的是每个赋值都满足$\varphi$：因此$\models \varphi$说的是$\varphi$是重言式（@def:tautology）。同样地，$\varphi \equiv \psi$成立，当且仅当$\varphi \models \psi$成立且$\psi \models \varphi$成立，也就是当且仅当$\models (\varphi \leftrightarrow \psi)$成立。符号$\models$是元语言的符号：$\Gamma \models \varphi$是一个关于$\Gamma$和$\varphi$的真假命题，它不是公式。

::: example ex:plf-consequence (蕴含链)
设 $\Gamma = \{p \to q, \ q \to r\}$ 和 $\varphi = p \to r$。对 $p$、$q$、$r$ 共有 8 个赋值。每个赋值写成由 $p$、$q$ 和 $r$ 的值组成的字符串，使得 101 表示 $p$ 和 $r$ 的值都是 1。满足 $\Gamma$ 的赋值是 000、001、011 和 111。满足 $\varphi$ 的赋值是含 $p = 0$ 或 $r = 1$ 的赋值：000、001、010、011、101 和 111。第一组包含在第二组中，因此 $\Gamma \models \varphi$。@fig:plf-consequence-sets 画出了这两个集合。
:::

::: figure fig:plf-consequence-sets {fig=f2-plf-consequence-sets width=0.95}
对 $p$、$q$、$r$ 的 8 个赋值，每个写成 $p$、$q$ 和 $r$ 的值。内部区域包含满足 $\Gamma = \{p \to q, q \to r\}$ 的赋值，中间区域包含满足 $\varphi = p \to r$ 的赋值。内部区域位于中间区域之内，这正是 $\Gamma \models \varphi$ 的含义。
:::

更大的 $\Gamma$ 对应的赋值集合更小，因此有更多的推论。如果 $\Gamma$ 不可满足，其赋值集合为空，那么每个 $\varphi$ 都是 $\Gamma$ 的推论。

## 推论与不可满足性

::: proposition prop:plf-consequence-unsat (反证推出)
$\Gamma \models \varphi$ 当且仅当 $\Gamma \cup \{\neg \varphi\}$ 不可满足。
:::

::: proof
假设 $\Gamma \models \varphi$，并设 $v$ 满足 $\Gamma$。那么 $\overline{v}(\varphi) = 1$，所以 $\overline{v}(\neg \varphi) = 0$，而 $v$ 不满足 $\Gamma \cup \{\neg \varphi\}$。因此没有赋值能满足这个集合。

反之，假设$\Gamma \cup \{\neg \varphi\}$不可满足，且$v$满足$\Gamma$。则$v$不满足$\neg \varphi$，所以$\overline{v}(\neg \varphi) = 0$和$\overline{v}(\varphi) = 1$。因此$\Gamma \models \varphi$。
:::

::: lean prop:plf-consequence-unsat
:::

这是第 3.4 节中 F1 的归谬法证明，用公式来表述：要证明 $\varphi$ 由 $\Gamma$ 推出，只需加入 $\neg \varphi$，并说明没有赋值能同时满足它们。特别地，$\varphi$ 是重言式当且仅当 $\neg \varphi$ 不可满足。因此，能判断可满足性的程序也能判断推论和重言式。第 2 章会构造这样的程序。

::: proposition prop:plf-semantic-deduction (语义推导)
$\Gamma \cup \{\varphi\} \models \psi$ 当且仅当 $\Gamma \models (\varphi \to \psi)$。
:::

::: proof
假设 $\Gamma \cup \{\varphi\} \models \psi$，并设 $v$ 满足 $\Gamma$。若 $\overline{v}(\varphi) = 0$，则 $\overline{v}(\varphi \to \psi) = 1$。若 $\overline{v}(\varphi) = 1$，则 $v$ 满足 $\Gamma \cup \{\varphi\}$，所以 $\overline{v}(\psi) = 1$，从而 $\overline{v}(\varphi \to \psi) = 1$。

反之，假设$\Gamma \models (\varphi \to \psi)$，且让$v$满足$\Gamma \cup \{\varphi\}$。则$\overline{v}(\varphi \to \psi) = 1$和$\overline{v}(\varphi) = 1$，所以$\overline{v}(\psi) = 1$由@eq:plf-truth-functions得出。
:::

::: lean prop:plf-semantic-deduction
:::

该命题把假设移入结论，也可以移回。在 F1 中，证明“若 $\varphi$，则 $\psi$”时，先假设 $\varphi$，再推出 $\psi$；该命题说明，这种方法对公式是正确的。第 3 章对推导证明同一事实，那时它称为演绎定理。

## 有效论证

F1 把以 $A_1, \dots, A_n$ 为前提、以 $B$ 为结论的论证称为有效的，当且仅当在所有前提都为真的每一行中 $B$ 都为真（@def:stmt-valid-argument）。用本章的语言说，该论证有效，当且仅当
$$ A_1, \dots, A_n \models B . $$
由 @prop:plf-semantic-deduction，应用 $n$ 次，这恰好等价于 $\models A_1 \to (A_2 \to \dots (A_n \to B) \dots)$。所以肯定前件式就是事实 $p, \ p \to q \models q$；@ex:plf-consequence 这条链则说明“若 $p$ 则 $q$；若 $q$ 则 $r$；所以若 $p$ 则 $r$”是有效论证。推论在一点上比有效论证更一般：$\Gamma$ 可以是无限的。我们将在第 4 章回到无限集合。

::: check chk:plf-consequence
1. $\{p \vee q, \ \neg p, \ \neg q\}$ 可满足吗？$\{p \vee q, \ p \to r, \ q \to r, \ \neg r\}$ 呢？
2. 判断 $p \vee q, \ \neg p \models q$ 是否成立，以及 $p \to q \models q \to p$ 是否成立。对不成立的那个，给出一个赋值来说明。
3. 使用@prop:plf-consequence-unsat证明$\models p \vee \neg p$。
:::
