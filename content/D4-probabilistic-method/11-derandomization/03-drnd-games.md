---
title: Erdős–Selfridge 定理
---

游戏中对手的走法不是随机的。尽管如此，条件期望仍能指导玩家，正如 P. Erdős 和 J. Selfridge 于1973年所示[@erdosselfridge1973]。

## Maker–Breaker 游戏

::: definition def:drnd-maker-breaker (Maker–Breaker 游戏) {lean="none: games and strategies are not modeled"}
设$V$为有限点集，设$\mathcal{F}$为$V$的子集族，称为获胜集。在$(V, \mathcal{F})$上的 **Maker–Breaker 游戏**中，两名玩家 Maker（制作方）和 Breaker（破坏方）轮流取点，Maker 先手。每步中，玩家取一个尚未被任何玩家占有的点。若 Maker 占有某个获胜集的全部点，则 Maker 获胜。若所有点都被取走而 Maker 未占有任何获胜集，则 Breaker 获胜。
:::

与井字游戏不同，Breaker 不需要自己的获胜集。*策略*为每个局面指定下一步走法；若玩家凭它对对手的所有走法都能获胜，则该策略获胜。

## 势函数

在游戏的一个局面中，若 Breaker 占有某个获胜集的至少一个点，则称该获胜集为*死*的，否则称为*活*的。对活集$A$，令$f(A)$为它仍未被占有的点数。局面的势为
$$ \Phi = \sum_{A \text{ alive}} 2^{-f(A)} . $$ {#eq:drnd-potential}
它是一个条件期望：若每个自由点以概率$1/2$独立地归 Maker 所有，则活集成为 Maker 获胜集的概率为$2^{-f(A)}$。因此$\Phi$是随机进行后 Maker 获胜集数的期望。

对自由点$y$，令其权重$w(y)$为所有经过$y$的活集$A$的$2^{-f(A)}$之和。Breaker 取$y$时，这些集合变成死集，$\Phi$减少$w(y)$。Maker 取$x$时，经过$x$的活集的项加倍，$\Phi$增加$w(x)$。

::: algorithm alg:drnd-breaker (Erdős–Selfridge 的策略)
1. 在 Breaker 的每一步，计算每个自由点$y$的权重$w(y)$
2. 取一个权重最大的自由点
:::

::: theorem thm:drnd-erdos-selfridge (埃爾多斯与塞利奇) {lean="none: rests on def:drnd-maker-breaker"}
设$\mathcal{F}$为有限集$V$上的获胜集族，且
$$ \sum_{A \in \mathcal{F}} 2^{-\lvert A \rvert} < \frac12 . $$ {#eq:drnd-es-condition}
则@alg:drnd-breaker中的策略使 Breaker 在$(V, \mathcal{F})$上的 Maker–Breaker 游戏中获胜。
:::

::: proof
开始时所有集合都是活的，且$f(A) = \lvert A \rvert$，所以由@eq:drnd-es-condition得$\Phi_0 < 1/2$。Maker 的第一步取某个$x$，$\Phi$增加$w(x) \le \Phi_0$，因为$w(x)$是总和$\Phi_0$的一部分。所以第一步后$\Phi \le 2 \Phi_0 < 1$。

现取 Breaker 的一步$y$及 Maker 的回应$x$，权重$w$取该轮之前的值。Breaker 的一步使$\Phi$减少$w(y)$。此后，经过$x$的活集是此前不含$y$的那些，所以由$y$的选择，新权重满足$w'(x) \le w(x) \le w(y)$。Maker 的一步使$\Phi$增加$w'(x)$，所以这一轮不增加$\Phi$。

因此每一步之后都有$\Phi < 1$。若 Maker 在某时刻占有获胜集$A$，则$A$将是活的且$f(A) = 0$，从而$\Phi \ge 2^0 = 1$。所以 Maker 永远不会占有获胜集，Breaker 获胜。
:::

该证明是条件期望方法中取最小化的形式。函数`BreakerMove`把权重保持为整数，乘以$2^L$以对应最大获胜集的大小$L$。其主要步骤如下：

```go file=examples/D4/derandom/derandom.go region=breaker
weight := make([]*big.Int, len(owner))
for y := range weight {
    weight[y] = new(big.Int)
}
for _, a := range sets {
    free, alive := 0, true
    for _, x := range a {
        alive = alive && owner[x] != Breaker
        if owner[x] == Free {
            free++
        }
    }
    if !alive || free == 0 {
        continue
    }
    w := new(big.Int).Lsh(big.NewInt(1), uint(maxLen-free))
    for _, x := range a {
        if owner[x] == Free {
            weight[x].Add(weight[x], w)
        }
    }
}
best := -1
for y, o := range owner {
    if o == Free && (best < 0 || weight[y].Cmp(weight[best]) > 0) {
        best = y
    }
}
```

该测试对300个随机棋盘各对局一次，棋盘满足@eq:drnd-es-condition小于$1/2$，对手分别是随机 Maker 和贪心 Maker；Breaker 从未输。严格界是必要的：在点集$\{0, 1, 2\}$上，若获胜集为$\{0, 1\}$和$\{0, 2\}$，则总和为$1/2$，Maker 先取0即可获胜。若 Breaker 先手，则$\Phi_0 < 1$就足够（@exr:drnd-breaker-first）。@fig:drnd-game和@fig:drnd-potential展示了两个游戏。

::: figure fig:drnd-game {fig=d4-drnd-game width=1}
在$K_6$的15条边上的 Maker–Breaker 游戏，以15个$K_4$的边集为获胜集，所以$\Phi_0 = 15/64$。Maker 取权重最大的点，Breaker 按@alg:drnd-breaker行动；平局时取字典序最前的边。(a) 终局：Maker 的8条边为实线，Breaker 的7条边为虚线。(b) 每步之后的势。它在 Maker 的第一步后升到$21/64$，从第8步起为0，此时每个$K_4$都含有 Breaker 的一条边。
:::

::: figure fig:drnd-potential {fig=d4-drnd-potential width=1}
40个点、40步的游戏中的势，有120个随机获胜集，每个含8个点（种子2026），所以$\Phi_0 = 15/32$。Breaker 按@alg:drnd-breaker行动。面对取最大权重点的 Maker，$\Phi$在第一步后达到峰值$77/128 \approx 0.60$，并在第22步达到0。面对取随机自由点的 Maker（种子7），它达到峰值$147/256 \approx 0.57$，并在第18步达到0。一轮指 Breaker 的一步和随后的 Maker 的一步，且任何一轮都不会使势增加。
:::

## 拉姆齐游戏

设这些点为$K_n$的边，获胜集合为$K_k$的各个副本的边集。制胜方最终掌握大约一半的边。一个随机的一半会包含一个大小接近$2 \log_2 n$的团（@thm:smm-clique-two-point）。阻击方可以阻止这种情况发生。

::: proposition prop:drnd-ramsey-game (拉姆齐游戏) {lean="none: rests on thm:drnd-erdos-selfridge"}
设$n \ge 1$和$k \ge 3$为整数，且满足$k \ge 2 \log_2 n$。在图$K_n$的边上的制作者-破坏者游戏中，若获胜集合是$K_k$的副本，则破坏者有获胜策略。
:::

::: proof
共有$\binom{n}{k}$个大小为$\binom{k}{2}$的获胜集。由$\binom{n}{k} \le n^k / k!$和$n \le 2^{k/2}$可得，
$$ \sum_{A} 2^{-\lvert A \rvert} = \binom{n}{k} 2^{-\binom{k}{2}} \le \frac{1}{k!} \big( n \, 2^{-(k-1)/2} \big)^k \le \frac{1}{k!} \big( 2^{1/2} \big)^k = \frac{2^{k/2}}{k!} . $$
设$g(k) = 2^{k/2}/k!$。则$g(3) = 2^{3/2}/6 \approx 0.471 < 1/2$，且$g(k+1)/g(k) = 2^{1/2}/(k + 1) < 1$。于是对所有$k \ge 3$都有$g(k) < 1/2$，因此@thm:drnd-erdos-selfridge适用。
:::

因此，破坏者能让制作者无法得到大小为$2 \log_2 n$的团，而随机选取一半边时会出现这种大小的团。

::: check chk:drnd-games
1. 计算在$K_5$的边所构成的图上，以$K_4$的各个副本为获胜集的游戏中的$\Phi_0$。@thm:drnd-erdos-selfridge是否适用？
2. 在某个局面中，经过自由点$y$的活集有：$\{y, z\}$，其中$z$是自由的；以及$\{y, u, v\}$，其中$u$属于制作者，$v$是自由的。$w(y)$是多少？
3. 为什么证明要把制作者的第一次选择与后续各轮分开处理？
:::
