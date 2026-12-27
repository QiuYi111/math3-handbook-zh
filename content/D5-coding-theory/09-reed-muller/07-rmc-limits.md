---
title: Reed-Muller码能实现什么
---

## 距离很小

$\operatorname{RM}(r, m)$的相对距离是$2^{-r}$。如果它始终大于一个正数，则$r$是有界的。那么维度是$m$的多项式，且速率趋于0。因此，没有具有$m \to \infty$的雷德-穆勒码是渐近好的（@def:cbd-asymptotically-good）。速率是$1/2$的码是$\operatorname{RM}(r, 2r + 1)$。它们的长度是$n = 2^{2r+1}$，距离是$2^{r+1} = \sqrt{2n}$。

最小距离大约是最差的情况。在存在随机错误的信道中，即使码的最小距离较小，该码仍可能表现良好。

## 随机擦除

取@def:chan-bsc中的二元擦除信道，每个字母被擦除的概率为$p$。该码是线性的，因此接收端对被擦除的字母求解线性方程（@exr:chan-bec-linear）。唯一失败的情况是这些方程有多个解。由@exr:chan-shannon-bec可知，存在所有低于$1 - p$速率的码，其失败概率趋于0。里德-穆勒码也具有这一性质。

::: proposition prop:rmc-capacity (Reed-Muller码在删除信道中的应用) {lean="none: the theorem of Kudekar and others uses sharp thresholds of monotone sets, which Mathlib does not have"}
设 $0 \le p < 1$。对每个 $m \ge 1$，选取一个顺序 $r_m$，满足 $0 \le r_m \le m$，使得码的速率 $\operatorname{RM}(r_m, m)$趋于一个数 $R < 1 - p$。将长度为 $\operatorname{RM}(r_m, m)$ 的字通过擦除概率为 $p$ 的二元擦除信道发送。则当 $m \to \infty$ 趋于无穷时，接收到的字母无法确定该字的概率趋于 0。
:::

兰兰和五位其他作者证明了这一点@kudekar2017，定理27。因此，这些码达到了信道的容量。我们不给出证明。该证明利用了每一种可逆仿射映射$x \mapsto Mx + b$都能保持码的性质，使得任意两个位置看起来都与其他任意两个位置相同（@exr:rmc-cyclic）。由于具有如此高的对称性，在$p$的短时间内，某个特定字母丢失的概率从接近0跃升至接近1，而这个区间位于$1 - R$。

所有$2^m$的单项式的项是方阵的行，而$\operatorname{RM}(r, m)$使用次数不超过$r$的行。E. Arıkan的极化码使用该矩阵的其他行，这些行根据信道进行选择。它们实现了每一个二元对称信道的容量，编码和解码对长度为$n$的情况需要$O(n \log n)$步[@arikan2009]。它们不在本卷中。

## 超过一半的距离

在哈达玛码中，一半的距离等于四分之一的长度。如果错误的字母比例较大，可能会有多个近似词，但数量不会太多：根据@eq:rmc-parseval，最多有$1/\varepsilon^2$个数$\widehat{F}(a)$的大小达到$\varepsilon 2^m$或以上。戈德里奇与莱文提出的一种算法可以找出所有这些$a$，并仅读取$y$的一小部分。D16（伪随机性）会使用这样的列表。第13章研究了里德-所罗门码的列表解码。

D25（概率性可验证证明）将证明写成一个码的字，使得验证者通过读取少数符号就能以较高概率发现错误。它使用了哈达玛码和雷德-穆勒码来实现这一点。局部读取，如@prop:rmc-local所示，是其原因。

## 我们未涉及的内容

我们仅对一阶进行了权重计数。使用递推公式$(u, u + v)$的解码器缺失，且在二元对称信道上超过一半距离的错误也未被考虑。

## 逻辑函数 {#sec:rmc-link-f2 link=F2}

F2 用逻辑联结词表示布尔函数。@prop:rmc-polynomials说，常数 1、模 2 加法与合取就足以表示所有布尔函数。系数$a_S$给出了标准形，而@alg:rmc-encode从真值表中求出它。

::: check chk:rmc-limits
1. 求$\operatorname{RM}(4, 9)$的速率及其相对距离。
2. 擦除概率是 $p = 0.4$。对于哪些速率极限 $R$，@prop:rmc-capacity指出失败概率趋于 0？
3. 最多有多少个$a$包含$|\widehat{F}(a)| \ge 2^m/4$，如果$F$的取值仅有 1 和$-1$？
:::
