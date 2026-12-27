---
title: 仿射映射
---

线性映射保持向量的和，仿射映射保持点的仿射组合。本节中 $\mathcal{A}$ 和 $\mathcal{B}$ 是定义在向量空间 $V$ 和 $V'$ 上的仿射空间，这两个向量空间属于同一个数域 $F$。

::: definition def:afg-affine-map (仿射映射)
一个映射 $f \colon \mathcal{A} \to \mathcal{B}$ 是一个 **仿射映射**，如果存在一个线性映射 $L \colon V \to V'$ 使得
$$ f(P + v) = f(P) + L(v) $$
对每一个点$P$和每一个$v \in V$，映射$L$是$f$的线性部分。
:::

::: lean def:afg-affine-map
:::

该条件表示$f(Q) - f(P) = L(Q - P)$。映射$F^n \to F^m$是形如$x \mapsto Mx + t$的映射，其线性部分为$m \times n$矩阵$M$，且$t = f(0)$，即@prop:affine-matrix的矩阵在齐次坐标下的形式。平移$\tau_v(P) = P + v$是仿射映射，其线性部分为$I$。

::: proposition prop:afg-map-combinations (仿射映射保持仿射组合)
一个映射$f \colon \mathcal{A} \to \mathcal{B}$是仿射当且仅当
$$ f(\lambda_1 P_1 + \dots + \lambda_k P_k) = \lambda_1 f(P_1) + \dots + \lambda_k f(P_k) $$
对所有点$P_i$和所有满足$\lambda_1 + \dots + \lambda_k = 1$的权重。
:::

::: proof
设$f$为仿射的。以原点$P_1$，点$\sum_i \lambda_i P_i$是$P_1 + \sum_i \lambda_i (P_i - P_1)$，而$f$将其映射到$f(P_1) + \sum_i \lambda_i L(P_i - P_1) = f(P_1) + \sum_i \lambda_i \bigl(f(P_i) - f(P_1)\bigr)$，该点是$\sum_i \lambda_i f(P_i)$。

反过来，设$f$保持仿射组合。固定一点$O$，并令$L(v) = f(O + v) - f(O)$。点$O + tv$是$(1 - t) O + t (O + v)$，所以$f(O + tv) = (1 - t) f(O) + t f(O + v)$，且$L(tv) = t L(v)$。点$O + u + v$是$(O + u) + (O + v) - O$，其权重为$1$、$1$、$-1$，因此$L(u + v) = L(u) + L(v)$。于是$L$是线性的。最后，$f(P + v) = f(O + (P - O) + v) = f(O) + L(P - O) + L(v) = f(P) + L(v)$。
:::

::: lean prop:afg-map-combinations
:::

因此，仿射映射将直线映为直线或一个点，保持中点和重心坐标，并将$P + W$映为$f(P) + L(W)$，从而保持平行子空间的平行性。

::: theorem thm:afg-maps-basis (仿射映射与基底) {lean="none: this library has not stated it yet"}
设$P_0, \dots, P_n$是$\mathcal{A}$的一个仿射基，$Q_0, \dots, Q_n$是$\mathcal{B}$中的点。对每个$i$，存在唯一的仿射映射$f$使$f(P_i) = Q_i$。它将重心坐标为$(\lambda_0, \dots, \lambda_n)$的点映为$\lambda_0 Q_0 + \dots + \lambda_n Q_n$。若$\mathcal{B}$的维数为$n$，则$f$是双射当且仅当$Q_0, \dots, Q_n$是$\mathcal{B}$的一个仿射基。
:::

::: proof
向量$P_i - P_0$（​$i \ge 1$）构成$V$的一个基，所以由A1可知，存在唯一一个线性映射$L$满足$L(P_i - P_0) = Q_i - Q_0$。映射$f(P_0 + v) = Q_0 + L(v)$是仿射映射，将$P_i$映到$Q_i$。若$g$是另一个这样的映射，则由@prop:afg-map-combinations得$g(\sum_i \lambda_i P_i) = \sum_i \lambda_i Q_i$，又由@thm:afg-barycentric-unique可知每个点都具有这种形式，所以$g = f$。最后，$f$是双射当且仅当$L$是双射；$L$是双射当且仅当向量$Q_i - Q_0$构成一个基。
:::

::: example ex:afg-map-triangle (三角形映到三角形)
设$P_0 = (0, 0)$、$P_1 = (1, 0)$、$P_2 = (0, 1)$，且$Q_0 = (1, 1)$、$Q_1 = (3, 2)$、$Q_2 = (2, 4)$。线性部分的列为$Q_1 - Q_0 = (2, 1)$和$Q_2 - Q_0 = (1, 3)$，所以
$$ f(x, y) = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \end{bmatrix} . $$
点$(1, 1) = -P_0 + P_1 + P_2$映到$-Q_0 + Q_1 + Q_2 = (4, 5)$。@fig:afg-map显示$f$。
:::

::: figure fig:afg-map {fig=g2-afg-map}
@ex:afg-map-triangle的仿射映射把正方形网格映成全等的平行四边形网格。直线、平行关系和线段中点保持不变，但长度和角度不保持。
:::

## 仿射群

仿射双射的逆映射保持仿射组合，所以它也是仿射的。

::: definition def:afg-affine-group (仿射群)
$\mathcal{A}$的**仿射群**是$\mathcal{A} \to \mathcal{A}$的所有仿射双射构成的群。当$\mathcal{A} = F^n$时，它就是$\mathrm{AGL}_n(F)$。我们把它的元素$x \mapsto Mx + t$记作$(M, t)$，其中$M \in \mathrm{GL}_n(F)$，$t \in F^n$。
:::

::: lean def:afg-affine-group
:::

规则$M(Nx + s) + t = MNx + (Ms + t)$给出乘法公式
$$ (M, t)(N, s) = (MN, \ Ms + t) . $$ {#eq:afg-agl-product}
这是块矩阵@prop:affine-matrix的乘积。

::: proposition prop:afg-semidirect (仿射群是半直积。) {lean="none: this library has not stated it yet"}
平移$T = \{ (I, t) \}$构成$\mathrm{AGL}_n(F)$的一个正规子群，同构于加法群$F^n$。固定$0$的映射$H = \{ (M, 0) \}$构成一个子群，同构于$\mathrm{GL}_n(F)$。所以
$$ \mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F) , $$
其中$M \in \mathrm{GL}_n(F)$通过$t \mapsto Mt$作用在$F^n$上。
:::

::: proof
由@eq:afg-agl-product可知，映射$(M, t) \mapsto M$是到$\mathrm{GL}_n(F)$上的同态，其核为$T$，因此$T$是正规子群。我们有$T \cap H = \{ (I, 0) \}$和$(M, t) = (I, t)(M, 0)$，所以$H$是$T$的补子群。共轭$(M, 0)(I, t)(M, 0)^{-1} = (I, Mt)$就是平移$Mt$。于是由@thm:sdp-internal-semidirect得到同构。
:::

对于$n = 1$和$F = \mathbb{F}_p$，这是A3中形如$x \mapsto ax + b$的映射构成的群，见@sec:sdp-semidirect。

## 平行线段的比

剪切$(x, y) \mapsto (x + y, y)$会改变长度和直角。保持不变的是同方向的两条线段的比值。

::: definition def:afg-ratio (平行线段的比例)
设$A \ne B$，$C$、$D$是满足$D - C = \lambda (B - A)$的点，其中$\lambda \in F$。数$\lambda$是$CD$与$AB$的比值，称为**平行线段的比**，记作$\lambda = \overline{CD} / \overline{AB}$。
:::

::: lean def:afg-ratio
:::

::: proposition prop:afg-ratio-kept (仿射映射保持比值)
设$f$为一个仿射映射，满足$f(A) \ne f(B)$。若$\overline{CD} / \overline{AB} = \lambda$，则$\overline{f(C) f(D)} / \overline{f(A) f(B)} = \lambda$。
:::

::: proof
记线性部分为$L$，则$f(D) - f(C) = L(D - C) = \lambda L(B - A) = \lambda \bigl( f(B) - f(A) \bigr)$。
:::

::: lean prop:afg-ratio-kept
:::

::: check chk:afg-maps
1. 求$\mathbb{R}^2$上的仿射映射，使它固定$(0, 0)$和$(1, 0)$，并把$(0, 1)$映到$(2, 1)$。它是双射吗？
2. 对$M = 2I$、$t = (1, 0)$、$N = I$、$s = (0, 1)$，计算$(M, t)(N, s)$和$(N, s)(M, t)$。它们可交换吗？
3. 点$A$、$B$、$C$在同一条直线上，且$\overline{AC} / \overline{AB} = 3$。$\overline{BC} / \overline{AB}$是多少？
:::
