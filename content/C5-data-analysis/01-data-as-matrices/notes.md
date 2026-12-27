---
title: 补充阅读
---

## 历史

P. C. Mahalanobis 于 1936 年定义了马氏距离，用来根据头骨和身体测量数据比较人群。他的论文考虑了各项测量之间的相关性@mahalanobis1936。I. J. Schoenberg 于 1935 年给出了判断一个矩阵是否为欧几里得距离平方矩阵的检验，第 3 章证明了这个检验@schoenberg1935。D. B. Rubin 于 1976 年定义了随机缺失（missing at random）和随机观测（observed at random），并说明了似然分析中何时可以忽略这种缺失机制@rubin1976。J. W. Tukey 在 1977 年的著作中使探索性数据分析成为一门学科，书中的图都是手绘的@tukey1977。R. Bellman 在 1957 年的《动态规划》中谈到了“维度灾难”，他 1961 年关于自适应控制的著作使这个说法广为人知@bellman1961。

各数据集都有自己的历史。R. A. Fisher 在 1936 年用 E. Anderson 的鸢尾花测量数据提出了他的线性判别函数[@fisher1936; @anderson1935]，J. C. Bezdek 等人列出了流传版本中的错误[@bezdek1999]。K. B. Gorman、T. D. Williams 和 W. R. Fraser 在 2007 年至 2009 年测量了企鹅数据[@gorman2014]。A. Azzalini 和 A. W. Bowman 分析了 1985 年 8 月老忠实间歇泉的喷发数据[@azzalini1990]。红葡萄酒数据来自 P. Cortez 等人[@cortez2009]，肿瘤数据来自 W. N. Street、W. H. Wolberg 和 O. L. Mangasarian[@street1993]。E. Alpaydin 和 C. Kaynak 收集了手写数字数据[@alpaydin1998]，J. R. Quinlan 使用了汽车油耗数据（Auto MPG）[@quinlan1993]。W. W. Zachary 观察了空手道俱乐部的分裂[@zachary1977]，城市位置数据来自 GeoNames[@geonames]。

## 后续内容

第 2 章用@sec:dmx-variables中的编码对汽车数据拟合线性模型。第 3 章计算标准化数据的主成分，并证明多维标度的 Schoenberg 定理。第 5 章用马哈拉诺比斯距离和最近邻进行分类，这里会再次用到@thm:dmx-distance-concentration。第 8 章用 EM 算法填补缺失的马力值，第 12 章补全一个缺了很多项的矩阵。

## 其他图书

Jolliffe [@jolliffe2002] 详细讨论了在主成分分析中如何选择协方差矩阵和相关矩阵。Strang [@strang2019] 从线性代数的角度讲解 Gram 矩阵和距离矩阵。Tukey [@tukey1977] 至今仍是讲如何观察数据的最好一本书。
