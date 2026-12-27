---
title: 答案与解法
---

## 自我检测

::: answer chk:slaw-random-series
1. $\operatorname{Var}(\varepsilon_k / k^a) = k^{-2a}$，且$\sum_k k^{-2a}$有限当且仅当$2a > 1$，即$a > \frac12$。
2. $\mathbb{E}[X_k] = 0$和$\operatorname{Var}(X_k) = \mathbb{E}[X_k^2] = 2^{2k} \cdot 2^{-k} = 2^k$，因此方差相加得到$\infty$。但$\sum_k \mathbb{P}(X_k \ne 0) = \sum_k 2^{-k} = 1 < \infty$，所以根据@thm:borel-cantelli-first，几乎必然地只有有限个$X_k$不是$0$。级数几乎必然收敛，正如@ex:slaw-rare-terms所确认的那样。
3. 尾变量不会因为有限项的改变而改变。当$\varepsilon_1$变号时，和$S$会改变$2$，因此它不是尾变量。级数收敛这一事件不会因有限项的改变而改变。此外，由@thm:indep-kolmogorov-01可知，尾变量几乎必然为常数，而$S$的方差为$\pi^2/6$。
:::

::: answer chk:slaw-maximal
1. 前两个符号一致的概率为$\frac12$，此时$|S_2| = 2$。否则$S_2 = 0$，且$|S_4| = 2$当且仅当符号$3$和$4$一致，其概率为$\frac12$。因此概率为$\frac12 + \frac14 = \frac34$。柯尔莫哥洛夫上界为$4 / 2^2 = 1$。
2. 由独立性得$\mathbb{E}[S_k \mathbf{1}_{A_k} (S_n - S_k)] = \mathbb{E}[S_k \mathbf{1}_{A_k}] \, \mathbb{E}[S_n - S_k]$，依据是@thm:indep-grouping。均值$0$使第二个因子为$0$，并在最后得到$\mathbb{E}[S_n^2] = \operatorname{Var}(S_n)$。
3. 这里 $|X_k| \le c = 1$、$\lambda = 4$ 和 $\operatorname{Var}(S_{100}) = 100$，因此上界是 $(4 + 1)^2 / 100 = \frac14$。
:::

::: answer chk:slaw-variance-series
1. 方差分别为$1/(n \log^2 n)$和$1/(n \log n)$。由积分判别法，第一个级数收敛，第二个级数发散，因为$\int dx / (x \log^2 x) = -1/\log x$和$\int dx / (x \log x) = \log \log x$。由@prop:slaw-rademacher知，第一个级数几乎必然收敛，第二个级数几乎必然发散。
2. 对$\mathbb{P}(|S_n - S_m| > \varepsilon)$的界只分别控制每个$n$。它给出的是依概率收敛，而不是几乎每条路径的收敛：路径可能在趋于无穷的时刻离开这个带。最大不等式同时控制从$m$到$n$之间的所有$k$，由此得到路径的柯西性质。
3. 把$X_n = 1/n + Z_n$写成$Z_n = X_n - 1/n$的形式。$Z_n$相互独立，均值为$0$，方差满足$\sum_n \operatorname{Var}(Z_n) = \sum_n 1/n^2 < \infty$，因此$\sum_n Z_n$几乎必然收敛。由于$\sum_n 1/n = \infty$，级数$\sum_n X_n$几乎必然发散到$\infty$。
:::

::: answer chk:slaw-three-series
1. 取 $c = 1$。（i）$\sum_n \mathbb{P}(X_n > 1) = \sum_n e^{-n^2} < \infty$。（ii）$0 \le \mathbb{E}[Y_n] \le \mathbb{E}[X_n] = 1/n^2$。（iii）$\operatorname{Var}(Y_n) \le \mathbb{E}[X_n^2] = 2/n^4$。三项都收敛，因此 $\sum_n X_n$ 几乎必然收敛。直接地：$X_n$ 为非负数，且由 @prop:mct-series 得 $\mathbb{E}[\sum_n X_n] = \sum_n 1/n^2 < \infty$，因此 $\sum_n X_n < \infty$ 几乎必然成立。
2. $\mathbb{P}(|X_n| > 2) \le \mathbb{P}(|X_n| > 1)$，因此$c = 2$的级数（i）不超过$c = 1$的级数（i）。
3. 取 $c = \frac12$。则（i）为 $\sum_n 1/n^2 < \infty$，且 $Y_n = 0$，所以（ii）和（iii）为 $0$。级数几乎必然收敛。由引理：$\sum_n \mathbb{P}(X_n \ne 0) < \infty$，所以由 @thm:borel-cantelli-first可知仅有有限项不是 $0$。
:::

::: answer chk:slaw-kolmogorov
1. $\sum_n (-1)^n / n$收敛，因此$\frac1n \sum_{k \le n} (-1)^k \to 0$。这一点可以直接看出：这个和是$0$或$-1$。
2. 是的。$\sum_n \operatorname{Var}(X_n) / n^2 = \sum_n n^{-3/2} < \infty$，因此可以用@thm:slaw-kolmogorov。
3. 步骤2对固定的水平$c$仍然成立：方差至多为$c^2$。步骤1则不成立。除非$|X_1| \le c$几乎必然成立，否则$\sum_n \mathbb{P}(|X_n| > c) = \infty$，于是$X_n \ne Y_n$发生无穷多次。$X_k - Y_k$的平均值不趋于$0$，要求出它的极限，需要关于无界变量$X_k \mathbf{1}\{|X_k| > c\}$的强大数定律，而这正是我们要证明的。取水平$n$可使$\sum_n \mathbb{P}(|X_n| > n) \le \mathbb{E}[|X_1|]$有限。
:::

::: answer chk:slaw-converse
1. $\mathbb{E}[X] = \sum_k 2^k \cdot 2^{-k} = \infty$，且$X \ge 0$，所以$S_n / n \to \infty$几乎必然成立。
2. $\mathbb{E}[|X|] = \int_0^\infty \mathbb{P}(|X| > x) \, dx = 1 + \int_1^\infty dx / x = \infty$。由@thm:slaw-converse知$\limsup_n |S_n| / n = \infty$，所以$S_n / n$没有有限极限。它也不趋于$\infty$或$-\infty$。事件$\{S_n / n \to \infty\}$在有限项重排下不变，因此由@thm:indep-hewitt-savage知其概率为$0$或$1$。由对称性，它与$\{S_n / n \to -\infty\}$的概率相同，且这两个事件互不相交。因此两者的概率都是$0$。
3. 要使@thm:borel-cantelli-second成立，事件$A_n = \{|X_n| > C n\}$必须相互独立。同分布给出$\mathbb{P}(A_n) = \mathbb{P}(Y > n)$。
:::

::: answer chk:slaw-uses
1. 平均间隔是$10$分钟，$1000$小时等于$60000$分钟。由@prop:slaw-renewal可知，大约有$60000 / 10 = 6000$辆公交车到达。
2. 需要左极限。在原子位于$0$时，网格点$x_j$可能为$0$，而对$x$的上界略低于$x_j$使用了$F_n(x_j-)$。对于$x < 0$在$0$附近的值$F_n(x)$不受$F_n(0)$控制，其中包含该原子。
3. $H = \frac12 \log_2 2 + \frac14 \log_2 4 + \frac14 \log_2 4 = \frac12 + \frac12 + \frac12 = 1.5$比特/字母。
:::

## 练习题

::: solution exr:slaw-two-variances
1. 各项相互独立，均值为$0$，因此$\operatorname{Var}(S_n) = \sum_{k \le n} 1/k^2$和$\operatorname{Var}(T_n) = \sum_{k \le n} 1/k$。当$n = 100$时，它们分别为$1.6350$和$5.1874$。
2. $\operatorname{Var}(S_n) \to \pi^2/6 = 1.6449$，而$\operatorname{Var}(T_n) \to \infty$像$\log n$一样增长。在@fig:slaw-opening中，(a) 图的路径保持有界，而 (b) 图的路径越散越开。
:::

::: solution exr:slaw-maximal-five
1. 对于$\lambda = 2$：若前两个符号一致，则$|S_2| = 2$。否则$S_2 = 0$，若符号$3$和$4$一致，路径在第$4$步达到$\pm 2$。若二者不一致，则$S_4 = 0$，且$|S_5| = 1$。因此概率为$\frac12 + \frac14 = \frac34$。对于$\lambda = 3$：由于$S_k$与$k$奇偶性相同，路径首次达到$\pm 3$是在$k = 3$或$k = 5$。在$k = 3$时，这要求三个符号相同，概率为$\frac14$。否则，路径在$k = 4$时必在$\pm 2$，然后向外走一步。满足$|S_4| = 2$但尚未达到$\pm 3$的路径，是四个符号中有三个相同、但前三个不全相同的路径，在$16$条路径中有$6$条。它们中有一半向外走，因此概率为$\frac14 + \frac{6}{16} \cdot \frac12 = \frac{7}{16} = 0.4375$。
2. 上界为$5/\lambda^2$：对$\lambda = 2$，$\frac54$，这没给出任何信息；对$\lambda = 3$，$\frac59 = 0.556$，而实际值是$0.4375$。
:::

::: solution exr:slaw-power-06
$\sum_n \operatorname{Var}(\varepsilon_n / n^{0.6}) = \sum_n n^{-1.2} < \infty$，所以由@thm:slaw-variance-series知$\sum_n \varepsilon_n / n^{0.6}$几乎必然收敛。对于$n^{0.4}$，有$\sum_n n^{-0.8} = \infty$，所以由@prop:slaw-rademacher知该级数几乎必然发散。
:::

::: solution exr:slaw-uniform-power
该级数几乎必然收敛当且仅当$a > \frac12$。取$c = 1$。则$|X_n| \le n^{-a} \le 1$，所以$Y_n = X_n$，于是（i）为$0$。该分布对称，所以（ii）为$0$。对于（iii），$\operatorname{Var}(X_n) = \frac13 n^{-2a}$，且$\sum_n n^{-2a}$收敛当且仅当$a > \frac12$。由@thm:slaw-three-series知，该级数在$a > \frac12$时几乎必然收敛，在$a \le \frac12$时几乎必然发散。
:::

::: solution exr:slaw-biased-signs
1. $\mathbb{E}[X_n] = n^{-a} \big( \frac12 (1 + n^{-b}) - \frac12 (1 - n^{-b}) \big) = n^{-a-b}$，且$\operatorname{Var}(X_n) = n^{-2a} - n^{-2a-2b} = n^{-2a}(1 - n^{-2b})$。
2. 取$c = 1$。因为$|X_n| \le 1$，所以（i）是$0$且$Y_n = X_n$。级数（ii）是$\sum_n n^{-a-b}$，它收敛当且仅当$a + b > 1$。对于$n \ge 2$，$1 - 2^{-2b} \le 1 - n^{-2b} \le 1$，所以（iii）收敛当且仅当$\sum_n n^{-2a}$收敛，即$a > \frac12$。由@thm:slaw-three-series，该级数几乎必然收敛当且仅当两者都成立。
3. 当$a = 0.6$时，级数收敛当且仅当$b > 0.4$。
:::

::: solution exr:slaw-kronecker-weights
1. 在@lem:slaw-kronecker中取$b_n = n$，它递增到$\infty$。
2. 因为$1/\log(n+1) \to 0$，平均值趋于$0$，正如@lem:slaw-kronecker的证明中最后一步那样。但由积分判别法，$\sum_n 1/(n \log(n+1))$发散，因为$\int dx / (x \log x) = \log \log x$。
3. 取$x_1 = 1$和$x_n = 0$（$n \ge 2$）。则$\sum_n x_n / b_n = 1$收敛，且对所有$n$都有$\sum_{k \le n} x_k = 1$。证明用$b_n \to \infty$使前$K$项的权重$b_K / b_n$很小。
:::

::: solution exr:slaw-renewal-exponential
1. $N_t \ge n$表示第$n$次替换在时刻$t$之前发生，即$T_1 + \cdots + T_n \le t$。该和服从形状参数为$n$的伽马分布，分部积分给出
$$ \mathbb{P}(T_1 + \cdots + T_n \le t) = 1 - \sum_{j < n} e^{-t} \frac{t^j}{j!} . $$
所以$\mathbb{P}(N_t = n) = \mathbb{P}(N_t \ge n) - \mathbb{P}(N_t \ge n + 1) = e^{-t} t^n / n!$，即均值为$t$的泊松分布。
2. $\mathbb{E}[N_t / t] = 1$，且$\operatorname{Var}(N_t / t) = t / t^2 = 1/t$。在$t = 10^2, \ldots, 10^5$处，标准差分别为$0.1$、$0.032$、$0.01$和$0.0032$。模拟的偏差$0.2$、$0.054$、$0.019$和$0.002$大致是这个量级：约为$2$、$1.7$、$1.9$和$0.6$个标准差。
3. 由@prop:slaw-infinite-mean，$S_n / n \to \infty$几乎必然成立。如同@prop:slaw-renewal的证明中一样，$S_{N_t} \le t$，所以当$N_t \to \infty$时，$t / N_t \ge S_{N_t} / N_t \to \infty$。若$N_t$保持有界，则立即得到$N_t / t \to 0$。
:::

::: solution exr:slaw-not-necessary
1. $\mathbb{E}[X_n] = n^2 \cdot \frac{1}{2n^2} - n^2 \cdot \frac{1}{2n^2} = 0$，且$\operatorname{Var}(X_n) = n^4 \cdot \frac{1}{n^2} = n^2$。所以$\sum_n \operatorname{Var}(X_n) / n^2 = \sum_n 1 = \infty$。
2. $\sum_n \mathbb{P}(X_n \ne 0) = \sum_n 1/n^2 < \infty$，所以由@thm:borel-cantelli-first，几乎必然只有有限个$X_n$不是$0$。那么当$n$很大时，$S_n$是常数，从而$S_n / n \to 0$。
:::

::: solution exr:slaw-cauchy-median
1. 设$F$为柯西分布函数。其密度在$0$处为正，因此$F(\varepsilon) > \frac12$。由指示变量的强大数定律，满足$X_k \le \varepsilon$的$X_k$（$k \le n$）所占的比例几乎必然趋于$F(\varepsilon)$，所以当$n$很大时，这个比例大于$\frac12$。若$M_n > \varepsilon$，则至少一半的取值不小于$M_n > \varepsilon$，且超过一半的取值不超过$\varepsilon$。这两个集合互不相交，这是不可能的。所以当$n$很大时，$M_n \le \varepsilon$。
2. 同理，当$n$很大时$M_n \ge -\varepsilon$，因为$F(-\varepsilon) < \frac12$。取$\varepsilon = 1/j$（$j = 1, 2, \ldots$）。证明只用到：对每个$\varepsilon > 0$，有$F(-\varepsilon) < \frac12 < F(\varepsilon)$，而这一点成立，因为密度在$0$附近为正，且分布是对称的。
:::

::: solution exr:slaw-st-petersburg
1. 当$X \le 2^m$时$\min(X, 2^m) = X$，否则为$2^m$。所以
$$ \mathbb{E}[\min(X, 2^m)] = \sum_{k \le m} 2^k \cdot 2^{-k} + 2^m \, \mathbb{P}(X > 2^m) = m + 2^m \cdot 2^{-m} = m + 1 . $$
2. 对@prop:slaw-infinite-mean的证明用$M = 2^m$，得到$\liminf_n S_n / n \ge \mathbb{E}[\min(X_1, 2^m)] = m + 1$几乎必然成立。
3. 玩$n$局后的净收益是$S_n - n f = n (S_n / n - f)$。选取$m$，使$m + 1 > f + 1$。则当$n$很大时$S_n / n - f > 1$，所以当$n$很大时，净收益至少为$n$。
:::

::: solution exr:slaw-hajek-renyi
1. 设$\sigma_k^2 = \operatorname{Var}(X_k)$，于是$\mathbb{E}[S_k^2] = \sum_{i \le k} \sigma_i^2$。设
$$ Z = \sum_{k=m}^{n-1} (c_k^2 - c_{k+1}^2) S_k^2 + c_n^2 S_n^2 \ge 0 . $$
$\sigma_i^2$在$\mathbb{E}[Z]$中的系数：对$i \le m$为$c_m^2$，对$m < i \le n$为$c_i^2$，因为求和相消。所以$\mathbb{E}[Z]$等于右边乘以$\lambda^2$。设$\tau$为第一个满足$c_j |S_j| \ge \lambda$的$j \in \{m, \ldots, n\}$，并令$A_j = \{\tau = j\}$。如同@thm:slaw-maximal的证明中一样，对$k \ge j$有$\mathbb{E}[S_k^2 \mathbf{1}_{A_j}] \ge \mathbb{E}[S_j^2 \mathbf{1}_{A_j}]$。因为$c_k^2 - c_{k+1}^2 \ge 0$，
$$ \mathbb{E}[Z \mathbf{1}_{A_j}] \ge \Big( \sum_{k=j}^{n-1} (c_k^2 - c_{k+1}^2) + c_n^2 \Big) \mathbb{E}[S_j^2 \mathbf{1}_{A_j}] = c_j^2 \, \mathbb{E}[S_j^2 \mathbf{1}_{A_j}] \ge \lambda^2 \, \mathbb{P}(A_j) . $$
对$j$求和：$\mathbb{E}[Z] \ge \lambda^2 \, \mathbb{P}(\max_{m \le k \le n} c_k |S_k| \ge \lambda)$。
2. 取$c_k = 1$和$m = 1$时，右边是$\sum_{k \le n} \sigma_k^2 / \lambda^2 = \operatorname{Var}(S_n) / \lambda^2$。
3. 把它用于$X_k - \mathbb{E}[X_k]$，取$c_k = 1/k$，并令$n \to \infty$：
$$ \mathbb{P}\Big( \sup_{k \ge m} \frac{|S_k|}{k} \ge \lambda \Big) \le \frac{1}{\lambda^2} \Big( \frac{1}{m^2} \sum_{k \le m} \sigma_k^2 + \sum_{k > m} \frac{\sigma_k^2}{k^2} \Big) . $$
当$m \to \infty$时，第二项趋于$0$。对于第一项，固定$K < m$。则$\frac{1}{m^2} \sum_{k \le m} \sigma_k^2 \le \frac{1}{m^2} \sum_{k \le K} \sigma_k^2 + \sum_{k > K} \sigma_k^2 / k^2$，当$K$小时它很小，随后再让$m$变大。所以当$m \to \infty$时，概率趋于$0$。事件$\{\limsup_k |S_k| / k > \lambda\}$包含在每一个这样的事件中，所以对每个$\lambda > 0$，它的概率是$0$。
:::

::: solution exr:slaw-levy-equivalence
1. 设$S$为依概率的极限。选取$m_0$，使对所有$n \ge m_0$有$\mathbb{P}(|S_n - S| \ge \varepsilon/2) \le \varepsilon/2$。对于$m, n \ge m_0$，$\mathbb{P}(|S_n - S_m| \ge \varepsilon) \le \mathbb{P}(|S_n - S| \ge \varepsilon/2) + \mathbb{P}(|S_m - S| \ge \varepsilon/2) \le \varepsilon$。
2. 各项$X_{m+1}, \ldots, X_n$相互独立且对称，其部分和为$S_k - S_m$。由@prop:slaw-levy-inequality，$\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \varepsilon) \le 2 \, \mathbb{P}(|S_n - S_m| \ge \varepsilon) \le 2 \varepsilon$。
3. 设$n \to \infty$。这些事件递增，所以$\mathbb{P}(\sup_{k > m} |S_k - S_m| \ge \varepsilon) \le 2 \varepsilon$。设$W = \lim_m \sup_{k, l > m} |S_k - S_l|$。因为$|S_k - S_l| \le |S_k - S_m| + |S_l - S_m|$，我们对每个$\varepsilon > 0$得到$\mathbb{P}(W \ge 2\varepsilon) \le 2\varepsilon$。所以$W = 0$几乎必然成立，路径是柯西序列，且$S_n$几乎必然收敛。
:::

::: solution exr:slaw-marcinkiewicz
设$b_n = n^{1/p}$，并设$Y_n = X_n \mathbf{1}\{|X_n| \le b_n\}$。

第一步：由@prop:fub-tail-formula得$\sum_n \mathbb{P}(|X_n| > b_n) = \sum_n \mathbb{P}(|X_1|^p > n) \le \mathbb{E}[|X_1|^p] < \infty$。所以当$n$很大时$X_n = Y_n$，且$\frac{1}{b_n} \sum_{k \le n} (X_k - Y_k) \to 0$几乎必然成立。

第二步：对$y \ge 1$，有$\sum_{n \ge y} n^{-2/p} \le C y^{1 - 2/p}$，其中$C$是常数，因为$2/p > 1$。这里用到$p < 2$。所以，取$y = \max(|X_1|^p, 1)$，
$$ \sum_n \frac{\operatorname{Var}(Y_n)}{b_n^2} \le \mathbb{E}\Big[ X_1^2 \sum_{n \ge y} n^{-2/p} \Big] \le C \, \mathbb{E}\big[ X_1^2 \, y^{1 - 2/p} \big] \le C \, \mathbb{E}[|X_1|^p] + C . $$
由@thm:slaw-variance-series，$\sum_n (Y_n - \mathbb{E}[Y_n]) / b_n$几乎必然收敛。

第三步：因为$\mathbb{E}[X_1] = 0$，$|\mathbb{E}[Y_n]| = |\mathbb{E}[X_1 \mathbf{1}\{|X_1| > b_n\}]| \le \mathbb{E}[|X_1| \mathbf{1}\{|X_1|^p > n\}]$。对$y > 0$，$\sum_{n < y} n^{-1/p} \le y^{1 - 1/p} / (1 - 1/p)$，因为$1/p < 1$。这里用到$p > 1$。所以
$$ \sum_n \frac{|\mathbb{E}[Y_n]|}{b_n} \le \mathbb{E}\Big[ |X_1| \sum_{n < |X_1|^p} n^{-1/p} \Big] \le \frac{\mathbb{E}[|X_1|^p]}{1 - 1/p} < \infty . $$
所以$\sum_n Y_n / b_n$几乎必然收敛，由@lem:slaw-kronecker得到$\frac{1}{b_n} \sum_{k \le n} Y_k \to 0$。结合第一步，$S_n / n^{1/p} \to 0$几乎必然成立。
:::

::: solution exr:slaw-glivenko-free
1. 设$F^{-1}(u) = \inf\{x : F(x) \ge u\}$。因为$F$递增且右连续，$F^{-1}(u) \le x$当且仅当$u \le F(x)$。所以$\mathbb{P}(X_k \le x) = \mathbb{P}(U_k \le F(x)) = F(x)$。
2. 设$G_n$为$U_1, \ldots, U_n$的经验分布函数。由第1部分，$F_n(x) = G_n(F(x))$，所以$D_n = \sup_x |G_n(F(x)) - F(x)|$。因为$F$连续，$F(\mathbb{R})$包含$(0, 1)$。几乎必然没有任何$U_k$等于$0$或$1$，此时$|G_n(u) - u|$在$(0, 1)$上的上确界等于它在$[0, 1]$上的上确界。所以几乎必然地，$D_n$等于均匀样本的偏差，且其分布不依赖$F$。
3. 对于均匀分布，设$x \in [j/m, (j+1)/m]$。因为$G_n$和$x$递增，
$$ G_n(j/m) - j/m - 1/m \le G_n(x) - x \le G_n((j+1)/m) - (j+1)/m + 1/m . $$
所以$D_n \le \max_{j \le m} |G_n(j/m) - j/m| + 1/m$，由强大数定律，在$m + 1$个固定点上的最大值几乎必然趋于$0$。所以对每个$m$，$\limsup_n D_n \le 1/m$。由第2部分，这对每个连续的$F$都证明了结论。
:::

::: solution exr:slaw-kolmogorov-1928
本文对均值为$0$、方差有限的独立变量证明两个不等式：@thm:slaw-maximal的上界，以及@lem:slaw-lower-maximal的有界项的下界。借助它们，本文证明了三项级数定理：级数几乎必然收敛当且仅当@thm:slaw-three-series的三个级数都收敛，否则几乎必然发散。充分性与此处相同，是用Khinchin和Kolmogorov关于方差可和的级数的结果[@khinchinkolmogorov1925]得到的。

本章证明级数定理，即@thm:slaw-three-series。必要性部分先用独立副本做对称化，使级数（ii）不起作用，再用下极大不等式证明级数（iii）收敛。然后由@thm:slaw-variance-series得到级数（ii）。

对于1930年的注记[@kolmogorov1930]，令$Z_n = (X_n - \mathbb{E}[X_n]) / n$。各$Z_n$相互独立且中心化，并有$\sum_n \operatorname{Var}(Z_n) = \sum_n \operatorname{Var}(X_n) / n^2 < \infty$。所以由级数定理的充分性部分（@thm:slaw-variance-series），$\sum_n Z_n$几乎必然收敛。在每条收敛路径上，用@lem:slaw-kronecker和$b_n = n$可得$(S_n - \mathbb{E}[S_n]) / n \to 0$。这就是@thm:slaw-kolmogorov。
:::

::: solution exr:slaw-khinchin-1924
本文对伯努利试验证明：设每次试验成功的概率为$p$，$n$次试验中的成功次数为$m_n$，则$\limsup_n (m_n - np) / \sqrt{2 p (1 - p) n \log \log n} = 1$几乎必然成立。对于公平的符号，有$S_n = 2 m_n - n$，其中$p = \frac12$，而这就是@prop:slaw-lil，其中$\sigma^2 = 1$。

对于上半部分，令 $h(n) = \sqrt{2 n \log \log n}$，它在 $n \ge 3$ 上递增。先看尾部界：$\mathbb{E}[e^{t S_n}] = \cosh(t)^n \le e^{n t^2 / 2}$，因为 $\cosh t = \sum_j t^{2j}/(2j)! \le \sum_j t^{2j} / (2^j j!)$。对 $t = x/n$ 应用马尔可夫不等式，得 $\mathbb{P}(S_n \ge x) \le e^{-x^2/(2n)}$。

固定 $\varepsilon > 0$ 和 $1 < \theta < (1 + \varepsilon)^2$，并令 $n_k = \lfloor \theta^k \rfloor$。由 @prop:slaw-levy-inequality，
$$ \mathbb{P}\Big( \max_{n \le n_{k+1}} S_n \ge (1 + \varepsilon) h(n_k) \Big) \le 2 \exp\Big( -\frac{(1 + \varepsilon)^2 n_k \log \log n_k}{n_{k+1}} \Big) . $$
自 $n_k / n_{k+1} \to 1/\theta$ 起，当 $k$ 足够大时，指数至少为 $\gamma \log \log n_k$；取某个 $\theta' > \theta$，满足 $(1+\varepsilon)^2 > \theta'$，指数为 $\gamma = (1 + \varepsilon)^2 / \theta' > 1$。因此上界至多为 $2 (\log n_k)^{-\gamma}$，其数量级为 $k^{-\gamma}$，且可求和。由 @thm:borel-cantelli-first，对足够大的 $k$，有 $\max_{n \le n_{k+1}} S_n < (1 + \varepsilon) h(n_k)$。对 $n_k \le n \le n_{k+1}$，这给出 $S_n < (1 + \varepsilon) h(n_k) \le (1 + \varepsilon) h(n)$。
:::

::: solution exr:slaw-table-compute
1. 程序输出三个级数（i）、（ii）和（iii）的结果：

| $b$ | $N$ | 级数 (i) | 级数 (ii) | 级数 (iii) |
| --- | --- | --- | --- | --- |
| $0.5$ | $10^3$ | $0.3220$ | $2.9906$ | $3.5838$ |
| $0.5$ | $10^6$ | $0.3225$ | $4.2404$ | $4.5241$ |
| $0.3$ | $10^3$ | $0.3220$ | $5.4560$ | $3.4937$ |
| $0.3$ | $10^6$ | $0.3225$ | $15.3845$ | $4.4328$ |

2. $n$ 仅在 $n \ge 2$ 时超过 $c = 1$，所以（i）是 $\sum_{n \ge 2} 1/(2n^2) = (\pi^2/6 - 1)/2 = 0.3225$。当 $n \ge 2$ 时，$\mathbb{E}[Y_n] = (1 - q_n) n^{-0.6} \cdot \frac12 n^{-b}$，数量级为 $\frac12 n^{-0.6-b}$。因此（ii）对 $b = 0.5$ 收敛，超出 $N$ 的尾项约为 $\int_N^\infty \frac12 x^{-1.1} \, dx = 5 N^{-0.1}$。在 $N = 10^3$ 处为 $2.51$，在 $N = 10^6$ 处为 $1.26$，两个估计给出的极限都是 $5.50$。当 $b = 0.3$ 时，各项数量级为 $\frac12 n^{-0.9}$，（ii）发散如 $5 N^{0.1}$，从 $N = 10^3$ 到 $N = 10^6$ 增长 $9.9$；程序显示 $9.93$。级数（iii）的项数量级为 $n^{-1.2}$，对两个 $b$ 都收敛。因此 $\sum_n X_n$ 在 $b = 0.5$ 时几乎必然收敛，在 $b = 0.3$ 时几乎必然发散。
3. $n = 10, 10^2, \ldots, 10^6$的路径：

| $b$ | 种子 | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0.5$ | $14$ | $1.350$ | $0.962$ | $2.314$ | $2.812$ | $3.550$ | $3.709$ |
| $0.5$ | $15$ | $3.116$ | $2.717$ | $4.906$ | $5.563$ | $5.572$ | $5.637$ |
| $0.5$ | $16$ | $0.801$ | $1.617$ | $2.129$ | $2.320$ | $2.632$ | $2.904$ |
| $0.3$ | $14$ | $2.220$ | $3.276$ | $6.098$ | $8.693$ | $12.206$ | $16.185$ |
| $0.3$ | $15$ | $3.877$ | $4.384$ | $7.840$ | $10.443$ | $13.282$ | $17.095$ |
| $0.3$ | $16$ | $2.120$ | $3.735$ | $5.503$ | $7.738$ | $10.801$ | $14.881$ |

对于 $b = 0.5$，步长缩小，剩余的漂移是（ii）的尾部 $1.26$。对于 $b = 0.3$，靠近末端时，路径每乘以一个因子 $10$ 就增长约 $4$，并跟随级数（ii），后者在 $10^6$ 处为 $15.38$。稀有值 $X_n = n$ 只出现几次，由 @thm:borel-cantelli-first 可得，它们会改变一条路径，但不改变其趋势。
:::

::: solution exr:slaw-lean
```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} {m : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hint : Integrable (fun ω ↦ X 0 ω ^ 2) μ)
    (hindep : iIndepFun X μ) (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) :
    ∀ᵐ ω ∂μ, Tendsto (fun n : ℕ ↦ (n : ℝ)⁻¹ • ∑ i ∈ range n, X i ω ^ 2) atTop
      (𝓝 μ[fun ω ↦ X 0 ω ^ 2]) := by
  have hsq : iIndepFun (fun i ω ↦ X i ω ^ 2) μ :=
    hindep.comp (fun _ x ↦ x ^ 2) (fun _ ↦ measurable_id.pow_const 2)
  exact strong_law_ae (fun i ω ↦ X i ω ^ 2) hint
    (fun i j hij ↦ hsq.indepFun hij)
    (fun i ↦ (hident i).comp (measurable_id.pow_const 2))
```

平方是 $X_i$ 与可测映射 $x \mapsto x^2$ 的复合。`iIndepFun.comp` 保持相互独立，而 `iIndepFun.indepFun` 给出 `strong_law_ae` 所需的两两独立。`IdentDistrib.comp` 表明每个 $X_i^2$ 的分布与 $X_0^2$ 相同。Mathlib 中的强大数定律是 Etemadi 形式（@thm:fub-strong-law），它只需要两两独立。
:::
