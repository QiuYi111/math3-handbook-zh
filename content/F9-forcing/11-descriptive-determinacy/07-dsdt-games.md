---
title: 无限游戏
---

我们现在将第11.1节的内容精确化。在@thm:dsdt-gale-stewart之前，本节内容在ZF中成立。

## 策略

::: definition def:dsdt-strategy (游戏与策略)
设$X$为非空集，$A \subseteq X^\omega$。在**无限游戏**$G_X(A)$中，两位玩家轮流从$X$中选取元素：玩家I选$x_0$，玩家II选$x_1$，玩家I选$x_2$，依此类推。序列$x = (x_0, x_1, x_2, \dots)$称为*对局*。若$x \in A$，则玩家I获胜；若$x \notin A$，则玩家II获胜。对$X = \omega$，记作$G(A)$。

I的一个*策略*是一个从有限偶数长序列到$X$的函数$\tau$。如果对所有$k$有$x_{2k} = \tau(x \restriction 2k)$，则一局游戏*遵循*$\tau$。II的一个策略是从有限奇数长序列到$X$的函数$\rho$；如果对所有$k$有$x_{2k + 1} = \rho(x \restriction (2k + 1))$，则一局游戏遵循$\rho$。**获胜策略**是指使用它的玩家在每一局遵循它的游戏中都获胜的策略。如果某一方拥有获胜策略，则游戏是**确定的**。
:::

到目前为止，字母$G$是一个通用滤子，而在$M[G]$中它仍然如此。从这里开始，$G(A)$是一个游戏。有限序列也称为*位置*。

两位玩家不可能都有获胜策略：存在一局同时遵循两个策略的游戏，而只有一方能赢它。所以“II有获胜策略”推出“I没有获胜策略”。反过来就是确定性问题。

如果某步棋被禁止，那么先做出该禁止步棋的玩家将输。我们将这一点写入$A$。

## 开放游戏

集合$X^\omega$带有拓扑，其基本开集是$[p] = \{x : p \subseteq x\}$，与$X = \omega$的情况相同。若玩家I到达满足$[p] \subseteq A$的位置$p$，她就赢得以开集$A$定义的游戏。因此她赢的每局游戏都在有限步后胜负已定。这足以从末尾倒推，只是现在的步数用序数来数。

::: theorem thm:dsdt-gale-stewart (盖尔与斯图尔特)
设$X$是一个带有良序的集合，设$A \subseteq X^\omega$是开集或闭集。则$G_X(A)$是确定的。这是ZF公理体系中的一个定理。
:::

::: proof
设$A$为开集。我们按序数递归定义位置集合$W_\alpha$。设$W_0$是所有满足$[p] \subseteq A$的位置$p$组成的集合。对$\alpha > 0$，设$W_{< \alpha} = \bigcup_{\beta < \alpha} W_\beta$。位置$p$属于$W_\alpha$，当且仅当

- $p \in W_{< \alpha}$，或
- 该轮到玩家I走$p$，并且对某个$m \in X$有$p^\frown m \in W_{< \alpha}$，或者
- 该轮到玩家II走$p$，并且对每个$m \in X$都有$p^\frown m \in W_{< \alpha}$。

设 $W = \bigcup_\alpha W_\alpha$。$p \in W$ 的秩是满足 $p \in W_\alpha$ 的最小 $\alpha$。

*情形1：$\emptyset \in W$。* 玩家I这样走：在$W$中秩为正的位置，她走使新位置秩更小的最小一步。玩家II从$W$中秩为正的位置走出的一步，也会使秩变小。所以秩不断减小，经过有限步后变为$0$。此后无论怎样走，对局都在$A$中。所以玩家I有获胜策略。

*情形2：$\emptyset \notin W$。* 如果$p \notin W$且轮到玩家I走，那么每个$p^\frown m$都在$W$外。如果$p \notin W$且轮到玩家II走，那么存在$p^\frown m$在$W$外。否则每个$p^\frown m$都有秩，且对每个大于所有这些秩的$\alpha$，$p$都会属于$W_\alpha$。所以玩家II总是走留在$W$外的最小一步。设$x$是这样的对局，并假设$x \in A$。由于$A$是开集，存在$n$使$[x \restriction n] \subseteq A$，所以$x \restriction n \in W_0$。这是矛盾。所以玩家II有获胜策略。

*闭集。* 如果$A$是闭集，就改为让玩家II玩相应的开集游戏。在证明中交换两位玩家。
:::

这是**Gale-Stewart定理**。$X$的良序选择最优移动，因此无需选择公理。

::: example ex:dsdt-open-ranks (秩为超限的开放游戏)
玩家I先走一步，但这步没有意义。然后玩家II报一个数$n$。如果玩家I接下来每次的$n$步都写$1$，她就获胜。无论玩家II怎么做，她都能做到。秩是什么？@fig:dsdt-open-game给出了这些秩。

设$r_k$是轮到玩家I走且还要写$k$个1的位置的秩。那么$r_0 = 0$且$r_1 = 1$。对$k \ge 2$，她写一个1，玩家II任意走一步，然后她还需要$k - 1$个1。所以$r_k = r_{k - 1} + 2$，且对$k \ge 1$有$r_k = 2k - 1$。在玩家II报数$n$之前的位置，所有数$r_n$都必须小于该秩，而这个秩是$\omega$。所以空位置的秩是$\omega + 1$。

秩$\omega$表示：玩家I会在有限步后获胜，但在玩家II说话之前，谁也不知道需要多少步。
:::

::: figure fig:dsdt-open-game {fig=f9-dsdt-open-game width=0.95}
@ex:dsdt-open-ranks中的秩。圆圈表示轮到玩家I走的位置，方块表示轮到玩家II走的位置。玩家I的每个好走法和玩家II的每个走法都会降低秩。从$\omega$的走法会到达无穷多个有限秩之一。
:::

## 有限游戏作为程序

如果每局游戏的长度为$n$，并且只有有限多个走法，那么不需要序数。

::: algorithm alg:dsdt-finite-game (通过逆向归纳法求解赢家)
*输入：* 长度$n$、可能走法的个数$k$、I 的获胜走法集合，以及局面$p$。*输出：* 从局面$p$出发，能强制获胜的是哪一位玩家。

1. 如果$p$的长度为$n$，就检查 I 是否在这个走法中获胜，然后停止。
2. 设$P$为轮到走棋的玩家。对每一步走法$m < k$，用这个算法从$p^\frown m$找出赢家。如果赢家是$P$，答案就是$P$，然后停止。
3. 答案是另一位玩家。
:::

```go file=examples/F9/games/games.go region=winner
if len(p) == g.N {
    if g.Win(p) {
        return I
    }
    return II
}
mover := Player(len(p) % 2)
for m := 0; m < g.K; m++ {
    if g.Winner(append(p, m)) == mover {
        return mover
    }
}
return 1 - mover
```

类型`Game`有长度`N`、走法数`K`和函数`Win`。调用`append(p, m)`生成走完这一步后的局面。第一个找到获胜走法的玩家结束循环。策略来自同一个递归：选择第一步走下去能让你获胜的局面。五比特开局游戏共有$63$个局面，其中$30$个由 I 获胜。包`examples/F9/games`的测试检查由@ex:dsdt-table给出的表，并让策略与对方玩家可能的每一种走法对弈。

## 一个未被确定的游戏

::: proposition prop:dsdt-undetermined (选择公理给出一个未被确定的游戏)
假设选择公理成立，则存在集合$A \subseteq \mathcal{N}$，使得$G(A)$未被确定。
:::

::: proof
策略是从可数集到$\omega$的函数。因此每位玩家都有$2^{\aleph_0}$个策略。对每个$\alpha < 2^{\aleph_0}$，设$(\tau_\alpha)$和$(\rho_\alpha)$分别是 I 和 II 的策略列表。给定一方玩家的策略，另一方玩家的走法可以自由选择，不同的走法得到不同的对局。因此，按照每个策略可以有$2^{\aleph_0}$个对局。

通过对$\alpha$的递归，我们选取两个对局。设$a_\alpha$是一个遵循$\tau_\alpha$的对局，并且不同于所有满足$\beta < \alpha$的$b_\beta$。设$b_\alpha$是一个遵循$\rho_\alpha$的对局，并且不同于所有满足$\beta \le \alpha$的$a_\beta$。这是可以做到的，因为需要避开的对局少于$2^{\aleph_0}$个。设$A = \{b_\alpha : \alpha < 2^{\aleph_0}\}$。没有$a_\alpha$属于$A$。

所以策略$\tau_\alpha$不是获胜策略，因为 I 在对局$a_\alpha$中输了。策略$\rho_\alpha$不是获胜策略，因为 II 在对局$b_\alpha$中输了。而这些就是全部策略。
:::

这个证明没有给出$A$的定义。如果$\mathbf{V} = \mathbf{L}$，那么序$<_{\mathbf{L}}$会做出选择，此时低层次的投影集$A$就足够了。没有这样的假设，$A$必须有多复杂？

::: check chk:dsdt-games
1. 当$x_1 = x_0 + 1$时，玩家 I 获胜。空局面的秩是多少？谁会赢？
2. 设$A \subseteq \mathcal{N}$是一个单元素集合。在$G(A)$中谁会赢？请给出策略。
3. 在证明@thm:dsdt-gale-stewart的哪一步中，我们用到了$A$是开集这一条件？对于含有无限多个 1 的序列组成的集合，这一步会出什么问题？
4. 两位玩家进行一场游戏，每场对局都在有限步内结束，但对局长度没有上限。没有平局。其中一位玩家有必胜策略吗？
:::
