---
title: 补充阅读
---

## 历史

20世纪60年代，N. Z. Shor 和他的同事在基辅为规划与运输中的大规模问题发展了次梯度法 [@shor1985]。J.-J. Moreau 在1962年和1965年研究希尔伯特空间中的凸函数时，出于力学的考虑定义了近端算子和 Moreau 包络 [@moreau1965]。他在那里证明了@prop:prox-moreau-decomposition的分解。B. Martinet 在1970年提出了求解变分不等式的近端点法 [@martinet1970]。R. T. Rockafellar 在1976年研究了单调算子情形下的近端点法，并证明了不精确步长下的收敛性 [@rockafellar1976]；将它用于对偶问题，就得到乘子法。

ADMM 来自偏微分方程的数值分析。R. Glowinski 和 A. Marroco [@glowinski1975] 以及 D. Gabay 和 B. Mercier [@gabay1976] 针对有限元离散的非线性变分问题提出了该方法。P.-L. Lions 和 B. Mercier [@lions1979] 研究了两个单调算子之和的分裂方法，其中包括前向-后向分裂法（forward-backward splitting）和 J. Douglas 与 H. Rachford 提出的方法。

R. Tibshirani 于1996年提出了 lasso，这是一种一步内同时压缩系数并选择变量的回归方法 [@tibshirani1996]。2004年，I. Daubechies、M. Defrise 和 C. De Mol 证明，对于稀疏惩罚的反问题，迭代软阈值法是收敛的 [@daubechies2004]。A. Beck 和 M. Teboulle 在2009年将这种方法称为 ISTA，加入 Nesterov 的动量，并证明了收敛速率$O(1/k^2)$ [@beck2009]。2011年，S. Boyd 及其合作者指出 ADMM 适合多台计算机上的统计与机器学习 [@boyd2011]，该方法由此重新得到广泛应用。

## 延伸方向

第11章用随机估计代替$f$的梯度。近端步可以像这里紧跟精确梯度步那样，紧跟这样的随机步；这样一来，就能处理学习问题中样本很多时的正则化项，比如1-范数。第12章讨论非凸问题。在那里，该章的 Kurdyka-Łojasiewicz 不等式是证明近端梯度法收敛到驻点的常用工具。核范数的近端算子对奇异值做阈值处理；而在成像问题中，ADMM 将全变分与数据拟合分开处理。

## 其他书籍

N. Parikh 和 S. Boyd [@parikh2014] 简要综述了近端算子，列举了常见函数的近端算子及其衍生的方法。A. Beck [@beck2017] 严谨地证明了这些方法的收敛速率：第6章讲近端算子，第10章讲近端梯度法。S. Boyd 及其合作者 [@boyd2011] 讨论了 ADMM、它的收敛性，以及它在 lasso、一致性和共享问题中的应用。Y. Nesterov [@nesterov2018, 第3章] 介绍了次梯度法以及非光滑问题的下界。
