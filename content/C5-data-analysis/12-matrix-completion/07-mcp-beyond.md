---
title: 超越补全
---

核范数还能把低秩矩阵与大幅误差区分开来。本节陈述这一结果，并介绍继续深入的方法和文献。

## 低秩加稀疏

传感器失效或像素饱和，会让某个条目出现很大的错误。正如@sec:eym-beyond所示，这样一个条目就可能让主成分偏离很远。假设$M = L_0 + S_0$，其中$L_0$是低秩部分，$S_0$是稀疏部分，而我们既不知道错误的位置，也不知道错误的数值。**鲁棒主成分分析**（简称**鲁棒PCA**）从$M$中恢复出$L_0$和$S_0$。主成分追踪法求解
$$ \text{minimize } \lVert L \rVert_* + \lambda \lVert S \rVert_1 \quad \text{subject to} \quad L + S = M , $$ {#eq:mcp-pcp}
其中$\lVert S \rVert_1 = \sum_{ij} |S_{ij}|$。这两个范数分别是秩和非零元素个数的凸替代。

这个问题不只是补全：补全时知道哪些条目缺失，而这里的错误条目是未知的。一个既低秩又稀疏的矩阵，比如$e_1 e_1^{\mathsf T}$，可以有两种分解方式，所以又需要不相干性。下一个结果出自 Candès、Li、Ma 和 Wright，我们直接陈述，不加证明。

::: proposition prop:mcp-rpca (主成分追踪法的精确恢复) {lean="none: the proof of Candes, Li, Ma and Wright builds a dual certificate by golfing with concentration inequalities for random matrices, which Mathlib does not have"}
设$L_0 \in \mathbb{R}^{n \times n}$的秩为$r$，其紧凑奇异值分解为$U \Sigma V^{\mathsf T}$，列空间和行空间的相干性分别至多为$\mu$和$\lVert U V^{\mathsf T} \rVert_\infty \le \sqrt{\mu r} / n$。设$S_0$的支持集从$s$个位置的集合中均匀选取，符号预先固定或是随机的。存在常数$c, \rho_r, \rho_s > 0$，使得当$r \le \rho_r n \mu^{-1} (\log n)^{-2}$且$s \le \rho_s n^2$时，以至少$1 - c n^{-10}$的概率，@eq:mcp-pcp在$\lambda = 1 / \sqrt n$下的唯一解是$(L_0, S_0)$[@candes2011]。
:::

$\lambda$的值不需要调整，而且可以有固定比例的条目出错。这个问题用交替方向乘子法@def:prox-admm求解。记乘子为$W$，步长为$\rho > 0$，一轮迭代为
$$ L \leftarrow \mathcal{D}_{1/\rho}(M - S + W / \rho) , \qquad S \leftarrow S_{\lambda / \rho}(M - L + W / \rho) , \qquad W \leftarrow W + \rho (M - L - S) , $$
其中对$L$的奇异值做阈值处理，对$S$的各个元素做阈值处理。包`complete`中的函数`RPCA`使用$\rho = n^2 / (4 \lVert M \rVert_1)$，在$\lVert M - L - S \rVert_F \le 10^{-7} \lVert M \rVert_F$时停止。

@fig:mcp-rpca展示了一个模拟例子。$L_0 = A B^{\mathsf T}$是秩为 2 的$30 \times 30$，$A$和$B$的元素都是标准正态随机数，种子为 21。$S_0$的每个元素以概率$0.1$取$\pm 10$，由种子 22 的均匀随机数生成，共有 86 个错误条目。经过 41 轮后，两个部分的相对误差都低于$10^{-6}$，$L$的秩为 2，$S$的支持集与$S_0$相同。当概率为$0.15$时，有 143 个错误条目。该方法仍能找到两个部分，相对误差都低于$10^{-5}$，但需要 629 轮。

::: figure fig:mcp-rpca {fig=c5-mcp-rpca width=0.95}
模拟鲁棒主成分分析：$M = L_0 + S_0$，其中$L_0$的秩为 2，$S_0$中有 86 个元素等于$\pm 10$；$L$和$S$是主成分追踪法得到的两个部分。蓝色表示正值，橙色表示负值。
:::

## 其他方向

本章的掩码以完全随机的方式隐藏条目。电影评分服务的评分并非如此，因为用户只会对预期会喜欢的影片进行评分。因此，评分在@def:dmx-missing-mechanisms的意义上并非完全随机缺失，均匀模型@thm:mcp-recovery不成立。一个关于条目被观测概率的模型可以对样本进行加权，从而部分纠正偏差。

非负矩阵分解把一个非负矩阵写成$W H$，其中$W \ge 0$且$H \ge 0$按元素成立。在图像中，$W$的列表示部件，例如笔画，而不是主成分中那样带正负号的模式。这个约束使问题更难，本章中的凸松弛方法都不适用。

《机器学习的数学》这一卷将分解视为会学习的模型，并探讨在无惩罚项的情况下，对 $U V^{\mathsf T}$ 做梯度下降何时更偏好低核范数的解。《随机数值线性代数》这一卷用 @prop:svdc-randomized 的随机 SVD [@halko2011] 替换 soft-impute 每一步中的完整 SVD。该方法只需要与 $P_\Omega(Y) + P_{\Omega^\perp}(Z) = P_\Omega(Y - Z) + Z$ 做乘积，即一个稀疏矩阵加上 $Z$ 的因子。

::: check chk:mcp-beyond
1. 为什么主成分追踪法不能区分$L_0 = e_1 e_1^{\mathsf T}$、$S_0 = 0$与$L_0 = 0$、$S_0 = e_1 e_1^{\mathsf T}$？
2. 关于$S$的这一步，会对绝对值小于$\lambda / \rho$的$M - L + W / \rho$的每个元素做什么？
3. @fig:mcp-rpca中$S_0$的每个元素以概率$0.1$出错。你期望有多少个错误元素，实际又有多少个？
:::
