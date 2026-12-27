---
title: 补充阅读
---

## 历史

D. E. Knuth、J. H. Morris 和 V. R. Pratt 于 1977 年共同发表了@sec:str-kmp中的线性匹配器[@knuthmorrispratt1977]。Morris 在编写文本编辑器时发现了它，Knuth 和 Pratt 则由一个自动机方面的结果独立得出了它。N. J. Fine 和 H. S. Wilf 于 1965 年证明了关于两个周期的定理，既适用于序列，也适用于实变量函数[@fine1965]。P. Weiner 于 1973 年在线性时间内构建了后缀树[@weiner1973]。K. S. Booth 于 1980 年用前缀函数求出了词的最小旋转[@booth1980]。

R. M. Karp 和 M. O. Rabin 于 1987 年发表了指纹法[@karp1987]。他们随机选择质数，而@sec:str-rabin-karp中随机选择基。U. Manber 和 G. Myers 提出了后缀数组，作为一种比后缀树占用内存更少的索引[@manber1993]。T. Kasai 等人于 2001 年在线性时间内计算了 lcp 数组[@kasai2001]。J. Kärkkäinen、P. Sanders 和 S. Burkhardt 通过对三分之二的后缀进行递归，在线性时间内构建了后缀数组[@karkkainen2006]。

## 后续内容

第11章将问题的输入表示为字母表上的字符串，并以字母个数来衡量输入规模。D15 随机算法介绍了指纹及其他随机选择的应用，以及始终正确的方法与可能正确的方法之间的区别。@sec:str-kmp所示的自动机是有限自动机，D2 和 F5 可计算性研究这些机器及其所接受的语言。

## 其他书籍

T. H. Cormen、C. E. Leiserson、R. L. Rivest 和 C. Stein[@cormen2022，第 32 章]讲了朴素匹配器、Rabin–Karp 算法、模式的自动机、Knuth–Morris–Pratt 算法和后缀数组。D. Gusfield[@gusfield1997]讲了精确匹配、后缀树及其应用，以及生物学中的序列比对。
