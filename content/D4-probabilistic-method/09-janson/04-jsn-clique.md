---
title: 团数的下尾
---

第 3 章求出了团数$\omega(G(n, 1/2))$的两个值。它对事件$\omega < k$给出的界只是$n$的一个幂。借助扩展形式，我们可以证明：略低于$k_0$的团不存在的概率的量级为$e^{-n^{2 - o(1)}}$。

## 回顾两个值

如同第3章所述，设$f(k) = \binom{n}{k} 2^{-\binom{k}{2}}$为$G(n, 1/2)$中大小为$k$的团的平均个数，设$k_0$为满足$f(k) \ge 1$的最大$k$。由@thm:smm-clique-two-point可知，对每个$k \in \{k_0 - 1, k_0\}$，团数以高概率落在$\{k, k + 1\}$中。由@prop:smm-clique-k0可知，$k_0 = 2 \log_2 n - O(\log_2 \log_2 n)$。@fig:jsn-clique展示了采样图的团数。

::: figure fig:jsn-clique {fig=d4-jsn-clique width=1}
采样图的团数$G(n, 1/2)$（种子 11），其中$k_0$处的竖条为蓝色。（a）$n = 50$，$1000$个图：$2$、$526$、$443$和$29$的$\omega = 6, 7, 8, 9$，且$k_0 = 8$。（b）$n = 100$，$400$个图：$4$、$310$和$86$的$\omega = 8, 9, 10$，且$k_0 = 9$。（c）$n = 200$，$100$个图：$2$、$94$和$4$的$\omega = 10, 11, 12$，且$k_0 = 11$。
:::

@lem:smm-clique-variance的证明用$2/f(k) + 4k^4/n$给出$\mathbb{P}(\omega < k)$的上界。$4k^4/n$这一项来自共享两个顶点的团对，当$k_0$变小时它不会变小。Janson 不等式在指数中补偿了这些团对。

## 尾部界限

::: theorem thm:jsn-clique-tail (团数的下尾) {lean="none: rests on thm:jsn-extended"}
对于所有足够大的 $n$，
$$ \mathbb{P}\big( \omega(G(n, 1/2)) < k_0 - 3 \big) \le \exp\Big( -\frac{n^2}{6 (2 \log_2 n + 1)^8} \Big) . $$ {#eq:jsn-clique-tail}
:::

::: proof
设$k = k_0 - 3$。设$\Omega$为顶点对的集合，设$R$为边的集合；对每个$k$元顶点集$S$，设$B_S$为$S$内部的顶点对集合。则$A_S$是“$S$构成团”这一事件，而$\omega < k$是“没有$A_S$发生”这一事件。两个集合$B_S$和$B_T$相交当且仅当$\lvert S \cap T \rvert \ge 2$。因此$\mu = f(k)$，且$\Delta$是@lem:smm-clique-variance证明中的和：
$$ \frac{\Delta}{\mu^2} = \sum_{i=2}^{k-1} h(i) , \qquad h(i) = \frac{\binom{k}{i} \binom{n - k}{k - i}}{\binom{n}{k}} \, 2^{\binom{i}{2}} . $$
由@prop:smm-clique-k0知，当$n$充分大时，有$\frac32 \log_2 n \le k < 2 \log_2 n + 1$和$2^{k} > n^2 / (32 \log_2^2 n)$。取充分大的$n$，使$k \ge \log_2 n \ge 8$也成立，且@lem:smm-clique-variance证明中的条件均满足。

首先给出$\mu$的下界。令$k \le j < k_0$。则$j + 1 \ge \log_2 n$且$2^j \ge 2^k$，所以由@eq:smm-clique-ratio得
$$ \frac{f(j)}{f(j + 1)} = \frac{(j + 1) \, 2^j}{n - j} > \frac{\log_2 n}{n} \cdot \frac{n^2}{32 \log_2^2 n} = \frac{n}{32 \log_2 n} . $$
由$f(k_0) \ge 1$，经过三次这样的步骤，得$\mu = f(k) > n^3 / (32768 \log_2^3 n)$。

接下来我们对 $\Delta / \mu^2$ 进行估计。@lem:smm-clique-variance 的证明表明，对于 $2 \le i \le k/2$，
$$ h(i) \le \frac{1}{i!} \Big( \frac{k^2 \, 2^{(i-1)/2}}{n - k} \Big)^i \le \frac{b^i}{i!} , \qquad b = 2 k^2 n^{-1/2} \le \frac12 . $$
由$n - k \ge n/2$可知，第一个界限得到$h(2) \le 4k^4/n^2$和$h(3) \le (64/6) \, k^6/n^3$。第二个界限得到$\sum_{i \ge 4} b^i / i! \le b^4 e^b / 24 \le b^4/12 = 4k^8 / (3n^2)$。由于$k^4 \ge 12$和$k^2 n \ge 32$，小的重叠部分最多贡献$2k^8/n^2$。同样的证明也对大的重叠部分$k/2 < i \le k - 1$给出了上界$1/f(k)$。由$k \ge \log_2 n \ge 8$得到$k^8 \ge 2^{15} \log_2^3 n$，因此$1/f(k) < 32768 \log_2^3 n / n^3 \le k^8/n^2$。故得$\Delta/\mu^2 \le 3k^8/n^2$。

现在 @eq:jsn-combined 得到 $\mathbb{P}(\omega < k) \le \exp\big( -\frac12 \min(\mu, \mu^2/\Delta) \big)$。这里 $\mu^2/\Delta \ge n^2/(3k^8)$，而且也 $\mu > n^3/(2^{15} \log_2^3 n) \ge n^2/(3k^8)$。因此概率至多为 $e^{-n^2/(6k^8)}$，且 $k < 2 \log_2 n + 1$ 给出 @eq:jsn-clique-tail。
:::

证明保持了第三章对大重叠的界限。由于$\Delta / \mu^2$出现在指数中，需要对小重叠进行更精细的计数。对于$k = k_0 - 3$，平均值$\mu$大于$n^3 / (32 \log_2 n)^3$，共享两个顶点的配对贡献了一个阶为$\mu^2 k^4 / n^2$的$\Delta$。因此$\mu^2 / \Delta$的阶为$n^2 / k^4$，证明在$i \ge 4$的界限中进一步损失了一个因子$k^4$。

@fig:jsn-tail比较了$n = 200$的各上界，其中$k_0 = 11$。对于$k \le 10$，有$\Delta \ge \mu$，所以扩展形式在那里给出 Janson 曲线。在$k = 8 = k_0 - 3$处给出$\mathbb{P}(\omega < 8) \le 10^{-2.46}$，而二阶矩只给出$10^{-1.05}$。

::: figure fig:jsn-tail {fig=d4-jsn-tail width=1}
$\log_{10} \mathbb{P}(\omega(G(200, 1/2)) < k)$关于$k = 5, \dots, 12$的上界。Janson 上界（蓝色）从$k = 12$处的$-0.009$降到$k = 5$处的$-21.25$，在虚线$k = 8 = k_0 - 3$处为$-2.46$。二阶矩上界$1/\mu + \Delta/\mu^2$（橙色）只降到$-1.99$，对$k \ge 11$它为$0$，此时$1/\mu + \Delta/\mu^2 \ge 1$。空心点是 Harris 下界，$k = 11$处为$-4.67$，$k = 12$处为$-0.036$；对$k \le 10$，它低于$-22$。
:::

## 独立数

$G(n, 1/2)$的补图仍是$G(n, 1/2)$，它把一张图的独立集对应到其补图的团。所以独立数$\alpha(G(n, 1/2))$与$\omega(G(n, 1/2))$同分布。

::: corollary cor:jsn-independence-number (G(n, 1/2) 的独立数) {lean="none: rests on thm:jsn-clique-tail"}
对于所有足够大的 $n$，
$$ \mathbb{P}\big( k_0 - 3 \le \alpha(G(n, 1/2)) \le k_0 + 1 \big) \ge 1 - n^{-1/2} - \exp\Big( -\frac{n^2}{6 (2 \log_2 n + 1)^8} \Big) . $$
特别地，$\alpha(G(n, 1/2)) < 2 \log_2 n + 2$以高概率成立。
:::

::: proof
由一阶矩，$\mathbb{P}(\alpha \ge k_0 + 2) \le f(k_0 + 2)$。@prop:smm-clique-k0的第1部分适用于$k_0 + 1 \ge \frac32 \log_2 n$，所以$f(k_0 + 2) \le n^{-1/2} f(k_0 + 1) < n^{-1/2}$。补图对应的是下侧，即@thm:jsn-clique-tail。最后的结论由$k_0 < 2 \log_2 n + 1$得到。
:::

上侧只有一个多项式界。大于$k_0$的团只需一个稀有集合，对它而言一阶矩是精确的。缺少一个团则需要大约$n^3$个集合全部失败，Janson 不等式表明这要不太可能得多。

::: check chk:jsn-clique
1. 对$n = 200$，@fig:jsn-tail中的程序在$k = 8$处得到$\Delta \ge \mu$。它在那里用的是哪种形式的界？
2. 证明$G(n, 1/2)$的补图与$G(n, 1/2)$同分布。
3. 在@thm:jsn-clique-tail的证明中，为何$k = k_0 - 3$会给出比$k = k_0$更大的$\mu$？
:::
