---
title: 计算
---

## 最大值是否存在？

设$x_1, \ldots, x_n$是来自满秩指数族的样本，且$\Xi_0 = \Xi$是开集。对数似然为$n \ell(\eta)$加上一项与$\eta$无关的项，其中$\ell(\eta) = \langle \eta, \bar t \rangle - A(\eta)$，$\bar t = \frac1n \sum_i T(x_i)$。使$\ell$达到最大的$\Xi$中的点是最大似然估计。令$K$为*凸支撑*：包含所有满足$P_\eta(T \in K) = 1$的分布的最小闭凸集。它对所有$\eta$都相同。由于满秩，$K$不落在任何仿射超平面中，因此它的内点集$K^\circ$非空。

::: proposition prop:smod-mle (最大似然估计的存在性) {lean="none: Mathlib has no exponential families"}
函数$\ell$在$\Xi$上有最大值，当且仅当$\bar t \in K^\circ$。此时最大值恰在一点$\hat\eta$处取得，且$\hat\eta$是下述方程的唯一解
$$ \nabla A(\eta) = \bar t . $$ {#eq:smod-likelihood}
:::

::: proof
对$\eta \in \Xi$，向量$a$和$s \ge 0$，若$\eta + sa \in \Xi$，则
$$ \ell(\eta + sa) - \ell(\eta) = -\ln E_\eta \, e^{s \langle a, T - \bar t \rangle} . $$ {#eq:smod-ray}

*内点之外的情形。* 设$\bar t \notin K^\circ$。由@thm:hahn-separation-open，存在$a \ne 0$，使得对所有$t \in K^\circ$都有$\langle a, t \rangle \le \langle a, \bar t \rangle$，从而对所有$t \in K$也成立。所以$\langle a, T - \bar t \rangle \le 0$几乎必然成立；又由满秩性，它几乎必然不等于$0$。对每个$\eta \in \Xi$和$s > 0$，@eq:smod-ray中的均值都小于$1$。所以$\eta + sa \in \Xi$，且$\ell(\eta + sa) > \ell(\eta)$。没有点是极大值点。

*内部。* 设 $\bar t \in K^\circ$，并固定 $\eta_0 \in \Xi$。我们断言：存在 $\varepsilon, \delta > 0$，使得对每个单位向量 $a$ 都有 $P_{\eta_0}(\langle a, T - \bar t \rangle > \varepsilon) \ge \delta$。否则，存在单位向量 $a_j$ 使得 $P_{\eta_0}(\langle a_j, T - \bar t \rangle > \frac1j) < \frac1j$；并且可以假设 $a_j \to a$。在 $\langle a, T - \bar t \rangle > 0$ 上，对所有充分大的 $j$，有 $\langle a_j, T - \bar t \rangle > \frac1j$。于是由 Fatou 引理得 $P_{\eta_0}(\langle a, T - \bar t \rangle > 0) = 0$。因此 $K$ 落在半空间 $\langle a, t - \bar t \rangle \le 0$ 中，而 $\bar t$ 不在它的内部，矛盾。

由该断言及 @eq:smod-ray，对每个单位向量 $a$ 和每个 $s > 0$，都有 $\ell(\eta_0 + sa) \le \ell(\eta_0) - s\varepsilon - \ln \delta$。特别地，有 $\sup \ell \le \ell(\eta_0) - \ln \delta < \infty$。此外，在关于 $\eta_0$ 的球外有 $\ell < \ell(\eta_0)$。设 $\eta_j$ 为该球内的点，满足 $\ell(\eta_j) \to \sup \ell$ 和 $\eta_j \to \eta^*$。由 Fatou 引理得 $e^{A(\eta^*)} \le \liminf_j e^{A(\eta_j)}$；而右边有限，因为 $A(\eta_j) = \langle \eta_j, \bar t \rangle - \ell(\eta_j)$ 有界。所以 $\eta^* \in \Xi$，且 $\ell(\eta^*) \ge \sup \ell$。

由@thm:smod-cumulants，$\ell$ 严格凹，所以至多有一个最大值点。由于 $\Xi$ 是开集，$\nabla \ell = \bar t - \nabla A = 0$ 在该点成立。反过来，凹函数的梯度若为零，该点就是最大值点。
:::

对二项分布，试验次数为 $r$ 且 $K = [0, r]$，若样本只取到值 $0$，则在 $\mathbb{R}$ 中没有估计值。对泊松分布，若不含值 $0$，则有 $K = [1, \infty)$。若样本中的每个计数都是 $1$，似然会随 $\lambda \to 0$ 增长，并且没有 $\lambda > 0$ 是最优的。

## 牛顿法

方程 @eq:smod-likelihood 要求找 $\bar t - A'(\eta)$ 的零点。在一维中，牛顿步为 $d = (\bar t - A'(\eta))/A''(\eta)$。它与 $\ell$ 的斜率同号，因此沿这个方向走一小步会增加 $\ell$。

::: algorithm alg:smod-newton (最大似然方程的牛顿法)
```go file=examples/P7/expfamily/expfamily.go region=newton
// MLE solves A'(eta) = t by Newton's method from a start eta in the parameter
// space. It halves a step that does not raise the likelihood enough. The slack
// allows for the rounding of l near the solution.
func (f Family) MLE(t, eta, tol float64) (path []float64, ok bool) {
    l := func(e float64) float64 { return e*t - f.A(e) }
    for range 100 {
        path = append(path, eta)
        g := t - f.DA(eta)
        if math.Abs(g) <= tol {
            return path, true
        }
        d := g / f.D2A(eta)
        slack := 1e-15 * (1 + math.Abs(eta*t) + math.Abs(f.A(eta)))
        for l(eta+d) < l(eta)+g*d/4-slack {
            d /= 2
        }
        eta += d
    }
    return path, false
}
```
:::

足够是指至少有 $gd/4$，也就是斜率 $g$ 所承诺的增量 $gd$ 的四分之一。

::: example ex:smod-newton (不含零的计数)
取 @ex:smod-truncated 和 $\bar t = 2.5$，起始值为 $\lambda = e^\eta = 2.5$。$\lambda$ 的值依次为 $2.5$、$2.24919$、$2.23170$、$2.231612$，之后的迭代不再改变任何已打印的数字。因此 $\hat\eta = \ln 2.231612 = 0.8027$。此时 $T$ 的方差为 $A''(\hat\eta) = 1.829$。对同一方程用牛顿法，以 $\lambda$ 为未知量，会走另一条路径：$2.5$、$2.2357$、$2.23161$，但极限相同。
:::

## 新样本及拟合检验

下一个程序是@sec:smod-opening中本的机器，并附带一个模型检验。设 $D$ 为模型错误时取值较大的统计量，比如十个计数的方差。

::: algorithm alg:smod-resample (相同总和的不同计数，以及拟合检验)
```go file=examples/P7/expfamily/expfamily.go region=resample
// Resample throws s particles into m boxes and returns the counts.
func Resample(s, m int, rng *rand.Rand) []int {
    x := make([]int, m)
    for range s {
        x[rng.IntN(m)]++
    }
    return x
}

// FitP returns the p-value of a test of fit that rejects for large d. It
// compares the counts x with b new sets of counts that have the same sum.
func FitP(x []int, d func([]int) float64, b int, rng *rand.Rand) float64 {
    s, hits := 0, 1
    for _, v := range x {
        s += v
    }
    for range b {
        if d(Resample(s, len(x), rng)) >= d(x) {
            hits++
        }
    }
    return float64(hits) / float64(b+1)
}
```
:::

若模型成立，那么在给定总和时，观察到的这组计数和另外 $B$ 组新计数都是独立的，并且服从同一分布，与总和的取值无关；因此，在给定总和时，总共有 $B + 1$ 组计数。程序的 $p$ 值是 $D$ 至少达到观察值的组所占的比例。比例至多为 $\alpha$ 的组最多只能有 $\alpha (B + 1)$ 组。因此，对任意速率和任意 $B$，该 $p$ 值至多为 $\alpha$ 的概率至多为 $\alpha$。这个结论对十个计数同样适用，具体做法由@exr:smod-fit-compute给出。

::: check chk:smod-computing
1. 在哪些样本下，满足 $\Xi = (-\infty, 0)$ 的指数分布存在最大似然估计？
2. 对泊松分布取 $\bar t = 2$，从 $\eta = 0$ 出发做一步牛顿迭代。这一步是否太大？
3. 该程序至少返回$\frac{1}{B + 1}$。为何$0$是错误的？
:::
