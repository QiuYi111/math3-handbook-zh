---
title: 类型、标记与密度
---

## 带有标记顶点的图

我们固定本章始终使用的一类图 $\mathcal{G}$。它可以是所有图构成的类，也可以是对某个$H$不含$H$的所有图构成的类。我们需要三个性质：每个与成员同构的图都是成员；每个成员的诱导子图都是成员；对于每个$n \ge 0$，都存在一个包含$n$个顶点的成员。对于不含$H$的图，若$H$至少有一条边，则这三个性质都成立，因为无边的图也是成员。现在我们标记$k$个顶点，并给它们编号。

::: definition def:flga-type (类型)
大小为$k \ge 0$的类型是顶点集为$[k]$的图$\sigma \in \mathcal{G}$。大小为0的唯一类型是空类型，记作$\emptyset$。
:::

顶点数不同的同构类型算作不同的类型。顶点为1、2、3且只有边$12$的类型，与只有边$13$的类型不同。大小为1的唯一类型记作$1$。

::: definition def:flga-flag (旗帜)
设$\sigma$是大小为$k$的类型。类型$\sigma$的**标记**（或称*$\sigma$-标记*）是一对$F = (M, \theta)$，其中图$M \in \mathcal{G}$，单射$\theta \colon [k] \to V(M)$。条件是：在$\sigma$中$i$与$j$相邻，当且仅当在$M$中$\theta(i)$与$\theta(j)$相邻。顶点$\theta(1), \dots, \theta(k)$称为*根*。标记$F$的*大小*是$M$的顶点总数，包括根。

$\sigma$-标记$(M, \theta)$与$(M', \theta')$之间的同构是双射$\alpha \colon V(M) \to V(M')$，它保持边和非边，并对每个$i \in [k]$满足$\alpha(\theta(i)) = \theta'(i)$。
:::

对于每个$\ell \ge k$，令$\mathcal{F}^\sigma_\ell$为所有大小为$\ell$的$\sigma$-标记构成的集合，其中同构的标记算作同一个。当$\sigma = \emptyset$时，标记就是图，而$\mathcal{F}^\emptyset_\ell$列出$\mathcal{G}$中$\ell$个顶点上的所有图，同构的图只算一次。

最小的$\sigma$-标记就是$\sigma$本身，以恒等映射为$\theta$。它是大小为$k$的唯一标记，我们记作$1_\sigma$。@fig:flga-flags展示了一个大小为2的类型的全部大小为3的标记。

::: figure fig:flga-flags {fig=d7-flga-flags width=1}
左图是含两个相邻顶点的类型，右图是它在所有图类中大小为3的四个标记。根画成带编号的方块，第三个顶点画成圆圈。中间两个标记不同，因为同构必须把根1映到根1。
:::

::: example ex:flga-one-root (只有一个根的标记)
设$\mathcal{G}$为所有图构成的类，且$\sigma = 1$。大小为2的标记有两种：在$e$中，根与另一个顶点相邻；在$\bar e$中，它们不相邻。大小为3的标记有六种。设$r$为根，$x, y$为其他顶点。这些名称将在全章中使用。

| 标记 | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| 边数 | 无 | $rx$ | $xy$ | $rx$,$ry$ | $rx$,$xy$ | $rx$,$ry$,$xy$ |

在不含三角形的图类中，缺少$\alpha_5$，只剩五个标记。
:::

## 密度

::: definition def:flga-density (标记的密度)
设$\sigma$是大小为$k$的类型，$F$是大小为$\ell$的$\sigma$-标记，$(G, \theta)$是大小为$n \ge \ell$的$\sigma$-标记。从$G$中随机等概率地选取$\ell - k$个非根顶点，组成集合$S$。**标记密度**$p(F; (G, \theta))$是$S$与所有根共同张成的标记同构于$F$的概率。
:::

更精确地说，这个标记是$(G[S \cup \theta([k])], \theta)$。当$G$的根明确时，我们写作$p(F; G)$。当$\sigma = \emptyset$时，它表示从$G$中随机选取的$\ell$个顶点张成一个与$F$同构的诱导子图的概率。当$\sigma = 1$且根为$v$时，有$p(e; (G, v)) = \frac{d(v)}{n-1} = x_v$。在所有情形下，都有$p(1_\sigma; G) = 1$。

对于两个$\sigma$-标记$F_1, F_2$，其大小分别为$\ell_1, \ell_2$和$n \ge \ell_1 + \ell_2 - k$，我们随机等概率地选取一对互不相交的非根顶点集合$(S_1, S_2)$，它们分别有$\ell_1 - k$和$\ell_2 - k$个元素。设$p(F_1, F_2; G)$是如下事件的概率：$S_1$与根张成一个$F_1$的副本，同时$S_2$与根张成一个$F_2$的副本。$S_1$与$S_2$之间的边可以任意。

::: lemma lem:flga-chain (链式法则)
设$\sigma$是一种大小为$k$的类型。

1. 设$F$为一个大小为$\ell$的$\sigma$-旗，设$\ell \le m \le n$，且设$G$为一个大小为$n$的$\sigma$-旗。则
$$ p(F; G) = \sum_{M \in \mathcal{F}^\sigma_m} p(F; M) \, p(M; G) . $$ {#eq:flga-chain}
2. 设$F_1, F_2$是大小为$\ell_1, \ell_2$的$\sigma$-标记，设$\ell_1 + \ell_2 - k \le m \le n$，且设$G$是大小为$n$的$\sigma$-标记。则
$$ p(F_1, F_2; G) = \sum_{M \in \mathcal{F}^\sigma_m} p(F_1, F_2; M) \, p(M; G) . $$ {#eq:flga-chain-pairs}
:::

::: proof
先随机选取$G$的$m - k$个非根顶点，组成集合$T$，再随机选取$\ell - k$个元素，组成集合$S \subseteq T$。$G$中没有任何非根顶点在这次选取中享有特殊地位，所以同样大小的集合$S$概率相同。因此，$p(F; G)$就是$S$与根张成$F$的概率。集合$T$与根恰好张成一个$M \in \mathcal{F}^\sigma_m$，在同构意义下唯一；这里我们用到了$\mathcal{G}$对$G$的诱导子图封闭。该标记以概率$p(M; G)$为$M$。在这个条件下，$S$以概率$p(F; M)$给出$F$。对$M$求和，得到@eq:flga-chain。

对于第二部分，先选取$T$，然后在$T$中随机选取一对不相交的集合。由于$m - k \ge (\ell_1 - k) + (\ell_2 - k)$，两者都能容纳下。同样，$G$中所有不相交的集合对概率相同，同样的求和得到@eq:flga-chain-pairs。
:::

@fig:flga-chain展示了这两个步骤。公式@eq:flga-edge-density是单条边的链式法则，其中$\ell = 2$、$m = 3$，且没有根。

::: figure fig:flga-chain {fig=d7-flga-chain width=0.8}
带一个根的链式法则。根$r$是方块。大圆是$G$。根与中间圆中的随机集合$T$张成一个大小为5的标记$M$。两个实心顶点组成随机集合$S \subseteq T$，根与$S$张成一个大小为3的标记$F$。
:::

## 两个密度的乘积

在很大的图中，两个固定大小的随机集合几乎总是不相交，不相交的概率至多为1减去一个阶为$\frac1n$的量。

::: lemma lem:flga-product (密度的乘积)
设$F_1, F_2$是大小为$\ell_1, \ell_2$的$\sigma$-标记，其中$\sigma$的大小为$k$。设$G$是大小为$n$的$\sigma$-标记，满足$n > k$且$n \ge \ell_1 + \ell_2 - k$。则
$$ \bigl\lvert p(F_1; G) \, p(F_2; G) - p(F_1, F_2; G) \bigr\rvert \le \frac{(\ell_1 - k)(\ell_2 - k)}{n - k} . $$
:::

::: proof
按@def:flga-density中的方式分别独立选取$S_1$和$S_2$。设$A$为如下事件：$S_1$得到$F_1$，且$S_2$得到$F_2$。由独立性，$\mathbb{P}(A) = p(F_1; G)\, p(F_2; G)$。设$D$为事件$S_1 \cap S_2 = \emptyset$。它的概率为正，因为$n \ge \ell_1 + \ell_2 - k$。在条件$D$下，所有不相交的集合对等可能，所以$\mathbb{P}(A \mid D) = p(F_1, F_2; G)$。

写成$\mathbb{P}(A) = \mathbb{P}(A \cap D) + \mathbb{P}(A \cap \overline{D})$，其中$\overline D$是对立事件。则
$$ \mathbb{P}(A) - \mathbb{P}(A \mid D) = \mathbb{P}(A \cap \overline{D}) - \mathbb{P}(\overline{D}) \, \mathbb{P}(A \mid D) . $$
右边的两个概率都介于0和$\mathbb{P}(\overline{D})$之间，所以左边的绝对值至多为$\mathbb{P}(\overline D)$。$n - k$个非根顶点中的每一个都以概率$\frac{\ell_1 - k}{n - k}$属于$S_1$，并以概率$\frac{\ell_2 - k}{n - k}$属于$S_2$，而且这些事件相互独立。所以公共元素的平均个数是$(n - k) \cdot \frac{(\ell_1 - k)(\ell_2 - k)}{(n-k)^2}$。至少有一个公共元素的概率不超过这个平均值。
:::

::: example ex:flga-products (两个最小标记的乘积)
取所有图构成的类，设$\sigma = 1$，$F_1, F_2 \in \{e, \bar e\}$，$m = 3$。对@ex:flga-one-root的六个标记$M$，计算$p(F_1, F_2; M)$。$M$的两个非根顶点是$S_1$和$S_2$，次序有两种。

| | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| $p(e, e; M)$ | 0 | 0 | 0 | 1 | 0 | 1 |
| $p(e, \bar e; M)$ | 0 | $\frac12$ | 0 | 0 | $\frac12$ | 0 |
| $p(\bar e, \bar e; M)$ | 1 | 0 | 1 | 0 | 0 | 0 |

例如在$\alpha_4$中，根与$x$相邻，不与$y$相邻。只有顺序$S_1 = \{x\}$、$S_2 = \{y\}$才能得到对$(e, \bar e)$，其概率为$\frac12$。由@eq:flga-chain-pairs，两个邻居的密度是$p(\alpha_3; G) + p(\alpha_5; G)$；误差至多为阶$\frac1n$的量时，它等于$x_v^2$。
:::

::: check chk:flga-flags
1. 在所有图构成的类中，含两个不相邻顶点的类型有多少个大小为3的标记？
2. 当$\ell = k$时，即$F = 1_\sigma$时，链式法则说的是什么？
3. 设$G$为一个大小为$k + 1$的$\sigma$-旗，其中$\sigma$的大小为$k$，且设$\ell_1 = \ell_2 = k + 1$。为何$p(F_1, F_2; G)$未定义？
:::
