---
title: 补充阅读
---

## 历史

B. T. Polyak 在1963年证明：当梯度控制函数值与最小值之间的差距时，即满足@sec:ncvx-pl的不等式时，梯度下降线性收敛 [@polyak1963]。同年，S. Łojasiewicz 在研究实解析函数的梯度流时，为这类函数证明了他的不等式 [@lojasiewicz1963]。K. Kurdyka 在1998年把它推广到可在 o-极小结构中定义的函数 [@kurdyka1998]。H. Karimi、J. Nutini 和 M. Schmidt 在2016年将 PL 不等式与其他无需强凸性即可给出线性速率的条件作了比较，发现它是最弱的条件之一 [@karimi2016]。P.-A. Absil、R. Mahony 和 B. Andrews 在2005年用 Łojasiewicz 不等式证明了：对解析函数，下降法的迭代点收敛 [@absil2005]。

S. A. Piyavskii [@piyavskii1972] 和 B. O. Shubert [@shubert1972] 在1972年各自独立地提出了用于 Lipschitz 函数的锯齿法。A. H. Land 和 A. G. Doig 在1960年为整数规划提出了分支定界法 [@land1960]。K. G. Murty 和 S. N. Kabadi 在1987年证明，连局部问题也很难：判断一个点是否为二次规划或四次多项式的局部极小点是 NP 难的 [@murty1987]。

P. Baldi 和 K. Hornik 在1989年研究了线性神经网络的误差曲面，并证明它没有坏的局部极小点 [@baldi1989]。随着机器学习的发展，人们对鞍点的兴趣重新兴起。R. Ge、F. Huang、C. Jin 和 Y. Yuan 在2015年证明，加噪声的随机梯度下降能在多项式时间内逃离严格鞍点 [@ge2015]。J. D. Lee 及其合作者在2016年证明，随机起点能避开严格鞍点 [@lee2016]；S. S. Du 及其合作者则证明，逃离可能花费指数时间 [@du2017]。C. Jin 及其合作者在2017年证明，扰动梯度下降逃离所需的步数与维数几乎无关 [@jin2017]。Y. Carmon 及其合作者为一阶方法证明了相匹配的下界 [@carmon2020]。J. Sun、Q. Qu 和 J. Wright [@sun2018]，以及 R. Ge、J. D. Lee 和 T. Ma [@ge2016] 证明，相位恢复和矩阵补全是良性的问题。

## 它去了哪里

本章最后一节列出了后续各卷：C5 讲主成分分析和回归，C7 讲整数规划，机器学习卷讲神经网络的训练。

## 其他书籍

Y. Nesterov [@nesterov2018, 第1.1节] 证明了在立方体上对 Lipschitz 函数做全局极小化的下界，即@prop:ncvx-lower-bound-dimension，并讨论了非凸函数的局部方法。J. Nocedal 和 S. J. Wright [@nocedal2006, 第4章] 介绍了利用负曲率的信赖域方法。S. Boyd 和 L. Vandenberghe [@boyd2004] 讨论了凸松弛，即分支定界在多变量情形下的界。
