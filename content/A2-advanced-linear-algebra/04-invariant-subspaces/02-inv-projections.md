---
title: 补子空间与投影
---

直和$V = U \oplus W$将每个向量分成位于$U$中的部分和位于$W$中的部分。本节从一个子空间$U$出发，寻求一个$W$来补全它。然后研究那些保持$U$中部分、丢弃$W$中部分的映射。

::: definition def:inv-complement (补子空间)
设$U$是$V$的子空间。若$V = U \oplus W$，则$V$的子空间$W$称为$U$的**补子空间**。
:::

::: lean def:inv-complement
:::

::: theorem thm:inv-complement-exists (补子空间存在)
设$V$是有限维的。$V$的每个子空间$U$都有补子空间，且$U$的每个补空间维数都是$\dim V - \dim U$。
:::

::: proof
取$U$的基$u_1, \dots, u_m$。它在$V$中线性无关，所以可以扩充为$V$的基$u_1, \dots, u_m, w_1, \dots, w_{n-m}$（A1，@thm:basis-exists）。令$W = \operatorname{span}(w_1, \dots, w_{n-m})$。$U$和$W$的基拼起来是$V$的基，所以由@thm:inv-direct-sum-many的判定 5 得$V = U \oplus W$。对任意补空间$W$，判定 4 给出$\dim U + \dim W = \dim V$。
:::

::: lean thm:inv-complement-exists
:::

该定理在$V$具有无限维时也成立。证明方法相同，将$U$的基扩展为$V$的基，方法见第一章。

一个子空间可以有很多补空间。在$\mathbb{R}^2$中，过$0$且不同于$U$的每条直线都是直线$U$的补空间，@fig:inv-many-complements画出了其中三条。向量在$U$中的部分随补空间而改变。所以，在说明用的是哪个补空间之前，“$v$在$U$中的部分”没有意义。

::: figure fig:inv-many-complements {fig=a2-inv-many-complements width=0.6}
直线$U$在$\mathbb{R}^2$中的三个补空间$W_1$、$W_2$和$W_3$。向量$v = (2, 2)$在$U$中有三个不同的部分：$(2, 0)$、$(1, 0)$和$(4, 0)$，每个补空间对应一个。
:::

设$V = U \oplus W$。每个向量都以唯一方式拆成$v = u + w$，其中$u$在$U$中，$w$在$W$中。映射$v \mapsto u$是沿$W$到$U$的投影。它是线性的：若$v = u + w$且$v' = u' + w'$，则$cv + v' = (cu + u') + (cw + w')$，由唯一性，这正是$cv + v'$的拆分。投影把$U$中的每个$u$映到自身，所以作用两次和作用一次的结果相同。这个性质就是投影的定义。

::: definition def:inv-projection (投影)
一个线性映射$P \colon V \to V$是**投影**当且仅当$P^2 = P$。
:::

::: lean def:inv-projection
:::

::: theorem thm:inv-projection-correspondence (投影与补空间)
1. 设 $V = U \oplus W$，设 $P$为沿 $W$投影至 $U$的投影。则 $P$是一个投影，像为 $U$，核为 $W$。
2. 设$P$是$V$上的投影。则$V = \operatorname{im} P \oplus \ker P$，且$P$是沿$\ker P$投射到$\operatorname{im} P$的投影。
3. 映射$I - P$也是一种投影，像为$\ker P$，核为$\operatorname{im} P$。

所以，$V$上的投影与满足$V = U \oplus W$的对$(U, W)$一一对应。
:::

::: proof
1. 我们看到$P$是线性的。对$U$中的$u$，拆分是$u = u + 0$，所以$Pu = u$。每个$Pv$都在$U$中，所以$P^2 v = Pv$，且$P$的像是$U$。向量$Pv$等于$0$，当且仅当$v$在$U$中的部分是$0$，也就是当$v$在$W$中。

2. $v = Pv + (v - Pv)$第一项在$\operatorname{im} P$中。第二项在$\ker P$中，因为$P(v - Pv) = Pv - P^2 v = 0$。所以$V = \operatorname{im} P + \ker P$。如果$v$同时在两者中，则$v = Px$对某些$x$和$Pv = 0$成立。所以$v = Px = P^2 x = Pv = 0$，且和是直接的。$v$的分解是$Pv + (v - Pv)$，因此$v$在$\operatorname{im} P$中的部分是$Pv$。

3. $(I - P)^2 = I - 2P + P^2 = I - P$。其次，对$\ker P$中的$v$，有$(I - P)v = v$，而由第 2 部分，$(I - P)v = v - Pv$在$\ker P$中，所以$I - P$的像是$\ker P$。最后，$(I - P)v = 0$当且仅当$Pv = v$，而这当且仅当$v$在$\operatorname{im} P$中。

第 1 部分和第 2 部分由一个对子构造投影，再由一个投影构造一个对子。两种构造互为逆操作，所以这种对应是一一对应。
:::

::: lean thm:inv-projection-correspondence
:::

@fig:inv-projection-pair画出了两个投影：$v = Pv + (I - P)v$是沿$U \oplus W$对$v$的拆分。

::: figure fig:inv-projection-pair {fig=a2-inv-projection-pair width=0.6}
沿$W$到$U$的投影$P$，以及沿$U$到$W$的投影$I - P$。两部分$Pv$和$(I - P)v$相加等于$v$。
:::

在$F^n$中有一个公式。设$n \times m$矩阵$B$的列是$U$的基，设$n \times (n - m)$矩阵$C$的列是$W$的基。则由判定 5，$M = [\,B \; C\,]$可逆。每个$v$都等于某个$x$对应的$Mx$，即$x = M^{-1}v$，而$v$在$U$中的部分等于$B$乘$x$的前$m$个分量。所以
$$ P = M \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} M^{-1} . $$ {#eq:inv-oblique}
这也是一个对角化：$B$的列是$P$的属于特征值$1$的特征向量，$C$的列是属于特征值$0$的特征向量。

::: example ex:inv-oblique-plane (平面上的投影)
设$U$为过$(1, 0)$的直线，$W$为过$(2, 1)$的直线在$\mathbb{R}^2$中的直线。则
$$ M = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}, \quad M^{-1} = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}, \quad P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix} . $$
检验：$P(1, 0) = (1, 0)$，$P(2, 1) = (0, 0)$，且$P^2 = P$。到$U$的正交投影是$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$，它是沿$U^\perp$的投影（@fig:inv-oblique-projection）。
:::

该方法是@alg:inv-oblique-projection。它需要一个$n \times n$矩阵的逆，约需$n^3$次运算，然后还需$mn^2$次运算进行乘法。

::: algorithm alg:inv-oblique-projection (沿 W 投影到 U)
1. 把$U$的基和$W$的基作为$M$的列。
2. 计算 $M^{-1}$
3. 如果$M$是奇异的，停止：$U$和$W$不是互补的
4. 对于$i, j = 1, \dots, n$
5. | 将集合 $p_{ij}$ 设为 $m_{il} (M^{-1})_{lj}$ 在 $l = 1, \dots, m$ 上的和
6. 返回 $P$
:::

```go file=examples/A2/proj/oblique.go region=oblique
p := make(Matrix, n)
for i := 0; i < n; i++ {
    p[i] = make([]float64, n)
    for j := 0; j < n; j++ {
        s := 0.0
        for l := 0; l < k; l++ { // only the coordinates along U survive
            s += m[i][l] * inv[l][j]
        }
        p[i][j] = s
    }
}
return p, nil
```

当$W = U^\perp$代入$\mathbb{R}^n$时，投影是A1（@def:orthogonal-projection）的正交投影。其矩阵$P$满足$P^2 = P$和$P^{\mathsf T} = P$（A1，@prop:orth-projection-matrix）。第二个方程将正交投影与其他投影区分开来。

::: proposition prop:inv-orthogonal-case (正交投影) {lean="none: this library has no matrix form of an orthogonal projection on R to the n yet, and the proof needs the orthogonal decomposition of R to the n"}
一个投影矩阵$P$在$\mathbb{R}^n$上，具有$P^2 = P$，当且仅当它是其像空间的正交投影$P^{\mathsf T} = P$。
:::

::: proof
设$U = \operatorname{im} P$，$W = \ker P$。假设$P^{\mathsf T} = P$。对$x = Pa$于$U$和$y$于$W$，有$x \cdot y = Pa \cdot y = a \cdot P^{\mathsf T} y = a \cdot Py = 0$。所以$W \subseteq U^\perp$。两者的维数都是$n - \dim U$，所以$W = U^\perp$。现在假设$W = U^\perp$。对任意$x$和$y$，向量$y - Py$在$W$中，所以它与$Px$正交。因此$Px \cdot y = Px \cdot Py$。交换$x$和$y$时，右边的式子不变，所以对所有$x, y$有$Px \cdot y = x \cdot Py$，从而$P^{\mathsf T} = P$。
:::

::: pitfall pit:inv-longer (投影可以使向量变长)
正交投影从不会让向量变长：$\|v\|^2 = \|Pv\|^2 + \|v - Pv\|^2$。斜投影则可以。以@ex:inv-oblique-plane中的$P$为例，$v = (0, 1)$的长度是$1$，但$Pv = (-2, 0)$的长度是$2$。当$W$接近$U$时，$P$的元素会无限增大。
:::

::: figure fig:inv-oblique-projection {fig=a2-inv-oblique-projection width=0.95}
(a) 沿$W$投影到$U$上，会把$v$沿平行于$W$的方向移动。(b) 正交投影会把$v$沿垂直于$U$的方向移动。同一个$v$在这两种投影下的像不同。
:::

多个子空间的直和会产生许多投影，方式相同。

::: proposition prop:inv-projection-family (一组投影) {lean="none: Mathlib has internal direct sums, but not the family of projections of a direct sum with these three properties"}
设$V = V_1 \oplus \dots \oplus V_k$，令$P_j$把每个向量映射到它在$V_j$中的分量。那么每个$P_j$都是投影，像是$V_j$；对$i \neq j$有$P_i P_j = 0$；且$P_1 + \dots + P_k = I$。
:::

::: proof
由测试2，$P_j$是沿其余子空间之和$W_j$投影到$V_j$上的投影，且$V = V_j \oplus W_j$。所以由@thm:inv-projection-correspondence，$P_j$是像为$V_j$的投影。当$i \neq j$时，$P_j v$在$V_j \subseteq W_i$中，所以$P_i P_j v = 0$。最后，$v = P_1 v + \dots + P_k v$是$v$的分解。
:::

反过来也成立：投影满足对$i \neq j$有$P_i P_j = 0$，且和为$I$，则其像空间构成直和（@exr:inv-projection-family）。

::: check chk:inv-projections
$P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$是一个投影吗？如果是，它投影到哪条直线，沿哪条直线投影？它是正交投影吗？
:::
