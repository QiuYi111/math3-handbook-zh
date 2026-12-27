---
title: 补充阅读
---

## 历史

庞加莱在他关于微分方程所定义曲线的论文的第三部分[@poincare1885]中谈到了圆映射。环面上没有平衡点的流有一条闭曲线，每条积分曲线都与它相交，而回到这条曲线的映射是一个圆同胚。庞加莱定义了它的平均旋转，证明它与起点无关，并证明它恰好当存在闭积分曲线时才是有理数。对于无理数情形，他证明了轨道的排列与旋转的轨道相同，并问：一条轨道的极限集是否总是整个圆周？

Denjoy 在 1932 年回答了这个问题[@denjoy1932]。他证明：当返回映射的导数具有有界变差时，答案是肯定的；他还构造了一个$C^1$映射，它含有游荡区间，这时答案是否定的。@thm:rotn-denjoy的证明沿用了他的思想：在最近返回之前的各段弧上，比较$f^q$在这些弧上的导数。

阿诺德于1961年回到圆映射的研究[@arnold1961]，正是那篇论文开启了他对小分母问题的工作。他研究了函数族$x \mapsto x + \omega + \varepsilon \sin 2\pi x$，并画出了有理旋转数对应的区域，这些区域现在被称为阿诺德舌。他证明了：若一个解析映射接近一个旋转数为迪奥凡数的旋转，则该映射在解析意义下与这个旋转共轭。赫尔曼在一篇长篇论文[@herman1979]中证明，对光滑映射，不需要“接近”这一条件。约科在20世纪80年代补全了这一图景，给出了精确的算术条件，并研究了有临界点的映射[@demelo1993]。在$K = 1$时，阿诺德族的阶梯结构已经完整：希维亚特克证明了无理旋转数对应的参数集长度为$0$[@swiatek1988]。

三距离定理由斯坦因豪斯提出。维拉·苏斯、斯坦尼斯劳夫·斯维尔茨科斯基等人于1958年左右证明了该定理[@swierczkowski1958]，此后该定理获得了许多证明。

## 本节去处

第五章再次与圆相遇：尼马克-萨克尔分岔产生一个不变圆，这个圆上的映射有一个旋转数。阿诺德族是受迫振子最简单的模型，只要两种节律相互影响，它的“舌”就会再次出现，从心脏到电子电路都是如此。第十一章证明，无理旋转是唯一遍历的：每条轨道在弧上停留的时间比例等于该弧的长度。由@thm:rotn-poincare，具有无理旋转数的每个圆同胚也满足同样的结论。柯尔莫哥洛夫、阿诺德和莫泽的扭映射理论（见第十二章）中的小分母，再次用到了@sec:rotn-link-t1的连分数。

## 其他参考书

[@devaney2003] 讨论圆同胚、旋转数和Denjoy定理，深度与本章相当，并以阿诺德族为例。[@strogatz2018, Section 8.6] 研究环面上的流，以及两个耦合振子的锁相，并给出了许多应用。[@demelo1993, Chapter I] 是参考专著，证明了Denjoy定理、有临界点的映射的约科定理，以及共轭映射的光滑性结果。

Mathlib 中，次数为 $1$ 的圆映射的提升对应类型 `CircleDeg1Lift`，其平移数为 `CircleDeg1Lift.translationNumber`，即 @def:rotn-rotation-number 的取值 $\rho(F)$ [@mathlib2026]。`translationNumber_conj_eq` 是提升版本的 @prop:rotn-conjugacy，`translationNumber_pow` 给出 $\rho(F^n) = n\rho(F)$；`translationNumber_eq_of_dist_bounded` 表明，若两个提升的迭代之间始终有界距离，则它们有相同的平移数，如 @exr:rotn-semiconjugate-rho 所示。`translationNumber_eq_rat_iff` 是 @thm:rotn-rational 的第一部分，`translationNumber_mono` 是 @prop:rotn-continuity 的第一部分。@exr:rotn-lean 使用了 `translationNumber_translate`。Mathlib 中没有庞加莱分类和Denjoy定理。
