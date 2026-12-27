---
title: 本章小结
---

- 导出范畴$\mathsf{D}(\mathcal{A})$是$\mathsf{K}(\mathcal{A})$对无环复形（@def:dcat-derived-category）的 Verdier 商。其态射是屋顶$A \leftarrow W \to B$，且$Q(f) = 0$当且仅当$f$经由无环复形（@prop:dcat-roofs）分解。
- 每个复形的短正合序列都给出一个三角。其第三个态射在上同调上是$-\delta$（@thm:dcat-triangulated）。
- $\mathcal{A}$是上同调只在度数$0$处非零的复形构成的满子范畴（@thm:dcat-embedding）。
- $\operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n])$。Yoneda 积就是复合，而扩张$\xi$的第三个态射是$-c(\xi)$（@thm:dcat-ext）。
- 向下方有界的单射对象复形的态射不需要使用屋顶。因此若单射对象足够多，则$\mathsf{D}^+(\mathcal{A})$=$\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$（@thm:dcat-injectives）。
- 在诺特环上，一个具有有限生成上同调的有界复形同构于一个由有限生成模构成的有界复形（@prop:dcat-finitely-generated）。
- 每个模复形都有 K-投射分解和 K-单射分解，借助望远镜构造（@thm:dcat-unbounded）。自由项构成的复形不一定是 K-投射的（@ex:dcat-not-k-projective）。
- 在遗传环上，每个复形都是其移位上同调模的直和，但不是自然地（@thm:dcat-hereditary）。一般地，上同调在度数$0$和$m$中的复形在$\operatorname{Ext}^{m+1}$中有一个类，它决定这个问题（@prop:dcat-two-degrees）。
- t-结构的心是阿贝尔的（@thm:dcat-heart）。一个范畴可以有多个心（@prop:dcat-tilt）。
- 一个模复形是完美的，当且仅当它是紧的（@thm:dcat-perfect）。在整体维数有限的诺特环上，这意味着其总上同调是有限生成的（@prop:dcat-perfect-finite）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathsf{D}(\mathcal{A})$ | 阿贝尔范畴的导出范畴 | @sec:dcat-definition |
| $\mathsf{D}^b(\mathcal{A})$ | 上同调有界的部分；类似地，用$+$和$-$表示单侧有界 | @sec:dcat-definition |
| $\mathsf{D}(R)$ | 环$R$上左模的导出范畴 | @sec:dcat-definition |
| $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$ | 向下方有界的单射对象复形的同伦范畴 | @sec:dcat-injectives |
| $\mathsf{mod}_R$ | 有限生成左 $R$-模的范畴 | @sec:dcat-injectives |
| $e(X)$ | 具有两个上同调对象的复形$X$的类 | @sec:dcat-hereditary |
| $\mathcal{T}^{\le 0}$ | 三角范畴上 t-结构的左半部分 | @sec:dcat-t-structures |
| $\mathcal{T}^{\ge 1}$ | 三角范畴上 t-结构的右半部分 | @sec:dcat-t-structures |
| $tG$ | 阿贝尔群$G$的挠子群 | @sec:dcat-t-structures |
