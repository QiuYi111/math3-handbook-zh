---
title: 规则
---

::: definition def:hml-lp-multiplier (乘子) {lean="none: Mathlib has multipliers on Schwartz functions and tempered distributions, not on Lp"}
设$1 \le p \le \infty$。函数$m \in L^\infty(\mathbb{R}^n)$称为 **$L^p$乘子**，如果存在常数$C$使得
$$ \lVert T_m f \rVert_p \le C \lVert f \rVert_p \qquad (f \in L^2(\mathbb{R}^n) \cap L^p(\mathbb{R}^n)) . $$ {#eq:hml-multiplier}
最小的$C$是范数$\lVert m \rVert_{\mathcal{M}_p}$，$\mathcal{M}_p = \mathcal{M}_p(\mathbb{R}^n)$是这些$m$的空间。几乎处处相等的函数在$\mathcal{M}_p$中被视为同一个元素。
:::

对于$p < \infty$，空间$L^2 \cap L^p$在$L^p$中稠密。因此，$T_m$可以唯一地延拓为$L^p$上的有界算子，并且范数相同（@thm:cmpl-extension）。我们仍称它为$T_m$。只需检验施瓦茨函数：对每个$f \in L^2 \cap L^p$，存在$f_k \in \mathcal{S}$在两种范数下都趋于$f$。对于$p = \infty$，取$f_k \to f$属于$L^2$，且满足$\lVert f_k \rVert_\infty \le \lVert f \rVert_\infty$。那么$T_m f_k \to T_m f$属于$L^2$，所以有一个子列几乎处处收敛。由Fatou引理，$f_k$的界给出$f$的界；对于$p = \infty$，该界在几乎处处的点上成立。

::: proposition prop:hml-rules (乘子的规则) {lean="none: new; Mathlib has the product rule on Schwartz functions but no norm on Lp"}
设 $1 \le p \le \infty$。

1. 若$m_1, m_2 \in \mathcal{M}_p$，则$T_{m_1} T_{m_2} = T_{m_1 m_2}$在$L^2 \cap L^p$上成立，且$\lVert m_1 m_2 \rVert_{\mathcal{M}_p} \le \lVert m_1 \rVert_{\mathcal{M}_p} \lVert m_2 \rVert_{\mathcal{M}_p}$。在这个乘积下，$\mathcal{M}_p$是Banach代数。
2. $\mathcal{M}_p = \mathcal{M}_{p'}$，范数相等。
3. 如果$q$位于$p$和$2$之间，则$\lVert m \rVert_\infty = \lVert m \rVert_{\mathcal{M}_2} \le \lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_{\mathcal{M}_p}$。
4. 对于每个可逆矩阵$L$和所有$a, b \in \mathbb{R}^n$，符号$m(L\xi + b)$和$e^{2\pi i a \cdot \xi} m(\xi)$的范数都等于$m$的范数。如果$m(\xi) = m_1(\xi_1)$，那么$\lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)} \le \lVert m_1 \rVert_{\mathcal{M}_p(\mathbb{R})}$。
5. 如果$m_k \to m$几乎处处成立，并且对所有$k$都有$\lVert m_k \rVert_{\mathcal{M}_p} \le C$，那么$\lVert m \rVert_{\mathcal{M}_p} \le C$。
:::

@exr:hml-rules和@exr:hml-between要求给出证明。规则5让我们对简单符号证明有界，再取极限。在规则4中，矩阵$L$可以是单位矩阵的倍数。因此，符号$m$有界也意味着它的所有伸缩$m(t\xi)$（$t > 0$）都有界。球示例：对于所有半径$\mathbb{R}^n$，球在$\mathcal{M}_p$中的范数都相同。

规则2是@ex:hml-chirp决定$p > 2$的原因。$T_m$的伴随具有符号$\overline m$，规则3由$p$与$p'$之间的插值得出。对于$p = 2$，范数最小；对于$p = 1$或$p = \infty$，范数最大。在这种情况的极端情形下，我们已知所有乘子。

::: proposition prop:hml-one (情形$p = 1$) {lean="none: new; Mathlib has the transform of a measure but no multipliers on L1"}
一个函数$m$属于$\mathcal{M}_1(\mathbb{R}^n)$当且仅当它几乎处处等于定义在$\mathbb{R}^n$上的复Borel测度$\mu$的傅里叶变换$\hat\mu(\xi) = \int e^{-2\pi i x \cdot \xi} d\mu(x)$。则$T_m f = f * \mu$和$\lVert m \rVert_{\mathcal{M}_1} = |\mu|(\mathbb{R}^n)$。
:::

若$m = \hat\mu$，则Tonelli定理给出$\lVert f * \mu \rVert_1 \le |\mu|(\mathbb{R}^n) \lVert f \rVert_1$。在另一方向，$\mu$是函数$T_m \varphi_\varepsilon$的极限，其中$\varphi_\varepsilon(x) = \varepsilon^{-n} e^{-\pi |x|^2 / \varepsilon^2}$。这些函数在$L^1$中的范数至多为$\lVert m \rVert_{\mathcal{M}_1}$，且测度的弱*紧性给出$\mu$。@exr:hml-one中有详细说明。

因此，$p = 1$的乘子几乎处处等于一个连续函数。当$n \ge 2$时，符号$\operatorname{sgn} \xi$和$\xi_1^2 / |\xi|^2$都不是几乎处处连续的，所以它们不在$\mathcal{M}_1 = \mathcal{M}_\infty$中。这就是为什么本章的定理取$1 < p < \infty$。

::: example ex:hml-positive (正核)
若$\mu \ge 0$，则$\hat\mu(0) = \mu(\mathbb{R}^n)$。因此对所有$p$，有$\lVert \hat\mu \rVert_{\mathcal{M}_p} = \mu(\mathbb{R}^n)$，因为根据规则3，范数介于$\sup |\hat\mu|$与$\lVert \hat\mu \rVert_{\mathcal{M}_1}$之间。热核和泊松核的符号$e^{-4\pi^2 t|\xi|^2}$和$e^{-2\pi t|\xi|}$的范数为$1$。
:::

::: check chk:hml-rules
1. 证明$m \in \mathcal{M}_p$可以推出$\overline m \in \mathcal{M}_p$，并且范数相同。
2. 设 $m \in \mathcal{M}_p$ 与 $|m| \ge c > 0$。$1/m \in \mathcal{M}_p$ 是否成立于 $p = 2$？说明理由。
3. 对哪些$a, b \in \mathbb{C}$，$a + b \operatorname{sgn} \xi$属于$\mathcal{M}_1(\mathbb{R})$？
:::
