---
title: 答案与解法
---

## 自我检测

::: answer chk:tur-mantel
1. $\operatorname{ex}(5, K_3) = \lfloor 25/4 \rfloor = 6$，且唯一的极值图是 $K_{2,3}$。
2. 在步骤$\deg v \le \alpha$中，集合$N(v)$是独立的，仅因为其中没有边与$v$共同构成三角形。
3. @prop:tur-triangle-count至少给出$10 \cdot (40 - 36)/18 = 20/9 > 2$个三角形，因此至少有三个。
:::

::: answer chk:tur-turan
1. $t_3(7) = 21 - 3 - 2 \cdot 1 = 16$，分块大小为 $3, 2, 2$。$t_4(7) = 21 - 3 \cdot 1 = 18$，分块大小为 $2, 2, 2, 1$。
2. 从 $T_r(n)$ 的一个最大块中删去一个顶点。剩下的是 $T_r(n - 1)$，这个顶点有 $n - \lceil n/r \rceil$ 个邻点。
3. 如果 $u$ 与 $v$ 相邻，那么 $u$ 在 $N(v)$ 中，且不能与自身相连。另外，新图中的一个团可能同时包含 $u$ 和 $v$，这时 $v$ 就不能替换 $u$。
:::

::: answer chk:tur-more-proofs
1. 这个界是 $\frac{1}{n+1} + \frac{n}{2}$，而 $\alpha(K_{1,n}) = n$。当各顶点度数相差很大时，这个界很松。
2. 由$n = rq$可知，每个度均为$n - q$，因此上界为$\frac{n}{n - q + 1}$。各部分是最大的独立集，所以$\alpha = q$，且上界至多为$q$。
3. 在一条边的两端各放 $\frac{1}{2}$。由于 $\omega(C_5) = 2$，由 @thm:tur-motzkin-straus 可知 $\frac{1}{4}$ 就是最大值。
:::

::: answer chk:tur-stability
1. 证明用到了两点：$C$ 没有弦；经过 $w$ 的圈不比 $C$ 短。这两点都要用到最短奇圈。
2. 彼得森图的圈长为5，因此它没有三角形，其5圈表明它不是二部图。它的最小度为$3 \le 2 \cdot 10/5 = 4$。
3. 取$C_5 = v_1 \dots v_5$以及连接$v_1$和$v_3$的顶点$w$。
:::

::: answer chk:tur-bipartite
1. 它给出 $\operatorname{ex}(n, K_{1,t}) \le \frac{(t-1)n}{2}$。不含 $K_{1,t}$ 的图，每个顶点的度都至多为 $t - 1$；而 $(t-1)$-正则图能达到这个界。
2. 这些点是 $100, 010, 001, 110, 101, 011, 111$。边包括三角形 $100, 010, 001$，边 $100$-$011$、边 $010$-$101$、边 $001$-$110$，以及从 $111$ 到三个绝对点 $110, 101, 011$ 的边，共九条边。
3. 两个非零向量相关，当且仅当其中一个是另一个的倍数；这时它们表示同一个点。
:::

::: answer chk:tur-erdos-stone
1. $\chi(W_5) = 4$，因为5环需要三种颜色，而中心点需要第四种颜色，所以$\pi(W_5) = \frac{2}{3}$。$Q_3$是二部图，所以$\pi(Q_3) = 0$。
2. $\chi(K_{3,3,3}) = 3$，所以 $\operatorname{ex}(n, K_{3,3,3}) = (\frac{1}{2} + o(1)) \frac{n^2}{2}$，且极限是 $\frac{1}{4}$。
3. $K_4$ 去掉一条边后含有一个三角形，且 $\chi = 3$。
:::

## 练习题

::: solution exr:tur-small
对于$n = 1, \dots, 8$：$t_2(n) = 0, 1, 2, 4, 6, 9, 12, 16$；$t_3(n) = 0, 1, 3, 5, 8, 12, 16, 21$；$t_4(n) = 0, 1, 3, 6, 9, 13, 18, 24$。
:::

::: solution exr:tur-saturated
由于 $n \ge r$，且各块的大小至多相差 1，所以每块都非空。设新边连接同一块中的 $u$ 和 $v$。再从其余每个块（共 $r - 1$ 个）中各取一个顶点。这些顶点与 $u$、$v$ 一起构成一个 $K_{r+1}$。
:::

::: solution exr:tur-path-caro-wei
两个端点的度为1，其余$n - 2$个顶点的度为2，因此上界是$1 + \frac{n-2}{3} = \frac{n+1}{3}$。但$\alpha(P_n) = \lceil n/2 \rceil$。对于$n = 8$，上界是3，而$\alpha = 4$。
:::

::: solution exr:tur-triangle-count
设新边为 $uv$，它位于部 $A$ 内。三角形一定含 $uv$，因为图的其余部分是二部图。三角形的第三个顶点是 $u$ 和 $v$ 的公共邻点，也就是另一部的 $n/2$ 个顶点。由 @prop:tur-triangle-count 得 $(n^2 + 4)/(3n)$，约为 $n/3$。
:::

::: solution exr:tur-path-p4
设 $H$ 是无 $P_4$ 的连通图。如果 $H$ 含有圈，这个圈必是三角形，因为更长的圈会包含 $P_4$；而 $H$ 没有其他顶点，因为与三角形相连的顶点会构成 $P_4$。如果 $H$ 是树，那么任意两条边都共用一个顶点，所以 $H$ 是星图。因此，含 $k$ 个顶点的连通分量至多有 $k$ 条边，等号仅在它为 $K_3$ 时成立。所以，当 $3 \mid n$ 时，有 $\operatorname{ex}(n, P_4) = n$，且仅由不相交的三角形达到。否则，某个连通分量是星图，此时有 $\operatorname{ex}(n, P_4) = n - 1$，由不相交的三角形和一个星图达到。
:::

::: solution exr:tur-mantel-cs
$e(G) \le n^2/4$ 取等号，迫使 @eq:tur-cs-degrees 取等号，因此所有顶点的度都等于 $2e(G)/n = n/2$。它还会使每条边 $uv$ 都满足 $\deg u + \deg v = n$，所以 $N(u)$ 和 $N(v)$ 把 $V$ 分成两个大小为 $n/2$ 的集合。这两个集合都是独立集。顶点 $x \in N(u)$ 在 $N(u)$ 中没有邻点，所以有 $N(x) \subseteq N(v)$；再由 $|N(x)| = n/2$ 得到 $N(x) = N(v)$。同理，$N(v)$ 中的每个顶点都与 $N(u)$ 中所有顶点相邻。
:::

::: solution exr:tur-caro-wei-equality
当图是几个团的并 $K_{k_1}, \dots, K_{k_j}$ 时，等式两边都等于 $j$。反之，取 $v$ 中度为 $d$ 的顶点（这是最小度），并令 $G' = G - N[v]$，其中 $N[v] = N(v) \cup \{v\}$。$N[v]$ 中每个顶点的度至少为 $d$，所以它对界至多贡献 $\frac{1}{d+1}$；这 $d + 1$ 个顶点合计至多贡献 1。$G'$ 中顶点的度不超过 $G$ 中对应顶点的度。于是由归纳法可得。
$$ \alpha(G) \ge 1 + \alpha(G') \ge 1 + \sum_{x \in G'} \frac{1}{\deg_{G'} x + 1} \ge \sum_{x \in G} \frac{1}{\deg_G x + 1} . $$
如果取等号，那么 $N[v]$ 中每个顶点的度都是 $d$，且没有边连接 $N(v)$ 和 $G'$。所以 $N[v]$ 是一个所有顶点度数都为 $|N[v]| - 1$ 的连通分量，即一个团。对 $G'$ 也取等号，再由归纳法完成证明。
:::

::: solution exr:tur-turan-unique
设 $G$ 不含 $K_{r+1}$，有 $t_r(n)$ 条边，且 $n > r$。取 $A$，如同 @thm:tur-turan 的证明中那样。那里所有不等式都取等号。所以 $A$ 外的每个顶点恰好漏连 $A$ 和 $e(G - A) = t_r(n - r)$ 中的一个顶点，并且有 $A = \{a_1, \dots, a_r\}$。令 $Q_i$ 为漏连 $a_i$ 的外部顶点组成的集合。$Q_i$ 中任意两个顶点都不相邻，否则它们与 $A \setminus \{a_i\}$ 会构成一个 $K_{r+1}$。所以 $G - A$ 是完全 $r$-部图的子图，其部为 $Q_i$。由 @prop:tur-edge-count，该图至多有 $t_r(n - r)$ 条边，因此 $G - A$ 等于它，并且 $Q_i$ 的大小至多相差 1。所以 $G$ 是部为 $Q_i \cup \{a_i\}$ 的完全 $r$-部图，并且它等于 $T_r(n)$。
:::

::: solution exr:tur-motzkin-straus
$f$在闭有界集$\Delta$上连续，因此有最大值。取一个非零项最少的最大值点$x$。假设$u$和$v$属于支撑集且不相邻。令$g(s) = f(x + s(e_u - e_v))$，其中$-x_u \le s \le x_v$。$f$的每一项都不含$x_u x_v$、$x_u^2$或$x_v^2$，因此$g$关于$s$是线性的。区间的一个端点给出$g \ge f(x)$，所以它也是最大值点，且非零项少了一个。矛盾。因此支撑集$K$是一个团，有$k \le \omega$个顶点。于是$f(x) = \frac{1}{2}\big(1 - \sum_{v \in K} x_v^2\big)$，由柯西-施瓦茨不等式得$\sum_{v \in K} x_v^2 \ge \frac{1}{k}$。所以$f(x) \le \frac{1}{2}(1 - \frac{1}{k}) \le \frac{1}{2}(1 - \frac{1}{\omega})$。
:::

::: solution exr:tur-odd-girth
仿照@thm:tur-andrasfai的证明，取最短奇圈$C$，其长度为$\ell \ge 2k + 1 \ge 5$。该圈没有弦，且$C$外的每个顶点在$C$上至多有两个邻点，理由相同。因此$\sum_{v \in C} \deg v \le 2n$。但该和大于$\ell \cdot \frac{2n}{2k+1} \ge 2n$。在$C_{2k+1}$的吹胀图中，各部分大小为$t$，最短奇圈长度为$2k + 1$，每个顶点的度都是$2t = \frac{2n}{2k+1}$。
:::

::: solution exr:tur-polarity
$z$与$x \cdot z = 0$构成二维子空间，其中有$p^2 - 1$个非零向量，因此它们对应$p + 1$个点。$x$的邻点就是这些点中除$x$本身外的点。所以若$x$是绝对点，则$\deg x = p$；否则$p + 1$。方程$x_1^2 + x_2^2 + x_3^2 = 0$有$p^2 - 1$个非零解，它们对应$p + 1$个点。因此共有$p + 1$个绝对点，且
$$ 2 e(\operatorname{ER}_p) = (p + 1)\, p + p^2 (p + 1) = p (p + 1)^2 . $$
:::

::: solution exr:tur-reiman
和$\sum_v \binom{\deg v}{2}$计数以公共邻点$v$相连的点对$\{a, b\}$，每对这样的点按每个这样的$v$计一次。若不含$C_4$，每一对至多有一个公共邻点，所以该和至多为$\binom{n}{2}$。由@eq:tur-cs-degrees得$\sum_v (\deg v)^2 \ge 4m^2/n$，所以$4m^2/n - 2m \le n(n-1)$。这个关于$m$的二次不等式给出$m \le \frac{n}{4}(1 + \sqrt{4n - 3})$。当$n = p^2 + p + 1$时，有$4n - 3 = (2p + 1)^2$，因此上界为$\frac{1}{2}(p+1)(p^2 + p + 1)$。图$\operatorname{ER}_p$与该上界只差$\frac{p+1}{2}$。
:::

::: solution exr:tur-erdos-stone-paper
该论文找到了一些部分，其大小约为$n$的迭代对数。证明对$r$归纳，取一个大的完全$r$部图，寻找许多与所有部分中的大块都相连的顶点。后续研究将该大小提升到$\log n$的数量级。
:::

::: solution exr:tur-andrasfai-paper
该定理见@rem:tur-andrasfai-general。达到极值的图是：把$C_5$的吹胀图（各部分大小为$a$）与一个有$r - 2$个部分、每部分大小为$3a$的 Turán 图连接起来。
:::

::: solution exr:tur-motzkin-straus-paper
该论文按@sec:tur-more-proofs中的方式推导 Turán 定理。最大值也可以在支撑集不是团的地方取到。对于路径$a b c$，每个点$(s, \frac{1}{2}, \frac{1}{2} - s)$都给出$f = \frac{1}{4}$。
:::

::: solution exr:tur-kst-paper
一个有$n$个顶点且不含$K_{s,t}$的图$G$，其邻接矩阵中没有全为 1 的$s \times t$子块。由于对角线为 0，这样的子块的行集与列集不相交，因此会给出一个$K_{s,t}$。该矩阵中有$2e(G)$个 1。论文中由对@thm:tur-kst按列计数证明的界给出了该定理。
:::
