---
title: 该扩张满足 ZFC。
---

设$\dot{c}$是新集合$c \subseteq \omega$的名称，并设$\varphi(n)$表示“$n$是偶数，并且$n \in \dot{c}$”。集合$\{n : \varphi(n) \text{ is true in } M[G]\}$在$M[G]$中吗？如果在，$M$中就有它的名称。我们取$\{(\check{n}, p) : p \Vdash \varphi(\check{n})\}$。强迫定理说明，它属于$M$，并且它的值是正确的。本节对 ZFC 的每条公理都做同样的处理。

## 每条公理的一个名称

::: theorem thm:fnam-zfc (一般扩张中的 ZFC)
1. 设$M$是 ZFC 的可数传递模型，设$\mathbb{P} \in M$是强迫偏序集，设$G$是$\mathbb{P}$上在$M$之上的通用滤子。那么$M[G]$是 ZFC 的可数传递模型。
2. 对 ZFC 公理的每个有限列表$\Delta$，都存在 ZFC 公理的一个有限列表$\Lambda$，使得 ZFC 能证明以下内容：设$M$是$\Lambda$的可数传递模型，设$\mathbb{P} \in M$是强迫偏序集，设$G$是$\mathbb{P}$上在$M$之上的通用滤子。那么$\Delta$中的所有语句在$M[G]$中为真。
:::

*证明思路。* 由@thm:fnam-extension可知，$M[G]$是可数的且传递的。因此@prop:absm-axiom-tests告诉我们每条公理要求哪个集合属于$M[G]$。只要我们在$M$中给出一个集合的名称，这个集合就属于$M[G]$。对大多数公理来说，名称由满足条件$\mathbb{1}$的条目组成，它的值可能太大。分离公理（我们很早就证明了它）接着把这个名称缩小。分离公理的名称见@fig:fnam-comprehension。其条目上的条件由强迫关系求出。

::: figure fig:fnam-comprehension {fig=f9-fnam-comprehension width=0.8}
由公式$\varphi$从$\{\sigma_G, \rho_G, \pi_G\}$中选出的子集$B$的名称。每行是定义域中的一个名称。每行的彩色部分，是强迫“这个名称的值属于$\tau_G$且具有性质$\varphi$”的条件组成的集合。新名称的条目，是每一行与其彩色部分中一个条件组成的数对。通用滤子与第一行、第三行的彩色部分都相交，所以$B$有元素$\sigma_G$和$\pi_G$。
:::

::: proof
*外延性与基础公理。* 它们在每个非空传递集中都成立。

*配对。* 对名称$\sigma, \tau \in M^{\mathbb{P}}$，名称$\operatorname{up}(\sigma, \tau) = \{(\sigma, \mathbb{1}), (\tau, \mathbb{1})\}$属于$M$，它的值是$\{\sigma_G, \tau_G\}$。

*分离。* 设$\varphi(x, \bar{y})$是一个公式，设$\tau, \bar{\rho}$是$M^{\mathbb{P}}$中的名称，并设$B = \{x \in \tau_G : \varphi(x, \bar{\rho}_G) \text{ is true in } M[G]\}$。我们需要$B \in M[G]$。设
$$ \nu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash \sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})\} . $$ {#eq:fnam-separation}
由@thm:fnam-definability和$M$中的分离公理，我们有$\nu \in M$，并且$\nu$是一个名称。我们证明$\nu_G = B$。$\nu_G$中的元素是$\sigma_G$，其中$(\sigma, p) \in \nu$且$p \in G$。由强迫的定义，$\sigma_G \in \tau_G$和$\varphi(\sigma_G, \bar{\rho}_G)$在$M[G]$中为真。所以$\sigma_G \in B$。反过来，$B$中的元素是某个$\sigma \in \operatorname{dom}(\tau)$的$\sigma_G$。由@thm:fnam-truth，存在$p \in G$强迫$\sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})$。所以$(\sigma, p) \in \nu$和$\sigma_G \in \nu_G$。

*并集。* 对$\tau \in M^{\mathbb{P}}$，设$\nu = \{(\rho, \mathbb{1}) : \rho \in \operatorname{dom}(\sigma) \text{ for some } \sigma \in \operatorname{dom}(\tau)\}$。如果$y \in x \in \tau_G$，那么$x = \sigma_G$，其中$\sigma \in \operatorname{dom}(\tau)$；并且$y = \rho_G$，其中$\rho \in \operatorname{dom}(\sigma)$。所以$\bigcup \tau_G \subseteq \nu_G$。

*幂集。* 设$\tau \in M^{\mathbb{P}}$，设$S$是$\operatorname{dom}(\tau) \times \mathbb{P}$的所有属于$M$的子集组成的集合。由$M$中的幂集公理，它属于$M$，并且它的元素都是名称。设$\nu = S \times \{\mathbb{1}\}$。我们断言，对于每个满足$x \subseteq \tau_G$的$x \in M[G]$，都有$\nu_G$。设$x = \rho_G$，其中$\rho \in M^{\mathbb{P}}$，并设
$$ \mu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash \sigma \in \rho\} . $$ {#eq:fnam-power}
那么$\mu \in S$，且$\mu_G \subseteq \rho_G$。如果$y \in x$，那么$y \in \tau_G$，所以$y = \sigma_G$，其中$\sigma \in \operatorname{dom}(\tau)$。由@thm:fnam-truth，存在$p \in G$强迫$\sigma \in \rho$，所以$y \in \mu_G$。因此$x = \mu_G \in \nu_G$。名称$\rho$可以在$M$中的任意位置。同一集合的新名称$\mu$属于固定集合$S$。

*替换。* 设$\varphi(x, y, \bar{z})$是一个公式，设$\tau, \bar{\rho}$是$M^{\mathbb{P}}$中的名称。假设对每个$x \in \tau_G$，恰有一个$y \in M[G]$使得$\varphi(x, y, \bar{\rho}_G)$在$M[G]$中为真。我们在$M$中工作。对$\sigma \in \operatorname{dom}(\tau)$和$p \in \mathbb{P}$，令$\alpha(\sigma, p)$是使得某个名称$\pi \in V_\alpha$满足$p \Vdash \varphi(\sigma, \pi, \bar{\rho})$的最小序数$\alpha$；如果不存在这样的名称，则令$\alpha(\sigma, p) = 0$。由$M$中的替换公理，这些序数有一个上界$\gamma$。令$S$是$V_\gamma$中的所有名称组成的集合，其中$V_\gamma$在$M$中解释；并令$\nu = S \times \{\mathbb{1}\}$。

现在设$x \in \tau_G$，设$x = \sigma_G$，其中$\sigma \in \operatorname{dom}(\tau)$，并设$y = \pi_G$是它的元素。某个$p \in G$强迫$\varphi(\sigma, \pi, \bar{\rho})$。所以存在名称$\pi' \in S$满足$p \Vdash \varphi(\sigma, \pi', \bar{\rho})$。于是$\varphi(x, \pi'_G, \bar{\rho}_G)$在$M[G]$中为真；又因为$y$是唯一的这样的集合，所以$\pi'_G = y$。因此$y \in \nu_G$。

*无穷。* 我们有$\omega \in M \subseteq M[G]$。

*选择。* 设$\tau \in M^{\mathbb{P}}$。我们先证明：$M[G]$包含一个定义在序数$\alpha$上的函数$f$，使得$\tau_G$的所有元素都是$f$的取值。由$M$中的选择公理，存在一个列表$\operatorname{dom}(\tau) = \{\sigma_\xi : \xi < \alpha\}$属于$M$。设
$$ \dot{f} = \{(\operatorname{op}(\check{\xi}, \sigma_\xi), \mathbb{1}) : \xi < \alpha\} . $$ {#eq:fnam-choice}
它的值是$f = \{(\xi, (\sigma_\xi)_G) : \xi < \alpha\}$，并且$\tau_G$的每个元素都是某个$(\sigma_\xi)_G$。现在设$A \in M[G]$是一个由非空集合组成的集合，并对$\bigcup A$取这样一个$f$。对$x \in A$，取使$f(\xi) \in x$成立的最小$\xi$，令$h(x) = f(\xi)$。那么$h$是选择函数，并且由我们已经证明的公理可得$h \in M[G]$。

*第 2 部分。* 看公理$\delta$（属于$\Delta$）的证明。它是一个有限的文本。它用到$M$中有限多条公理。其中一些公理用于定义名称、取值，以及原子公式的$\Vdash^*$所需的递归。另一些给出出现的有限多个公式在强迫定理中所用的稠密集。其余的则给出上面构造的集合。把$\delta \in \Delta$的所有这些公理都放入$\Lambda$。然后，对$\Lambda$的每个传递模型$M$，名称、取值和$M[G]$都有意义，因为$\Lambda$中包含它们递归所需的公理。
:::

$M[G]$中分离公理的证明，用到$M$中的分离公理和强迫定理。替换公理的证明只用到$M$中的替换公理，而只有选择公理的证明，才用到$M$中的选择公理。所以，如果$M$是 ZF 的模型，那么$M[G]$也是 ZF 的模型。

::: pitfall
在第 2 部分中，列表$\Lambda$比$\Delta$长。要得到$M[G]$中分离公理的一种情形，我们用到$M$中的其他情形，用“$p \Vdash^* \varphi(\bar{\tau})$”代替$\varphi$。所以“$\Delta$的模型有一个扩张，它是$\Delta$的模型”并不是我们所证明的内容。
:::

现在可以在$M[G]$中使用 ZFC 的所有定理。例如，在$M[G]$中，集合$c$（由@ex:fnam-cohen-name给出）有补集、特征函数，并且在$\mathcal{P}(\omega)$中有一个位置，我们不必为它们找名称。

## 不同的偏序集，相同的扩展

稠密嵌入把通用滤子从一个偏序集带到另一个偏序集（@lem:fpos-dense-embedding）。两者的扩张是同一个集合。

::: proposition prop:fnam-dense-embedding (稠密嵌入与扩展)
设$\mathbb{P}, \mathbb{Q} \in M$是强迫偏序集，设$i: \mathbb{P} \to \mathbb{Q}$是稠密嵌入，且$i \in M$。

1. 设$G$是$\mathbb{P}$上在$M$之上的通用滤子；如果$H = \{q \in \mathbb{Q} : i(p) \le q \text{ for some } p \in G\}$，那么$M[G] = M[H]$。
2. 设$H$是$\mathbb{Q}$上在$M$之上的通用滤子；如果$G = i^{-1}[H]$，那么$M[G] = M[H]$。

所以$\mathbb{P}$和$\mathbb{Q}$有相同的$M$的力迫扩张。
:::

::: proof
*第一部分.* 由@lem:fpos-dense-embedding可知，$H$在$\mathbb{Q}$上关于$M$是泛型的，并且，一个包含$M$的ZF传递模型包含$G$当且仅当它包含$H$。集合$M[G]$是ZF的传递模型，且$M \subseteq M[G]$，$G \in M[G]$。因此$H \in M[G]$，而@thm:fnam-extension的第4部分给出$M[H] \subseteq M[G]$。同理可得$M[G] \subseteq M[H]$。

*第二部分.* 根据@lem:fpos-dense-embedding的第3部分，$G$是泛型的，$H$是第一部分由$G$构造出的滤子。
:::

例如，偏序集$\mathbb{P}$和在$M$中计算出的、它的布尔完备化中的非零元，有相同的泛型扩张。$2^{<\omega}$中的序列和$\operatorname{Fn}(\omega, 2)$中的条件也有相同的扩张。所以我们选择最便于处理的偏序集。

::: check chk:fnam-zfc
1. 给出名称$\nu$在@eq:fnam-separation中针对$\mathbb{P} = \{\mathbb{1}, a, b\}$、$\tau = \{(\emptyset, \mathbb{1}), (\check{1}, a)\}$和公式“$x \ne \emptyset$”的条目。
2. 在幂集的证明中，为什么不取由所有满足$\mathbb{1} \Vdash \rho \subseteq \tau$的名称$\rho$组成的集合？
3. 替换公理的证明在哪里用到了$y$是具有该性质的唯一集合这一点？
4. $M$是不带选择公理的ZF的传递模型。证明中的哪些步骤仍然有效，结果是什么？
:::
