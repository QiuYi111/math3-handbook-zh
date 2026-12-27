---
title: 极小极大与比较
---

## 库朗公式

数$\frac{D(u, u)}{\lVert u \rVert^2}$是$u \in V(U)$的瑞利商，$u \ne 0$。它的最小值是$\lambda_1$（@sec:psv-general）。其他特征值有类似的公式，其中不涉及任何特征函数。设$U$有界、开且非空。

::: theorem thm:psv-minmax (库朗的极小极大公式) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
对每个$k \ge 1$
$$ \lambda_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{D(u, u)}{\lVert u \rVert^2} , $$ {#eq:psv-minmax}
其中$E$遍历$V(U)$的$k$维子空间。最小值在$\varphi_1, \dots, \varphi_k$的张成空间上取得。
:::

::: proof
设$T$是@eq:psv-green-operator中算子$G$限制在希尔伯特空间$V(U)$上的限制，因此$D(Tu, v) = \langle u, v \rangle$。它对$D$是自伴的。它是紧的：由@thm:psv-eigenfunctions证明的第2步，$V(U)$中的有界序列有在$L^2(U)$中收敛的子序列，且$G$是从$L^2(U)$到$V(U)$的有界映射。它的特征向量是函数$\lambda_k^{-1/2} \varphi_k$，特征值为$\frac{1}{\lambda_k}$，由那里的第4步可知它们在$V(U)$中完备。因此$T$的第$k$个正特征值是$\frac{1}{\lambda_k}$，按重数计。$T$在$V(U)$上的瑞利商是
$$ R_T(u) = \frac{D(Tu, u)}{D(u, u)} = \frac{\lVert u \rVert^2}{D(u, u)} . $$
由@thm:cst-min-max，$\frac{1}{\lambda_k}$是所有$k$维$E$上的$\min_E R_T$的最大值，且在前$k$个特征向量的张成空间上取得。对这些正数取倒数，最大值和最小值就互换位置。
:::

设$N(\lambda)$，或$N_U(\lambda)$，为不超过$\lambda$的$\lambda_k$的个数（允许重复）。该定理说明$N(\lambda)$是$V(U)$的一个子空间中$D(u, u) \le \lambda \lVert u \rVert^2$所占据的最高维数。

## 较大的集合音调较低。

::: corollary cor:psv-monotone (定义域单调性) {lean="none: needs the min-max formula for the Dirichlet eigenvalues, which Mathlib does not have"}
设$U$和$U'$为有界、开放且非空的集合。

1. 若$U \subseteq U'$，则$\lambda_k(U') \le \lambda_k(U)$对所有$k$成立。
2. 若$U_1, \dots, U_p$是$U$中互不相交的开子集，则$N_U(\lambda) \ge N_{U_1}(\lambda) + \dots + N_{U_p}(\lambda)$对所有$\lambda$成立。
:::

这就是**域单调性**。理由是：$V(U)$中的函数以$0$延拓后，就是$V(U')$中的函数，且积分相同。所以集合越大，试探函数空间越大。细节见@exr:psv-monotone。这也说明该命题对绝热边界不成立。

@fig:psv-monotone展示了位于两个圆盘之间的正方形的排序情况。小圆盘的前几个特征值为$4 j_{0,1}^2 = 23.13$，正方形的前几个特征值为$2\pi^2 = 19.74$，大圆盘的前几个特征值为$2 j_{0,1}^2 = 11.57$。

::: figure fig:psv-monotone {fig=n9-psv-monotone width=0.9}
(a) 内切圆盘（半径$\frac12$）和外接圆盘（半径$\frac{1}{\sqrt2}$）之间的单位正方形。(b) 这三个集合的前四个特征值，自上而下依次对应内切圆盘、正方形和外接圆盘。在每处，对同一个$k$，集合越大，数值越低。
:::

## 用试探函数求上界

任何$u \in V(U)$都给出$\lambda_1 \le \frac{D(u, u)}{\lVert u \rVert^2}$。一个良好的猜测会得到一个好的界限。

::: example ex:psv-trial (没有贝塞尔函数的鼓面)
在单位圆盘上取$u = 1 - r^2$。由$V(B)$知它属于@prop:psv-classical。于是$|\nabla u|^2 = 4r^2$，所以
$$ D(u, u) = 2\pi \int_0^1 4 r^3 \, dr = 2\pi , \qquad \lVert u \rVert^2 = 2\pi \int_0^1 (1 - r^2)^2 \, r \, dr = \frac\pi3 . $$
所以 $\lambda_1 \le 6$。真值是 $j_{0,1}^2 = 5.7832$，比 $4$% 低。函数的误差大于特征值的误差。对于 $u = \varphi_1 + \delta \varphi_k$ 且 $\delta$ 较小时，商为 $\lambda_1 + \frac{\delta^2}{1 + \delta^2} (\lambda_k - \lambda_1)$，因此误差量级为 $\delta^2$。
:::

::: check chk:psv-minmax
1. @fig:psv-general中的L形区域，位于边长为$2$的正方形和矩形$(0, 2) \times (0, 1)$之间。关于$\lambda_1$可以推出哪些界？
2. @eq:psv-minmax为何在“min”与“max”互换位置时为假？
3. 试函数能否给出$\lambda_1$的下界？
:::
