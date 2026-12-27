---
title: 使理想为主理想
---

类群是有限的，所以所有非主理想只涉及有限多个理想。在本节中，我们用两种方法去掉它们。第一种方法允许分母中出现有限多个素数。第二种方法扩大数域。

## 分母中的素数是有限的。

::: definition def:fcls-s-integers (S-整数)
设$S$是$K$中的有限非零素数集合。若对每一个非零素数$\mathfrak{p} \notin S$，都有$\alpha = 0$或$v_{\mathfrak{p}}(\alpha) \geq 0$，则元素$\alpha \in K$称为**S-整数**。$K$的所有S-整数构成的集合记作$\mathcal{O}_{K,S}$。
:::

::: lean def:fcls-s-integers
:::

集合$\mathcal{O}_{K,S}$是一个环，因为$v_{\mathfrak{p}}(\alpha\beta) = v_{\mathfrak{p}}(\alpha) + v_{\mathfrak{p}}(\beta)$和$v_{\mathfrak{p}}(\alpha + \beta) \geq \min(v_{\mathfrak{p}}(\alpha), v_{\mathfrak{p}}(\beta))$。它包含$\mathcal{O}_K$。集合$S$可能是空的，此时$\mathcal{O}_{K,S} = \mathcal{O}_K$（@prop:idfn-divides）。对于$K = \mathbb{Q}$和$S = \{(2), (5)\}$，S-整数就是分数$a/10^m$，即有限小数。下面的命题说明这个例子是典型的。

::: proposition prop:fcls-s-integers (S-整数环) {lean="none: the description of the S-integers as a localization and of their class group needs a long argument that Mathlib does not have"}
设$S$是$K$中有限个非零素数的集合。

1. 有一个$f \in \mathcal{O}_K$包含在$S$的素数中，且不包含在其他任何素数中，以及$\mathcal{O}_{K,S} = \mathcal{O}_K[1/f]$。
2. 环$\mathcal{O}_{K,S}$是 Dedekind 整环。它的非零素理想是理想$\mathfrak{p}\mathcal{O}_{K,S}$，其中$\mathfrak{p} \notin S$。对于$\mathfrak{p} \in S$，有$\mathfrak{p}\mathcal{O}_{K,S} = \mathcal{O}_{K,S}$。
3. 如果$S$中素理想的类生成$\operatorname{Cl}(K)$，则$\mathcal{O}_{K,S}$是主理想整环。
:::

::: proof
1. 设$h = h_K$。对于$\mathfrak{p} \in S$，理想$\mathfrak{p}^h$是主理想，记为$\mathfrak{p}^h = (\pi_{\mathfrak{p}})$。令$f$为这些数$\pi_{\mathfrak{p}}$的乘积，当$S$为空时取$f = 1$。则对$\mathfrak{p} \in S$有$v_{\mathfrak{p}}(f) = h$，对$\mathfrak{q} \notin S$有$v_{\mathfrak{q}}(f) = 0$。所以形如$a/f^m$且$a \in \mathcal{O}_K$的元素是 S-整数。反之，设$\alpha \neq 0$是 S-整数。选取$m \geq 0$，使对有限多个$\mathfrak{p} \in S$有$mh + v_{\mathfrak{p}}(\alpha) \geq 0$。则$f^m\alpha$的所有赋值都非负，所以它在$\mathcal{O}_K$中，且$\alpha \in \mathcal{O}_K[1/f]$。

2. 所以$\mathcal{O}_{K,S}$是$\mathcal{O}_K$在元素$f$处的局部化（@def:lclz-away）。它是诺特环（@prop:lclz-noetherian）。它在$K$中是整闭的，因为$\mathcal{O}_K$是整闭的，而局部化保持整闭性（@prop:intx-normal-local）。由@thm:lclz-prime-correspondence，它的素理想是$\mathcal{O}_K$的、不含$f$的素理想在其中的扩张，而且包含关系保持不变。所以它的非零素理想是$\mathfrak{p}\mathcal{O}_{K,S}$，其中$\mathfrak{p} \notin S$，并且每个都是极大的。维数至多为$1$的诺特整闭整环是 Dedekind 整环。若$\mathfrak{p} \in S$，则$\mathfrak{p}$包含$\mathcal{O}_{K,S}$的单位$f$，因此生成整个环。

3. 设$J$是$\mathcal{O}_{K,S}$的非零理想。则$J = \mathfrak{a}\mathcal{O}_{K,S}$，其中理想$\mathfrak{a} = J \cap \mathcal{O}_K$（@lem:lclz-ideals）。由假设，$[\mathfrak{a}]$是类$[\mathfrak{p}]$的幂的乘积，其中$\mathfrak{p} \in S$。所以$\mathfrak{a} = \alpha\prod_{\mathfrak{p} \in S}\mathfrak{p}^{k_{\mathfrak{p}}}$，其中$\alpha \in K^\times$，$k_{\mathfrak{p}}$为整数。我们把两边都扩张到$\mathcal{O}_{K,S}$。由第2部分，每个因子$\mathfrak{p}$都变成整个环，所以$J = \alpha\mathcal{O}_{K,S}$。
:::

由@prop:fcls-generators，范数不超过$M_K$的素理想集合总是足够用于第3部分。通常更小的集合就够了，因为只需要生成元。

::: example ex:fcls-half (环 $\mathbb{Z}[\sqrt{-5}, \frac12]$)
$\mathbb{Q}(\sqrt{-5})$的类群由$\mathfrak{p}_2$的类生成。所以对$S = \{\mathfrak{p}_2\}$，环$\mathcal{O}_{K,S} = \mathbb{Z}[\sqrt{-5}, \frac12]$是主理想整环。这里$\mathfrak{p}_2^2 = (2)$，因此可以取$f = 2$。$6$的两个分解合并成一个。在这个环中$2$是单位，而且
$$ 3 = \tfrac12(1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
所以$3$是一个单位乘以两个素元，而$1 + \sqrt{-5}$生成$\mathfrak{p}_3$的扩张。
:::

代价是单位群更大了：$2$现在是单位。第七章说明，$\mathcal{O}_{K,S}$的单位构成有限生成群。这使得环$\mathcal{O}_{K,S}$在下降论证中很有用，正如本章最后一节向T4的读者所解释的那样。

## 一个更大的域

第二种方法保持分母，并扩大数域。通过@thm:idfn-ideal-numbers，某个理想在适当的扩张中变为主理想，这取决于该理想。现在我们有了有限性，一个扩张即可适用于所有情况。

::: corollary cor:fcls-all-principal ($K$的所有理想都变为主理想) {lean="none: the proof uses the theorem that the ideals become principal in a larger field, which Mathlib does not have"}
设$K$是数域。存在$K$的一个扩张$L$，满足$[L : K] \leq h_K$，使得对$\mathcal{O}_K$的每个理想$\mathfrak{a}$，$\mathfrak{a}\mathcal{O}_L$都是主理想。
:::

证明见@exr:fcls-all-principal。它对$\operatorname{Cl}(K)$的每个循环因子添加一个根，并利用一个事实：理想$\mathfrak{a}\mathcal{O}_L$本身（而不只是它的某个幂）有生成元。推论只涉及来自$K$的理想。它并没有断言$h_L = 1$，因为$\mathcal{O}_L$可能有新的理想。

::: example ex:fcls-hilbert ($\mathbb{Q}(\sqrt{-5})$的两个扩张)
设$K = \mathbb{Q}(\sqrt{-5})$。$\mathcal{O}_K$的每个理想都是$(\alpha)$或$\alpha\mathfrak{p}_2$，其中$\alpha \in K$，所以我们需要一个扩张，使$\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$在其中变为主理想。域$K(\sqrt 2)$就是其中之一（@ex:idfn-sqrt-2）。域$L = K(i)$是另一个。确实，$(1 + i)^2 = 2i$，而$i$是$\mathcal{O}_L$的单位，所以
$$ (\mathfrak{p}_2\mathcal{O}_L)^2 = 2\mathcal{O}_L = ((1 + i)\mathcal{O}_L)^2 . $$
$\mathcal{O}_L$的理想有唯一分解，因此$\mathfrak{p}_2\mathcal{O}_L = (1 + i)\mathcal{O}_L$。由$\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$可得生成元
$$ \frac{1 + \sqrt{-5}}{1 + i} = \frac{1 + \sqrt5}{2} + \frac{\sqrt5 - 1}{2}\,i $$
为$\mathfrak{p}_3\mathcal{O}_L$的生成元。它是$L$的整数，如右边所示（@ex:nrmd-i-sqrt5）。
:::

这两个域有一个重要不同：$K$的任何素理想在$K(i)$中都不分歧（@exr:ramk-unramified）。但$2$在$K(\sqrt2)$的三个二次子域$\mathbb{Q}(\sqrt2)$、$\mathbb{Q}(\sqrt{-5})$和$\mathbb{Q}(\sqrt{-10})$中都分歧。所以$2$上的分歧指数在$K(\sqrt2)$中是$4$，在$K$中只有$2$，并且$\mathfrak{p}_2$在$K(\sqrt 2)$中分歧。第六卷T6证明：每个数域$K$都有一个最大的非分歧扩张$H$，其Galois群是阿贝尔群；这里“非分歧”还意味着$K$的实嵌入仍为实数。它的次数恰好是$h_K$，其Galois群同构于$\operatorname{Cl}(K)$，并且$K$的每个理想在其中都变为主理想。它称为$K$的*希尔伯特类域*。我们不加证明地陈述这一点，也不使用它。对$\mathbb{Q}(\sqrt{-5})$，它就是例子中的域$K(i)$，因为这个扩张非分歧、次数为$2 = h_K$，且$K$没有实嵌入。

::: check chk:fcls-s-integers
1. 对$K = \mathbb{Q}$和$S = \{(2), (3)\}$，描述$\mathcal{O}_{K,S}$及其单位。
2. 对$K = \mathbb{Q}(\sqrt{-14})$，找出一个只含一个元素的集合$S$，使$\mathcal{O}_{K,S}$是主理想整环。$S = \{\mathfrak{p}_2\}$也可以吗？
3. 在$\mathbb{Z}[\sqrt{-5}, \frac13]$中，每一个理想都是主理想吗？
:::
