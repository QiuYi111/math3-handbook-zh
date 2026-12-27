---
title: 练习
---

::: exercise exr:tcd-by-hand {level=1}
设$x = (1, 1, 1)$，$A = \{(0, 1, 1), (1, 0, 1)\}$在$\{0, 1\}^3$中。

1. 求$d_H(x, A)$、差模式以及$d_T(x, A)$。
2. 哪些价格在@eq:tcd-convex-distance中达到上确界？
3. 把点$(1, 1, 0)$加入$A$。现在的凸距离是多少？
:::

::: exercise exr:tcd-one-point-set {level=1}
设$X$在$\{1, \ldots, m\}^n$上均匀分布，其中$m \ge 2$，并设$A = \{y\}$。计算$\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4}$。验证它小于$1$。
:::

::: exercise exr:tcd-maximum {level=1}
1. $f(x) = \max_i x_i$在$[0, 1]^n$上是凸函数吗？它是$1$-利普希茨的吗？
2. @thm:tcd-convex给出了怎样的界？对哪些$t$，这个界有实际意义？
:::

::: exercise exr:tcd-hamming {level=1}
1. 设$S = \{0, 1\}^n$和$x = 0$。对恰有一个$1$的点构成的集合$A$，求$d_H(x, A)$和$d_T(x, A)$。与@eq:tcd-compare比较。
2. 设$A \ne \emptyset$是紧集。由@thm:tcd-talagrand推出：对$s \ge 0$有$\mathbb{P}(A) \, \mathbb{P}(d_H(X, A) \ge s) \le e^{-s^2/(4n)}$。
:::

::: exercise exr:tcd-hull {level=2}
证明 @prop:tcd-hull。

1. 证明$V(x, A)$是紧凸集，因此最小值存在。
2. 设$v \in V(x, A)$，并设$\alpha$在@eq:tcd-convex-distance中取值。证明$\min_{u \in U(x, A)} \langle \alpha, u \rangle \le \lvert v \rvert$。
3. 设$v \ne 0$是$V(x, A)$中离$0$最近的点。用@thm:lsp-projection证明对一切$u \in V(x, A)$有$\langle v, u \rangle \ge \lvert v \rvert^2$，并完成证明。当$v = 0$时会发生什么？
:::

::: exercise exr:tcd-exponent {level=2}
证明 @lem:tcd-exponent。

1. 对固定的$r$，求使$-\lambda \log r + \frac14 (1 - \lambda)^2$最小的$\lambda \in [0, 1]$。
2. 证明@eq:tcd-exponent在$r \le e^{-1/2}$时成立。
3. 设$r = e^{-y}$，其中$0 \le y \le \frac12$。证明$g(y) \ge 0$在$g(y) = \log(2 - e^{-y}) - y + y^2$时成立，且$g(0) = g'(0) = 0$、$g'' \ge 0$。
:::

::: exercise exr:tcd-mean {level=2}
设$Y = f(X)$如@thm:tcd-convex中所示。

1. 证明 $\lvert \mathbb{E}Y - Mf \rvert \le \int_0^\infty \min(1, 4e^{-t^2/4}) \, dt < 3.21$。
2. 证明对$u \ge 0$有$\min(1, 4e^{-u}) \le 2e^{-u/2}$。由@lem:cms-median-mean推出：对$t \ge 0$有$\mathbb{P}(\lvert Y - \mathbb{E}Y \rvert \ge t) \le 2e^{-t^2/96}$。
:::

::: exercise exr:tcd-eigenvalue {level=2}
设$R$是随机的对称$n \times n$矩阵。满足$i \le j$的元素$r_{ij}$相互独立，且都取值于$[-K, K]$，其中$K > 0$。设$\lambda_1 \ge \cdots \ge \lambda_n$是它的特征值。

1. 证明$\lambda_1$是关于元素$r_{ij}$（$i \le j$）的凸函数，并且是$\sqrt2$-利普希茨的。
2. 设$M$是$\lambda_1$的中位数。证明对$t \ge 0$有$\mathbb{P}(\lvert \lambda_1 - M \rvert \ge t) \le 4e^{-t^2/(32K^2)}$。
:::

::: exercise exr:tcd-measurable {level=2}
证明@lem:tcd-measurable。设$x^{(k)} \to x$在$S$中，且对一切$k$有$d_T(x^{(k)}, A) \le a$。

1. 证明可以选取一个子列，使得集合$U = U(x^{(k)}, A)$对所有$k$都相同。
2. 设$u \in U$。找一个$y \in A$，使得对一切$i$有$h(x, y)_i \le u_i$。提示：选取$y^{(k)} \in A$，使$h(x^{(k)}, y^{(k)}) = u$成立，再利用紧性。
3. 推出$d_T(x, A) \le a$。
:::

::: exercise exr:tcd-squares {level=3}
证明 @lem:tcd-squares。

1. 设$D$是以$P$到$Q$为斜边的直角三角形，设$p \in D$。证明$\lvert P - p \rvert^2 + \lvert p - Q \rvert^2 \le \lvert P - Q \rvert^2$。
2. 设$D$是以$P$到$Q$为斜边、长度为$c$的等腰直角三角形。证明：对$D$中的有限个点，存在一条从$P$到$Q$且经过所有这些点的路径，其各步长度平方之和不超过$c^2$。提示：在直角顶点$R$处作高线，将$D$分成两个三角形，连接一条从$P$到$R$的路径和一条从$R$到$Q$的路径，并去掉点$R$。
3. 沿对角线剪切正方形，并证明引理。
:::

::: exercise exr:tcd-bins {level=3}
一个箱子的总容量为$1$。设$B(x)$是容纳$n$件重量为$x_1, \ldots, x_n \in [0, b]$的物品所需的最少箱子数，其中$0 < b \le 1$。

1. 证明总重量为$w$的物品可以装入至多$2w + 1$个箱子。
2. 证明对一切$x, y \in [0, b]^n$有$B(x) \le B(y) + 1 + 2 \sum_i x_i \mathbf{1}_{x_i \ne y_i}$。
3. 设$X_1, \ldots, X_n$相互独立，且都在$[0, b]$中取值，设$M$是$B(X)$的中位数。证明对$t > 0$有$\mathbb{P}(\lvert B(X) - M \rvert \ge 1 + t) \le 4 e^{-t^2/(16b^2n)}$。
:::

::: exercise exr:tcd-tour-mean {level=3}
证明 @prop:tcd-tour-mean。

1. 由@lem:tcd-squares推出$T(x) \le 2\sqrt N$。
2. 设$X_1, \ldots, X_N$相互独立且都服从均匀分布，其中$N \ge 2$，设$D_i$是$X_i$到最近的其他点的距离。证明对$0 \le r \le \pi^{-1/2}$有$\mathbb{P}(D_i \ge r) \ge (1 - \pi r^2)^{N-1}$，且$T(X) \ge \sum_i D_i$。
3. 证明$\mathbb{E}D_i \ge \frac1{2 \sqrt N}$。提示：对$J_k = \int_0^{\pi/2} \cos^k\varphi \, d\varphi$，有$J_{k-1}J_k = \frac\pi{2k}$。
:::

::: exercise exr:tcd-lower-tail {level=3}
@thm:tcd-convex的下尾界在哪里用到了凸性？

1. 在下尾界证明中，两个集合中哪一个是凸集？证明该定理对每个$1$-利普希茨函数$f$成立，只要所有集合$\{ f \le a \}$都是凸集。
2. 设$n$为偶数，设$X$在$\{0, 1\}^n$上均匀分布，并设$A$是@sec:tcd-opening所构成的集合。函数$f(x) = -d(x, A)$在$[0, 1]^n$上是$1$-利普希茨的。证明当$n \to \infty$时$\mathbb{P}(f(X) \le Mf - n^{1/4})$不趋于$0$。证明中哪一步失效了？
:::

::: exercise exr:tcd-banach {level=3}
设$Z = \lVert \sum \varepsilon_i v_i \rVert$和$\sigma > 0$如@cor:tcd-banach所述。

1. 证明$\sigma$是有限的，并且$g(x) = \lVert \sum x_i v_i \rVert$在$[-1, 1]^n$上的利普希茨常数为$\sigma$。证明@cor:tcd-banach。
2. 证明$g$的利普希茨常数不能更小。
3. 证明 $\mathbb{E}Z^2 - (\mathbb{E}Z)^2 \le 64\sigma^2$。
:::

::: exercise exr:tcd-constant {level=3}
设$\kappa > \frac14$。证明存在某个乘积和某个集合$A$，使$\mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} \le 1$不成立。左边随$\kappa$增大而变大，因此取$\kappa < \frac12$。

选取$p \in (0, 1)$，使$\kappa' = \kappa(1 - p) > \frac14$。设$X_1, \ldots, X_n$是相互独立的比特，每个取$1$的概率为$p$。设$s_n = \sqrt{np(1-p)}$和$a, b > 0$，并设$A$为$\{0, 1\}^n$中至多有$np - as_n$个 1 的点构成的集合。

1. 设$n$很大，并设$x$至少有$np + bs_n$个 1。用@eq:tcd-levels证明$d_T(x, A)^2 \ge \frac{(a + b)^2s_n^2}{np + bs_n}$。
2. 证明 $\liminf_{n \to \infty} \mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} \ge \Phi(-a) \, \Phi(-b) \, e^{\kappa'(a + b)^2}$。
3. 取$b = \frac{2\kappa'a}{1 - 2\kappa'}$，令$a \to \infty$。
:::

::: exercise exr:tcd-passage {level=4 source=kesten1993}
为晶格$\mathbb{Z}^d$的邻接点之间的边编号$d \ge 2$，并独立地给每条边$k$赋一个随机时间$X_k \in [0, 1]$。路径的时间是其各边时间之和。首次到达时间$T_n$是从$0$到$(n, 0, \ldots, 0)$的所有路径时间的下确界。该方法的来源是 [@talagrand1995]。

1. 设 $X_k \ge \delta > 0$ 对所有 $k$ 成立。证明存在一条最短时间路径，且该路径至多有 $n/\delta$ 条边。因此 $T_n$ 仅依赖于有限条边。
2. 设路径$\pi(x)$在取值$x$时耗时最少。证明当$-T_n$满足@eq:tcd-weights且$\alpha_k(x) = 1$成立时，对$k \in \pi(x)$成立；否则对$0$成立。证明对于中位数$M$和$t \ge 0$成立$\mathbb{P}(\lvert T_n - M \rvert \ge t) \le 4e^{-\delta t^2/(4n)}$。
:::

::: exercise exr:tcd-random-set {level=2 compute=true}
设$A$是$\{0, 1\}^{10}$中由$m$个随机点构成的集合，其中$m = 10$、$50$、$100$和$300$。

1. 对所有$1{,}024$个点$x$按@alg:tcd-least-norm计算$d_T(x, A)$。求最大的凸距离和最大的汉明距离。
2. 计算$\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4}$在均匀分布下的值。再对取值为$1$的概率为$\frac1{10}$的独立比特计算。
3. 将乘积与$1$以及$\mathbb{P}(A)$进行比较。
:::

::: exercise exr:tcd-lean-patterns {level=2 lean=true}
用 Lean 证明：$x$与$y$之差的平方长度等于$d_H(x, y)$，并且不存在满足$\sum \alpha_i^2 = 1$的价格$\alpha$，使得$\{y\}$比$\sqrt{d_H(x, y)}$更贵。这两点合起来就是@ex:tcd-one-point。有用的名称有`hammingDist`、`Finset.card_filter`和`Finset.sum_mul_sq_le_sq_mul_sq`。

```lean
theorem pattern_sq {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) :
    ∑ i, (if x i ≠ y i then (1 : ℝ) else 0) ^ 2 = hammingDist x y := by
  sorry

example {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) (α : Fin n → ℝ)
    (h : ∑ i, α i ^ 2 = 1) :
    (∑ i, α i * if x i ≠ y i then (1 : ℝ) else 0) ^ 2 ≤ hammingDist x y := by
  sorry
```
:::

## 谈谈它

- **教一位同学。** 把凸距离解释为一个游戏：一名玩家设定价格，另一名玩家从$A$中选一个点。按@ex:tcd-two-points玩这个游戏。
- **讨论。** 对配送服务来说，@thm:tcd-tour的哪些假设成立？
- **项目。** 求@eq:tcd-weights中那样的权重，用于计算最长公共子序列的长度，并将该界与模拟结果进行比较。
