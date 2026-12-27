---
title: Janson不等式
---

上界用指数中的$\Delta/2$项来抵消依赖对。当$\Delta$相对于$\mu$较小时，估计式的两边很接近。

## 不等式

下面的定理是**Janson不等式**。证明出自R. Boppana与J. Spencer [@boppanaspencer1989]。证明对先前的事件依次条件化，并逐个使用哈里斯不等式。

::: theorem thm:jsn-janson (Janson不等式) {lean="none: Janson's inequality is not in Mathlib; the proof uses Harris and conditional probabilities"}
在@def:jsn-setting的设定下，
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu + \Delta/2} . $$ {#eq:jsn-janson}
:::

::: proof
当$m = 0$时，两边都是$1$。设$m \ge 1$，对$1 \le i \le m + 1$设$C_i = \bigcap_{j < i} A_j^c$，于是$C_1$是整个样本空间，$C_{m+1}$是定理中的事件。若某个$\mathbb{P}(C_i) = 0$，则$\mathbb{P}(C_{m+1}) = 0$，因为$C_{m+1} \subseteq C_i$。所以设所有$\mathbb{P}(C_i) > 0$都成立。下面我们证明，对每个$i \le m$，
$$ \mathbb{P}(A_i \mid C_i) \ge \mathbb{P}(A_i) - \sum_{j < i, \, j \sim i} \mathbb{P}(A_i \cap A_j) . $$ {#eq:jsn-step}
若$\mathbb{P}(A_i) = 0$，则右边至多为$0$，@eq:jsn-step成立。设$\mathbb{P}(A_i) > 0$。把$C_i = D \cap I$拆成$D = \bigcap_{j < i, \, j \sim i} A_j^c$与$I = \bigcap_{j < i, \, j \not\sim i} A_j^c$之交。则$\mathbb{P}(I) \ge \mathbb{P}(C_i) > 0$，且
$$ \mathbb{P}(A_i \mid C_i) = \frac{\mathbb{P}(A_i \cap D \cap I)}{\mathbb{P}(D \cap I)} \ge \frac{\mathbb{P}(A_i \cap D \cap I)}{\mathbb{P}(I)} . $$
事件$I$只依赖于$B_i$之外的点，$A_i$只依赖于$B_i$中的点，所以$\mathbb{P}(A_i \cap I) = \mathbb{P}(A_i) \, \mathbb{P}(I)$。因此右边等于$\mathbb{P}(A_i) \, \mathbb{P}(D \cap I \mid A_i) / \mathbb{P}(I \mid A_i)$。

给定$A_i$，集合$R$以概率$1$包含$B_i$中的点，以概率$p_x$包含每个其他点$x$，且相互独立。因此$R$的条件分布是乘积测度：对$x \in B_i$取$p'_x = 1$，其他情形取$p'_x = p_x$。在此测度下，$D$和$I$是递减事件的交集，所以都是下集。由@thm:corr-harris得$\mathbb{P}(D \cap I \mid A_i) \ge \mathbb{P}(D \mid A_i) \, \mathbb{P}(I \mid A_i)$。因此
$$ \mathbb{P}(A_i \mid C_i) \ge \mathbb{P}(A_i) \, \mathbb{P}(D \mid A_i) \ge \mathbb{P}(A_i) \Big( 1 - \sum_{j < i, \, j \sim i} \mathbb{P}(A_j \mid A_i) \Big) , $$
这是对$D^c$用并集界的结果。这正是@eq:jsn-step。

现在$\mathbb{P}(C_{i+1}) = \mathbb{P}(C_i) \big( 1 - \mathbb{P}(A_i \mid C_i) \big)$。由@eq:jsn-step和$1 + x \le e^x$，
$$ \mathbb{P}(C_{m+1}) = \prod_{i=1}^{m} \big( 1 - \mathbb{P}(A_i \mid C_i) \big) \le \exp\Big( -\sum_{i=1}^{m} \mathbb{P}(A_i) + \sum_{i=1}^{m} \sum_{j < i, \, j \sim i} \mathbb{P}(A_i \cap A_j) \Big) . $$
每个满足$i \sim j$的无序对$\{i, j\}$在双重和中出现一次，在$\Delta$中出现两次。所以指数是$-\mu + \Delta/2$。
:::

对先前的独立事件条件化不付出任何代价，而先前的依赖事件至多使它$A_i$的条件概率降低其并集界那么多。项$\Delta/2$是必需的。当$B_1 = B_2 = \{1\}$且$p_1 = 1/2$时，两个事件相等，并有$\mu = 1$和$\Delta = 1$。两个事件都不发生的概率为$1/2$，大于$e^{-\mu} \approx 0.37$，小于$e^{-1/2} \approx 0.61$。

结合@eq:jsn-harris，该定理给出两边的界。若每个$\mathbb{P}(A_i) \le \varepsilon < 1$，则
$$ e^{-\mu / (1 - \varepsilon)} \le \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu + \Delta/2} . $$ {#eq:jsn-two-sides}
所以，对于满足$\varepsilon \to 0$和$\Delta = o(\mu)$的一列族，概率的对数为$-(1 + o(1)) \mu$。

::: proposition prop:jsn-triangle-free (G(n, p)中没有三角形) {lean="none: rests on thm:jsn-janson"}
设$n \ge 3$，设$X$为$G(n, p)$中三角形的个数，并设$\mu = \binom{n}{3} p^3$，$\Delta = 3 (n - 3) p^2 \mu$。

1. 若$0 \le p < 1$，则$e^{-\mu / (1 - p^3)} \le \mathbb{P}(X = 0) \le e^{-\mu + \Delta/2}$。所以若$p > 0$且$p \, n^{1/2} \to 0$，则$\ln \mathbb{P}(X = 0) = -(1 + o(1)) \mu$。
2. 若$3 (n - 3) p^2 \ge 1$，则$(1 - p)^{\binom{n}{2}} \le \mathbb{P}(X = 0) \le e^{-n^2 p / 36}$。
:::

::: proof
1. 这就是关于@ex:jsn-triangles的@eq:jsn-two-sides，其中$\varepsilon = p^3$。若$p \, n^{1/2} \to 0$，则$\Delta / \mu = 3 (n - 3) p^2 \to 0$且$p^3 \to 0$。
2. 没有边的图没有三角形，由此得到下界。条件说的是$\Delta \ge \mu$，并且$\mu > 0$。所以下面的@thm:jsn-extended给出$\mathbb{P}(X = 0) \le e^{-\mu^2/(2\Delta)}$，其中
$$ \frac{\mu^2}{2 \Delta} = \frac{\mu}{6 (n - 3) p^2} = \frac{n (n - 1)(n - 2) \, p}{36 (n - 3)} \ge \frac{n^2 p}{36} , $$
这是因为$(n - 1)(n - 2) \ge n (n - 3)$。
:::

当$p = c/n$时，第1部分的上下界趋于$e^{-c^3/6}$，即@prop:gnp-cycles-poisson的极限。当$3(n - 3)p^2 \ge 1$且$p \le 1/2$时，第2部分的上下界都是$e^{-\Theta(n^2 p)}$，因为此时$\ln(1 - p) \ge -2p$。所以$-\ln \mathbb{P}(X = 0)$的数量级在$p = n^{-1/2}$附近从$n^3 p^3$变为$n^2 p$。

## 界与估计

程序按@ex:jsn-triangles中的公式计算三角形的上下界。

::: algorithm alg:jsn-bounds (哈里斯与Janson对三角形的界)
1. 计算$\mu = \binom{n}{3} p^3$和$\Delta = 3(n - 3) p^2 \mu$，当$n < 3$时两者都取$0$
2. 把下界$(1 - p^3)^{\binom{n}{3}}$计算为$\exp\big(\binom{n}{3} \ln(1 - p^3)\big)$，所用的$\ln(1 + x)$函数在$x$很小时仍然精确
3. 把上界取为$1$和$e^{-\mu + \Delta/2}$中的较小者；若$\Delta \ge \mu > 0$成立，还要与$e^{-\mu^2/(2\Delta)}$比较
4. 返回这两个界
:::

```go file=examples/D4/janson/janson.go region=bounds
mu, delta := TriangleMuDelta(n, p)
harris = 1.0
if n >= 3 {
    // math.Log1p keeps the bound accurate when p^3 is tiny; at p = 1 it gives -Inf and harris = 0.
    harris = math.Exp(binom(n, 3) * math.Log1p(-p*p*p))
}
janson = math.Min(1, math.Exp(-mu+delta/2))
if delta >= mu && mu > 0 {
    janson = math.Min(janson, math.Exp(-mu*mu/(2*delta)))
}
```

对于$G(6, 1/2)$，程序给出的$0.0692$和$0.574$在精确值$0.177$附近。这里$e^{-\mu + \Delta/2} \approx 1.37$不起作用，界$0.574$来自下面的扩展形式。对于$G(100, 0.03)$，两界为$0.0127$和$0.0225$。@fig:jsn-bounds把两个界和估计值都除以$e^{-\mu}$。软件包的测试对$p$的十个取值各用自己的种子抽取$20000$个样本，并检查每个估计值落在两界之内，最多相差三个标准误差。

::: figure fig:jsn-bounds {fig=d4-jsn-bounds width=1}
哈里斯界（灰色）和Janson界（蓝色）所给出的$G(100, p)$没有三角形的概率的界，以及@fig:jsn-opening的估计值（种子2026）及其两个标准误差的误差条；所有值都除以$e^{-\mu}$。哈里斯界与$1$的差始终不超过$0.001$。在$pn = 3$处，估计值为$1.50$，Janson界为$e^{-\mu}$的$1.77$倍。在$pn = 0.3$、$0.9$和$1.8$处的估计值超出Janson界最多$1.1$个标准误差。
:::

## 扩展形式

当$\Delta \ge \mu$时，界$e^{-\mu + \Delta/2}$至少为$e^{-\mu/2}$；当$\Delta \ge 2\mu$时，它至少为$1$。事件族越小，其$\Delta$也越小；恰当选取子族就能得到有用的界。

::: theorem thm:jsn-extended (扩展的Janson不等式) {lean="none: rests on thm:jsn-janson"}
在@def:jsn-setting的设定下，假设$\Delta \ge \mu > 0$。则
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le e^{-\mu^2 / (2 \Delta)} . $$ {#eq:jsn-extended}
:::

::: proof
对一个集合$S \subseteq [m]$，设$\mu_S = \sum_{i \in S} \mathbb{P}(A_i)$，令$\Delta_S$为$\mathbb{P}(A_i \cap A_j)$对满足$i \sim j$的有序对$i, j \in S$求和。满足$i \in S$的事件$A_i$仍处于@def:jsn-setting的设定之中。由@thm:jsn-janson，
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le \mathbb{P}\Big( \bigcap_{i \in S} A_i^c \Big) \le e^{-\mu_S + \Delta_S / 2} . $$
现在设$S$是随机的，每个$i$独立地以概率$q \in [0, 1]$属于$S$。单个指标属于$S$的概率为$q$，而一对$i \ne j$同属其中的概率为$q^2$，所以$\mathbb{E}[\mu_S - \Delta_S/2] = q \mu - q^2 \Delta / 2$。必有某个集合$S$使$\mu_S - \Delta_S/2$至少达到这个均值。取$q = \mu / \Delta$，它落在$(0, 1]$内。于是$q \mu - q^2 \Delta/2 = \mu^2/\Delta - \mu^2/(2\Delta) = \mu^2/(2\Delta)$。
:::

两种形式合起来给出，当$\mu > 0$时，
$$ \mathbb{P}\Big( \bigcap_{i=1}^{m} A_i^c \Big) \le \exp\Big( -\frac12 \min\Big( \mu, \frac{\mu^2}{\Delta} \Big) \Big) , $$ {#eq:jsn-combined}
其中当$\Delta = 0$时，$\mu^2/\Delta$理解为$+\infty$。事实上，当$\Delta < \mu$时，@eq:jsn-janson的指数至多为$-\mu/2$。

::: example ex:jsn-k4 ($G(100, p)$中没有$K_4$的副本)
设$B_S$为一个$4$-集$S$的六对顶点。当两个$4$-集共享$2$或$3$个顶点时，它们是相关的，此时它们的并集包含$11$或$9$条边。所以
$$ \mu = \binom{n}{4} p^6 , \qquad \Delta = \binom{n}{4} \Big( 6 \binom{n - 4}{2} p^{11} + 4 (n - 4) p^9 \Big) . $$
对于$n = 100$和$p = 0.1$，我们得到$\mu = 3.92$和$\Delta = 2.58$，Janson 的界是$e^{-2.63}$。在$p = 0.1114$处，两个和相等。当$p$更大时，界$e^{-\mu + \Delta/2}$开始出现，并在$p = 0.132$处超过$1$。在$p = 0.3$处，我们有$\mu = 2859$，扩展形式给出$e^{-18.6}$。@fig:jsn-extended展示了三个界随$p$变化的情形。
:::

::: figure fig:jsn-extended {fig=d4-jsn-extended width=1}
$G(100, p)$不含$K_4$的概率的三个下界的自然对数。Janson 的界（蓝色）在$p = 0.117$附近达到最小值，约为$-3.95$，并在$p = 0.132$处经过$0$。扩展形式（橙色）从满足$\Delta = \mu$时的虚线$p = 0.1114$处开始，在$p = 0.3$处降至$-18.6$。Harris 的下界（灰色）在$p = 0.14$之前就低于$-20$。
:::

当$p$很大时，项$6 \binom{n-4}{2} p^{11}$主导$\Delta$，而$\mu^2 / \Delta$约为$n^2 p / 72$。Harris 的下界约为$e^{-\mu}$，其中$\mu$的量级为$n^4 p^6$。因此，在$K_4$的情况下，当$p$很大时，两边相差很远。对于三角形，@prop:jsn-triangle-free的第 2 部分表明，扩展形式给出了正确的量级。

::: check chk:jsn-janson
1. @thm:jsn-janson的证明在哪里用到了$A_i$与$I$相互独立这一条件？
2. 对$\Omega = \{1, 2, 3\}$，验证@eq:jsn-janson，其中每个$p_x = 1/2$均取$B_1 = \{1, 2\}$和$B_2 = \{2, 3\}$。
3. 对于哪些$q$，@thm:jsn-extended的证明会给出$e^{-\mu + \Delta/2}$？
:::
