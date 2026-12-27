---
title: 本章小结
---

- 对于子群$H$的$G$，$G$-集在$H$-集上的限制具有左伴随$X \mapsto G \times_H X$和右伴随$X \mapsto \operatorname{Hom}_H(G, X)$（@thm:kan-induced）。它们有$[G : H] \, |X|$和$|X|^{[G : H]}$个元素（@prop:kan-counts）。
- 函子 $F$ 沿 $K$ 的左 Kan 扩张是函子 $\operatorname{Lan}_K F$，带有一个泛变换 $\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$（@def:kan-left）；右 Kan 扩张是对偶的情形（@def:kan-right）。当它们对所有 $F$ 都存在时，它们分别是限制 $K^\ast$ 的左伴随和右伴随（@thm:kan-adjoint）。
- 余极限与极限是沿函子到$\mathsf{1}$（@prop:kan-limits）的凯恩扩展，诱导的$G$-集是沿$\mathsf{B}H \to \mathsf{B}G$的凯恩扩展。
- 点值公式把 $(\operatorname{Lan}_K F)(d)$ 计算为逗号范畴 $(K \downarrow d)$ 上的余极限，把 $(\operatorname{Ran}_K F)(d)$ 计算为 $(d \downarrow K)$ 上的极限（@thm:kan-pointwise）。因此，当源是小范畴、目标是局部小范畴时，到余完备范畴的 Kan 扩张沿该函子存在，且 $\eta$ 沿全忠实函子 $K$ 是同构。
- 如果 $F \dashv G$，那么 $G \cong \operatorname{Lan}_F 1$ 和 $F \cong \operatorname{Ran}_G 1$（@thm:kan-adjoints），且左伴随保持左 Kan 扩张（@prop:kan-preserve）。
- 每个预层都是可表示预层 $\mathsf{y}(c)$ 关于其范畴元素的余极限（@thm:kan-density）。从小范畴到余完备范畴的函子 $F$ 沿 $\mathsf{y}$ 延拓为左伴随，这是唯一保持余极限的延拓（@thm:kan-yoneda-extension）。
- 余端 $\int^{c} H(c, c)$ 是泛余楔（@def:kan-coend）。群的共轭类和平衡积 $A \times_H X$ 都是余端，$\operatorname{Nat}(F, G)$ 是端（@prop:kan-end-nat），而点值公式是一个余端（@prop:kan-coend-formula）。
- 包 `kan` 计算 Lan、Ran 和诱导 $G$-集，适用于有限范畴和群（@alg:kan-lan，@alg:kan-ran）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G \times_H X$ | $H$-集 $X$ 的诱导 $G$-集，即差一个 $(g h, x) \sim (g, h x)$ 的对 $(g, x)$ | @sec:kan-induced |
| $\operatorname{Hom}_H(G, X)$ | $H$-集 $X$ 的余诱导 $G$-集，即从 $G$ 到 $X$ 且满足 $\varphi(h g) = h \varphi(g)$ 的映射 $\varphi$ | @sec:kan-induced |
| $\operatorname{Lan}_{K} F$ | 沿函子 $K$ 的函子 $F$ 的左凯恩扩张 | @sec:kan-definition |
| $\operatorname{Ran}_{K} F$ | 函子 $F$ 沿函子 $K$ 的右 Kan 扩张 | @sec:kan-definition |
| $K^\ast$ | 沿函子 $K$ 的限制，即函子范畴 $S \mapsto S K$ 之间的函子 | @sec:kan-definition |
| $(K \downarrow d)$ | 对有序对 $(c, a)$ 的逗号范畴，其中存在从 $K(c)$ 到 $d$ 的态射 $a$ | @sec:kan-pointwise |
| $(d \downarrow K)$ | 对有序对 $(c, a)$ 的逗号范畴，其中存在从 $d$ 到 $K(c)$ 的态射 $a$ | @sec:kan-pointwise |
| $\int^{c} H(c, c)$ | 函子 $H$ 在 $\mathcal{C}$ 的反范畴与 $\mathcal{C}$ 的积上的余端 | @sec:kan-coends |
| $\int_{c} H(c, c)$ | 函子 $H$ 在 $\mathcal{C}$ 的反范畴与 $\mathcal{C}$ 的积上的端 | @sec:kan-coends |
