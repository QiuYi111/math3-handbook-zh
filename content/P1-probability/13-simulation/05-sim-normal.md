---
title: 正态样本
---

正态分布的分位函数没有公式。乔治·博克斯和梅文·穆勒于1958年发现了一种精确方法，用两个均匀数得到两个正态数，完全不需要拒绝采样@box1958。

## Box-Muller 变换

::: theorem thm:box-muller (Box-Muller 变换)
设$U_1$和$U_2$相互独立，且在$(0, 1)$上均匀分布。设
$$ R = \sqrt{-2 \ln U_1} , \qquad \Theta = 2\pi U_2 , \qquad Z_1 = R \cos\Theta , \qquad Z_2 = R \sin\Theta . $$
则$Z_1$和$Z_2$相互独立，且各自服从标准正态分布。
:::

::: lean thm:box-muller
:::

证明见@exr:sim-box-muller-full。它按@ex:jd-polar-normal的方法计算$(Z_1, Z_2)$的密度，并用到第7章的@thm:jd-change-of-variables，其证明依赖 N2。该定理说，若$T$是平面两个开集之间的光滑双射，且逆映射$S$也光滑，则$T(X, Y)$的密度为$f(S(u, v)) \, |J_S(u, v)|$。这里$f$是$(X, Y)$的密度，$J_S$是$S$的雅可比行列式。

::: algorithm alg:box-muller (Box–Muller 变换)
输入：均匀分布随机数源。输出：两个独立的标准正态样本。

1. 抽取$U_1$，使其在$(0, 1]$上均匀分布；抽取$U_2$，使其在$[0, 1)$上均匀分布。
2. 令$R = \sqrt{-2 \ln U_1}$，$\Theta = 2\pi U_2$。
3. 返回$R \cos\Theta$和$R \sin\Theta$。
:::

::: lean alg:box-muller
:::

@fig:box-muller展示了这个映射的作用。条带$u_1 < e^{-2} \approx 0.135$映射到半径为 2 的圆的外部，这正是概率$\mathbb{P}(Z_1^2 + Z_2^2 > 4) = e^{-2}$。

::: figure fig:box-muller {fig=p1-box-muller width=1}
Box–Muller 变换。（a）单位正方形内的 1000 个均匀分布点，其中竖线为$u_1 = 0.05, 0.3, 0.8$，横线为$u_2 = 0.125, 0.375, 0.625, 0.875$。（b）这些点的像：1000 对独立的标准正态数。竖线映射到半径为$2.45$、$1.55$和$0.67$的圆，横线映射到沿对角线方向的射线。
:::

## 极坐标法

正弦和余弦计算费时。1964 年，George Marsaglia 和 Thomas Bray 找到了一种避开它们的方法 [@marsaglia1964]。

::: example ex:sim-polar-method (例题：极坐标法)
抽取$V_1$和$V_2$，使它们在$(-1, 1)$上均匀且相互独立，直到$S = V_1^2 + V_2^2$满足$0 < S < 1$。这是从正方形落到圆盘内的拒绝采样，接受率为$\frac\pi4$。然后返回$Z_i = V_i \sqrt{-2 \ln S / S}$，其中$i = 1, 2$。在接受的条件下，$S$在$(0, 1)$上均匀分布，且$(V_1, V_2)$的角度均匀分布，并与$S$独立（@exr:sim-polar-method）。所以$V_1 / \sqrt S$和$V_2 / \sqrt S$是一个均匀角度的余弦和正弦，$\sqrt{-2 \ln S}$是@thm:box-muller的$R$，其中$U_1 = S$。
:::

## 其他正态分布规律

标准正态分布通过仿射变换给出所有其他正态分布（@thm:normal-affine）：$\mu + \sigma Z$服从$\mathcal N(\mu, \sigma^2)$分布。具有给定相关系数的数对也以同样方式得到。

::: example ex:sim-bivariate-normal (一个实例：相关正态对)
设$Z_1$和$Z_2$独立且服从标准正态分布，设$-1 < \rho < 1$，并令$X = Z_1$，$Y = \rho Z_1 + \sqrt{1 - \rho^2} \, Z_2$。则由@thm:variance-of-sum得$\operatorname{Var}(Y) = \rho^2 + (1 - \rho^2) = 1$，由@prop:jd-covariance-rules得$\operatorname{Cov}(X, Y) = \rho$。所以$(X, Y)$是相关结构为@def:bivariate-normal、相关系数为$\rho$的标准二元正态数对。
:::

::: pitfall pit:sim-sum-of-twelve (十二个均匀数之和不是正态变量)
旧程序用$U_1 + \dots + U_{12} - 6$生成正态样本。由中心极限定理，它的分布接近$\mathcal N(0, 1)$：均值为 0，方差为$12 \cdot \frac1{12} = 1$。但和值落在$[-6, 6]$内，所以尾部是错的。真实概率$\mathbb{P}(|Z| > 6)$约为$2 \cdot 10^{-9}$，而和值给出的却是 0。用这种采样器模拟稀有事件会得到错误结果。Box–Muller 变换是精确的，计算代价也更低。
:::

::: check chk:sim-normal
1. 均匀数为$u_1 = e^{-2}$和$u_2 = \frac14$。计算 Box–Muller 数对。
2. 如何从标准正态样本$Z$得到$\mathcal N(5, 4)$的样本？
3. 在极坐标法中，均匀数对中有多少比例被拒绝？
:::
