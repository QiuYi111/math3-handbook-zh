---
title: 大数字
---

在$\pi$的前$430$位数字中，最大的是$436$。其次是$a_{431} = 20776$。如果这些数字相互独立，那么Borel和Cantelli的两个引理会说明哪些界$b_n$会被越过无穷多次。它们并不独立，因此需要@eq:gkm-quasi来帮忙。

::: theorem thm:gkm-borel-bernstein (Borel 和 Bernstein 的定理)
设$b_1, b_2, \dots \ge 1$为实数。

1. 若$\sum \frac{1}{b_n} < \infty$，则对几乎每个$x$，只有有限多个$n$满足$a_n(x) \ge b_n$。
2. 若$\sum \frac{1}{b_n} = \infty$，则对几乎每个$x$，有无穷多个$n$满足$a_n(x) \ge b_n$。
:::

::: proof
集合$\{ x : a_1(x) \ge b \}$是$(0, \frac{1}{\lceil b \rceil}]$去掉点$1$，且当$b \ge 1$时$b \le \lceil b \rceil \le 2b$。因此它的长度介于$\frac{1}{2b}$与$\frac1b$之间。设$I$为秩为$n - 1$的区间。我们有$a_n(x) = a_1(G^{n-1}x)$，所以由@eq:gkm-quasi得到
$$ \frac{1}{4 b_n} \, m(I) \le m(I \cap \{ a_n \ge b_n \}) \le \frac{2}{b_n} \, m(I) . $$ {#eq:gkm-large}
对$n = 1$也成立。

1. 将右半部分对所有 $I$ 求和：$m \{ a_n \ge b_n \} \le \frac{2}{b_n}$。现在使用博雷尔-坎托里利的第一个引理（@prop:mct-borel-cantelli）。
2. 对$M \le n$，令$A_n$为满足$x \in X$的集合，其中$a_j < b_j$对$M \le j \le n$成立，且$A_{M-1} = X$。集合$A_{n-1}$是秩为$n - 1$的区间的并，至多差一些有理点。根据@eq:gkm-large的左半部分
$$ m(A_n) \le \Big( 1 - \frac{1}{4 b_n} \Big) m(A_{n-1}) \le \exp \Big( - \sum_{j=M}^n \frac{1}{4 b_j} \Big) \to 0 . $$
因此对每个$M$，几乎每个$x$都有某个$n \ge M$满足$a_n \ge b_n$。对这些零测集关于$M$取并。
:::

例如，取$b_n = n \log n$或$b_n = n (\log n)^2$，其中$n \ge 3$。几乎每个$x$有无穷多次$a_n \ge n \log n$，而$a_n \ge n (\log n)^2$只有有限次。前$n$位数字中的最大值与$n$同阶：除以$\frac{n}{\log 2}$后满足极限分布（@exr:gkm-largest）。当$n = 431$时，这个单位是$622$，因此$20776$是$33$倍大。该分布使得到这样一个值或更大值的概率为$0.03$（@fig:gkm-large）。

::: figure fig:gkm-large {fig=n16-gkm-large width=0.75}
$\pi$的前$n$位数字中的最大值，在两种对数刻度下的图像，以及直线$\frac{n}{\log 2}$。台阶出现在$n = 2$、$4$、$307$和$431$处。
:::

## 分数逼近

由@eq:gkm-error可知，$x \in X$的每个渐近分数都满足$\lvert x - \frac{p_n}{q_n} \rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{q_n^2}$，且较大的数字给出较小的误差。因此需要将@thm:gkm-borel-bernstein的尺度$q_n$换为$n$，再用@thm:gkm-levy转换。结果是**Khinchin逼近定理**。

::: theorem thm:gkm-khinchin-approx (Khinchin 逼近定理)
设$\psi(1), \psi(2), \dots$为正数，考虑不等式
$$ \Big\lvert x - \frac pq \Big\rvert < \frac{\psi(q)}{q} . $$ {#eq:gkm-approx}

1. 若$\sum \psi(q) < \infty$，则对几乎每一个实数$x$，仅有有限多对$(p, q)$满足@eq:gkm-approx。
2. 若$\sum \psi(q) = \infty$，且$q \psi(q)$不增，则对几乎每个实数$x$，无穷多个分数$\frac pq$满足@eq:gkm-approx。
:::

::: proof
将$x$整体平移一个整数，仅改变$p$。因此设$x \in (0, 1)$。

1. 设$E_q$为满足@eq:gkm-approx的$x \in (0, 1)$的集合，其中存在某个$p$。那么与$qx$距离最小的整数$p$也满足条件，且$0 \le p \le q$。所以$m(E_q) \le (q + 1) \frac{2 \psi(q)}{q} \le 4 \psi(q)$。由@prop:mct-borel-cantelli，几乎每个$x$只属于有限多个$E_q$。对每个$q$，只有有限多个$p$是可能的。
2. 设$\phi(q) = q \psi(q)$，其不增加。则$\psi(q)$也不增加。因此，压缩判别法（@prop:ser-condensation）得出$\sum_j \phi(2^j) = \sum_j 2^j \psi(2^j) = \infty$。由于$\phi(2^{2n}) + \phi(2^{2n+1}) \le 2 \phi(4^n)$，故$\sum_n \phi(4^n) = \infty$也成立。设$b_{n+1} = \max(1, 1 / \phi(4^n))$。则$\sum \frac{1}{b_{n+1}} = \sum \min(1, \phi(4^n)) = \infty$。由@thm:gkm-borel-bernstein可知，几乎每一个$x$对无穷多个$n$都有$a_{n+1} \ge b_{n+1}$。由@thm:gkm-levy可知，它对所有足够大的$n$也有$q_n \le 4^n$，因为$\frac{\pi^2}{12 \log 2} < \log 4$。对于这样的$x$和$n$，我们得到$a_{n+1} \ge \frac{1}{\phi(4^n)} \ge \frac{1}{\phi(q_n)}$，而@eq:gkm-error给出
$$ \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{a_{n+1} q_n^2} \le \frac{\phi(q_n)}{q_n^2} = \frac{\psi(q_n)}{q_n} . $$
渐近分数是互不相同的分数，因此有无穷多个。
:::

取$\psi(q) = \frac{1}{q \log q}$时，对$q \ge 2$级数发散；取$\frac{1}{q (\log q)^2}$时，级数收敛。

若对所有$q$都有$q \psi(q) \le \frac12$，则@eq:gkm-approx的所有解都是渐近分数。这就是下一个引理，6.8节也需要用到它。

::: lemma lem:gkm-legendre (勒让德判别法)
设$x \in X$，并设$p$和$q \ge 1$为满足$\lvert x - \frac pq \rvert < \frac{1}{2 q^2}$的整数。则$\frac pq$是$x$的渐近分数。
:::

::: proof
假设$\frac pq$不是渐近分数。由于$q_0 = 1$和$q_n \to \infty$，存在$n \ge 0$使$q_n \le q < q_{n+1}$。由@prop:gkm-convergents中的行列式为$\pm 1$，存在整数$u$和$v$使$p = u p_n + v p_{n+1}$和$q = u q_n + v q_{n+1}$。

我们有$v \ne 0$，因为$\frac pq \ne \frac{p_n}{q_n}$。如果$u = 0$，或者如果$u$和$v$同号，则$q \ge q_{n+1}$。因此$u$和$v$异号，$q_n x - p_n$和$q_{n+1} x - p_{n+1}$也异号。所以$qx - p = u (q_n x - p_n) + v (q_{n+1} x - p_{n+1})$中两项同号，并且
$$ \lvert q_n x - p_n \rvert \le \lvert q x - p \rvert < \frac{1}{2q} . $$
整数$p q_n - p_n q$不等于$0$。所以$\frac{1}{q q_n} \le \lvert \frac pq - \frac{p_n}{q_n} \rvert < \frac{1}{2 q^2} + \frac{1}{2 q q_n}$。于是$q < q_n$，矛盾。
:::

::: check chk:gkm-borel-bernstein
1. $a_n \ge n^2$对几乎每一个$x$是否无穷多次成立？$a_n \ge 10^6$呢？
2. 给出一个来自@eq:gkm-large的随机$x$满足$a_{10} \ge 100$的概率界限。
3. 对于哪些$s > 0$，几乎每一个$x$都有无穷多个分母为$\lvert x - \frac pq \rvert < q^{-s}$的分数？
:::
