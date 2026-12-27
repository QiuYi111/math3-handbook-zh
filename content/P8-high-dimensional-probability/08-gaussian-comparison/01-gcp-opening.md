---
title: 点与变量
---

设$g$是$\mathbb{R}^n$中的标准高斯向量。每个点$t \in \mathbb{R}^n$对应一个高斯随机变量$\langle g, t \rangle$，其均值为$0$，方差为$\lvert t \rvert^2$。对于两个点
$$ \lVert \langle g, s \rangle - \langle g, t \rangle \rVert_{L^2} = \lvert s - t \rvert . $$ {#eq:gcp-isometry}
所以，两个变量在 $L^2$ 中的距离等于这两个点的距离。有限点集 $T$ 给出一个有限的随机变量族，我们要求其中最大者的均值。对于正交归一基中的 $N$ 个点 $e_1, \ldots, e_N$，相应的变量相互独立，且 $\mathbb{E} \max_{i \le N} g_i$ 是
$$ \frac{1}{\sqrt\pi} = 0.564 \ (N = 2), \qquad \frac{3}{2\sqrt\pi} = 0.846 \ (N = 3), \qquad 1.539 \ (N = 10) . $$ {#eq:gcp-small-maxima}

每一个高斯族都具有这种形式。设$X = (X_1, \ldots, X_N)$为一个中心化高斯向量，即均值为$0$的高斯向量（@def:lind-gaussian-vector）。其协方差矩阵为$\Sigma = A A^{\mathsf T}$，其中$A = \Sigma^{1/2}$（@thm:spec-square-root），且$X$服从$Ag$的分布（@prop:lind-gaussian-linear）。若$t_i$是$A$的第$i$行，则$X_i$对应于$\langle g, t_i \rangle$。

::: definition def:gcp-canonical-metric (规范度量) {lean="none: Mathlib has Gaussian processes, but not this distance on the index set"}
设$(X_t)_{t \in T}$是定义在非空集合$T$上的中心高斯过程（@def:brown-gaussian-process）。函数
$$ d(s, t) = \lVert X_s - X_t \rVert_{L^2} = \big( \mathbb{E} (X_s - X_t)^2 \big)^{1/2} $$ {#eq:gcp-canonical-metric}
在$T \times T$上是该过程的**规范度量**。
:::

$L^2$的三角不等式可推出$d$的三角不等式。两个不同的下标可以有$d(s, t) = 0$，此时$X_s = X_t$几乎必然成立。我们仍用“度量”、“稠密集”和“覆盖数”来描述$d$。

最大值的均值仅依赖于$d$。对于固定的$t_0 \in T$，有$\mathbb{E} \max_t X_t = \mathbb{E} \max_t (X_t - X_{t_0})$，因为$\mathbb{E} X_{t_0} = 0$。差值的协方差是$d$的函数：
$$ \mathbb{E} (X_s - X_{t_0})(X_t - X_{t_0}) = \tfrac12 \big( d(s, t_0)^2 + d(t, t_0)^2 - d(s, t)^2 \big) . $$ {#eq:gcp-polar}

::: example ex:gcp-four-points (另一顺序下的相同距离)
顶点为$(\pm\frac12, \pm\frac12)$的正方形，有四个距离$1$和两个距离$\sqrt2$。这里$\max_t \langle g, t \rangle = \frac12 ( \lvert g_1 \rvert + \lvert g_2 \rvert )$，它的均值为$\sqrt{2/\pi} = 0.798$。

$\mathbb{R}^3$中的四个点$0$、$e_1$、$\frac12 e_1 + \frac{\sqrt3}2 e_2$和$e_3$也有四个距离$1$和两个距离$\sqrt2$。但数值积分给出其最大值的均值是$0.829$。所以仅列出距离还不够，还必须知道每一对点对应的是哪个距离。
:::

## 无限族的上确界 {#sec:gcp-suprema}

若$T$是无限集，则$\mathbb{E} \sup_{t \in T} X_t$需要说明一下。不可数个随机变量的上确界未必是随机变量，而且每个$X_t$只在概率为$0$的事件之外确定。对每个中心化高斯过程，我们定义
$$ \mathbb{E} \sup_{t \in T} X_t = \sup \big\{ \mathbb{E} \max_{t \in F} X_t : F \subseteq T \text{ finite and nonempty} \big\} \in [0, \infty] . $$ {#eq:gcp-sup-finite}
它至少为$0$，因为只含一个点的集合$F$给出$0$。

::: proposition prop:gcp-suprema (上确界法则) {lean="none: Mathlib has no supremum of a Gaussian process over a dense set"}
设$(X_t)_{t \in T}$为中心化高斯过程，且$T$关于$d$有可数稠密子集。

1. 如果$T_0$和$T_1$是$T$的可数稠密子集，则$\sup_{T_0} X_t = \sup_{T_1} X_t$几乎必然成立。
2. 这个随机变量的均值是@eq:gcp-sup-finite中的数。
:::

::: proof
1. 设$t \in T_1$。存在点$t_k \in T_0$满足$d(t_k, t) \to 0$。所以$X_{t_k} \to X_t$在$L^2$中，且存在一个子列几乎必然收敛（@thm:lsp-riesz-fischer）。故$X_t \le \sup_{T_0} X$几乎必然成立。集合$T_1$是可数的，所以这给出$\sup_{T_1} X \le \sup_{T_0} X$几乎必然成立。交换$T_0$与$T_1$，即得结论。
2. 对于有限集$F \subseteq T$，集合$T_0 \cup F$是可数稠密的，因此由第1部分，$\max_F X \le \sup_{T_0} X$几乎必然成立。这得到一个不等式。为证另一个不等式，设$F_1 \subseteq F_2 \subseteq \cdots$是有限集，其并集为$T_0$，并设$t_0 \in F_1$。变量$\max_{F_k} X - X_{t_0} \ge 0$递增趋于$\sup_{T_0} X - X_{t_0}$。由单调收敛定理（@thm:mct-monotone）得$\mathbb{E} \max_{F_k} X \to \mathbb{E} \sup_{T_0} X$。
:::

从现在起，$\sup_{t \in T} X_t$指第1部分中的变量。当$T \subseteq \mathbb{R}^n$且$X_t = \langle g, t \rangle$时，它就是通常的上确界，因为$t \mapsto \langle g, t \rangle$连续。对这类过程，由@eq:gcp-isometry可知$d$是欧几里得距离。

现在设同一集合上的两个过程$X$和$Y$具有规范度量$d_X \le d_Y$。$X$的上确界是否小于$Y$的上确界？

::: check chk:gcp-opening
1. 对于满足$\lVert X_1 - X_2 \rVert_{L^2} = a$的中心化高斯向量，$\mathbb{E} \max(X_1, X_2)$是什么？
2. 设$T$为$\mathbb{R}^n$上的一个点$t \ne 0$。$\mathbb{E} \sup_T \langle g, t \rangle$和$\mathbb{E} \sup_T \lvert \langle g, t \rangle \rvert$是什么？
:::
