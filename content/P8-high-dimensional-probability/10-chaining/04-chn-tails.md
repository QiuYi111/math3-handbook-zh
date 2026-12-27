---
title: 上确界的尾部
---

链的每一节都有次高斯尾。因此可以用尾部的并集界代替均值估计。

::: theorem thm:chn-tails (上确界的尾部) {lean="none: it rests on chaining, which Mathlib does not have"}
设$(X_t)_{t \in T}$是可分过程，其关于$d$的增量为次高斯的，常数为$K$，且$I = \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$有限。则对每个$u \ge 0$，以概率至多$2 e^{-u^2}$为例外，
$$ \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 19 K \big( I + u \, \Delta(T) \big) . $$ {#eq:chn-tails}
:::

过程不必中心化，因为只用到它的增量。数$u$只出现在直径旁边：大偏差来自少数长链节。

思路：在第$k$级，允许链节比正常大$x_k$倍，而$x_k$随$k$缓慢增长。

::: proof
设$\Delta = \Delta(T)$。它是有限的，因为$I$有限。若$\Delta = 0$，则可数分离集的所有变量几乎必然相等，上确界为$0$。因此设$\Delta > 0$，并取@thm:chn-dudley的证明中的网$T_k$、数$\varepsilon_k$和$N_k$以及父节点$\pi_k$。

*好的事件。* 令
$$ x_k = \sqrt{\log N_k + k \log 2 + u^2} \qquad (k \ge 1) . $$
由@thm:sgv-equivalence，对每个$s \in T_k$有$\mathbb{P}(\lvert X_s - X_{\pi_k(s)} \rvert > K \varepsilon_{k-1} x_k) \le 2 e^{-x_k^2}$。第$k$层有$N_k$个链节。因此，某一层的某个链节超过此界的概率至多为
$$ \sum_{k=1}^\infty N_k \cdot 2 e^{-x_k^2} = 2 e^{-u^2} \sum_{k=1}^\infty 2^{-k} = 2 e^{-u^2} . $$
此后不再有链节超过此界。

*一条链的和。* 从$t_m \in T_m$到$t_0$的链，利用$\varepsilon_{k-1} = 2 \varepsilon_k$和$\sqrt{a + b + c} \le \sqrt a + \sqrt b + \sqrt c$，得到
$$ \lvert X_{t_m} - X_{t_0} \rvert \le 2K \sum_{k=1}^\infty \varepsilon_k x_k \le 2K \Big( \sum_{k=1}^\infty \varepsilon_k \sqrt{\log N_k} + \Delta \sqrt{\log 2} \sum_{k=1}^\infty 2^{-k} \sqrt k + u \Delta \Big) . $$
第一个和至多为$2I$，如在@thm:chn-dudley的证明中。第二个和是$1.347\ldots$。对$\varepsilon < \Delta/2$，半径为$\varepsilon$的一个球不能覆盖$T$，所以$I \ge \frac{\Delta}{2} \sqrt{\log 2}$。因此$\lvert X_{t_m} - X_{t_0} \rvert \le 2K ( 4.7 \, I + u \Delta )$。

*极限。* 设$D$为可数分离集，并设$t \in D$。对每个$m$，取$t_m \in T_m$满足$d(t, t_m) < \varepsilon_m$。则$\mathbb{P}(\lvert X_t - X_{t_m} \rvert > K \varepsilon_m m) \le 2 e^{-m^2}$。关于$m$的和有限，因此由@thm:borel-cantelli-first，$X_{t_m} \to X_t$几乎必然成立。这对所有$t \in D$同时成立。所以在好的事件上，除去概率至多为$0$的事件，对一切$t \in D$有$\lvert X_t - X_{t_0} \rvert \le 2K ( 4.7 \, I + u \Delta )$。对$s, t \in D$取此式，得$\lvert X_s - X_t \rvert \le K ( 18.8 \, I + 4 u \Delta )$。由可分性，在$T$上的上确界不会更大。
:::

若过程中心化，最大差的均值也可由@thm:chn-dudley推出。过程$(-X_t)$有相同的增量，且$\sup_{s,t} \lvert X_s - X_t \rvert = \sup_s X_s + \sup_t ( -X_t )$。所以
$$ \mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 16 K \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-two-point}

::: example ex:chn-matrix-tail (随机矩阵的范数)
对于@ex:chn-processes中的过程$X_{x,y} = \langle Ax, y \rangle$，积分至多为$C \sqrt{m + n}$，直径为$4$。由于$X_{-x,y} = -X_{x,y}$，最大差值为$2 \lVert A \rVert$。因此以概率至多$2 e^{-u^2}$为例外，
$$ \lVert A \rVert \le C K ( \sqrt m + \sqrt n + u ) . $$
这是@thm:rmn-upper再次出现，现在不再针对矩阵给出特殊论据。
:::

对于有限集$T$上的高斯过程，@thm:lsi-herbst在均值附近给出更尖锐的尾界：$\mathbb{P}(\max_t X_t \ge \mathbb{E} \max_t X_t + \sqrt2 \, \sigma u) \le e^{-u^2}$，其中$\sigma = \max_t \lVert X_t \rVert_{L^2}$。链式论证的常数较差，但不需要高斯分布。

::: check chk:chn-tails
1. 对于哪些$u$，@eq:chn-tails中的例外最多为$0.001$？
2. 在使用$x_k = \sqrt{\log N_k + u^2}$的证明中发生了什么错误？
3. 设$T$有两个点，两点间距离为$\Delta$。将@eq:chn-tails与@thm:sgv-equivalence的第一条陈述比较。
:::
