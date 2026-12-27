---
title: 苏达科夫—费尔尼克不等式
---

由@eq:gcp-polar，最大值的均值只依赖于典范度量。因此比较均值时不应需要对方差作任何假设。这是正确的，其证明用一个光滑函数代替最大值。

对于$\beta > 0$和$x \in \mathbb{R}^n$设
$$ F_\beta(x) = \frac1\beta \log \sum_{i=1}^n e^{\beta x_i} , \qquad \max_i x_i \le F_\beta(x) \le \max_i x_i + \frac{\log n}{\beta} . $$ {#eq:gcp-smooth}
两个界成立，因为和至少等于其最大项，至多等于该项的$n$倍。@fig:gcp-smooth展示了两个数时$F_\beta$的情形。

::: figure fig:gcp-smooth {fig=p8-gcp-smooth width=0.8}
$x$与$0$的最大值（实线），以及函数$F_\beta(x, 0) = \frac1\beta \log(e^{\beta x} + 1)$在$\beta = 1$（虚线）和$\beta = 3$（点线）时的图像。距离在$x = 0$处最大，其值为$(\log 2)/\beta$。
:::

::: theorem thm:gcp-sudakov-fernique (苏达科夫—费尔尼克不等式) {lean="none: not in Mathlib"}
设$X$和$Y$是$\mathbb{R}^n$中的均值为零的高斯向量，对所有$i$和$j$都有$\lVert X_i - X_j \rVert_{L^2} \le \lVert Y_i - Y_j \rVert_{L^2}$。则
$$ \mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i . $$ {#eq:gcp-sudakov-fernique}
若$(X_t)_{t \in T}$和$(Y_t)_{t \in T}$是定义在非空集合$T$上的均值为零的高斯过程，且$d_X \le d_Y$，则$\mathbb{E} \sup_T X_t \le \mathbb{E} \sup_T Y_t$。两边都可能是无穷。
:::

这是**苏达科夫-费尔尼克不等式**。

::: proof
我们可以取$X$和$Y$相互独立。设$p_i(x) = e^{\beta x_i} / \sum_l e^{\beta x_l}$，于是$p_i > 0$且$\sum_i p_i = 1$。$F_\beta$的导数为
$$ \partial_i F_\beta = p_i , \qquad \partial_i \partial_i F_\beta = \beta (p_i - p_i^2) , \qquad \partial_i \partial_j F_\beta = - \beta p_i p_j \quad (i \ne j) . $$
它们有界，且$\lvert F_\beta(x) \rvert \le \lvert x \rvert + (\log n)/\beta$。因此可以对$\phi(u) = \mathbb{E} F_\beta(Z_u)$使用@lem:gcp-interpolation。令$D = \Sigma^X - \Sigma^Y$和$p_i = \sum_j p_i p_j$，得到
$$ \sum_{i,j} D_{ij} \, \partial_i \partial_j F_\beta = \beta \Big( \sum_i D_{ii} p_i - \sum_{i,j} D_{ij} p_i p_j \Big) = \frac\beta2 \sum_{i,j} ( D_{ii} + D_{jj} - 2 D_{ij} ) \, p_i p_j . $$
最后一个括号是$\lVert X_i - X_j \rVert_{L^2}^2 - \lVert Y_i - Y_j \rVert_{L^2}^2 \le 0$。所以$\phi' \le 0$在$(0, 1)$上成立，且$\mathbb{E} F_\beta(X) \le \mathbb{E} F_\beta(Y)$。由@eq:gcp-smooth可知
$$ \mathbb{E} \max_i X_i \le \mathbb{E} F_\beta(X) \le \mathbb{E} F_\beta(Y) \le \mathbb{E} \max_i Y_i + \frac{\log n}\beta , $$
再令$\beta \to \infty$，便得到@eq:gcp-sudakov-fernique。对过程而言，该不等式对每个有限的$F \subseteq T$成立，@eq:gcp-sup-finite即给出结论。
:::

该定理只比较均值。若所有变量$X_i$都等于$2 g_1$，则$X$的所有距离都是$0$。但对大的$\tau$，事件$\{ 2 g_1 > \tau \}$比$\{ \max(g_1, g_2) > \tau \}$更可能发生。因此在分布下不可比较。

::: example ex:gcp-contraction (坐标的压缩)
设$T \subseteq \mathbb{R}^n$非空，且$\psi_i : \mathbb{R} \to \mathbb{R}$满足$\lvert \psi_i(a) - \psi_i(b) \rvert \le \lvert a - b \rvert$。则
$$ \mathbb{E} \sup_{t \in T} \sum_{i=1}^n g_i \psi_i(t_i) \le \mathbb{E} \sup_{t \in T} \sum_{i=1}^n g_i t_i . $$ {#eq:gcp-contraction}
事实上，左边$s$与$t$之间距离的平方为$\sum_i (\psi_i(s_i) - \psi_i(t_i))^2 \le \lvert s - t \rvert^2$。例如，我们可以把每个坐标$t_i$换成$\lvert t_i \rvert$或$\min(t_i, 1)$。
:::

::: check chk:gcp-sudakov-fernique
1. $X$是$\mathbb{R}^n$中的均值为零的高斯向量，其所有距离都不超过$a$。用$n$个相互独立的标准变量的最大值均值，从上方给出$\mathbb{E} \max_i X_i$的界。
2. 证明中在哪里使用了$\sum_i p_i = 1$？
:::
