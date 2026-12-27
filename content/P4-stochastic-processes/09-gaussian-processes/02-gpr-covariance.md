---
title: 协方差函数
---

回顾P3：当每个向量$(X_{t_1}, \ldots, X_{t_n})$都是高斯向量（@def:brown-gaussian-process）时，$(X_t)_{t \in T}$是高斯过程。索引集$T$可以是任意非空集合。当所有均值都为$0$时，该过程是中心化的。

::: definition def:gpr-covariance-function (协方差函数)
设$T$为一个非空集合。函数$K \colon T \times T \to \mathbb{R}$是$T$上的**协方差函数**，如果对所有$s, t \in T$，都有$K(s, t) = K(t, s)$。
$$ \sum_{i=1}^{n} \sum_{j=1}^{n} a_i a_j K(t_i, t_j) \ge 0 $$ {#eq:gpr-psd}
对所有$n \ge 1$、所有$t_1, \ldots, t_n \in T$和所有实数$a_1, \ldots, a_n$均成立。
:::

::: lean def:gpr-covariance-function
:::

换句话说，每个矩阵$(K(t_i, t_j))$是对称且半正定的。

::: theorem thm:gpr-existence (协方差函数与高斯过程)
设$T$是一个非空集合。

1. 若$(X_t)_{t \in T}$是实过程，且对所有$t$有$\mathbb{E}[X_t^2] < \infty$，那么$K(s, t) = \operatorname{Cov}(X_s, X_t)$是协方差函数。
2. 对于每个定义在$T$上的协方差函数$K$以及每个$m \colon T \to \mathbb{R}$，都存在一个均值为$m$、协方差为$K$的高斯过程。所有这样的过程具有相同的有限维分布。
:::

::: proof
1. 协方差是对称的，且@eq:gpr-psd中的二重和为$\operatorname{Var}\big( \sum_i a_i X_{t_i} \big) \ge 0$。

2. 这是@cor:kext-existence的第2部分及其证明。对有限的$J \subseteq T$，矩阵$K_J = (K(s, t))_{s, t \in J}$对称且半正定，所以存在服从分布$\mu_J = \mathcal{N}(m_J, K_J)$的高斯向量，其中$m_J = (m(t))_{t \in J}$（@prop:lind-gaussian-linear）。省略一些坐标是一个线性映射。因此对$I \subseteq J$，$\mu_J$在$\mathbb{R}^I$上的像为$\mathcal{N}(m_I, K_I) = \mu_I$，于是族$(\mu_J)$是相容的。由@cor:kext-existence，存在具有这些有限维分布的过程。它是高斯的，均值为$m$，协方差为$K$。高斯向量由其均值和协方差矩阵唯一确定（@def:lind-gaussian-vector），所以$\mu_J$没有别的选择。
:::

::: lean thm:gpr-existence
:::

矩阵$K_J$不一定可逆。对$n$个不同时刻，矩阵$K_J$奇异当且仅当存在组合$\sum a_i X_{t_i}$（$a \ne 0$）几乎必然为常数。布朗运动在时刻$0$就有这种情况，此时$B_0 = 0$。因此用到$K_J^{-1}$的公式需要更强的假设：@eq:gpr-psd对不同的时刻成立，即$> 0$且$a \ne 0$。

## 由旧协方差得到新协方差

::: proposition prop:gpr-closure (协方差函数的运算)
设$K_1$和$K_2$是定义在$T$上的协方差函数。

1. 对所有$a, b \ge 0$，$a K_1 + b K_2$都是协方差函数。
2. 乘积$K_1(s, t) K_2(s, t)$是一个协方差函数。
3. 若协方差函数$K_n$在每个点$(s, t)$都收敛到有限极限$K(s, t)$，则$K$是协方差函数。
4. 对于每一个$f \colon T \to \mathbb{R}$，函数$f(s) K_1(s, t) f(t)$是定义在$T$上的协方差函数。对于每一个映射$g \colon S \to T$，函数$K_1(g(s), g(t))$是定义在$S$上的协方差函数。
:::

::: proof
由@thm:gpr-existence可知，存在中心化的高斯过程$X$和$Y$，其协方差分别为$K_1$和$K_2$。我们取它们在乘积空间上相互独立。

1. 过程$\sqrt{a} X_t + \sqrt{b} Y_t$具有协方差$a K_1 + b K_2$。
2. 该过程$X_t Y_t$的均值为$0$。由独立性$\mathbb{E}[X_s Y_s X_t Y_t] = K_1(s, t) K_2(s, t)$，该值有限。
3. 对称性与不等式@eq:gpr-psd对$K_n$的有限多个取值成立，因此可取极限。
4. 这些是$f(t) X_t$与$X_{g(s)}$的协方差。
:::

::: lean prop:gpr-closure
:::

::: example ex:gpr-four-covariances (四种协方差函数)
@fig:gpr-kernels给出了每种协方差函数的路径。

1. 布朗运动在$\min(s, t)$上具有$[0, \infty)$。
2. 设$\lambda > 0$。在$\mathbb{R}$上有$e^{-\lambda |s - t|} = e^{-\lambda s} \min(e^{2 \lambda s}, e^{2 \lambda t}) \, e^{-\lambda t}$。这是第4部分中取$g(t) = e^{2 \lambda t}$和$f(t) = e^{-\lambda t}$的情形。
3. 设$Z$服从标准正态分布。函数$1$是常数过程$Z$的协方差，而$st$是$tZ$的协方差。由第1至第3部分可知，$e^{st} = \sum_k (st)^k / k!$是$\mathbb{R}$上的协方差函数。设$\ell > 0$。则
$$ e^{-(s - t)^2 / (2 \ell^2)} = e^{-s^2/(2\ell^2)} \, e^{st / \ell^2} \, e^{-t^2/(2\ell^2)} $$
由第4部分可知，它也是协方差函数。它称为平方指数协方差，长度为$\ell$。
4. 函数$\cos(2\pi(s - t)) = \cos 2\pi s \cos 2\pi t + \sin 2\pi s \sin 2\pi t$是两个形如$f(s) f(t)$的函数之和。如同第3部分所示，$\exp(\cos(2\pi(s - t))/\ell^2)$是协方差函数。由于$\cos 2x = 1 - 2 \sin^2 x$，故下式也是协方差函数：
$$ \exp\Big( -\frac{2 \sin^2(\pi (s - t))}{\ell^2} \Big) = e^{-1/\ell^2} \exp\Big( \frac{\cos(2\pi(s - t))}{\ell^2} \Big) . $$ {#eq:gpr-periodic}
具有该协方差的中心化高斯过程满足$\operatorname{Var}(X_{t+1} - X_t) = 0$。所以，它在每个时刻都几乎必然具有周期$1$。
:::

::: figure fig:gpr-kernels {fig=p4-gpr-kernels width=1.0 panels=4}
四种协方差函数在$[0, 3]$上的各三条模拟路径：(a) $\min(s, t)$，(b) $e^{-|s - t|}$，(c) 平方指数协方差，取$\ell = \frac12$，(d) 周期协方差，取$\ell = 1$。每个子图使用相同的正态随机数，来自numpy种子$9$。
:::

对于莫纳罗亚数据，用长度较长的平方指数函数表示趋势。用周期函数乘以一个缓慢下降的函数，表示形状会变化的季节。

## 在网格上采样

对于时间$t_1, \ldots, t_n$，写成$K_J = L L^{\mathsf T}$，其中$L$为下三角矩阵。若$Z$的各坐标独立且服从标准正态分布，则$m_J + LZ$服从分布$\mathcal{N}(m_J, K_J)$（@prop:lind-gaussian-linear）。对于正定矩阵，这就是Cholesky分解（@thm:cholesky）。奇异矩阵$K_J$也有这样的分解因子。主元是已知$X_{t_1}, \ldots, X_{t_{j-1}}$时$X_{t_j}$剩下的方差。当它为$0$时，其下方的整列都为$0$。

::: algorithm alg:gpr-sample (在网格上抽样高斯过程)
函数`Factor`接受半正定矩阵。在浮点运算中，零主元会表现为一个小数，通常是负数，因此绝对值不超过容差的主元视为$0$。代价约为$n^3/6$次乘法。

```go file=examples/P4/gaussproc/gaussproc.go region=sample
// Factor returns a lower triangular L with L L^T = K for a symmetric positive
// semidefinite K. A pivot of size at most tol counts as 0 and gives a zero column.
func Factor(K [][]float64, tol float64) ([][]float64, error) {
    L := make([][]float64, len(K))
    for i := range L {
        L[i] = make([]float64, i+1)
        for j := 0; j <= i; j++ {
            s := K[i][j]
            for k := 0; k < j; k++ {
                s -= L[i][k] * L[j][k]
            }
            if i > j && L[j][j] > 0 {
                L[i][j] = s / L[j][j]
            } else if i == j && s > tol {
                L[i][i] = math.Sqrt(s)
            } else if i == j && s < -tol {
                return nil, errors.New("gaussproc: matrix not positive semidefinite")
            }
        }
    }
    return L, nil
}
```
:::

::: lean alg:gpr-sample
:::

平方指数协方差说明了这一点。它具有正定性，但在细密网格上，它后面的主元小于舍入误差。

## 均方意义下的连续性

协方差函数说明了过程的两个取值在平均意义上何时接近。

::: lemma lem:gpr-mean-square (均方连续性)
设$(X_t)$是区间$T$上的中心化过程，满足$\mathbb{E}[X_t^2] < \infty$，协方差为$K$。则
$$ \mathbb{E}[(X_s - X_t)^2] = K(s, s) - 2 K(s, t) + K(t, t) . $$ {#eq:gpr-variogram}
如果$K$在每一点$(t, t)$处连续，则对每个$t$都有：当$s \to t$时，$\mathbb{E}[(X_s - X_t)^2] \to 0$。反之，若对每个$t$都成立，则$K$在$T \times T$上连续。
:::

::: proof
这个公式是平方的展开式，第一个结论由此得出。对于逆命题，设$(s, t) \to (s_0, t_0)$。由柯西-施瓦茨不等式
$$ |K(s, t) - K(s_0, t_0)| \le |\mathbb{E}[X_s (X_t - X_{t_0})]| + |\mathbb{E}[(X_s - X_{s_0}) X_{t_0}]| \to 0 , $$
因为$\mathbb{E}[X_s^2]$在$s_0$附近保持有界。
:::

::: lean lem:gpr-mean-square
:::

这是关于两个时刻的陈述，不是关于路径的陈述。由@prop:kext-continuous-not-measurable可知，在$[0, 1]$上存在两个协方差为$\min(s, t)$的过程，第一个过程的所有路径都连续，而第二个过程没有连续路径。对每个$K$都是如此。设$U$在$[0, 1]$上服从均匀分布，且与$X$独立。如果把$X_t$改为$X_t + \mathbf{1}\{t = U\}$，那么固定时刻的取值几乎必然不变，但连续路径会变成不连续路径。所以，任何关于$K$的条件都不能迫使每个过程都有连续路径。真正的问题是：是否存在某个具有该协方差的过程，其路径连续？第10章给出了一个判据；本章中，我们从布朗运动中取连续路径。

::: check chk:gpr-covariance
1. $K(s, t) = |s - t|$是定义在$\mathbb{R}$上的协方差函数吗？
2. 对于哪些两两不同的时间集合，由$\min(s, t)$构成的矩阵可逆？
3. 哪个过程对所有$s, t$都具有协方差函数$K(s, t) = 1$？
:::
