---
title: lasso路径
---

当$\lambda$从较大值下降到0时，lasso从$b = 0$过渡到最小二乘法。本节证明其沿直线段移动，并精确计算这些线段。

::: definition def:rgl-path (正则化路径)
假设对于每一个$\lambda > 0$，@eq:rgl-lasso都有唯一的最小值点$\hat\beta_\lambda$。lasso 的**正则化路径**，或称 lasso 路径，是映射$\lambda \mapsto \hat\beta_\lambda$在$(0, \infty)$上的定义。
:::

::: lean def:rgl-path
:::

## 起点与拟合

::: proposition prop:rgl-lambda-max (最大的有用权重)
向量$0$是@eq:rgl-lasso的最小值点，当且仅当
$$ \lambda \ge \lambda_{\max} = \frac{1}{n} \lVert X^{\mathsf T} y \rVert_\infty . $$ {#eq:rgl-lambda-max}
:::

::: proof
在$\hat b = 0$处，残差为$y$，且每个系数都是0。因此，@eq:rgl-kkt要求对每个$j$，$\lvert x_j^{\mathsf T} y \rvert / n \le \lambda$成立，即@eq:rgl-lambda-max。这就是@eq:rgl-lasso缩放后的@prop:prox-lasso-zero。
:::

::: lean prop:rgl-lambda-max
:::

对于标准化的列，$x_j^{\mathsf T} y / n$是第$j$个测量变量与质量之间的协方差。在葡萄酒数据中，$\lambda_{\max} = 0.394$，酒精的协方差最大；挥发酸度次之，为$-0.318$。

当$X$的列数多于行数时，lasso 可能有多个最小值点。它们的拟合结果相同。

::: proposition prop:rgl-fit-unique (拟合是唯一的)
设$\lambda > 0$。所有@eq:rgl-lasso的最小值点都有相同的拟合值$X \hat b$和相同的 1-范数。因此，向量$X^{\mathsf T} (y - X\hat b)/n$和集合$E = \{ j : \lvert x_j^{\mathsf T} (y - X\hat b) \rvert / n = \lambda \}$对所有最小值点都相同。
:::

::: proof
设$\hat b$和$\tilde b$是对应最小值$m$的最小值点，并假设$X\hat b \ne X\tilde b$。函数$u \mapsto \lVert y - u \rVert^2$是严格凸的，而$\lVert \cdot \rVert_1$是凸的。因此在中点$c = (\hat b + \tilde b)/2$处，
$$ F(c) < \frac12 F(\hat b) + \frac12 F(\tilde b) = m , $$
这是不可能的。因此，$X\hat b = X\tilde b$，两个二次部分相等，并且等式$F(\hat b) = F(\tilde b)$给出$\lVert \hat b \rVert_1 = \lVert \tilde b \rVert_1$。残差相同，协方差也相同，$E$也相同。
:::

::: lean prop:rgl-fit-unique
:::

由@eq:rgl-kkt可知，每个最小值点的每个非零系数的指标都属于$E$。系数本身可以不同：当两列相等时，把同一个系数按相同符号分配给这两列，得到的$F$相同。R. J. Tibshirani 证明，当各列处于一般位置时最小值点唯一；当$X$的元素服从连续分布时，这一条件以概率1成立[@tibshirani2013]。若$X$的秩为$p$，如葡萄酒数据的情形，则$F$的严格凸性直接说明最小值点唯一。

## 直线段

::: theorem thm:rgl-path-linear (路径是分段线性的) {lean="none: this library has only that the path is zero for large λ, not that it is piecewise linear"}
假设对于每一个$\lambda > 0$，@eq:rgl-lasso都有唯一的最小值点$\hat\beta_\lambda$。那么存在有限个结点$0 < \lambda_K < \dots < \lambda_1 = \lambda_{\max}$，使得$\lambda \mapsto \hat\beta_\lambda$在每两个相邻结点之间的区间上以及在$(0, \lambda_K]$上都是仿射的，并且对$\lambda \ge \lambda_{\max}$有$\hat\beta_\lambda = 0$。路径是连续的。
:::

::: proof
固定一个指标集合$A$，其列$X_A$线性无关，以及符号$s \in \{-1, 1\}^A$。对$\lambda > 0$，令$b(\lambda)$在$A$之外为0，并令
$$ b_A(\lambda) = (X_A^{\mathsf T} X_A)^{-1} \big( X_A^{\mathsf T} y - n\lambda s \big) $$ {#eq:rgl-piece}
在$A$中，这是关于$\lambda$的仿射函数，其残差$r(\lambda) = y - X_A b_A(\lambda)$也是仿射的。由构造可知$X_A^{\mathsf T} r(\lambda)/n = \lambda s$。因此，根据@eq:rgl-kkt，向量$b(\lambda)$恰好是极小化点，当且仅当$s_j b_j(\lambda) \ge 0$对$j \in A$成立，且$\lvert x_k^{\mathsf T} r(\lambda) \rvert / n \le \lambda$对$k \notin A$成立。这些是关于$\lambda$的仿射函数之间的有限个不等式。因此，集合$\Lambda(A, s)$——即这些不等式成立的$\lambda > 0$——是一个区间，在$(0, \infty)$中闭合，并且在此区间上$\hat\beta_\lambda = b(\lambda)$是仿射的。

每个$\lambda > 0$都属于某个$\Lambda(A, s)$。取$A$为$\hat\beta_\lambda$的支撑集，取$s$为其符号。假设对某个位于$A$中的$c \ne 0$，$X_A c = 0$成立。对于小的$\lvert t \rvert$，向量$\hat\beta_\lambda + tc$具有相同的拟合值和相同的符号，其 1-范数为$\lVert \hat\beta_\lambda \rVert_1 + t s^{\mathsf T} c$。最小值性质迫使$s^{\mathsf T} c = 0$，于是所有这些向量都是最小值点，与唯一性矛盾。因此$X_A$的列线性无关。

至多有$3^p$对$(A, s)$，它们的区间覆盖$(0, \infty)$。把这些区间的有限多个端点设为结点。相邻结点之间的区间内部不含端点，因此任何与该区间相交的$\Lambda(A, s)$都包含该区间，路径在此区间上是仿射的。在结点$\kappa$处，其右侧的区间包含于某个闭集$\Lambda(A, s)$，因此该闭集也包含$\kappa$，所以路径右连续。左连续同理。最后一条结论是@prop:rgl-lambda-max。
:::

在活动集为$A$、符号为$s$的一段上，@eq:rgl-piece表明系数随$\lambda$增大而以斜率$-n (X_A^{\mathsf T} X_A)^{-1} s$移动。当某个系数达到0，或者$A$之外的某个协方差达到$\pm\lambda$时，就会出现一个结点。

## 最小角度回归

该证明说明了如何沿路径前进。从$\lambda_{\max}$开始，此时$b = 0$，活动集为绝对值最大的协方差所对应的列。沿当前段移到下一个事件，更新$A$和$s$，然后重复。这就是 B. Efron、T. Hastie、I. Johnstone 和 R. Tibshirani 提出的带 lasso 修正的**最小角度回归**（LARS）[@efron2004]。在每一段上，所有活动协方差都保持等于$\pm\lambda$，因此拟合方向与各活动列成等角。

::: algorithm alg:rgl-lars (lasso 的最小角度回归)
输入：$X$，满足$n \ge p$且秩为$p$；响应为$y$。
1. $c \leftarrow X^{\mathsf T} y / n$，$\lambda \leftarrow \lVert c \rVert_\infty$，$b \leftarrow 0$，$A \leftarrow \{ j \}$为一个$j$带有$\lvert c_j \rvert = \lambda$，和$s_j \leftarrow \operatorname{sign} c_j$
2. 当$\lambda > 0$时：
3. | $d_A \leftarrow (X_A^{\mathsf T} X_A / n)^{-1} s$与$a \leftarrow X^{\mathsf T} X_A d_A / n$
4. | 对每个$k \notin A$：步长$\gamma_k$是满足$c_k - \gamma a_k = \pm(\lambda - \gamma)$的最小$\gamma \in (0, \lambda]$（如果存在）
5. | 对每个$j \in A$：步长$\gamma_j$为$-b_j/d_j$，且该值落在$(0, \lambda]$中
6. | $\gamma \leftarrow$取这些步长与$\lambda$中的最小值
7. | $b_A \leftarrow b_A + \gamma d_A$，$c \leftarrow c - \gamma a$和$\lambda \leftarrow \lambda - \gamma$
8. | 如果第4行中某个步长$\gamma_k$等于$\gamma$：将$k$加入$A$，并令$s_k \leftarrow \operatorname{sign} c_k$
9. | 如果第5行中某个步长$\gamma_j$等于$\gamma$：从$A$中移除$j$
10. 返回结点 $\lambda$ 和这些结点处的向量 $b$
:::

第3行给出该段的方向：由@eq:rgl-piece可知，$\lambda$每下降一单位，$b_A$移动$d_A$。第9行是 lasso 修正。没有这一行时，LARS 会保留每个进入的变量，从而给出不同的路径。方法`Lars`位于`examples/C5/shrink/lars.go`中，它用 LU 分解求解第3行的方程组；每一段需要$O(np)$次运算，另外再加一次求解。

## 葡萄酒的路径

@fig:rgl-lasso-path绘制了葡萄酒的路径。酒精在$\lambda_{\max} = 0.394$处进入，挥发酸为0.298，硫酸盐为0.1492。随后，总二氧化硫在0.0745处进入，氯化物在0.0717处进入，固定酸在0.0624处进入，pH在0.0571处进入。固定酸在0.0418处离开。游离二氧化硫在0.01435处进入，柠檬酸在0.0113处进入，残余糖在0.00859处进入。固定酸再次在0.00675处进入，密度最后在0.00148处进入。在$\lambda = 0$处，路径以最小二乘法结束。

::: figure fig:rgl-lasso-path {fig=c5-rgl-lasso-path width=0.9}
训练葡萄酒的 lasso 路径：十一个系数随$\lambda$从$\lambda_{\max} = 0.394$到$\lambda_{\max}/1000$的变化，横轴为对数刻度，向右递减。颜色与@fig:rgl-ridge-path一致。虚线标出$\lambda = 0.0298$。
:::

退出与回归显示，lasso 并非以固定顺序添加变量。固定酸度在氯化物之后进入，pH 次之。固定酸度与 pH 呈强负相关。当 pH 的系数增大时，pH 解释了部分原本由固定酸度所解释的内容，且固定酸度与残差的协方差降至 $\lambda$。从 @sec:rgl-coordinate 开始的坐标下降法与 LARS 在每一个结点处的值一致，误差在 $10^{-8}$ 内。

::: check chk:rgl-path
1. 各列已经标准化时，$\lambda_{\max}$告诉我们这些测量值与质量之间的相关性是怎样的？
2. 当$X$中有两列相同，且$\lambda < \lambda_{\max}$时，给出 lasso 的两个不同的极小值点。
3. 在$\lambda = 0.05$时，葡萄酒数据中有多少个非零系数？分别是哪些？
:::
