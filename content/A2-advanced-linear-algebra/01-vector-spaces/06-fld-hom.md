---
title: 线性映射的空间
---

A1 一次只研究一个线性映射。从$V$到$W$的线性映射也可以相加、乘上标量，它们由此构成一个自己的空间。第 3 章的对偶性、第二部分中的算子，以及第四部分中的张量，都在这样的空间中展开。线性映射在任意域上的定义与@def:linear-map相同：对所有权向量$u$、$v$和标量$c$∈$F$，有$T(u + v) = Tu + Tv$和$T(cv) = cTv$。

## 同态空间 Hom(V, W)

::: definition def:fld-hom-space (线性映射的空间)
设$V$和$W$是$F$上的空间。从$V$到$W$的线性映射组成的集合$\operatorname{Hom}(V, W)$，配备如下运算
$$ (S + T)v = Sv + Tv , \qquad (cT)v = c(Tv) , $$
称为从$V$到$W$的**线性映射空间**。我们把$\operatorname{Hom}(V, V)$记作$\operatorname{End}(V)$，即$V$上算子的空间。
:::

::: lean def:fld-hom-space
:::

线性映射的和与倍数仍是线性的，零映射$v \mapsto 0$也是线性的，所以$\operatorname{Hom}(V, W)$是全体从$V$到$W$的函数的空间$W^V$的子空间。这个名称来自“同态”（homomorphism），即保持运算的映射。在$\operatorname{End}(V)$中还有一种运算，即复合$ST$，本卷第二部分讨论的就是它。

## 一个映射在一组基上是自由的

A1 表明，$F^n$上的线性映射由基向量的像决定，而这些像可以任意选取（@prop:map-from-basis）。对任意一组基也同样成立。

::: theorem thm:fld-free-on-basis (一个线性映射在一组基上是自由的)
设$(v_i)_{i \in I}$为$V$的一个基，$(w_i)_{i \in I}$为$W$中任意一族指标相同的向量。那么恰有一个线性映射$T \colon V \to W$，满足对所有$i$都有$Tv_i = w_i$。
:::

::: proof
$V$中的每个$v$都恰好是唯一一个有限支撑族$(c_i)$的$\sum c_i v_i$。定义$Tv = \sum c_i w_i$，它是有限和。$u + v$的坐标是$u$与$v$的坐标之和，$cv$的坐标是$v$的坐标的$c$倍，所以$T$是线性的。它把$v_i$（其坐标在$i$处为 1，其余处为 0）映射到$w_i$。如果$S$是线性的，且对所有$i$都有$Sv_i = w_i$，那么由线性性得$Sv = \sum c_i Sv_i = \sum c_i w_i = Tv$，所以$S = T$。
:::

::: lean thm:fld-free-on-basis
:::

换句话说，映射$T \mapsto (Tv_i)_{i \in I}$是从$\operatorname{Hom}(V, W)$到由$W$中所有以$I$为索引的家族构成的空间$W^I$的同构。这些家族不必具有有限支撑。这正是第三章遇到的一种不对称性之来源：当$V$是有限维时，$V$的一个基才给出$\operatorname{Hom}(V, F)$的一个基。

::: example ex:fld-hom-polynomials (多项式上的线性映射)
线性映射$T \colon F[x] \to F$由数值$a_k = T(x^k)$决定，而这些数值可以是任意序列。令序列$a_k = 1$对所有$k$成立，就得到映射$p \mapsto p(1)$，即取在 1 处的值。序列$a_k = k$给出$p \mapsto p'(1)$。因此，$\operatorname{Hom}(F[x], F)$是$F^{\mathbb{N}}$的一个复制品，$F[x]$是$F^{(\mathbb{N})}$的一个复制品，而这两个空间并不相同。
:::

## Hom(V, W) 的维数

在有限维时，A1 中的矩阵给出了$\operatorname{Hom}(V, W)$的坐标。固定$V$的一组基$v_1, \dots, v_n$和$W$的一组基$w_1, \dots, w_m$。$T$的矩阵的第$j$列是$Tv_j$的坐标。从$T$到其矩阵的映射是线性的，因为$(S + T)v_j$的坐标是坐标之和。由@thm:fld-free-on-basis，它是一一且满射的，因为各列可以任意选取。所以它是从$\operatorname{Hom}(V, W)$到$F^{m \times n}$的同构。

::: proposition prop:fld-dim-hom (线性映射空间的维数)
若$V$和$W$都是有限维的，则$\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$。一组基由映射$E_{ij}$给出，其中$1 \le i \le m$、$1 \le j \le n$，且$E_{ij} v_j = w_i$，并且对$k \neq j$有$E_{ij} v_k = 0$。
:::

::: proof
到$F^{m \times n}$的同构把$E_{ij}$映成这样的矩阵：在位置$(i, j)$处为 1，其余处为 0。这$mn$个矩阵构成$F^{m \times n}$的一组基：矩阵$A$是线性组合$\sum_{i, j} a_{ij}E_{ij}$，而这个组合只有所有$a_{ij}$都为零时才是零矩阵。同构把基映为基。
:::

::: lean prop:fld-dim-hom
:::

@fig:fld-hom-grid展示了$V = F^3$和$W = F^2$情形下的六个映射。在有限域$\mathbb{F}_q$上，上述命题可以数出线性映射的个数：从$\mathbb{F}_q^n$到$\mathbb{F}_q^m$的线性映射有$q^{mn}$个，每个矩阵对应一个。例如$\mathbb{F}_2^2$有$2^4 = 16$个算子，而@exr:fld-dim-hom求出了其中有多少个是可逆的。

::: figure fig:fld-hom-grid {fig=a2-fld-hom-grid width=0.95}
$\operatorname{Hom}(F^3, F^2)$的基。映射$E_{ij}$把$F^3$的基向量$e_j$映到$F^2$的基向量$e_i$，其余两个基向量映到 0。它的矩阵中只有一个元素是 1。每个$2 \times 3$矩阵都是这六个矩阵的组合。
:::

::: pitfall pit:fld-hom-infinite (维数公式在无限维情形下不成立)
对于无限维的$V$，公式$\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$不成立。由@ex:fld-hom-polynomials可知，$\operatorname{Hom}(\mathbb{Q}[x], \mathbb{Q})$是$\mathbb{Q}^{\mathbb{N}}$的一个副本，而后者没有可数基（@prop:fld-sequences-no-countable-basis）。但$\dim \mathbb{Q}[x] \cdot \dim \mathbb{Q}$是可数的。
:::

::: check chk:fld-hom
1. $\dim \operatorname{Hom}(\mathbb{R}^3, \mathbb{R}^4)$是什么？$\dim \operatorname{End}(\mathcal{P}_2)$是什么，其中$\mathcal{P}_2$是次数不超过2的实系数多项式空间？
2. 将矩阵 $\begin{bmatrix} 1 & 2 & 0 \\ 0 & -1 & 3 \end{bmatrix}$表示为 $E_{ij}$的线性组合。
3. 是否存在从$\mathbb{R}^2$到$\mathbb{R}$的线性映射$T$，满足$T(1, 0) = 2$、$T(0, 1) = 5$和$T(1, 1) = 6$？
:::
