---
title: 孤立顶点与连通性
---

一个有$n \ge 2$个顶点的连通图没有孤立顶点，即没有度数为0的顶点。其逆命题一般不成立，但在$G(n, p)$附近$p = \ln n / n$中，它几乎必然成立。

## 阶乘矩

稀有事件的计数$X$往往趋向于泊松分布。一种证明将阶乘矩$\mathbb{E}[X^{\underline{r}}]$与$\lambda^r$进行比较，即泊松分布的阶乘矩（均值为$\lambda$）。这里$X^{\underline{r}}$表示有序的$r$元组，且各对象互不相同。

::: proposition prop:gnp-factorial-moments (阶乘矩法) {lean="none: the method of moments for the Poisson law; the proof is long"}
设 $\lambda > 0$，设 $X_n$为取值于 $\{0, 1, 2, \dots\}$且具有有限矩的随机变量。若对每个整数 $r \ge 1$有 $\mathbb{E}[X_n^{\underline{r}}] \to \lambda^r$，则对每个 $k \ge 0$有 $\mathbb{P}(X_n = k) \to e^{-\lambda} \lambda^k / k!$。
:::

::: proof
固定 $k \ge 0$ 和一个整数 $x \ge 0$。对 $t \ge 0$ 设定
$$ S_t(x) = \binom{x}{k} \sum_{j = 0}^{t} (-1)^j \binom{x - k}{j} , $$
以$S_t(x) = 0$表示$x < k$。若$x = k$，则$S_t(x) = 1$。若$x > k$，则@lem:ie-partial-binomial，以$m = x - k$得$S_t(x) = (-1)^t \binom{x}{k} \binom{x - k - 1}{t}$。因此，$S_t(x) - \mathbf{1}[x = k]$在偶数$t$时至少为0，在奇数$t$时至多为0，如@thm:bonferroni所示。由于$\binom{x}{k} \binom{x - k}{j} = \binom{k + j}{k} \binom{x}{k + j}$和$\binom{x}{r} = x^{\underline{r}} / r!$，
$$ S_t(x) = \sum_{j = 0}^{t} (-1)^j \binom{k + j}{k} \frac{x^{\underline{k + j}}}{(k + j)!} . $$
把$x = X_n$代入并取期望。对于偶数$t$，
$$ \mathbb{P}(X_n = k) \le \sum_{j = 0}^{t} (-1)^j \binom{k + j}{k} \frac{\mathbb{E}[X_n^{\underline{k + j}}]}{(k + j)!} \to \sum_{j = 0}^{t} (-1)^j \frac{\lambda^{k + j}}{k! \, j!} = \frac{\lambda^k}{k!} \sum_{j = 0}^{t} \frac{(-\lambda)^j}{j!} , $$
对于奇数 $t$，同样的结论成立于 $\ge$。令 $t \to \infty$ 通过偶数和奇数的取值。
:::

## 孤立顶点

::: theorem thm:gnp-isolated-poisson (孤立顶点) {lean="none: rests on prop:gnp-factorial-moments"}
设$c$为一个实常数，设$p = (\ln n + c)/n$，设$X$为图$G(n, p)$的孤立顶点个数。则对每个$r \ge 1$，有$\mathbb{E}[X^{\underline{r}}] \to e^{-cr}$，且$X$依分布收敛于均值为$e^{-c}$的泊松分布。特别地，$\mathbb{P}(X = 0) \to e^{-e^{-c}}$。
:::

::: proof
固定$r \ge 1$。由$r$个不同顶点组成的元组是孤立的，当且仅当与这些顶点相接的$r(n - r) + \binom{r}{2} = rn - r(r + 1)/2$对顶点之间都没有边。所以
$$ \mathbb{E}[X^{\underline{r}}] = n^{\underline{r}} \, (1 - p)^{rn - r(r + 1)/2} . $$ {#eq:gnp-isolated-moment}
因为$\ln(1 - p) = -p + O(p^2)$，$1 - p$的幂的对数是
$$ -\Big( rn - \frac{r(r + 1)}{2} \Big) p + O(n p^2) = -r(\ln n + c) + O\Big( \frac{(\ln n)^2}{n} \Big) + O(p) = -r \ln n - rc + o(1) . $$
由于$n^{\underline{r}} / n^r \to 1$，@eq:gnp-isolated-moment趋近于$e^{-cr}$，且@prop:gnp-factorial-moments与$\lambda = e^{-c}$完成证明。
:::

@fig:gnp-isolated将样本中的计数与泊松分布作比较。

::: figure fig:gnp-isolated {fig=d4-gnp-isolated width=1}
在1000个样本（种子为2026）中，$G(1000, (\ln n + c)/n)$的孤立顶点与均值为$e^{-c}$的泊松分布（点状表示）对比。（a）$c = -1$：计数均值为2.70。（b）$c = 1$：计数均值为0.36。
:::

## 连通性

::: theorem thm:gnp-connectivity (G(n, p) 的连通性) {lean="none: rests on thm:gnp-isolated-poisson and a count of small components; the proof is long"}
设$c$为一个实常数，$p = (\ln n + c)/n$。则
$$ \mathbb{P}(G(n, p) \text{ is connected}) \to e^{-e^{-c}} . $$ {#eq:gnp-connectivity}
若$c = c(n) \to \infty$，概率趋近于1；若$c = c(n) \to -\infty$，概率趋近于0。
:::

::: proof
设$X$为孤立顶点的个数。如果$X = 0$且图不连通，则其最小连通分量有$k$个顶点，其中包含$2 \le k \le n/2$。所以
$$ \mathbb{P}(X = 0) - \mathbb{P}(\text{connected}) \le \sum_{k = 2}^{\lfloor n/2 \rfloor} T_k , $$
其中$T_k$是具有$k$个顶点的连通分量的期望数量。我们证明该和趋于0。

一个由$k$个顶点组成的集合$S$是一个连通分支，当它带有一棵生成树，该生成树是$k^{k - 2}$中由@thm:cayley-formula连接的，并且离开$S$的$k(n - k)$对中没有一对是边时。对各棵树用并集界，
$$ T_k \le \binom{n}{k} k^{k - 2} p^{k - 1} (1 - p)^{k(n - k)} . $$
利用$\binom{n}{k} \le (en/k)^k$和$(1 - p)^{k(n - k)} \le n^{-k} e^{-ck} e^{pk^2}$，
$$ T_k \le \frac{e^k n^k}{k^k} \, k^{k - 2} p^{k - 1} \, n^{-k} e^{-ck} e^{pk^2} = \frac{y_k^{\,k}}{k^2 p} , \qquad y_k = e^{1 - c} \, p \, e^{pk} . $$ {#eq:gnp-component-bound}

小连通分量，$2 \le k \le \sqrt{n}$。这里$pk \le (\ln n + c)/\sqrt{n} \to 0$，所以对于大的$n$和$y_k \le Bp$有$e^{pk} \le 2$，其中$B = 2e^{1 - c}$。于是
$$ \sum_{k = 2}^{\sqrt{n}} T_k \le \frac{1}{p} \sum_{k \ge 2} (Bp)^k = \frac{B^2 p}{1 - Bp} \to 0 . $$

大项，$\sqrt{n} < k \le n/2$。这里 $e^{pk} \le e^{c/2} \sqrt{n}$，所以 $y_k \le n^{-1/3}$ 对于大的 $n$ 成立，且 $1/(k^2 p) \le n$。因此，该和至多为 $n^2 \, n^{-\sqrt{n}/3} \to 0$。

因此由$\mathbb{P}(\text{connected}) = \mathbb{P}(X = 0) + o(1) \to e^{-e^{-c}}$得@thm:gnp-isolated-poisson。若$c(n) \to \infty$，则取固定的$C$，用单调性与它比较，再令$C \to \infty$。若$c(n) \to -\infty$，则同样使用$\mathbb{P}(\text{connected}) \le \mathbb{P}(X = 0)$。
:::

所以以高概率，不连通的图由一个巨型连通分量和孤立顶点组成。在随机图过程中，当最后一个孤立顶点获得一条边时，图以高概率变得连通 [@bollobas2001]。

## 锐阈与粗阈

::: definition def:gnp-sharp-threshold (锐阈值)
设$Q = (Q_n)$是一个非平凡的单调增加性质。取值于$p^* = p^*(n)$的函数$(0, 1)$称为$Q$的**尖锐阈值**，如果对每个$\varepsilon > 0$：

1. 如果 $p \le (1 - \varepsilon) p^*$，那么 $\mathbb{P}_p(Q_n) \to 0$；
2. 如果 $p \ge (1 + \varepsilon) p^*$，那么 $\mathbb{P}_p(Q_n) \to 1$。

一个不是尖锐阈值的阈值函数（哪怕允许差一个常数因子），称为[粗阈值]{.idx}。
:::

::: lean def:gnp-sharp-threshold
:::

::: corollary cor:gnp-connectivity-sharp (连通性具有尖锐阈值) {lean="none: rests on thm:gnp-connectivity"}
函数$\ln n / n$是连通性的尖锐阈值，也是没有孤立顶点性质的尖锐阈值。
:::

::: proof
$(1 \pm \varepsilon) \ln n / n$ 处的值在 @thm:gnp-connectivity 中取 $c = \pm \varepsilon \ln n \to \pm \infty$，其证明也涵盖了 $\mathbb{P}(X = 0)$。
:::

当$c$从$-2$变到$4$时，连通性的概率从$0.0006$变为$0.98$，$p$的变化量为$6/n$。边（@ex:gnp-has-edge）和三角形的阈值都是粗阈值。

## 计算连通分量

并查集结构能在几乎常数时间内将一个划分的两个类合并。

::: algorithm alg:gnp-components (用并查集求连通分量)
1. 从$n$个单点类开始：$\{0\}, \{1\}, \dots, \{n - 1\}$
2. 对于每条边$\{u, v\}$，合并$u$和$v$的类。
3. 按从大到小的顺序返回各类的大小
:::

最终，这些类就是各个连通分量。程序`Components`把每个类的大小存放在其根节点上。

```go file=examples/D4/gnp/gnp.go region=components
d := NewDSU(n)
for _, e := range edges {
    d.Union(e.U, e.V)
}
var sizes []int
for v := 0; v < n; v++ {
    if d.Find(v) == v {
        sizes = append(sizes, d.size[v])
    }
}
slices.SortFunc(sizes, func(a, b int) int { return b - a })
```

@fig:gnp-connectivity把@eq:gnp-connectivity与模拟结果作了对比。

::: figure fig:gnp-connectivity {fig=d4-gnp-connectivity width=1}
$G(n, (\ln n + c)/n)$连通的概率随$c$的变化，分别取$n = 100$、$1000$和$10\,000$（分别为 400、400 和 200 次运行，种子为 2026）。虚线是$e^{-e^{-c}}$。
:::

::: remark rem:gnp-gilbert-recursion (Gilbert 的精确公式)
设$C_n$为$G(n, p)$连通的概率。顶点1所在的连通块有$k$个顶点的概率为$\binom{n - 1}{k - 1} C_k (1 - p)^{k(n - k)}$。所以
$$ C_n = 1 - \sum_{k = 1}^{n - 1} \binom{n - 1}{k - 1} C_k \, (1 - p)^{k(n - k)} , \qquad C_1 = 1 . $$
Gilbert 在 1959 年给出了这个递推关系 [@gilbert1959]。在$p = \ln n / n$处，它分别给出$n = 100$、$400$和$1000$时的$C_n = 0.3886$、$0.3785$和$0.3740$。
:::

::: check chk:gnp-connectivity
1. 对于$n = 10^6$和$p = (\ln n + 2)/n$，$G(n, p)$连通的极限概率是多少？
2. 计算$\mathbb{E}[X^{\underline{2}}]$，其中$X$为$G(n, p)$的孤立顶点个数，求其在$p = \ln n / n$处的极限。
3. 使用@rem:gnp-gilbert-recursion求出$C_2$和$C_3$作为$p$的多项式。
:::
