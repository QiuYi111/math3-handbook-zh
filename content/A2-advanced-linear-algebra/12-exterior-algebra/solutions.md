---
title: 答案与解法
---

## 自我检测

::: answer chk:wedge-multilinear
1. 两者都是交错的。三重积是$\det[u \; v \; w]$，当两个向量相等时它为0，并且$u \times u = 0$由@def:cross-product给出。
2. $f(e_3, e_1, e_2) = 2$，因为循环$(1\,2\,3) \mapsto (3\,1\,2)$需要两次交换。$f(e_1 + e_2, e_2, e_3) = f(e_1, e_2, e_3) + f(e_2, e_2, e_3) = 2 + 0 = 2$。
3. 所有三线性形式：$2^3 = 8$。交错形式：0，因为$F^2$中的三个向量总是线性相关的。
:::

::: answer chk:wedge-powers
1. $e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + e_2 \wedge e_3$。项$-2\, e_3 \wedge e_1$变成$+2\, e_1 \wedge e_3$，而$-e_3 \wedge e_2$变成$e_2 \wedge e_3$。
2. $1, 5, 10, 10, 5, 1$.
3. $+e_1 \wedge e_2 \wedge e_3 \wedge e_4$：在次序$4, 2, 1, 3$中，四对$(4, 2)$、$(4, 1)$、$(4, 3)$和$(2, 1)$的顺序是乱的，所以需要四次交换才能排好序。
:::

::: answer chk:wedge-determinant
1. $T e_1 = e_1$和$T e_2 = e_1 + 2 e_2$，所以$T e_1 \wedge T e_2 = 2\, e_1 \wedge e_2$和$\det T = 2$。
2. $C_2(A)$是$3 \times 3$矩阵，而$C_3(A)$是$1 \times 1$矩阵$[\det A]$。
3. $A$在列$\{1, 2\}$、$\{1, 3\}$、$\{2, 3\}$上的$2 \times 2$阶子式分别是$1$、$1$和$-1$，而$B = A^{\mathsf T}$在相同的行上的子式与它们相等。所以$\det(AB) = 1 + 1 + 1 = 3$。直接计算可知，$AA^{\mathsf T} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$的行列式为3。
:::

::: answer chk:wedge-algebra
1. $e_1 \wedge e_2 \wedge e_3 + e_2 \wedge e_3 \wedge e_4$，因为$e_4 \wedge e_2 \wedge e_3$需要两次交换。
2. 三对$(2, 1)$、$(4, 1)$和$(4, 3)$的顺序是乱的，所以$e_{\{2, 4\}} \wedge e_{\{1, 3\}} = -e_1 \wedge e_2 \wedge e_3 \wedge e_4$。
3. 不是。$(1, 1, 0) \wedge (0, 1, 1) = e_1 \wedge e_2 + e_1 \wedge e_3 + e_2 \wedge e_3$，它与$e_1 - e_3$的楔积是$-e_{123} + e_{123} = 0$。事实上$(1, 0, -1) = (1, 1, 0) - (0, 1, 1)$。
4. $2^5 = 32$，偶部的维数是$1 + 10 + 5 = 16$。
:::

::: answer chk:wedge-plucker
1. $(p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (0, 1, 1, 1, 1, 0)$，和 $0 \cdot 0 - 1 \cdot 1 + 1 \cdot 1 = 0$。
2. 第一个：它是$e_1 \wedge (e_2 + e_3 + e_4)$，并且它的关系式为$0 - 0 + 0 = 0$。第二个有$p_{13} = p_{24} = 1$，该关系式给出$0 - 1 + 0 = -1 \ne 0$。
3. 它们都被乘以3，根据@prop:wedge-subspace的第1部分。
:::

::: answer chk:wedge-volume
1. 格拉姆矩阵是$\begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix}$，行列式为6。楔积是$-e_1 \wedge e_2 - 2\, e_1 \wedge e_3 - e_2 \wedge e_3$，并且$1 + 4 + 1 = 6$。面积是$\sqrt 6$。
2. $\star e_1 = e_2 \wedge e_3 \wedge e_4$，并且$\star (e_1 \wedge e_3) = -e_2 \wedge e_4$，因为$e_1 \wedge e_3 \wedge e_2 \wedge e_4 = -\mathrm{vol}$。
3. 在$\Lambda^1 \mathbb{R}^4$上，$\star \star = (-1)^{1 \cdot 3} = -\mathrm{id}$。在$\Lambda^2 \mathbb{R}^4$上，$\star \star = (-1)^{2 \cdot 2} = \mathrm{id}$。
:::

::: answer chk:wedge-symmetric
1. $\dim S^2 F^3 = \binom{4}{2} = 6$和$\dim S^3 F^2 = \binom{4}{3} = 4$。$S^2 F^3$的一组基是$e_1^2, e_1 e_2, e_1 e_3, e_2^2, e_2 e_3, e_3^2$。
2. $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$：$4 x_1 x_2$这一项在对角线两侧的两个位置之间均等分配。
3. $M = \begin{bmatrix} 1 & 1 \\ 1 & 3 \end{bmatrix} + \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$.
:::

## 练习题

::: solution exr:wedge-compute
1. $e_1 \wedge e_3 - e_1 \wedge e_4 + e_2 \wedge e_3 - e_2 \wedge e_4$.
2. 首先$(e_1 + 2e_3) \wedge (e_2 + e_3) = e_1 \wedge e_2 + e_1 \wedge e_3 - 2\, e_2 \wedge e_3$。与$e_1$作楔积消去了前两项，得到$-2\, e_2 \wedge e_3 \wedge e_1 = -2\, e_{123}$。与$-e_4$作楔积得到$-e_{124} - e_{134} + 2\, e_{234}$。结果是$-2\, e_{123} - e_{124} - e_{134} + 2\, e_{234}$，其中$e_{ijk} = e_i \wedge e_j \wedge e_k$。
3. $e_1 \wedge e_1 \wedge e_2$和$e_2 \wedge e_1 \wedge e_2$这两项都是0，所以结果是$e_{134} + e_{234}$。
:::

::: solution exr:wedge-alternating-check
1. 双线性与交错的：$u_1 u_2 - u_2 u_1 = 0$。
2. 双线性且对称，而非交错：$u = v = e_1 + e_2$给出 2。
3. 双线性的，因为矩阵乘法是双线性的；并且是交错的，因为$AA - AA = 0$。
4. 三线性的，因为叉积是双线性的。不是交错的：$e_1 \times (e_1 \times e_2) = e_1 \times e_3 = -e_2 \ne 0$。当$v = w$时，该映射为0，但交错性要求任意两个相等的自变量都给出0。
5. 双线性的，因为求导是线性的；并且是交错的：$p p' - p' p = 0$。
:::

::: solution exr:wedge-dims
1. $1, 6, 15, 20, 15, 6, 1$，和为$2^6 = 64$。最大的是$\Lambda^3 V$。
2. $\binom{7}{2} = 21$ 和 $\binom{8}{3} = 56$。
3. $36 = 21 + 15$，正如@prop:wedge-tensor-square在$1 + 1 \ne 0$时所述。在每个域上，维数都一致。
:::

::: solution exr:wedge-independence-test
1. $\omega = (e_1 + e_3) \wedge (e_2 + e_4) = e_1 \wedge e_2 + e_1 \wedge e_4 - e_2 \wedge e_3 + e_3 \wedge e_4$.
2. $(1, 1, 1, 1) = v_1 + v_2$，而且确实$(v_1 + v_2) \wedge v_1 \wedge v_2 = 0$，所以它属于该张成空间。对于$w = (1, 1, 0, 0)$，计算得到$w \wedge \omega = -e_{123} - e_{124} + e_{134} + e_{234} \ne 0$，所以$w$不属于该张成空间。
:::

::: solution exr:wedge-cauchy-binet-compute
$AB = \begin{bmatrix} 2 & 3 \\ 1 & 4 \end{bmatrix}$，所以$\det(AB) = 5$。矩阵$A$在列$\{1, 2\}$、$\{1, 3\}$、$\{2, 3\}$上的余子式分别为$1$、$1$、$2$，而矩阵$B$在相同行上的余子式分别为$2$、$5$、$-1$。因此$1 \cdot 2 + 1 \cdot 5 + 2 \cdot (-1) = 5$。乘积$BA$等于$3 \times 3$，且经过$F^2$，所以由@cor:wedge-cauchy-binet中$k = 3 > 2$的情形可得$\det(BA) = 0$。
:::

::: solution exr:wedge-planes-meet
1. 设$u_1, \dots, u_k$和$w_1, \dots, w_l$为基。若$x \ne 0$在$U \cap W$中，则$x = \sum a_i u_i = \sum b_j w_j$，其中系数不全为0，且这$k + l$个向量线性相关。反之，若存在系数不全为0的相关关系$\sum a_i u_i + \sum b_j w_j = 0$，则$x = \sum a_i u_i = -\sum b_j w_j$在$U \cap W$中，且$x \ne 0$，因为每个基都线性无关。因此，$U \cap W = 0$当且仅当这$k + l$个向量线性无关，再由@thm:wedge-independence完成证明。
2. $\omega_U = e_{13} + e_{14} + e_{23} + e_{24}$。第一对平面相交：$e_1 + e_2 + e_3 + e_4$同时在两个平面中，且楔积$\omega_U \wedge (e_1 + e_3) \wedge (e_2 + e_4)$为0。对于由$e_1$和$e_3$张成的平面，只有$e_{24} \wedge e_{13} = -e_{1234}$保留下来，所以这两个平面只交于0。
3. 一个坐标为$p_{ij}$的平面与$U$相交当且仅当$\omega \wedge \omega_U = 0$。代入@thm:wedge-decomposable的符号，这变为$(-p_{13} + p_{14} + p_{23} - p_{24})\, e_{1234} = 0$，即一个线性方程$p_{14} + p_{23} - p_{13} - p_{24} = 0$。对于第2部分中的两个平面，该方程的左边分别为$0$和$-1$。
:::

::: solution exr:wedge-lagrange
1. 左边是$\sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j$。含$i = j$的项相互抵消。对于$i < j$，含下标$i$和$j$的剩余四项是$u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$。
2. 右边非负，所以$\langle u, v \rangle^2 \le |u|^2 |v|^2$。等号成立当且仅当所有$u_i v_j - u_j v_i$都为0，即$u \wedge v = 0$；由@thm:wedge-independence可知，这意味着$u$和$v$线性相关。
3. 由@ex:wedge-cross可知，$u \times v$的坐标为$p_{23}$、$-p_{13}$和$p_{12}$，所以$|u \times v|^2$是恒等式的右边。
:::

::: solution exr:wedge-hodge-r4
1. $\star e_{12} = e_{34}$，$\star e_{13} = -e_{24}$，$\star e_{14} = e_{23}$，$\star e_{23} = e_{14}$，$\star e_{24} = -e_{13}$，$\star e_{34} = e_{12}$。例如 $e_{14} \wedge e_{23} = e_1 \wedge e_4 \wedge e_2 \wedge e_3$需要两次交换，所以 $\varepsilon(\{1, 4\}) = 1$。
2. 这里$k(n - k) = 4$，所以$\star \star = \mathrm{id}$，特征值为$\pm 1$。$1$的一个基是$e_{12} + e_{34}$、$e_{13} - e_{24}$、$e_{14} + e_{23}$，$-1$的一个基是$e_{12} - e_{34}$、$e_{13} + e_{24}$、$e_{14} - e_{23}$。
3. 将$\alpha = \omega$和$\beta = \star \omega$代入@eq:wedge-hodge：$\omega \wedge \star \star \omega = \langle \omega, \star \omega \rangle \mathrm{vol}$，以及$\star \star \omega = \omega$。若$\star \omega = \omega \ne 0$，则$\omega \wedge \omega = |\omega|^2 \mathrm{vol} \ne 0$；而可分解的$\omega = u \wedge v$有$\omega \wedge \omega = 0$。
:::

::: solution exr:wedge-symmetric-construction
1. 将$v_1 \otimes \dots \otimes v_k$的类映为$(v_1, \dots, v_k) \mapsto$的映射是$k$-线性的。交换两个参数会使张量改变一个属于$B_k$的元素，因此类不变，映射是对称的。对于对称的$f$，在$V^{\otimes k}$上由$\tilde L(v_1 \otimes \dots \otimes v_k) = f(v_1, \dots, v_k)$定义的线性映射$\tilde L$在$B_k$的生成差上为0，因此在$B_k$上为0，由@thm:quo-universal得到商空间上的$L$。纯张量的类张成商空间，所以$L$是唯一的。
2. 差$u \otimes v - v \otimes u$关于$(u, v)$是双线性的，因此它是基向量的差的线性组合，而这些差是$0$和$\pm(e_1 \otimes e_2 - e_2 \otimes e_1)$。所以$B_2$有基$e_1 \otimes e_2 - e_2 \otimes e_1$，商空间的维数为$4 - 1 = 3 = \binom{3}{2}$。
:::

::: solution exr:wedge-plucker-proof
1. 这里 $p_{ij} = u_i v_j - u_j v_i$。项 $u_a v_b u_c v_d$来自 $p_{ab} p_{cd}$，带有符号 $+$，也来自 $p_{ad} p_{bc}$，作为 $u_a v_d$与 $-u_c v_b$的乘积，带有符号 $-$。其余十项以相同方式抵消，因此 $R = 0$。
2. 若交换$a$和$b$，三个项变为$-p_{ab} p_{cd}$、$-p_{ad} p_{bc}$和$+p_{ac} p_{bd}$，因此$R$变号。交换$b$和$c$以及交换$c$和$d$也会变号，而这三个对换生成所有排列。
3. $e_i \wedge e_j$在$u \wedge v$中的系数是$p_{ai} p_{bj} - p_{aj} p_{bi}$。如果$i$和$j$都不在$\{a, b\}$中，则由第2部分得$R(a, b, i, j) = 0$，结合$p_{ab} = 1$可知$p_{ij} = p_{ai} p_{bj} - p_{aj} p_{bi}$。如果$i = a$，系数为$p_{aa} p_{bj} - p_{aj} p_{ba} = p_{aj}$；如果$i = b$，系数为$p_{ab} p_{bj} - p_{aj} p_{bb} = p_{bj}$。情形$j \in \{a, b\}$同理。
4. 由@prop:wedge-product-rules的第4部分，含重复下标的项为0。六项给出$e_a \wedge e_b \wedge e_c \wedge e_d$：$\{a, b\}$与$\{c, d\}$按两种顺序配对，符号为$+$；$\{a, c\}$与$\{b, d\}$配对，符号为$-$；$\{a, d\}$与$\{b, c\}$配对，符号为$+$。总和为$2 R(a, b, c, d)$。
:::

::: solution exr:wedge-inner-proof
交换对对应矩阵的行列式等于其转置的行列式，所以由@prop:det-transpose可知$B$是对称的。对于各有$k$个元素的集合$S$和$T$，当$S = T$时，矩阵$[\langle e_{s_i}, e_{t_j} \rangle]$是单位矩阵。若$S \ne T$，则某个$s_i$不在$T$中，第$i$行是零行。因此，当$S = T$时$B(e_S, e_T)$为1，否则为0。在基$e_S$的坐标下，$B$是A1的点积，所以是正定的。
:::

::: solution exr:wedge-hodge-unique
将$\gamma = \sum_T c_T e_T$写成$n - k$元集合$T$上的和。对于有$k$个元素的集合$S$，除非$T = S'$，否则$e_S \wedge e_T$为0，所以$e_S \wedge \gamma = \varepsilon(S)\, c_{S'} \, \mathrm{vol} = 0$，且$c_{S'} = 0$。每个$T$对$S = T'$都是$S'$，所以$\gamma = 0$。若两个映射都满足@eq:wedge-hodge，则对每个$\beta$，它们的值之差$\gamma$对所有$\alpha$都满足$\alpha \wedge \gamma = 0$，所以两个映射一致。
:::

::: solution exr:wedge-lean-finrank
1. 当 `import Mathlib` 时：
```lean
example : Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6 := by
  rw [exteriorPower.finrank_eq, Module.finrank_fin_fun]
  rfl
```
两次重写后，目标是`Nat.choose 4 2 = 6`，由`rfl`通过计算解决。
2. 它检验公式$\dim \Lambda^k V = \binom{n}{k}$在$n = 4$和$k = 2$时成立。它没有给基$e_S$命名。
:::

::: solution exr:wedge-lean-dependent
```lean
example {M N : Type*} [AddCommGroup M] [Module ℚ M] [AddCommGroup N] [Module ℚ N]
    (f : M [⋀^Fin 3]→ₗ[ℚ] N) (v : Fin 3 → M) (h : ¬ LinearIndependent ℚ v) : f v = 0 :=
  f.map_linearDependent v h
```
这是@prop:wedge-alternating-rules的第4部分。Mathlib 对一个没有零因子的环（`IsDomain`）和无挠的目标（`IsTorsionFree`）陈述了这个引理。证明对一个相关关系中的非零系数$g$得到$g\, f(v) = 0$，并且必须消去$g$。
:::

::: solution exr:wedge-go-volume
1. 一个使用`math/rand`的测试从$[-s, s]$中均匀抽取各分量，并记录当$a$=`Norm(WedgeVectors(u, v, w))`和$b$=`GramVolume(u, v, w)`时$|a - b| / a$的值。在一次包含1000组三元组的运行中，$s = 1$的最大相对差约为$1.5 \cdot 10^{-14}$，$s = 10^6$约为$3 \cdot 10^{-13}$。将向量乘以$s$会使两个值都乘以$s^3$，所以缩放本身不影响结果。最大的差异来自接近线性相关的三元组，此时 Gram 行列式因抵消而丢失有效数字。
2. 在一次包含1000个平面的运行中，`PluckerRelation`的最大值约为$3 \cdot 10^{-16}$，相当于一个舍入误差的大小。
:::

::: hint exr:wedge-n-minus-one
映射$v \mapsto v \wedge \omega$关于$v$是线性的，且像落在直线$\Lambda^n V$中，因此$\varphi_\omega$是线性形式，并且它关于$\omega$也是线性的。它是一一的：若$\omega = \sum_T c_T e_T$，对不包含$i$的集合$T$有$e_i \wedge \omega = \pm c_{T} e_{1 \cdots n}$，所以$\varphi_\omega = 0$迫使所有$c_T = 0$为0。两个空间的维数都是$n$，所以它是同构。若$\omega \ne 0$，取维数为$n - 1$、基为$u_1, \dots, u_{n-1}$的$U = \ker \varphi_\omega$，并令$\eta = u_1 \wedge \dots \wedge u_{n-1} \ne 0$。则$\varphi_\eta$是非零形式，且在$U$上为0，所以$\varphi_\eta = c\, \varphi_\omega$，其中$c \ne 0$，从而$\omega = c^{-1} \eta$。
:::

::: hint exr:wedge-charpoly
对于第1部分，由@prop:wedge-compound，$C_k(A)$在第$S$行第$S$列的元素是$\det A[S, S]$。对于第2部分，$tI - A$的第$j$列是$t e_j - a_j$。按各列的线性性展开行列式。对每个集合$S$，当$j \in S$时选$-a_j$，当$j \notin S$时选$t e_j$。按列$t e_j$展开，剩下$t^{n - k} (-1)^k \det A[S, S]$。对于第3部分，$A[S, S]$是对角元为$\lambda_s$的三角矩阵，故$s \in S$。
:::

::: hint exr:wedge-compound-det
$\det C_k(A) = \det C_k(P) \det C_k(T) \det C_k(P)^{-1} = \det C_k(T)$。如果对某个 $i$ 有 $s_i > r_i$，那么 $T[S, R]$ 的行 $s_i, \dots, s_k$ 和列 $r_1, \dots, r_i$ 构成一个 $(k - i + 1) \times i$ 的零块，而 $(k - i + 1) + i > k$ 迫使 $\det T[S, R] = 0$。所以一个非零元素对所有 $i$ 都满足 $s_i \le r_i$，于是 $S$ 在字典序中排在 $R$ 之前，或者与之相等。$S$ 对应的对角元素是 $\prod_{s \in S} \lambda_s$，而每个指标都落在集合 $S$ 的 $\binom{n-1}{k-1}$ 个之中。例如：@fig:wedge-compound 时，有 $(-7)^{\binom{2}{1}} = 49$。
:::

::: hint exr:wedge-forms-r3
来源：H. Flanders，《微分形式及其在物理科学中的应用》@flanders1963，外代数章节和外微分章节。对于$d(d\omega) = 0$，二阶导数$\partial_i \partial_j f$关于$i$和$j$对称，而$dx_i \wedge dx_j$是交错的，所以各项成对抵消。
:::
