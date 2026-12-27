---
title: 本章小结
---

- $\mathbf{R}F$是导出范畴上最接近$F$的函子（@def:tdrf-right）。一个适配类通过$\mathbf{R}F(A) = F(L)$给出它（@thm:tdrf-existence）。
- $\mathbf{R}(GF) \cong \mathbf{R}G \circ \mathbf{R}F$，如果$F$将一个适配类映为$G$的适配类（@thm:tdrf-composite）。截断给出一个谱序列，其第 $2$ 页为已知页，极限是 Grothendieck 的谱序列（@thm:tdrf-spectral）。
- $H^n(\mathbf{R}\operatorname{Hom}_R(A, B)) = \operatorname{Hom}_{\mathsf{D}(R)}(A, B[n])$，且$M \otimes^{\mathbf{L}}_R -$是$\mathbf{R}\operatorname{Hom}_S(M, -)$（@thm:tdrf-adjunction）的左伴随。
- 对于完美复形$P$，我们有$P \cong P^{\vee\vee}$和$P^\vee \otimes^{\mathbf{L}}_R X \cong \mathbf{R}\operatorname{Hom}_R(P, X)$（@thm:tdrf-perfect-dual）。
- $\mathbf{R}(gf)_\ast \cong \mathbf{R}g_\ast \circ \mathbf{R}f_\ast$ (@cor:tdrf-leray).
- 一个倾斜模$T$给出一个等价$\mathsf{D}(R) \simeq \mathsf{D}(\operatorname{End}_R(T)^{\mathrm{op}})$（@thm:tdrf-tilting）。
- $\mathsf{D}(\mathcal{A})$中的态射不会粘合（@ex:tdrf-gluing）。一个增强保持同伦（@def:tdrf-enhancement）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{R}F$、$\mathbf{L}F$ | $F$在右侧和左侧的总导出函子 | @sec:tdrf-universal |
| $\mathbf{R}\operatorname{Hom}_R(A, B)$ | 导出 Hom | @sec:tdrf-hom-tensor |
| $A \otimes^{\mathbf{L}}_R B$ | 导出张量积 | @sec:tdrf-hom-tensor |
| $P^\vee$ | 对偶复形$\mathbf{R}\operatorname{Hom}_R(P, R)$ | @sec:tdrf-duality |
| $\mathbf{R}\Gamma$、$\mathbf{R}f_\ast$ | 截面的导出函子与直像的导出函子 | @sec:tdrf-sheaves |
| $\operatorname{add} T$ | $T$的有限个副本的直和的直和项 | @sec:tdrf-tilting |
| $H^0(\mathcal{C})$ | dg 范畴的同伦范畴 | @sec:tdrf-beyond |
