---
title: 补充阅读
---

## 历史

E. Beltrami 和 C. Jordan 分别于1873年和1874年发现了奇异值分解 [@beltrami1873; @jordan1874]。C. Eckart 和 G. Young 于1936年证明了矩阵的逼近定理 [@eckart1936]，L. Mirsky 于1960年将其推广到所有酉不变范数 [@mirsky1960]。G. Stewart 讲述了这一领域的早期发展 [@stewart1993]。

G. Golub与W. Kahan于1965年将矩阵化为双对角形[@golub1965]。G. Golub与C. Reinsch于1970年发表了双对角矩阵上的隐式QR步骤[@golub1970]。T. Chan于1982年首次提出对高矩阵做QR分解[@chan1982]。J. Demmel与W. Kahan于1990年证明了双对角奇异值的相对精度，并给出了零移位步骤[@demmel1990]。P.-Å. Wedin给出了奇异子空间变化的界[@wedin1972]。

A. Tikhonov于1963年提出他的正则化方法[@tikhonov1963]，A. Hoerl与R. Kennard把同样的方法介绍给统计学界，称为岭回归[@hoerl1970]。P. C. Hansen命名了离散Picard条件[@hansen1990]，并提出了L曲线的拐角[@hansen1992]。K. Pearson于1901年用垂距拟合直线[@pearson1901]。G. Golub与C. Van Loan于1980年用SVD分析了总最小二乘[@golubvanloan1980]。N. Halko、P.-G. Martinsson与J. Tropp分析了随机SVD[@halko2011]。

## 后续去处

第六章从Hoffman-Wielandt定理推导出Mirsky定理的Frobenius情形。第七章介绍QR算法，Golub-Reinsch步骤是它的一个变体。第十二章基于从$b$出发的Golub-Kahan双对角化，构建了求解大规模最小二乘问题的迭代方法LSQR。对不适定问题，迭代步数起到正则化参数的作用，正如这里的$\lambda$一样。C26随机数值线性代数把随机SVD推进得更远。

## 其他书籍

G. Golub与C. Van Loan[@golubvanloan2013, 第8章]介绍了Golub-Kahan约化、Golub-Reinsch算法和Jacobi SVD。P. C. Hansen[@hansen2010]讨论不适定问题与正则化，并给出大量例子。S. Van Huffel与J. Vandewalle[@vanhuffel1991]涵盖总最小二乘。
