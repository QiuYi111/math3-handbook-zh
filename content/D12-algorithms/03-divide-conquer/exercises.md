---
title: 练习
---

::: exercise exr:dac-tree-draw {level=1}
对$n = 4^k$，画出$T(n) = 3T(n/4) + n$递归树的前三层，标出每个节点的规模和每一层的和。哪一层占主导？$T(n)$的阶是多少？
:::

::: exercise exr:dac-exponents {level=1}
对每个递推关系，求@thm:dac-akra-bazzi的指数$p$以及$T(x)$的阶。（填写$z = 2^{-p}$。）

1. $T(x) = T(x/2) + 2T(x/4) + x$.
2. $T(x) = 4T(x/2) + T(x/4) + x$.
3. $T(x) = 2T(x/2) + 8T(x/4) + x^2$.
:::

::: exercise exr:dac-karatsuba-hand {level=1}
用十进制的 Karatsuba 方法计算$1234 \cdot 5678$，只对半拆分一次，每半为两位数字，三个乘积用普通乘法计算。检验结果。
:::

::: exercise exr:dac-transform-4 {level=1}
求$(2, -1, 0, 1)$在$\omega = i$下的变换，先按定义算一次，再按@alg:dac-fft的两半各算一次。
:::

::: exercise exr:dac-count-run {level=2}
用@alg:dac-count-inversions处理$6, 3, 8, 1, 5, 2, 7, 4$。记录每次合并的计数，并与所有数对的总数核对。
:::

::: exercise exr:dac-n-log-n {level=2}
用@thm:dac-akra-bazzi求解$T(x) = 2T(x/2) + x \ln x$。再利用$n = 2^k$的递归树各层之和，求出相同的阶。
:::

::: exercise exr:dac-closest-line {level=2}
点$x_1, \dots, x_n$位于同一条直线上。证明最近点对在排序后必为相邻两点，因此只需$O(n \log n)$步。对于$x$轴上的点，在@alg:dac-closest-pair中，当$y$不超过$y_p + \delta$时，条带中最多能容纳多少个点？
:::

::: exercise exr:dac-inverse-4 {level=2}
利用@prop:dac-inverse-transform求出长度为 4 的向量$a$，使它在$\omega = i$下的变换为$(0, 4, 0, 0)$。然后按定义检验答案。
:::

::: exercise exr:dac-product-values {level=2}
将$A(x) = x^3 + 1$和$B(x) = x^3 - 1$在$x = 0, \pm 1, \pm 2, \pm 3$处的值相乘。证明$x^6 - 1$在这些点处的值就是这些乘积，并说明为什么次不超过 6 的其他多项式都做不到这一点。
:::

::: exercise exr:dac-akra-power {level=3}
在@thm:dac-akra-bazzi的证明中，取满足$c \ge 0$的$g(x) = x^c$。证明：当$c \ne p$时，有$E(x) = d x^c$，其中$d = (1 - \sum_i a_i b_i^c)/(c - p)$；当$c = p$时，有$d = \sum_i a_i b_i^p \ln(1/b_i)$。再证明在所有情况下都有$d > 0$，并用这些常数完成证明中的归纳。
:::

::: exercise exr:dac-seven-points {level=3}
1. 修改@alg:dac-closest-pair的第 8 行，使其改为检验条带中紧随其后的$s_{i+1}, \dots, s_{i+7}$至多七个点（末尾不足七个时就检验剩下的）。证明修改后算法仍然正确。
2. 可能有许多点满足$x = x_m$。算法为什么按$x$的次序在位置$m$处切分，而不是直接分成满足$x < x_m$的点和满足$x \ge x_m$的点？
:::

::: exercise exr:dac-toom-3 {level=3}
将两个$n$位数各自分成三部分，得到两个二次多项式$a(t)$和$b(t)$的系数。由五个乘积$a(0)b(0)$、$a(1)b(1)$、$a(-1)b(-1)$、$a(2)b(2)$和$a_2 b_2$计算出$c = ab$，即两个首项系数的乘积。将$c$的五个系数写成这些乘积的组合，并证明该方法共需$\Theta(n^{\log_3 5})$步。
:::

::: exercise exr:dac-padding {level=3}
1. 为了乘两个次数小于$n$的多项式，@thm:dac-convolution将其补足到2的幂次。证明$N < 4n$，且补零的开销最多相差一个常数因子。
2. 对于$n = 3^k$，按下标模3的余数划分系数，并证明通过三次长度为$n/3$的调用，变换需要$O(n \log n)$次操作。
3. 用零将$a$填充到长度$N$，并不能得到长度为$n$的变换。它得到的是哪些值？
:::

::: exercise exr:dac-real-transform {level=3}
设$a$为实向量，$y$为其变换。证明$y_{n-k} = \overline{y_k}$对$0 < k < n$成立。设$a$和$b$为两个实向量，设$Y$为$c = a + ib$的变换。证明$a$的变换是$(Y_k + \overline{Y_{n-k}})/2$，并求$b$的变换。因此，一次复变换可以算出两次实变换。
:::

::: exercise exr:dac-akra-sum {level=4 source=akra1998}
Akra 和 Bazzi 用@thm:dac-akra-bazzi的积分陈述了他们的界[@akra1998]。Lean 库则使用对整数的求和$\sum_{1 \le u < x} g(u)/u^{p+1}$。证明当$g$按多项式增长时，两种形式给出相同的增长阶。然后在两种形式下分别求解$T(x) = T(x/2) + T(x/3) + x^2$。
:::

::: exercise exr:dac-gauss-split {level=4 source=heideman1984}
J. W. 库利和 J. W. 图基[@cooley1965]将长度为$n = r_1 r_2$的变换分解为长度为$r_1$和$r_2$的变换。M. T. 海德曼、D. H. 约翰逊和 C. S. 伯拉斯在一篇约1805年的高斯笔记中发现了这一思想[@heideman1984]。写出$j = j_1 + r_1 j_2$和$k = k_2 + r_2 k_1$，其中$0 \le j_1, k_1 < r_1$和$0 \le j_2, k_2 < r_2$。证明$y_k$可由以下三步得到：先做$r_1$个长度为$r_2$的变换，再乘以$\omega$的幂共$n$次，最后做$r_2$个长度为$r_1$的变换。根据小变换的定义计算$n = 12$的操作次数，并与$144$比较。
:::

::: exercise exr:dac-binary-carry {level=4 source=karatsuba1962}
Karatsuba 和 Ofman[@karatsuba1962]相乘的是数，而不是多项式。在二进制下，设$x = x_1 2^h + x_0$和$y = y_1 2^h + y_0$，其中$x_0, y_0 < 2^h$。和$x_0 + x_1$与$y_0 + y_1$可能有$h + 1$位。将$x_0 + x_1 = \alpha 2^h + u$写成$\alpha \in \{0, 1\}$和$u < 2^h$的形式，$y$也类似。证明$(x_0 + x_1)(y_0 + y_1)$需要一次$h$位数的乘积，以及$O(h)$次额外的位运算。由此推出：两个$n$位的数相乘需要$O(n^{\log_2 3})$次位运算。
:::

::: exercise exr:dac-crossover {level=2 compute=true}
运行`examples/D12/divide`中的基准测试`BenchmarkMul`，比较传统方法和`Karatsuba`，分别取@alg:dac-karatsuba的大小$s = 1$和$s = 32$，数字个数为$n = 16, 32, \dots, 4096$，进制为$10^4$。当$n$取何值时，Karatsuba 方法比传统方法快？为什么大小为$s = 1$时这么慢？
:::
