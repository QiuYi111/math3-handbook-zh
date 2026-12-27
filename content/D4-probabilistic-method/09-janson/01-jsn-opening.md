---
title: 不含三角形的概率
---

设$X$为$G(n, p)$中三角形的个数。$\binom{n}{3}$个三元组中，每个以概率$p^3$构成一个三角形，所以$\mathbb{E} X = \binom{n}{3} p^3$。当$p = c/n$时，该计数趋近于均值为$c^3/6$的泊松分布，且$\mathbb{P}(X = 0) \to e^{-c^3/6}$（@prop:gnp-cycles-poisson）。本章对所有的$p$讨论同一个问题，并给出对每个$n$都成立的界。

## 形式为$B_i \subseteq R$的事件

三角形是这一普遍情形的一个例子。随机集合$R$独立地取有限集合中的每个点，而每个事件要求某个固定的集合包含在$R$中。

::: definition def:jsn-setting (Janson 的框架)
设$\Omega$为有限集，对每个$x \in \Omega$令$p_x \in [0, 1]$。设$R$是$\Omega$的随机子集，其中每个$x$以概率$p_x$独立地属于该子集。设$B_1, \dots, B_m$为$\Omega$的子集，满足$m \ge 0$，并设$A_i$为事件$B_i \subseteq R$。当$B_i \cap B_j \ne \emptyset$时，对于$i \ne j$，记作$i \sim j$。定义
$$ \mu = \sum_{i=1}^{m} \mathbb{P}(A_i) , \qquad \Delta = \sum_{(i, j) : \, i \sim j} \mathbb{P}(A_i \cap A_j) , $$ {#eq:jsn-mu-delta}
其中$\Delta$是有序对的求和。
:::

::: lean def:jsn-setting
:::

这里$\mathbb{P}(A_i) = \prod_{x \in B_i} p_x$，$\mathbb{P}(A_i \cap A_j) = \prod_{x \in B_i \cup B_j} p_x$。集合$B_i$不必互不相同，而$B_i = \emptyset$给出一个概率为$1$的事件。若$i \ne j$且$i \not\sim j$，则$A_i$和$A_j$依赖于不相交的点集，因此相互独立。所以关系$\sim$在@def:smm-delta中是允许的，而$\mu$和$\Delta$是第3章中的和。发生的事件个数$X = \sum_i \mathbf{1}_{A_i}$的均值为$\mu$。

每个$A_i$都是递增事件：若$R$包含$B_i$，则每个更大的集合也包含$B_i$。用第8章的语言说，$A_i$是$\Omega$中所有包含$B_i$的子集构成的上集（@def:corr-up-set）。没有$A_i$发生的事件是$\bigcap_i A_i^c$，即事件$X = 0$。

::: example ex:jsn-triangles (G(n, p) 的三角形)
设$\Omega$为$K_n$的$\binom{n}{2}$个顶点对的集合，其中$n \ge 3$，并设每个$p_x = p$，于是$R$是$G(n, p)$的边集。对每个由三个顶点组成的$T$，令$B_T$为其中三对的集合。则$A_T$是$T$构成三角形的事件，且$\mu = \binom{n}{3} p^3$。两个三元组在共享一对顶点时有$T \sim T'$，也就是当$|T \cap T'| = 2$时。一个三元组与$3(n - 3)$个其他三元组共享一对顶点，两个三角形的并集有$5$条边。所以
$$ \Delta = 3 (n - 3) \binom{n}{3} p^5 = 3 (n - 3) p^2 \mu . $$ {#eq:jsn-triangle-delta}
:::

两个共用一个顶点的三元组给出独立事件，因为它们不共享任何一对顶点。@fig:jsn-pairs展示了两类对。当$n = 6$时，有$20$个三元组和$380$个不同的三元组有序对：其中$180$对共享一条边，$180$对共享一个顶点，$20$对互不相交。

::: figure fig:jsn-pairs {fig=d4-jsn-pairs width=1}
$K_n$ 中的两类三角形对。(a) 三角形$123$和$234$共享边$23$。两者同时出现的概率为$p^5$，这一对计入$\Delta$。(b) 三角形$123$和$345$共享顶点$3$但不共享边。它们相互独立，同时出现的概率为$p^6$，这一对不计入$\Delta$。
:::

## 从Harris不等式得到一个下界

事件$A_i^c$是递减的，因此哈里斯不等式从下方界定它们的交集概率，使其不小于乘积（@cor:corr-harris-product）。假设对每个$i$都有$\mathbb{P}(A_i) \le \varepsilon < 1$。对于$0 \le x < 1$，有$\ln(1 - x) \ge -x/(1 - x)$，所以$1 - \mathbb{P}(A_i) \ge \exp(-\mathbb{P}(A_i)/(1 - \varepsilon))$。因此
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \ge \prod_{i=1}^{m} \big( 1 - \mathbb{P}(A_i) \big) \ge e^{-\mu / (1 - \varepsilon)} . $$ {#eq:jsn-harris}
当所有$\mathbb{P}(A_i)$都很小时，下界接近$e^{-\mu}$，即独立事件的值。对于$G(100, 0.03)$，乘积为$(1 - 0.03^3)^{161700} = 0.0127$，与$e^{-\mu}$在四位数字上一致。

不等式@eq:jsn-harris无需对依赖关系作任何假设。本章其余部分需要一个上界。这个上界一般不能是$e^{-\mu}$：在$G(6, 1/2)$中，乘积为$(7/8)^{20} \approx 0.0692$，而无三角形的精确概率为$5789/32768 \approx 0.177$（@ex:corr-no-triangle）。该上界必须用到$\Delta$。

## 用程序估算

程序可以通过抽样来估算$\mathbb{P}(X = 0)$。它用固定的种子抽取许多个图$G(n, p)$，并统计其中没有三角形的图的数量。

::: algorithm alg:jsn-triangle-free (通过抽样估计无三角形的概率)
1. 固定随机生成器的种子，并把计数设为$0$
2. 重复$T$次：抽取$G(n, p)$，只访问构成边的点对；从一条边到下一条边之间跳过的点对数为几何分布，参数为$p$
3. 检验三角形：对每一对$u < v$，若它是一条边，就比较$u$的邻居的比特行与$v$的邻居的比特行。如果没有一条边的两个端点有共同的邻居，就把$1$加到计数上
4. 返回计数除以$T$的结果
:::

抽取一个样本大约需要$p n^2 / 2$步，检验要访问全部$\binom{n}{2}$个点对。估计值$q$的标准误差为$\sqrt{q (1 - q)/T}$。当$T = 20000$时，该误差至多为$0.0036$。

```go file=examples/D4/janson/janson.go region=triangle-free
free := 0
for t := 0; t < trials; t++ {
    if !Random(n, p, rng).HasTriangle() {
        free++
    }
}
return float64(free) / float64(trials), nil
```

@fig:jsn-opening展示了$n = 100$的估算值。对于较小的$pn$，它们与$e^{-\mu}$一致。对于较大的$pn$，它们位于$e^{-\mu}$之上，大约在$pn = 3$处高出$1.5$倍。存在$\mu = 4.37$，此时$\Delta = 3 \cdot 97 \cdot 0.03^2 \cdot \mu = 1.14$已不再很小。

::: check chk:jsn-opening
1. 在@ex:jsn-triangles中，对$n = 6$和$p = 1/2$，求$\mu$和$\Delta$。
2. 对于哪些$n$和$p$，三角形族具有$\Delta \ge \mu$？
3. 设$\Omega = \{1, 2, 3\}$，每个$p_x = 1/2$，$B_1 = \{1, 2\}$，$B_2 = \{2, 3\}$。求$\mu$、$\Delta$和$\mathbb{P}(A_1^c \cap A_2^c)$。
:::
