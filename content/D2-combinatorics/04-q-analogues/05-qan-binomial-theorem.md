---
title: q-二项式定理
---

二项式定理展开$(1 + x)^n$，这是$n$个相同因式的乘积。其$q$-类比改变了这些因式：第$i$个因式是$1 + q^i x$。本节用两种方法展开这个新乘积，并使因式的个数趋向无穷。

## 柯西乘积

展开$(1 + x)(1 + qx)$和$(1 + x)(1 + qx)(1 + q^2 x)$：
$$ 1 + (1 + q) x + q x^2 , \qquad 1 + (1 + q + q^2) x + (q + q^2 + q^3) x^2 + q^3 x^3 . $$
系数$q + q^2 + q^3$是$q \binom{3}{2}_q$，且$q^3 = q^3 \binom{3}{3}_q$。这个规律对所有$n$都成立。

::: theorem thm:qan-q-binomial-theorem (q-二项式定理)
对于每一个$n \ge 0$，
$$ \prod_{i=0}^{n-1} (1 + q^i x) = \sum_{k=0}^{n} q^{\binom{k}{2}} \binom{n}{k}_q x^k . $$ {#eq:qan-q-binomial}
:::

::: lean thm:qan-q-binomial-theorem
:::

这个恒等式就是 **q-二项式定理**。当$q = 1$时，它就是二项式定理$(1 + x)^n = \sum_k \binom{n}{k} x^k$（@prop:bin-expansion）。我们给出两个证明：一个用归纳法，借助$q$-帕斯卡法则；另一个用划分的计数。

::: proof
第一个证明对$n$用归纳法。当$n = 0$时，两边都是1。设$n \ge 1$，并记$P_n(x)$为@eq:qan-q-binomial的左边。于是$P_n(x) = P_{n-1}(x) \, (1 + q^{n-1} x)$，所以$P_n(x)$中$x^k$的系数，等于$P_{n-1}(x)$中$x^k$的系数加上$q^{n-1}$乘以$x^{k-1}$的系数。由归纳假设，这等于
$$ q^{\binom{k}{2}} \binom{n-1}{k}_q + q^{n-1} q^{\binom{k-1}{2}} \binom{n-1}{k-1}_q = q^{\binom{k}{2}} \Bigl( \binom{n-1}{k}_q + q^{n-k} \binom{n-1}{k-1}_q \Bigr) , $$
因为$\binom{k}{2} - \binom{k-1}{2} = k - 1$。括号内部分根据第二条$q$-帕斯卡法则@eq:qan-pascal-2，等于$\binom{n}{k}_q$。
:::

::: proof
第二个证明用计数。要展开这个乘积，每个因式$1 + q^i x$都从项1或项$q^i x$中选一个。设$S \subseteq \{0, 1, \dots, n - 1\}$是使选择结果为$q^i x$的那些$i$组成的集合。这种选择给出项$q^{\sum S} x^{|S|}$，其中$\sum S$是$S$中所有元素的和。所以$x^k$的系数是
$$ \sum_{S} q^{\sum S} , $$
对从$0$到$n - 1$的$k$个不同数所组成的集合$S = \{s_1 < s_2 < \dots < s_k\}$求和。令$\mu_i = s_i - (i - 1)$。由$s_{i+1} \ge s_i + 1$可知，这些数满足$0 \le \mu_1 \le \mu_2 \le \dots \le \mu_k \le n - k$。倒过来读，它们构成一个能放进方框$k \times (n - k)$的划分；根据$s_i = \mu_i + i - 1$，每个这样的划分恰好来自一个$S$。$s_i$的和是$|\mu| + (0 + 1 + \dots + (k - 1)) = |\mu| + \binom{k}{2}$。所以$x^k$的系数为$q^{\binom{k}{2}}$乘以方框内各划分的$q^{|\mu|}$之和，由@thm:qan-partitions-in-box可知这个和是$\binom{n}{k}_q$。
:::

第二个证明讲的是分成互异部分的划分。含$k$个不同数的集合$S$对应一个分成$k$个不同部分的划分，其中一个部分可以是0。减去阶梯$0, 1, \dots, k - 1$后，剩下一个至多$k$个部分的划分。在证明“分成不同部分的划分数等于乘积@eq:gf-distinct-product”时，你已经见过这个阶梯。

乘积@eq:qan-q-binomial还有第二种有限形式，它是关于各因式倒数的。

::: proposition prop:qan-negative-q-binomial (倒数的乘积) {lean="none: infinite power series identity in two variables, long"}
对每个$n \ge 1$，作为关于$x$的形式幂级数（系数是$q$的多项式），
$$ \prod_{i=0}^{n-1} \frac{1}{1 - q^i x} = \sum_{k \ge 0} \binom{n + k - 1}{k}_q x^k . $$ {#eq:qan-inverse-product}
:::

::: proof
把每个因式展开为$\sum_{m \ge 0} q^{im} x^m$。乘积中的一项，对从$0$到$n - 1$的每个$i$，选择一数$m_i \ge 0$，得到$q^{\sum_i i m_i} x^{\sum_i m_i}$。把这种选择看作含有$m_i$个$i$的多重集，即表示为序列$0 \le s_1 \le \dots \le s_k \le n - 1$，其中$k = \sum_i m_i$，且$\sum_j s_j = \sum_i i m_i$。倒过来读，它是一个能放进方框$k \times (n - 1)$的划分。所以由@thm:qan-partitions-in-box，$x^k$的系数是$\binom{k + n - 1}{k}_q$。
:::

当$q = 1$时，它就是D1第7章中用于计数多重集的级数$(1 - x)^{-n} = \sum_k \binom{n + k - 1}{k} x^k$。

## 欧拉无穷乘积

让$n$在@eq:qan-q-binomial和@eq:qan-inverse-product中增大。我们考虑关于$x$的形式幂级数，其系数是关于$q$的形式幂级数；极限按系数逐项取，如D1第7章那样。记
$$ (q)_k = (1 - q)(1 - q^2) \cdots (1 - q^k) , $$
其中$(q)_0 = 1$，作为@eq:qan-box-limit的分母。

::: theorem thm:qan-euler-infinite (欧拉的两个乘积) {lean="none: infinite products in two variables, long"}
作为关于$x$和$q$的形式幂级数，
$$ \prod_{i \ge 0} (1 + q^i x) = \sum_{k \ge 0} \frac{q^{\binom{k}{2}}}{(q)_k} \, x^k , $$ {#eq:qan-euler-distinct}
$$ \prod_{i \ge 0} \frac{1}{1 - q^i x} = \sum_{k \ge 0} \frac{1}{(q)_k} \, x^k . $$ {#eq:qan-euler-all}
:::

::: proof
固定$k$和$m$。在因式$1 + q^i x$（$i < n$）的乘积中，$x^k q^m$的系数等于小于$n$的$k$个数所成集合$S$中，和为$m$的集合个数。和为$m$的集合，每个元素都不超过$m$，所以当$n > m$时，这个计数不再变化。因此，@eq:qan-euler-distinct中的无穷乘积有定义，其中$x^k$的系数是@eq:qan-q-binomial的系数$q^{\binom{k}{2}} \binom{n}{k}_q$的极限。把$a = k$和$b = n - k$代入@eq:qan-box-limit，这个极限是$q^{\binom{k}{2}}/(q)_k$。

对于@eq:qan-euler-all，$x^k q^m$在有限乘积中的系数，等于小于$n$的$k$个数所成的多重集中，和为$m$的多重集个数，且当$n > m$时它不再变化。@eq:qan-inverse-product中$x^k$的系数是$\binom{n + k - 1}{k}_q$，把$a = k$和$b = n - 1$代入@eq:qan-box-limit，就得到极限$1/(q)_k$。
:::

两个证明都把右边看作划分。在@eq:qan-euler-all中，$x^k q^m$的系数，等于把$m$分成至多$k$个部分的划分数，其中各部分是一个含$k$个数的多重集中的非零元素。在@eq:qan-euler-distinct中，它是$k$个不同数$\ge 0$所成（和为$m$）的集合个数。

欧拉的乘积包含D1第7章的生成函数作为特例。在@eq:qan-euler-distinct中令$x = q$。左边变为$\prod_{i \ge 1} (1 + q^i)$，即分成不同部分的划分的生成函数@eq:gf-distinct-product；又因$\binom{k}{2} + k = \binom{k+1}{2}$，所以
$$ \prod_{i \ge 1} (1 + q^i) = \sum_{k \ge 0} \frac{q^{\binom{k+1}{2}}}{(1 - q)(1 - q^2) \cdots (1 - q^k)} . $$ {#eq:qan-distinct-by-parts}
$k$的项，计数的是恰好分成$k$个不同部分的划分：去掉含$\binom{k+1}{2}$个格子的阶梯$k, k - 1, \dots, 1$，剩下一个至多$k$个部分的划分。同样，在@eq:qan-euler-all中令$x = q$，得到
$$ \prod_{i \ge 1} \frac{1}{1 - q^i} = \sum_{k \ge 0} \frac{q^k}{(1 - q)(1 - q^2) \cdots (1 - q^k)} , $$ {#eq:qan-all-by-parts}
欧拉乘积@eq:gf-euler-product按部分个数排列。这两个代换是允许的，因为项$x^k$变成$q^k$，且对$q$的每个幂次，只有有限多项有贡献。第5章接着讲这类恒等式，以及欧拉的五边形数定理。

::: check chk:qan-binomial-theorem
1. 展开$(1 + x)(1 + qx)(1 + q^2 x)(1 + q^3 x)$，并将系数与@eq:qan-q-binomial比较。
2. 哪些集合$S$给出了问题1中乘积的$q^4 x^2$项？
3. 求@eq:qan-euler-all两边$x^2 q^3$的系数。
:::
