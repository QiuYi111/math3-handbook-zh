---
title: 本章小结
---

- 同态是一个满足$\varphi(ab) = \varphi(a)\varphi(b)$（@def:hom-homomorphism）的映射。它把$e$映到$e$，并把逆元映到逆元。例子有$\det$、$\operatorname{sgn}$、$\exp$、模$n$约化和$k \mapsto g^k$。
- 同态的核与像都是子群。$\varphi$的纤维是核的陪集，所以$\varphi$是一一的，当且仅当它的核是$\{e\}$；并且对有限群$G$，有$|G| = |\ker \varphi| \cdot |\operatorname{im} \varphi|$。
- 自同构是$G$到自身的同构，并且$\operatorname{Aut}(\mathbb{Z}/n) \cong U(n)$。共轭$c_g(x) = gxg^{-1}$是自同构，且$g \mapsto c_g$是同态，其核是中心$Z(G)$，像是$\operatorname{Inn}(G)$。
- 子群$N$是正规的，当$gNg^{-1} = N$对所有$g$成立时，或者当它的左陪集与右陪集相等时。核、中心和指数为2的子群都是正规的。正规子群的子群未必是正规的。只需检验生成元即可（@alg:hom-normal-test）。
- 对于正规子群$N$，陪集构成商群$G/N$，其中$(aN)(bN) = abN$；只有当$N$是正规的时，这条规则才有定义。正规子群恰好是核。
- 第一个同构定理：$G/\ker \varphi \cong \operatorname{im} \varphi$（@thm:hom-first-isomorphism）。所以$\mathbb{R}/\mathbb{Z}$是圆群，$\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$，$S_n/A_n$的阶为2，每一个循环群都是$\mathbb{Z}$或$\mathbb{Z}/m$。
- 第二定理：$HN/N \cong H/(H \cap N)$，所以$S_4/V \cong S_3$。第三定理：$(G/K)/(N/K) \cong G/N$。对应关系：$G/N$的子群与包含$N$的$G$的子群之间存在对应，保持包含关系、指数和正规性。
- 交换子子群$G'$由交换子$[a, b] = aba^{-1}b^{-1}$生成。它是一个正规子群，$G/N$是阿贝尔群当且仅当$G' \subseteq N$，且$G/G'$是最大的阿贝尔商群。
- A2 中的商空间就是向量空间加法群的商群，同时保留标量。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ker \varphi$ | 同态的核 | @sec:hom-homomorphisms |
| $\operatorname{im} \varphi$ | 同态的像 | @sec:hom-homomorphisms |
| $\operatorname{Aut}(G)$ | $G$的自同构 | @sec:hom-automorphisms |
| $c_g$ | 由$g$实现的共轭，映射$x \mapsto g x g^{-1}$ | @sec:hom-automorphisms |
| $\operatorname{Inn}(G)$ | $G$的内自同构 | @sec:hom-automorphisms |
| $Z(G)$ | $G$的中心 | @sec:hom-automorphisms |
| $N \trianglelefteq G$ | $N$是$G$的正规子群 | @sec:hom-normal |
| $G/N$ | 商群 $G$ 由正规子群 $N$ 构成 | @sec:hom-quotients |
| $[a, b]$ | 交换子$a b a^{-1} b^{-1}$ | @sec:hom-abelianization |
| $G'$ | $G$的交换子群 | @sec:hom-abelianization |
