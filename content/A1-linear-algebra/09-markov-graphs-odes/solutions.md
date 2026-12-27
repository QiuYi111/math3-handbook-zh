---
title: 答案与解法
---

## 自我检测

::: answer chk:mk-chains
1. 第一个矩阵不是随机矩阵：它的第二列元素之和为$0.8$。第二个是随机矩阵。它的稳态满足$-0.4q_1 + 0.3q_2 = 0$，再加上$q_1 + q_2 = 1$，因此$\mathbf{q} = (3/7, 4/7)$。
2. 由@eq:mk-expansion，误差的衰减像$0.9^k$一样。由$0.9^k \le 10^{-6}$可得$k \ge \ln 10^{-6}/\ln 0.9 \approx 131$，所以约为131步，步数会随初始点稍有增减。
3. 由@thm:stochastic-eigenvalue，每个特征值都满足$|\lambda| \le 1$。
:::

::: answer chk:mk-pagerank
1. 每一列在其他两个网页所在的位置上为$\tfrac12$，对角线上为0：$M = \tfrac12(J - I)$。由对称性，$\mathbf{r} = (\tfrac13, \tfrac13, \tfrac13)$是$M$的稳态；又因为$J\mathbf{r} = \mathbf{1}$，它对每个$\alpha$都是$G$的稳态。
2. 当$\alpha = 0$时，$G = J/n$，即所有元素都为$1/n$的矩阵。它的稳态是$\mathbf{1}/n$，链从任一初始状态出发，一步就能到达。
3. 当$\alpha = 1$时，$G = M$；而$M$的各次幂都可能出现零元素，例如@ex:mk-four-pages。这时@thm:perron-positive不适用，稳态不一定唯一，链也不一定收敛。
:::

::: answer chk:lap-laplacian
1. $L = \begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix}$。向量$(1, 1, 1)$、$(1, 0, -1)$和$(1, -2, 1)$分别是特征值0、1和3的特征向量，所以特征值是0、1和3。
2. 零度是$10 - 7 = 3$，所以由@thm:laplacian-components可知，图有3个连通分量。
3. 对角线元素$\ell_{ii}$是顶点$i$的度数。每条边让它两端的度数各增加1，所以所有度数之和是边数的两倍。
:::

::: answer chk:dyn-odes
1. 这些方程是独立的：$x_1' = 2x_1$和$x_2' = -x_2$。所以$\mathbf{x}(t) = (3e^{2t}, 4e^{-t})$。
2. 两个特征值都是负实数，所以相图是稳定结点。含$e^{-5t}$的项最先消失，所以解沿着慢特征值$-2$对应的特征线趋近原点。
3. 取$\mathbf{x} = (y, y')$，得到$A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$，其特征值为$\pm i$。相图是中心：解绕着圆运行。
:::

::: answer chk:dyn-exp
1. $e^{tA} = \begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-3t} \end{bmatrix}$。对于第二个矩阵，$A^2 = 0$，所以$e^{tA} = I + tA = \begin{bmatrix} 1 & 0 \\ t & 1 \end{bmatrix}$。
2. 对于零矩阵，级数中只剩第一项，所以$e^0 = I$。由于$(tI)^k = t^kI$，级数给出$e^{tI} = e^tI$。
3. 由@thm:exp-diagonal，$e^{tA} = Se^{tD}S^{-1}$，所以$\det e^{tA} = \det e^{tD} = e^{t\lambda_1} \cdots e^{t\lambda_n} = e^{t(\lambda_1 + \dots + \lambda_n)} = e^{t\operatorname{tr} A}$。
:::

::: answer chk:dyn-stability
1. 迹为$-5$，行列式为$6 - 2 = 4$，所以特征值是$-1$和$-4$。这个系统是稳定的，因为两者都是负数。迭代不稳定，因为$|-4| > 1$。
2. 欧拉步把解乘以$1 - 4h$，而$|1 - 4h| < 1$恰好当$0 < h < 0.5$时成立。
3. 行列式为负，所以特征值是实数，且符号相反：相图是一个鞍点。特征值分别是 2 和 $-3$。
:::

## 练习题

::: solution exr:mk-steady-two
1. 特征值为 1 和 $0.8 + 0.7 - 1 = 0.5$。稳态满足 $-0.2q_1 + 0.3q_2 = 0$，所以 $\mathbf{q} = (0.6, 0.4)$。
2. 特征值为 1 和 $0.25$，且 $-0.5q_1 + 0.25q_2 = 0$得 $\mathbf{q} = (\tfrac13, \tfrac23)$。
3. 特征值为 1 和 $0.6$，稳态为 $(1, 0)$：状态 1 保留全部质量，状态 2 每一步都有 40% 的质量流向状态 1。

这三条链从每个起点出发都收敛，因为每种情况下第二个特征值的大小都小于 1，且 @eq:mk-expansion 适用。前两条是正规链。第三条不是正规链，因为它的每个幂次在第 2 行第 1 列的元素都是 0，但它仍然收敛。
:::

::: solution exr:mk-weather-days
由$\mathbf{x}_0 = (0, 0, 1)$得$\mathbf{x}_1 = P\mathbf{x}_0 = (0.3, 0.2, 0.5)$，$P$的第三列，以及$\mathbf{x}_2 = P\mathbf{x}_1 = (0.42, 0.28, 0.30)$。利用公式$\mathbf{x}_0 - \mathbf{q} = (-\tfrac12, -\tfrac13, \tfrac56)$。然后得到$\mathbf{q} + 0.4(\mathbf{x}_0 - \mathbf{q}) = (0.3, 0.2, 0.5)$和$\mathbf{q} + 0.16(\mathbf{x}_0 - \mathbf{q}) = (0.42, 0.28, 0.30)$。后天晴天的概率为$0.42$。
:::

::: solution exr:dyn-solve-two
1. 特征值为 3 和 1，对应的特征向量是 $(1, 1)$ 和 $(1, -1)$。由 $(2, 0) = (1, 1) + (1, -1)$，解为 $\mathbf{x}(t) = e^{3t}(1, 1) + e^t(1, -1) = (e^{3t} + e^t,\ e^{3t} - e^t)$。验证：$\mathbf{x}' = (3e^{3t} + e^t,\ 3e^{3t} - e^t)$，而由 $A\mathbf{x}$ 得到相同结果。
2. 迹是 $-7$，行列式是 10，所以特征值是 $-2$ 和 $-5$。矩阵 $A + 2I = \begin{bmatrix} -2 & 2 \\ 1 & -1 \end{bmatrix}$ 给出 $(1, 1)$，矩阵 $A + 5I = \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix}$ 给出 $(2, -1)$。由 $c_1(1, 1) + c_2(2, -1) = (0, 3)$ 得到 $c_1 = 2$ 和 $c_2 = -1$。因此 $\mathbf{x}(t) = 2e^{-2t}(1, 1) - e^{-5t}(2, -1) = (2e^{-2t} - 2e^{-5t},\ 2e^{-2t} + e^{-5t})$，在 $t = 0$ 时等于 $(0, 3)$。
:::

::: solution exr:lap-star
边为 $1 \to 2$、$1 \to 3$ 和 $1 \to 4$，
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix}, \qquad L = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{bmatrix} . $$
$B$ 的第 1 列与自身的内积为 3，与第 2 列的内积为 $-1$。第 2 列与自身的内积为 1，与第 3 列的内积为 0。其余各对同理，所以 $B^{\mathsf T}B = L$。图是连通的，所以 $N(L)$ 是 $\mathbf{1}$ 张成的直线。接着，$L(0, 1, -1, 0) = (0, 1, -1, 0)$ 和 $L(3, -1, -1, -1) = (12, -4, -4, -4)$，所以它们是特征值 1 和 4 的特征向量。向量 $(0, 1, 0, -1)$ 是特征值 1 的另一个特征向量。特征值为 0、1、1 和 4，它们的和为 $\operatorname{tr} L = 6$。
:::

::: solution exr:dyn-exp-compute
1. 由 @ex:dyn-exp-examples 得 $\begin{bmatrix} e^{2t} & 0 \\ 0 & e^{-t} \end{bmatrix}$。
2. 矩阵的平方为 0，所以 $e^{tA} = I + tA = \begin{bmatrix} 1 & 2t \\ 0 & 1 \end{bmatrix}$。
3. 矩阵是 $3J$，所以 $e^{tA} = e^{(3t)J} = \begin{bmatrix} \cos 3t & -\sin 3t \\ \sin 3t & \cos 3t \end{bmatrix}$，即转角为 $3t$ 的旋转。
4. 矩阵是 $3I + N$ 与 $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ 之和，所以由 @ex:dyn-exp-examples 得 $e^{tA} = e^{3t}\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$。
:::

::: solution exr:mk-population
$P$的$j$列列出了公司$j$客户的去向：
$$ P = \begin{bmatrix} 0.8 & 0.1 & 0.1 \\ 0.1 & 0.8 & 0.4 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
$(P - I)\mathbf{q} = \mathbf{0}$ 的前两行分别为 $-0.2q_1 + 0.1q_2 + 0.1q_3 = 0$ 和 $0.1q_1 - 0.2q_2 + 0.4q_3 = 0$。第一行给出 $q_2 + q_3 = 2q_1$。将 $q_2 = 2q_1 - q_3$ 代入第二行：$-3q_1 + 6q_3 = 0$，所以 $q_3 = q_1/2$ 和 $q_2 = 3q_1/2$。再加上总和为 1，得 $\mathbf{q} = (\tfrac13, \tfrac12, \tfrac16)$。$P$ 的所有元素都是正数，所以由 @thm:perron-positive，无论今天的份额如何，份额都会趋向 $\mathbf{q}$。其他特征值为 $0.7$ 和 $0.4$，所以误差每年约缩小 30%。
:::

::: solution exr:lap-path-cycle
1. $L = \begin{bmatrix} 1 & -1 & 0 & 0 \\ -1 & 2 & -1 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 1 \end{bmatrix}$ 和 $L(1, -1, -1, 1) = (2, -2, -2, 2)$。特征值为 0（对应 $\mathbf{1}$）、2 和 $2 - \sqrt2$，它们相加得 $\operatorname{tr} L = 6$，所以第四个特征值是 $2 + \sqrt2$。
2. 这里 $L = 2I - A$，其中 $A$是循环图的邻接矩阵。向量 $(1, 1, 1, 1)$、$(1, 0, -1, 0)$、$(0, 1, 0, -1)$和$(1, -1, 1, -1)$是 $L$对应于特征值 0、2、2 和 4 的特征向量。它们互相正交，因此构成一组基。
3. 循环图的 $\lambda_2 = 2$，路径图的 $\lambda_2 = 2 - \sqrt2 \approx 0.59$。循环图连通得更好：必须移除两条边才能把它切断，而路径图移除一条边就断了。
:::

::: solution exr:dyn-classify
1. $\operatorname{tr} A = 1$和$\det A = -6 < 0$：一个鞍点，特征值为3和$-2$。不稳定。
2. $\operatorname{tr} A = -2$ 和 $\det A = 10 > (\operatorname{tr} A)^2/4 = 1$：一个螺旋点，特征值为 $-1 \pm 3i$。稳定。
3. $\operatorname{tr} A = 4$ 和 $\det A = 3 < 4$：一个结点，特征值为 3 和 1。不稳定：除 $\mathbf{0}$ 外，所有解都会增大。
4. $\operatorname{tr} A = 0$ 和 $\det A = 2$：一个中心，特征值为 $\pm i\sqrt2$。不稳定：解沿闭合曲线运行，不趋向 $\mathbf{0}$。
5. $\operatorname{tr} A = -4$ 和 $\det A = 4 = (\operatorname{tr} A)^2/4$，所以 $A$ 在抛物线上，有重特征值 $-2$。矩阵 $N = A + 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ 的秩为 1，所以 $A$ 不可对角化。但 $N^2 = 0$，且与 @ex:dyn-exp-examples 中一样，$e^{tA} = e^{-2t}(I + tN)$。每个元素都是 $e^{-2t}$ 乘以关于 $t$ 的次数不超过 1 的多项式，所以趋于 0，系统稳定。这与 @cor:dyn-trace-det 一致。
:::

::: solution exr:mk-pagerank-three
1. $M = \begin{bmatrix} 0 & \tfrac12 & 1 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \end{bmatrix}$。方程 $M\mathbf{r} = \mathbf{r}$ 给出 $r_2 = r_1$ 和 $r_3 = r_2/2$，所以 $\mathbf{r} = (0.4, 0.4, 0.2)$。
2. 这些方程是 $r_1 = \tfrac14 r_2 + \tfrac12 r_3 + \tfrac16$、$r_2 = \tfrac12 r_1 + \tfrac16$ 和 $r_3 = \tfrac14 r_2 + \tfrac16$。将第二个方程代入第三个方程，再将两者代入第一个方程：$r_1 = \tfrac{5}{13}$。然后得到 $r_2 = \tfrac{14}{39}$ 和 $r_3 = \tfrac{10}{39}$。检验：和为 $\tfrac{15 + 14 + 10}{39} = 1$。
3. 第 3 页提升，从 $0.2$ 增加到约 $0.256$。每次跳跃使每个排名向平均值 $\tfrac13$ 靠拢，所以排名最低的页面提升最多。
:::

::: solution exr:dyn-second-order
令 $\mathbf{x} = (y, y')$，方程变为 $\mathbf{x}' = A\mathbf{x}$，其中 $A = \begin{bmatrix} 0 & 1 \\ 2 & 1 \end{bmatrix}$。接着 $\operatorname{tr} A = 1$ 和 $\det A = -2$，所以特征值为 2 和 $-1$，特征向量为 $(1, 2)$ 和 $(1, -1)$。所以 $y = c_1e^{2t} + c_2e^{-t}$。条件 $c_1 + c_2 = 1$ 和 $2c_1 - c_2 = 0$ 给出 $c_1 = \tfrac13$ 和 $c_2 = \tfrac23$，所以 $y = (e^{2t} + 2e^{-t})/3$。行列式为负，所以相图是鞍点。
:::

::: solution exr:dyn-euler-step
1. 特征值$-1$和$-100$为负数，因此系统是稳定的。
2. 欧拉矩阵 $I + hA$ 的特征值为 $1 - h$ 和 $1 - 100h$。当且仅当 $0 < h < 0.02$ 时，这两个特征值的模都小于 1。
3. 对于 $h = 0.03$，因子是 $0.97$ 和 $-2$，所以 $\mathbf{x}_k = (0.97^k, (-2)^k)$。10 步后，第二个分量为 1024。精确样本为 $(e^{-0.03k}, e^{-3k})$，10 步后第二个分量为 $e^{-30} \approx 10^{-13}$。解中的快速部分在很短时间后就再无影响，却迫使步长变小。这是一个刚性系统。
:::

::: solution exr:mk-stochastic-proof
$P^{\mathsf T}\mathbf{1}$ 的第 $j$ 个元素是 $P$ 的第 $j$ 列之和，等于 1。现在设 $P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$，其中 $\mathbf{w} \ne \mathbf{0}$，选取 $i$ 使 $|w_i|$ 最大，所以 $|w_i| > 0$。第 $i$ 个元素为 $\lambda w_i = \sum_j p_{ji}w_j$。那么
$$ |\lambda|\,|w_i| \le \sum_j p_{ji}|w_j| \le |w_i|\sum_j p_{ji} = |w_i| , $$
因为元素 $p_{ji}$ 都不小于 0，且 $P$ 的第 $i$ 列之和为 1。除以 $|w_i|$ 得 $|\lambda| \le 1$。该论证对复数 $\lambda$ 和 $\mathbf{w}$ 也成立，其中 $|\cdot|$ 表示复数的模。最后 $\det(P^{\mathsf T} - \lambda I) = \det((P - \lambda I)^{\mathsf T}) = \det(P - \lambda I)$，所以 $P$ 和 $P^{\mathsf T}$ 有相同的特征多项式和相同的特征值。
:::

::: solution exr:lap-cycle-fourier
1. 顶点 $j$ 的邻点是 $j - 1$ 和 $j + 1$，所以 $(L\mathbf{c}_k)_j = 2\cos j\theta - \cos(j - 1)\theta - \cos(j + 1)\theta$。用求和公式 $\cos(a - b) + \cos(a + b) = 2\cos a\cos b$ 把它变为 $(2 - 2\cos\theta)\cos j\theta$。对 $\mathbf{s}_k$ 和 $\sin(a - b) + \sin(a + b) = 2\sin a\cos b$ 同理。下标对 $n$ 取模没有问题，因为 $n\theta = 2\pi k$，所以第 $j = n$ 个元素等于第 $j = 0$ 个元素。
2. $k$ 和 $n - k$ 给出相同的特征值和相同的特征向量（至多相差一个符号）。对于 $n = 5$，特征值为 0，然后是两次 $2 - 2\cos 72^\circ \approx 1.382$ 和两次 $2 - 2\cos 144^\circ \approx 3.618$。对于 $n = 6$，特征值为 0、两次 1、两次 3 和一次 4。两种情况下它们之和都是 $\operatorname{tr} L = 2n$，所以列表完整。$n = 6$ 的特征值 4 对应的特征向量是 $(1, -1, 1, -1, 1, -1)$，且 $\mathbf{s}_3 = \mathbf{0}$。
3. 当 $n$ 增大时，$2\pi/n \to 0$ 和 $\cos(2\pi/n) \to 1$，所以 $\lambda_2 \to 0$。长循环图连通得弱：移除两条边就把它切成两条长路径，而 $\lambda_2$ 衡量这种切割有多容易。
:::

::: solution exr:dyn-exp-sum
1. $A^2 = B^2 = 0$，所以$e^A = I + A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和$e^B = I + B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$。它们的乘积是$e^Ae^B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$。
2. $A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ 交换两个元素，所以 $(A + B)^2 = I$。在级数中，偶次幂给出 $I(1 + \tfrac1{2!} + \tfrac1{4!} + \dots) = (\cosh 1)I$，奇次幂给出 $(\sinh 1)(A + B)$。所以 $e^{A+B} = \begin{bmatrix} \cosh 1 & \sinh 1 \\ \sinh 1 & \cosh 1 \end{bmatrix} \approx \begin{bmatrix} 1.543 & 1.175 \\ 1.175 & 1.543 \end{bmatrix}$。
3. 元素 $(1, 1)$ 是 $2$ 和 $1.543$，所以 $e^{A+B} \ne e^Ae^B$。现在设 $AB = BA$。则 $B$ 与 $A$ 的每个幂、与 $e^{tA}$ 的级数的每个部分和都可交换，所以也与 $e^{tA}$ 可交换。设 $X(t) = e^{tA}e^{tB}$。由乘积法则和 @thm:linear-ode，
$$ X'(t) = Ae^{tA}e^{tB} + e^{tA}Be^{tB} = (A + B)X(t), $$
并且$X(0) = I$。因此，$X$的第$j$列是$\mathbf{x}' = (A + B)\mathbf{x}$满足$\mathbf{x}(0) = \mathbf{e}_j$的解。$e^{t(A+B)}$的第$j$列也是同一个问题的解，由@thm:linear-ode中的唯一性可知，两者相等。
:::

::: solution exr:mk-mixing
1. 程序处理城市链62步后停止，处理天气链27步后停止。
2. 对于城市链$\mathbf{x}_k - \mathbf{x}_{k+1} = 0.7^k(I - P)(\mathbf{x}_0 - \mathbf{q})$，大小为$0.2 \cdot 0.7^k$。循环在第$k + 1$步停止，当$0.2 \cdot 0.7^k \le 10^{-10}$时，因此$k \ge 60.04$，并返回62。对于天气链，大小为$0.4^k$和$k \ge 25.1$，所以返回27。较小的$|\lambda_2|$对应更快的链。
3. 这里$P^2 = \begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$的元素都为正数，因此链是正规的。特征值为1和$-0.5$。差值的量级为$0.5^k$，所以计数为35。因为$\lambda_2$为负数，状态会从$\mathbf{q} = (\tfrac23, \tfrac13)$的一侧跳到另一侧。
:::

::: hint exr:lap-matrix-tree
1. 三角形有3棵生成树，且$\det\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} = 3$。四边形有4棵，每去掉一条边对应一棵，约化拉普拉斯矩阵的行列式为4。带对角线的正方形有8棵：10组3条边中，仅有两个三角形失效。
2. 如果$n - 1$条$S$的边不构成生成树，则会留下一个不包含顶点$i$的连通分量；该连通分量中各顶点对应的$B_S$列之和为$\mathbf{0}$。如果这些边确实构成一棵树，则叶子顶点$v \ne i$在其列中只有一个非零项$\pm 1$；沿该叶子展开并移除该叶子。
3. 对于大小为$n - 1$的完全图$L_0 = nI - J$，其特征值为$n$（出现$n - 2$次）和1（出现一次）。
:::

::: hint exr:mk-random-surfer
1. 使用随机数生成器，例如`math/rand/v2`。份额的误差在$N$步内按$1/\sqrt{N}$的速度衰减，因此$10^6$步可得到约三位正确数字，远不如幂方法。
2. 当$\alpha = 0.99$时，冲浪者在第5到第8页这一组页面中要停留很久才会跳走。短程访问的路径取决于起点，需要多得多的步骤。
3. 统计访问页面$i$的次数，再除以步数。经过$N$步后的期望占比，是$\mathbf{x}_0, G\mathbf{x}_0, \dots, G^{N-1}\mathbf{x}_0$中第$i$个状态的平均值，这些状态趋于$\mathbf{r}$。单条长路径的占比也趋于$r_i$，这就是马尔可夫链的大数定律，它属于概率论。
:::
