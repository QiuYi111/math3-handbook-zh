---
title: 练习
---

::: exercise exr:rvd-cube {level=1}
设$U$在立方体$[-1, 1]^n$中服从均匀分布，其坐标在$[-1, 1]$上相互独立且服从均匀分布。

1. 计算$\mathbb{E} \lvert U \rvert^2$，并找出使$sU$为各向同性的数$s > 0$。
2. 比较$sU$的长度与立方体一个角的长度$[-s, s]^n$。当$n$很大时，几乎全部体积位于何处？
:::

::: exercise exr:rvd-diagonal {level=1}
设 $d = (1, 1, \ldots, 1) \in \mathbb{R}^n$。

1. 计算向量$d$与标准基中向量$e_1$在$n = 10^4$中的夹角。
2. 证明：不存在非零向量，使其与所有$e_i$的夹角的余弦的绝对值都小于$1/\sqrt n$。
:::

::: exercise exr:rvd-three-points {level=1}
设$X$在平面上的三个点$a_1, a_2, a_3$上均匀分布。

1. 设 $a_1 + a_2 + a_3 = 0$。证明：$X$ 是各向同性的，当且仅当这些点是半径为 $\sqrt2$ 的圆上等边三角形的顶点。提示：使用列为 $(a_i, 1)/\sqrt3$ 的 $3 \times 3$ 矩阵。
2. 证明：平面上均值为 $0$ 的两点分布不是各向同性的。找出另一个均值的、支撑在两点上的各向同性分布。
:::

::: exercise exr:rvd-sum-isotropic {level=1}
设$X$和$Y$在$\mathbb{R}^n$中相互独立且各向同性，具有均值$\mu$和$\nu$。

1. 计算 $\mathbb{E}[(X + Y)(X + Y)^{\mathsf T}]$。
2. 假设 $\mu = 0$。对于哪些 $s > 0$，$s(X + Y)$是各向同性的？
3. 求在维度$1$中，使得$X + Y$本身是各向同性的$X$和$Y$。
:::

::: exercise exr:rvd-isotropic-proof {level=2}
证明@prop:rvd-isotropic的三个部分。第一部分使用对称矩阵的公式$4 x^{\mathsf T} \Sigma y = (x + y)^{\mathsf T} \Sigma (x + y) - (x - y)^{\mathsf T} \Sigma (x - y)$。
:::

::: exercise exr:rvd-whitening {level=2}
设随机向量$X$在$\mathbb{R}^n$中，其矩阵$\Sigma = \mathbb{E}[X X^{\mathsf T}]$可逆。

1. 设$A$为实$n \times n$矩阵。证明$AX$是各向同性的，当且仅当存在正交矩阵$Q$，使得$A = Q \Sigma^{-1/2}$。
2. 设 $n = 2$，$\delta = \sqrt{\det \Sigma}$，$\tau = \sqrt{\operatorname{tr} \Sigma + 2 \delta}$。利用凯莱–哈密顿定理证明 $\Sigma^{1/2} = (\Sigma + \delta I) / \tau$。
3. 计算矩阵@fig:rvd-isotropic的$\Sigma^{-1/2}$。
:::

::: exercise exr:rvd-variance-half {level=2}
1. 利用$\log \Gamma$的凸性可证明$(\mathbb{E} \lvert g \rvert)^2 \ge n - 1$对$n \ge 2$成立。因此$\operatorname{Var} \lvert g \rvert \le 1$在每维都成立。
2. 证明：对 $a \ge 0$，有$\big\lvert \sqrt a - 1 - \frac{a - 1}{2} + \frac{(a-1)^2}{8} \big\rvert \le \frac12 \lvert a - 1 \rvert^3$。提示：令$a = z^2$，并分出因式$(z - 1)^3$。
3. 设 $a = \lvert g \rvert^2 / n$。证明 $\mathbb{E}[(a - 1)^2] = \frac2n$ 和 $\mathbb{E}[(a - 1)^4] = \frac{12 n^2 + 48 n}{n^4}$。由此推出 $\operatorname{Var} \lvert g \rvert \to \frac12$。
:::

::: exercise exr:rvd-archimedes {level=2}
设$\theta$在$\mathbb{R}^3$中的球面$S^2$上服从均匀分布。

1. 证明$\theta_1$在$[-1, 1]$上是均匀的。由此可得，两个平行平面与球面相交，且两平面之间的距离为$h$时，它们之间的球面部分的面积为$2 \pi h$，无论这两个平面的位置如何。
2. 地球表面积中，位于南纬$30$度到北纬$30$度之间的部分占多少？将地球视为一个球体。
3. 对于哪些$n$，$\theta_1$的分布集中在$[-1, 1]$的两端，而不是中间？这里$S^{n-1}$表示其取值空间。
:::

::: exercise exr:rvd-two-random {level=2}
设$\theta$和$\theta'$相互独立，且在$S^{n-1}$上均匀分布。

1. 证明 $\mathbb{E} \langle \theta, \theta' \rangle^2 = \frac1n$。
2. 设 $n \ge 3$。证明 $\frac{1}{2 \sqrt n} < \lvert \langle \theta, \theta' \rangle \rvert < \frac{2}{\sqrt n}$以至少 $0.35$的概率成立。
3. 当$n = 2$时，密度@eq:rvd-one-coordinate不被$c_n$界定。为什么？计算$\mathbb{P}\big( \lvert \langle \theta, \theta' \rangle \rvert \le \frac{1}{2 \sqrt2} \big)$。
:::

::: exercise exr:rvd-basis-norm {level=3}
设$X = \sqrt n \, e_J$为@ex:rvd-basis的随机向量。

1. 证明 $\lVert X \rVert_{\psi_2} = \sqrt{n / \log(n + 1)}$。提示：对于固定的 $s$，$\exp(\langle X, x \rangle^2/s^2)$的均值是 $(x_1^2, \ldots, x_n^2)$的凸函数。
2. 将结果与@eq:rvd-few-points为$N = n$个点所提供的$K$的下界进行比较。
3. 在$2n$个点上构造一个均值为$0$、范数与前者相同、且各向同性的分布。
:::

::: exercise exr:rvd-small-ball {level=3}
设$X_1, \ldots, X_n$相互独立，且每个$X_i$的密度不超过$M$。

1. 证明：对 $\lambda > 0$，有 $\mathbb{E} e^{-\lambda X_i^2} \le M \sqrt{\pi / \lambda}$。
2. 证明：对一切 $\mathbb{P}(\lvert X \rvert \le t \sqrt n) \le (C M t)^n$，有 $t > 0$，其中 $C = \sqrt{2 \pi e}$。将$t = 0.1$时的结果与标准高斯向量比较，并结合@eq:rvd-norm-tail的界进行对照。
3. 用@ex:rvd-sparse证明需要有界密度。
:::

::: exercise exr:rvd-ball {level=3}
设$U$在$\mathbb{R}^n$的单位球内均匀分布，且$X = \sqrt{n + 2} \; U$。

1. 证明$X$是各向同性的。
2. 证明：对每个$n$，有$\lVert X \rVert_{\psi_2} \le \sqrt8$。提示：使用@alg:rvd-sphere和@thm:rvd-sphere。
:::

::: exercise exr:rvd-five-cycle {level=3}
设图是具有$5$个顶点的环，边权为$1$。

1. 对 $k = 0, \ldots, 4$，设 $u_k = (\cos \frac{4 \pi k}{5}, \sin \frac{4 \pi k}{5})$。计算这些向量的边和，见 @eq:rvd-cut。
2. 证明这是最大值 $M_v$。提示：用邻接矩阵写出边上的和 $\sum \langle u_i, u_j \rangle$，并使用其最小特征值 $2 \cos \frac{4\pi}{5}$。
3. 计算随机取整切割的平均值、最大切割$M$，以及两者与$M_v$的比值。证明取整几乎必然找到最大切割。
:::

::: exercise exr:rvd-psd-grothendieck {level=3}
设$A = (a_{ij})$是半正定$N \times N$矩阵，且对一切$s \in \{-1, 1\}^N$，有$\sum a_{ij} s_i s_j \le 1$。

1. 设$B$为另一个半正定$N \times N$矩阵。证明$\sum a_{ij} b_{ij} \ge 0$。
2. 证明对所有单位向量$u_1, \ldots, u_N$，有$\sum a_{ij} \langle u_i, u_j \rangle \le \frac\pi2$。提示：反正弦函数有一个各项为正的幂级数；使用@eq:rvd-tensor-power。
3. 对$\big\lvert \sum a_{ij} \langle u_i, v_j \rangle \big\rvert$用两组单位向量证明相同的界。
:::

::: exercise exr:rvd-frame {level=3}
设 $u_1, \ldots, u_N \in \mathbb{R}^n$，满足$\sum u_i u_i^{\mathsf T} = A I_n$，其中 $A > 0$。

1. 写出一个公式，用数字$\langle x, u_i \rangle$表示$x$，并证明$N \ge n$。
2. 这些数值存在测量误差：$b_i = \langle x, u_i \rangle + z_i$具有独立的$z_i$，其均值为$0$，方差为$\sigma^2$。将$b_i$代入你的公式，并计算平方误差的均值。这对单位向量$u_i$意味着什么？
3. 数字$\langle x, u_j \rangle$丢失了。证明$\lvert u_j \rvert^2 \le A$，且其他数字确定$x$当且仅当$\lvert u_j \rvert^2 < A$。
:::

::: exercise exr:rvd-total-variation {level=4 source=diaconisfreedman1987}
设$f_n$为$\sqrt n \, \theta$的前$k$个坐标的密度，$\varphi_k$为$\mathbb{R}^k$中标准高斯向量的密度。本题证明$\int \lvert f_n - \varphi_k \rvert \, dx \le 40k/n$对$1 \le k < n$成立。

1. 证明只需考虑$n \ge 20 k$，且积分至多为$2 (\sup f_n / \varphi_k - 1)$。
2. 对 $0 \le s < n$，设 $h(s) = \frac{n - k - 2}{2} \log(1 - \frac sn) + \frac s2$，其中$s_0 = k + 2$。证明$h$在$s_0$处取得最大值，并且当$0 \le s \le \frac n2$时，$h(s) - h(s_0) \ge - \frac{(s - s_0)^2}{n}$。
3. 设$S = \lvert x \rvert^2$，且其分布为$\varphi_k$。证明$\sup f_n / \varphi_k = 1 / \mathbb{E} e^{h(S) - h(s_0)}$，其中当$s \ge n$时$e^{h(s)} = 0$。最后应用$\mathbb{E}[(S - k - 2)^2] = 2k + 4$和切比雪夫不等式。
4. 设$X_1, X_2, \ldots$为一个序列，其中每个向量$(X_1, \ldots, X_n)$的分布具有旋转不变性。利用该界来描述$(X_1, \ldots, X_k)$的分布，并与论文中的结果进行比较。
:::

::: exercise exr:rvd-greedy {level=2 compute=true}
函数`Greedy`位于`examples/P8/vectors/`中，逐个抽取单位向量。若某向量与所有已保留向量的内积的绝对值小于$\varepsilon$，就保留它。

1. 取$n = 50$和$\varepsilon = 0.3$，分别以$1{,}000$、$10{,}000$和$100{,}000$次尝试运行该函数。保留向量的数量如何增长？
2. 比较这些数与@prop:rvd-almost-orthogonal。其证明在哪一部分损失最大？
3. 在维度 $1$ 中，最多只能保留一个向量，解释原因；猜测在 $n = 50$ 和 $\varepsilon = 0.1$ 中会发生什么，并验证这个猜测。
:::

::: exercise exr:rvd-lean-trace {level=2 lean=true}
在 Lean 中证明@prop:rvd-isotropic的第 2 部分。假设`hiso`表示二阶矩矩阵是单位矩阵。有用的名称有`EuclideanSpace.real_norm_sq_eq`、`integral_finsetSum`和`Matrix.trace_one`。

```lean
open MeasureTheory

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {P : Measure Ω} {n : ℕ}
    {X : Ω → EuclideanSpace ℝ (Fin n)}
    (hint : ∀ i, Integrable (fun ω ↦ X ω i * X ω i) P)
    (hiso : (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) = (1 : Matrix (Fin n) (Fin n) ℝ)) :
    ∫ ω, ‖X ω‖ ^ 2 ∂P = n := by
  sorry
```
:::

## 交谈

- **教一位同学。** 解释为什么在维度 $1{,}000$ 的高斯向量的长度几乎恒定，尽管每个坐标都是随机的，且密度在原点处最大。
- **讨论。** 一个程序用$500$个测量值的欧几里得距离来比较人们。什么情况下@thm:rvd-norm会说这种距离不含信息？真实数据会违反哪条假设？
- **项目。** 对$20$个顶点的图，寻找@eq:rvd-cut中的向量取值：逐个把$u_i$移到最佳位置。用$100$个高斯向量对结果取整，并把得到的最佳切割与完整搜索得到的最大切割比较。
