---
title: 练习
---

::: exercise exr:mrt-simple-modules {level=1}
用@thm:mrt-matrix证明$M_3(\mathbb{Q})$在同构意义下只有一个简单左模。然后求出$M_3(\mathbb{Q})$中所有作为左模是简单的左理想。
:::

::: exercise exr:mrt-center-matrix {level=1}
用矩阵单位直接计算$M_n(\mathbb{Z})$的中心，并与@thm:mrt-center的结果进行比较。
:::

::: exercise exr:mrt-z2-columns {level=1}
证明列模 $\mathbb{Z}^2$ 关于 $M_2(\mathbb{Z})$ 是一个投射生成模，其自同态环为 $\mathbb{Z}$，且它不是自由模。
:::

::: exercise exr:mrt-count-f3 {level=1}
设$N$是$\mathbb{F}_3$上$2 \times 3$矩阵的集合，由$X \mapsto AX$定义为$M_2(\mathbb{F}_3)$上的左模。$N$有多少个子模？
:::

::: exercise exr:mrt-two-units {level=2}
设$R$为一个环，$e = E_{11} + E_{22}$是$S = M_3(R)$中的元素。证明$e$是满的且$eSe \cong M_2(R)$，因此$M_3(R) \sim M_2(R)$。列模$R^3$给出的是哪一个$M_2(R)$-模？
:::

::: exercise exr:mrt-basic-product {level=2}
求域$k$中具有形如@thm:mrt-basic的幂等元$e$的基本环$M_2(k) \times M_3(k)$。
:::

::: exercise exr:mrt-k-kk {level=2}
不用中心，证明域$k$和$k \times k$不是莫里塔等价的。数出同构意义下简单模的个数。
:::

::: exercise exr:mrt-z6 {level=2}
设$R = \mathbb{Z}/6$。证明$\mathbb{Z}/2$是有限生成投射$R$-模，但不是生成元。求出$R$的全部投射生成元（至同构），以及$P = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$对应的环$\operatorname{End}_R(P)^{\mathrm{op}}$。
:::

::: exercise exr:mrt-t3 {level=2}
设$\Lambda = T_3(k)$是定义在域$k$上的上三角$3 \times 3$矩阵环。计算$\Lambda e\Lambda$对于$e = E_{11}$、$E_{22}$、$E_{33}$和$E_{11} + E_{33}$的情形。哪些$E_{ii}$的和是满秩的？$\Lambda$是否是基本的？
:::

::: exercise exr:mrt-converse {level=3}
设$F \colon R\text{-Mod} \to S\text{-Mod}$是一个有逆$G$的等价关系，并定义$P = G(S)$。证明$P$是一个投射生成元，$\operatorname{End}_R(P)^{\mathrm{op}} \cong S$，且$F \cong \operatorname{Hom}_R(P, -)$。
:::

::: exercise exr:mrt-artinian {level=3}
证明“左阿廷”和“左诺特”是环的莫里塔不变性质。
:::

::: exercise exr:mrt-local {level=3}
设$R$为局部环。证明与$R$作Morita等价的环，至多相差同构，是形如$M_n(R)$且满足$n \geq 1$的环。
:::

::: exercise exr:mrt-trace {level=3}
一个左 $R$-模 $P$ 的迹理想 $\tau(P)$ 是所有映射 $P \to R$ 的像的和。

1. 证明$\tau(P)$是一个双边理想，且$P$是生成元当且仅当$\tau(P) = R$。
2. 证明当$P$是投射模时，$\tau(P)P = P$成立。
3. 求 $\tau(\mathbb{Z}/2)$ 除以 $\mathbb{Z}/6$。
:::

::: exercise exr:mrt-basic-unique {level=3}
设$R$是左阿廷环。证明$eRe$环@thm:mrt-basic的选取不依赖于$e_i$和$i_j$的选择，至多相差同构。然后证明：互为莫瑞等价的左阿廷环具有同构的基本环。
:::

::: exercise exr:mrt-morita1958 {level=4 source=morita1958}
兰兰1958年的论文表明，等价的双模在两侧都是一个投射生成元。设$P$是$R\text{-Mod}$和$S = \operatorname{End}_R(P)^{\mathrm{op}}$的投射生成元。

1. 证明$P$作为右$S$-模是一个投射生成子。
2. 证明$r \mapsto (p \mapsto rp)$是环同构$R \to \operatorname{End}_S(P_S)$。
:::

::: exercise exr:mrt-bass1968 {level=4 source=bass1968}
兰兰1968年的书描述了一种等价关系，由一对双模构成。设$P$是$R\text{-Mod}$、$S = \operatorname{End}_R(P)^{\mathrm{op}}$和$Q = \operatorname{Hom}_R(P, R)$的投射生成元，是一个$(S, R)$-双模，具有$(sf)(p) = f(p \cdot s)$和$(fr)(p) = f(p)r$。

1. 证明 $p \otimes f \mapsto f(p)$ 是 $P \otimes_S Q \to R$ 的 $(R, R)$-双模同构。
2. 证明 $f \otimes p \mapsto (x \mapsto f(x)p)$ 是 $Q \otimes_R P \to S$ 的 $(S, S)$-双模同构。
3. 推导出$Q \otimes_R -$是$P \otimes_S -$的逆等价关系。
:::

::: exercise exr:mrt-compute-basic {level=2 compute=true}
对于素数 $p$ 和尺寸 $n_1, \dots, n_r$，令 $R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$ 为块对角矩阵，并且让 $e$ 在每个块中包含一个 $1$。对于尺寸为 $(2, 2, 3)$ 的 $p = 2$，尺寸为 $(1, 2, 2)$ 的 $p = 3$，以及尺寸为 $(3, 1, 1, 2)$ 的 $p = 5$，通过程序（如 `BasicAlgebra` 中的 `examples/A6/morita`）求出 $\dim R$、$\dim ReR$ 和 $\dim eRe$。解释为何 $\dim eRe = r$ 成立，以及为何该程序在某些 $n_i > 1$ 情况下必须拒绝 $e = 1$。
:::

::: exercise exr:mrt-lean {level=1 lean=true}
在 Mathlib 中，`Matrix.single i j c` 是一个矩阵，其在位置 $(i, j)$ 处的元素为 $c$，其余位置的元素为 $0$，而 `IsIdempotentElem a` 表示 $a \cdot a = a$。证明 $E_{11}$ 是 $M_2(\mathbb{Q})$ 的幂等元。

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  sorry
```
:::
