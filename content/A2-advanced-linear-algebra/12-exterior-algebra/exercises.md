---
title: 练习
---

::: exercise exr:wedge-compute {level=1}
在$\Lambda F^4$中，以$e_S$为基。

1. 将$(e_1 + e_2) \wedge (e_3 - e_4)$以$\Lambda^2 F^4$为基表示。
2. 将$(e_1 + 2e_3) \wedge (e_2 + e_3) \wedge (e_1 - e_4)$以$\Lambda^3 F^4$为基表示。
3. 求 $(e_1 + e_2) \wedge (e_1 \wedge e_2 + e_3 \wedge e_4)$。
:::

::: exercise exr:wedge-alternating-check {level=1}
哪些映射是多重线性的？其中哪些是交错的？对于不是交错的映射，给出理由说明为什么。

1. $(u, v) \mapsto u_1 v_2 - u_2 v_1$在$F^2 \times F^2$上。
2. 在$F^2 \times F^2$上，$(u, v) \mapsto u_1 v_2 + u_2 v_1$，其中$F = \mathbb{R}$。
3. $(A, B) \mapsto AB - BA$作用于一对$n \times n$矩阵。
4. $(u, v, w) \mapsto u \times (v \times w)$在$(\mathbb{R}^3)^3$上。
5. $(p, q) \mapsto p\, q' - p'\, q$作用于一对实多项式，其中$p'$表示导数。
:::

::: exercise exr:wedge-dims {level=1}
设 $\dim V = 6$。

1. 令$k = 0, \dots, 6$，求$\dim \Lambda^k V$，并求$\dim \Lambda V$。对哪个$k$，$\Lambda^k V$最大？
2. 求 $\dim S^2 V$ 和 $\dim S^3 V$。
3. 验证 $\dim V \otimes V = \dim S^2 V + \dim \Lambda^2 V$。
:::

::: exercise exr:wedge-independence-test {level=1}
在$\mathbb{R}^4$中令$v_1 = (1, 0, 1, 0)$和$v_2 = (0, 1, 0, 1)$。

1. 计算 $\omega = v_1 \wedge v_2$。
2. 使用@cor:wedge-span判断$(1, 1, 1, 1)$和$(1, 1, 0, 0)$是否位于$v_1$与$v_2$的张成空间中。
:::

::: exercise exr:wedge-cauchy-binet-compute {level=1}
设$A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{bmatrix}$，$B = \begin{bmatrix} 2 & 1 \\ 0 & 1 \\ 1 & 3 \end{bmatrix}$。直接计算$\det(AB)$，并用@eq:wedge-cauchy-binet计算。公式对$\det(BA)$给出什么结果？
:::

::: exercise exr:wedge-planes-meet {level=2}
设$U$和$W$是$V$的子空间，维数分别为$k$和$l$；设$\omega_U$和$\omega_W$分别是$U$与$W$的基的楔积。

1. 证明 $U \cap W = 0$ 当且仅当 $\omega_U \wedge \omega_W \ne 0$。
2. 在$F^4$中，判断由$e_1 + e_2$和$e_3 + e_4$张成的平面$U$是否与由$e_1 + e_3$和$e_2 + e_4$张成的平面交于一个非零向量；再判断该平面是否与由$e_1$和$e_3$张成的平面交于一个非零向量。
3. 证明：在$F^4$中，与$U$交于一个非零向量的平面，其普吕克坐标满足一个线性方程；并求出这个方程。
:::

::: exercise exr:wedge-lagrange {level=2}
1. 展开两边，证明$u, v \in \mathbb{R}^n$的拉格朗日恒等式@eq:wedge-lagrange。
2. 推导柯西-施瓦茨不等式$|\langle u, v \rangle| \le |u|\, |v|$；等号成立当且仅当$u$和$v$线性相关。
3. 对$n = 3$，推导出$|u \times v|^2 = |u|^2 |v|^2 - \langle u, v \rangle^2$。
:::

::: exercise exr:wedge-hodge-r4 {level=2}
设$V = \mathbb{R}^4$配备标准内积和定向。

1. 对六个含两个元素的集合$S$，求$\star e_S$。
2. 证明在$\Lambda^2 \mathbb{R}^4$上$\star \star = \mathrm{id}$，并求$\star$对应于特征值$1$和$-1$的两个特征空间的基。
3. 证明对$\omega \in \Lambda^2 \mathbb{R}^4$有$\omega \wedge \omega = \langle \omega, \star \omega \rangle \, \mathrm{vol}$。由此推出：满足$\star \omega = \omega$的非零$\omega$不可分解。
:::

::: exercise exr:wedge-symmetric-construction {level=2}
设$B_k$是$V^{\otimes k}$的子空间，由只相差交换两个因子的两个纯张量之差所张成。

1. 证明$V^{\otimes k} / B_k$是$V$的对称幂，其中$v_1 \cdots v_k$是$v_1 \otimes \dots \otimes v_k$的类。
2. 对于$V = F^2$和$k = 2$，求$B_2$的一个基，并验证$\dim V^{\otimes 2} / B_2 = 3$。
:::

::: exercise exr:wedge-plucker-proof {level=2}
完成@thm:wedge-decomposable的证明。通过$p_{ji} = -p_{ij}$和$p_{ii} = 0$扩展系数，并代入$R(a, b, c, d) = p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc}$。

1. 对$\omega = u \wedge v$，证明$R(a, b, c, d)$中的十二项两两抵消。
2. 证明当四个下标作置换时，$R$按该置换的符号改变。
3. 设所有关系都成立，$p_{ab} = 1$，且$u$和$v$如证明中所述。证明$u \wedge v = \omega$。
4. 对$a < b < c < d$，证明$\omega \wedge \omega$中$e_a \wedge e_b \wedge e_c \wedge e_d$的系数是$2 R(a, b, c, d)$。
:::

::: exercise exr:wedge-inner-proof {level=2}
写出@prop:wedge-inner的证明。证明形式$B$是对称的；当$S = T$时，$B(e_S, e_T)$为 1，否则为 0；并由此得出$B$是正定的。
:::

::: exercise exr:wedge-hodge-unique {level=2}
设$\gamma \in \Lambda^{n-k} V$，且对一切$\alpha \in \Lambda^k V$都有$\alpha \wedge \gamma = 0$。证明$\gamma = 0$，并推出@prop:wedge-hodge-exists的唯一性部分。
:::

::: exercise exr:wedge-lean-finrank {level=2 lean=true}
在 Mathlib 中，外幂记作`⋀[R]^n M`；`exteriorPower.finrank_eq`指出它的`finrank`为`(finrank R M).choose n`。

1. 陈述并用 Lean 证明 `Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6`。
2. 这个检查验证的是@thm:wedge-basis的哪一部分？
:::

::: lean exr:wedge-lean-finrank
:::

::: exercise exr:wedge-lean-dependent {level=2 lean=true}
在 Mathlib 中，向量的交错映射$v : \iota \to M$是类型为`M [⋀^ι]→ₗ[R] N`的项。找出引理`AlternatingMap.map_linearDependent`，并用它证明：若`f : M [⋀^Fin 3]→ₗ[ℚ] N`且`¬ LinearIndependent ℚ v`，则`f v = 0`。这属于@prop:wedge-alternating-rules的哪一部分？
:::

::: lean exr:wedge-lean-dependent
:::

::: exercise exr:wedge-go-volume {level=2 compute=true}
使用包`examples/A2/exterior`。

1. 写一个测试：随机生成$\mathbb{R}^5$中的三个向量，并比较`Norm(WedgeVectors(u, v, w))`与`GramVolume(u, v, w)`。当元素大小为 1 时，差值有多大？当元素大小为$10^6$时，差值有多大？
2. 随机生成$\mathbb{R}^4$中的两个向量，并把它们的普吕克坐标代入`PluckerRelation`计算。结果应为 0；它离 0 有多远？
:::

::: exercise exr:wedge-n-minus-one {level=3}
设 $\dim V = n$。证明 $\Lambda^{n-1} V$中的每一个元素都是可分解的。（对于 $n = 3$，这说明空间中的每一个2向量都是两个向量的楔积，因此它是一个平行四边形。）提示：对于 $\omega \in \Lambda^{n-1} V$，令 $\varphi_\omega$为具有 $v \wedge \omega = \varphi_\omega(v)\, e_1 \wedge \dots \wedge e_n$的线性形式。证明 $\omega \mapsto \varphi_\omega$是映射 $\Lambda^{n-1} V \to V^*$的同构。
:::

::: exercise exr:wedge-charpoly {level=3}
设$A$为$n \times n$矩阵。

1. 证明$C_k(A)$的对角线元素是主子式$\det A[S, S]$，因此$\operatorname{tr} C_k(A)$是这些主子式的和。
2. 证明$\det(tI - A) = \sum_{k=0}^{n} (-1)^k \operatorname{tr} C_k(A) \; t^{n-k}$，利用$C_0(A) = [1]$。
3. 若$A$是上三角矩阵，对角线元素为$\lambda_1, \dots, \lambda_n$，证明$\operatorname{tr} C_k(A)$等于对所有$k$元集$S$求和所得的乘积$\lambda_{s_1} \cdots \lambda_{s_k}$之和。
:::

::: exercise exr:wedge-compound-det {level=3}
设$A$是复数域上的$n \times n$矩阵，且$1 \le k \le n$。证明$\det C_k(A) = (\det A)^{\binom{n-1}{k-1}}$。用@fig:wedge-compound检验。提示：由@thm:inv-triangularization，$A = P T P^{-1}$，其中$T$是上三角矩阵，且$C_k$保持乘积。证明当集合$S$按字典序排列时，$C_k(T)$是上三角矩阵。
:::

::: exercise exr:wedge-forms-r3 {level=4 source=flanders1963}
$\mathbb{R}^3$上的$k$次微分形式是一个场$\omega(x) = \sum_S f_S(x)\, dx_S$，它取值于$\Lambda^k (\mathbb{R}^3)^*$，且其系数为光滑函数；外导数为$d\omega = \sum_S \sum_i \partial_i f_S \, dx_i \wedge dx_S$。阅读 Flanders 著作的前几章，并证明：

1. 在$f\, dx_1 + g\, dx_2 + h\, dx_3 \leftrightarrow (f, g, h)$及霍奇星算子的作用下，$d$在0阶、1阶和2阶微分形式上分别变为梯度、旋度和散度。
2. 对每个微分形式都有$d(d\omega) = 0$，由此得到$\operatorname{curl} \operatorname{grad} = 0$和$\operatorname{div} \operatorname{curl} = 0$。
:::

## 谈谈它

- 向朋友解释：为什么$\mathbb{R}^3$中的$u \wedge v$与叉积$u \times v$包含相同的信息，为什么在$\mathbb{R}^4$中只有楔积才有意义。请用@fig:wedge-hodge和@pit:wedge-cross-only-3。
- A1 用三条规则给出了行列式的定义，并用初等矩阵证明了乘积法则。本章通过行列式在$\Lambda^n V$上的作用来定义它。讨论你会先教哪种定义，以及每种定义让哪些内容变得容易。
- 小项目：制作一个空间中的平行四边形纸模型及其三个投影，如@fig:wedge-projections所示，并用直尺验证$|u \wedge v|^2 = \sum_{i<j} p_{ij}^2$。
