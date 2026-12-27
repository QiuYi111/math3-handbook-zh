---
title: 幂级数解法
---

第五章证明了具有连续系数的线性方程在整个区间上存在解，但并未给出这些解的公式。当系数是幂级数时，解也是幂级数，其系数由一个递推关系确定。

## 递推关系

以Airy方程$y'' = t y$为例（见@ex:foe-airy），尝试幂级数解$y = \sum_{k \ge 0} a_k t^k$。在收敛区间内，级数可以逐项求导，所以
$$ y'' = \sum_{k \ge 0} (k + 2)(k + 1) a_{k+2} t^k , \qquad t y = \sum_{k \ge 1} a_{k-1} t^k . $$
两个级数相等当且仅当对应系数相等：$2 a_2 = 0$，且对$k \ge 1$有$(k + 2)(k + 1) a_{k+2} = a_{k-1}$。$a_0 = y(0)$和$a_1 = y'(0)$可以自由选取，其余系数都由递推关系确定。取$a_0 = 1$，$a_1 = 0$；取$a_0 = 0$，$a_1 = 1$，得到两个解：
$$ y_1(t) = 1 + \frac{t^3}{6} + \frac{t^6}{180} + \frac{t^9}{12960} + \cdots , \qquad y_2(t) = t + \frac{t^4}{12} + \frac{t^7}{504} + \frac{t^{10}}{45360} + \cdots . $$ {#eq:frob-airy-series}
每个系数是比它早三项的那个系数除以两个接近$k$的数之积。因此$|a_{k+3}| \le |a_k| / (k + 2)^2$；级数对所有$t$收敛，且这些函数是$\mathbb{R}$上的解。它们构成基本解系，因为它们在$0$处的Wronskian行列式为$1$。

同样的计算适用于每个方程。
$$ y'' + p(t) y' + q(t) y = 0 $$ {#eq:frob-second-order}
其系数是幂级数$p(t) = \sum_{m} p_m t^m$和$q(t) = \sum_m q_m t^m$。两个幂级数的乘积是柯西乘积，因此$p y'$在$t^k$处的系数为$\sum_{j \le k} (j + 1) a_{j+1} p_{k-j}$，方程变为
$$ (k + 2)(k + 1) \, a_{k+2} = -\sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big) , \qquad k \ge 0 . $$ {#eq:frob-recurrence}
右边仅包含$a_0, \dots, a_{k+1}$，因此再次由$a_0$和$a_1$决定所有系数。问题是该级数是否收敛。

::: definition def:frob-ordinary-point (普通点)
一个点$t_0$是@eq:frob-second-order的**普通点**，如果$p$和$q$在$t_0$处解析，即它们由关于$t - t_0$的幂级数给出，且具有正的收敛半径。不是普通点的点称为奇点。
:::

::: lean def:frob-ordinary-point
:::

对于多项式系数方程$P(t) y'' + Q(t) y' + R(t) y = 0$，除以$P$。若$P(t_0) \ne 0$，则该点是普通点，因为此时$Q/P$和$R/P$在$t_0$处解析（见“解析函数”）。$P$的零点一般是奇点。勒让德方程$(1 - t^2) y'' - 2t y' + 2y = 0$（见@ex:lvar-legendre）中，点$\pm 1$是奇点，其余点都是普通点。

## 用优级数证明收敛

证明也适用于系统$\mathbf{x}' = A(t) \mathbf{x}$，其中包含如下形式的伴随系统@eq:frob-second-order：$\mathbf{x} = (y, y')$，以及
$$ A(t) = \begin{pmatrix} 0 & 1 \\ -q(t) & -p(t) \end{pmatrix} . $$
若矩阵函数$A(t) = \sum_m A_m t^m$的每个元素都是幂级数，其中矩阵为$A_m$，则它称为矩阵幂级数。级数$\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$是系统的解，当且仅当
$$ (k + 1) \, \mathbf{x}_{k+1} = \sum_{j=0}^{k} A_{k-j} \mathbf{x}_j , \qquad k \ge 0 , $$ {#eq:frob-system-recurrence}
由同样的系数比较可得。

::: theorem thm:frob-analytic (普通点处的解)
设$A(t) = \sum_{m \ge 0} A_m t^m$在$|t| < R$上收敛。对每个$\mathbf{x}_0 \in \mathbb{R}^n$，由@eq:frob-system-recurrence得到的向量$\mathbf{x}_k$给出一列$\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$，该级数在$|t| < R$上收敛；且$\mathbf{x}$是方程$\mathbf{x}' = A(t) \mathbf{x}$满足$\mathbf{x}(0) = \mathbf{x}_0$的解，定义在$(-R, R)$上。特别地，设$0$是@eq:frob-second-order的普通点，且$p$和$q$的级数在$|t| < R$上收敛。则@eq:frob-second-order的每个解在$(-R, R)$上等于自己的泰勒级数之和，其系数为@eq:frob-recurrence。
:::

::: proof
用 $0 < r < R$ 修正 $r$。级数 $\sum_m A_m r^m$ 收敛，因此其各项有界：对所有 $m$，有 $\lVert A_m \rVert \le M r^{-m}$，且存在某个 $M$。定义数列 $c_k$ 为 $c_0 = \lVert \mathbf{x}_0 \rVert$，并
$$ (k + 1) \, c_{k+1} = M \sum_{j=0}^{k} r^{-(k-j)} c_j . $$
由对$k$的归纳法，$\lVert \mathbf{x}_k \rVert \le c_k$：这一步由@eq:frob-system-recurrence和三角不等式推出。现在取$C(t) = c_0 (1 - t/r)^{-Mr}$。它的对数导数为$C'/C = M/(1 - t/r) = M \sum_{m} r^{-m} t^m$，所以$C' = M \big( \sum_m r^{-m} t^m \big) C$。比较系数可知，$C$的泰勒系数满足$c_k$的递推关系，且$c_0$相同。因此$c_k$是$c_0 (1 - t/r)^{-Mr}$的二项式级数的系数，该级数在$|t| < r$时收敛。于是由比较判别法，$\sum_k \mathbf{x}_k t^k$在$|t| < r$时绝对收敛。

在其收敛半径内，级数可以逐项求导，且$A(t) \mathbf{x}(t)$是两个绝对收敛级数的柯西积。因此@eq:frob-system-recurrence说明$\mathbf{x}' = A \mathbf{x}$在$|t| < r$上成立。由于$r < R$是任意的，该级数收敛且在$(-R, R)$上满足方程组。由@thm:exu-picard-lindelof的唯一性可知，它是具有$\mathbf{x}(0) = \mathbf{x}_0$的解。对于伴随方程组，$\mathbf{x}$的第一个项是$y$，其系数满足@eq:frob-recurrence。
:::

这些数$c_k$称为$\mathbf{x}_k$的上界。上界法把原问题换成一个系数更大、可以求出闭式解的问题。这个证明不止说明收敛性：它还用$C(|t|)$给出$\lVert \mathbf{x}(t) \rVert$的界，而该界只在$|t| = r$处发散。

::: example ex:frob-radius (半径可以比区间小)
方程 $y'' + \frac{1}{1 + t^2} \, y = 0$ 的系数在 $\mathbb{R}$ 上连续，因此所有解在 $\mathbb{R}$ 上存在，依据 @thm:lvar-global。级数 $\frac{1}{1 + t^2} = \sum_m (-1)^m t^{2m}$ 的收敛半径为 $1$，而 @thm:frob-analytic 表明仅当满足 $|t| < 1$ 时解才收敛。每个点 $t_0 \in \mathbb{R}$ 都是正规点，因此解在 $\mathbb{R}$ 上是解析的，但以 $0$ 为起点的泰勒级数未必能超出 $1$。障碍出现在复平面上实轴之外的 $1 + t^2$ 的零点 $\pm i$ 处。N5 用复变函数对此进行了解释。
:::

## 计算系数

递推式@eq:frob-recurrence就是一个程序。算一个系数$a_{k+2}$约需$k$次运算，所以$n$个系数约需$n^2$次运算。

::: algorithm alg:frob-recurrence (级数解的系数)
1. 系数$p_0, p_1, \dots$和$q_0, q_1, \dots$，值$a_0 = y(0)$和$a_1 = y'(0)$，系数的个数$n$
2. 对于$k = 0, 1, \dots, n - 3$：设$s = \sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big)$和$a_{k+2} = -s / \big( (k + 2)(k + 1) \big)$
3. 返回 $a_0, \dots, a_{n-1}$
:::

`series`包中`examples/N4/series/series.go`的函数`Recurrence`实现了该循环：

```go file=examples/N4/series/series.go region=recurrence
for k := 0; k+2 < n; k++ {
    s := 0.0
    for j := 0; j <= k; j++ {
        s += float64(j+1)*a[j+1]*coef(p, k-j) + a[j]*coef(q, k-j)
    }
    a[k+2] = -s / float64((k+2)*(k+1))
}
```

对于艾里方程$p = 0$和$q = -t$。系数取$60$，初始值$\mathrm{Ai}$取自@ex:foe-airy时，软件包的测试得到$\mathrm{Ai}(1) = 0.135292416312881$和$\mathrm{Ai}(-2) = 0.227407428201686$，所有数字都正确。@fig:frob-partial-sums把部分和与龙格-库塔法得到的解画在一起比较。

::: figure fig:frob-partial-sums {fig=n4-frob-partial-sums width=0.9}
$\mathrm{Ai}$的级数取到次数$6$、$12$和$24$的部分和（细线、点线、虚线），与龙格-库塔法得到的$\mathrm{Ai}$（实线）比较，区间为$-8 \le t \le 3$。每个部分和在$0$附近都接近$\mathrm{Ai}$，离开后误差随次数增大。次数为$6$、$12$和$24$的部分和，在约$t = -1.7$、$-2.8$和$-4.5$以内与$\mathrm{Ai}$的差都不超过$0.02$。
:::

当$|t|$较大时，级数的项先变大再变小，且在$t < 0$时正负交替；很多大项相加却得到很小的结果，会在浮点运算中丢失有效数字。因此该级数在$0$附近效果好，远离那里就要换别的方法：积分方程，或@sec:frob-hermite-airy的渐近形式。

::: check chk:frob-ordinary
1. 求$t(1 - t) y'' + (1 - 2t) y' + y = 0$的奇点。
2. 用@eq:frob-recurrence求出$y'' + t y' + y = 0$的$a_2$、$a_3$和$a_4$，并与$e^{-t^2/2}$比较。
3. @thm:frob-analytic能保证$(4 - t^2) y'' + y = 0$在$0$处的解的收敛半径有多大？
:::
