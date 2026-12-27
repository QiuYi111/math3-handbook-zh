---
title: 本章小结
---

- 零对象既是初始对象又是终对象，并且它在任意两个对象之间给出零态射$X \to 0 \to Y$（@def:abc-zero）。带基点的集合、群和模都有零对象，而集合没有。
- 预加范畴的态射构成阿贝尔群，复合是双线性的（@def:abc-preadditive）。双积$A \oplus B$满足五个等式，并且既是积又是余积（@thm:abc-biproduct）。
- 加法范畴是有零对象和双积的预加范畴（@def:abc-additive）。双积之间的态射是矩阵，复合就是矩阵乘法（@prop:abc-matrices）。
- $\ker f$是满足$f k = 0$的万有态射$k$，$\operatorname{coker} f$是它的对偶（@def:abc-kernel）。在预加范畴中，$f$是单态射当且仅当由$f g = 0$推出$g = 0$（@prop:abc-mono-kernel）。
- 阿贝尔范畴是可加的，有核与余核，且每个单态射都是某个核，每个满态射都是某个余核（@def:abc-abelian）。有核与余核的可加范畴是阿贝尔范畴，当且仅当每个$\bar f \colon \operatorname{coim} f \to \operatorname{im} f$都是同构（@thm:abc-coimage-image）。
- 模、有限阿贝尔群，以及取值于阿贝尔范畴的函子范畴都是阿贝尔的（@prop:abc-functor-category）。有限秩自由阿贝尔群是可加的，有核与余核，但不是阿贝尔的（@prop:abc-free-not-abelian）。
- 加法函子是左正合的，指它把每个短正合序列映成左端正合的序列；是右正合的，指所得序列右端正合（@def:abc-exact-functor）。函子$\operatorname{Hom}(A, -)$是左正合的（@thm:abc-hom-left-exact）。右伴随是左正合的，左伴随是右正合的（@prop:abc-adjoint-exact）。
- 五项引理（@thm:abc-five）和蛇引理（@thm:abc-snake）可通过在模中元素上的图追踪得到。蛇引理给出一个连接映射$\delta \colon \ker c \to \operatorname{coker} a$和一个六项精确序列。
- Freyd-Mitchell 定理用一个满且忠实、正合的函子，把每个小阿贝尔范畴嵌入某个模范畴（@thm:abc-freyd-mitchell）。所以元素追踪可以证明每个阿贝尔范畴中的图引理。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A \oplus B$ | 预加范畴中两个对象的双积 | @sec:abc-additive |
| $\ker f$ | 态射$f$的核，即满足$f k = 0$的万有态射$k$ | @sec:abc-kernels |
| $\operatorname{coker} f$ | 态射$f$的余核，即满足$c f = 0$的万有态射$c$ | @sec:abc-kernels |
| $\operatorname{coim} f$ | 态射$f$的余像，即其核的余核 | @sec:abc-abelian |
| $\operatorname{im} f$ | 态射$f$的像，即其余核的核 | @sec:abc-abelian |
