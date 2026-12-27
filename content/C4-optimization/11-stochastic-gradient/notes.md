---
title: 补充阅读
---

## 历史

H. Robbins 和 S. Monro 于 1951 年开创了这一领域[@robbins1951]。他们称自己的方法为随机逼近。J. Kiefer 和 J. Wolfowitz 于 1952 年将其改用于从带噪声的值中求回归函数的最大值，用差分代替导数[@kiefer1952]。J. Blum 于 1954 年证明该方法以概率$1$收敛，H. Robbins 和 D. Siegmund 于 1971 年给出了几乎超鞅定理，用它可证明许多这类方法收敛。

20世纪70年代，A. Nemirovski 和 D. Yudin 研究了带有噪声梯度的凸问题的复杂性，并证明了$1/\sqrt{k}$的@thm:sgd-convex-rate阶是最佳可能的[@nemirovski1983]。1992年，B. Polyak 和 A. Juditsky 证明了对迭代点进行平均可以得到最优的渐近协方差[@polyak1992]，D. Ruppert 独立得出了相同结论。2009年，A. Nemirovski、A. Juditsky、G. Lan 和 A. Shapiro 证明了阶为$1/\sqrt{k}$的步长结合平均比依赖于$\mu$估计的阶为$1/(\mu k)$的步长更为可靠[@nemirovski2009]。

机器学习使该方法成为核心。L. Bottou 认为，对大规模数据集，廉价的步长胜过更快的收敛速率[@bottou2018]。N. Le Roux、M. Schmidt 和 F. Bach 于 2012 年发现，有限和允许用 SAG 以廉价的步骤获得线性速率；期刊版为[@schmidt2017]。R. Johnson 和 T. Zhang 于 2013 年提出 SVRG，证明更短，且不需要梯度表[@johnson2013]；A. Defazio、F. Bach 和 S. Lacoste-Julien 于 2014 年提出 SAGA[@defazio2014]。

J. Duchi、E. Hazan 和 Y. Singer 于 2011 年发表了 AdaGrad，用于稀疏数据的在线学习[@duchi2011]。D. Kingma 和 J. Ba 于 2014 年提出 Adam，它成为神经网络的默认方法[@kingma2015]。2018 年，S. Reddi、S. Kale 和 S. Kumar 发现 Adam 的收敛性证明有误，并给出了@sec:sgd-adaptive的反例[@reddi2018]。

## 后续内容

第 12 章讨论非凸函数，例如神经网络的损失。在那里，SGD 找到一个梯度小的点，用$\mathbb{E} \lVert \nabla f \rVert^2 = O(1/\sqrt{k})$代替对$f - f^*$的界。每次随机步之后的近端步可处理惩罚项，如第 10 章的 1-范数。分卷 C5《数据分析》和 C12《机器学习数学》用这些方法拟合模型。

## 其他书籍

综述[@bottou2018]论述了机器学习中的 SGD、小批量、方差缩减和二阶方法，并附有证明。J. Nocedal 和 S. Wright [@nocedal2006]论述了 SGD 所取代的确定性方法。Y. Nesterov [@nesterov2018]给出了下界和一阶方法的速率。
