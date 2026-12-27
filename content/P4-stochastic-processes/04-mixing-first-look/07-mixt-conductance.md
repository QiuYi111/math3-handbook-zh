---
title: 导纳与切赫不等式
---

设想两个宽敞的房间通过一道窄门相连。一位随机行走的访客在第一个房间停留时间较长，并非因为房间宽敞，而是因为门很窄。本节测量这道门的宽度。

::: definition def:mixt-conductance (链的电导)
设$P$不可约且具有平稳分布$\pi$。对$A, B \subseteq S$设
$$ Q(A, B) = \sum_{x \in A} \sum_{y \in B} \pi(x) P(x, y) $$
从$A$到$B$的流量为，对于$A \ne \emptyset$设$\Phi(A) = \frac{Q(A, A^c)}{\pi(A)}$。链路的**电导**是
$$ \Phi_* = \min \Big\{ \Phi(A) : A \subseteq S , \ 0 < \pi(A) \le \tfrac12 \Big\} . $$
:::

::: lean def:mixt-conductance
:::

因此$Q(A, B)$是平稳链在时刻$0$处于$A$、在时刻$1$处于$B$的概率。数$\Phi(A)$是从平稳链在$A$中的状态出发，一步离开$A$的概率。不可约性给出$\Phi_* > 0$。又$Q(A, A^c) = Q(A^c, A)$，而且不需要可逆性：两者都等于$\pi(A) - Q(A, A)$，因为$Q(S, A) = \pi(A) = Q(A, S)$。满足$\Phi(A)$很小的集合是瓶颈，而$\Phi_*$也称为该链的瓶颈比。

定义仅使用不同状态之间的流动，因此$P$的懒惰版本的电导是$P$的一半。

::: proposition prop:mixt-bottleneck (瓶颈界限)
设$P$不可约，不要求可逆。对每个满足$0 < \pi(A) \le \frac12$的$A$，以及每个$t \ge 0$，都有$d(t) \ge \frac12 - t \, \Phi(A)$。因此
$$ t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi(A)} , \qquad \text{and in particular} \qquad t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi_*} . $$
:::

::: proof
从分布$\mu(x) = \pi(x) \mathbf{1}_A(x)/\pi(A)$开始这条链。由于$\mu \le \pi/\pi(A)$，对每个$r$也有$\mu P^r \le \pi P^r/\pi(A) = \pi/\pi(A)$。若链在时刻$t$处于$A$之外，则它在某一步$r + 1 \le t$中离开了$A$。因此
$$ \mu P^t(A^c) \le \sum_{r = 0}^{t - 1} \sum_{x \in A} \mu P^r(x) P(x, A^c) \le t \, \frac{Q(A, A^c)}{\pi(A)} = t \, \Phi(A) . $$
由$\pi(A^c) \ge \frac12$得到$d_{TV}(\mu P^t, \pi) \ge \pi(A^c) - \mu P^t(A^c) \ge \frac12 - t \Phi(A)$。分布$\mu P^t$是分布$P^t(x, \cdot)$的均值，所以它到$\pi$的距离至多为$d(t)$。若$d(t) \le \frac14$，则$t \Phi(A) \ge \frac14$。
:::

::: lean prop:mixt-bottleneck
:::

该命题只需要一个良好的集合，而不是最好的集合。证明一条链缓慢的通常方法就是如此。

::: example ex:mixt-dumbbell (两个团和一条边)
将两个各有8个顶点的完全图用一条边连接起来，并取懒散行走（@fig:mixt-dumbbell）。该图有57条边，所以顶点度数之和为114，从而$\pi(x) = \deg(x)/114$。对于$x$与$y$之间的每条边，从$x$到$y$的流量为$\frac{1}{2 \cdot 114}$。设$A$为其中一个完全图，则$\pi(A) = \frac12$，有一条边离开$A$，并且
$$ \Phi(A) = \frac{1/228}{1/2} = \frac{1}{114} . $$
@exr:mixt-cliques显示没有任何集合更优，因此$\Phi_* = \frac{1}{114}$。该命题给出$t_{\mathrm{mix}}(\frac14) \ge 28.5$，真实值为50。具有16个顶点的完全图拥有相同的状态数，其懒惰随机游走具有$t_{\mathrm{mix}}(\frac14) = 2$。
:::

::: figure fig:mixt-dumbbell {fig=p4-mixt-dumbbell width=1.0}
两个各有8个顶点的完全图，由一条边相连。阴影集合$A$承载了一半的平稳质量，只有那条橙色边从它引出。每步它的流量为$\frac{1}{228}$，占总质量。
:::

::: algorithm alg:mixt-conductance (搜寻导电性)
该函数尝试所有状态集合，每个集合由一个数的二进制位表示。每增加一个状态，工作量就翻倍，因此适用于大约20个状态。

```go file=examples/P4/mixing/mixing.go region=conductance
// Conductance returns the smallest Q(A, not A) / pi(A) over the sets A with 0 < pi(A) <= 1/2, and a set where it is
// attained. Bit x of the set says whether x is in A. The work grows like 2^n, so n should be at most about 20.
func Conductance(P Matrix, pi []float64) (phi float64, set uint) {
    n := len(P)
    phi = math.Inf(1)
    for A := uint(1); A < 1<<n; A++ {
        mass, flow := 0.0, 0.0
        for x := range n {
            if A>>x&1 == 0 {
                continue
            }
            mass += pi[x]
            for y := range n {
                if A>>y&1 == 0 {
                    flow += pi[x] * P[x][y]
                }
            }
        }
        if mass <= 0.5+1e-12 && flow/mass < phi {
            phi, set = flow/mass, A
        }
    }
    return phi, set
}
```
:::

::: lean alg:mixt-conductance
:::

对较大的链，搜索无望，只能依靠下一个定理或猜测一个好的集合。对于$\{0, 1\}^3$上的懒散行走，程序求出$\Phi_* = \frac16$，其中立方体的一个面是最好的集合。

## 切赫不等式

小间隙和瓶颈是链缓慢的两个征兆。对可逆链，它们总是同时出现。这就是**链的切赫不等式**。二者的联系是一个把间隙写成最小值的公式。对$f : S \to \mathbb{R}$，令
$$ \mathcal{E}(f) = \langle (I - P) f, f \rangle_\pi = \frac12 \sum_{x, y} \pi(x) P(x, y) (f(x) - f(y))^2 . $$ {#eq:mixt-dirichlet}
要看第二种形式，展开平方。含$f(x)^2$的项和含$f(y)^2$的项分别相加都得到$\langle f, f \rangle_\pi$，后者由平稳性得到。在@eq:mixt-eigenbasis的基下，有$\mathcal{E}(f) = \sum_j (1 - \lambda_j) \langle f, f_j \rangle_\pi^2$。因此
$$ \mathcal{E}(f) \ge \gamma \, \langle f, f \rangle_\pi \quad \text{if } \pi(f) = 0 , \qquad \text{with equality for } f = f_2 . $$ {#eq:mixt-gap-minimum}

::: theorem thm:mixt-cheeger (链上的切赫不等式) {lean="none: Cheeger's inequality needs an eigenvector and a long argument over level sets, which are not in Lean yet"}
设$P$不可约且可逆。则
$$ \frac{\Phi_*^2}{2} \le \gamma \le 2 \Phi_* . $$
:::

::: proof
思路：把集合的指示函数代入@eq:mixt-gap-minimum，得到上界。为得下界，我们在每个水平处截断特征函数$f_2$，必有一个水平集的流量很小。

*上界。* 设 $0 < \pi(A) \le \frac12$ 和 $f = \mathbf{1}_A - \pi(A)$。则 $\pi(f) = 0$ 和 $\langle f, f \rangle_\pi = \pi(A) \pi(A^c)$。仅在 $A$ 中有一个状态的配对计入 @eq:mixt-dirichlet，因此 $\mathcal{E}(f) = Q(A, A^c)$。由 @eq:mixt-gap-minimum 得 $\gamma \le \frac{Q(A, A^c)}{\pi(A) \pi(A^c)} \le 2 \Phi(A)$。

*下界，第一步：一个小集合上的函数。* 设$f = f_2$，符号的选取使$\pi(f > 0) \le \frac12$成立。令$g = f^+$。由$\pi(f) = 0$和$f \ne 0$，知$g$不为零。由于$g \ge f$，且$P$的元素非负，得$Pg \ge Pf$。于是，在$f(x) > 0$处有$(I - P) g(x) \le (I - P) f(x) = \gamma g(x)$。乘以$\pi(x) g(x)$再求和。满足$g(x) = 0$的状态不贡献，因此
$$ \mathcal{E}(g) \le \gamma \, \langle g, g \rangle_\pi . $$ {#eq:mixt-cheeger-step}

*第二步：水平集。* 对$u > 0$，令$A_u = \{ x : g(x)^2 > u \}$。若$A_u$非空，则$\pi(A_u) \le \frac12$，从而$\Phi_* \pi(A_u) \le Q(A_u, A_u^c)$。对$u$积分。$\mathbf{1}_{\{g(x)^2 > u\}}$的积分是$g(x)^2$，而$\mathbf{1}_{\{g(x)^2 > u \ge g(y)^2\}}$的积分是$(g(x)^2 - g(y)^2)^+$。因此
$$ \Phi_* \langle g, g \rangle_\pi \le \sum_{x, y} \pi(x) P(x, y) \big( g(x)^2 - g(y)^2 \big)^+ = \frac12 \sum_{x, y} \pi(x) P(x, y) \, |g(x)^2 - g(y)^2| , $$ {#eq:mixt-levels-sum}
由细致平衡得出。

*第3步：柯西-施瓦茨不等式。* 写出$|g(x)^2 - g(y)^2| = |g(x) - g(y)| \, (g(x) + g(y))$。@eq:mixt-levels-sum的右边至多是$\mathcal{E}(g)$与下式乘积的平方根：
$$ \frac12 \sum_{x, y} \pi(x) P(x, y) (g(x) + g(y))^2 = \langle g, g \rangle_\pi + \langle Pg, g \rangle_\pi = 2 \langle g, g \rangle_\pi - \mathcal{E}(g) \le 2 \langle g, g \rangle_\pi . $$
所以 $\Phi_*^2 \langle g, g \rangle_\pi^2 \le 2 \, \mathcal{E}(g) \langle g, g \rangle_\pi \le 2 \gamma \, \langle g, g \rangle_\pi^2$，由 @eq:mixt-cheeger-step。
:::

该定理是关于$\gamma$的，不是关于$\gamma_*$的，且不需要懒散性。对混合时间需要用到$\gamma_*$。所以，对懒散可逆链（一般情况下不成立），把它与@thm:mixt-spectral-bounds结合得到
$$ t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil \frac{2}{\Phi_*^2} \log \frac{1}{\varepsilon \, \pi_{\min}} \Big\rceil . $$ {#eq:mixt-cheeger-mixing}

对某些链，不等式两边的量级都是对的。

- $\{0, 1\}^n$上的懒散行走有$\gamma = \frac1n$。立方体的一半，即集合$x_1 = 0$，满足$\Phi(A) = \frac{1}{2n}$，定理给出$\Phi_* \ge \frac \gamma2 = \frac{1}{2n}$。因此$\gamma = 2 \Phi_*$。
- 在状态数为偶数 $n$ 的环上做懒散随机游走，有 $\Phi_* = \frac1n$。每个非空真子集至少有两條边通向外面，每条边的流量为 $\frac{1}{4n}$，而环的一半恰好有两条这样的边。间隙至多为 $\frac{\pi^2}{n^2}$，其数量级为 $\Phi_*^2$，而不是 $\Phi_*$。
- 两个完全图拼成的链 @ex:mixt-dumbbell 有 $\gamma \approx 0.0144$，在 $\frac12 \Phi_*^2 \approx 3.85 \cdot 10^{-5}$ 和 $2 \Phi_* \approx 0.0175$ 之间。

## 会卡住的采样器

兰兰 P1 的梅特罗波利斯算法（@alg:metropolis，@thm:metropolis-stationary）对有限集合上的每个分布 $\pi$ 生成一条链，其平稳分布为 $\pi$。它用于这样的情形：$\pi$ 容易算到相差一个常数因子，却难以采样。定理保证极限下得到正确的分布。电导说明达到这个极限可能要多久。

::: example ex:mixt-two-modes (一个具有两个模式的目标)
设 $S = \{0, \ldots, 30\}$，且
$$ \pi(x) \propto \exp\Big( - 6 \Big( \frac{(x - 15)^2 - 64}{64} \Big)^2 \Big) . $$
这个分布有两个相等的众数，分别在 $7$ 和 $23$，且 $\pi(15) = e^{-6} \pi(7)$。提议步骤以各为 $\frac12$ 的概率向上或向下移动（@fig:mixt-metropolis）。链要从一个众数走到另一个，必须经过靠近 $15$ 的状态。对 $A = \{0, \ldots, 14\}$，有 $\pi(A) \approx 0.4998$，且只有一条出路，所以
$$ \Phi(A) = \frac{\pi(14) P(14, 15)}{\pi(A)} \approx 4.115 \cdot 10^{-4} , \qquad t_{\mathrm{mix}}(\tfrac14) \ge \frac{1}{4 \Phi(A)} \approx 607.5 . $$
程序算出 $\gamma \approx 1.574 \cdot 10^{-4}$。最小特征值约为 $-0.697$，所以 $\gamma_* = \gamma$ 且 $t_{\mathrm{rel}} \approx 6352$。由 @thm:mixt-spectral-bounds，混合时间至少为 4403。$31 \times 31$ 矩阵的幂给出 $t_{\mathrm{mix}}(\frac14) = 4432$。
:::

::: figure fig:mixt-metropolis {fig=p4-mixt-metropolis width=1.0 panels=2}
@ex:mixt-two-modes 的 Metropolis 链。在 (a) 中，虚线是 $14$ 与 $15$ 之间的瓶颈。在 (b) 中，一条从 $7$ 出发、用固定随机种子模拟的路径，走 4992 步后首次到达另一个众数 $23$。走 14641 步时它回到 $7$。
:::

看路径的前 4000 步。链一直在动，输出中看不出目标分布的一半缺失了。不了解 $\pi$ 的用户会报告只有一个众数。如果目标中的常数 $6$ 增大，则 $\Phi(A)$ 按指数衰减，混合时间至少按指数增长（@exr:mixt-depth）。所以许多采样研究都在寻找能跳过瓶颈的提议。

::: pitfall pit:mixt-conductance-local (内部快不等于整体快)
拒绝走向 $15$ 的步骤，使 $A = \{0, \ldots, 14\}$ 中的示例链保持不变。这样其混合时间为 20，而完整链为 4432。在一次只待在一个众数里的长时间运行中统计，衡量的是这种速度，而不是混合时间。从不同起点出发的运行能暴露问题，但只有当其中一些从不同的众数出发时才有效。
:::

::: check chk:mixt-conductance
1. 求两状态链的 $\Phi_*$，其中 $P(0, 1) = P(1, 0) = a$。
2. 一条链有集合 $A$，满足 $\pi(A) = 0.3$ 和 $Q(A, A^c) = 10^{-6}$。求 $t_{\mathrm{mix}}(\frac14)$ 的下界。
3. 本节哪些结果需要可逆性？
:::
