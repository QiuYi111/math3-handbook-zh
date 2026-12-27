---
title: 查塔林不完备定理
---

@thm:kolm-uncomputable的搜索过程可以遍历证明，而不必遍历$g$的值。于是，它表明一个理论只能对小$L$证明$C(x) > L$。

## 算术中的复杂性

集合$\{ (n, L) : C(\mathrm{str}(n)) \le L \}$由@prop:kolm-from-above可知是可枚举的。由@thm:ginc-ce-sigma-one，它可由$\mathcal{L}_A$中一个$\Sigma_1$公式$\eta(u, v)$在$\mathfrak{N}$中定义。我们固定$\eta$，把句子$\neg \eta(\bar{n}, \bar{L})$读作“$C(x) > L$”（其中$x = \mathrm{str}(n)$）。它成立当且仅当$C(x) > L$。

::: theorem thm:kolm-chaitin (查塔林不完备定理) {lean="none: Mathlib has no proof system for first order logic"}
设$T \supseteq \mathsf{Q}$是$\mathcal{L}_A$中一个一致的理论，其公理集合为可枚举集。存在一个数$L_T$，使得$T$不能证明任何形式为$\neg \eta(\bar{n}, \bar{L})$且长度为$L \ge L_T$的句子。然而，对于除有限多个字符串$x$之外的所有字符串，均有$C(x) > L_T$成立。
:::

::: proof
首先，$T$的每条定理$\neg \eta(\bar{n}, \bar{L})$都为真。如果它为假，$\eta(\bar{n}, \bar{L})$就是真的$\Sigma_1$句子，那么$\mathsf{Q}$能证明它（@thm:ginc-sigma-one-complete），$T$也能证明它。于是$T$就不一致了。

$T$的定理构成一个可枚举集（@thm:cenum-theories）。设$M_T$是机器：输入$p$时，设$L = \mathrm{num}(p)$，列出$T$的定理，并在遇到第一个满足$m \ge L$的定理$\neg \eta(\bar{n}, \bar{m})$时停机。它打印$\mathrm{str}(n)$。设$c_T = c_{M_T}$是@thm:kolm-invariance的常数，设$L_T$是满足$L \ge \log_2(L + 1) + c_T$的最小$L$。

假设$T$证明了某个满足$m \ge L_T$的$\neg \eta(\bar{n}, \bar{m})$。那么$M_T$在$\mathrm{str}(L_T)$上停机，打印出字符串$x$，而$T$证明了该字符串满足$m' \ge L_T$的$C(x) > m'$。由第一段，$C(x) > m' \ge L_T$。但是
$$ C(x) \le C_{M_T}(x) + c_T \le |\mathrm{str}(L_T)| + c_T \le \log_2(L_T + 1) + c_T \le L_T , $$
矛盾。最后，至多有 $2^{L_T + 1} - 1$ 个字符串具有 $C(x) \le L_T$，因为每个字符串的描述长度至多为 $L_T$。
:::

@fig:kolm-chaitin画出这个定理。对于每一个长度$n$，值$C(x)$位于直线$n + c$上或其下方，其中超过一半的值位于$n - 1$及以上（@thm:kolm-incompressible与$c = 1$）。关于$C$的$T$定理全部位于直线$L_T$之下，而$C$的数值则持续上升。

::: figure fig:kolm-chaitin {fig=f5-kolm-chaitin width=0.9}
$C(x)$关于$n = |x|$的取值。它们位于直线$n + c$上或在其下方，而每种长度的字符串中，超过一半位于直线$n - 1$上或在其上方。一致的可枚举理论$T \supseteq \mathsf{Q}$只在直线$L_T$下方才能证明“$C(x) > L$”。在直线上方，每条真陈述“$C(x) > L_T$”在$T$中都无法证明。
:::

## 两种不完备性

克莱尼定理（@thm:ginc-undecidable）表明，每个这样的$T$都有句子无法判定。柴廷定理给出一整族@chaitin1974：对所有但有限多个$x$，真$\Pi_1$句子“$C(x) > L_T$”全都不可证明。所以$T$不能证明任何长度为$L_T + 1$或更长的字符串不可压缩。

第 9 章中克莱尼的证明从第 8 章的递归不可分离集出发（@thm:cenum-inseparable），而柴廷的证明从贝里悖论出发。不应把$L_T$理解为$T$公理中的确切信息。它取决于$U$、取决于$\eta$，还取决于列出定理的程序。

::: check chk:kolm-chaitin
1. 证明中在哪一步使用了$T$包含$\mathsf{Q}$？
2. 当$L_T > 3$时，$T$能否对某个$x$证明$C(x) > 3$？
3. $M_T$寻找一个字符串，$T$证明其复杂度高于$L_T$。为何这不会使$T$不一致？
:::
