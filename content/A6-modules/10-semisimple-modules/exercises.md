---
title: 练习
---

::: exercise exr:ssm-z12 {level=1}
1. 将$\mathbb{Z}/12$表示为不可分解的$\mathbb{Z}$-模的和。证明$\mathbb{Z}/4$是不可分解的。
2. $\mathbb{Z}/12$是否是半单的？求其极小子模，并证明$(6)$在$\mathbb{Z}/12$中没有补子模。
3. 找出所有直到同构的简单 $\mathbb{Z}/12$-模。
:::

::: exercise exr:ssm-char2 {level=1}
设$k$为一个域，把$M = k[x]/(x^2 - 1)$看作$k[x]$-模。当$\operatorname{char} k \neq 2$成立时，证明$M$是半单的，并找出两个简单直和项。当$\operatorname{char} k = 2$成立时，证明$M$不是半单的。
:::

::: exercise exr:ssm-z36 {level=1}
求 $\mathbb{Z}/36$ 和 $\mathbb{Z}/6 \oplus \mathbb{Z}/36$ 的 socle。把每个 socle 写成同型分量的和。
:::

::: exercise exr:ssm-which-simple {level=1}
判断哪些模是单模，并找出每个单模的自同态环。

1. $\mathbb{Q}$ 作为 $\mathbb{Z}$ 上的模，以及 $\mathbb{Q}$ 作为 $\mathbb{Q}$ 上的模。
2. $k(t)$ 在域 $k(t)$ 上，$k(t)$ 在 $k[t]$ 上。
3. $\mathbb{R}^2$模$\mathbb{R}[x]$，其中$x$对应旋转$\pi/3$。
:::

::: exercise exr:ssm-quaternion-matrix {level=2}
设$\mathbb{H}$为实四元数，$R = M_2(\mathbb{H})$。

1. 证明$\mathbb{H}^2$是单左$R$-模。它的实维数是多少？
2. 求$\operatorname{End}_R(\mathbb{H}^2)$，并证明它与$\mathbb{H}$同构。
3. 求$R$的实维数，以及${}_R R$中$\mathbb{H}^2$的个数。
:::

::: exercise exr:ssm-q-c4 {level=2}
1. 将$\mathbb{Q}[C_4]$写成域的乘积，并求其单模的维数。
2. 对$\mathbb{F}_3[C_4]$和$\mathbb{F}_5[C_4]$做同样的处理。
3. 证明$\mathbb{F}_2[C_4] \cong \mathbb{F}_2[x]/((x+1)^4)$，并求其基座。
:::

::: exercise exr:ssm-f2-dim3 {level=2}
对$\mathbb{F}_2$上维数为$3$的半单$\mathbb{F}_2[x]$-模按同构分类。证明共有$8$类，并为每一类给出一个矩阵。
:::

::: exercise exr:ssm-no-nilpotent-ideal {level=2}
当对某个$n$有$I^n = 0$时，称左理想$I$是幂零的。设$R$为半单环。

1. 设$I$是$R$的一个左理想。证明存在元素$e$，使得$I = Re$，且$e^2 = e$。利用一个补空间$J$，写出$1 = e + f$，其中$e \in I$，$f \in J$。
2. 由此推出：$R$除了$0$之外没有幂零左理想。
3. 找出$T_2(k)$的一个幂零左理想，以及$\mathbb{Z}/8$的一个幂零左理想。
:::

::: exercise exr:ssm-submodules-count {level=2}
1. 设$p$为素数。证明$(\mathbb{Z}/p)^2$恰好有$p + 3$个子模。
2. 证明$\mathbb{Q}[C_6]$恰好有$16$个子模，且每个子模都是理想。
:::

::: exercise exr:ssm-multiplicities {level=2}
设$M = \mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$。将$M$写成单模的直和，并求其同型分量和重数。通过计数满足$2v = 0$的元素$v$来验证@prop:ssm-multiplicity对$S = \mathbb{Z}/2$成立。求$\operatorname{End}_{\mathbb{Z}}(M)$的阶。
:::

::: exercise exr:ssm-real-blocks {level=3}
设$S_1 = \mathbb{R}[x]/(x^2 + 1)$和$S_2 = \mathbb{R}[x]/(x - 1)$，以及$M = S_1^2 \oplus S_2$，为实维数$5$。

1. 在由各直和项的一组基$1, x$组成的基下，写出$x$在$M$上的矩阵$A$。
2. 用@thm:ssm-end-isotypic证明$\operatorname{End}_{\mathbb{R}[x]}(M) \cong M_2(\mathbb{C}) \times \mathbb{R}$。求所有与$A$可交换的实矩阵所构成的空间的实维数。
3. 将这些矩阵描述为分块矩阵。
:::

::: exercise exr:ssm-c2xc2 {level=3}
设$G = C_2 \times C_2$，生成元为$a$和$b$。

1. 证明$\mathbb{F}_3[G] \cong \mathbb{F}_3^4$作为环成立。使用元素$(1 \pm a)(1 \pm b)/4$。
2. 证明$\mathbb{F}_2[G]$不是半单的，且它的基座是由$(1 + a)(1 + b)$张成的一维子空间。
:::

::: exercise exr:ssm-socle-essential {level=3}
设$M$是有限长度的模。证明$M$的每个非零子模$N \neq 0$与$\operatorname{soc}(M)$的交都是非$0$的子模。由此推出：若映射$f : M \to M'$在$\operatorname{soc}(M)$上的限制是单射，则它本身是单射。找出一个$\mathbb{Z}$-模$M \neq 0$，其基座为$0$。
:::

::: exercise exr:ssm-tensor-split {level=3}
用@prop:tnsm-cc证明$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$是半单环。求出它的单模，并与$\mathbb{R}$-代数$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$比较。
:::

::: exercise exr:ssm-schur1905 {level=4 source=schur1905}
施尔以他的引理为基础建立了群特征理论 [@schur1905]。设$G$为有限群，$k = \mathbb{C}$，且$\rho : G \to \operatorname{GL}_n(\mathbb{C})$是使$\mathbb{C}^n$为单$\mathbb{C}[G]$-模的同态。

1. 设$X$为任意$n \times n$矩阵。证明$\bar X = \sum_{g \in G} \rho(g) X \rho(g)^{-1}$与每个$\rho(h)$可交换。
2. 使用@prop:ssm-schur-closed证明$\bar X = (|G| \operatorname{tr} X / n) I$。
3. 对群$C_4$通过$g \mapsto i$作用于$\mathbb{C}^1$的情形，检验第2部分。
:::

::: exercise exr:ssm-maschke1899 {level=4 source=maschke1899}
马施克证明了：特征为$0$时，有限群的每个表示都是单表示的直和 [@maschke1899]。设$G$为有限群，$k$为域且$|G| \neq 0$在$k$中，$V$为$k[G]$-模，$W$为子模。

1. 设$\pi : V \to W$是到$W$的$k$-线性投影。证明$\bar\pi = \frac{1}{|G|} \sum_{g \in G} g \pi g^{-1}$是$k[G]$-线性的，映到$W$，且在$W$上等于$\pi$。
2. 证明$\ker \bar\pi$是$W$的补空间，因此$V$是半单的。
3. 设$G = C_2$，$k = \mathbb{F}_2$，$V = k[G]$，$W$为由$1 + g$张成的一维子空间。证明这种平均化失效，正如@prop:ssm-f2-c2所说的那样。
:::

::: exercise exr:ssm-compute {level=2 compute=true}
使用`examples/A6/semisimple`中的`Dims`和`Test`，或自行编写遵循@alg:ssm-cyclic和@alg:ssm-test的程序。

1. 列出$n \leq 30$时$\mathbb{Q}[C_n]$的简单直和项的维数。检验其个数等于$n$的正因数个数。
2. 列出$n \leq 21$为奇数时$\mathbb{F}_2[C_n]$的简单直和项的个数。对哪些$n$该个数为$2$？
3. 判断哪些元素属于$\{0, 1\}$的$2 \times 2$矩阵在$\mathbb{Q}$上给出半单$V_A$。
:::

::: exercise exr:ssm-lean {level=2 lean=true}
在 Mathlib 中，`IsSimpleModule R M`表示$M$是单$R$-模。证明@thm:ssm-schur形式的舒尔引理：两个单模之间的映射，只要不是$0$，就是双射。

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f := by
  sorry
```
:::
