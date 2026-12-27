---
title: 族与魔鬼阶梯
---

在 Arnold 族中，旋转数是两个参数的函数。对每个$K > 0$，它在每个有理数值附近的一个区间上取常值，并且在一个点处经过每个无理数值。它的图像是阶梯：每个有理高度处都有一个台阶，当$K = 1$时，这些台阶之间不留空隙。

## 锁模

固定$0 \le K \le 1$，并把提升@eq:rotn-arnold的平移数记作$\rho(\omega) = \rho(F_{\omega, K})$。当$K = 0$时，$\rho(\omega) = \omega$。一般地，$F_{\omega + 1, K} = F_{\omega, K} + 1$，所以$\rho(\omega + 1) = \rho(\omega) + 1$，并且由@prop:rotn-continuity，$\rho$连续且单调不减。

::: theorem thm:rotn-staircase (Arnold 族的魔鬼阶梯)
设 $0 < K \le 1$。

1. 对每个无理数$r$，恰有一个$\omega$满足$\rho(\omega) = r$。
2. 对每个有理数$p/q$，满足$\rho(\omega) = p/q$的$\omega$的集合是一个闭区间$[\omega^-, \omega^+]$。它由满足$\omega$的那些数组成。
$$ \min_x \big( F_{\omega, K}^q(x) - x \big) \le p \le \max_x \big( F_{\omega, K}^q(x) - x \big) . $$ {#eq:rotn-locked}
3. 当$K = 1$时，每个这样的区间都有正长度。
:::

::: proof
记$F_\omega = F_{\omega, K}$。若$\delta > 0$，则$F_{\omega + \delta} = F_\omega + \delta$；由于$F_\omega$递增，由归纳法可得$F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta$。

1. 由于$\rho$连续且$\rho(\omega + 1) = \rho(\omega) + 1$，由介值定理，它取遍所有值。设$\rho(\omega) = r$为无理数且$0 < \delta < 1$。$qr$的小数部分$q \ge 1$在$[0, 1]$中稠密，所以对整数$p = \lceil qr \rceil$，存在一个$q$使得$p - \delta \le qr < p$。设$x$是$F_\omega^q(x) - x$取得最大值的点。由@eq:rotn-error及其证明可知，这个最大值$M_q$至少为$qr$。于是
$$ F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta \ge x + qr + \delta \ge x + p , $$
且@lem:rotn-compare给出$\rho(\omega + \delta) \ge p/q > r$。因此$\rho$在$\omega$处严格递增，且仅取值一次$r$。
2. 设$g_\omega(x) = F_\omega^q(x) - x - p$。由@lem:rotn-compare，$\rho(\omega) \ge p/q$当且仅当$\max g_\omega \ge 0$，且$\rho(\omega) \le p/q$当且仅当$\min g_\omega \le 0$。这就是@eq:rotn-locked。由第一段，函数$\omega \mapsto \max g_\omega$和$\omega \mapsto \min g_\omega$连续且严格递增。因此第一个条件在区间$[\omega^-, \infty)$上成立，第二个条件在区间$(-\infty, \omega^+]$上成立。二者交集非空，因为$\rho$取到$p/q$。
3. 若$\omega^- = \omega^+$，则在此$\omega$上$\max g_\omega = \min g_\omega = 0$，故对所有$x$都有$F_\omega^q(x) = x + p$。由链式法则，因为$F_\omega'(\frac12) = 1 - K = 0$，左边在$x = \frac12$处的导数为$0$。右边的导数为$1$。这产生矛盾。
:::

第 2 部分的区间在$0 < K < 1$时也有正长度，但证明需要另一个思路：恒等式$F_\omega^q(x) = x + p$会延拓到复数$x$，而在那里$F_\omega$不是一一对应的。我们用这一事实，其证明从略。因此，对每个$K > 0$，这一族的旋转数会在整个$\omega$区间上锁定到每个有理值$p/q$。这就是**模式锁定**：对@sec:rotn-homeomorphisms的每次激励，振子每$q$次激励完成$p$个周期，并且在自然频率的整个范围内保持周期轨道；当$\omega$稍有变化时，它仍保持周期轨道。

一个连续、单调不减、非常值，且在一族开区间上取常值（这些区间的并集稠密）的函数称为**魔鬼阶梯**。N3 中的 Cantor 函数（@prop:bv-cantor-function）就是一个例子：它在从 Cantor 集删去的每个区间上取常值。当$0 < K \le 1$时，函数$\rho$是魔鬼阶梯。在满足$\rho(\omega) < \rho(\omega')$的两个$\omega$值之间，存在一个完整的区间，其上$\rho$是有理数，所以这些开台阶是稠密的。本章开头的@fig:rotn-opening给出了$K = 1$的阶梯。

## Arnold 舌区

在两个参数的平面中，这些台阶拼合成若干区域，它们从直线$K = 0$上的点出发向外扩展。

::: definition def:rotn-tongue (Arnold 舌)
对于一个有理数$p/q$，$p/q$的**阿诺德舌**是集合
$$ T_{p/q} = \{ (\omega, K) : 0 \le K \le 1, \ \rho(F_{\omega, K}) = p/q \} . $$
:::

由@thm:rotn-staircase，每条水平线$K = K_0$与$T_{p/q}$交于一个闭区间；当$K = 0$时，这个闭区间是一个点。$0$的舌很容易求出：$F_{\omega, K}(x) - x = \omega + (K/2\pi) \sin 2\pi x$，而@eq:rotn-locked与$q = 1$合起来说明$|\omega| \le K/2\pi$。因此在高度$K$处，$0$的舌宽为$K/\pi$。当$K$较小时，$p/q$的舌要窄得多：其宽度为$K^q$的量级。@fig:rotn-tongues给出了$q \le 5$时的舌，以下算法可算出这些舌。

::: algorithm alg:rotn-tongue (用二分法求出舌的边界)
1. 输入：一个分数$p/q$，一个数$0 \le K \le 1$，一个容差$\tau > 0$
2. 给定$\omega$时，对$F_{\omega, K}^q(x) - x - p$在$x \in [0, 1)$上的取值，设$M(\omega)$和$m(\omega)$分别为其最大值和最小值，并用黄金分割搜索细化的网格点求得
3. $a \leftarrow p/q - K/2\pi$，$b \leftarrow p/q + K/2\pi$；当$b - a > \tau$时：$c \leftarrow (a + b)/2$；若$M(c) \ge 0$，则$b \leftarrow c$，否则$a \leftarrow c$
4. $\omega^- \leftarrow (a + b)/2$
5. 用$m$代替$M$，重复步骤 3，并把结果记为$\omega^+$
6. 返回 $[\omega^-, \omega^+]$
:::

端点落在步骤 3 的起始区间内：因为$|F_{\omega, K}(x) - x - \omega| \le K/2\pi$，$F^q$的位移与$q\omega$相差不超过$qK/2\pi$。程序包`rotation`中的函数`Tongue`实现了该算法。

```go file=examples/N10/rotation/rotation.go region=tongue
c := k / (2 * math.Pi)
r := float64(p) / float64(q)
bisect := func(useMax bool) float64 {
    // |F(x) - x - omega| <= c, so the end lies in [r - c, r + c].
    a, b := r-c-tol, r+c+tol
    for b-a > tol {
        w := (a + b) / 2
        hi, lo := extremes(Arnold(w, k), p, q, 64*q)
        v := lo
        if useMax {
            v = hi
        }
        if v >= 0 {
            b = w
        } else {
            a = w
        }
    }
    return (a + b) / 2
}
return bisect(true), bisect(false), nil
```

当$K = 1$时，该算法给出的宽度为：在$0$处的台阶宽$1/\pi = 0.3183$，在$\frac12$处宽$0.0740$，在$\frac13$处宽$0.0306$，在$\frac25$处宽$0.0102$。当$K = \frac12$时，同样这些台阶的宽度分别为$0.1592$、$0.0195$、$0.0042$和$0.00035$。

::: figure fig:rotn-tongues {fig=n10-rotn-tongues panels=2 width=1.0}
(a) Arnold 舌$T_{p/q}$（$q \le 5$）在$\omega \in [0, 1]$与$K \in [0, 1]$的平面中，取$41$个高度，用@alg:rotn-tongue计算得到；$0$的舌是两侧的一对区域。(b) 当$K = \frac12$（灰色）和$K = 1$（黑色）时，旋转数$\rho(\omega)$在$[0.3, 0.45]$上的图像：在$K = 1$处可以看到$\frac13$、$\frac25$和$\frac38$的台阶，而在$K = \frac12$处这些台阶短得多。
:::

当$K = 1$时，这些台阶几乎填满一切。Świątek 证明了：旋转数$\rho(F_{\omega, 1})$为无理数的$\omega \in [0, 1]$的集合长度为$0$[@swiatek1988]。所以这些台阶的总长度为$1$，与 Cantor 函数相同。当$0 < K < 1$时，无理旋转数的集合有正长度，并且当$K \to 0$时几乎填满$[0, 1]$，这是 Arnold 证明的[@arnold1961]。当$K > 1$时，这些映射不是同胚，舌互相重叠，轨道不再有单一的旋转数。

::: check chk:rotn-staircase
1. 对于哪些$\omega \in [0, 1)$，$f_{\omega, 1/2}$有不动点？
2. 为什么函数$\omega \mapsto \rho(\omega)$在$K = 0$时不是魔鬼阶梯？
3. 当$K = 1$时，$\frac12$的台阶是区间$[0.4630, 0.5370]$。在$\omega$的哪个区间上$\rho(F_{\omega, 1}) = \frac32$？
:::
