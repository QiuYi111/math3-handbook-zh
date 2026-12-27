---
title: 练习
---

::: exercise exr:modr-s3-simples {level=1}
证明平凡模和$V_0$是仅有的单$\mathbb{F}_2[S_3]$-模。利用@sec:modr-indecomposable中的$\dim J = 1$。
:::

::: exercise exr:modr-a4-regular {level=1}
证明$A_4$有$3$个$2$-正则元素类和$2$个$3$-正则元素类。有多少个单$\overline{\mathbb{F}}_3[A_4]$-模？
:::

::: exercise exr:modr-c3-radical {level=1}
设 $G = \langle g \rangle \cong C_3$。证明 $J(\mathbb{F}_3[G])$ 的基为 $g - 1$、$(g - 1)^2$。
:::

::: exercise exr:modr-c7 {level=1}
求三个单$\mathbb{F}_2[C_7]$-模在$g$处的Brauer字符，其中$F$如@sec:modr-brauer所示。
:::

::: exercise exr:modr-cyclic-snf {level=2}
证明@prop:modr-cyclic-p的第2部分，不使用若尔当标准形。利用@thm:snf-elementary对$k[x]$上的模进行处理。
:::

::: exercise exr:modr-p-group-count {level=2}
证明 @prop:modr-p-group 的第一部分通过计数法。设 $G$ 是一个作用在有限 $\mathbb{F}_p$ 空间 $V \ne 0$ 上的 $p$-群。证明固定向量的个数能被 $p$ 整除。然后考虑特征为 $p$ 的任意 $k$。
:::

::: exercise exr:modr-s3-reduction {level=2}
设$\rho$为$S_3$在$\mathbb{Z}^3$中元素和为$0$的格$L$上的表示。求$L/3L$在$\mathbb{F}_3$上的一条合成列，从而检验$\chi_2$在$D_{S_3, 3}$中的那一行。对$\mathbb{F}_2$上的$L/2L$做同样的事。
:::

::: exercise exr:modr-coprime-brauer {level=2}
设$p \nmid |G|$。用@cor:modr-coprime证明每个Brauer字符$\varphi_j$都是不可约特征标，且$\varphi_V$在同构意义下决定$k[G]$-模$V$。
:::

::: exercise exr:modr-cyclic-cartan {level=2}
设$G = C_p \times C_m$且$p \nmid m$，又设$k \supseteq F$为代数闭的。求$l$、单模、行列式$D$和$C$。
:::

::: exercise exr:modr-klein {level=2}
设$k = \mathbb{F}_2$、$G = \langle a, b \rangle \cong C_2 \times C_2$，并设$n \ge 1$。在$V = k^n \oplus k^n$上，令$a$按$(u, w) \mapsto (u, w + u)$作用，令$b$按$(u, w) \mapsto (u, w + Nu)$作用，其中$N = J_n(0)$。证明这是一个模，且每个自同态都具有形式$(u, w) \mapsto (Tu, Tw + Su)$，其中$T$是$N$的多项式。由此推出$V$不可分解。
:::

::: exercise exr:modr-abelian-count {level=3}
直接证明abelian$G$情形的@thm:modr-number-simples。写$G = P \times H$，其中$P$是$p$-群，$p \nmid |H|$，并使用@prop:modr-p-group。
:::

::: exercise exr:modr-defect-column {level=3}
在@thm:modr-defect-zero中，令$S = \bar\chi$。证明$D$中$S$所在列只有一个非零项：它位于$\chi$所在的行，值为$1$；并证明$P_S = S$。验证这与@thm:modr-cdc一致。然后验证：对于偶数阶元素，$S_3$中$\chi_2$的值为零。
:::

::: exercise exr:modr-a4-cartan {level=3}
求$A_4$在$p = 2$处、关于$k \supseteq \mathbb{F}_4$的$D$和$C$。求主不可分解模。
:::

::: exercise exr:modr-cauchy-binet {level=3}
用柯西-比内公式，把$\det D^{\mathsf T}D$写成$D$的若干子式的平方之和。用这种方法，求$S_4$在$p = 2$处的$\det C = 8$，以及$S_3$在$p = 3$处的$\det C = 3$。
:::

::: exercise exr:modr-reciprocity {level=4 source=serre1977}
分三步证明@thm:modr-cdc。

1. 证明$\dim_k \operatorname{Hom}_{k[G]}(P_j, M)$等于$S_j$作为$M$的合成因子的重数。
2. 已知[@serre1977，第三部分]：$P_j$可以提升为一个表示，其特征$\Phi_j$满足：对每个$\chi$，$\langle \Phi_j, \chi \rangle = \dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi)$成立。证明$\Phi_j = \sum_\chi d_{\chi j}\chi$。
3. 比较 Brauer 特征在 $p$-正则类上的取值。
:::

::: exercise exr:modr-brauer-nesbitt {level=4 source=brauernesbitt1941}
分三步证明@thm:modr-brauer-nesbitt。

1. 证明：对每个$g$及每个模$S$，都有$\operatorname{tr}_S(g) = \operatorname{tr}_S(g_{p'})$。
2. 设$c_j \in R$，且$\sum_j c_j\varphi_j = 0$。证明：对所有$j$，$\theta(c_j) = 0$。
3. 用下面的事实来完成证明：$R$中每个非零元素都形如$u\pi^e$，其中$u$是单位，$\pi$是固定的，因为$R$是离散赋值环[@serre1977，第三部分]。
:::

::: exercise exr:modr-specht {level=3 compute=true}
用程序包`examples/A8/modular`，将$S_4$和$S_5$的斯佩特模模$2$和$3$约化。该程序包会自动构造这些模；本卷第9章则手工构造它们。求出合成因子$D$、$C$和$\det C$。
:::

::: exercise exr:modr-frobenius-lean {level=2 lean=true}
Mathlib 在特征$p$下把$(x + y)^p = x^p + y^p$证明为`add_pow_char`，并在$\mathbb{Z}/p$中把$p = 0$证明为`ZMod.natCast_self`。补全证明。

```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) : (p : ZMod p) = 0 := by
  sorry
```
:::

::: lean exr:modr-frobenius-lean
:::
