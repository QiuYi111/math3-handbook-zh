---
title: 范畴等价
---

## 范畴等价 {#sec:mrt-link-f6 link=F6}

本选学节把莫里塔理论与F6的范畴等价联系起来（@def:eqv-equivalence）。

**判别准则。** 由@thm:eqv-criterion，一个函子属于等价，当且仅当它是完全忠实的（@def:fnt-full-faithful）且本质满射（@def:eqv-essentially-surjective）。模范畴之间的等价即使不作要求也是加性的。两个模的直和的等式说明，带四个映射的模既是积又是余积。由@thm:adj-adjoint-equivalence，等价$F$既是左伴随又是右伴随，所以由@thm:adj-preserves-limits知它保持积和余积。现在$f + g$是对角映射$M \to M \oplus M$、然后$f \oplus g$、再然后和映射$M' \oplus M' \to M'$的复合。所以$F(f + g) = F(f) + F(g)$。

**伴随。** 对投射生成元$P$，设$S = \operatorname{End}_R(P)^{\mathrm{op}}$，则由@thm:hadj-adjunction给出同构
$$ \operatorname{Hom}_R(P \otimes_S N, M) \cong \operatorname{Hom}_S(N, \operatorname{Hom}_R(P, M)) , $$
该同构对$N$和$M$都是自然的。因此$T = P \otimes_S -$是$H = \operatorname{Hom}_R(P, -)$的左伴随，单位$\nu \colon 1 \Rightarrow HT$和余单位$\mu \colon TH \Rightarrow 1$如@eq:mrt-unit-counit所示。@thm:mrt-morita表明$\nu$和$\mu$都是同构，所以这一对构成伴随等价（@def:adj-adjoint-equivalence）。

**阿贝尔范畴。**@thm:mrt-keeps的证明只用到映射、核、余核和直和，不用元素。具有核、余核和直和、且它们像在$R\text{-Mod}$中那样运作的范畴称为阿贝尔范畴。Gabriel和Mitchell的一个定理[@gabriel1962；@mitchell1964]把@thm:mrt-morita及其逆命题推广到具有所有直和的阿贝尔范畴。这样的范畴等价于$S\text{-Mod}$，当且仅当它有一个投射生成元$P$，且$\operatorname{Hom}(P, -)$与直和可交换。
