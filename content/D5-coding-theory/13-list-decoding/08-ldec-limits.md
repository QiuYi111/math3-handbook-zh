---
title: 逼近容量
---

由@thm:ldec-capacity可知，在大字母表上存在码，能纠正接近$1 - R$比例的差错。Guruswami-Sudan 算法可达到$1 - \sqrt{R}$。在$R = 1/4$时，这两个数分别为$0.75$和$0.5$。本节不加证明地陈述关于这一差距的已知结论。

## 两个更好的码族

::: proposition prop:ldec-parvaresh-vardy (Parvaresh 和 Vardy 的结果) {lean="none: the codes of Parvaresh and Vardy are not in Mathlib; the book gives no proof"}
对每个整数$m \ge 1$，存在一族速率为$R$的码，定义在$0 < R < 1/m$、逐渐增大的字母表上，可以在多项式时间内对比例低于缺失界限的任意错误进行列表解码
$$ 1 - (mR)^{m/(m+1)} . $$ {#eq:ldec-parvaresh-vardy}
:::

一个码字在每个点给出$m$个相互依赖的多项式的值。对于$m = 2$，该比例仅在$R < 1/16$时大于$1 - \sqrt{R}$。因此这些码@parvaresh2005在低速率时有用。

Guruswami 和 Rudra 修改了里德-所罗门码。设$\gamma$是$\mathbb{F}_q$的一个本原元，且$m$整除$n = q - 1$。参数为$m$的*折叠*码具有相同的消息$f$，其中$\deg f < k$。它的字母是下列列
$$ \bigl( f(\gamma^{jm}), f(\gamma^{jm+1}), \dots, f(\gamma^{jm+m-1}) \bigr) , \qquad 0 \le j < n/m , $$ {#eq:ldec-folded}
在字母表$\mathbb{F}_q^m$中（@fig:ldec-folded）。

::: figure fig:ldec-folded {fig=d5-ldec-folded width=0.8}
在$\mathbb{F}_{17}$上，用$m = 4$和$n = 16$进行折叠。四个连续的值变成一个字母。一列中的四个错误现在变成一个错误字母。
:::

速率不变。解码器可以利用一列中各个值之间的关系：它们是$f(x), f(\gamma x), f(\gamma^2 x), \dots$在同一点的值。

::: proposition prop:ldec-folded (Guruswami 和 Rudra 的结果) {lean="none: the theorem of Guruswami and Rudra on folded codes is not in Mathlib; the book gives no proof"}
设$0 < R < 1$和$\varepsilon > 0$。存在一族折叠里德-所罗门码，其速率至少为$R$，可从比例为$1 - R - \varepsilon$的错误中列表解码。解码时间、列表大小和字母表的大小都是码长的多项式。
:::

当$\varepsilon$变小时，这些多项式的次数会增大[@guruswamirudra2008]。P19 卷（《现代编码理论》）讨论了这些码。

## 里德-所罗门码本身

里德-所罗门码能否优于$1 - \sqrt{R}$？这取决于点$\alpha_i$。取$\mathbb{F}_{2^h}$的全部$n = 2^h$个点，取维数$k = n^{1 - \varepsilon}$使速率$R$趋于 0。那么对无穷多个$n$和某些$y$，与$y$至少在$n R^{1/2 + \varepsilon}$个位置一致的码字列表长度超过$n$的任何多项式[@kumarronzewi2026]。约翰逊半径对应$n R^{1/2}$个位置。若点随机取自大小与$n$成线性的域，则该码以高概率达到容量[@alrabiah2025]。这一结果只界定了列表大小，没有给出算法。2026 年的一篇预印本给出了一个多项式时间算法；对任意常数速率和任意点集，在素域上该算法都能接近容量[@brakensiek2026]。

## 列表的其他用途

- *软信息。* 接收方常常知道每个字母有多可靠。Koetter 和 Vardy 对同一个位置给出若干个点$(\alpha_i, \beta)$，其重数随$\beta$的概率增大而增大[@koettervardy2003]。定理@thm:ldec-multiplicity的证明不变：曲线$y = f(x)$上的重数之和必须超过$D$。
- *列表恢复。* 每个位置都有一个可能字母的短列表，例如来自内解码器的列表（第 7.6 节）。总共有$N$个点$(\alpha_i, \beta)$，在方程计数中将$n$换成$N$。于是，若$r$足够大，@alg:ldec-gs就能找出所有经过$t > \sqrt{N(k - 1)}$个点的$f$。D16（伪随机性）用它来构造提取器。
- *哈达玛码。* 码$\operatorname{RM}(1, m)$的相对距离为$1/2$，且$J_2(1/2) = 1/2$。Goldreich 和 Levin 的算法列出所有错误比例在$1/2 - \varepsilon$以内的码字（第 9.7 节）[@goldreichlevin1989]。

## 我们未涉及的内容

我们省略了快速插值、两个变量的通用因式分解、代数几何码的列表解码，以及列表大小的下界。

对于二进制码，仍有一个问题未解决。由@thm:ldec-capacity可知，存在速率接近$1 - h(\rho)$、列表很短的码。目前还不知道任何具有高效列表解码器且能达到这一容量的显式码族[@kumarronzewi2026]。

::: check chk:ldec-limits
1. 对于$R = 1/64$，比较各方法的可纠错比例：唯一解码、Guruswami-Sudan 算法，以及取$m = 2$时的@eq:ldec-parvaresh-vardy。
2. 在@fig:ldec-folded中，折叠码的哪些错误字母来自位置 0、1、2、3 上的错误？来自位置 0、4、8、12 上的错误的又是哪些？
3. 32 个位置各有两种可能字母，因此$N = 64$。设$k = 4$，并设$r$很大。$f$必须经过 64 个点中的多少个？
:::
