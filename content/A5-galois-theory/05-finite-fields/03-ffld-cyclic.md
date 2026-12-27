---
title: 乘法群
---

在@sec:ffld-order的每个例子中，都有一个元素的幂包含所有非零元素。A3证明了原因：域乘法群的有限子群是循环群（@prop:fab-field-cyclic）。本节把这一事实变成一种计算方法。

## 这个群是循环群

::: definition def:ffld-generator (生成器与离散对数)
设$\mathbb{F}_q$为有限域。**乘法群的生成元**是元素$g$，其幂次$g^0, g^1, \dots, g^{q-2}$恰好覆盖$\mathbb{F}_q^\times$中的所有元素。对于这样的$g$和$a \in \mathbb{F}_q^\times$，$a$关于$g$的**有限域中的离散对数**是唯一的$k$，满足$0 \leq k < q - 1$和$g^k = a$。我们记作$\operatorname{ind}_g(a)$，如同T1在模素数下的表示。
:::

::: lean def:ffld-generator
:::

::: proposition prop:ffld-generators (乘法群的生成元)
设$q$是素数幂。

1. 这个群$\mathbb{F}_q^\times$是阶为$q - 1$的循环群。
2. 若$g$是生成元，则$g^k$是生成元当且仅当$\gcd(k, q - 1) = 1$。因此有$\varphi(q - 1)$个生成元，其中$\varphi$是欧拉函数。
3. 一个元素$a \neq 0$是生成元，当且仅当$a^{(q-1)/\ell} \neq 1$对每一个整除$q - 1$的素数$\ell$成立。
:::

::: proof
1. $\mathbb{F}_q^\times$是它自身的有限子群，因此由@prop:fab-field-cyclic可知它是循环群。它有$q - 1$个元素。
2. 在阶为$m$的循环群中，以$g$为生成元，元素$g^k$的阶为$m/\gcd(k, m)$。因此，$g^k$的阶为$m$当且仅当$\gcd(k, m) = 1$，共有$\varphi(m)$个这样的$k$满足$0 \leq k < m$。
3. 设$m = q - 1$，再设$d$是$a$的阶，它整除$m$。若$d < m$，则$m/d > 1$有素因子$\ell$，且$d$整除$m/\ell$。于是$a^{m/\ell} = 1$。反之，若对某个$\ell$有$a^{m/\ell} = 1$，则$d \leq m/\ell < m$。
:::

::: lean prop:ffld-generators
:::

第3部分的检验只需用到整除$q - 1$的素数，每个素数计算一次幂即可。随机取一个元素，它是生成元的概率为$\varphi(q - 1)/(q - 1)$；本章中的每个域，这个概率都至少是$1/3$。因此逐一尝试元素，几次就能找到生成元。

::: algorithm alg:ffld-generator (乘法群的一个生成元)
1. 分解$m = q - 1$，列出它的不同素因子$\ell_1, \dots, \ell_r$
2. 对每一个非零元素$a$依次进行：
3. | 若对所有$i = 1, \dots, r$都有$a^{m/\ell_i} \neq 1$，则返回$a$
:::

```go file=examples/A5/gf/gf.go region=generator
for _, l := range PrimeFactors(m) {
    if q.Pow(a, m/l).Equal(one) {
        return false // the order of a divides m/l
    }
}
return true
```

对于$\mathbb{F}_{11}$，$m = 10 = 2 \cdot 5$。元素 2 具有$2^5 = 32 = -1$和$2^2 = 4$，两者均不等于 1，因此 2 是一个生成元。对于$\mathbb{F}_{16}$，$m = 15 = 3 \cdot 5$，下一个例子检验$\alpha$。

## 十六元域

::: example ex:ffld-f16 (十六元域的生成元的幂)
四次多项式$x^4 + x + 1$在$\mathbb{F}_2$上不可约：它没有根，也不是$(x^2 + x + 1)^2 = x^4 + x^2 + 1$，即唯一不可约二次多项式的平方。在$\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$中，$x$的类$\alpha$满足$\alpha^4 = \alpha + 1$。于是$\alpha^3 \neq 1$且$\alpha^5 = \alpha^2 + \alpha \neq 1$，因此由@prop:ffld-generators可知$\alpha$是生成元。它的幂为
$$ \begin{array}{c|l|c|l|c|l} k & \alpha^k & k & \alpha^k & k & \alpha^k \\ \hline 0 & 1 & 5 & \alpha^2 + \alpha & 10 & \alpha^2 + \alpha + 1 \\ 1 & \alpha & 6 & \alpha^3 + \alpha^2 & 11 & \alpha^3 + \alpha^2 + \alpha \\ 2 & \alpha^2 & 7 & \alpha^3 + \alpha + 1 & 12 & \alpha^3 + \alpha^2 + \alpha + 1 \\ 3 & \alpha^3 & 8 & \alpha^2 + 1 & 13 & \alpha^3 + \alpha^2 + 1 \\ 4 & \alpha + 1 & 9 & \alpha^3 + \alpha & 14 & \alpha^3 + 1 \end{array} $$
每一行都由前一行乘以$\alpha$，再把$\alpha^4$换成$\alpha + 1$得到。生成元是满足$\gcd(k, 15) = 1$的$\alpha^k$，即$k = 1, 2, 4, 7, 8, 11, 13, 14$，共有$\varphi(15) = 8$个。
:::

该表是离散对数表。要计算$\alpha^2 + 1$乘$\alpha^3 + \alpha$，读出它们的对数8和9，相加得$17 \equiv 2 \pmod{15}$，再查得结果$\alpha^2$。直接相乘可以验证：$(\alpha^2 + 1)(\alpha^3 + \alpha) = \alpha^5 + \alpha = \alpha^2$。@fig:ffld-cyclic把十五个幂画在圆周上。

::: figure fig:ffld-cyclic {fig=a5-ffld-cyclic width=0.75}
$\mathbb{F}_{16}^\times$的十五个元素$\alpha^k$排在圆周上，每个元素的系数表示为4位向量，常数项在前，从顶部起按顺时针编号。乘以$\alpha$使圆周转动一步。三角形连接$1$、$\alpha^5$和$\alpha^{10}$，它们是阶为3的子群，与0合起来就是子域$\mathbb{F}_4$。
:::

给定$a$求$\operatorname{ind}_g(a)$就是离散对数问题。对$\mathbb{F}_{16}$，查表就能立即求出。对于$p$约有600位的素数域，没有任何计算机能存下所需的表，而且目前没有已知的快速算法。特征较小的域$\mathbb{F}_{2^n}$弱得多，所以T1中的Diffie-Hellman密钥交换使用大素数域。

::: pitfall pit:ffld-generator-words (域的生成元不一定是乘法群的生成元。)
在$\mathbb{F}_2[x]/(x^4 + x^3 + x^2 + x + 1)$中，$x$所在的类$\beta$在$\mathbb{F}_2$上生成域$\mathbb{F}_{16}$，因为该多项式是4次不可约多项式。但是$\beta^5 = 1$，因为$x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$。所以$\beta$的阶为5，它不能生成$\mathbb{F}_{16}^\times$。编码类书籍把$\mathbb{F}_q^\times$的生成元称为本原元。这样的元素在第4章的意义下也是本原元，但反过来不成立，正如$\beta$所示。
:::

::: check chk:ffld-cyclic
1. $\mathbb{F}_{9}^\times$有多少个生成元？用@ex:ffld-f9列出它们。
2. 在@ex:ffld-f16的例$\mathbb{F}_{16}$中，求$\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + 1)$并计算$(\alpha^3 + 1)^{-1}$。
3. $\alpha^6$是$\mathbb{F}_{16}^\times$的生成元吗？它的阶是多少？
:::
