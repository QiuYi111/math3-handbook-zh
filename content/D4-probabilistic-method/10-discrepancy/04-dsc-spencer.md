---
title: 六个标准差
---

当$m = n$时，@thm:dsc-partial-coloring给十分之一的点着色，并使每个和保持在$\sqrt{n}$的阶。我们对剩余的点再次应用它，如此反复。各轮迅速缩小，所以各轮的上界之和有限，为$\sqrt{n}$的阶。

::: theorem thm:dsc-spencer (斯宾塞) {lean="none: rests on thm:dsc-partial-coloring"}
设$m \ge n \ge 1$，并设$\mathcal{S}$是$[n]$上的$m$个集合组成的系统。则
$$ \operatorname{disc}(\mathcal{S}) < 120 \sqrt{n} + 78 \sqrt{n \ln(m/n)} . $$ {#eq:dsc-spencer-bound}
特别地，在$n$个点上的$n$个集合，其偏差小于$120 \sqrt{n}$。
:::

::: proof
我们按轮给点着色，其中$j = 0, 1, 2, \dots$。设$P_0 = [n]$，并设$P_j$为第$j$轮之前没有颜色的点的集合，记$n_j = \lvert P_j \rvert$。若$n_j = 0$，就停止。否则，集合$S_i \cap P_j$构成$n_j$个点上的$m$个集合组成的系统，且$m \ge n \ge n_j$。由@thm:dsc-partial-coloring，$P_j$有一个部分着色$y_j$，至少有$n_j/10$个点被着色，并且
$$ \lvert y_j(S_i \cap P_j) \rvert < 4 \sqrt{n_j \ln(2m/n_j)} \quad \text{for each } i . $$
我们为$y_j$中有颜色的点确定颜色，不再改动；$P_{j+1}$是满足$y_j = 0$的点的集合。于是$n_{j+1} \le 0.9 \, n_j$，且$n_{j+1} < n_j$，因为$y_j$至少给一个点着色。所以各轮会停止，并且每一轮都有$n_j \le 0.9^j n$。最终的着色$\chi$在$y_j$的有颜色的点上与$y_j$一致，所以
$$ \lvert \chi(S_i) \rvert = \Bigl\lvert \sum_j y_j(S_i \cap P_j) \Bigr\rvert < \sum_j 4 \sqrt{n_j \ln(2m/n_j)} . $$ {#eq:dsc-rounds}

我们逐项估计。写成$n_j \ln(2m/n_j) = n \, \varphi(t_j) + n_j \ln(m/n)$，其中$t_j = n_j/n$，且$\varphi(t) = t \ln(2/t)$。当$t < 2/e$时，导数$\varphi'(t) = \ln(2/t) - 1$为正。因此$\varphi$在$(0, 2/e]$上递增，它在$(0, 1]$上的最大值为$\varphi(2/e) = 2/e$。当$j \le 2$时令$g_j = 2/e$；当$j \ge 3$时令$g_j = 0.9^j \ln(2/0.9^j)$。当$j \ge 3$时，有$t_j \le 0.9^j \le 0.729 < 2/e$，所以对每个$j$都有$\varphi(t_j) \le g_j$。利用$\sqrt{a + b} \le \sqrt{a} + \sqrt{b}$和$n_j \le 0.9^j n$，
$$ 4 \sqrt{n_j \ln(2m/n_j)} \le 4 \sqrt{g_j} \, \sqrt{n} + 4 \cdot 0.9^{j/2} \sqrt{n \ln(m/n)} . $$
级数$\sum_j \sqrt{g_j}$收敛，因为当$j \ge 3$时$g_j \le (1 + j) \, 0.9^j$，用计算机求和得到$29.8856$（保留四位小数）。所以@eq:dsc-rounds中第一项的和小于$4 \cdot 29.886 \sqrt{n} < 120 \sqrt{n}$。第二项的和至多为$4 \sqrt{n \ln(m/n)} / (1 - \sqrt{0.9}) < 78 \sqrt{n \ln(m/n)}$。当$m = n$时，第二项为0。
:::

@fig:dsc-iterate给出了当$m = n$时各项$4 \sqrt{g_j}$及其部分和。部分和增长很慢，因为每一轮只缩小为原来的$0.9$倍。

::: figure fig:dsc-iterate {fig=d4-dsc-iterate width=1}
@thm:dsc-spencer 证明中 $m = n$ 轮次的边界，以 $\sqrt{n}$ 为单位。第 $j$ 轮最多使 $0.9^j n$ 个点无颜色，并且每个和的增量小于 $4 \sqrt{g_j}$。（a）从 $3.43$ 开始的 $4 \sqrt{g_j}$ 到 $j = 0, \dots, 60$ 项。（b）这些项的累计和，在 $j = 60$ 处达到 $110.15$。虚线表示完整的和 $119.54$。
:::

一种部分着色：每轮重新选择$\lambda$，对五分之一的点着色，得到的常数低于40（@exr:dsc-six）。

::: remark rem:dsc-six (Spencer 常数)
Spencer 在1985年证明：$n$个点上的$n$个集合的偏差至多为$6 \sqrt{n}$[@spencer1985]。他的证明采用相同的轮次方案，但对盒子中染色数量的估计更精确。对于$m \ge n$个集合，他证明了量级为$\sqrt{n \ln(2m/n)}$的上界。在随机染色下，一个含$n$个点的集合的和的标准差为$\sqrt{n}$。因此$6 \sqrt{n}$是六个标准差，该定理由此得名。
:::

量级$\sqrt{n}$是最优的。由@thm:dsc-hadamard-lower知，$n$阶哈达玛集的偏差至少为$\sqrt{n}/2$；由@prop:dsc-random-lower知，多数随机系统也是如此，偏差至少为$\sqrt{n}/8$。所以，若要使$n$个集合在$n$个点上的任意系统，对每个$n$都满足$\operatorname{disc} \le K \sqrt{n}$，最佳常数$K$介于1和6之间；因为一个点上的一个集合已经需要$K \ge 1$。

::: pitfall pit:dsc-constants (大常数)
@thm:dsc-random的界是$\sqrt{2 n \ln(2n)}$，@thm:dsc-spencer的界是$120 \sqrt{n}$。当$n = 10^6$时，它们约为$5\,387$和$120\,000$。只有当$2 \ln(2n) > 14\,400$时，$120 \sqrt{n}$才是较小的界；而即使$6 \sqrt{n}$，也只在$n > e^{18}/2 > 3 \cdot 10^7$时才更小。该定理说的是增长量级。
:::

::: check chk:dsc-spencer
1. 为什么证明的每一轮中，集合数至少与点数一样多，从而可以应用@thm:dsc-partial-coloring？
2. 对于$n = 1000$个点，经过10轮后最多有多少个点未着色？在第几轮时可以确信证明会停止？
3. 对于$m = 100 n$，以$\sqrt{n}$为单位计算@eq:dsc-spencer-bound的界，并与@thm:dsc-random对$n = 10^6$在同一单位下的界$\sqrt{2 \ln(2m)}$作比较。
:::
