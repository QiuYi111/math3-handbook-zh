---
title: $\mathbb{R}^n$中的变量替换
---

取映射 $\varphi(x, y) = (x^2 - y^2, 2xy)$，它把复数 $x + iy$ 平方。它把正方形 $Q = [0.5, 1.5] \times [0, 1]$ 的网格弯成曲线形单元格，见 @fig:cvar-opening。每个小单元格的像几乎是一个平行四边形。导数 $D\varphi$ 给出这个平行四边形，其面积是小单元格面积的 $|\det D\varphi|$ 倍。把这些面积相加，得到 $\varphi(Q)$ 的面积为 $\int_Q |\det D\varphi| \, dm = \int_Q 4(x^2 + y^2) \, dm = \frac{17}{3}$。

::: figure fig:cvar-opening {fig=n6-cvar-opening width=0.95}
左图：带有 $5 \times 5$ 网格的正方形 $Q$，其中小正方形 $S = [1.1, 1.3] \times [0.6, 0.8]$ 被涂色。右图：网格线在 $\varphi$ 作用下的像，且 $\varphi(S)$ 被涂色。虚线平行四边形是 $S$ 在 $S$ 中心处导数作用下的像，其面积 $0.309$ 接近正方形 $\varphi(S)$ 的面积 $0.310$。
:::

N2 对若尔当可测集上的连续函数证明了这条法则（@thm:change-of-variables）。本章用第3章的测度和第10章的微分定理，对每个可积函数证明它。我们先看线性映射和因子 $|\det T|$（@sec:cvar-linear）。然后把一个小立方体与它在 $C^1$ 映射下的像比较，并证明这类映射把零测集映成零测集（@sec:cvar-cubes）。变量替换定理的证明来自对测度 $E \mapsto m(\varphi(E))$ 求导（@sec:cvar-theorem）。极坐标给出球面上的测度（@sec:cvar-polar）。由此我们求出球面的面积，并看出高维高斯向量落在哪里（@sec:cvar-gaussian）。最后，我们求变换后的随机向量的密度（@sec:cvar-link-p1）。

## 目标

学完本章后，你可以：

- 证明$m(T(E)) = |\det T| \, m(E)$对于线性映射$T$和可测集$E$成立；
- 界出小立方体像的测度，并证明利普希茨映射把零测集映成零测集；
- 证明对 $C^1$ 微分同胚和任一可积函数的变量替换公式。
- 在$\mathbb{R}^n$中使用极坐标积分，并判断$|x|^{-a}$在何时可积；
- 计算 $\int e^{-|x|^2} \, dm$ 以及各个维度下单位球面的面积；
- 当随机向量 $X$ 有密度时，求 $\varphi(X)$ 的密度。

## 先决条件

从 N2 需要导数、$C^1$ 映射、中值不等式、微分同胚、雅可比行列式和反函数定理（@def:class-c1-rn、@thm:mean-value-inequality、@def:diffeomorphism、@def:jacobian-determinant、@thm:inverse-function）。从 A1 需要初等矩阵和行列式的乘积法则（@thm:invertible-elementary、@thm:det-product）。从第2章需要二进盒子和测度的唯一性（@prop:salg-dyadic、@prop:salg-sigma-finite-uniqueness）。从第4、5、6章需要像测度、像测度的积分和平移，以及单调收敛定理（@def:mfn-image、@prop:lint-translation、@thm:mct-monotone）。从第3、7章需要 $\mathbb{R}^n$ 上的勒贝格测度和托内利定理（@thm:omeas-translation-unique、@prop:omeas-dilation、@thm:fub-tonelli）。从第9、10章需要拉东-尼科迪姆定理和在收缩良好的集合上取平均（@thm:radn-radon-nikodym、@prop:ldiff-nicely）。
