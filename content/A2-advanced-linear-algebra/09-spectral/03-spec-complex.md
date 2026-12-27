---
title: 复谱定理
---

我们现在证明@sec:spec-normal中的条件$T^*T = TT^*$也是充分的。该证明将施图尔定理与一个关于三角矩阵的事实结合起来。

## 三角矩阵与正规矩阵

::: lemma lem:spec-triangular-normal (三角正规矩阵)
一个上三角矩阵若为正规矩阵，则它是对角矩阵。
:::

::: proof
设$T = (t_{jk})$为上三角的正规矩阵，阶数为$n$，$e_1, \dots, e_n$为标准基。$T$的第一列是$t_{11}e_1$，$T^*$的第一列由$T$第一行的共轭元素组成。由范数检验（@prop:spec-normal-norm），
$$ |t_{11}|^2 = \lVert Te_1 \rVert^2 = \lVert T^*e_1 \rVert^2 = |t_{11}|^2 + |t_{12}|^2 + \dots + |t_{1n}|^2 . $$
所以$t_{12} = \dots = t_{1n} = 0$。现在$T$的第二列是$t_{22}e_2$，对$e_2$作同样的比较可得$t_{23} = \dots = t_{2n} = 0$。逐行继续。
:::

::: lean lem:spec-triangular-normal
:::

## 定理

::: theorem thm:spec-complex (复谱定理)
设$T$是有限维复内积空间$V$上的一个算子。下列条件等价：

1. $T$是正规的；
2. $V$有一个由$T$的特征向量构成的正交归一基；
3. $T$在某个标准正交基下的矩阵是对角矩阵。

对于矩阵：$A$是正规矩阵当且仅当$A = UDU^*$，其中$U$是酉矩阵且$D$是对角矩阵。
:::

::: proof
命题2和3是同一回事。如@sec:spec-normal开头所述，命题3推出命题1：在标准正交基下，$T^*$的矩阵是共轭转置$\overline{D}$，且$\overline{D}D = D\overline{D}$。现在设$T$是正规的。由舒尔定理（@thm:spec-schur），$T$在某个标准正交基下的矩阵$A$是上三角的。在标准正交基下，$T^*$的矩阵是$A^*$，所以$A^*A = AA^*$。由@lem:spec-triangular-normal可知，$A$是对角矩阵。
:::

::: lean thm:spec-complex
:::

A1卷证明了该定理的实数形式（@thm:spectral-real）：实矩阵有实特征向量构成的标准正交基，当且仅当它是对称矩阵。实对称矩阵是自伴的，所以其特征值都是实数。于是各实特征空间合起来生成整个空间，再由复谱定理即可得到实数形式的结论。

::: example ex:spec-complex-2 (一个既非厄米矩阵也非酉矩阵的正规矩阵)
设$T = \begin{pmatrix} 2 & i \\ i & 2 \end{pmatrix}$。则$T^* = \begin{pmatrix} 2 & -i \\ -i & 2 \end{pmatrix}$，且$T^*T = TT^* = 5I$。所以$T$是正规的。由于$T(1, 1) = (2 + i)(1, 1)$和$T(1, -1) = (2 - i)(1, -1)$，
$$ T = UDU^*, \qquad U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 2 + i & 0 \\ 0 & 2 - i \end{pmatrix} . $$
两个特征值不是实数，所以$T$不是自伴矩阵。它们的模不等于1，所以$T$不是酉矩阵。
:::

## 谱分解

设$\lambda_1, \dots, \lambda_m$是正规算子$T$的互异特征值，对应的特征空间为$E_1, \dots, E_m$。由@prop:spec-normal-eigen可知，这些特征空间两两正交；由@thm:spec-complex可知，它们的直和是$V$。设$P_k$是到$E_k$上的正交投影。则
$$ T = \lambda_1P_1 + \dots + \lambda_mP_m, \qquad P_1 + \dots + P_m = I, \qquad P_jP_k = 0 \text{ for } j \neq k . $$ {#eq:spec-decomposition}
这是$T$的谱分解。它分三步作用于一个向量：把$v$分解为它在各特征空间中的部分$P_kv$；把每个部分乘以对应的特征值；然后相加。@fig:spec-projections展示了这三步。

::: figure fig:spec-projections {fig=a2-spec-projections width=0.7}
$T = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$的谱分解$T = 3P_1 + P_2$。向量$v = (1.6, 0.4)$分解为特征值3的特征直线上的$P_1v = (1, 1)$和特征值1的特征直线上的$P_2v = (0.6, -0.6)$。彩色的向量$Tv = 3P_1v + P_2v = (3.6, 2.4)$是放大后各部分之和。
:::

乘积$P_jP_k = 0$使幂运算变得简单：$T^2 = \sum \lambda_k^2P_k$，以及$p(T) = \sum p(\lambda_k)P_k$适用于每一个多项式$p$。对于定义在特征值上的任意函数$f$，我们可以定义$f(T) = \sum f(\lambda_k)P_k$。@sec:spec-positive使用了$f(x) = \sqrt x$。

现在，特征值可以说明正规算子的类型。由@eq:spec-decomposition可知$T^* = \sum \overline{\lambda_k}P_k$和$T^*T = \sum |\lambda_k|^2P_k$。所以，正规算子是自伴的，当且仅当其特征值都是实数；是斜自伴的，当且仅当其特征值都是纯虚数；是酉的，当且仅当其特征值都在单位圆上。

## 正规算子的数值域

设$T$是正规的，$e_1, \dots, e_n$是其特征向量构成的标准正交基，$Te_k = \lambda_ke_k$。对单位向量$v = \sum c_ke_k$，
$$ \langle v, Tv \rangle = \sum_k |c_k|^2\lambda_k, \qquad \sum_k |c_k|^2 = 1 . $$
这是以$|c_k|^2$为权重的特征值的加权平均。因此，@sec:cip-self-adjoint的数值域$W(T)$是以特征值为顶点的凸多边形。对非正规算子，数值域会更大，如@fig:spec-numerical-range所示。

::: figure fig:spec-numerical-range {fig=a2-spec-numerical-range width=0.95}
两个四阶矩阵，特征值相同（用点标出）。左图：$T_1$是正规的，其数值域是以这些特征值为顶点的多边形。右图：$T_2$是上三角矩阵，对角线上方有一个元素0.8，其数值域是包围同一多边形的更大凸区域（虚线）。
:::

::: check chk:spec-complex
矩阵$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$是正规的。求一个酉矩阵$U$和一个对角矩阵$D$，使得$A = UDU^*$成立。
:::
