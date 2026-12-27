---
title: 答案与解法
---

## 自我检测

::: answer chk:talg-tensor-algebra
1. $(x + y)^2 = xx + xy + yx + yy$，且$(x + y)^3$是所有长度为$3$的$8$词的总和。
2. $T^3(\mathbb{Z}^3)$的秩是$3^3 = 27$。和的秩是$1 + 3 + 9 + 27 = 40$。
3. $F(yxy) = E_{21}E_{12}E_{21} = E_{22}E_{21} = E_{21}$，以及$F((xy)^5) = E_{11}^5 = E_{11}$。
:::

::: answer chk:talg-symmetric
1. 秩$4$：$x^3, x^2y, xy^2, y^3$。秩$10$：$x^3, y^3, z^3$，包括$x^2y$这样的六个，以及$xyz$。
2. $(x + y)^3 = x^3 + 3x^2y + 3xy^2 + y^3$。$8$个词分成大小分别为$1, 3, 3, 1$的类。
3. 如同@ex:talg-sym-z2，$\mathbb{Z}/3$是循环模，因此每个$x \otimes y - y \otimes x$都是$0$。这些元素生成的理想是$I$，它等于$0$，并且$S(\mathbb{Z}/3) \cong \mathbb{Z}[x]/(3x)$。
:::

::: answer chk:talg-exterior
1. $(e_1 + e_3) \wedge (e_2 - e_1) = e_{12} - e_{23} + e_{13}$，因为$e_3 \wedge e_2 = -e_{23}$以及$e_3 \wedge e_1 = -e_{13}$。接下来，$e_{13} \wedge e_2 = -e_{123}$，其中唯一的一对是$(3, 2)$。
2. $\binom{4}{2} = 6$。偶部的秩是$1 + 6 + 1 = 8$。
3. $\mathbb{Z}/6$由一个元素生成，因此$\Lambda^2(\mathbb{Z}/6) = 0$。
:::

::: answer chk:talg-determinants
1. 第一个行列式是$-5 = 1$，因此逆矩阵是伴随矩阵$\begin{bmatrix} 1 & 4 \\ 3 & 1 \end{bmatrix}$。第二个行列式是$3$，不是单位元。
2. $\chi_A(x) = \det \begin{bmatrix} x & -1 \\ -t & x \end{bmatrix} = x^2 - t$，以及$A^2 = tI$。
3. $f(e_{i+1}) = e_i$，所以$f$是满射，并且$f(e_1) = 0$。该模不是有限生成的。
:::

::: answer chk:talg-fitting
1. $\operatorname{Fitt}_0 = (60)$，$\operatorname{Fitt}_1 = (2)$和$\operatorname{Fitt}_2 = \mathbb{Z}$。所以$d_1 = 2$，$d_2 = 30$，而这个群是$\mathbb{Z}/2 \oplus \mathbb{Z}/30$。
2. $\mathbb{Z}^2$：$0$，$0$，$\mathbb{Z}$。$\mathbb{Z} \oplus \mathbb{Z}/5$，列$(0, 5)$：$0$，$(5)$，$\mathbb{Z}$。
3. $R/(x^2)$：$(x^2)$和$R$。$R/(x) \oplus R/(x)$：$(x^2)$，$(x)$和$R$。理想$\operatorname{Fitt}_0$一致，但零化子$(x^2)$和$(x)$不一致。
:::

::: answer chk:talg-clifford
1. $e_{12} e_{23} = e_1 e_2 e_2 e_3 = -e_{13}$。对于$e_{123}^2$，$N = 3$，而$a_i$的乘积是$-1$，所以$e_{123}^2 = 1$。
2. $(1 + e_1)^2 = 1 + 2e_1 + e_1^2 = 2(1 + e_1)$。它不是单位元，因为$(1 + e_1)(1 - e_1) = 1 - e_1^2 = 0$。
3. $q(e_1) = q(e_2) = 0$ 和 $B_q(e_1, e_2) = q(1, 1) = 1$。所以 $e_1^2 = e_2^2 = 0$ 和 $e_1 e_2 + e_2 e_1 = 1$。
:::

## 练习题

::: solution exr:talg-dimensions
1. $8$，$4$和$0$。
2. $\binom{n+1}{2} + \binom{n}{2} = \frac{n(n+1) + n(n-1)}{2} = n^2$.
:::

::: solution exr:talg-wedge
$(e_1 + e_2) \wedge (e_1 - e_2) = -e_1 \wedge e_2 + e_2 \wedge e_1 = -2e_{12}$。接下来，$(e_1 + 2e_2) \wedge (3e_1 + 4e_2) = 4e_{12} + 6e_2 \wedge e_1 = -2e_{12}$。两个系数都是坐标矩阵的行列式。
:::

::: solution exr:talg-fitting-z4
$\mathbb{Z}/4$的矩阵是$(4)$，因此得到$\operatorname{Fitt}_0 = (4)$和$\operatorname{Fitt}_1 = \mathbb{Z}$。$\mathbb{Z}/2 \oplus \mathbb{Z}/2$得出$(4)$、$(2)$和$\mathbb{Z}$。$\mathbb{Z}$得出$0$和$\mathbb{Z}$。$\operatorname{Fitt}_1$区分了前两个结果。
:::

::: solution exr:talg-wedge-z2z2
1. $\Lambda^2(M)$由$e_i \wedge e_j$张成。这里$e_1 \wedge e_1 = e_2 \wedge e_2 = 0$和$e_2 \wedge e_1 = -e_1 \wedge e_2$。三个生成元的乘积必有一个重复，所以为$0$。
2. 把$a$换成$2$，会使$ad - bc$改变$2d$，所以该映射在模$2$下良定义，对$b$、$c$和$d$同理。它是双线性的，它在$(x, x)$处的值是$0$。因此它给出一个线性映射$L: \Lambda^2(M) \to \mathbb{Z}/2$，满足$L(e_1 \wedge e_2) = 1$。又因为$2(e_1 \wedge e_2) = (2e_1) \wedge e_2 = 0$，所以$\Lambda^2(M) \cong \mathbb{Z}/2$。
3. 同样，$e_1 \wedge e_2$也是生成元，且$4(e_1 \wedge e_2) = 6(e_1 \wedge e_2) = 0$，所以$2(e_1 \wedge e_2) = 0$。映射$ad - bc$在模$2$下良定义，因为$4$和$6$都是偶数。它把$e_1 \wedge e_2$映到$1$。
:::

::: solution exr:talg-sym-sum
这些包含映射给出$S(M), S(N) \to S(M \oplus N)$（@thm:talg-polynomials），而@thm:tnsm-algebra给出$\Phi(a \otimes b) = ab$。反过来，$(x, y) \mapsto x \otimes 1 + 1 \otimes y$可以延拓为$\Psi$。两个复合映射都固定生成元。当$M = N = R$时，这就是@ex:tnsm-polynomials。
:::

::: solution exr:talg-det-z6
1. 这是@ex:talg-adjugate-zt在$t = 1$处的矩阵。因此在模$6$下，$\det A = 2$和$\operatorname{adj}(A) = \begin{bmatrix} 1 & 5 & 1 \\ 1 & 1 & 5 \\ 5 & 1 & 1 \end{bmatrix}$。由于$2$不是$\mathbb{Z}/6$的单位元，所以$A$不可逆（@prop:talg-det-unit）。
2. $A \cdot 3\operatorname{adj}(A) = 6I = 0$. $3\operatorname{adj}(A)$的第一列是$v = (3, 3, 3)$，且$Av = (6, 6, 6) = 0$。
3. 在$\mathbb{Z}/5$上和$\mathbb{Z}/9$上，$2$都是可逆元，因此$A$在两者中均可逆。
:::

::: solution exr:talg-clifford-split
1. $T(\mathbb{R}) = \mathbb{R}[x]$，且$J_q$由元素$a^2x^2 - a^2$生成，所以$J_q = (x^2 - 1)$。
2. $f(a) = (a, -a)$满足$f(a)^2 = q(a) \cdot 1$，因此它可以扩张为$\Phi$。该映射是$2$维空间之间的满射。幂等元是$(1 \pm e)/2$。
:::

::: solution exr:talg-presented-symmetric
令$\pi: R^n \to M$把$e_i$映到生成元$i$。由@thm:talg-polynomials，得到映射$R[x_1, \dots, x_n] \to S(M)$，它在每个$\ell_j$上为零，因此得到$\Phi: R[x]/J \to S(M)$。反过来，$\pi(v) \mapsto \sum_i v_i x_i + J$是良定义的，因此可以扩张为$\Psi$。两个复合映射都固定生成元不变。对于$\mathbb{Z}/2$，我们得到$\mathbb{Z}[x]/(2x)$。对于$\mathbb{Z} \oplus \mathbb{Z}/3$，由列$(0, 3)$可得$\mathbb{Z}[x_1, x_2]/(3x_2)$。
:::

::: solution exr:talg-fitting-generators
1. 设 $2a + xb = 0$。则 $x$整除 $2a$，且 $x$在唯一分解域 $\mathbb{Z}[x]$中为素元，所以 $a = xg$。然后 $b = -2g$，且 $(a, b) = -g(-x, 2)$。
2. 由列$(-x, 2)$得：$0$，$(2, x)$和$R$。由于$R/(2, x) \cong \mathbb{Z}/2$，$\operatorname{Fitt}_1(I) \neq R$，而$I$需要两个生成元。
3. $R/I$有一个生成元和矩阵$\begin{bmatrix} 2 & x \end{bmatrix}$。所以$\operatorname{Fitt}_0 = (2, x)$和$\operatorname{Fitt}_1 = R$。
:::

::: solution exr:talg-cayley-hamilton-two
1. $A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ca + dc & cb + d^2 \end{bmatrix}$和$(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$。它们的差是$(bc - ad)I$。
2. 由$\chi_A(A) = 0$得$A(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I) = -c_0 I$。这里$c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$可逆。所以$A^{-1} = -c_0^{-1}(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I)$。
:::

::: solution exr:talg-even-clifford
1. 由@eq:talg-blade可知，$e_S e_T$是$e_{S \triangle T}$的倍数，且$|S \triangle T| = |S| + |T| - 2|S \cap T|$。共有$2^{n-1}$个偶子集，因为$(1 + 1)^n + (1 - 1)^n$是它们的两倍。
2. 基是$1, e_{12}$，带有$e_{12}^2 = -1$。所以$a + b e_{12} \mapsto a + bi$是映射到$\mathbb{C}$的同构。
:::

::: solution exr:talg-compute
1. 表格每个单元格中是$e_S e_T = \pm e_{S \triangle T}$，符号由@eq:talg-blade决定，其中每个$a_i = -1$。
2. 该程序验证了对所有$8$个基元素都有$e_S w = w e_S$，并且$w^2 = 1$、$u^2 = (1 + 2w + w^2)/4 = u$。`TestCliffordThree`检验了这些结论。
3. 这些元素给出$\operatorname{Fitt}_1 = (2)$。各余子式为$-8$、$48$和$32$，因此$\operatorname{Fitt}_0 = (8)$。于是$d_1 = 2$，$d_2 = 4$，该群是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$。
:::

::: solution exr:talg-lean
取`ι_sq_zero`作用于$u + v$，并展开平方。四项中两项是平方，因此为零。剩下的一项是$uv + vu = 0$。

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℚ) (u + v)
  rw [map_add, add_mul, mul_add, mul_add, ExteriorAlgebra.ι_sq_zero,
    ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:talg-annihilator-power
1. 第二个包含关系是@prop:talg-fitting-annihilator。对于$a_i \in \operatorname{Ann}(M)$，$\operatorname{diag}(a_1, \dots, a_n)$的各列都是关系，因此$a_1 \cdots a_n \in \operatorname{Fitt}_0(M)$。
2. $\operatorname{Ann}(M) = (2)$、$\operatorname{Ann}(M)^2 = (4)$和$\operatorname{Fitt}_0(M) = (4)$。第一个包含关系是等式，第二个不是。
3. 一个包含$\operatorname{Ann}(M)^n$的素理想也包含$\operatorname{Ann}(M)$。使用第1部分。
:::

::: solution exr:talg-block-det
由转移同态：在$\mathbb{Q}$上，若$\det A \neq 0$，
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix} \begin{bmatrix} I & A^{-1}B \\ 0 & D \end{bmatrix} , $$
并且乘积法则（@thm:det-product）适用。第一个因子按最后几列展开得$\det A$，第二个因子按最前几列展开得$\det D$。因此$g = \det \begin{bmatrix} X & Y \\ 0 & Z \end{bmatrix} - \det X \det Z$是关于这些变量元素的多项式，在每个满足$\det X \neq 0$的整数点处为零。于是$g \cdot \det X$在所有整数点处为零，所以它是$0$。多项式环是整环，因此$g = 0$。

由@eq:talg-det-top：对分块矩阵$N$，有$Ne_1 \wedge \dots \wedge Ne_p = \det A \, e_{1 \dots p}$。对于$j > p$，$Ne_j$是$D$的列中最后$s$个位置之一的分量，加上一个属于$e_1, \dots, e_p$张成空间的向量，后者与$e_{1 \dots p}$的外积为零。剩下的部分是$\det A \det D\, e_{1 \dots p+s}$。
:::

::: solution exr:talg-wedge-rank
由@thm:talg-exterior-basis可知，$\Lambda^n(R^m)$的秩为$\binom{m}{n}$，这对$n > m$而言是$0$，对$n = m$而言是$1$。

1. 同构$R^m \to R^n$给出$\Lambda^n(R^m) \cong \Lambda^n(R^n) \cong R \neq 0$。所以$n \leq m$，由对称性也得$m \leq n$。
2. 设$g$是满射。每个$y_1 \wedge \dots \wedge y_n$都等于$\Lambda^n(g)(x_1 \wedge \dots \wedge x_n)$，其中$x_i$满足$g(x_i) = y_i$，所以$\Lambda^n(g)$是到$\Lambda^n(R^n) \cong R \neq 0$的满射。因此$\Lambda^n(R^m) \neq 0$，且$m \geq n$。
:::

::: solution exr:talg-clifford1878
1. 生成元$e_i$与$e_{123}$的另外两个因子对易，所以$e_i w = w e_i$，且$w$是中心元。由@eq:talg-blade得$w^2 = (-1)^3(-1)^3 = 1$。于是$u_\pm^2 = (1 \pm 2w + 1)/4 = u_\pm$，$u_+ + u_- = 1$且$u_+ u_- = (1 - w^2)/4 = 0$。
2. $i^2 = e_{23}^2 = -1$，$j^2 = e_{13}^2 = -1$和$k^2 = -1$。还有$ij = e_2 e_3 e_3 e_1 = -e_2 e_1 = e_{12} = k$，所以$ijk = k^2 = -1$。这些规则给出@eq:rng-hamilton-rules。因此$a + bi + cj + dk \mapsto a + be_{23} + ce_3e_1 + de_{12}$是同态$\mathbb{H} \to C^0$。它是双射，因为$1, e_{23}, e_{13}, e_{12}$是$C^0$的基。
3. 由于$u_\pm$是中心幂等元且满足$u_+ + u_- = 1$，该映射是代数同构。奇基元素是$\pm$倍偶基元素乘以$w$，且$wu_\pm = \pm u_\pm$，因此$x \mapsto xu_\pm$把$C^0$映到$Cu_\pm$上。维数至多为$4$，总和为$8$，所以$C^0 \cong Cu_\pm$和$C \cong \mathbb{H} \times \mathbb{H}$。
:::

::: solution exr:talg-fitting1936
1. 在生成元$(1, 0)$和$(0, 1)$下，关系为$(0, b)$，其中$b \in (x, y)$。因此关系由$(0, x)$和$(0, y)$张成。$2 \times 2$阶余子式为$0$，所以$\operatorname{Fitt}_0 = 0$，$\operatorname{Fitt}_1 = (x, y)$和$\operatorname{Fitt}_2 = R$。
2. 这些是理想@ex:talg-fitting-xy。在$R \oplus R/(x, y)$中，元素$(0, 1) \neq 0$满足$x \cdot (0, 1) = 0$。在定义域$R$的理想$(x, y)$中，$x$只消去$0$。所以这些模不同构。
3. 由@thm:snf-structure，有$M \cong R/(d_1) \oplus \dots \oplus R/(d_n)$，其中$d_1 \mid \dots \mid d_n$，且允许$d_i = 1$和$d_i = 0$。两个模都使用相同的$n$，并加上$d_i = 1$。由@eq:talg-fitting-pid可知，这些理想确定了乘积$d_1 \cdots d_r$，只差可逆元。零$d_i$放在最后，因此其个数为$n$减去满足$d_1 \cdots d_r \neq 0$的最大$r$。非零$d_r$是这些乘积的商。
:::
