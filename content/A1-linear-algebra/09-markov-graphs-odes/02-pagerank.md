---
title: 排列网页
---

搜索引擎对一个查询会找到成千上万个网页，必须决定先显示哪些。1998年，谢尔盖·布林和拉里·佩奇提出，根据网页之间的链接来给网页排名@brin1998。从网页$j$指向网页$i$的链接，是对网页$i$投的一票，权重为$j$。但来自重要网页的一票，应比来自陌生网页的一票更有分量。因此，一个网页的排名取决于指向它的网页的排名，而这些排名由一个方程组定义。本节说明，这个方程组求的是马尔可夫链的平稳态，而幂法能求出它。

## 链接矩阵

给页面编号$1, \dots, n$，设页面$j$有$d_j$个指向其他页面的链接。页面$j$把它的排名平均分给它所链接的每个页面。那么排名$r_1, \dots, r_n$应满足
$$ r_i = \sum_{j \text{ links to } i} \frac{r_j}{d_j} \qquad \text{for each } i . $$
写成矩阵形式就是$\mathbf{r} = M\mathbf{r}$，其中链接矩阵$M$的对应项为$m_{ij} = 1/d_j$，如果页面$j$链接到页面$i$；否则为0。$M$的第$j$列有$d_j$个元素$1/d_j$，所以该列之和为1。如果每个页面至少有一个链接，那么$M$是随机矩阵，且总和为1的排名向量是$M$的平稳态。

$M$的链有直观的图示。随机浏览者从某个页面出发，每一步随机选择该页的一个链接跳转。$M^k\mathbf{x}_0$的第$i$个分量是浏览者在$k$次点击后位于页面$i$的概率。平稳态给出了长时间持续点击的浏览者在每个页面上停留时间的比例。

::: example ex:mk-four-pages (四页的网络)
第1页链接到第2页和第3页，第2页链接到第3页，第3页链接到第1页，第4页链接到第1页和第3页。然后
$$ M = \begin{bmatrix} 0 & 0 & 1 & \tfrac12 \\ \tfrac12 & 0 & 0 & 0 \\ \tfrac12 & 1 & 0 & \tfrac12 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
方程$M\mathbf{r} = \mathbf{r}$即$r_4 = 0$、$r_2 = r_1/2$、$r_1 = r_3 + r_4/2$和$r_3 = r_1/2 + r_2 + r_4/2$。所以$r_4 = 0$、$r_3 = r_1$，且$\mathbf{r} = (0.4, 0.2, 0.4, 0)$。第1页和第3页并列第一，第4页没有页面链接到它，排名为0。
:::

真实网页的链接矩阵有三个问题。第一，没有链接的页面给出一个零列，这时$M$不是随机矩阵。第二，一组只相互链接的页面会困住浏览者，其他页面的排名为0，就像第4页那样。如果网中有两组这样的页面，平稳态就不唯一，如同@ex:mk-non-convergent中的单位矩阵。第三，浏览者可能沿着一个循环一直绕下去，这时$M^k\mathbf{x}_0$未必收敛。布林和佩奇用一个改动同时解决了这三个问题。

## 阻尼

每一步，浏览者以概率$\alpha$沿一个随机链接前进，以概率$1 - \alpha$在所有$n$个页面中随机跳转到一个页面。布林和佩奇取了$\alpha = 0.85$。在没有链接的页面上，浏览者总会跳转，所以我们先把$M$的每个零列换成列$\mathbf{1}/n$。这样$M$就是随机矩阵，浏览者的链的矩阵为
$$ G = \alpha M + \frac{1 - \alpha}{n} J , $$ {#eq:mk-google}
其中$J = \mathbf{1}\mathbf{1}^{\mathsf T}$是全为1的$n \times n$矩阵。数字$\alpha$是[阻尼因子]{.idx}。网页的**PageRank**是$G$的稳态。

$G$的每一列是$\alpha$倍的概率向量加上$(1 - \alpha)$倍的概率向量$\mathbf{1}/n$，因此$G$是随机矩阵，且$G$的每个元素至少为$(1 - \alpha)/n > 0$。由@thm:perron-positive可知，$G$恰好有一个稳态$\mathbf{r}$，其所有元素均为正，且$G$链从任意初始状态都收敛到$\mathbf{r}$。阻尼同时修复了三个缺陷。它还控制了收敛速度。

::: proposition prop:mk-pagerank-rate ($G$的第二个特征值)
设$M$为一个随机矩阵，$0 \le \alpha < 1$、$G$如@eq:mk-google所述。$G$的每个特征值$\lambda \ne 1$都有$|\lambda| \le \alpha$。
:::

::: proof
设 $G\mathbf{v} = \lambda\mathbf{v}$，并设 $\mathbf{v} \ne \mathbf{0}$ 和 $\lambda \ne 1$。由于 $\mathbf{1}^{\mathsf T}G = \mathbf{1}^{\mathsf T}$，得 $\lambda\,\mathbf{1}^{\mathsf T}\mathbf{v} = \mathbf{1}^{\mathsf T}G\mathbf{v} = \mathbf{1}^{\mathsf T}\mathbf{v}$，因而 $\mathbf{1}^{\mathsf T}\mathbf{v} = 0$。接着 $J\mathbf{v} = \mathbf{1}(\mathbf{1}^{\mathsf T}\mathbf{v}) = \mathbf{0}$，且 $\lambda\mathbf{v} = G\mathbf{v} = \alpha M\mathbf{v}$。若 $\lambda = 0$，则无需证明。若不然，则 $\alpha \ne 0$，且 $\mathbf{v}$是 $M$ 的属于特征值 $\lambda/\alpha$ 的特征向量。由 @thm:stochastic-eigenvalue 得 $|\lambda/\alpha| \le 1$。
:::

::: lean prop:mk-pagerank-rate
:::

由@eq:mk-expansion可知，幂方法在$G$上每一步至少能提升$\alpha$倍，无论网页结构如何。借助$\alpha = 0.85$，五十步可将误差减少$0.85^{50} \approx 3 \cdot 10^{-4}$，142步则减少$10^{-10}$。此结论适用于八页网页，也适用于数十亿页的网页。

::: example ex:mk-four-damped (有阻尼的四页纸)
对于@ex:mk-four-pages和$\alpha = 0.85$的网络，$G$的每一项是$0.85\,m_{ij} + 0.0375$。来自$\mathbf{1}/4$的幂方法给出
$$ \mathbf{r} = (0.3797,\ 0.1989,\ 0.3839,\ 0.0375) . $$
第4页现在的排名是$0.0375 = 0.15/4$：没有其他页面链接到它，因此浏览者只能通过跳跃到达该页面。第3页的排名略高于第1页，因为它汇集了三个页面的链接。
:::

## 算法

::: algorithm alg:pagerank (PageRank（网页排名）)
1. 根据链接构建$G$：每个元素为$(1 - \alpha)/n$；若第$j$页有链接，就在第$j$列中为它的每条链接加上$\alpha/d_j$；若第$j$页没有链接，就在第$j$列的每个位置加上$\alpha/n$。
2. 从$\mathbf{x} = \mathbf{1}/n$开始
3. 迭代链 $\mathbf{x} \gets G\mathbf{x}$ 由 @alg:markov-iterate 直到连续两步结果一致
:::

```go file=examples/A1/markov/pagerank.go region=matrix
g := make(Matrix, n)
for i := range g {
    g[i] = make([]float64, n)
}
for j := range n {
    for i := range n {
        g[i][j] = (1 - alpha) / float64(n) // the jump to a random page
    }
    if len(links[j]) == 0 { // a page with no links: jump anywhere
        for i := range n {
            g[i][j] += alpha / float64(n)
        }
        continue
    }
    for _, i := range links[j] {
        g[i][j] += alpha / float64(len(links[j]))
    }
}
return g
```

```go file=examples/A1/markov/pagerank.go region=power
n := len(g)
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n) // start with the uniform vector
}
return Iterate(g, x, tol, max) // the entries stay positive and add up to 1
```

@fig:pagerank-web展示了一个包含八页的网页网络及其排名。@fig:pagerank-convergence展示了三种阻尼因子下该方法的收敛速度。对于这个网络，$G$的第二个特征值大小恰好为$\alpha$，因为第5至第8页只在彼此之间链接，浏览者在这些页面之间会在第5页和其他页面之间交替访问。因此，@prop:mk-pagerank-rate中的界限是紧的。

::: figure fig:pagerank-web {fig=a1-pagerank-web width=0.75}
一个由八页组成的网页网络。每条箭头代表一个链接，每个圆盘的面积与其页面的PageRank成正比，比例为$\alpha = 0.85$。第5至第8页仅在彼此之间建立链接；第5页收集了第4、第6、第7和第8页的链接，其PageRank最高，为0.31。
:::

::: figure fig:pagerank-convergence {fig=a1-pagerank-convergence width=0.7}
幂方法在@fig:pagerank-web的网络矩阵$G$上的误差$\sum_i |x_i - r_i|$，以10的幂为刻度，阻尼因子分别为0.85、0.95和0.99。每条线的斜率都是$\log_{10} \alpha$：当$\alpha = 0.85$时，走100步后误差低于$10^{-7}$；但当$\alpha = 0.99$时，误差仍约为$0.1$。
:::

一个真实的网络有数十亿个页面，而$G$没有零元素，因此没有计算机能存储它。但计算乘积$G\mathbf{x}$并不需要$G$。对于概率向量$\mathbf{x}$，有$J\mathbf{x} = \mathbf{1}$，所以
$$ G\mathbf{x} = \alpha M\mathbf{x} + \frac{1 - \alpha}{n}\mathbf{1} . $$
矩阵$M$中每个链接对应一个元素，乘积$M\mathbf{x}$每条链接需进行一次乘法运算。没有链接的页面会同等增加每个元素的值，程序只需一次遍历即可完成该操作。

::: pitfall pit:mk-damping (更大的$\alpha$并不更好)
当$\alpha$接近1时，矩阵$G$更接近网络的链接，但方法变慢，而且当$\alpha$变化时，排名也会大幅变化。对于@fig:pagerank-web的网络，第1页的排名在$\alpha = 0.85$时为$0.12$，在$\alpha = 0.99$时为$0.03$。第5到第8页组成的群体几乎占住了全部排名，正如@ex:mk-four-pages的无阻尼链把排名从第4页吸走一样。
:::

::: check chk:mk-pagerank
1. 写出三页网页的链接矩阵$M$，其中每一页都链接到另外两页。在$\alpha$的每一种取值下，它的PageRank是多少？
2. 在@eq:mk-google中，$G$对于$\alpha = 0$是什么？它的稳态是什么？
3. 为什么@thm:perron-positive不足以证明该方法对$\alpha = 1$收敛？
:::
