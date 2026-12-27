---
title: 扩展一个预测度
---

勒贝格测度源于一个方法：先知道简单集合的大小，用简单集合覆盖其他集合，并应用卡拉泰奥德里测试。本节说明，只要简单集合的大小可数可加，这个办法就行得通；而且它给出的测度是唯一的。

在直线上，简单集合是若干个半开区间有限并集，这些区间彼此无缝拼合：$(0, 1] \cup (1, 2] = (0, 2]$。设$\mathcal{A}$为由有限个互不相交的区间$(a, b]$组成，且满足$-\infty \le a < b \le \infty$的集合族，其中$(a, \infty]$表示$(a, \infty)$，再加上$\varnothing$。两个这样的区间的交集要么是一个区间，要么为空；一个区间的补集最多是两个区间的并集。因此，$\mathcal{A}$在第二章的意义上构成一个代数。它不是一个$\sigma$-代数，因为区间$(\frac{1}{2n+1}, \frac{1}{2n}]$的并集不在$\mathcal{A}$中。

## 预测度

::: definition def:omeas-premeasure (预测度)
设$\mathcal{A}$为$X$的子集代数。$\mathcal{A}$上的**预测度**是函数$\mu_0 : \mathcal{A} \to [0, \infty]$，满足$\mu_0(\varnothing) = 0$，且满足：
$$ \mu_0\Big(\bigcup_{j=1}^{\infty} A_j\Big) = \sum_{j=1}^{\infty} \mu_0(A_j) $$ {#eq:omeas-premeasure}
只要$A_1, A_2, \dots \in \mathcal{A}$两两不相交且其并集属于$\mathcal{A}$。它是$\sigma$-有限的，若存在集合$X_k \in \mathcal{A}$，满足$\mu_0(X_k) < \infty$，使得$X = \bigcup_k X_k$。
:::

一个预测度是有限可加的（对充分大的$j$取$A_j = \varnothing$），因此它在$\mathcal{A}$上是单调的。

::: example ex:omeas-not-premeasure
在$X = \mathbb{N}$上，设$\mathcal{A}$由有限集和补集有限的集合组成。这是一个代数。对有限集$A$令$\mu_0(A) = 0$，对补集有限的$A$令$\mu_0(A) = 1$。两个不相交的集合不可能都具有有限补集，因此$\mu_0$是有限可加的。但$\mathbb{N} = \bigcup_n \{n\}$推出$1 = \mu_0(\mathbb{N}) \ne \sum_n \mu_0(\{n\}) = 0$。所以$\mu_0$不是预测度，且不存在定义在$\mathbb{N}$的所有子集上的测度扩展它。
:::

::: example ex:omeas-length-premeasure
对$A \in \mathcal{A}$是区间$(a_i, b_i]$的互不相交并，令$\mu_0(A) = \sum_i (b_i - a_i)$。于是$\mu_0(A) = m(A)$，因此$\mu_0$是预测度，它是$\sigma$-有限的，其中$X_k = (-k, k]$。在还没有勒贝格测度可用时，这需要@thm:omeas-interval的紧性论证，而@sec:omeas-stieltjes对每个递增右连续函数给出了这一论证。
:::

## 扩展定理

给定$\mathcal{A}$上的预测度$\mu_0$，像@eq:omeas-outer-from-cover中那样，用$\mathcal{A}$中的集合覆盖集合：
$$ \mu^*(E) = \inf \Big\{ \sum_k \mu_0(A_k) : A_k \in \mathcal{A}, \ E \subseteq \bigcup_k A_k \Big\}. $$ {#eq:omeas-induced-outer}
由@prop:omeas-outer-from-cover，这是一个外测度，即由$\mu_0$诱导的外测度。对长度而言，它就是$m^*$：区间$(a, b]$包含于$(a, b + \varepsilon)$，且$(a, b)$是互不相交的区间$(a + \frac{b - a}{k + 1}, a + \frac{b - a}{k}]$的并，这些区间的总长度相同。

::: theorem thm:omeas-extension (预测度的扩展)
设$\mu_0$是$X$的子集代数$\mathcal{A}$上的预测度，并设$\mu^*$是由$\mu_0$诱导的外测度。

1. 对每个$A \in \mathcal{A}$，有$\mu^*(A) = \mu_0(A)$。
2. $\mathcal{A}$中的每个集合都是$\mu^*$-可测的。因此，$\mu^*$在由$\mathcal{A}$生成的$\sigma$-代数$\sigma(\mathcal{A})$上的限制$\mu$是一个扩展$\mu_0$的测度。
3. 若$\nu$是$\sigma(\mathcal{A})$上的测度且扩展了$\mu_0$，则对每个$E \in \sigma(\mathcal{A})$有$\nu(E) \le \mu(E)$，当$\mu(E) < \infty$时取等号。若$\mu_0$是$\sigma$-有限的，则$\nu = \mu$。
:::

::: proof
*第一部分.* 集合$A$覆盖自身，因此$\mu^*(A) \le \mu_0(A)$。对于另一个不等式，令$A \subseteq \bigcup_k A_k$与$A_k \in \mathcal{A}$。集合$B_k = A \cap A_k \setminus (A_1 \cup \dots \cup A_{k-1})$位于$\mathcal{A}$中，两两不相交，包含于$A_k$，其并集为$A$。这里我们使用了$\mu_0$是预测度这一事实：
$$ \mu_0(A) = \sum_k \mu_0(B_k) \le \sum_k \mu_0(A_k). $$
对覆盖取下确界得到 $\mu_0(A) \le \mu^*(A)$。

*第二部分.* 如@lem:omeas-half-line所示，设$A \in \mathcal{A}$，设$\mu^*(E) < \infty$，取$E$的一个覆盖$A_k \in \mathcal{A}$，使其满足$\sum_k \mu_0(A_k) \le \mu^*(E) + \varepsilon$。集合$A_k \cap A$覆盖$E \cap A$，集合$A_k \setminus A$覆盖$E \setminus A$，且$\mu_0(A_k) = \mu_0(A_k \cap A) + \mu_0(A_k \setminus A)$。所以
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \sum_k \mu_0(A_k \cap A) + \sum_k \mu_0(A_k \setminus A) \le \mu^*(E) + \varepsilon. $$
所以 $\mathcal{A} \subseteq \mathcal{M}_{\mu^*}$。由 @thm:omeas-caratheodory可知，$\mathcal{M}_{\mu^*}$是一个 $\sigma$-代数，因此包含 $\sigma(\mathcal{A})$，且 $\mu^*$是定义在它上的测度。由第1部分可知，$\mu$扩展了 $\mu_0$。

*第三部分.* 设 $E \in \sigma(\mathcal{A})$，且 $A_k \in \mathcal{A}$覆盖 $E$。则 $\nu(E) \le \sum_k \nu(A_k) = \sum_k \mu_0(A_k)$，对覆盖取下确界得 $\nu(E) \le \mu(E)$。

现在设$\mu(E) < \infty$和$\varepsilon > 0$。取一个覆盖，使其满足$\sum_k \mu_0(A_k) < \mu(E) + \varepsilon$，并设$B = \bigcup_k A_k$。有限并集$A_1 \cup \dots \cup A_n$属于$\mathcal{A}$，其中$\nu$和$\mu$一致，且这些集合递增到$B$；由从下方的连续性得$\nu(B) = \mu(B)$。又有$\mu(B) \le \sum_k \mu_0(A_k) < \mu(E) + \varepsilon$，所以$\mu(B \setminus E) < \varepsilon$，且由第一部分得$\nu(B \setminus E) \le \mu(B \setminus E) < \varepsilon$。因此
$$ \mu(E) \le \mu(B) = \nu(B) = \nu(E) + \nu(B \setminus E) < \nu(E) + \varepsilon. $$
所以$\mu(E) \le \nu(E)$，两者相等。

若$\mu_0$是$\sigma$-有限的，可取$X_k$两两不相交（把$X_k$换成$X_k \setminus (X_1 \cup \dots \cup X_{k-1})$）。对每个$E \in \sigma(\mathcal{A})$，集合$E \cap X_k$都有有限测度，所以
$$ \nu(E) = \sum_k \nu(E \cap X_k) = \sum_k \mu(E \cap X_k) = \mu(E). $$
:::

该定理常以卡拉泰奥德里和汉恩命名。$\pi$-$\lambda$定理给出了第二条通往唯一性的途径（@thm:salg-uniqueness，@cor:salg-line）。

::: corollary cor:omeas-length-unique
勒贝格测度是$\mathbb{R}$的博雷尔集上满足对所有$a < b$有$\nu((a, b]) = b - a$的唯一测度$\nu$。
:::

::: proof
这样的$\nu$对$\mathcal{A}$中每个集合赋予@ex:omeas-length-premeasure的测度$\mu_0$，依据有限可加性；对无界区间则依据从下方的连续性。代数$\mathcal{A}$生成博雷尔集，因为每个开区间都是形如$(a, b]$的集合的可数并，且$\mu_0$是$\sigma$-有限的。因此由@thm:omeas-extension，在博雷尔集上$\nu = m$成立。
:::

## 当唯一性不成立时

::: example ex:omeas-not-unique
设$X = \mathbb{Q}$，设$\mathcal{A}$由形如$(a, b] \cap \mathbb{Q}$的集合的有限互不相交并组成，且对每个非空集合$A \in \mathcal{A}$有$\mu_0(A) = \infty$。这是一个预测度，且不是$\sigma$-有限的。由$\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$可知，$\sigma(\mathcal{A})$包含$\mathbb{Q}$的所有子集。计数测度和两倍计数测度都扩展$\mu_0$，因为$\mathcal{A}$中每个非空集合都是无限的。因此第3部分需要$\sigma$-有限性。
:::

测度$\mu$定义在$\mathcal{M}_{\mu^*}$上，可能大于$\sigma(\mathcal{A})$：对于长度而言是$\mathcal{L}$。对于$\sigma$-有限的预测度，额外的集合与$\sigma(\mathcal{A})$上的集合相差仅在零测集内，如@cor:omeas-borel-modulo-null（@exr:omeas-completion）所示。

::: check chk:omeas-extension
1. $\mathbb{R}$上有限个开区间的并集构成一个代数吗？
2. 在证明的第1部分中，为什么不能不使用集合$B_k$就写出$\mu_0(A) \le \sum_k \mu_0(A_k)$？
3. 在$X = \{1, 2, 3\}$上设$\mathcal{A} = \{\varnothing, \{1\}, \{2, 3\}, X\}$和$\mu_0(\{1\}) = 1$，$\mu_0(\{2, 3\}) = 2$。描述所有扩展$\mu_0$的$X$的子集上的测度，以及测度$\mu$在@thm:omeas-extension上的值。
:::
