---
title: 质数如何分裂
---

对于不整除$n$的素数$p$，由@thm:ramk-cyclotomic可知其分裂情况。剩余次数是$p$模$n$的阶。在本节中，我们加入整除$n$的素数，然后研究子域。

## 所有质数

::: proposition prop:cyfd-splitting (分圆域中的分裂)
设$p$为素数，设$n = p^a m$，且$a \geq 0$、$p \nmid m$。设$f$为$p$模$m$的阶，并设$g = \varphi(m)/f$。则在$\mathbb{Q}(\zeta_n)$中
$$ (p) = (\mathfrak{P}_1 \cdots \mathfrak{P}_g)^e \quad \text{with} \quad e = \varphi(p^a) , $$
且所有$\mathfrak{P}_i$互不相同，剩余次数均为$f$。
:::

::: proof
域$L = \mathbb{Q}(\zeta_n)$是$\mathbb{Q}$上的伽罗瓦扩张，因此$p$上所有素理想的$e$相同，$f$也相同。我们记它们为$e_L$和$f_L$，$g_L$是它们的个数，所以$e_L f_L g_L = \varphi(n) = \varphi(p^a)\varphi(m)$。该域包含$\mathbb{Q}(\zeta_{p^a})$，其中由@lem:cyfd-lambda知$p$的分歧指数是$\varphi(p^a)$（当$p^a \leq 2$时，此指数为$1$）。它也包含$\mathbb{Q}(\zeta_m)$，其中由@thm:ramk-cyclotomic知$p$的剩余次数是$f$，且有$g$个素理想。数$e$和$f$在域塔中具有乘法性（@eq:ramk-tower-ef），且较小域的每个素理想上都存在一个较大域的素理想。因此$e_L \geq \varphi(p^a)$、$f_L \geq f$和$g_L \geq g$。三个下界之积为$\varphi(p^a)fg = \varphi(n)$。所以三个不等式都取等号。
:::

::: lean prop:cyfd-splitting
:::

::: example ex:cyfd-splitting (能整除$n$的质数)
- 在$\mathbb{Q}(\zeta_{12})$中，素数$2$有$n = 2^2 \cdot 3$。所以$e = \varphi(4) = 2$，且$f = 2$是$2$模$3$的阶，且$g = 1$。素数$3$有$e = \varphi(3) = 2$、$f = 2$和$g = 1$。素数$5$无分歧，其$f = 2$和$g = 2$，因为$5^2 = 25 \equiv 1 \pmod{12}$。
- 在$\mathbb{Q}(\zeta_{15})$中，对于$p = 3$的值为$e = 2$、$f = 4$、$g = 1$，对于$p = 5$的值为$e = 4$、$f = 2$、$g = 1$。
- 在$\mathbb{Q}(\zeta_{28})$中，素数$2$有$e = 2$。$2$模$7$的阶是$3$，所以$f = 3$和$g = 2$。
:::

@fig:cyfd-splitting展示了小于$50$的质数在三个域中的分布情况。在$n = 23$中，可以看出$f$的可能取值很少，因为其阶整除$22$。

::: figure fig:cyfd-splitting {fig=t2-cyfd-splitting width=0.95}
图示为$n = 5$、$7$和$23$时$\mathbb{Q}(\zeta_n)$中小于$50$的素数$p$。方框中的数字是剩余次数$f$。深色方框表示完全分裂的素数，字母$R$表示分歧的素数。
:::

::: corollary cor:cyfd-norms (素数的范数)
设$\mathfrak{P}$是$\mathbb{Q}(\zeta_n)$中不整除$n$的素理想。则$\operatorname{N}\mathfrak{P} \equiv 1 \pmod n$。
:::

::: proof
范数是 $p^f$，其中 $f$是 $p$对 $n$的阶。
:::

::: lean cor:cyfd-norms
:::

一个范数来自$\mathbb{Z}[\zeta_5]$的素因子是$5$，素因子$p \equiv 1 \pmod 5$，以及其他指数至少为$2$的素因子。例如，$3 + \zeta_5$的范数是$\frac{3^5 + 1}{4} = 61$，$4 + \zeta_5$的范数是$\frac{4^5 + 1}{5} = 205 = 5 \cdot 41$，而$61$和$41$是$1$模$5$。

## 子域

设 $G = (\mathbb{Z}/n\mathbb{Z})^\times$。根据伽罗瓦对应，$\mathbb{Q}(\zeta_n)$的每个子域 $E$都对应于 $G$的一个子群 $H$，且 $\operatorname{Gal}(E/\mathbb{Q}) = G/H$。$p \nmid n$在 $E$中的分裂是对此商域的计算。

::: proposition prop:cyfd-subfield (在子域中的分裂) {lean="none: the residue degrees in the subfield fixed by a subgroup need the decomposition group in the cyclotomic field, which Mathlib does not have"}
设$E$是$\mathbb{Q}(\zeta_n)$中由$H$固定的子域，并设$p \nmid n$。则$p$在$E$中的剩余次数，是使$p^j \in H$成立的最小$j \geq 1$，这里$p$表示它在模$n$下的类。
:::

::: proof
$p$在$E$中的弗罗贝尼乌斯元，是$\sigma_p$在$E$上的限制（@sec:ramk-frobenius），它即$p$在$G/H$中的类。剩余次数是它的阶。
:::

@fig:cyfd-subfields给出了$n = 7$和$n = 15$的子域。对于$n = 7$，群是阶为$6$的循环群。次数为$3$的域由$\zeta_7 + \zeta_7^{-1} = 2\cos\frac{2\pi}{7}$生成，次数为$2$的域是$\mathbb{Q}(\sqrt{-7})$。对于$n = 15$，群是阶为$2$和$4$的两个循环群的乘积。有三个二次子域，三个次数为$4$的子域。域$\mathbb{Q}(\sqrt{-15})$属于$H = \{1, 2, 4, 8\}$。它由$\zeta_{15} + \zeta_{15}^2 + \zeta_{15}^4 + \zeta_{15}^8$生成，后者是$x^2 - x + 4$的一个根。

::: figure fig:cyfd-subfields {fig=t2-cyfd-subfields width=0.95}
$\mathbb{Q}(\zeta_7)$和$\mathbb{Q}(\zeta_{15})$的子域，度数标在侧边。一条线从一个域连到包含它的域。这里$\theta_n = \zeta_n + \zeta_n^{-1}$是一个实数。
:::

::: example ex:cyfd-subfield (子域中的素数$2$)
在$\mathbb{Q}(\zeta_{15})$中，素数$2$有$f = 4$和$g = 2$。$2$的类属于$H = \{1, 2, 4, 8\}$，所以$2$在$\mathbb{Q}(\sqrt{-15})$中完全分裂。它不在$\{1, 4, 11, 14\}$中，即不在$\mathbb{Q}(\sqrt5)$的子群中，也不在$\{1, 4, 7, 13\}$中，即不在$\mathbb{Q}(\sqrt{-3})$的子群中。在这两个域中，$2$是惰性的。这与@prop:ramk-quadratic一致，因为$-15 \equiv 1$和$5 \equiv -3 \equiv 5 \pmod 8$。
:::

## 二次子域与高斯周期

设$p$为奇数。群$(\mathbb{Z}/p\mathbb{Z})^\times$是循环群，所以$\mathbb{Q}(\zeta_p)$对每个次数$d \mid p - 1$恰有一个子域。二次子域是$\mathbb{Q}(\sqrt{p^*})$，其中$p^* = (-1)^{(p-1)/2}p$，这由高斯和的公式$\tau^2 = p^*$（A5，@prop:cycl-quadratic-subfield）可得。也可以不用高斯和看出这一点。只有$p$能在子域中发生分歧，所以其判别式是$p$或$-p$，且其中恰有一个模$4$同余于$1$。@exr:cyfd-quadratic-subfield要求给出细节。

对于$d \mid p - 1$，设$H$为阶为$f = (p-1)/d$的子群。高斯周期$\eta = \sum_{h \in H}\zeta_p^h$生成次数为$d$的子域，其共轭是$H$的陪集上的和（A5，@prop:cycl-periods-fixed）。Kummer用它们来定义他的理想素因子，原因如下。

::: proposition prop:cyfd-periods (模素数的周期) {lean="none: Mathlib does not have the congruence of Kummer for Gauss periods, and the proof is a long computation"}
设$\ell \neq p$为素数，$f$为它在模$p$下的阶，$\eta$为含$f$项的高斯周期。对于$\mathbb{Q}(\zeta_p)$中$\ell$上方每个素数$\mathfrak{P}$，存在整数$u$使$\eta \equiv u \pmod{\mathfrak{P}}$。
:::

::: proof
循环群的阶为$f$的子群$H$由$\ell$的类生成。所以$\sigma_\ell(\eta) = \eta$。由弗罗贝尼乌斯元的定义，$\eta = \sigma_\ell(\eta) \equiv \eta^\ell \pmod{\mathfrak{P}}$。所以$\eta$的类是剩余域中$x^\ell - x$的一个根，而这些根都是整数的类。
:::

::: example ex:cyfd-periods ($p = 7$和$p = 23$的素数$2$)
对于$p = 7$，素数$2$有$f = 3$，且$\eta = \zeta_7 + \zeta_7^2 + \zeta_7^4$是$x^2 + x + 2$的一个根。模$2$时，它是$x(x + 1)$。所以$\eta$在$2$上方两个素数之一模同余于$0$，在另一个模同余于$1$。此外$\eta\bar\eta = 2$。所以$(2) = (\eta)(\bar\eta)$，且$2$上方的两个素数都是主素因子。

对于$p = 23$，素数$2$有$f = 11$。含$11$项的周期$\eta$是$x^2 + x + 6$的一个根，因为$2\eta + 1 = \pm\sqrt{-23}$。模$2$时，这又是$x(x + 1)$。但此时$\eta\bar\eta = 6$，所以$\eta$不生成$2$上方的素因子。$2$上方的两个素因子是$(2, \eta)$和$(2, \eta + 1)$。在第5节中我们证明它们不是主素因子。
:::

::: check chk:cyfd-splitting
1. 求$p = 2, 3, 5, 7$在$\mathbb{Q}(\zeta_{20})$中的$e$、$f$和$g$。
2. 哪些素数$p \neq 7$在$\mathbb{Q}(\cos\frac{2\pi}{7})$中完全分裂？
3. 为什么$\mathbb{Z}[\zeta_5]$中没有范数为$7$的元素？
:::
