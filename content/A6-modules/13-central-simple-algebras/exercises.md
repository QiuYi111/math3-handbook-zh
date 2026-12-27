---
title: 练习
---

::: exercise exr:csa-arith {level=1}
在$(2, -3)_{\mathbb{Q}}$中计算。

1. 计算$(1 + i)(j + ij)$和$(j + ij)(1 + i)$。
2. 计算 $N(1 + i)$、$N(j + ij)$，以及两个乘积的范数，并验证 $N(xy) = N(x)N(y)$。
3. 求$1 + j$的逆。
:::

::: exercise exr:csa-square-minus-one {level=1}
1. 求所有满足$x^2 = -1$的$x \in \mathbb{H}$。
2. 多项式$t^2 + 1$在一个域中至多有两个根。为什么第1小题与这一点不矛盾？
:::

::: exercise exr:csa-which-division {level=1}
判断$(-1, 2)_{\mathbb{Q}}$、$(-1, -3)_{\mathbb{Q}}$和$(3, -3)_{\mathbb{Q}}$中哪些是除环。对于每一个不是除环的情况，给出一个范数为$0$的非零元素。
:::

::: exercise exr:csa-compose-rotations {level=2}
设$r_1$为关于$i$的$\pi/2$度旋转，$r_2$为关于$j$的$\pi/2$度旋转，如@prop:csa-rotations所示。求$r_2 \circ r_1$作为两个四元数乘积的轴与旋转角。用$r_1$和$r_2$的$3 \times 3$矩阵验证答案。
:::

::: exercise exr:csa-iso-rules {level=2}
设$a, b, c \in k$非零，且在$k$中$1 + 1 \neq 0$。利用@lem:csa-quaternion-maps证明下列同构。

1. $(a, b)_k \cong (b, a)_k$.
2. $(a, b)_k \cong (a, -ab)_k$.
3. $(a, b)_k \cong (ac^2, b)_k$.
4. 对$a \neq 1$证明$(a, 1 - a)_k \cong M_2(k)$。
:::

::: exercise exr:csa-det-norm {level=2}
设$\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$是由@eq:csa-fp-matrices给出的同构。

1. 证明对每个$x$成立$\det \varphi(x) = N(x)$。
2. 证明$(-1, -1)_{\mathbb{F}_3}$中范数为$0$的元素恰好有$33$个。
:::

::: exercise exr:csa-real-quaternions {level=2}
设$a, b \in \mathbb{R}$非零。证明：当$a < 0$且$b < 0$时，$(a, b)_{\mathbb{R}} \cong \mathbb{H}$；否则，$(a, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$。
:::

::: exercise exr:csa-conjugate-fields {level=2}
设
$$ A = \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix} $$
在$M_2(\mathbb{Q})$中，两者的平方都是$2$，所以$\sqrt 2 \mapsto A$和$\sqrt 2 \mapsto B$是两个映射$\mathbb{Q}(\sqrt 2) \to M_2(\mathbb{Q})$。求可逆矩阵$U$，使$UAU^{-1} = B$成立，这正是@thm:csa-skolem-noether所保证的。（提示：比较$\mathbb{Q}^2$的基$e_1, Ae_1$和$e_1, Be_1$。）
:::

::: exercise exr:csa-no-embedding {level=2}
1. 设$B \subseteq M_4(k)$为由满足$X \in M_2(k)$的矩阵$\begin{bmatrix} X & 0 \\ 0 & X \end{bmatrix}$构成的集合。求$C_{M_4(k)}(B)$，并验证@thm:csa-double-centralizer。
2. 证明$M_2(k)$不与$M_3(k)$的子代数同构。
3. 证明$\mathbb{H}$不与$M_2(\mathbb{R})$的子代数同构，且与$M_4(\mathbb{R})$的子代数同构。
:::

::: exercise exr:csa-simple-needed {level=2}
1. 设$f, g : k \times k \to M_2(k)$为$f(x, y) = \operatorname{diag}(x, y)$和$g(x, y) = x \cdot 1$。证明两者均为代数同态，并且不存在单位$u$使得$g = ufu^{-1}$成立。@thm:csa-skolem-noether中的哪一假设失效？
2. 设$M_3(k)$中的$B = \{ \operatorname{diag}(x, x, y) \}$。求$C_{M_3(k)}(B)$，并证明@thm:csa-double-centralizer的维数公式不成立。
:::

::: exercise exr:csa-quadratic-subfields {level=2}
1. 设$c \in \mathbb{Q}$不是平方数。证明$\mathbb{Q}(\sqrt c)$同构于$M_2(\mathbb{Q})$的一个子域$K$，且满足$C(K) = K$。由此推出，$M_2(\mathbb{Q})$有次数为$2$的互不同构的子域。
2. 证明$\mathbb{Q}(\sqrt c)$仅在$c < 0$成立时，与$(-1, -1)_{\mathbb{Q}}$的某个子域同构，并找出$c = -1, -2, -3$中的此类子域。
:::

::: exercise exr:csa-count-zeros {level=3}
设 $p$ 为奇素数。证明：当 $p \equiv 1 \pmod 4$ 时，$x^2 + y^2 + 1 = 0$ 在 $\mathbb{F}_p^2$ 中有 $p - 1$ 个解；当 $p \equiv 3 \pmod 4$ 时，有 $p + 1$ 个解。（提示：在第一种情况下，$-1 = s^2$ 且 $x^2 + y^2 = (x + sy)(x - sy)$。在第二种情况下，取一个解，并作过该点的直线。）
:::

::: exercise exr:csa-degree-two {level=3}
设$k$中$1 + 1 \neq 0$，且$A$是$k$上的$4$维中心单代数。证明：对某组$a, b$，有$A \cong (a, b)_k$。（提示：若$A$是除环，取$x \notin k$，在其极小多项式中配方得到$i$，满足$i^2 = a$，并对$i \mapsto -i$应用@thm:csa-skolem-noether。）
:::

::: exercise exr:csa-tensor-quaternions {level=3}
设$A = (a, b)_k$以$1, i, j, ij$为基，设$A' = (a, b')_k$以$1, i', j', i'j'$为基。

1. 证明$i \otimes 1$和$j \otimes j'$生成$A \otimes A'$的一个子代数$B \cong (a, bb')_k$。
2. 证明$1 \otimes j'$和$i \otimes i'$生成的子代数$B' \cong M_2(k)$与$B$可交换。
3. 推导出$A \otimes A' \cong (a, bb')_k \otimes M_2(k)$，所以$[(a, b)_k][(a, b')_k] = [(a, bb')_k]$在$\operatorname{Br}(k)$中。
:::

::: exercise exr:csa-brauer1929 {level=4 source=brauer1929}
这是布劳尔1929年论文中的一个结果。设$D$是$k$上次数为$n$的中心除代数，并设$K \supseteq k$是满足$[K : k] = m$有限的域，它分裂$D$。

1. 同构$D \otimes K \cong M_n(K)$使$V = K^n$成为左$D$-模。证明$V$是自由$D$-模，并推出$n$整除$m$。
2. 设$m = n$。证明作为左$D$-模，$V \cong D$。利用$K$在$V$和$\operatorname{End}_D(D) \cong D^{\mathrm{op}}$上的作用，证明$K$同构于$D$的一个极大子域。
:::

::: exercise exr:csa-cartan-brauer-hua {level=4}
设 $D$ 是一个除环，设 $K \subseteq D$ 是一个除子环，且对 $D$ 中的每个单位 $u$，都有 $uKu^{-1} \subseteq K$。

1. 设 $a \in K$ 和 $b \notin K$。令 $a_1 = bab^{-1}$ 和 $a_2 = (1 + b)a(1 + b)^{-1}$。证明 $a - a_2 = (a_2 - a_1)b$，并推导出 $ab = ba$。
2. 推得$K = D$或$K$位于$D$的中心。
3. 求$\mathbb{H}$中具有这一性质的除子环。
:::

::: exercise exr:csa-compute-split {level=2 compute=true}
对每个奇素数$p < 50$，求$x^2 + y^2 + 1$在$\mathbb{F}_p^2$中$x$坐标最小的零点$(x, y)$，再对该$x$求最小的$y$。写出@eq:csa-fp-matrices的矩阵$J$，并用程序（如`examples/A6/quaternion`中的`Split`）验证$i \mapsto I$和$j \mapsto J$都是乘法的。对哪些$p$有$x = 0$？为什么？
:::

::: exercise exr:csa-lean {level=2 lean=true}
在 Mathlib 中，实例 `littleWedderburn`使有限除环成为域。证明有限除环中的两个元素可交换。

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a := by
  sorry
```
:::
