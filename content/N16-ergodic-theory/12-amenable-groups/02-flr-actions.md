---
title: 作用
---

本章中，$\Gamma$是一个可数群，可以是有限群，也可以是无限群，其单位元记为$1$。对于$\mathbb{Z}^d$，我们记作$+$和$0$。$(X, \mathcal{B}, \mu)$是一个概率空间。

::: definition def:flr-action (群的作用)
$\Gamma$在$(X, \mathcal{B}, \mu)$上的**保测作用**，是一族可测映射$T_g : X \to X$（$g \in \Gamma$），满足$T_1 = \mathrm{id}$、$T_g T_h = T_{gh}$，并且对所有$A \in \mathcal{B}$都有$\mu(T_g^{-1}A) = \mu(A)$。

不变集构成的σ-代数是$\mathcal{I}_\Gamma = \{ A \in \mathcal{B} : T_g^{-1}A = A \text{ for all } g \in \Gamma \}$。如果每个$A \in \mathcal{I}_\Gamma$的测度为$0$或$1$，则该作用是遍历的。无限群的作用是混合的，如果对所有$A, B \in \mathcal{B}$和$\varepsilon > 0$，只有有限多个$g$满足……（后接条件）。
$$ \lvert \mu(A \cap T_g^{-1}B) - \mu(A)\mu(B) \rvert > \varepsilon . $$ {#eq:flr-mixing}
:::

每一个$T_g$均可逆，其逆为$T_{g^{-1}}$。一个$\mathbb{Z}$的作用由一个可逆映射$T$的幂次$T_n = T^n$构成。

::: lemma lem:flr-invariant (不变性与零测集)
设$f$可积。

1. 如果对每个$g \in \Gamma$都有$f \circ T_g = f$几乎处处成立，那么存在一个$\mathcal{I}_\Gamma$可测的$f^*$，使得$f = f^*$几乎处处成立。
2. 对于每一个$g$，我们有$\mathbb{E}[f \circ T_g \mid \mathcal{I}_\Gamma] = \mathbb{E}[f \mid \mathcal{I}_\Gamma]$几乎处处成立。
:::

::: proof
*第一部分。* 集合$N$由所有满足如下条件的$x$组成：对某个$g$有$f(T_gx) \ne f(x)$。它是可数个零测集的并。因此$X' = \bigcap_h T_h^{-1}(X \setminus N)$的测度为$1$，并且是不变的。函数$f^* = f \cdot 1_{X'}$在每一点处都不变，所以它是$\mathcal{I}_\Gamma$可测的。

*第二部分.* 对于$A \in \mathcal{I}_\Gamma$我们有$1_A = 1_A \circ T_g$。所以$\int_A f \circ T_g \, d\mu = \int (1_A f) \circ T_g \, d\mu = \int_A f \, d\mu$。
:::

## 例子

*可交换的映射。* 设$T_1, \dots, T_d$为可逆映射，它们都保持$\mu$且彼此交换。那么对$u \in \mathbb{Z}^d$定义$T_u = T_1^{u_1} \cdots T_d^{u_d}$，这是$\mathbb{Z}^d$的一个作用。即使单个$T_u$都不是遍历的，该作用也可以是遍历的。取$X = \{0, 1\}^2$，它有四个权重为$\frac14$的点，让$T_1$改变第一个坐标，$T_2$改变第二个坐标。这个作用把四个点连成一条轨道，但单个映射$T_u$的轨道至多包含两个点。

*着色。* 设$X = \{0, \dots, k-1\}^{\Gamma}$为$\Gamma$上全部着色$x = (x_h)_{h \in \Gamma}$的集合。测度$\mu$使各个颜色相互独立，每个颜色的分布都是$p$。平移为
$$ (T_gx)_h = x_{hg} . $$ {#eq:flr-shift}
它是一种作用，因为$(T_g(T_hx))_k = (T_hx)_{kg} = x_{kgh}$。它保持$\mu$，因为它仅重新命名独立坐标。对于$\Gamma = \mathbb{Z}$，它是双向伯努利移位（@def:mps-bernoulli）。对于$\Gamma = \mathbb{Z}^d$，我们有$(T_ux)_v = x_{u+v}$。

::: proposition prop:flr-bernoulli (着色)
设$\Gamma$是无限群。那么$\Gamma$上独立着色的平移作用是混合的，也是遍历的。
:::

::: proof
设$A$和$B$只依赖于有限集$K$和$L$上的颜色。那么$T_g^{-1}B$依赖于$Lg$上的颜色。对所有不在有限集$L^{-1}K$中的$g$，集合$K$和$Lg$不相交，因此$A$和$T_g^{-1}B$独立。于是，如果$u$和$v$都是这类集合的示性函数的线性组合，那么除有限多个$g$外都有$\int u \cdot v \circ T_g \, d\mu = \int u \, d\mu \int v \, d\mu$。这些$u$在$L^2$中稠密（@lem:wmx-pi-dense）。由柯西-施瓦茨不等式，当$u$和$v$在$L^2$中变化很小时，两边变化都很小。所以该作用是混合的。

混合作用是遍历的：对$B = A \in \mathcal{I}_\Gamma$，由@eq:flr-mixing对每个$\varepsilon > 0$可得$\mu(A) - \mu(A)^2 \le \varepsilon$。
:::

*环面的自同构。* 由满足$\lvert \det M \rvert = 1$的整数矩阵$M$构成的群，通过$x \mapsto Mx$作用在$\mathbb{T}^d$上，并保持勒贝格测度（@thm:mps-toral）。如果其中一个矩阵的遍历作用，那么整个群的作用也是遍历的（@thm:wmx-toral）。一个例子是$\mathrm{SL}_2(\mathbb{Z})$，即由行列式为$1$的$2 \times 2$整数矩阵构成的群。

## 两边

因子的次序很重要。对$X$上的函数$f$，令$V_gf = f \circ T_g$。那么$V_gV_hf = f \circ T_h \circ T_g = V_{hg}f$。对有限非空集$F \subseteq \Gamma$，令
$$ A_F f(x) = \frac{1}{\lvert F \rvert} \sum_{g \in F} f(T_gx) , \qquad \text{so} \qquad A_F(V_hf)(x) = \frac{1}{\lvert F \rvert} \sum_{g \in hF} f(T_gx) . $$ {#eq:flr-average}
函数中的一步$h$把$F$移到$hF$，是向左乘。因此这些平均值需要$hF \triangle F$很小的有限集。$f \circ T_g^{-1}$在$g \in F$上的平均值需要$Fh \triangle F$很小。全章我们都按左边移动。

::: check chk:flr-actions
1. 设$T$是保持$\mu$的可逆映射。什么时候$\mathbb{Z}^2$的作用$T_{(i, j)} = T^{i-j}$是遍历的？如果$\mathcal{B}$中有一个集合满足$0 < \mu(A) < 1$，它可以是混合的吗？
2. 为什么$(S_gx)_h = x_{gh}$一般不是@def:flr-action意义上的作用？修正该公式。
:::
