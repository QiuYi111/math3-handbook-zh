---
title: 估计条件数
---

@thm:dls-wilkinson的界，只有通过条件数$\kappa_1(A) = \lVert A \rVert_1 \lVert A^{-1} \rVert_1$，才能转化为$\hat{x}$的误差界。范数$\lVert A \rVert_1$是$\lvert A \rvert$（@sec:cond-matrix-norms）的最大列和，计算需要$n^{2}$次运算。逆矩阵的范数更难算。由因子计算$A^{-1}$约需$\frac{4}{3} n^{3}$次浮点运算，是因式分解的两倍，而只是为了得到一个只需知道数量级的数。

::: definition def:luc-condition-estimator (条件数估计)
**条件数估计器**是一种算法：已知$A$的因式分解，再花$O(n^{2})$次运算，算出一个数$\gamma$，满足$\gamma \le \lVert A^{-1} \rVert$，并且在实际中与$\lVert A^{-1} \rVert$只相差一个不大的因子。于是$\kappa(A)$的估计值为$\lVert A \rVert \gamma$。
:::

目前使用的估计量给出的是下界。一个常常精确的下界已经足够好：较大的估计值说明矩阵状况很差。

## Hager的方法

W. Hager发现1-范数适合这个任务[@hager1984]。设$B$是$n$阶矩阵，我们使用时$B = A^{-1}$，考虑函数
$$ f(x) = \lVert B x \rVert_1 \quad \text{on the ball} \quad \lVert x \rVert_1 \le 1 . $$
函数$f$是凸函数，它在球上的最大值是$\lVert B \rVert_1$。这个球是$2n$个向量$\pm e_j$的凸包，而凸函数在多面体上的最大值在顶点处取得。这里$f(\pm e_j) = \lVert B e_j \rVert_1$是第$j$列的绝对值之和。所以任务是在多面体上最大化一个凸函数。Hager沿梯度方向向上爬。设$y = B x$，令$\xi$为$y$的符号向量，当$y_i = 0$时取$\xi_i = 1$，并令$z = B^{\mathsf T} \xi$。则$\lVert \xi \rVert_\infty = 1$，所以对每个$x'$
$$ f(x') \ge \xi^{\mathsf T} B x' = z^{\mathsf T} x' , \qquad f(x) = \xi^{\mathsf T} B x = z^{\mathsf T} x . $$ {#eq:luc-hager-linear}
线性函数$z^{\mathsf T} x'$位于$f$下方，并在$x$处与它相切。它在球上的最大值是$\lVert z \rVert_\infty$，在顶点$e_j$或$-e_j$处取得。

该方法只需计算与$B$和与$B^{\mathsf T}$的乘积，它返回$\lVert B \rVert_1$的估计值$\gamma$。

::: algorithm alg:luc-hager (Hager的1-范数估计)
1. $x \leftarrow (1/n, \dots, 1/n)$
2. 重复
3. | $y \leftarrow B x$, $\gamma \leftarrow \lVert y \rVert_1$, $\xi \leftarrow \operatorname{sign}(y)$, $z \leftarrow B^{\mathsf T} \xi$
4. | 若 $\lVert z \rVert_\infty \le z^{\mathsf T} x$，停止并返回 $\gamma$
5. | $x \leftarrow e_j$，其中 $\lvert z_j \rvert = \lVert z \rVert_\infty$
:::

对于$B = A^{-1}$，乘积$B x$是用$A$的因子求解，而$B^{\mathsf T} \xi$是用转置后的因子求解，所以每一步约需$4 n^{2}$次浮点运算。程序包`lu`中的函数`Hager`至多5步后停止。

::: theorem thm:luc-hager (Hager的方法)
在精确运算中，@alg:luc-hager具有这些性质。

1. 每一个估计都满足 $\gamma \le \lVert B \rVert_1$。
2. 估计值逐步严格增加，该方法最多经过$n + 1$步后停止。
3. 若它在$x$处停止，且$B x$中没有元素为0，则$x$是$f$在球上的局部最大值。
:::

::: proof
1. 算法的每个 $x$ 都有 $\lVert x \rVert_1 = 1$，因此有 $\gamma = \lVert B x \rVert_1 \le \lVert B \rVert_1$。
2. 假设该方法不在$x$处停止，即$\lvert z_j \rvert > z^{\mathsf T} x = f(x)$成立，并移到$e_j$。对$x' = \pm e_j$应用@eq:luc-hager-linear，符号取$z_j$的符号：$f(e_j) = f(\pm e_j) \ge \lvert z_j \rvert > f(x)$。所以$f$的值严格增加。第一步之后，每个$x$都是$n$个向量$e_j$之一，而且没有向量能再次出现，因为它的值必须超过自身。所以第一步之后至多有$n$步。
3. 若$y = B x$中没有元素为0，则对$x$附近的每个$x'$，$B x'$的符号与$y$相同，于是$f(x') = \xi^{\mathsf T} B x' = z^{\mathsf T} x'$。由停止判据，对球内每个这样的$x'$，都有$z^{\mathsf T} x' \le \lVert z \rVert_\infty \lVert x' \rVert_1 \le z^{\mathsf T} x = f(x)$。
:::

局部最大值不一定是全局最大值，而且$B x$有零元素时，第3部分什么也没说。所以估计值可能偏小。N. Higham为LAPACK改进了该方法。符号向量重复时他就停止。他还对另一个向量$v$把结果与$\lVert B v \rVert_1 / \lVert v \rVert_1$作比较，该向量的元素符号交替、大小递增，这样可以防范已知的不良情况[@higham1988]。

@fig:luc-hager展示了该方法在矩阵$B = \begin{pmatrix} 1 & 2 \\ -3 & 1 \end{pmatrix}$上的运行，其中$\lVert B \rVert_1 = 4$。由$x = (\frac12, \frac12)$得到$y = (\frac32, -1)$、$\gamma = \frac52$、$\xi = (1, -1)$和$z = (4, 1)$。因为$\lVert z \rVert_\infty = 4 > z^{\mathsf T} x = \frac52$，该方法移到$e_1$。在那里又有$y = (1, -3)$、$\gamma = 4$、$\xi = (1, -1)$和$z = (4, 1)$，并且$z^{\mathsf T} e_1 = 4 = \lVert z \rVert_\infty$，所以它停止，得到精确的范数。

::: figure fig:luc-hager {fig=c3-luc-hager width=0.8}
Hager的方法作用于$B = \begin{pmatrix} 1 & 2 \\ -3 & 1 \end{pmatrix}$。1-范数的单位球是以$\pm e_1$和$\pm e_2$为顶点的正方形。灰线是等值线$f(x) = \lVert B x \rVert_1 = 1, 2, 3$。该方法从$(\frac12, \frac12)$出发，此处$f = \frac52$，然后移到顶点$e_1$（突出显示），此处$f = 4 = \lVert B \rVert_1$。顶点$\pm e_2$处$f = 3$。
:::

## 这个估计有多好？

测试`TestHager`将该方法应用于由$H_n$分解得到的希尔伯特矩阵$H_n$的逆，并与在有理算术中计算出的$\lVert H_n^{-1} \rVert_1$进行比较。对于$n \le 8$，估计值与精确范数在六位数字上一致；而对于$n = 9$、10、11和12，比值分别为0.999997、0.999897、0.9975和0.931。每次运行在两步后停止。大$n$时的误差来源于因子，因为$\kappa_1(H_{12}) \approx 4 \cdot 10^{16}$。小$n$时的精确性来自$H_n^{-1}$的棋盘式符号（@exr:luc-hager-sign）。

对于200个阶数为20、元素服从标准正态分布的随机矩阵，$\lVert A^{-1} \rVert_1$的估计在166种情况下是精确的。估计值与范数的平均比值为0.970，最小比值为0.206，且没有任何估计值超过范数。当估计值与范数之比不超过5倍时，足以判断应信任$\hat{x}$的多少位数字。

::: check chk:luc-estimate
1. 手动运行@alg:luc-hager在$B = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$上。
2. 为什么此方法采用1-范数而不用2-范数？
3. 对$\kappa_1(A) = 10^{12}$的估计说明了双精度下计算出的解在什么方面的情况？
:::
