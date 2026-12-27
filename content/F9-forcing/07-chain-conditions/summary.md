---
title: 本章小结
---

- 若$\mathbb{P}$具有$\theta$-cc且$\theta$是正则的，则每个新函数在$M$中都可以被大小小于$\theta$的集合覆盖（@lem:pcar-approximation）。因此从$\theta$起的基数和共尾性都得以保持（@thm:pcar-cc）。
- 设$|\alpha|^{<\kappa} < \theta$对所有$\alpha < \theta$成立，其中$\theta > \kappa$是正则基数。则$\theta$个大小小于$\kappa$的集合中包含一个大小为$\theta$的Δ系统（@thm:pcar-delta-system）。因此$\operatorname{Fn}(I, J, \kappa)$具有$(|J|^{<\kappa})^+$-cc（@cor:pcar-fn）。
- 一个$\kappa$-闭的偏序集不添加定义在小于$\kappa$的序数上的新函数，并且保持到$\kappa$为止的基数不变（@thm:pcar-closed）。为此，只需该偏序集是$\kappa$-分配的（@prop:pcar-distributive）。
- 若$2^{<\kappa} = \kappa$和$\lambda^\kappa = \lambda$，则$\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$使$2^\kappa = \lambda$成立，并保持所有基数（@thm:pcar-add-subsets）。
- 用$\mathbb{P} \times \mathbb{Q}$强制，等同于先以$\mathbb{P}$在$M$上强制、再以$\mathbb{Q}$在$M[G]$上强制，两种顺序都可以（@thm:pcar-product）。
- Knaster性质在有限积下保持（@prop:pcar-knaster）。ccc性质则不然：正常Suslin树的平方不具有该性质（@prop:pcar-suslin-square）。
- 在GCH下，将$\lambda$坍缩到$\kappa$会消去高于$\kappa$、到$\lambda$或$\lambda^+$为止的基数（@prop:pcar-collapse）。Lévy坍缩使不可达基数$\theta$成为$\kappa$的后继（@thm:pcar-levy-collapse）。
- 称一个偏序集是恰当的，如果对可数子模型存在主条件（@def:pcar-proper）。具有ccc的偏序集和$\sigma$-闭偏序集都是恰当的，恰当偏序集保持$\omega_1$，也保持$\omega_1$的平稳子集（@thm:pcar-proper）。
- 对于平稳的$S \subseteq \omega_1$，偏序集$\mathbb{C}_S$在$S$中添加一个闭无界集，且不添加新的实数（@thm:pcar-club-shooting）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\theta$-cc | 每个反链的大小小于 $\theta$ | @sec:pcar-chain-condition |
| $\lambda^{<\kappa}$ | $\lambda^\mu$对所有基数$\mu < \kappa$的上确界 | @sec:pcar-delta-system |
| $\mathbb{P} \times \mathbb{Q}$ | 两个偏序集的乘积 | @sec:pcar-product |
| $G \times H$ | 乘积上的脱殊滤子，由其两部分给出 | @sec:pcar-product |
| $\mathbb{P}_T$ | 一棵树 $T$ 作为偏序集，其中较高节点更强 | @sec:pcar-knaster |
| $\operatorname{Col}(\kappa, {<}\theta)$ | 将所有小于$\theta$的序数坍缩到$\kappa$的Lévy坍缩 | @sec:pcar-collapse |
| $\delta_X$ | 可数初等子模型 $X$ 的序数 $X \cap \omega_1$ | @sec:pcar-proper |
| $\mathbb{C}_S$ | $S$的所有带最大元的可数闭子集构成的偏序集 | @sec:pcar-proper |
