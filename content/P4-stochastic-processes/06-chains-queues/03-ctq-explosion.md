---
title: 爆炸
---

$x$中持有时间的均值为$1 / q(x)$。我们将$\zeta$与跳跃链中这些均值之和进行比较，并设定$1/0 = \infty$。

::: theorem thm:ctq-explosion (爆炸与跳跃链) {lean="none: the criterion that the sum of the inverse jump rates is infinite needs the Laplace transform of the holding times, which is not in Lean yet"}
设$R = \sum_{n=0}^{\infty} 1 / q(Y_n)$。对任意初始分布，事件$\{\zeta < \infty\}$和$\{R < \infty\}$只相差一个零测集。因此，该链以正概率爆炸，当且仅当$R < \infty$以正概率成立。
:::

::: proof
固定跳跃链的一条路径$(y_n)$。时钟$E_n = q(Y_{n-1}) S_n$与跳跃链独立。所以在给定路径的条件下，$\zeta$是相互独立的随机变量$S_n$之和，各变量分别服从分布$\operatorname{Exp}(q(y_{n-1}))$。由Fubini定理，只需对每条固定路径证明：若$R < \infty$，则$\zeta < \infty$几乎必然成立；若$R = \infty$，则$\zeta = \infty$几乎必然成立。

设$R < \infty$。由单调收敛定理，$\zeta$的期望为$\sum_n 1/q(y_{n-1}) = R$，因此$\zeta < \infty$几乎必然成立。

设 $R = \infty$。若某些 $q(y_n) = 0$，则 $\zeta = \infty$。否则，一个服从分布 $\operatorname{Exp}(q)$ 的变量具有 $\mathbb{E}[e^{-S}] = q/(q+1) = (1 + 1/q)^{-1}$。由独立性及控制收敛定理，
$$ \mathbb{E}[e^{-\zeta}] = \prod_{n=0}^{\infty} \Big( 1 + \frac{1}{q(y_n)} \Big)^{-1} \le \Big( 1 + \sum_{n=0}^{\infty} \frac{1}{q(y_n)} \Big)^{-1} = 0 , $$
由于因子$1 + a_n$与$a_n \ge 0$的乘积至少为$1 + \sum_n a_n$，所以$e^{-\zeta} = 0$几乎必然成立。
:::

::: proposition prop:ctq-nonexplosion (防止爆炸的条件) {lean="none: the proof rests on the explosion criterion through the jump chain, which is not in Lean yet"}
从$x$出发的链在以下每种情形下都几乎必然不爆炸：

1. 速率有界，$\sup_y q(y) < \infty$，尤其当$S$为有限值时；
2. 状态$x$对跳跃链是常返的。
:::

::: proof
在第一种情形下，$R$的每一项至少为$1 / \sup_y q(y) > 0$，所以$R = \infty$。在第二种情形下，跳跃链几乎必然无限次访问$x$，因此$R$中有无穷多个项等于$1/q(x)$。再次得到$R = \infty$。现在使用@thm:ctq-explosion。
:::

服务台来电人数的速率至多为$\lambda + 3 \mu$，因此不会爆炸。

::: example ex:ctq-births (出生率为 n 和 n 的平方的情形)
对于从$1$出发的Yule过程，有$R = \sum_n 1/n = \infty$，因此它不爆炸。当出生率为$n^2$时，有$R = \sum_n 1/n^2 = \pi^2 / 6$。这条链几乎必然爆炸（@fig:ctq-explosion），且$\mathbb{E}_1[\zeta] = \pi^2/6 \approx 1.645$。用numpy种子$1$模拟$4000$条路径运行到状态$1000$，最后一次跳跃时间的平均值为$1.623$，有$0.737$比例的路径在时刻$2$之前结束。
:::

::: figure fig:ctq-explosion {fig=p4-ctq-explosion width=1.0}
八条纯生链的模拟路径，出生率为$n^2$，从$1$出发，numpy种子为$5$，纵轴为对数尺度。每条路径都在各自的爆炸时间到达无穷，爆炸时间用虚线标出。八条中有六条在时刻$2$之前爆炸，该时刻用灰线标出。
:::

在从$1$出发的Yule过程中，$N_t$服从几何分布，均值为$e^t$（@exr:ctq-yule-geometric）。它的路径像$e^t$那样增长，但带有一个随机因子。

::: proposition prop:ctq-yule (Yule 过程的增长) {lean="none: the law of the Yule process needs the forward equations, which are not in Lean yet"}
设$N$为从$1$出发、速率为$1$的Yule过程。那么当$t \to \infty$时，有$e^{-t} N_t \to W$几乎必然成立，其中$W \sim \operatorname{Exp}(1)$。
:::

证明见@exr:ctq-yule-limit。最初的几次出生决定了随机因子$W$。此后，众多个体使随机性平均掉（@fig:ctq-yule）。

::: figure fig:ctq-yule {fig=p4-ctq-yule width=1.0 panels=2}
模拟的六条Yule路径，从$1$出发，numpy种子为$2$。（a）$N_t$在对数尺度上的图像，均值$e^t$用虚线表示。（b）相同路径的比值$e^{-t} N_t$，它最终稳定在一个随机极限上。
:::

当跳跃链难以追踪时，可以用检验函数判断是否爆炸。假设$V \ge 0$只在一个有限状态集上取到每个上界以下的那些值，并且
$$ \sum_{y} q(x, y) V(y) \le c \, V(x) \quad \text{for all } x \in S , $$ {#eq:ctq-drift-condition}
其中$c > 0$为常数。那么链不爆炸（@exr:ctq-explosion-drift）。这是第3章中漂移条件的连续版本。

::: check chk:ctq-explosion
1. 当$b_n = n^{3/2}$时，纯生链会爆炸吗？当$b_n = 5n + 7$时呢？
2. 给出一个爆炸链，使得某些路径以正概率不爆炸。
3. 一个不可约链的跳跃链是常返的，且速率无界。它会爆炸吗？
:::
