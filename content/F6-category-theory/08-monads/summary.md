---
title: 本章小结
---

- 在$\mathsf{Set}$上，列表单子、maybe 单子、幂集单子和作用单子都各有单位$\eta$和乘法$\mu$，它们满足单位律和结合律（@sec:mnd-examples，@def:mnd-monad）。余单子是其对偶。
- 偏序集上的单子就是闭包算子，因此空间的 Kuratowski 闭包是一个单子（@prop:mnd-closure-operator）。每个伴随$F \dashv G$都给出单子$G F$和余单子$F G$（@thm:mnd-from-adjunction）。
- $T$的代数是一个映射$a \colon T(X) \to X$，满足$a \circ \eta = 1$和$a \circ \mu = a \circ T(a)$（@def:mnd-algebra）。列表代数是幺半群（@thm:mnd-list-monoids），幂集代数是完备格（@prop:mnd-power-set-algebras）。
- Kleisli 范畴的态射是$X \to T(Y)$（@def:mnd-kleisli）。对 maybe 单子，它是部分函数的范畴（@prop:mnd-maybe-partial）；对幂集单子，它是关系的范畴。
- 每个单子都来自 Eilenberg–Moore 伴随和 Kleisli 伴随（@thm:mnd-eilenberg-moore）。在具有单子$T$的伴随中，由比较函子（@thm:mnd-initial-terminal）可知，Kleisli 伴随是初始的，Eilenberg–Moore 伴随是终端的。
- 分裂余等化子被每个函子保持（@def:mnd-split-coequalizer）。Beck 定理：一个右伴随是单子的，当且仅当它创造那些被它送到分裂余等化子的对的余等化子（@thm:mnd-beck）。群、交换环和模在$\mathsf{Set}$上方是单子的（@prop:mnd-grp-monadic），而空间不是（@prop:mnd-top-not-monadic）。
- 超滤子在$\mathsf{Set}$上构成一个单子$\beta$，对有限$X$有$\beta X = X$。它的代数是紧豪斯多夫空间（@thm:mnd-manes）。
- 带副作用的程序就是 Kleisli 态射，而 bind 就是 Kleisli 复合（@sec:mnd-programs）。状态单子来自指数伴随。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{C}_T$ | 范畴$\mathcal{C}$上单子$T$的 Kleisli 范畴 | @sec:mnd-kleisli |
| $\mathcal{C}^T$ | 范畴$\mathcal{C}$上单子$T$的代数构成的 Eilenberg–Moore 范畴 | @sec:mnd-kleisli |
