---
title: 真但不能在皮亚诺算术中证明
---

$\mathsf{PA}$的每条公理在$\mathfrak{N}$中都为真，所以$\mathsf{PA}$的每个定理在$\mathfrak{N}$中都为真。反过来则不成立。本节陈述关于$\mathsf{PA}$及其模型的三个定理，从不同角度说明这一点。它们的证明超出本书范围。第一个定理涉及长时间增长后才降到$0$的数序列。

## Goodstein序列

设$b \geq 2$。每个$n \geq 1$都可写成和$d_k b^{e_k} + \dots + d_1 b^{e_1}$，其中$e_k > \dots > e_1$，数字满足$1 \leq d_i < b$。如果每个指数$e_i$以及它的指数也都用同样方式写出，就得到$n$的一种记法，其中不出现大于$b$的数。

::: definition def:pa-goodstein (Goodstein序列)
$n$的*遗传$b$进制记法*把$n$写成项$d \cdot b^{e}$的和，其中$1 \leq d < b$，并依次把每个指数$e$也用遗传$b$进制记法写出。设$\beta_b(n)$是把这个记法中的每个$b$换成$b + 1$后得到的数。从$m$出发的**Goodstein序列**定义为$g_0 = m$，且当$g_k > 0$时$g_{k + 1} = \beta_{k + 2}(g_k) - 1$。它到达$0$时停止。
:::

::: example ex:pa-hereditary (遗传记法)
在$2$进制、$266 = 2^8 + 2^3 + 2$进制和$8 = 2^3$进制以及$3 = 2 + 1$进制中。所以
$$ 266 = 2^{2^{2 + 1}} + 2^{2 + 1} + 2 , \qquad \beta_2(266) = 3^{3^{3 + 1}} + 3^{3 + 1} + 3 = 3^{81} + 84 . $$
从$266$出发的Goodstein序列的下一项是$3^{81} + 83$，它有$39$位数字。在$3$进制下，它是$3^{3^{3 + 1}} + 3^{3 + 1} + 2$。
:::

::: example ex:pa-goodstein-3 (短的Goodstein序列)
从$3 = 2 + 1$出发：进位后得到$3 + 1$，所以$g_1 = 3$，在$3$进制下是$3$。进位后得到$4$，所以$g_2 = 3$，在$4$进制下是一位数。之后底数不再重要，序列接着是$g_3 = 2$、$g_4 = 1$、$g_5 = 0$。从$2$出发的序列是$2, 2, 1, 0$，从$1$出发的是$1, 0$。

从$4 = 2^2$出发，序列从$4, 26, 41, 60, 83, 109, 139, 173, 211$开始。例如，$26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$变成$2 \cdot 4^2 + 2 \cdot 4 + 2 = 42$，然后$42 - 1 = 41$。
:::

@fig:pa-goodstein在对数刻度上展示了从$3$到$6$的序列的前几项。

::: figure fig:pa-goodstein {fig=f2-pa-goodstein width=0.95}
从$3$、$4$、$5$和$6$出发的Goodstein序列的前$12$项，数值用对数刻度表示。从$3$出发的序列在第$5$步到达$0$。其余的序列在第$11$步时仍在增长；从$6$出发的序列已超过两百万。
:::

::: algorithm alg:pa-goodstein (Goodstein序列的一步)
输入：数$n \geq 0$和$b \geq 2$。输出：$\beta_b(n)$。

1. 置$s = 0$，$e = 0$
2. 当$n > 0$时：令$d$为$n$除以$b$的余数，并把$n$换成商；如果$d > 0$，就把$d \cdot (b + 1)^{\beta_b(e)}$加到$s$上，其中$\beta_b(e)$用本算法计算；把$e$增加$1$
3. 返回 $s$
:::

例子/F2/arith中定义的函数`Bump`能对任意大小的整数执行这个算法：

```go file=examples/F2/arith/goodstein.go region=bump
B, B1 := big.NewInt(b), big.NewInt(b+1)
m := new(big.Int).Set(n)
d := new(big.Int)
sum := new(big.Int)
for e := int64(0); m.Sign() > 0; e++ {
    m.QuoRem(m, B, d) // d is the digit of b^e
    if d.Sign() > 0 {
        exp := Bump(big.NewInt(e), b)
        term := new(big.Int).Exp(B1, exp, nil)
        sum.Add(sum, term.Mul(term, d))
    }
}
return sum
```

这些测试检验从$1$、$2$和$3$出发的数列是否分别在经过$1$、$3$和$5$步后达到$0$，并比较$4$的首项与@ex:pa-goodstein-3。

::: theorem thm:pa-goodstein (古德斯坦定理（表述形式）)
1. 每个古德斯坦序列都会达到$0$[@goodstein1944]。
2. $\mathcal{L}_A$中表达第1部分的句子不是$\mathsf{PA}$的定理[@kirby1982]。
:::

R. 古德斯坦用序数证明了第1部分。将遗传表示法中的底数$b$替换为序数$\omega$。这个“递增”不会改变序数，而减去$1$会使它变小。序数是良序的，所以序数序列不可能永远下降，数值最终达到$0$。从$4$开始的序列确实会达到$0$，但需要超过$2^{400\,000\,000}$步。

第2部分需要一句表达第1部分内容的句子。把$m$和$k$映到$g_k$的函数由一个程序计算，第11章表明，每个这样的函数都由$\mathcal{L}_A$的一个公式定义。用这个公式，第1部分就变成句子$\forall m \, \exists k \, \gamma(m, k)$。L. Kirby 和 J. Paris 证明了$\mathsf{PA}$不能证明它。

## 巴黎-哈林顿定理

有限 Ramsey 定理指出：对任意的 $n$、$k$ 和 $m$，存在 $N$，使得对于将 $\{1, \dots, N\}$ 的 $n$ 元子集用 $k$ 种颜色染色的每一种方式，都存在一个 $H$，其包含 $m$ 个元素，且其中所有 $n$ 元子集都同色。$\mathsf{PA}$ 证明了该定理。J. Paris 和 L. Harrington 添加了一个条件：集合 $H$ 至少有 $\min H$ 个元素。加强后的命题仍然成立，这由无限 Ramsey 定理和紧致性可得。但 $\mathsf{PA}$ 无法证明它 [@paris1977]。

## Tennenbaum 定理

$\mathsf{PA}$的一个可数模型可以取$\mathbb{N}$作为它的论域。这时，$+^{\mathfrak{M}}$和$\cdot^{\mathfrak{M}}$都是$\mathbb{N}$上的函数，我们可以问是否有程序能计算它们。对$\mathfrak{N}$，确实有这样的程序。S. Tennenbaum 证明：对非标准模型来说，没有任何程序能计算它们。

::: theorem thm:pa-tennenbaum (Tennenbaum 定理（表述形式）)
设$\mathfrak{M}$是$\mathsf{PA}$的一个非标准模型，论域为$\mathbb{N}$。那么$+^{\mathfrak{M}}$和$\cdot^{\mathfrak{M}}$都不是可计算的[@kaye1991]。
:::

因此，我们可以证明非标准模型存在，但无法将其写成一个程序。该证明利用溢出原理，将一个程序无法判定的集合编码为一个非标准元素。F5 定义了可计算函数。

这些结果使$\mathsf{PA}$处于中间位置。它证明了实践中遇到的算术法则，并决定了每一个有界命题。但它不能决定每一个命题。Goodstein定理和Paris-Harrington定理是真实的，却无法在$\mathsf{PA}$中被证明。第11章表明，这并非这些特定公理的缺陷。任何程序所能列出的真公理集合，都会留下某些真命题未被证明。

::: check chk:pa-independent
1. 把$35$写成遗传$2$进制表示，并计算$\beta_2(35)$。
2. 计算从$2$出发的古德斯坦序列，并验证它的各项与@ex:pa-goodstein-3一致。
3. 古德斯坦定理在$\mathfrak{N}$中为真，而$\mathsf{PA}$不能证明它。那么完备性定理对$\mathsf{PA}$的模型说了什么？
:::
