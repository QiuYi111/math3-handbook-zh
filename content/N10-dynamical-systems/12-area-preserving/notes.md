---
title: 补充阅读
---

## 历史

庞加莱关于三体问题的论文[@poincare1890]引入了流的截面、回复和同宿点。他的最后一篇论文[@poincare1912]提出了环域上的扭转映射的不动点定理，伯克霍夫证明了该定理[@birkhoff1913a]；伯克霍夫的著作[@birkhoff1927]通过最大化周长找到了周期台球轨道。柯尔莫哥洛夫[@kolmogorov1954]宣布了不变环面的持久性，阿诺德[@arnold1963]对解析哈密顿系统证明了这一点，莫泽[@moser1962]则对光滑扭转映射给出了证明。埃农和埃耶斯[@henon1964]在计算机上看到了环面的破裂。奇里科夫[@chirikov1979]研究了标准映射和共振的重叠，格林[@greene1979]确定了最后一个黄金圆。麦凯和珀西瓦尔[@mackay1985]以及马瑟[@mather1984]证明了界限，超出这些界限就不存在不变圆。布尼莫维奇[@bunimovich1979]证明了体育场台球是遍历的。迈斯[@meiss1992]综述了这一领域。

## 后者用在哪里

C20《地球与天空的数学》把KAM定理应用于行星运动。体育场台球和双曲台球中的遍历理论属于N16。

## 其他书籍

[@arnold1989] 讨论哈密顿力学、辛几何和KAM定理。[@moser1973] 证明扭转定理，并讨论稳定运动和随机运动。[@katok1995] 讨论扭转映射和台球，[@tabachnikov2005] 讨论台球，[@guckenheimer1983] 讨论受迫振子的庞加莱映射。

在 Mathlib [@mathlib2026] 中，`Matrix.symplecticGroup`是@def:apm-symplectic-matrix构成的群，其中$J$取相反的符号。`SymplecticGroup.mem_iff'`给出条件$M^{\mathsf T} J M = J$，`SymplecticGroup.symplectic_det`说明$\det M$是单位。`Matrix.det_fin_two`和`Matrix.det_fin_two_of`计算$2 \times 2$行列式（@exr:apm-lean）。@thm:apm-recurrence就是`MeasureTheory.MeasurePreserving.exists_mem_iterate_mem`，它对$n$的界是`MeasureTheory.MeasurePreserving.exists_mem_iterate_mem_of_measure_univ_lt_mul_measure`。@thm:apm-generating-function和@thm:apm-kam尚未收入 Mathlib。
