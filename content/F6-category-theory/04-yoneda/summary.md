---
title: 本章小结
---

- 凯莱定理指出，一个群可以通过其左乘法来确定，这些左乘法是与右乘法可交换的双射（@thm:yon-cayley）。偏序集中的一个元素由其下集来确定（@prop:yon-down-sets）。杨格引理是范畴论中对每个范畴的相同陈述。
- 在$\mathcal{C}$上的预层是函子$\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$（@def:yon-presheaf），当它与一个同态函子$\operatorname{Hom}(-, X)$（@def:yon-representable）自然同构时称为可表的。子集由$\{0, 1\}$（@prop:yon-power-set）表示，开集由西尔皮尼克空间（@prop:yon-sierpinski）表示，交换环的单位由$\mathbb{Z}[x, x^{-1}]$（@prop:yon-ring-units）表示。
- 耶纳达引理：自然变换 $\operatorname{Hom}(-, X) \Rightarrow F$ 与 $F(X)$ 的元素通过 $\alpha \mapsto \alpha_X(1_X)$ 相匹配，具有逆变换 $x \mapsto (f \mapsto F(f)(x))$，且该双射在 $X$ 和 $F$ 上是自然的（@thm:yon-lemma）。协变形式适用于函子 $\mathcal{C} \to \mathsf{Set}$（@cor:yon-covariant）。
- 兰兰嵌入$\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$是忠实且满射的（@thm:yon-embedding）。所以$X \cong Y$当且仅当$\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, Y)$（@cor:yon-iso），且每一个小范畴都等价于一个预层范畴的满子范畴。
- $F$的泛元素是一个对$(A, a)$，其中$a \in F(A)$，使得$F$的每个元素都恰好对唯一的$f$是$F(f)(a)$（@def:yon-universal-element）。泛元素就是表示（@prop:yon-universal）。自由群、多项式环、分式域、商环、张量积、积与商空间都是泛元素（@ex:yon-universal），同一函子的两个泛元素恰好由一个同构相连（@thm:yon-unique）。
- 范畴 $\operatorname{el}(F)$ 的对象是配对 $(X, x)$ 与 $x \in F(X)$（记为 @def:yon-elements）。它的终对象是 $F$ 的 universal 元素，因此 $F$ 可表示当且仅当 $\operatorname{el}(F)$ 有终对象（记为 @thm:yon-elements）。对于群作用，它就是作用群oids。
- 在有限范畴上，包`yoneda`检查层，通过搜索列出自然变换，并构建元素范畴，其测试对随机图检查@thm:yon-lemma和@thm:yon-elements。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Nat}(F, G)$ | 从函子 $F$ 到函子 $G$ 的自然变换集合 | @sec:yon-representable |
| $\mathsf{y}$ | 兰兰将一个范畴$\mathcal{C}$嵌入到$\mathcal{C}$上的预层中 | @sec:yon-embedding |
| $\mathord{\downarrow} x$ | 元素$x$在偏序集中的下集，即所有$y$中满足$y \le x$的元素构成的集合 | @sec:yon-cayley |
| $\operatorname{el}(F)$ | 群上函子的元素范畴 $F$ | @sec:yon-elements |
