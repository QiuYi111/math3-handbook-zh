---
title: 练习
---

::: exercise exr:artw-q-m2q {level=1}
设 $R = \mathbb{Q} \times M_2(\mathbb{Q})$。

1. 求出所有互不同构的单$R$-模，以及每个模的自同态环。
2. 将${}_R R$表示为单模的直和，并检查其在$\mathbb{Q}$上的维数。
:::

::: exercise exr:artw-m3h {level=1}
设$R = M_3(\mathbb{H})$。求$\dim_{\mathbb{R}} R$、单$R$-模$S$和$\dim_{\mathbb{R}} S$。证明$\operatorname{End}_R(S) \cong \mathbb{H}$，并求$S$在${}_R R$中的重数。
:::

::: exercise exr:artw-c-c4 {level=1}
证明$\mathbb{C}[C_4] \cong \mathbb{C}^4$，利用$C_4 = \langle x \rangle$。求出具有$e$的原始幂等元$xe = ie$。
:::

::: exercise exr:artw-which-simple {level=1}
判断下列环是否为单环，是否为半单环：$M_3(\mathbb{F}_5)$，$\mathbb{Z}/7 \times \mathbb{Z}/7$，$\mathbb{H}$，上三角矩阵环$T_2(\mathbb{Q})$，Weyl代数$A_1(\mathbb{Q})$，以及$\mathbb{Z}$。
:::

::: exercise exr:artw-m2z-ideals {level=2}
1. 求由$\begin{bmatrix} 4 & 6 \\ 0 & 10 \end{bmatrix}$生成的$M_2(\mathbb{Z})$的双边理想。
2. 设$L$为行向量属于$\mathbb{Z}(1, 2)$的整数矩阵的集合。证明$L$是左理想，但不是双边理想。
3. 证明 $M_2(\mathbb{Z})/M_2(n\mathbb{Z}) \cong M_2(\mathbb{Z}/n)$，并找出使它成为单环的 $n$。
:::

::: exercise exr:artw-r-c3 {level=2}
设 $C_3 = \langle x \rangle$。证明 $\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$，其中两个中心幂等元为 $\frac{1}{3}(1 + x + x^2)$ 和 $\frac{1}{3}(2 - x - x^2)$。将 $\mathbb{C}[C_3]$ 和 $\mathbb{Q}[C_3]$ 表示为域的乘积。
:::

::: exercise exr:artw-d4-q8 {level=2}
设 $D_4 = \langle r, s \mid r^4 = s^2 = 1, \ srs^{-1} = r^{-1} \rangle$。

1. 证明 $\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$。使用中心幂等元 $\frac{1}{2}(1 \pm r^2)$，将 $r$ 和 $s$ 映射到 $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ 和 $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$。
2. 求$\mathbb{R}[D_4]$的中心的基，并用第1部分检验它的维数。
:::

::: exercise exr:artw-center-mnd {level=2}
设$D$为除环。证明$M_n(D)$的中心是数量矩阵$cI$的集合，其中$c$在$D$的中心里。由此推出：若$M_n(D) \cong M_m(D')$且$D, D'$都是域，则$n = m$且$D \cong D'$。
:::

::: exercise exr:artw-q-c3c3 {level=2}
证明$\mathbb{Q}[C_3 \times C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$和$\mathbb{Q}[C_9] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3) \times \mathbb{Q}(\zeta_9)$。证明这两个环不同构，尽管在$\mathbb{C}$上它们都成为$\mathbb{C}^9$。
:::

::: exercise exr:artw-brauer-fails {level=2}
设$R = T_3(\mathbb{Q})$为上三角$3 \times 3$矩阵环。

1. 证明$\mathbb{Q} E_{11}$和$\mathbb{Q} E_{13}$是$R$的极小左理想。
2. 其中哪一个是某个幂等元$e$的$Re$，哪一个在${}_R R$中有补？与@lem:artw-brauer比较。
:::

::: exercise exr:artw-weyl-char-p {level=3}
设$k$为特征$\operatorname{char} k = p > 0$的域，且设$A$是$k$上由$X$和$\partial$生成的环，其中$\partial X - X \partial = 1$。证明$X^p$在$A$的中心中。让$X$按$x$作用，$\partial$按$d/dx$作用。用模$k[x]$证明$X^p \neq 0$，用模$k[x]/(x^p)$证明$A X^p \neq A$。因此$A$不是单的。
:::

::: exercise exr:artw-central-idempotents {level=3}
设 $R \cong R_1 \times \dots \times R_r$，其中每个 $R_i$为单元素。证明 $R$ 的每一个双边理想都是一个子集 $S$ 的乘积 $\prod_{i \in S} R_i$，因此 $R$ 恰好有 $2^r$ 个双边理想。设 $e_i$ 为 $R_i$ 的单位元，作为 $R$ 中的一个元素。证明 $e_1, \dots, e_r$ 是 $e \neq 0$ 中唯一的中心幂等元，且它们不是其他两个正交的中心幂等元之和，除了 $0$。
:::

::: exercise exr:artw-dim8 {level=3}
1. 列出维度为 $8$ 的半单 $\mathbb{C}$-代数，直到同构。
2. 证明：对任意群$G$，$M_2(\mathbb{C})^2$都不是$\mathbb{C}[G]$。在阿贝尔群中，哪一个是$\mathbb{C}[G]$？$G$
:::

::: exercise exr:artw-end-infinite {level=3}
设$V$是域$k$上的可数无限维向量空间，且$R = \operatorname{End}_k(V)$。证明有限秩映射构成双边理想$I$，且$0 \neq I \neq R$。设$v_1, v_2, \dots$是$V$的基，$W_m = \langle v_1, \dots, v_m \rangle$。利用左理想$\{f : f(W_m) = 0\}$证明$R$不是左阿廷环。
:::

::: exercise exr:artw-wedderburn1908 {level=4 source=wedderburn1908}
设$A$是域$k$上的有限维代数。

1. 证明两个幂零双边理想之和仍是幂零的。由此可得$A$存在最大的幂零双边理想$N$。
2. 证明除$0$外，$A/N$没有其他幂零双边理想。结合@thm:artw-no-nilpotent推出$A/N$是半单的。
3. 求$N$和$A/N$（针对$A = T_2(k)$），并证明你的$N$是最大的幂零理想。
:::

::: exercise exr:artw-artin1927 {level=4 source=artin1927}
阿廷假设左理想同时满足升链条件和降链条件。本题说明，去掉升链条件后，仅凭降链条件能推出多远。

1. 设$R$是左阿廷环，无零因子，且$a \neq 0$。利用链$Ra \supseteq Ra^2 \supseteq \dots$证明$a$有左逆。由此推出$R$是除环。
2. 证明：一个左阿廷环，若除了$0$外没有幂零元，则它是有限个除环的乘积。
3. 证明$\mathbb{Z}$没有零因子，但不是除环。是哪个条件不成立？
:::

::: exercise exr:artw-compute {level=2 compute=true}
使用`examples/A6/wedderburn`中的`CyclicQ`、`RealCyclic`和`AbelianQ`，或使用你自己编写的、遵循@alg:artw-blocks的程序。

1. 对$n \leq 24$，列出$\mathbb{Q}[C_n]$的各域的维数，以及$\mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b$中成对的$(a, b)$。验证$a + 2b = n$。
2. 对哪些$n \leq 24$，$\mathbb{Q}[C_n]$和$\mathbb{R}[C_n]$的因子个数相同？
3. 证明$16$阶的五个阿贝尔群给出五个不同的环$\mathbb{Q}[G]$。
:::

::: exercise exr:artw-lean {level=2 lean=true}
在 Mathlib 中，`IsSimpleRing R`表示$R$是单环。仿照@thm:artw-matrix-simple证明$M_2(\mathbb{Q})$是单环。

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := by
  sorry
```
:::
