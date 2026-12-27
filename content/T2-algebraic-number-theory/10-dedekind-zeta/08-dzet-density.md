---
title: 密度
---

在$\mathbb{Q}(i)$中，约一半的素数分裂；在$\mathbb{Q}(\zeta_5)$中，约四分之一。素域 ζ$\zeta_K$ 的极点解释了这些比例，并说明了更多：只要知道哪些素数在$\mathbb{Q}$的一个伽罗瓦扩张中完全分裂，就能确定这个扩张。

## 度量一组素数

由@thm:dzet-dirichlet取$m = 1$，对所有素数的和$\sum_p p^{-s}$，对$1 < s < 2$等于$\log\frac{1}{s-1} + O(1)$。我们把它与其他素数集合作比较。

::: definition def:dzet-density (狄利克雷密度)
一组素数$A$具有**狄利克雷密度**$\delta$，如果
$$ \lim_{s \to 1,\ s > 1}\ \frac{\sum_{p \in A}p^{-s}}{\log\frac{1}{s-1}} = \delta . $$
:::

::: lean def:dzet-density
:::

所有素数的密度是$1$，有限集的密度是$0$。若$A$和$B$不相交且都有密度，则$A \cup B$的密度是它们的和。由@thm:dzet-dirichlet可知，满足$p \equiv a \pmod m$和$\gcd(a, m) = 1$的素数具有狄利克雷密度$1/\varphi(m)$。

A5 使用自然密度。若存在极限，它是落在$A$中的素数$p \leq x$所占比例的极限。这两个概念在一个方向上一致。

::: proposition prop:dzet-natural-density (自然密度给出狄利克雷密度) {lean="none: the proof by partial summation uses the natural density of a set of primes, which Mathlib does not have"}
如果一个素数集合$A$具有自然密度$\delta$，那么它也具有狄利克雷密度$\delta$。
:::

::: proof
对素数$p$，若$p \in A$，设$u_p = 1 - \delta$；否则设$u_p = -\delta$。设$U(x) = \sum_{p \leq x}u_p$，并设$\pi(x)$为满足$p \leq x$的素数个数。设$\eta > 0$。由假设，存在$x_0$，使得对$x \geq x_0$有$\lvert U(x)\rvert \leq \eta\pi(x)$。对$s > 1$，有$p^{-s} = \int_p^\infty sx^{-s-1}\,dx$，所以
$$ \Bigl\lvert\sum_p\frac{u_p}{p^s}\Bigr\rvert = \Bigl\lvert\int_2^\infty\frac{s\,U(x)}{x^{s+1}}\,dx\Bigr\rvert \leq \pi(x_0) + \eta\int_2^\infty\frac{s\,\pi(x)}{x^{s+1}}\,dx = \pi(x_0) + \eta\sum_p\frac{1}{p^s} . $$
我们除以$\log\frac{1}{s-1}$，并令$s$趋于$1$。于是对所有接近$1$的$s$，左边至多为$2\eta$。由于$\eta$是任意的，极限为$0$，且$\sum_{p \in A}p^{-s} = \sum_p u_pp^{-s} + \delta\sum_p p^{-s}$。
:::

## 次数为 1 的素数

::: lemma lem:dzet-degree-one (剩余次数为 1 的素数) {lean="none: the sum over the primes of residue degree 1 needs the Euler product of the Dedekind zeta function, which Mathlib does not have"}
设$K$为数域，$n_1(p)$为$K$中在$p$之上、剩余次数为$1$的素理想个数。则对$1 < s < 2$
$$ \sum_p\frac{n_1(p)}{p^s} = \log\frac{1}{s-1} + O(1) . $$
:::

::: proof
由@thm:dzet-class-number-formula可知，函数$(s-1)\zeta_K(s)$在$1 < s \leq 2$上连续且为正，且在$s = 1$处有正的极限。因此$\log\zeta_K(s) = \log\frac{1}{s-1} + O(1)$。由@prop:dzet-euler
$$ \log\zeta_K(s) = \sum_{\mathfrak{p}}\sum_{k=1}^{\infty}\frac{1}{k(\operatorname{N}\mathfrak{p})^{ks}} . $$
满足$k = 1$且剩余次数为$1$的项给出引理中的和。每个$p$之上至多有$n = [K : \mathbb{Q}]$个素理想。对一个$\mathfrak{p}$，在$p$之上的其他项是不同幂$p^{-js}$（$j \geq 2$），系数至多为$1$。所以它们合起来至多为$\sum_p n\sum_{j \geq 2}p^{-j} \leq n$。
:::

该引理对任何数域都成立，无论它是不是伽罗瓦扩张。平均而言，在素数模下，一个在$\mathbb{Q}$上不可约的多项式在模$p$时有一个根。

::: theorem thm:dzet-split-density (完全分裂的素数) {lean="none: the proof uses the sum over the primes of residue degree 1, which needs an Euler product that Mathlib does not have"}
设$K$是$\mathbb{Q}$的伽罗瓦扩张，次数为$n$。在$K$中完全分裂的素数具有狄利克雷密度$1/n$。
:::

::: proof
有限多个素数在$K$（@thm:ramk-discriminant）中分裂。对于其他素数，其在$p$上的剩余次数均相等，因为$K$是伽罗瓦扩张（@thm:ramk-transitive），且$efg = n$与$e = 1$。因此，$n_1(p) = n$若$p$完全分裂，否则$n_1(p) = 0$。由@lem:dzet-degree-one可知，所有完全分裂素数上的$p^{-s}$之和为$\frac1n\log\frac{1}{s-1} + O(1)$。
:::

::: example ex:dzet-shares (三个域)
在前$10000$个素数中，$4984$个在$\mathbb{Q}(i)$中完全分裂，$2484$个在$\mathbb{Q}(\zeta_5)$中完全分裂，$1634$个在$x^3 - 2$的分裂域中完全分裂（@fig:dzet-density）。次数分别为$2$、$4$和$6$。对第三个域，没有同余式能描述这些素数（@prop:ramk-no-congruence）。
:::

::: figure fig:dzet-density {fig=t2-dzet-density width=0.85}
在前$N$个素数中，完全分裂的素数所占比例，随$N \leq 10000$变化：分别在$\mathbb{Q}(i)$、$\mathbb{Q}(\zeta_5)$以及$x^3 - 2$的分裂域中。虚线表示$\frac12$、$\frac14$和$\frac16$。
:::

## 素数决定域

::: corollary cor:dzet-bauer (巴乌尔) {lean="none: the proof uses the density of the primes that split completely, which Mathlib does not have"}
设$K$和$L$是$\mathbb{Q}$在$\mathbb{C}$中的有限伽罗瓦扩张。若除有限多个外，所有在$K$中完全分裂的素数也在$L$中完全分裂，则$L \subseteq K$。所以，除有限多个外，$K = L$当且仅当同一批素数在$K$和$L$中都完全分裂。
:::

@exr:dzet-bauer要求证明，它比较了$K$与复合体$KL$的密度。这一结果可追溯至Bauer [@bauer1916]。因此，说明哪些素数完全分裂的规律，就是伽罗瓦扩张的完整描述。对于$\mathbb{Q}$的阿贝尔扩张，该规律表现为同余关系，而寻找其他域上的此类规律，正是类域论的目标。

::: pitfall pit:dzet-bauer (需要用到伽罗瓦理论)
设$K = \mathbb{Q}(\sqrt[3]2)$，其伽罗瓦闭包为$L$。由@prop:ramk-split-subfield知，同一素数在$K$和$L$中完全分裂，但$K \neq L$。对于非伽罗瓦域，即使整个ζ函数也无法将该域确定到同构（@exr:dzet-perlis）。
:::

完全分裂是可能的一种情形。在伽罗瓦扩张中，每个非分歧素数都有一个弗罗贝尼乌斯元素（至多相差共轭），当该元素为$1$时，此素数会完全分裂。切博塔廖夫定理以相同方式处理所有元素。A5 用自然密度（@thm:cgal-chebotarev）表述该定理。设$K/\mathbb{Q}$是伽罗瓦扩张，其群为$G$，又设$C$是$G$的一个共轭类，那么弗罗贝尼乌斯元素落在$C$中的素数，其密度为$\lvert C\rvert/\lvert G\rvert$。

由@prop:dzet-natural-density可知，它们具有相同的狄利克雷密度。对于$C = \{1\}$，它就是@thm:dzet-split-density。对于$K = \mathbb{Q}(\zeta_m)$，$p$的弗罗贝尼乌斯元素将$\zeta_m$映为$\zeta_m^p$，命题即为@thm:dzet-dirichlet。因此，本章证明了切博塔廖夫定理在狄利克雷密度意义下的两个情形。一般情形由切博塔廖夫[@chebotarev1926]证明。

::: check chk:dzet-density
1. 以$1$或$9$结尾的素数具有什么密度？它们在哪个二次域中分裂？
2. 哪些素数在$\mathbb{Q}(\sqrt2, \sqrt3)$中完全分裂？用同余关系描述这些素数。
3. 设$K$是一个在$\mathbb{Q}$上不伽罗瓦的三次域。在$K$中完全分裂的素数具有什么密度？
:::
