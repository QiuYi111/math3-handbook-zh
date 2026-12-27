---
title: 补充阅读
---

## 历史

Hölder 于1882年在一篇关于质量@holder1882的势的学位论文中发现了他的条件。如果密度满足$|f(x) - f(y)| \le C |x - y|^\gamma$，则势具有连续的二阶导数。Petrini 在1908年证明，连续密度是不够的@petrini1908。因此@sec:esc-opening的例子已有一百多年的历史。

Kellogg 在1931年研究了调和函数直到边界的导数@kellogg1931。三年后，Schauder 处理了变系数算子并证明了全局估计@schauder1934。他冻结系数，并直接估计势。@exr:esc-potential沿用了他的方法。

从一个方程走到另一个方程的做法更古老。Bernstein 在1906年就用这种方法解含参数的方程@bernstein1906。Schauder 把这种走法与他自己的估计结合起来，此后二者便密不可分。

Campanato 在1963年发现了 Hölder 连续性的积分形式@campanato1963。两年后，他由此推出不用势的 Schauder 估计@campanato1965。本章采用的就是这种方法。它的优点是不需要解的公式，因此也适用于方程组。Agmon、Douglis 和 Nirenberg 在1959年对任意偶数阶方程和一般边界条件证明了这些估计@agmon1959。

## 后续内容

第七章证明了本章对$f \in L^p$的相应结果。第八章用@prop:esc-semilinear来解$-\Delta u = f(u)$。第九章中系数只是可测的，@thm:esc-divergence是从 Hölder 连续的梯度走到光滑极小元的最后一步。第十一章在处理非线性问题中的线性问题时需要@thm:esc-solvability。在那里，连续方法被一个不需要线性性的不动点定理取代。@lem:esc-iteration在第十二章的方程组中再次出现。

## 其他书籍

[@gilbargtrudinger2001，第4章和第6章] 用牛顿势证明这些估计，是精确假设的标准参考。[@hanlin2011，第3章] 篇幅简短，对散度型方程使用球上的积分，与我们的做法相同。[@giaquinta1983，第III章] 对方程组使用同样的方法。

Mathlib 中有 Hölder 连续函数`HolderWith`，以及半范数`nnHolderNorm`[@mathlib2026]。写作时我们在其中没有找到 Schauder 估计。连续方法只需要 Banach 空间和 Neumann 级数，所以现在可以陈述并证明它。@exr:esc-lean-scales的解证明了关于序列的跨尺度迭代。
