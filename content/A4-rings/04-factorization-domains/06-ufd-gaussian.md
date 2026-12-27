---
title: 高斯整数
---

高斯整环$\mathbb{Z}[i]$是欧几里得环（@prop:ufd-gaussian-euclidean），因此它是主理想整环（@thm:ufd-euclidean-pid）和唯一分解整环（@thm:ufd-pid-ufd）。它的不可约元素是素元，也就是T1中的高斯素元。本节将找出所有这样的素元。答案取决于$\mathbb{Z}$中素数对4取模的结果，并给出费马关于两个平方和的定理。

## 一个高斯素数之下的素数

设$\pi$是一个高斯素数。集合$(\pi) \cap \mathbb{Z}$是$\mathbb{Z}$的素理想：它是$\mathbb{Z}$到$\mathbb{Z}[i]$的嵌入下素理想$(\pi)$的原像（@prop:rquo-image-preimage）。它包含$N(\pi) = \pi \bar\pi \neq 0$，所以它等于$p\mathbb{Z}$，其中$p$是素数。于是$\pi \mid p$，所以$N(\pi) \mid N(p) = p^2$，且$N(\pi)$等于$p$或$p^2$。因此，每个高斯素数恰好整除$\mathbb{Z}$中一个素数$p$；要找高斯素数，只需在$\mathbb{Z}[i]$中把每个$p$分解。

::: proposition prop:ufd-gaussian-mod-p (模 \(p\) 的高斯整数)
设$p$是$\mathbb{Z}$中的素数，
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
:::

::: proof
这是把$3$换成$p$后对@ex:rquo-two-steps的论证。设$J = (p, x^2 + 1)$属于$\mathbb{Z}[x]$。由$\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$（@ex:rquo-integer-adjoin）以及第三同构定理，得到$\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(p)$。把系数模$p$约化，同样得到$\mathbb{Z}[x]/J \cong \mathbb{F}_p[x]/(x^2 + 1)$。
:::

::: lean prop:ufd-gaussian-mod-p
:::

所以，$p$是高斯素数，当且仅当$\mathbb{F}_p[x]/(x^2 + 1)$是整环（@prop:ufd-prime-ideal）。域上的二次多项式不可约，当且仅当它没有根。如果$x^2 + 1$在$\mathbb{F}_p$中没有根，那么该商是域（@prop:rquo-irreducible-maximal）。如果它有根$c$，那么该商中有等式$(x - c)(x + c) = 0$，且两个因子都非零。所以，$p$在$\mathbb{Z}[i]$中仍是素数，当且仅当$-1$不是模$p$的平方。

::: lemma lem:ufd-minus-one-square (当负一是一个平方数时)
设 $p$ 为奇素数。则 $-1$ 是模 $p$ 的平方当且仅当 $p \equiv 1 \pmod 4$。
:::

::: proof
若$a^2 \equiv -1$，则$a^4 \equiv 1$和$a^2 \not\equiv 1$，所以$a$在阶为$p - 1$的群$\mathbb{F}_p^\times$中具有4阶。由拉格朗日定理得$4 \mid p - 1$。

反之，设 $p = 4m + 1$。将每个 $k$ 在 $1, \dots, 2m$ 中与 $p - k \equiv -k$ 配对。威尔逊定理（@exr:pc-wilson）给出
$$ -1 \equiv (p - 1)! = \prod_{k=1}^{2m} k (p - k) \equiv \prod_{k=1}^{2m} (-k^2) = (-1)^{2m} \bigl( (2m)! \bigr)^2 . $$
所以$a = (2m)!$有$a^2 \equiv -1 \pmod p$。
:::

::: lean lem:ufd-minus-one-square
:::

对于$p = 13$，有$m = 3$和$6! = 720 \equiv 5 \pmod{13}$，并且确实有$5^2 = 25 \equiv -1$。

## 定理

::: theorem thm:ufd-gaussian-primes (高斯素数)
设$p$是$\mathbb{Z}$的一个素数。

1. 如果 $p = 2$，则 $2 = -i(1 + i)^2$，且 $1 + i$是高斯素数。
2. 如果 $p \equiv 3 \pmod 4$，则 $p$是高斯素数。
3. 若$p \equiv 1 \pmod 4$，则对某个范数为$N(\pi) = p$的高斯素数$\pi$，有分解$p = \pi \bar\pi$；并且$\pi$和$\bar\pi$不互为相伴元。

每一个高斯素数都恰好是这个列表中某个素数的相伴元。
:::

::: proof
范数为素数的元素不可约：如果$\pi = \alpha \beta$，则$N(\alpha) N(\beta)$是素数，所以$N(\alpha) = 1$或$N(\beta) = 1$，其中一个因子是单位（@prop:idom-units-norm）。这就证明了第1部分，因为$N(1 + i) = 2$和$(1 + i)^2 = 2i$。

第2部分由@lem:ufd-minus-one-square以及它前面的说明推出。

对于第3部分，由引理选取$c$满足$p \mid c^2 + 1 = (c + i)(c - i)$。素数$p$不整除两个因子中的任何一个，因为$(c \pm i)/p$的虚部为$\pm 1/p$。所以$p$不是素数，而且在主理想整环$\mathbb{Z}[i]$中也不是不可约元。把$p = \alpha \beta$写成非单位元的乘积。则$N(\alpha) N(\beta) = p^2$，两个范数都大于1，所以$N(\alpha) = p$。令$\pi = \alpha$。则$\pi$不可约，$\pi \bar\pi = N(\pi) = p$，因此$\beta = \bar\pi$。若$\bar\pi = u \pi$可写成$\pi = a + bi$，逐一检查四个单位可知，只有$a = 0$、$b = 0$或$a = \pm b$可能成立。于是$p = a^2 + b^2$是平方数或偶数，这是不可能的。

最后，设$\pi$是任一高斯素数，$p$是它下方的素数。则$\pi$整除列表中$p$的分解，所以它与其中一个因子互为相伴元，因为这些因子都是素数。列表中具有相同的$p$和$N(\pi) = p$的两个素数只有$\pi$和$\bar\pi$，它们不互为相伴元。
:::

::: lean thm:ufd-gaussian-primes
:::

用代数数论的语言说，$2$在$\mathbb{Z}[i]$中*分歧*，满足$p \equiv 3 \pmod 4$的素数*惰性*，满足$p \equiv 1 \pmod 4$的素数*分裂*。@fig:ufd-split-inert展示了$p < 50$时这三种情形，@fig:ufd-gaussian-primes展示了范数不超过400的所有高斯素数。

::: figure fig:ufd-split-inert {fig=a4-ufd-split-inert width=0.95}
素数$p < 50$排成三行。顶行：$p = 2$，它分歧为$-i(1 + i)^2$。中行：素数$p \equiv 1 \pmod 4$，每个都位于它的两个因子$a + bi$和$a - bi$之上，其中$a > b > 0$。底行：素数$p \equiv 3 \pmod 4$，它们仍是素数。
:::

::: figure fig:ufd-gaussian-primes {fig=a4-ufd-gaussian-primes width=0.8}
范数不超过400的316个高斯素数，以点画在点$(a, b)$处，其中算法为$a + bi$。坐标轴上的点是$\mathbb{Z}$中素数$3, 7, 11, 19$的相伴元。该图在四分之一旋转（乘以$i$）和关于实轴的反射（共轭）下对称。圆的半径为$20$。
:::

## 两平方和

::: theorem thm:ufd-two-squares (费马两平方和定理)
奇素数$p$能表示成两个平方数之和$a^2 + b^2$，当且仅当$p \equiv 1 \pmod 4$。此时数对$\{a^2, b^2\}$唯一。
:::

::: proof
一个平方数模4为$0$或$1$，所以$a^2 + b^2 \not\equiv 3 \pmod 4$。如果$p \equiv 1 \pmod 4$，则按@thm:ufd-gaussian-primes写成$p = \pi \bar\pi$，且$\pi = a + bi$。于是$p = N(\pi) = a^2 + b^2$。

如果还有$p = c^2 + d^2$，则$p = (c + di)(c - di)$是另一个分解，分解为范数为$p$的素元。由唯一分解性，$c + di$与$\pi$或$\bar\pi$互为相伴元。$\pm a \pm bi$和$\pm b \pm ai$的八个相伴元都给出$\{c^2, d^2\} = \{a^2, b^2\}$。
:::

::: lean thm:ufd-two-squares
:::

这个证明给出了一个算法。求$c$满足$c^2 \equiv -1 \pmod p$。则$\gcd(p, c + i)$是$p$的因子，范数为$p$，因为$p$的因子$\pi$整除$c + i$或$c - i$，而在第二种情形下$\bar\pi$整除$c + i$。对于$p = 13$和$c = 5$，欧几里得算法给出$13 = 3(5 + i) + (-2 - 3i)$和$5 + i = (-1 + i)(-2 - 3i)$，所以相差一个单位时$\gcd(13, 5 + i) = 2 + 3i$，于是$13 = 2^2 + 3^2$。@fig:ufd-two-squares展示了100以下每个素数的结果。

```go file=examples/A4/gaussint/primes.go region=split
x := SqrtMinusOne(p)                     // p divides x^2 + 1 = (x + i)(x - i)
pi := GCD(Int{p, 0}, Int{x, 1}).Normal() // a proper factor of p, of norm p
```

在代码中，`x`充当$c$，而`SqrtMinusOne`通过$g^{(p-1)/4}$求出它，其中$g$是一个模$p$不是平方数的数。

::: figure fig:ufd-two-squares {fig=a4-ufd-two-squares width=0.95}
满足$p = 2$或$p \equiv 1 \pmod 4$的素数$p < 100$。每个都画成直角三角形斜边上的正方形，面积为$p$；三角形的两条直角边为$a$和$b$，其中$p = a^2 + b^2$，就像毕达哥拉斯定理那样。
:::

## 分解高斯整数

要分解$z \neq 0$，需将其范数在$\mathbb{Z}$中进行分解。每个高斯素数$\pi \mid z$整除$N(z)$，因此它对应于一个素数$p \mid N(z)$。对于每一个这样的$p$，该定理列出了位于$p$之上的高斯素数，我们将$z$依次除以这些高斯素数，直至无法再除。剩下的部分是一个单位。

::: algorithm alg:ufd-gaussian-factor (在Z[i]中的因式分解)
1. 在$\mathbb{Z}$中因式分解$N(z)$
2. 对于每个整除$N(z)$的素数$p$
3. | 列出$p$上方的@thm:ufd-gaussian-primes高斯素数
4. | 对列表中的每个$\pi$，当$\pi \mid z$时用$\pi$除$z$，并记录指数
5. 返回单位$z$，以及记录的各素数及其指数
:::

```go file=examples/A4/gaussint/primes.go region=above
switch {
case p == 2:
    return []Int{{1, 1}} // 2 = -i (1 + i)^2: 2 ramifies
case p%4 == 3:
    return []Int{{p, 0}} // p stays prime, and N(p) = p^2
}
pi := SplitPrime(p) // p = 1 mod 4 splits: p = pi times its conjugate
return []Int{pi, pi.Conj().Normal()}
```

例如，$N(11 + 3i) = 130 = 2 \cdot 5 \cdot 13$，和
$$ 11 + 3i = -i \, (1 + i)(2 + i)(3 + 2i) . $$
$5$上方的因子是$2 + i$，不是$2 - i$；$13$上方的因子是$3 + 2i$，不是$2 + 3i$：试除能判断是哪一个。这个软件包的测试检查：对每个$z = a + bi$满足$|a|, |b| \leq 60$的$z$，各因子的乘积都能还原出原数；并且在小范数情形下，每个因子按定义都是素数。

::: check chk:ufd-gaussian
1. 在$\mathbb{Z}[i]$中分解$5$、$7$和$13$。
2. $4 + i$是高斯素数吗？$6$是高斯素数吗？
3. 在$\mathbb{Z}[i]$中分解$3 + 4i$。
4. 将$29$表示为两个平方数的和，并找出它上面的两个高斯素数。
:::
