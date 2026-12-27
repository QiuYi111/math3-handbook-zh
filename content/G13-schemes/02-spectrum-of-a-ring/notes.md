---
title: 补充阅读
---

## 历史

1882年，戴德金和韦伯用函数环的理想来处理代数曲线，就像在数论中那样 [@dedekindweber1882]。对他们来说，点是给域中每个函数赋值的一条规则。1928年，克鲁尔研究了任意交换环中的素理想链 [@krull1928b】。扎里斯基为函数域的所有赋值构成的集合赋予拓扑，并在1944年证明了该空间是拟紧的 [@zariski1944]。

格罗滕迪克把任意交换环的所有素理想作为点，并加入了结构层 [@grothendieck1960]。芒福德的讲义中有一幅$\operatorname{Spec}\mathbb{Z}[x]$作为直线$\operatorname{Spec}\mathbb{Z}$上的平面的图 [@mumford1999]。1969年，霍赫斯特找出了哪些拓扑空间是环的谱 [@hochster1969]。有限情形见@exr:aff-finite-space。

## 它去了哪里

第3章把仿射概形粘合成概形。第4章把@prop:aff-fibre的纤维做成纤维积，并一般地定义闭子概形。第8章使@thm:aff-exact对每个模成为层，第10章研究$\operatorname{Spec} k[\varepsilon]$所带有的切向量。G14 用上同调解释为什么去心平面不是仿射的。与簇的比较始于 G7（@sec:vspc-link-g13）。

在 Mathlib [@mathlib2026] 中，作为概形的谱是`AlgebraicGeometry.Spec`，而$D(f)$是`PrimeSpectrum.basicOpen`。@thm:aff-adjunction的伴随是`AlgebraicGeometry.ΓSpec.locallyRingedSpaceAdjunction`，@cor:aff-duality的对偶是`AlgebraicGeometry.AffineScheme.equivCommRingCat`。仿射概形的同构$u_X$是`AlgebraicGeometry.Scheme.isoSpec`。

## 其他书籍

哈茨霍恩在第二章第2节中介绍了这部分内容 [@hartshorne1977]。艾森伯格和哈里斯在第一章和第二章中，用许多图解释了幂零元、交和$\mathbb{Z}$上的概形 [@eisenbudharris2000]。芒福德的第二章简短，贴近几何。瓦基尔在第三章和第四章中讲解点和层，并配有大量习题 [@vakil2025]。
