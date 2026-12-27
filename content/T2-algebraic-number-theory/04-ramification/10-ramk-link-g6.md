---
title: 链接：分支覆盖
---

本节是为读过 G6《黎曼曲面》的读者写的。后面的章节不依赖本节。“分歧”一词来自曲面理论，公式$\sum e_if_i = [L : K]$在那里也有对应的式子。

## 点与素数 {#sec:ramk-link-branched link=G6}

考虑从曲面$y^2 = x$到$x$的平面（即$x$）的映射。在点$x = a \neq 0$上方有两个点$y = \pm\sqrt a$。在$x = 0$上方只有一个点，该处的映射看起来像$y \mapsto y^2$，所以它的重数为$2$（@def:brc-multiplicity）。点$0$是一个分支点（@def:brc-branch-point）。

在代数中，同样的映射是多项式环$\mathbb{C}[x]$到$\mathbb{C}[y]$的包含映射，其中$x = y^2$。平面上的点$a$是素理想$(x - a)$。当$a \neq 0$时，它在$\mathbb{C}[y]$中生成两个不同素理想的乘积$(y - \sqrt a)(y + \sqrt a)$，且$(x) = (y)^2$。因此，该映射在一点处的重数是素理想的指数，这与@def:ramk-ef中完全相同。

现在来看$\mathbb{Z} \subseteq \mathbb{Z}[i]$。素理想$p$是底空间的一个点。在$5 = (2 + i)(2 - i)$上方有两个点，在$2$上方有一个点，其$e = 2$，因为$(2) = (1 + i)^2$。有一处不同。在$3$上方有一个点，其$e = 1$，即素理想$(3)$，其剩余域更大，其$f = 2$（@fig:ramk-branched）。在$\mathbb{C}$上这种情况不会发生，因为每个剩余域$\mathbb{C}[y]/(y - b)$都是$\mathbb{C}$，而$\mathbb{C}$没有更大的有限扩张。

::: figure fig:ramk-branched {fig=t2-ramk-branched width=0.95}
左边是$y^2 = x$在$x$的直线上的实点，以及两个$y = \pm i$在$x = -1$上作为空心点。两片在$0$上方相交。右边是$\mathbb{Z}[i]$在$2, 3, 5, 7, 11, 13$上方的素理想。两片在$2$上方相交，其中$e = 2$。它们也在$3$、$7$和$11$上方的大空心点处相连，但那里$e = 1$且$f = 2$。
:::

在这几处，两种理论是一致的。

| | 次数为$n$的分支覆盖$X \to Y$ | 次数为$n$的扩张$K \subseteq L$ |
| --- | --- | --- |
| 下方 | $Y$的点 | $K$的素理想$\mathfrak{p}$ |
| 上方 | 纤维上的点 | $\mathfrak{p}$上方的素理想$\mathfrak{P}$ |
| 局部数 | 重数$e_p$ | $e(\mathfrak{P}/\mathfrak{p})$和$f(\mathfrak{P}/\mathfrak{p})$ |
| 求和 | 当$X$和$Y$紧致时的$\sum e_p = n$（@thm:brc-degree） | $\sum ef = n$（@thm:ramk-fundamental） |
| 例外 | 若$Y$紧致，则只有有限个分支点 | 只有有限个分歧素理想 |
| 它们的权重 | $e_p - 1$ | $\mathfrak{P}$在$\mathfrak{D}_{L/K}$中的指数 |

最后一行比较了两个公式。黎曼-赫尔维茨公式（@thm:brc-riemann-hurwitz）是
$$ 2g(X) - 2 = n\,(2g(Y) - 2) + \sum_{p \in X}(e_p - 1) . $$
对于数域，@cor:ramk-tower说，取对数之后，
$$ \log\lvert d_L \rvert = n\log\lvert d_K \rvert + \log\operatorname{N}\mathfrak{D}_{L/K} . $$ {#eq:ramk-log-tower}
所以$\log\lvert d_K \rvert$扮演$2g - 2$的角色，而不同扮演分歧点的角色。在$\mathbb{C}$上，权重总是$e_p - 1$，因为剩余域的特征是$0$。@thm:ramk-different-exponent指出了数域行为不同的地方，即在那些剩余特征整除$e$的素数处。

球面没有次数为$n \geq 2$的连通无分歧覆盖。由公式可知，这需要$2g(X) - 2 = -2n \leq -4$。同样，$\mathbb{Q}$没有次数为$n \geq 2$的无分歧扩张，第5章证明了这一点。在这一比较中，$\mathbb{Q}$是球面。
