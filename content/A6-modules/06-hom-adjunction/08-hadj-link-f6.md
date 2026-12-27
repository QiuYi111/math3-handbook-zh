---
title: 范畴与函子
---

## 伴随函子 {#sec:hadj-f6-link link=F6}

这个可选小节连接到F6。用那里的语言说，$\operatorname{Hom}_R(M, -)$和$\operatorname{Hom}_R(-, N)$是左$R$-模范畴上的Hom函子（@def:fnt-hom-functors）。@sec:hadj-hom中关于$u^*$和$v_*$的规则说明它们是函子，@thm:hadj-left-exact说明它们是左正合的。@prop:hadj-double-dual第1部分的规则说明$\mathrm{ev}$是自然变换（@def:fnt-natural），正如@thm:fnt-double-dual对向量空间所述。

两个函子$F$和$G$之间的伴随是一族双射$\operatorname{Hom}(FX, Y) \cong \operatorname{Hom}(X, GY)$，在$X$和$Y$中自然。则$F$是左伴随，$G$是右伴随。@thm:hadj-adjunction说明$M \otimes_R -$是$\operatorname{Hom}_S(M, -)$的左伴随，其中第3部分是自然性。@thm:hadj-scalars说明标量扩张是限制的左伴随，@prop:hadj-frobenius-reciprocity说明诱导也是如此。

@prop:hadj-left-adjoint的证明只用到这些双射及其自然性。因此它表明，每个左伴随都保持余核和直和。F6说明左伴随保持余极限，右伴随保持极限，而核与积都是极限。@prop:hadj-left-adjoint的第2部分就是@cor:yon-iso中箭头反向的形式。同样的论证表明，一个函子的左伴随在同构意义下唯一（@exr:hadj-kan1958）。
