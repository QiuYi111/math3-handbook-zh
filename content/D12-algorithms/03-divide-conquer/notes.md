---
title: 补充阅读
---

## 历史

A. Karatsuba 于1960年发现了他的方法，与 Yu. Ofman 合著的论文发表于1962年[@karatsuba1962]。A. L. Toom 于1963年将数分成更多部分[@knuth1997，第4.3.3节]。J. W. 库利和 J. W. 图基于1965年发表了快速傅里叶变换[@cooley1965]。M. T. 海德曼、D. H. 约翰逊和 C. S. 伯拉斯后来在约1805年 C. F. 高斯的笔记中发现了同样的思想[@heideman1984]。V. Strassen 于1969年用七个分块乘积相乘矩阵[@strassen1969]。A. Schönhage 和 V. Strassen 于1971年用变换相乘整数[@schonhage1971】，D. Harvey 和 J. van der Hoeven 于2021年达到了$O(n \log n)$[@harvey2021]。J. L. Bentley、D. Haken 和 J. B. Saxe 于1980年给出了分治递推式的一般方法[@bentley1980]。M. Akra 和 L. Bazzi 于1998年求解了各部分大小不同的递推式[@akra1998]。

## 后续内容

第8章转向动态规划：问题的各部分相互重叠，用表格代替递归。A2把变换视为$\mathbb{C}^n$上的酉映射，并讨论矩阵乘法的指数。T1证明每个素数都有本原根，例如@sec:dac-fft中的素数 998244353 的本原根是 3。

## 其他书籍

T. H. Cormen、C. E. Leiserson、R. L. Rivest 和 C. Stein[@cormen2022]在第4章讨论分治法、Strassen 方法和 Akra-Bazzi 递推式，在第30章讨论快速傅里叶变换。D. E. Knuth[@knuth1997，第4.3.3节]讨论整数的快速乘法，包括 Toom 方法和变换法。R. Crandall 和 C. Pomerance[@crandall2005，第9章]讨论长整数的快速乘法，从 Karatsuba 方法到模素数的变换法。
