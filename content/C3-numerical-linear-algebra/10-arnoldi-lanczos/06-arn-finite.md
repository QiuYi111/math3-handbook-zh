---
title: 浮点运算中的兰茨科斯法
---

三项递推关系仅将每个新向量与前两个向量正交化，其余向量在精确算术下与其正交。在浮点运算中，这种情况会失效。帕伊的博士论文@paige1971表明，正交性损失遵循一个明确的规律，且该方法仍具有实用性。本节中$\varepsilon_{\mathrm{mach}} = 2^{-52}$表示机器精度。

## 正交性的丧失

@fig:arn-orthogonality对$A = \operatorname{diag}(1, \dots, 100)$从全1向量出发运行普通的兰茨科斯迭代。正交性损失$\max_{i \le k} \lvert v_i^{\mathsf T} v_{k + 1} \rvert$从接近$10^{-16}$处开始，在$k = 62$处超过$10^{-8}$，在$k = 78$处超过$10^{-2}$。完全重正交化时，它保持在$10^{-15}$以下。这种损失不是舍入误差的缓慢漂移：它始于最大瑞茨值收敛之时，并沿着该瑞茨向量的方向。

::: figure fig:arn-orthogonality {fig=c3-arn-orthogonality width=0.85}
$A = \operatorname{diag}(1, \dots, 100)$在浮点运算中从全1向量运行普通兰茨科斯法，$k = 10, \dots, 80$，采用对数坐标。最大瑞茨对$(\theta_1, y_1)$的残差$\beta_k \lvert s_{k1} \rvert$下降，分量$\lvert y_1^{\mathsf T} v_{k + 1} \rvert$随之上升，犹如镜像，正交性损失紧随其后（虚线）。水平虚线是完全重正交化时的损失。
:::

## 帕吉定理

兰兰分析了计算出的数值。下面的常数$c$随着$n$和$k$缓慢增长，我们忽略阶为$\varepsilon_{\mathrm{mach}}^{2}$的项。

::: theorem thm:arn-paige (帕吉)
让@def:arn-lanczos的兰茨科斯过程在浮点运算中运行$k$步，设$\alpha_j$、$\beta_j$、$v_j$和$T_k$为计算得到的数值、向量和矩阵。则

1. $A V_k = V_k T_k + \beta_k v_{k + 1} e_k^{\mathsf T} + F_k$与$\lVert F_k \rVert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert$；
2. $\bigl\lvert \lVert v_j \rVert - 1 \bigr\rvert \le c \, \varepsilon_{\mathrm{mach}}$ 和 $\beta_j \lvert v_j^{\mathsf T} v_{j + 1} \rvert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert$ 对每个 $j \le k$；
3. 若$T_k s_i = \theta_i s_i$与$\lVert s_i \rVert = 1$、$s_{ki} = e_k^{\mathsf T} s_i$及$y_i = V_k s_i$，则
$$ \beta_k \, s_{ki} \; y_i^{\mathsf T} v_{k + 1} = -\gamma_{ii} , \qquad \lvert \gamma_{ii} \rvert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert . $$ {#eq:arn-paige}
:::

第1部分和第2部分来自对每一步的舍入误差分析，风格如同第2章。第2部分是局部正交性：每个向量在舍入误差下与前一个向量正交。我们从第1部分和第2部分推导出第3部分所涉及的恒等式。

::: proof
令$T = T_k$，$V = V_k$，$V^{\mathsf T} V = I + E + R + R^{\mathsf T}$，其中$E$是对角矩阵，$R$是严格上三角矩阵。将第1部分左乘$V^{\mathsf T}$。矩阵$V^{\mathsf T} A V$是对称的，所以等于它的转置，并且
$$ T V^{\mathsf T} V - V^{\mathsf T} V T = \beta_k \bigl( V^{\mathsf T} v_{k + 1} e_k^{\mathsf T} - e_k v_{k + 1}^{\mathsf T} V \bigr) + V^{\mathsf T} F_k - F_k^{\mathsf T} V . $$
设$X = T R - R T$。由@exr:arn-paige-identity，$X$是上三角矩阵，且$T R^{\mathsf T} - R^{\mathsf T} T = -X^{\mathsf T}$。右边第一项是上三角矩阵，第二项是下三角矩阵。因此比较两边的严格上三角部分，得到
$$ X = \beta_k V^{\mathsf T} v_{k + 1} e_k^{\mathsf T} + G , $$
其中$G$是上三角矩阵。$G$的元素来自$F_k$、$E$和数$\beta_j v_j^{\mathsf T} v_{j + 1}$，Paige还证明$T$的元素至多是$\lVert A \rVert$的一个不大的倍数。因此由第1、2部分，$G$的每个元素至多是$\varepsilon_{\mathrm{mach}} \lVert A \rVert$的某个倍数。

由@exr:arn-paige-identity，$s_i^{\mathsf T} X s_i = 0$。把$X$的方程左乘$s_i^{\mathsf T}$、右乘$s_i$，得到$0 = \beta_k (y_i^{\mathsf T} v_{k + 1}) s_{ki} + s_i^{\mathsf T} G s_i$，即@eq:arn-paige，其中$\gamma_{ii} = s_i^{\mathsf T} G s_i$。
:::

由@prop:arn-residual，$\beta_k \lvert s_{ki} \rvert$就是瑞茨对$(\theta_i, y_i)$的残差（相差舍入误差）。所以@eq:arn-paige说明：残差乘以$v_{k + 1}$沿$y_i$的分量，其量级为$\varepsilon_{\mathrm{mach}} \lVert A \rVert$。因此，新向量一旦残差变小，就获得了沿某瑞茨向量的分量。在@fig:arn-orthogonality中，对每个$k$，该乘积保持在$10^{-16}$与$6 \cdot 10^{-16}$之间，低于$\varepsilon_{\mathrm{mach}} \lVert A \rVert = 2.2 \cdot 10^{-14}$。正交性损失与收敛同时发生。

## 幽灵特征值

当$v_{k + 1}$沿已收敛的瑞茨向量$y_1 \approx u_1$有较大分量时，过程就好像有一个带$u_1$方向分量的新起始向量，于是又会找到$\lambda_1$。某个瑞茨值收敛到此前已有瑞茨值收敛过的特征值，这样的值称为**幽灵特征值**。在精确算术中这不可能发生。空间$\mathcal{K}_k$中每个特征子空间只保留一个方向，由交错性质，第$i$个瑞茨值至多是$v_1$所见的第$i$个不同特征值，所以$\theta_2$始终低于$\lambda_2$。

@fig:arn-ghosts显示了阶为30的Strakoš对角矩阵的幽灵特征值，其对角元为
$$ \lambda_i = 0.1 + \frac{i - 1}{29} (100 - 0.1) \, 0.9^{30 - i} , \qquad i = 1, \dots, 30 . $$
它的特征值在接近 0.1 时密集，在接近 100 时彼此相距较远。在精确算术中，该过程在 $k = 30$ 结束，此时为 $\beta_{30} = 0$。在浮点运算中，$\beta_{30}$ 不为零，过程持续进行。在 $k = 30$ 时，有两个广义特征值距离 100 不超过 $10^{-8}$；在 $k = 50$ 时有三个；在 $k = 60$ 时有四个；在 $k = 80$ 时有五个。

::: figure fig:arn-ghosts {fig=c3-arn-ghosts width=0.85}
兰兰在浮点数下对斯特拉科什的对角矩阵使用普通 Lanczos 过程，从全 1 向量出发，$n = 30$对应$k = 1, \dots, 80$，得到大于 60 的 Ritz 值。线条表示特征值：65.39、75.44、86.91 和 100。每个收敛的特征值依次重复出现。在$k = 80$时，四个最大的特征值在$10^{-8}$内分别有 4 个、4 个、5 个和 5 个副本，这些数字写在右侧。
:::

幽灵值不会使特征值出错。Paige [@paige1980] 证明，当 Ritz 值对应的$\beta_k \lvert s_{ki} \rvert$很小时，它就接近$A$的一个特征值，即使正交性已丢失也是如此。Greenbaum 证明，计算得到的$T_k$是某个更大矩阵的精确 Lanczos 矩阵，该大矩阵的特征值位于$A$的特征值附近的某个小区间内 [@greenbaum1997]。但幽灵值会浪费步骤，并掩盖重数：仅凭 Ritz 值，我们无法区分幽灵值与真正的二重特征值，需要做更多工作。

## 重正交化

有三种解决办法。它们的不同在于保持正交的对象不同，代价也不同。

- 完全重正交化将$w$与所有之前的向量正交化，就像 Arnoldi 过程那样。经过两遍 Gram-Schmidt，它使$\lVert V_k^{\mathsf T} V_k - I \rVert$接近$\varepsilon_{\mathrm{mach}}$，代价约为$4 n k^{2}$次浮点运算（两遍$2 n k^{2}$），并且需要存储$V_k$的@sec:arn-arnoldi。
- **选择性重正交化**由 Parlett 和 Scott 提出 [@parlettscott1979]。它把$w$只与已收敛的 Ritz 向量（即满足$\beta_k \lvert s_{ki} \rvert \le \sqrt{\varepsilon_{\mathrm{mach}}} \lVert T_k \rVert$的那些向量）正交化。由@eq:arn-paige可知，新向量只可能在这些方向上失去正交性。Ritz 向量只在收敛时才被构造。
- 部分重正交化由 Simon 提出 [@simon1984]。它用由@thm:arn-paige第 1 部分导出的递推关系来估计内积$v_i^{\mathsf T} v_{k + 1}$。当某个估计值超过$\sqrt{\varepsilon_{\mathrm{mach}}}$时，它就与之前的 Lanczos 向量正交化。Simon 证明了这种半正交性已经足够：此时 Ritz 值的精度与完全重正交化时相同。

函数`Lanczos`有`None`、`Full`和`Selective`三种模式。测试`TestDiagHundred`在$\operatorname{diag}(1, \dots, 100)$上运行 99 步，从全 1 向量出发。在`None`模式下，$V^{\mathsf T} V - I$的最大元素超过 0.1；在`Full`模式下，它低于$10^{-13}$；在`Selective`模式下，它低于$10^{-6}$。每个新向量都与已收敛的 Ritz 向量正交化。@exr:arn-compute-laplacian比较了 5 点矩阵上的这几种模式。

::: check chk:arn-finite
1. 经过$k$步后，一个 Ritz 对具有残差$10^{-10}$，并且$\lVert A \rVert = 8$。由@eq:arn-paige，取$c = 1$，$v_{k + 1}$沿其 Ritz 向量的分量最多能有多大？
2. 为什么精确算术中不会出现幽灵特征值？
3. 为何选择性重正交化所需的向量少于完全重正交化？
:::
