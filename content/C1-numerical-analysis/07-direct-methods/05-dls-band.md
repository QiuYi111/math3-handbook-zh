---
title: 正定方程组、带状方程组和三对角方程组
---

第三章中结点数为1000的自然三次样条，需要求解999阶方程组@eq:itp-spline-system。用稠密LU分解要花费$\frac{2}{3} \cdot 999^{3} \approx 6.6 \cdot 10^{8}$次浮点运算。但每行至多只有三个非零元素，而且都在对角线附近；消去时不必碰远处那些零元素。于是求解只需约$8 \cdot 999 \approx 8{,}000$次浮点运算。下文还将证明，此时不需要交换行。本节汇集了几类使消去法更省计算或更安全的结构：正定矩阵、带状矩阵和对角占优矩阵。

## 带状矩阵

::: definition def:dls-band (带状矩阵)
一个$n \times n$矩阵$A$如果当$i > j + p$或$j > i + q$时都有$a_{ij} = 0$，就称为**带状矩阵**，其下带宽为$p$，上带宽为$q$。满足$p = q = 1$的带状矩阵称为**三对角矩阵**。
:::

::: lean def:dls-band
:::

例：矩阵@eq:itp-spline-system是三对角矩阵。一维上的二阶差分矩阵$-u_{i - 1} + 2u_i - u_{i + 1}$是三对角矩阵；在$m \times m$个点组成的方形网格上，按行给点编号，得到的矩阵是带状矩阵，其中$p = q = m$。

反例：一个矩阵除最后一行和最后一列外全是对角阵（形如指向右下的箭头），它的带宽为$n - 1$，尽管只有$3n - 2$个非零元素。带宽取决于未知数的排序。

::: proposition prop:dls-band-lu (带状矩阵的LU分解) {lean="none: the proof is long: an induction on the steps of elimination that follows the zero entries"}
设$A$的下带宽为$p$，上带宽为$q$。

1. 如果不选主元，消去法能一直进行到底，那么$L$的下带宽为$p$，$U$的上带宽为$q$，分解至多花$n(2pq + p)$次浮点运算。
2. 进行部分主元选取时，$U$的上带宽至多为$p + q$，且$L$的每一列在对角线以下至多有$p$个非零元素。
:::

::: proof
(1) 对步数$k$归纳。假设剩余块仍保持带状。第$k$列的非零元素只出现在第$k, \dots, k + p$行，第$k$行的非零元素只出现在第$k, \dots, k + q$列。所以第$k$步至多算出$p$个乘子，每个乘子做一次除法；改变的只是满足$k < i \le k + p$和$k < j \le k + q$的元素$(i, j)$，每个只做一次乘法和一次减法。对这样的元素，$i - j \le (k + p) - (k + 1) < p$，$j - i \le (k + q) - (k + 1) < q$，所以每个被改动的元素都在带内，带外的零仍为零。因此带状形式保持，第$k$步至多花$p + 2pq$次浮点运算。

(2) 第$k$步中，候选主元位于第$k, \dots, k + p$行。第$k + p$行的非零元素最远到第$k + p + q$列，所以交换后，$U$的第$k$行中，非零元素最远到第$k + p + q$列。第$k$步的乘子是第$k + 1, \dots, k + p$行中第$k$列的元素，因此$L$的每一列至多有$p$个这样的乘子。对$k$归纳可知，每个剩余块的第$i$行中，非零元素最远只到第$i + p + q$列（@exr:dls-band-pivot）。
:::

当$p, q \ll n$时，计算量$2npq$与$n$成线性关系，存储只需$n(p + q + 1)$个数，而非$n^{2}$个。@fig:dls-band给出了$p = 2$且$q = 1$的矩阵中非零元素的分布模式。

::: figure fig:dls-band {fig=c1-dls-band width=0.95}
随机带状矩阵$10 \times 10$的非零元素分布（$p = 2$，$q = 1$）（a），不选主元时消去法所得因子$L$（b）和$U$（c），以及部分主元消去法所得因子$U$（d）。不选主元时，因子仍在带内。选主元时，当前行下方最多第$p$行的一行可能成为主元行，$U$的上带宽变为$p + q = 3$；图（c）中$U$在带外的元素用强调色标出。
:::

## 正定矩阵

对于对称正定矩阵，A1 中的 Cholesky 分解$A = LL^{\mathsf T}$（@thm:cholesky）不需要选主元，计算量为$\frac{1}{3} n^{3}$次浮点运算，是 LU 分解的一半，并且保持$A$的带状结构。Go 函数`Cholesky`逐列计算$L$，若某个主元不为正，就返回错误：

```go file=examples/C1/linsys/linsys.go region=cholesky
for j := 0; j < n; j++ {
    s := A[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * L[j][k]
    }
    if s <= 0 {
        return nil, ErrNotPositive
    }
    L[j][j] = math.Sqrt(s)
    for i := j + 1; i < n; i++ {
        t := A[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * L[j][k]
        }
        L[i][j] = t / L[j][j]
    }
}
```

不需要选主元，因为元素不会增大。将$L L^{\mathsf T} = A$的第$i$行写出，得到$\sum_{k \le i} l_{ik}^{2} = a_{ii}$，因此对每个$k$，都有$\lvert l_{ik} \rvert \le \sqrt{a_{ii}}$。舍入误差也有同样的界。

::: theorem thm:dls-cholesky-stable (Cholesky 的反向误差) {lean="none: the proof is long: an induction on the columns in the standard model of this library"}
设$A$为阶数为$n$的对称正定矩阵，且满足$(n + 1) u < 1$，假设Cholesky分解在浮点运算中顺利完成，得到计算出的因子$\hat{L}$。则$\hat{L} \hat{L}^{\mathsf T} = A + \Delta A$成立。
$$ \lvert \Delta a_{ij} \rvert \le \frac{\gamma_{n + 1}}{1 - \gamma_{n + 1}} \sqrt{a_{ii} a_{jj}} \quad \text{for all } i, j . $$
:::

::: proof
@thm:dls-wilkinson的证明可以套用到`Cholesky`的循环上，只需改一处：对角元为$\hat{l}_{jj} = \operatorname{fl}(\sqrt{s})$，开平方又多一个舍入因子。所以$\lvert \Delta A \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$。记$\ell_i$为$\hat{L}$的第$i$行。由柯西–施瓦茨不等式，$(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} = \sum_k \lvert \hat{l}_{ik} \rvert \lvert \hat{l}_{jk} \rvert \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2$。第一个结论中的对角元给出$\lVert \ell_i \rVert_2^{2} = a_{ii} + \Delta a_{ii} \le a_{ii} + \gamma_{n + 1} \lVert \ell_i \rVert_2^{2}$，所以$\lVert \ell_i \rVert_2^{2} \le a_{ii}/(1 - \gamma_{n + 1})$。因此$\lvert \Delta a_{ij} \rvert \le \gamma_{n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$。
:::

这个界不含增长因子，所以对每个正定矩阵，Cholesky 分解都是后向稳定的。当$\kappa_2(A) u$相对于$n$的某个幂足够小时，分解能进行到底 [@higham2002, 第10章]。否则，舍入可能使某个主元变负，这说明矩阵的条件数相对于该精度来说太大了。用$\hat{L}$和$\hat{L}^{\mathsf T}$求解时，后向误差也属于同类（@exr:dls-cholesky-solve）。

## 主对角线优势

::: definition def:dls-diagonally-dominant (严格对角占优)
方阵$A$称为按行**严格对角占优**的，如果对每个$i$都有$\lvert a_{ii} \rvert > \sum_{j \ne i} \lvert a_{ij} \rvert$；称为按列严格对角占优的，如果$A^{\mathsf T}$按行严格对角占优。
:::

::: lean def:dls-diagonally-dominant
:::

例：样条矩阵的对角元为$2(h_{i - 1} + h_i)$，非对角元之和为$h_{i - 1} + h_i$，所以它按行严格对角占优。二阶差分矩阵的每一行为$(-1, 2, -1)$，它不是按行严格对角占优的：中间各行取等号。但它是正定的。

::: theorem thm:dls-diagonal-dominance (对对角占优矩阵的消元法)
设$A$按行严格对角占优。那么不选主元的消去法能进行到底，每个剩余块仍按行严格对角占优，并且增长因子满足$\rho_n \le 2$。
:::

::: proof
先看第一步：后面的步骤只是对剩余块重复同样的过程。由$\lvert a_{11} \rvert > \sum_{j \ge 2} \lvert a_{1j} \rvert \ge 0$知主元不为零。对$i, j \ge 2$，新的元素为$a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$。对第$i \ge 2$行，
$$ \sum_{j \ge 2, \, j \ne i} \lvert a'_{ij} \rvert \le \sum_{j \ge 2, \, j \ne i} \lvert a_{ij} \rvert + \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2, \, j \ne i} \lvert a_{1j} \rvert , \qquad \lvert a'_{ii} \rvert \ge \lvert a_{ii} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \lvert a_{1i} \rvert . $$
相减得$\lvert a'_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a'_{ij} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a_{ij} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2} \lvert a_{1j} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ne i} \lvert a_{ij} \rvert > 0$，这里用到了$\sum_{j \ge 2} \lvert a_{1j} \rvert \le \lvert a_{11} \rvert$。所以剩余块按行严格对角占优，并且由归纳法可知每个主元都非零。

为估计增长，用同样的推导，但不去掉$j = i$这一项，得到$\sum_{j \ge 2} \lvert a'_{ij} \rvert \le \sum_{j \ge 2} \lvert a_{ij} \rvert + \lvert a_{i1} \rvert = \sum_{j} \lvert a_{ij} \rvert$。所以在消去过程中，每一行绝对值之和从不增加，任一中间矩阵第$i$行的每个元素至多为$\sum_j \lvert a_{ij} \rvert < 2 \lvert a_{ii} \rvert \le 2 \max \lvert a_{ij} \rvert$。由此得$\rho_n \le 2$。
:::

::: lean thm:dls-diagonal-dominance
:::

由@thm:dls-wilkinson和@cor:dls-normwise可知，不选主元的消去法是后向稳定的。对于按列严格对角占优的矩阵，部分主元选取根本不需要交换行（@exr:dls-dominance-columns），同样有$\rho_n \le 2$。

## 托马斯算法

对于一个三对角矩阵，其次对角线为$a_2, \dots, a_n$，主对角线为$b_1, \dots, b_n$，上对角线为$c_1, \dots, c_{n - 1}$，则@prop:dls-band-lu的因式分解为$L$，其中次对角线为$m_2, \dots, m_n$，而$U$的因式中主对角线为$u_1, \dots, u_n$，上对角线为$c_i$保持不变。消元过程简化为三个短递推关系。

::: proposition prop:dls-thomas (托马斯算法)
如果对三对角矩阵不选主元，消去法能够进行到底，那么$Ax = d$的解由下式给出
$$ u_1 = b_1 , \quad m_i = \frac{a_i}{u_{i - 1}} , \quad u_i = b_i - m_i c_{i - 1} , \quad y_1 = d_1 , \quad y_i = d_i - m_i y_{i - 1} \quad (i = 2, \dots, n) , $$
$$ x_n = \frac{y_n}{u_n} , \qquad x_i = \frac{y_i - c_i x_{i + 1}}{u_i} \quad (i = n - 1, \dots, 1) , $$
计算量为$8n - 7$次浮点运算。
:::

::: proof
$m_i$ 和 $u_i$ 的递推关系是消元步骤 $i - 1$：仅有一个乘数非零，且仅下一行的对角元发生变化。$y_i$ 的递推关系是用单位双对角矩阵 $L$ 进行前向代入，最后一行则用双对角矩阵 $U$ 进行后向代入。前向扫除每步 $i \ge 2$ 需要一次除法、两次乘法和两次减法，因此消耗 $5(n - 1)$ 次浮点运算。后向扫除消耗 $1 + 3(n - 1)$。总计为 $8(n - 1) + 1 = 8n - 7$。
:::

::: lean prop:dls-thomas
:::

用这些递推关系求解三对角方程组的方法称为**Thomas算法**。Go函数`Thomas`将$d$的一个副本依次替换为$y$，再替换为$x$：

```go file=examples/C1/linsys/linsys.go region=thomas
u[0] = b[0]
for i := 1; i < n; i++ {
    m := a[i] / u[i-1] // the multiplier l_i
    u[i] = b[i] - m*c[i-1]
    x[i] -= m * x[i-1] // forward substitution, Ly = d
}
x[n-1] /= u[n-1]
for i := n - 2; i >= 0; i-- { // back substitution, Ux = y
    x[i] = (x[i] - c[i]*x[i+1]) / u[i]
}
```

由@thm:dls-diagonal-dominance可知，这些递推关系对@prop:itp-spline-system的样条系统以及任何严格对角占优的三对角矩阵都是安全的。它们也对正定三对角矩阵安全，因为对正定矩阵进行无主元消去时具有$\rho_n \le 1$（@exr:dls-cholesky-positive）。

反例：对于$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，托马斯算法会除以$u_1 = 0$，尽管该矩阵是置换矩阵。一般的三对角方程组需要部分选主元，而这时$U$有两条上对角线。

::: pitfall pit:dls-band-inverse
带状矩阵的逆一般为满矩阵。对于行形式为$(-1, 2, -1)$的三对角矩阵，其逆中没有零元素。应存储并使用保持在带状内的因子。
:::

::: check chk:dls-band
1. 上双对角矩阵的下带宽和上带宽分别是多少？
2. 托马斯算法对$n = 1{,}000$需要多少次浮点运算？
3. $\begin{pmatrix} 3 & 1 & 1 \\ 1 & 3 & 1 \\ 2 & 0 & 3 \end{pmatrix}$是否严格按行对角占优？是否严格按列对角占优？
:::
