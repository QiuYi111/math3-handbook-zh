---
title: D1 和 D2 中的划分与表格
---

## D1 和 D2 中的划分与表格 {#sec:ytab-d2-link link=D2}

本节将本章与D2联系起来，其余部分不依赖于此。

$S_n$的不可约特征标由$n$的划分编号。D1 第 7.5 节用欧拉乘积$\sum_n p(n)x^n = \prod_{k \ge 1}(1 - x^k)^{-1}$计算这些划分的个数。所以$S_n$有$p(n)$个不可约特征标，而$p(4) = 5$、$p(5) = 7$、$p(6) = 11$给出了第 8 章各表的大小。

@def:ytab-kostka中的填充就是@def:lgv-semistandard-tableau中内容为$\mu$的半标准表。D2 用@thm:lgv-tableau-count的行列式，计算形状为$\lambda$、元素不超过$m$的所有半标准表的个数。按内容将它们排序，细化了这一计数；其中内容为划分的那些给出 Kostka 数。对于$\lambda = (2, 1)$和$m = 2$，D2 中的两个表内容分别为$(2, 1)$和$(1, 2)$，且$K_{(2, 1)(2, 1)} = 1$。

鲁滨逊–申斯特德对应把@prop:ytab-sum-squares变成一个双射 [@sagan2001，第3章]。把置换$\sigma$读作单词$\sigma(1)\sigma(2)\cdots\sigma(n)$，并把它的字母逐个插入到一个表$P$中。要把$x$插入一行时，就把$x$放在该行中大于$x$的最小元素的位置上，再把这个元素插入下一行。如果该行中没有更大的元素，就把$x$放在这一行的末尾。第二个表$Q$记录每一步结束在哪个格子里。于是，$\sigma \mapsto (P, Q)$是从$S_n$到形状相同的标准表对的双射。申斯特德证明了，$P$的第一行与$\sigma$的最长递增子序列一样长。克努特把这个映射推广到非负整数矩阵和半标准表对 [@sagan2001，第4章]。由杨氏规则，$\langle \xi^\mu, \xi^\nu \rangle = \sum_\lambda K_{\lambda\mu}K_{\lambda\nu}$，而由@prop:symr-gram，这个数就是行和为$\mu$、列和为$\nu$的矩阵的个数。克努特映射通过一个双射证明了这一相等。

由@prop:ytab-sum-squares，数$(f^\lambda)^2/n!$（其中$\lambda \vdash n$）是$n$的划分上的一个测度的概率，这个测度称为普朗歇尔测度。它是均匀随机的$\sigma$$P$的形状的分布律。维尔希克与凯罗夫 [@vershik1977]，以及同时的洛根与谢普 [@logan1977]，求出了大随机图的形状。用边长为$\sqrt{2}$的方格画出图，把它旋转$45$度，使方格$(1, 1)$的外角位于原点，且图位于直线$v = |u|$的上方。再把它缩小$\sqrt{n}$倍。于是上边缘趋于曲线
$$ \Omega(u) = \frac{2}{\pi}\Big(u\arcsin\frac{u}{2} + \sqrt{4 - u^2}\Big) \quad (|u| \le 2), \qquad \Omega(u) = |u| \quad (|u| > 2) . $$
@fig:ytab-limit-shape将大小为$1000$的随机图与这条曲线进行比较。第一行的长度接近$2\sqrt{n}$，随机排列的最长递增子序列长度也是如此。

::: figure fig:ytab-limit-shape {fig=a8-ytab-limit-shape width=0.95}
随机排列$P$的形状，对于$1000$个数而言，经文本所述的旋转与压缩后，与Vershik、Kerov、Logan和Shepp的极限曲线$\Omega$相比较。图的边缘始终接近该曲线。
:::
