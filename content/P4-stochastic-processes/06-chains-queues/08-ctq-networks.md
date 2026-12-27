---
title: 时间反演与排队网络
---

时间反演揭示了队列中顾客离去的规律：在倒放的影片中，一次离去相当于一次到达。

## 反向链 {#sec:ctq-reversal}

::: definition def:ctq-reversal (时间反演)
设$Q$不可约且正常返，其平稳分布为$\pi$。反向Q矩阵的元素为
$$ \hat q(x, y) = \frac{\pi(y) \, q(y, x)}{\pi(x)} \quad (x, y \in S) . $$
设$X_0 \sim \pi$且$T > 0$。链在$[0, T]$上的**时间反演**是过程$\hat X_t = \lim_{s \uparrow T - t} X_s$，其中$0 \le t < T$，且$\hat X_T = X_0$。
:::

::: lean def:ctq-reversal
:::

取左极限使$\hat X$的路径右连续。在固定时刻$t$，左极限不改变任何东西，因为在固定时刻发生跳跃的概率为$0$。

::: proposition prop:ctq-reversal (反向链) {lean="none: this library has only the rates, not the law of the reversed process"}
矩阵$\hat Q$是不可约的Q矩阵，满足$\hat q(x) = q(x)$和$\pi \hat Q = 0$，且不会爆炸。过程$\hat X$是以$\hat Q$为Q矩阵、以$\pi$为$[0, T]$上的初始分布的最小链。特别地，若细致平衡$\pi(x) q(x, y) = \pi(y) q(y, x)$对所有$x \ne y$成立，则$\hat X$与$X$在$[0, T]$上具有相同的分布。
:::

::: proof
平衡方程@eq:ctq-balance给出$\sum_{y \ne x} \hat q(x, y) = \sum_{y \ne x} \pi(y) q(y, x) / \pi(x) = q(x)$，即$-\hat q(x, x)$。所以$\hat Q$是Q矩阵，满足$\hat q(x) = q(x)$。另外$\sum_x \pi(x) \hat q(x, y) = \pi(y) \sum_x q(y, x) = 0$。若一条路径对$Q$有正速率，则反方向的路径对$\hat Q$也有正速率，所以$\hat Q$不可约。

取状态$y_0, \ldots, y_n$和时刻$0 = t_0 < t_1 < \cdots < t_n < t_{n+1} = T$。如同@eq:ctq-path-weight，$X$中经过这些状态并在$t_1, \ldots, t_n$跳跃的路径，其密度为
$$ \pi(y_0) \prod_{k=1}^{n} q(y_{k-1}, y_k) \, \exp\Big( -\sum_{k=0}^{n} q(y_k) (t_{k+1} - t_k) \Big) . $$
$\hat X$的路径随后按逆序经过$y_n, \ldots, y_0$，跳跃时刻为$T - t_n < \cdots < T - t_1$。从分布$\pi$出发、以矩阵$\hat Q$为Q矩阵的链，赋予该反向路径的密度是把$\pi(y_n) \prod_k \hat q(y_k, y_{k-1})$换成$\pi(y_0) \prod_k q(y_{k-1}, y_k)$，指数部分相同，因为$\hat q(x) = q(x)$。由定义，$\pi(y_k) \hat q(y_k, y_{k-1}) = \pi(y_{k-1}) q(y_{k-1}, y_k)$。我们对$k = n, n - 1, \ldots, 1$使用这一点，两个密度相等。所以$\hat X$和以矩阵$\hat Q$为Q矩阵的链，对每个在$T$之前只有有限次跳跃的事件都给出相同概率。对$\hat X$，这些概率之和为$1$，因为$X$不爆炸。所以另一条链的概率之和也为$1$，且从分布$\pi$出发时，它在$T$之前不会爆炸。这里$\pi > 0$，且$T$任意，所以$\hat Q$不会爆炸。
:::

具有平稳分布的生灭链满足细致平衡（@eq:mkv-detailed-balance）。所以平稳的M/M/c队列向前和向后看是一样的。@fig:ctq-reversal以一个服务器为例说明了这一点。

::: figure fig:ctq-reversal {fig=p4-ctq-reversal width=1.0 panels=2}
(a) 平稳M/M/1队列的一条路径，其中$\lambda = 2$，$\mu = 3$，时间区间为$[0, 10]$，numpy随机种子为$5$，离去事件标在坐标轴上。(b) 同一条路径在时间反演后的样子。现在的标记是到达事件。
:::

## 伯克定理 {#sec:ctq-burke}

::: lemma lem:ctq-arrivals (队列中的到达过程) {lean="none: the proof needs the fact that Poisson arrivals see time averages in continuous time, which is not in Lean yet"}
设$X$是不爆炸的生灭链，其所有状态的出生率都是$\lambda_k = \lambda > 0$。那么它向上跳跃的时刻构成一个速率为$\lambda$的泊松过程，并且与$X_0$相互独立。
:::

::: proof
用两种时钟构建链。一种时钟记录出生。它的间隔独立，服从$\operatorname{Exp}(\lambda)$，且与$X_0$无关。当链进入状态$k \ge 1$时，会启动一个新的时钟记录死亡，其规律为$\operatorname{Exp}(\mu_k)$。两个时钟中先响的那个响起时，链发生跳跃。由无记忆性可知，在每次跳跃时刻，出生时钟剩余的时间服从$\operatorname{Exp}(\lambda)$，且与过去无关。因此，在状态$k$的停留时间服从规律$\operatorname{Exp}(\lambda)$和$\operatorname{Exp}(\mu_k)$的两个独立变量的最小值。它超过$s$，然后以概率$\int_s^\infty \lambda e^{-(\lambda + \mu_k) u} \, du = e^{-(\lambda + \mu_k) s} \frac{\lambda}{\lambda + \mu_k}$以一次出生结束。所以停留时间服从规律$\operatorname{Exp}(\lambda + \mu_k)$，且与跳跃方向无关。这些是极小链的规则。出生来自出生时钟，它是一个泊松过程（@thm:mkv-poisson-increments）。
:::

::: theorem thm:ctq-burke (伯克定理) {lean="none: the proof needs the Markov property of the minimal chain, which is not in Lean yet"}
设$X$为到达率是$\lambda$的平稳 M/M/c 队列，其中$\rho < 1$或$c = \infty$。设$D_t$为$(0, t]$内的离去次数。则$(D_t)$是速率为$\lambda$的泊松过程，且对每个$t$，截至$t$$(D_s)_{s \le t}$与$X_t$独立。
:::

::: proof
固定$T$。由@prop:ctq-reversal和细致平衡，$\hat X$在$[0, T]$上的分布与同一平稳队列相同。在时刻$s$发生$X$的一次离去，就是$\hat X$在时刻$T - s$的一次向上跳变。由@lem:ctq-arrivals，$\hat X$在$[0, T]$上的向上跳变构成速率为$\lambda$的泊松过程，且与$\hat X_0$独立。反向时间后，不相交区间内的点数仍相互独立且服从泊松分布，所以$D$是$[0, T]$上的泊松过程，在事件$\hat X_0 = X_T$之外成立。因此$(D_s)_{s \le T}$与$X_T$独立。由于$T$是任意的，定理得证。
:::

我们称这个为**伯克定理**。离去的速率与$\mu$无关。

::: pitfall pit:ctq-burke (看过去的离去，不看未来的离去)
$t$之后的离去与$X_t$不独立：从空队列开始，下一次离去会更晚。在 M/M/1 队列的仿真中，$\lambda = 2$、$\mu = 3$，种子为$1$，我们统计了约$80\,000$个长度为$5$的区间内的离去次数。该次数与区间末状态的相关性为$0.0002$，与区间初状态的相关性为$0.516$。
:::

现在让一个平稳队列的离去进入第二个队列，第二个队列有自己独立的服务。由伯克定理，第二个队列的到达是速率为$\lambda$的泊松过程。由@exr:ctq-series，两个队列在同一时刻的人数相互独立，尽管第二个队列的每位顾客都来自第一个队列。

## 杰克逊网络 {#sec:ctq-jackson}

在一个网络（@fig:ctq-jackson）中，顾客也可以回到之前的站点。伯克定理不涵盖这种情况，但乘积形式仍然成立。

::: definition def:ctq-jackson (杰克逊网络)
**杰克逊网络**有站点$1, \ldots, N$。站点$i$有$c_i$个服务台，服务速率为$\mu_i$，并从外部以速率为$\alpha_i \ge 0$的泊松过程接收顾客。一个在$i$完成服务的顾客以概率$r_{ij}$去往站点$j \ne i$，以概率$r_{i0} = 1 - \sum_j r_{ij}$离开网络。所有到达、服务和路径都相互独立。如果顾客能从每个站点离开（可能经过多次移动），则该网络是开放的。
:::

::: lean def:ctq-jackson
:::

状态为$x = (x_1, \ldots, x_N)$，表示各站点的顾客数量。我们设$r_{ii} = 0$，并记$\mu_i(k) = \mu_i \min(k, c_i)$和$e_i$为第$i$个单位向量。速率是
$$ q(x, x + e_i) = \alpha_i, \quad q(x, x - e_i + e_j) = \mu_i(x_i) r_{ij}, \quad q(x, x - e_i) = \mu_i(x_i) r_{i0} . $$ {#eq:ctq-jackson-rates}
如果网络处于平衡，顾客流经站点$i$的速率为$\lambda_i$，其中
$$ \lambda_j = \alpha_j + \sum_{i=1}^{N} \lambda_i r_{ij} \quad (j = 1, \ldots, N) . $$ {#eq:ctq-traffic}
这些是流量方程。在开放网络中，它们恰好有一个解。事实上，令$R = (r_{ij})$。从每个站点出发，经过$N$次移动后，顾客以正概率离开。因此，$R^N$的每行之和小于$1$，且$R^n \to 0$以几何速率趋于零。于是$I - R$可逆，且$\lambda = \alpha (I - R)^{-1} = \alpha \sum_n R^n \ge 0$。

::: proposition prop:ctq-jackson (乘积形式) {lean="none: the product form needs the traffic equations and a long check of the balance equations, which are not in Lean yet"}
设一个杰克逊网络是开放的，且@eq:ctq-traffic的解对每个$i$满足$0 < \lambda_i < c_i \mu_i$。则具有速率@eq:ctq-jackson-rates的链是不可约、非爆炸且正常返的。其平稳分布为
$$ \pi(x) = \prod_{i=1}^{N} \pi_i(x_i) , $$
其中$\pi_i$是到达率为$\lambda_i$、服务率为$\mu_i$的M/M/$c_i$队列的平稳分布。
:::

::: proof
速率最多为$\sum_i (\alpha_i + c_i \mu_i)$，因此不会爆炸。从每个状态出发，网络都能变为空，因为顾客可以一个接一个地离开。从空状态可以到达每个$x$：由于$\lambda_i > 0$，来自外部的顾客可以到达站点$i$，且顾客可以一个接一个地进来。所以该链是不可约的。由@thm:ctq-invariant，只需再证明$\pi Q = 0$。

我们猜测反向链。设$\hat q$为网络的速率@eq:ctq-jackson-rates，该网络有相同的站点以及$\hat \alpha_i = \lambda_i r_{i0}$、$\hat r_{ij} = \lambda_j r_{ji} / \lambda_i$和$\hat r_{i0} = \alpha_i / \lambda_i$。由@eq:ctq-traffic，$\hat r_{i0} + \sum_j \hat r_{ij} = 1$。我们验证对所有$x \ne y$，
$$ \pi(x) q(x, y) = \pi(y) \hat q(y, x) . $$ {#eq:ctq-kelly}
由@eq:ctq-mmc-law，对$k \ge 1$有$\pi_i(k) \mu_i(k) = \lambda_i \pi_i(k - 1)$。所以对状态$w$，我们有$\pi(w + e_i) \, \mu_i(w_i + 1) = \lambda_i \pi(w)$。跳跃共有三种。

- 从$w$到$w + e_i$：左边是$\pi(w) \alpha_i$，右边是$\pi(w + e_i) \mu_i(w_i + 1) \hat r_{i0} = \lambda_i \pi(w) \alpha_i / \lambda_i$。
- 从$w + e_i$到$w$：左边是$\lambda_i \pi(w) r_{i0}$，右边是$\pi(w) \hat \alpha_i$。
- 从$w + e_i$到$w + e_j$：左边是$\lambda_i \pi(w) r_{ij}$，右边是$\lambda_j \pi(w) \hat r_{ji} = \pi(w) \lambda_i r_{ij}$。

从$x$流出的总速率也相同。对$q$是$\sum_i \alpha_i + \sum_i \mu_i(x_i)$，对$\hat q$是$\sum_i \lambda_i r_{i0} + \sum_i \mu_i(x_i)$，而@eq:ctq-traffic对$j$求和得$\sum_i \lambda_i r_{i0} = \sum_i \alpha_i$。@eq:ctq-kelly对$x \ne y$求和得$\sum_{x \ne y} \pi(x) q(x, y) = \pi(y) \hat q(y) = \pi(y) q(y)$，即$\pi Q = 0$。
:::

::: algorithm alg:ctq-jackson (交通方程与产品形式) {lean="none: the proof that the solver is correct needs the traffic equations and matrix inverses, which are not in Lean yet"}
```go file=examples/P4/queues/queues.go region=jackson
// Traffic solves the traffic equations l[j] = alpha[j] + sum over i of l[i] r[i][j] of an open network by iteration.
func Traffic(alpha []float64, r [][]float64) []float64 {
    l := append([]float64(nil), alpha...)
    for change := 1.0; change > 1e-14; {
        change = 0
        for j := range l {
            v := alpha[j]
            for i := range l {
                v += l[i] * r[i][j]
            }
            change = max(change, math.Abs(v-l[j])/(1+v))
            l[j] = v
        }
    }
    return l
}

// ProductForm is the stationary probability of the state x of the network with the rates l, mu and c servers.
func ProductForm(l, mu []float64, c, x []int) float64 {
    p := 1.0
    for i := range x {
        p *= MMC(c[i], l[i]/mu[i], x[i])
    }
    return p
}
```
:::

函数`Traffic`从$\alpha$开始，并重复@eq:ctq-traffic，而`MMC`给出规律@eq:ctq-mmc-law。对于串联的两个站点，外部的顾客以速率$3$进入第一个站点，它对两者都返回$3$。

::: figure fig:ctq-jackson {fig=p4-ctq-jackson width=1.0}
三个站点的网络，速率为每小时。箭头表示站点之间、从外部以及离开网络的流。
:::

::: example ex:ctq-jackson (多出两个站点的服务台)
在@fig:ctq-jackson中，外部到达率每小时为$\alpha = (36, 0, 3)$，以及$r_{12} = \frac14$、$r_{23} = \frac12$和$r_{31} = \frac12$。流量方程的解为$\lambda = (40, 10, 8)$。站点$1$是服务台，有三位客服，每人每小时处理$20$。其他站点各有一位客服，速率分别为每小时$15$和$16$。因此负载分别为$2$、$\frac23$和$\frac12$，都低于客服人数。网络中无人的概率为$\frac19 \cdot \frac13 \cdot \frac12 = \frac{1}{54}$。站点$1$的平均人数为忙碌的客服人数加上等待的来电人数，即$a + C(3, a) \frac{\rho}{1 - \rho} = 2 + \frac89 = \frac{26}{9}$。另外两个站点的平均人数分别为$2$和$1$。

Go 代码以`Run`运行网络$10\,000$小时，种子为$1$。平均人数分别为$2.89$、$2.07$和$1.01$。站点$1$的全部客服都忙碌，且站点$2$不空，这种时间占$0.301$。乘积形式给出$\frac49 \cdot \frac23 \approx 0.2963$。
:::

这种独立性只对同一时刻的人数成立，如@exr:ctq-series。

::: check chk:ctq-networks
1. 一个三个状态的链，其速率只有 $q(1, 2) = q(2, 3) = q(3, 1) = 1$。求 $\pi$ 和 $\hat Q$。
2. 一个平稳的 M/M/2 队列有 $\lambda = 3$ 和 $\mu = 2$。在长度为 $1$ 的时间内，没有人离开的概率是多少？
3. 在 @ex:ctq-jackson 中，站点 $2$ 的服务速率改为每小时 $10$。有什么变化？
:::
