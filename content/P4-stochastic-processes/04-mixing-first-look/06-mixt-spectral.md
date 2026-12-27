---
title: 谱间隙
---

耦合需要为每条链各想一个办法。对于可逆链，有一种方法只需用到 $P$ 的特征值。在本节和下一节的定理中，$P$ 满足细致平衡（@def:reversible-chain）：对所有 $x, y \in S$，有 $\pi(x) P(x, y) = \pi(y) P(y, x)$。

## 一个对称矩阵

设 $N = |S|$。对于函数 $f, g : S \to \mathbb{R}$，我们记作
$$ \langle f, g \rangle_\pi = \sum_{x \in S} \pi(x) f(x) g(x) , \qquad \pi(f) = \langle f, 1 \rangle_\pi = \sum_x \pi(x) f(x) . $$
细致平衡意味着 $\langle Pf, g \rangle_\pi = \langle f, Pg \rangle_\pi$。用矩阵的语言来说，这个矩阵
$$ A(x, y) = \sqrt{\pi(x)} \, P(x, y) \, \frac{1}{\sqrt{\pi(y)}} $$ {#eq:mixt-symmetrized}
是对称的，因为 $\sqrt{\pi(x)/\pi(y)} \, P(x, y) = \sqrt{\pi(y)/\pi(x)} \, P(y, x)$。由 A1 的谱定理（@thm:spectral-real），$A$ 有实特征值，并有一组正交归一特征向量 $\mathbf{q}_1, \ldots, \mathbf{q}_N$。函数 $f_j(x) = \mathbf{q}_j(x)/\sqrt{\pi(x)}$ 于是满足
$$ P f_j = \lambda_j f_j , \qquad \langle f_i, f_j \rangle_\pi = \mathbf{1}_{\{i = j\}} . $$ {#eq:mixt-eigenbasis}

::: lemma lem:mixt-eigenvalues-range (特征值位于何处) {lean="none: the proof needs the spectral theorem for the inner product weighted by the stationary law, which is not in Lean yet"}
设 $P$ 不可约且可逆。则它的所有特征值都是实数，且都在 $[-1, 1]$ 内。特征值 1 是单重的，其特征函数是常数函数。若 $P$ 非周期，则 $-1$ 不是特征值。若 $P$ 懒惰，则没有负特征值。
:::

::: proof
设 $Pf = \lambda f$，且 $f \ne 0$。令 $|f(x)|$ 为 $|f|$ 的最大值。则 $|\lambda| |f(x)| = |\sum_y P(x, y) f(y)| \le |f(x)|$，所以 $|\lambda| \le 1$。

若 $\lambda = 1$，且 $f(x)$ 是 $f$ 的最大值，则 $f(x)$ 是若干个不超过 $f(x)$ 的值的平均。所以当 $P(x, y) > 0$ 时 $f(y) = f(x)$，再由不可约性，$f$ 是常数。

设 $P$ 非周期，且 $Pf = -f$。由 @prop:markov-positive-power，存在偶数 $m$，使 $P^m$ 的所有元素都为正。于是 $P^m f = f$，而 $P^m$ 不可约，所以由上一步，$f$ 是常数。常数 $f$ 满足 $Pf = f$��因此 $f = 0$。

若 $P$ 懒惰，则 $2P - I$ 是转移矩阵，其特征值为 $2 \lambda_j - 1$，且满足细致平衡。所以 $2 \lambda_j - 1 \ge -1$。
:::

我们把特征值编号为$1 = \lambda_1 > \lambda_2 \ge \cdots \ge \lambda_N \ge -1$。

::: definition def:mixt-spectral-gap (链的谱间隙)
设$P$不可约且可逆。其**谱间隙**为$\gamma = 1 - \lambda_2$。其绝对谱间隙为
$$ \gamma_* = 1 - \lambda_* , \qquad \lambda_* = \max \{ |\lambda_j| : 2 \le j \le N \} . $$
:::

::: lean def:mixt-spectral-gap
:::

所以 $0 \le \gamma_* \le \gamma$。懒惰链的所有特征值都非负，且 $\gamma_* = \gamma$。对非懒惰链，接近 $-1$ 的特征值会使 $\gamma_*$ 很小，尽管 $\gamma$ 很大。在偶数长度的环上总沿同一方向走的随机游走有特征值 $-1$，且 $\gamma_* = 0$。混合涉及 $P$ 的幂，所以对它重要的是 $\gamma_*$。下一节的电导涉及的是 $\gamma$。

::: definition def:mixt-relaxation-time (弛豫时间)
不可约、非周期且可逆的链的**松弛时间**是 $t_{\mathrm{rel}} = 1/\gamma_*$。
:::

::: lean def:mixt-relaxation-time
:::

这个名字来自均值的衰减。若 $\pi(f) = 0$，则由 @eq:mixt-eigenbasis 得 $\langle P^t f, P^t f \rangle_\pi \le \lambda_*^{2t} \langle f, f \rangle_\pi$，且 $\lambda_*^t \le e^{-t/t_{\mathrm{rel}}}$。所以每走 $t_{\mathrm{rel}}$ 步，$P^t f$ 与均值之差在 $\langle \cdot , \cdot \rangle_\pi$ 范数下至少缩小到原来的 $e$。混合时间要求更多，因为它关心的是从单个起点出发得到的分布。

## 混合时间的上界

将函数$y \mapsto \mathbf{1}_{\{y = z\}}/\pi(z)$在基$f_1, \ldots, f_N$下展开。其系数为$f_j(z)$。应用$P^t$，并在$x$处取值：
$$ \frac{P^t(x, z)}{\pi(z)} = \sum_{j = 1}^N \lambda_j^t f_j(x) f_j(z) = 1 + \sum_{j = 2}^N \lambda_j^t f_j(x) f_j(z) . $$ {#eq:mixt-expansion}
这里 $f_1 = 1$。取 $t = 0$ 和 $x = z$，得到 $\sum_j f_j(x)^2 = \frac{1}{\pi(x)}$。

::: theorem thm:mixt-spectral-bounds (松弛时间与混合时间) {lean="none: the proof needs the expansion in eigenvectors for the weighted inner product, which is not in Lean yet"}
设$P$不可约、非周期且可逆，设$\pi_{\min} = \min_x \pi(x)$，且设$0 < \varepsilon < \frac12$。则
$$ (t_{\mathrm{rel}} - 1) \log \frac{1}{2 \varepsilon} \le t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil t_{\mathrm{rel}} \log \frac{1}{\varepsilon \, \pi_{\min}} \Big\rceil . $$
:::

::: proof
*上界。* 由 @eq:mixt-expansion 和 Cauchy–Schwarz 不等式，
$$ \Big| \frac{P^t(x, z)}{\pi(z)} - 1 \Big| \le \lambda_*^t \Big( \sum_j f_j(x)^2 \Big)^{1/2} \Big( \sum_j f_j(z)^2 \Big)^{1/2} = \frac{\lambda_*^t}{\sqrt{\pi(x) \pi(z)}} \le \frac{\lambda_*^t}{\pi_{\min}} . $$
所以 $d(t) \le s(t) \le \lambda_*^t / \pi_{\min} \le e^{-t/t_{\mathrm{rel}}}/\pi_{\min}$，因为 $\lambda_* = 1 - \gamma_* \le e^{-\gamma_*}$。当 $t \ge t_{\mathrm{rel}} \log \frac{1}{\varepsilon \pi_{\min}}$ 时，这至多为 $\varepsilon$。

*下界。* 若 $\lambda_* = 0$，则 $t_{\mathrm{rel}} = 1$，下界为 $0$。否则，设 $\lambda \ne 1$ 是一个满足 $|\lambda| = \lambda_*$ 的特征值，设 $f$ 是其特征函数，并令 $|f(x)|$ 为 $|f|$ 的最大值。由于 $f$ 与常数函数正交，有 $\pi(f) = 0$。所以
$$ \lambda_*^t |f(x)| = |P^t f(x) - \pi(f)| \le \sum_y |P^t(x, y) - \pi(y)| \, |f(y)| \le 2 d(t) \, |f(x)| . $$
因此 $\lambda_*^t \le 2 d(t)$。取 $t = t_{\mathrm{mix}}(\varepsilon)$，得 $t \log \frac{1}{\lambda_*} \ge \log \frac{1}{2 \varepsilon}$。最后 $\log \frac{1}{\lambda_*} \le \frac{1}{\lambda_*} - 1 = \frac{\gamma_*}{1 - \gamma_*} = \frac{1}{t_{\mathrm{rel}} - 1}$。
:::

两个界在常数因子意义下相差一个因子 $\log(1/\pi_{\min})$。对 $N$ 个状态上的均匀分布，这个因子是 $\log N$：对环较小，但对超立方体是 $n \log 2$。下界一次只对一个特征函数成立，上界则同时考虑所有特征函数。

## 两条具有已知特征值的链

第 4.3 节的两个随机游走的特征值有闭式表达（@fig:mixt-spectrum）。

::: proposition prop:mixt-eigenvalues (循环图与超立方体的特征值) {lean="none: the spectrum of the cycle and of the hypercube needs the characters of the group, which are not in Lean yet"}

1. 兰兰在$\mathbb{Z}_n$、$n \ge 3$上的懒散行走，其特征值为$\frac12 (1 + \cos \frac{2 \pi k}{n})$，对应$k = 0, \ldots, n - 1$。因此$\gamma = \gamma_* = \frac12 (1 - \cos \frac{2 \pi}{n})$，并
$$ \frac{n^2}{\pi^2} \le t_{\mathrm{rel}} \le \frac{n^2}{4} . $$
2. 兰兰在$\{0, 1\}^n$上的懒散行走具有特征值$1 - \frac kn$，重数为$\binom nk$，对于$k = 0, \ldots, n$。因此$\gamma = \gamma_* = \frac1n$且$t_{\mathrm{rel}} = n$。
:::

::: proof
1. 函数$e_k(x) = e^{2 \pi i k x/n}$在$\mathbb{Z}_n$上满足
$$ P e_k(x) = \tfrac12 e_k(x) + \tfrac14 e_k(x + 1) + \tfrac14 e_k(x - 1) = \tfrac12 \big( 1 + \cos \tfrac{2 \pi k}{n} \big) e_k(x) . $$
这些$n$函数是线性无关的，因为几何级数表明它们是正交的。因此，它们给出了所有$n$特征值。由$u = \frac{2 \pi}{n}$可得$\gamma = \frac12 (1 - \cos u) = \sin^2 \frac u2$。对于$0 \le \frac u2 \le \frac \pi2$，$\frac u2$的正弦值介于$\frac2\pi \cdot \frac u2 = \frac 2n$与$\frac u2 = \frac \pi n$之间。所以$\frac{4}{n^2} \le \gamma \le \frac{\pi^2}{n^2}$。

2. 对$A \subseteq \{1, \ldots, n\}$，令$\chi_A(x) = \prod_{i \in A} (-1)^{x_i}$。选定一个坐标$i$，在那里放一个公平的比特。若$i \notin A$，则$\chi_A$不变。若$i \in A$，则它的新值为$+1$或$-1$，各以概率$\frac12$取得，均值为$0$。因此$P \chi_A = (1 - \frac{|A|}{n}) \chi_A$。对$A \ne B$，乘积$\chi_A \chi_B$是$\chi_C$，定义在集合$C$上，该集合由二者恰好属于其中一个的元素构成且非空，其均值为$0$。因此，这$2^n$个函数两两正交，并给出全部特征值。
:::

::: figure fig:mixt-spectrum {fig=p4-mixt-spectrum width=1.0 panels=2}
兰兰图和本图上的两个懒散随机游走的特征值及其重数。循环图的特征值接近1，其间隙$0.0245$难以看出。超立方体有$2^8 = 256$个状态，其间隙为$\frac18$。
:::

::: example ex:mixt-compare (两条链的三个界限)
取$\varepsilon = \frac14$，考察$\{0, 1\}^{20}$上的懒散行走和在20个状态的循环上的懒散行走。对循环，$t_{\mathrm{rel}} \approx 40.86$，$\pi_{\min} = \frac1{20}$。对超立方体，$t_{\mathrm{rel}} = 20$，$\pi_{\min} = 2^{-20}$。

| | 循环，$n = 20$ | 超立方体，$n = 20$ |
| --- | --- | --- |
| 由$t_{\mathrm{rel}}$得出的下界 | 28 | 14 |
| 精确值 $t_{\mathrm{mix}}(\frac14)$ | 38 | 39 |
| 由$t_{\mathrm{rel}}$得出的上界 | 180 | 305 |
| 通过耦合的上界 | 400 | 88 |

对循环图，下界接近真实值，因为很少有特征值接近1。对超立方体，$20$个特征值都等于$\lambda_2$，所以耦合方法更好。用全部特征值代替$\lambda_*$的界给出45（@exr:mixt-l2）。
:::

::: algorithm alg:mixt-gap (谱间隙的幂法) {lean="none: the proof that the power method is correct needs the expansion in eigenvectors, which is not in Lean yet"}
该函数把矩阵$\frac12 (I + A)$，也就是$A$的@eq:mixt-symmetrized，反复作用于随机向量，并去掉沿特征值1的特征向量$\sqrt \pi$的分量。$\frac12 (I + A)$的特征值非负，所以向量转向$\lambda_2$的特征向量，而不是$\lambda_N$的特征向量。$\lambda_2$的估计是$A$在$\sqrt \pi$的补集上的瑞利商，因此它绝不会超过$\lambda_2$。

```go file=examples/P4/mixing/mixing.go region=gap
// Gap estimates the spectral gap 1 - lambda_2 of an irreducible reversible chain P with the stationary law pi and
// lambda_2 > -1. It runs the power method on (I + A)/2, where A(x, y) = sqrt(pi(x)/pi(y)) P(x, y) is symmetric, and
// keeps the vector orthogonal to the eigenvector sqrt(pi) of the eigenvalue 1. The estimate is never below the gap,
// up to rounding. Only the chain that always jumps between two states has lambda_2 = -1.
func Gap(P Matrix, pi []float64, steps int, rng *rand.Rand) float64 {
    n := len(P)
    v, w := make([]float64, n), make([]float64, n)
    for x := range v {
        v[x] = rng.NormFloat64()
    }
    lambda := 0.0
    for range steps {
        dot, norm := 0.0, 0.0
        for x := range v {
            dot += v[x] * math.Sqrt(pi[x])
        }
        for x := range v {
            v[x] -= dot * math.Sqrt(pi[x])
            norm += v[x] * v[x]
        }
        lambda = 0
        for x := range v {
            w[x] = 0
            for y := range v {
                w[x] += math.Sqrt(pi[x]/pi[y]) * P[x][y] * v[y]
            }
            lambda += v[x] * w[x] / norm
        }
        for x := range v {
            v[x] = (v[x] + w[x]) / 2 / math.Sqrt(norm)
        }
    }
    return 1 - lambda
}
```
:::

误差在每一步中缩小$\big( \frac{1 + \lambda_3}{1 + \lambda_2} \big)^2$倍，并伴随$\lambda_3$下一个不同的特征值。较小的间隙需要许多步，就像链本身一样。

::: check chk:mixt-spectral
1. 两个状态的链，其中$P(0, 1) = a$，$P(1, 0) = b$。它的特征值为1和$1 - a - b$。对$a = b = 0.9$，求$\gamma$和$\gamma_*$。
2. 可逆链的懒散版本的特征值是什么？
3. 一个有1000个状态、平稳分布为均匀分布的链满足$\gamma = 0.01$。从两侧估计$t_{\mathrm{mix}}(\frac14)$。
:::
