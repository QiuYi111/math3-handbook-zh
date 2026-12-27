---
title: 残差网络与增广路径
---

一种自然地构建流量的方法是贪心法：寻找一条从$s$到$t$且边未满的路径，发送路径允许的最大流量，然后重复此过程。图@fig:flw-residual的左半部分展示了这种方法的失败情况。该网络有五条边，贪心算法首先沿路径$s, a, b, t$发送2个单位流量。此后，从$s$到$t$的每条路径都存在已满的边，贪心算法因此停止，流量值为2。然而，割$\{s\}$的容量为3，存在一个值为3的流量。贪心算法在边$ab$上做出了错误选择，而这一选择无法撤销。

解决方法是允许一条路径抵消流量。沿$ab$反向发送一个单位，从$b$到$a$，会将一个单位从$ab$移除。这使得到达$a$的单位可以沿$at$前行，而从$s$到达$b$的单位则接管原先沿$bt$的路径。残差网络记录这两种变化。

::: definition def:flw-residual (残差网络)
设$f$为图$N$中的一个流。顶点对的残差容量是
$$c_f(u, v) = c(u, v) - f(u, v) + f(v, u).$$
**残量网络**$N_f$的顶点集为$V$，并且对每一对满足$c_f(u, v) > 0$的顶点，都有一条容量为$c_f(u, v)$的弧$(u, v)$。关于$f$的增广路是$N_f$中从$s$到$t$的一条路，它的残量容量$\delta$是其各条弧的残量容量中的最小值。
:::

::: lean def:flw-residual
:::

剩余容量由两部分组成。其中 $c(u, v) - f(u, v)$ 是弧 $(u, v)$ 上剩余的容量，$f(v, u)$ 是可被取消的反向弧上的流量。当 $f(u, v) < c(u, v)$ 时，弧 $N_f$ 为前向弧；当它与正向流量的弧方向相反时，为后向弧。若同时存在弧 $(u, v)$ 和 $(v, u)$，则两部分相加。残余网络最多有 $2m$ 条弧，因为 $N$ 中的每条弧 $(u, v)$ 最多产生 $(u, v)$ 和 $(v, u)$ 这两组弧。

::: figure fig:flw-residual {fig=d12-flw-residual width=0.95}
左边：一个网络中，沿$s, a, b, t$的流量为2，以流量/容量表示。从$s$到$t$的每条路径上的弧均满载。右边：其残差网络。虚线弧$as$、$ba$和$tb$方向与已有流量的弧相反，路径$s, b, a, t$具有残差容量1。
:::

在@fig:flw-residual的右半部分，弧$(s, b)$有容量1，弧$(b, a)$可以在$ab$上抵消2单位的流量。路径$s, b, a, t$是一条增广路径，其上具有$\delta = \min(1, 2, 1) = 1$。

## 扩充一个流

沿路径$P$的$N_f$，将$f$增加$0 < \delta' \le \delta$，逐个处理路径中的每条弧$(u, v)$$P$。设$a = \min(\delta', f(v, u))$。将$f(v, u)$减少$a$，并将$f(u, v)$增加$\delta' - a$。因此，该路径首先在反向弧上抵消流量，并利用$(u, v)$上的空余容量来承载其余部分。在这两种情况下，从$u$到$v$的净流量$f(u, v) - f(v, u)$恰好增加$\delta'$。

::: proposition prop:flw-augment (增加会使数值变大) {lean="none: this library has augmenting paths, but not the flow after an augmentation"}
令$P$为关于$f$的一条增广路，其残量容量为$\delta$，并令$0 < \delta' \le \delta$。沿$P$将$f$增大$\delta'$，得到流$f'$，满足$|f'| = |f| + \delta'$。对于$P$的每条弧$(u, v)$，其残量容量分别为$c_{f'}(u, v) = c_f(u, v) - \delta'$和$c_{f'}(v, u) = c_f(v, u) + \delta'$；其余顶点对上的残量容量不变。
:::

::: proof
固定弧段 $(u, v)$ 的 $P$，并设 $a = \min(\delta', f(v, u))$。新值 $f(v, u) - a$ 至少为 0，至多等于原值。对于 $(u, v)$，若 $a = \delta'$，则流量不变。否则 $a = f(v, u)$，新的流量为 $f(u, v) + \delta' - f(v, u) \le f(u, v) + c_f(u, v) - f(v, u) = c(u, v)$。因此满足容量条件。

为验证守恒，注意：一条路径至多经过每个顶点一次，而且只有$P$与各自反向的弧对会发生变化。设$w \ne s, t$是$P$的顶点。路径沿着一条弧$(x, w)$进入$w$，再沿着一条弧$(w, y)$离开它。从$x$到$w$的净流量增加了$\delta'$，这使$w$的入流减出流增加了$\delta'$。从$w$到$y$的净流量增加了$\delta'$，这使该差值减少了$\delta'$。因此，守恒在$w$处成立。顶点$s$是$P$的第一个顶点，它的净流出增加了$\delta'$，所以$|f'| = |f| + \delta'$。剩余容量由$c_f(u, v) = c(u, v) - \bigl( f(u, v) - f(v, u) \bigr)$可知，因为从$u$到$v$的净流量增加了$\delta'$。
:::

@fig:flw-augment展示了沿$s, b, a, t$的$\delta = 1$的增广。在$ab$上的流量从2降至1，新的流量为3。它等于割$\{s\}$的容量，因此是根据@prop:flw-weak-duality得到的最大流。

::: figure fig:flw-augment {fig=d12-flw-augment width=0.95}
左：残差网络中的一条增广路径$s, b, a, t$在@fig:flw-residual中。右：增广1后的流量。路径$ab$上的流量从2降至1，其值为3，割$\{s\}$表明这是最可能的情况。
:::

## 福特-富尔克森方法

**福特-福尔克森方法**通过一条路径的全部残差容量进行增广，直到不再存在增广路径为止 [@ford1956]。它是一种方法而非算法，因为它未明确指定选择哪条路径。

::: algorithm alg:flw-ford-fulkerson (福特-富尔克森方法)
一个流网络 $N$，包含源点 $s$ 和汇点 $t$。

1. 设 $f(u, v) = 0$ 对所有数对成立
2. while $N_f$ 中从 $s$ 到 $t$ 存在路径：
3. $\quad$选择这样一条路$P$，并令$\delta$为它的残量容量
4. $\quad$ 加上 $f$ 沿着 $P$ 由 $\delta$ 扩展
5. 返回 $f$
:::

从$s$在$N_f$中搜索，通过深度或广度方式，找到一条路径或报告不存在，耗时$O(n + m)$步。通过@prop:flw-augment，循环中的每一步都保持并提升$f$的流动值。对于整数容量，这证明了循环会终止。

::: proposition prop:flw-ford-fulkerson-integer (整数容量) {lean="none: the proof needs the augmentation along a path, which this library has not stated yet"}
如果所有容量都是整数，则@alg:flw-ford-fulkerson会停止。它计算的所有流都取整数值。如果$f^*$是它返回的流，则最多进行$|f^*|$次增广，共需$O((n + m) |f^*|)$步。
:::

::: proof
由增广次数进行归纳，该流取整数值。初始状态为零流。若$f$为整数，则每个$c_f(u, v)$均为整数，因此$\delta$为正整数，增广后的流也为整数。每次增广使流值增加$\delta \ge 1$。流值从0开始，且不超过割$\{s\}$的容量，由@prop:flw-weak-duality可知。因此循环最多运行$|f^*|$次，每次迭代需$O(n + m)$步。
:::

兰兰的Go函数`FordFulkerson`通过深度优先搜索寻找路径。递归方法`augment`在尚未查看的顶点中从`u`到`t`寻找一条路径，并将迄今为止找到的最小剩余容量保存在`limit`中。当到达`t`时，调用返回该数值，并在返回途中将它沿着路径上的每条弧推送。

```go file=examples/D12/flow/fordfulkerson.go region=ford-fulkerson
if u == t {
    return limit
}
seen[u] = true
for _, i := range g.Out[u] {
    a := g.Arcs[i]
    if r := a.Cap - a.Flow; r > 0 && !seen[a.To] { // an arc of the residual network
        if d := g.augment(a.To, t, min(limit, r), seen); d > 0 {
            g.push(i, d) // the flow on the reverse arc falls by d
            return d
        }
    }
}
return 0
```

在博弈中，$N_f$的反向弧是免费获得的。一条流量为$x$的弧，其对应弧的容量为0，流量为$-x$，因此该对应弧的剩余容量为$x$。如果$(u, v)$和$(v, u)$都是网络中的弧，程序会保留两对弧，且从$u$到$v$的两条弧的剩余容量之和为$c_f(u, v)$。

::: check chk:flw-residual
1. 画出流量@fig:flw-opening的残差网络。是否存在从$s$到$t$的路径？
2. 从网络@fig:flw-residual中的零流开始。沿$s, a, t$增广，然后沿$s, b, t$增广。现在流量是多少？是否存在第三条增广路径？
3. $(u, v)$的剩余容量为何永不为负？
:::
