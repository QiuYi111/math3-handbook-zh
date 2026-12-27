---
title: 本章小结
---

- 排列统计量给每个$w \in S_n$赋予一个数。它的分布由生成多项式$\sum_w q^{\operatorname{st}(w)}$表示；如果两个统计量的多项式相同，就说它们等分布。循环数和记录数都给出$q (q + 1) \cdots (q + n - 1)$。
- 逆序是指一对位置次序颠倒的元素。$w$的符号是$(-1)^{\operatorname{inv}(w)} = (-1)^{n - \operatorname{cyc}(w)}$，冒泡排序恰好进行$\operatorname{inv}(w)$次交换。
- Lehmer 码是从$S_n$到满足$0 \le c_i \le n - i$且满足$\operatorname{inv}(w) = \sum_i c_i$的序列的双射。因此$\sum_w q^{\operatorname{inv}(w)} = (1)(1 + q) \cdots (1 + q + \dots + q^{n-1})$。
- 下降是指满足$w_i > w_{i+1}$的位置$i$，主指标是所有下降位置之和。MacMahon 定理：$\operatorname{maj}$与$\operatorname{inv}$有相同的多项式。具有这个多项式的统计量称为 Mahonian 统计量。
- Foata 双射$F$逐个字母地把$\operatorname{maj}$变为$\operatorname{inv}$，并保留最后一个字母。
- 欧拉数$A(n, k)$计算恰有$k - 1$个下降的排列数。它满足$A(n, k) = k \, A(n - 1, k) + (n - k + 1) \, A(n - 1, k - 1)$，且各行对称。
- Worpitzky 恒等式$x^n = \sum_k A(n, k) \binom{x + k - 1}{n}$按对应的排列对词$[n] \to [x]$分类。它给出欧拉级数$\sum_m m^n x^m = A_n(x)/(1 - x)^{n+1}$。
- 基本双射把$w$的循环写成标准形式，再去掉括号。它把循环变为记录，把缺项变为下降，因此$\operatorname{exc}$也服从欧拉分布。
- 如果一个排列的任意若干项都不构成模式$p$，就称该排列避免模式$p$。每个长度为 3 的模式在$S_n$中都有$C_n$个避免它的排列，栈可排序的排列就是避免$231$的排列。
- 马库斯-塔多斯定理：对每个模式$p$，存在一个常数$c_p$，使得$|\operatorname{Av}_n(p)| \le c_p^{\,n}$成立，而$n!$的增长速度比任何这样的幂函数都快。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{inv}(w)$ | 一个排列的逆序数 $w$ | @sec:pst-inversions |
| $\operatorname{Des}(w)$ | 一个排列的下降集 | @sec:pst-major-index |
| $\operatorname{des}(w)$ | 一个排列的下降数 | @sec:pst-major-index |
| $\operatorname{maj}(w)$ | 一个排列的主指数 | @sec:pst-major-index |
| $A(n, k)$ | 欧拉数，即$[n]$中恰有$k - 1$个下降的排列数 | @sec:pst-eulerian |
| $A_n(x)$ | 欧拉多项式 | @sec:pst-eulerian |
| $\operatorname{exc}(w)$ | 一个排列的超出数 | @sec:pst-fundamental-bijection |
| $\operatorname{Av}_n(p)$ | $[n]$中避免$p$的排列组成的集合 | @sec:pst-patterns |
