---
title: 完美环
---

特征为$p$的环$A$称为*完美*的，如果弗罗贝尼乌斯映射$a \mapsto a^p$在$A$上是双射。此时每个$a \in A$在$A$中都有唯一的$p^n$次方根，记作$a^{1/p^n}$。特征为$p$的完美域在这个意义下是完美的。由$\mathbb{F}_p$上关于$t$、$t^{1/p}$、$t^{1/p^2}, \ldots$的所有多项式组成的环也是完美的。对这样的环，$W(A)$是我们熟知的一个环。

::: theorem thm:lwit-perfect (完美环的威特向量) {lean="none: Mathlib has the Witt vectors of a perfect field as a discrete valuation ring, but not the case of a perfect ring"}
设$A$是特征为$p$的完美环。

1. $p$在$W(A)$中不是零因子。
2. 对所有$n \geq 0$都有$p^nW(A) = V^nW(A)$。所以对$n \geq 1$有$W(A)/p^nW(A) \cong W_n(A)$，由$x \mapsto x_0$得$W(A)/pW(A) \cong A$。
3. 映射$W(A) \to \varprojlim W(A)/p^nW(A)$是双射的。
4. 对每一个$x \in W(A)$和每一个$n \geq 1$
$$ x \equiv \sum_{i = 0}^{n - 1} [x_i^{1/p^i}]\,p^i \pmod{p^nW(A)} . $$ {#eq:lwit-teichmuller-series}
:::

::: proof
由@eq:lwit-times-p，$px = 0$对所有$i$都意味着$x_i^p = 0$，于是$x_i = 0$，因为弗罗贝尼乌斯映射是单射。这是第1部分。由@prop:lwit-frobenius的第5部分，得$p^nx = V^nF^n(x)$。映射$F^n$在$W(A)$上是双射，因为每个分量都取$p^n$次幂。所以$p^nW(A) = V^nW(A)$，由@eq:lwit-ideals得第2部分。由第2部分，第3部分的极限就是环$W_n(A)$的极限，也就是$W(A)$。

第4部分中，令$b = x_i^{1/p^i}$。则$V^i[x_i] = V^iF^i([b]) = p^i[b]$，而@eq:lwit-expansion得出结论。
:::

在极限中，$x = \sum_{i \geq 0} [x_i^{1/p^i}]p^i$。这些是@eq:lwit-coordinates的坐标。$W(A)$的三条性质有了名字。

::: definition def:lwit-strict (严格p环) {lean="none: this library has no strict p-rings yet"}
环$B$称为**严格p环**，如果$p$在$B$中不是零因子，映射$B \to \varprojlim B/p^nB$是双射，且$B/pB$是特征为$p$的完美环。
:::

所以对每个特征为$p$的完美环$A$，$W(A)$是一个严格的$p$-环。我们将证明不存在其他这样的环，并且映射可以提升。为后续使用，我们允许目标环具有更一般的滤过。

::: theorem thm:lwit-universal (映射提升到威特向量) {lean="none: Mathlib has no universal property of the Witt vectors of a perfect ring"}
设$A$是一个特征为$p$的完美环。设$B$是一个具有理想$J$的环，使得$p \in J$成立，且映射$B \to \varprojlim B/J^n$是双射。设$h: A \to B/J$是一个环同态。

1. 存在唯一的环同态$H: W(A) \to B$，使得对所有$x \in W(A)$，$H(x)$属于$h(x_0)$模$J$。
2. 存在唯一的乘法映射$\tau: A \to B$，使得对所有$a \in A$，$\tau(a)$属于类$h(a)$。有$\tau(a) = H([a])$，且
$$ H(x) \equiv \sum_{i = 0}^{n} \tau(x_i^{1/p^i})\,p^i \pmod{J^{n + 1}} \qquad \text{for all } n \geq 0 . $$ {#eq:lwit-lift}
3. 若$J = pB$，$B$是严格$p$-环且$h$是同构，则$H$是同构。
:::

::: proof
计划如下。首先我们像第四章那样构造$\tau$。然后我们证明@eq:lwit-lift在模$J^{n + 1}$下定义了一个同态，因为它等于$n$-阶幽灵分量的值。极限是$H$。

*映射$\tau$。* 设$a \in A$。对每个$n$，在类$h(a^{1/p^n})$中取$b_n \in B$。则$b_{n + 1}^p \equiv b_n$模$J$，由@lem:lwit-congruence得$b_{n + 1}^{p^{n + 1}} \equiv b_n^{p^n}$模$J^{n + 1}$。由于$B$是$B/J^n$的极限，存在唯一的$\tau(a) \in B$，满足
$$ \tau(a) \equiv b_n^{p^n} \pmod{J^{n + 1}} \qquad \text{for all } n \geq 0 . $$ {#eq:lwit-tau}
由@lem:lwit-congruence可知，它不依赖$b_n$的选取。对$n = 0$，我们看到$\tau(a)$属于类$h(a)$。$a$和$a'$的所选乘积，就是$aa'$的一个选取，因此$\tau$是乘性的。若$\tau'$是另一个具有这一性质的乘法映射，则$\tau'(a) = \tau'(a^{1/p^n})^{p^n}$，且$\tau'(a^{1/p^n})$是$b_n$的一个可能取值。所以$\tau' = \tau$。

*模$J^{n + 1}$的同态。* 映射$w_n: W(B) \to B$是环同态。若把$y \in W(B)$的分量$y_i$各加上$J$中的元素，则$y_i^{p^{n - i}}$的变化量属于$J^{n - i + 1}$，$p^iy_i^{p^{n - i}}$的变化量属于$J^{n + 1}$。因此$w_n(y)$在$B/J^{n + 1}$中的类只依赖于$y$在$W(B/J)$中的像。映射$W(B) \to W(B/J)$是满同态。于是由$w_n$得到环同态$\omega_n: W(B/J) \to B/J^{n + 1}$。令
$$ H_n = \omega_n \circ W(h) \circ F^{-n} : \; W(A) \to W(A) \to W(B/J) \to B/J^{n + 1} . $$
它是环同态。向量$F^{-n}(x)$的分量是$x_i^{1/p^n}$，$\tau(x_i^{1/p^n})$是$h(x_i^{1/p^n})$到$B$的提升。所以$H_n(x)$是
$$ \sum_{i = 0}^{n} p^i\,\tau(x_i^{1/p^n})^{p^{n - i}} = \sum_{i = 0}^{n} p^i\,\tau(x_i^{1/p^i}) . $$

*极限。* $i = n$对应的项属于$J^n$。所以$H_n(x)$和$H_{n - 1}(x)$在$B/J^n$中的像相同。因此$H_n$定义环同态$H: W(A) \to \varprojlim B/J^n = B$，满足@eq:lwit-lift。对$n = 0$，得$H(x)$属于类$h(x_0)$；对$x = [a]$，得$H([a]) = \tau(a)$。

*唯一性。* 设$H'$是第1部分中的同态。映射$a \mapsto H'([a])$是乘法的，且提升$h$，所以它就是$\tau$。由@eq:lwit-teichmuller-series，对所有$n$有$H'(x) \equiv \sum_{i \leq n} \tau(x_i^{1/p^i})p^i$模$p^{n + 1}B \subseteq J^{n + 1}$。所以$H' = H$。

*第3部分。* 设$x \neq 0$。由@thm:lwit-perfect的第2部分，有$x = p^my$，其中$y_0 \neq 0$。则$H(y) \notin pB$，因为$h(y_0) \neq 0$。特别地，$H(y) \neq 0$，且$H(x) = p^mH(y) \neq 0$，因为$p$在$B$中不是零因子。所以$H$是单射。设$b \in B$。由于$h$是满射，存在$x^{(0)} \in W(A)$使得$b - H(x^{(0)}) = pb_1$，然后存在$x^{(1)}$使得$b_1 - H(x^{(1)}) = pb_2$，依此类推。由@thm:lwit-perfect的第3部分，存在$x \in W(A)$，对所有$n$有$x \equiv \sum_{i \leq n} p^ix^{(i)}$模$p^{n + 1}$。于是对所有$n$有$H(x) \equiv b$模$p^{n + 1}B$，且$H(x) = b$。
:::

该定理有两个用途。对于$B = W(A')$且环$A'$完美的情况，它说明每个同态$A \to A'$恰好有一个提升$W(A) \to W(A')$，且这个提升是$W(h)$。@fig:lwit-perfect展示了这个方形图。对于严格的$p$-环$B$，它说明$B \cong W(B/pB)$。特别地，$W(A)$是具有剩余环$A$的唯一严格$p$-环，且在$A$上诱导恒等映射的同构恰好只有一个。

::: figure fig:lwit-perfect {fig=t5-lwit-perfect width=0.8}
特征为$p$的完美环的同态$h$及其提升$H = W(h)$。竖直映射是模$p$、模$x \mapsto x_0$的约化。虚线箭头是使方形图交换的唯一环同态。
:::

::: corollary cor:lwit-unramified (有限域) {lean="none: this library has only the prime field, not the other finite fields"}
1. $W(\mathbb{F}_p) \cong \mathbb{Z}_p$ 和 $W_n(\mathbb{F}_p) \cong \mathbb{Z}/p^n$。
2. 设$q = p^f$，并设$K_f$是$\mathbb{Q}_p$的$f$次非分歧扩张。则$W(\mathbb{F}_q) \cong \mathcal{O}_{K_f}$。这个同构将$[a]$映射到$a$的Teichmüller代表元，并将$F$映射到$\operatorname{Gal}(K_f/\mathbb{Q}_p)$在@cor:lunr-each-degree中的生成元$\varphi$。
:::

::: proof
环$\mathcal{O}_{K_f}$是完备的，$p$是素元且非零，剩余域$\mathbb{F}_q$是完美的。所以它是一个严格的$p$-环，定理的第3部分给出$W(\mathbb{F}_q) \cong \mathcal{O}_{K_f}$。由@thm:lcdv-teichmuller中的唯一性，映射$\tau$是$a \mapsto [a]$。$F$和$\varphi$都是$\mathbb{F}_q$中映射$a \mapsto a^p$的提升，因此由第1部分，二者一致。对于$f = 1$，这是第一个结论；再模$p^n$约化即可。
:::

::: example ex:lwit-components-of-two (分量与数位)
由@ex:lcdv-digits-of-two知，数$2 \in \mathbb{Z}_5$的Teichmüller数位为$2, 4, 3, 0, \ldots$。在$\mathbb{F}_5$中有$a^{1/5^i} = a$。因此在$W(\mathbb{F}_5)$中，$2 = (2, 4, 3, 0, \ldots)$。

在$\mathbb{F}_4$上，数位和分量不同。由@ex:lwit-first-carries知，元素$1 + \omega \in \mathbb{Z}_2[\omega]$的数位是$a_0 = \omega^2$和$a_1 = \omega^2$，其分量是$x_0 = \omega^2$和$x_1 = a_1^2 = \omega$。多项式$S_1$也给出相同结果：对于$(1, 0) + (\omega, 0)$，它是$-1 \cdot \omega = \omega$。
:::

::: corollary cor:lwit-dvr (完美域) {lean="none: this library has not stated the completeness, the residue field and the uniqueness yet"}
设$k$是特征为$p$的完美域。则$W(k)$是特征为$0$的完备离散赋值环，素元为$p$，剩余域为$k$。其他每个这样的环$B$都与$W(k)$同构，且在$k$上诱导恒等映射的同构恰好只有一个。
:::

::: proof
设$x \in W(k)$，其中$x_0 \neq 0$。存在$y$满足$y_0 = x_0^{-1}$，于是对某个$z$有$xy = 1 - pz$。由@thm:lwit-perfect的第3部分，级数$\sum p^iz^i$收敛，并且是$1 - pz$的逆。所以$x$是单位。每个非零元素都可写成$p^mx$，其中$x$如上。因此$W(k)$是整环，其中每个非零元素都是单位乘以$p$的幂。又$p$不是单位。这是一个离散赋值环，而且是完备的。由于$p$不是零因子，特征为$0$。这样的环$B$是满足$B/pB = k$的严格$p$-环，并且适用@thm:lwit-universal。
:::

::: pitfall pit:lwit-nonperfect (不要忘记“完美”)
设$k = \mathbb{F}_p(s)$。元素$V([s])$不在$pW(k)$中，因为由@eq:lwit-times-p知，$pW(k)$中元素的第$x_1$个分量是$p$次幂。所以$W(k)/pW(k)$不等于$k$，且$p$不能生成映射$W(k) \to k$的核$VW(k)$。环$W(k)$不是离散赋值环，甚至不是诺特环（@exr:lwit-not-noetherian）。素元为$p$、剩余域为$k$的完备离散赋值环确实存在[@cohen1946]，但它不是$W(k)$。
:::

::: check chk:lwit-perfect
1. 下列环中哪些是完美的：$\mathbb{F}_9$、$\mathbb{F}_p[t]$、$\mathbb{F}_p \times \mathbb{F}_p$、$\mathbb{F}_p[t]/(t^2)$？
2. 描述 $W(\mathbb{F}_p \times \mathbb{F}_p)$。
3. 有多少个环同态 $W(\mathbb{F}_4) \to W(\mathbb{F}_{16})$？
:::
