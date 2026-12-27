---
title: 练习
---

::: exercise exr:talg-dimensions {level=1}
设$k$是一个域。

1. 求$T^3(k^2)$、$S^3(k^2)$和$\Lambda^3(k^2)$的维数。
2. 对于$V = k^n$，证明$\dim S^2(V) + \dim \Lambda^2(V) = \dim T^2(V)$。
:::

::: exercise exr:talg-wedge {level=1}
在$\Lambda(\mathbb{Z}^2)$中，计算$(e_1 + e_2) \wedge (e_1 - e_2)$和$(e_1 + 2e_2) \wedge (3e_1 + 4e_2)$。将系数与行列式比较。
:::

::: exercise exr:talg-fitting-z4 {level=1}
求群$\mathbb{Z}/4$、$\mathbb{Z}/2 \oplus \mathbb{Z}/2$和$\mathbb{Z}$（在$\mathbb{Z}$上）的拟合理想。哪个理想能区分前两个群？
:::

::: exercise exr:talg-wedge-z2z2 {level=2}
设$M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$为$\mathbb{Z}$上的模，生成元为$e_1$和$e_2$。

1. 证明$\Lambda^2(M)$由$e_1 \wedge e_2$生成，且当$k \geq 3$时$\Lambda^k(M) = 0$。
2. 用模$2$的映射$((a, b), (c, d)) \mapsto ad - bc$证明$\Lambda^2(M) \cong \mathbb{Z}/2$。
3. 同样方式证明$\Lambda^2(\mathbb{Z}/4 \oplus \mathbb{Z}/6) \cong \mathbb{Z}/2$。
:::

::: exercise exr:talg-sym-sum {level=2}
设$M$和$N$为模。利用@thm:talg-polynomials的泛性质以及@thm:tnsm-algebra的第3部分，证明$S(M) \otimes S(N) \cong S(M \oplus N)$作为代数同构。这对$M = N = R$给出什么？
:::

::: exercise exr:talg-det-z6 {level=2}
设$A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$是$\mathbb{Z}/6$上的矩阵。

1. 求 $\det A$ 和 $\operatorname{adj}(A)$。$A$ 可逆吗？
2. 用@eq:talg-adjugate求$(\mathbb{Z}/6)^3$中满足$Av = 0$的$v \neq 0$。
3. $A$在$\mathbb{Z}/5$上可逆吗？在$\mathbb{Z}/9$上可逆吗？
:::

::: exercise exr:talg-clifford-split {level=2}
1. 证明$\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R}[x]/(x^2 - 1)$。
2. 证明$e \mapsto (1, -1)$给出一个同构$\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R} \times \mathbb{R}$。求出两个非零、非1的幂等元$u \neq 0, 1$，使其满足$u^2 = u$。
:::

::: exercise exr:talg-presented-symmetric {level=2}
设$M$的表示矩阵为$A = (a_{ij})$，有$n$行和$k$列。设$J$为$R[x_1, \dots, x_n]$中由$k$个线性形式$\ell_j = \sum_i a_{ij} x_i$生成的理想。证明$S(M) \cong R[x_1, \dots, x_n]/J$。用它再次求出$S(\mathbb{Z}/2)$和$S(\mathbb{Z} \oplus \mathbb{Z}/3)$。
:::

::: exercise exr:talg-fitting-generators {level=2}
设$R = \mathbb{Z}[x]$，且$I = (2, x)$（作为$R$-模），生成元为$2$和$x$。

1. 证明这些关系是$(-x, 2)$的倍数。
2. 求$I$的拟合理想，并推出$I$不是主理想。
3. 求$R/I \cong \mathbb{Z}/2$作为$R$-模的拟合理想。
:::

::: exercise exr:talg-cayley-hamilton-two {level=2}
1. 对交换环上的$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，手动验证$A^2 - (a + d)A + (ad - bc)I = 0$。
2. 设$A$为$n \times n$矩阵，且$\det A$是单位。用@thm:talg-cayley-hamilton将$A^{-1}$写成关于$A$的多项式。
:::

::: exercise exr:talg-even-clifford {level=2}
设$e_1, \dots, e_n$是$(V, q)$的正交基，且$n \geq 1$。偶部$\operatorname{Cl}^0(V, q)$是那些满足$|S|$为偶数的$e_S$所张成的空间。

1. 证明$\operatorname{Cl}^0(V, q)$是维数为$2^{n-1}$的子代数。
2. 证明 $\operatorname{Cl}^0(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{C}$。
:::

::: exercise exr:talg-compute {level=2 compute=true}
使用`examples/A6/algebras`中的`Mul`和`Fitting`，或自行编写遵循@alg:talg-clifford和@alg:talg-fitting的程序。

1. 打印$8 \times 8$表中$e_S e_T$在$\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$的乘积。
2. 设$w = e_{123}$。验证$w$与每个$e_S$可交换，且$w^2 = 1$。$u = (1 + w)/2$具有$u^2 = u$。
3. 求呈现矩阵为$\begin{bmatrix} 6 & 4 & 0 \\ 2 & 0 & 8 \end{bmatrix}$的群的拟合理想，并将该群写成史密斯标准形。
:::

::: exercise exr:talg-lean {level=2 lean=true}
在 Mathlib 中，`ExteriorAlgebra.ι R`是映射$M \to \Lambda(M)$，而`ExteriorAlgebra.ι_sq_zero`说明了`ι R m * ι R m = 0`。证明@eq:talg-anticommute对$M = \mathbb{Q}^3$成立。将$u + v$的平方按文中所述展开。

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  sorry
```
:::

::: exercise exr:talg-annihilator-power {level=3}
令$M$由$n$个元素生成。

1. 证明 $\operatorname{Ann}(M)^n \subseteq \operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$。
2. 对$M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$验证两个包含关系，其中$n = 2$。哪一个取等号？
3. 推出$\operatorname{Fitt}_0(M)$与$\operatorname{Ann}(M)$位于$R$的同一组素理想中。
:::

::: exercise exr:talg-block-det {level=3}
设交换环上的$A$为$p \times p$，$B$为$p \times s$，$D$为$s \times s$。证明
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D $$
可用两种方法：通过在@prop:talg-adjugate的证明中来自$\mathbb{Q}$的转移，以及通过@eq:talg-det-top。
:::

::: exercise exr:talg-wedge-rank {level=3}
设$R \neq 0$是交换的。

1. 使用$\Lambda^n$和@thm:talg-exterior-basis证明$R^m \cong R^n$蕴含$m = n$。与@cor:lmod-ibn-commutative比较。
2. 设$R^m \to R^n$是一个满射线性映射。证明它的$\Lambda^n$也是满射，并由此推得$m \geq n$。
:::

::: exercise exr:talg-clifford1878 {level=4 source=clifford1878}
克利福德求出了代数$-x_1^2 - \dots - x_n^2$[@clifford1878]的结构。设$C = \operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$和$w = e_{123}$。

1. 证明$w$是中心元素，$w^2 = 1$也是中心元素，且$u_\pm = (1 \pm w)/2$是中心幂等元，满足$u_+ + u_- = 1$和$u_+ u_- = 0$。
2. 证明$i = e_{23}$、$j = e_3 e_1$和$k = e_{12}$满足@eq:rng-hamilton-rules，因此偶部$C^0$同构于$\mathbb{H}$。
3. 证明$x \mapsto (xu_+, xu_-)$得到$C \cong Cu_+ \times Cu_-$，且$Cu_\pm \cong \mathbb{H}$。因此$C \cong \mathbb{H} \times \mathbb{H}$。
:::

::: exercise exr:talg-fitting1936 {level=4 source=fitting1936}
Fitting不变量能确定主理想整环上的模，但在更大的环上不行 [@fitting1936]。设$R = k[x, y]$，其中$k$是一个域。

1. 证明$R \oplus R/(x, y)$的呈现矩阵为$\begin{bmatrix} 0 & 0 \\ x & y \end{bmatrix}$，并求其Fitting理想。
2. 与@ex:talg-fitting-xy中的理想$(x, y)$比较，并证明这两个模不同构。
3. 在主理想整环上，若两个有限生成模具有相同的Fitting理想，则它们同构。
:::
