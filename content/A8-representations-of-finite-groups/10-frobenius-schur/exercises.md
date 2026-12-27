---
title: 练习
---

::: exercise exr:fsi-cyclic-three {level=1}
计算$\nu(\chi)$，针对$C_3$中的三位角色从@def:fsi-indicator得出的结果，并给出每位角色的类型。
:::

::: exercise exr:fsi-s4-involutions {level=1}
证明$S_4$中有$10$个满足$\sigma^2 = 1$的元素$\sigma$，并与$\sum_\lambda f^\lambda$以及$S_4$的次数作比较。
:::

::: exercise exr:fsi-s3-plane {level=1}
求$S_3$中次数为$2$的特征在$\nu$下的类型，以及在三边形的对称下的类型。
:::

::: exercise exr:fsi-a4-three {level=1}
证明$A_4$中次数为$3$的特征$\psi$是实型，且$\nu(\psi)$，并用正四面体的旋转再验证一次。
:::

::: exercise exr:fsi-self-dual-matrices {level=2}
设$\rho$是一个矩阵表示，其对偶为$\rho^*(g) = \rho(g^{-1})^{\mathsf T}$。证明$M$是不变形式的矩阵，当且仅当对所有$g$有$M\rho(g) = \rho^*(g)M$。由此推出@prop:fsi-self-dual的第2部分和第3部分等价。
:::

::: exercise exr:fsi-form-matrices {level=2}
设$M$是不可约矩阵表示$\rho$的不变形式的可逆矩阵。证明$M^{-1}M^{\mathsf T}$与每一个$\rho(g)$可交换，并推导出$M^{\mathsf T} = \pm M$（@prop:fsi-form-type）。
:::

::: exercise exr:fsi-odd-squares {level=2}
设$|G|$为奇数。证明$x \mapsto x^2$是$G$上的双射，因此$\nu(\chi) = \langle \chi, 1 \rangle$，并再次推出@cor:fsi-odd-order。
:::

::: exercise exr:fsi-q8-alternating {level=2}
对$Q_8$的$\psi$，逐个元素计算$\nu(\psi) = -1$。然后对$g = i, j$求解$\sigma(g)^{\mathsf T} M \sigma(g) = M$，并证明每个不变形式都是$\delta$的倍数。
:::

::: exercise exr:fsi-a5 {level=2}
用@thm:ctab-a5证明$A_5$的全部五个特征都满足$\nu = 1$。推出$A_5$中阶为$2$的元素个数，并用循环类型检验。
:::

::: exercise exr:fsi-young-real {level=2}
不用第九章，证明每个$\chi^\lambda$都是实型。利用形状为$\lambda$的列表（tabloid）的实张成空间$W$，所用的是@prop:symr-triangular和@cor:symr-rational。
:::

::: exercise exr:fsi-every-table {level=2 compute=true}
对书中每个群的特征标表的每一行计算$\nu$，并在每个共轭类上检验@thm:fsi-square-roots。哪些群有四元数型的行？用$r(1)$解释$\mathrm{SL}_2(\mathbb{F}_3)$中的那一行。
:::

::: exercise exr:fsi-lean-quaternion {level=2 lean=true}
在 Mathlib 中，`QuaternionGroup 2`等于$Q_8$，其元素为`a i`和`xa i`，对应`i : ZMod 4`。这里`a 2`等于$-1$，其`xa i`为$\pm j$和$\pm k$。证明每个`xa i`的阶为$4$，平方为$-1$。

```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 := by
  sorry
```
:::

::: lean exr:fsi-lean-quaternion
:::

::: exercise exr:fsi-indicator-trace {level=3}
证明$T \mapsto A^{\mathsf T} T A$在所有$n \times n$矩阵上的迹为$\operatorname{tr}(A)^2$，在对称矩阵上的迹为$\frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$。对$A = \rho(g)$取平均可再次证明@thm:fsi-indicator。
:::

::: exercise exr:fsi-roots-center {level=3}
证明$z = \sum_{x \in G} x^2$在$\mathbb{C}[G]$中是中心的，并且在特征为$\chi$的不可约表示上的作用为$|G|\nu(\chi)/\chi(1)$的标量。用$e_\chi$写出$z$，再次证明@thm:fsi-square-roots。
:::

::: exercise exr:fsi-real-count-trace {level=3}
用类函数在两个基上的$Tf(g) = f(g^{-1})$的迹来证明@prop:fsi-real-count。
:::

::: exercise exr:fsi-quaternionic-even {level=3}
设$V$为四元数型不可约表示，次数为$n$。

1. 证明$n$是偶数，用$\mathbb{H}$再用A2，@thm:form-symplectic-basis。
2. 设$V_{\mathbb{R}}$为$V$的一个实表示。证明$\operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}}) \cong \mathbb{H}$，且$V_{\mathbb{R}}$是单的。
:::

::: exercise exr:fsi-frobenius-schur1906 {level=4 source=frobeniusschur1906}
弗罗贝尼乌斯与舒尔证明：保持一个非退化对称形式的有限矩阵群，等价于一个实矩阵群。设$G$是由酉矩阵组成的有限群，满足$g^{\mathsf T}Sg = S$，其中$S$对称且可逆。

1. 证明$H = \overline{S}S$是厄米特且正定的，它与$G$可交换，且$S H = \overline{H} S$。
2. 证明$S_1 = SH^{-1/2}$是对称的，被$G$保持，并满足$\overline{S_1}S_1 = I$。
3. 证明对称酉矩阵可以写成$W^{\mathsf T}W$，其中$W$是酉矩阵。
4. 利用$S_1 = W^{\mathsf T}W$，证明矩阵$WgW^{-1}$是实矩阵。
:::

::: exercise exr:fsi-schur-index-q8 {level=4 source=isaacs1976}
设$\psi$是$Q_8$的一个次数为$2$的特征标，$F \subseteq \mathbb{C}$是一个域。

1. 若$a^2 + b^2 = -1$在$F$中，求$F$上的矩阵$i$和$j$，使其满足$\psi$。
2. 推出$m_F(\psi) = 1$对$F = \mathbb{Q}(i)$和$F = \mathbb{Q}(\sqrt{-2})$成立。
3. 证明$m_F(\psi) = 2$对$F \subseteq \mathbb{R}$成立。
:::
