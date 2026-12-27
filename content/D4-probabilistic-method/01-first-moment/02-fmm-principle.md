---
title: 第一矩原理
---

@thm:fmm-erdos-tournament的证明有一种本书反复使用的模式。我们选取一个随机对象，统计它的坏特征个数，并证明这个数的均值小于1。

## 计数及其平均值

设$A_1, \dots, A_m$是概率空间中的事件，$X = \mathbf{1}_{A_1} + \dots + \mathbf{1}_{A_m}$是其中发生的事件个数。每个指示变量的均值都是$\mathbb{E}\,\mathbf{1}_{A_i} = \mathbb{P}(A_i)$。由期望的线性性（在有限空间上，见@thm:linearity-expectation和@thm:linearity-expectation-finite），
$$
\mathbb{E} X = \mathbb{P}(A_1) + \dots + \mathbb{P}(A_m).
$$ {#eq:fmm-mean-count}
这对任何事件都成立，无论是否独立，而且始终不需要用到$X$的分布律。

有限空间上的随机变量既会取到不小于其均值的值，也会取到不大于其均值的值（@prop:dp-first-moment）。在任何概率空间中，只要$\mathbb{E} X$存在，同样成立。对计数值有更精确的形式。计数值只取$\{0, 1, 2, \dots\}$中的值，所以$X > 0$意味着$X \ge 1$，而马尔可夫不等式（@thm:markov-inequality）给出
$$
\mathbb{P}(X > 0) = \mathbb{P}(X \ge 1) \le \mathbb{E} X.
$$ {#eq:fmm-first-moment}
所以如果$\mathbb{E} X < 1$，那么$\mathbb{P}(X = 0) > 0$，并且某种结果中事件$A_i$一个也不发生。对于发生的事件个数，并界（@thm:union-bound）就是@eq:fmm-first-moment。

::: remark rem:fmm-method
**第一矩法**用四步证明具有某性质的对象存在。第一步，选取一个对象组成的概率空间。第二步，把随机对象的坏特征个数写成指示变量之和$X$。第三步，用@eq:fmm-mean-count计算$\mathbb{E} X$。第四步，由$\mathbb{E} X < 1$推知有某个对象没有坏特征，或由$\mathbb{E} X \ge t$推知有某个对象至少有$t$个好特征。“第一”指第一矩$\mathbb{E} X$；第三章使用第二矩$\mathbb{E} X^2$。
:::

D1中的大割使用第二种形式：随机顶点集以概率$1/2$割开每条边，所以有某个集合至少割开一半的边（@prop:large-cut）。

## 单色团

用公平硬币把完全图$K_n$的每条边随机染成红色或蓝色。当4个顶点的6条边同色时，这4个顶点构成一个单色$K_4$，其概率为$2 \cdot 2^{-6} = 1/32$。设$X$为单色$K_4$的个数。由@eq:fmm-mean-count，
$$
\mathbb{E} X = \binom{n}{4} \frac{1}{32}.
$$
对$n = 17$，这就是$2380/32 = 74.375$。所以$K_{17}$的某种染色至多有74个单色$K_4$，而某种染色至少有75个。@fig:fmm-mean把这个均值与实际情况作了比较。

::: figure fig:fmm-mean {fig=d4-fmm-mean width=0.95}
$X$是$K_{17}$的染色中单色$K_4$的个数。（a）Paley染色，顶点为$0, \dots, 16$：当$i - j$是模17的非零平方时，边$\{i, j\}$为红色，否则为蓝色。它不含单色$K_4$。（b）2000次随机染色（numpy种子为2）中$X$的分布律，均值$\mathbb{E} X = 74.375$用虚线表示。样本中没有$X = 0$的染色。
:::

差距很大。由于$R(4,4) = 18$，Paley染色存在，但在2000次随机染色（numpy种子为2）的样本中，单色$K_4$最少仍有31个。要证明$X$可以等于零，均值必须低于1，而这里对每个$n \ge 7$，均值都高于1。

## 拉姆齐数

Ramsey数$R(k,k)$是最小的$n$，使得$K_n$的边的每种红蓝染色都含有一个单色$K_k$。Erdős通过计数染色方案（@thm:erdos-lower-bound）证明了$R(k,k) > 2^{k/2}$，其中$k \ge 3$；D1则用随机图给出了同样的证明（@prop:dp-random-graph）。这是第一矩法：在$K_n$的随机染色中，单色$k$-集合的均值个数为
$$
\mathbb{E} X = \binom{n}{k} 2^{1 - \binom{k}{2}},
$$ {#eq:fmm-ramsey-mean}
而$\mathbb{E} X < 1$给出一种不含单色$K_k$的染色，所以$R(k,k) > n$。D1用$n^k/k!$界定了$\binom{n}{k}$的界，随后舍弃了因子$k!$。对$k!$作更好的估计会得到更多。

::: proposition prop:fmm-ramsey-sharper (一个更精确的拉姆齐界）{lean="none: 由Stirling型估计得到的 `C(n, k` 的渐近界)`; the proof is long, and Ramsey numbers are not in Mathlib"}
设$k \ge 2$。则对每个满足以下条件的整数$n$，都有$R(k,k) > n$。
$$
n \le 2^{-1/k} \frac{k \, 2^{k/2}}{e \sqrt{2}}.
$$
因此，当$k \to \infty$时，$R(k,k) > (1 + o(1)) \, k \, 2^{k/2} / (e \sqrt{2})$。
:::

::: proof
首先，对$k \ge 1$有$k! > (k/e)^k$，因为$e^k = \sum_{j \ge 0} k^j/j!$大于其项$k^k/k!$。

若$n < k$，则$K_n$不含$K_k$，且$R(k,k) > n$。设$n \ge k$。在$K_n$的随机染色中，单色$k$-集合的均值个数为@eq:fmm-ramsey-mean。利用$\binom{n}{k} \le n^k/k!$和$k! > (k/e)^k$，
$$
\binom{n}{k} 2^{1 - \binom{k}{2}} < 2 \left(\frac{e n}{k}\right)^k 2^{-k(k-1)/2} = 2 \left(\frac{e n \, 2^{-(k-1)/2}}{k}\right)^k.
$$
关于$n$的界说明$e n \, 2^{-(k-1)/2}/k \le 2^{-1/k}$，所以右边至多为$2 \cdot 2^{-1} = 1$。因此均值小于1，由@eq:fmm-first-moment，$K_n$有某种染色不含单色$K_k$。所以$R(k,k) > n$。

这样的$n$中最大的是$2^{-1/k} k 2^{k/2}/(e\sqrt 2)$的整数部分，它至少比这个数小1。由于$2^{-1/k} \to 1$，我们得到$R(k,k) > (1 + o(1)) k 2^{k/2}/(e\sqrt 2)$。
:::

曲线$k 2^{k/2}/(e\sqrt 2)$是$2^{k/2}$的$k/(e\sqrt 2) \approx 0.26 k$倍，因此当$k \ge 4$时，曲线位于$2^{k/2}$上方，该命题从$k = 5$起超越了 Erdős 的界限。@fig:fmm-ramsey比较了这些界限。精确均值@eq:fmm-ramsey-mean比该命题略好：当$\mathbb{E} X < 1$时，使$n$最大的$6$、$11$、$17$、$27$分别是$k = 4, 5, 6, 7$对应的值，以及$k = 20$对应的$5817$。

::: figure fig:fmm-ramsey {fig=d4-fmm-ramsey width=0.85}
在以 2 为底的对数尺度上，$k = 3, \dots, 20$时$R(k,k)$的界。实心点表示满足$\binom{n}{k} 2^{1 - \binom{k}{2}} < 1$的最大$n$。它们沿着命题@prop:fmm-ramsey-sharper的曲线$k 2^{k/2}/(e\sqrt 2)$，位于虚线$2^{k/2}$的上方。最上面的曲线是定理@thm:ramsey-upper-bound的界$\binom{2k-2}{k-1}$。空心圆点表示$k = 3, 4$时的$R(k,k) - 1$，以及$k = 5$时的已知范围。
:::

已知的值为$R(3,3) = 6$和$R(4,4) = 18$，以及$43 \le R(5,5) \le 46$。第 2 章通过删除坏团得到因子$\sqrt 2$，第 5 章利用局部引理[@spencer1977]得到因子 2。

::: check chk:fmm-principle
1. 设$X$是$\{1, \dots, n\}$的一个随机排列的不动点个数。$\mathbb{E} X$是多少？
2. 计数$X$满足$\mathbb{E} X = 0.3$。关于$\mathbb{P}(X = 0)$，@eq:fmm-first-moment说明了什么？
3. 随机给$K_5$的边着色时，单色三角形的平均个数是多少？这能证明$R(3,3) > 5$吗？
:::
