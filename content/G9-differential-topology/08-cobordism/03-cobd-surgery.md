---
title: 手术
---

配边可能很复杂。一个莫尔斯函数把它切成每片只有一个临界点的切片，而在一个临界点处发生的事情就是一次手术（@def:hndl-surgery）。一根管子$S^{\lambda-1} \times D^{m-\lambda+1}$被移走，一根边界相同的管子$D^\lambda \times S^{m-\lambda}$被加入。@fig:cobd-surgery展示了2维的两种情况。

::: figure fig:cobd-surgery {fig=g9-cobd-surgery width=0.95}
曲面上的两种手术。(a) $\lambda = 1$：点$p$和$q$周围的两个圆盘被移走，一根管子$D^1 \times S^1$被加入。(b) $\lambda = 2$：圆$C$周围的一条带被移走，两个圆盘$D^2 \times S^0$被加入。每种手术都撤销另一种手术。
:::

一个曲面有四种手术。下表说明每种手术的作用。

| $\lambda$ | 被移走 | 被加入 | 对曲面的作用 |
| --- | --- | --- | --- |
| 0 | 没有东西 | $D^0 \times S^2$ | 曲面旁边出现一个新的球面 |
| 1 | $S^0 \times D^2$，两个圆盘 | $D^1 \times S^1$，一根管子 | 两个分支连成一个，或得到一个柄 |
| 2 | $S^1 \times D^1$，一条带 | $D^2 \times S^0$，两个圆盘 | 一个分支被剪开，或失去一个柄 |
| 3 | $S^2 \times D^0$，一个球面 | 没有东西 | 一个球面分支消失 |

欧拉示性数依次改变$+2$、$-2$、$+2$和$-2$。一般地，设$M_\varphi$由闭的$m$-流形$M$沿一个$\lambda - 1$维球面做手术得到。被移走和被加入的两块沿同一个$S^{\lambda-1} \times S^{m-\lambda}$粘合，而圆盘的欧拉示性数是$\chi = 1$。由迈尔-维托里斯序列（@thm:exc-mayer-vietoris），并的欧拉示性数是$\chi(A) + \chi(B) - \chi(A \cap B)$。所以
$$ \chi(M_\varphi) - \chi(M) = \chi(S^{m-\lambda}) - \chi(S^{\lambda-1}) = (-1)^\lambda \bigl( 1 + (-1)^m \bigr) . $$ {#eq:cobd-surgery-euler}
所以手术会使得$\chi$改变一个偶数。在奇数维中它不会改变它。

## 每个配边都是若干次手术组成的链

设$M$有定向。$M$在管子外的部分仍留在$M_\varphi$中。如果$M_\varphi$有一个定向，它在管外与$M$的定向一致，并且迹的定向满足$\partial W = M_\varphi - M$，我们就称这次手术是*定向的*。根据@prop:hndl-trace的第4部分，当$\lambda \neq 1$时这不是条件。当$\lambda = 1$时，这意味着$\varphi$在一个圆盘上保持定向，在另一个圆盘上反转定向。当$\lambda = 0$时，新的球面可以有任意一种定向。

::: theorem thm:cobd-surgery (配边就是手术) {lean="none: Mathlib has no Morse functions and no cobordism relation"}
设$M$和$M'$为同维数的闭流形。

1. 它们是配边的，当且仅当$M'$可以通过有限次手术由$M$得到，至多相差一个微分同胚。
2. 设两者都有定向。它们是定向配边的，当且仅当$M'$可以通过有限次定向手术由$M$得到，至多相差一个保持定向的微分同胚。
:::

::: proof
第一部分就是@prop:hndl-trace的第3部分。那里的证明取一个相对于$M$的柄分解，并把每个柄看作上边界上的一次手术。我们沿着这个过程追踪定向。

*从手术到配边。* 每次定向手术都有一个从$M$到$M_\varphi$的定向迹，而保持定向的微分同胚也给出一个配边。像@thm:cobd-group的第1部分那样把它们粘合。

*从配边到手术。* 设$W$是紧的、定向的，且$\partial W = M' - M$。由@cor:hndl-existence，存在流形$[0, 1] \times M \cong W_0 \subset W_1 \subset \dots \subset W_r \cong W$，其中$W_j$由$W_{j-1}$在上边界$N_{j-1}$上加一个柄得到，且所有微分同胚在$M = \{0\} \times M$上都是恒等映射。给每个$W_j$赋予$W$的定向，给$N_j$赋予边界定向。所以$\partial W_j = N_j - M$。作为定向流形，有$N_0 \cong M$和$N_r \cong M'$。设$\varphi$是柄$h$从$W_{j-1}$到$W_j$的附着映射，指标为$\lambda$。由@prop:hndl-trace的第1部分，$N_j$是$(N_{j-1})_\varphi$。$N_{j-1}$和$N_j$在管子外的定向一致，因为两者都来自$W$，并且都把向外的向量放在第一位。

当$\lambda = 1$时，@lem:hndl-side的第5部分说明，$\varphi$反转$S^0 \times D^m$作为$\partial h$的一部分的定向。$1 \times D^m$和$-1 \times D^m$的边界定向相反。所以$\varphi$在一个圆盘上保持$D^m$的定向，在另一个圆盘上反转它。因此每一步都是定向手术。
:::

$\lambda = 0$的情形是必要的：球面配边于$\emptyset$，而我们不能用别的方式对空流形做手术。如果$M$非空且$W$连通，@prop:hndl-one-zero-handle找到一个不含指标$0$的链。如果$M'$也非空，也不再需要指标$m + 1$。

::: example ex:cobd-rp2-surgery (撤销克莱因瓶的两种方法)
@fig:cobd-surgery(b)在$\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$上有一个版本。这个曲面是一个带两个交叉帽的球面，两部分由一个脖子连接。

*剪开脖子。* 设$C$是绕脖子的圆。对$C$和它的带做手术，得到$\mathbb{R}P^2 \sqcup \mathbb{R}P^2$。这是$[0, 1] \times \mathbb{R}P^2$的边界。

*沿一个穿过两个交叉帽的圆剪开。* 克莱因瓶是矩形$[0, 1]^2$，其中$(x, 0) \sim (x, 1)$且$(0, y) \sim (1, 1 - y)$。直线$x = 1/2$的像$C'$是一个圆，周围有一条带$(1/2 - \varepsilon, 1/2 + \varepsilon) \times S^1$。如果沿$C'$剪开曲面，得到一个环带。两个圆盘把它补成一个球面$S^2$，而$S^2$围成一个球。

所以一次手术和一个球再次说明$\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$是某个流形的边界。第二种方式得到的3维流形是@ex:cobd-klein中的实心克莱因瓶。
:::

## 单连通的代表

沿一个圆做手术，就是用圆盘把这个圆填上。所以手术可以使基本群变小。从4维起，这才有可能。

::: proposition prop:cobd-simply-connected (消灭基本群) {lean="none: Mathlib has no surgery on manifolds"}
设$m \geq 4$。每个闭的定向$m$-流形都定向配边于一个单连通的流形。
:::

::: proof
*连通。* 如果$M = \emptyset$，取$S^m$。如果$M$有两个或更多分支，用$\lambda = 1$对两个分支中的各一点做定向手术，就把它们连起来。经过有限步，$M$就连通了。

*有限个生成元。* 由@thm:mrse-cw，$M$同伦等价于一个有限的连通CW复形。它的1维骨架的基本群是有限秩自由群，并且映满该复形的基本群（@thm:svk-attach-cell，@prop:svk-higher-cells）。所以有$g_1, \dots, g_r$生成$\pi_1(M)$。

*一个嵌入的圆。* 设一个环路$\gamma \colon S^1 \to M$表示$g_1$。由于$m \geq 3 = 2 \cdot 1 + 1$，这个环路同伦于一个嵌入$c \colon S^1 \to M$，其像是$C$。这是@prop:trnv-discs；正如它后面的正文所说，它的证明对$3$维及以上的圆也成立。这个同伦可能移动基点。所以当我们沿一条路径把它连接到基点时，$c$表示$g_1$的一个共轭。

*它的法丛是平凡的。* 把$\nu_C$拉回到$[0, 1]$上。在那里它是平凡的，所以它可以通过用矩阵$A \in \mathrm{GL}_{m-1}(\mathbb{R})$把两端粘合而从$[0, 1] \times \mathbb{R}^{m-1}$得到。由于$M$和$S^1$是定向的，$\nu_C$和$\det A > 0$也是定向的。行列式为正的矩阵之间可以由路径相连。从$A$到恒等矩阵的一条路径给出$\nu_C$的一个标架。因此存在嵌入$\varphi \colon S^1 \times D^{m-1} \to M$，满足$\varphi(u, 0) = c(u)$，由@thm:tubn-tubular可得。

*手术的影响。* 设 $M_0 = M \setminus \varphi(S^1 \times \operatorname{int} D^{m-1})$。则
$$ M_\varphi = M_0 \cup (D^2 \times S^{m-2}) \quad \text{along } T = S^1 \times S^{m-2} . $$
补集$M \setminus C$可以沿管的半径推向$M_0$。由于$C$的余维数为$m - 1 \geq 3$，由@prop:trnv-complement可知$M_0$是连通的，且$\pi_1(M_0) \to \pi_1(M)$是同构。

对于$M_\varphi$，我们使用范坎彭定理（@thm:svk-van-kampen），并用$T$的开领圈把两部分扩大。由于$m - 2 \geq 2$，球面$S^{m-2}$是单连通的。因此$D^2 \times S^{m-2}$是单连通的，且$\pi_1(T) = \mathbb{Z}$由$t = [S^1 \times w]$生成。故$\pi_1(M_\varphi)$是$\pi_1(M_0)$对由$t$的像生成的正规子群的商。在$\pi_1(M)$中，这个像与$g_1$共轭，因为$\varphi(S^1 \times w)$同伦于$c$。因此$\pi_1(M_\varphi)$是$\pi_1(M)$模$g_1$的正规子群。它们的像是$g_2, \dots, g_r$，由它们生成。该手术有$\lambda = 2$，所以它是定向的，且$M_\varphi$是连通的。经过$r$步后，该群变为平凡群。
:::

对于$m = 4$，第一种情况是$M = S^1 \times S^3$，沿圆$S^1 \times w$进行手术。剩下的部分是$S^1 \times D^3$，再配上$D^2 \times S^2$就得到$D^2 \times D^3$的边界。因此一次手术就把$S^1 \times S^3$变成$S^4$。

该证明在两处使用了$m \geq 4$：圆必须具有至少为$3$的余维数，且$S^{m-2}$必须是单连通的。当$m = 3$时，新部分$D^2 \times S^1$本身具有自己的基本群，一次手术带来的东西可能和它带走的一样多。下一步是通过在球面上进行手术来消去二维同调。在维度$2q$时，这种尝试会在中间维度遇到障碍。对于$4k$维流形，其中一部分是第8.6节中的符号差。

::: check chk:cobd-surgery
1. 假设在同一个定向曲面的两个点上以$\lambda = 1$进行手术，而手术不是定向的。它把$S^2$变成哪种曲面？
2. 哪些手术能把三个球面$S^2$变成空集？这个配边是什么样子？
3. 检查从$S^1 \times S^3$到$S^4$的手术是否满足@eq:cobd-surgery-euler。
:::
