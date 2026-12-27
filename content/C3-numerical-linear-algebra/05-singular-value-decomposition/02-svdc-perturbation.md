---
title: SVD 在扰动下的表现
---

设$A$是实$m \times n$矩阵，$m \ge n$，奇异值为$\sigma_1 \ge \dots \ge \sigma_n \ge 0$；需要强调矩阵时，记为$\sigma_i(A)$。SVD 存在（@thm:svd），且$A v_i = \sigma_i u_i$、$A^{\mathsf T} u_i = \sigma_i v_i$。其范数为$\lVert A \rVert_2 = \sigma_1$和$\lVert A \rVert_F^{2} = \sum \sigma_i^{2}$（@thm:norm-sigma）。截断和$A_k$是秩为$k$的最佳逼近（@thm:eckart-young）。Weyl 不等式@lem:weyl-singular给出$\sigma_{i + j - 1}(X + Y)$的上界为$\sigma_i(X) + \sigma_j(Y)$。

## 一个对称矩阵，其奇异值是其特征值。

::: proposition prop:svdc-jordan-wielandt (Jordan-Wielandt 矩阵)
阶为$m + n$的对称矩阵
$$ J(A) = \begin{pmatrix} 0 & A \\ A^{\mathsf T} & 0 \end{pmatrix} $$ {#eq:svdc-jw}
有特征值$\pm \sigma_1, \dots, \pm \sigma_n$和$m - n$个零。特征值$\pm \sigma_i$对应的特征向量为$(u_i, \pm v_i)/\sqrt{2}$，零特征值对应的特征向量为$(u_j, 0)$（$j > n$），其中$u_j$来自完整 SVD。
:::

证明中把（@exr:svdc-jordan-wielandt）乘开即可。该命题把关于奇异值的问题转化为关于对称矩阵特征值的问题，而 A2 和 C1 对这类问题给出了答案。

## 奇异值是良好条件的

::: theorem thm:svdc-perturbation (奇异值的扰动)
设$A$和$E$为实$m \times n$矩阵。对于$i = 1, \dots, \min(m, n)$，
$$ \lvert \sigma_i(A + E) - \sigma_i(A) \rvert \le \lVert E \rVert_2 . $$ {#eq:svdc-weyl}
:::

::: proof
若$m \ge n$；否则取转置。映射$J$把@eq:svdc-jw映成什么，因此$J(A + E) = J(A) + J(E)$。由@prop:svdc-jordan-wielandt，矩阵$J(A)$按递减顺序排列的特征值，从$\sigma_1(A) \ge \dots \ge \sigma_n(A) \ge 0$开始，其余所有特征值都不超过0。所以当$i \le n$时，矩阵$J(A)$的第$i$大特征值为$\sigma_i(A)$，对$A + E$同样成立。又因为矩阵$J(E)$的特征值为$\pm \sigma_i(E)$和零，所以$\lVert J(E) \rVert_2 = \sigma_1(E) = \lVert E \rVert_2$。对对称矩阵$J(A)$和$J(E)$应用 Weyl 定理（@cor:man-weyl），即得所证结论。
:::

这个界是绝对的：它允许每个奇异值有同样大小的变动。较大的奇异值能被确定到很高的相对精度，而小于$\lVert E \rVert_2$的奇异值可能为零。向后稳定的 SVD 算法等价于计算$A + E$的精确 SVD，其中$\lVert E \rVert_2$是$u \lVert A \rVert_2$的适度倍数。因此它算出的每个$\sigma_i$误差约为$u \sigma_1$，而这也正是@fig:svdc-opening中数值趋于平坦的台面。

@fig:svdc-perturbation展示了一个典型情形：该界成立且仍有余量。

::: figure fig:svdc-perturbation {fig=c3-svdc-perturbation width=0.9}
$8 \times 6$矩阵$A$的奇异值（$\sigma(A) = (4, 3.2, 3, 1.5, 0.8, 0.3)$，黑点）和$A + E$的奇异值（两者之差为范数$\lVert E \rVert_2 = 0.25$的随机$E$，强调色点）。每个$\sigma_i(A + E)$都落在区间$\sigma_i(A) \pm 0.25$内（灰色，由@thm:svdc-perturbation给出）。最大的变化为0.095。
:::

在很多场合，对所有变化整体给出一个界更好。回忆一下，如果对所有正交$Q$和$Z$都有$\lVert Q A Z \rVert = \lVert A \rVert$，则称该范数是酉不变的。

::: theorem thm:svdc-mirsky (米尔斯基)
设$\Sigma(A)$是$m \times n$矩阵，对角线上为$\sigma_1(A), \dots, \sigma_p(A)$，其余元素为$p = \min(m, n)$。对每个酉不变范数都有$\lVert \Sigma(A + E) - \Sigma(A) \rVert \le \lVert E \rVert$。在 Frobenius 范数下，
$$ \sum_{i = 1}^{p} \bigl( \sigma_i(A + E) - \sigma_i(A) \bigr)^{2} \le \lVert E \rVert_F^{2} . $$ {#eq:svdc-mirsky}
:::

Mirsky 于1960年证明了它 [@mirsky1960]。第六章把关于对称矩阵的 Hoffman-Wielandt 定理应用于@eq:svdc-jw，从而推出 Frobenius 范数情形。在@fig:svdc-perturbation中，@eq:svdc-mirsky的左端小于$0.16^{2}$，而$\lVert E \rVert_F \approx 0.40$。

## 奇异向量依赖于间隙

在@fig:svdc-perturbation中，$\sigma_2 = 3.2$和$\sigma_3 = 3$只相差0.2，小于$\lVert E \rVert_2$。$A + E$的向量$v_2$和$v_3$与$A$的相应向量成16至18度的夹角，而其他$v_i$的转角都小于6度。扰动保持的是由$v_2$和$v_3$张成的平面：$v_1, v_2, v_3$的张成空间只转过2.5度。

韦丁定理[@wedin1972]把这一点说得很精确。设$V_k$和$\tilde V_k$分别由$A$和$A + E$的前$k$个右奇异向量组成，$U_k$和$\tilde U_k$是对应的左奇异向量。若$\delta = \sigma_k(A + E) - \sigma_{k + 1}(A) > 0$，则$V_k$的张成空间与$\tilde V_k$的张成空间之间的角，以及$U_k$的张成空间与$\tilde U_k$的张成空间之间的角，其正弦值都不超过$\lVert E \rVert_2 / \delta$。对于图中的$k = 3$，上界是$0.25 / (\sigma_3(A + E) - 1.5) = 0.25 / 1.496 < 0.17$。单个$v_i$的确定程度，与$\sigma_i$附近的间隙所允许的程度相当；而一组相近的数值只能确定它们张成的子空间。

::: check chk:svdc-perturbation
1. 一个矩阵有$\sigma_n = 10^{-10}$，一个后向稳定程序以$\lVert E \rVert_2 \le 10^{-15}$计算它的SVD。算出的$\sigma_n$至少有多少位有效数字是正确的？
2. $J(A)$的$A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$的特征值是什么？
3. 为什么$v_2$能转过很大的角度，而$\sigma_2$几乎不动？
:::
