---
title: 补充阅读
---

## 历史

P. Erdős和R. Rado于1960年证明了他们的定理，并使用了“delta-system”（δ系统）这个名称[@erdosrado1960]。H. Abbott、D. Hanson和N. Sauer于1972年通过乘积和复制给出了下界[@abbott1972】。值$f_3(3) = 20$更早[@abbottgardner1969]。

P. Frankl在20世纪70年代和80年代将delta-system用于对交集有限制的族，其中一部分工作是与Z. Füredi合作的[@franklfuredi1985]。对$[n]$的所有子集提出的这个问题来自Erdős和Szemerédi的论文[@erdosszemeredi1978]。

并闭集猜想在熵方法出现之前的历史，由H. Bruhn和O. Schaudt讲述[@bruhnschaudt2015]。J. Gilmer的预印本发表于2022年11月16日[@gilmer2022]。我们引用的两个含常数$\psi$的预印本，分别由Chase和Lovett以及Alweiss、Huang和Sellke撰写，在一周之内接连出现。此外，后者现在已是期刊文章[@alweisshuang2024]，它部分用计算机检验了这个单变量不等式。2023年，R. Boppana用微积分给出了一个不用计算机的证明[@boppana2023】，我们用同样的思路证明@lem:sunf-entropy-inequality，计算导数的零点。

## 本章的位置

第9章用多项式方法（@thm:capm-naslund-sawin）给出不含三瓣太阳花的$[n]$的子集族个数的上界。D5研究函数$h$和编码，P5把熵放在大偏差理论中。

## 其他书籍

Jukna讨论了太阳花及其在电路中的应用，他还写了一章组合数学中的熵[@jukna2011]。关于熵的更多内容见Cover和Thomas[@coverthomas2006]。

Mathlib中有以自然对数计的熵函数`Real.binEntropy`，`Real.binEntropy_le_log_two`是此尺度下的上界$h \le 1$[@mathlib2026]。据我们所查，它既没有Erdős和Rado的上界，也没有Gilmer的定理。
