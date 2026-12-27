---
title: 练习
---

::: exercise exr:proj-z2-z4 {level=1}
设$R = \mathbb{Z}/4$，并令$p: R \to \mathbb{Z}/2$是约化映射$n \mapsto n \bmod 2$，它是$R$-模到$\mathbb{Z}/2$的满射。

1. 证明 $\ker p = 2R = \{0, 2\}$，且 $2R \cong \mathbb{Z}/2$作为 $R$-模。
2. 证明$p$没有截面：不存在满足$ps = \mathrm{id}$的同态$s: \mathbb{Z}/2 \to R$。（提示：$s(1)$必须满足$2s(1) = 0$。）
3. 推出$\mathbb{Z}/2$在$\mathbb{Z}/4$上不是投射模，尽管它是自由模$R$的子模。
:::

::: exercise exr:proj-z2-z6 {level=1}
1. 在$R = \mathbb{Z}/6$上，找出约化$R \to \mathbb{Z}/2$的一个截面，并证明$\mathbb{Z}/2$是投射$R$-模。
2. 在$R = \mathbb{Z}/12$上证明：$9$是幂等元，并且$9R \cong \mathbb{Z}/4$。$\mathbb{Z}/4$是$\mathbb{Z}/12$上的投射模吗？
3. $\mathbb{Z}/2$是否是$\mathbb{Z}/12$上的射影模？
:::

::: exercise exr:proj-zn-not-projective {level=1}
设 $n \geq 2$。用三种方法证明$\mathbb{Z}/n$不是投射$\mathbb{Z}$-模。

1. 由@thm:proj-equivalent的第二种形式，取正合列$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$。
2. 由@thm:proj-pid-free即得。
3. 由定义证明：$\mathbb{Z}/n$的恒等映射不能通过$\mathbb{Z} \to \mathbb{Z}/n$提升，因为每个同态$\mathbb{Z}/n \to \mathbb{Z}$都是$0$。
:::

::: exercise exr:proj-trace-rank {level=1}
让$e = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \\ 0 & 0 & 0 \end{pmatrix}$作用于列向量$\mathbb{Q}^3$。

1. 验证$e^2 = e$，并求$e$的迹与秩。
2. 求$e$的像与核。
3. 求一个可逆的$g$，使得$g^{-1}eg = \operatorname{diag}(1, 1, 0)$。
4. 把$e$的各元素对$2$取模。结果在$\mathbb{F}_2$上是否幂等？它的迹和秩分别是多少？
:::

::: exercise exr:proj-sum-projective {level=1}
1. 在$R = \mathbb{Z}/6$上证明：$3R \oplus 4R$是自由模，尽管两个直和项都不是自由模。
2. 在$\mathbb{Z}$上，证明$\mathbb{Z} \oplus \mathbb{Z}/2$不是投射模。
3. 在$S = M_2(k)$上，证明$V \oplus V$是秩为$1$的自由模，其中$V = k^2$是列模。
:::

::: exercise exr:proj-rank-one-q {level=2}
设 $e = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in M_2(\mathbb{Q})$。

1. 证明$e$的幂等性且秩为$1$，当且仅当$d = 1 - a$且$a(1 - a) = bc$。（提示：使用@prop:proj-trace-rank及恒等式$e^2 - (\operatorname{tr} e)e + (\det e)I = 0$。）
2. 列出秩为$1$且满足$a = 0$的幂等元。
3. 证明秩为$1$的两个幂等元在$M_2(\mathbb{Q})$中是共轭的，并求出$g$与$g^{-1}\begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}g = \operatorname{diag}(1, 0)$。
:::

::: exercise exr:proj-q-not-projective {level=2}
证明$\mathbb{Q}$不是投射$\mathbb{Z}$-模。（提示：如果$\mathbb{Q}$是自由模$F$的直接和项，其基为$(b_j)$，把$x = 1$在$F$中的像写成$\sum c_j b_j$。利用：对元素$y_t \in \mathbb{Q}$，有$x = 2^t y_t$，对每个$t \geq 1$成立。）
:::

::: exercise exr:proj-triangular {level=2}
设$R = T_2(k)$：域$k$上的$2 \times 2$上三角矩阵环。

1. 证明$R = Re_{11} \oplus Re_{22}$，并求两个直和项在$k$上的维数。
2. 证明两个直和项都不是自由模，并且彼此不同构。
3. 设$S_2 = k$，其中$\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$按乘以$d$作用。证明$S_2$是$Re_{22}$的商模，且不是投射模。（提示：截面会把$1$映到$Re_{22}$中的元素$v$，且$kv$是子模。）
:::

::: exercise exr:proj-length-two {level=2}
设$R$交换，$(a_1, a_2)$是幺模行，且$a_1b_1 + a_2b_2 = 1$。

1. 证明$(a_1\ a_2): R^2 \to R$的核是自由模，基为$(-a_2, a_1)$。（提示：对核中的元素$(u, v)$，令$t = b_1v - b_2u$。）
2. 证明$\begin{pmatrix} a_1 & a_2 \\ -b_2 & b_1 \end{pmatrix}$可逆，因此该行是某个可逆矩阵的第一行。
3. 在$\mathbb{Q}[x]$上把1和2应用于行$(1 + x, x)$。
:::

::: exercise exr:proj-resolve-z4 {level=2}
设 $R = \mathbb{Z}/4$。

1. 证明$\cdots \xrightarrow{2} R \xrightarrow{2} R \xrightarrow{2} R \to \mathbb{Z}/2 \to 0$是$\mathbb{Z}/2$的自由分解，其中约化之后的每个映射都是乘以$2$。
2. 证明$\mathbb{Z}/2$不存在由有限生成自由$R$-模构成的有限长度自由分辨率。（提示：@lem:exsq-alternating-product）
:::

::: exercise exr:proj-compute-ideal {level=2 compute=true}
设 $R = \mathbb{Z}[\sqrt{-5}]$ 和 $Q = (3, 1 + \sqrt{-5})$。

1. 证明 $Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$。
2. 设 $\psi(r, s) = 3r + (1 + \sqrt{-5})s$ 和 $\varphi(x) = \bigl(x, \tfrac{-1 + \sqrt{-5}}{3}x\bigr)$。证明 $\varphi$ 将 $Q$ 映射到 $R^2$，且 $\psi\varphi = \mathrm{id}_Q$。
3. 求$\varphi\psi$的矩阵$e$，并用`examples/A6/projective`或自编程序验证$e^2 = e$、$\operatorname{tr} e = 1$，以及$e$的秩为$1$。
4. 将$e$与@eq:proj-ideal-idempotent的幂等元进行比较。
:::

::: exercise exr:proj-lean-projective {level=2 lean=true}
在 Mathlib 中，`Module.Projective R P`表示$P$是投射$R$-模，实例`Module.Projective.of_free`使每个自由模都是投射模。证明$\mathbb{Z}^2$是投射$\mathbb{Z}$-模。

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  sorry
```
:::

::: exercise exr:proj-dual-basis {level=3}
证明：左$R$-模$P$是投射模，当且仅当存在集族下标$J$上的元素$x_j \in P$和同态$f_j: P \to R$（下标为$j$），满足以下性质：对每个$x \in P$，只有有限多个$f_j(x)$非零，且$x = \sum_j f_j(x)x_j$。对$I$（见@sec:proj-ideal）中的理想，求出这样的$x_1$、$x_2$、$f_1$、$f_2$。
:::

::: exercise exr:proj-ideal-three {level=3}
设 $R = \mathbb{Z}[\sqrt{-5}]$、$I = (2, 1 + \sqrt{-5})$ 和 $Q = (3, 1 + \sqrt{-5})$。

1. 证明 $Q$ 不是主理想。
2. 证明$x \mapsto \frac{1 + \sqrt{-5}}{2}x$将$I$映满$Q$，并推出$I \cong Q$（作为$R$-模）。
3. 推出$Q$是投射模，但不是自由模。
:::

::: exercise exr:proj-not-projective-m {level=3}
设$R = k[x, y]$，其中$k$是域，并设$\mathfrak{m} = (x, y)$。对$R$-模$M$，商$M/\mathfrak{m}M$是$k = R/\mathfrak{m}$上的向量空间。

1. 证明 $\dim_k R^n/\mathfrak{m}R^n = n$ 和 $\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$。
2. 证明 $(M \oplus N)/\mathfrak{m}(M \oplus N) \cong M/\mathfrak{m}M \oplus N/\mathfrak{m}N$。
3. 用@thm:proj-koszul证明：若$\mathfrak{m}$是投射模，则$R^2 \cong \mathfrak{m} \oplus R$。由此推出$\mathfrak{m}$不是投射模，尽管它是$R$的子模。
:::

::: exercise exr:proj-conjugate {level=3}
设$e, f \in M_n(R)$为幂等元，满足$R^n e \cong R^n f$和$R^n(1 - e) \cong R^n(1 - f)$。

1. 把两个同构拼成一个双射同态$\theta: R^n \to R^n$，并证明$\theta(u) = ug$，其中$g \in M_n(R)$可逆。
2. 证明 $eg = gf$，因此 $f = g^{-1}eg$。
3. 推出@prop:proj-trace-rank的最后一句。
:::

::: exercise exr:proj-kaplansky {level=4 source=kaplansky1958}
交换环$R$称为局部环，若它的非单位元构成一个理想$\mathfrak{m}$。设$R$是局部环，且$k = R/\mathfrak{m}$。

1. 对$R$证明中山引理：若$M$是有限生成$R$-模且$M = \mathfrak{m}M$，则$M = 0$。（提示：取最短的生成元组$m_1, \dots, m_n$，写成$m_1 = r_1m_1 + \cdots + r_nm_n$，其中$r_i \in \mathfrak{m}$；那么$1 - r_1$是单位。）
2. 设$P$有限生成且投射，且$x_1, \dots, x_n \in P$映到$P/\mathfrak{m}P$在$k$上的一组基。证明$x_1, \dots, x_n$生成$P$。
3. 设$p: R^n \to P$将$e_i$映到$x_i$。证明$R^n \cong P \oplus \ker p$，并利用1和在$k$上的维数证明$\ker p = 0$。因此$P$是自由模。
4. 证明$\mathbb{Z}/4$和$k[x]/(x^2)$是局部环，并再次推出@exr:proj-z2-z4的第3部分。
:::

::: exercise exr:proj-unimodular-completion {level=4 source=suslin1976}
设$R$交换，$a = (a_1, \dots, a_n)$是幺模行。

1. 假设$a$是可逆矩阵$g \in M_n(R)$的第一行。证明$a: R^n \to R$的核是自由的，基为$g^{-1}e_2, \dots, g^{-1}e_n$。
2. 推出：$(x, y, z)$在@prop:proj-sphere所给的环上不是可逆$3 \times 3$矩阵的第一行。
3. 假设 $a_1b_1 + a_2b_2 = 1$。证明 $\begin{pmatrix} a_1 & a_2 & a_3 \\ -b_2 & b_1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ 的行列式为 $1$。
4. 用@thm:proj-quillen-suslin证明：$k[x_1, \dots, x_m]$上的每个幺模行都是某个可逆矩阵的第一行。
:::
