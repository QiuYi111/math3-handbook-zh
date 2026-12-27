---
title: 核主成分分析
---

第三章用Gram矩阵$X_c X_c^{\mathsf T}$（@prop:eym-gram-trick）求出了中心化数据的主成分。核技巧可以在没有标签的情况下，在特征空间中求主成分。

## 在特征空间中进行中心化

设$\varphi$是核$k$到内积空间的特征映射，例如$\varphi(x) = k(\cdot, x)$到$\mathcal{H}_k$。设$\bar\varphi = \frac1n \sum_i \varphi(x_i)$为均值特征，$\tilde\varphi_i = \varphi(x_i) - \bar\varphi$为中心化特征。设$J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$，即第一章中的中心化矩阵。

::: definition def:krn-kpca (核主成分分析)
设$K$为$x_1, \dots, x_n$的格拉姆矩阵，并设$K_c = J K J$。设$K_c = \sum_j \mu_j u_j u_j^{\mathsf T}$，其中$\mu_1 \ge \mu_2 \ge \dots \ge 0$，且$u_j$是正交归一的。**核主成分分析**给出点$i$在主成分$j$上的得分$t_{ij} = \sqrt{\mu_j} \, u_{ij}$，其中$j$满足$\mu_j > 0$。
:::

::: lean def:krn-kpca
:::

::: proposition prop:krn-centring (特征空间中的主成分)
1. $(K_c)_{il} = \langle \tilde\varphi_i, \tilde\varphi_l \rangle$，所以 $K_c$是半正定的。
2. 对于$\mu_j > 0$设$v_j = \mu_j^{-1/2} \sum_i u_{ij} \tilde\varphi_i$。$v_j$是正交归一的，$\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = \mu_j v_j$，且$\langle \tilde\varphi_i, v_j \rangle = t_{ij}$。
:::

::: proof
第一部分，展开$\langle \varphi(x_i) - \bar\varphi, \varphi(x_l) - \bar\varphi \rangle$。它等于$K_{il} - r_i - r_l + r$，其中行均值为$r_i = \frac1n \sum_s K_{is}$，这些行均值的均值是$r$，这就是条目$(J K J)_{il}$。由@prop:krn-closure的第一部分可知，向量的Gram矩阵是半正定的。

第二部分，对$c \in \mathbb{R}^n$设$T c = \sum_i c_i \tilde\varphi_i$，设$T^{\mathsf T} v$为分量为$\langle \tilde\varphi_i, v \rangle$的向量。第一部分说明$T^{\mathsf T} T = K_c$，且$v_j = \mu_j^{-1/2} T u_j$。于是$\langle v_j, v_l \rangle = (\mu_j \mu_l)^{-1/2} u_j^{\mathsf T} K_c u_l$，它在$j = l$时为1，否则为0。接着，$T^{\mathsf T} v_j = \mu_j^{-1/2} K_c u_j = \sqrt{\mu_j} \, u_j$是得分向量。最后，$\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = T T^{\mathsf T} v_j = \sqrt{\mu_j} \, T u_j = \mu_j v_j$。
:::

::: lean prop:krn-centring
:::

所以$v_j$是映射$v \mapsto \sum_i \langle \tilde\varphi_i, v \rangle \tilde\varphi_i$的特征向量，该映射为$n$乘以中心化特征的协方差，特征值为$\mu_j$。这就是@alg:eym-pca中的特征空间主成分分析，计算时不需要特征本身。总方差为$\operatorname{tr} K_c / n$，主成分$j$解释的份额为$\mu_j / \operatorname{tr} K_c$。对新点$x$，得分为$\langle \varphi(x) - \bar\varphi, v_j \rangle$，它是$k(x, x_i)$的组合。

::: algorithm alg:krn-kpca (核主成分分析)
输入：Gram矩阵$K$，主成分个数$q$。
1. $r_i \leftarrow \frac1n \sum_l K_{il}$, $\; r \leftarrow \frac1n \sum_i r_i$, $\; (K_c)_{il} \leftarrow K_{il} - r_i - r_l + r$
2. $(\mu_j, u_j) \leftarrow$求$K_c$的$q$个最大特征对，每个$u_j$中绝对值最大的分量为正
3. 返回 $\mu_1, \dots, \mu_q$ 和分数 $t_{ij} = \sqrt{\mu_j} \, u_{ij}$
:::

包`kernel`中的函数`KPCA`按第1章的雅可比特征求解器实现该算法。

## 展开了的环

@fig:krn-kpca把算法应用于环的300个点，不使用它们的标签。使用宽度为1的高斯核，最大的特征值为$\mu_1 = 41.64$、$\mu_2 = 34.55$和$\mu_3 = 28.66$，第一主成分解释了$\operatorname{tr} K_c$的16.7%。第一个得分在内环上位于$[0.036, 0.588]$，在外环上位于$[-0.441, -0.279]$。因此，一个得分的符号就能分开两个环，而普通主成分做不到这一点：它们只是平面的旋转。宽度为3时，核在更粗的尺度上看环，前两个得分把它们重新画成两个圆。

::: figure fig:krn-kpca {fig=c5-krn-kpca width=0.95}
模拟环的300个点在前两个核主成分上的分布，内环实心，外环空心。标签未被使用。（a）宽度为1的高斯核：第一主成分在整个内环上为正，在整个外环上为负，外环形成一个细长的环。（b）宽度为3：外环形成一个大圆，内环在其内部形成一个小圆。
:::

特征的组合未必是某个点的特征。寻找满足$\varphi(z)$在它附近的点$z$，这就是原像问题，它在用核主成分分析去除噪声时出现。

::: check chk:krn-kpca
1. 证明$K_c \mathbf{1} = 0$。这说明每个主成分的得分的均值是多少？
2. 对于线性核，核主成分与第三章的主成分有何不同？
3. 宽度为1时，前两个特征值是41.64和34.55。若第一个解释16.7%，它们共同解释了$\operatorname{tr} K_c$的多少份额？
:::
