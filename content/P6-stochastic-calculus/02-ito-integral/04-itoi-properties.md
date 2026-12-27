---
title: 积分的性质
---

@eq:itoi-characterization 的刻画把每条计算规则转化为关于协变差的陈述。在 $\mathbb{H}^2$ 中，两个过程若与每个 $N$ 的协变差都相同，则它们是相等的，这是由 @thm:itoi-integral 中的唯一性得到的。

::: proposition prop:itoi-stopping (积分的计算规则)
设 $M, N \in \mathbb{H}^2$、$H \in L^2(M)$、$K \in L^2(N)$，并设 $\tau$ 为停时。

1. $H \cdot M$ 关于 $H$ 是线性的，且当 $M' \in \mathbb{H}^2$、$H \in L^2(M) \cap L^2(M')$ 时，$H \cdot (M + M') = H \cdot M + H \cdot M'$。
2. $\langle H \cdot M, K \cdot N \rangle_t = \int_0^t H_s K_s \, d\langle M, N \rangle_s$.
3. $(H \cdot M)^\tau = H \cdot M^\tau = (H \mathbf{1}_{[0, \tau]}) \cdot M$.
:::

::: proof
(1) $H$ 的线性性质是 @cor:itoi-isometry 的一部分。作为测度，$\langle M + M' \rangle \le 2 \langle M \rangle + 2 \langle M' \rangle$，因为 $2 \langle M \rangle + 2 \langle M' \rangle - \langle M + M' \rangle = \langle M - M' \rangle$ 是递增的。所以 $H \in L^2(M + M')$，且 $H \cdot M + H \cdot M'$ 满足 @eq:itoi-characterization，对 $M + M'$ 成立，因为协变差是双线性的。

(2) 这些积分由 @thm:qvs-kunita-watanabe 保证存在。由 @eq:itoi-characterization 用于 $K \cdot N$，以及协变差的对称性，得 $\langle M, K \cdot N \rangle = \int K \, d\langle M, N \rangle$。然后，将 @eq:itoi-characterization 的 $H \cdot M$ 中用 $K \cdot N$ 代替 $N$，得到
$$ \langle H \cdot M, K \cdot N \rangle_t = \int_0^t H_s \, d\Bigl( \int_0^s K_r \, d\langle M, N \rangle_r \Bigr) = \int_0^t H_s K_s \, d\langle M, N \rangle_s . $$

(3) 过程 $\mathbf{1}_{[0, \tau]}(t) = \mathbf{1}_{\{t \le \tau\}}$ 是连续循序可测过程 $1 - \min(1, n(t - \tau)^+)$ 的逐点极限。由 @prop:qvs-continuous-progressive 的第 1 部分，这些过程是循序可测的，所以极限也是循序可测的，且 $H \mathbf{1}_{[0, \tau]} \in L^2(M)$。由于 $\langle M^\tau \rangle = \langle M \rangle^\tau$，也有 $H \in L^2(M^\tau)$。@thm:itoi-integral 的证明表明，对 $Y, N \in \mathbb{H}^2$ 有 $\langle Y^\tau, N \rangle = \langle Y, N \rangle^\tau$。因此，对每个 $N \in \mathbb{H}^2$，这三个过程的协变差为
$$ \langle (H \cdot M)^\tau, N \rangle_t = \int_0^{t \wedge \tau} H_s \, d\langle M, N \rangle_s = \int_0^t H_s \mathbf{1}_{[0, \tau]}(s) \, d\langle M, N \rangle_s = \int_0^t H_s \, d\langle M^\tau, N \rangle_s . $$
三者都在 $\mathbb{H}^2$ 中，所以它们相等。
:::

积分也是可结合的。如果 $H \in L^2(M)$，且 $K$ 是循序可测的，并满足 $KH \in L^2(M)$，那么 $K \in L^2(H \cdot M)$，因为 $\mathbb{E} \int K^2 \, d\langle H \cdot M \rangle = \mathbb{E} \int K^2 H^2 \, d\langle M \rangle$，且
$$ K \cdot (H \cdot M) = (KH) \cdot M . $$ {#eq:itoi-associativity}
@exr:itoi-associativity 用同样的方法证明了这一点。用微分记号，@eq:itoi-associativity 表示 $dY = H \, dM$ 蕴含 $K \, dY = KH \, dM$。

::: example ex:itoi-stopping (停止对 $B$ 的积分)
设 $\tau = \inf \{ t : |B_t| = 1 \} \wedge 1$ 和 $H = B \mathbf{1}_{[0, 1]}$。由 @prop:itoi-stopping 的 (3)，将积分 $(H \cdot B^1)$ 在 $\tau$ 处停止，所得过程与对 $B \mathbf{1}_{[0, \tau]}$ 积分的过程相同。由 (2)，其括号为 $\int_0^{t \wedge \tau} B_s^2 \, ds$，等距性给出
$$ \mathbb{E} \Bigl( \int_0^\tau B_s \, dB_s \Bigr)^2 = \mathbb{E} \int_0^\tau B_s^2 \, ds \le \mathbb{E} \tau \le 1 . $$
这里，第 2.5 节给出 $\int_0^\tau B \, dB = (B_\tau^2 - \tau)/2$。@fig:itoi-stopping 展示了同一条路径上停止积分的两种算法，结果一致。
:::

::: figure fig:itoi-stopping {fig=p6-itoi-stopping width=0.95}
(a) $B$ 在 $[0, 1]$ 上的路径，以及 $|B|$ 首次达到 $1$ 的时刻 $\tau$。 (b) 积分 $\int_0^t B \, dB$（灰色）、停止积分 $(\int_0^{\cdot} B \, dB)^\tau$，以及 $B \mathbf{1}_{[0, \tau]}$ 的积分（虚线），三者相等。
:::

规则 (2) 取 $N = M$ 和 $K = H$ 时给出 $\langle H \cdot M \rangle = \int H^2 \, d\langle M \rangle$。结合 @prop:qvs-h2-bracket 和极化恒等式，它也给出两个积分的等距性。设 $H \in L^2(M)$、$K \in L^2(N)$，记 $X = H \cdot M$、$Y = K \cdot N$。过程 $X + Y$、$X - Y$ 都在 $\mathbb{H}^2$ 中，且 $4 XY = (X + Y)^2 - (X - Y)^2$、$4 \langle X, Y \rangle = \langle X + Y \rangle - \langle X - Y \rangle$。所以由 @prop:qvs-h2-bracket 和规则 (2) 得到
$$ \mathbb{E} \bigl[ (H \cdot M)_\infty (K \cdot N)_\infty \bigr] = \mathbb{E} \int_0^\infty H_s K_s \, d\langle M, N \rangle_s . $$ {#eq:itoi-polarized}
由 @thm:qvs-kunita-watanabe 和柯西—施瓦茨不等式，右边是有限的。特别地，关于同一个 $M$ 的两个积分在 $HK = 0$ 时不相关；关于满足 $\langle M, N \rangle = 0$ 的两个鞅的积分总是不相关。

::: example ex:itoi-correlated (相关布朗运动)
设 $B$ 和 $B'$ 为独立的布朗运动，使得二元过程 $(B, B')$ 在时刻 $s$ 之后的增量与 $\mathcal{F}_s$ 独立，并设 $-1 \le \rho \le 1$。过程 $W = \rho B + \sqrt{1 - \rho^2} \, B'$ 是连续的，服从高斯分布，均值为 $0$，协方差为 $(\rho^2 + 1 - \rho^2) \min(s, t) = \min(s, t)$，所以它是布朗运动。乘积 $B B'$ 是鞅：对 $s < t$，
$$ B_t B'_t - B_s B'_s = B_s (B'_t - B'_s) + B'_s (B_t - B_s) + (B_t - B_s)(B'_t - B'_s) , $$
每一项在给定 $\mathcal{F}_s$ 下的条件期望都是 $0$，最后一项是因为两个增量独立且均值都是 $0$。所以 $(B \pm B')^2 - 2t = (B^2 - t) + (B'^2 - t) \pm 2 B B'$ 是鞅，$\langle B + B' \rangle = \langle B - B' \rangle$，由 @def:qvs-covariation 得 $\langle B, B' \rangle = 0$。由双线性，$\langle B, W \rangle_t = \rho t$。现在对停时过程 $B^1$ 和 $W^1$ 应用 @eq:itoi-polarized，得到
$$ \mathbb{E} \Bigl[ W_1 \int_0^1 s \, dB_s \Bigr] = \rho \int_0^1 s \, ds = \frac{\rho}{2} , \qquad \mathbb{E} \Bigl[ \int_0^1 s \, dB_s \int_0^1 (1 - s) \, dW_s \Bigr] = \rho \int_0^1 s (1 - s) \, ds = \frac{\rho}{6} . $$
当 $\rho = 1$ 时，$W = B$，第二个数 $1/6$ 是被积函数 $s$ 和 $1 - s$ 在 $L^2[0, 1]$ 中的内积，如第 2.6 节所述。当 $\rho = 0$ 时，两个数都是 $0$，尽管被积函数并不正交。
:::

::: check chk:itoi-properties
1. 求 $\langle B \cdot B^1 \rangle_t$，其中 $0 \le t \le 1$。
2. 求 $\langle H \cdot B^1, K \cdot B^1 \rangle_1$，其中 $H_s = 1$，$K_s = s$。
:::
