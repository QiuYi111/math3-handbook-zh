---
title: 同一个导出范畴中的两个代数
---

## 排成一行的三个顶点

设$k$是域。设$R$是$k$上的上三角$3 \times 3$矩阵环，矩阵单位$e_{ij}$满足$i \leq j$。左$R$-模$M$是空间$M_i = e_{ii}M$的直和，而$e_{12}$和$e_{23}$作为线性映射作用
$$ M_3 \to M_2 \to M_1 . $$ {#eq:tdrf-row}
所以$R$是两个箭头排成一行的路径代数，其模是这个有向图（@prop:lmod-quiver-modules）的表示。

$e_{13}r$与$re_{13}$都是$e_{13}$的倍数。所以$ke_{13}$是一个理想，且
$$ S = R/ke_{13} $$ {#eq:tdrf-relation}
是一个维数为$5$的代数。由于$e_{13} = e_{12}e_{23}$，左$S$-模就是一行@eq:tdrf-row，其中复合为$0$。

::: example ex:tdrf-opening (模与全局维数)
对$1 \leq i \leq j \leq 3$，令$[i, j]$为$R$-模：$i, \dots, j$处为$k$，其余处为$0$，其中$k$之间的映射为$1$。这六个模是有限维不可分解$R$-模。投射模$P_j = Re_{jj}$是$[1, j]$，所以$P_1 \subset P_2 \subset P_3$⊂$[i, j] = P_j/P_{i-1}$，且$P_0 = 0$。

对于每一个$R$-模$M$，序列
$$ 0 \to P_1 \otimes_k M_2 \oplus P_2 \otimes_k M_3 \to \bigoplus_{i=1}^{3} P_i \otimes_k M_i \to M \to 0 , \qquad x \otimes m \mapsto xe_{i,i+1} \otimes m - x \otimes e_{i,i+1}m , $$ {#eq:tdrf-standard}
正合，首项含$x \in P_i$和$m \in M_{i+1}$。因此$\operatorname{gl.dim} R = 1$。模$[2, 2] = P_2/P_1$不是投射的。

在$S$上，所有这些模都是左模，除了$[1, 3]$。投射模是$S_1 = [1, 1]$、$[1, 2]$和$[2, 3]$。单模$S_3 = [3, 3]$有极小分解
$$ 0 \to [1, 1] \to [1, 2] \to [2, 3] \to S_3 \to 0 . $$ {#eq:tdrf-relation-resolution}
所以$\operatorname{Ext}^2_S(S_3, S_1) = k$。另外两个单模的投射维数分别为$0$和$1$。每个模都有半单层构成的有限滤过，因此$\operatorname{gl.dim} S = 2$。
:::

由@prop:exto-morita，$R$-模与$S$-模之间不存在等价。导出范畴的等价必须把某些模映为复形。

## 一个函子必须做什么

一个加法函子$F\colon \mathcal{A} \to \mathcal{B}$作用于复形和同伦类。只有它保持无环复形，也就是正合时，它才能不加修正地作用于导出范畴。我们找一个最好的替代函子。对性质良好的模$T$，把它用于$F = \operatorname{Hom}_R(T, -)$。所得的值是$T$的自同态环上的模。不止一个上同调群的复形$\mathbf{R}F(A)$，正是阿贝尔范畴里所缺的东西。

开头问题的答案在第13.7节。在那里，$T$是六个模中三个的直和，它的自同态环是$S$但乘法顺序颠倒，而$\mathbf{R}F$是一个等价$\mathsf{D}(R) \to \mathsf{D}(S)$。

::: check chk:tdrf-opening
1. 对$[i, j] = [1, 2]$以及所有$[i', j']$，求$\dim \operatorname{Hom}_R([i, j], [i', j'])$。
2. $\operatorname{Hom}_R(P_j, -)$是否正合？$\operatorname{Hom}_R(P_j, M)$是什么？
3. 验证@eq:tdrf-standard在顶点$1$处的维度是否匹配。
:::
