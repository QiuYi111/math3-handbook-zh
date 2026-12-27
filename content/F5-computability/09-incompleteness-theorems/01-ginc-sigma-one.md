---
title: Sigma-1 公式
---

F2 显示，$\mathsf{Q}$决定每一个有界句子（@prop:pa-delta-zero-absolute）。一个位于有界公式前面的无界$\exists$仅保留其中一半：当句子为真时，$\mathsf{Q}$能证明该句子。这一半正是本章证明所使用的部分。

::: definition def:ginc-sigma-one ($\Sigma_1$ 公式)
$\mathcal{L}_A$上的一个**$\Sigma_1$公式**是形如$\exists y_1 \cdots \exists y_n \, \varphi$的公式，其中$\varphi$是有界的（@def:pa-delta-zero）。一个$\Pi_1$公式是形如$\forall y_1 \cdots \forall y_n \, \varphi$的公式，其中$\varphi$是有界的。一个关系$R \subseteq \mathbb{N}^k$是$\Sigma_1$的，当它可由某个$\Sigma_1$公式在$\mathfrak{N}$中定义时。
:::

::: lean def:ginc-sigma-one
:::

一个$\Sigma_1$公式的否定等价于一个$\Pi_1$公式。公式$\exists a \, \exists b \, (x = a \cdot a + b \cdot b)$定义了两个平方数之和。它是$\Sigma_1$的，并且也等价于一个有界公式，因为$a$和$b$都不超过$x$。公式$\exists x \, (x \cdot x = \overline{49})$是一个$\Sigma_1$句子。@fig:ginc-sigma-one检查$x = 0, 1, 2, \dots$的各个实例，直到找到见证$7$。

::: figure fig:ginc-sigma-one {fig=f5-ginc-sigma-one width=1.0}
$\Sigma_1$句子可以通过搜索来检验。对于$\exists x \, (x \cdot x = \overline{49})$，有界部分$x \cdot x = \overline{49}$被$x = 0, 1, 2, \dots$逐一判定，搜索在见证$7$处停止。对于$\exists x \, (x \cdot x = \overline{50})$，它永远不会停止。
:::

::: theorem thm:ginc-sigma-one-complete ($\Sigma_1$完备性) {lean="none: Mathlib has no proof system for first order logic"}
每一个在$\mathfrak{N}$中为真的$\Sigma_1$句子，在$\mathsf{Q}$中都可证明。
:::

::: proof
设$\exists y_1 \cdots \exists y_n \, \varphi$成立，且$\varphi$有界。则存在$m_1, \dots, m_n$使得$\mathfrak{N} \models \varphi[m_1, \dots, m_n]$成立。由@prop:pa-delta-zero-absolute得$\mathsf{Q} \vdash \varphi(\bar{m}_1, \dots, \bar{m}_n)$。现在将${\exists}\mathrm{I}$使用$n$次，得到$\mathsf{Q} \vdash \exists y_1 \cdots \exists y_n \, \varphi$。
:::

这个性质称为**$\Sigma_1$-完备性**。因为$\mathfrak{N} \models \mathsf{Q}$成立，所以逆命题也成立：一个$\Sigma_1$句子在$\mathsf{Q}$中可证，当且仅当它为真。对于每个公理一致的$T \supseteq \mathsf{Q}$理论，只要其定理都是真的，情况也一样，例如$\mathsf{PA}$。

没有任何类似的情况适用于 $\Pi_1$ 句子。一个真实的 $\Pi_1$ 句子 $\forall y \, \varphi(y)$ 有无穷多个真实例，每个实例都有证明，但这些证明加在一起并不能构成一个统一的证明。@sec:ginc-halting 表明，每一个具有可枚举公理的自洽理论 $T \supseteq \mathsf{Q}$ 都会遗漏某个真实的句子，而该句子等价于一个 $\Pi_1$ 句子。这种不对称性体现在 @thm:cenum-complement 中：真实的 $\Sigma_1$ 句子是可枚举的，而它们的否定则不会是。

@thm:ginc-sigma-one-complete的证明本身是一个算法。按照配对顺序搜索$(m_1, \dots, m_n)$中的元组，可找到一个见证，而@alg:pa-delta-zero予以确认。包`examples/F5/arith`通过`Search`实现这一过程。对于句子$\exists x \, \exists y \, (x \cdot y = \overline{91} \wedge \bar{1} < x \wedge \bar{1} < y)$，它到达代码为$217$的配对$(13, 7)$。

::: check chk:ginc-sigma-one
1. $\forall x < \bar{5} \, \exists y \, (x + y = \bar{5})$是$\Sigma_1$公式吗？它等价于一个公式吗？
2. $\mathsf{Q}$是否证明了$\exists x \, (S(x) = \bar{3})$？
3. 句子$\exists x \, (S(x) = 0)$是$\Sigma_1$。$\mathsf{Q}$能证明它吗？
:::
