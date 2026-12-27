---
title: 投影族
---

设$X$是一个过程，其有限维分布为$\mu_J$。对有限集合$I \subseteq J$，@eq:kext-proj-compose给出$\mu_X \circ \pi_I^{-1} = (\mu_X \circ \pi_J^{-1}) \circ \pi_{JI}^{-1}$。因此，$E^I$上的分布是$E^J$上的分布在忽略$J \setminus I$中的时刻后得到的像。@fig:kext-projection用三个时刻说明了这一点。

::: figure fig:kext-projection {fig=p4-kext-projection width=1.0 panels=2}
对$J = \{t_1, t_2, t_3\}$和$I = \{t_1, t_3\}$，映射$\pi_{JI}$如图所示。(a) 一条路径$\omega$，它在三个时刻的取值，以及$\pi_{JI}$保留的两个值。(b) 映射$\pi_J$、$\pi_I$和$\pi_{JI}$，以及$\pi_I = \pi_{JI} \circ \pi_J$。
:::

::: definition def:kext-projective-family (射影族)
设$(E, \mathcal{E})$为一个可测空间，$T$为一个非空集合。对每个有限非空$J \subseteq T$，设$\mu_J$为$(E^J, \mathcal{E}^{\otimes J})$上的概率测度。当下列条件成立时，测度族$(\mu_J)$称为**投影测度族**：
$$ \mu_J \circ \pi_{JI}^{-1} = \mu_I \qquad \text{for all finite nonempty } I \subseteq J \subseteq T . $$ {#eq:kext-projective}
:::

::: lean def:kext-projective-family
:::

每个过程的有限维分布都构成一个投影族。@sec:kext-extension中的扩展定理是它的逆命题。

实际中，这些分布常以有序的时间列表给出。对每个由互不相同的时刻组成的列表$t_1, \ldots, t_k$，设$\nu_{t_1 \ldots t_k}$为$E^k$上的分布。这样的族构成投影族，当且仅当：对全体集合$B_i \in \mathcal{E}$以及$\{1, \ldots, k\}$的每个排列$\sigma$，
$$ \nu_{t_{\sigma(1)} \ldots t_{\sigma(k)}}(B_{\sigma(1)} \times \cdots \times B_{\sigma(k)}) = \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_k) , $$ {#eq:kext-permute}
$$ \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_{k-1} \times E) = \nu_{t_1 \ldots t_{k-1}}(B_1 \times \cdots \times B_{k-1}) . $$ {#eq:kext-remove}
确实，@eq:kext-permute说的是分布只依赖于集合$J = \{t_1, \ldots, t_k\}$，而不依赖于顺序。有了它，@eq:kext-remove可以去掉任意一个时刻，反复去掉就得到每个$\pi_{JI}$。盒子构成一个 π-系统，它生成$\mathcal{E}^{\otimes J}$；因此由@thm:pspace-law-unique可知，只要在盒子上相等就够了。反过来，这两个条件都是@eq:kext-projective的特例。

## 一致分布的三种来源

::: example ex:kext-products (乘积)
对每个$t \in T$，设$\nu_t$是$E$上的分布，并设$\mu_J = \bigotimes_{t \in J} \nu_t$是乘积分布。对于在$I \subseteq J$上的盒子，
$$ \mu_J\Big(\pi_{JI}^{-1}\Big(\prod_{t \in I} B_t\Big)\Big) = \prod_{t \in I} \nu_t(B_t) \prod_{t \in J \setminus I} \nu_t(E) = \mu_I\Big(\prod_{t \in I} B_t\Big) , $$
因为$\nu_t(E) = 1$。所以该族是投影族。以此为分布的过程，其取值$X_t$相互独立，且各自服从分布$\nu_t$。
:::

一个实值函数$K$在$T \times T$上是半正定的，当且仅当它是对称的，并且对所有有限的时间列表$t_i$和实数列表$a_i$满足$\sum_{i, j} a_i a_j K(t_i, t_j) \ge 0$。那么，每一个矩阵$K_J = (K(s, t))_{s, t \in J}$都是对称且半正定的。

::: proposition prop:kext-gaussian-consistent (高斯族是相容的)
设 $m \colon T \to \mathbb{R}$，且设 $K$在 $T \times T$上为半正定。对于有限的 $J \subseteq T$，设 $m_J = (m(t))_{t \in J}$和 $\mu_J = \mathcal{N}(m_J, K_J)$。则 $(\mu_J)$是一个投影族。
:::

::: proof
由@prop:lind-gaussian-linear的第1部分可知，分布$\mu_J$存在。对$I \subseteq J$，映射$\pi_{JI}$是线性的，即$y \mapsto Ay$，其中$A$是$I \times J$矩阵：对$t \in I$，$A_{tt} = 1$；其余元素为$0$。设$Y \sim \mathcal{N}(m_J, K_J)$。由@prop:lind-gaussian-linear的第2部分可知，$AY \sim \mathcal{N}(A m_J, A K_J A^{\mathsf T})$。向量$A m_J$等于$m_I$；矩阵$A K_J A^{\mathsf T}$保留$K_J$中由$I$标记的行和列，因此它就是$K_I$。从而$\mu_J \circ \pi_{JI}^{-1} = \mu_I$。
:::

::: lean prop:kext-gaussian-consistent
:::

@eq:kext-min-cov的协方差$\min(s, t)$在$[0, \infty)$上正半定。这是因为$\min(s, t) = \int_0^\infty \mathbf{1}_{[0, s]}(u) \mathbf{1}_{[0, t]}(u) \, du$，所以
$$ \sum_{i, j} a_i a_j \min(t_i, t_j) = \int_0^\infty \Big( \sum_i a_i \mathbf{1}_{[0, t_i]}(u) \Big)^2 du \ge 0 . $$
@fig:kext-consistency检验了时刻$1, 2, 3$和$1, 3$之间的一致性。Go 测试在三个点$(y_1, y_3)$处对$\mu_{\{1, 2, 3\}}$的密度关于中间值积分，结果与$\mu_{\{1, 3\}}$的密度吻合到$10^{-9}$。在$(0.5, 1)$处，两者都等于$0.093299$。

::: figure fig:kext-consistency {fig=p4-kext-consistency width=1.0 panels=2}
高斯族中具有相同协方差$\min(s, t)$的两个边缘分布一致。(a) 从$\mu_{\{1, 2, 3\}}$模拟得到的$500$对向量$(y_1, y_3)$的样本，numpy 随机种子为$3$，并画出$\mu_{\{1, 3\}}$密度的等高线。(b) 在直线$y_1 = 0.5$上，$\mu_{\{1, 2, 3\}}$关于$y_2$的积分密度（点）和$\mu_{\{1, 3\}}$的密度（曲线）。
:::

采样$\mathcal{N}(0, K_J)$，用下三角矩阵$L$分解$K_J = L L^{\mathsf T}$，并取$LZ$作为独立的标准正态$Z_i$。这是@prop:lind-gaussian-linear的第一部分。

::: algorithm alg:kext-gaussian-sample (在有限多个时刻对高斯族采样) {lean="none: this library has not stated the Cholesky factor and its correctness yet"}
```go file=examples/P4/projective/projective.go region=gaussian
// CovMatrix returns the matrix K with K[i][j] = k(t[i], t[j]).
func CovMatrix(t []float64, k func(s, u float64) float64) [][]float64 {
    K := make([][]float64, len(t))
    for i := range t {
        K[i] = make([]float64, len(t))
        for j := range t {
            K[i][j] = k(t[i], t[j])
        }
    }
    return K
}

// Cholesky returns the lower triangular matrix L with L L^T = K, for a
// symmetric positive definite matrix K.
func Cholesky(K [][]float64) ([][]float64, error) {
    n := len(K)
    L := make([][]float64, n)
    for i := range L {
        L[i] = make([]float64, i+1)
        for j := 0; j <= i; j++ {
            s := K[i][j]
            for k := 0; k < j; k++ {
                s -= L[i][k] * L[j][k]
            }
            if i == j {
                if s <= 0 {
                    return nil, errors.New("projective: matrix not positive definite")
                }
                L[i][i] = math.Sqrt(s)
            } else {
                L[i][j] = s / L[j][j]
            }
        }
    }
    return L, nil
}

// GaussianSample returns L Z for a vector Z of independent standard normal
// variables. If L L^T = K, the result has the law N(0, K).
func GaussianSample(rng *rand.Rand, L [][]float64) []float64 {
    z := make([]float64, len(L))
    for i := range z {
        z[i] = rng.NormFloat64()
    }
    x := make([]float64, len(L))
    for i, row := range L {
        for j, l := range row {
            x[i] += l * z[j]
        }
    }
    return x
}

```
:::

对协方差$\min(s, t)$，在时刻$1, 2, 3$处，因子$L$的各行为$(1)$、$(1, 1)$和$(1, 1, 1)$。因此$LZ = (Z_1, Z_1 + Z_2, Z_1 + Z_2 + Z_3)$是开篇所述的高斯游走。

::: example ex:kext-markov-family (马尔可夫族)
设$P$是定义在$E$上的马尔可夫核（@def:mkv-kernel），$\mu$是$E$上的分布。对$\mathbb{N}$中满足$0 \le t_1 < \cdots < t_k$的时刻，令
$$ \nu_{t_1 \ldots t_k}(B_1 \times \cdots \times B_k) = \int_{B_1} \mu P^{t_1}(dx_1) \int_{B_2} P^{t_2 - t_1}(x_1, dx_2) \cdots \int_{B_k} P^{t_k - t_{k-1}}(x_{k-1}, dx_k) , $$ {#eq:kext-markov-fdd}
其他顺序定义为@eq:kext-permute。该公式给出了盒子上取值的对应测度。由@sec:kext-ionescu中证明的第1步，取$\mu P^{t_1}$和核$P^{t_{i+1} - t_i}$，可得到一个具有这些值的分布，而盒子上的值唯一确定它。去掉最后一个时刻用到$P^{t_k - t_{k-1}}(x, E) = 1$。去掉一个中间时刻$t_i$用到@prop:mkv-kernel-compose的复合公式$P^{t_i - t_{i-1}} P^{t_{i+1} - t_i} = P^{t_{i+1} - t_{i-1}}$。去掉第一个时刻用到$(\mu P^{t_1}) P^{t_2 - t_1} = \mu P^{t_2}$。所以该族是投影族。P3 检验了时刻$1, \ldots, n$的情形（@ex:indep-markov-consistent）。
:::

兰兰的 Go 函数`MarkovFamily`在有限集上计算这些分布，`Inconsistency`检验这两个条件。

::: algorithm alg:kext-consistency (在有限集合上检验一个族的一致性)
```go file=examples/P4/projective/projective.go region=consistency
// Drop returns the image of the law under the map that deletes the
// coordinate i: the masses are summed over the value at the time Times[i].
func (l Law) Drop(i int) Law {
    k := len(l.Times)
    times := slices.Delete(slices.Clone(l.Times), i, i+1)
    p := make([]float64, len(l.P)/l.M)
    for c, mass := range l.P {
        d := digits(c, l.M, k)
        p[index(slices.Delete(d, i, i+1), l.M)] += mass
    }
    return Law{times, l.M, p}
}

// Permute returns the image of the law under the map that puts the
// coordinates in the order perm: the new coordinate j is the old perm[j].
func (l Law) Permute(perm []int) Law {
    k := len(l.Times)
    times := make([]int, k)
    for j, q := range perm {
        times[j] = l.Times[q]
    }
    p := make([]float64, len(l.P))
    e := make([]int, k)
    for c, mass := range l.P {
        d := digits(c, l.M, k)
        for j, q := range perm {
            e[j] = d[q]
        }
        p[index(e, l.M)] += mass
    }
    return Law{times, l.M, p}
}

// Family gives a law on {0, ..., M-1}^J for each list J of distinct times.
type Family func(times []int) Law

// Inconsistency tests a family on the list of times J. It compares the law
// of J with deletions and swaps of the laws of shorter or reordered lists,
// for each coordinate and each pair of neighbours. It returns the largest
// difference of two masses, which is 0 for a consistent family.
func Inconsistency(f Family, times []int) float64 {
    l := f(times)
    worst := 0.0
    cmp := func(a, b Law) {
        for c := range a.P {
            worst = math.Max(worst, math.Abs(a.P[c]-b.P[c]))
        }
    }
    for i := range times {
        if len(times) > 1 {
            cmp(l.Drop(i), f(slices.Delete(slices.Clone(times), i, i+1)))
        }
        if i+1 < len(times) {
            perm := make([]int, len(times))
            for j := range perm {
                perm[j] = j
            }
            perm[i], perm[i+1] = i+1, i
            cmp(l.Permute(perm), f(l.Permute(perm).Times))
        }
    }
    return worst
}

```
:::

::: lean alg:kext-consistency
:::

取$\{0, 1, 2\}$上的马尔可夫链，其转移矩阵为行$(0.9, 0.1, 0)$、$(0.2, 0.5, 0.3)$和$(0, 0.4, 0.6)$，从$0$出发。在时间列表$(0, 2, 5)$、$(7, 1, 3, 4)$和$(2, 0)$上，该检验返回的最大值不超过$10^{-12}$。该分布在时刻$(1, 2)$处，给$(0, 0)$的概率为$0.81$，给$(0, 1)$的概率为$0.09$，给$(1, 1)$的概率为$0.05$。一个失败的例子是$\lvert J \rvert$个独立硬币的分布，其中$\mathbb{P}(1) = 1 / (\lvert J \rvert + 1)$。在时刻$(4, 0, 9)$处，该检验返回$0.1181$。

::: check chk:kext-projective
1. 证明$K(s, t) = st$在$\mathbb{R}$上是半正定的，并找出具有此协方差的过程。
2. 对每次取值$\mathbb{P}(1) = p$的两个独立硬币，验证@eq:kext-remove。
3. 对上面的链，把时刻$(1, 2)$处第二个值为$0$的那些点的概率加起来，并与$(\mu P^2)(0)$比较。
:::
