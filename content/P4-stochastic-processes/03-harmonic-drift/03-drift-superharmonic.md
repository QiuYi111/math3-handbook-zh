---
title: 超调和函数与常返性
---

在@thm:drift-minimal-solution中，一个不等式就够了。现在给满足这个不等式的函数命名，并沿路径跟踪它们。

::: definition def:drift-superharmonic (链的超调和函数)
设$D \subseteq S$。函数$f : S \to \mathbb{R}$在$D$上是超调和的，若$\sum_y P(x, y) |f(y)| < \infty$，且对每个$x \in D$有$Pf(x) \le f(x)$。若$D = S$，则$f$是矩阵为$P$的链的**超调和函数**。
:::

::: lean def:drift-superharmonic
:::

对每个$A \subseteq S$，到达概率$h(x) = \mathbb{P}_x(\tau_A < \infty)$是超调和的：在$A$之外它是调和的，而在$A$上有$Ph \le 1 = h$。

::: lemma lem:drift-supermartingale (沿路径的超调和函数) {lean="none: the proof needs the Markov property of the path law of a chain in a usable form, which Mathlib does not have"}
设$F \subseteq S$，且$V : S \to [0, \infty)$在$S \setminus F$上是超调和的。在每个$\mathbb{P}_x$下，过程$V(X_{n \wedge \tau_F})$是非负超鞅。它几乎必然收敛到有限极限，且
$$ \mathbb{E}_x\big[ V(X_{\tau_F}) \mathbf{1}_{\{\tau_F < \infty\}} \big] \le V(x) . $$ {#eq:drift-stopped}
:::

::: proof
设$M_n = V(X_{n \wedge \tau_F})$。在$\{\tau_F \le n\}$上有$M_{n+1} = M_n$。在$\{\tau_F > n\}$上，状态$X_n$不在$F$中，所以由马尔可夫性质得$\mathbb{E}_x[M_{n+1} \mid \mathcal{F}_n] = PV(X_n) \le V(X_n) = M_n$。由归纳法得$\mathbb{E}_x[M_{n+1}] \le \mathbb{E}_x[M_n] \le V(x)$。每个$M_n$可积，且$M$是超鞅。由@prop:mconv-supermartingale，它几乎必然收敛到一个极限，其均值至多为$V(x)$，所以极限有限。在$\{\tau_F < \infty\}$上，极限为$V(X_{\tau_F})$。
:::

当$F = \emptyset$时，引理说明$V(X_n)$对链的每个非负超调和函数$V$都收敛。P3中的证明基于Doob收敛定理（@thm:mconv-doob）。常返链会反复访问每个状态，这使$V$别无选择。

::: theorem thm:drift-recurrence-superharmonic (常返性与超调和函数) {lean="none: the proof rests on superharmonic functions along a path and on recurrence theory for chains, which are not in Lean yet"}
设$P$不可约。则$P$是常返的，当且仅当$P$的每一个非负超调和函数都是常数。
:::

::: proof
设$P$常返，且$f \ge 0$超调和。固定$x$和$y$。在$\mathbb{P}_x$下，序列$f(X_n)$几乎必然收敛（@lem:drift-supermartingale）。链会无限次访问$x$和$y$（@prop:cmc-recurrent-closed）。所以极限为$f(x)$，也等于$f(y)$。因此$f(x) = f(y)$。

反之，设每个非负超调和函数都是常数。固定状态$a$。函数$f(x) = \mathbb{P}_x(\tau_a < \infty)$是超调和的，且$f(a) = 1$，所以$f = 1$。于是$\mathbb{P}_a(\tau_a^+ < \infty) = Pf(a) = 1$。因此$a$常返，由@prop:markov-recurrence-class知每个状态都常返。
:::

在$\mathbb{Z}$上的简单随机游走是常返的，这说明：若函数对每个$x$满足$f(x) \ge \frac12 (f(x + 1) + f(x - 1))$且非负，则它是常数。这样的函数是凹的；而$\mathbb{Z}$上非常数的凹函数必在其中一侧趋于$-\infty$。

## 有界调和函数

::: proposition prop:drift-liouville (常返链的有界调和函数) {lean="none: the proof rests on the link between recurrence and superharmonic functions, which is not in Lean yet"}
设$P$不可约且常返。则$P$的每一个有界调和函数都是常数。
:::

::: proof
设$|f| \le M$和$Pf = f$。则$f + M$非负且调和，故由@thm:drift-recurrence-superharmonic知其为常数。
:::

**链的刘维尔性质**是指它的每个有界调和函数都是常数。这个名字来自刘维尔关于有界整函数的定理。由该命题，每个不可约常返链都有这个性质。非常返链可能有，也可能没有。

::: example ex:drift-outward (两个瞬态游走)
1. 设 $\frac12 < p < 1$，且在 $\mathbb{Z}$ 上以恒定概率 $p$ 向上走一步。$r = (1 - p)/p < 1$ 的调和函数为 $\alpha + \beta r^x$。这在 $x \to -\infty$ 时有界仅当 $\beta = 0$ 成立。因此，该随机游走是瞬态的，并具有刘维尔性质。
2. 在$\mathbb{Z}$上的向外游走，在$x > 0$处以概率$0.6$向上走，在$x < 0$处以概率$0.4$向上走，在$0$处以概率$\frac12$向上走。设
$$ h(x) = 1 - \tfrac12 \big(\tfrac23\big)^{x} \ (x \ge 0) , \qquad h(x) = \tfrac12 \big(\tfrac23\big)^{|x|} \ (x < 0) . $$ {#eq:drift-outward}
在$x > 0$处，函数$(\frac23)^x$是调和的，由第一部分及$p = 0.6$可知。情形$x < 0$由对称性得出，因为$h(-x) = 1 - h(x)$。在$0$处有$\frac12 (h(1) + h(-1)) = \frac12 (\frac23 + \frac13) = \frac12 = h(0)$。所以$h$是有界的、调和且非常数的。
:::

当游走趋向$+\infty$时，向外游走的鞅$h(X_n)$收敛于$1$；当它趋向$-\infty$时，收敛于$0$（@fig:drift-supermartingale）。其极限$\mathbf{1}_{\{X_n \to \infty\}}$有界，所以由控制收敛定理得$h(x) = \mathbb{P}_x(X_n \to \infty)$。一个非常数的有界调和函数来自趋向无穷的两种不同方式。

::: figure fig:drift-supermartingale {fig=p4-drift-supermartingale width=1.0 panels=2}
非负超鞅会稳定下来。(a) $(\frac23)^{X_n}$的五条路径，对应从$2$出发、$p = 0.6$的反射游走。游走趋向无穷，取值趋于$0$。(b) $h(X_n)$的六条路径，对应从$0$出发的向外游走，其中$h$取自@eq:drift-outward。每条路径趋于$0$或$1$。
:::

::: check chk:drift-superharmonic
1. 证明$P$的两个超调和函数中的较小者仍是超调和的。
2. 当$p = 0.6$时，反射游走是非常返的。给出一个非常数的非负超调和函数。
3. @thm:drift-recurrence-superharmonic的证明在哪里用到$f \ge 0$？用$\mathbb{Z}$上的$f(x) = x$说明这个条件是必要的。
:::
