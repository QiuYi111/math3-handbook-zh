---
title: Hessenberg 化简
---

对一个一般的 $n \times n$ 矩阵，一个 QR 步需要一次 QR 分解和一次乘积，计算量是 $n^{3}$ 次浮点运算。若做 $n$ 步或更多，整个算法的计算量就是 $n^{4}$ 量级。解决办法是先把矩阵化为一种形式，这种形式在 QR 步中保持不变，并使每一步的计算量很小。

## 赫森伯格形式

A2 用 $h_{ij} = 0$（$i > j + 1$）（@def:nla-hessenberg）定义了上 Hessenberg 矩阵，并证明了每个实方阵都正交相似于一个这样的矩阵（@thm:nla-hessenberg）。Hessenberg 矩阵是三角矩阵再多一行次对角线。它大约有 $n^{2} / 2$ 个非零元素，而一般矩阵有 $n^{2}$ 个。

为什么不一直化到三角矩阵呢？一个反射$P_1$能把第 1 列对角线以下的元素消为零，但它作用于所有行。右乘$P_1$后，第 1 列会和其他列混在一起，又被填满。三角形式能在有限步内给出特征值，但对$n \ge 5$，任何算法都做不到这一点。根据阿贝尔-鲁菲尼定理，不存在一个只用有限次算术运算和开方就能求出所有五次多项式根的公式。

作用于第 $2, \dots, n$ 行的反射会把第 1 列第 2 行以下的元素消为零。右乘这个反射只改变第 $2, \dots, n$ 列，不碰第 1 列。这些零就保留下来。同样的思路适用于之后的每一列。

## 约化

**Hessenberg 约化**就是这个思路逐列的应用。

::: theorem thm:qra-hessenberg-reduction (Hessenberg 化简)
设$A$为一个实$n \times n$矩阵。对于$k = 1, \dots, n - 2$，令$P_k$为坐标$k + 1, \dots, n$上的Householder反射，它使$P_{k - 1} \cdots P_1 A P_1 \cdots P_{k - 1}$的第$k$列的$k + 2, \dots, n$个元素归零。则
$$ H = Q^{\mathsf T} A Q , \qquad Q = P_1 P_2 \cdots P_{n - 2} , $$ {#eq:qra-hessenberg}
是上 Hessenberg 矩阵。约化需要 $10 n^{3} / 3 + O(n^{2})$ 次浮点运算，形成 $Q$ 还需要 $4 n^{3} / 3$ 次。若 $A$ 是对称矩阵，则 $H$ 是对称三对角矩阵，约化需要 $4 n^{3} / 3 + O(n^{2})$ 次浮点运算。在浮点运算中，计算得到的 $\hat H$ 满足 $\hat H = Q_0^{\mathsf T} (A + E) Q_0$，其中 $Q_0$ 是精确正交矩阵，误差项满足 $\lVert E \rVert_F \le c n^{2} u \lVert A \rVert_F$，常数 $c$ 不大。
:::

::: proof
经过 $k - 1$ 步后，第 $1, \dots, k - 1$ 列已是 Hessenberg 形式。反射 $P_k$ 在坐标 $1, \dots, k$ 上就是恒等变换。左乘它时，改动的是第 $k + 1, \dots, n$ 行，而这些行在前 $1, \dots, k - 1$ 列中已经是零，同时它把第 $k$ 列第 $k + 1$ 行以下的元素消为零。右乘它时，只改变第 $k + 1, \dots, n$ 列，不改变第 $1, \dots, k$ 列。因此前 $k$ 列的零保留下来，经过 $n - 2$ 步后矩阵就是 Hessenberg 矩阵。每一步都是正交相似变换，由此得到 @eq:qra-hessenberg。

设$m = n - k$为反射的长度。对一个具有$m$行和$r$列的矩阵应用$I - \beta v v^{\mathsf T}$需$4 m r$次浮点运算：$2 m r$用于$v^{\mathsf T} B$，$2 m r$用于更新。第$k$步将其作用于约$m$列的左侧和所有$n$行的右侧。其成本约为$4 m^{2} + 4 n m$，且
$$ \sum_{m = 1}^{n - 1} (4 m^{2} + 4 n m) = \frac{4 n^{3}}{3} + 2 n^{3} + O(n^{2}) = \frac{10 n^{3}}{3} + O(n^{2}) . $$
从$P_{n - 2}$到$P_1$逆向累积$Q = P_1 \cdots P_{n - 2}$。当应用$P_k$时，后续反射的乘积在其尾部块之外是单位阵。因此$P_k$只改变阶为$m$的那个块，代价为$4 m^{2}$，总计$4 n^{3} / 3$。如果改为正向累积，每一步都会改变$n$行，代价为$2 n^{3}$。

若$A$是对称的，则$H = Q^{\mathsf T} A Q$也是对称的，而对称的赫森伯格矩阵是三对角矩阵。此时相似变换的形式为$P A P = A - v w^{\mathsf T} - w v^{\mathsf T}$，其中$p = \beta A v$，且$w = p - (\beta p^{\mathsf T} v / 2) v$。计算乘积$A v$需要$2 m^{2}$次浮点运算，更新一个三角部分需要$2 m^{2}$，因此总运算量为$\sum 4 m^{2} = 4 n^{3} / 3 + O(n^{2})$。

对于误差，每个$2 (n - 2)$乘以计算出的反射的结果，是某个邻近正交反射作用于一个被$\tilde\gamma_{cn}$倍其Frobenius范数扰动的矩阵的精确结果。这是@thm:qrl-householder-stable背后的列分析。正交因子不改变Frobenius范数，因此扰动累积为$2 (n - 2) \tilde\gamma_{cn} \lVert A \rVert_F$[@higham2002，第19.3节]。
:::

QR 算法需要的正是这个后向误差界。此后每一步都是同类的正交相似变换，并具有同类的误差界。因此，计算出的特征值恰好是$A + E$的特征值，其中$\lVert E \rVert$是$u \lVert A \rVert$的一个适当倍数。它们移动多远，是后面要讨论的问题。

@fig:qra-hessenberg-steps展示了$n = 6$的四个反射。经过$P_k$后，强调区域是左侧的第$k + 1, \dots, n$行和右侧的第$k + 1, \dots, n$列。该区域沿底部和右边缘呈带状，并且每做一步都会缩小。

::: figure fig:qra-hessenberg-steps {fig=c3-qra-hessenberg-steps width=1.0}
$6 \times 6$矩阵的化简过程。每个面板表示应用一次反射$P_k$所做的相似变换。白色单元格为零；强调的单元格标出了最后一次反射改动的行和列。经过$P_4$后，矩阵变为上赫森伯格矩阵。
:::

`examples/C3/hqr/`中给出了`Hessenberg`的证明。

::: algorithm alg:qra-hessenberg (赫森伯格化简)
1. 对于$k = 1, \dots, n - 2$：
2. $\quad$找出首项为 1 的$v_k$和$\beta_k$，使得$(I - \beta_k v_k v_k^{\mathsf T}) A(k + 1 : n, k)$是$e_1$的倍数
3. $\quad A(k + 1 : n, k : n) \leftarrow (I - \beta_k v_k v_k^{\mathsf T}) A(k + 1 : n, k : n)$
4. $\quad A(1 : n, k + 1 : n) \leftarrow A(1 : n, k + 1 : n) (I - \beta_k v_k v_k^{\mathsf T})$
5. $Q \leftarrow I$
6. 对于$k = n - 2, \dots, 1$：
7. $\quad Q(k + 1 : n, k + 1 : n) \leftarrow (I - \beta_k v_k v_k^{\mathsf T}) Q(k + 1 : n, k + 1 : n)$
8. 返回 $H = A$ 和 $Q$
:::

测验检查$Q^{\mathsf T} A Q = H$到$10^{-14}$，检查$Q$是否正交，以及子对角线以下的元素是否恰好为零。对于$n = 1000$，约需$3.3 \cdot 10^{9}$次浮点运算。整个算法约需$10 n^{3}$次浮点运算（@sec:qra-francis），因此约三分之一的工作量用于约化。

::: check chk:qra-hessenberg
1. 为什么$P_1$作用于第$2, \dots, n$行，而不是作用于第$1, \dots, n$行？
2. 对一个 1000 阶对称矩阵进行化简，需要多少次浮点运算？
3. 证明：对称的上赫森伯格矩阵是三对角矩阵。
:::
