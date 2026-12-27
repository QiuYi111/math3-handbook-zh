---
title: 基展开
---

小引擎的燃油效率随马力增加而迅速下降，大引擎则缓慢下降。一条直线无法反映这种变化，但许多曲线可以作为线性模型。

::: definition def:linm-basis-expansion (基底展开)
设 $h_1, \ldots, h_M$ 是预测变量的固定函数。**基函数展开**把响应建模为 $f(x) = \sum_{j=1}^{M} \beta_j h_j(x)$。其设计矩阵第 $i$ 行第 $j$ 列的元素为 $h_j(x_i)$，该模型是关于 $\beta$ 的线性回归模型。
:::

::: lean def:linm-basis-expansion
:::

## 多项式

最简单的基是 $1, x, x^2, \ldots, x^d$。它的设计矩阵是 C1（@def:itp-vandermonde）中的范德蒙德矩阵，有 $n$ 行、$d + 1$ 列。@fig:linm-polynomial 用 1、2、5 和 10 次多项式拟合燃油经济性与马力的关系。

::: figure fig:linm-polynomial {fig=c5-linm-polynomial width=0.85}
用 1、2、5 和 10 次多项式拟合燃油经济性与马力的关系。直线漏掉了弯折：它在两端低于汽车数据，在中间高于汽车数据。另外三条曲线在 80 到 180 马力之间彼此相差不到 1.5 英里/加仑。在两端，由于汽车较少，它们开始分开：在 46 马力处分别为 38.1、35.0 和 32.7 英里/加仑。
:::

表中给出每种设计的拟合值和条件数。原始列使用马力的原始值，从 46 到 230。映射列使用 $t = (2\,\text{hp} - 276)/184$，它把 $[46, 230]$ 映射到 $[-1, 1]$，并给出相同的拟合值。

| 次数 | RSS | $R^2$ | $\kappa_2$（原始） | $\kappa_2$（映射） |
| --- | --- | --- | --- | --- |
| 1 | 9385.9 | 0.6059 | $3.22 \cdot 10^{2}$ | 2.77 |
| 2 | 7442.0 | 0.6876 | $1.29 \cdot 10^{5}$ | 5.60 |
| 3 | 7426.4 | 0.6882 | $5.53 \cdot 10^{7}$ | 10.9 |
| 4 | 7399.5 | 0.6893 | $2.73 \cdot 10^{10}$ | 27.4 |
| 5 | 7223.4 | 0.6967 | $1.32 \cdot 10^{13}$ | 56.7 |
| 6 | 7150.3 | 0.6998 | $6.86 \cdot 10^{15}$ | 140 |
| 7 | 7086.6 | 0.7025 | $3.88 \cdot 10^{18}$ | 311 |
| 8 | 7081.9 | 0.7027 | $2.30 \cdot 10^{21}$ | 783 |
| 9 | 7066.6 | 0.7033 | $1.26 \cdot 10^{24}$ | 1660 |
| 10 | 7059.7 | 0.7036 | $7.01 \cdot 10^{26}$ | 4098 |

升到 2 次时，残差平方和减少了五分之一，之后的步骤减少得很少。超过 $1/u$ 后，计算得到的最小奇异值只是噪声，所以原始设计的条件数是用有理数精确计算 Gram 矩阵得到的（@fig:linm-condition）。

::: figure fig:linm-condition {fig=c5-linm-condition width=0.85}
多项式设计的条件数随次数 $d$ 的变化（纵轴以 10 的幂为尺度）。马力原始幂的条件数沿直线上升，从 $d = 1$ 时的 322 上升到 $d = 10$ 时的 $7.0 \cdot 10^{26}$，并在 $d = 6$ 和 $d = 7$ 之间越过 $1/u = 2^{53} \approx 9.0 \cdot 10^{15}$（虚线）。把马力映射到 $[-1, 1]$ 后，条件数上升缓慢，从 2.77 增到约 4100。
:::

::: proposition prop:linm-vandermonde (范德蒙德设计的条件数) {lean="none: Mathlib has the Vandermonde determinant, but not the singular values or the condition number kappa_2 of a rectangular matrix"}
设 $V \in \mathbb{R}^{n \times (d + 1)}$ 的元素为 $v_{ij} = x_i^{\,j}$，其中 $j = 0, \ldots, d$，共有 $n \ge d + 1$ 个不同的点 $x_i$。

1. 若 $\lvert x_i \rvert \ge m \ge 1$ 对所有 $i$ 成立，则 $\kappa_2(V) \ge m^d$。
2. 若$x_i \in [-1, 1]$对所有$i$和$d \ge 1$成立，则$\kappa_2(V) \ge 2^{d - 1}$。
:::

::: proof
矩阵$V$的秩为$d + 1$，且$\sigma_{\min} \le \lVert Vz \rVert/\lVert z \rVert \le \sigma_{\max}$对每一个$z \ne 0$成立。

1. 最后一列$V e_d$的项为$x_i^{\,d}$，因此$\sigma_{\max} \ge \lVert V e_d \rVert \ge \sqrt{n}\, m^d$。第一列是$\mathbf{1}$，所以$\sigma_{\min} \le \lVert V e_0 \rVert = \sqrt{n}$。相除。
2. 设$z$为切比雪夫多项式$T_d(t) = \sum_j z_j t^j$的系数。其最高次项系数为$z_d = 2^{d - 1}$，因此$\lVert z \rVert \ge 2^{d - 1}$，且$\lvert T_d(t) \rvert \le 1$在$[-1, 1]$上成立。向量$Vz$的分量为$T_d(x_i)$，所以$\lVert V z \rVert \le \sqrt{n}$。因此$\sigma_{\min} \le \sqrt{n}/2^{d - 1}$，且$\sigma_{\max} \ge \lVert V e_0 \rVert = \sqrt{n}$。相除。
:::

对于汽车而言，$\kappa_2 \ge 46^d$，在$d = 10$时它为$4.2 \cdot 10^{16}$。正如@thm:linm-centring所表明的，映射到$[-1, 1]$上会进行中心化和缩放，但第二部分指出，单项式仍然会像$2^{d - 1}$一样增长得更差。

多项式在整个范围内也只是一个公式，因此一辆车在一端的变化会影响另一端的曲线。只有20辆汽车的马力不超过60马力，在此范围内，@fig:linm-polynomial的曲线相差最多达5.4英里/加仑。

## 样条函数

更好的基是局部的。在每个结点处发生转折的分段线性拟合 $\xi_j$ 使用函数 $1$、$x$ 和转折点 $(x - \xi_j)_+$，其中 $(t)_+ = \max(t, 0)$。多项式片段构成样条。

::: definition def:linm-regression-spline (回归样条)
设$a < \xi_1 < \cdots < \xi_K < b$为结点，定义$\xi_0 = a$和$\xi_{K+1} = b$，并设$k \ge 1$。次数为$k$的样条函数以这些结点为基准，是在$[a, b]$上的一个函数，它在每个区间$[\xi_j, \xi_{j+1}]$上是次数不超过$k$的多项式，并且在每个结点处具有$k - 1$阶连续导数。一个**回归样条**是通过最小二乘法拟合数据得到的样条，其结点预先确定。
:::

::: lean def:linm-regression-spline
:::

当$k = 3$时，这些就是 C1 中的三次样条函数（@def:itp-spline），它们在每个数据点处放置一个结点。回归样条的结点较少。

::: proposition prop:linm-spline-dimension (样条空间的维数) {lean="none: Mathlib has no splines, the piecewise polynomials with k - 1 continuous derivatives at the knots, and no truncated power basis"}
次数为$k$、结点为$\xi_1 < \cdots < \xi_K$的样条函数在$(a, b)$中构成一个维数为$k + 1 + K$的向量空间。这些函数
$$ 1, \ x, \ \ldots, \ x^k, \ (x - \xi_1)_+^k, \ \ldots, \ (x - \xi_K)_+^k $$ {#eq:linm-truncated-power}
是基，称为截断幂基。
:::

::: proof
每一个函数@eq:linm-truncated-power都是样条函数：$(x - \xi_j)_+^k$的两段在$\xi_j$处具有阶数为$0, \ldots, k - 1$的导数$0$。

设$s$为一个样条，其在$[\xi_j, \xi_{j+1}]$上的多项式为$p_j$。多项式$q = p_j - p_{j-1}$的次数至多为$k$，且$q$及其前$k - 1$阶导数在$\xi_j$处为零。在$\xi_j$处应用泰勒公式，得$q = c_j (x - \xi_j)^k$，其中$c_j = q^{(k)}(\xi_j)/k!$。在$[\xi_j, \xi_{j+1}]$上，函数$p_0 + \sum_{l=1}^{K} c_l (x - \xi_l)_+^k$等于$p_0 + \sum_{l \le j} (p_l - p_{l-1}) = p_j$。因此$s$属于该张成空间。

若$\sum_{i=0}^{k} a_i x^i + \sum_{j=1}^{K} c_j (x - \xi_j)_+^k = 0$在$[a, b]$上成立，则在$[a, \xi_1]$上所有$a_i = 0$都成立，在$[\xi_1, \xi_2]$上也有$c_1 = 0$成立，依此类推，从一个结点到下一个结点。
:::

但截断的幂基与单项式一样，条件数极差。

## B-样条基函数

**B-样条基**张成同一个空间，其中的函数具有局部性、非负性和良好的条件数。将每个端点重复$k + 1$次，得到结点序列
$$ t_0 = \cdots = t_k = a < t_{k+1} = \xi_1 < \cdots < t_{k+K} = \xi_K < b = t_{k+K+1} = \cdots = t_{2k+K+1} . $$
零次B样条是$B_{j,0}(x) = 1$在$t_j \le x < t_{j+1}$上的指示函数，其余情况为$0$。然后对于$d = 1, \ldots, k$，
$$ B_{j,d}(x) = \frac{x - t_j}{t_{j+d} - t_j}\, B_{j,d-1}(x) + \frac{t_{j+d+1} - x}{t_{j+d+1} - t_{j+1}}\, B_{j+1,d-1}(x) , $$ {#eq:linm-cox-de-boor}
其中分母为零的项被省略。科克斯与德博尔的这一递推关系产生$K + k + 1$函数$B_{0,k}, \ldots, B_{K+k,k}$，具有这些性质[@deboor1978]：

- 每条$B_{j,k}$都是一个次数为$k$的样条，其结点为$\xi_1, \ldots, \xi_K$；
- $B_{j,k} \ge 0$，以及 $B_{j,k}$ 在 $[t_j, t_{j+k+1}]$ 之外消失，最多在结点之间有 $k + 1$ 个区间；
- $\sum_j B_{j,k}(x) = 1$ 对应 $[a, b]$ 中的每一个 $x$。

所以它们位于@prop:linm-spline-dimension的空间中，维度相同，且@exr:linm-bases-same表明它们构成一组基。@fig:linm-spline-basis展示了汽车的三次B样条函数。

::: figure fig:linm-spline-basis {fig=c5-linm-spline-basis width=0.85}
七个三次B样条函数在$[46, 230]$上，内部结点为马力的样本四分位数75、93和125。虚线标出五个不同的结点。第一个函数在左端点处为1，最后一个函数在右端点处为1。其余每个函数都在最多四个结点之间的区间内从0上升再下降至0。在任意一点，七个函数的值之和均为1。
:::

::: algorithm alg:linm-bspline (B-样条通过科克斯与德博尔的递推关系获得)
**输入：** 次数 $k$，一个结点序列 $t_0 \le \cdots \le t_N$，其中每个端点重复 $k + 1$ 次，以及一个点 $x$ 在 $[t_0, t_N]$ 中。

1. 对于每一个$j < N$，若$t_j \le x < t_{j+1}$则设$B_j = 1$，否则设$B_j = 0$。若$x = t_N$，则对正长度的最后一个区间设$B_j = 1$。
2. 对于$d = 1, \ldots, k$和$j = 0, \ldots, N - d - 1$，将$B_j$替换为@eq:linm-cox-de-boor的右边。
3. 返回 $B_0, \ldots, B_{N-k-1}$。

**输出：** $B_{j,k}(x)$的$N - k$样条函数的值。成本为$O(Nk)$。
:::

```go file=examples/C5/linmodel/linmodel.go region=bspline
for d := 1; d <= k; d++ { // B_(j,d) = w_(j,d) B_(j,d-1) + (1 - w_(j+1,d)) B_(j+1,d-1)
    for j := 0; j < nb-d; j++ {
        v := 0.0
        if t[j+d] > t[j] {
            v += (x - t[j]) / (t[j+d] - t[j]) * B[j]
        }
        if t[j+d+1] > t[j+1] {
            v += (t[j+d+1] - x) / (t[j+d+1] - t[j+1]) * B[j+1]
        }
        B[j] = v
    }
}
```

## 汽车数据的样条

将内部结点置于马力（@def:desc-sample-quantile）的样本四分位数75、93和125处，取$a = 46$和$b = 230$。七个三次B样条构成的基具有$\kappa_2 = 9.16$，而截断幂基为$1.0 \cdot 10^{9}$。在Go程序中，两种拟合结果一致到$3.5 \cdot 10^{-13}$。@fig:linm-spline-fit展示了该拟合结果。

::: figure fig:linm-spline-fit {fig=c5-linm-spline-fit width=0.85}
燃料消耗量相对于马力的三次回归样条曲线，其折点为75、93和125（虚线）。该曲线在约55马力处达到35.2英里/加仑的峰值，随后迅速下降至100马力时的21.8英里/加仑。之后缓慢下降，在接近198马力时达到12.3英里/加仑的最低点，最终在230马力时降至14.4英里/加仑。从80到165马力区间，虚线位于曲线上方；在47到80马力以及165到230马力区间，虚线位于曲线下方。
:::

该样条具有$\mathrm{RSS} = 7096.9$和$R^2 = 0.702$，而具有同样多系数的6次多项式为7150.3。P2（@thm:nlm-f-test）的F检验将此样条与直线作比较：
$$ F = \frac{(9385.9 - 7096.9)/5}{7096.9/385} = 24.8 $$
在$(5, 385)$个自由度上，远高于5%点的2.24。对于二次项，$F = 4.68$在$(4, 385)$上，对比2.40。数据表明需要一个比抛物线更复杂的模型。但198马力之后的上升趋势仅基于11辆汽车。

::: check chk:linm-basis
1. 一个有 4 个内部结点的三次回归样条有多少个系数？
2. 为什么回归样条是线性模型，尽管它的曲线不是直线？
3. 哪些三次B样条可以在点$x$处非零，且该点满足$t_5 < x < t_6$？
:::
