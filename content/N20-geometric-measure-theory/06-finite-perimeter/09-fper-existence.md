---
title: 周长最小的集合
---

一根铁丝是一条闭曲线，张在它上面的肥皂膜会尽量缩小面积。我们对集合问类似的问题。固定开集$A$外部的一个集合。怎样填充$A$，使周长尽可能小？借助紧致性和下半连续性，存在性证明很短。

## 存在性

设$A \subset \mathbb{R}^n$是开的有界集，$E_0$在$\mathbb{R}^n$中具有局部有限周长。集合$E_0$称为*数据*。设$\mathcal{A}$是所有满足如下条件的可测集$E$的族：它在$A$外与$E_0$一致，即$|(E \Delta E_0) \setminus A| = 0$。应计入边界的哪一部分？若取周长$P(E; A)$则不合适：$E_0 \setminus A$满足$P(E_0 \setminus A; A) = 0$，它在$\partial A$上的边界不被计入，而$\partial A$上的跳跃必须付出代价。所以在更大的开集$U$中计算周长。

::: theorem thm:fper-plateau (周长最小的集合)
设$U$为一个有界开集，且具有$\overline{A} \subset U$。

1. 存在一个集合$E \in \mathcal{A}$，对所有$F \in \mathcal{A}$都有$P(E; U) \le P(F; U)$。
2. 对每个包含$\overline{A}$的有界开集$U$，满足该性质的集合都相同。
:::

::: proof
*第1部分。* 设$m$是$P(F; U)$在$F \in \mathcal{A}$上的下确界。它有限，因为$E_0 \in \mathcal{A}$且$U$有界。取$E_h \in \mathcal{A}$使$P(E_h; U) \to m$。由@thm:fper-compactness第2部分，可取子列在$L^1_{\mathrm{loc}}(U)$中收敛到集合$E \subset U$。对紧集$K \subset U$，有
$$ |(E \Delta E_0) \cap K \setminus A| = \lim_{h \to \infty} |(E_h \Delta E_0) \cap K \setminus A| = 0 . $$ {#eq:fper-keeps-data}
所以 $E$ 在 $U \setminus A$ 上与 $E_0$ 一致。在 $U$ 之外，我们定义 $E$ 为 $E_0$。然后 $E \in \mathcal{A}$，且 @prop:fper-semicontinuous 给出 $P(E; U) \le m$。

*第2部分。* 设$U \subset U'$是满足$P(F; U) < \infty$的两个集合，并令$F \in \mathcal{A}$。在开集$W = \mathbb{R}^n \setminus \overline{A}$中，$F$与$E_0$仅差一个零测集。集合$U$和$W$覆盖$\mathbb{R}^n$，所以用单位分解可得$F$在$\mathbb{R}^n$中具有局部有限周长。测度$D1_F$和$D1_{E_0}$在$W$上一致，且$U' \setminus U \subset W$。因此
$$ P(F; U') = P(F; U) + P(E_0; U' \setminus U) . $$ {#eq:fper-other-window}
最后一个数不依赖$F$，且有限。若$P(F; U) = \infty$，则也有$P(F; U') = \infty$。所以$U$和$U'$的最小周长集合相同。对任意两个集合$U_1$和$U_2$，都与$U_1 \cap U_2$比较即可。
:::

同@eq:fper-other-window，有$P(F; U) = P(F; \overline{A}) + P(E_0; U \setminus \overline{A})$。所以我们最小化$P(F; \overline{A})$，即在闭集上的周长。

该定理没有说明唯一性，且$E$的边界可以接触到$\partial A$。设$A = \{ 1 < |x| < 2 \}$和$E_0 = B(0, 1)$。每个$F \in \mathcal{A}$除零测集外都包含球$B(0, 1)$，且位于$\overline{B}(0, 2)$内。因此由@exr:fper-convex得$P(F) \ge P(B(0, 1))$。所以$E_0$是周长最小的集合，整个边界都在$\partial A$上。

::: example ex:fper-two-arcs (圆上的两条弧)
设$A$为开单位圆盘，$0 < \alpha < 90°$。数据是双锥$E_0 = \{ |y| < |x| \tan \alpha \}$。在圆周$E_0$上有两个弧段，端点为$(\pm c, \pm s)$对应$c = \cos \alpha$和$s = \sin \alpha$。$\mathcal{A}$中的两个集合由直线弦构成：

- $E_1$是$\{ |x| > c \}$在$A$中的部分。它在$\overline{A}$中的边界是两条竖直弦，总长度为$4s$。
- $E_2$是$\{ |y| < s \}$在$A$中的部分。它在$\overline{A}$中的边界是两条水平弦，总长度为$4c$。

数据的长度在$\overline{A}$中为$4$。我们证明每个$E \in \mathcal{A}$都满足$P(E; \overline{A}) \ge 4 \min(s, c)$。因此$E_1$是对$\alpha \le 45°$周长最小的集合，$E_2$是对$\alpha \ge 45°$周长最小的集合。当$\alpha = 45°$时，两者都是周长最小的集合。

*一个用来证明的场。* 设$\alpha \le 45°$，因此$s \le c$。给点$(c, s)$和$(-c, -s)$赋值$s$，给点$(c, -s)$和$(-c, s)$赋值$-s$。任意两个取值不同的点，距离至少为$2s$。所以这个定义在四个点上的函数的利普希茨常数为$1$，由麦克谢恩公式$\psi(z) = \min_p \big( \psi(p) + |z - p| \big)$，它可延拓为函数$\psi \colon \mathbb{R}^2 \to \mathbb{R}$，利普希茨常数为$1$。设$\psi_\varepsilon = \psi * \rho_\varepsilon$和
$$ X = (-\partial_y \psi_\varepsilon, \ \partial_x \psi_\varepsilon) , \qquad \operatorname{div} X = 0 , \qquad |X| \le 1 . $$
设 $\zeta \in C_c^\infty(\mathbb{R}^2)$ 在 $\overline{A}$ 附近取值为 $1$。设 $E \in \mathcal{A}$ 具有有限的 $P(E; \overline{A})$。$\operatorname{div}(\zeta X)$ 在 $E$ 上和 $E_1$ 上的积分相等。两个集合除 $A$ 外相同（至多相差一个零测集），且该处散度为 $0$。在 $\overline{A}$ 之外，$E$ 和 $E_1$ 的测度一致。因此，由 @eq:fper-normal 得
$$ P(E; \overline{A}) \ge \int_{\overline{A}} X \cdot \nu_E \, d|D1_E| = \int_{\overline{A}} X \cdot \nu_{E_1} \, d|D1_{E_1}| . $$ {#eq:fper-calibration}
在右弦上，$E_1$具有外法向量$(-1, 0)$和$X \cdot \nu_{E_1} = \partial_y \psi_\varepsilon$。在左弦上，它是$-\partial_y \psi_\varepsilon$。这两个积分是端点处值的差。因为$|\psi_\varepsilon - \psi| \le \varepsilon$，它们至少为$2s - 2\varepsilon$每个。令$\varepsilon \to 0$。

对于$\alpha > 45°$将平面旋转$90°$，并取补集。这会将$\alpha$变为$90° - \alpha$，并将$E_2$变为$E_1$。
:::

例中的方法具有一般性。设$X$为在$\overline{A}$附近属于类$C^1$的域，具有$|X| \le 1$和$\operatorname{div} X = 0$。若它是$\mathcal{A}$中某集合在$\overline{A}$边界上的外法向，则该集合具有最小周长。@fig:fper-cut(a)显示了$E_1$在$\alpha = 35°$的情形。

::: figure fig:fper-cut {fig=n20-fper-cut width=0.95}
(a) $\alpha = 35°$时@ex:fper-two-arcs的集合$E_1$。虚线表示$A$中的数据。(b) 边长为$\frac18$的像素的同一问题。中心在$A$中的像素是自由的，八邻域的最小割会选择它们。
:::

## 余维 1 的积分流

电脑可以为像素集合解决这个问题。周长变成相邻像素对的总和：如果一对中一个像素在集合内，另一个不在，则这对会带来成本。于是这个问题转化为网络问题。

设$N$为一组*节点*，这里的节点是像素。对于节点对$p, q$，存在一个*代价*$c(p, q) = c(q, p) \ge 0$。某些节点被固定为黑色，某些为白色。一个*可接受*的集合$S \subset N$包含所有黑色节点且不包含任何白色节点。其代价是
$$ c(S) = \sum_{p \in S, \ q \notin S} c(p, q) . $$ {#eq:fper-cut-cost}
一个最小割是成本最小的可行集合。该算法将流量从黑点发送到白点，直到无法再发送为止。

::: algorithm alg:fper-min-cut (最小割)
节点、整数代价$c(p, q) = c(q, p) \ge 0$以及黑色节点和白色节点。输出：最小代价及最小割的最小值。

1. 设定$a(p, q) = c(p, q)$用于所有有序对。这是从$p$到$q$仍可容纳的数量。将流量设为$0$。
2. 找出所有节点的集合$S$，这些节点可从某个黑色节点出发，经满足$a(p, q) > 0$的步骤从$p$走到$q$到达。按步数顺序搜索。
3. 如果$S$中不含白色节点，则停止。该流为最小成本流，且$S$为最小割的最小值。
4. 否则，取通往白点的路径。设$\delta$为该路径上的最小$a(p, q)$。在每一步从$p$到$q$的过程中，将$\delta$从$a(p, q)$中减去，并将$\delta$加到$a(q, p)$上。将$\delta$加入流量，然后转至步骤2。
:::

```go file=examples/N20/perimeter/perimeter.go region=mincut
// Pair joins the nodes A and B. A cut between them costs Cap.
type Pair struct{ A, B, Cap int }

// MinCut returns the least cost of a set of nodes that contains all nodes in
// black and none in white, and the smallest set with this cost.
func MinCut(nodes int, pairs []Pair, black, white []bool) (int, []bool) {
    at := make([][]int, nodes) // the pairs at a node: 2k from A to B, 2k+1 back
    free := make([]int, 2*len(pairs))
    for k, p := range pairs {
        at[p.A], at[p.B] = append(at[p.A], 2*k), append(at[p.B], 2*k+1)
        free[2*k], free[2*k+1] = p.Cap, p.Cap
    }
    end := func(e int) int { // the node to which e goes
        if e%2 == 0 {
            return pairs[e/2].B
        }
        return pairs[e/2].A
    }
    for flow := 0; ; {
        seen, from, queue := make([]bool, nodes), make([]int, nodes), []int{}
        for v := range nodes {
            if black[v] {
                seen[v], from[v], queue = true, -1, append(queue, v)
            }
        }
        last := -1
        for i := 0; i < len(queue) && last < 0; i++ {
            for _, e := range at[queue[i]] {
                if w := end(e); free[e] > 0 && !seen[w] {
                    seen[w], from[w], queue = true, e, append(queue, w)
                    if white[w] {
                        last = w
                        break
                    }
                }
            }
        }
        if last < 0 {
            return flow, seen
        }
        push := math.MaxInt
        for v := last; from[v] >= 0; v = end(from[v] ^ 1) {
            push = min(push, free[from[v]])
        }
        for v := last; from[v] >= 0; v = end(from[v] ^ 1) {
            free[from[v]] -= push
            free[from[v]^1] += push
        }
        flow += push
    }
}
```

::: proposition prop:fper-min-cut (这个算法是正确的。)
算法停止。终点的流是可采纳集合的最小成本，且$S$包含在每一个最小割中。
:::

::: proof
令$f(p, q) = c(p, q) - a(p, q)$。在任意时刻，$f(q, p) = -f(p, q)$且$f(p, q) \le c(p, q)$。对每个既非黑也非白的节点$p$，$f(p, q)$在$q$上的和为$0$，因为进入$p$的路径也会离开它。令$T$为容许集。把所有这些和对所有$p \in T$求和。在$T$内部的两两配对相互抵消，只有$T$中的黑节点的和不是$0$。所以
$$ \text{flow} = \sum_{p \in T, \ q \notin T} f(p, q) \le c(T) . $$ {#eq:fper-flow-bound}
流每轮至少增长$1$，且有这个上界，所以算法会停止。结束时，没有满足$a(p, q) > 0$的步骤离开$S$。所以对所有$p \in S$和$q \notin S$，有$f(p, q) = c(p, q)$，且流等于$c(S)$。由@eq:fper-flow-bound知$S$代价最小。若$T$是另一个最小割，则对$T$有等式@eq:fper-flow-bound。所以没有满足$a(p, q) > 0$的步骤离开$T$。所有黑色节点都在$T$中，因此$S \subset T$。
:::

如果交换黑色和白色，算法会找出最小的补集。因此它也会找出最大的最小割。割唯一，当且仅当这两个集合相同。

## 网格测量的是什么长度？

设像素的边长为$h$。每一对有公共边的像素，其邻接成本为$h$。则$c(S)$是边界长度，即@sec:fper-opening的长度。当采用*八邻域*时，对有公共边的一对像素赋予成本$ah$，对仅共享一个角的一对像素赋予成本$bh$，其中
$$ a = \sqrt2 - 1 = 0.4142 , \qquad b = 1 - \tfrac{1}{\sqrt2} = 0.2929 . $$ {#eq:fper-eight-weights}
一条长直边，长度为$\ell$，单位法向量为$\nu$，在行方向上约切割$\frac{\ell |\nu_1|}{h}$对邻接点，在列方向上约切割$\frac{\ell |\nu_2|}{h}$对邻接点。在两个对角方向上分别约切割$\frac{\ell |\nu_1 + \nu_2|}{h}$和$\frac{\ell |\nu_1 - \nu_2|}{h}$对邻接点。因此其代价约为$\ell \varphi(\nu)$，其中
$$ \varphi_4(\nu) = |\nu_1| + |\nu_2| , \qquad \varphi_8(\nu) = a \big( |\nu_1| + |\nu_2| \big) + b \big( |\nu_1 + \nu_2| + |\nu_1 - \nu_2| \big) . $$ {#eq:fper-grid-norms}
它们都不是欧几里得长度，更细的网格也无法改变这一点。对于 $\nu = (\cos \theta, \sin \theta)$ 与 $0 \le \theta \le 45°$，我们有 $\varphi_4 = \cos \theta + \sin \theta$。在 $1$ 处为 $0°$，而在 $\sqrt2$ 处为 $45°$，因此最大误差为 $41.4$ 百分比。对于八个邻居，$a + 2b = 1$ 给出 $\varphi_8 = \cos \theta + (\sqrt2 - 1) \sin \theta$。在 $1$ 处为 $0°$，也在 $45°$ 处。其最大值出现在 $22.5°$，值为 $\frac{1}{\cos 22.5°} = 1.0824$。最大误差为 $8.2$ 百分比。增加邻居数量并采用合适的代价会使误差更小 [@boykovkolmogorov2003]。

::: example ex:fper-grid (双锥与半平面的最小割)
设$A$为单位圆盘。该程序将中心位于$A$的像素视为自由像素，其余像素由数据确定。成本为整数：$ah$和$bh$四舍五入至$h$的小数点后五位。对于顶角为$\alpha = 35°$的双锥体，当$\alpha = 55°$及八个邻域时，最小成本见下表。最后一行给出@ex:fper-two-arcs的长度。弦平行于坐标轴，其中$\varphi_8 = 1$。

| $h$ | $\alpha = 35°$ | $\alpha = 55°$ |
| --- | --- | --- |
| $1/8$ | $2.3535$ | $2.3535$ |
| $1/16$ | $2.2500$ | $2.2500$ |
| $1/32$ | $2.3384$ | $2.3384$ |
| 真实长度 | $2.2943$ | $2.2943$ |

两列数据一致。以$55°$为补集的锥体，是经$90°$旋转后的闭合锥体$35°$。切割边位于网格线上，而真实弦线则不在，因此数值上下波动。

对于以半平面为数据，其边界经过中心且与$x$轴成$\theta$角的情况，最小周长集合的边是长度为$2$的弦。网格给出了$h = \frac{1}{32}$的以下成本。数值$2 \varphi$是直线边的值。

| $\theta$ | 四个邻居 | $2 \varphi_4$ | 八个邻居 | $2 \varphi_8$ |
| --- | --- | --- | --- | --- |
| $0°$ | $2.0000$ | $2.0000$ | $2.0183$ | $2.0000$ |
| $22.5°$ | $2.6250$ | $2.6131$ | $2.1673$ | $2.1648$ |
| $45°$ | $2.8750$ | $2.8284$ | $2.0238$ | $2.0000$ |

对于$\theta = 0$，该程序发现最小割是唯一的，且为数据的半平面。对于$\theta = 45°$，即使有八个邻居，最小割也是唯一的。在其他三种情况下，最小割的最小值与最大值不同。因此，在网格上，数据并不一定确定一组最低成本。
:::

::: check chk:fper-existence
1. 为什么$P(E; A)$是在@thm:fper-plateau中要最小化的错误量？
2. 这些都是数$E_0$。网格找不到这些弧。在$A$中，你用手算证明这样的值。
3. 将图片在具有四个邻点的网格中旋转$45°$。一条长水平边的成本会改变多少倍？
:::
