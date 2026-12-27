---
title: 勒贝格谱
---

在另一端是那些算子将某一合适基中的每个函数映射到与之正交的函数的系统。设 $L^2_0(\mu) = \{ f \in L^2(\mu) : \int f \, d\mu = 0 \}$。

::: definition def:kpm-lebesgue (可数勒贝格谱)
一个可逆系统具有**可数勒贝格谱**，是指存在无穷多个函数$f_1, f_2, \dots$属于$L^2_0(\mu)$，使得函数$U^n f_j$满足$n \in \mathbb{Z}$和$j \ge 1$的集合构成$L^2_0(\mu)$的一个正交归一基。
:::

然后 $\sigma_{f_j} = m$ 和 $L^2_0(\mu) = Z(f_1) \oplus Z(f_2) \oplus \cdots$。所以在 $L^2_0(\mu)$ 处，算子 $U$ 是在可数多个 $L^2(\mathbb{T}, m)$ 上的乘法算子 $e_1$。

::: theorem thm:kpm-lebesgue (具有可数勒贝格谱的系统)
1. 任何两个具有可数勒贝格谱的系统都是谱等价的。它们是混合的。
2. 每一个具有至少两个正概率符号的双侧伯努利移位，其勒贝格谱都是可数的。如果没有任何符号的概率为$1$，则这些符号可以来自任意标准概率空间。
3. 每一个遍历的环面自同构都有可数的勒贝格谱。
:::

::: proof
1. 设$f_j$和$f_j'$为两个系统的函数。具有$U^n f_j \mapsto (U')^n f_j'$和$1 \mapsto 1$的幺正映射是谱同构。对于$n \to \infty$，当$h$和$h'$是$L^2_0(\mu)$基中的元素时，乘积$\langle U^n h, h' \rangle$从某个$n$起是$0$的。因此该系统由@prop:wmx-dense-family实现混合。
2. 设$p$是集合$S$上符号的测度。空间$L^2(S, p)$是可分的。设$u_0 = 1, u_1, u_2, \dots$是它的正交归一基，可以是有限或无限的。它至少包含元素$u_1$。对于从$\mathbb{Z}$到索引集的函数$\kappa$，在有限集合外满足$0$。
$$ u_\kappa(x) = \prod_{i \in \mathbb{Z}} u_{\kappa(i)}(x_i) . $$ {#eq:kpm-products}
坐标是独立的，因此$u_\kappa$与$u_\iota$的内积为$\prod_i \langle u_{\kappa(i)}, u_{\iota(i)} \rangle$。所以$u_\kappa$是正交归一的。柱面的指示函数是单个坐标的函数的乘积，而每个函数都是$L^2(S, p)$中的极限形式的$u_j$的组合。因此$u_\kappa$张成一个稠密子空间。它们是$L^2(\mu)$的一个正交归一基，其中具有$\kappa \ne 0$的那些属于$L^2_0(\mu)$。

   算子$U$将$u_\kappa$映射到$u_{\kappa'}$，并带有$\kappa'(i) = \kappa(i - 1)$。因此它对基进行置换，且对于$\kappa \ne 0$，所有$U^n u_\kappa$均不同。我们从每个轨道中取一个$f_j$。存在无穷多个轨道，因为那些在$0$处、在$s$处以及在$0$其他位置处为$1$的$\kappa$属于不同的轨道，针对$s = 1, 2, 3, \dots$。
3. 设矩阵$A$为$B = A^{\mathsf T}$。由@eq:mps-wave-toral、$U e_k = e_{Bk}$可知，对$k \in \mathbb{Z}^d$成立，且$B$是$\mathbb{Z}^d$的双射。由@thm:wmx-toral的证明可知，当$k \ne 0$成立时，向量$B^n k$满足$n \in \mathbb{Z}$的均互不相同。因此，波$e_k$满足$k \ne 0$的分裂为无穷多轨道，我们从中各取一个波。矩阵$B$与$B^{-1}$的元素均为整数，所以$k$与$Bk$的坐标的最大公约数相同。因此，满足$j = 1, 2, 3, \dots$的向量$(j, 0, \dots, 0)$位于不同的轨道中，且有无穷多个。
:::

@fig:kpm-orbits展示了猫映射中部分3的若干轨道。

::: figure fig:kpm-orbits {fig=n16-kpm-orbits width=0.8}
非零整数向量 $k$ 与 $\lvert k_1 \rvert, \lvert k_2 \rvert \le 8$ 在猫矩阵的转置下。曲线连接五个轨道上的点。每个轨道上最接近原点的点用一个环标记。
:::

所有这些伯努利移位和紧致自同构都具有相同的算子。一个能区分它们的数不可能仅来自$U$。第八章找到了这样一个量，即熵。

::: example ex:kpm-doubling (二倍映射)
这里 $U e_k = e_{2k}$。波 $e_j$与奇 $j$及其像 $U^i e_j = e_{2^i j}$与 $i \ge 0$构成 $L^2_0(m)$的正交归一基。轨道始于 $e_j$且无过去，因此 $U$不是幺正的。对于 $f = \sum_{j,i} c_{j,i} \, U^i e_j$，测度 $\sigma_f$具有密度 $\sum_j \big\lvert \sum_i c_{j,i} e_i \big\rvert^2$。对于 $f = e_1 + e_2$，这是 $\lvert 1 + e_1 \rvert^2 = 2 + 2 \cos 2\pi x$。
:::

斜积在@ex:kpm-skew中的空间$H_c$也有这样的基。因此一个系统可以包含具有离散谱的部分和具有勒贝格谱的部分。

::: check chk:kpm-lebesgue
1. 哪些测度是猫映射在$L^2_0(m)$上的$\sigma_{f_n}$的@thm:kpm-spectral-theorem？
2. 设 $T$ 的勒贝格谱是可数的。$T^2$ 的谱也是可数的吗？
3. 设 $d \ge 1$。证明坐标的最大公约数为 $d$的 $k \in \mathbb{Z}^2$的集合是猫矩阵轨道的并集。
:::
