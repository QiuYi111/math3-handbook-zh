---
title: 补充阅读
---

## 历史

梅内克缪斯（Menaechmus）约在公元前$350$年发现了圆锥曲线，佩尔加的阿波罗尼奥斯（Apollonius of Perga）约在公元前$200$年写成了八卷《圆锥曲线论》[@heath1896]。阿波罗尼奥斯用平面截一个斜圆锥，并根据@exr:cnq-apollonius的性质为三种曲线命名。亚历山大城的帕普斯（Pappus of Alexandria）约在公元$300$年证明了这三种曲线都具有焦点与准线的性质。

热尔米纳尔·皮埃尔·达朗贝尔（Germinal Pierre Dandelin）于1822年在布鲁塞尔科学院宣读了关于@thm:cnq-dandelin中的球的论文[@dandelin1822]。詹姆斯·约瑟夫·西尔维斯特（James Joseph Sylvester）于1852年证明了惯性定律[@sylvester1852]。由此，@sec:cnq-affine的符号差对成为一个不变量，二次曲线和二次曲面的分类也成为线性代数的一部分。

## 后续内容

第9章把第8章中的无穷远点加入平面。于是椭圆、抛物线和双曲线成为同一条射影二次曲线。@sec:cnq-five-points的极把每个关于二次曲线上点的定理变为关于其切线的定理，也把帕斯卡定理变为布里安雄定理。第10章在@sec:cnq-quadrics的双曲面$x^2 + y^2 - z^2 = -1$的一叶上构造双曲平面。G3 卷把二次曲面作为曲面来研究，讨论它们的曲率，并再次遇到@thm:cnq-rulings的直纹曲面。

## 其他参考书

[@brannan2012，第1章]用焦点与准线、达朗贝尔球、反射性质以及由方程判断二次曲线类型的方法来讨论二次曲线，第2.5节把仿射映射用于二次曲线。[@glaeser2016]是一本关于平面和空间中二次曲线的长篇著作，插图丰富。[@bergerpansu1984]在“射影二次曲面”“仿射二次曲面”和“欧几里得二次曲线”几章中给出了本章的习题及解答。

在 Mathlib 中，二次型是`QuadraticForm`，是`QuadraticMap`的特例，通过可逆线性映射联系的两个型是`QuadraticMap.Equivalent`[@mathlib2026]。西尔维斯特惯性定律表现为`QuadraticForm.equivalent_signType_weighted_sum_squared`，它把实二次型写成平方和，符号分别为$1$、$-1$和$0$，个数为`QuadraticForm.sigPos`和`QuadraticForm.sigNeg`。对称矩阵的特征值是`Matrix.IsHermitian.eigenvalues`，有`Matrix.IsHermitian.spectral_theorem`，而`Matrix.det_fin_three`展开一个$3 \times 3$行列式。我们没有在 Mathlib 中找到达朗贝尔定理或二次曲线、二次曲面分类的陈述。
