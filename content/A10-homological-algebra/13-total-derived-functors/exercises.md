---
title: 练习
---

::: exercise exr:tdrf-integers {level=1}
证明：对每个阿贝尔群复形$C$，有$\mathbf{R}\operatorname{Hom}(\mathbb{Z}, C) \cong C$。
:::

::: exercise exr:tdrf-coprime {level=1}
证明 $\mathbb{Z}/2 \otimes^{\mathbf{L}} \mathbb{Z}/3 = 0$ 和 $\mathbf{R}\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/3) = 0$。
:::

::: exercise exr:tdrf-exact {level=1}
设$F\colon \mathcal{A} \to \mathcal{B}$是正合的。证明所有复形构成$F$的适配类，并求出$\mathbf{R}F$和$\eta$。
:::

::: exercise exr:tdrf-dual-free {level=1}
求次数为$0$的左模$R^n$的对偶，以及（当$e$是$R$中满足$e^2 = e$的元素时）$Re$的对偶。
:::

::: exercise exr:tdrf-rational {level=2}
设$C$是阿贝尔群的复形。证明$H^i(\mathbb{Q} \otimes^{\mathbf{L}} C) \cong \mathbb{Q} \otimes H^i(C)$。什么时候$C \to \mathbb{Q} \otimes^{\mathbf{L}} C$是$\mathsf{D}(\mathbb{Z})$中的同构？
:::

::: exercise exr:tdrf-profinite {level=2}
证明$\mathbf{R}\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Z}) \cong \widehat{\mathbb{Z}}[-1]$，其中$\widehat{\mathbb{Z}}$是群$\mathbb{Z}/n$的极限。
:::

::: exercise exr:tdrf-adjoint-check {level=2}
设$F = \mathbb{Z}/2 \otimes -$和$G = \operatorname{Hom}(\mathbb{Z}/2, -)$是阿贝尔群上的函子。对$A = \mathbb{Z}/2$与$B = \mathbb{Z}/2$，以及$A = \mathbb{Z}/2$与$B = \mathbb{Z}/2[1]$，分别计算@eq:tdrf-adjoint-pair的两边。
:::

::: exercise exr:tdrf-base-change {level=2}
证明@prop:tdrf-base-change。（第 3 部分的提示：取$E \to N$为$S$上的 K-投射复形，$Q \to E$为$R$上的 K-投射复形，并取$R$-模$R'$的自由分解。）
:::

::: exercise exr:tdrf-progenerator {level=2}
证明$R^n$在$n \geq 1$时是倾斜模。求$S$和$\Phi$。
:::

::: exercise exr:tdrf-k0 {level=2}
证明导出等价环的完美复形群$K_0$同构。证明对于有$n$个单模的有限维代数，该群是$\mathbb{Z}^n$。
:::

::: exercise exr:tdrf-center {level=3}
设$T$是$R$上的倾斜模，且$S = \operatorname{End}_R(T)^{\mathrm{op}}$。证明$R$和$S$的中心同构。（提示：先把$\operatorname{Hom}_R(-, T)$用于@def:tdrf-tilting的条件 3，证明$R$是$T$的$S$-线性自同态环。）
:::

::: exercise exr:tdrf-five {level=3}
设$R$为@ex:tdrf-opening的代数。证明：当$i' \leq i - 1 \leq j' < j$时$\operatorname{Ext}^1_R([i, j], [i', j']) = k$，否则为$0$。由此推出$R$恰好有五个倾斜模，它们是不同不可分解模的和。求出它们的自同态代数。
:::

::: exercise exr:tdrf-duality-groups {level=3}
设$C$是阿贝尔群的复形，其上同调有限生成，且只有有限多个群不等于$0$。证明$C \cong C^{\vee\vee}$和$H^n(C^\vee) \cong \operatorname{Hom}(H^{-n}(C), \mathbb{Z}) \oplus \operatorname{Ext}^1(H^{1-n}(C), \mathbb{Z})$。
:::

::: exercise exr:tdrf-global-dimension {level=3}
设$R$和$S$是有限维$k$-代数，且存在$k$-线性的导出等价。证明$\operatorname{gl.dim} R$有限当且仅当$\operatorname{gl.dim} S$有限。（提示：哪些$X$对所有完美复形$P$满足$\sum_n \dim \operatorname{Hom}(P, X[n]) < \infty$？）
:::

::: exercise exr:tdrf-broue {level=4 source=broue1990}
设$G$是有限群，其 Sylow $p$-子群$P$是阿贝尔群。Broué 猜想指出，在特征为$p$的大域上，$G$的主块与$P$的正规化子的主块具有等价的导出范畴。设$G = A_5$，$p = 2$，于是正规化子是$A_4$。数出这两个主块的单模个数，并与@exr:tdrf-k0比较。
:::

::: exercise exr:tdrf-two-enhancements {level=4 source=rizzardovandenbergh2019}
设$K$是包含域$k$的域，设$F = K[t, t^{-1}]$，其中$t$在偶数次$n > 0$中。设$\mathcal{T}$是有限秩的分次$F$-模范畴。证明$\mathcal{T}$中的每个模都是自由模，且$\mathcal{T}$在通常移位下只有一种三角结构。所引论文发现，对某些$K$，$\mathcal{T}$有两种不同的增强，且都是$k$-线性的。在两种增强中，$F$的自同态复形有哪些共同点？
:::

::: exercise exr:tdrf-dimensions {level=2 compute=true}
用@alg:tdrf-quiver求出六个模对$R$的所有配对，以及五个模对$R/ke_{13}$，各自$\operatorname{Ext}^i(M, N)$的维数。从第一个表中验证$T$满足条件 2。
:::

::: exercise exr:tdrf-lean {level=2 lean=true}
用 Lean 与 Mathlib 陈述并证明：两个关于$F$的右全导出函子同构。使用类`Functor.IsRightDerivedFunctor`。
:::

::: lean exr:tdrf-lean
:::
