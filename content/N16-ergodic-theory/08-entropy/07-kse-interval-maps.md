---
title: 区间映射
---

倍增映射的斜率是$2$，熵是$\log 2$。一般地，熵是斜率对数的平均。原因：$\xi_0^{n-1}$的一个格子被$T^n$拉伸到整个区间，所以它的长度约为$1/\lvert (T^n)' \rvert$。剩下的由香农-麦克米伦-布雷曼定理给出。

::: proposition prop:kse-rokhlin (罗克林公式)
设$T$是$[0, 1)$上的一个映射，设$\xi$是$[0, 1)$的一个可数划分（几乎处处），且具有如下性质。

1. 在每个单元格的内部，$T$连续可微且严格单调，且$T$将内部映射到$(0, 1)$。
2. 当$n \to \infty$时，$\xi_0^{n-1}$中格子的最大长度趋于$0$。
3. 存在常数$D$，使得对所有$n$以及$\xi_0^{n-1}$的同一格内部的所有$x, y$，有$\lvert (T^n)'(x) \rvert \le D \, \lvert (T^n)'(y) \rvert$。这就是有界扭曲（@def:gkm-distortion）。
4. $T$保持一个遍历的、密度为$\rho$的概率测度$\mu$，且$\frac1c \le \rho \le c$，其中$c$是常数。
5. $H(\xi) < \infty$，且$\log \lvert T' \rvert$是可积的。

然后
$$ h_\mu(T) = h_\mu(T, \xi) = \int \log \lvert T' \rvert \, d\mu . $$ {#eq:kse-rokhlin}
:::

::: proof
由性质2可知，一个开区间在相差一个零测集的意义下，是$\xi, \xi_0^1, \xi_0^2, \dots$中包含它的各个单元之并。因此，$\xi$是生成元，@thm:kse-kolmogorov-sinai给出第一个等式。

设$C$为$\xi_0^{n-1}$某单元的内部。由性质1，$T^n$将$C$一一映射到$(0, 1)$上，除有限个或可数个点外。因此$\int_C \lvert (T^n)' \rvert \, dm = 1$。由性质3，对每个$x \in C$
$$ \frac1D \le m(C) \, \lvert (T^n)'(x) \rvert \le D . $$ {#eq:kse-cell-length}
测度$\mu(C)$与$m(C)$相差一个介于$\frac1c$与$c$之间的因子。由链式法则，$\log \lvert (T^n)' \rvert$沿轨道的$\log \lvert T' \rvert$之和。因此，对几乎每个$x$，
$$ \Big\lvert -\log \mu\big( \xi_0^{n-1}(x) \big) - \sum_{j=0}^{n-1} \log \lvert T'(T^j x) \rvert \Big\rvert \le \log(cD) . $$ {#eq:kse-rokhlin-orbit}
除以$n$。由@thm:kse-smb，第一项趋于$h_\mu(T, \xi)$；由@thm:bkh-birkhoff，第二项趋于该积分。
:::

::: example ex:kse-doubling (二倍映射、帐篷映射和逻辑斯蒂映射)
对倍增映射和帐篷映射，斜率为$\pm 2$，二进区间是单元。因此二者的熵都是$\log 2 = 0.6931$。逻辑映射$L(x) = 4x(1 - x)$有临界点$\frac12$，在该点$L' = 0$。因此畸变无界。但$L$连同其测度同构于带有测度$m$的帐篷映射。因此由@prop:kse-invariant知，其熵也是$\log 2$。$\log \lvert L' \rvert$的积分也等于$\log 2$，由@ex:bkh-logistic可得。
:::

::: example ex:kse-gauss (高斯映射)
设$G$为高斯映射，带有高斯测度$\mu$；设$\xi$为按首位数字$a_1$的划分。$\xi_0^{n-1}$的单元是区间$I(a_1, \dots, a_n)$。性质1即@prop:gkm-cylinder；取$D = 4$时，性质3即@lem:gkm-distortion；$\mu$是遍历的（@thm:gkm-ergodic），其密度介于$\frac{1}{2 \log 2}$与$\frac{1}{\log 2}$之间。这些长度至多为$\frac{1}{q_n^2}$，且一致趋于$0$。数字$k$的测度为$c_k \le \frac{1}{k^2 \log 2}$，并且在$[0, 1]$上有$-t \log t \le 2 \, t^{3/4}$。因此$H(\xi) = \sum_k \phi(c_k)$有限。函数$\log \lvert G'(x) \rvert = -2 \log x$可积，且
$$ h_\mu(G) = -2 \int_0^1 \frac{\log x}{(1 + x) \log 2} \, dx = \frac{\pi^2}{6 \log 2} = 2.3731 , $$ {#eq:kse-gauss}
每位对应$3.4237$比特。该积分是@thm:gkm-levy的积分。
:::

单个数字的熵为$H(\xi) = 3.4325$比特。因此前面的数字每位只节省$0.0088$比特：随机数的各位数字几乎是独立的。

熵解释了莱维常数和洛赫定理。由@eq:kse-smb，$x$的$k$位数字对应的区间长度约为$e^{-k h}$，其中$h = h_\mu(G)$。$n$位小数对应的区间长度为$10^{-n} = e^{-n \log 10}$。当$\frac kn$取
$$ \frac{\log 10}{h_\mu(G)} = \frac{6 \log 2 \log 10}{\pi^2} = 0.9703 . $$
这是@thm:gkm-lochs这个数，是两个熵的商：一个十进制数有$3.3219$比特，一个连分数的数字有$3.4237$比特。

::: check chk:kse-interval-maps
1. 设$T$分别把$[0, \frac14)$和$[\frac14, 1)$线性映射到$[0, 1)$上。用两种方法计算关于$m$的熵。
2. $\beta = \frac{1 + \sqrt 5}{2}$的$\beta$-映射不满足性质1。哪个单元没有映射到$(0, 1)$上？
:::
