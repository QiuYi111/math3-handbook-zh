---
title: 补充阅读
---

## 历史

J. von Neumann 于1937年在一篇关于矩阵酉不变范数的论文中证明了迹不等式，核范数就是其中一种酉不变范数[@vonneumann1937]。M. Fazel 在2002年的博士论文中证明，在谱单位球上核范数是秩的凸包络，并将它用作求解最小秩问题的启发式方法[@fazel2002]。N. Srebro、J. Rennie 和 T. Jaakkola 于2004年用@thm:mcp-variational的变分形式，以迹范数对评分矩阵的因子施加惩罚[@srebro2005]。

E. Candès 和 B. Recht 在2009年证明，核范数最小化可以从少量随机条目中补全一个不相干矩阵@candes2009。E. Candès 和 T. Tao 改进了样本数的界，并证明它接近理论最小值@candes2010。B. Recht 在2011年给出了@thm:mcp-recovery背后的简短证明@recht2011。J.-F. Cai、E. Candès 和 Z. Shen 提出了奇异值阈值法作为补全算法@caicandesshen2010，R. Mazumder、T. Hastie 和 R. Tibshirani 提出了 soft-impute 及其罚项路径@mazumder2010。

2006年至2009年的 Netflix 奖要求更好地补全一个约含1亿条评分的矩阵。获胜者使用了用交替最小二乘法和梯度步拟合的因子模型，Y. Koren、R. Bell 和 C. Volinsky 描述了这一方法@koren2009。E. Candès、X. Li、Y. Ma 和 J. Wright 在2011年证明了低秩部分与稀疏部分的恢复@candes2011。R. Ge、J. Lee 和 T. Ma 在2016年证明，补全问题的因式分解形式没有伪局部极小值@ge2016。

## 后续内容

C12卷《机器学习的数学》研究评分的因子模型，并探讨为什么在因子上的梯度下降不用罚项就能找到核范数小的解。C26卷《随机数值线性代数》用草图计算 soft-impute 中的大型 SVD。C4卷《优化》提供了本章用到的近邻算子和交替方向法。

## 其他书籍

M. Wainwright [@wainwright2019] 讨论了用核范数估计低秩矩阵，并给出了在噪声和随机样本条件下误差的界。R. Vershynin [@vershynin2018] 利用随机矩阵的集中性证明了矩阵补全的一个误差界。T. Hastie、R. Tibshirani 和 J. Friedman [@hastie2009] 将奇异值分解及其应用放在统计学习的其他方法之中加以介绍。
