---
title: G(n, 1/2) 的色数
---

图的合法染色把顶点划分成若干独立集（@def:chromatic-number）。所以对$n$个顶点的图$G$，有$\chi(G) \ge n / \alpha(G)$，在$G(n, 1/2)$中这给出大约$n / (2 \log_2 n)$种颜色。Bollobás [@bollobas1988] 证明这个下界就是真正的值。下面的证明在每$n / \log_2^2 n$个顶点的集合上都使用@thm:jsn-clique-tail的尾部界。

## 博尔鲍斯定理

::: theorem thm:jsn-chromatic (G(n, 1/2) 的色数) {lean="none: rests on thm:jsn-clique-tail; the proof is long"}
对于每一个$\varepsilon > 0$，
$$ \mathbb{P}\Big( (1 - \varepsilon) \frac{n}{2 \log_2 n} \le \chi(G(n, 1/2)) \le (1 + \varepsilon) \frac{n}{2 \log_2 n} \Big) \to 1 . $$
:::

::: proof
设 $G = G(n, 1/2)$ 和 $L = \log_2 n$。

下界。由@cor:jsn-independence-number，$\alpha(G) < 2L + 2$以高概率成立。于是$\chi(G) \ge n / \alpha(G) > n / (2L + 2)$，当$n$充分大时它至少为$(1 - \varepsilon) \, n / (2L)$。

上界。令$m = \lfloor n / L^2 \rfloor$，使当$n$充分大时$m \ge n / (2L^2)$成立。令$k = k_0(m) - 3$，其中$k_0(m)$是$G(m, 1/2)$的$k_0$。对$m$元顶点集$W$，诱导图$G[W]$与$G(m, 1/2)$同分布。由其补图上的@thm:jsn-clique-tail，当$n$充分大时，
$$ \mathbb{P}\big( \alpha(G[W]) < k \big) \le \exp\Big( -\frac{m^2}{6 (2 \log_2 m + 1)^8} \Big) \le \exp\Big( -\frac{n^2}{24 L^4 (2L + 1)^8} \Big) , $$
因为$m^2 \ge n^2 / (4L^4)$且$\log_2 m \le L$。至多有$2^n$个集合$W$。由@thm:union-bound，存在$m$元集$W$使$\alpha(G[W]) < k$的概率至多为$2^n \exp\big( -n^2 / (24 L^4 (2L + 1)^8) \big)$，而它趋于$0$。

现在假设每个$m$元集都有一个大小为$k$的独立集。那么每个至少含$m$个顶点的集合也有。对$G$如下染色：只要还有至少$m$个顶点未着色，就从它们中取一个大小为$k$的独立集，给它一种新颜色。每一步给$k$个顶点着色，所以至多$n/k$步。剩下的不足$m$个顶点各给一种新颜色。这是一种至多使用$n/k + m$种颜色的合法染色。

还需给出$k$的下界。由@prop:smm-clique-k0，$k_0(m) > 2 \log_2 m - 2 \log_2 \log_2 m - 2$。这里$\log_2 m \ge L - 1 - 2 \log_2 L$，且$\log_2 \log_2 m \le \log_2 L$。所以$k > 2L - 6 \log_2 L - 7$，于是
$$ \chi(G) \le \frac{n}{2L - 6 \log_2 L - 7} + \frac{n}{L^2} \le (1 + \varepsilon) \frac{n}{2L} $$
以高概率成立，只要$n$充分大。
:::

并集界要对$2^n$个集合求和，所以证明需要一个远小于$2^{-n}$的尾部界。第3章的界是$n$的幂，在这里太弱了。Bollobás 用“大小为$k$的边不相交团的最大数目$Y$”的暴露鞅证明了该尾部界。改变一条边时$Y$至多变化$1$，所以@cor:expo-graph-lipschitz适用，而$\mathbb{E} Y$的下界给出形如$e^{-n^{2 - o(1)}}$的界。第7章给出背景知识（@thm:expo-bounded-differences、@prop:expo-independence）。

## 用大独立集染色

这个证明提示了一种染色算法：移出一个大独立集并给它一种颜色，然后重复。程序每一步都取一个最大独立集。它通过@alg:smm-clique-number的搜索，在补图中把这个集合作为最大团找到。

::: algorithm alg:jsn-greedy-coloring (反复取大独立集染色)
1. 设$U$为所有顶点的集合，设$c = 0$
2. while $U$非空，找出一个最大独立集 $I \subseteq U$
3. 给$I$的顶点着色为$c$，从$U$中移除$I$，并将$1$添加到$c$。
4. 返回颜色以及颜色的数量 $c$
:::

```go file=examples/D4/janson/janson.go region=greedy-coloring
k := 0
for count(left) > 0 {
    for _, v := range h.MaxClique(left) {
        color[v] = k
        left[v/64] &^= 1 << (v % 64)
    }
    k++
}
```

这里`h`是图的补图，`left`用比特表示$U$的顶点。染色是合法的，因为每个颜色类都是独立集。第一类的大小为$\alpha(G)$，所以颜色数至少为$n / \alpha(G)$。测试检验这两点，并检查类的大小不递增。每一步都要解一个困难的问题，所以$n$较大时程序很慢。Grimmett 和 McDiarmid [@grimmettmcdiarmid1975] 证明了贪心染色（依次给每个顶点分配其邻点未使用的最小的颜色）以高概率使用约$n / \log_2 n$种颜色。@fig:jsn-coloring展示了程序对一个样本找到的各颜色类。

::: figure fig:jsn-coloring {fig=d4-jsn-coloring width=1}
@alg:jsn-greedy-coloring为一个$G(200, 1/2)$样本（种子为3）找到的$28$个颜色类的大小依次为：$11, 11, 11, 10, 10, 10$，接着是七个大小为$9$的类，一直降到$3, 2, 1, 1$。圆点给出每一步之前剩下$m$个顶点时的$k_0(m)$，每个圆点与对应柱子的距离都在$1$以内。前$16$个类覆盖了$150$个顶点。由于$\alpha = 11$，至少需要$\lceil 200/11 \rceil = 19$种颜色。
:::

各颜色类的大小遵循剩余顶点的$k_0$，与证明中一样。最后$12$个类为最后$50$个顶点着色，它们很小，因为剩下的顶点不多。证明给剩下的每个顶点各用一种颜色，而代价$m = n / \log_2^2 n$只有在$n$很大时才小。@fig:jsn-chromatic把颜色数与$n \le 200$的界作比较。

::: figure fig:jsn-chromatic {fig=d4-jsn-chromatic width=1}
$n = 25, 50, \dots, 200$时$\chi(G(n, 1/2))$的界，其中每个图是@fig:jsn-coloring样本（种子3）在其前$n$个顶点上诱导的子图。实心点是@alg:jsn-greedy-coloring的颜色数，从$8$到$28$。空心点是下界$\lceil n/\alpha \rceil$，从$4$到$19$。蓝色曲线$n/(2 \log_2 n)$终止于$13.08$，位于所有点之下；虚线曲线$n/\log_2 n$终止于$26.16$。
:::

在这些规模下，@thm:jsn-chromatic 的两端相距很远。下界 $n/\alpha$ 位于 $n/(2 \log_2 n)$ 之上，因为 $\alpha$ 接近 $k_0$，而 $2 \log_2 \log_2 n + O(1)$ 使 $2 \log_2 n$ 减小。定理中的收敛很慢。

::: check chk:jsn-chromatic
1. 为什么每组至少包含$m$个顶点的集合都包含一个大小为$k$的独立集，如果每一个$m$-集都包含一个独立集？
2. 对于$n = 2^{20}$，求$m = \lfloor n / \log_2^2 n \rfloor$，以及$k = 2L - 6 \log_2 L - 7$向下取整后的界$n/k + m$。
3. @alg:jsn-greedy-coloring的输出总是最优着色吗？
:::
