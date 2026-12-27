---
title: 马尔可夫性
---

前面几章研究了独立变量的序列。许多随机系统并不具有独立的步骤。明天的天气依赖于今天的天气，棋盘游戏中下一个方格依赖于当前所在方格，读者在网页上打开的下一页也依赖于当前页面。每种情况中，过去的影响仅通过当前状态传递。本节将这一思想精确化。

设$S$为有限或可数集合，称为[状态空间]{.idx}。其元素为状态。我们用$i, j, k$表示状态，用$X_0, X_1, X_2, \dots$表示取值于$S$的随机变量序列，所有这些都在同一个概率空间上定义。我们将$n$视为时间，将$X_n$视为第$n$时刻的状态。

::: definition def:transition-matrix (转移矩阵)
$S$上的**转移矩阵**是一族数$P(i, j)$，每个状态对一个，满足
$$ P(i, j) \ge 0 \quad \text{and} \quad \sum_{j \in S} P(i, j) = 1 \quad \text{for each } i \in S . $$
第$i$行是数$P(i, j)$的列表，其中$j \in S$。每一行都是$S$上的分布。
:::

::: lean def:transition-matrix
:::

::: definition def:markov-chain (马尔可夫链)
设$P$为定义在$S$上的转移矩阵，$\mu$为定义在$S$上的概率分布。取值于$S$的序列$X_0, X_1, \dots$是初始分布为$\mu$、转移矩阵为$P$的[马尔可夫链]{.idx}，当且仅当对每个$i$，有$\mathbb{P}(X_0 = i) = \mu(i)$成立。
$$ \mathbb{P}(X_{n+1} = j \mid X_0 = i_0, \dots, X_{n-1} = i_{n-1}, X_n = i) = P(i, j) $$ {#eq:markov-property}
对每一个$n \ge 0$，以及所有满足$\mathbb{P}(X_0 = i_0, \dots, X_n = i) > 0$的状态$i_0, \dots, i_{n-1}, i, j$。
:::

::: lean def:markov-chain
:::

方程@eq:markov-property就是**马尔可夫性**。它包含两点。给定全部过去时，下一状态的分布只依赖于当前状态$i$。并且这个分布在每个时刻$n$都相同：第$P(i, \cdot)$行与$n$无关。具有第二个性质的链称为时齐的。本书中的每条链都是时齐的。

马尔可夫链的概念比测度论更早出现。安德烈·马尔可夫在1906年引入了它，用来证明大数定律对某些相依变量也成立[@markov1906]。A1把马尔可夫链看作矩阵与向量的乘积。本章则用随机序列来建立马尔可夫链，用求和代替矩阵。A1的读者可以在@sec:markov-n-step末尾的链接小节中找到矩阵形式。

## 路径及其概率

马尔可夫性质给出了每条有限路径的概率。这由条件概率的乘法法则（@prop:cp-multiplication-rule）保证。

::: proposition prop:markov-path (路径的概率)
设$(X_n)$为一个马尔可夫链，初始分布为$\mu$，转移矩阵为$P$。对每个$n \ge 0$及所有状态$i_0, \dots, i_n$，
$$ \mathbb{P}(X_0 = i_0, X_1 = i_1, \dots, X_n = i_n) = \mu(i_0) \, P(i_0, i_1) \, P(i_1, i_2) \cdots P(i_{n-1}, i_n) . $$ {#eq:markov-path}
反过来，如果一个序列对所有的$n$和所有状态都满足@eq:markov-path，那么它是一个马尔可夫链，初始分布为$\mu$，转移矩阵为$P$。
:::

::: proof
对$n$作数学归纳。当$n = 0$时，公式为$\mathbb{P}(X_0 = i_0) = \mu(i_0)$。设事件$A_n$为$\{X_0 = i_0, \dots, X_n = i_n\}$，并假设公式对$A_n$成立。若$\mathbb{P}(A_n) = 0$，则由$A_{n+1} \subset A_n$可知$\mathbb{P}(A_{n+1}) = 0$也成立。这时右边也是0，因为它等于$A_n$的右边乘以$P(i_n, i_{n+1})$。若$\mathbb{P}(A_n) > 0$，则
$$ \mathbb{P}(A_{n+1}) = \mathbb{P}(A_n) \, \mathbb{P}(X_{n+1} = i_{n+1} \mid A_n) = \mathbb{P}(A_n) \, P(i_n, i_{n+1}) $$
由马尔可夫性质可得，再由归纳假设就得到$A_{n+1}$的公式。

对逆命题，取一个事件$A_n$，满足$\mathbb{P}(A_n) > 0$，且其最后状态为$i_n = i$。由条件概率的定义（@def:conditional-probability），以及@eq:markov-path对$n$和$n + 1$成立，可得
$$ \mathbb{P}(X_{n+1} = j \mid A_n) = \frac{\mathbb{P}(A_n \cap \{X_{n+1} = j\})}{\mathbb{P}(A_n)} = \frac{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i) P(i, j)}{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i)} = P(i, j) . $$
:::

::: lean prop:markov-path
:::

所以，这对$(\mu, P)$决定了路径每一段的规律。两个具有相同$\mu$和$P$的马尔可夫链，对所有依赖于有限多个时间点的事件具有相同的概率。我们用$\mathbb{P}_i$表示初始分布将质量1集中在状态$i$的链的概率，用$\mathbb{E}_i$表示其期望。“从$i$开始的链”指的就是这个链。

每一对$(\mu, P)$都对应一个马尔可夫链。下面的算法用相互独立的均匀随机数构造一条链，这也是在计算机上模拟链的方法。

::: algorithm alg:markov-simulate (模拟一个马尔可夫链)
输入：状态$0, 1, \dots, m - 1$上的转移矩阵$P$，起始状态$x_0$，步数$n$。输出：一条路径$x_0, x_1, \dots, x_n$。

1. 对$t = 1, 2, \dots, n$：
2. | 令$i = x_{t-1}$。抽取$U$，在$[0, 1)$上均匀分布，且与之前所有抽取都独立。
3. | 令$x_t$为满足$U < P(i, 0) + P(i, 1) + \dots + P(i, j)$的第一个状态$j$。
4. 返回$x_0, x_1, \dots, x_n$。
:::

::: lean alg:markov-simulate
:::

第三步就是第3章（@thm:quantile-transform）中对第$i$行的分布使用的逆变换方法：无论前面的状态是什么，状态$j$都以概率$P(i, j)$出现。所以这条路径满足@eq:markov-path，其中$\mu$是集中在$x_0$处的点质量；由@prop:markov-path可知它是马尔可夫链。从$\mu$中随机抽取的起始状态$x_0$，给出了初始分布$\mu$。Go 包`examples/P1/markov`用矩阵`P`表示链。方法`Step`执行第三步，`Simulate`中的循环就是该算法。

```go file=examples/P1/markov/markov.go region=simulate
path := make([]int, steps+1)
path[0] = start
for t := 1; t <= steps; t++ {
    path[t] = c.Step(rng, path[t-1]) // depends only on the present state
}
return path
```

同样的构造说明，每一对$(\mu, P)$都在某个概率空间上存在一个马尔可夫链：第1章中承载无穷多个独立均匀随机变量的那个概率空间就足够了。

## 马尔可夫链的图

转移矩阵是一个加权有向图。为每个状态画一个点；对满足$P(i, j) > 0$的每一对状态，从$i$到$j$画一个箭头，并在箭头上标上$P(i, j)$。从$i$到$i$的箭头是一个环。这幅图称为该链的**转移图**。从每个状态出发的箭头，其权重之和为1。马尔可夫链像棋盘游戏中的棋子一样沿箭头移动：每个时刻，它按权重选择一条箭头，离开当前状态。

::: example ex:markov-three (三个状态上的马尔可夫链)
在$S = \{1, 2, 3\}$上，马尔可夫链必然从1走到2，从2以概率$\frac12$各走到1或3，从3以概率$\frac13$走到每个状态。@fig:markov-chain-diagram给出了它的图。矩阵中为0的项没有箭头，所以9个项对应6个箭头。从1出发的路径$1, 2, 3, 3, 1$的概率为
$$ P(1, 2) \, P(2, 3) \, P(3, 3) \, P(3, 1) = 1 \cdot \tfrac12 \cdot \tfrac13 \cdot \tfrac13 = \tfrac{1}{18} . $$
路径$1, 3$的概率为$P(1, 3) = 0$：没有箭头从1指向3。
:::

::: figure fig:markov-chain-diagram {fig=p1-chain-diagram width=0.85}
@ex:markov-three中的马尔可夫链作为加权有向图，旁边是它的转移矩阵。矩阵的第$i$行列出了从$i$出发的箭头的权重。为0的项，例如$P(1, 3)$，表示这里没有箭头。
:::

链的一条路径就是沿着图中的箭头走，也就是D1（@def:walk）中定义的有向游走。它的概率@eq:markov-path等于沿途各箭头权重的乘积，再乘以起点对应的$\mu$。

::: example ex:markov-weather (天气链)
一个城镇有三种天气：晴天、多云和雨天。一个简单模型认为，明天是什么天气只取决于是今天什么天气，概率由下面各行给出：
$$ \begin{array}{c|ccc} & \text{sunny} & \text{cloudy} & \text{rainy} \\ \hline \text{sunny} & 0.7 & 0.2 & 0.1 \\ \text{cloudy} & 0.3 & 0.4 & 0.3 \\ \text{rainy} & 0.2 & 0.3 & 0.5 \end{array} $$
晴天之后接着是晴天的概率为0.7，所以晴天会成段出现。每隔一天，这段连续晴天以概率0.3结束，与其他日子无关。因此这段的长度服从参数为$1 - 0.7 = 0.3$的几何分布（@def:geometric），平均为$\frac{1}{0.3} \approx 3.3$天。@fig:weather-chain给出了转移图和该链的60天模拟，用@alg:markov-simulate绘制。
:::

## 四条反复出现的链

本章中会反复出现四条链。

1. 整数上的简单随机游走。状态是整数$\mathbb{Z}$，其中$P(i, i + 1) = p$，$P(i, i - 1) = 1 - p$。取$X_0 = 0$，独立的步长$\xi_1, \xi_2, \dots$以概率$p$等于$+1$，以概率$1 - p$等于$-1$，则游走为$X_n = \xi_1 + \dots + \xi_n$。当$p = \frac12$时，它称为**简单随机游走**。第5节还会讨论格点$\mathbb{Z}^d$上的游走：它以概率$\frac{1}{2d}$走到它的$2d$个邻点之一。
2. 赌徒破产问题。一个赌徒有$i$单位，每局赌1单位。她以概率$p$赢一局，以概率$q = 1 - p$输一局。当她有$N$单位或0单位时停止。状态为$0, 1, \dots, N$。对$0 < i < N$，转移矩阵的各行与随机游走的相同；状态$0$和$N$满足$P(0, 0) = P(N, N) = 1$。
3. 厄恩费斯特箱子模型。保罗和塔季扬娜·厄恩费斯特在1907年提出了这个描述气体在两个箱子间流动的模型[@ehrenfest1907]。两个箱子中共有$M$个球。每一步随机等概率地选一个球，把它移到另一个箱子。状态是左箱中球的个数$k$，转移为$P(k, k - 1) = \frac{k}{M}$、$P(k, k + 1) = \frac{M - k}{M}$。
4. 图上的随机游走。设$G$是没有孤立顶点的有限图。从顶点$u$出发，游走等概率地走到$u$的一个相邻顶点：若$v$与$u$相邻，则$P(u, v) = \frac{1}{\deg u}$，否则为0。度$\deg u$是相邻顶点的个数（@def:degree）。

在每一个例子中，检查各行之和是否为1。对于厄恩费斯特箱子模型，$\frac{k}{M} + \frac{M - k}{M} = 1$；对于图上的随机游走，$u$这一行有$\deg u$个等于$\frac{1}{\deg u}$的项。

## 重新开始

马尔可夫性质还有更强的形式。已知马尔可夫链在时刻$m$处于$i$，$m$之后的整个未来就是一个从$i$开始的新链，与过去无关。本章的证明采用的就是这种形式。

::: proposition prop:markov-restart (马尔可夫链重新开始)
设$(X_n)$是转移矩阵为$P$的马尔可夫链，设$m \ge 0$，设状态$i$满足$\mathbb{P}(X_m = i) > 0$。设事件$A$只依赖$X_0, \dots, X_m$，且满足$A \subset \{X_m = i\}$和$\mathbb{P}(A) > 0$。那么对每个$n \ge 0$和所有状态$j_1, \dots, j_n$，
$$ \mathbb{P}(X_{m+1} = j_1, \dots, X_{m+n} = j_n \mid A) = \mathbb{P}_i(X_1 = j_1, \dots, X_n = j_n) . $$
换句话说：在已知$A$的条件下，序列$X_m, X_{m+1}, \dots$是一个转移矩阵为$P$、从状态$i$开始的马尔可夫链。
:::

::: proof
证明留作@exr:markov-restart。
:::

::: lean prop:markov-restart
:::

这个命题说明了马尔可夫链为什么会“忘记”过去。两个各有5单位的赌徒，不管之前是怎么玩到这里的，他们的未来都相同。

::: pitfall pit:markov-not-independent
马尔可夫性质并不意味着$X_{n+1}$与$X_{n-1}$独立。在天气链中，两天前下过雨会通过昨天的天气，使今天下雨的可能性变大。这个性质说的是：给定现在$X_n$，$X_{n+1}$与过去独立。另外，马尔可夫链的函数不一定是马尔可夫链。@exr:markov-function给出了一个例子。
:::

::: check chk:markov-property
1. 在链 @ex:markov-three中，从起点 2 出发路径 $2, 3, 2, 1$的概率是多少？
2. 在天气链中，一个晴天之后恰好接着两个晴天，然后是一个非晴天的概率是多少？
3. 写出包含$M = 2$个球的厄恩费斯特链的各行。
:::
