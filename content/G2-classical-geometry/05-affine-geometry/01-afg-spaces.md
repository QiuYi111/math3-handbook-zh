---
title: 仿射空间
---

在向量空间$\mathbb{R}^2$中，原点是特殊的：它表示零向量。在几何平面中，没有哪个点是特殊的。两个点不能相加，但差$Q - P$是从$P$指向$Q$的向量。

::: definition def:afg-affine-space (仿射空间)
设$V$是域$F$上的向量空间。**仿射空间**（关于$V$）是一个非空集合$\mathcal{A}$，它有一个把向量加到点上的规则：对每个点$P$和每个$v \in V$，它给出一个点$P + v$。这个规则必须满足三个条件。

1. 对每个点$P$，$P + 0 = P$。
2. 对每个点$P$和所有$u, v \in V$，$(P + u) + v = P + (u + v)$。
3. 对于任意两点$P$和$Q$，恰有一个$v \in V$满足$P + v = Q$。我们记作$v = Q - P$。

$\mathcal{A}$的元素是点，空间$V$是$\mathcal{A}$的方向，$\mathcal{A}$的维度是$\dim V$。
:::

::: lean def:afg-affine-space
:::

许多书籍将$\overrightarrow{PQ}$写作$Q - P$。

::: example ex:afg-spaces (三个仿射空间的例子)
1. 每一个向量空间$V$都是其自身上的仿射空间，其中$P + v$是$V$中的加法运算。特别地，$F^n$是$F^n$上的仿射空间，且$Q - P$是两个向量的差。
2. 若线性方程组$Mx = b$的解集$S$非空，则该解集是关于$M$的零空间$N$的仿射空间。一个解加上$N$中的一个向量仍是解，且任意两个解之差是$N$中的一个向量。
3. $\mathbb{R}^3$中的平面$z = 1$是以平面$z = 0$为方向的仿射空间。
:::

对于点$P$、$Q$、$R$，条件2给出
$$ (Q - P) + (R - Q) = R - P . $$
这就是[沙勒关系]{.idx}。它给出$P - Q = -(Q - P)$。

## 仿射组合

选取原点$O$，通过$P \mapsto P - O$把$\mathcal{A}$变成$V$的一个副本。点的某些加权和与这个选择无关。

::: definition def:afg-affine-combination (仿射组合)
设$P_1, \dots, P_k$为若干点，$\lambda_1, \dots, \lambda_k \in F$满足$\lambda_1 + \dots + \lambda_k = 1$。以这些权重取这些点的**仿射组合**，得到点
$$ \lambda_1 P_1 + \dots + \lambda_k P_k = O + \lambda_1 (P_1 - O) + \dots + \lambda_k (P_k - O) , $$
其中$O$是任意一点。
:::

::: lean def:afg-affine-combination
:::

::: proposition prop:afg-combination-origin (仿射组合与原点无关)
若$\lambda_1 + \dots + \lambda_k = 1$，则点$O + \sum_i \lambda_i (P_i - O)$对$O$的每种选择都相同。若$\lambda_1 + \dots + \lambda_k = 0$，则向量$\sum_i \lambda_i (P_i - O)$对$O$的每种选择都相同。
:::

::: proof
设$O'$为第二点且$u = O - O'$。由查舍斯关系，$P_i - O' = (P_i - O) + u$。所以
$$ O' + \sum_i \lambda_i (P_i - O') = O' + \Bigl( \sum_i \lambda_i \Bigr) u + \sum_i \lambda_i (P_i - O) . $$
如果权重相加等于$1$，则右边为$O' + u + \sum_i \lambda_i (P_i - O) = O + \sum_i \lambda_i (P_i - O)$。如果它们相加等于$0$，则包含$u$的项为零，且$O$与$O'$的向量部分相同。
:::

::: lean prop:afg-combination-origin
:::

权重之和为$0$时，点的加权和是一个向量，例如$Q - P$，我们也把它写作$\sum_i \lambda_i P_i$。其他加权和则需要先选定原点。

两点$P \ne Q$的仿射组合$(1 - t) P + t Q = P + t (Q - P)$组成直线$PQ$，如图@fig:afg-combination(a) 所示。取值$t = 1/2$时得到中点。三点的仿射组合$\tfrac13 P + \tfrac13 Q + \tfrac13 R$是它们的[重心]{.idx}。

::: figure fig:afg-combination {fig=g2-afg-combination}
仿射组合。(a) 点$(1 - t) P + t Q$在直线$PQ$上。(b) 点$X = \tfrac12 P + \tfrac14 Q + \tfrac14 R$的各权重都为正，位于三角形内部；点$Y = -\tfrac12 P + Q + \tfrac12 R$在三角形外部。
:::

## 重心坐标

设$\mathcal{A}$的维数为$n$，并设点$P_0, \dots, P_n$使得向量$P_1 - P_0, \dots, P_n - P_0$构成$V$的一组基。这样的点列称为仿射基（@def:afg-affine-independent）。

::: theorem thm:afg-barycentric-unique (重心坐标)
设$P_0, \dots, P_n$为$\mathcal{A}$的一个仿射基。每个点$X$都对应唯一一组权重$(\lambda_0, \dots, \lambda_n)$的仿射组合$X = \lambda_0 P_0 + \dots + \lambda_n P_n$，且权重之和为$1$。
:::

::: proof
取 $O = P_0$。则 $X = \sum_i \lambda_i P_i$ 与 $\sum_i \lambda_i = 1$ 意味着 $X - P_0 = \sum_{i \ge 1} \lambda_i (P_i - P_0)$ 和 $\lambda_0 = 1 - \lambda_1 - \dots - \lambda_n$。向量 $P_i - P_0$ 构成一组基，因此 $X - P_0$ 中恰好有一个坐标列表 $\lambda_1, \dots, \lambda_n$，且 $\lambda_0$ 成立。
:::

::: lean thm:afg-barycentric-unique
:::

::: definition def:afg-barycentric (重心坐标)
兰兰的权重$(\lambda_0, \dots, \lambda_n)$是@thm:afg-barycentric-unique相对于仿射基$P_0, \dots, P_n$的$X$的**重心坐标**。
:::

::: lean def:afg-barycentric
:::

在三角形$ABC$中，含有坐标$0$的点构成边所在直线，各坐标都为正的点构成内部，如@fig:afg-opening所示。

::: example ex:afg-barycentric-triangle (标准三角形)
取$\mathbb{R}^2$的仿射基$A = (0, 0)$、$B = (1, 0)$、$C = (0, 1)$。对于$X = (x, y)$，有$X - A = x (B - A) + y (C - A)$，因此$X$的重心坐标为$(1 - x - y, x, y)$。点$(1, 1)$的坐标是$(-1, 1, 1)$，且位于边$BC$之外。
:::

权重$m_i$在点$P_i$处的总和为$m > 0$，其质心为$\sum_i (m_i / m) P_i$。奥古斯特·费迪南德·莫比乌斯于1827年[@mobius1827]引入了重心坐标。

::: check chk:afg-spaces
1. $2P - Q$是点、向量，还是都不是？$P + Q - 2R$呢？$P + Q$呢？
2. 求点$(2, 3)$相对于仿射基$(0, 0)$、$(1, 0)$、$(0, 1)$的重心坐标。
3. 哪个点相对于三角形$ABC$的重心坐标是$(1/2, 1/2, 0)$？
:::
