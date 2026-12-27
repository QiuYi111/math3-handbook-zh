---
title: 库默尔准则与不规则素数
---

第6节的定理需要正则素数，而正则素数的定义则需要大域的类群。对于$p = 37$，该域的次数为$36$。库默尔发现了一个仅使用有理数的判别方法。本节中我们陈述该方法并加以应用。我们还描述了关于第二种情况的已知结果。

## 伯努利数

伯努利数$B_0, B_1, B_2, \dots$是具有$\frac{z}{e^z - 1} = \sum_{k \geq 0} B_k\frac{z^k}{k!}$的有理数。根据N5，@prop:laur-bernoulli它们由$B_0 = 1$给出，并
$$ \sum_{j=0}^{k} \binom{k+1}{j}B_j = 0 \quad \text{for } k \geq 1 . $$ {#eq:cyfd-bernoulli}
所以 $B_1 = -\frac12$，且对所有奇数 $k \geq 3$有 $B_k = 0$。接下来的数值是
$$ B_2 = \tfrac16, \quad B_4 = -\tfrac1{30}, \quad B_6 = \tfrac1{42}, \quad B_8 = -\tfrac1{30}, \quad B_{10} = \tfrac5{66}, \quad B_{12} = -\tfrac{691}{2730} . $$

::: theorem thm:cyfd-criterion (库默尔准则) {lean="none: the criterion of Kummer through Bernoulli numbers needs the analytic class number formula for cyclotomic fields, which Mathlib does not have"}
设$p$为奇素数。则$p$是正规的，当且仅当$p$不整除任何数$B_2, B_4, \dots, B_{p-3}$的分子。
:::

我们陈述**库默尔准则**，不给出证明。其证明使用了$\mathbb{Q}(\zeta_p)$的类数公式，该公式来自分析。瓦辛顿的书中给出该公式@washington1997，第10章证明了它所依据的类数公式。对于$p = 3$，列表为空；对于$p = 5$，列表只有$B_2 = \frac16$。因此该准则与@prop:cyfd-euclidean一致。素数$691$整除$B_{12}$的分子，所以$691$是不规则素数。

## 用该准则进行计算

分子增长很快。$B_{32}$的分子是$-7709321041217 = -37 \cdot 683 \cdot 305065927$。所以$37$是不规则素数。对于更大的$p$，我们不需要精确的数值。在@eq:cyfd-bernoulli中，$B_k$的系数是$k + 1$，而对于满足$k \leq p - 3$的情形，它不能被$p$整除。所以由归纳法，$p$不整除任何满足$k \leq p - 3$的$B_k$的分母，而且它们都可以在$\mathbb{F}_p$中计算。

::: algorithm alg:cyfd-irregular (不规则素数)
输入：奇素数$p$。输出：满足$p$整除$B_k$的分子时的偶数$k \leq p - 3$。素数$p$是正则的，当且仅当该列表为空。

```go file=examples/T2/cyclotomic/cyclotomic.go region=irregular
// BernoulliMod returns the classes of the Bernoulli numbers B_0, ..., B_{p-3}
// modulo the odd prime p. None of them has p in its denominator.
func BernoulliMod(p int64) []int64 {
    inv := make([]int64, p) // inv[a]*a = 1 in F_p
    inv[1] = 1
    for a := int64(2); a < p; a++ {
        inv[a] = (p - p/a) * inv[p%a] % p
    }
    b := make([]int64, p-2)
    b[0] = 1
    for k := int64(1); k <= p-3; k++ {
        sum, c := int64(0), int64(1) // c is the binomial (k+1 over j)
        for j := int64(0); j < k; j++ {
            sum = (sum + c*b[j]) % p
            c = c * (k + 1 - j) % p * inv[j+1] % p
        }
        b[k] = (p - sum) * inv[k+1] % p
    }
    return b
}

// Irregular returns the even k with 2 <= k <= p-3 for which p divides the
// numerator of B_k. By Kummer's criterion p is regular if there is none.
func Irregular(p int64) []int64 {
    var ks []int64
    for k, b := range BernoulliMod(p) {
        if k > 0 && k%2 == 0 && b == 0 {
            ks = append(ks, int64(k))
        }
    }
    return ks
}
```
:::

::: lean alg:cyfd-irregular
:::

时间与$p^2$成正比。对于高达数千的所有$p$，这已足够好。

::: example ex:cyfd-irregular (小于200的不规则素数)
小于$200$的不规则素数为
$$ 37, \quad 59, \quad 67, \quad 101, \quad 103, \quad 131, \quad 149, \quad 157 . $$
前七个的指数$k$为$32$、$44$、$58$、$68$、$24$、$22$和$130$。素数$157$整除两个分子，即$B_{62}$和$B_{110}$的分子。所以小于$200$的$45$个奇素数中，有$37$个是正则的（@fig:cyfd-irregular）。
:::

::: figure fig:cyfd-irregular {fig=t2-cyfd-irregular width=0.95}
小于$200$的奇素数。八个深色方块是不规则素数，它们分别整除伯努利数$k$的分子$B_k$。
:::

从$5$到$1000$的$166$个素数中，有$64$个是不规则素数，约占$39$%。具有随机余数的模型与此相符。素数$p$有$\frac{p-3}{2}$次机会整除某个分子，每次的概率为$\frac1p$。所以对于大的$p$，没有成功整除的概率约为$e^{-1/2} = 0.607$。这只是一个猜测，不是证明。甚至不知道是否存在无穷多个正则素数。对于不规则素数，则有一个定理。

::: theorem thm:cyfd-infinite (延森 1915) {lean="none: the proof uses the criterion of Kummer through Bernoulli numbers, which Mathlib does not have"}
存在无穷多个不规则素数。
:::

Jensen发表了第一个证明@jensen1915。在@exr:cyfd-infinitely-many中，你按Carlitz的方法@carlitz1954证明该定理，用到库默尔准则以及其中陈述的两个关于伯努利数的已知定理。

## 第二种情况

库默尔证明了第一种情形之外的更多内容。

::: theorem thm:cyfd-regular-flt (库默尔（Kummer）1850) {lean="none: Mathlib does not have the theorem of Kummer on the Fermat equation for regular primes"}
如果$p$是正则素数，则不存在整数$x, y, z$满足$x^p + y^p = z^p$和$xyz \neq 0$。
:::

我们在这里不证明这个定理@kummer1850；@edwards1977。但我们可以说明证明大致是什么样子，因为@thm:cyfd-three就是它的一个例子。设$p \mid z$。现在所有因子$x + \zeta^i y$都能被$\lambda$整除，且其中恰好有一个能被$\lambda^2$整除。除以$\lambda$后，这些理想互素；而$p$的正则性给出了一些数，它们的$p$次幂就是这些因子（相差单位）。三个因子之间的一个线性关系给出一个新的方程
$$ x_1^p + \varepsilon y_1^p = \varepsilon_1\lambda^{mp}z_1^p $$
带有单位$\varepsilon$和$\varepsilon_1$，以及较小的指数$\lambda$。对于下降情形，需要$\varepsilon$是$p$次幂。该方程表明$\varepsilon$在模$p$下同余于一个整数。对于$p = 3$，此处我们使用了$\varepsilon = \pm1$（@lem:cyfd-unit-three）。对于一般情形，库默尔证明了以下命题。它也被称为库默尔引理，其深度远超@lem:cyfd-kummer-units。

::: theorem thm:cyfd-second-lemma (是$p$次幂的单位) {lean="none: the second lemma of Kummer on units needs p-adic methods for class numbers that Mathlib does not have"}
设$p$是正则素数，设$u$是$\mathbb{Z}[\zeta]$中的单位，且模$p$同余于一个整数。则$u$是一个单位的$p$次幂。
:::

这一点不予证明 [@washington1997]。一种证明方法是研究$\mathbb{Q}(\zeta)$通过添加$u$的$p$次根得到的扩张。若$u$不是$p$次幂，则这是次数为$p$的无分歧扩张，类域论由此找到阶为$p$的类。对于非正则素数，第二种情形需要其他方法。

::: check chk:cyfd-criterion
1. 用@eq:cyfd-bernoulli模$7$计算$B_2$和$B_4$在$\mathbb{F}_7$中的类。$7$是正则的吗？
2. $B_{16}$的分子是$-3617$，且$3617$是素数。$3617$这个素数说明了什么？
3. 由上列数值说明$11$和$13$是正则的。每个需要哪些$B_k$？
:::
