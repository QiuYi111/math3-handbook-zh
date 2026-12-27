---
title: 标准对易关系
---

设 $Q$ 是在其在 $L^2(\mathbb{R})$ 中的最大定义域上乘以 $x$ 的乘法算子，$P = -i \frac{d}{dx}$ 是在 $H^1(\mathbb{R})$ 上以 $2\pi\xi$ 为乘子的乘法算子。两者都是自伴的，且在 $\mathcal{S}(\mathbb{R})$ 上
$$ (QP - PQ) f = -i x f' + i (x f)' = i f , \qquad a = \frac{Q + iP}{\sqrt 2} , \qquad H = P^2 + Q^2 . $$
在量子力学中，$Q$ 是直线上粒子的位置，$P$ 是动量。根据维尔兰特定理（@thm:ubd-wielandt），关系 $[Q, P] = i$ 没有有界解；而对于无界算子，它忽略了定义域。它的指数形式避免了这两个问题。这些群是 $(e^{itQ} f)(x) = e^{itx} f(x)$ 和 $(e^{isP} f)(x) = f(x + s)$，因为 $P$ 是乘子 $2\pi\xi$，而 $e^{2\pi i s\xi}$ 是平移 $s$ 的乘子。因此
$$ (e^{isP} e^{itQ} f)(x) = e^{it(x + s)} f(x + s) = e^{ist} (e^{itQ} e^{isP} f)(x) . $$

::: definition def:schr-ccr (标准对易关系)
在希尔伯特空间$\mathcal{H}$上的自伴算子$P$和$Q$满足韦伊形式的**标准对易关系**，当且仅当
$$ e^{isP} e^{itQ} = e^{ist} e^{itQ} e^{isP} \qquad \text{for all } s, t \in \mathbb{R} . $$ {#eq:schr-weyl}
如果没有除 $0$ 和 $\mathcal{H}$ 之外的闭子空间在所有 $e^{isP}$ 和 $e^{itQ}$ 下不变，则称这一对算子是不可约的。
:::

在 $0$ 处对 @eq:schr-weyl 关于 $s$ 和 $t$ 求导（在有意义的地方），就得到 $[Q, P] = i$。上面这一对算子是 不可约的，并且在酉等价意义下是唯一的。

*斯通–冯·诺依曼定理。* 设 $P, Q$ 是可分希尔伯特空间 $\mathcal{H}$ 上的不可约对，且满足 @eq:schr-weyl。则存在酉算子 $U : \mathcal{H} \to L^2(\mathbb{R})$，使得 $U e^{isP} U^{-1} f = f(\cdot + s)$ 和 $U e^{itQ} U^{-1} f = e^{itx} f$ 成立。不可约对是这一对算子的正交和，各分量与它复制同构。

冯·诺依曼于 1931 年证明了这一点 [@vonneumann1931]；[@hall2013, 第14章] 给出了证明。它解释了为什么海森堡的矩阵 [@heisenberg1925] 和薛定谔的波函数给出了相同的结果。在基 $\varphi_n$ 下，@chk:schr-ladder 给出 $Q$，其对 角线两侧的元素为 $\sqrt{n/2}$ 和 $\sqrt{(n+1)/2}$，而 $H$ 是对角阵，对角元素为 $2n + 1$，这正是海森堡所发现的。

$\mathbb{R}^n$ 中的振子是在 $\mathcal{S}(\mathbb{R}^n)$ 上的 $H = -\Delta + |x|^2 = \sum_j \big( -\partial_j^2 + x_j^2 \big)$，它是直线上振子的 $n$ 个副本之和。对于满足 $|k| = k_1 + \cdots + k_n$ 的多指标 $k = (k_1, \ldots, k_n)$，令 $\varphi_k(x) = \varphi_{k_1}(x_1) \cdots \varphi_{k_n}(x_n)$。则 $H \varphi_k = (2|k| + n) \varphi_k$。

::: proposition prop:schr-oscillator-n ($n$维的振子)
$-\Delta + |x|^2$ 在 $\mathcal{S}(\mathbb{R}^n)$ 上的闭包 $\bar H$ 是自伴的，且 $\varphi_k$ 构成一组正交归一的特征向量。其谱为 $\{ 2N + n : N \ge 0 \}$，特征值 $2N + n$ 的重数为
$$ \# \{ k : |k| = N \} = \binom{N + n - 1}{n - 1} . $$ {#eq:schr-oscillator-multiplicity}
:::

@exr:schr-oscillator-n证明了这一点，与 @prop:spub-oscillator 的证明类似。

::: example ex:schr-degeneracy-three ($\mathbb{R}^3$ 中的简并)
对于 $n = 3$，$2N + 3$ 的重数为 $\binom{N + 2}{2} = \frac{(N + 1)(N + 2)}{2}$：能级 $3, 5, 7, 9$ 的重数分别为 $1, 3, 6, 10$（@fig:schr-degeneracy）。取 $\varphi_0(x_1)\varphi_0(x_2)\varphi_0(x_3) = \pi^{-3/4} e^{-|x|^2/2}$ 和 @ex:schr-first-hermite，能级 $5$ 由 $x_j e^{-|x|^2/2}$ 张成（$j = 1, 2, 3$），能级 $7$ 由 $(2x_j^2 - 1) e^{-|x|^2/2}$ 和 $x_i x_j e^{-|x|^2/2}$ 张成（$i < j$）。旋转与 $H$ 对易，并保持每个特征子空间不变；能级 $7$ 在旋转作用下分解为 $6 = 5 + 1$：次数为 $2$ 的调和多项式 $x_i x_j$ 和 $x_1^2 - x_2^2$，以及 $x_1^2 + x_2^2 - 2x_3^2$ 和 $|x|^2 - \frac32$，各自乘以 $e^{-|x|^2/2}$。@sec:schr-radial 解释了数 $5$ 和 $1$。
:::

::: figure fig:schr-degeneracy {fig=n12-schr-degeneracy width=0.95}
(a) 振子在 $\mathbb{R}^3$ 中的 $2N + 3$ 水平，对应于 $N = 0, \ldots, 3$，每个多索引 $k$ 有 $|k| = N$ 个点：$1, 3, 6, 10$ 个点。 (b) 具有 $|k| = 3$ 的 $10$ 多索引以三角形的点 $(k_1, k_2)$ 表示，标记为 $k_3 = 3 - k_1 - k_2$。
:::

::: check chk:schr-ccr
1. 在 $x = 0$ 处，对 $f = \varphi_0$ 验证 @eq:schr-weyl 在 $P = -i \frac{d}{dx}$ 和 $Q = x$ 上成立。
2. 由 @eq:schr-oscillator-multiplicity，求 $\mathbb{R}^1$ 中振子的特征值 $2N + 1$ 的重数。
:::
