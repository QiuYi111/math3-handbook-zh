---
title: 补充阅读
---

## 历史

希尔伯特于1893年证明了零点定理，作为不变量理论的工具[@hilbert1893]。拉宾诺维奇在一篇一页的论文中，从弱形式推导出强形式，只用了一个额外变量[@rabinowitsch1930]。同一个变量使$D(f)$成为@prop:avar-principal中的仿射簇。拉斯克于1905年将多项式理想分解为初等理想[@lasker1905]，诺特于1921年从链条件推导出此类分解[@noether1921]。

1944年，扎里斯基在代数函数域的赋值集合上定义了拓扑，并证明这个空间是拟紧的[@zariski1944]。这种由零点集定义的簇上的拓扑以他的名字命名。

莫茨金和陶斯基在1955年证明了可交换矩阵对的代数簇是不可约的[@motzkintaussky1955]。这就是@exr:avar-commuting。阿克通过化归到有限域证明了@exr:avar-ax的定理[@ax1969]。

## 后续内容

第2章加入无穷远点，并为射影簇证明同样的字典对应。第3章定义非主开集上的函数，以及由分式给出的映射。第4章和第5章讨论维数与切空间。第12章最后一节回到谱的闭点，并说明幂零函数增加了什么。

在 Mathlib 中，@mathlib2026、`MvPolynomial.zeroLocus` 和 `MvPolynomial.vanishingIdeal` 是多项式的映射 $V$ 和 $I$。强零点定理是 `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`，@thm:avar-dictionary 的第 3 部分对于 $X = \mathbb{A}^n$ 是 `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton`。拓扑空间的闭点是 `closedPoints`。

## 其他书籍

[@shafarevich2013, 第I章] 第2节讨论闭集与多项式映射，第3节讨论不可约集。[@reid1988, 第II章] 是同样使用这套字典对应关系的简短入门课程。[@harris1992, 第1讲和第2讲] 提供了大量例子，大多是射影的。[@mumford1999] 从由不可约闭集定义的代数簇出发，讲到概形。
