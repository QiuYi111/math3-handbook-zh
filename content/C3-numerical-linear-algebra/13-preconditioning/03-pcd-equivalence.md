---
title: 谱等价与对角缩放
---

为了估计$\kappa(M^{-1} A)$，我们很少计算特征值。我们比较二次型，因为二次型是网格边或单元的和，可以逐项进行估计。

## 谱等价

::: definition def:pcd-spectral-equivalence (谱等价)
设$A$和$M$是$n$阶对称正定矩阵。若满足下式，则称它们为**谱等价**，常数是$0 < c_1 \le c_2$
$$ c_1 \, x^{\mathsf T} M x \le x^{\mathsf T} A x \le c_2 \, x^{\mathsf T} M x \quad \text{for all } x \in \mathbb{R}^{n} . $$ {#eq:pcd-equivalence}
:::

对于单个数据对，总存在一些常数。该定义因其与网格步长相关的族 $A_h$、$M_h$ 而得名，当 $c_1$ 和 $c_2$ 与 $h$ 无关时成立。

::: theorem thm:pcd-equivalence (等价性限制了条件数)
若$A$和$M$满足@eq:pcd-equivalence，则$M^{-1} A$的每个特征值都落在$[c_1, c_2]$内，并且$\kappa(M^{-1} A) \le c_2 / c_1$。最佳常数为$c_1 = \lambda_{\min}(M^{-1} A)$和$c_2 = \lambda_{\max}(M^{-1} A)$。
:::

::: proof
对$M = C C^{\mathsf T}$作分解，并令$\hat{A} = C^{-1} A C^{-\mathsf T}$，它与$M^{-1} A$相似。对$x \ne 0$，令$y = C^{\mathsf T} x$。那么
$$ \frac{x^{\mathsf T} A x}{x^{\mathsf T} M x} = \frac{y^{\mathsf T} \hat{A} y}{y^{\mathsf T} y} , $$
并且$y$与$x$一样遍历所有非零向量。对称矩阵$\hat{A}$的瑞利商在特征向量处取得最小值$\lambda_{\min}(\hat{A})$和最大值$\lambda_{\max}(\hat{A})$。因此，@eq:pcd-equivalence恰好等价于$c_1 \le \lambda_{\min}(\hat{A})$和$\lambda_{\max}(\hat{A}) \le c_2$。
:::

例：设$A$等于$h^{2}$乘以$-\nabla \cdot (a \nabla u)$的5点矩阵，其中$a_{\min} \le a(x, y) \le a_{\max}$，且$a$取每条边的中点。那么$x^{\mathsf T} A x$是各个边$e$上的项$a_e (x_i - x_j)^{2}$之和，再加上边界项$a_e x_i^{2}$。当$M$是$a = 1$的矩阵时，每一项都可以比较，并且对每个$h$都有$\kappa(M^{-1} A) \le a_{\max} / a_{\min}$。于是，拉普拉斯方程的快速求解器就成了所有这类$A$的预条件子。

反例：@sec:pcd-incomplete的不完全分解与$A$不一致地谱等价，即等价常数不关于$h$一致。它们的$\kappa$随着$h$的缩小而增长（@fig:pcd-kappa-h）。多重网格法给出统一的常数，C10 数值偏微分方程讨论了它的构造。

## 对角缩放

最简单的预处理子是对角矩阵$M = D$。对 PCG 而言，$D^{-1/2} A D^{-1/2}$起着$\hat{A}$的作用。当$D = \operatorname{diag}(A)$时，这就是雅可比缩放，所得矩阵的对角元都是 1。在模型问题中它不起作用，因为对角元是常数（@pit:itm-jacobi-constant）。在缩放不当的矩阵上，它可能带来完全不同的效果。van der Sluis 证明了，其他任何对角预处理子都不会好多少[@vandersluis1969]。

::: theorem thm:pcd-van-der-sluis (范德斯鲁伊斯)
设$A$是对称正定矩阵，每行至多有$q$个非零元素，且$D = \operatorname{diag}(A)$。那么
$$ \kappa ( D^{-1/2} A D^{-1/2} ) \le q \min_{E} \kappa ( E A E ) , $$ {#eq:pcd-van-der-sluis}
其中$E$遍历正对角矩阵。
:::

::: proof
设 $\hat{A} = D^{-1/2} A D^{-1/2}$，因此 $\hat{a}_{ii} = 1$。其 $2 \times 2$个主子矩阵为正定矩阵，所以 $\hat{a}_{ij}^{2} < \hat{a}_{ii} \hat{a}_{jj} = 1$对 $i \ne j$成立。一行中至多有 $q$个非零项，每个项的绝对值不超过 1。因此 $\lambda_{\max}(\hat{A}) \le \lVert \hat{A} \rVert_\infty \le q$。

固定正的对角矩阵$E$，令$B = E A E$。则$\hat{A} = F B F$，其中$F = D^{-1/2} E^{-1}$，且由于$b_{ii} = e_{ii}^{2} a_{ii}$，有$f_{ii} = b_{ii}^{-1/2}$。对$x \ne 0$，
$$ \frac{x^{\mathsf T} \hat{A} x}{x^{\mathsf T} x} = \frac{(F x)^{\mathsf T} B (F x)}{(F x)^{\mathsf T} (F x)} \cdot \frac{\lVert F x \rVert^{2}}{\lVert x \rVert^{2}} \ge \lambda_{\min}(B) \min_i f_{ii}^{2} = \frac{\lambda_{\min}(B)}{\max_i b_{ii}} . $$
由于$b_{ii} = e_i^{\mathsf T} B e_i \le \lambda_{\max}(B)$，这就得到$\lambda_{\min}(\hat{A}) \ge 1 / \kappa(B)$。综上，$\kappa(\hat{A}) \le q \kappa(B)$，且$E$是任意的。
:::

对于5点矩阵$q = 5$，雅可比缩放与最佳对角缩放之比的因子不超过5。事实上，雅可比缩放能精确抵消任意对角缩放。若$A = S T S$中$S$为对角矩阵且为正，则$D^{-1/2} A D^{-1/2} = D_T^{-1/2} T D_T^{-1/2}$，其中$D_T = \operatorname{diag}(T)$。@fig:pcd-scaling展示了这一点：对50阶的$T = \operatorname{tridiag}(-1, 2.5, -1)$和$i = 0, \dots, 49$的$S = \operatorname{diag}(10^{s i / 49})$都成立。

::: figure fig:pcd-scaling {fig=c3-pcd-scaling width=0.85}
$S T S$相对于分级$s$的条件数，在雅可比缩放前后分别是多少。缩放前，对$s = 0, \dots, 4$，条件数依次为8.92、457.0、$3.42 \times 10^{4}$、$2.81 \times 10^{6}$和$2.42 \times 10^{8}$。缩放后，对每个$s$，条件数均为8.9247。
:::

::: pitfall pit:pcd-scaling-not-enough
缩放后$\kappa$很小，并不意味着问题是良态的。如果病态来自算子，缩放后的系统仍然可能很难解；模型问题就是如此，它的对角线本来就已经是常数。对角缩放消除的是不好的单位，而不是不好的几何结构。
:::

::: check chk:pcd-equivalence
1. 若$0.5 \, x^{\mathsf T} M x \le x^{\mathsf T} A x \le 4 \, x^{\mathsf T} M x$，则$\kappa(M^{-1} A)$有何上界？
2. 为什么$D^{-1/2} A D^{-1/2}$中每一个非对角线元素的绝对值都小于1？
3. 为什么雅可比缩放对$T$和$S T S$会得到同一个矩阵？
:::
