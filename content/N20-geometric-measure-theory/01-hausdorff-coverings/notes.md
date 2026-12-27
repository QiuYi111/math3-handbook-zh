---
title: 补充阅读
---

## 历史

Carathéodory于1914年借助小覆盖定义了空间中集合的线性测度[@caratheodory1914]。1918年Hausdorff将该构造推广到非整数指数[@hausdorff1918]。

对称化的名称来自Steiner。他1838年的论文证明了等周问题，即给定长度下面积最大的问题[@steiner1838]。Bieberbach用直径代替长度：1915年他证明了，给定直径的平面集合中圆盘面积最大[@bieberbach1915]。

Vitali覆盖引理（1908）对应于勒贝格测度[@vitali1908]。Besicovitch于1945和1946年发表两篇论文提出他的覆盖原理，论文标题点明其目的：可加函数的相对微分[@besicovitch1945;@besicovitch1946]。Füredi和Loeb研究了他定理中的最佳常数[@furediloeb1994]。

## 它去了哪里

第3章用积分计算曲面的$\mathcal{H}^m$，第4章利用密度来识别看起来像曲面的集合。第5章问：如果密度几乎处处存在，会有什么结果？第6章中有限周长集合的导数是向量Radon测度，其极形式是该集合的法向量。第6、9、10章的紧致性定理都以@thm:hcov-weak-compactness开始。第11章使用@prop:hcov-content-density。

N13 将覆盖定理推向另一个方向，研究一般测度的极大函数。

## 其他书籍

@evansgariepy2015第一章包含覆盖定理、Radon测度的导数与弱收敛，@evansgariepy2015第二章涉及Hausdorff测度和等直径不等式。@mattila1995第二章讨论覆盖与微分，@mattila1995第六章研究Hausdorff测度的密度定理。标准参考是Federer的著作，其中测度论部分见@federer1969第二章。讲座@simon1983a进一步讲述电流、变流及其正则性。

Mathlib 包含 Hausdorff 测度、Besicovitch 覆盖定理以及由此导出的测度的导数 [@mathlib2026]。@exr:hcov-lean将其 Hausdorff 测度与我们的进行比较。
