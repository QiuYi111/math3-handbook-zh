---
title: Dudley不等式
---

**链式**方法的做法是：从某个固定点出发，沿着越来越细的网，用链接逐步到达一个点；每个尺度各用一次并集界。@fig:chn-chain展示了一个例子，图中画的是各网中离该点最近的点。

::: figure fig:chn-chain {fig=p8-chn-chain width=1.0 panels=4}
设$t$是平面内某集合中的一点（十字），图中有该集合的四个网，半径从左到右逐个减半。大圆点是网中离$t$最近的点，圆的半径等于该网的半径。多边形把这些点依次连接；每个网取的点都在这类点中，直到当前这个网。
:::

::: theorem thm:chn-dudley (Dudley不等式) {lean="none: Mathlib has no entropy bound for a process; the tie is planned"}
设$(X_t)_{t \in T}$是中心化的过程，关于$d$具有亚高斯增量，常数为$K$。则
$$ \mathbb{E} \sup_{t \in T} X_t \le 8 K \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon \le 8 K \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-dudley}
若@eq:chn-exponential成立，则$8K$可被$4 \sqrt2$替代。
:::

这个不等式称为**Dudley不等式**，对$(0, \infty)$的积分称为**熵积分**，因为$\log N(T, d, \varepsilon)$称为$T$的度量熵。当$\varepsilon > \Delta(T)$时，一个点就是一个网，所以被积函数为$0$。只有很小的$\varepsilon$会使积分发散。@fig:chn-integral展示了布朗运动的情形。

::: figure fig:chn-integral {fig=p8-chn-integral width=1.0 panels=2}
函数$\sqrt{\log N(\varepsilon)}$，其中$[0, 1]$，距离为$\sqrt{\lvert s - t \rvert}$。(a) 熵积分是各阶梯下方的面积。(b) 和$\sum_{k \ge 1} 2^{-k} \sqrt{\log N(2^{-k})}$是灰色矩形面积的2倍，这些矩形位于阶梯下方。靠近$\varepsilon = 0$的部分略去，(b) 中画出的是前四个矩形。
:::

证明思路是计数。网$k$的每个点都在网$k - 1$中指定一个固定的父点。因此链接的条数等于网$k$的点数，其长度约为$2^{-k} \Delta(T)$。

::: proof
设$\Delta = \Delta(T)$。若$\Delta = 0$，则$X_t$中任意两个都几乎必然相等。因此，每个有限集上的最大值期望为$0$，两边都是$0$。若第一个积分无穷，则无需再证。于是设$0 < \Delta < \infty$，或$\Delta = \infty$且积分有限。第二种情形不可能：积分有限意味着对某个$\varepsilon > 0$，$N(T, d, \varepsilon)$有限，从而$T$有界。

*网。* 令$\varepsilon_k = 2^{-k} \Delta$，并令$N_k = N(T, d, \varepsilon_k)$，其中$k \ge 1$。这些数有限，因为积分有限。设$T_k \subseteq T$为含$N_k$个点的网：每个$t \in T$到$T_k$中某点的距离小于$\varepsilon_k$。令$T_0 = \{t_0\}$，其中$t_0 \in T$任取。每个$t \in T$到$t_0$的距离至多为$\varepsilon_0 = \Delta$。对$k \ge 1$，为每个$s \in T_k$选一个父点$\pi_k(s) \in T_{k-1}$，使得$d(s, \pi_k(s)) \le \varepsilon_{k-1}$。

*链。* 设有 限集$F \subseteq T$，且$m \ge 1$。对$t \in F$，取$t_m \in T_m$使$d(t, t_m) < \varepsilon_m$，并令$t_{k-1} = \pi_k(t_k)$，其中$k = m, \ldots, 1$。链终止于$t_0$，并且
$$ X_t - X_{t_0} = ( X_t - X_{t_m} ) + \sum_{k=1}^m ( X_{t_k} - X_{t_{k-1}} ) \le \max_{s \in F} ( X_s - X_{s_m} ) + \sum_{k=1}^m \max_{s \in T_k} ( X_s - X_{\pi_k(s)} ) . $$
右边与$t$无关。先对$t \in F$取最大值，再取期望。由$\mathbb{E} X_{t_0} = 0$，@eq:chn-links给出
$$ \mathbb{E} \max_{t \in F} X_t \le 2 K \varepsilon_m \sqrt{\log \lvert F \rvert} + \sum_{k=1}^m 2 K \varepsilon_{k-1} \sqrt{\log N_k} . $$ {#eq:chn-chain-sum}
令$m \to \infty$，其中$F$固定。第一项趋于$0$。当$\varepsilon_{k-1} = 2 \varepsilon_k$时，对$F$取上确界得到
$$ \mathbb{E} \sup_{t \in T} X_t \le 4 K \sum_{k=1}^\infty 2^{-k} \Delta \sqrt{\log N(T, d, 2^{-k} \Delta)} . $$ {#eq:chn-dudley-sum}

*从和到积分。* 有$\varepsilon_k = 2 (\varepsilon_k - \varepsilon_{k+1})$，且当$\varepsilon \le \varepsilon_k$时有$N(T, d, \varepsilon) \ge N_k$。所以
$$ \varepsilon_k \sqrt{\log N_k} \le 2 \int_{\varepsilon_{k+1}}^{\varepsilon_k} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$
$k \ge 1$的区间覆盖$(0, \Delta/2]$，对$k$求和得@eq:chn-dudley。在@eq:chn-exponential下，@eq:chn-chain-sum中的因子$2K$为$\sqrt2$，最后的因子为$4 \sqrt 2$。
:::

和@eq:chn-dudley-sum与积分（@exr:chn-sum-integral）同阶。对有限集，当$\varepsilon_m$小于最小正距离时就可以停止：此时$d(s, s_m) = 0$，且@eq:chn-chain-sum的第一项为$0$。@fig:chn-levels展示了有限集的所有链接。

::: figure fig:chn-levels {fig=p8-chn-levels width=1.0 panels=3}
平面内$200$个点的全部链接。网$k$（圆点）的每个点都与网$k - 1$中的父点相连，其中$k = 1, 2, 3$。链接的数量增加，长度减小。
:::

::: example ex:chn-brownian ($[0, 1]$上的布朗运动)
对于$d(s, t) = \sqrt{\lvert s - t \rvert}$，半径为$\varepsilon$的开球是其圆心周围长度为$2 \varepsilon^2$、不含端点的区间。因此$N$个球覆盖$[0, 1]$，当且仅当$2 N \varepsilon^2 > 1$；且
$$ N([0, 1], d, \varepsilon) = \Big\lfloor \frac{1}{2 \varepsilon^2} \Big\rfloor + 1 . $$ {#eq:chn-line-cover}
对于$\varepsilon \to 0$，其阶为$\varepsilon^{-2}$，其对数增长极慢，因此积分有限：$\int_0^{1/2} \sqrt{\log N} \, d\varepsilon = 0.794$且$\int_0^\infty \sqrt{\log N} \, d\varepsilon = 0.966$。乘以因子$4\sqrt2$，得$\mathbb{E} \max_{t \le 1} B_t \le 4.49$。真实值为$0.798$。
:::

::: example ex:chn-sphere (球面)
$\mathbb{R}^n$的单位球面直径为$2$，且由@prop:rmn-volume可得$N(S^{n-1}, \varepsilon) \le (1 + 2/\varepsilon)^n$。对于$X_t = \langle g, t \rangle$或$X_t = \sum_i \varepsilon_i t_i$，定理给出
$$ \mathbb{E} \sup_{t \in S^{n-1}} X_t \le 4 \sqrt2 \, \sqrt n \int_0^1 \sqrt{\log(1 + 2/\varepsilon)} \, d\varepsilon = 7.65 \sqrt n . $$
对于符号向量，上确界恰好是$\lvert (\varepsilon_1, \ldots, \varepsilon_n) \rvert = \sqrt n$；对于高斯向量，其均值介于$\sqrt{n - 1}$和$\sqrt n$之间。因此每个维度上的阶都是对的。

@ex:chn-processes中第四个过程的集合$S^{n-1} \times S^{m-1}$直径为$4$，用半径$\varepsilon$的球覆盖只需至多$(1 + 4/\varepsilon)^{m + n}$个球。因此$\mathbb{E} \lVert A \rVert \le C K \sqrt{m + n}$。
:::

证明在集合的所有部分都使用相同的半径 $\varepsilon_k$。对于某些集合，损失超过一个常数因子（@prop:chn-gap）。

::: check chk:chn-dudley
1. 设$T$是含$M \ge 2$个点的有限集，所有点间距离都等于$1$。计算熵积分。
2. 哪一步证明使用了$\mathbb{E} X_t = 0$？
3. 设 $X_t = g_t/\sqrt2$ 对于 $t \in \mathbb{N}$，其中 $g_t$ 为独立的标准高斯变量。求典范度量、熵积分及 $\mathbb{E} \sup_t X_t$。
:::
