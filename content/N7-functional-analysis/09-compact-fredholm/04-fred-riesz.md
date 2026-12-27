---
title: Riesz 理论
---

N3 证明了 Riesz 引理：对每个赋范空间$V$和闭子空间$W \ne V$，对每个$0 < \theta < 1$，都存在单位向量，其到$W$的距离至少为$\theta$（@thm:nsp-riesz-lemma）。Riesz 在 1918 年用它研究紧算子$T$和标量$z \ne 0$对应的$z - T$。由于$z - T = z (I - T/z)$，而$T/z$是紧算子，只需考虑$I - T$。本节中$X$是 Banach 空间，$T \in B(X)$是紧算子。

## 核与值域

::: theorem thm:fred-riesz (Riesz 关于恒等算子的紧扰动的定理)
设$X$是 Banach 空间，$T \in B(X)$是紧算子，且设$z \in \mathbb{K}$，其中$z \ne 0$。

1. $z - T$的核是有限维的。
2. $z - T$的值域是闭的。
3. 对每个$k \ge 1$，有$(z - T)^k = z^k (I - T_k)$，其中$T_k$是紧算子。因此第1、2部分对$(z - T)^k$也成立。
:::

::: proof
取$z = 1$，并令$N = \ker(I - T)$。

1. 在$N$上有$T x = x$。所以$N$的闭单位球等于它在$T$下的像，因而是紧的。由@cor:nsp-compact-ball可知，$N$是有限维的。
2. 由@prop:hahn-finite-complemented，$X = N \oplus W$，其中$W$是闭子空间。我们断言存在$c > 0$，使$\lVert (I - T) w \rVert \ge c \lVert w \rVert$对$w \in W$成立。若不然，则存在$w_n \in W$，满足$\lVert w_n \rVert = 1$且$(I - T) w_n \to 0$。其子列满足$T w_{n_k} \to y$。于是$w_{n_k} = (I - T) w_{n_k} + T w_{n_k} \to y$。由于$W$是闭的，得$y \in W$，且$\lVert y \rVert = 1$。又有$(I - T) y = \lim (I - T) w_{n_k} = 0$，所以$y \in N \cap W = \{ 0 \}$，矛盾。$I - T$的值域是$(I - T)(W)$，因为$I - T$在$N$上是$0$。由@thm:bop-closed-range（应用于 Banach 空间$W$上的$I - T$）可知，该值域是闭的。
3. 由二项式定理，$(I - T)^k = I - T_k$，其中$T_k = - \sum_{j=1}^{k} \binom{k}{j} (-T)^j$。由@prop:fred-ideal，每个幂$T^j$都是紧算子，$T_k$也是。
:::

::: lean thm:fred-riesz
:::

定理对$z = 0$不成立。算子$T$本身的值域可以不是闭的。例如，$D$在$\ell^2$上的值域包含每个有限序列，所以是稠密的。它不包含$(1, \frac12, \frac13, \ldots)$，因为被$D$映为它的唯一序列是$(1, 1, 1, \ldots) \notin \ell^2$。

## 核链与值域链

设$N_k = \ker (I - T)^k$，$R_k = \operatorname{ran} (I - T)^k$，其中$N_0 = \{ 0 \}$，$R_0 = X$。则
$$ N_0 \subseteq N_1 \subseteq N_2 \subseteq \cdots , \qquad R_0 \supseteq R_1 \supseteq R_2 \supseteq \cdots . $$
对矩阵而言，两条链都会终止，因为维数有界。对$\ell^2$上的右移算子，$\operatorname{ran} S^k$是由满足$x_1 = \dots = x_k = 0$的$x$组成的集合，而值域链永远不会终止。紧性排除了$I - T$出现这种情况。

::: example ex:fred-chains-example (三步之后停止的链)
在$\ell^2$上令
$$ T x = \Big( x_1 + x_2, \ x_2 + x_3, \ x_3, \ \frac{x_4}{4}, \ \frac{x_5}{5}, \ \ldots \Big) . $$
$T$是一个秩为$3$的算子与对角元趋于$0$的对角算子之和，所以$T$是紧算子。于是$(I - T) x = (-x_2, -x_3, 0, \frac34 x_4, \frac45 x_5, \ldots)$。在前三个坐标上，$I - T$将$e_3 \mapsto -e_2 \mapsto e_1 \mapsto 0$。在其余坐标上，它是对角算子，对角元为$1 - 1/n \ge \frac34$，因此在那里可逆。所以对$k \le 3$，有$\dim N_k = k$；对$k \ge 3$，有$\dim N_k = 3$。值域$R_k$由满足下述条件的$x$组成：$x_j = 0$，对$3 - k < j \le 3$。其余维数为$\min(k, 3)$。@fig:fred-chains展示了两条链。
:::

::: figure fig:fred-chains {fig=n7-fred-chains width=0.95}
@ex:fred-chains-example的链。左图：以$k$为横轴画出$\dim N_k$。右图：以$k$为横轴画出$R_k$的余维数。两者每步增加$1$，直到$k = 3$，之后保持不变。
:::

::: proposition prop:fred-chains (链条停止了)
设$X$是 Banach 空间，$T \in B(X)$是紧算子。存在整数$p, q \ge 0$，使得对每个$k \ge p$有$N_k = N_p$，且对每个$k \ge q$有$R_k = R_q$。
:::

::: proof
若对某个$k$有$N_k = N_{k+1}$，则$N_{k+1} = N_{k+2}$。事实上，对$x \in N_{k+2}$，向量$(I - T) x$属于$N_{k+1} = N_k$，所以它属于$x \in N_{k+1}$。因此只需证明：对某个$k$有$N_k = N_{k+1}$。假设不然。每个$N_k$都是闭的，且$N_k \ne N_{k+1}$。由@thm:nsp-riesz-lemma，存在$x_k \in N_{k+1}$，满足$\lVert x_k \rVert = 1$，且到$N_k$的距离至少为$\frac12$。对$j < k$，
$$ T x_k - T x_j = x_k - \big( (I - T) x_k + x_j - (I - T) x_j \big) . $$
括号中的向量属于$N_k$：$(I - T) x_k \in N_k$属于它，$x_j \in N_{j+1} \subseteq N_k$属于它，且$(I - T) x_j \in N_j \subseteq N_k$属于它。所以$\lVert T x_k - T x_j \rVert \ge \frac12$，且$(T x_k)$没有收敛子列。这与$T$的紧性矛盾。

对值域，$R_k = R_{k+1}$蕴含$R_{k+1} = (I - T) R_k = (I - T) R_{k+1} = R_{k+2}$。由@thm:fred-riesz，每个$R_k$都是闭的。若对每个$k$都有$R_k \ne R_{k+1}$，则取$x_k \in R_k$，满足$\lVert x_k \rVert = 1$且到$R_{k+1}$的距离至少为$\frac12$。对$j > k$，同样的恒等式成立，此时括号中的向量属于$R_{k+1}$。再次得$\lVert T x_k - T x_j \rVert \ge \frac12$，矛盾。
:::

::: lean prop:fred-chains
:::

N3 第7章的注释预告了 Riesz 的紧算子理论。@thm:fred-riesz和@prop:fred-chains是**Riesz–Schauder 理论**的核心，第9.5节补充了 Schauder 的部分，即伴随算子。@exr:fred-riesz1918表明两条链在同一指标$p$处停止，且$X = N_p \oplus R_p$。

::: check chk:fred-riesz
1. 设无限维 Banach 空间上$T = \frac12 I$，且设$z = \frac12$。求$z - T$的核。为什么这不与@thm:fred-riesz矛盾？
2. 在@ex:fred-chains-example中，找出一个属于$N_2$但不在$N_1$中的向量。
3. 设$T$是紧算子，且$T^2 = 0$。求@thm:fred-riesz中的算子$T_2$。
:::
