---
title: 本章小结
---

- 相对化$\varphi^M$以$M$（@def:absm-relativization）限制$\varphi$中的每一个量词。对于一个集合$M$和一个公式，它与在$(M, \in)$（@lem:absm-two-readings）中的满足一致。对于一个真类，“$M$是ZFC的一个模型”是一个模式。
- 如果一个理论$T$证明了一个类$N$非空且满足$S$的每一个公理，那么$S$中的矛盾将导致$T$（@thm:absm-relative-consistency）中的矛盾。
- 在传递类中，扩展性与基础性成立。其他每个公理都询问某些集合是否属于该类（@prop:absm-axiom-tests）。
- 对于正则不可数基数$\kappa$，$H(\kappa)$是缺少幂集公理的ZFC的模型（@thm:absm-h-kappa）。当且仅当$\kappa$是不可达基数时，它是ZFC的模型（@prop:absm-h-kappa-power）。
- $\Delta_0$公式对传递类是绝对的（@thm:absm-delta-zero）。$\Sigma_1$公式向上，$\Pi_1$公式向下（@cor:absm-sigma-one）。“是基数”、“是不可数的”和“是幂集”不是绝对的。
- 如果一个递归的每一步都是绝对的，那么这个递归对于缺少幂集公理的ZF的传递模型是绝对的（@thm:absm-recursion）。秩、序数算术、$V_\omega$、满足关系（@prop:absm-recursive-notions）和良基性（@prop:absm-well-founded）都是绝对的。
- 不使用基础公理时，良基集合的类$\mathrm{WF}$满足ZF的所有公理（@thm:absm-wf）。所以基础公理相对于其他公理是相容的。
- 对于每一个有限的ZFC定理列表，都存在一个可数的传递模型：反射、一个可数的子模型、坍缩（@thm:absm-ctm）。它遗漏了一个实数，且其$\omega_1$是可数的（@ex:absm-two-views，@prop:absm-height）。
- 对于可数的$X \preccurlyeq H(\theta)$，集合$X \cap \omega_1$是一个序数，且这些序数中包含一个闭无界集（@prop:absm-submodels）。
- 一个程序评估有限传递集中的每一个公式（@alg:absm-evaluate）。$V_4$有4131个传递子集。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varphi^M$ | 所有量词均被$M$所限制的公式 | @sec:absm-relativization |
| $\mathbf{V}$ | 所有集合的类 | @sec:absm-relativization |
| $\mathbf{Ord}$ | 所有序数的集合 | @sec:absm-relativization |
| $\ulcorner \varphi \urcorner$ | 公式$\varphi$的代码 | @sec:absm-relativization |
| $\operatorname{TC}(x)$ | $x$的传递闭包 | @sec:absm-axioms |
| $H(\kappa)$ | 具有继承基数小于 $\kappa$ 的集合的集合 | @sec:absm-axioms |
| $\mathrm{WF}$ | 好基础集合类 | @sec:absm-well-founded-sets |
| $\omega_1^M$ | $M$ 所称的不可数的最小序数 | @sec:absm-ctm |
| $X \preccurlyeq Y$ | $X$是$Y$的一个初等子模型 | @sec:absm-elementary-submodels |
| $\delta_X$ | 有序数 $X \cap \omega_1$ | @sec:absm-elementary-submodels |
