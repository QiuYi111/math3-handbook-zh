---
title: 特征值问题
---

在鼓面的一半上贴一条铅，然后敲击。音调变低，这一点很清楚。但鼓有无穷多个音调。它们仍能排成一个趋于无穷的列表吗？每个音调都会变低吗？膜静止时在什么位置？

对于$-\Delta u = \lambda u$，N9 回答了这些问题。本章对一般算子回答这些问题。第一部分没有意外：如果算子是对称的，N7 的定理给出完备的特征函数系，即使系数有跳跃。

::: figure fig:eei-opening {fig=n11-eei-opening width=0.95}
具有左半部分密度为 $1$、右半部分密度为 $4$ 的方形鼓 $(0, 1)^2$。 (a) 第一特征函数的等值线。虚线将两部分分开。 (b) 沿 $y = \frac12$ 的截面，实线表示，均匀鼓的截面 $\sin \pi x$ 为虚线。最大值移入密度较大的一半，到达 $x = 0.626$。
:::

然后我们考虑对称情形。墨水滴入河流中会扩散并随水流移动，此时算子包含一项$b \cdot \nabla u$。积分项$uv$使其不再对称，通常其他内积也无法实现对称性，大多数特征值可能是复数。但其中有一个始终是实数，其特征函数为正，它决定了最大原理是否成立。这正是第五章的最大原理与第六章的估计相交汇之处。

在上一部分中，方程本身是非线性的，$-\Delta u = f(u)$。极小值给出正解，一个积分恒等式表明某些方程无解，而在平面上我们证明了德吉奥吉猜想的一个情形。

## 目标

学完本章后，你可以：

- 用极值-极小公式比较两个问题的特征值；
- 求具有漂移的算子的主特征值，并用它检验最大原理；
- 计算一个特征函数的节点域，并对它们的数量进行估计；
- 计算当定义域移动时特征值如何变化；
- 求$-\Delta u = |u|^{p-2} u$的正数解，并说明对于哪些$p$不存在解；
- 判断$-\Delta u = f(u)$的解是否稳定。

## 先决条件

第一章至第四章：零边界值（@prop:esb-zero-rules），紧性（@thm:esm-rellich-kondrachov），弱解（@def:ewk-weak-solution）和平滑解（@cor:edq-smooth）。第五章：霍普夫引理（@lem:emx-hopf），强最大值原理的形式（@cor:emx-positive），正超解（@prop:emx-supersolution）。第六章：@thm:esc-solvability、@cor:esc-fredholm和@prop:esc-semilinear。第七章：@thm:ecz-solvability。N7部分：谱定理（@thm:cst-spectral），极小-极大原理（@thm:cst-min-max），施特劳斯不动点定理（@thm:fred-schauder-fixed-point）。N9及第七章：$-\Delta$的特征函数（@thm:psv-eigenfunctions）。

没有下标的标准范数 $\lVert \cdot \rVert$ 是 $L^2(U)$ 的范数。所有函数都是实函数，除非我们特别说明它们是复函数。
