---
title: 补充阅读
---

## 历史

H. Steinhaus于1956年针对给定密度的物体提出k-means问题。他要求把物体分成$k$部分，使各部分绕其中心的惯性矩之和最小，并提出在部分与中心之间交替迭代[@steinhaus1956]。S. Lloyd在1957年研究脉冲编码调制中量化器的电平时发现了同样的交替方法。他在贝尔实验室的报告直到1982年才发表[@lloyd1982]。J. MacQueen于1967年将这种方法命名为k-means，其形式是每加入一个点就更新一次均值[@macqueen1967]。

J. Ward于1963年提出每一步合并使目标函数损失最小的两组，并以误差平方和作为主要例子[@ward1963]。G. Lance和W. Williams于1967年给出了常见链接法的更新公式[@lance1967]。J. Gower和G. Ross于1969年证明单链接法就是最小生成树[@gower1969]，而Kruskal已于1956年证明了它的贪心构造法[@kruskal1956]。

P. Rousseeuw 于1987年引入轮廓系数@rousseeuw1987，L. Hubert 和 P. Arabie 于1985年对 Rand 指数做了修正，以考虑随机性@hubert1985。R. Tibshirani、G. Walther 和 T. Hastie 于2001年提出间隙统计量@tibshirani2001。J. Kleinberg 于2002年证明了他的不可能性定理@kleinberg2002。S. Dasgupta 于2008年证明，在高维空间中对两个聚类的问题是 NP 难的@dasgupta2008，D. Aloise 及其合作者于2009年给出了一个简短证明@aloise2009，该证明替代了 P. Drineas、A. Frieze、R. Kannan、S. Vempala 和 V. Vinay 于2004年给出但无效的证明。D. Arthur 和 S. Vassilvitskii 于2007年提出了 k-means++，并给出了@thm:kmc-plusplus的界@arthur2007。

## 它去了哪里

《C12 数学机器学习》把聚类作为无监督学习的一部分来讲述。

## 其他书籍

T. Hastie、R. Tibshirani 和 J. Friedman 在@hastie2009第14章中讲述了 k 均值、层次聚类和间隙统计量，并给出了许多例子。C. Bishop 在@bishop2006第9章中把 k 均值推导为混合模型 EM 算法的极限。J. Kleinberg 和 É. Tardos 在@kleinberg2006第4.7节中证明：单链接法使最小间距最大，且与最小生成树有关。
