---
title: Eckart-Young-Mirsky 定理
---

@prop:eym-reconstruction-error指出，前$k$个成分重构数据的误差是$\lVert X_c - A_k \rVert_F$。A1 证明了在 Frobenius 范数和 2-范数（@thm:eckart-young）下，没有秩为$k$的矩阵能做得更好。本节证明，对每个酉不变范数（例如核范数），同一结论都成立。用主成分所作的近似不依赖于在这些范数中的选择。

设$A$为实$m \times n$矩阵，$\nu = \min(m, n)$，奇异值为$\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$。当需要指明矩阵时，记作$\sigma(A) = (\sigma_1(A), \dots, \sigma_\nu(A))$，并对$i > \nu$记$\sigma_i(A) = 0$。设$A_k$为其秩为$k$的截断 SVD（@eq:svdc-ak）。对实矩阵，酉矩阵即正交矩阵。因此，若对所有正交矩阵$Q$和$Z$都有$\lVert Q A Z \rVert = \lVert A \rVert$（@def:cond-unitarily-invariant），则称范数是酉不变的。@def:cond-schatten的 Schatten 范数和 Ky Fan 范数都是例子。

## 对称度量函数

::: definition def:eym-symmetric-gauge (对称范数函数)
一个函数$\Phi : \mathbb{R}^\nu \to \mathbb{R}$如果是一个范数，并且对所有$x$、每个置换矩阵$P$以及对角元素为$\pm 1$的对角矩阵$D$都满足$\Phi(Px) = \Phi(x)$和$\Phi(Dx) = \Phi(x)$，那么它就是**对称规范函数**。
:::

::: lean def:eym-symmetric-gauge
:::

向量的$p$-范数是对称范数函数，因为$1 \le p \le \infty$。求$j$个最大的$\lvert x_i \rvert$也是对称范数函数。$\lvert x_1 \rvert + 2 \lvert x_2 \rvert$在$\mathbb{R}^2$上的范数不是范数，因为交换分量会改变它。@fig:eym-gauge画出了三个单位球。

::: figure fig:eym-gauge {fig=c5-eym-gauge width=0.55}
平面中三个对称规范函数的单位球$\{ x : \Phi(x) \le 1 \}$：1-范数（菱形）、2-范数（圆）和最大范数（正方形）。它们分别对应$2 \times 2$矩阵的核范数、Frobenius范数和谱范数。每个单位球关于坐标轴和对角线都对称。点$y = (0.8, 0.6)$在单位圆上，其阴影矩形$\lvert x_i \rvert \le \lvert y_i \rvert$在圆内。$y$的三个规范函数值分别为$1.4$、$1$和$0.8$。
:::

我们列表中的每一个矩阵范数都是奇异值的对称规范函数。Frobenius范数是$\sigma(A)$的2-范数，最大范数是$\sigma(A)$的2-范数，核范数是1-范数。冯·诺依曼证明了这对每个酉不变范数都成立[@vonneumann1937]。对$x \in \mathbb{R}^\nu$，令$\operatorname{diag}(x)$为对角线上是$x_1, \dots, x_\nu$、其余元素为零的$m \times n$矩阵。

::: proposition prop:eym-ui-gauge (冯·诺依曼) {lean="none: this library has only the direction from norms to gauge functions, for square matrices"}
设$\lVert \cdot \rVert$为实$m \times n$矩阵上的酉不变范数。则$\Phi(x) = \lVert \operatorname{diag}(x) \rVert$是对称规范函数，且
$$ \lVert A \rVert = \Phi(\sigma(A)) \qquad \text{for every } A . $$ {#eq:eym-ui-gauge}
反之，对于每一个在$\mathbb{R}^\nu$上的对称范数函数$\Phi$，函数$A \mapsto \Phi(\sigma(A))$是一个酉不变范数。
:::

::: proof
映射$x \mapsto \operatorname{diag}(x)$是线性的且是一一对应的，所以$\Phi$是一个范数。设$P$是阶为$\nu$的置换矩阵。设$\tilde P$是阶为$m$的置换矩阵，它在前$\nu$个坐标上作用为$P$，其余坐标保持不变，$\tilde P'$则是阶为$n$的相同类型的置换矩阵。则$\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$，且两个因子都是正交的，所以$\Phi(Px) = \Phi(x)$。

同样地，设$D$为对角矩阵，对角元素为$\pm 1$，并设$\tilde D = \operatorname{diag}(D, I_{m - \nu})$。则$\operatorname{diag}(Dx) = \tilde D \operatorname{diag}(x)$，其中$\tilde D$是正交的，因此$\Phi(Dx) = \Phi(x)$。最后，设$A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$为完整 SVD，其中$U$和$V$正交。则$\lVert A \rVert = \lVert \operatorname{diag}(\sigma(A)) \rVert = \Phi(\sigma(A))$。

反过来，$\Phi(\sigma(A))$在正交因子作用下不变，因为它们不改变$\sigma(A)$。当$A \ne 0$时它为正，且$\sigma(cA) = \lvert c \rvert \sigma(A)$。难的是三角不等式。它由冯·诺依曼迹不等式@eq:cond-trace-inequality推出，@exr:eym-mirsky-gauge要求给出证明。
:::

反过来也说明，每个对称规范函数都给出一个范数。对Ky Fan范数，C3直接证明了三角不等式[@fan1951]。我们还需要两个事实。第一个是：规范函数随各分量绝对值的增大而增大。

::: proposition prop:eym-gauge-monotone (单调测度)
设$\Phi$是定义在$\mathbb{R}^\nu$上的对称范数。若$\lvert x_i \rvert \le \lvert y_i \rvert$对$i = 1, \dots, \nu$成立，则$\Phi(x) \le \Phi(y)$。
:::

::: proof
改变符号不会改变$\Phi$，所以可以取$0 \le x_i \le y_i$对所有$i$成立。我们一次改一项。设$x$和$y$只在第$i$项不同，且$0 \le x_i \le y_i$；当$y_i = 0$时二者相等。设$t = x_i / y_i \in [0, 1]$，并设$D_i$改变第$i$项的符号。则
$$ x = \frac{1 + t}{2} \, y + \frac{1 - t}{2} \, D_i y , $$
因为右边第$i$项等于$\frac{1 + t}{2} y_i - \frac{1 - t}{2} y_i = t y_i$，其余各项是$y$的各项。由三角不等式得$\Phi(x) \le \frac{1 + t}{2} \Phi(y) + \frac{1 - t}{2} \Phi(D_i y) = \Phi(y)$。一般地，从$y$到$x$经过$\nu$个这样的步骤，每次只改一项，且$\Phi$在每一步都不增加。
:::

::: lean prop:eym-gauge-monotone
:::

@fig:eym-gauge中的方框展示了这一命题：所有满足$\lvert x_i \rvert \le \lvert y_i \rvert$的点都位于以$y$为边界点的 2-范数球内。证明只用了范数性质和符号的变换。第二个事实是 Weyl 不等式的一种形式。

## 里程碑

设$\operatorname{rank} B \le k$，则$\sigma_{k+1}(B) = 0$。在 Weyl 不等式@lem:weyl-singular中取$X = A - B$、$Y = B$和$j = k + 1$，得$\sigma_{i+k}(A) \le \sigma_i(A - B) + \sigma_{k+1}(B)$。所以
$$ \sigma_i(A - B) \ge \sigma_{i+k}(A) , \qquad i = 1, \dots, \nu . $$ {#eq:eym-weyl-shift}
秩为$k$的矩阵最多可消除$k$个奇异值。剩余部分的第$i$个奇异值至少为$\sigma_{i+k}(A)$。

::: theorem thm:eym-mirsky-approximation (Eckart-Young-Mirsky 定理) {lean="none: this library has only the error of the truncated matrix, not that it is the least error"}
设$A$为实$m \times n$矩阵，且$0 \le k < \nu$。对每个规范函数为$\Phi$的酉不变范数，以及每个满足$\operatorname{rank} B \le k$的$m \times n$矩阵$B$，
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) . $$ {#eq:eym-mirsky}
:::

::: proof
矩阵$A - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$的奇异值为$\sigma_{k+1}, \dots, \sigma_\nu$和$k$个零。因此，@prop:eym-ui-gauge使@eq:eym-mirsky取到等号。现在设$\operatorname{rank} B \le k$。由@eq:eym-weyl-shift，对$i = 1, \dots, \nu$有$\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$，其中当$i + k > \nu$时$\sigma_{i+k}(A) = 0$。所以$\sigma(A - B)$的各个元素分别至少不小于$(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$的对应元素。由@prop:eym-gauge-monotone和@prop:eym-ui-gauge，
$$ \lVert A - B \rVert = \Phi(\sigma(A - B)) \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) = \lVert A - A_k \rVert . $$
:::

这是**Eckart-Young-Mirsky定理**。C. Eckart 和 G. Young 于1936年证明了Frobenius范数情形[@eckart1936]，L. Mirsky 于1960年证明了一般情形[@mirsky1960]。用语言表述：在任意酉不变范数下，秩为$k$的最佳逼近是截断的奇异值分解（SVD），其误差是奇异值序列的尾部$(\sigma_{k+1}, \dots, \sigma_\nu)$的范数。对于$\sigma$的最大范数，该误差为$\sigma_{k+1}$；对于$\sigma$的2-范数，该误差为$(\sigma_{k+1}^2 + \dots + \sigma_\nu^2)^{1/2}$。这两类情况属于@thm:eckart-young，A1 通过其他方法证明了它。

Mirsky 的扰动结果@thm:svdc-mirsky一行就能给出这个界。令$E = B - A$，则$A + E = B$。于是$\lVert A - B \rVert \ge \lVert \Sigma(A) - \Sigma(B) \rVert$。$\Sigma(A) - \Sigma(B)$的对角线元素，在$i \le k$时是$\sigma_i(A) - \sigma_i(B)$，在$i > k$时是$\sigma_i(A)$。因此，由@prop:eym-gauge-monotone和一次置换可得$\lVert A - B \rVert \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$。两个证明基于同一个思想：奇异值的变化不超过扰动的范数。

## 两个推论

::: corollary cor:eym-ky-fan (Ky Fan 范数) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no Ky Fan norms and no Eckart-Young theorem"}
对于$1 \le j \le \nu$和$0 \le k < \nu$，
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{(j)} = \sigma_{k+1} + \sigma_{k+2} + \dots + \sigma_{k+j} , $$
其中$\sigma_i = 0$对应$i > \nu$。
:::

::: proof
兰兰$j$-范数是$\Phi(\sigma(A))$对于$\Phi(x)$最大$j$项之和的$\lvert x_i \rvert$。这个$\Phi$是一个对称范数函数，并且@thm:eym-mirsky-approximation成立。$j$最大的项属于$(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$的是$\sigma_{k+1}, \dots, \sigma_{k+j}$。
:::

::: corollary cor:eym-nuclear (核范数与施特拉滕范数) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear or Schatten norms"}
对于$0 \le k < \nu$和$1 \le p < \infty$，
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_* = \sum_{j > k} \sigma_j , \qquad \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{S_p} = \Bigl( \sum_{j > k} \sigma_j^p \Bigr)^{1/p} . $$ {#eq:eym-nuclear}
:::

::: proof
Schatten$p$-范数是$\sigma(A)$的$p$-范数，是对称规范函数；核范数$\lVert A \rVert_*$就是$p = 1$的情形。应用@thm:eym-mirsky-approximation。
:::

## 弗罗贝尼乌斯范数下的唯一性

最小值不一定唯一。对于$A = \operatorname{diag}(2, 1)$和$k = 1$，每一个$B = \operatorname{diag}(b, 0)$满足$1 \le b \le 3$都有$\lVert A - B \rVert_2 = 1$，即最小值（@exr:eym-two-norm-unique）。若$\sigma_k = \sigma_{k+1}$，截断奇异值分解本身也不唯一。在弗罗贝尼乌斯范数下，仅存在这些情况的失败。

::: theorem thm:eym-frobenius-unique (弗罗贝尼乌斯范数下的唯一性) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no truncation A_k and no Eckart-Young theorem"}
设$1 \le k < \nu$和$\sigma_k > \sigma_{k+1}$。若$\operatorname{rank} B \le k$和$\lVert A - B \rVert_F = \lVert A - A_k \rVert_F$，则$B = A_k$。
:::

::: proof
$B$的列空间维数至多为$k \le m$。设$P$是秩为$k$的正交投影算子，它投影到$\mathbb{R}^m$的一个包含列空间的$k$维子空间上，所以$PB = B$。记$A - B = (I - P) A + (PA - B)$。由于$(I - P)(PA - B) = 0$，这两项在迹内积下正交，因此
$$ \lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2 \ge \lVert A \rVert_F^2 - \lVert PA \rVert_F^2 . $$ {#eq:eym-pythagoras}
设$u_1, \dots, u_m$为完整 SVD 的左奇异向量，其中当$j > \nu$时$\sigma_j = 0$。则$\lVert PA \rVert_F^2 = \operatorname{tr}(P A A^{\mathsf T}) = \sum_j \sigma_j^2 w_j$，其中$w_j = \lVert P u_j \rVert^2 \in [0, 1]$且$\sum_j w_j = \operatorname{tr} P = k$。所以$\sum_{j \le k} (w_j - 1) = - \sum_{j > k} w_j$，且
$$ \sum_j \sigma_j^2 w_j - \sum_{j \le k} \sigma_j^2 \le \sigma_k^2 \sum_{j \le k} (w_j - 1) + \sigma_{k+1}^2 \sum_{j > k} w_j = (\sigma_{k+1}^2 - \sigma_k^2) \sum_{j > k} w_j \le 0 . $$
结合@eq:eym-pythagoras可得$\lVert A - B \rVert_F^2 \ge \sum_{j > k} \sigma_j^2 = \lVert A - A_k \rVert_F^2$。由假设等号成立，所以每一步都取等号。因为$\sigma_{k+1}^2 < \sigma_k^2$，这迫使对$j > k$有$w_j = 0$，进而对$j \le k$有$w_j = 1$。所以对$j \le k$有$P u_j = u_j$，且$P = U_k U_k^{\mathsf T}$。@eq:eym-pythagoras中等号成立还给出$B = PA = U_k U_k^{\mathsf T} A = A_k$。
:::

证明再次给出了@thm:eym-mirsky-approximation的弗罗贝尼乌斯情形，其路径不依赖韦伊不等式。对于主成分，它说明如下：若$\lambda_k > \lambda_{k+1}$，则由前$k$个成分实现的重建是$k$维空间中唯一的最佳重建。

## 数字的核对

@fig:eym-tail进行测试 @thm:eym-mirsky-approximation在中心数字上 $A = X_c$，一个 $1797 \times 64$矩阵包含 $\lVert A \rVert_F = 1469.37$和 $\sigma_1 = 567.01$。对于每一个 $k$，程序形成 $A - A_k$，从矩阵计算其范数，并将其与奇异值的尾部进行比较。它们在 $10^{-9}$相对误差范围内与 $\lVert A \rVert_F$一致。

::: figure fig:eym-tail {fig=c5-eym-tail width=0.9}
截断奇异值分解$A_k$对中心化数字$A = X_c$的误差$k = 0, \dots, 40$。点表示$\lVert A - A_k \rVert_F$（上图）和$\lVert A - A_k \rVert_2$（下图），由矩阵$A - A_k$计算得出。曲线为尾部$(\sum_{j > k} \sigma_j^2)^{1/2}$和$\sigma_{k+1}$。Frobenius误差在$k = 1, 5, 10$和20处分别为1355.57、991.19、751.79和477.71，2-范数误差分别为542.25、325.82、226.32和138.58。
:::

在$k = 13$处，80百分比的@sec:eym-choose的计数，三个错误是
$$ \lVert A - A_{13} \rVert_2 = \sigma_{14} = 195.70 , \qquad \lVert A - A_{13} \rVert_F = 652.35 , \qquad \lVert A - A_{13} \rVert_* = 3696.86 . $$
相对弗罗贝尼乌斯误差是$652.35 / 1469.37 = 0.4440$，$1 - 0.4440^2 = 0.8029$占@sec:eym-choose的80.29%。测试`TestEckartYoungTails`将三个范数与尾部进行对比，针对$k = 1, 2, 5, 10, 13, 20$和29，误差相对于尾部范数为$10^{-10}$。2-范数的误差下降速度慢于弗罗贝尼乌斯范数。秩为13时消除了最大的方向，但每个剩余方向仍可能携带高达$\sigma_{14}$的量。

::: check chk:eym-milestone
1. 设 $A = \operatorname{diag}(4, 2, 1)$。求在 2-范数、弗罗贝尼乌斯范数和核范数下，秩为 1 的近似的最小误差。
2. $\Phi(x) = \max(\lvert x_1 \rvert, \lvert x_2 \rvert) + \lvert x_1 + x_2 \rvert$是定义在$\mathbb{R}^2$上的对称范数函数吗？
3. @thm:eym-frobenius-unique为何对$A = I_2$和$k = 1$不成立？
:::
