---
title: 前向方程与后向方程
---

对于有限集合，我们在 P3 中由方程$P_t' = Q P_t$和$P_t' = P_t Q$求得$P_t = e^{tQ}$。在无限集合上，级数$e^{tQ}$可能没有意义，因为$Q^2$的元素可能是无穷级数。两个方程仍然成立，但解的唯一性取决于是否爆炸。

## 第一次跳跃 {#sec:ctq-backward}

一列非负数$u_t(x, y)$是**柯尔莫哥洛夫后向方程**的解，如果$u_0(x, y) = \mathbf{1}\{x = y\}$，每个$t \mapsto u_t(x, y)$可微，且
$$ \frac{d}{dt} u_t(x, y) = \sum_{z \in S} q(x, z) \, u_t(z, y) \quad (t \ge 0) , $$ {#eq:ctq-backward}
其中级数收敛。该方程着眼于路径的起点（@fig:ctq-backward），而第$y$列是固定的。

::: theorem thm:ctq-backward (后向方程) {lean="none: the backward equations need the decomposition at the first jump in continuous time, which is not in Lean yet"}
最小链的转移矩阵$P_t$满足后向方程@eq:ctq-backward。它们是最小的非负解：对每个非负解$u$，都有$u_t(x, y) \ge P_t(x, y)$，对所有$t$、$x$和$y$成立。
:::

::: proof
第一步：从$x$出发的链要么没有跃迁到$t$，要么首次跃迁发生在时间$s \le t$，跃迁至状态$z$。跃迁之后，它就变成从$z$出发的最简链。所以
$$ P_t(x, y) = \mathbf{1}\{x = y\} e^{-q(x) t} + \int_0^t e^{-q(x) s} \sum_{z \ne x} q(x, z) P_{t-s}(z, y) \, ds , $$ {#eq:ctq-first-jump}
由于第一次跳跃时间的密度为$q(x) e^{-q(x) s}$，且$q(x) \Pi(x, z) = q(x, z)$。

步骤2. 代入$r = t - s$并乘以$e^{q(x) t}$：
$$ e^{q(x) t} P_t(x, y) = \mathbf{1}\{x = y\} + \int_0^t e^{q(x) r} \sum_{z \ne x} q(x, z) P_r(z, y) \, dr . $$
每一个$P_r(z, y)$在$r$上连续且至多$1$，以及$\sum_{z \ne x} q(x, z) < \infty$。因此，级数在$r$上一致收敛，且被积函数连续。我们对两边求导，除以$e^{q(x) t}$，得到@eq:ctq-backward。

步骤3. 设$u$为非负解。则$f(t) = e^{q(x) t} u_t(x, y)$的导数为$f'(t) = e^{q(x) t} \sum_{z \ne x} q(x, z) u_t(z, y) \ge 0$。因此$f$是递增的。由Fatou引理对$f$的差商，得$\int_0^t f'(r) \, dr \le f(t) - f(0)$。撤销步骤2中的代换：
$$ u_t(x, y) \ge \mathbf{1}\{x = y\} e^{-q(x) t} + \int_0^t e^{-q(x) s} \sum_{z \ne x} q(x, z) u_{t-s}(z, y) \, ds . $$ {#eq:ctq-supersolution}

第4步：设$p^n_t(x, y) = \mathbb{P}_x(X_t = y, t < J_n)$为经过少于$n$次跳跃后处于$y$的概率。则有$p^0 = 0 \le u$。第1步的论证给出@eq:ctq-first-jump，其中左边是$p^{n+1}$，右边是$p^n$。若$p^n \le u$，则@eq:ctq-supersolution得出$p^{n+1} \le u$。因此对所有$n$都有$p^n \le u$。由于$n \to \infty$，$p^n_t(x, y)$趋于$\mathbb{P}_x(X_t = y, t < \zeta) = P_t(x, y)$。
:::

::: figure fig:ctq-backward {fig=p4-ctq-backward width=1.0}
倒推方程按首次跃迁分解，其中使用的是近似概率。在短时间$h$内，链会跃迁到状态$z$，或停留在$x$。随后，它必须在剩余时间$t$内到达$y$。
:::

## 最后一次跃迁 {#sec:ctq-forward}

前向方程关注路径的终点。一组非负数 $u_t(x, y)$ 满足 **柯尔莫哥洛夫前向方程** 当且仅当 $u_0(x, y) = \mathbf{1}\{x = y\}$，且每个 $t \mapsto u_t(x, y)$ 可导。
$$ \frac{d}{dt} u_t(x, y) = \sum_{z \in S} u_t(x, z) \, q(z, y) \quad (t \ge 0) $$ {#eq:ctq-forward}
且级数收敛。这是从固定起点$x$出发时$X_t$的分布所满足的方程。$q(z, y)$的速率在$z$上不必有界，因此后向方程的证明不能照搬。

设$y_0, y_1, \ldots, y_n$为具有$y_{k-1} \ne y_k$的状态。从$y_0$出发的链恰好经过$n$次跃迁到达$t$，沿这些状态的概率是
$$ a_t(y_0, \ldots, y_n) = \prod_{k=1}^{n} q(y_{k-1}, y_k) \int \exp\Big( -\sum_{k=0}^{n} q(y_k) (t_{k+1} - t_k) \Big) \, dt_1 \cdots dt_n , $$ {#eq:ctq-path-weight}
其中积分区域为$0 = t_0 < t_1 < \cdots < t_n < t_{n+1} = t$。事实上，在$y_{k-1}$的停留时间和向$y_k$的跃迁给出因子$q(y_{k-1}) e^{-q(y_{k-1}) s} \cdot \Pi(y_{k-1}, y_k)$，而在$y_n$的停留时间大于$t - t_n$。

::: proposition prop:ctq-forward (前向方程) {lean="none: the proof rests on the backward equations, which are not in Lean yet"}
最小链的转移矩阵$P_t$同时也是前向方程@eq:ctq-forward的最小非负解。
:::

::: proof
第一步，在@eq:ctq-path-weight中固定最后一次跳跃的时间$s = t_n$，并对其他时间进行积分。这得到
$$ a_t(y_0, \ldots, y_n) = \int_0^t a_s(y_0, \ldots, y_{n-1}) \, q(y_{n-1}, y_n) \, e^{-q(y_n)(t - s)} \, ds . $$
对从$x$到$y$的所有路径求和，包含所有跳跃次数，得到
$$ P_t(x, y) = \mathbf{1}\{x = y\} e^{-q(y) t} + \int_0^t k(s) \, e^{-q(y)(t-s)} \, ds, \quad k(s) = \sum_{z \ne y} P_s(x, z) q(z, y) . $$ {#eq:ctq-last-jump}

步骤2：由@thm:ctq-backward及其证明中的步骤2可知，$P_t(x, y)$对$t$有连续导数。因此$D(t) = \frac{d}{dt} P_t(x, y) + q(y) P_t(x, y)$连续。由@eq:ctq-last-jump知，$e^{q(y) t} P_t(x, y)$是$e^{q(y) s} k(s)$的积分，故对几乎每个$s$，都有$k(s) = D(s)$。我们还需证明它对每个$s$都成立。由@eq:ctq-continuity，$P_{s+h}(x, z) \ge P_h(x, x) P_s(x, z) \ge e^{-q(x) h} P_s(x, z)$对所有$z$成立。因此$e^{-q(x) h} k(s) \le k(s + h)$对所有$s, h \ge 0$成立。令$h \to 0$沿满足$k(s + h) = D(s + h)$的值趋于0。这得到$k(s) \le D(s)$。对$s > 0$，用与$s - h$到$s$相同的不等式，可得$D(s) \le k(s)$。对$s = 0$，当$x \ne y$时两边都是$q(x, y)$；当$x = y$时两边都是$0$。因此$k = D$，即@eq:ctq-forward。

步骤3. 设$u$为一个非负解。如同证明@thm:ctq-backward一样，现在乘上因子$e^{q(y) t}$，$u$满足@eq:ctq-last-jump，其中$\ge$代替$=$。该证明中的概率$p^n$满足$p^0 = 0$，并且由步骤1可知，@eq:ctq-last-jump成立，左边为$p^{n+1}$，右边在$k$中为$p^n$。因此，对所有$n$有$p^n \le u$，且$P_t \le u_t$成立。
:::

另见@norris1997，定理 2.8.6。

::: proposition prop:ctq-uniqueness (无爆炸时的唯一性) {lean="none: the proof rests on the backward equations, which are not in Lean yet"}
设$Q$不爆炸。则在所有行和至多为$1$的非负矩阵族中，$(P_t)$是后向方程的唯一解，也是前向方程的唯一解。
:::

::: proof
设$u$是这两个方程之一的这样的解。则对所有$y$，$u_t(x, y) \ge P_t(x, y)$成立。由@eq:ctq-row-sum，$P_t$的第$x$行之和为$1$，$u_t$的第$x$行之和至多为$1$。因此每个$y$都取等号。
:::

对于有限集，后向方程是一个常微分方程的线性系统，其唯一解为$e^{tQ}$。因此@thm:ctq-backward包含$P_t = e^{tQ}$（@thm:mkv-matrix-exponential）。当发生爆炸时，后向方程的唯一性失效。此时它有其他解，即使所有行和都等于$1$（@exr:ctq-backward-many，@exr:ctq-feller）。前向方程仍仅有唯一解。对于纯生链，它是逐列求解的。

## 均匀化 {#sec:ctq-uniformization}

假设所有速率都不超过$\theta$。那么我们可以让一个速率为$\theta$的时钟对所有状态统一响铃，响铃时链还可能留在原状态。

::: proposition prop:ctq-uniformization (均匀化) {lean="none: this library has it only for a finite state space"}
设$0 < \theta < \infty$和$q(x) \le \theta$对所有$x$成立。则$K = I + Q / \theta$是一个随机矩阵，且
$$ P_t = \sum_{n=0}^{\infty} e^{-\theta t} \frac{(\theta t)^n}{n!} K^n . $$ {#eq:ctq-uniformization}
:::

::: proof
$K(x, x) = 1 - q(x)/\theta$和$K(x, y) = q(x, y)/\theta$的项是非负的，$K$的每一行之和为$1$。设$u_t$为@eq:ctq-uniformization的右边部分。它非负，各行之和为$1$和$u_0 = I$。$K^n$的各个项至多为$1$，因此可以逐项对幂级数求导：
$$ \frac{d}{dt} u_t = -\theta u_t + \theta \sum_{n=1}^{\infty} e^{-\theta t} \frac{(\theta t)^{n-1}}{(n-1)!} K^n = \theta (K - I) u_t = Q u_t . $$
由@prop:ctq-nonexplosion，有界速率排除爆炸。因此由@prop:ctq-uniqueness得$u_t = P_t$。
:::

矩阵为$K$的离散时间链称为**均匀化链**。若$N$是速率为$\theta$的独立泊松过程，则该链经过$N_t$步后的分布为$X_t$。这个公式也便于计算：各项非负，所以不会相消。若把和截断到$n$项，则每行的误差至多为响铃$n$次或更多的概率。

::: example ex:ctq-transient (帮助台的第一小时)
帮助台开门时没有来电。时间以分钟计，速率为$\lambda = \frac23$和$\mu = \frac13$，且$\theta = \lambda + 3 \mu = \frac53$。取$300$为最大状态，由@eq:ctq-uniformization可得$t$分钟后三位接线员都忙的概率：

| $t$ | $3$ | $6$ | $15$ | $30$ | $60$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}_0(X_t \ge 3)$ | $0.1370$ | $0.2668$ | $0.3897$ | $0.4289$ | $0.4419$ |

一小时后，该值接近一个极限。第6.7节求得该极限为$\frac49$。
:::

::: check chk:ctq-kolmogorov
1. 写出Yule过程对于$(1, n)$的后向方程和前向方程。
2. 将前向方程在$y$上求和，并交换求和顺序（不证明）。这给出了$P_t$中行和的什么结果？在哪些链中该结论不成立？
:::
