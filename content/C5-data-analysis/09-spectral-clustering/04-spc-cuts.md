---
title: 割及其松弛
---

把图分成两组的良好划分，只割断很少的权重。最小割用最大流很容易找到，但它常常只割掉一个顶点。本节在割的大小与两组的大小之间取得平衡，并说明@sec:spc-laplacians的特征向量能求解平衡问题的一种松弛形式。

## 平衡切割

@fig:spc-cuts展示了一个无权的小图。两个五顶点的完全图通过两条边相连，并且在一个图上挂着一个叶节点。最小割，权重为1，会割掉该叶节点。我们所看到的划分割断了2条边。

::: definition def:spc-ratio-cut (比率割)
对于将$V$划分为非空集合$A_1, \dots, A_k$的情况，**比率割**是
$$ \operatorname{RatioCut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\lvert A_j \rvert} . $$
:::

::: lean def:spc-ratio-cut
:::

::: definition def:spc-normalized-cut (归一化割)
对于将$V$划分为体积为正的集合$A_1, \dots, A_k$，其**归一化割**是
$$ \operatorname{Ncut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\operatorname{vol} A_j} . $$
:::

::: lean def:spc-normalized-cut
:::

对于两组，两者都是割乘以一个惩罚项：$\operatorname{RatioCut}(A, \bar A) = w(A, \bar A) (1 / \lvert A \rvert + 1 / \lvert \bar A \rvert)$，把大小换成体积就是$\operatorname{Ncut}$。当总和$\lvert A \rvert + \lvert \bar A \rvert = n$固定时，两组大小相等时惩罚最小，所以小组付出的代价更大。比率割用顶点的个数衡量一组的大小，归一化割用边（的度之和）衡量。

::: figure fig:spc-cuts {fig=c5-spc-cuts width=0.95}
两个各有五个顶点的完全图由两条边连接，左边一个图上有一个叶。左图：最小割的权重为1，割掉叶，比率割为1.1，归一化割为$46/45 = 1.0222$。右图：两个组，割的权重为2，比率割为$11/15 = 0.7333$，归一化割为$23/132 = 0.1742$。两种平衡割都更倾向于右边的划分。
:::

寻找最小归一化割是NP难的，即使在网格图上也是如此[@shimalik2000]，最小比例割也是NP难的[@vonluxburg2007]。我们转而放松这个问题：我们将割表示为一个取两个值的向量的二次型，然后让该向量可以取任意值。

## 两组的松弛

::: theorem thm:spc-ratio-cut-relaxation (比率割的松弛)
设$A \subset V$，且$A \ne \emptyset$，$\bar A \ne \emptyset$，又设
$$ f_i = \sqrt{\lvert \bar A \rvert / \lvert A \rvert} \ \text{ for } i \in A, \qquad f_i = - \sqrt{\lvert A \rvert / \lvert \bar A \rvert} \ \text{ for } i \in \bar A . $$
那么$f^{\mathsf T} \mathbf{1} = 0$，$\lVert f \rVert^2 = n$，$f^{\mathsf T} L f = n \operatorname{RatioCut}(A, \bar A)$。所以$\operatorname{RatioCut}(A, \bar A) \ge \lambda_2(L)$对每个这样的$A$成立。
:::

::: proof
记$a = \lvert A \rvert$，$b = \lvert \bar A \rvert$，所以$a + b = n$。那么$f^{\mathsf T} \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = \sqrt{ab} - \sqrt{ab} = 0$，$\lVert f \rVert^2 = a (b / a) + b (a / b) = n$。在@prop:spc-quadratic-forms中，$A$内部或$\bar A$内部的边贡献为0。两组之间的每条边贡献
$$ \Big( \sqrt{b / a} + \sqrt{a / b} \Big)^2 = \frac{b}{a} + 2 + \frac{a}{b} = \frac{n}{a} + \frac{n}{b} . $$
所以$f^{\mathsf T} L f = w(A, \bar A) \, n \, (1/a + 1/b) = n \operatorname{RatioCut}(A, \bar A)$。向量$\mathbf{1}$是$L$对应于$\lambda_1 = 0$的特征向量，且$f$与它正交。极小极大原理（@thm:man-courant-fischer）给出$\lambda_2(L) \le f^{\mathsf T} L f / f^{\mathsf T} f = \operatorname{RatioCut}(A, \bar A)$。
:::

::: lean thm:spc-ratio-cut-relaxation
:::

::: theorem thm:spc-ncut-relaxation (归一化割松弛)
设$A \subset V$，且$\operatorname{vol} A > 0$，$\operatorname{vol} \bar A > 0$，又设
$$ f_i = \sqrt{\operatorname{vol} \bar A / \operatorname{vol} A} \ \text{ for } i \in A, \qquad f_i = - \sqrt{\operatorname{vol} A / \operatorname{vol} \bar A} \ \text{ for } i \in \bar A . $$
那么$f^{\mathsf T} D \mathbf{1} = 0$，$f^{\mathsf T} D f = \operatorname{vol} V$，$f^{\mathsf T} L f = \operatorname{vol} V \operatorname{Ncut}(A, \bar A)$。所以$\operatorname{Ncut}(A, \bar A) \ge \lambda_2(L_{\mathrm{sym}})$对每个这样的$A$成立。
:::

::: proof
@thm:spc-ratio-cut-relaxation的证明在$a = \operatorname{vol} A$、$b = \operatorname{vol} \bar A$和$a + b = \operatorname{vol} V$下同样适用。现在对一组中顶点的每个求和，都把顶点$i$按权重$d_i$计入，所以$f^{\mathsf T} D \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = 0$，$f^{\mathsf T} D f = a (b / a) + b (a / b) = \operatorname{vol} V$。两组之间的边贡献$f^{\mathsf T} L f = w(A, \bar A) \operatorname{vol} V (1 / a + 1 / b)$。所以$R(f) = \operatorname{Ncut}(A, \bar A)$，再由@eq:spc-lambda2得到这个界。
:::

::: lean thm:spc-ncut-relaxation
:::

两个定理把离散问题转化为二次型的商。最小比率割是$f^{\mathsf T} L f / f^{\mathsf T} f$在特殊二值形式的向量$f \perp \mathbf{1}$上的最小值。去掉形式限制，在所有$f \perp \mathbf{1}$上的最小值为$\lambda_2(L)$，在费德勒向量处取得。同样地，最小归一化割松弛为@eq:spc-lambda2，它的解是$L_{\mathrm{rw}}$的特征向量$u$，也就是$L u = \lambda D u$的解。这是Shi和Malik[@shimalik2000]的方法。

D3（@thm:gmx-cheeger）中的界$\mu_2 \le 2 h(G)$是同一种松弛。对于无权的图和一个满足$s = \lvert X \rvert \le n/2$的集合$X$，有$\operatorname{RatioCut}(X, \bar X) = w(X, \bar X) (1/s + 1/(n - s)) \le 2 w(X, \bar X) / s$，所以由@thm:spc-ratio-cut-relaxation得到$\mu_2 = \lambda_2(L) \le 2 h(G)$。

松弛向量不取两个值，必须把它舍入成一个划分。取各分量的符号是最简单的舍入方法，@sec:spc-cheeger给出了一种有保证的舍入方法。松弛可能很差：界虽然成立，但最好的划分可能远高于$\lambda_2$。

## 再谈空手道俱乐部

表格比较了俱乐部的两种划分：@sec:spc-opening中$L$的费德勒向量的符号，以及成员实际选择的划分。大小和体积都先列出成员1所在的一侧。

| 划分 | 割 | 大小 | 体积 | 比率割 | Ncut |
| --- | --- | --- | --- | --- | --- |
| 费德勒向量的符号 | 10 | 15, 19 | 66, 90 | 1.1930 | 0.2626 |
| 成员的划分 | 11 | 17, 17 | 81, 75 | 1.2941 | 0.2825 |

两个定理的界是$\lambda_2(L) = 0.4685$和$\lambda_2(L_{\mathrm{sym}}) = 0.1323$，都远低于两者。成员们没有选择最小割：他们的划分比符号划分多割断一条纽带。符号划分在成员3和9上出错，@sec:spc-cheeger中的扫描集合只在成员9上出错；两者与两组之间都有很多纽带。

## 两组以上

对于划分$A_1, \dots, A_k$，设$H$为$n \times k$矩阵，当$i \in A_j$时$h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$，否则$h_{ij} = 0$。它的列正交归一，@thm:spc-ratio-cut-relaxation的论证给出$\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$。设$H$是任意满足$H^{\mathsf T} H = I_k$的矩阵。那么迹的最小值是$L$的$\lambda_1 + \dots + \lambda_k$，当$H$的列是对应这些特征值的特征向量时取得（$-L$的情形见@eq:eym-trace-max，以及@exr:spc-kway-ratio）。

改用$h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$时，有$H^{\mathsf T} D H = I_k$和$\operatorname{Ncut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$。令$T = D^{1/2} H$。那么$T^{\mathsf T} T = I_k$，迹为$\operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$。松弛问题求$L_{\mathrm{sym}}$的$k$个特征向量，对应它最小的$k$个特征值（@exr:spc-kway-ncut）。松弛后的$H$或$T$不是指示向量矩阵，@sec:spc-algorithm通过对其行做k-means来舍入它。

::: check chk:spc-cuts
1. 计算一条包含四个顶点的路径被分成两半时的比率割（ratio cut）和归一化割（normalized cut）。
2. 为何最小割在无惩罚情况下常常仅割断一个顶点？
3. 哪个特征向量求解两组情形的松弛归一化割问题？它满足哪个方程？
:::
