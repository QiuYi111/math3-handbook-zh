---
title: 反射原理
---

ZFC 不能证明某个阶段$V_\alpha$是 ZFC 所有公理的模型，除非 ZFC 不一致，论证见第10.5节。但每个在$V$中为真的陈述，在许多阶段中也成立。这就是**反射原理**，我们现在把它讲精确。

::: definition def:cum-reflects (类反射公式)
设$M$为一个类，$\varphi(x_1, \dots, x_n)$为一个公式。称类$M$*反射*公式$\varphi$，如果对所有$a_1, \dots, a_n \in M$，
$$
\varphi^M(a_1, \dots, a_n) \iff \varphi(a_1, \dots, a_n) .
$$ {#eq:cum-reflects}
:::

所以，当对$M$中任取的参数，$\varphi$在$M$中与在$V$中有相同的真值时，就称$M$反射$\varphi$。传递类反射每个量词都有界的公式，如$\exists y \in x$所示。例如，每个$V_\alpha$都反射“$x \subseteq y$”和“$x$是传递的”。阶段$V_{\omega + 1}$不反射“$x$有幂集”：这个公式对$\omega$在$V$中为真，但$\mathcal{P}(\omega)$不在$V_{\omega + 1}$中。

::: theorem thm:cum-reflection (反射原理)
设$\varphi_1, \dots, \varphi_k$为公式。对每个序数$\beta$，存在极限序数$\alpha > \beta$，使得$V_\alpha$反射每个$\varphi_i$。
:::

这是一个模式：对每个有限的公式列表，都有一个 ZF 定理。它不是关于所有公式的单一陈述，而且@cor:cum-not-finite表明它不可能是。

::: proof
我们可以把所有$\varphi_i$的子公式也加入列表，并可以把$\forall$写成$\neg \exists \neg$。所以该列表对子公式封闭，且其中唯一的量词是$\exists$。

对列表中的每个公式$\exists y\, \psi(\bar x, y)$和每个元组$\bar x$，令$f_\psi(\bar x)$为最小的序数$\gamma$，使得如果某个$y$满足$\psi(\bar x, y)$，就有某个$y \in V_\gamma$满足它。它由@thm:cum-foundation-hierarchy保证存在。对序数$\delta$，令$g(\delta)$为大于$\delta$、且对列表中每个$\psi$和每个来自$V_\delta$的元组$\bar x$都大于$f_\psi(\bar x)$的最小序数。它由替换公理保证存在，因为$V_\delta$是集合。令$\beta_0 = \beta$、$\beta_{m+1} = g(\beta_m)$，并令$\alpha = \sup_m \beta_m$。那么$\alpha > \beta$是极限序数。

阶段$V_\alpha$具有这种封闭性质：如果$\bar x \in V_\alpha$，且某个$y$满足$\psi(\bar x, y)$，那么某个$y \in V_\alpha$也满足它。确实，$\bar x$属于某个$V_{\beta_m}$，而见证属于$V_{\beta_{m+1}} \subseteq V_\alpha$。

现在对列表中的公式作归纳，证明@eq:cum-reflects。原子公式在$V_\alpha$和$V$中含义相同，对$\neg$和$\wedge$的步骤是直接的。设$\varphi = \exists y\, \psi$，其中$\bar x \in V_\alpha$。如果$\varphi^{V_\alpha}(\bar x)$，那么某个$y \in V_\alpha$满足$\psi^{V_\alpha}(\bar x, y)$，所以由归纳假设得$\psi(\bar x, y)$，进而得$\varphi(\bar x)$。如果$\varphi(\bar x)$，那么由封闭性质，某个$y \in V_\alpha$满足$\psi(\bar x, y)$，所以由归纳假设得$\psi^{V_\alpha}(\bar x, y)$，进而得$\varphi^{V_\alpha}(\bar x)$。
:::

证明给出的不止一个$\alpha$。每个对所有$\delta < \alpha$都满足$g(\delta) < \alpha$的极限$\alpha$都具有这种封闭性质。这些$\alpha$构成一个类，它在序数中封闭且无界，就像第9章中的俱乐部一样。@fig:cum-reflection画出了这样一个阶段的俱乐部。

::: figure fig:cum-reflection {fig=f3-cum-reflection width=0.85}
公式$\varphi$在一列阶段的俱乐部上被反射。序数向右延伸。证明中的每个序列$\beta_0 < \beta_1 < \beta_2 < \dots$都攀升到某个极限$\alpha$（以颜色标出），并且$V_\alpha$反射$\varphi$。这类阶段的极限也反射$\varphi$。
:::

::: corollary cor:cum-not-finite (ZFC 没有有限的公理组)
如果 ZFC 一致，那么ZFC的有限条定理中没有任何一组能证明 ZFC 的全部公理。
:::

::: proof
假设$\sigma$是 ZFC 中有限条定理的合取，且$\sigma$证明了 ZFC 的每条公理。把@thm:cum-reflection应用到$\sigma$：ZFC 证明某个$V_\alpha$反射$\sigma$。由于$\sigma$为真，ZFC 证明$\sigma$在$V_\alpha$中为真。$\sigma$的模型是 ZFC 的模型，而 ZFC 也证明这一点。因此 ZFC 证明集合$V_\alpha$是 ZFC 的模型，从而证明 ZFC 一致。由@thm:inc-second，ZFC 不一致。
:::

所以，分离和替换这两个公理模式不能换成它们的有限个特例。

::: check chk:cum-reflection
1. $V_\omega$是否反射公式“$x$有一个成员”？它是否反射“存在无限集”？
2. 设$\varphi$为“对每个$x$，集合$x$的幂集存在”。$\varphi$在$V_{\omega + \omega}$中是否成立？$V_{\omega + \omega}$是否反映$\varphi$？
3. 为何@cor:cum-not-finite的证明并未显示ZFC能证明ZFC的一致性？
:::
