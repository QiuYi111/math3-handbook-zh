---
title: 游戏、运输与复杂性
---

本节把对偶定理应用于两个经典问题：矩阵博弈和运输问题。然后讨论单纯形法需要多少次主元变换，并给出一个 Dantzig 规则会访问每个顶点的例子。

## 矩阵博弈

::: definition def:lpsx-matrix-game (矩阵博弈)
一个$m \times n$矩阵$P$定义了一个**矩阵博弈**。行玩家选一行$i$，列玩家选一列$j$，同时进行，列玩家向行玩家支付$P_{ij}$。行玩家的**混合策略**是向量$y \in \Delta_m$，即各行的概率；列玩家的混合策略是$x \in \Delta_n$。双方独立地采用混合策略时，期望支付为$\langle y, Px \rangle$。
:::

::: lean def:lpsx-matrix-game
:::

这里$\Delta_m = \{ y \in \mathbb{R}^m : y \ge 0 , \ \sum_i y_i = 1 \}$是概率向量的单纯形，如第4章所述。对固定的$y$，函数$x \mapsto \langle y, Px \rangle = \langle P^{\mathsf T} y, x \rangle$在$\Delta_n$上是线性的，所以最小值在某个顶点处取到：$\min_{x \in \Delta_n} \langle y, Px \rangle = \min_j (P^{\mathsf T} y)_j$。当面对已知的$y$时，列玩家的最优应对是纯策略。同样，$\max_{y \in \Delta_m} \langle y, Px \rangle = \max_i (Px)_i$。

::: theorem thm:lpsx-minimax (最优化定理)
对每个实$m \times n$矩阵$P$，存在$y^* \in \Delta_m$、$x^* \in \Delta_n$和数$v$，使得
$$ \min_j \, (P^{\mathsf T} y^*)_j = v = \max_i \, (P x^*)_i . $$ {#eq:lpsx-minimax}
因此 $\max_{y \in \Delta_m} \min_{x \in \Delta_n} \langle y, Px \rangle = v = \min_{x \in \Delta_n} \max_{y \in \Delta_m} \langle y, Px \rangle$。
:::

::: proof
列玩家希望在某个$x \in \Delta_n$下，使$Px \le s \mathbf 1$中的最大值$s$尽可能小；行玩家希望在某个$y \in \Delta_m$下，使$P^{\mathsf T} y \ge t \mathbf 1$中的最小值$t$尽可能大：
$$ \begin{aligned} & \text{minimize } s \quad \text{subject to} \quad s \mathbf 1 - Px \ge 0 , \quad \textstyle\sum_j x_j = 1 , \quad x \ge 0 , \quad s \text{ free} ; \\ & \text{maximize } t \quad \text{subject to} \quad t \mathbf 1 - P^{\mathsf T} y \le 0 , \quad \textstyle\sum_i y_i = 1 , \quad y \ge 0 , \quad t \text{ free} . \end{aligned} $$
由@sec:lpsx-duality的表格可知，第二个问题是第一个问题的对偶。第一个问题的$m$个约束$\ge$得到对偶变量$y_i \ge 0$，其方程得到自由变量$t$。$x_j \ge 0$的列给出约束$t - (P^{\mathsf T} y)_j \le 0$，自由变量$s$给出方程$\sum_i y_i = 1$。两个问题都可行：任取满足$s = \max_i (Px)_i$的$x \in \Delta_n$，再任取满足$t = \min_j (P^{\mathsf T} y)_j$的$y \in \Delta_m$。所以第一个问题的值有限，且以任意可行$t$的值为下界。由@thm:lpsx-duality可知，两个问题都有最优解$(x^*, s^*)$和$(y^*, t^*)$，满足$s^* = t^* =: v$；且在最优处$s^* = \max_i (Px^*)_i$和$t^* = \min_j (P^{\mathsf T} y^*)_j$。这就是@eq:lpsx-minimax。然后
$$ \max_y \min_x \langle y, Px \rangle \ge \min_j (P^{\mathsf T} y^*)_j = v = \max_i (P x^*)_i \ge \min_x \max_y \langle y, Px \rangle , $$
而@prop:ldual-minimax-inequality给出另一个不等式。
:::

::: lean thm:lpsx-minimax
:::

**极小极大定理**就是@thm:ldual-von-neumann，现在已经用线性规划证明。配对$(y^*, x^*)$是$\langle y, Px \rangle$的鞍点，如@def:ldual-saddle-point所定义。$v$就是博弈的值。行玩家采用策略$y^*$，可以保证得到$v$；列玩家采用策略$x^*$，可以把支付控制在$v$。

用单纯形法求解一个博弈：先给所有支付加上常数$k$，使$P + k$的元素都$\ge 1$。这会使值增加$k$，变为$\ge 1$。然后代入$u = x / s$：列玩家的问题变成“在$(P + k) u \le \mathbf 1$、$u \ge 0$的约束下最大化$\sum_j u_j$”，以$u = 0$处的松弛基作为可行起点。在最优处$\sum_j u_j = 1 / s^*$，且$x^* = s^* u$，$P$的值为$s^* - k$。行玩家的策略由乘子得到。

::: algorithm alg:lpsx-game (解矩阵游戏) {lean="none: the routine runs the simplex method, which has no Lean version in Mathlib"}
输入：一个$m \times n$的整数矩阵$P$。
1. 选择$k$，使$P_{ij} + k \ge 1$对所有$i, j$都成立
2. 用@alg:lpsx-tableau（Bland 规则）从基$w$出发，求解“最小化$-\sum_j u_j$，满足$(P + k) u + w = \mathbf 1$、$u, w \ge 0$”。
3. 令最优处的$\sigma = \sum_j u_j$，令$\pi$为最后一个基的乘子
4. 返回值$1 / \sigma - k$、列玩家的策略$x = u / \sigma$和行玩家的策略$y = -\pi / \sigma$。
:::

程序：

```go file=examples/C4/simplex/simplex.go region=game
k := int64(1)
for _, row := range P {
    for _, p := range row {
        if 1-p > k {
            k = 1 - p // now every payoff p + k is at least 1
        }
    }
}
A := make([][]*big.Rat, m) // [P + k | I]
b := make([]*big.Rat, m)
for i := range A {
    A[i] = make([]*big.Rat, n+m)
    for j := 0; j < n; j++ {
        A[i][j] = big.NewRat(P[i][j]+k, 1)
    }
    for l := 0; l < m; l++ {
        A[i][n+l] = new(big.Rat)
    }
    A[i][n+i].SetInt64(1)
    b[i] = big.NewRat(1, 1)
}
c := make([]*big.Rat, n+m) // minimize −Σu
basis := make([]int, m)
for j := range c {
    c[j] = new(big.Rat)
    if j < n {
        c[j].SetInt64(-1)
    }
}
for i := range basis {
    basis[i] = n + i
}
t, _ := NewTableau(A, b, c, basis)
t.Solve(Bland, 1<<20)
total := new(big.Rat).Neg(t.Value()) // Σu, which is positive
```

第 3 步的乘子$\pi$满足$\le 0$，因为松弛列的检验数为$-\pi_i \ge 0$，而第 2 步问题的对偶表明$\sum_i (-\pi_i) = \sigma$。所以$y = -\pi / \sigma$在$\Delta_m$中。

取一个两行的博弈，两行分别为$(3, -1, 2)$和$(-2, 2, 0)$。如果行玩家以概率$q$选择第一行，三列分别支付$5q - 2$、$2 - 3q$和$2q$。列玩家取三者中最小的，行玩家使这个下包络最大。它的最高点在$q = \frac12$，那里$5q - 2 = 2 - 3q = \frac12$。所以值为$\frac12$，且$y^* = (\frac12, \frac12)$。列玩家以$x^* = (\frac38, \frac58, 0)$混合前两列，得到$Px^* = (\frac12, \frac12)$。第三列对$y^*$支付$1$，比博弈值大，所以由互补松弛性得$x^*_3 = 0$。@fig:lpsx-game展示了这个下包络。

::: figure fig:lpsx-game {fig=c4-lpsx-game width=0.75}
两行为$(3, -1, 2)$和$(-2, 2, 0)$的博弈。三条线是当行玩家以概率$q$选择第一行时，三列的支付$5q - 2$、$2 - 3q$和$2q$。粗的强调曲线是它们的下包络。它的最高点在$q = \frac12$，值为$\frac12$，那里前两列的线相交。第三列的线从它上方经过。
:::

在石头、剪刀、布中，每位玩家出示石头、剪刀或布。布赢石头，剪刀赢布，石头赢剪刀，输的一方支付$1$。顺序为石头、剪刀、布，
$$ P = \begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ -1 & 1 & 0 \end{pmatrix} . $$
矩阵是反对称的，$P^{\mathsf T} = -P$，所以对每个$y$有$\langle y, Py \rangle = 0$。如果行玩家采用$y^*$，列玩家可以用$x = y^*$回应，支付$0$，所以$v \le 0$。同理$v \ge 0$。因此值为$0$；每个矩阵反对称的博弈都是如此。策略$(\frac13, \frac13, \frac13)$对双方都最优，因为$P \mathbf 1 = 0$和$P^{\mathsf T} \mathbf 1 = 0$：对任何回应，它都把支付控制在$0$。测试`TestGames`检查这两个博弈。

## 运输

::: proposition prop:lpsx-transport-dual (运输问题的对偶问题) {lean="none: the optimality test needs the duality theorem, which Mathlib does not have"}
由@eq:lpsx-transport给出的运输问题的对偶是
$$ \text{maximize } \ \sum_j d_j v_j - \sum_i s_i w_i \quad \text{subject to} \quad v_j - w_i \le c_{ij} \ \text{for all } i, j . $$ {#eq:lpsx-transport-dual}
可行方案$x$和可行价格$(v, w)$最优，当且仅当$x_{ij} > 0$只在$v_j - w_i = c_{ij}$的路线上成立。
:::

::: proof
变量$x_{ij}$出现在工厂$i$的供应方程和市场$j$的需求方程中，系数都是$1$。给供应方程赋予对偶变量$-w_i$，给需求方程赋予变量$v_j$。@def:lpsx-dual给出目标函数$\sum_j d_j v_j - \sum_i s_i w_i$和$x_{ij}$这一列的约束$-w_i + v_j \le c_{ij}$。第二句是@prop:lpsx-complementary-slackness。
:::

对偶问题也可以理解为市场。交易者在工厂$i$以价格$w_i$买入货物，在市场$j$以价格$v_j$卖出。约束条件说明，交易者在任何路线上的利润都不超过运费，所以公司没有必要自己运输。交易者最大化收入；由对偶定理，最大收入等于最低运输成本。由于方程组有一行是多余的，价格只在相差一个公共常数的意义下确定，所以可以设$w_1 = 0$。

对于@sec:lpsx-programs中的例子，两阶段法求得方案$x_{11} = 20$、$x_{13} = 10$、$x_{22} = 25$和$x_{23} = 15$，成本为$4 \cdot 20 + 9 \cdot 10 + 3 \cdot 25 + 7 \cdot 15 = 350$。第一阶段删去多余的一行。价格
$$ w = (0, 2) , \qquad v = (4, 5, 9) $$
在四条已使用的路线上满足$v_j - w_i = c_{ij}$，在另外两条路线上满足$v_2 - w_1 = 5 \le 6$和$v_1 - w_2 = 2 \le 5$。对偶值为$20 \cdot 4 + 25 \cdot 5 + 25 \cdot 9 - 40 \cdot 2 = 350$。测试`TestTransport`检查这个方案。

运输问题有一个有用的性质：如果供应量和需求量都是整数，那么每个基本可行解都是整数向量。原因是其矩阵的每个方子矩阵的行列式都是$0$或$\pm 1$。网络最大流问题也有同样的性质。它的对偶是最小割问题，再加上整数最优解，对偶定理就给出了 L. Ford 和 D. Fulkerson [@ford1956] 的最大流最小割定理：从源到汇的最大流，等于把源和汇分离开所需删去的一组边的最小容量。C7 证明了这个定理和它的算法。

## 有几个主元？

@thm:lpsx-bland用基的个数$\binom{n}{m}$来给基变换次数定上界，而这个数按指数增长。V. Klee 和 G. Minty 证明，丹齐格规则可以接近这个上界 [@klee1972]。按 V. Chvátal 的写法 [@chvatal1983，第 4 章]，他们的问题如下
$$ \text{maximize } \sum_{j=1}^n 10^{n-j} x_j \quad \text{subject to} \quad 2 \sum_{j < i} 10^{i-j} x_j + x_i \le 100^{i-1} \ (i = 1, \dots, n) , \quad x \ge 0 . $$ {#eq:lpsx-klee-minty}
每个约束$i$给出$x_i \le 100^{i-1}$。所以在满足$x_i = 0$的点，约束$i$的左边至多为$2 \sum_{j < i} 10^{i-j} \, 100^{j-1} < \frac29 \, 100^{i-1}$，而约束$i$和约束$x_i \ge 0$从不同时取等号。一个顶点有$n$个取等号的约束，所以每对中恰有一个成立。反过来，每对中选一个约束，共$2^n$种选法，每种都给出一个顶点，可以用前代法求出。可行集是一个被挤压的立方体，称为 **Klee-Minty 立方体**。它的最优解是$x = (0, \dots, 0, 100^{n-1})$，值为$100^{n-1}$。

::: proposition prop:lpsx-klee-minty (Klee-Minty 立方体) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
在@eq:lpsx-klee-minty上，用丹齐格规则的单纯形法从顶点$x = 0$出发，需要$2^n - 1$次基变换，并经过全部$2^n$个顶点。
:::

::: proof
我们简述 [@chvatal1983，第 4 章] 中的归纳法。约束$1, \dots, n - 1$中不含$x_n$。当$x_n = 0$时，方法先在规模为$n - 1$的问题上运行，经过$2^{n-1} - 1$次基变换到达面$x_n = 0$的最优顶点。然后$x_n$进基。在约束$n$取等号的那个面上，前$n - 1$个变量的费用符号相反，接下来的$2^{n-1} - 1$次基变换按规模为$n - 1$的路径反向走。一共$2 (2^{n-1} - 1) + 1 = 2^n - 1$次基变换。费用系数$10^{n-j}$的选取使丹齐格规则恰好做出这些选择，所引章节对此有验证。测试`TestKleeMinty`对$n = 3, \dots, 10$检查这个计数。
:::

当$n = 3$时，路径上的值依次为$0$、$100$、$900$、$1000$、$9000$、$9100$、$9900$和$10000$。Bland 规则在这类问题上需要的基变换更少：当$n = 3, \dots, 10$时，分别为$5, 9, 15, 25, 41, 67, 109$和$177$。这些数满足$a_n = a_{n-1} + a_{n-2} + 1$，所以它们也像黄金比值的幂那样指数增长。@fig:lpsx-klee-minty展示了路径和这些计数。其他被挤压的立方体能击败其他规则；而目前尚不知道有任何基变换规则，它在每个问题上的基变换次数都能被$m$和$n$的多项式所界住。

::: figure fig:lpsx-klee-minty {fig=c4-lpsx-klee-minty width=0.95}
(a) $n = 3$ 时的 Klee-Minty 立方体，为了作图而被挤压。丹齐格规则从原点出发，沿着$7$条边前进，经过全部$8$个顶点后在顶部的顶点停下。(b) $n = 3, \dots, 10$ 时的基变换次数，用对数刻度表示。丹齐格规则（强调色）需要$2^n - 1$次基变换，从$7$到$1023$。Bland 规则（黑色）需要$5$到$177$次。
:::

实际上，单纯形法很快。在随机问题上，它只需要少数几次基变换，如@fig:lpsx-pivots所示；在工业问题上，次数是$m$的一个小倍数。测试`TestRandomPivots`用 Bland 规则求解 20 个大小为$20 \times 40$的随机问题，最多的次数为$26$，而基的个数约为$\binom{40}{20} \approx 1.4 \cdot 10^{11}$。

::: figure fig:lpsx-pivots {fig=c4-lpsx-pivots width=0.75}
随机问题的单纯形法平均主元数，规模为$m$行$2m$列，其中$m = 5, 10, \dots, 40$，每个$m$十道题。Dantzig规则（加粗）保持在$10$以下，Bland规则（黑色）上升到约$23$。两者增长缓慢，大致与$m$成正比，而$m = 40$处的基约有$10^{23}$个。
:::

三个结果解释了理论上界与实际应用之间的差距。1979年，L. Khachiyan证明椭球法可在数据位数的多项式时间内求解线性规划问题[@khachiyan1979]。这是第一个多项式时间算法，但实际运行很慢。1984年，N. Karmarkar提出了一种多项式时间的内点法，实际运行也很快[@karmarkar1984]。内点法在$P$内部移动，不沿着它的边移动。第九章将讲解这些方法。2004年，D. Spielman和S.-H. Teng证明：如果对任何问题的数据加微小随机扰动，那么单纯形法某个版本的迭代次数期望被一个多项式所界[@spielman2004]。这种平滑分析有助于解释：为什么像Klee-Minty立方体这样的坏情形在实践中很少出现。

::: check chk:lpsx-applications
解矩阵游戏$P = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix}$：求游戏值及双方的最优策略。
:::
