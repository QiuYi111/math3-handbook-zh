---
title: Johnson 和 Lindenstrauss 的引理
---

界@eq:jll-one-vector对任一固定向量成立。一个含$n$个点的集合有$n(n - 1)/2$个差向量。由于尾部随$k$指数衰减，并集界能让所有这些差向量同时成立。

## 引理

::: theorem thm:jll-lemma (Johnson 和 Lindenstrauss) {lean="none: the proof rests on the tail bound thm:jll-chi-squared, and Mathlib has no chi-squared law"}
设$0 < \varepsilon < 1$，$n \ge 2$，$x_1, \dots, x_n \in \mathbb{R}^d$，并设$k$为整数，满足
$$ k \ge \frac{4 \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$ {#eq:jll-bound}
设$f$是有$k$行的高斯随机投影。则至少有$1/n$的概率，映射$f$对所有$i$和$j$都满足@eq:jll-keep。特别地，存在从$\mathbb{R}^d$到$\mathbb{R}^k$的线性映射，使$n$个点之间的平方距离保持在因子$1 - \varepsilon$和$1 + \varepsilon$之间。
:::

::: proof
取一对$i < j$。若$x_i = x_j$，则@eq:jll-keep两边都是0，这一对不会失败。否则设$v = x_i - x_j \ne 0$。由于$f$是线性的，$f(x_i) - f(x_j) = f(v)$。由@eq:jll-one-vector和@eq:jll-bound，这一对失败的概率至多为
$$ 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} \le 2 e^{-2 \ln n} = \frac{2}{n^2} . $$
共有$n(n - 1)/2$对。由并集界（@thm:union-bound），至少有一对失败的概率至多为
$$ \frac{n(n - 1)}{2} \cdot \frac{2}{n^2} = 1 - \frac{1}{n} . $$
所以所有对都以至少$1/n$的概率满足条件。这个概率为正，所以存在某个$G$的取值给出满足条件的映射。
:::

这就是**Johnson-Lindenstrauss 引理**。W. Johnson 和 J. Lindenstrauss 在1984年证明了向随机子空间投影的版本[@johnson1984]。S. Dasgupta 和 A. Gupta 求出了这种投影中@eq:jll-bound的常数[@dasgupta2003]，这里的高斯证明给出了相同的常数。维度$d$不出现在@eq:jll-bound中。

## 行数

对位图，$n = 1797$。取$\varepsilon = 0.5$时，@eq:jll-bound的分母是$\frac18 - \frac1{24} = \frac1{12}$，右边是$48 \ln 1797 = 359.706$，所以360行就够。取$\varepsilon = 1$时，右边是179.853，所以当$k \le 179$时，引理给不出有用的界。对$\varepsilon$解@eq:jll-bound，得到@fig:jll-distortion中的虚线曲线，它在$k = 360$时为$\varepsilon = 0.4997$，在$k = 400$时为$0.4664$。

行数随$\ln n$和$\varepsilon^{-2}$增长。取$n = 10^6$和$\varepsilon = 0.1$时，@eq:jll-bound要求11842行。所以当$d$远大于$\varepsilon^{-2} \ln n$时，引理有用；对第1章的64个计数则不行。

## 成功的概率

引理保证成功概率为$1/n$，对位图就是$1/1797$。为了提高概率，可重复抽取，并用所有投影后的距离逐一检验每次抽取：$T$次独立抽取全部失败的概率至多为$(1 - 1/n)^T \le e^{-T/n}$。增加行数也能提高概率（@exr:jll-beta）。实际上一次抽取通常就成功，如@fig:jll-distortion所示。

## 任何映射都无法做得更好太多

一张只看点、不必线性的映射，能否用更少的行？K. 拉森和 J. 尼尔森证明了：不能，最多相差一个常数因子 [@larsen2017]。

::: proposition prop:jll-lower-bound (拉森和尼尔森) {lean="none: the proof of Larsen and Nelson is an encoding argument over a large family of point sets, and Mathlib has no lower bounds of this kind for embeddings"}
存在一个常数$c > 0$，具有如下性质：设$n, d \ge 2$为整数，且设$\min\{n, d\}^{-0.4999} < \varepsilon < 1$。则在$\mathbb{R}^d$中存在一组$n$个点，使得每一个从该点集到$\mathbb{R}^m$的映射$f$，若满足@eq:jll-keep，则必有$m \ge c \, \varepsilon^{-2} \ln n$。
:::

## 更快的地图

高斯映射对每个点需要 $kd$ 次乘法，而 @prop:jll-signs 的稀疏符号仅需其三分之一。N. Ailon 和 B. Chazelle 的快速变换通过随机符号乘以 $x$，再用哈达玛矩阵在约 $d \log_2 d$ 次操作中处理，然后乘以一个稀疏随机矩阵 [@ailon2009]。前两步将 $x$ 的质量分散到所有坐标上，此后只需使用稀疏矩阵即可。

::: check chk:jll-lemma
1. 为什么包含$x_i = x_j$的这些配对在并界中不被计算？证明中在哪里使用了$f$的线性性质？
2. 若$n$平方，@eq:jll-bound右边会发生什么变化？若$\varepsilon$从0.5变为0.25呢？
3. 对于哪些$n$，带有$\varepsilon = 0.5$的引理所得行数少于$d = 1024$？
:::
