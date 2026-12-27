---
title: 乘积 σ-代数看不到的内容
---

圆柱集合仅在有限次观察中出现。可数个圆柱集合的并集和交集在可数次观察中出现。下一个定理说明，乘积σ-代数中不包含更多内容。

::: theorem thm:kext-countable-coordinates (事件依赖于可数多个坐标)
设$(E, \mathcal{E})$为一个可测空间，$T$为一个非空集合。对每个$A \in \mathcal{E}^{\otimes T}$，存在一个可数集合$T_0 \subseteq T$和一个集合$B \in \mathcal{E}^{\otimes T_0}$，满足$A = \pi_{T_0}^{-1}(B)$。因此，若$\omega \in A$和$\omega'$在$T_0$上与$\omega$一致，则$\omega' \in A$。
:::

::: proof
设$\mathcal{G}$为形如$\pi_{T_0}^{-1}(B)$的集合族$A \subseteq E^T$，其中$T_0$可数且$B \in \mathcal{E}^{\otimes T_0}$。每个可测圆柱属于$\mathcal{G}$，且具有有限的$T_0$。若$A = \pi_{T_0}^{-1}(B)$，则$E^T \setminus A = \pi_{T_0}^{-1}(E^{T_0} \setminus B)$。令$A_n = \pi_{T_n}^{-1}(B_n)$对$n \ge 1$成立，且令$U = \bigcup_n T_n$为一个可数集。从$U$到$T_n$的限制是可测的，如同@prop:kext-cylinder-product的第一部分所述。因此$A_n = \pi_U^{-1}(C_n)$满足$C_n \in \mathcal{E}^{\otimes U}$，且$\bigcup_n A_n = \pi_U^{-1}(\bigcup_n C_n)$。所以$\mathcal{G}$是一个σ-代数，包含所有可测圆柱，并由@prop:kext-cylinder-product包含$\mathcal{E}^{\otimes T}$。最后的结论成立，因为$\omega' \in A$仅依赖于$\omega'|_{T_0} = \omega|_{T_0}$。
:::

::: lean thm:kext-countable-coordinates
:::

@fig:kext-countable展示了该定理对$T = [0, 1]$的意义。

::: figure fig:kext-countable {fig=p4-kext-countable width=1.0 panels=2}
可数集上取值一致的路径。(a) 连续路径$\omega$，以及恰在时刻$s$与它不同的路径$\omega'$。(b) 路径$\omega$，以及另一条路径$\omega''$：在后者的序列$T_0$中，前$16$个点处与它相同，而在这些点之间高于它。
:::

::: proposition prop:kext-continuous-not-measurable (连续性不是一件事件)
设 $T = [0, 1]$ 和 $S = \mathbb{R}$。

1. 连续路径的集合$C[0, 1]$不在$\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$中。
2. 在同一个概率空间上存在两个过程$(B_t)$和$(B'_t)$，它们具有相同的有限维分布，使得$B$的每条路径都是连续的，而$B'$的任何一条路径都不连续。
:::

::: proof
1. 假设$C[0, 1] = \pi_{T_0}^{-1}(B)$，其中$T_0$是可数集，如@thm:kext-countable-coordinates所述。取$s \in [0, 1] \setminus T_0$（因为$[0, 1]$是不可数集，所以存在）。路径$\omega = 0$连续，且$\omega' = \mathbf{1}_{\{s\}}$在$T_0$上与它一致。因此$\omega' \in C[0, 1]$，但这是错的。
2. 设 $(B_t)$ 是在 $[0, 1]$ 上的布朗运动，具有连续路径（@thm:brown-levy-construction），且 $U$ 在 $[0, 1]$ 上服从均匀分布，并与之独立。设 $B'_t = B_t + \mathbf{1}_{\{t = U\}}$。对于固定的 $t$、$\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$，因此对于每个有限的 $J$，向量 $(B_t)_{t \in J}$ 和 $(B'_t)_{t \in J}$ 几乎必然相等。$B'$ 的每条路径在时间 $U$ 处跳跃 $1$。
:::

::: lean prop:kext-continuous-not-measurable
:::

由@prop:kext-unique可知，第二部分中的两个过程在$\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$上具有相同的规律。因此，该σ-代数中的任何事件都无法区分它们。P3在@def:brown-brownian之后遇到了这个例子，当时几乎不存在$B'$的连续路径。同样的结论也适用于集合$\{\sup_t X_t \le 1\}$（@exr:kext-sup-not-measurable）以及有界路径或递增路径（@exr:kext-not-measurable-sets）。

测度在乘积空间上仍携带相关信息。设$\mu$为在$[0, 1]$上具有布朗运动协方差的典范过程的分布。每个满足$A \supseteq C[0, 1]$的集合$A \in \mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$都有$\mu(A) = \mathbb{P}(B \in A) = 1$，由@prop:kext-unique可知，因为$B$的路径是连续的。所以$C[0, 1]$具有外测度$1$。本卷第10章通过柯尔莫哥洛夫-切恩索夫定理，将每个$X_t$在零测集上的取值改为得到连续路径。

::: check chk:kext-countable
1. 证明 $\{\omega : \omega(q) > 0 \text{ for each rational } q \in [0, 1]\}$ 属于 $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$。哪一个集合 $T_0$ 成立？
2. 对于上述第2部分的过程，求$\mathbb{P}(\sup_{t \in [0, 1]} (B'_t - B_t) = 1)$。
3. 证明 $\mathbb{R}^{[0, 1]}$ 中的单点集 $\{0\}$ 不在 $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$ 中。
:::
