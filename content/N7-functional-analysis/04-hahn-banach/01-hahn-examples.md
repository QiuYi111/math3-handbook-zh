---
title: 延拓问题
---

设 $X$ 为赋范空间，$M$ 是 $X$ 的子空间，$f$ 是 $M$ 上的有界线性泛函。$f$ 的延拓是定义在 $X$ 上的泛函 $F$，使得对所有 $m \in M$ 都有 $F(m) = f(m)$。我们要找的是满足 $\lVert F \rVert = \lVert f \rVert$ 的延拓 $F \in X^*$。

线性代数可以立即给出一个延拓。取 $M$ 的一组基，用佐恩引理把它扩充成 $X$ 的一组基，再令 $F$ 在新增的基向量上取 $0$。但这个 $F$ 未必有界，其范数可能大于 $f$ 的范数。每个延拓都满足 $\lVert F \rVert \ge \lVert f \rVert$，因为给出 $\lVert F \rVert$ 的上确界是在更大的集合上取的。所以问题是：范数能否保持不变。

## 平面上的三种范数

::: example ex:hahn-plane (平面上的延拓)
设$M$为$\mathbb{R}^2$和$f(t, 0) = t$的第一个轴，因此对三个范数均有$\lVert f \rVert = 1$。每个扩展都是实数$c$的$F(x, y) = x + c y$。由A1与第三章的对偶性可知，$F$在$\lVert \cdot \rVert_1$下的范数为$\max(1, |c|)$，在$\lVert \cdot \rVert_2$下为$\sqrt{1 + c^2}$，在$\lVert \cdot \rVert_\infty$下为$1 + |c|$。因此，范数为$1$的扩展是$F$在$\lVert \cdot \rVert_1$下具有$|c| \le 1$，而在另外两个范数下仅具$F(x, y) = x$。
:::

@ex:hahn-plane 中的三个答案说明可能出现两种情况：要么延拓唯一，要么存在一整个区间的延拓。第4.2节说明，一般证明的每一步都会遇到这样的区间，并且这个区间永不为空。

## 稠密子空间与希尔伯特空间

已有两种情况得到解决。如果 $M$ 在 $X$ 中稠密，那么 $f$ 在 $M$ 上一致连续，且 $\mathbb{R}$ 完备。因此由 N3 的延拓定理（@thm:cmpl-extension），$f$ 恰有一个连续延拓 $F$ 到 $X$ 上。这个 $F$ 是线性的，因为它是 $M$ 上线性关系的极限。它满足 $|F(x)| \le \lVert f \rVert \lVert x \rVert$，因为它是 $M$ 上同一边界的极限。所以 $\lVert F \rVert = \lVert f \rVert$，且不存在其他有界延拓。第三章对 $c_0$ 中的 $c_{00}$、以及 $\ell^1$ 和 $\ell^p$ 都用过这一结论。

如果 $X$ 是希尔伯特空间且 $M$ 是闭子空间，那么第二章给出了答案（@prop:hilb-extension）。泛函 $F = f \circ P_M$ 是保持范数不变的唯一延拓，其中 $P_M$ 是到 $M$ 上的正交投影。这就是 @ex:hahn-plane 中 $\lVert \cdot \rVert_2$ 情形的答案：$P_M(x, y) = (x, 0)$ 和 $F(x, y) = x$。

一般的赋范空间没有正交投影，子空间 $M$ 也未必稠密。下一个例子中这两种工具都不起作用。

::: example ex:hahn-limit ($c$ 上的极限)
设 $X = \ell^\infty$、$M = c$ 为收敛序列空间。泛函 $f(x) = \lim_k x_k$ 满足 $|f(x)| \le \lVert x \rVert_\infty$ 和 $f(\mathbf{1}) = 1$，因此 $\lVert f \rVert = 1$。子空间 $c$ 在 $\ell^\infty$ 中是闭的，但不稠密，因为每个 $x \in c$ 都有 $\lVert x - y \rVert_\infty \ge 1$（$y = (1, -1, 1, -1, \ldots)$）。
:::

@ex:hahn-limit 上的极限能否延拓到 $\ell^\infty$ 上并保持范数 $1$？目前还看不出有这样的公式。形如 $F(x) = \sum_k b_k x_k$ 的和（其中 $b \in \ell^1$）行不通。如果它延拓了 $f$，那么对每个 $k$ 都有 $b_k = F(e_k) = f(e_k) = 0$，所以 $F = 0$，而 $f(\mathbf{1}) = 1$。第4.7节给出了一个延拓，并说明每个这样的延拓都是 $\ell^\infty$ 的对偶空间中的一个新元素。

::: check chk:hahn-examples
1. 在 $\mathbb{R}^2$ 中取范数 $\lVert \cdot \rVert_\infty$，设 $M$ 是过 $(1, 1)$ 和 $f(t, t) = t$ 的直线。求 $\lVert f \rVert$ 以及 $f$ 的所有保范延拓。
2. 在 $\mathbb{R}^2$ 中取范数 $\lVert \cdot \rVert_1$，设 $M$ 是过 $(1, 1)$ 和 $f(t, t) = t$ 的直线。求 $\lVert f \rVert$ 以及 $f$ 的所有保范延拓。
3. 在@ex:hahn-limit中，证明对每个$x \in c$都有$\lVert x - y \rVert_\infty \ge 1$。
:::
