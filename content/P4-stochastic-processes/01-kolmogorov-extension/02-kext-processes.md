---
title: 过程及其规律
---

一个过程是按时间索引的一族随机变量。时间集合可以是$\mathbb{N}$，$[0, \infty)$或任何其他集合，其取值可以位于任意可测空间中。在本章$\mathbb{N} = \{1, 2, \ldots\}$中，除马尔可夫链外，它们均从时间$0$开始，初始状态为$\mathbb{N} = \{0, 1, 2, \ldots\}$。

::: definition def:kext-process (随机过程)
设 $(\Omega, \mathcal{F}, \mathbb{P})$ 为概率空间，$(E, \mathcal{E})$ 为可测空间，$T$ 为非空集合。以 $T$ 为指标集、以 $E$ 为状态空间的**随机过程**，是 $\Omega$ 上取值于 $E$ 的一族随机元 $X = (X_t)_{t \in T}$。对每个 $\omega \in \Omega$，从 $T$ 到 $E$ 的函数 $t \mapsto X_t(\omega)$ 称为 $\omega$ 的**样本路径**。
:::

::: lean def:kext-process
:::

一个过程是随机函数。为了使这一说法精确，设$E^T$为所有函数$\omega \colon T \to E$的集合。对于$J \subseteq T$，设$\pi_J \colon E^T \to E^J$为限制$\omega \mapsto \omega|_J$，并用$\pi_t$表示坐标$\omega \mapsto \omega(t)$。对于$I \subseteq J$，设$\pi_{JI} \colon E^J \to E^I$为从$J$到$I$的限制。然后
$$ \pi_I = \pi_{JI} \circ \pi_J , \qquad \pi_{IH} \circ \pi_{JI} = \pi_{JH} \qquad \text{for } H \subseteq I \subseteq J . $$ {#eq:kext-proj-compose}
σ-代数 $\mathcal{E}^{\otimes T}$ 在 $E^T$ 上是由坐标生成的，是使每个 $\pi_t$ 可测的最小 σ-代数。对于两个因子，它是 @def:fub-product-sigma 的 σ-代数，对于 $T = \mathbb{N}$ 和 $E = \mathbb{R}$，它是 P3 的 σ-代数。从 $\Omega$ 到 $E^T$ 的映射 $\omega \mapsto (X_t(\omega))_{t \in T}$ 是 $(E^T, \mathcal{E}^{\otimes T})$ 中的一个随机元素，依据 @prop:pspace-measurable-generator，因为 $\pi_t^{-1}(B)$ 的原像就是事件 $\{X_t \in B\}$。其分布 $\mu_X$（@def:pspace-law）是过程的分布。

## 柱集

::: definition def:kext-cylinder-sigma (柱 σ-代数)
$E^T$ 的一个**可测柱集**是如下形式的集合
$$ \pi_J^{-1}(B) = \{ \omega \in E^T : \omega|_J \in B \} $$
其中 $J \subseteq T$ 是有限非空集合，$B \in \mathcal{E}^{\otimes J}$ 是底集。**柱 σ-代数**是 $E^T$ 上由可测柱集生成的 σ-代数。
:::

::: lean def:kext-cylinder-sigma
:::

柱集只对路径的有限多个值施加条件，对其余的值不加任何条件。对于 $J = \{t_1, \ldots, t_k\}$ 和盒子 $B = B_1 \times \cdots \times B_k$，它是在时刻 $t_i$ 取到窗口 $B_i$ 中的值的路径集合。@fig:kext-cylinder 展示了这样的集合。

::: figure fig:kext-cylinder {fig=p4-kext-cylinder width=1.0 panels=2}
这是模拟高斯路径的柱集 $A = \{\omega : \omega(1) \in [0, 1], \, \omega(3) \in [1, 2]\}$，协方差为 $\min(s, t)$，numpy 种子为 $2$。(a) 三十条路径，其中 $A$ 中的路径用强调色画出，两个窗口画成竖条。(b) $400$ 条路径的 $(\omega(1), \omega(3))$ 对，底集为 $[0, 1] \times [1, 2]$，对应 $A$。
:::

::: example ex:kext-walk-cylinder (高斯随机游走的圆柱体)
设 $(S_t)$ 是中心高斯过程，协方差满足 $\operatorname{Cov}(S_s, S_t) = \min(s, t)$，如 @eq:kext-min-cov 所示。变量 $S_3 - S_1$ 与 $S_1$ 相互独立，服从分布 $\mathcal{N}(0, 2)$。记标准正态密度函数为 $\varphi$，分布函数为 $\Phi$，则
$$ \mathbb{P}(S_1 \in [0, 1], \, S_3 \in [1, 2]) = \int_0^1 \varphi(x) \Big( \Phi\Big(\frac{2 - x}{\sqrt{2}}\Big) - \Phi\Big(\frac{1 - x}{\sqrt{2}}\Big) \Big) \, dx = 0.0721 . $$
Go 函数 `WalkCylinder` 计算该积分。在 $10^5$ 个用种子 $1$ 模拟的向量 $(S_1, S_2, S_3)$ 中，落在柱集里的比例是 $0.0728$。
:::

::: proposition prop:kext-cylinder-product (圆柱生成乘积σ-代数)
设$(E, \mathcal{E})$为一个可测空间，$T$为一个非空集合。

1. 对于每一个有限的$J \subseteq T$，映射$\pi_J$是从$(E^T, \mathcal{E}^{\otimes T})$到$(E^J, \mathcal{E}^{\otimes J})$的可测映射。
2. 可测柱集构成$E^T$的子集的一个代数。
3. 柱 σ-代数等于 $\mathcal{E}^{\otimes T}$。
:::

::: proof
1. σ-代数 $\mathcal{E}^{\otimes J}$ 由集合 $\{ y \in E^J : y(t) \in B \}$ 生成，其中 $t \in J$ 且 $B \in \mathcal{E}$。这样的集合在 $\pi_J$ 下的原像是 $\pi_t^{-1}(B)$，它属于 $\mathcal{E}^{\otimes T}$。所以 @prop:pspace-measurable-generator 适用。
2. 由 @eq:kext-proj-compose 可知，底集为 $B \subseteq E^J$ 和 $C \subseteq E^K$ 的两个柱集都是 $L = J \cup K$ 上的柱集，底集分别为 $\pi_{LJ}^{-1}(B)$ 和 $\pi_{LK}^{-1}(C)$。在同一个 $L$ 上，柱集的并和补仍是柱集。细节见 @exr:kext-cylinder-product。
3. 由第 1 部分可知，每个可测柱集都在 $\mathcal{E}^{\otimes T}$ 中，所以柱 σ-代数包含于 $\mathcal{E}^{\otimes T}$。反过来，$\pi_t^{-1}(B)$ 是满足 $J = \{t\}$、底集为 $B$ 的可测柱集。所以 $\mathcal{E}^{\otimes T}$ 的生成元都在柱 σ-代数中。
:::

::: lean prop:kext-cylinder-product
:::

对于波兰空间 $S$，我们取 Borel σ-代数 $\mathcal{B}(S)$。对于有限 $J$，乘积 $S^J$ 的 Borel σ-代数是 $\mathcal{B}(S)^{\otimes J}$。确实，坐标映射是连续的，所以 $\mathcal{B}(S)^{\otimes J}$ 中的每个集合都是 Borel 集。反过来，$S$ 有一组可数的由开球构成的基，所以 $S^J$ 的每个开集都是可数个球之积的并。因此，柱集的底集正是 $S^J$ 中的 Borel 集。

## 有限维分布

::: definition def:kext-fdd (有限维分布)
设 $X = (X_t)_{t \in T}$ 是一个状态空间为 $(E, \mathcal{E})$ 的过程。对于一个有限非空集合 $J \subseteq T$，$(X_t)_{t \in J}$ 在 $(E^J, \mathcal{E}^{\otimes J})$ 上的分布 $\mu_J$ 是 $X$ 的一个**有限维分布**。就过程的分布而言，$\mu_J = \mu_X \circ \pi_J^{-1}$。
:::

::: lean def:kext-fdd
:::

下面的结果说明，它们确定了整个过程的分布。

::: proposition prop:kext-fdd-determine (有限维分布确定分布律)
设 $X$ 和 $Y$ 是定义在同一个指标集 $T$ 和状态空间 $E$ 上的过程，可以在不同的概率空间上。如果它们的有限维分布相同，则在 $\mathcal{E}^{\otimes T}$ 上有 $\mu_X = \mu_Y$。
:::

::: proof
对于可测柱集 $\pi_J^{-1}(B)$，有 $\mu_X(\pi_J^{-1}(B)) = \mu_J(B) = \mu_Y(\pi_J^{-1}(B))$。可测柱集构成一个代数，因此是一个 π-系，并且由 @prop:kext-cylinder-product 可知它们生成 $\mathcal{E}^{\otimes T}$。所以由 @thm:pspace-law-unique 可得 $\mu_X = \mu_Y$。
:::

::: lean prop:kext-fdd-determine
:::

单个值的分布$X_t$不足以保证这一点。设$Z$服从标准正态分布，对每个$t \in [0, 1]$令$X_t = Z$，并设$(Y_t)$相互独立，每个都服从分布$\mathcal{N}(0, 1)$。每个$X_t$和每个$Y_t$都服从分布$\mathcal{N}(0, 1)$。但$\mu_{\{0, 1\}}$是$X$时$(Z, Z)$的分布，它落在平面的对角线上；而$\mathcal{N}(0, I)$的分布是$Y$。

::: check chk:kext-processes
1. 把$\{S_1 > 0, \, S_2 > 0\}$写成$\mathbb{R}^{\mathbb{N}}$的可测柱集，并写出它的集合$J$和它的底面。
2. 对有限的$T$，证明$\mathcal{E}^{\otimes T}$中的每个集合都是可测柱集。
3. 事件$\{S_n > 0 \text{ for all } n\}$属于$\mathcal{B}(\mathbb{R})^{\otimes \mathbb{N}}$。它是可测柱集吗？
:::
