---
title: 练习
---

::: exercise exr:flen-z360 {level=1}
求$\mathbb{Z}/360$的长度、它的合成因子，以及一个合成列。
:::

::: exercise exr:flen-kx3 {level=1}
设$k$是一个域。求$k[x]/(x^3)$作为$k[x]$-模的一个合成列，并证明它是唯一的。再求$\mathbb{Q}[x]/(x^3 - x)$的两个合成列。
:::

::: exercise exr:flen-prufer-fg {level=1}
证明$\mathbb{Z}(p^\infty)$不是有限生成的。用到每个有限子集都包含在某个$H_k$中。
:::

::: exercise exr:flen-which-finite {level=1}
下列$\mathbb{Z}$-模中，哪些具有有限长度：$\mathbb{Z}/8 \oplus \mathbb{Z}/9$、$\mathbb{Q}$、$\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$和$\mathbb{Q}/\mathbb{Z}$？长度有限时给出长度。
:::

::: exercise exr:flen-matrix-length {level=2}
设$k$是一个域，$R = M_2(k)$。

1. 证明第二列为$0$的矩阵构成左理想$C_1$，且$C_1$是单模。
2. 求$\ell({}_R R)$。当$k = \mathbb{F}_q$时，证明$R$作为左模恰好有$q + 1$个合成列。
:::

::: exercise exr:flen-z8 {level=2}
1. 证明$\mathbb{Z}/8$的每个自同态要么幂零要么可逆，并求出所有幂零的自同态。
2. 求$\mathbb{Z}/12$的一个既非幂零也非可逆的自同态，并说明它与@cor:flen-nilpotent-or-unit的不同之处。
:::

::: exercise exr:flen-fitting-matrix {level=2}
设$A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 1 & 3 \end{bmatrix}$在$\mathbb{Q}$上。求$A$、$A^2$和$A^3$的秩，@thm:flen-fitting的$n$，以及$\ker A^n$和$A^n(\mathbb{Q}^3)$的基。在由这两个基组成的基下写出$A$的矩阵。
:::

::: exercise exr:flen-t2-ideals {level=2}
设$k$是一个域，$T_2(k)$是$2 \times 2$上三角矩阵。

1. 求$T_2(k)$中所有$k$上维数为$1$的左理想。
2. 其中哪些也是右理想？
:::

::: exercise exr:flen-local-examples {level=2}
判断下列哪些环是局部环，并对是局部环的，求$\mathfrak{m}$：$\mathbb{Z}/27$、$\mathbb{Z}/12$、$\mathbb{R}[x]/(x^2 + 1)$、$\mathbb{R}[x]/(x^2 - 1)$、$\mathbb{Q}[[x]]$，以及环$M_2(k)$。
:::

::: exercise exr:flen-length-lattice {level=3}
设$N$和$K$是有限长度模$M$的子模。

1. 由第二同构定理，$(N + K)/K \cong N/(N \cap K)$。由此推出
$$ \ell(N + K) + \ell(N \cap K) = \ell(N) + \ell(K) . $$
2. 用$M = \mathbb{Z}/60$、$N = (4)$和$K = (6)$验证这个公式。
:::

::: exercise exr:flen-noetherian-onto {level=3}
1. 设$M$是诺特环且$f : M \to M$是满射。证明$f$是单射。使用链$\ker f^k$。
2. 设$M$是阿廷环且$f : M \to M$是单射的。证明$f$是满射的。利用链$f^k(M)$。
3. 给出一些例子，说明这两个前提条件不能互换。
:::

::: exercise exr:flen-cancel {level=3}
设$M$、$N$和$N'$具有有限长度，且$M \oplus N \cong M \oplus N'$。用@thm:flen-krull-schmidt证明$N \cong N'$。证明对$\mathbb{Z}$-模$M = \mathbb{Z}^{(\mathbb{N})}$（即$\mathbb{Z}$的可数无穷多个直和的直和）、$N = \mathbb{Z}$和$N' = 0$，消去律不成立。
:::

::: exercise exr:flen-local-one-minus {level=3}
设$R \neq 0$是一个环。

1. 证明$R$是局部环，当且仅当对每个$x \in R$，$x$或$1 - x$是单位。
2. 证明$R$是局部环，当且仅当$R$恰好有一个极大左理想。
:::

::: exercise exr:flen-length-two {level=3}
设$p$是一个素数。求所有长度为$2$且两个合成因子都为$\mathbb{Z}/p$的$\mathbb{Z}$-模，按同构分类。其中哪些不可分解？对两个因子都为$k[x]/(x)$的$k[x]$-模做同样的工作。
:::

::: exercise exr:flen-remak1911 {level=4 source=remak1911}
兰兰证明了有限群作为直积的不可分解因子在同构意义下是唯一的 [@remak1911]。克鲁尔证明了带有算子且满足链条件的阿贝尔群，即有限长度模，其不可分解因子在同构意义下也是唯一的 [@krull1925]。

1. 证明$\mathbb{Z}/4 \oplus \mathbb{Z}/2$恰好有四种方式写成阶为$4$和阶为$2$的两个不可分解子群的直和。
2. 证明第1部分中阶为$2$的直和项并不都是同一个子群，但都同构。
3. 由@thm:flen-krull-schmidt推导有限阿贝尔群的雷马克定理。
:::

::: exercise exr:flen-lam2001 {level=4 source=lam2001}
兰兰说明了交换论证需要局部自同态环 [@lam2001]。设$R$是一个交换整环，分式域为$F$，且$I \neq 0$是一个理想。

1. 证明每个$R$-线性映射$f : I \to I$都是乘以某个元素$q \in F$，其中$qI \subseteq I$。由此推出，当$I$是主理想时，$\operatorname{End}_R(I) \cong R$。
2. 证明当$R = \mathbb{Z}$和$I = 6\mathbb{Z}$时，以及当$R = \mathbb{Z}[\sqrt{-5}]$和$I = (2, 1 + \sqrt{-5})$时，$\operatorname{End}_R(I)$都不是局部环。
3. 设$M = \mathbb{Z} \oplus \mathbb{Z} = M_1 \oplus M'$，其中$M_1 = \mathbb{Z} \oplus 0$和$M' = 0 \oplus \mathbb{Z}$。同时设$M = N_1 \oplus N_2$，其中$N_1 = \mathbb{Z}(2, 1)$和$N_2 = \mathbb{Z}(3, 2)$。证明$N_1 \oplus M'$和$N_2 \oplus M'$都不等于$M$，因此@lem:flen-exchange的结论不成立。
:::

::: exercise exr:flen-compute {level=2 compute=true}
使用`examples/A6/length`中的`Factors`和`PolyLength`，或使用你自己编写、遵循@alg:flen-length的程序。

1. 按不变因子列出阶为$n \leq 200$的阿贝尔群，并给出每个群的长度和合成因子。
2. 验证长度和因数只依赖于$n$。哪个$n \leq 200$拥有的群最多？
3. 求 $\ell(\mathbb{F}_2[x]/(x^{15} - 1))$ 和 $\ell(\mathbb{F}_3[x]/(x^{8} - 1))$。
:::

::: exercise exr:flen-lean {level=2 lean=true}
在 Mathlib 中，`IsNilpotent x`表示存在$n$使得$x^n = 0$。证明在$\mathbb{Z}/8$中$2$是幂零元。给出指数，并让`decide`检验这个幂。

```lean
example : IsNilpotent (2 : ZMod 8) := by
  sorry
```
:::
