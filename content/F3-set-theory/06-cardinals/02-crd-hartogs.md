---
title: 哈托格定理与阿列夫数
---

是否存在不可数序数？康托尔定理给出了一个不可数集合$\mathcal{P}(\omega)$，但没有给出它的良序。本节对每个集合$A$构造一个序数，它不能单射到$A$。该证明使用替换公理，不使用选择公理。由此我们就能按顺序列出无穷基数，即阿列夫数。

## 哈托格数

::: definition def:crd-hartogs (哈托格数)
集合$A$的**哈托格数**$h(A)$是不能单射到$A$的最小序数。
:::

::: lean def:crd-hartogs
:::

只有知道这样的序数存在，这个定义才有意义。若有限集$A$有$n$个元素，则$h(A) = n + 1$。若$A = \omega$，则$h(A)$是最小的不可数序数。

::: theorem thm:crd-hartogs (哈托格定理)
对每个集合$A$，都存在一个不能单射到$A$的序数。哈托格数$h(A)$是由所有能单射到$A$的序数组成的集合，并且它是一个基数。该证明不使用选择公理。
:::

::: proof
设$W$为由所有满足$B \subseteq A$且$R \subseteq B \times B$是$B$上良序的数对$(B, R)$组成的集合。由$\mathcal{P}(A) \times \mathcal{P}(A \times A)$中的分离公理，它是一个集合。由@thm:wo-ordinal-type，$W$中的每个数对都有序型，再由替换公理得到该集合

$$
H = \{\operatorname{type}(B, R) : (B, R) \in W\}.
$$

一个序数$\alpha$属于$H$当且仅当它能单射地嵌入到$A$中。如果$f \colon \alpha \to A$是单射的，则其像$B = f[\alpha]$，继承$f$所携带的顺序，是一个类型为$\alpha$的良序子集。反之，如果$\alpha$是$(B, R)$的类型，则从$\alpha$到$B$的同构是$A$中的一个单射。

$H$是一个序数集合，并且向下封闭：如果$\beta < \alpha$且$\alpha$嵌入$A$，那么$\beta \subseteq \alpha$也成立。因此$H$是一个序数的传递集合，而传递集合就是序数（@def:wo-ordinal）。没有序数是自身的元素，所以$H \notin H$，并且$H$不能嵌入$A$。每个小于$H$的序数都属于$H$且能嵌入$A$。所以$H$是不能嵌入$A$的最小序数，且$H = h(A)$。

假设某个$\beta < h(A)$与$h(A)$等势。那么$h(A) \approx \beta$，且$\beta$能单射到$A$中，所以$h(A)$能单射到$A$中。这与假设矛盾，所以$h(A)$是初始序数。
:::

::: lean thm:crd-hartogs
:::

@fig:crd-hartogs说明了这个想法。$A$的所有良序子集的序型构成序数的一个初始段，而$h(A)$是紧接在这个初始段之后的第一个序数。需要小心的是集合$H$。所有能单射到$A$中的良序构成的类不是集合，但每个这样的良序都与$A$的某个子集上的良序同构，而这样的良序只有集合多个。

::: figure fig:crd-hartogs {fig=f3-crd-hartogs width=0.8}
集合$A$的哈特格斯数。集合$A$的每个良序子集$W$都有序型，这些序型构成序数的一个初始段。哈特格斯数$h(A)$是位于它们之后的最小序数，所以它不能单射到$A$中。
:::

若$A$有良序，则$|A| < h(A)$，且二者之间没有基数。若$|A| < \kappa$，则由@prop:crd-compare可知，$\kappa$不能单射到$A$中，所以$h(A) \le \kappa$。因此$h(\kappa)$是大于$\kappa$的最小基数。我们把它记作$\kappa^+ = h(\kappa)$，即$\kappa$的*后继基数*。

## 阿列夫数

把第4章的超限递归@thm:tfr-recursion与@prop:tfr-three-cases中的三种情况结合起来，现在就能按顺序给出无限基数。

::: definition def:crd-aleph (阿利夫)
对序数$\alpha$进行递归定义，令

1. $\omega_0 = \omega$;
2. $\omega_{\alpha + 1} = \omega_\alpha^+ = h(\omega_\alpha)$;
3. $\omega_\lambda = \sup \{\omega_\alpha : \alpha < \lambda\}$对于一个极限序数 $\lambda$。

基数$\omega_\alpha$也记作$\aleph_\alpha$，它就是下标为$\alpha$的**阿列夫**。
:::

::: lean def:crd-aleph
:::

名称$\omega_\alpha$和$\aleph_\alpha$指的是同一个集合。我们把它当作序数使用时，例如作为序列的定义域，就写作$\omega_\alpha$；把它当作大小时，就写作$\aleph_\alpha$。@fig:crd-cardinal-line展示了序数线上最前面的三个初始序数。

::: figure fig:crd-cardinal-line {fig=f3-crd-cardinal-line width=1}
数轴上的序数，其中标出了初始序数$\omega$、$\omega_1$和$\omega_2$。在$\omega$与$\omega_1$之间，是可数无穷序数，例如$\omega + 1$、$\omega \cdot 2$、$\omega^2$和$\omega^\omega$。在$\omega_1$与$\omega_2$之间，是大小为$\aleph_1$的序数。
:::

::: proposition prop:crd-alephs (阿列夫数列出了无限基数。)
1. 每一个$\omega_\alpha$都是一个无限基数，且$\alpha < \beta$蕴含$\omega_\alpha < \omega_\beta$。
2. 映射$\alpha \mapsto \omega_\alpha$是一个正规函数。
3. 每个无限基数都恰好等于某个$\omega_\alpha$，而且这样的$\alpha$是唯一的。
:::

::: proof
1. 对$\alpha$作归纳，分三种情况。序数$\omega$是无穷基数，而由@thm:crd-hartogs知，$h(\omega_\alpha)$是比$\omega_\alpha$大的基数。对于极限序数$\lambda$，设$\beta < \omega_\lambda$，并假设$\beta \approx \omega_\lambda$。那么对某个$\alpha < \lambda$有$\beta < \omega_\alpha$。现在$\omega_{\alpha + 1} \subseteq \omega_\lambda$能单射到$\beta \subseteq \omega_\alpha$中，这与$\omega_{\alpha + 1}$取为$h(\omega_\alpha)$矛盾。所以$\omega_\lambda$是基数。这个映射严格递增，因为$\omega_\alpha < \omega_{\alpha + 1}$，而且它把极限序数映为上确界。

2. 由第1部分可知它严格递增，由定义的第3种情况可知它连续。这正是@def:tfr-normal。

3. 设$\kappa$为一个无限基数。序数上的严格递增函数满足$\alpha \le \omega_\alpha$，由归纳法可知$\kappa \le \omega_\kappa$。设$\alpha$为满足$\kappa \le \omega_\alpha$的最小序数。若$\alpha = 0$，则$\kappa = \omega$；若$\alpha = \gamma + 1$，则$\omega_\gamma < \kappa$。因此，$\kappa$不能单射到$\omega_\gamma$，由@prop:crd-compare可知，且$h(\omega_\gamma) \le \kappa$。故得$\kappa = \omega_\alpha$。若$\alpha$是极限序数，则对每个$\gamma < \alpha$都有$\omega_\gamma < \kappa$，所以$\omega_\alpha \le \kappa$，且再次得到$\kappa = \omega_\alpha$。下标是唯一的，由第1部分可知。
:::

::: lean prop:crd-alephs
:::

由第2部分和第4章的不动点定理@thm:tfr-fixed-point，存在基数$\kappa$满足$\aleph_\kappa = \kappa$。最小的这样的基数是$\omega$、$\omega_\omega$、$\omega_{\omega_\omega}$等的上确界。这样的基数下面有$\kappa$个更小的基数。

## 第一个不可数序数

序数$\omega_1 = h(\omega)$是所有能单射到$\omega$中的序数组成的集合，也就是可数序数的集合。它是最小的不可数序数。每个可数序数，例如第5章中的$\omega^\omega$或$\varepsilon_0$，都小于它。第3章表明，每个可数序数都是$\mathbb{Q}$的某个子集的序型（@thm:wo-countable-in-q）。所以$\omega_1$也是$\mathbb{Q}$的所有良序子集的序型组成的集合。

基数 $\aleph_1$ 是最小的不可数基数。集合 $\mathbb{R}$ 是不可数的，因此在 $\mathbb{R}$ 有良序时，$\aleph_1 \le |\mathbb{R}|$ 成立。F1 的连续统假设 @rem:card-continuum-hypothesis 表明 $|\mathbb{R}| = \aleph_1$。ZFC 既不能证明该命题，也不能证明其否定。

::: example ex:crd-omega-one-limit ($\omega_1$中的可数序列是有界的。)
设$\alpha_0, \alpha_1, \alpha_2, \dots$是可数序数。它们的上确界是并集$\bigcup_n \alpha_n$，即可数个可数集的并。对每个$n$选取一个双射$f_n \colon \omega \to \alpha_n$，由@prop:card-countable-union的证明可知它是可数的。所以这个上确界是可数序数，并且小于$\omega_1$。第8章把$\omega_1$的这个性质称为正则性。
:::

::: check chk:crd-hartogs
1. $h(\{a, b, c\})$是什么？$h(\omega + 5)$是什么？
2. 为什么在@thm:crd-hartogs的证明中集合$H$是一个序数？
3. $\omega_\omega$是一个后继基数吗？它是极限序数吗？
:::
