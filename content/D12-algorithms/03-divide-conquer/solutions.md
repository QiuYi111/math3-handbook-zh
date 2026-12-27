---
title: 答案与解法
---

## 自我检测

::: answer chk:dac-pattern
1. 第$j$层有$2^j$个大小为$n/2^j$的节点，因此其和为$2^j (n/2^j)^2 = n^2/2^j$。各层的和依次减半，因此根节点占主导，且$T(n) = \Theta(n^2)$。
2. $4^k = n^2$个叶子，每条路径有$k$次选择，每次从4个子节点中选一个。
3. $L = 3$和$R = 1, 2$，没有逆序。合并时1移动而3等待，2移动而3等待，因此计数为2。
:::

::: answer chk:dac-closest-pair
1. 每次调用中对条带排序需要$\Theta(n \log n)$步，由$T(n) = 2T(n/2) + \Theta(n \log n)$得到$\Theta(n \log^2 n)$。合并两个已排序的半边只需$O(n)$步。
2. 按$x$排序后的顺序是$(0, 0), (1, 0), (3, 0), (3, 1)$，因此$m = 2$和$x_m = 3$。于是$\delta_L = 1$、$\delta_R = 1$和$\delta = 1$。条带$|x - 3| < 1$中有$(3, 0)$和$(3, 1)$，距离为1，所以$\delta = 1$。
3. 不会，如果它们来自同一半：$P_L$中的点至少相距$\delta_L \ge \delta$，$P_R$中的点至少相距$\delta_R \ge \delta$。
:::

::: answer chk:dac-akra-bazzi
1. $4 \cdot 2^{-p} = 1$给出$p = 2$。$2 \cdot 2^{-p} = 1$给出$p = 1$。
2. 是：当$bx \le u \le x$且$x$很大时，$u^2 \log u$介于$b^2 x^2 \cdot \frac12 \log x$和$x^2 \log x$之间。否：$g(x/2)/g(x) = e^{-2 \ln 2 \ln x + (\ln 2)^2}$趋于0，其中$\log = \ln$。
3. 两者都不是：$\frac12 + \frac13 + \frac16 = 1$，所以$p = 1$，且$T(x) = \Theta(x \log x)$。
:::

::: answer chk:dac-akra-examples
1. $2 \cdot 4^{-p} = 1$给出$p = \frac12$和$\int_1^x u^{1/2} u^{-3/2} \, du = \ln x$，所以$T(x) = \Theta(\sqrt{x} \log x)$。
2. $\varphi(1) = \frac78 < 1$，所以$p < 1$，且$T(x) = \Theta(x)$，同@ex:dac-median-recurrence。
3. $p = 1$ 和 $\int_1^x u \ln u / u^2 \, du = \frac12 (\ln x)^2$。所以 $T(x) = \Theta(x \log^2 x)$。
:::

::: answer chk:dac-karatsuba
1. $z_2 = 1 \cdot 3 = 3$、$z_0 = 2 \cdot 4 = 8$和$z_1 = 3 \cdot 7 = 21$。中间项是$21 - 8 - 3 = 10$，且$3 \cdot 100 + 10 \cdot 10 + 8 = 408$。
2. $3^6 = 729$，其中$s = 1$。当$s = 8$时，有$3^3 = 27$次大小为8的调用，每次做64个乘积，共1,728个。
3. 系数保持精确，和仍保持长度$n - h$。若先产生进位，和会多出一位数字，中间项也需要小心处理。
:::

::: answer chk:dac-point-value
1. $2 + 2(3 + 2(-1 + 2 \cdot 4)) = 36$，共3次乘法和3次加法。
2. $1 - 3x + 2x^2$.
3. 乘积的次数为6，因此需要7个点。
:::

::: answer chk:dac-fft
1. $(10, -2 - 2i, -2, -2 + 2i)$.
2. $a_0, a_8, a_4, a_{12}, a_2, a_{10}, a_6, a_{14}, a_1, a_9, a_5, a_{13}, a_3, a_{11}, a_7, a_{15}$.
3. $\frac{1024}{2} \cdot 10 = 5120$次乘法，而按定义约需$1024^2 = 1048576$次。
:::

## 练习题

::: solution exr:dac-tree-draw
第$j$层有$3^j$个大小为$n/4^j$的节点，其和为$(\frac34)^j n$：各层的和分别为$n$、$\frac34 n$和$\frac{9}{16} n$。这些和呈几何递减，因此根节点占主导地位，即$T(n) = \Theta(n)$。所有层的总和小于$4n$加上叶节点的和，且共有$3^k = n^{\log_4 3}$个叶节点，少于$n$。
:::

::: solution exr:dac-exponents
1. $z + 2z^2 = 1$给出$z = \frac12$和$p = 1$。积分是$\ln x$，所以$T(x) = \Theta(x \log x)$。
2. $4z + z^2 = 1$给出$z = \sqrt5 - 2 \approx 0.236$和$p = -\log_2(\sqrt5 - 2) \approx 2.083$。由于$p > 1$，该积分有界，且$T(x) = \Theta(x^p)$。
3. $2z + 8z^2 = 1$给出$z = \frac14$和$p = 2$。积分为$\ln x$，所以$T(x) = \Theta(x^2 \log x)$。
:::

::: solution exr:dac-karatsuba-hand
令$x_1 = 12$、$x_0 = 34$、$y_1 = 56$、$y_0 = 78$。则$z_2 = 672$、$z_0 = 2652$、$z_1 = 46 \cdot 134 = 6164$。中间项是$6164 - 2652 - 672 = 2840$，且$672 \cdot 10^4 + 2840 \cdot 10^2 + 2652 = 7006652 = 1234 \cdot 5678$。
:::

::: solution exr:dac-transform-4
根据定义$y_k = 2 - i^k + i^{3k}$，可得$(2, 2 - 2i, 2, 2 + 2i)$。分两部分来看：偶部$(2, 0)$的变换为$e = (2, 2)$，其根为$-1$；奇部$(-1, 1)$的变换为$d = (0, -2)$。于是有$y_0 = e_0 + d_0 = 2$、$y_2 = e_0 - d_0 = 2$、$y_1 = e_1 + i d_1 = 2 - 2i$和$y_3 = e_1 - i d_1 = 2 + 2i$。
:::

::: solution exr:dac-count-run
四对的合并计数为1、1、1和1。$3, 6$与$1, 8$的合并计数为2，$2, 5$与$4, 7$的合并计数为1。最后$1, 3, 6, 8$与$2, 4, 5, 7$的合并计数为$3 + 2 + 2 + 1 = 8$。总数为15，所有28对的计数总和也为15。
:::

::: solution exr:dac-n-log-n
这里 $p = 1$ 和 $\int_1^x u \ln u / u^2 \, du = \frac12 (\ln x)^2$，所以 $T(x) = \Theta(x \log^2 x)$。在树中，第 $j < k$ 层有 $2^j$ 个大小为 $n/2^j$ 的节点，其和为 $n \ln(n/2^j) = n (k - j) \ln 2$。超过 $j = 0, \dots, k - 1$ 这得到 $n \ln 2 \cdot k(k+1)/2$，叶子节点贡献 $\Theta(n)$。所以 $T(n) = \Theta(n \log^2 n)$。
:::

::: solution exr:dac-closest-line
设 $x_i < x_l < x_j$。则 $x_j - x_i > x_l - x_i$，因此非相邻的点对永远不会是唯一的最近点对。排序需 $O(n \log n)$ 步，并检验 $n - 1$ 个邻近点。在带状区域中，点 $P_L$ 位于 $(x_m - \delta, x_m]$，即长度为 $\delta$ 的半开区间内。该区间内的任意两点间距小于 $\delta$，因此 $P_L$ 中至多有一个点，$P_R$ 同理。所以该带状区域至多包含两个点。
:::

::: solution exr:dac-inverse-4
$a_j = \frac14 \cdot 4 \cdot i^{-j} = i^{-j}$，所以 $a = (1, -i, -1, i)$。验证：$y_k = \sum_j i^{j(k-1)}$，当 $k = 1$ 时为 4，否则为 0。
:::

::: solution exr:dac-product-values
在$0, 1, -1, 2, -2, 3, -3$处，$A$的值为$1, 2, 0, 9, -7, 28, -26$，$B$的值为$-1, 0, -2, 7, -9, 26, -28$。乘积为$-1, 0, 0, 63, 63, 728, 728$，这些就是$x^6 - 1$的值。通过@prop:dac-interpolation在7个点上，恰好存在一个次数小于7的多项式具有这些值。
:::

::: solution exr:dac-akra-power
对于$c \ne p$，$J_i(x) = \int_{b_i x}^x u^{c-p-1} \, du = x^{c-p} (1 - b_i^{c-p})/(c - p)$。所以$E(x) = x^p \sum_i a_i b_i^p J_i(x) = x^c \sum_i a_i (b_i^p - b_i^c)/(c - p)$，即$d x^c$与$d = (1 - \sum_i a_i b_i^c)/(c - p)$。由于$\varphi$减小，$\varphi(c) < 1$当$c > p$，且$\varphi(c) > 1$当$c < p$。因此分子和分母同号，且$d > 0$。对于$c = p$，$J_i(x) = \ln(1/b_i)$和$d = \sum_i a_i b_i^p \ln(1/b_i) > 0$。现在$d_1 = d_2 = d$对所有$x > x_0$成立，且归纳法的证明以$C \ge 1/d$和$c \le 1/d$为基础。
:::

::: solution exr:dac-seven-points
1. 设$\delta^*$为第4行之后$\delta$的值。若$s_j$在$s_i$之后超过七位，则$y(s_j) \ge y(s_i) + \delta^*$由@prop:dac-strip得出。因此$|s_i - s_j| \ge \delta^*$成立，且该对无法使$\delta$低于$\delta^*$。于是@thm:dac-closest-pair的证明得以进行。
2. 如果所有点都满足$x = x_m$，按值划分会把它们全部放进同一部分，调用永远不结束。按位置划分总能得到大小为$\lfloor n/2 \rfloor$和$\lceil n/2 \rceil$的两部分。证明只需要$x \le x_m$属于$P_L$，以及$x \ge x_m$属于$P_R$；按位置划分满足这一点。
:::

::: solution exr:dac-toom-3
设$c = c_0 + c_1 t + \dots + c_4 t^4$，其乘积为$P_0 = c(0)$、$P_1 = c(1)$、$P_{-1} = c(-1)$、$P_2 = c(2)$和$P_\infty = a_2 b_2 = c_4$。则有$c_0 = P_0$和$c_2 = (P_1 + P_{-1})/2 - c_0 - c_4$。设$S = (P_1 - P_{-1})/2 = c_1 + c_3$和$R = P_2 - c_0 - 4c_2 - 16c_4 = 2c_1 + 8c_3$。则有$c_3 = (R - 2S)/6$和$c_1 = S - c_3$，且所有这些除法都是精确的。值$a(1)$、$a(-1)$和$a(2)$各有$n/3 + O(1)$位数字，因此$T(n) = 5T(n/3 + O(1)) + O(n)$。指数为$p = \log_3 5 > 1$，且$T(n) = \Theta(n^{\log_3 5})$。
:::

::: solution exr:dac-padding
1. $N$是具有$N \ge 2n - 1$的最小2的幂，因此$N/2 < 2n - 1$和$N < 4n$。三个变换共需$O(N \log N) = O(n \log n)$次运算。
2. $A(x) = A_0(x^3) + x A_1(x^3) + x^2 A_2(x^3)$，其中$A_r$是系数下标模3为$r$的多项式。此时$\omega^3$是$(n/3)$次本原单位根，且有$y_k = A_0(\omega^{3k}) + \omega^k A_1(\omega^{3k}) + \omega^{2k} A_2(\omega^{3k})$。三个值在$k$上以$n/3$为周期重复，因此它们来自三个长度为$n/3$的变换。所以$T(n) = 3T(n/3) + O(n) = O(n \log n)$。
3. 在单位根的 $N$ 处的值 $A(e^{2\pi i k/N})$，这些值不包括在 $n$ 处的值。
:::

::: solution exr:dac-real-transform
$y_{n-k} = \sum_j a_j \omega^{-jk} = \overline{\sum_j a_j \omega^{jk}} = \overline{y_k}$，因为$a_j$是实数，且$\overline{\omega} = \omega^{-1}$。设$A_k$和$B_k$分别为$a$和$b$的变换。于是$Y_k = A_k + i B_k$。则$\overline{Y_{n-k}} = \overline{A_{n-k}} - i \overline{B_{n-k}} = A_k - i B_k$，其中下标按模$n$对$n - k$取值。因此$A_k = (Y_k + \overline{Y_{n-k}})/2$，且$B_k = (Y_k - \overline{Y_{n-k}})/(2i)$。
:::

::: solution exr:dac-akra-sum
对整数$j \ge 1$和$j \le u \le j + 1$，当$b = \frac12$时，多项式增长给出$g(u) = \Theta(g(j))$（对较大的$j$），以及$u^{-p-1} = \Theta(j^{-p-1})$。因此$\int_j^{j+1} g(u) u^{-p-1} \, du = \Theta(g(j) j^{-p-1})$。对$j$求和：求和与积分在前几项上相差一个常数，在最后几项上相差$O(g(x) x^{-p-1})$。两者都是$O(1 + \int_{x/2}^x g(u) u^{-p-1} \, du)$，所以两种形式同阶。对$T(x) = T(x/2) + T(x/3) + x^2$，有$\varphi(0) = 2$和$\varphi(1) = \frac56$，所以$0 < p < 1$，且$p \approx 0.788$。两项$\int_1^x u^{1-p} \, du$和$\sum_{u < x} u^{1-p}$都是$\Theta(x^{2-p})$，所以$T(x) = \Theta(x^2)$。
:::

::: solution exr:dac-gauss-split
利用$\omega^n = 1$、$\omega^{jk} = \omega^{j_1 k_2} \omega_1^{j_1 k_1} \omega_2^{j_2 k_2}$，其中$\omega_1 = \omega^{r_2}$和$\omega_2 = \omega^{r_1}$分别是阶为$r_1$和$r_2$的原根。所以
$$
y_{k_2 + r_2 k_1} = \sum_{j_1 < r_1} \omega_1^{j_1 k_1} \Bigl( \omega^{j_1 k_2} \sum_{j_2 < r_2} a_{j_1 + r_1 j_2} \omega_2^{j_2 k_2} \Bigr) .
$$
内层求和是$r_1$个长度为$r_2$的变换，因子$\omega^{j_1 k_2}$是$n$个乘积，外层求和是$r_2$个长度为$r_1$的变换。按定义，这共需要$r_1 r_2^2 + n + r_2 r_1^2 = n(r_1 + r_2 + 1)$次乘法。当$n = 12 = 3 \cdot 4$时，这是96次，而直接计算需要144次。
:::

::: solution exr:dac-binary-carry
$(x_0 + x_1)(y_0 + y_1) = \alpha\beta 2^{2h} + (\alpha v + \beta u) 2^h + uv$，其中$y_0 + y_1 = \beta 2^h + v$。乘积$uv$是两个$h$位数的乘积。项$\alpha v$和$\beta u$要么是0，要么是一个副本；移位和加法需要$O(h)$次位运算。中间项$z_1 - z_0 - z_2 = x_0 y_1 + x_1 y_0$不为负，所以减法仍在自然数范围内。因此对$n = 2^k$，需要$T(n) = 3T(n/2) + O(n)$次位运算，且由@thm:master-theorem得到$T(n) = O(n^{\log_2 3})$。其他$n$都补齐到下一个2的幂。
:::

::: solution exr:dac-crossover
在共享服务器的一个核心上，当位数为$s = 32$时，学校算法在128位下获胜，而卡拉茨巴方法从256位开始获胜。在$n = 256$处，耗时约为76微秒，对比约为110微秒；在$n = 4096$处，耗时为12至14毫秒，对比为24至26毫秒。当使用$s = 1$时，卡拉茨巴方法在$n = 4096$处仍约慢4倍。该速度比从$n = 512$处的约7倍下降到$n = 4096$处的3.8倍，因此按照此趋势，$s = 1$将在大约$10^5$位以上获胜。每次调用都会分配切片并进行加法运算，而在$s = 1$情况下，大多数$3^k$次调用仅处理一到两位，此时开销远大于一次乘积运算。不同机器上的数值存在差异。
:::
