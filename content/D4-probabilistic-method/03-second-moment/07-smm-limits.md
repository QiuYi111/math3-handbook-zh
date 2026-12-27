---
title: 当二阶矩失效时
---

当少数罕见结果承担了大部分均值时，方差会很大，方法就会失效。我们在@sec:fmm-limits的图中，找出出现这一现象时$p$的整个取值范围。

## 含有一个稠密部分的图

设$H$为顶点1、2、3、4上的$K_4$，再加一个顶点5，并与顶点1相连。它有$v = 5$个顶点和$e = 7$条边，所以$e/v = 7/5$。它的部分$K_4$每顶点的边数为$6/4 = 3/2$，比$H$本身还多。@fig:smm-unbalanced画出了$H$，以及两个计数的平均值中$n$的指数。

::: figure fig:smm-unbalanced {fig=d4-smm-unbalanced width=1}
(a) 图$H$：顶点1到4上画得较粗的$K_4$，以及连到顶点5的一条悬挂边。它的每条边对应$7/5$个顶点，其$K_4$的值为$3/2$。(b) 当$p = n^{-a}$时，$n$在$\mathbb{E} X_H$中的指数$5 - 7a$，以及$\mathbb{E} X_{K_4}$中的指数$4 - 6a$（其中$0.6 \le a \le 0.8$）。在区间$2/3 < a < 5/7$内，前者为正，后者为负。
:::

::: proposition prop:smm-unbalanced (均值很大，却没有副本）{lean="none: 固定图在 `G(n, p)` and asymptotics; the proof is long"}
设$H$为上面的图，设$p = n^{-a}$，其中$2/3 < a < 5/7$。设$X_H$为$G(n, p)$中$H$的副本数。则
$$ \mathbb{E} X_H \to \infty , \qquad \mathbb{P}(X_H > 0) \to 0 , \qquad \frac{\operatorname{Var} X_H}{(\mathbb{E} X_H)^2} \to \infty . $$
:::

::: proof
$H$的自同构固定顶点1和5，并置换2、3和4，因此$a_H = 6$。由@eq:smm-xh-mean，
$$ \mathbb{E} X_H = \frac{n (n - 1)(n - 2)(n - 3)(n - 4)}{6} \, p^7 \ge \frac{n^5 p^7}{6 \cdot 2^5} = \frac{n^{5 - 7a}}{192} $$
对$n \ge 8$成立。由于$a < 5/7$，这趋于无穷大。每个$H$的副本都包含一个$K_4$的副本。因此，由一阶矩和@eq:smm-k4-mean，
$$ \mathbb{P}(X_H > 0) \le \mathbb{P}(X_{K_4} > 0) \le \mathbb{E} X_{K_4} \le \frac{n^{4 - 6a}}{24} \to 0 , $$
因为$a > 2/3$。对于最后一个结论，@thm:smm-paley-zygmund中$\theta = 0$的情形给出$\mathbb{E}[X_H^2] / (\mathbb{E} X_H)^2 \ge 1 / \mathbb{P}(X_H > 0) \to \infty$。比值$\operatorname{Var} X_H / (\mathbb{E} X_H)^2$就是这个商减去1。
:::

如果一个计数以高概率为0，那么它的二阶矩远大于其均值的平方。方差来自罕见事件$G$出现$K_4$。则$X_H$大约等于$4np \to \infty$，因为$K_4$的每个顶点大约有$np$个邻居在它外部。两个具有相同$K_4$且在同一点连接悬挂边的$H$副本共享6条边，这些配对使得$\Delta$变得很大。

所以$H$的阈值不是$n^{-5/7}$（即均值变得很大的地方），而是$n^{-2/3}$，即其最稠密部分的阈值。在$n^{-2/3}$之上，出现一个$K_4$，随之出现一个$H$的副本。第四章证明，每个固定图的阈值都是这样由其最稠密部分决定的。

## 其他情形下的极限

当$\mathbb{E} X$保持有界时，二阶矩法不能给出$\mathbb{P}(X = 0)$的极限，例如在$K_4$的阈值处。第九章用Janson不等式求出这个极限。它还可以给出$\mathbb{P}(X = 0)$的指数级小上界，而@thm:smm-second-moment只给出$n$的幂次界。

对于素因子个数$\omega(n)$，二阶矩给出了@thm:smm-hardy-ramanujan的集中性，但通过矩方法证明@prop:smm-erdos-kac时需使用所有矩。图$G(n, 1/2)$的色数并非小结构的计数。第七章利用P3的鞅证明了其集中性，第九章求得其一阶值$n / (2 \log_2 n)$。

::: check chk:smm-limits
1. 对于$p = n^{-0.7}$，$n$在$\mathbb{E} X_H$和$\mathbb{E} X_{K_4}$中的指数分别是多少？
2. 设$H'$为一个带悬挂边的三角形。$p$在什么范围内$\mathbb{E} X_{H'} \to \infty$且$X_{H'} = 0$以高概率成立？
3. 当$\mathbb{E} X > 0$时，为什么$X = 0$以高概率能推出$\operatorname{Var} X / (\mathbb{E} X)^2 \to \infty$？
:::
