---
title: 练习
---

::: exercise exr:gcp-segment {level=1}
设 $x, y \in \mathbb{R}^n$，设 $T$为从 $x$到 $y$的线段。计算 $w(T)$。若 $T$仅包含两个端点，会发生什么变化？
:::

::: exercise exr:gcp-opposite {level=1}
计算 $w(\{x, -x\})$ 和 $\mathbb{E} \sup_{t \in \{x, -x\}} \lvert \langle g, t \rangle \rvert$。
:::

::: exercise exr:gcp-two {level=1}
证明 $\max(a, b) = \frac12(a + b) + \frac12 \lvert a - b \rvert$，并用它计算 $\mathbb{E} \max(g_1, g_2)$。
:::

::: exercise exr:gcp-sum {level=1}
1. 证明对于非空$S, T \subseteq \mathbb{R}^n$，有$w(S + T) = w(S) + w(T)$。
2. 设 $v_1, \ldots, v_k \in \mathbb{R}^n$。计算 $\{ \sum_i b_i v_i : -1 \le b_i \le 1 \}$ 的宽度。哪个 $v_i$ 给出立方体？
:::

::: exercise exr:gcp-parts {level=2}
证明 @lem:gcp-parts。

1. 证明$n = 1$且$\Sigma = 1$时有$\mathbb{E} g f(g) = \mathbb{E} f'(g)$。
2. 证明标准高斯向量$g$在$\mathbb{R}^n$中时，$\mathbb{E} g_i f(g) = \mathbb{E} \, \partial_i f(g)$成立。
3. 将$X$写成依分布的$Ag$，其中$A = \Sigma^{1/2}$，并把第2部分应用于$z \mapsto f(Az)$。
:::

::: exercise exr:gcp-mean-length {level=2}
设$a_k = \mathbb{E} \lvert g^{(k)} \rvert$。我们要证明$\sqrt k - a_k$递减。

1. 证明当@eq:rvd-mean-length时$a_k a_{k+1} = k$成立，并且$\sqrt{k-1} \le a_k \le \sqrt k$成立。
2. 设$b_k = k - \frac12 + \frac1{8k-4}$。证明$b_k b_{k+1} = k^2 + \frac9{64k^2 - 16}$。利用$q_k = a_k^2/b_k$和乘积$q_k q_{k+1}$证明$q_k < q_{k+2}$，再证明$a_k^2 < b_k$。
3. 证明当$k \ge 3$时$a_{k+1} - a_k > \sqrt{k+1} - \sqrt k$成立。用数字检验$k = 1$和$k = 2$。
:::

::: exercise exr:gcp-width-rules {level=2}
证明 @prop:gcp-width。求和法则为 @exr:gcp-sum。
:::

::: exercise exr:gcp-sparse {level=2}
设$T_s$为@prop:gcp-width-table第4部分中的集合。

1. 证明$w(T_s) = \mathbb{E} \max_J \lvert g_J \rvert$，其中$J$遍历$s$元坐标集的族，$g_J$是$g$在$J$上的限制。
2. 证明$\binom ns \le (en/s)^s$，并利用@thm:lsi-herbst和@prop:sgv-maximum证明$w(T_s)$的界。
3. 推导出 $w(T_s) \le C \sqrt{s \log(en/s)}$。
:::

::: exercise exr:gcp-cross-cover {level=2}
设 $K = \{ x \in \mathbb{R}^n : \sum_i \lvert x_i \rvert \le 1 \}$ 和 $0 < \varepsilon \le 1$。

1. 分别用@thm:gcp-sudakov和@lem:gcp-maurey给出$\log N(K, \varepsilon)$的上界。
2. 证明当$\varepsilon \le \frac1{\sqrt2}$时$N(K, \varepsilon) \ge 2n$成立。
:::

::: exercise exr:gcp-maurey {level=2}
证明@lem:gcp-maurey。设$Z$和$Z'$是随机顶点的独立副本，其均值为$x$。首先证明$\mathbb{E} \lvert Z - x \rvert^2 = \frac12 \mathbb{E} \lvert Z - Z' \rvert^2$。
:::

::: exercise exr:gcp-variances {level=3}
假设我们只知道：当$i \ne j$时，$\mathbb{E} X_i X_j \ge \mathbb{E} Y_i Y_j$。

1. 找出一个$n = 1$成立而@eq:gcp-slepian不成立的例子，以及一个$n = 2$成立而$\mathbb{E} \max_i X_i > \mathbb{E} \max_i Y_i$不成立的例子。
2. 若对所有$i$还有$\mathbb{E} X_i^2 \le \mathbb{E} Y_i^2$，证明$\mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i$。
:::

::: exercise exr:gcp-absolute {level=3}
对非空集合$T \subseteq \mathbb{R}^n$，令$\overline w(T) = \mathbb{E} \sup_{t \in T} \lvert \langle g, t \rangle \rvert$。

1. 证明$w(T) \le \overline w(T)$，且若$0 \in T$则$\overline w(T) \le 2 w(T)$。
2. 证明：对每个$t_0 \in T$，$\overline w(T) \le 2 w(T) + \sqrt{2/\pi} \, \lvert t_0 \rvert$成立。
3. 找出一个满足$0 \in T$、$\overline w(T) = 2 w(T)$和$w(T) > 0$的集合。
:::

::: exercise exr:gcp-chevet-norms {level=3}
设$G$为一个$m \times n$矩阵，其元素相互独立且为$N(0, 1)$。使用@thm:gcp-chevet。

1. 证明 $\mathbb{E} s_1(G) \le \sqrt m + \sqrt n$。
2. 证明$G$的列长的最大值的均值至多为$\sqrt m + \sqrt{2 \log(2n)}$。
3. 给出$\mathbb{E} \max \{ \sum_{i,j} G_{ij} x_j y_i : \lvert x_j \rvert \le 1, \lvert y_i \rvert \le 1 \}$的上界。
:::

::: exercise exr:gcp-polytope-volume {level=3}
设 $K$ 为 $V \ge 2$ 个单位球 $B$ 在 $\mathbb{R}^n$ 中的凸包，且设 $4 \log V \le n$。证明 @eq:gcp-polytope-volume。用 @lem:gcp-maurey 覆盖 $\frac12 K$，并以适当的方式选择半径。
:::

::: exercise exr:gcp-section {level=3}
设$K$为$\ell^1$在$\mathbb{R}^n$中关于$E = \ker G$的单位球，对应于一个$m \times n$高斯矩阵$m \le n$。令$\rho = 2 \sqrt{2 \log(2n)}/a_m$。证明以至少$1 - e^{-a_m^2/8}$的概率，每个$x \in K \cap E$满足$\lvert x \rvert \le \rho$。因此，$K \cap E$的直径至多为$2 \rho$，而$K$的直径为$2$。将@thm:gcp-escape应用于所有具有$\sum_i \lvert x_i \rvert \le 1/\rho$的单位向量集合。
:::

::: exercise exr:gcp-dvoretzky {level=4 source=gordon1985}
设$\lVert \cdot \rVert$是$\mathbb{R}^n$上的一个范数，满足对所有$x$有$\lVert x \rVert \le b \lvert x \rvert$，设$M = \mathbb{E} \lVert g \rVert$，且设$G$是一个$n \times k$矩阵，其$N(0, 1)$个元素相互独立。设$L = \{ y : \langle x, y \rangle \le \lVert x \rVert \text{ for all } x \}$。则$\lVert x \rVert = \max_{y \in L} \langle x, y \rangle$由@thm:hahn-norming得出。

1. 证明$L$是紧集，且对$y \in L$有$0 \in L$和$\lvert y \rvert \le b$。
2. 用@lem:gcp-product证明
$$ M - 2 b \sqrt k \le \mathbb{E} \min_{\lvert x \rvert = 1} \lVert Gx \rVert \le \mathbb{E} \max_{\lvert x \rvert = 1} \lVert Gx \rVert \le M + b \sqrt k . $$
3. 设$0 < \varepsilon < 1$，且$3 \le k \le (\varepsilon M/(3b))^2$。证明$\mathbb{R}^n$有一个维数为$k$的子空间$E$，使得
$$ \frac{1 - \varepsilon}{1 + \varepsilon} \, \frac{M}{\sqrt n} \lvert z \rvert \le \lVert z \rVert \le \frac{1 + \varepsilon}{1 - \varepsilon} \, \frac{M}{\sqrt n} \lvert z \rvert \qquad \text{for all } z \in E . $$
单位球与$E$的交集几乎呈圆形。这是Dvoretzky定理的一种形式。
4. 第3部分对范数$\sum_i \lvert x_i \rvert$允许取哪些$k$？
:::

::: exercise exr:gcp-compute {level=2 compute=true}
1. 对于哪些$\rho$，在$\mathbb{R}^{10}$中存在一个中心化的高斯向量，其方差为$1$，且每对变量之间的相关系数为$\rho$？证明对每一个情况，$\mathbb{E} \max_i X_i = \sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$成立。
2. 对$\rho = -\frac19, 0, \frac14, \frac12, \frac34, 1$中的每个值，用各由$100{,}000$个样本组成的数据估计最大值的均值，并与公式比较。
:::

::: exercise exr:gcp-lean-smooth {level=2 lean=true}
用 Lean 证明@eq:gcp-smooth中的两个界。

```lean
example {n : ℕ} (x : Fin n → ℝ) (β M : ℝ) (hβ : 0 < β)
    (hM : IsGreatest (Set.range x) M) :
    M ≤ 1 / β * Real.log (∑ i, Real.exp (β * x i)) ∧
      1 / β * Real.log (∑ i, Real.exp (β * x i)) ≤ M + Real.log n / β := by
  sorry
```
:::

## 谈谈它

- **讨论。** 一个传感器测量信号在$\mathbb{R}^n$中的$m$个随机线性函数。关于传感器看不到的信号，@thm:gcp-escape说了什么？
- **项目。** 在正方形内随机画点，对每个$\varepsilon$，比较@eq:gcp-separated中的界与由@alg:gcp-width算出的宽度。哪一个$\varepsilon$给出的界最好？在$\mathbb{R}^{10}$中重复这一过程。
