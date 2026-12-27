---
title: 典范过程
---

扩展定理给出了路径上的概率。这些路径本身则构成一个过程。

::: definition def:kext-canonical-process (典范过程)
设$S$是波兰空间，$T$是非空集，$(\mu_J)$是空间$S^J$上的一族相容分布，$\mu$是@thm:kext-extension给出的概率。在概率空间$(S^T, \mathcal{B}(S)^{\otimes T}, \mu)$上令$X_t(\omega) = \omega(t)$。过程$(X_t)_{t \in T}$称为该族的**典范过程**。
:::

::: lean def:kext-canonical-process
:::

因此，样本点$\omega$就是一条路径，坐标$X_t = \pi_t$在时刻$t$读出它的值。@fig:kext-canonical展示了坐标映射。

::: figure fig:kext-canonical {fig=p4-kext-canonical width=1.0 panels=2}
协方差为$\min(s, t)$的高斯族的典范过程，由 numpy 种子$4$生成。(a) 从$\mathbb{R}^{[0, 4]}$中取三个点$\omega$，画成路径，并标出它们在竖直线$t = 2$上的值$X_2(\omega) = \omega(2)$。(b) $2000$条路径上$X_2$的直方图，并画出$\mathcal{N}(0, 2)$的密度。
:::

::: corollary cor:kext-existence (具有给定有限维分布的过程)
设$S$是波兰空间，$T$是非空集，$(\mu_J)$是空间$S^J$上的一族相容分布。那么存在一个过程，其指标集为$T$，状态空间为$S$，有限维分布为$\mu_J$。特别地：

1. 对$S$上的分布$\nu_t$（$t \in T$），存在独立随机元$X_t$，其分布为$\nu_t$；
2. 对每个$m \colon T \to \mathbb{R}$以及$T \times T$上每个半正定$K$，存在以$m$为均值、以$K$为协方差的高斯过程；
3. 对马尔可夫核$P$和$S$上的分布$\mu$，存在序列$(X_n)_{n \ge 0}$，其分布为@eq:kext-markov-fdd。
:::

::: proof
对于典范过程，$(X_t)_{t \in J} = \pi_J$，所以由@eq:kext-extension知，其分布为$\mu \circ \pi_J^{-1} = \mu_J$。这三种情形分别对应@ex:kext-products、@prop:kext-gaussian-consistent和@ex:kext-markov-family这三族。
:::

::: lean cor:kext-existence
:::

第1部分对每个指标集都成立，例如在$[0, 1]$的每一点掷一枚硬币（@exr:kext-uncountable-coins）。第2部分中，取$m = 0$和$[0, \infty)$上的$K(s, t) = \min(s, t)$，得到一个具有布朗运动的有限维分布的过程（@def:brown-brownian）。@sec:kext-countable表明该结论并不涉及路径的连续性。第3部分给出一个具有正确分布的序列，@sec:kext-ionescu表明它是以$P$为核的马尔可夫链。

## 每条分布都有一个模型

::: proposition prop:kext-unique (典范过程是每个过程的模型)
设$Y$是$(\Omega, \mathcal{F}, \mathbb{P})$上的过程，状态空间为$S$，有限维分布为$(\mu_J)$，$\mu$是@thm:kext-extension给出的概率。则：

1. $\mu_Y = \mu$，因此 $\mathbb{P}(Y \in A) = \mu(A)$ 对每个 $A \in \mathcal{B}(S)^{\otimes T}$ 成立；
2. 对每个可测的 $\Phi \colon S^T \to [0, \infty]$，以及每个有界可测的 $\Phi$，都有 $\mathbb{E}\, \Phi(Y) = \int_{S^T} \Phi \, d\mu$。
:::

::: proof
过程$Y$和$X$具有相同的有限维分布，所以由@prop:kext-fdd-determine可得$\mu_Y = \mu_X = \mu$。第2部分是随机元$Y$（取值于$S^T$）的变量替换公式@thm:pexp-change-variables。
:::

::: lean prop:kext-unique
:::

@thm:kext-extension中的唯一性对任意测度空间$E$代替$S$也成立，证明相同。Mathlib 中以`MeasureTheory.IsProjectiveLimit.unique`的形式给出了这一结论，适用于可测空间乘积上的有限测度。@exr:kext-lean-unique用到了它。

@def:mkv-canonical中的典范链就是$T = \mathbb{N}$的马尔可夫族的典范过程，其分布$\mathbb{P}_\mu$是该族在@thm:kext-extension下的概率。关于链的分布的陈述（例如命中某个集合的概率）就是关于$\mathbb{P}_\mu$的陈述。因此，它对任意概率空间上具有相同核和相同初始分布的每条链都成立。

::: check chk:kext-canonical
1. 对于$\mathbb{N}$上独立公平硬币的典范过程，把$\{X_1 = X_2\}$写成路径的集合，并求其概率。
2. 设$Y$为高斯随机游走，且$\Phi(\omega) = \max(\omega(1), \omega(2), \omega(3))$。为何$\mathbb{E}\, \Phi(Y)$仅依赖于$\mu_{\{1, 2, 3\}}$？
3. 为何需要投影族来定义标准过程？
:::
