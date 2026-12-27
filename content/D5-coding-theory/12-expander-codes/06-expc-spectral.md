---
title: 由特征值得到扩张
---

要直接检验@eq:expc-expansion，必须考察所有小集合。图的特征值容易计算，还能说明边分布得多均匀。本节中，码的位置是图的边，正如R. M. Tanner的工作[@tanner1981]那样。

## 关于边数的一个引理

设$G$是$N \ge 2$个顶点上的$d$-正则图，无自环和重边。其邻接矩阵$A$对称，因此有$N$个实特征值$\lambda_1 \ge \dots \ge \lambda_N$（@thm:spectral-real）。$A$的每行元素之和为$d$，所以全1向量$\mathbf{1}$是$d$的特征向量。没有特征值的绝对值更大：若$Ax = \mu x$且$|x_i|$是绝对值最大的元素，则$|\mu x_i| \le d|x_i|$。所以$\lambda_1 = d$。设
$$ \lambda = \max(|\lambda_2|, |\lambda_N|) . $$ {#eq:expc-lambda}
对于顶点集合$S$和$T$，设$e(S, T)$为满足$s \in S$$t \in T$的顶点对$(s, t)$的个数，使得$st$是一条边。因此$e(S, S)$是集合$S$内部边数的两倍。

::: lemma lem:expc-mixing (两组之间的边) {lean="none: needs an orthonormal basis of eigenvectors of the adjacency matrix and the second largest absolute eigenvalue; the proof is long"}
设$G$是$N \ge 2$个顶点上的$d$-正则图，$\lambda$如@eq:expc-lambda所定义。对任意顶点集$S$和$T$
$$ \Bigl| \, e(S, T) - \frac{d|S||T|}{N} \, \Bigr| \le \lambda \sqrt{|S||T|} . $$ {#eq:expc-mixing}
:::

::: proof
选择正交归一的特征向量$\mathbf{q}_1, \dots, \mathbf{q}_N$，对应于$\lambda_1, \dots, \lambda_N$，满足$\mathbf{q}_1 = \mathbf{1}/\sqrt{N}$。设$\mathbf{x}$和$\mathbf{y}$是$S$和$T$的0-1向量，并令$a_k = \mathbf{q}_k \cdot \mathbf{x}$和$b_k = \mathbf{q}_k \cdot \mathbf{y}$。由@eq:spectral-sum
$$ e(S, T) = \mathbf{x}^{\mathsf T} A \mathbf{y} = \sum_{k=1}^{N} \lambda_k a_k b_k . $$
这里$a_1 = |S|/\sqrt{N}$且$b_1 = |T|/\sqrt{N}$，所以第一项是$d|S||T|/N$。由柯西-施瓦茨不等式（@thm:cauchy-schwarz），其余各项之和的绝对值至多为
$$ \lambda \sum_{k \ge 2} |a_k b_k| \le \lambda \Bigl( \sum_k a_k^2 \Bigr)^{1/2} \Bigl( \sum_k b_k^2 \Bigr)^{1/2} = \lambda \sqrt{|S|} \sqrt{|T|} . $$
最后一步用了$\sum_k a_k^2 = |\mathbf{x}|^2 = |S|$，$T$同理。
:::

在随机图中，大约有$d|S||T|/N$对顶点相连。因此该引理说明，对于所有顶点集对（@fig:expc-mixing），具有小$\lambda$的图看起来像随机图。二部$d$-正则图有特征值$-d$，对应向量在一侧为$1$，另一侧为$-1$。于是$\lambda = d$，引理给不出有用的信息。

::: figure fig:expc-mixing {fig=d5-expc-mixing width=0.85}
$\mathbb{F}_{101}$上的图，其中$x$和$y$相连当且仅当$x - y$是非零平方数。它有$d = 50$和$\lambda = (1 + \sqrt{101})/2 \approx 5.52$。一个点对应一个随机对$(S, T)$。对于圆，$S$是随机的，而$T$是在$S$中邻居最多或最少的顶点。所有点都位于@eq:expc-mixing的两条直线之间。
:::

## 边上的码

设$G$是$N$个顶点上的$d$-正则图，并给它的$n = Nd/2$条边编号。设$C_0$是$[d, k_0, d_0]_q$码，称为内码。在每个顶点处选一个其$d$条边的顺序。由$G$和$C_0$构成的Tanner码由所有词$x \in \mathbb{F}_q^n$组成，满足在每个顶点处，其边上的$d$个字母构成$C_0$中的一个词。若内码是所有偶权词，则每个顶点是一个奇偶校验。

::: algorithm alg:expc-tanner (边上码的校验矩阵)
1. 输入：$G$的$n$条边的列表，以及$C_0$的校验矩阵$H_0$
2. 对每个顶点$v$，以及$H_0$的每一行$(h_1, \dots, h_d)$：
3. | 写一个长度为$n$的行，在$v$处第$k$条边的位置填$h_k$，其余位置填0
4. 输出：由$N(d - k_0)$行组成的矩阵
:::

::: lean alg:expc-tanner
:::

```go file=examples/D5/expander/expander.go region=tanner
var at []int // the edges at v
for e, uv := range edges {
    if uv[0] == v || uv[1] == v {
        at = append(at, e)
    }
}
for _, check := range inner {
    row := make([]int, len(edges))
    for k, e := range at {
        row[e] = check[k]
    }
    h = append(h, row)
}
```

::: theorem thm:expc-tanner-distance (边上码的速率与距离) {lean="none: rests on lem:expc-mixing"}
设$G$是$N \ge 2$个顶点上的$d$-正则图，$d \ge 1$和$\lambda$如@eq:expc-lambda所定义。设内码的速率为$r_0 = k_0/d$，相对距离为$\delta_0 = d_0/d$，并设$n = Nd/2$。则Tanner码的速率至少为$2r_0 - 1$，每个非零码字的权至少为
$$ n \, \delta_0 \Bigl( \delta_0 - \frac{\lambda}{d} \Bigr) . $$ {#eq:expc-tanner-distance}
:::

::: proof
校验矩阵有$N(d - k_0) = Nd(1 - r_0) = 2n(1 - r_0)$行。由@prop:expc-ldpc-rate可知，速率至少为$1 - 2(1 - r_0) = 2r_0 - 1$。

设$F$是非零码字中字母非零的边的集合，设$S$是这些边的端点集合。在$S$的每个顶点处，这些字母构成$C_0$中的一个非零词，所以至少有$d_0$条$F$中的边与此顶点相接。$F$的每条边的两个端点都在$S$中。由@lem:expc-mixing
$$ d_0 |S| \le 2|F| \le e(S, S) \le \frac{d|S|^2}{N} + \lambda|S| . $$
除以$d|S|$：得到$|S| \ge N(\delta_0 - \lambda/d)$。所以$|F| \ge d_0|S|/2 \ge \frac{Nd}{2} \, \delta_0 (\delta_0 - \lambda/d)$。
:::

这个界只在$\delta_0 > \lambda/d$时说明问题。它对顶点处边的任意顺序都成立。

::: example ex:expc-k8 ($K_8$的边上的Hamming码)
完全图$K_8$的每个顶点有7条边，因此内码可以是$[7, 4, 3]$码（@fig:expc-zemor）。这里$n = 28$。邻接矩阵是$J - I$与全1矩阵$J$的差，所以其特征值为$7$和$-1$，且$\lambda = 1$。速率至少为$1/7$，因此维度至少为4。非零码字的权值至少为$28 \cdot \frac{3}{7} \cdot \frac{2}{7} \approx 3.4$，所以最小距离至少为4。我们按另一端对$v$中的边进行排序，并取@ex:expc-seven的矩阵。程序求得维度为6，最小距离为6。
:::

::: figure fig:expc-zemor {fig=d5-expc-zemor width=0.62}
@ex:expc-k8中一个权值为6的码字。暗边携带字母1。在$S$的四个顶点处，每处有三条暗边相交，它们构成内码的一个权值为3的码字。
:::

## 好家庭与解码器

若一个$d$-正则图的除$d$和$-d$以外的每个特征值的绝对值都至多为$2\sqrt{d - 1}$，则称它为Ramanujan图。A. Lubotzky、R. Phillips和P. Sarnak构造了$d = p + 1$的这种图的无穷族，对每个使$p - 1$能被4整除的素数$p$成立[@lubotzky1988]。其中有不含特征值$-d$的族，那里$\lambda/d < 2/\sqrt{d}$。取固定的$\delta_0$，满足$0 < \delta_0 < 1/2$和$h_2(\delta_0) < 1/2$，以及速率大于$1/2$、相对距离至少为$\delta_0$的二元内码。由@prop:cbd-random-good，当$d$足够大时这些内码存在。若$d$足够大，则$\delta_0 > 2/\sqrt{d}$，且一个图族的Tanner码是渐近好的。D22（谱图理论与扩张图）将讨论这样的图。

G. Zémor改进了这些码的译码器。他取一个二部图，使左顶点处的边互不相交，右顶点处的边也互不相交。一轮在所有左顶点处译内码，下一轮在所有右顶点处译内码，依此类推。

::: proposition prop:expc-zemor (Zémor的译码器，陈述) {lean="none: the decoder of Zemor is not in Mathlib; the book gives no proof"}
设$G$是$d$-正则二部图，每侧有$N$个顶点，$\lambda$是它的第二大特征值。设内码为二元码，最小距离为$d_0 = \delta_0 d > 3\lambda$，并固定$0 < \beta < 1$。则交替轮次的译码器能纠正所有至多
$$ \beta \, \frac{\delta_0}{2} \Bigl( \frac{\delta_0}{2} - \frac{\lambda}{d} \Bigr) n $$
个错误的错误模式，其中$n = Nd$，共需$O(\log n)$轮。对固定的$d$，所有轮次合计可在$O(n)$次运算内完成。
:::

该定理出自[@zemor2001]。我们采用[@barg2005, 引理 2]中的陈述。@exr:expc-bipartite-edges证明了这些码的距离界。

::: check chk:expc-spectral
1. 图$K_8$有$d = 7$和$\lambda = 1$。对于两个不相交的4个顶点集合，@lem:expc-mixing对$e(S, T)$说了什么？真实值是多少？
2. 哪个内码使$C(G)$成为这样的码：其码字是每个顶点度数均为偶数的边集？在$d = 10$和$\lambda = 4$下，@thm:expc-tanner-distance对其距离说了什么？
3. 内码的速率是$1/2$。@thm:expc-tanner-distance的速率界说了什么？
:::
