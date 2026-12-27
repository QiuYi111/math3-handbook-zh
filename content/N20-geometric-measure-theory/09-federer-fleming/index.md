---
title: 费德勒–弗莱明的紧性定理
---

把单位正方形切成细的水平线段。取$k$条线段，每条携带一单位流量的份额$\frac1k$。在@fig:fefl-opening中，线段越来越多、越来越细，总长度（连同份额）始终是$1$。极限中不再有线段，只有穿过整个正方形的流动。曲线的极限可能根本不是曲线。

::: figure fig:fefl-opening {fig=n20-fefl-opening width=0.95}
平行线段的重数为$\frac1k$，对$k = 2, 5, 14$所示。厚度表示重数。每个方格中的质量是$1$，极限则分布在整个方格上。
:::

如果每根线携带的都是整数，这种情况就不会发生。费德勒和弗莱明在1960年证明：有界整电流序列的极限仍是整电流。本章证明他们的定理。然后解决流的普拉托问题：每个闭边界都有最小质量的填充。对某些曲面，例如复多项式的零点集，一个微分形式就能证明它们是最优的。

## 本章目标

学完本章后，你可以：

- 把电流推到网格上，并控制所有质量，且用等周界填充一个圈；
- 用坐标投影计算切片，并据此判断一个流是否可求长；
- 陈述并证明闭性定理、边界定理和紧性定理；
- 求给定边界的最小质量流，并说明这样做不能得到什么；
- 用校准证明一个曲面的面积最小，并在网格上计算最小链。

## 预备知识

来自A2：实正规算子的正规形（@cor:spec-real-normal-form）。来自N6：Tonelli 定理（@thm:fub-tonelli）、Fatou 引理（@thm:mct-fatou）和 Radon–Nikodym 定理（@thm:radn-radon-nikodym）。来自第1章：覆盖、密度和弱极限（@thm:hcov-besicovitch、@thm:hcov-density-comparison、@thm:hcov-weak-compactness）。来自第2章：Lipschitz 映射的延拓（@thm:lipf-kirszbraun）。来自第4章：可求长集及其切平面和余面积公式（@def:rcfb-rectifiable、@thm:rcfb-tangent、@thm:rcfb-coarea）。来自第6章：$BV$中的紧性和 Poincaré 不等式（@thm:fper-compactness、@thm:fper-poincare）。

第8章的内容每一页都要用到。我们需要流及其质量（@def:curr-current、@prop:curr-finite-mass），像与锥（@prop:curr-lipschitz-image、@cor:curr-cone），正规流与整电流（@def:curr-normal、@def:curr-integral），切片（@thm:curr-slicing）以及平坦范数（@def:curr-flat-norm）。

“第9.3节”等均指本章。角点在$\mathbb{Z}^n$中的单位立方体，以及它们乘以$\varepsilon$得到的倍数，构成网格。*面*总是闭的，并带有自然定向。
