---
title: 理想的范数
---

范数$\operatorname{N}(\alpha)$衡量一个数的大小，且具有乘性。第一章已证明因数是不可约的。在本节中，我们为每个理想赋予一个大小，并使其具有相同的性质。

## 剩余类的个数

::: definition def:idfn-norm (理想范数)
理想$\mathfrak{a} \neq 0$在$\mathcal{O}_K$中的**范数**是$\mathcal{O}_K/\mathfrak{a}$中元素的个数$\operatorname{N}\mathfrak{a}$。
:::

::: lean def:idfn-norm
:::

由@cor:nfld-ideal-rank可知它有限。例如在@prop:idfn-primes中$\operatorname{N}\mathfrak{p} = p^f$，而$\operatorname{N}\mathfrak{a} = 1$只对$\mathfrak{a} = \mathcal{O}_K$成立。@fig:idfn-norm展示了一个范数为$6$的理想。

::: figure fig:idfn-norm {fig=t2-idfn-norm width=0.75}
理想$\mathfrak{a} = (1 + \sqrt{-5})$的$\mathbb{Z}[\sqrt{-5}]$及其六个陪集。点$a + b\sqrt{-5}$携带$a - b$对$6$的余数。相同数字属于一个陪集，数字$0$标记$\mathfrak{a}$。$\mathfrak{a}$的一个单元面积是环的一个单元面积的六倍。
:::

从理想的一组基可以把范数写成行列式。

::: proposition prop:idfn-norm-determinant (由基求范数)
设$\omega_1, \dots, \omega_n$为$K$的一个整数基，设$\alpha_1, \dots, \alpha_n$为理想$\mathfrak{a} \neq 0$作为阿贝尔群的一个基，且设$\alpha_i = \sum_j a_{ij}\omega_j$。则$\operatorname{N}\mathfrak{a} = \lvert \det(a_{ij}) \rvert$。

此外，存在一个整数基 $\eta_1, \dots, \eta_n$ 和正整数 $d_1 \mid d_2 \mid \dots \mid d_n$，使得 $d_1\eta_1, \dots, d_n\eta_n$ 是 $\mathfrak{a}$ 的一个基。则 $\mathcal{O}_K/\mathfrak{a} \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$ 作为群同构，且 $\operatorname{N}\mathfrak{a} = d_1 \cdots d_n$。
:::

::: proof
在基$\omega_j$的坐标下，理想$\mathfrak{a}$是子群$\mathbb{Z}^n$中由矩阵各行张成的子群。它具有有限指数，因此行列式不是$0$。由A3可知，@prop:fab-index-det，指数等于行列式的绝对值。第二部分由A4、@prop:snf-stacked和@cor:snf-quotient-of-stacked，以及$r = n$得出，因为$\mathfrak{a}$的秩为$n$（@cor:nfld-ideal-rank）。
:::

::: lean prop:idfn-norm-determinant
:::

::: proposition prop:idfn-norm-principal (主理想的范数)
对于每一个非零的$\alpha \in \mathcal{O}_K$，都有$\operatorname{N}(\alpha\mathcal{O}_K) = \lvert \operatorname{N}(\alpha) \rvert$。
:::

::: proof
这些数$\alpha\omega_1, \dots, \alpha\omega_n$是$\alpha\mathcal{O}_K$的一组基。它们的坐标构成映射$x \mapsto \alpha x$在基$\omega_1, \dots, \omega_n$下的矩阵，或是其转置。它的行列式由A5得$\operatorname{N}(\alpha)$，@def:fext-norm-trace。现在使用@prop:idfn-norm-determinant。
:::

::: lean prop:idfn-norm-principal
:::

因此，理想范数延拓了数的范数的绝对值，正如A5所述。特别地，对正整数$m$，有$\operatorname{N}(m\mathcal{O}_K) = m^n$。$\mathfrak{a}$的一个生成元是$\mathfrak{a}$中的一个元素，其范数为$\pm\operatorname{N}\mathfrak{a}$，反之亦然。如果$\alpha \in \mathfrak{a}$具有这样的范数，则$\alpha\mathcal{O}_K \subseteq \mathfrak{a}$在$\mathcal{O}_K$中的指数相同，因此它们相等。我们多次使用这一判别法。在$\mathbb{Z}[\sqrt{-26}]$中，由A7，@prop:dede-quadratic-primes，理想$\mathfrak{q}$的范数为$3$。而$a^2 + 26b^2 = 3$无解，因此$\mathfrak{q}$不是主理想。

## 范数是乘性的

::: theorem thm:idfn-norm-multiplicative (范数是乘性的)
对于$\mathcal{O}_K$中所有非零理想$\mathfrak{a}$和$\mathfrak{b}$，都有$\operatorname{N}(\mathfrak{a}\mathfrak{b}) = \operatorname{N}\mathfrak{a} \cdot \operatorname{N}\mathfrak{b}$。
:::

::: lean thm:idfn-norm-multiplicative
:::

A7，@lem:dede-norm，的证明是逐个处理素因子的。下面的证明通过一个映射来比较两个商。

::: proof
由A7，@prop:dede-two-generators，应用于$\mathfrak{a}$和$\mathfrak{a}\mathfrak{b} \subseteq \mathfrak{a}$中的一个非零元素，存在$\alpha \in \mathfrak{a}$使得
$$ \mathfrak{a} = \alpha\mathcal{O}_K + \mathfrak{a}\mathfrak{b} . $$ {#eq:idfn-one-generator}
考虑群同态$\mathcal{O}_K \to \mathfrak{a}/\mathfrak{a}\mathfrak{b}$，它将$x$映射到$\alpha x$的陪集。该同态是满射，依据@eq:idfn-one-generator。其核包含$\mathfrak{b}$，因为$\alpha\mathfrak{b} \subseteq \mathfrak{a}\mathfrak{b}$。反之，设$\alpha x \in \mathfrak{a}\mathfrak{b}$。将@eq:idfn-one-generator乘以$x$。则得$x\mathfrak{a} \subseteq \mathfrak{a}\mathfrak{b}$，乘以$\mathfrak{a}^{-1}$得到$x \in \mathfrak{b}$。因此核为$\mathfrak{b}$，且$\mathfrak{a}/\mathfrak{a}\mathfrak{b}$有$\operatorname{N}\mathfrak{b}$个元素。$\mathfrak{a}\mathfrak{b}$在$\mathcal{O}_K$中的指数等于$\mathfrak{a}$的指数乘以$\mathfrak{a}\mathfrak{b}$在$\mathfrak{a}$中的指数，即$\operatorname{N}\mathfrak{a} \cdot \operatorname{N}\mathfrak{b}$。
:::

所以$\operatorname{N}\mathfrak{a}$是$\operatorname{N}\mathfrak{p}^{v_{\mathfrak{p}}(\mathfrak{a})}$的乘积。同样的公式也定义了分数理想的范数，它是一个正有理数。该范数在分数理想上也是乘性的，且对所有非零的$\alpha \in K$，有$\operatorname{N}(\alpha\mathcal{O}_K) = \lvert \operatorname{N}(\alpha) \rvert$；这一点把$\alpha$写成两个整数的商就可以看出。

范数限制了$p$上的素理想。它们的范数是大于$1$的$p$的幂，把这些范数按它们在$p\mathcal{O}_K$中的指数相乘，得到$\operatorname{N}(p\mathcal{O}_K) = p^n$。因此，$K$中至多有$n$个素理想位于$p$之上。

::: pitfall pit:idfn-norm-generators
$(\alpha, \beta)$的范数整除$\operatorname{N}(\alpha)$和$\operatorname{N}(\beta)$，但不必是它们的最大公因数。在$\mathbb{Z}[i]$中，数$1 + 2i$和$1 - 2i$的范数都是$5$，它们生成的理想包含$5$以及它们的和$2$，所以它就是$(1)$。此外，范数相同的理想也可能不同，例如$\mathfrak{p}_3$和$\mathfrak{p}_3'$。
:::

## 每种范数下只有有限多个理想

::: proposition prop:idfn-finite (范数有界的理想只有有限多个)
对每一个$X > 0$，$\mathcal{O}_K$中满足$\operatorname{N}\mathfrak{a} \leq X$的理想$\mathfrak{a}$只有有限多个。
:::

::: lean prop:idfn-finite
:::

证明是@exr:idfn-finite。其原因是$\mathfrak{a}$包含数$\operatorname{N}\mathfrak{a}$（@exr:idfn-norm-inside）。对于数，同样的结论不成立：$\mathbb{Z}[\sqrt 2]$有无穷多个单位，它们的范数都是$\pm 1$。

::: example ex:idfn-cubic-norms (三次域中的小范数理想)
设$\theta = \sqrt[3]{2}$，且$K = \mathbb{Q}(\theta)$。则由@ex:nrmd-cube-root-10可得$\mathcal{O}_K = \mathbb{Z}[\theta]$。范数为素数$p$的理想是满射环同态$\mathbb{Z}[\theta] \to \mathbb{F}_p$的核，该同态把$\theta$映射到$x^3 - 2$在$\mathbb{F}_p$中的一个根。每个根对应一个理想。模$2$时唯一的根是$0$，模$3$时唯一的根是$2$，模$5$时唯一的根是$3$。模$7$的立方剩余是$0, 1, 6$，因此没有范数为$7$的理想。对于不超过$10$的其他范数，程序各恰好找到一个理想，所以范数不超过$10$的理想共有$9$个。@fig:idfn-counting继续统计至范数$100$。
:::

::: figure fig:idfn-counting {fig=t2-idfn-counting width=0.8}
$X \leq 100$时，$\mathbb{Z}[\sqrt[3]{2}]$中范数不超过$X$的理想个数。在$X = 10$时有$9$个，在$X = 50$时有$43$个，在$X = 100$时有$82$个。
:::

阶梯图始终接近一条过原点的直线。第10章证明这对每个数域都成立，并算出其斜率。

::: check chk:idfn-norm
1. 求$\mathbb{Z}[\sqrt{-5}]$中$\operatorname{N}\mathfrak{p}_2$、$\operatorname{N}\mathfrak{p}_3$和$\operatorname{N}(\mathfrak{p}_2^3\mathfrak{p}_3)$的值。
2. 求理想 $(2)$ 和 $(1 + \sqrt{-5})$ 在 $\mathbb{Z}[\sqrt{-5}]$ 中的整数 $d_1 \mid d_2$ 和 @prop:idfn-norm-determinant。
3. $\mathbb{Z}[i]$中的理想$(5, 1 + 2i)$能否具有范数$25$？
:::
