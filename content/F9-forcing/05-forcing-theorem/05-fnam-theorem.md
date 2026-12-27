---
title: 强迫定理
---

对@ex:fnam-star-computation中的名称，我们算出只有条件$a$满足$a \Vdash^* \tau = \check{1}$。而$a$是唯一强迫$\tau = \check{1}$的条件。这对每个公式、每个偏序集和所有名称都成立。

本节中，$M$是ZFC的可数传递模型，$\mathbb{P} \in M$是强迫偏序集，$\Vdash^*$在$M$中解读。滤子$G$总是$\mathbf{V}$中 $\mathbb{P}$ 的子集。

## 从关系到真值

::: lemma lem:fnam-star-truth (真理与 ⊩*)
设 $G$ 在 $\mathbb{P}$ 上关于 $M$ 是泛型的，设 $\varphi(\bar{x})$ 是公式，设 $\bar{\tau}$ 是 $M^{\mathbb{P}}$ 中的名称。那么
$$ \varphi(\bar{\tau}_G) \text{ is true in } M[G] \iff p \Vdash^* \varphi(\bar{\tau}) \text{ for some } p \in G . $$ {#eq:fnam-star-truth}
:::

这是本章的技术核心。证明分两部分：先用名称层级的归纳证明相等和成员关系，再用对公式的归纳证明其余公式。两部分用的是同一种方法：从真值推到一个条件时，我们在$M$中构造一个决定此事的稠密集，而$G$与该集合相交。初读时，可以跳过原子情形的第2步，先读否定那一步。

::: proof
本证明中所有条件集合都是从$\Vdash^*$出发，用$M$中的分离公理定义的。所以它们是$M$的元素。“稠密”是绝对的。

*原子公式，第1步。* 设 $\sigma, \tau \in M^{\mathbb{P}}$ 且 $S = \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$。我们假定：只要 $\pi, \rho \in S$，@eq:fnam-star-truth 对 $\pi = \rho$ 成立。我们证明它对 $\pi \in \nu$ 成立，其中 $\pi \in S$，且 $\nu$ 是 $\sigma$ 或 $\tau$。

设 $\pi_G \in \nu_G$。则存在一个条目 $(\rho, r) \in \nu$，满足 $r \in G$ 和 $\pi_G = \rho_G$。由假设，存在某个 $s \in G$ 满足 $s \Vdash^* \pi = \rho$。令 $p \in G$ 为 $r$ 和 $s$ 的一个公共扩展。那么每个 $q \le p$ 均满足 $q \le r$ 和 $q \Vdash^* \pi = \rho$。因此，第2条所述的集合包含所有 $q \le p$，并且 $p \Vdash^* \pi \in \nu$。

现在设 $p \in G$ 和 $p \Vdash^* \pi \in \nu$。满足 $q \le p$ 且对某个项 $(\rho, r) \in \nu$ 有 $q \le r$ 和 $q \Vdash^* \pi = \rho$ 的集合，在 $p$ 之下是稠密的。由 @prop:fpos-dense-below 知，在 $G$ 中存在这样的 $q$。于是 $r \in G$，因为 $q \le r$。所以 $\rho_G \in \nu_G$，且 $\pi_G = \rho_G$ 由假设得出。因此 $\pi_G \in \nu_G$。

*原子公式，第二步。* 在相同的假设下，我们证明 @eq:fnam-star-truth 对于 $\sigma = \tau$ 成立。

设 $p \in G$ 和 $p \Vdash^* \sigma = \tau$。取 $\sigma_G$ 中的一个元素。它是某个 $\pi \in \operatorname{dom}(\sigma)$ 的 $\pi_G$。由第1步，存在某个 $s \in G$ 满足 $s \Vdash^* \pi \in \sigma$。令 $q \in G$ 为 $p$ 和 $s$ 的一个公共扩张。则 $q \Vdash^* \pi \in \sigma$，且由 $q \le p$ 得 $q \Vdash^* \pi \in \tau$。由第1步，得 $\pi_G \in \tau_G$。所以 $\sigma_G \subseteq \tau_G$，同样地，$\tau_G \subseteq \sigma_G$。

现在设 $\sigma_G = \tau_G$。设 $D$ 为满足以下三个性质之一的那些条件 $r$ 组成的集合：

- $r \Vdash^* \sigma = \tau$;
- 存在一个 $\pi \in S$，满足 $r \Vdash^* \pi \in \sigma$ 和 $r \Vdash^* \neg\, \pi \in \tau$；
- 存在一个 $\pi \in S$，满足 $r \Vdash^* \pi \in \tau$ 和 $r \Vdash^* \neg\, \pi \in \sigma$。

集合 $D$ 是稠密的。设 $p \in \mathbb{P}$，并假设 $p \Vdash^* \sigma = \tau$ 不成立。由第1条，存在 $\pi \in S$ 和 $q \le p$，使得 $q$ 恰好满足两个隶属语句中的一个，比如 $q \Vdash^* \pi \in \sigma$。则 $q \Vdash^* \pi \in \tau$ 为假，且由 @lem:fnam-star-rules 的第3部分，存在某个 $r \le q$ 满足 $r \Vdash^* \neg\, \pi \in \tau$。所以 $r \in D$。

由于 $G$ 是泛型的，存在 $r \in G \cap D$。假设 $r$ 具有第二个性质。那么由第1步得 $\pi_G \in \sigma_G = \tau_G$，再由第1步，存在某个 $s \in G$ 满足 $s \Vdash^* \pi \in \tau$。$r$ 与 $s$ 的一个公共扩张同时满足 $\pi \in \tau$ 及其否定，这与 @lem:fnam-star-rules 的第4部分矛盾。同理，第三个性质也不可能。所以 $r \Vdash^* \sigma = \tau$。

*原子公式，所有名称。* 由 @eq:fnam-levels，来自 $S$ 的对的最大层次小于 $(\sigma, \tau)$。因此，第2步通过关于这个最大值的归纳，证明了所有等式的结论。现在，第1步的假设对所有名称都成立。因此，第1步证明了所有语句 $\pi \in \tau$ 的结论：把它用于 $\sigma = \{(\pi, \mathbb{1})\}$ 和 $\tau$，便得 $\pi \in S$。

*否定。* 假设该命题对 $\varphi$ 成立，并把 $\varphi(\bar{\tau})$ 记作 $\varphi$。集合
$$ D = \{p \in \mathbb{P} : p \Vdash^* \varphi \text{ or } p \Vdash^* \neg \varphi\} $$
由 @lem:fnam-star-rules 的第3部分可知它是稠密的。因此，存在某个 $p \in G$ 属于 $D$。$G$ 中任意两个元素不能分别满足 $\varphi$ 和 $\neg \varphi$，因为公共扩张会同时满足两者。因此，在 $G$ 中两种情况恰好出现一种。若 $G$ 中某个元素满足 $p \Vdash^* \varphi$，则 $\varphi$ 在 $M[G]$ 中为真。若没有元素满足，则 $\varphi$ 在 $M[G]$ 中为假。因此，$\neg \varphi$ 在 $M[G]$ 中为真当且仅当存在 $p \in G$ 满足 $p \Vdash^* \neg \varphi$。

合取。如果 $p, q \in G$ 满足 $p \Vdash^* \varphi$ 和 $q \Vdash^* \psi$，则在 $G$ 中的公共扩展满足 $\varphi \wedge \psi$。其逆命题显然成立。

*量词。* 设 $p \in G$ 和 $p \Vdash^* \forall x\, \varphi(x)$。则对每个 $\tau \in M^{\mathbb{P}}$ 都有 $p \Vdash^* \varphi(\tau)$，因此每个 $\varphi(\tau_G)$ 在 $M[G]$ 中为真。$M[G]$ 的所有元素都是这样的值。所以 $\forall x\, \varphi(x)$ 在 $M[G]$ 中为真。反过来，设 $D$ 为满足如下条件的条件 $p$ 组成的集合：或者 $p \Vdash^* \forall x\, \varphi(x)$，或者存在 $\tau \in M^{\mathbb{P}}$ 使 $p \Vdash^* \neg \varphi(\tau)$。它是稠密的：若 $p \Vdash^* \forall x\, \varphi(x)$ 为假，则存在 $\tau$ 使 $p \Vdash^* \varphi(\tau)$ 为假，且存在 $r \le p$ 满足 $r \Vdash^* \neg \varphi(\tau)$。取 $p \in G \cap D$。若 $p \Vdash^* \neg \varphi(\tau)$，则由否定步骤，$\varphi(\tau_G)$ 在 $M[G]$ 中为假。若 $\forall x\, \varphi(x)$ 在 $M[G]$ 中为真，这是不可能的。所以 $p \Vdash^* \forall x\, \varphi(x)$。
:::

回顾证明中在何处用到了 $G$。它是由 $M$ 中的某些稠密集相交的滤子。没有否定步骤中的稠密集 $D$，一个语句可能在 $M[G]$ 中为真，却不由 $G$ 的任何成员强迫。

## 两个定理

::: theorem thm:fnam-truth (扩张中的真)
设 $\varphi(\bar{x})$ 为一个公式，设 $\bar{\tau}$ 是 $M^{\mathbb{P}}$ 中的名称，设 $G$ 在 $\mathbb{P}$ 上关于 $M$ 是泛型的。则 $\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中为真当且仅当存在 $p \in G$ 满足 $p \Vdash \varphi(\bar{\tau})$。
:::

::: theorem thm:fnam-definability (强迫的可定义性)
设 $\varphi(\bar{x})$ 为一个公式。对 ZFC 的每个可数传递模型 $M$，每个强迫偏序 $\mathbb{P} \in M$，每个 $p \in \mathbb{P}$ 以及 $M^{\mathbb{P}}$ 中所有 $\bar{\tau}$，我们有
$$ p \Vdash \varphi(\bar{\tau}) \iff p \Vdash^* \varphi(\bar{\tau}) \text{ is true in } M . $$ {#eq:fnam-definability}
因此，$p$ 与 $\bar{\tau}$ 之间的关系 $p \Vdash \varphi(\bar{\tau})$ 在 $M$ 中由带参数 $\mathbb{P}$ 的公式定义。特别地，$\{p \in \mathbb{P} : p \Vdash \varphi(\bar{\tau})\} \in M$。
:::

两个定理合起来称为**强迫定理**。我们先证明第二个定理。

::: proof
*@thm:fnam-definability的证明。* 设 $p \Vdash^* \varphi(\bar{\tau})$，并设 $G$ 为满足 $p \in G$ 的泛型滤子。由 @lem:fnam-star-truth，$\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中为真。所以 $p \Vdash \varphi(\bar{\tau})$。

现在假设 $p \Vdash^* \varphi(\bar{\tau})$ 不成立。由 @lem:fnam-star-rules 的第3部分，某个 $q \le p$ 满足 $q \Vdash^* \neg \varphi(\bar{\tau})$。由于 $M$ 可数，存在泛型滤子 $G$ 满足 $q \in G$（@cor:fpos-generic-exists）。于是 $p \in G$，且由 @lem:fnam-star-truth，$\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中为假。因此 $p$ 不强迫 $\varphi(\bar{\tau})$。

*@thm:fnam-truth的证明。* 若 $p \in G$ 且 $p \Vdash \varphi(\bar{\tau})$，则由定义，$\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中为真。若 $\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中为真，则由 @lem:fnam-star-truth 得到 $p \in G$ 满足 $p \Vdash^* \varphi(\bar{\tau})$。由 @thm:fnam-definability，我们有 $p \Vdash \varphi(\bar{\tau})$。
:::

从现在开始，我们用$\Vdash$表示这两种关系。

::: corollary cor:fnam-rules (强迫关系的规则)
设 $\varphi, \psi$ 是强迫语言中的语句，其中的名称属于 $M^{\mathbb{P}}$。

1. $p \Vdash \varphi$ 当且仅当 $\{q \le p : q \Vdash \varphi\}$ 在 $p$ 之下是稠密的。
2. $p \Vdash \neg \varphi$ 当且仅当没有 $q \le p$ 强迫 $\varphi$。
3. $p \Vdash \varphi \vee \psi$ 当且仅当强迫 $\varphi$ 或强迫 $\psi$ 的那些 $q \le p$ 组成的集合在 $p$ 之下稠密。
4. $p \Vdash \varphi \to \psi$ 当且仅当每个强迫 $\varphi$ 的 $q \le p$ 也强迫 $\psi$。
5. $p \Vdash \exists x\, \varphi(x)$ 当且仅当存在某个 $\tau \in M^{\mathbb{P}}$ 使 $q \Vdash \varphi(\tau)$ 的那些 $q \le p$ 组成的集合在 $p$ 之下稠密。
6. 每个条件都有一个扩展来决定$\varphi$。
:::

::: proof
由 @thm:fnam-definability，这些就是 @lem:fnam-star-rules 的规则，即 @def:fnam-star 的第3条和 @lem:fnam-star-derived。
:::

::: example ex:fnam-rules-used (不用滤子的证明)
我们再次证明，关于 @ex:fnam-cohen-name 的名称 $\dot{c}$，$\mathbb{1}$ 强迫“$\dot{c}$是无穷的”，这次用规则来证。若 $q \Vdash \tau \in \check{\omega}$，则由 @def:fnam-star 的第2条，对某个 $m \in \omega$ 有 $r \Vdash \tau = \check{m}$ 的那些条件 $r$ 在 $q$ 之下稠密。所以由 @cor:fnam-rules 的规则1，对每个 $m \in \omega$ 只需证明：$\mathbb{1}$ 强迫 $\dot{c}$ 有一个元素 $n \ge m$。由 @cor:fnam-rules 的规则5，我们需要在每个条件 $p$ 之下，找到一个条件 $q$ 和一个数 $n \ge m$，满足 $q \Vdash \check{n} \in \dot{c}$。取 $n \ge m$ 不在 $p$ 的定义域中，并令 $q = p \cup \{(n, 1)\}$。$\dot{c}$ 的条目 $(\check{n}, \{(n, 1)\})$ 给出 $q \Vdash \check{n} \in \dot{c}$。
:::

这类证明在 $M$ 中进行。它们只涉及条件和名称。大多数强迫论证都是这样进行的。

## 一个模式，及其原因

这两个定理并不是单一的定理。对于每一个公式$\varphi$，都有一个相应的定理，其证明遵循$\varphi$的构造。公式“$p \Vdash^* \varphi(\bar{\tau})$”在@eq:fnam-definability中是针对每个$\varphi$的不同公式。

不可能存在一个公式$\Phi(p, \ulcorner \varphi \urcorner, x)$，使得它在$M$中同时适用于所有$\varphi$。考虑偏序集$\{\mathbb{1}\}$。它唯一的滤子是$\{\mathbb{1}\}$，且$M[G] = M$。那么$\mathbb{1} \Vdash \varphi(\check{x})$说明$\varphi(x)$在$M$中为真。因此，$\Phi$就会通过在$M$中的一个公式来定义$M$中的真。这与塔斯基关于真概念的定理相矛盾：@thm:inc-tarski对算术陈述了这一定理，同样的证明也适用于$M$。

对于原子公式，有一个递归定义。这对$\Delta_0$公式合在一起（@exr:fnam-delta-zero）也成立，并且对每个固定的$n$，最多含$n$个量词块的公式也成立。

::: check chk:fnam-theorem
1. 在否定的步骤中，我们究竟在哪里用到$G$与一个稠密集相交？是哪一个稠密集？
2. 设$\mathbb{1}$是$\{\mathbb{1}, a, b\}$上一个滤子的唯一成员。这个滤子不是通用的。找一个带有名称$\{(\emptyset, a)\}$的命题，它对这些值为真，但$\mathbb{1}$不强迫它。
3. 证明@thm:fnam-definability中哪一部分需要$M$是可数的？
4. 设$p \Vdash \varphi \to \psi$，设$q \Vdash \varphi$，其中$q$与$p$相容。$\psi$是否被某个条件强迫？
:::
