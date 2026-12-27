---
title: 外幂
---

@prop:wedge-top-forms的证明是将一个交替形式在基向量元组上的展开。同样地，对$k$的$F^n$向量进行$k < n$。如果$f$是交替的且$k$-线性的，并且$v_j = \sum_i a_{ij} e_i$对于$j = 1, \dots, k$，则
$$ f(v_1, \dots, v_k) = \sum_{i_1, \dots, i_k} a_{i_1 1} \cdots a_{i_k k} \, f(e_{i_1}, \dots, e_{i_k}) . $$
下标重复的项为0。在其余各项中，下标按某种顺序构成一个集合$S = \{s_1 < \dots < s_k\}$，而@prop:wedge-alternating-rules的第2部分改变一次符号，把它们排成递增顺序。把具有相同集合$S$的项合并。它们的系数相加，等于对$S$的所有排列带符号求和，也就是以$A = [v_1 \; \cdots \; v_k]$的行$s_1, \dots, s_k$为行的$k \times k$矩阵的行列式。我们把这个矩阵记为$A_S$。所以
$$ f(v_1, \dots, v_k) = \sum_{S} \det(A_S) \, f(e_{s_1}, \dots, e_{s_k}) , $$ {#eq:wedge-expand}
其中$S$遍历$\{1, \dots, n\}$的$k$元子集。交错映射由它在递增的基向量元组上的$\binom{n}{k}$个值确定。现在我们来构造这些值所在的空间。

::: definition def:wedge-exterior-power (外幂)
设$V$是域$F$上的向量空间，且$k \ge 1$。**外幂**$\Lambda^k V$是一个向量空间，带有一个交错$k$-线性的映射$V^k \to \Lambda^k V$，记作$(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$。它具有如下泛性质：对每个向量空间$W$和每个交错$k$-线性映射$f : V^k \to W$，恰好存在一个线性映射$L : \Lambda^k V \to W$，使得
$$ L(v_1 \wedge \dots \wedge v_k) = f(v_1, \dots, v_k) \quad \text{for all } v_1, \dots, v_k \in V . $$
我们规定$\Lambda^0 V = F$和$\Lambda^1 V = V$。$\Lambda^k V$的元素称为$k$-向量，元素$v_1 \wedge \dots \wedge v_k$称为$k$个向量的楔积。
:::

::: lean def:wedge-exterior-power
:::

如同@thm:tp-universal，两个外幂之间恰好有一个将楔积映到楔积的同构，因此我们可以说“外幂”。

::: proposition prop:wedge-construction ($\Lambda^k V$的构造) {lean="none: Mathlib builds the exterior power inside the exterior algebra, not as this quotient of the tensor power"}
设$A_k$是$V^{\otimes k} = V \otimes \dots \otimes V$中由张量$v_1 \otimes \dots \otimes v_k$张成的子空间，其中某些$i \ne j$满足$v_i = v_j$。商空间$V^{\otimes k} / A_k$中，把$v_1 \otimes \dots \otimes v_k$所在的类定义为$v_1 \wedge \dots \wedge v_k$，它就是$V$的外幂。
:::

::: proof
$(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$与商映射$\pi$的复合是$k$-线性的，并且是交错的，因为有两个相等因子的张量属于$A_k$。交错的$f$由张量积的万有性质给出线性映射$\tilde L$：从$V^{\otimes k}$出发。它在$A_k$的生成张量上为0，因此@thm:quo-universal在商空间上给出$L$。楔积张量张成商空间，所以$L$是唯一的。@exr:wedge-symmetric-construction对对称映射写出了同样的论证。
:::

楔积对每个向量是线性的，并且是交错的，因此@prop:wedge-alternating-rules的规则对它成立。特别地，$v \wedge u = -u \wedge v$和$v \wedge v = 0$成立，且线性相关向量的楔积为0。根据这些规则，每一组基向量的楔积是$0$或$\pm e_{s_1} \wedge \dots \wedge e_{s_k}$，其中$s_1 < \dots < s_k$。对集合$S = \{s_1 < \dots < s_k\}$，我们记
$$ e_S = e_{s_1} \wedge e_{s_2} \wedge \dots \wedge e_{s_k} , $$
并有$e_{\emptyset} = 1 \in \Lambda^0 V$。例如$e_3 \wedge e_1 \wedge e_2 = -e_1 \wedge e_3 \wedge e_2 = e_1 \wedge e_2 \wedge e_3$：把因子按递增顺序排好，再数交换的次数。

::: theorem thm:wedge-basis (外幂的基)
设$e_1, \dots, e_n$是$V$的基，$0 \le k \le n$。由$\binom{n}{k}$个元素$e_S$组成的集合，对应$\{1, \dots, n\}$的$k$元子集$S$，构成$\Lambda^k V$的基。因此$\dim \Lambda^k V = \binom{n}{k}$，且当$k > n$时$\Lambda^k V = 0$。在这组基下，设向量$v_1, \dots, v_k$的坐标矩阵为$A = [v_1 \; \cdots \; v_k]$，
$$ v_1 \wedge \dots \wedge v_k = \sum_{S} \det(A_S) \, e_S . $$ {#eq:wedge-coords}
:::

::: proof
映射$(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$是交错的，因此对它适用@eq:wedge-expand，其中包含$f(e_{s_1}, \dots, e_{s_k}) = e_S$。这得到@eq:wedge-coords。楔形覆盖了$\Lambda^k V$，且每个楔形都是$e_S$的组合，所以$e_S$张成。对于$k > n$，不存在$k$元素的子集，且$\Lambda^k V = 0$。

为了证明独立性，固定一个有$k$个元素的集合$T$。在行$T$上的子式$\det(A_T)$关于$v_1, \dots, v_k$是$k$-线性的且是交错的，因此它给出$\Lambda^k V$上的一个线性形式$L_T$。对于$v_j = e_{s_j}$，若$S = T$，则矩阵$A_T$是单位矩阵；若$S \ne T$，则它有一行全为零。所以$L_T(e_S)$对$S = T$取值为1，否则为0。若$\sum_S c_S e_S = 0$，应用$L_T$得到$c_T = 0$，对每个$T$都成立。
:::

::: lean thm:wedge-basis
:::

@eq:wedge-coords中的系数在$\mathbb{R}^n$中有明确意义。当$k = 2$时，$e_i \wedge e_j$的系数是$u_i v_j - u_j v_i$，即平面上向量$(u_i, u_j)$和$(v_i, v_j)$张成的平行四边形的有向面积。这个平行四边形，是向量$u$和$v$张成的平行四边形在坐标平面$i$和$j$上的投影（影子）。

::: example ex:wedge-r3 ($\mathbb{R}^3$中的一个楔积)
设$u = (1, 2, 0)$，$v = (0, 1, 3)$。矩阵$A = [u \; v]$的各行是$(1, 0)$、$(2, 1)$、$(0, 3)$，它的三个$2 \times 2$子式给出
$$ u \wedge v = \det \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix} e_1 \wedge e_2 + \det \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix} e_1 \wedge e_3 + \det \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix} e_2 \wedge e_3 = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3 . $$
@fig:wedge-projections展示了三个影子。@sec:wedge-volume表明平行四边形本身的面积是$\sqrt{1^2 + 3^2 + 6^2} = \sqrt{46}$。
:::

::: figure fig:wedge-projections {fig=a2-wedge-projections width=1}
$u = (1, 2, 0)$和$v = (0, 1, 3)$张成的平行四边形（虚线轮廓），以及它在三个坐标平面上的影子。这些影子的面积是1、3和6，即$u \wedge v$在$e_1 \wedge e_2$、$e_1 \wedge e_3$、$e_2 \wedge e_3$上的系数。
:::

各维数$\binom{n}{k}$组成帕斯卡三角形的一行，它们的和是$2^n$，即$\{1, \dots, n\}$的子集个数。@fig:wedge-subsets展示了$n = 3$的基。两端$\Lambda^0 V = F$和$\Lambda^n V$是一维直线。

::: figure fig:wedge-subsets {fig=a2-wedge-subsets width=1}
(a)$V = F^3$的基元素$e_S$，每个子集$S$（属于$\{1, 2, 3\}$）对应一个，按$S$的大小分行排列。当$T$比$S$多一个元素时，连接$e_S$与$e_T$。各行依次有$1, 3, 3, 1$个元素。(b) 当$n = 0, \dots, 6$时，各维数$\binom{n}{k}$；其中$n = 3$这一行就是(a)中的那一行，右边的数是它们的和$2^n$。
:::

::: pitfall pit:wedge-not-every (并非每个$k$-向量都是楔积)
$\Lambda^k V$的元素是若干楔积的和，不必是一个楔积。在$\Lambda^2 F^4$中，元素$e_1 \wedge e_2 + e_3 \wedge e_4$不是任何$u, v$的$u \wedge v$：@thm:wedge-decomposable给出了检验方法。当$k = 1$或$k = n - 1$时，每个元素都是楔积（@exr:wedge-n-minus-one）。
:::

::: check chk:wedge-powers
1. 将$(e_1 - e_3) \wedge (2e_1 + e_2 + e_3)$以$\Lambda^2 F^3$的基$e_1 \wedge e_2$、$e_1 \wedge e_3$、$e_2 \wedge e_3$表示。
2. 当$k = 0, \dots, 5$时，$\Lambda^k F^5$的维数分别是多少？
3. 把$e_4 \wedge e_2 \wedge e_1 \wedge e_3$写成$\pm e_1 \wedge e_2 \wedge e_3 \wedge e_4$。
:::
