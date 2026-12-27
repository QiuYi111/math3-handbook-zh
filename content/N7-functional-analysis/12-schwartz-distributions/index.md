---
title: 局部凸空间与分布
---

函数$f(x) = \frac12 |x|$在$0$处有一个角点。它在$0$左侧的导数为$-\frac12$，在右侧的导数为$\frac12$，其二阶导数在除$x \ne 0$外的每个点处为$0$。用$f_\varepsilon(x) = \frac12 \sqrt{x^2 + \varepsilon^2}$等方法使角点光滑化。则$f_\varepsilon''$在$0$附近是一个窄的隆起，对每个$\varepsilon$其积分值为$f_\varepsilon'(\infty) - f_\varepsilon'(-\infty) = 1$。@fig:lcvx-opening展示了这三个函数。

::: figure fig:lcvx-opening {fig=n7-lcvx-opening width=0.95}
左：$f(x) = \frac12 |x|$及其光滑化版本$f_\varepsilon$，其中$\varepsilon = 0.3$。中：导数，从$-\frac12$到$\frac12$的阶梯，以及一条光滑的斜坡。右：$f_\varepsilon''$，其中$\varepsilon = 0.3$和$0.1$。每个隆起的面积为$1$，当$\varepsilon$减小时，它变得越来越窄、越来越高。
:::

当$\varepsilon \to 0$时，这些隆起作为函数没有极限。它们对光滑函数$\varphi$的作用有一个极限：$\int f_\varepsilon'' \varphi \, dx \to \varphi(0)$。因此，$f$的二阶导数应是映射$\varphi \mapsto \varphi(0)$。分布是作用在光滑测试函数上的连续线性泛函，每个分布都有各阶导数。

测试函数空间没有能刻画其收敛性的范数。因此，本章首先研究拓扑由一族半范数产生的空间。

## 目标

学完本章后，你可以：

- 通过半范数的不等式，判断局部凸空间之间的线性映射是否连续；
- 证明具有可数族半范数的空间是度量空间，并识别弗雷歇空间；
- 构造测试函数和平滑化算子（mollifiers），并用具有紧支集的光滑函数逼近函数；
- 对分布求导，计算具有跳跃和角点的函数的导数，并求分布的极限；
- 计算平面与空间中拉普拉斯方程的基本解，并求解$\Delta u = f$。
- 说明为什么测试函数空间没有能刻画其收敛性的范数。

## 先决条件

你需要用到本书第1至第5章的内容，尤其是Hahn-Banach定理及其分离性质（@thm:hahn-complex、@lem:hahn-point-open）和开映射定理（@thm:omap-open-mapping）。有一个例题用到了第7章的弱拓扑与弱*拓扑（@def:wtop-weak、@def:wtop-weak-star），有一道习题用到了第6章$L^1$的对偶（@thm:refl-l1-dual）。从N6你需要控制收敛定理（@thm:mct-dominated、@thm:mct-parameter-derivative）、平滑化算子（mollifiers）（@prop:lsp-mollify）和Radon测度（@def:rmk-radon）。从N2你需要多指标与泰勒公式（@thm:taylor-higher-order-rn），以及格林定理与高斯定理（@thm:green-general、@thm:gauss-general）。从N3你需要Baire范畴定理（@thm:baire-category），从G1你需要紧收敛拓扑（@def:fsp-compact-convergence）。第12.8节用到N5。

标量是复数。$\Omega$是$\mathbb{R}^n$的一个非空开子集，且$|x|$是欧几里得范数。设$\alpha = (\alpha_1, \dots, \alpha_n)$为多指标，按N2所述，$|\alpha| = \alpha_1 + \dots + \alpha_n$，$\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$，$x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$，$\alpha! = \alpha_1! \cdots \alpha_n!$。分布记为$u$，测试函数记为$\varphi$、$\chi$或$\theta$，微分算子记为$L$，基本解记为$E$。
