---
title: 补充阅读
---

## 历史

1825年发表的一篇论文中，奥古斯丁-路易·柯西定义了两个复数之间的复变函数积分。他证明，只要函数在两条路径之间保持有限且连续，积分值就不随路径的移动而改变 [@cauchy1825]。在1846年的一篇笔记中，他陈述了闭合曲线情形的定理，并借助格林公式加以证明，而该公式是他未加证明地陈述的 [@cauchy1846]。这就是@prop:cint-green的证明，它要求导数连续。

埃杜阿德·古尔萨去掉了这一条件。1900年，他把区域切成小正方形，证明了在每个点都有复导数的函数的这个定理，且对导数不加任何条件 [@goursat1900]。阿尔弗雷德·普林斯海姆在下一卷中指出，用三角形分割更简便 [@pringsheim1901]；用嵌套三角形的这一形式，是大多数书中@thm:cint-goursat的证明。

一般形式@thm:cint-general有多种证明方法。约翰·迪克森于1971年给出了一种仅一页的证明，该证明仅使用了盘形区域的积分公式和利奥维尔定理@dixon1971，第四章沿用了这一证明。

## 它去了哪里

第4章利用圆盘上的柯西定理证明柯西积分公式，并由它得到@thm:cint-general的证明。第5章把环域上的全纯函数展开为洛朗级数。第6章用留数定理、长度估计和钥匙孔曲线计算实积分。第7章的辐角原理就是像曲线$f \circ \gamma$关于$0$的指标。第10章证明单连通区域的黎曼映射定理。

## 其他书籍

[@ahlfors1979，第4章]对矩形证明古尔萨定理，并在带指标条件下陈述柯西定理，与@thm:cint-general相同。[@steinshakarchi2003，第2章]对三角形证明古尔萨定理，然后给出圆盘上以及玩具围道所围区域上的柯西定理，第3章讲同伦和单连通性。[@needham2023，第7至9章]配有大量插图，讲解积分、指标和曲线的变形。[@trefethen2014]分析@alg:cint-trapezoid的梯形法则对周期被积函数的几何收敛。在 Mathlib 中，圆上的积分是`circleIntegral`，沿路径的积分是`curveIntegral`。@prop:cint-circle-powers是`circleIntegral.integral_sub_zpow_of_ne`。矩形上的古尔萨定理是`Complex.integral_boundary_rect_eq_zero_of_differentiableOn`，而圆盘上的原函数来自`DifferentiableOn.isExactOn_ball`[@mathlib2026]。
