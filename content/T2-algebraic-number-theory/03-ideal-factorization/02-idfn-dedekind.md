---
title: 整数环是一个戴德金环。
---

A7为一大类环完成了主要工作。本节把它应用于数域，并考察出现的素数。$K$是次数为$n$的数域。

## 数域中的素理想

环$\mathcal{O}_K$是$\mathbb{Z}$在$K$中的整闭包，$\mathbb{Z}$是戴德金环。所以由 A7 和@prop:dede-closure，$\mathcal{O}_K$是戴德金环。由 A7 和@thm:dede-factorization，$\mathcal{O}_K$的每个非零理想都是非零素理想的乘积，而且分解在顺序之外唯一。这就是戴德金定理，A4 已对所有代数整数环表述过它。

::: definition def:idfn-prime (数域中的素理想)
数域$K$的**素理想**是一个非零素理想，属于$\mathcal{O}_K$。
:::

::: lean def:idfn-prime
:::

所以$\mathbb{Q}$的素理想$\mathfrak{p}$是理想$p\mathbb{Z}$。“素数”始终是$\mathbb{Z}$的一个正素理想。

::: proposition prop:idfn-primes (素理想与素数)
设$\mathfrak{p}$是$K$的一个素理想。

1. $\mathfrak{p}$中恰好包含一个素数$p$，且$\mathfrak{p} \cap \mathbb{Z} = p\mathbb{Z}$。
2. $\mathfrak{p}$是极大的，且$\mathcal{O}_K/\mathfrak{p}$是含$p^f$个元素的有限域，其中$1 \leq f \leq n$。
3. 对每个素数$p$，$K$中包含$p$的素理想就是理想$p\mathcal{O}_K$的素因子。至少有一个，而且只有有限多个。
:::

::: lean prop:idfn-primes
:::

证明见@exr:idfn-primes。我们说第 3 部分中的素理想位于$p$之上。在$\mathbb{Z}[\sqrt{-5}]$中，理想$\mathfrak{p}_2$是$2$上唯一的素理想，而$\mathfrak{p}_3$和$\mathfrak{p}_3'$是$3$上的两个素理想。第 4 章找出任意数域中位于$p$之上的素理想。

## 包含就是整除。

由 A7 的同一定理，$\mathcal{O}_K$的每个非零分式理想$\mathfrak{a}$都有唯一的分解
$$ \mathfrak{a} = \prod_{\mathfrak{p}} \mathfrak{p}^{v_{\mathfrak{p}}(\mathfrak{a})} $$ {#eq:idfn-factorization}
指数在$\mathbb{Z}$中，除有限多个外其余都是$0$。对$\alpha \in K$和$\alpha \neq 0$，我们用$v_{\mathfrak{p}}(\alpha)$表示指数$v_{\mathfrak{p}}(\alpha\mathcal{O}_K)$。在$\mathbb{Z}[\sqrt{-26}]$中，例如@eq:idfn-27给出$v_{\mathfrak{q}}(3) = 1$、$v_{\mathfrak{q}}(\beta) = 3$和$v_{\mathfrak{q}}(\beta') = 0$。所以$v_{\mathfrak{q}}(\beta/3) = 2$和$v_{\mathfrak{q}'}(\beta/3) = -1$，而$\beta/3$不是整数。

::: proposition prop:idfn-divides (包含就是整除。) {lean="none: this library has it only for integral ideals, not for fractional ideals"}
对$\mathcal{O}_K$的非零分式理想$\mathfrak{a}$和$\mathfrak{b}$，下列条件等价：

1. $\mathfrak{a} \subseteq \mathfrak{b}$;
2. $\mathfrak{a} = \mathfrak{b}\mathfrak{c}$对$\mathcal{O}_K$的理想$\mathfrak{c}$成立；
3. $v_{\mathfrak{p}}(\mathfrak{a}) \geq v_{\mathfrak{p}}(\mathfrak{b})$对$K$的所有素理想$\mathfrak{p}$成立。

特别地，$\alpha \in \mathfrak{b}$当且仅当$v_{\mathfrak{p}}(\alpha) \geq v_{\mathfrak{p}}(\mathfrak{b})$对所有$\mathfrak{p}$成立，对每个非零的$\alpha \in K$都如此。
:::

::: proof
设$\mathfrak{c} = \mathfrak{a}\mathfrak{b}^{-1}$。若$\mathfrak{a} \subseteq \mathfrak{b}$，则$\mathfrak{c} \subseteq \mathfrak{b}\mathfrak{b}^{-1} = \mathcal{O}_K$，所以$\mathfrak{c}$是$\mathcal{O}_K$的理想，且$\mathfrak{a} = \mathfrak{b}\mathfrak{c}$。反之$\mathfrak{b}\mathfrak{c} \subseteq \mathfrak{b}$。因此 1 与 2 等价。由 A7 的第一部分@thm:dede-factorization，理想$\mathfrak{c}$在$\mathcal{O}_K$中的指数至少为$0$，而具有这样指数的乘积是$\mathcal{O}_K$的理想。这就给出 2 与 3 的等价。最后一条是$\mathfrak{a} = \alpha\mathcal{O}_K$的情形。
:::

我们说$\mathfrak{b}$整除$\mathfrak{a}$当$\mathfrak{a} \subseteq \mathfrak{b}$。较大的理想是除式。规则 A7 的@eq:dede-exponents现在的读法是$\mathbb{Z}$：相乘时指数相加，和$\mathfrak{a} + \mathfrak{b}$是最大公因式，交$\mathfrak{a} \cap \mathfrak{b}$是最小公倍式。两个理想$\mathfrak{a} + \mathfrak{b} = \mathcal{O}_K$互素，当且仅当没有素理想同时整除二者。

::: example ex:idfn-divisors-six (6的全部因数)
在$\mathbb{Z}[\sqrt{-5}]$中，由@ex:idfn-six得$(6) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'$。所以恰好有$3 \cdot 2 \cdot 2 = 12$个理想包含$6$，指数的每一种选择对应一个理想。@fig:idfn-lattice展示了它们。其中六个有生成元，即$1, 2, 3, 6, \alpha, \alpha'$。数$6$只有这些因子，至多差一个符号。
:::

::: figure fig:idfn-lattice {fig=t2-idfn-lattice width=0.8}
$\mathbb{Z}[\sqrt{-5}]$中整除$(6)$的$12$个理想。当一个理想是另一个理想乘以素理想时，就用线把两者连起来，较大的理想在上方。标记出的理想是主理想。
:::

理想的独特分解弥补了@sec:idfn-opening中的一步。

::: proposition prop:idfn-product-power (乘积是幂)
设$\mathfrak{a}$和$\mathfrak{b}$是$\mathcal{O}_K$中的互素非零理想，且$\mathfrak{a}\mathfrak{b} = \mathfrak{c}^m$对理想$\mathfrak{c}$和$m \geq 1$成立。则$\mathfrak{a}$和$\mathfrak{b}$是$m$次的理想幂。
:::

::: proof
对每个素理想$\mathfrak{p}$，$v_{\mathfrak{p}}(\mathfrak{a})$和$v_{\mathfrak{p}}(\mathfrak{b})$中必有一个是$0$，且它们的和是$m\,v_{\mathfrak{p}}(\mathfrak{c})$。所以对每个$\mathfrak{p}$，两个指数都能被$m$整除。
:::

::: lean prop:idfn-product-power
:::

对整数而言，这个命题有两个障碍。互素的乘积$\beta\gamma = \delta^m$由命题得$(\beta) = \mathfrak{a}^m$。但$\mathfrak{a}$可能没有生成元；而且若$\mathfrak{a} = (\varepsilon)$，则$\beta$只在相差一个单位的范围内等于$\varepsilon^m$。@sec:idfn-classes的类群衡量第一个障碍，第 7 章研究第二个。

::: check chk:idfn-dedekind
1. 哪些理想包含$\mathbb{Z}[\sqrt{-5}]$？哪些包含$2$？哪些包含$1 + \sqrt{-5}$？
2. 把$\mathfrak{p}_2^2 + \mathfrak{p}_2\mathfrak{p}_3$和$\mathfrak{p}_2^2 \cap \mathfrak{p}_2\mathfrak{p}_3$写成素理想的乘积。其中一个是主理想吗？
3. 在$\mathbb{Z}$中，方程$ab = c^2$中当$a$与$b$互素时，并未说明$a$是平方数。这是什么障碍？
:::
