---
title: 补充阅读
---

## 历史

R. A. Fisher 于1936年在对鸢尾花的四项测量中引入线性判别方向，这一方向相对于类内离散度能最好地区分两个物种 [@fisher1936]。D. R. Cox 于1958年提出用于二值响应的逻辑模型，并用最大似然法拟合 [@cox1958]。J. A. Nelder 和 R. W. M. Wedderburn 于1972年将该模型纳入广义线性模型，所有这些模型都可用同一种迭代重加权最小二乘法算法拟合 [@nelder1972]。A. Albert 和 J. A. Anderson 于1984年描述了完全分离和准完全分离，并证明了@thm:clf-logistic-existence [@albert1984]。

E. Fix 和 J. L. Hodges 于1951年在一份为美国空军撰写的报告中提出了最近邻规则。他们证明了当$k$随$n$增长且$k / n$趋于0时，k-NN 规则是一致的 [@fix1951]。T. Cover 和 P. Hart 于1967年证明了@prop:clf-cover-hart的界 [@cover1967]。ROC 曲线源于20世纪50年代的雷达和信号检测。J. A. Hanley 和 B. J. McNeil 于1982年向医学读者说明，曲线下面积是一对样本正确排序的概率，并给出了其标准误 [@hanley1982]。W. N. Street、W. H. Wolberg 和 O. L. Mangasarian 从数字图像中测量了肿瘤的细胞核 [@street1993]。

## 后续内容

下一章通过交叉验证选择惩罚参数$\lambda$和个数$k$。本卷第11章用核函数和支持向量机构建曲线边界。C12 卷《机器学习的数学》用训练误差和规则类的规模给出分类器测试误差的界。该卷的神经网络部分最后介绍@def:clf-softmax的 softmax 函数。

## 其他书籍

T. Hastie、R. Tibshirani 和 J. Friedman [@hastie2009] 并列讨论判别分析、逻辑回归和最近邻方法，并给出许多数据集。C. M. Bishop [@bishop2006] 从概率角度阐述分类，包括生成模型和判别模型。L. Devroye、L. Györfi 和 G. Lugosi [@devroye1996] 证明了相关理论：贝叶斯误差、最近邻规则的一致性，以及任意规则误差的界。
