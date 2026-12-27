---
title: 兰兰的SOR理论
---

C1 给出了模型问题（@prop:itm-optimal-omega）的最佳 SOR 参数。Young 在 1950 年的学位论文中，对一大类矩阵证明了这一公式。这类矩阵由矩阵的图以及未知量的顺序来定义。

## 性质A与一致的顺序

::: definition def:cit-property-a (性质 A)
一个方阵$A$具有**性质A**，如果其索引被分成两个集合$S_1$和$S_2$，使得$a_{ij} \ne 0$与$i \ne j$蕴含$i$和$j$位于不同的集合中。
:::

所以$A$在$A$的图是二部图（@def:bipartite-graph）时具有性质A。对于网格，当$i + j$为偶数时将点$(i, j)$染成红色，当$i + j$为奇数时染成黑色，如同国际象棋棋盘。每个红色点的邻居都是黑色的，因此5点矩阵具有性质A。**红黑顺序**先列出所有红色点，再列出所有黑色点。

::: definition def:cit-consistently-ordered (一致的顺序)
设 $A = D - L - U$ 且 $D$ 可逆。对每一个复数 $\alpha \ne 0$，令
$$ J(\alpha) = \alpha D^{-1} L + \alpha^{-1} D^{-1} U . $$
矩阵$A$是**一致有序**的，如果$J(\alpha)$的特征值（含重数）不依赖于$\alpha$。
:::

这里 $J(1) = G_J$。由 $\alpha = -1$得 $J(-1) = -G_J$，因此 $G_J$的特征值成对出现 $\pm \mu$，对于一个有序矩阵而言。这就是 @fig:cit-jacobi-spectrum的对称性。不同于性质A，一致排序依赖于未知量的顺序。

::: proposition prop:cit-red-black (红黑顺序)
设$A$具有性质A且有非零对角线，将$S_1$的索引首先编号。然后
$$ A = \begin{pmatrix} D_1 & -C \\ -E & D_2 \end{pmatrix} $$
其中$D_1$和$D_2$为对角矩阵，且$A$是一致有序的。
:::

::: proof
满足$i \ne j$的非零元$a_{ij} \ne 0$连接$S_1$和$S_2$，因此两个对角块都是对角矩阵。于是$D^{-1} L$是对角线下方由$D_2^{-1} E$构成的块，$D^{-1} U$是对角线上方由$D_1^{-1} C$构成的块。取$P = \operatorname{diag}(I, \alpha I)$，
$$ P \, G_J \, P^{-1} = \begin{pmatrix} 0 & \alpha^{-1} D_1^{-1} C \\ \alpha D_2^{-1} E & 0 \end{pmatrix} = J(\alpha) , $$
所以$J(\alpha)$与$G_J$相似。
:::

@fig:cit-red-black展示了$7 \times 7$网格的红黑顺序。

::: figure fig:cit-red-black {fig=c3-cit-red-black width=0.85}
红黑序在$7 \times 7$网格上的排列。（a）25个红点，其中$i + j$为偶数的点（实心），以及24个黑点（空心）；每条边连接一个红点与一个黑点。（b）5点矩阵在红黑序中的排列，红点排在前面。两个对角块，大小分别为25和24，均为对角阵。
:::

按行排列的自然顺序也是一致有序的。给点$(i, j)$赋层级$t = i + j$。下方的邻点$(i - 1, j)$和$(i, j - 1)$层级为$t - 1$，上方的邻点层级为$t + 1$。取$P$为以$\alpha^{i + j}$为对角元的对角矩阵，则$P G_J P^{-1}$中对角线以下的元素乘以$\alpha$，对角线以上的元素乘以$\alpha^{-1}$。于是仍有$J(\alpha) = P G_J P^{-1}$。@exr:cit-tridiagonal将同样的想法用于三对角矩阵。

## 杨氏关系

::: theorem thm:cit-young (年轻)
设$A$有序且$\omega \ne 0$。数$\lambda \ne 0$是$G_\omega$的特征值当且仅当
$$ (\lambda + \omega - 1)^{2} = \lambda \, \omega^{2} \mu^{2} $$ {#eq:cit-young}
其中$\mu$是$G_J$的某个特征值。
:::

::: proof
设 $L_B = D^{-1} L$ 和 $U_B = D^{-1} U$。则 $G_\omega = (I - \omega L_B)^{-1} \bigl( (1 - \omega) I + \omega U_B \bigr)$，且 $\det(I - \omega L_B) = 1$，因为 $L_B$ 是严格下三角矩阵。所以
$$ \det(\lambda I - G_\omega) = \det\bigl( \lambda (I - \omega L_B) - (1 - \omega) I - \omega U_B \bigr) = \det\bigl( (\lambda + \omega - 1) I - \omega (\lambda L_B + U_B) \bigr) . $$
设$s$是$\lambda$的平方根。则$\lambda L_B + U_B = s J(s)$，且$J(s)$的特征值为$\mu_1, \dots, \mu_n$，属于$G_J$。所以
$$ \det(\lambda I - G_\omega) = \prod_{i=1}^{n} (\lambda + \omega - 1 - \omega s \mu_i) . $$
因此，$\lambda$是$G_\omega$的特征值，当且仅当$\lambda + \omega - 1 = \omega s \mu$成立，其中$\mu$是$G_J$的特征值。由于$-\mu$是特征值当且仅当$\mu$是，这等价于@eq:cit-young。
:::

::: proposition prop:cit-gs-jacobi-square (高斯-赛德尔法和雅可比法)
如果$A$始终有序，那么$\rho(G_{GS}) = \rho(G_J)^{2}$。
:::

::: proof
对于$\omega = 1$，@eq:cit-young是$\lambda^{2} = \lambda \mu^{2}$，所以$G_{GS}$的特征值$\lambda \ne 0$是数$\mu^{2}$。
:::

对于一个有序矩阵，高斯-赛德尔法所需的步数只有雅可比法的一半。这一点比@thm:cit-stein-rosenberg所给出的$\rho(G_{GS}) \le \rho(G_J)$更为精确。

## 最佳参数

::: theorem thm:cit-best-omega (最佳 SOR 参数)
设$A$有序一致，设$G_J$的特征值为实数，且$\rho_J = \rho(G_J) < 1$。设
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sqrt{1 - \rho_J^{2}}} . $$ {#eq:cit-omega-opt}
对于$0 < \omega < 2$，
$$ \rho(G_\omega) = \begin{cases} \frac{1}{4} \Bigl( \omega \rho_J + \sqrt{\omega^{2} \rho_J^{2} - 4(\omega - 1)} \Bigr)^{2} , & 0 < \omega \le \omega_{\mathrm{opt}} , \\ \omega - 1 , & \omega_{\mathrm{opt}} \le \omega < 2 . \end{cases} $$
半径在$(0, \omega_{\mathrm{opt}}]$处减小，在$[\omega_{\mathrm{opt}}, 2)$处增大，其最小值为$\omega_{\mathrm{opt}} - 1$。
:::

::: proof
由@thm:cit-young的证明可知，$\lambda \ne 0$可写为$\lambda = s^{2}$，其中$s$是下列方程的根：
$$ s^{2} - \omega \mu s + (\omega - 1) = 0 $$
其中$\mu \ge 0$是$G_J$的特征值。若$\omega^{2} \mu^{2} < 4(\omega - 1)$，则两根为共轭复数，乘积为$\omega - 1$，因此$|\lambda| = |s|^{2} = \omega - 1$。否则两根为实数，较大的根为$s = \frac{1}{2} \bigl( \omega \mu + \sqrt{\omega^{2} \mu^{2} - 4(\omega - 1)} \bigr)$。它随$\mu$增大而增大，且$s^{2} \ge |\omega - 1|$，因为两根之积为$\omega - 1$。所以最大的$|\lambda|$在$\mu = \rho_J$时取得。

方程$\omega^{2} \rho_J^{2} = 4(\omega - 1)$有较小的根$\omega_{\mathrm{opt}}$。当$\omega \ge \omega_{\mathrm{opt}}$时，对每个$\mu$根都是复数或二重根，因此$\rho(G_\omega) = \omega - 1$。当$\omega \le \omega_{\mathrm{opt}}$时，谱半径为$s^{2}$，其中$\mu = \rho_J$，这就是公式。

对于单调性，设 $f(s) = s^{2} - \omega \rho_J s + \omega - 1$。则 $f(1) = \omega (1 - \rho_J) > 0$，且 $f$的顶点位于 $\omega \rho_J / 2 < 1$，因此较大的根具有 $s < 1$。对方程 $f(s) = 0$关于 $\omega$求导：
$$ s' \, (2s - \omega \rho_J) = \rho_J s - 1 < 0 . $$
对于$\omega < \omega_{\mathrm{opt}}$我们有$2s - \omega \rho_J > 0$，所以$s' < 0$。在$\omega_{\mathrm{opt}}$处重根为$s = \omega_{\mathrm{opt}} \rho_J / 2$，且$s^{2} = \omega_{\mathrm{opt}} - 1$。
:::

当$\omega \ge 2$时，Kahan 界$\rho(G_\omega) \ge |\omega - 1|$（@prop:itm-kahan-bound）表明 SOR 不收敛。@fig:cit-young-map展示了$7 \times 7$网格证明中的两种情形，其中$\rho_J = \cos(\pi/8)$，$\omega_{\mathrm{opt}} = 1.446$。

::: figure fig:cit-young-map {fig=c3-cit-young-map width=0.85}
$7 \times 7$网格5点矩阵的$G_\omega$的49个特征值在复平面上的分布，图中绘有单位圆。(a) 当$\omega = 1.2$时，位于$\omega_{\mathrm{opt}} = 1.446$下方，复特征值位于半径为$\omega - 1 = 0.2$的圆上，有13个为实数，最大的为0.778。(b) 当$\omega = 1.7$时，49个特征值全部位于半径为0.7的圆上。
:::

@thm:cit-best-omega的曲线左侧陡峭，右侧斜率为1，如@fig:cit-omega所示。猜测值$\omega$略大时的代价小于略小时的代价。对于模型问题，由$\rho_J = \cos \pi h$得$\sqrt{1 - \rho_J^{2}} = \sin \pi h$，所以
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sin \pi h} , \qquad \omega_{\mathrm{opt}} - 1 = \frac{1 - \sin \pi h}{1 + \sin \pi h} \approx 1 - 2\pi h . $$

::: figure fig:cit-omega {fig=c3-cit-omega width=0.8}
5点矩阵（参数分别为$m = 15$、31和63）的$G_\omega$相对于$\omega$的谱半径，取自@thm:cit-best-omega在$\rho_J = \cos \pi h$下的结果。曲线$m = 15$上的点是计算出的特征值。最小值出现在$\omega = 1.67$、1.82和1.91处，位于直线$\omega - 1$上。
:::

## 这个程序

一次SOR扫掠按给定顺序逐个访问未知数，并就地更新每一个未知数。

::: algorithm alg:cit-sor (一次SOR扫掠)
1. 按顺序对每个指标$i$
2. | $s \leftarrow b_i - \sum_{j \ne i} a_{ij} x_j$
3. | $x_i \leftarrow x_i + \omega (s / a_{ii} - x_i)$
:::

```go file=examples/C3/classical/classical.go region=sor
for _, i := range order {
    s, d := b[i], 0.0
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        if j := A.Col[p]; j == i {
            d = A.Val[p]
        } else {
            s -= A.Val[p] * x[j]
        }
    }
    x[i] += omega * (s/d - x[i])
}
```

取$\omega = 1$时，扫掠就是高斯-赛德尔法。在红黑顺序中，红色未知量彼此不依赖，因此可以并行更新，然后更新黑色未知量。在$31 \times 31$网格上，容差取@fig:cit-opening，红黑SOR法取$\omega_{\mathrm{opt}}$时需100步，红黑高斯-赛德尔法需1,449步；自然顺序下则分别需94步和1,414步。两种顺序都是一致排序的，且$G_J$相同（特征值相同），所以收敛速率相同。

::: check chk:cit-young
1. 若一致排序矩阵满足$\rho_J = 0.6$，则$\omega_{\mathrm{opt}}$和$\rho(G_{\omega_{\mathrm{opt}}})$分别是多少？
2. 把点按随机顺序排列的5点矩阵是否具有性质A？它是否一致排序？
3. 当$\rho_J = \cos(\pi/8)$时，$\rho(G_\omega)$对于$\omega = 1.9$是什么？
:::
