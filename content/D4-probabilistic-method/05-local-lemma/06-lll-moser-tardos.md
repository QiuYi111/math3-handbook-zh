---
title: Moser–Tardos 算法
---

界限@eq:lll-product通常在事件数量$n$上呈指数级变小。如果良好点的概率小到这个程度，那么直到成功的随机试验平均需要极长的时间。J. 贝克于1991年给出了首个快速算法，在比引理@beck1991更强的条件下。2010年，R. A. 摩瑟与G. 塔多斯发现了一个在@thm:lll-general自身条件下成立的算法@mosertardos2010。

## 重采样算法

该算法在 @lem:lll-variables 的设定下运行：事件依赖于相互独立的变量。

::: definition def:lll-resampling (重采样算法的设置) {lean="none: the resampling algorithm is a random process, which is not modeled"}
设 $X_1, \dots, X_m$ 为相互独立的随机变量，每个都只取有限个值。对每个 $i \in [n]$，设 $S_i \subseteq [m]$ 非空，并设 $A_i$ 是由满足 $v \in S_i$ 的 $X_v$ 决定的事件。设 $\Gamma(i)$ 为所有满足 $S_j \cap S_i \ne \emptyset$ 的 $j \ne i$ 组成的集合。**Moser–Tardos 算法**，即重采样算法，如下 @alg:lll-resample 所示。每次执行其第 2 步，就是对所选事件做一次重采样。
:::

::: algorithm alg:lll-resample (重采样算法)
1. 独立地从各自的分布律中抽取每个 $X_v$
2. 只要还有某个 $A_i$ 成立，就按固定规则选一个这样的 $i$，并从各自的分布律中独立地重新抽取满足 $v \in S_i$ 的 $X_v$，与之前的所有抽取无关
3. 返回$X_1, \dots, X_m$的值
:::

该规则可以查看运行的历史；程序选择其列表中排在最前面的那个事件。@alg:lll-hypergraph-coloring和@alg:lll-ksat分别是边和子句的情形。在程序中，变量在 $\{0, \dots, q - 1\}$ 上均匀取值，`maxSteps` 用于终止运行过久的程序。

```go file=examples/D4/locallemma/locallemma.go region=resample
x := make([]int, n)
for v := range x {
    x[v] = rng.IntN(q)
}
steps := 0
for {
    bad := -1
    for i, e := range events {
        if e.Holds(x) {
            bad = i // the first event that holds
            break
        }
    }
    if bad < 0 {
        return x, steps, true
    }
    if steps >= maxSteps {
        return x, steps, false
    }
    for _, v := range events[bad].Vars {
        x[v] = rng.IntN(q) // a new value, independent of the past
    }
    steps++
}
```

@fig:lll-resampling 展示了 @alg:lll-ksat 在一个含四个子句的 3-SAT 公式上的一次运行。

::: figure fig:lll-resampling {fig=d4-lll-resampling width=0.8}
重采样算法（@alg:lll-ksat，种子 1）在公式 $C_1 = x_1 \lor x_2 \lor \neg x_3$、$C_2 = \neg x_2 \lor x_3 \lor x_4$、$C_3 = x_3 \lor \neg x_4 \lor x_5$、$C_4 = \neg x_1 \lor \neg x_3 \lor \neg x_5$ 上的一次运行。第 $t$ 行给出了 $t$ 次重采样后的赋值，最右边是第一个不满足的子句。方框标出了重新抽取的值。在依次对 $C_1$、$C_4$、$C_2$ 和 $C_1$ 进行这 4 次重采样之后，赋值 $0, 1, 1, 1, 1$ 满足所有子句。
:::

在 @fig:lll-resampling 中，四个子句都含有 $x_3$，所以 $d = 3$ 且 $e \cdot 2^{-3} \cdot 4 \approx 1.36 > 1$。下面的定理不适用，但这次运行仍会结束。该定理给出的是所有满足该条件的运行的预期长度的界。

::: theorem thm:lll-moser-tardos (Moser 与 Tardos) {lean="none: rests on def:lll-resampling"}
在@def:lll-resampling的设定下，设$[0, 1)$中的$x_1, \dots, x_n$满足@eq:lll-general。那么对每个$i$，事件$A_i$被重采样的平均次数至多为$x_i/(1 - x_i)$。因此，所有重采样的平均总次数至多为
$$ \sum_{i=1}^{n} \frac{x_i}{1 - x_i} , $$ {#eq:lll-moser-tardos}
该算法以概率1终止，其输出避免所有事件$A_i$。
:::

在@cor:lll-symmetric和$d \ge 1$的对称情形下，权重$x_i = 1/(d + 1)$给出界$n/d$。对于@ex:lll-ring-weights中的环，这个界是$8 \cdot (1/3)/(2/3) = 4$。证明中记录了每次重采样的原因。

## 见证树

运行算法，令$C(t)$为在第$t = 1, 2, \dots$步被重采样的事件。序列$C(1), C(2), \dots$是这次运行的日志。当$j \in \Gamma(i) \cup \{i\}$时，称$A_i$和$A_j$相近。

::: definition def:lll-witness-tree (见证树) {lean="none: rests on runs of the resampling algorithm"}
设$t$为运行中的一步。见证树$\tau(t)$是一棵有根树，树的每个顶点都带有一个事件标签。它一开始只有一个根节点，标签为$C(t)$。然后依次处理$s = t - 1, t - 2, \dots, 1$。如果树中某个顶点的标签与$C(s)$相近，就在深度最大的这类顶点上添加一个子节点，标签为$C(s)$；若这样的顶点有多个，取固定顺序下的第一个。否则跳过这一步$s$。
:::

::: example ex:lll-witness (见证树)
在@fig:lll-witness-tree中，事件$A_1, \dots, A_4$依赖于变量$\{x_i, x_{i+1}\}$，因此当$|i - j| \le 1$时，$A_i$和$A_j$邻近。该对数为$A_1, A_3, A_2, A_4, A_1, A_2, A_1, A_3$。树$\tau(8)$的根为$A_3$。步骤 7 重新采样$A_1$，但它不邻近$A_3$，因此被跳过。步骤 6 在根下方添加$A_2$，步骤 5 在该$A_2$下方添加$A_1$。步骤 4 在根下方添加$A_4$，它是唯一邻近$A_4$的顶点。步骤 3 在深度 3 处添加$A_2$，位于$A_1$下方，后者是邻近它的最深顶点。步骤 2 和 1 在该$A_2$下方、深度 4 处添加$A_3$和$A_1$。
:::

::: figure fig:lll-witness-tree {fig=d4-lll-witness-tree width=1}
(a) 对事件$A_1, \dots, A_4$的8次重采样的日志，其中$A_i$依赖于$x_i$和$x_{i+1}$。第7步（灰色）在$\tau(8)$中被跳过。(b) 见证树$\tau(8)$，每个顶点的步数标在它的左侧。它的深度为4，同一深度的两个顶点，其标签没有公共变量。
:::

由@def:lll-witness-tree可得两个事实。

1. 不同步骤$s < t$对应不同的见证树。如果$C(s) \ne C(t)$，根节点就不同。如果$C(s) = C(t) = A_i$，那么在$t$步之前，对$A_i$的每次重采样都与$\tau(t)$的根节点相近，因此都会得到一个顶点。所以$\tau(t)$中标记为$A_i$的顶点比$\tau(s)$多。
2. 同一深度的两个顶点，其标签不相近。较晚的顶点加入时，另一个已经在树中；如果它的标签与对方相近，这个新顶点就会加得更深。

由事实2，每个顶点的子节点标签互不相同，所以见证树由它的标签决定，只差子节点的顺序。称一棵带标签的有根树为*正规树*，如果每个顶点的子节点标签互不相同，且都与该顶点的标签相近。每棵见证树都是正规树。我们说正规树$\tau$出现在日志中，是指对某个$t$，有$\tau = \tau(t)$。

::: lemma lem:lll-witness-tree (见证树的概率) {lean="none: rests on def:lll-witness-tree"}
对每棵正规树$\tau$，
$$ \mathbb{P}(\tau \text{ occurs in the log}) \le \prod_{u \in \tau} \mathbb{P}(A_{[u]}) , $$
其中$A_{[u]}$是顶点$u$的标签。
:::

::: proof
提前抽好随机性。对每个变量$X_v$，取独立的副本$X_v^{(0)}, X_v^{(1)}, \dots$，它们都服从$X_v$的分布，且彼此独立。让算法开始时使用$X_v^{(0)}$，第$r$次对$v$重采样时使用$X_v^{(r)}$。这个运行过程的分布与原来相同，因为每个新值都与过去独立。

假设$\tau = \tau(t)$，设$u$是$\tau$中为第$s$步添加的顶点，标签为$A_i = C(s)$。设$v \in S_i$。在第$s' < s$步重采样某个涉及变量$v$的事件，其标签与$A_i$相近。处理$s'$时，$u$已经在树中，所以$s'$得到的顶点比$u$深。反过来，若顶点$w$比$u$深，且其标签涉及变量$v$，则它是在$u$之后添加的；否则按“深度最大”的规则，$u$会被放在$w$之下。所以它来自$s$之前的某一步。因此在第$s$步，变量$v$取值为$X_v^{(r)}$，其中$r = r(u, v)$是$\tau$中比$u$深、且标签涉及变量$v$的顶点个数。这个数只依赖于$\tau$。

设$E_u$为事件：当每个满足$v \in S_i$的$X_v$取值为$X_v^{(r(u, v))}$时，$A_i$成立。则$\tau = \tau(t)$推出每个$E_u$都发生，因为$A_i$在第$s$步成立。事件$E_u$的概率为$\mathbb{P}(A_i)$。由事实2，两个标签含有同一变量$v$的顶点深度不同，较深的顶点$r(\cdot, v)$较小。所以不同顶点用的是不同副本，事件$E_u$相互独立，且
$$ \mathbb{P}(\tau \text{ occurs}) \le \mathbb{P}\Big( \bigcap_{u \in \tau} E_u \Big) = \prod_{u \in \tau} \mathbb{P}(A_{[u]}) . \qquad \square $$
:::

## 定理的证明

::: proof
设$N_i$为$A_i$被重采样的次数。由事实1，$N_i$是日志中出现的、根标签为$A_i$的不同正规树的个数。设$T_i$为根标签为$A_i$的正规树的集合。记$x'_j = x_j \prod_{l \in \Gamma(j)} (1 - x_l)$，则$\mathbb{P}(A_j) \le x'_j$。由@lem:lll-witness-tree，
$$ \mathbb{E} N_i = \sum_{\tau \in T_i} \mathbb{P}(\tau \text{ occurs}) \le \sum_{\tau \in T_i} \prod_{u \in \tau} x'_{[u]} . $$
若$x_i = 0$，则$x'_i = 0$和$\mathbb{E} N_i = 0$。设$x_i > 0$。

为了界定了和，将随机树作为分支过程生长。从一个标记为 $A_i$ 的根节点开始。每个标记为 $A_j$ 的顶点，对于每一个 $l \in \Gamma(j) \cup \{j\}$，以概率 $x_l$ 独立地产生一个标记为 $A_l$ 的子节点。固定 $\tau \in T_i$。一个标记为 $A_j$ 且具有子节点标签集合 $W_u$ 的顶点 $u$，恰好拥有这些子节点的概率为
$$ \prod_{l \in W_u} x_l \prod_{l \in (\Gamma(j) \cup \{j\}) \setminus W_u} (1 - x_l) = \prod_{l \in W_u} \frac{x_l}{1 - x_l} \cdot (1 - x_j) \prod_{l \in \Gamma(j)} (1 - x_l) . $$
对$\tau$的所有顶点$u$求积。除根节点外，每个顶点恰好作为一次子节点出现，因此过程产生$\tau$的概率是
$$ p_\tau = \frac{1 - x_i}{x_i} \prod_{u \in \tau} x'_{[u]} . $$
“过程产生$\tau$”对于不同的$\tau$是互斥的，因此$\sum_{\tau \in T_i} p_\tau \le 1$。故
$$ \mathbb{E} N_i \le \frac{x_i}{1 - x_i} \sum_{\tau \in T_i} p_\tau \le \frac{x_i}{1 - x_i} . $$
对$i$求和得到@eq:lll-moser-tardos。重采样的总次数具有有限的期望，因此几乎必然为有限值。该过程仅在$A_i$不再成立时停止。
:::

该定理在变量设定下给出了某个点避开所有事件的另一种证明。@thm:lll-general无需引入变量，且给出概率的下界@eq:lll-product。@fig:lll-resample-count将该下界与随机超图中重采样的期望次数进行比较。

::: figure fig:lll-resample-count {fig=d4-lll-resample-count width=1}
100次运行（种子1至100）中，@alg:lll-hypergraph-coloring的平均重采样次数。对于每个$m = 100, 200, 400, 800, 1600$，存在一个随机的8-正则超图，包含$m$条边和$2m$个顶点（种子为$m$），其中每个顶点最多属于6条边。每条边与其他$d \le 40$条边相交，因此$e \cdot 2^{-7} (d + 1) \le 1$。实线是@thm:lll-moser-tardos的界$m/d$，其值为$d = 34, 36, 38, 39, 40$。虚线是$m \cdot 2^{-7}$，即初始时单色边的平均数量。平均值分别为0.90、1.55、3.21、6.48和13.35。
:::

在@fig:lll-resample-count中，期望值接近初始时的坏边数量：大多数坏边通过一次重采样即可修复。界限$m/d$大约大三倍。

::: check chk:lll-moser-tardos
1. 一个超图满足 @eq:lll-property-b 与 $d = 20$，且有 5000 条边。@thm:lll-moser-tardos 对于重采样的平均次数说了什么？
2. 在@ex:lll-witness中，将$C(7)$改为$A_4$。$\tau(8)$中的第7步移到哪里？
3. 为什么见证树中同一深度的两个顶点有不同标签？
:::
