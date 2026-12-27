---
title: 移位
---

删除序列的第一个符号，得到$\Sigma_N$到自身的映射。这个映射称为移位，是本章所有混沌映射的范例。它的周期点可以列出来，而且可以写出一条轨道，它接近每一个点。

## 移位映射

::: definition def:symb-shift (移位)
**移位映射** $\sigma \colon \Sigma_N \to \Sigma_N$删除序列的第一个符号：
$$ \sigma(s_0 s_1 s_2 \ldots) = s_1 s_2 s_3 \ldots . $$
:::

所以$\sigma^n(s)_i = s_{i + n}$：迭代$\sigma^n$删除前$n$个符号。第1章中倍增映射的二进制形式@eq:orb-doubling-binary就是$\Sigma_2$上的移位，通过二进制数字来读；@sec:symb-markov对此作了精确说明。借助@prop:symb-cantor的同胚$h$，$\Sigma_2$上的移位变成康托集上的映射$g$，它在$[0, \frac13]$上是$g(x) = 3x$，在$[\frac23, 1]$上是$g(x) = 3x - 2$，如@fig:symb-shift所示。事实上，$h(\sigma(s)) = 3 h(s) - 2 s_0$。

::: figure fig:symb-shift {fig=n10-symb-shift panels=2 width=1.0}
序列上和康托尔集上的移位。(a) 序列$s = 10110010\ldots$及其像$\sigma(s) = 0110010\ldots$：每个符号向左移动一位，第一个符号丢失。(b) 借助@prop:symb-cantor的同胚$h$，$\sigma$变成康托尔集$C$上的$g(x) = 3x \bmod 1$，画在$C$第四阶段的$16$个区间上。在$C \cap [0, \frac13]$上它是$y = 3x$，在$C \cap [\frac23, 1]$上它是$y = 3x - 2$。第三阶段的每个区间是第四阶段两个区间的像，所以$g$是二对一的。
:::

::: theorem thm:symb-shift (移位)
1. 对所有$s, t \in \Sigma_N$，$d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$。特别地，$\sigma$是连续的。
2. 移位把$\Sigma_N$映到自身，每个点恰好有$N$个原像。它把每个满足$n \ge 2$的柱集$[w_0 w_1 \ldots w_{n-1}]$映到$[w_1 \ldots w_{n-1}]$上，并把每个柱集$[w_0]$映到$\Sigma_N$上。
3. 每个$n \ge 1$恰好有$N^n$个点$s$满足$\sigma^n(s) = s$。
4. $\sigma$的周期点在$\Sigma_N$中是稠密的。
5. 如果$s \ne t$，则对某个$n \ge 0$有$d(\sigma^n(s), \sigma^n(t)) \ge 1$。
:::

::: proof
对于第1部分，
$$ d(\sigma(s), \sigma(t)) = \sum_{i \ge 0} \frac{\delta(s_{i+1}, t_{i+1})}{2^i} = 2 \sum_{i \ge 1} \frac{\delta(s_i, t_i)}{2^i} \le 2\, d(s, t) . $$
对于第3部分，$\sigma^n(s) = s$的意思是：对所有$i$，$s_{i + n} = s_i$都成立。那么$s$就是词$s_0 \ldots s_{n-1}$无限重复，即$s = \overline{s_0 \ldots s_{n-1}}$，而$N^n$个词中的每一个都给出这样一个点。对于第4部分，设$s \in \Sigma_N$和$n \ge 1$。点$t = \overline{s_0 \ldots s_{n-1}}$是周期的，并且属于$[s_0 \ldots s_{n-1}]$，所以由@prop:symb-cylinders得$d(s, t) \le 2^{-(n-1)}$。第2部分和第5部分是@exr:symb-shift-proof。
:::

第5部分说明，两条不同的轨道会分开一个固定的距离，这种性质叫做扩张性。第1部分说明，它们每走一步最多分开因子$2$。$[s_0 \ldots s_{n-1}]$中的点在$k < n$步内彼此相距不超过$2^{-(n-1-k)}$，之后它们可以处于任何位置。这就是第1章中倍增映射的敏感依赖性的符号形式。

由第3部分及@eq:orb-divisor-sum可知，关于$\Sigma_2$的全移位具有$P_1 = 2$、$P_2 = 2$、$P_3 = 6$、$P_4 = 12$个素周期为$1, 2, 3, 4$的点。两个不动点是$\overline{0}$和$\overline{1}$，素周期为$2$的点是$\overline{01}$和$\overline{10}$，它们构成一个轨道。一般地$P_n = \sum_{d \mid n} \mu_M(n/d) N^d$，其莫比乌斯函数为$\mu_M$。

## 一个稠密轨道

序列每次出现词$w$时，它的轨道就访问柱集$[w]$。所以，每个词都出现的序列具有稠密轨道。

::: proposition prop:symb-dense-orbit (一个稠密轨道)
设$s^*$是这样一个序列：先列出所有长度为$1$的词，再列出所有长度为$2$的词，然后列出所有长度为$3$的词，依此类推，每种长度都按字典序排列。对于$N = 2$，
$$ s^* = 0\, 1\, 00\, 01\, 10\, 11\, 000\, 001\, 010\, \ldots . $$
$s^*$ 在 $\sigma$ 作用下的轨道在 $\Sigma_N$ 中是稠密的。
:::

::: proof
设$U$是$\Sigma_N$中的非空开集。由@prop:symb-cylinders知，它包含一个柱集$[w]$。词$w$在$s^*$中从某个位置$k$开始出现。那么$\sigma^k(s^*)$以$w$开头，所以$\sigma^k(s^*) \in U$。
:::

每一个词都以更长词的一部分形式在$s^*$中无限次出现。因此，$s^*$的轨道会无限多次访问每一个开集。

## 双向移位

移位删除第一个符号，因此它忘记了过去。用整个$\mathbb{Z}$作下标的序列则保留过去。设$\Sigma_N^{\mathbb{Z}}$是所有双侧序列$s = \ldots s_{-2} s_{-1} . s_0 s_1 s_2 \ldots$的集合，其中点标记位置$0$，距离为
$$ d(s, t) = \sum_{i \in \mathbb{Z}} \frac{\delta(s_i, t_i)}{2^{|i|}} . $$
现在，柱集固定从$-n$到$n$各位置上的符号。**双向移位**是映射$\sigma(s)_i = s_{i+1}$，它把点向右移动一位。

::: proposition prop:symb-two-sided (双向移位)
空间$\Sigma_N^{\mathbb{Z}}$是紧致的、完全不连通且没有孤立点。双向移位是它的一个同胚，它恰好有$N^n$个具有$\sigma^n(s) = s$的点，其周期点是稠密的，并且存在稠密轨道。
:::

::: proof
@prop:symb-cantor和@prop:symb-cylinders的证明可以沿用，只需把$i < n$换成$|i| \le n$。双向移位是双射，其逆映射为$\sigma^{-1}(s)_i = s_{i-1}$。与@thm:symb-shift的第1部分一样，$d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$和$d(\sigma^{-1}(s), \sigma^{-1}(t)) \le 2\, d(s, t)$，所以两个映射都是连续的。满足$\sigma^n(s) = s$的点在两个方向上都重复块$s_0 \ldots s_{n-1}$。对于稠密性，重复块$s_{-n} \ldots s_{n}$。对于稠密轨道，在位置$i \ge 0$处放@prop:symb-dense-orbit的序列$s^*$，在位置$i < 0$处放$0$。
:::

单侧移位不是一一对应的，因此尽管它与双侧移位有相同数目的周期点，它与双侧移位不共轭。第9章会在平面上的一个映射中找到双侧移位，即斯梅尔的马蹄。

::: check chk:symb-shift
1. 列出满足$\sigma^3(s) = s$的点$s \in \Sigma_2$，并把它们按轨道分组。
2. 求$s = \overline{0}$在$\Sigma_3$的移位下的三个原像。
3. 对于@prop:symb-dense-orbit中满足$N = 2$的序列$s^*$，$\sigma^k(s^*)$首次进入柱集$[11]$的位置$k$是多少？
:::
