---
title: 单调性质与阈值
---

含有三角形的图，在添加一条边后仍含有三角形；连通的图，在添加边后仍然连通。对于这类性质，$\mathbb{P}_p(Q)$随$p$的增大而增大，并在$p$的一个值附近从接近0变为接近1。

::: definition def:gnp-monotone (单调图性质)
设$Q$是$[n]$上的一种图性质，且在同构下封闭：若$G \in Q$，而$G'$是把$G$的顶点重新命名得到的图，则$G' \in Q$。

1. 若对所有$[n]$上的图$G, G'$，$G \in Q$和$G \subseteq G'$都能推出$G' \in Q$，则称$Q$*递增*。
2. 若$G \in Q$和$G' \subseteq G$都能推出$G' \in Q$，则称$Q$*递减*。
3. 若$Q$递增或递减，则称它是**单调图性质**。
4. $Q$若包含某些在$[n]$上的图但不包含所有图，则称为非平凡的。

若对所有充分大的$n$，$Q_n$都成立，则称序列$Q = (Q_n)$是递增的、递减的或非平凡的。
:::

::: lean def:gnp-monotone
:::

含有三角形和连通都是递增的，即[递增图性质]{.idx}；不含三角形则是递减的。一个非平凡的递增性质包含$K_n$，但不包含空图。

## 所有 G(n, p) 的同时耦合

一次均匀随机数抽样就能同时嵌套所有$p$的图，如图@fig:gnp-coupling所示。

::: figure fig:gnp-coupling {fig=d4-gnp-coupling width=1}
$n = 6$、$p = 0.3$和$p' = 0.6$的耦合（随机种子17）。(a) 每一对有一个均匀的$U_e$。(b) $G_p$（实线）由满足$U_e \le p$的各对组成，而$G_{p'}$再加入满足$p < U_e \le p'$的各对（虚线）。
:::

::: proposition prop:gnp-monotone-coupling (递增性质的概率随着 p 的增大而增大) {lean="none: a coupling with uniform variables, not in Mathlib's `binomialRandom` API"}
设$(U_e)$是$[0, 1]$上相互独立的均匀随机变量，对$e$中的每一对$[n]$各有一个；对每个$0 \le p \le 1$，令$G_p$为边集是$\{e : U_e \le p\}$的图。

1. 每个$G_p$的分布都是$G(n, p)$，并且当$p \le q$时，$G_p \subseteq G_q$。
2. 若$Q$是递增的且$0 \le p \le q \le 1$，则$\mathbb{P}_p(Q) \le \mathbb{P}_q(Q)$。
3. 若$Q$递增、非平凡且$0 \le p < q \le 1$，则$\mathbb{P}_p(Q) < \mathbb{P}_q(Q)$。
:::

::: proof
第一部分：事件$\{U_e \le p\}$相互独立，概率为$p$，且$U_e \le p \le q$推出$U_e \le q$。

第二部分：由于$Q$递增且$G_p \subseteq G_q$，$\{G_p \in Q\} \subseteq \{G_q \in Q\}$。所以
$$ \mathbb{P}_q(Q) - \mathbb{P}_p(Q) = \mathbb{P}(G_q \in Q) - \mathbb{P}(G_p \in Q) = \mathbb{P}(G_p \notin Q, \ G_q \in Q) \ge 0 . $$ {#eq:gnp-coupling-gap}

第三部分：如果每一个$U_e$都在$(p, q]$中，则$G_p$为空，$G_q$是完备的，因此$G_p \notin Q$和$G_q \in Q$。所以@eq:gnp-coupling-gap右边至少为$\mathbb{P}(U_e \in (p, q] \text{ for all } e) = (q - p)^N > 0$。
:::

这是所有$G(n, p)$的一个（@def:coupling）耦合。随着$p$增大，各对以均匀随机的顺序出现；经过$m$对之后的图是$G(n, m)$：这就得到了随机图过程。

函数$p \mapsto \mathbb{P}_p(Q)$是一个多项式：
$$ \mathbb{P}_p(Q) = \sum_{G \in Q} p^{e(G)} (1 - p)^{N - e(G)} . $$ {#eq:gnp-polynomial}
对于非平凡的递增$Q$，它从0变到1，并且严格递增，因此在$(0, 1)$中恰有一个$p^*$满足$\mathbb{P}_{p^*}(Q) = 1/2$。

## 阈值函数

::: definition def:gnp-threshold (阈值函数)
设$Q = (Q_n)$是非平凡的递增性质。若对$(0, 1)$中取值的函数$p^* = p^*(n)$满足以下条件，就称它是$Q$的**阈值函数**：对$[0, 1]$中的每个序列$p = p(n)$，

1. 如果 $p / p^* \to 0$，那么 $\mathbb{P}_p(Q_n) \to 0$；
2. 如果 $p / p^* \to \infty$，那么 $\mathbb{P}_p(Q_n) \to 1$。
:::

::: lean def:gnp-threshold
:::

阈值是一种尺度：若给出$p^*$，则对任意常数$a > 0$，每个$a p^*$也都是阈值。

::: example ex:gnp-has-edge (有边的性质)
设$Q$为性质“图至少有一条边”。则$\mathbb{P}_p(Q) = 1 - (1 - p)^N$，且
$$ 1 - e^{-pN} \le \mathbb{P}_p(Q) \le pN . $$
所以$1/n^2$是一个阈值，因为$pN \sim pn^2/2$。在$p = a / n^2$处，边数依@thm:poisson-limit趋近于均值为$a/2$的泊松分布，因此$\mathbb{P}_{a / n^2}(Q) \to 1 - e^{-a/2}$。概率在整个区间$p = \Theta(1/n^2)$内发生变化。
:::

::: theorem thm:gnp-bollobas-thomason (博尔伯斯与汤马森) {lean="none: rests on the coupling of prop:gnp-monotone-coupling"}
设$Q$是$[n]$上图的非平凡递增性质，$p^*$是满足$\mathbb{P}_{p^*}(Q) = 1/2$的值。设$\omega \ge 1$为实数，且$k = \lfloor \omega \rfloor$。

1. 如果 $p \le p^* / \omega$，那么 $\mathbb{P}_p(Q) \le (\ln 2) / k$。
2. 如果 $\omega p^* \le p \le 1$，那么 $\mathbb{P}_p(Q) \ge 1 - 2^{-k}$。

因此，对于非平凡的递增序列$Q = (Q_n)$，函数$p^*(n)$是阈值函数。
:::

证明中使用了$k$个相互独立的$G(n, p)$副本的并。

::: lemma lem:gnp-union (独立副本的并集) {lean="none: rests on the coupling of prop:gnp-monotone-coupling"}
设$Q$递增，设$k \ge 1$为整数，且设$0 \le p \le 1/k$。则
$$ 1 - \mathbb{P}_{kp}(Q) \le \big( 1 - \mathbb{P}_p(Q) \big)^k . $$ {#eq:gnp-union}
:::

::: proof
设$G$是$G(n, p)$的$G_1, \dots, G_k$个相互独立的副本的并。每一对不是$G$的边的概率为$(1 - p)^k$，且各对相互独立，因此$G$服从$G(n, p')$，其中$p' = 1 - (1 - p)^k \le kp$。

若$G \notin Q$，则没有$G_i \subseteq G$在$Q$中。由独立性，
$$ 1 - \mathbb{P}_{p'}(Q) = \mathbb{P}(G \notin Q) \le \prod_{i = 1}^{k} \mathbb{P}(G_i \notin Q) = \big( 1 - \mathbb{P}_p(Q) \big)^k . $$
于是由@prop:gnp-monotone-coupling得$\mathbb{P}_{kp}(Q) \ge \mathbb{P}_{p'}(Q)$。
:::

::: proof
@thm:gnp-bollobas-thomason的证明。第一部分。将@lem:gnp-union应用于$p^* / k$，代替$p$。结合$\varepsilon = \mathbb{P}_{p^*/k}(Q)$可得$1/2 \le (1 - \varepsilon)^k$，所以
$$ \varepsilon \le 1 - 2^{-1/k} = 1 - e^{-(\ln 2)/k} \le \frac{\ln 2}{k} , $$
由$1 - e^{-x} \le x$，且$p \le p^* / \omega \le p^* / k$得出$\mathbb{P}_p(Q) \le \varepsilon$。

第二部分：由于$k p^* \le 1$，@lem:gnp-union在$p^*$处得到$1 - \mathbb{P}_{kp^*}(Q) \le 2^{-k}$，而$p \ge k p^*$得出该结论。

对于最后一个结论，取第一部分中的$\omega = p^* / p$和第二部分中的$\omega = p / p^*$；$\mathbb{P}_0(Q_n) = 0$包含$p = 0$。
:::

该定理没有说明$\mathbb{P}_p(Q)$在$p^*$附近变化有多快：对于“有边”性质，变化发生在$p = \Theta(p^*)$；对于连通性，则发生在$o(p^*)$（@sec:gnp-connectivity）。该证明对有限集合的任意递增子集族都成立。

## 模拟中观察到的阈值

耦合后，画出$U_e$一次，并记录$G_p$具有该性质的最早$p$，即其击中时间。@fig:gnp-thresholds显示了200次试验中击中时间不超过$p$的比例。

::: figure fig:gnp-thresholds {fig=d4-gnp-thresholds width=1}
$G(200, p)$含有三角形、$K_4$或连通的概率（对数坐标轴；200次试验，随机种子2026）。连通性的曲线最陡。标记表示$1/n$和$\ln n / n$。
:::

一种更简单的方法是在$p$的若干值构成的网格上采样新图。

::: algorithm alg:gnp-threshold-scan (估计一个性质的概率)
1. 取一组值$p_1, \dots, p_r$、试验次数$T$，以及性质$Q$的检验方法
2. 对每个$i$，用@alg:gnp-sample独立抽取$T$个$G(n, p_i)$，并统计通过检验的图的个数
3. 返回各计数的占比，作为$\mathbb{P}_{p_i}(Q)$的估计值
:::

```go file=examples/D4/gnp/gnp.go region=scan
out := make([]float64, len(ps))
for i, p := range ps {
    hits := 0
    for t := 0; t < trials; t++ {
        if has(n, Sample(n, p, rng)) {
            hits++
        }
    }
    out[i] = float64(hits) / float64(trials)
}
```

每个估计的标准差最多为$1/(2\sqrt{T})$，约为$0.016$，适用于$T = 1000$。

::: check chk:gnp-monotone
1. 性质“图有一个度数为0的顶点”是递增的、递减的还是既不递增也不递减？以及“图有一个度数恰好为1的顶点”呢？
2. 在@prop:gnp-monotone-coupling与$n = 3$的耦合中，求$G_{1/2}$为空且$G_{3/4}$为三角形的概率。
3. 一个非平凡的递增$Q$在$\mathbb{P}_{p^*}(Q) = 1/2$处有$p^* = 0.01$。@thm:gnp-bollobas-thomason对$\mathbb{P}_{0.05}(Q)$给出了什么下界？
:::
