---
title: 答案与解法
---

## 自我检测

::: answer chk:csa-quaternions
1. $(i + j)^2 = i^2 + ij + ji + j^2 = 2 + 3 = 5$，因为$ji = -ij$。由@eq:csa-norm，得$N(1 + i + j) = 1 - 2 - 3 = -4$。
2. $N(2 + ij) = 4 + 1 = 5$，所以$(2 + ij)^{-1} = \frac{1}{5}(2 - ij)$。
3. 不对。范数是$x_0^2 + x_1^2 - x_2^2 - x_3^2$，且$N(1 + j) = 0$。所以由@prop:csa-quaternion-simple得$(-1, 1)_{\mathbb{Q}} \cong M_2(\mathbb{Q})$。
:::

::: answer chk:csa-central-simple
1. 不对。它的中心是$k$，但严格上三角矩阵构成一个理想，因此它不是单代数。
2. 维数是$4 \cdot 4 = 16$。由@thm:csa-tensor可知，它是中心单代数。
3. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C}$，且由@thm:csa-tensor可知，$A = \mathbb{H}$与单代数$B = \mathbb{C}$的张量积是单的。
:::

::: answer chk:csa-skolem-noether
1. 这里$u = 1 + ij$。此处$ui = i + (ij)i = i + j$和$ju = j + j(ij) = j + i$，所以$ui = ju$和$uiu^{-1} = j$。它是绕$ij$旋转$\pi/2$的旋转。
2. 不对，它会反转乘积：$(E_{12}E_{21})^{\mathsf{T}} = E_{11}$，但$E_{12}^{\mathsf{T}}E_{21}^{\mathsf{T}} = E_{21}E_{12} = E_{22}$。它是同构$M_2(k) \to M_2(k)^{\mathrm{op}}$。
3. $j = \cos(\pi/2) + \sin(\pi/2)\, j$，所以$c_j$是绕$j$旋转$\pi$的旋转。它将$i \mapsto -i$、$j \mapsto j$和$ij \mapsto -ij$分别映到对应元素。
:::

::: answer chk:csa-centralizer
1. 一个与$E_{11}$、$E_{22}$和$E_{33}$可交换的矩阵是对角矩阵，因此中心化子就是该代数本身。它是$\mathbb{Q}^3$，不是单代数。这里成立$3 \cdot 3 = 9$，尽管该定理不适用。
2. 次数$3$，由@prop:csa-maximal-subfield。
3. 由@prop:csa-quaternion-simple的证明可知，$jx - xj = -2x_1\, ij + 2x_3\, i$对$a = b = -1$成立。所以$C_{\mathbb{H}}(j) = \mathbb{R} + \mathbb{R}j$。
:::

::: answer chk:csa-brauer
1. $[\mathbb{H}]^3 = [\mathbb{H}]$。该代数是$M_4(\mathbb{R}) \otimes \mathbb{H} \cong M_4(\mathbb{H})$，维数为$64$。
2. $\mathbb{C}$的中心是$\mathbb{C}$，所以$\mathbb{C}$不是$\mathbb{R}$上的中心单代数。
3. 不对。两者维数均为$16$，但$M_2(\mathbb{H})$的除代数是$\mathbb{H}$，$M_4(\mathbb{R})$的是$\mathbb{R}$，且由@thm:artw-wedderburn可知这些是唯一的。
:::

::: answer chk:csa-little-wedderburn
1. $\Phi_4(t) = t^2 + 1$，因为它的根是$\pm\mathrm{i}$。所以$\Phi_4(3) = 10$。
2. 这里 $q = 3$ 和 $n = 4$，因此每个 $d_i = 2$，方程变为 $80 = 2 + 10m$。但 $78$ 不是 $10$ 的倍数。
3. $x = 0$，$y = 1$：$0 - 2 = -2 = 3$在$\mathbb{F}_5$。
:::

::: answer chk:csa-splitting
1. $\mathbb{Q}(\sqrt{-1})$是次数为$2$的子域$\mathbb{Q} + \mathbb{Q}i$，所以由@prop:csa-subfield-splits它分裂$(-1, -1)_{\mathbb{Q}}$。
2. 是的。$(2, 3)_{\mathbb{Q}} \otimes \mathbb{R} \cong (2, 3)_{\mathbb{R}}$，且$(\sqrt 2 + i)(\sqrt 2 - i) = 2 - 2 = 0$在那里成立，所以它是$M_2(\mathbb{R})$。
3. $1 + I + J + IJ = \begin{bmatrix} 1 + \mathrm{i} & 1 + \mathrm{i} \\ -1 + \mathrm{i} & 1 - \mathrm{i} \end{bmatrix}$.
:::

## 练习题

::: solution exr:csa-arith
1. 由$a = 2$和$b = -3$得：$(1 + i)(j + ij) = j + ij + ij + i(ij) = j + 2ij + 2j = 3j + 2ij$。且$(j + ij)(1 + i) = j + ji + ij + (ij)i = j - ij + ij - 2j = -j$。
2. $N(1 + i) = 1 - 2 = -1$和$N(j + ij) = 3 - 6 = -3$，乘积为$3$。又有$N(3j + 2ij) = 27 - 24 = 3$和$N(-j) = 3$。
3. $N(1 + j) = 1 + 3 = 4$，所以 $(1 + j)^{-1} = \frac{1}{4}(1 - j)$。验证：$(1 + j)(1 - j) = 1 - j^2 = 4$。
:::

::: solution exr:csa-square-minus-one
1. 写出$x = x_0 + v$与$v$的纯部分。然后$x^2 = x_0^2 - N(v) + 2x_0v$。因此$x^2 = -1$迫使$x_0v = 0$和$x_0^2 - N(v) = -1$。若$v = 0$，则$x_0^2 = -1$，这不可能。所以$x_0 = 0$和$N(v) = 1$：根是长度为$1$的纯四元数，构成一个整体球面。
2. 根的界使用了$t^2 + 1 = (t - x)(t + x)$，这需要$x$与$t$可交换。在$\mathbb{H}$中，两个多项式的乘积并不表现为乘积。
:::

::: solution exr:csa-which-division
由@prop:csa-quaternion-norm和@eq:csa-norm可知。对于$(-1, 2)_{\mathbb{Q}}$，$N = x_0^2 + x_1^2 - 2x_2^2 - 2x_3^2$，且$N(1 + i + j) = 0$，所以它不是除环。对于$(-1, -3)_{\mathbb{Q}}$，$N = x_0^2 + x_1^2 + 3x_2^2 + 3x_3^2 > 0$对$x \neq 0$成立，所以它是除环。对于$(3, -3)_{\mathbb{Q}}$，$N = x_0^2 - 3x_1^2 + 3x_2^2 - 9x_3^2$，且$N(i + j) = 0$。
:::

::: solution exr:csa-compose-rotations
由@prop:csa-rotations，$r_1 = c_{u_1}$和$r_2 = c_{u_2}$，其中$u_1 = \frac{1}{\sqrt 2}(1 + i)$和$u_2 = \frac{1}{\sqrt 2}(1 + j)$。于是$r_2 \circ r_1 = c_{u_2u_1}$且
$$ u_2u_1 = \tfrac{1}{2}(1 + i + j + ji) = \tfrac{1}{2}(1 + i + j - ij) . $$
所以 $\cos(\theta/2) = \frac{1}{2}$，$\theta = 2\pi/3$，以及轴是 $\frac{1}{\sqrt 3}(i + j - ij)$。验证：$r_1$将 $i, j, ij$映射到 $i, ij, -j$，且 $r_2$将它们映射到 $-ij, j, i$。因此 $r_2 r_1$将 $i \mapsto -ij$、$j \mapsto i$和 $ij \mapsto -j$映射。它固定了 $i + j - ij$，其迹是 $0 = 1 + 2\cos\theta$。
:::

::: solution exr:csa-iso-rules
每种情况下，$(a, b)_k$中的两个元素$u$、$w$满足另一代数的运算规则，所以由@lem:csa-quaternion-maps给出到$(a, b)_k$的同态。它由@prop:csa-quaternion-simple可知是单的，因而定义域是单代数；两边维数又都是$4$，所以它是单射。

1. $u = j$, $w = i$: $u^2 = b$, $w^2 = a$, $wu = -uw$.
2. $u = i$，$w = ij$：$w^2 = -ab$和$i(ij) = aj = -(ij)i$。
3. $u = ci$, $w = j$: $u^2 = ac^2$.
4. $N(1 + i + j) = 1 - a - (1 - a) = 0$，所以由@prop:csa-quaternion-simple得$(a, 1 - a)_k \cong M_2(k)$。
:::

::: solution exr:csa-det-norm
1. 用$I$、$J$、$IJ$和@eq:csa-fp-matrices，$\varphi(x)$是
$$ \begin{bmatrix} x_0 + (x_2x - x_3y) & -x_1 + (x_2y + x_3x) \\ x_1 + (x_2y + x_3x) & x_0 - (x_2x - x_3y) \end{bmatrix} . $$
它的行列式是$x_0^2 + x_1^2 - (x_2x - x_3y)^2 - (x_2y + x_3x)^2 = x_0^2 + x_1^2 - (x_2^2 + x_3^2)(x^2 + y^2)$。由于$x^2 + y^2 = -1$，该行列式为$N(x)$。
2. 范数为$0$的元素对应奇异矩阵。$M_2(\mathbb{F}_3)$有$81$个矩阵，以及$|\mathrm{GL}_2(\mathbb{F}_3)| = (9 - 1)(9 - 3) = 48$。因此，范数为$0$的元素共有$81 - 48 = 33$个，计$0$个。
:::

::: solution exr:csa-real-quaternions
若$a > 0$，则$a = c^2$和$(a, b)_{\mathbb{R}} \cong (1, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$由@exr:csa-iso-rules和@ex:csa-one-b得出。若$b > 0$，先交换$a$和$b$。若$a, b < 0$，则$u = i/\sqrt{-a}$和$w = j/\sqrt{-b}$满足$u^2 = w^2 = -1$和$wu = -uw$。因此$(-1, -1)_{\mathbb{R}} \cong (a, b)_{\mathbb{R}}$，且这是$\mathbb{H}$。
:::

::: solution exr:csa-conjugate-fields
矩阵$U$必须满足$e_1 \mapsto e_1$和$Ae_1 = e_2 \mapsto Be_1 = e_1 + e_2$。所以$U = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$。验证：$UA = \begin{bmatrix} 1 & 2 \\ 1 & 0 \end{bmatrix} = BU$。原因：$UA^re_1 = B^rUe_1$对$r = 0, 1$成立，而$e_1, Ae_1$是一组基。
:::

::: solution exr:csa-no-embedding
1. 分块矩阵$\begin{bmatrix} P & Q \\ R & S \end{bmatrix}$与$\operatorname{diag}(X, X)$对每个$X$都可交换，当且仅当$P, Q, R, S$与每个$X$都可交换，即它们都是数量矩阵。所以$C(B) = \{ \begin{bmatrix} pI & qI \\ rI & sI \end{bmatrix} \} \cong M_2(k)$，且$4 \cdot 4 = 16$。由定理第3部分，$M_4(k) \cong M_2(k) \otimes M_2(k)$。
2. $M_2(k)$是维数为$4$的单代数。由@thm:csa-double-centralizer可知，$4$会整除$9$。
3. 在$M_2(\mathbb{R})$中，中心化子的维数会是$1$，所以它会是$\mathbb{R}$，且第2部分会给出$\mathbb{H} = C(\mathbb{R}) = M_2(\mathbb{R})$。这是错的，因为$\mathbb{H}$是除环。在$M_4(\mathbb{R}) = \operatorname{End}_{\mathbb{R}}(\mathbb{H})$中，映射$x \mapsto px$构成$\mathbb{H}$的一个副本。
:::

::: solution exr:csa-simple-needed
1. 两个映射都保持加法、乘法以及$1$。若$g = ufu^{-1}$，则$1 = g(1, 0) = uE_{11}u^{-1}$，但右边的秩为$1$。代数$k \times k$不是单的。
2. 一个矩阵与每一个$\operatorname{diag}(x, x, y)$交换，当且仅当它与$E_{33}$交换，即当且仅当它是块对角矩阵，其块的大小为$2$和$1$。因此，$C(B) \cong M_2(k) \times k$的维数为$5$，且$2 \cdot 5 = 10 \neq 9$。
:::

::: solution exr:csa-quadratic-subfields
1. $C_c = \begin{bmatrix} 0 & c \\ 1 & 0 \end{bmatrix}$有$C_c^2 = c$，所以$K = \mathbb{Q} + \mathbb{Q}C_c \cong \mathbb{Q}(\sqrt c)$。它的次数为$2$，所以由@prop:csa-maximal-subfield可得$C(K) = K$。域$\mathbb{Q}(\sqrt 2)$和$\mathbb{Q}(\sqrt 3)$不同构，因为$3$在$\mathbb{Q}(\sqrt 2)$中不是平方。
2. $\sqrt c$的像是某个$x$，满足$x^2 = c$和$x \notin \mathbb{Q}$。如同@exr:csa-square-minus-one中一样，$x$是纯的，且$c = x^2 = -N(x) < 0$。对于$c = -1, -2, -3$，取$x = i$、$i + j$和$i + j + ij$。
:::

::: solution exr:csa-count-zeros
设$p \equiv 1 \pmod 4$，因此对某个$s$有$-1 = s^2$。映射$(x, y) \mapsto (u, v) = (x + sy, x - sy)$是$\mathbb{F}_p^2$上的双射，因为$2s \neq 0$。方程变为$uv = -1$，它有$p - 1$个解$(u, -u^{-1})$。

设$p \equiv 3 \pmod 4$。则$-1$不是平方数。取一个解$(x_0, y_0)$，它由@sec:csa-little-wedderburn保证存在；$y_0 \neq 0$，因为$x_0^2 = -1$无解。直线$(x_0 + \lambda, y_0 + t\lambda)$与曲线相交于满足$\lambda\bigl((1 + t^2)\lambda + 2(x_0 + ty_0)\bigr) = 0$的点。由于$1 + t^2 \neq 0$，每个斜率为$t$的$p$都给出一个新点；只有当切线斜率满足$x_0 + ty_0 = 0$时，这个新点才是$(x_0, y_0)$。直线$x = x_0$再加上$(x_0, -y_0)$。其余每个点恰好落在这些直线中的一条上，所以共有$1 + (p - 1) + 1 = p + 1$个点。
:::

::: solution exr:csa-degree-two
如果$A$不是除环，则由@eq:csa-dim-mnd和@ex:csa-one-b得$A \cong M_2(k) \cong (1, 1)_k$。设$A$是除环，且$x \notin k$。则$k[x]$是域，由@prop:csa-maximal-subfield知其次数为$2$。它的最小多项式是$t^2 + \beta t + \gamma$，且$i = x + \beta/2$满足$i^2 = a = \beta^2/4 - \gamma \in k$。

映射$i \mapsto -i$是$K = k(i)$的自同构。由@thm:csa-skolem-noether知存在单位$j$，满足$jij^{-1} = -i$。则$j^2$与$i$可交换，所以$j^2 \in C(K) = K$，设其为$j^2 = \alpha + \beta' i$。又$j^2$与$j$可交换，而$j(\alpha + \beta' i)j^{-1} = \alpha - \beta' i$。所以$\beta' = 0$，且$b = j^2 \in k$非零。现由@lem:csa-quaternion-maps得$(a, b)_k \to A$。它是单射，因为$(a, b)_k$是单的，且两边维数都是$4$。
:::

::: solution exr:csa-tensor-quaternions
1. $(i \otimes 1)^2 = a$、$(j \otimes j')^2 = bb'$和$(j \otimes j')(i \otimes 1) = ji \otimes j' = -(i \otimes 1)(j \otimes j')$。所以由@lem:csa-quaternion-maps得$(a, bb')_k \to A \otimes A'$，它是单射，因为其定义域是单的。
2. $(1 \otimes j')^2 = b'$和$(i \otimes i')^2 = a^2$，且它们反交换。所以由@exr:csa-iso-rules和@ex:csa-one-b得$B' \cong (b', a^2)_k \cong (b', 1)_k \cong M_2(k)$。两个生成元都与$i \otimes 1$可交换。取$j \otimes j'$：$(1 \otimes j')(j \otimes j') = j \otimes b' = (j \otimes j')(1 \otimes j')$，且$(i \otimes i')(j \otimes j') = ij \otimes i'j' = ji \otimes j'i' = (j \otimes j')(i \otimes i')$。
3. $A \otimes A'$是维数为$16$的中心单代数。由@thm:csa-double-centralizer可知，$C(B)$的维数为$4$。它包含$B'$，其维数为$4$，所以$C(B) = B'$。定理的第3部分给出$A \otimes A' \cong B \otimes B'$。
:::

::: solution exr:csa-brauer1929
1. 除环上的每个模都像向量空间一样是自由的。这里$\dim_k V = nm$且$\dim_k D = n^2$，所以$V \cong D^r$，其中$nm = rn^2$。因此$n \mid m$。
2. 现在$r = 1$，所以$V \cong D$。$D$在$V$上的作用是$K$-线性的，所以$c \in K$通过$D$-线性映射作用在$V$上，且$c \mapsto (v \mapsto cv)$是单同态$K \to \operatorname{End}_D(V) \cong \operatorname{End}_D(D) \cong D^{\mathrm{op}}$。它的像是交换子环，所以也是$D$的子域。它的次数是$n$，所以由@prop:csa-maximal-subfield知它是极大的。
:::

::: solution exr:csa-cartan-brauer-hua
1. 元素$a_1$和$a_2$属于$K$。由$(1 + b)a = a_2(1 + b)$和$ba = a_1b$可得$a + a_1b = a_2 + a_2b$，所以$a - a_2 = (a_2 - a_1)b$。若$a_2 \neq a_1$，则$b = (a_2 - a_1)^{-1}(a - a_2) \in K$，这为假。所以$a_1 = a_2$，然后$a = a_2 = a_1 = bab^{-1}$。
2. 设$K \neq D$，取$c \notin K$，并设$a, b \in K$。则$c \notin K$和$c + b \notin K$，因此由第1部分可知$a$与两者均可交换，故也与$b$可交换。$D$的每一个元素要么在$K$内，要么在其外，所以$a$是中心化的。
3. 由第2部分可知，它们是$\mathbb{H}$以及中心$\mathbb{R}$的子域，例如$\mathbb{Q}$和$\mathbb{R}$。例如，$\mathbb{R} + \mathbb{R}w$不稳定，因为旋转会把$w$转离它所在的直线。
:::

::: solution exr:csa-compute-split
对`Split`的计算结合$I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$和$J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}$给出：

| $p$ | $3$ | $5$ | $7$ | $11$ | $13$ | $17$ | $19$ | $23$ | $29$ | $31$ | $37$ | $41$ | $43$ | $47$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $x$ | $1$ | $0$ | $2$ | $1$ | $0$ | $0$ | $1$ | $2$ | $0$ | $4$ | $0$ | $0$ | $1$ | $2$ |
| $y$ | $1$ | $2$ | $3$ | $3$ | $5$ | $4$ | $6$ | $8$ | $12$ | $13$ | $6$ | $9$ | $16$ | $18$ |

每个$p$都通过了检验。$x = 0$恰好出现在$p \equiv 1 \pmod 4$的情形：这时$y^2 = -1$有解，而当$p \equiv 3 \pmod 4$时，数$-1$不是平方数。
:::

::: solution exr:csa-lean
实例`littleWedderburn`使`D`成为一个域，且`mul_comm`成立。

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a :=
  mul_comm a b
```
:::
