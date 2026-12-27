---
title: 补充阅读
---

## 历史

庞加莱关于三体问题的论文@poincare1890证明了：一个保持体积的系统，其几乎每个状态都会回到自身附近，这就是第一个回复定理。约1910年，Bohl@bohl1909、谢尔宾斯基@sierpinski1910和韦伊各自独立证明了$n\alpha$模$1$均匀分布。韦伊的论文@weyl1916定义了等分布性，用指数和证明了判据，并处理了多项式。伯克霍夫的著作@birkhoff1927讨论极小集和回复运动（他于1912年引入），以及@sec:erg-recurrence的回复定理。

冯·诺依曼利用酉算子的谱理论证明了平均遍历定理@vonneumann1932a。比尔霍夫几周后证明了点态定理@birkhoff1931，其论文发表在前。克里洛夫与博戈留波夫@krylov1937通过时间平均的极限构建了连续映射的不变测度。奥克托比的综述@oxtoby1952研究了唯一遍历的映射，并证明了它与@thm:erg-unique-uniform的均匀收敛等价。本福德@benford1938统计了二十张表格中的首位数字，数据范围从河流面积到街道地址。卡茨@kac1947证明了他的关于平均返回时间的引理。

## 延伸去向

第12章研究保持面积的映射，其面积的积分不变，且满足庞加莱回归定理。P3和N16讨论了遍历定理及其证明、混合性以及测度的熵。高斯映射引出T1中连分数的度量理论。

## 其他书籍

[@walters1982] 是标准的入门书；其第6章讨论连续映射的不变测度、唯一遍历性和极小性。[@einsiedler2011] 证明遍历定理，并从数论角度研究高斯映射和等分布性。[@kuipers1974] 是等分布性和偏差的权威参考书。[@katok1995，第4章和第11章] 讨论回复、等分布性以及圆上的同胚。

在 Mathlib@mathlib2026中，`birkhoffSum`和`birkhoffAverage`是@def:erg-birkhoff-average，而`tendsto_birkhoffAverage_apply_sub_birkhoffAverage`是支撑@thm:erg-unique-uniform的@eq:erg-shift式估计。`AddAction.IsMinimal`刻画@def:erg-minimal-set，描述$\mathbb{Z}$的作用。链接部分有旋转用的`MeasureTheory.MeasurePreserving`、`Ergodic`、`AddCircle.ergodic_add_left`，以及庞加莱回归的`MeasureTheory.MeasurePreserving.exists_mem_iterate_mem`和`MeasureTheory.Conservative.ae_mem_imp_frequently_image_mem`。@thm:erg-weyl和@thm:erg-krylov-bogolyubov尚未纳入 Mathlib。
