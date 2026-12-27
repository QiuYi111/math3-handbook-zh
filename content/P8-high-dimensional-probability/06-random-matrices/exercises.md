---
title: 练习
---

::: exercise exr:rmn-interval {level=1}
设 $T = [0, 1]$ 和 $\varepsilon = \frac{1}{10}$。计算 $P(T, 2 \varepsilon)$、$N(T, \varepsilon)$ 和 $P(T, \varepsilon)$，并将其与 @eq:rmn-packing 比较。半径为 $\frac{1}{10}$ 的闭球需要多少个？
:::

::: exercise exr:rmn-row {level=1}
设 $m = 1$，使得 $A$ 是 $X^{\mathsf T}$ 在 $\mathbb{R}^n$ 中的一个等距行 $\lVert X \rVert_{\psi_2} \le K$。$s_1(A)$ 和 $s_n(A)$ 是什么？@thm:rmn-two-sided 对 $\lvert X \rvert$ 说了什么，如果坐标是独立的，@thm:rvd-norm 又说了什么？
:::

::: exercise exr:rmn-diagonal {level=1}
设$D$为一个$n \times n$对角矩阵。

1. 对角线上的元素是独立的随机符号。计算 $\lVert D \rVert$ 并与 @eq:rmn-upper 比较。
2. 对角线上的元素服从独立分布，其概率规律为$N(0, 1)$。$\lVert D \rVert$属于几阶？使用@prop:sgv-gaussian-maximum。
:::

::: exercise exr:rmn-equality {level=1}
1. 找出一个含两个点的集合$T$和一个$\varepsilon$，使得$P(T, 2 \varepsilon) = N(T, \varepsilon) = P(T, \varepsilon) = 2$。
2. 找出一个含三个点的集合$T$和一个$\varepsilon$，使得$P(T, 2 \varepsilon) = 1$且$N(T, \varepsilon) = 3$。
:::

::: exercise exr:rmn-packing {level=2}
证明@prop:rmn-packing。考虑一个数是$\infty$的情况。
:::

::: exercise exr:rmn-net-norm {level=2}
证明@lem:rmn-net-norm的两个部分。
:::

::: exercise exr:rmn-cube {level=2}
设 $T = \{0, 1\}^n$，其汉明距离为 $d_H$，且 $V(n, r) = \sum_{j \le r} \binom nj$。

1. 证明$\frac{2^n}{V(n, r)} \le P(T, d_H, r + 1)$和$P(T, d_H, 2s + 1) \le \frac{2^n}{V(n, s)}$对整数$r, s \ge 0$成立。
2. 用@thm:hoeffding证明：$T$至少有$e^{n/8}$个点，且两两距离都大于$n/4$。
:::

::: exercise exr:rmn-symmetric {level=2}
设$S$是对称的随机$n \times n$矩阵。它对角线及对角线上方的元素相互独立，均值为$0$，且满足$\lVert S_{ij} \rVert_{\psi_2} \le K$。证明：对任意$t \ge 0$，$\lVert S \rVert \le 9K (\sqrt n + t)$以至少$1 - 2e^{-t^2}$的概率成立。
:::

::: exercise exr:rmn-decoupling {level=2}
证明 @lem:rmn-decoupling。

1. 设$\delta_1, \ldots, \delta_n$与$X$相互独立，且彼此独立，取$0$和$1$时的概率均为$\frac12$。证明$\langle X, BX \rangle$是$4 \sum_{i,j} \delta_i (1 - \delta_j) b_{ij} X_i X_j$关于$\delta$的期望，并应用詹森不等式。
2. 可得存在一个集合$I$，其具有$\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E} F\big( 4 \sum_{i \in I, j \notin I} b_{ij} X_i X_j' \big)$。
3. 证明$4 \langle X, BX' \rangle$中的其他项具有条件期望$0$，并再次使用詹森不等式。
:::

::: exercise exr:rmn-mean-norm {level=2}
设$A$如@thm:rmn-upper中所述。证明$\mathbb{E} \lVert A \rVert \le 12K(\sqrt m + \sqrt n)$。提示：当$Z \ge 0$且$a \ge 0$时，$\mathbb{E} Z \le a + \int_a^\infty \mathbb{P}(Z > u) \, du$。
:::

::: exercise exr:rmn-lower {level=3}
设$G$为一个$m \times n$矩阵，其元素独立服从分布$N(0, 1)$。

1. 证明$\mathbb{E} \lVert G \rVert \ge \frac{1}{\sqrt{2\pi}} (\sqrt m + \sqrt n)$。提示：当$z \in \mathbb{R}^m$时，有$\sqrt m \, \lvert z \rvert \ge \sum_i \lvert z_i \rvert$。
2. 设$G_1$为第一行，且$x = G_1/\lvert G_1 \rvert$。求$\lvert Gx \rvert^2$的分布，并推出$\mathbb{E} \lVert G \rVert^2 \ge m + n - 1$。
:::

::: exercise exr:rmn-distance {level=3}
证明@cor:rmn-distance。按@thm:rmn-two-sided证明中的方法处理平方根。
:::

::: exercise exr:rmn-low-rank {level=3}
设 $1 \le r \le \min(m, n)$，设 $R_r$为实数$m \times n$矩阵$X$的秩至多为$r$且满足$\lVert X \rVert_F \le 1$的集合。证明对于$0 < \varepsilon \le 1$
$$ N(R_r, \lVert \cdot \rVert_F, \varepsilon) \le \Big( \frac5\varepsilon \Big)^{(m + n) r} . $$
提示：用$\lVert Y \rVert_F \le 1$和$Z^{\mathsf T} Z = I_r$写出$X = Y Z^{\mathsf T}$。
:::

::: exercise exr:rmn-density {level=3}
设$G$如@thm:rmn-smallest和$R = \lvert G^{-1} e_1 \rvert$所示。

1. 求$1/R$的密度和$R$的密度。
2. 证明$G^{-1} e_1 / R$在$S^{n-1}$上是均匀的，并且与$R$独立。提示：对于一个正交的$U$，$G$和$GU$具有相同的分布。
3. 用$\lVert G^{-1} \rVert_F^2 = \sum_i \lvert G^{-1} e_i \rvert^2$和并集界来估计$\mathbb{P}(s_n(G) \le \varepsilon/\sqrt n)$。利用@thm:rmn-smallest的证明中的随机方向，能得到什么？
:::

::: exercise exr:rmn-three-groups {level=3}
设$n$个人分成三组，每组$n/3$人，在每个组内的连接概率是$p$，在每个组之间的连接概率是$q < p$。对角线上也是这样，这些都在表$A$中。设$\bar A = \mathbb{E} A$。

1. 求$\bar A$的特征值。为什么@thm:rmn-davis-kahan不能用于第二个特征值？
2. 设$E = A - \bar A$，设$h = n(p - q)/3$，且假设$\lVert E \rVert \le h/2$。设$Y$为$n \times 3$矩阵，其列向量是$A$对应三个最大特征值的正交归一化特征向量，$\Pi$为$\bar A$的像空间上的投影。证明$\lVert Y - \Pi Y \rVert \le 2 \lVert E \rVert / h$。
3. 证明$\sqrt n \, \Pi Y$的行在组内是常数，且不同组的行之间距离至少为$2$，若$\lVert E \rVert \le h/4$成立。在$\sqrt n \, \Pi Y$中，有多少行的$\sqrt n \, Y$与所在组的行之间的距离大于$\frac12$？
:::

::: exercise exr:rmn-komlos {level=4 source=komlos1967}
设$A$是元素为独立随机符号的$n \times n$矩阵，且设$L = \lceil \log n \rceil$。证明：当$n \to \infty$时，$\mathbb{P}(A \text{ is singular}) \to 0$。

1. 在$\mathbb{R}^n$的$k$维子空间中，最多有$2^k$个符号向量。将这一点用于前$n - L$行。
2. 设$a \in \mathbb{R}^n$至少有$k \ge 1$个非零坐标。证明某行与$a$正交的概率至多为$\binom{k}{\lfloor k/2 \rfloor} 2^{-k}$。
3. 证明：一个非零向量，其非零坐标数少于$n/20$，与前$n - L$行正交的概率趋近于$1$。
:::

::: exercise exr:rmn-errors {level=2 compute=true}
函数`Network`在`examples/P8/matrices/`中生成一个包含两组共$n/2$人的表格，`Errors`统计第二特征向量将人分错组的人数。

1. 取$n = 400$和$p + q = 0.4$。对每种参数分别计算$20$个表中$p - q = 0.20, 0.16, 0.12, 0.08$和$0.04$的平均错误数。
2. 将$\bar A$的第二个特征值$n(p-q)/2$与噪声的范数进行比较，此处噪声的范数约为$2 \sqrt{n \cdot 0.2 \cdot 0.8} = 16$。该方法在何处失效？
:::

::: exercise exr:rmn-lean-net {level=2 lean=true}
在 Lean 中证明@eq:rmn-net-symmetric的主要步骤。假设`hS`给出一个单位向量，使该二次型在这个向量处的绝对值为$\lVert S \rVert$。对于有限维空间上非$\{0\}$的对称$S$，这样的向量存在。

```lean
open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (S : E →L[ℝ] E) (N : Set E) (ε M : ℝ) (hε : ε < 1 / 2)
    (hS : ∃ x, ‖x‖ = 1 ∧ |⟪S x, x⟫_ℝ| = ‖S‖)
    (hN : ∀ x, ‖x‖ = 1 → ∃ y ∈ N, ‖y‖ = 1 ∧ ‖x - y‖ ≤ ε)
    (hM : ∀ y ∈ N, |⟪S y, y⟫_ℝ| ≤ M) :
    ‖S‖ ≤ M / (1 - 2 * ε) := by
  sorry
```
:::

## 谈谈它

- **教一位同学。** 一个方向上的上界并不构成范数的上界。有限个方向加上尾部修正可以解决这个问题。
- **讨论。** 一家公司用联系表的第二特征向量把用户分成两组。在真实数据中，@thm:rmn-communities的哪些假设可能不成立？如果没有分组，该方法会返回什么？
- **项目。** 对$n$从$2$到$12$，画出$n \times n$矩阵的符号，并统计奇异矩阵的个数。把这个比例与两行或两列相等或相反的概率相比较。
