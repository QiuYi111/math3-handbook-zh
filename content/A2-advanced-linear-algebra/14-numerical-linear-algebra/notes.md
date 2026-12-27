---
title: 补充阅读
---

## 历史

QR算法在1960年前后被独立发现了两次。J. Francis发表了两篇论文[@francis1961; @francis1962]，第二篇给出了实矩阵的双移位方法；V. Kublanovskaya在列宁格勒独立发现了同样的迭代[@kublanovskaya1962]。它源自H. Rutishauser的LR算法，后者用三角因子代替正交因子，但稳定性较差。C. Lanczos于1950年描述了他的方法[@lanczos1950]，W. Arnoldi于1951年描述了他的方法[@arnoldi1951]。M. Hestenes和E. Stiefel于1952年发表了共轭梯度法[@hestenes1952]。一开始，这三种方法都被看作在$n$步后结束的直接法，舍入误差似乎使它们失效。直到1970年前后，C. Paige才证明Lanczos方法迭代使用效果很好，J. Reid才证明共轭梯度法适用于大型稀疏方程组。

J. Wilkinson开创了舍入误差分析。他1961年的论文[@wilkinson1961]给出了消元法的后向误差分析和增长因子的作用，他的著作[@wilkinson1963; @wilkinson1965]使这一方法成为标准。用于低秩近似的随机化方法出现得晚得多；N. Halko、P.-G. Martinsson和J. Tropp的综述[@halko2011]汇集了其中的理论与实践。

## 它去了哪里

本章的方法是LAPACK和ARPACK等库的核心，也是所有科学计算系统中线性代数部分的核心。在数值分析中，预处理把$Ax = b$化为条件数更小的系统，使@eq:nla-cg-bound快速收敛。GMRES是共轭梯度法在非对称矩阵上的Arnoldi类比。Lanczos方法在浮点运算中的分析——其中正交性丢失，Ritz值重复——已成为一个独立的研究领域。矩阵的随机草图现已成为数据科学和机器学习中的标准工具。@sec:nla-next指明了本手册中接续本故事的各卷。

## 其他书籍

L. Trefethen和D. Bau[@trefethenbau1997]用四十个短讲涵盖了本章的全部内容，本章的顺序也依照他们的安排。G. Golub和C. Van Loan[@golubvanloan2013]是这些算法的标准参考书。N. Higham[@higham2002]是舍入误差与稳定性方面的参考书。
