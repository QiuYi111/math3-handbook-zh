---
title: 本章小结
---

- 子模$I^nM$是$M$在$I$-进拓扑下的$0$的邻域。它恰好是Hausdorff当且仅当$\bigcap I^nM = 0$。所有稳定的$I$-滤引给出这种拓扑，且它们相差一个有界平移（@prop:acmp-same-topology）。
- 完备化 $\hat{M} = \varprojlim M/I^nM$ 由相容序列组成。$k[x]$ 在 $(x)$ 处的完备化是 $k[[x]]$（@prop:acmp-power-series），$\mathbb{Z}$ 在 $(p)$ 处的完备化是 $\mathbb{Z}_p$。
- 若$I$是有限生成的，则$\hat{M}$是完备的且$\hat{M}/I^n\hat{M} \cong M/I^nM$（@prop:acmp-complete）。在极大理想处的完备化是一个局部环，其剩余域相同（@prop:acmp-local）。
- 在诺特环上，Rees 代数是诺特环（@prop:acmp-rees-noetherian）。因此当 $N \subseteq M$ 中 $M$ 有限生成时，对所有 $n \ge c$ 都有 $N \cap I^nM = I^{n-c}(N \cap I^cM)$（@thm:acmp-artin-rees）。
- 在诺特环上，完备化对有限生成模是正合的（@thm:acmp-exact），并且有 $\hat{A} \otimes_A M \cong \hat{M}$（@prop:acmp-tensor）。
- 诺特环的完备化仍是诺特环（@thm:acmp-noetherian），它上的幂级数环也是诺特环（@cor:acmp-power-series）。
- 对于在诺特环上 finitely generated 的 $M$，$\bigcap I^nM$ 被某个 $1 - r$ 杀死，且满足 $r \in I$。当 $I$ 位于雅各布森极大理想中时，它是 $0$；在域中当 $\bigcap I^n = 0$ 满足 $I \neq A$（@thm:acmp-krull-intersection）时也是如此。因此，诺特局部环可以嵌入其完备化（@cor:acmp-embeds）。若去掉诺特环假设，则这一结论可能不成立（@ex:acmp-roots-of-x）。
- 在完备局部环中，模$\mathfrak{m}$的单根恰好提升为一个根（@prop:acmp-hensel）。牛顿法每一步都将正确数字的位数加倍（@alg:acmp-newton）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat{A}$, $\hat{M}$ | 一个环和一个模的$I$-进完备化 | @sec:acmp-completion |
| $\mathbb{Z}_p$ | $p$进制整数环 | @sec:acmp-completion |
| $k[[x]]$ | 环 $k$ 上的幂级数环 | @sec:acmp-opening |
| $A[[x_1, \dots, x_n]]$ | 环 $A$ 上的幂级数环 | @sec:acmp-completion |
| $A[It]$ | 理想的雷斯代数 $I$ | @sec:acmp-artin-rees |
| $\operatorname{gr}_I(A)$ | 相伴分次环 $\bigoplus I^n/I^{n+1}$ | @sec:acmp-noetherian |
| $\operatorname{in}(f)$ | 元素的初始形式 $f$ | @sec:acmp-noetherian |
