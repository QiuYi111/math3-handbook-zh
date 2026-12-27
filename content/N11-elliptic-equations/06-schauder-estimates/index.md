---
title: Schauder 估计
---

第四章在平均意义下界定了解的二阶导数。一位担心出现裂纹的工程师想知道每一点上的二阶导数。如果$f$连续，那么$-\Delta u = f$的解的二阶导数也连续吗？

答案是否定的，只差一点。函数$xy \sqrt{-\log r}$具有连续的拉普拉斯算子，但其混合导数无界。差距是对数级的，只要比连续稍强一点就能消除它。若$|f(x) - f(y)| \le C |x - y|^\gamma$对某些$\gamma \in (0, 1)$成立，则二阶导数满足同样的条件。这是 Schauder 定理，本章对变系数算子证明了这个定理。

::: figure fig:esc-opening {fig=n11-esc-opening width=0.95}
函数$u = xy \sqrt{-\log r}$在对角线$x = y$上。(a) 对数尺度上$-\Delta u$随$r$的变化：当$r \to 0$时它趋于$0$。(b) 同一点处的混合导数$\partial_{12} u$：它无界增长。虚线曲线是$\sqrt{-\log r}$。
:::

证明有两个思路。第一个思路用函数在小球内到某个常数的均方距离来衡量其光滑性。这类积分与弱解配合得很好。第二个思路把小球内的系数替换成球心处的值。系数为常数时解是光滑的，而这种替换的误差很小，因为系数在小球内变化不大。

对还没有的函数作估计看起来没有用。其实正是它把这些函数造出来。如果一族问题的每个解都满足同一个界，我们就可以从拉普拉斯算子出发走到这一族中的任意算子，解也随之得到。本章就这样收尾：得到了一个到边界都有二阶连续导数的狄利克雷问题的解。

## 目标

学完本章后，你可以：

- 由小球上的积分判断函数是否是霍尔德连续的；
- 将解与冻结系数的解进行比较，并在所有尺度上累加误差；
- 陈述内部和全局Schauder估计，并说明该常数依赖于什么。
- 通过连续性方法将一个近似解转化为存在性定理；
- 逐步提高解的光滑性，对于线性方程和对于$-\Delta u = f(u)$；
- 在计算机上测量一个霍尔德指数。

## 预备知识

第二章：Hölder 空间（@def:esm-holder-space）和嵌入定理（@thm:esm-embedding）。第三章：弱解（@def:ewk-weak-solution）及其存在性（@thm:ewk-existence）。第四章：Caccioppoli 不等式（@prop:edq-caccioppoli）、内部正则性（@thm:edq-interior、@thm:edq-interior-smooth）、差商（@lem:edq-rules）以及光滑的 Dirichlet 问题（@cor:edq-classical）。第五章：用数据界定解（@prop:emx-bound）以及经典解（@prop:emx-classical）。N3：Arzelà 和 Ascoli 定理（@thm:asc-arzela-ascoli）以及 Neumann 级数（@prop:cmap-neumann）。N6：勒贝格点（@thm:ldiff-lebesgue-differentiation）。N7：Fredholm 择一定理（@thm:fred-alternative）。N9：Poincaré 不等式（@prop:psv-poincare），以及习题中的 Weyl 引理（@thm:plp-weyl）。

本章中若无另外说明，均取$0 < \gamma < 1$。算子为非散度型，
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + c u , $$ {#eq:esc-operator}
利用$a_{ij} = a_{ji}$和$A(x) \xi \cdot \xi \ge a_0 |\xi|^2$，得到$a_0 > 0$。我们说$L$在$U$上具有界$a_0$、$\Lambda$，如果此式成立，且$C^{0,\gamma}(\bar U)$中所有$a_{ij}$、$b_i$和$c$的范数都不超过$\Lambda$。字母$C$代表可以在行间变化的常数；文中列出了这些常数所依赖的内容。
