---
title: 答案与解法
---

## 自我检测

::: answer chk:indep-generators
1. 是的。$\mathbb{P}(X \text{ even}) = \frac12$和$\mathbb{P}(X + Y = 7) = \frac16$，以及三个结果$(2, 5)$、$(4, 3)$、$(6, 1)$给出$\mathbb{P}(\text{both}) = \frac{3}{36} = \frac12 \cdot \frac16$。这些σ-代数也是相互独立的。令$D = \{X + Y = 7\}$。对于每个事件$E = \{X \in B\}$，$D$中的恰好一个结果在每个$x \in B$上满足$X = x$，因此$\mathbb{P}(E \cap D) = \lvert B \rvert / 36 = \mathbb{P}(E) \cdot \frac16$。$D^c$、$\varnothing$和$\Omega$的乘积法则成立。
2. 证明利用 π-λ 定理将乘积法则从$\mathcal{P}_i$推广到$\sigma(\mathcal{P}_i)$，这需要一个 π-系统。对于@ex:indep-xor中的事件，类$\{E_1, E_2\}$和$\{E_3\}$是独立的，因为$\mathbb{P}(E_1 \cap E_3) = \mathbb{P}(E_2 \cap E_3) = \frac14$。但$E_1 \cap E_2$属于$\sigma(\{E_1, E_2\})$，且$\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac14 \cdot \frac12$。类$\{E_1, E_2\}$本身不是 π-系统。
3. 是的，由@thm:indep-grouping、$\sigma(X_2, X_4, \ldots)$和$\sigma(X_1, X_3, \ldots)$可知，它们相互独立。第一个和是关于$X_2, X_4, \ldots$的可测函数的极限，因此对第一个σ-代数而言是可测的，第二个和对第二个σ-代数而言也是可测的。
:::

::: answer chk:indep-products
1. 由@prop:indep-product-law及托内利定理，得$\mathbb{P}(X \le Y) = \int_0^\infty \int_x^\infty e^{-x} e^{-y} \, dy \, dx = \int_0^\infty e^{-2x} \, dx = \frac12$。这也可以从$(X, Y)$与$\mathbb{P}(X = Y) = 0$的对称性得出。
2. $XY = X^3 = X$，所以$\mathbb{E}[XY] = \mathbb{E}[X] = 0 = \mathbb{E}[X] \, \mathbb{E}[Y]$。但$\mathbb{P}(X = 0, Y = 1) = 0$，而$\mathbb{P}(X = 0) \, \mathbb{P}(Y = 1) = \frac13 \cdot \frac23$。
3. 是的，对角线上的点的第一个坐标在$\nu_2$下服从$[0, 1]$，因此$\nu_2$映射到$\nu_1$。该序列从$X_1$开始，在$[0, 1]$和$X_2 = X_1$上均匀分布。
:::

::: answer chk:indep-pairwise
1. 这里 $B_1 = 1$、$B_2 = 0$ 和 $B_3 = 1$。这些比特是 $Y_{\{1\}} = 1$、$Y_{\{2\}} = 0$、$Y_{\{1, 2\}} = 1$、$Y_{\{3\}} = 1$、$Y_{\{1, 3\}} = 0$、$Y_{\{2, 3\}} = 1$ 和 $Y_{\{1, 2, 3\}} = 0$。其中四个是 $1$。
2. 由@prop:indep-variance-pairwise、$\operatorname{Var}(\bar X_n) = \sigma^2 / n$及切比雪夫不等式得$\mathbb{P}(\lvert \bar X_n - \mu \rvert \ge \varepsilon) \le \sigma^2 / (n \varepsilon^2)$。
3. 掩码相同的两个顶点总是得到相同的颜色。它们之间的边永远不会被割开，因此割的平均值低于$m / 2$。$m / 2$的证明用到了一条边的两个比特相互独立，而这需要两个不同的集合。
:::

::: answer chk:indep-borel-cantelli
1. 是的，根据积分判别法，$\sum_{n \ge 2} 1/(n \log n)$的发散速度类似于$\log \log N$。这些事件相互独立，因此根据@thm:borel-cantelli-second，无穷多个事件会发生，其概率为$1$。
2. $N_n = n \mathbf{1}_A$，所以 $m_n = n/2$ 和 $\operatorname{Var}(N_n) = n^2 / 4$。比例 $\operatorname{Var}(N_n) / m_n^2$ 对每个 $n$ 都是 $1$，因此假设 $\operatorname{Var}(N_n) / m_n^2 \to 0$ 不成立。确实 $\mathbb{P}(\limsup_n A_n) = \mathbb{P}(A) = \frac12$。
3. $\log_2 10^9 \approx 29.9$，所以大约有$30$次正面。均值接近$\log_2 n - \frac23 \approx 29.2$。
:::

::: answer chk:indep-tail
1. $\{X_n > 0 \text{ for all } n\}$不是尾事件，因为它依赖于$X_1$。$\{X_n > 0 \text{ for all large } n\}$是尾事件。$\{\sup_n X_n < 1\}$不是尾事件，因为$X_1 = 2$使其失效。$\{\sum_n X_n^2 < \infty\}$是尾事件，因为有限项的变化不影响收敛性。
2. 每个事件 $\{X \in B\}$都是 $\{X_{n+1} \in B\}$，因此对每个 $n$，它属于 $\sigma(X_{n+1}, X_{n+2}, \ldots) = \sigma(X)$。所以 $\mathcal{T} = \sigma(X)$。不存在矛盾，因为 $X_n$并不独立，除非 $X$几乎必然为常数。
3. 对于每一个$k$，$\limsup_n A_n = \bigcap_{m \ge k} \bigcup_{n \ge m} A_n$，由于并集在$m$中递减。该事件属于$\sigma(\mathbf{1}_{A_k}, \mathbf{1}_{A_{k+1}}, \ldots)$，因此是独立指示变量的尾事件。由@thm:indep-kolmogorov-01可知，其概率为$0$或$1$。
:::

::: answer chk:indep-hewitt-savage
1. 第一个事件：不成立。取$S_n > 0$，当$100 \le n \le 149$，并且$S_{149} = 1$、$x_{150} = -1$、$x_{151} = +1$，从这之后各步均为$+1$。位置$100$之后唯一的零出现在$n = 150$。交换位置$150$和$151$后得到$S_{150} = 2$，该事件不成立。第二个事件：成立。一个有限置换只会移动有限个位置，对移动到的最大位置之后的所有$n$，它都不改变$S_n$。
2. 该定律是对称的，并不集中在$0$，因此由第3部分可知，$\limsup_n S_n = +\infty$和$\liminf_n S_n = -\infty$几乎必然成立。
3. 事件$A_n$依赖于位置$1, \ldots, n$。证明需要一个事件$A'_n$，它依赖于与这些位置不相交的块，从而使得$A_n$和$A'_n$相互独立。将整个块$1, \ldots, n$与$n + 1, \ldots, 2n$交换即可实现这一点。一个仅移动位置$1$的排列会使$A'_n$依赖于位置$2, \ldots, n$。
:::

::: answer chk:indep-uses
1. 这不是尾事件：改变$\varepsilon_1$会使和改变$2$。令$Z = \sum_n \varepsilon_n / n$。它的分布是对称的，所以$\mathbb{P}(Z \le 1) \ge \mathbb{P}(Z \le 0) \ge \frac12$。选取$k$，使$\sum_{n \le k} 1/n > 2$。前$k$个符号为$+$的概率是$2^{-k}$；余项$R_k = \sum_{n > k} \varepsilon_n / n$与它们独立且对称，所以$\mathbb{P}(R_k \ge 0) \ge \frac12$。在两个事件$Z > 2$上都成立，所以$\mathbb{P}(Z > 1) \ge 2^{-k-1} > 0$。
2. 如果$0$处的四条边都是闭的，事件就不成立，其余边无论怎样都一样。现在取这样的构型：从$(k, 0)$到$(k + 1, 0)$的边对$k \ge 1$是开的，其余所有边都是闭的。事件不成立，但把从$0$到$(1, 0)$的那条边打开后，事件成立。因此改变一条边就会改变事件，它不是尾事件。另外，对$p_c < p < 1$，其概率$\theta(p)$严格介于$0$和$1$之间，而尾事件的概率不可能如此。事件“存在无穷开簇”是尾事件。
3. 二进制数字序列 $D_1, D_2, \ldots$ 的尾 σ-代数为 $U$。正态性不依赖于有限个数字，且这些数字是相互独立的公平比特，因此其概率为 $0$ 或 $1$。博雷尔定理指出，它等于 $1$。
:::

## 练习题

::: solution exr:indep-two-events
1. 当两个事件中有一个是$\varnothing$或$\Omega$时，乘法法则显然成立。对于其他情况，$\mathbb{P}(A \cap B^c) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = \mathbb{P}(A)(1 - \mathbb{P}(B)) = \mathbb{P}(A) \, \mathbb{P}(B^c)$。把它用于$B$和$A$，得到$A^c \cap B$；再对$A^c \cap B^c$用两次。
2. 任意两个事件都满足$\mathbb{P}(E_i \cap E_j) = \frac14 = \mathbb{P}(E_i) \, \mathbb{P}(E_j)$，因此第1部分给出了这三组两两组合。这三个σ-代数不相互独立，因为$\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac18$。
:::

::: solution exr:indep-xor-family
1. 取种子$(B_1, B_2) = (0, 0), (1, 0), (0, 1), (1, 1)$，得到$(Y_{\{1\}}, Y_{\{2\}}, Y_{\{1,2\}}) = (0, 0, 0), (1, 0, 1), (0, 1, 1), (1, 1, 0)$。在任意两列中，四个数对各自恰好出现一次。
2. 把集合编码为从$1$到$7$的掩码。这些集合是$\{S, T, S \mathbin{\triangle} T\}$，其中第三个集合的掩码为$s \oplus t$。有序对$(S, T)$共有$7 \cdot 6$个，每组三个集合来自$6$个有序对，因此共有$7$组。它们是掩码$\{1, 2, 3\}$、$\{1, 4, 5\}$、$\{1, 6, 7\}$、$\{2, 4, 6\}$、$\{2, 5, 7\}$、$\{3, 4, 7\}$和$\{3, 5, 6\}$，即Fano平面的七条线。
3. 把掩码看作$\{0, 1\}^k$中的向量，加法模$2$。三个互不相同的非零掩码，若满足$u \ne s \oplus t$，则线性无关。映射$x \mapsto (Y_S, Y_T, Y_U)$是线性的，秩为$3$，因此满射到$\{0, 1\}^3$，每个值对应$2^{k-3}$个种子。所以这三个比特在$\{0, 1\}^3$上均匀分布，并且相互独立。
:::

::: solution exr:indep-tail-examples
1. 每个$\sigma(X_{n+1}, X_{n+2}, \ldots)$都是$\{\varnothing, \Omega\}$，所以尾σ-代数是平凡的。
2. $\mathcal{T} = \sigma(X)$，如@chk:indep-tail所述。
3. σ-代数$\sigma(X_{n+1}, X_{n+2}, \ldots)$由事件$\{X > m\}$（$m > n$）生成。其中的每个事件要么包含$\{X \le n + 1\}$，要么与它不相交。设$A$是尾事件。若对某个$n$，$A$与$\{X \le n\}$相交，则对每个$n' \ge n$，$A$都包含$\{X \le n'\}$，于是$A = \Omega$，因为$X$是有限的。否则$A = \varnothing$。所以尾σ-代数是平凡的。

第1部分中的常数是相互独立的。在第2部分中，$X_n$只有在$X$几乎必然为常数时才相互独立。在第3部分中，它们一般并不独立。若$\mathbb{P}(X \le 1) > 0$且$\mathbb{P}(X > 2) > 0$，则$\mathbb{P}(X_1 = 0, X_2 = 1) = \mathbb{P}(X \le 1, X > 2) = 0$，而$\mathbb{P}(X_1 = 0) \, \mathbb{P}(X_2 = 1) > 0$。所以平凡的尾σ-代数不能推出独立性：0-1律的逆命题不成立。
:::

::: hint exr:indep-tail-examples
在第3部分中，$\sigma(X_{n+1}, \ldots)$中的事件形如$\{X \in B\}$，其中$B$是集合$(0, n + 1]$、$(n + 1, n + 2]$、$(n + 2, n + 3]$等中若干个的并。
:::

::: solution exr:indep-joint-cdf
1. $\mathcal{P}_X = \{\{X \le x\} : x \in \mathbb{R}\} \cup \{\Omega\}$是一个π系统，因为$\{X \le x\} \cap \{X \le x'\} = \{X \le \min(x, x')\}$，并且它生成$\sigma(X)$。$Y$也同样如此。与$\Omega$的乘法法则显然成立，与其他事件的乘法法则就是假设。因此由@thm:indep-pi-system得到独立性。逆命题就是两个事件的乘法法则。
2. 若$X$和$Y$独立，则由@prop:indep-product-law知它们的联合分布为$\mu_X \otimes \mu_Y$。由Tonelli定理（@thm:fub-tonelli），该分布有密度$g(x) h(y)$，而同一分布的两个密度几乎处处相等。反之，若$f = g h$几乎处处成立，则Tonelli定理给出$\mathbb{P}(X \le x, Y \le y) = \int_{-\infty}^x g \cdot \int_{-\infty}^y h$，第1部分适用。
3. 不是。$F(x, y) = \min(x, y)$是$(U, U)$的分布函数，其中$U$在$[0, 1]$上均匀分布，因为$\mathbb{P}(U \le x, U \le y) = \min(x, y)$。它不是乘积：$F(\frac12, \frac12) = \frac12 \ne \frac14$。
:::

::: solution exr:indep-pairwise-variance
1. 有$\mathbb{E}[Z] = 1023 / 2 = 511.5$，以及$\operatorname{Var}(Z) = 1023 / 4 = 255.75$，即方差之和。
2. 该事件是$\lvert Z - 511.5 \rvert \ge 102.3$，所以由切比雪夫不等式，其概率至多为$255.75 / 102.3^2 \approx 0.0244$。
3. 与@ex:indep-sum-pairwise中一样，对种子$x = 0$有$Z = 0$，对其余$1023$个种子中的每一个有$Z = 2^{k-1} = 512$。所以$\mathbb{P}(Z = 0) = 2^{-10}$且$\mathbb{P}(Z = 512) = 1 - 2^{-10}$。由于$512 / 1023 \approx 0.5005$，只有$Z = 0$属于该事件，其精确概率为$2^{-10} \approx 0.000977$。这个上界是它的$25$倍。对于$1023$个相互独立的公平比特，二项分布给出约为$1.6 \cdot 10^{-10}$。
:::

::: solution exr:indep-positive-io
1. 设$\pi$是有限排列，$N$是它移动的最大位置。$x \circ \pi$与$x$的部分和在$n \ge N$时相同，所以对无穷多个$n$，$S_n > 0$在两者中要么都成立，要么都不成立。
2. 取$x = (-1, +1, -1, +1, \ldots)$，其部分和为$-1, 0, -1, 0, \ldots$，从不大于零。只改变第一步：$x' = (+1, +1, -1, +1, -1, \ldots)$的部分和为$1, 2, 1, 2, \ldots$，总是正的。尾事件属于$\sigma(X_2, X_3, \ldots)$，所以对某个集合$B$，它具有形式$\{(X_2, X_3, \ldots) \in B\}$，因此不能把$x$与$x'$分开。
3. 步长具有对称的分布，且不等于$0$，因此由@prop:indep-walk-return-01的第3部分，几乎必然有$\limsup_n S_n = +\infty$。所以概率为$1$。
:::

::: solution exr:indep-limsup-tail
1. 对每个$m$，$\limsup_n X_n = \limsup_{n \ge m} X_n$关于$\sigma(X_m, X_{m+1}, \ldots)$可测。至于均值，$S_n / n = S_{m-1} / n + (S_n - S_{m-1}) / n$，其中第一项趋于$0$，因为$S_{m-1}$有限。所以$\limsup_n S_n / n = \limsup_n (S_n - S_{m-1}) / n$，它关于$\sigma(X_m, X_{m+1}, \ldots)$可测。
2. 同样的证明成立，因为$S_{m-1} / \sqrt{n} \to 0$。
3. 取$X_1$为一个公平比特，并对$n \ge 2$取$X_n = 0$。于是$\limsup_n S_n = X_1$，而尾σ-代数是平凡的，所以$X_1$不是尾变量。一般地，有限排列对大的$n$不改变$S_n$，所以每个事件$\{\limsup_n S_n > a\}$都具有$\{X \in B\}$的形式，其中$B$是对称集，并且它是可交换的。
4. 对于独立同分布的步长，由@prop:indep-tail-constant，第1部分和第2部分中的变量几乎必然为常数。由@thm:indep-hewitt-savage，$\limsup_n S_n$几乎必然为常数，如同@prop:indep-walk-return-01中一样。
:::

::: solution exr:indep-max-cut
1. 设$\{a, b\}$为一条边。掩码$a + 1$和$b + 1$不同，且都在$1$与$2^k - 1$之间，所以由@prop:indep-xor，这两个比特是相互独立的公平比特，它们不同的概率为$\frac12$。割是这$m$条边的指示函数之和，所以它在均匀种子下的平均值为$m / 2$。种子在$2^k$个种子上均匀分布，因此这就是对所有种子取平均的精确值。
2. 顶点为$0, \ldots, 4$、边为$\{j, j + 1 \bmod 5\}$时，种子$0, \ldots, 7$给出割$0, 4, 2, 2, 2, 4, 2, 4$。它们的平均值为$20 / 8 = 2.5 = 5/2$。最好的是$4$。奇环没有包含全部$5$条边的割，因为颜色会沿环交替。所以$4$是最大割。
:::

::: solution exr:indep-radius-laws
1. 由尾部公式（@prop:fub-tail-formula），$\mathbb{E}[\log^+ \lvert X_1 \rvert] = \int_0^\infty \mathbb{P}(\lvert X_1 \rvert > e^u) \, du$。对柯西分布，$\mathbb{P}(\lvert X_1 \rvert > t) \le 2 / (\pi t)$，所以积分有限，且几乎必然有$R = 1$。
2. $\mathbb{E}[\log^+ \lvert X_1 \rvert] \ge \int_1^\infty \mathbb{P}(\lvert X_1 \rvert > e^u) \, du = \int_1^\infty \frac{du}{u} = \infty$，所以几乎必然有$R = 0$。
3. $\log^+ \lvert X_1 \rvert = 0$，且$X_1$几乎必然不等于$0$，所以几乎必然有$R = 1$。大多数系数为$0$，但有无穷多个为$1$。
:::

::: solution exr:indep-infinite-mean
1. 对$Y \ge 0$，有$\mathbb{E}[Y] \le \sum_{n \ge 0} \mathbb{P}(Y > n)$，因为$Y \le \sum_{n \ge 0} \mathbf{1}\{Y > n\}$。取$Y = \lvert X_1 \rvert / K$。则$\sum_{n \ge 0} \mathbb{P}(\lvert X_1 \rvert > Kn) = \infty$，且$X_n$同分布，所以$\sum_{n \ge 1} \mathbb{P}(\lvert X_n \rvert > Kn) = \infty$。
2. 事件$\{\lvert X_n \rvert > Kn\}$相互独立，所以由@thm:borel-cantelli-second，其中无穷多个发生，概率为$1$。于是几乎必然有$\limsup_n \lvert X_n \rvert / n \ge K$。取$K = 1, 2, \ldots$，再把这可数多个事件取交。
3. 在$S_n / n \to c$且$c$有限的事件上，提示给出$X_n / n \to c - c = 0$。由第2部分，该事件的概率为$0$。
:::

::: solution exr:indep-grouping-proof
1. 设$\mathcal{P}_k$为有限交集$A_{i_1} \cap \cdots \cap A_{i_r}$，其中$i_j \in I_k$与$A_{i_j} \in \mathcal{F}_{i_j}$互异。两个这样的集合的交集仍是其中之一，因为一个$\mathcal{F}_i$中的两个事件的交集仍属于$\mathcal{F}_i$。因此$\mathcal{P}_k$是一个π系统。它包含每个$\mathcal{F}_i$，且满足$i \in I_k$，并位于$\mathcal{G}_k$之内，故生成$\mathcal{G}_k$。对于互异的$k_1, \ldots, k_s$与$C_j \in \mathcal{P}_{k_j}$，$C_j$的索引集合互不相交，因为$I_k$彼此不相交。$\mathcal{F}_i$的独立性给出$\mathbb{P}(C_1 \cap \cdots \cap C_s)$等于所有$A_i$在$C_j$中的事件概率的乘积，即$\mathbb{P}(C_1) \cdots \mathbb{P}(C_s)$。现在@thm:indep-pi-system成立。
2. 取三个块$\{1, 2\}$、$\{3, 4, 5\}$和$\{6, 7, \ldots\}$。映射$\omega \mapsto (X_6(\omega), X_7(\omega), \ldots)$从$\sigma(X_6, X_7, \ldots)$到乘积σ-代数可测，所以$h(X_6, X_7, \ldots)$关于$\mathcal{G}_3$可测。同样，$f(X_1, X_2)$关于$\mathcal{G}_1$可测，$g(X_3, X_4, X_5)$关于$\mathcal{G}_2$可测。由第1部分得到独立性。
3. 取@ex:indep-xor中的比特$B_1$、$B_2$和$B_3 = B_1 \oplus B_2$，它们两两独立。块$\{1, 2\}$和$\{3\}$不交，但$B_3$是$(B_1, B_2)$的函数，且不是常数。所以$\sigma(B_1, B_2)$和$\sigma(B_3)$不独立。
:::

::: solution exr:indep-kochen-stone
1. 由柯西-施瓦茨不等式，$\mathbb{E}[Z]^2 = \mathbb{E}[Z \mathbf{1}\{Z > 0\}]^2 \le \mathbb{E}[Z^2] \, \mathbb{P}(Z > 0)$。
2. 固定$k$，并取$Z = N_n - N_{k-1}$，即满足$k \le j \le n$的$A_j$的个数。于是$\{Z > 0\} = \bigcup_{j=k}^n A_j$、$\mathbb{E}[Z] = m_n - m_{k-1}$、$0 \le Z \le N_n$可得$\mathbb{E}[Z^2] \le \mathbb{E}[N_n^2]$。所以
$$ \mathbb{P}\Big( \bigcup_{j \ge k} A_j \Big) \ge \frac{(m_n - m_{k-1})^2}{\mathbb{E}[N_n^2]} = \Big(1 - \frac{m_{k-1}}{m_n}\Big)^2 \frac{m_n^2}{\mathbb{E}[N_n^2]} $$
对每个$n \ge k$。由于$m_n \to \infty$，第一个因子趋于$1$，所以左边至少为$\limsup_n m_n^2 / \mathbb{E}[N_n^2]$。令$k \to \infty$：并集递减，交集为$\limsup_n A_n$。
3. $\mathbb{E}[N_n^2] = \operatorname{Var}(N_n) + m_n^2$，所以 $m_n^2 / \mathbb{E}[N_n^2] = 1 / (1 + \operatorname{Var}(N_n) / m_n^2) \to 1$。第二部分给出 $\mathbb{P}(\limsup_n A_n) = 1$。
:::

::: solution exr:indep-hewitt-savage-iid
1. 常量变量彼此独立，且与$X_1$无关。集合$B = \{x : x_n = 1 \text{ for some } n\}$是对称的，因此事件$\{X \in B\} = \{X_1 = 1\}$是可交换的，其概率为$\frac12$。这些变量没有相同的分布。
2. 证明利用了交换两块的排列$\pi$不改变序列的分布律。由此得到$\mathbb{P}(A \mathbin{\triangle} A'_n) = \mathbb{P}(A \mathbin{\triangle} A_n)$和$\mathbb{P}(A'_n) = \mathbb{P}(A_n)$。而在这里，交换把$X_1$移到位置$n + 1$，分布律发生了改变。
3. 有限置换只移动有限多个位置，因此对超过其最大移动位置的$n$，$S_n$保持不变，所以该事件是可交换的。根据@thm:indep-hewitt-savage，其概率为$0$或$1$。
:::

::: solution exr:indep-longest-run-biased
放置$\ell(n) = \log_{1/p} n$，使得$p^{\ell(n)} = 1/n$成立。固定$\varepsilon \in (0, 1)$。

上界。设事件$A_k$表示投掷$k, \ldots, k + r_k - 1$全为正面，且$r_k = \lceil (1 + \varepsilon) \ell(k) \rceil$。则$\mathbb{P}(A_k) = p^{r_k} \le k^{-(1 + \varepsilon)}$是一个有限和，因此由@thm:borel-cantelli-first可知，仅有有限个$A_k$发生。如同证明@prop:indep-longest-run一样，若对无穷多个$n$有$L_n \ge (1 + \varepsilon) \ell(n)$，则会出现无穷多个$A_k$。

下界。令$m = \lceil (1 - \varepsilon) \ell(n) \rceil$，把前$n$次抛掷分成$\lfloor n/m \rfloor$个长度为$m$的块。则$p^m \ge p \, n^{-(1 - \varepsilon)}$，并且
$$ \mathbb{P}(L_n < m) \le (1 - p^m)^{\lfloor n/m \rfloor} \le \exp\big( - p \, n^{-(1 - \varepsilon)} \lfloor n/m \rfloor \big) \le \exp\Big( - \frac{p \, n^{\varepsilon}}{2m} \Big) $$
当$n$很大时。由于$m$的增长与$\log n$同阶，这些界的和有限。由@thm:borel-cantelli-first，几乎必然对所有充分大的$n$都有$L_n \ge (1 - \varepsilon) \ell(n)$。取$\varepsilon = 1/j$，其中$j = 2, 3, \ldots$。
:::

::: solution exr:indep-grundbegriffe
附录给出了一个关于独立变量的函数 $f(x_1, x_2, \ldots)$ 的规律，使得在给定 $x_1, \ldots, x_n$ 的条件下，关于 $f$ 的事件的概率等于其无条件概率，对每个 $n$ 都成立。用本章的语言来说，该事件对每个 $n$ 都与 $\sigma(X_1, \ldots, X_n)$ 独立，结论是其概率为 $0$ 或 $1$。尾事件具有这一性质（由 @thm:indep-grouping 所保证），因此 @thm:indep-kolmogorov-01 是此类事件的一个例子。两个论证最终都以相同的方式结束：该事件与每一个依赖于有限多个变量的事件独立，因此由逼近或由 @thm:indep-pi-system 可得，它与自身独立，从而得到 $\mathbb{P}(A) = \mathbb{P}(A)^2$。

$\sum_n X_n$收敛的事件在有限项改变时不会发生变化，因此对每个$m$都属于$\sigma(X_{m+1}, X_{m+2}, \ldots)$。这是一个尾事件，其概率为$0$或$1$。
:::

::: solution exr:indep-hewitt-savage-1955
@thm:indep-hewitt-savage的证明通过将事件近似为有限个位置上的事件，并交换两个块来实现。这个简短的证明见于后来的教材，例如@durrett2019第4.1节。Hewitt 和 Savage 采用另一种方法，通过测度的凸集来论证。乘积空间上的对称分布构成一个凸集，其极值点恰好是乘积分布$\nu^{\mathbb{N}}$。设$A$为一个对称集合，且满足$0 < \nu^{\mathbb{N}}(A) < 1$。则在已知$A$和已知$A^c$条件下，$X$的分布都是对称的，且$\nu^{\mathbb{N}}$是这两个分布以权重$\nu^{\mathbb{N}}(A)$和$\nu^{\mathbb{N}}(A^c)$的混合。这两个分布不同，因此$\nu^{\mathbb{N}}$不是极值点，这与事实矛盾。所以0-1律来源于结构定理，而近似证明仅依赖独立性和所有项的同一分布。

对于二进制位，德·菲涅特定理（Hewitt 和 Savage 扩展了该定理）表述如下：若$X_1, X_2, \ldots$是交换的二进制位序列，则存在一个定义在$[0, 1]$上的概率律$\mu$，使得
$$ \mathbb{P}(X_1 = x_1, \ldots, X_n = x_n) = \int_0^1 \theta^{s} (1 - \theta)^{n - s} \, \mu(d\theta), \quad s = x_1 + \cdots + x_n , $$
对于每一个$n$和每一个$x \in \{0, 1\}^n$，该序列在给定随机参数$\Theta$时是独立同分布的，其分布为$\mu$。

若$X_n = B$，其中$B$是一个公平比特，则该序列可交换，且$\mu$把概率$\frac12$赋给$0$，把概率$\frac12$赋给$1$。集合$\{x : x_n = 1 \text{ for all } n\}$是对称的，其事件$\{B = 1\}$的概率为$\frac12$。在波利亚罐子中，初始有一个红球和一个黑球，每次抽出后加入一个与所抽颜色相同的球，此时$\mu$是均匀分布。红色抽取比例的极限不超过$\frac12$这一事件是可交换的，其概率为$\frac12$。因此，一个非独立同分布的可交换序列，可以具有概率严格介于$0$与$1$之间的可交换事件。
:::

::: solution exr:indep-longest-run-compute
测试`TestLongestRunCompute`对随机种子$2, \ldots, 11$给出$L_n - \log_2 n$的这些值。

| $n$ | 最小值 | 最大值 |
|---|---|---|
| $10^3$ | $-1.97$ | $1.03$ |
| $10^4$ | $-3.29$ | $3.71$ |
| $10^5$ | $-2.61$ | $3.39$ |
| $10^6$ | $-2.93$ | $5.07$ |
| $10^7$ | $-3.25$ | $8.75$ |

$10^7$处的最大值是种子$2$从@ex:indep-longest-run-numbers开始的连续$32$次正面。若不看它，最大值是$1.75$。精确均值为$\mathbb{E}[L_{1000}] = 9.3001$、$\mathbb{E}[L_{10^4}] = 12.6206$和$\mathbb{E}[L_{10^5}] = 15.9424$，与$\log_2 n - \frac23$相差$0.001$以内。

偏差不随$n$增长：除罕见的长连串外，$L_n - \log_2 n$的分布宽度保持不变，约为几个单位。因此$L_n / \log_2 n - 1$的量级为$1 / \log_2 n$，收敛很慢。在$n = 10^7$处，$2$的差异在比值中仍为$0.09$。
:::

::: solution exr:indep-lean
```lean
open MeasureTheory ProbabilityTheory Filter

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {m : ℕ → MeasurableSpace Ω} (h_le : ∀ n, m n ≤ m0) (h_indep : iIndep m μ)
    {t : Set Ω} (ht : MeasurableSet[limsup m atTop] t) :
    μ t = 0 ∨ μ t = 1 :=
  measure_eq_zero_or_one_of_indepSet_self
    ((indep_limsup_atTop_self h_le h_indep).indepSet_of_measurableSet ht ht)

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {s : ℕ → Set Ω} (hs : ∀ n, MeasurableSet (s n)) (h : iIndepSet s μ) :
    μ (limsup s atTop) = 0 ∨ μ (limsup s atTop) = 1 := by
  by_cases hsum : ∑' n, μ (s n) = ⊤
  · exact Or.inr (measure_limsup_eq_one hs h hsum)
  · exact Or.inl (measure_limsup_atTop_eq_zero hsum)
```

第一个证明是@thm:indep-kolmogorov-01的证明：`indep_limsup_atTop_self`说明尾σ-代数与自身独立，而`measure_eq_zero_or_one_of_indepSet_self`将$\mathbb{P}(A) = \mathbb{P}(A)^2$转化为两个值。Mathlib 中完整陈述为`measure_zero_or_one_of_measurableSet_limsup_atTop`。第二个证明使用博雷尔-坎特利两个引理，即`measure_limsup_atTop_eq_zero`和`measure_limsup_eq_one`，并根据概率和进行划分。通过第一个例子的证明需要$\limsup_n A_n$在事件尾σ-代数中可测，如@chk:indep-tail所示。
:::
