---
title: 一般Δ-系统引理
---

怎样证明一个反链很小？在第六章中，我们取一个不可数的有限条件族，找到一个不可数的子族，使它们的定义域构成Δ-系统（@def:cnch-delta-system）：任意两个定义域的交集都是同一个根$R$。两个条件若在$R$上相同，则相容。现在每个条件的大小小于$\kappa$，其中$\kappa$是某个无穷基数。那么这个族至少要有多大，这种方法才仍然有效？

它必须远大于小集合的小子集的个数。对基数$\lambda \ge 2$和无穷基数$\kappa$，令
$$ \lambda^{<\kappa} = \sup \{\lambda^\mu : \mu < \kappa \text{ is a cardinal}\} . $$ {#eq:pcar-weak-power}
例如，若$\lambda$无穷，则$\lambda^{<\omega} = \lambda$，且$\lambda^{<\omega_1} = \lambda^{\aleph_0}$。因为对每个$\mu < \kappa$都有$2^\mu > \mu$，所以我们总有$\lambda^{<\kappa} \ge \kappa$。

::: theorem thm:pcar-delta-system (Δ-系统引理，一般形式)
设$\kappa$是无穷基数，$\theta > \kappa$是正则基数，使得对每个$\alpha < \theta$都有$|\alpha|^{<\kappa} < \theta$。设$(A_i)_{i \in I}$是集合族，满足$|I| = \theta$，且对每个$i \in I$都有$|A_i| < \kappa$。那么存在集合$J \subseteq I$，满足$|J| = \theta$，使得$(A_i)_{i \in J}$是Δ-系统。
:::

当$\kappa = \omega$时，条件说的是$|\alpha|^{<\omega} < \theta$，这对每个不可数正则$\theta$都成立。所以@lem:cnch-delta-system就是$\kappa = \omega$、$\theta = \omega_1$的情形。

证明的思路是把一切都移到直线$\theta$上。于是每个集合$A_\delta$在$\delta$以下有一部分，从$\delta$起还有一部分，如@fig:pcar-delta-system所示。Fodor引理把下面部分保持在一个固定序数$\gamma$以下。$\gamma$的小子集很少，所以许多下面部分相同。上面部分我们逐个分开。初读时可跳过证明，直接看@cor:pcar-fn。

::: figure fig:pcar-delta-system {fig=f9-pcar-delta-system width=0.95}
直线$\theta$上的证明。每一行对应稳定集$S$中的一个点$\delta$，是一个集合$A_\delta$。$A_\delta$在$\delta$以下的部分位于$\gamma$之下，并且在每一行里都是同一个集合$R$。下一个$\delta'$取得比$A_\delta$的所有元素都大。所以各上面部分没有公共点。
:::

::: proof
集合$I$是各集合$I_\mu = \{i \in I : |A_i| = \mu\}$的并集，其中$\mu < \kappa$是基数。这样的集合至多有$\kappa < \theta$个，而$\theta$是正则的。所以某个$I_\mu$的大小为$\theta$。我们舍去其他下标，再重新编号：得到一个集合族$(A_\delta)_{\delta < \theta}$，其中各集合大小都是$\mu < \kappa$。所有$A_\delta$的并至多有$\theta \cdot \kappa = \theta$个元素（@thm:crd-union-bound）。所以我们还可以假设，对每个$\delta$都有$A_\delta \subseteq \theta$。

*平稳集。* 若$\mu$无穷，令$\nu = \mu^+$；若$\mu$有限，令$\nu = \omega$。那么$\nu$是正则基数，且$\mu < \nu \le \kappa < \theta$。设
$$ S = \{\delta < \theta : \operatorname{cf} \delta = \nu\} . $$
$S$在$\theta$中是平稳的。设$C$是闭无界集，$c: \theta \to C$是它的递增枚举。那么$c(\nu) \in C$是递增序列$(c(\xi))_{\xi < \nu}$的上确界，所以其余终性为$\operatorname{cf} \nu = \nu$。

*下面部分的界。* 设$\delta \in S$。集合$A_\delta \cap \delta$至多有$\mu < \operatorname{cf} \delta$个元素。所以它在$\delta$中不是共尾的，因而有上界$f(\delta) < \delta$。由@thm:club-fodor，存在平稳集$S' \subseteq S$，使得$f$在其上取常值。所以对某个无穷基数$\gamma < \theta$，对所有$\delta \in S'$都有$A_\delta \cap \delta \subseteq \gamma$。

*根*。$\gamma$ 的一个非空子集，最多包含 $\mu$ 个元素，是定义在 $\mu$ 到 $\gamma$ 上的函数的值域。因此，$\gamma$ 最多有 $|\gamma|^\mu + 1$ 个这样的子集。这个数量小于 $\theta$，这是由 $\theta$ 的条件决定的。平稳集 $S'$ 的大小为 $\theta$。由于 $\theta$ 是正则的，存在一个集合 $R \subseteq \gamma$ 和一个集合 $S'' \subseteq S'$，其大小为 $\theta$，且对所有 $\delta \in S''$ 都满足 $A_\delta \cap \delta = R$。

*上面部分。* 每个$A_\delta$的元素少于$\theta$个，因此在$\theta$中有界。我们对$\xi < \theta$递归地选择$\delta_\xi \in S''$：令$\delta_\xi$是$S''$中大于所有$\delta_\eta$、且大于$A_{\delta_\eta}$的所有元素的最小元素，其中$\eta < \xi$遍取较小者。它存在，因为少于$\theta$个有界子集在$\theta$中的并仍有界。令$J = \{\delta_\xi : \xi < \theta\}$。对$\eta < \xi$，有$A_{\delta_\eta} \subseteq \delta_\xi$。因此
$$ A_{\delta_\eta} \cap A_{\delta_\xi} = A_{\delta_\eta} \cap (A_{\delta_\xi} \cap \delta_\xi) = A_{\delta_\eta} \cap R = R . $$
所以$(A_\delta)_{\delta \in J}$是一个Δ-系统，其根为$R$。
:::

条件$|\alpha|^{<\kappa} < \theta$只用在一处，即计算可能的根时。$\theta$的正则性处处用到。基数$\kappa$可以是奇异的。

::: example ex:pcar-theta (哪个 θ 足够大？)
设集合$A_i$可数，所以$\kappa = \omega_1$。引理需要对所有$\alpha < \theta$都有$|\alpha|^{\aleph_0} < \theta$。当$\theta = \omega_2$时，这说的是$\aleph_1^{\aleph_0} < \aleph_2$；由于$\aleph_1^{\aleph_0} = 2^{\aleph_0}$，它成立当且仅当CH成立。不用CH，可以取$\theta = (2^{\aleph_0})^+$。一般地，若$\kappa$正则且$\lambda \ge 2$，则$\theta = (\lambda^{<\kappa})^+$是一个好选择，如下一个证明所示。

GCH并不能使每个正则基数$\theta > \kappa$都足够大。令$\kappa = \omega_1$，$\theta = \omega_{\omega + 1}$。由@thm:cof-konig，我们有$\aleph_\omega^{\aleph_0} > \aleph_\omega$。所以$\alpha = \omega_\omega$是这一条件的反例。
:::

## 小于 κ 的部分函数

::: corollary cor:pcar-fn (Fn(I, J, κ) 的链条件)
设$\kappa$是无穷基数，$I$和$J$是集合，且$|J| \ge 2$。那么$\operatorname{Fn}(I, J, \kappa)$具有$(|J|^{<\kappa})^+$-链条件。
:::

::: proof
设$\lambda = |J|^{<\kappa}$，$\theta = \lambda^+$。那么$\theta$是正则的，且$\theta > \lambda \ge \kappa$。

*设$\kappa$是正则的。* 先证$\lambda^{<\kappa} = \lambda$。集合$H$由所有从小于$\kappa$的序数到$J$的函数组成，其大小为$\kappa \cdot \lambda = \lambda$。设$\mu < \kappa$是基数，并设$h: \mu \to H$。由于$\kappa$是正则的，函数$h(\xi)$的长度有上界$\beta < \kappa$。固定$\beta$，这样的$h$由$\mu$个从$\beta$的一部分到$J$的函数给出。所以至多有$(|J| + 1)^{|\beta| \cdot \mu} \le \lambda$个（$|J|$有限时，注意对每个无穷$\rho$都有$(|J| + 1)^\rho = 2^\rho$）。$\beta$有$\kappa$种选法。所以$\lambda^\mu = |H|^\mu \le \kappa \cdot \lambda = \lambda$。

每个$\alpha < \theta$都有$|\alpha| \le \lambda$，所以$|\alpha|^{<\kappa} \le \lambda < \theta$。我们可以使用@thm:pcar-delta-system。设$(p_i)_{i < \theta}$为一组条件。存在一个大小为$\theta$的集合$K \subseteq \theta$，其域$\operatorname{dom}(p_i)$与$i \in K$构成一个根为$R$的Δ系统。这里$|R| < \kappa$。从$R$到$J$的函数最多有$|J|^{|R|} \le \lambda < \theta$个。因此，在$K$中存在$i \ne j$满足$p_i \restriction R = p_j \restriction R$。那么$p_i \cup p_j$是一个元素少于$\kappa$的函数。它是$p_i$和$p_j$的公共扩展。因此，不存在大小为$\theta$的反链。

*设$\kappa$是奇异的。* 设$(p_i)_{i < \theta}$是条件族。由于$\theta > \kappa$是正则的，存在无穷基数$\mu < \kappa$，使得对$\theta$个$i$都有$|p_i| \le \mu$。这些$p_i$是$\operatorname{Fn}(I, J, \mu^+)$中的条件，而$\mu^+ < \kappa$是正则的。由第一种情形，这个偏序集具有$(|J|^\mu)^+$-链条件，且$(|J|^\mu)^+ \le \theta$。所以其中两个$p_i$相容。
:::

常用到三种情况。

- $\operatorname{Fn}(I, J)$与$2 \le |J| \le \aleph_0$：这里$|J|^{<\omega} = \aleph_0$，我们再次得到ccc。
- $\operatorname{Fn}(I, 2, \omega_1)$：这里$2^{<\omega_1} = 2^{\aleph_0}$，所以这个偏序集具有$(2^{\aleph_0})^+$-链条件。在CH下，这就是$\omega_2$-链条件。集合$I$可以有任意大小。
- $\operatorname{Fn}(I, J, \kappa)$与$|J| = \lambda \ge \kappa$：这个偏序集具有$(\lambda^{<\kappa})^+$-cc。

这接近最佳可能的界限。令$|I| \ge \kappa$。对于每个$\mu < \kappa$，定义域大小为$\mu$的函数构成一个大小为$|J|^\mu$的反链。

::: check chk:pcar-delta-system
1. 一个两两不相交集合构成的 Δ-系统的根是什么？如果所有集合$A_\delta$都相等，证明会怎样？
2. 为什么证明使用共尾数为$\mu^+$的点$\delta$，而不是共尾数为$\omega$的点？
3. 假设 GCH 成立。对于哪些$\theta$，@cor:pcar-fn给出$\operatorname{Fn}(\omega_7, 2, \omega_3)$的$\theta$-cc？
4. 族 $(A_\alpha)_{\alpha < \omega_1}$ 与 $A_\alpha = \alpha$ 由可数集构成。它是否有一个不可数的子族，是 Δ-系统？
:::
