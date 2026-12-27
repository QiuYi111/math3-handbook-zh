---
title: 本章小结
---

- 递归树中每个调用对应一个节点，递推式的成本是其各层之和（@def:dac-recursion-tree）。归并排序在$O(n \log n)$步内计算序列的逆序对（@prop:dac-inversions）。
- 平面中最近点对的$n$需要$O(n \log n)$步（@thm:dac-closest-pair）。合并步骤测试宽度为$2\delta$的带状区域内的每个点，最多与七个其他点比较（@prop:dac-strip）。
- 设$\sum_i a_i b_i^p = 1$。若$g$具有多项式增长，则$T(x) = \sum_i a_i T(b_i x) + g(x)$给出$T(x) = \Theta(x^p (1 + \int_1^x g(u) u^{-p-1} \, du))$（@thm:dac-akra-bazzi）。中位数的中位数方法需要$\Theta(n)$步；主定理对应只有一个部分的情形。
- 卡拉茨巴方法为$n = 2^k$计算$3^k = n^{\log_2 3}$次数字乘法（@thm:dac-karatsuba）。托姆方法达到$n^{\log_3 5}$，而傅里叶变换得到$O(n \log n)$次位运算。
- 次数小于$n$的多项式由其在$n$个点上的值确定（@prop:dac-interpolation），乘积的计算代价为$O(n)$。
- $n$次单位根的平方是$(n/2)$次单位根（@lem:dac-halving）。FFT用$O(n \log n)$次运算（@thm:dac-fft）计算变换；其逆变换是乘子为$\omega^{-1}$的变换（@prop:dac-inverse-transform）。因此多项式乘法需要$O(n \log n)$次运算（@thm:dac-convolution）。模$998244353$且以3为单位根时，同一算法能精确地计算乘法。
