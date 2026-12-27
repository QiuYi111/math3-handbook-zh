---
title: 补充阅读
---

## 历史

冯·诺依曼与戈德斯坦研究了第一台电子计算机中矩阵求逆的舍入误差[@vonneumanngoldstine1947]。他们的误差界包含最大奇异值与最小奇异值之比，$\kappa_2(A)$，但并未为其命名。图灵一年后在一篇关于消去法舍入误差的论文中给出了“条件数”这一名称[@turing1948]。他定义了两种这样的数值，分别基于弗罗贝尼乌斯范数和最大元素（@exr:cond-turing）。

数值计算中范数理论在德国由F. Bauer周围发展起来。F. Bauer、J. Stoer和C. Witzgall研究了绝对范数和单调范数，并证明了@prop:cond-absolute-monotone[@bauerstoerwitzgall1961]。Bauer关于最优缩放矩阵的论文@bauer1963包含@thm:cond-bauer-scaling。N. Gastinel在其博士论文中发现了奇异性距离，W. Kahan给出了适用于所有算子范数的定理并提供了简短证明@kahan1966。R. Skeel引入了分量条件数，以解释为何缩放和迭代修正有效@skeel1979。

仅依赖奇异值的范数可追溯到冯·诺依曼，他在1937年用对称度量函数描述了这些范数。Ky Fan证明了其范数背后的最大原理[@fan1951]，而R. Schatten自1950年起研究了以他命名的范数。W. Gautschi发现了范德蒙德矩阵的条件数增长规律[@gautschi1974]，B. Beckermann证明了实节点情况下的指数下界[@beckermann2000]。N. Higham的著作[@higham2002]系统整理了这一理论及其历史。

## 它去了哪里

第二章将本章的条件数与逆向误差结合起来：Rigal 和 Gaches 的向量范数逆向误差以及 Oettli 和 Prager 的分量逆向误差分别是 $\kappa(A)$ 和 $\operatorname{cond}(A, x)$ 的对应项。第三章在 LU 分解的基础上，估计了 $\kappa_1(A)$ 中的 $O(n^2)$ 次运算。第四章表明最小二乘问题可以具有条件数 $\kappa_2(A)^2$。第五章将 @thm:cond-gastinel-kahan 转化为数值秩。

第6章用$\kappa(V)$来衡量矩阵$V$的特征值状况。第12章用$\sqrt{\kappa_2(A)}$来界 conjugate gradients 的误差。第13章通过预处理来减少$\kappa$，其中对角缩放持续进行@sec:cond-componentwise。在N6中，积分的霍尔德不等式给出了$L^p$空间及其对偶空间。

## 其他书籍

N. Higham [@higham2002, 第六章和第七章] 讨论范数以及线性方程组的扰动问题，且完整呈现分量理论。G. Golub 和 C. Van Loan [@golubvanloan2013, 第二章] 简明地介绍了矩阵范数以及方阵系统对扰动的敏感性。R. Horn 和 C. Johnson [@hornjohnson2013, 第五章] 证明了向量与矩阵范数的相关结论，包括对偶范数和酉不变范数。L. Trefethen 和 D. Bau [@trefethenbau1997, 第三讲和第十二讲] 以本卷的语言阐述范数与条件数。
