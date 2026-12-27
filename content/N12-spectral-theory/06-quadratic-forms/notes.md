---
title: 补充阅读
---

## 历史

弗里德里希斯于1934年证明，半有界对称算子存在一个下界相同的自伴扩张 [@friedrichs1934]，其构造方法见@exr:qfrm-friedrichs1934。该结论基于斯通关于无界自伴算子的理论 [@stone1932]。加藤1966年的著作使闭二次型的语言成为标准 [@kato1966]。

克赖因于1947年描述了所有正对称算子的非负自伴扩张。这些扩张构成一个区间，弗里德里希斯扩张位于顶端，他自己定义的扩张位于底端 [@krein1947]。贝尔林与德尼研究了函数空间，在这些空间上，像 $u \mapsto |u|$ 这样的压缩映射不增大范数 [@beurlingdeny1958]；他们的判据就由此发展而来。Fox、Henrici 和 Moler 给出的值 $9.6397238440$ [@foxhenricimoler1967] 成为数值方法的标准检验。

## 后续内容

第七章通过二次型之和把势加入$-\Delta$。第九章把@thm:qfrm-representation的第一部分推广为适用于所有特征值的极小-极大原理。有限元方法就是把@prop:hilb-galerkin的 Galerkin 方法应用于二次型，C10 将予以展开并给出误差界。

## 其他书籍

[@reedsimon1972, VIII.6 节] 证明了表示定理，[@reedsimon1975, X.3 节] 构造了弗里德里希斯扩张；其中关于二次型之和的 KLMN 定理是该书的定理 X.17。[@kato1966, 第六章] 是经典论述。[@schmudgen2012, 第10章和第14章] 讨论区域上的 Dirichlet 与 Neumann 拉普拉斯算子，以及 Krein、Vishik 和 Birman 的理论。[@teschl2014, 2.3 节] 给出了面向薛定谔算子的简要介绍。

Mathlib 中包含适用于有界强制二次型的 Lax-Milgram 定理（@exr:qfrm-lax-milgram），但没有闭的无界二次型，也没有弗里德里希斯扩张 [@mathlib2026]。
