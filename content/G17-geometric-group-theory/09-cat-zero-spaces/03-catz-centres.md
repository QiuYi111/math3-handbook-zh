---
title: 中心与不动点
---

若两个半径相同的球都包含集合$Y$，则它们中心连线的中点处有一个更小的球也包含该集合（@fig:catz-centre）。由 CN 不等式，若$Y \subseteq B(x, r) \cap B(x', r)$，且$m$是$[x, x']$的中点，则
$$ d(m, y)^2 \leq r^2 - \tfrac14 d(x, x')^2 \qquad \text{for all } y \in Y . $$ {#eq:catz-smaller-ball}

::: figure fig:catz-centre {fig=g17-catz-centre width=0.8}
两个半径为$1.5$的圆，其圆心$x, x'$之间的距离为$1.8$；集合$Y$同时位于两圆内。它也位于以中点$m$为中心、半径为$1.2$的球内。
:::

::: proposition prop:catz-centre (有界集合的中心)
设$X$是完备的 CAT(0) 空间，设$Y \subseteq X$有界且非空，设$r_Y$是所有满足“对某个$x \in X$，有$Y \subseteq B(x, r)$”的$r$的下确界。则存在唯一的点$c_Y$满足$Y \subseteq B(c_Y, r_Y)$。
:::

::: proof
若$Y \subseteq B(x, r) \cap B(x', r)$，则由@eq:catz-smaller-ball及$r_Y$的选取可得$r_Y^2 \leq r^2 - \frac14 d(x, x')^2$，即
$$ d(x, x')^2 \leq 4(r^2 - r_Y^2) . $$
取$r = r_Y$，这说明至多只有一个中心。现取点$x_n$和半径$r_n$，满足$Y \subseteq B(x_n, r_n)$和$r_n \to r_Y$。对$k, n \geq N$，由$d(x_k, x_n)^2 \leq 4(\max(r_k, r_n)^2 - r_Y^2)$可得一个量，当$N$很大时这个量很小。所以$(x_n)$是柯西序列。由于$X$完备，它有极限$c_Y$，且对所有$y \in Y$有$d(c_Y, y) = \lim d(x_n, y) \leq r_Y$。
:::

点$c_Y$称为**有界集$Y$的外心**，$r_Y$是它的外接半径。在双曲空间中，中心只在有界误差内唯一（@lem:hypg-quasi-centre）。这里，$Y$的每个对称都必须固定中心。

::: theorem thm:catz-fixed-point (不动点定理)
设群$G$作用在完备的 CAT(0) 空间$X$上，并假设某个轨道$Gx$有界。则$G$中每个元素都固定的点集非空、闭且凸。特别地，作用在$X$上的每个有限群都有不动点。
:::

::: proof
设$Y = Gx$，并设$c$是它的中心。对$g \in G$有$gY = Y$，故$Y = gY \subseteq B(gc, r_Y)$。由唯一性得$gc = c$。不动点集是闭的，因为每个$g$都连续。若$g$固定$y$和$z$，则它把测地线$[y, z]$映为从$y$到$z$的测地线。由唯一性这是同一条测地线，所以$g$固定其上每一点。
:::

这里需要完备性。所有只有有限多个非$0$项的实数列构成的空间$X$有内积，但不完备。设$G$由映射$g_n$生成，这些映射把第$v_n$项替换为$2 \cdot 2^{-n} - v_n$。$0$的轨道有界。如果存在不动点，就必须对所有$n$都有$v_n = 2^{-n}$，但这个数列不在$X$中。

::: lemma lem:catz-proper (几何作用需要真正的空间)
若群$G$几何地作用在度量空间$X$上，则$X$是 proper 的，因而也是完备的。
:::

::: proof
设$K$是紧集且包含$X = \bigcup_{g \in G} gK$，设$B$是一个闭球。某个更大的球$B'$包含$B$和$K$。若$gK \cap B \neq \emptyset$，则$gB' \cap B' \neq \emptyset$，且这仅对有限多个$g$成立。因此$B$是若干个紧集$gK$的并集的闭子集，故为紧集。
:::

::: corollary cor:catz-finite-subgroups (有限子群)
设群$G$以几何方式作用在CAT(0)空间$X$上。则$G$只有有限多个有限子群的共轭类。
:::

::: proof
设$K$是紧集且包含$X = \bigcup gK$，设$B$是包含$K$的球。集合$E = \{ g \in G : gB \cap B \neq \emptyset \}$是有限的。由@lem:catz-proper和@thm:catz-fixed-point可知，有限子群$F$固定某个$x \in X$。设$x = gy$满足$g \in G$和$y \in K$。则$g^{-1}Fg$固定$y$，因此$g^{-1}Fg \subseteq E$。有限集合仅有有限个子集。
:::

## 投影

同样的论证可找出凸集上距离给定点最近的点。

::: proposition prop:catz-projection (最近的点)
设$X$为一个CAT(0)空间，设$C \subseteq X$为凸的，非空且完备。

1. 每一个$x \in X$都恰好对应一个点$\pi(x) \in C$，且具有$d(x, \pi(x)) = \inf_{y \in C} d(x, y)$。
2. 对于$y \in C$，有$d(x, y)^2 \geq d(x, \pi(x))^2 + d(\pi(x), y)^2$。
3. 对一切$x, x' \in X$，有$d(\pi(x), \pi(x')) \leq d(x, x')$。
:::

::: proof
1. 设$\rho$为下确界。若$y, y' \in C$满足$d(x, y), d(x, y') \leq r$，则它们的中点属于$C$。于是由@eq:catz-cn得$\rho^2 \leq r^2 - \frac14 d(y, y')^2$，接下来照@prop:catz-centre的做法继续。
2. 设$c \colon [0, L] \to C$为从$\pi(x)$到$y$的测地线，并设$f(s) = d(x, c(s))^2 - s^2$。这个函数是凸的，又因$\pi(x)$是最近的点而有$f(s) \geq f(0) - s^2$。对$0 < s \leq L$，由凸性得$\frac{f(L) - f(0)}{L} \geq \frac{f(s) - f(0)}{s} \geq -s$。令$s \to 0$。则$f(L) \geq f(0)$，这正是要证的结论。
3. 令$p = \pi(x)$，$p' = \pi(x')$。由第2部分可知，四边形$x, p, p', x'$的对角线满足
$$ d(x, p')^2 + d(x', p)^2 \geq d(x, p)^2 + d(x', p')^2 + 2d(p, p')^2 . $$
由@eq:catz-four-points，左边不超过$d(x, p)^2 + d(p, p')^2 + d(p', x')^2 + d(x', x)^2$。所以$d(p, p')^2 \leq d(x, x')^2$。
:::

若$C$是希尔伯特空间的闭子空间，则@thm:hilb-decomposition包含第1部分和第2部分，且第2部分取等号。

::: check chk:catz-centres
1. 求平面内正方形四个顶点的中心与外接圆半径，以及三条腿长分别为$1$、$2$、$3$的三脚架三个端点的中心与外接圆半径。
2. 设$C$是树中的一条测地线，$x$是树外一点。描述$\pi(x)$。当$y \in C$取哪些值时，@prop:catz-projection的第2部分取等号？
:::
