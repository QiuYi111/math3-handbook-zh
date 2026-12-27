---
title: 有界表
---

Church 定理把一个运行写成一阶句子（@prop:rice-tableau-sentence）。如果步数有界$T$，命题公式就够了，即 D12 的表（@def:ckl-tableau），这里针对单向机（@thm:turm-one-way）。

设$M$是一台单向机，有$g = |\Gamma| \ge 2$个磁带符号和$q = |Q|$个状态。一个*单元符号*是$(\mathord{-}, a)$，即没有磁头的单元，或$(p, a)$，即磁头处于状态$p$；这样的符号共有$s = g(q + 1)$个。若$\delta(p, a)$未定义，则称$(p, a)$为*停机*。在$T$步内，磁头只访问单元$0, \dots, T$。

*局部规则*$f$给出单元$x$在一步之后的符号，它由单元$x - 1$、$x$、$x + 1$的符号$l$、$c$、$r$得出，其中至多一个单元含有磁头。单元$0$没有$l$，单元$T$没有$r$。

1. 若$c = (p, a)$停机，则$f = c$。若$\delta(p, a) = (b, \mathrm{L}, p')$在单元$0$，则$f = (p', b)$。否则$\delta(p, a) = (b, D, p')$给出$f = (\mathord{-}, b)$。
2. 若$c = (\mathord{-}, a)$，且$l = (p, e)$满足$\delta(p, e) = (b, \mathrm{R}, p')$，则$f = (p', a)$。
3. 若$c = (\mathord{-}, a)$，且$r = (p, e)$满足$\delta(p, e) = (b, \mathrm{L}, p')$，则$f = (p', a)$。
4. 在所有其他情况下 $f = c$。

::: theorem thm:pnp-bounded-tableau (有界表) {lean="none: the proof builds the tableau formula of a run, and it is long"}
设$u$是一个词，$m \ge 0$和$T \ge 1$满足$|u| + m \le T + 1$。设$\varphi$是 CNF 公式，对$0 \le t, x \le T$和每个单元符号$\sigma$都有一个变量$z_{t, x, \sigma}$，并包含下列子句。

(a) 对每个$t$和$x$：子句$\bigvee_{\sigma} z_{t, x, \sigma}$，以及$\sigma \ne \tau$时的子句$\neg z_{t, x, \sigma} \vee \neg z_{t, x, \tau}$。

（b）对每个$x$：单位子句$z_{0, x, \sigma}$在$\sigma$成立时满足$u_x$，若$x < |u|$则满足$\sqcup$，若$x \ge |u| + m$则满足$z_{0, x, \sigma_0} \vee z_{0, x, \sigma_1}$，且$\sigma_i$在$i$成立时满足。这些符号在单元格$0$处携带$q_0$，其余位置无头。

(c) 对每个$t < T$、每个$x$和每个至多一个磁头的三元组$(l, c, r)$：$\neg z_{t, x - 1, l} \vee \neg z_{t, x, c} \vee \neg z_{t, x + 1, r} \vee z_{t + 1, x, f(l, c, r)}$，但$x = 0$处不含$l$，$x = T$处不含$r$。

(d) 对所有$x$和所有停机$\sigma$的子句$\bigvee z_{T, x, \sigma}$。

则$\varphi$可满足，当且仅当对某个$y \in \{ 0, 1 \}^m$，$M$在$u y$上于$T$步内停机。
:::

::: proof
对词$y$，令$h$为$M$在$u y$上的步数，若不终止则$h = \infty$。令$R_t$为$\min(t, h)$步后的单元符号行，作用于单元$0, \dots, T$。不变量是：$R_t$恰有一个磁头，位于单元$\le \min(t, h)$；每步磁头移动至多一个单元。我们断言$f$把$R_t$的窗口映到$R_{t + 1}$，其中$t < T$。若$t \ge h$，情况 1 和 4 复制每个单元。若$t < h$，磁头位于单元$\le t \le T - 1$；情况 1 写出它离开的单元，或在单元$0$保持磁头，情况 2 和 3 移动它，情况 4 复制其余部分。单元$T + 1$从不含磁头，所以$x = T$处缺少的$r$无损失。

若$h \le T$，令$z_{t, x, \sigma}$为真当且仅当$R_t$的单元$x$为$\sigma$。则 (a) 和 (b) 成立，(c) 由上述断言成立，(d) 因为$R_T$是停机格局。反之，设一个赋值满足$\varphi$。由 (a)，每行的每个单元恰有一个符号；由 (b)，第$0$行是$R_0$，对应它在单元$|u|, \dots, |u| + m - 1$中持有的词$y$。对$t$归纳，第$t$行是$R_t$：由不变量，其窗口至多有一个磁头，所以 (c) 迫使第$t + 1$行是$R_{t + 1}$，依据上述断言。由 (d)，$R_T$有一个停机符号。若$h > T$，则$R_T$是$T$步后的格局，且磁头位于带有$\delta$一行的符号上。所以$h \le T$。
:::

::: proposition prop:pnp-tableau-size (表的大小) {lean="none: the statement uses the tableau formula, which this library has not stated yet"}
@thm:pnp-bounded-tableau的公式$\varphi$有$(T + 1)^2 s$个变量和
$$ N = (T + 1)^2 \Bigl( 1 + \frac{s(s - 1)}{2} \Bigr) + (T + 1) + T \bigl( 2 g^2 (1 + 2q) + (T - 1) g^3 (1 + 3q) \bigr) + 1 $$ {#eq:pnp-tableau-count}
个子句，以及$N \le (T + 1)^2 \bigl( s^2 + g^3 (1 + 3q) \bigr)$。
:::

::: proof
四个项分别计数 (a)、(b)、(c) 和 (d)。在 (c) 中，单元$0$和$T$有数对，$g^2$不含磁头，$2 q g^2$含磁头，其余$T - 1$个单元有单个，$g^3 + 3 q g^3$。对于界，$1 + s(s - 1)/2 \le s^2 / 2$和$T(T - 1) \le (T + 1)^2$。由于$T \le (T + 1)^2 / 4$和$T + 2 \le 3(T + 1)^2 / 4 \le (T + 1)^2 g^2 q^2 / 2$，其余项至多为$(T + 1)^2 s^2 / 2$。
:::

这证明了库克与莱文定理：CNF-SAT 是 NP-完全的（@thm:ckl-cook-levin）。CNF-SAT 属于 NP，以满足赋值作为证书。设$A \in \mathrm{NP}$，其中$M$和$p$如@prop:pnp-np-sigma-one的证明中，使得$M$在$x \# y$上至多$p(|x|)$步内停机或根本不终止。由@thm:turm-one-way的第 2 部分，$M$可以是单向的。对$|x| = n$，令$u = x \#$、$m = p(n)$和$T = n + 1 + p(n)$。则$x \in A$当且仅当$\varphi$可满足。它最多有$O(T^2)$个子句，每个子句至多$s$个文字，但 (d) 至多$(T + 1) s$个，因此$x \mapsto \varphi$是多项式时间的归约。

D12 的合法窗口（@def:ckl-window）是子句 (c)。

::: algorithm alg:pnp-tableau (写出有界表。)
输入：一台单向机$M$，一个词$u$，一个数$m$表示空单元数，以及$T \ge 1$满足$|u| + m \le T + 1$。

1. 给变量$z_{t, x, \sigma}$编号，并写出子句 (a)、(b) 和 (d)。
2. 对每个$t < T$、每个$x$和每个至多一个磁头的窗口$(l, c, r)$，计算$f(l, c, r)$并写出子句 (c)。
:::

`Build`写出公式，`Solve`运行 DPLL（@alg:bool-dpll）。我们的例子是单向机 Parity：它向右移动，每经过一个$1$就在状态$E$和$O$之间切换。在空白处，$E$永远移动，而$O$向左进入停机状态$H$。所以它在$w$上停机，当且仅当$w$中$1$的个数为奇数，并在$|w| + 1$步后停机。这里$g = 3$、$q = 3$和$s = 12$（@fig:pnp-tableau、@fig:pnp-clauses）。

::: figure fig:pnp-tableau {fig=f5-pnp-tableau width=1.0}
Parity 在$1011$上的各行$R_0, \dots, R_5$，作用于单元$0, \dots, 5$，磁头处标出状态。该运行在$5$步后于$H$停机，所以子句 (d) 成立。
:::

::: figure fig:pnp-clauses {fig=f5-pnp-clauses width=1.0}
@fig:pnp-tableau的单元$x = 1$。在$t = 1$处的窗口含$l = (\mathord{-}, 1)$、$c = (O, 0)$和$r = (\mathord{-}, 1)$，局部规则在第$2$行给出$(\mathord{-}, 0)$。每个单元有$67$个子句 (a)，每个内部单元在一步中有$270$个子句 (c)，而单元$0$和$T$有$63$个。
:::

当$u$为空、$m = 4$和$T = 5$时，公式有$432$个变量和$8449$个子句，DPLL 在$9$次调用中找到$y = 1110$。同一情形下 D12 的表有$540$个变量和$11\,653$个子句，且`TestD12`检查这两个公式与运行在所有$16$个长度为$4$的词上一致。

::: check chk:pnp-cook-levin
1. 为什么把有两个磁头的窗口排除在 (c) 之外？
2. 当$T = 2$时，Parity 的公式有多少个变量？
3. 为何上述@thm:ckl-cook-levin的证明需要一台在$p(|x|)$步内停止或完全不停止的机器？
:::
