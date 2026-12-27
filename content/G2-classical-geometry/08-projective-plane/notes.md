---
title: 补充阅读
---

## 历史

文艺复兴时期的意大利画家学会了画地面，使其平行边在地平线上相交。里昂和巴黎的建筑师吉拉尔·德萨格将这一实践发展为几何学。1639年，他把平行线看作在无穷远点相交的直线，并把圆锥曲线作为圆在中心投影下的像来研究。他关于两个三角形的定理出现在1648年亚伯拉罕·博斯的一本透视学著作中。德萨格的著作几乎失传，Field 和 Gray 将其译成英文并附有评注[@field1987]。亚历山大的帕普斯在其《汇编》中于公元320年左右证明了@thm:rpp-pappus中的定理，作为实平面中的一个引理[@heath1921]。

吉诺·法诺于1892年为射影几何写下了公理，并用模型加以检验，其中包括由@fig:rpp-fano得到的七点平面[@fano1892]。大卫·希尔伯特于1899年证明，德萨格定理让人能够从平面构造坐标，并且当帕普斯定理成立时，这些坐标恰好可交换[@hilbert1902]。森林·雷·莫顿于1902年提出了他的平面[@moulton1902]，格尔哈德·赫森贝格于1905年证明，帕普斯定理蕴含德萨格定理[@hessenberg1905]。同年，约瑟夫·韦德伯恩证明了有限除环是一个域[@wedderburn1905]。威廉·罗恩·哈密顿于1844年发现了四元数[@hamilton1844]，奥古斯特·费迪南德·莫比乌斯于1865年描述了他的莫比乌斯带[@mobius1865]。

## 后续内容

第九章研究把直线映为直线的$\mathbf{P}^2(F)$的映射，以及这些映射保持的交比。它用这些映射和圆锥曲线的帕斯卡定理扩展了示例包 examples/G2/projective。第七章再次遇到$\mathbb{RP}^2$，它是把对径点粘合起来的球面，并给它赋予距离，得到椭圆平面。第十二章在$\mathbb{RP}^2$中的圆锥内部构建双曲平面的克莱因模型，以弦为直线，用第九章的交比定义距离。有限平面引向设计和编码，而@exr:rpp-incidence-matrix的关联矩阵是该理论的起点。

## 其他书籍

Hartshorne 以希尔伯特的公理来读欧几里得，并从希尔伯特平面的线段构建出一个坐标域[@hartshorne2000]。这与@rem:rpp-coordinatization中的坐标体系属于同一类。Stillwell 通过透视构造射影平面，并在第5章和第6章中分别用坐标法和空间方法证明帕普斯定理和德萨格定理[@stillwell2005]。Coxeter 和 Greitzer 在第3章中给出了实平面的经典定理，并配有大量图形[@coxeter1967]。

Mathlib 将射影空间定义为 `Projectivization`，点由 `Projectivization.mk` 构造，两个向量给出相同点的检验由 `Projectivization.mk_eq_mk_iff` 给出。其子空间是 `Projectivization.Subspace`。在维度 $3$ 时，叉积给出连接，表达式为 `Projectivization.cross`，@thm:rpp-join-meet 的检验为 `Projectivization.mk_eq_mk_iff_crossProduct_eq_zero`。在有限域上点的个数为 `Projectivization.card`。Mathlib 没有陈述德萨格定理和帕普斯定理 [@mathlib2026]。
