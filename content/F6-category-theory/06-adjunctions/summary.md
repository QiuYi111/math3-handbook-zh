---
title: 本章小结
---

- 在 $S$ 上的自由群由同态 $F(S) \to G$ 与映射 $S \to U(G)$ 之间的双射所刻画，该双射在 $S$ 和 $G$（@prop:adj-free-group）中是自然的。自由阿贝尔群、自由模和多项式环具有相同的结构（@ex:adj-free-three）。
- 一个伴随 $F \dashv G$ 是一个双射 $\mathcal{D}(F(X), Y) \cong \mathcal{C}(X, G(Y))$，在 $X$ 和 $Y$ 上自然（@def:adj-adjunction）。$F$ 是左伴随，$G$ 是右伴随。
- 单位$\eta \colon 1 \Rightarrow G F$和余单位$\varepsilon \colon F G \Rightarrow 1$满足三角恒等式，这样的配对决定了伴随结构（@thm:adj-unit-counit）。左伴随物存在当且仅当每个对象都有到$G$的万有箭头（@thm:adj-universal-arrows）。
- 阿贝尔化、群环、离散空间与非离散空间、余积与积、指数以及子集的直接像与逆像都是伴随（@prop:adj-abelianization，@prop:adj-discrete-indiscrete，@prop:adj-exponential）。
- 一个反射子范畴是满子范畴，其包含函子具有左伴随（@def:adj-reflective）。右伴随是忠实的，当且仅当余单位是同构（@thm:adj-reflective）。阿贝尔群、无挠群、豪斯多夫空间和紧豪斯多夫空间都是反射的（@prop:adj-hausdorff，@prop:adj-stone-cech），但域在交换环中不是反射的。
- 伴随是唯一到一个唯一的自然同构（@thm:adj-unique），且伴随可以组合（@prop:adj-compose）。右伴随保持极限，左伴随保持余极限（@thm:adj-preserves-limits）。因此，忘却函子$\mathsf{Grp} \to \mathsf{Set}$没有右伴随，自由群函子没有左伴随。
- 格连接是偏序集之间的伴随关系（@def:adj-galois）。其闭包算子$g \circ f$具有闭元素，这些闭元素对应于另一侧的闭元素（@prop:adj-galois-closure）。在完备格之间，单调映射恰好当它保持所有最大下界时才有下伴随（@prop:adj-galois-meets）。取整函数、子集的像以及库拉托夫斯基闭包都是例子。
- 每一个等价关系都是某个伴随等价关系的一部分（@thm:adj-adjoint-equivalence），每一个伴随关系在单位和余单位为同构的对象上限制为一个等价关系（@prop:adj-fixed）。标量扩张是左伴随于标量限制。
- 包`galois`计算有限偏序集之间单调映射的下伴随与上伴随，以及伽罗瓦连接的闭元素。它还检验有限范畴之间伴随的三角恒等式（@alg:adj-galois、@alg:adj-triangles）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F \dashv G$ | $F$是$G$的左伴随 | @sec:adj-definition |
| $\eta$ | 自然变换，从恒等函子到 $G F$ | @sec:adj-definition |
| $\varepsilon$ | 伴随关系的余单位，从 $F G$ 到恒等映射的自然变换 | @sec:adj-definition |
| $G^{\mathrm{ab}}$ | 一个群的阿贝尔化 $G$，对其换位子子群的商群 | @sec:adj-gallery |
| $\mathbb{Z}[G]$ | 一个群的群环 $G$ | @sec:adj-gallery |
| $R^{\times}$ | 环的单位群 $R$ | @sec:adj-gallery |
| $\Delta$ | 从一个范畴到其与自身乘积的对角函子 | @sec:adj-gallery |
| $Z^Y$ | 从$Y$到$Z$的映射集合 | @sec:adj-gallery |
| $f_\ast$ | 映射下子集的直接像 $f$ | @sec:adj-gallery |
| $f^\ast$ | 映射下子集的逆像 $f$ | @sec:adj-gallery |
| $\forall_f$ | 反像的右伴随，即全体纤维落入某个子集的点的集合 | @sec:adj-gallery |
| $\beta X$ | 一个空间的石-Čech紧化 $X$ | @sec:adj-reflective |
| $\lfloor r \rfloor$ | 实数$r$的下取整，即不超过$r$的最大整数 | @sec:adj-galois |
