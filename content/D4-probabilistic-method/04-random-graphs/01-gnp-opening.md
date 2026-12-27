---
title: 随机图的两种模型
---

D3 第 5 章通过对 $[n] = \{1, \dots, n\}$ 的每一对顶点抛一枚硬币来构造随机图，共 $N = \binom{n}{2}$ 对。由 @lem:vcol-random-pairs，任意固定的一组 $f$ 对都成为边的概率为 $p^f$。这里这个空间是主要对象，同时还有第二个模型，它固定边数。

::: definition def:gnp-model (二项随机图与均匀随机图)
设 $n \ge 1$ 和 $N = \binom{n}{2}$。

1. 设 $0 \le p \le 1$。**二项随机图** $G(n, p)$ 是 $[n]$ 上的随机图，其中 $N$ 对顶点各以概率 $p$ 独立地连成边。
2. 设 $m$ 为整数，且 $0 \le m \le N$。**均匀随机图** $G(n, m)$ 是从 $[n]$ 上有 $m$ 条边的 $\binom{N}{m}$ 个图中等概率选出的图。

$[n]$ 上的图性质是顶点集为 $[n]$ 的图的集合 $Q$。我们记 $\mathbb{P}_p(Q) = \mathbb{P}(G(n, p) \in Q)$。
:::

::: lean def:gnp-model
:::

二项模型归功于 E. N. 吉尔伯特，均匀模型归功于 P. 埃尔德什和 A. 雷尼。[埃尔德什-雷尼随机图]{.idx} 这个名称通常指第一种模型，其中各对顶点相互独立。

## 边的数量

边数 $e(G(n, p))$ 是 $N$ 个独立指示变量之和，均值为 $p$，所以
$$ \mathbb{E}\, e(G(n, p)) = pN , \qquad \operatorname{Var} e(G(n, p)) = N p (1 - p) . $$ {#eq:gnp-edges}
当 $pN$ 很大时，标准差相对于均值很小，且 $G(n, p)$ 看起来像 $G(n, m)$，其中 $m$ 接近 $pN$。

::: lemma lem:gnp-conditional (二项模型在给定边数时的条件分布 {lean="none: 条件分布 of `G(n, p`)`; Mathlib has no API for them"}
对 $0 < p < 1$ 和 $0 \le m \le N$，在 $e(G(n, p)) = m$ 条件下 $G(n, p)$ 的分布就是 $G(n, m)$ 的分布。
:::

::: proof
每条有$m$条边的图在$G(n, p)$中出现的概率为$p^m (1 - p)^{N - m}$，所有这样的图概率相同。
:::

::: example ex:gnp-edge-count (G(100, 0.05) 的边)
设 $n = 100$ 且 $p = 0.05$。则 $N = 4950$，边数的均值为 $247.5$，方差为 $4950 \cdot 0.05 \cdot 0.95 = 235.125$，所以标准差约为 $15.3$。由切比雪夫不等式（@thm:chebyshev-inequality），
$$ \mathbb{P}\big( \lvert e(G(100, 0.05)) - 247.5 \rvert \ge 50 \big) \le \frac{235.125}{50^2} < 0.095 . $$
超过90%的样本边数在198到297之间。正态近似认为有约95%的样本边数在218到277之间。
:::

## 渐近命题

这些定理是关于$n \to \infty$的，涉及$p = p(n)$和$m = m(n)$。当某个事件的概率趋近于1时，称该事件以高概率成立，或简称为whp。性质$Q$则是一系列性质$Q_n$。

两个模型可能不一致：“恰好有 $m$ 条边”在 $G(n, m)$ 中以概率 1 成立，而在 $G(n, p)$ 中当 $pN = m$ 时以约 $1 / \sqrt{2 \pi m (1 - p)}$ 的概率成立。对于递增性质 $Q$，两个模型一致：在 $Q$ 中给图添加边，得到的图属于 $Q$。

::: lemma lem:gnp-process (添加一条边) {lean="none: the random graph process is not modeled"}
设 $0 \le m < N$，设 $G'$为 $G(n, m)$加上一条额外的边，该边在所有非边的$N - m$对中均匀选取。则 $G'$服从$G(n, m + 1)$的分布。因此，对任一递增性质$Q$，有$\mathbb{P}(G(n, m) \in Q) \le \mathbb{P}(G(n, m + 1) \in Q)$。
:::

::: proof
具有 $m + 1$ 条边的图 $F$ 是由具有 $m$ 条边的 $m + 1$ 图演变而来。每个图以概率 $1 / \binom{N}{m}$ 为 $G(n, m)$，然后缺失的边以概率 $1/(N - m)$ 被选中。所以
$$ \mathbb{P}(G' = F) = \frac{m + 1}{\binom{N}{m} (N - m)} = \frac{1}{\binom{N}{m + 1}} , $$
对所有 $F$都成立。由于 $G'$包含 $G(n, m)$，因此 $G(n, m) \in Q$给出 $G' \in Q$对递增的 $Q$成立。
:::

该证明把 $G(n, m)$ 和 $G(n, m + 1)$ 放在同一个概率空间中，构成耦合（@def:coupling）。

::: proposition prop:gnp-models (从一个模型到另一个模型) {lean="none: asymptotic comparison of the two models; the proof is long"}
设 $\omega = \omega(n) \to \infty$，并设 $Q = (Q_n)$ 为一列性质。

1. 设$0 < p < 1$依赖于$n$。若$\mathbb{P}(G(n, k) \in Q_n) \to 1$对整数$k$在$\lvert k - pN \rvert \le \omega \sqrt{pN}$上一致成立，则$\mathbb{P}_p(Q_n) \to 1$。
2. 设$Q$为递增函数，且设$m = m(n)$满足$\omega \le \sqrt{m}$和$m < N$。定义$p = (m - \omega \sqrt{m})/N$。若$\mathbb{P}_p(Q_n) \to 1$，则$\mathbb{P}(G(n, m) \in Q_n) \to 1$。
:::

::: proof
设$X = e(G(n, p))$。由@lem:gnp-conditional及全概率公式，
$$ \mathbb{P}_p(Q_n) = \sum_{k = 0}^{N} \mathbb{P}(X = k) \, \mathbb{P}(G(n, k) \in Q_n) . $$ {#eq:gnp-total}

第一部分：设$W$为满足$\lvert k - pN \rvert \le \omega \sqrt{pN}$的$k$的集合，并设$\mu$为$\mathbb{P}(G(n, k) \in Q_n)$在$k \in W$上的最小值。由假设$\mu \to 1$。由@eq:gnp-total及切比雪夫不等式，
$$ \mathbb{P}_p(Q_n) \ge \mu \, \mathbb{P}(X \in W) \ge \mu \Big( 1 - \frac{N p (1 - p)}{\omega^2 p N} \Big) \ge \mu \Big( 1 - \frac{1}{\omega^2} \Big) \to 1 . $$

第二部分：由@lem:gnp-process，对$k \le m$有$\mathbb{P}(G(n, k) \in Q_n) \le \mathbb{P}(G(n, m) \in Q_n)$。在$k = m$处把@eq:gnp-total拆开：
$$ \mathbb{P}_p(Q_n) \le \mathbb{P}(G(n, m) \in Q_n) + \mathbb{P}(X > m) . $$
$X$的期望为$m - \omega \sqrt{m}$，方差至多为$m$，因此由切比雪夫不等式得$\mathbb{P}(X > m) \le 1/\omega^2$。所以$\mathbb{P}(G(n, m) \in Q_n) \ge \mathbb{P}_p(Q_n) - 1/\omega^2 \to 1$。
:::

从现在起我们在$G(n, p)$中工作，第二部分将结果推广到$G(n, m)$。

## 抽样 G(n, p)

每一对对应一枚硬币，耗时$N$。当$p = c/n$时，边只有大约$cn/2$条，因此我们跳过非边。在固定的配对顺序中，下一条边之前的非边数量$J$服从分布$\mathbb{P}(J = j) = (1 - p)^j p$，且在每条边之后独立地重复。若$U$在$(0, 1]$上均匀分布，则$\lfloor \ln U / \ln(1 - p) \rfloor$也服从这一分布，因为
$$ \mathbb{P}\Big( \Big\lfloor \frac{\ln U}{\ln (1 - p)} \Big\rfloor \ge j \Big) = \mathbb{P}\big( U \le (1 - p)^j \big) = (1 - p)^j . $$

::: algorithm alg:gnp-sample (通过几何跳变采样 G(n, p))
1. 按$v$排序，再按$w$排序，把各对列为$\{w, v\}$，其中$0 \le w < v < n$，并从第一对之前开始
2. 重复：在$(0, 1]$上均匀抽取$U$，跳过$\lfloor \ln U / \ln (1 - p) \rfloor$对；若还有剩余的对，就取下一对作为一条边，否则停止
3. 返回边
:::

程序`Sample`将当前位置记作配对$\{w, v\}$；当$w$超过$v - 1$时，它移到下一个$v$。它使用`Log1p`，因此很小的$p$不会导致$\ln(1 - p) = 0$；当一次跳过越过了所有配对时，它就停止。

```go file=examples/D4/gnp/gnp.go region=sample
lq := math.Log1p(-p)
pairs := float64(n) * float64(n-1) / 2
v, w := 1, -1
for v < n {
    r := 1 - rng.Float64() // r lies in (0, 1]
    s := math.Floor(math.Log(r) / lq)
    if s >= pairs { // the skip passes the last pair
        break
    }
    w += 1 + int(s)
    for w >= v && v < n {
        w -= v
        v++
    }
    if v < n {
        edges = append(edges, Edge{w, v})
    }
}
```

每次内层循环使$v$增加1，每次外层循环产生一条边，因此总时间约为$n + pN$：对于$n = 10^6$和$p = 2/n$，约需$2 \cdot 10^6$步，而非$5 \cdot 10^{11}$步。

::: check chk:gnp-opening
1. $G(4, 1/2)$没有边的概率是多少？$G(4, 3)$是三角形的概率是多少？
2. “图最多有10条边”这一性质是递增的吗？@prop:gnp-models中哪一部分适用于它？
3. 在@alg:gnp-sample中，当$p = 1/2$时，前两对被跳过且第三对是一条边的概率是多少？
:::
