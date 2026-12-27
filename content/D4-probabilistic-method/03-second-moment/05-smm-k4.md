---
title: K₄的阈值
---

现在回答开头提出的问题。设$X$为$K_4$在$G(n, p)$中的副本数，即张成全部六条边的4个顶点集合的个数。对4元集合$S$，设$A_S$为$S$张成一个$K_4$的事件。则$\mathbb{P}(A_S) = p^6$，且
$$ \mu = \mathbb{E} X = \binom{n}{4} p^6 . $$ {#eq:smm-k4-mean}
其期望的数量级为$n^4 p^6 = (p \, n^{2/3})^6$。因此当$p \ll n^{-2/3}$时它趋于0，当$p \gg n^{-2/3}$时它趋于无穷。这里$p \ll q$表示$p/q \to 0$，$p \gg q$表示$p/q \to \infty$。一阶矩决定第一种情形，二阶矩决定第二种情形。

## 定理

::: theorem thm:smm-k4-threshold ($K_4$的阈值) {lean="none: needs copies of `K_4` in `G(n, p)` and their variance; the proof is long"}
设$X$为$K_4$在$G(n, p)$中的副本数，其中$p = p(n)$。

1. 若$p \, n^{2/3} \to 0$，则$X = 0$以高概率成立。
2. 若$p \, n^{2/3} \to \infty$，则$X > 0$以高概率成立，且$X / \mathbb{E} X \to 1$依概率成立。
:::

::: proof
1. 由@eq:fmm-first-moment和@eq:smm-k4-mean得$\mathbb{P}(X > 0) \le \mu \le n^4 p^6 / 24 = (p \, n^{2/3})^6 / 24 \to 0$。

2. 可以取$p \le 1$和$n \ge 8$。当$S \ne T$且$\lvert S \cap T \rvert \ge 2$时，我们使用@prop:smm-variance-indicators以及关系式$S \sim T$。若$\lvert S \cap T \rvert \le 1$，则$A_S$和$A_T$依赖于互不相交的边集，因此相互独立（@fig:smm-delta）。

若$\lvert S \cap T \rvert = 2$，并集覆盖$6 + 6 - 1 = 11$条边。要选择这样的有序对，先选$S$，然后在$\binom{4}{2} = 6$种方式中选取两个公共顶点，再从$T$中选出两个不在$S$内的顶点，共有$\binom{n - 4}{2}$种方式。若$\lvert S \cap T \rvert = 3$，并集覆盖$6 + 6 - 3 = 9$条边，共有$\binom{n}{4} \cdot 4 \cdot (n - 4)$这样的有序对。所以
$$ \Delta = \binom{n}{4} \Bigl( 6 \binom{n - 4}{2} p^{11} + 4 (n - 4) \, p^9 \Bigr) . $$
我们除以$\mu^2 = \binom{n}{4}^2 p^{12}$，并使用$\binom{n}{4} = n(n - 1)(n - 2)(n - 3)/24$：
$$ \frac{\Delta}{\mu^2} = \frac{72 (n - 4)(n - 5)}{n (n - 1)(n - 2)(n - 3) \, p} + \frac{96 (n - 4)}{n (n - 1)(n - 2)(n - 3) \, p^3} \le \frac{72}{n^2 p} + \frac{96}{(n - 3)^3 p^3} . $$ {#eq:smm-k4-ratio}
第一个项是$n (n - 4)(n - 5) \le (n - 1)(n - 2)(n - 3)$，因为差值是$3n^2 - 9n - 6 \ge 0$。第二个项是$n - 4 \le n$。

现在设$c = p \, n^{2/3} \to \infty$。则$n^2 p = c \, n^{4/3} \to \infty$，且$(n - 3)^3 p^3 \ge (np/2)^3 = c^3 n / 8 \to \infty$。又有$\mu \ge (n - 3)^4 p^6 / 24 \ge c^6 / 384 \to \infty$。由@prop:smm-variance-indicators得$\mathbb{P}(X = 0) \le 1/\mu + \Delta/\mu^2 \to 0$。对$\operatorname{Var} X / \mu^2$和@eq:smm-concentration的相同上界给出$X / \mu \to 1$以概率成立。
:::

所以$n^{-2/3}$是“包含一个$K_4$”这一性质的阈值。在此之上，几乎每个图都含有约$\binom{n}{4} p^6$个副本。在$p = c \, n^{-2/3}$处，@eq:smm-k4-ratio的两项都趋于0，因此$\Delta = o(\mu^2)$即使在阈值处也成立。在那里，界限失效只是因为$\mu$保持有界。

@fig:smm-k4展示了$\mathbb{P}(X > 0)$在$n$取三个不同值时接近阈值的情况。三条曲线十分接近，因此概率主要取决于$c = p \, n^{2/3}$。

::: figure fig:smm-k4 {fig=d4-smm-k4 width=1}
在$G(n, p)$中，对$p = c \, n^{-2/3}$取值为$n = 50$、100和200，以及$c = 0.5, 0.75, \dots, 3$时，随机抽取的200个图中含有$K_4$的比例。这些比例从$c = 1$附近的0上升到$c = 2.5$附近的1。虚线是$1 - \exp(-c^6/24)$（种子5）。
:::

在$p = c \, n^{-2/3}$中，当$c$固定时，计数趋向于均值为$c^6/24$的泊松分布，因此出现$K_4$的概率趋向于$1 - e^{-c^6/24}$，即虚线曲线。第四章陈述了这一极限，第九章证明了它。

## 其他小图

同样的论证适用于任意固定的图 $H$，它有 $v$ 个顶点和 $e \ge 1$ 条边。图 $H$ 在图 $K_n$ 中的一个副本是指与 $H$ 同构的子图。共有 $n (n - 1) \cdots (n - v + 1) / a_H$ 个这样的副本，其中 $a_H$ 是图 $H$ 的自同构数目。因此，图 $H$ 在图 $G(n, p)$ 中的副本数量 $X_H$ 的期望值为
$$ \mathbb{E} X_H = \frac{n (n - 1) \cdots (n - v + 1)}{a_H} \, p^e , $$ {#eq:smm-xh-mean}
其量级为$n^v p^e$。当$p \ll n^{-v/e}$时，它趋于0，因此$X_H = 0$以高概率成立。对于$K_4$，有$v/e = 4/6 = 2/3$。对于三角形，有$v/e = 1$，而@exr:smm-triangle-threshold证明了$n^{-1}$是阈值。当$H$的一部分的密度大于$H$本身时，阈值大于$n^{-v/e}$，且@sec:smm-limits给出了一个例子。

## 数一数副本数量

对所有4元组的计数需要$\binom{n}{4}$步，而更快的计数则按照邻居进行。

::: algorithm alg:smm-count-k4 (数一下$K_4$出现的次数。)
1. 对于每个顶点$u$，以及$u$的每个邻点$v > u$：令$C$为$u$和$v$的公共邻点集合$w > v$
2. 对于每一个$w \in C$：将与$w$相邻的$C$中的顶点$x > w$的数量加到总和中。
3. 返回总数
:::

每个副本$\{u, v, w, x\}$（其中$u < v < w < x$）只被计数一次：先在其最小顶点$u$处计数，然后是$v$，再是$w$。程序`CountK4`将每个顶点的邻居保存为一组比特，因此两个顶点的公共邻居可用一次按位“与”得到。

```go file=examples/D4/secondmoment/secondmoment.go region=count-k4
total := 0
for u := 0; u < g.N; u++ {
    for _, v := range members(above(g.adj[u], u)) {
        c := above(and(g.adj[u], g.adj[v]), v)
        for _, w := range members(c) {
            total += count(above(and(c, g.adj[w]), w))
        }
    }
}
return total
```

该测试检验$K_9$有$\binom{9}{4} = 126$个副本，并且该计数与在20个随机图上对所有4元组计数的结果一致。

::: check chk:smm-k4
1. 对于$n = 1000$，在何处$p$是$\mathbb{E} X = 1$？将$p$表示为$n^{-2/3}$的倍数。
2. 在@thm:smm-k4-threshold的证明中，为何具有$\lvert S \cap T \rvert = 1$的数对被排除在$\Delta$之外？
3. 当$p = n^{-1/2}$时，@eq:smm-k4-ratio中的哪一项更大？
:::
