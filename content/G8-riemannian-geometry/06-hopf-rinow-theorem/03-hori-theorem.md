---
title: 定理
---

本节中$M$是一个连通的黎曼流形，因此定义了@def:tlie-riemannian-distance之间的距离$d$。我们寻找从$p$到$q$的一条最短曲线。我们首先确定该曲线的起始方向。

::: lemma lem:hori-small-sphere (迈向 q 的第一步是)
设$p \ne q$是连通流形$M$中的两点。设$0 < \delta < d(p, q)$足够小，使$\exp_p$是从半径大于$\delta$的开球到正常球的微分同胚。那么存在点$p'$，使得
$$ d(p, p') = \delta \qquad \text{and} \qquad d(p', q) = d(p, q) - \delta . $$ {#eq:hori-first-step}
:::

::: proof
设$S = \{\exp_p v : |v| = \delta\}$。由@thm:rgeo-locally-shortest可知，$S$是所有与$p$距离为$\delta$的点构成的集合。它是紧集，且映射$x \mapsto d(x, q)$连续。设$p'$是$S$中一点，该函数在此取最小值。

设$c$是一条从$p$到$q$的曲线。函数$d(p, c(t))$是连续的，它从$0$变化到$d(p, q) > \delta$。因此$c$与$S$在一点$x$相交。$c$在$x$之前的部分长度至少为$\delta$，在$x$之后的部分长度至少为$d(x, q) \ge d(p', q)$。对所有$c$取下确界得到$d(p, q) \ge \delta + d(p', q)$。三角不等式是相反的不等式。
:::

@fig:hori-proof(a) 显示了点 $p'$。定理的证明沿着从 $p$经由 $p'$的测地线进行。

::: figure fig:hori-proof {fig=g8-hori-proof width=1.0}
@thm:hori-hopf-rinow的证明。(a) 小圆周上离$q$最近的点$p'$（该小圆周以$p$为球心），以及经过它的测地线$\gamma$。(b) 在$x = \gamma(s)$处的这一步。如果围绕$x$的小圆周上离得最近的点$x'$不在$\gamma$上，那么从$p$经$x$到$x'$的最短路径就会出现拐角。
:::

::: theorem thm:hori-hopf-rinow (霍普夫与林诺)
设$M$为一个带距离$d$的连通黎曼流形。

1. 设点$p \in M$使得$\exp_p$在$T_pM$上处处有定义。对每一个$q \in M$，都存在一条从$p$到$q$、长度为$d(p, q)$的测地线。
2. 下列条件等价。
   - (a) 存在一点$p \in M$，使得$\exp_p$在整个$T_pM$上有定义。
   - (b) $M$的每个闭且有界的子集都是紧的。
   - (c) $M$连同度量$d$构成一个完备的度量空间。
   - (d) $M$是测地完备的。
:::

这就是**霍普夫—林诺定理**。如果 (a) 至 (d) 成立，那么对每个点$p$，第 1 条都成立。因此在完备连通流形上，任意两点之间都连有最短测地线。

::: proof
*第 1 条的思路：沿$p'$的方向出发，证明在每个时刻$t$，到$q$的距离都减少了$t$。*

设$q \ne p$，$r = d(p, q)$。从@lem:hori-small-sphere取$\delta < r$和$p'$。则$p' = \exp_p(\delta v)$，其中$|v| = 1$。由假设，测地线$\gamma(t) = \exp_p(tv)$对所有$t \ge 0$都有定义。令
$$ A = \{ t \in [\delta, r] : d(\gamma(t), q) = r - t \} . $$ {#eq:hori-good-times}
我们来证明$r \in A$。于是$d(\gamma(r), q) = 0$，并且$\gamma$限制在$[0, r]$上是一条从$p$到$q$、长度为$r$的测地线。

由@eq:hori-first-step，集合$A$包含$\delta$，因此它非空。它还是闭的，因为等式两边关于$t$连续。设$s$是它的最大元素，并假设$s < r$。令$x = \gamma(s)$。则$d(x, q) = r - s > 0$。

*在$x$处的这一步。* 我们对$x$和$q$应用@lem:hori-small-sphere。由此得到一个$\delta' > 0$，满足$\delta' < r - s$；还得到一个点$x'$，满足$d(x, x') = \delta'$和$d(x', q) = r - s - \delta'$。由三角不等式可得
$$ d(p, x') \ge d(p, q) - d(x', q) = s + \delta' . $$ {#eq:hori-no-corner}
设曲线$c$先沿$\gamma$从$p$走到$x$，再沿单位速度的径向测地线从$x$走到$x'$。它分段光滑，速度为1，长度为$s + \delta'$。由@eq:hori-no-corner，它是从$p$到$x'$的最短曲线。因此由@cor:rgeo-shortest-is-geodesic，它是测地线，在$x$处没有拐角。它的起始部分与$\gamma$相同，所以在$[0, s + \delta']$上$c = \gamma$，并且$x' = \gamma(s + \delta')$。于是$d(\gamma(s + \delta'), q) = r - (s + \delta')$，并且$s + \delta' \in A$。这与$s$的选取矛盾。因此$s = r$，第 1 条得证。

*(a) 蕴含 (b)。* 设$K$是闭且有界的，并且对一切$x \in K$都有$d(p, x) \le R$。由第 1 条，每个$x \in K$都可写成$\exp_p v$，其中$|v| = d(p, x) \le R$。因此$K$是$\exp_p(\{|v| \le R\})$的闭子集。这个集合作为紧集的连续像，是紧的。所以$K$是紧的。

(b) 推出 (c)。Cauchy 序列是有界的。它的闭包是闭且有界的，因此由 (b) 知它是紧致的。所以该序列有一个子列收敛，而具有这样的子列的 Cauchy 序列本身也收敛。

*(c) 蕴含 (d)。* 设$\gamma$是在其最大区间上定义的单位速度测地线，$b$是其右端点。假设$b < \infty$，并设$t_k \to b$，其中$t_k < b$。则$d(\gamma(t_k), \gamma(t_l)) \le |t_k - t_l|$，所以$(\gamma(t_k))$是柯西序列。由 (c)，它有极限$x$。从@lem:rgeo-uniformly-normal取$W \ni x$和$\varepsilon$。当$k$足够大时，有$y = \gamma(t_k) \in W$和$b - t_k < \varepsilon$。由于$\exp_y$在$T_yM$中半径为$\varepsilon$的球上有定义，测地线$\gamma$至少能延伸到时刻$t_k + \varepsilon > b$。这与$b$的选取矛盾。对左端点，用$\gamma(-t)$处理。其他速度的测地线只是参数化不同；常值测地线对所有时间都有定义。

（d）蕴含（a）。这很明显，因为$M$非空。
:::

第 1 条的证明只用到从$p$出发的测地线，不需要$d$完备。对于曲面，这个定理就是@thm:ccs-hopf-rinow，G3 曾不加证明地陈述过它。

## 球

对$r > 0$，开球是$B_r(p) = \{x : d(p, x) < r\}$，闭球是$\bar{B}_r(p) = \{x : d(p, x) \le r\}$。在一般度量空间中，$\bar{B}_r(p)$可能大于$B_r(p)$的闭包。在连通流形$M$上，二者相等。设$d(p, x) = r$和$0 < \varepsilon < r$。若一条从$p$到$x$的曲线长度小于$r + \varepsilon$，则存在一点$y$，使得$d(p, y) = r - \varepsilon$。曲线其余部分短于$2\varepsilon$，因此$d(x, y) < 2\varepsilon$且$y \in B_r(p)$。

条件（b）成立当且仅当所有闭球都是紧致的。如果$M$不完备，小的闭球仍然是紧致的，但某些大的闭球则不是（@fig:hori-balls）。

::: figure fig:hori-balls {fig=g8-hori-balls width=1.0}
以$p$为中心、半径分别为$0.5$、$1$和$1.5$的闭球。 (a) 在平面上，每个闭球都是紧致的。 (b) 在平面中去掉点$o$（该点到$p$的距离为$1$）后，半径为$0.5$的球是紧致的。两个较大的球不是紧致的，因为$o$缺失了。从$p$出发无法到达虚线上的点的最短路径。
:::

::: pitfall pit:hori-converse (该定理没有说明的内容)
最短测地线未必唯一：$S^2$上的一对反点有无穷多条最短测地线。一条对所有时间都有定义的测地线，未必在长时间内是最短的。第1部分的逆命题对开圆盘不成立。
:::

::: check chk:hori-theorem
1. 第1部分的证明在哪里用到了$\gamma$延伸到时刻$r$？
2. 在去心平面上取$p = (-1, 0)$和$q = (1, 0)$。哪些时刻$t \ge 0$满足$d(\gamma(t), q) = 2 - t$（其中$\gamma(t) = (-1 + t, 0)$）？
3. 具有两个连通分支的完备流形是否是第1部分的反例？
:::
