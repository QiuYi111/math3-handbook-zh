---
title: 本章小结
---

- 保持极限的函子不一定有左伴随函子。从$\mathsf{Ord}^{\mathrm{op}}$到只有一个对象的范畴的函子，以及完备布尔代数的遗忘函子，因大小问题而失败（@sec:aft-question，@thm:aft-gaifman-hales）。
- 一个具有弱初始集合的完备范畴具有初始对象，通过一个积和一个联合等化子（@thm:aft-initial）。一个小的完备范畴是一个偏序集（@thm:aft-freyd-preorder）。
- 一个左伴随在 $X$ 中是逗号范畴 $(X \downarrow G)$ (@lem:aft-comma-initial) 的初始对象，当 $G$ 保持极限时该逗号范畴是完备的 (@lem:aft-comma-complete)。
- 一般伴随函子定理：从一个完备范畴出发的函子具有左伴随，当且仅当它保持极限并满足解集条件（@thm:aft-general）。对于偏序集，这对应于公式@alg:aft-poset。
- 生成对象大小的上界给出了解集。这得到了自由群、阿贝尔化和自由模（@prop:aft-free-group，@prop:aft-abelianization），以及通过在豪斯多夫空间中具有稠密集$D$时的上界$2^{2^{|D|}}$所得到的石-Čech紧化（@prop:aft-stone-cech）。
- 一个完备且幂有良好定义的范畴，若有一个余分离集，则存在初始对象（@lem:aft-special-initial）。由此可得特殊伴随函子定理：从这样的范畴出发的函子有左伴随，当且仅当它保持极限（@thm:aft-special）。区间$[0, 1]$是紧豪斯多夫空间的余分离子，而群没有余分离集（@prop:aft-grp-no-coseparator）。
- 从完备范畴到$\mathsf{Set}$的函子是可表示的，当且仅当它保持极限，并且在一点处有解集（@thm:aft-representable）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(X \downarrow G)$ | 公共范畴，即从$X$到函子$G$值的态射 | @sec:aft-general |
| $\operatorname{Sub}(X)$ | 一个对象的子对象 $X$ | @sec:aft-special |
