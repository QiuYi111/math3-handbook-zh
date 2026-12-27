---
title: 可表示性
---

F2 曾断言每个可计算函数都在$\mathsf{Q}$中可表示（@prop:inc-representability），并以此建立了对角线引理。本节证明这一断言。图的一个$\Sigma_1$定义是不够的：$\mathsf{Q}$证明了对正确的$m$有$\mathrm{Graph}_P(\bar{n}, \bar{m})$，但它还必须排除所有其他的$y$，包括非标准模型中的元素。窍门是求最小的见证，而为此$\mathsf{Q}$必须把一个元素与一个数码作比较。

用$x \preceq y$记公式$\exists v \, (v + x = y)$。在$\mathfrak{N}$中，它表示$x \leq y$。变量$v$位于左边，而@def:pa-robinson的公理 Q4 和 Q5 可以在右边用一个数项来运算：对每个$n$，$\mathsf{Q} \vdash a + \bar{n} = S^n(a)$都在该理论之外通过对$n$归纳来证明。

::: lemma lem:ginc-order (与数字的比较) {lean="none: Mathlib has no proof system for first order logic"}
对每一个$n \in \mathbb{N}$：

1. $\mathsf{Q} \vdash x \preceq \bar{n} \to (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \bar{n})$;
2. $\mathsf{Q} \vdash x \preceq \bar{n} \vee \bar{n} \preceq x$.
:::

::: proof
在$\mathsf{Q}$的模型中讨论，对$n$进行归纳。在第1部分中令$n = 0$，设$v + x = 0$。若$x \neq 0$，则由Q3得$x = S(u)$，由Q5和Q1得$v + S(u) = S(v + u) \neq 0$。对于归纳步骤，设$v + x = S(\bar{n})$。若$x = 0$，则已完成。否则$x = S(u)$，因此由Q2得$S(v + u) = S(\bar{n})$和$v + u = \bar{n}$。由归纳假设，$u$是$\bar{0}, \dots, \bar{n}$之一，故$x$是$\bar{1}, \dots, \overline{n + 1}$之一。

在第2部分中令$n = 0$，由Q4得$x + 0 = x$，所以$\bar{0} \preceq x$。对于归纳步骤，假设$x \preceq \bar{n}$。则由第1部分，$x = \bar{k}$对某个$k \leq n$成立，且由@prop:pa-numerals得$\overline{n + 1 - k} + \bar{k} = \overline{n + 1}$。否则$v + \bar{n} = x$。若$v = 0$，则$x = \bar{n}$且$\bar{1} + x = \overline{n + 1}$。若$v = S(u)$，则$x = S^{n+1}(u) = u + \overline{n + 1}$，所以$\overline{n + 1} \preceq x$。
:::

::: theorem thm:ginc-representability (可表性定理) {lean="none: Mathlib has no proof system for first order logic"}
每一个可计算函数$f : \mathbb{N}^k \to \mathbb{N}$均可在$\mathsf{Q}$中表示，每一个可判定集合$R \subseteq \mathbb{N}^k$（@def:inc-representable）也是如此。
:::

::: proof
取$k = 1$；更多的输入不会改变结论。由@prop:ginc-graph，$f(n) = m$成立当且仅当对某个有界的$\varphi(x, y, c, d, t)$，$\mathfrak{N} \models \exists c \, \exists d \, \exists t \, \varphi[n, m]$成立。设$\theta(x, y, w)$为
$$ y < S(w) \wedge \exists c < S(w) \, \exists d < S(w) \, \exists t < S(w) \; \varphi(x, y, c, d, t) . $$
它是有界的，且当 $\theta(n, m, w)$ 对某个 $w$ 成立，并且对所有更大的 $w$ 成立时，恰好满足 $f(n) = m$。设
$$ \psi(x, y) = \exists w \, \bigl( \theta(x, y, w) \wedge \forall z \, (z \preceq w \to \forall u \, (\theta(x, u, z) \to u = y)) \bigr) . $$
固定$n$，令$m = f(n)$，并令$w_0$满足$\theta(n, m, w_0)$。

首先，$\mathsf{Q} \vdash \psi(\bar{n}, \bar{m})$成立，证人为$\bar{w}_0$。句子$\theta(\bar{n}, \bar{m}, \bar{w}_0)$为真且有界，所以$\mathsf{Q}$证明了它（@prop:pa-delta-zero-absolute）。若$z \preceq \bar{w}_0$，则由@lem:ginc-order得$z = \bar{j}$，证人为$j \leq w_0$。若$\theta(\bar{n}, u, \bar{j})$，则$u < S(\bar{j})$，所以由@prop:pa-numerals得$u = \bar{l}$，证人为$l \leq j$。对于$l \neq m$，有界句子$\theta(\bar{n}, \bar{l}, \bar{j})$为假，$\mathsf{Q}$否定了它。所以$u = \bar{m}$。

其次，$\mathsf{Q} \vdash \forall y \, (\psi(\bar{n}, y) \to y = \bar{m})$。设$\psi(\bar{n}, b)$在$\mathsf{Q}$的一个模型中成立，证人为$a$。由@lem:ginc-order，$\bar{w}_0 \preceq a$或$a \preceq \bar{w}_0$。在第一种情形下，取$z = \bar{w}_0$和$u = \bar{m}$：则$\bar{m} = b$。在第二种情形下，$a = \bar{j}$对某个$j \leq w_0$成立。则$\theta(\bar{n}, b, \bar{j})$给出$b = \bar{l}$，证人为$l \leq j$，且$\theta(\bar{n}, \bar{l}, \bar{j})$为真，所以$l = m$。

对于可判定的$R$，设$\psi$表示其指示函数$\chi_R$。则$\psi(x, \bar{1})$表示$R$，因为$\mathsf{Q} \vdash \bar{0} \neq \bar{1}$。
:::

所以 F2 的对角线引理（@thm:inc-diagonal）及其上的一切，如今都建立在证明之上。公式$\psi$已包含下一节的思想。它要求一个其下方没有竞争者的证人，而@lem:ginc-order让$\mathsf{Q}$能够比较两者。

对于部分可计算函数，同样的$\psi$给出的结论更少。当$f(n)$未定义时，$\mathsf{Q}$证明不了任何$\psi(\bar{n}, \bar{m})$，但也不必反驳它们。

::: check chk:ginc-representability
1. 为什么$\mathsf{Q}$能证明$a + \bar{2} = S(S(a))$？同样的证明需要什么才能证明$\bar{2} + a$？
2. 在证明中，为什么$\theta$包含合取式$y < S(w)$？
3. 用@lem:ginc-order证明$\mathsf{Q} \vdash x \preceq \bar{2} \vee \bar{3} \preceq x$。
:::
