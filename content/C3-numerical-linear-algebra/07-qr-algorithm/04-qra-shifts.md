---
title: 移位
---

带移位的步骤@eq:qra-step使最后一行以移位量$s$（@sec:qra-subspace）作逆迭代。本节选取$s$。目标是收敛速率趋于零，与C1中的雷利商迭代相同。

## 雷利移位

雷利移位是$s = h_{nn} = e_n^{\mathsf T} H e_n$，即$e_n$的雷利商。当$h_{n, n - 1}$较小时，$e_n^{\mathsf T}$近似为左特征向量，而$h_{nn}$近似为其特征值。

::: theorem thm:qra-rayleigh-quadratic (雷利移位二次收敛)
设$H$为$n$阶上赫森伯格矩阵，令$s = h_{nn}$，$\varepsilon = \lvert h_{n, n - 1} \rvert$。设$H_{11}$为$n - 1$阶顺序主子矩阵，并设$H_{11} - s I$的最小奇异值为$\delta > 0$。则步骤@eq:qra-step给出
$$ \lvert h'_{n, n - 1} \rvert \le \frac{\varepsilon^{2} \lVert H(1{:}n{-}1, n) \rVert_2}{\delta^{2}} . $$ {#eq:qra-rayleigh-bound}
若$H$是对称三对角矩阵，则$\lvert h'_{n, n - 1} \rvert \le \varepsilon^{3} / \delta^{2}$。
:::

::: proof
对$H - s I$作用$G_1^{\mathsf T}, \dots, G_{n - 2}^{\mathsf T}$。它们只作用于第$1, \dots, n - 1$行，所以最后一行仍是$(0, \dots, 0, h_{n, n - 1}, 0)$，因为$h_{nn} - s = 0$。设$x$和$y$分别是在$(n - 1, n - 1)$和$(n - 1, n)$处的新元素。

最后一次旋转的因子为$c = x / r$和$\sigma = h_{n, n - 1} / r$，其中$r = \sqrt{x^{2} + \varepsilon^{2}}$。它使$r_{nn} = -\sigma y$成立，至多差一个符号。在$R Q$中，最后一行一直为$r_{nn} e_n^{\mathsf T}$，直到最后一次旋转$G_{n - 1}$作用于第$n - 1$列和第$n$列。该旋转使元素$(n, n - 1)$等于$\pm \sigma r_{nn}$。加上$s I$不会改变它，所以
$$ \lvert h'_{n, n - 1} \rvert = \frac{\varepsilon^{2} \lvert y \rvert}{x^{2} + \varepsilon^{2}} \le \frac{\varepsilon^{2} \lvert y \rvert}{x^{2}} . $$
旋转后矩阵的前$n - 1$列限制在第$1, \dots, n - 1$行上，组成$\tilde G^{\mathsf T} (H_{11} - s I)$，其中$\tilde G$是正交的。这个矩阵是上三角矩阵，其最后一个对角元素为$x$。对于上三角矩阵$T$，有$\lVert T^{-1} \rVert \ge \lvert (T^{-1})_{n - 1, n - 1} \rvert = 1 / \lvert x \rvert$。所以$\lvert x \rvert \ge \delta$。

元素$y$是向量$\tilde G^{\mathsf T} H(1{:}n{-}1, n)$的一个分量。旋转是正交的，所以$\lvert y \rvert \le \lVert H(1{:}n{-}1, n) \rVert_2$，由此得到@eq:qra-rayleigh-bound。当$H$是三对角矩阵时，第$n$列在第$n - 1$行以上为零，旋转$G_{n - 2}^{\mathsf T}$混合它的两个元素$n - 2$和$n - 1$。所以$y = c_{n - 2} h_{n - 1, n}$，而在对称情形下$\lvert y \rvert \le \lvert h_{n - 1, n} \rvert = \varepsilon$。
:::

假设$h_{nn}$收敛到一个简单特征值$\lambda$。则$H$趋近于一个块上三角矩阵，且$H_{11}$的特征值趋近于其他特征值。@eq:qra-rayleigh-bound中的列范数至多为$\lVert H \rVert_F$，这在迭代步骤中保持不变。在对称情况下，$\delta$趋近于$\lambda$到其他特征值的距离，因此收敛是局部三次的。对于非对称矩阵，$\delta$是一个奇异值，而非该距离，当$H_{11}$远离正规矩阵时，它可能很小。若$\delta$始终保持在一个正的下界之上，则收敛是局部二次的。

@fig:qra-convergence-rate展示了两种收敛速率。非对称矩阵得到$7.1 \cdot 10^{-3}$、$8.9 \cdot 10^{-6}$、$1.6 \cdot 10^{-11}$和$4.3 \cdot 10^{-23}$。对称矩阵得到$9.7 \cdot 10^{-2}$、$8.7 \cdot 10^{-4}$、$2.2 \cdot 10^{-9}$和$6.3 \cdot 10^{-26}$。在双精度下，该元素在三四步后就低于收缩水平。

::: figure fig:qra-convergence-rate {fig=c3-qra-convergence-rate width=0.9}
每步用雷利移位后$h_{65}$的大小。黑色曲线对应$V \operatorname{diag}(1, \dots, 6) V^{-1}$的赫森伯格化形式，它不对称，指数每步约翻倍。高亮曲线对应对称三对角矩阵，指数每步约变为三倍。
:::

## 雷利移位失效时

该定理是局部的。它要求$\varepsilon$很小而$\delta$不太小；在远离收敛时，移位可能不起作用。

::: proposition prop:qra-rayleigh-fails (雷利移位可能停滞)
设$H$的两行分别是$(0, 1)$和$(1, 0)$。用雷利移位$s = h_{22} = 0$做QR步骤，得到$H' = H$，至多差符号（即$H' = D H D$，其中$D = \operatorname{diag}(\pm 1)$）。
:::

::: proof
矩阵$H - s I = H$是正交矩阵，因此其带有正对角元的QR分解为$H = H \cdot I$。然后$H' = R Q + 0 \cdot I = I H = H$。另一种符号选择会将$Q$变为$Q D$，并将$R$变为$D R$，从而得到$D H D$。旋转变换的行列式为1且$\det H = -1$，因此将$G_1$旋转@eq:qra-step使得$r_{11} = 1$成立，可得$r_{22} = -1$。它给出$-H = D H D$和$D = \operatorname{diag}(1, -1)$。
:::

C1 在@ex:evc-qr-stall中遇到过同一个矩阵。其特征值是$1$和$-1$，位移 0 位于二者正中间。以此位移做反迭代的收敛速率为 1。@fig:qra-opening的 Laplacian 停滞是同样的原因：其谱关于位移 2 对称。

## 威尔金森移位

威尔金森移位是$H$尾部$2 \times 2$块中更接近$h_{nn}$的那个特征值（@def:evc-wilkinson-shift）。对于@prop:qra-rayleigh-fails中的矩阵，这个块就是整个矩阵。它的特征值$\pm 1$与 0 的距离相等，选哪一个都会使$H - s I$奇异。随后一步就把矩阵分裂开，正如@sec:qra-step对精确移位所展示的那样。

当$h_{n, n - 1}$很小时，威尔金森移位与$h_{nn}$相差$O(\varepsilon)$，对称情形下相差$O(\varepsilon^{2})$。于是@thm:qra-rayleigh-quadratic的局部收敛速率对它也成立（@exr:qra-rayleigh-quadratic-proof）。它的优势在于全局收敛。

::: theorem thm:qra-wilkinson-global (威尔金森移位的全局收敛性)
设$T$为实对称、非约化的三对角矩阵。带威尔金森移位的 QR 算法使$t_{n, n - 1}$对每个这样的$T$都趋于零。收敛速度至少是二次的，一般情况下是三次的。
:::

威尔金森于 1968 年证明了这一点[@wilkinson1968]。帕雷特给出了证明，其中用到由最后两个非对角元构成的一个量，该量每步都减小[@parlett1998，第 8 章]。对于非对称矩阵，还没有这样的定理。在非对称情形下，实际算法会加入@sec:qra-francis中的例外移位。

::: check chk:qra-shifts
1. 设$\varepsilon = 10^{-3}$、$\delta = 1$和$\lVert H(1{:}n{-}1, n) \rVert_2 = 1$。@eq:qra-rayleigh-bound经过一步后给出什么？若$\delta$且列范数保持为 1，经过两步后给出什么？
2. 求矩阵（其行分别为$(2, 1)$和$(1, 0)$）的威尔金森移位。
3. @fig:qra-convergence-rate中对称直线的指数约为$-1, -3, -9, -25$。精确的三次收敛会给出怎样的比值？
:::
