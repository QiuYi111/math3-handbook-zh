---
title: 核方法
---

@fig:krn-opening展示了两个模拟的环，也就是第7章中的那些环（如果你读过第7章）：150个点在半径为1的圆上，150个点在半径为3的圆上。这次每个点都有一个标签，内或外。平面内没有直线能把这两种标签分开。把到原点的距离的平方作为第三个坐标加上去，就能用一个平面把它们分开。

::: figure fig:krn-opening {fig=c5-krn-opening width=0.95}
模拟的环及其标签（种子 20261223）。(a) 在平面上，内环画成实心点，外环画成空心点。没有直线能把它们分开，但半径为2的虚线圆可以。(b) 映射$(x_1, x_2) \mapsto (x_1, x_2, x_1^2 + x_2^2)$把点抬到抛物面上，图的高度按1/3缩放。内环在高度1.75以下，外环在高度7.31以上，因此高度为4的平面能把它们分开。该平面与抛物面的交线，正是半径为2的圆。
:::

在新坐标系上的线性方法，等价于在旧坐标系上的非线性方法。如果该方法仅通过内积使用数据，我们可以将每个内积替换为一个核函数$k(x, y)$，而无需实际构建新的坐标，这些新坐标可以是无限多个。

该理论给出了正定核、拟合函数所在的再生核希尔伯特空间，以及表示定理：它把求解拟合问题化为求$n$个数。我们用它来拟合燃油经济性与马力之间的关系，给第五章中的环形数据和肿瘤分类，并在不知道标签的情况下用核主成分分析找出环形数据。最后一节用随机特征代替精确核函数，使方法能用于大规模数据。

程序位于`examples/C5/kernel/`。

## 目标

学完本章后，你可以：

- 判断一个函数是否是正定核，并证明高斯核是一个正定核；
- 构建核函数的再现核希尔伯特空间，并用函数的范数对其进行界估。
- 证明表示定理并求解核岭回归的闭式解；
- 由 C4 推导核支持向量机及其对偶问题，并通过序列最小优化法求解对偶问题。
- 从中心化Gram矩阵计算核主成分；
- 用随机傅里叶特征近似高斯核，并利用霍夫丁不等式对误差进行界估。

## 先决条件

从A1你需要内积空间（@def:inner-product-space）、柯西-施瓦茨不等式（@thm:orth-cauchy-schwarz）、勾股定理（@prop:orth-pythagoras）、正交投影（@def:orthogonal-projection、@prop:orth-projection-formula、@thm:best-approximation）、半正定矩阵（@def:positive-semidefinite）以及谱定理（@thm:spectral-real）。从N3你需要度量空间的完备化（@def:cmpl-completion、@thm:cmpl-completion-exists）。从C4你需要支持向量机及其软间隔和其对偶形式（@eq:ldual-soft-margin、@prop:ldual-svm-dual）、强对偶性（@thm:ldual-strong-duality）、凸规划的KKT定理（@thm:kkt-convex-slater）以及成对方法@alg:ldual-svm-coordinate。从P1你需要霍夫丁不等式（@thm:hoeffding）。从本卷你需要第一章的Gram矩阵（@def:dmx-gram）、第二章的回归样条（@def:linm-regression-spline）以及第三章的主成分（@alg:eym-pca、@prop:eym-gram-trick）。
