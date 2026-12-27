---
title: 每一点都有界
---

开篇的差商是多项式上的有界线性泛函，且在每个多项式处有界。但它们的范数无界。N3 的一致有界原理表明，这只可能发生在一个不完备的空间上。

::: proposition prop:omap-polynomials (多项式上的差商)
设 $\mathcal{P}$ 是由实系数多项式组成的空间，赋以范数 $\lVert p \rVert_\infty = \max_{[0, 1]} |p|$，并对 $k \ge 1$ 令 $T_k p = k \big( p(1/k) - p(0) \big)$。

1. 每个 $T_k$ 都是 $\mathcal{P}$ 上的有界线性泛函，且 $k \le \lVert T_k \rVert \le 2k$。
2. 对每个 $p \in \mathcal{P}$，有 $T_k p \to p'(0)$。所以 $\sup_k |T_k p| < \infty$。
3. 空间 $\mathcal{P}$ 不完备。
:::

::: proof
1. $|T_k p| \le k \big( |p(1/k)| + |p(0)| \big) \le 2k \lVert p \rVert_\infty$。为证下界，设 $p_N(x) = (1 - x)^N$。则 $\lVert p_N \rVert_\infty = 1$，且 $|T_k p_N| = k \big( 1 - (1 - 1/k)^N \big)$，当 $N \to \infty$ 时它趋于 $k$。
2. 由中值定理，存在介于 $0$ 与 $1/k$ 之间的 $\xi_k$，使 $T_k p = p'(\xi_k)$；而 $p'$ 在 $0$ 处连续。
3. 如果 $\mathcal{P}$ 完备，那么第 2 部分和 @thm:baire-uniform-boundedness 将给出 $\sup_k \lVert T_k \rVert < \infty$。但由第 1 部分可知这是错的。
:::

::: lean prop:omap-polynomials
:::

同一公式在 $C[0, 1]$ 上定义了有界线性泛函 $T_k$，范数也有同样的界，而 $C[0, 1]$ 是完备的。因此这族泛函不可能在 $C[0, 1]$ 的每一点有界。由 @thm:baire-uniform-boundedness 的第 2 部分，满足 $\sup_k |T_k f| = \infty$ 的函数 $f$ 构成剩余集，特别是稠密集。函数 $\sqrt{x}$ 就是其中之一，因为 $T_k \sqrt{x} = k \cdot k^{-1/2} = \sqrt{k}$。每个连续函数都是这样一类函数的均匀极限：它们与 $0$ 处的割线斜率无界。

Baire定理也直接说明 $\mathcal{P}$ 不完备。设 $\mathcal{P}_n$ 是次数不超过 $n$ 的多项式。每个 $\mathcal{P}_n$ 都是有限维的，因而完备，所以在 $\mathcal{P}$ 中闭。没有哪个 $\mathcal{P}_n$ 含有 $\mathcal{P}$ 中的球。事实上，若 $\mathcal{P}_n$ 含有以 $p$ 为中心、半径为 $r$ 的球，则它含有 $p + \frac{r}{2} x^{n+1}$，因为 $\lVert x^{n+1} \rVert_\infty = 1$。于是它含有 $x^{n+1}$，这是不对的。所以 $\mathcal{P} = \bigcup_n \mathcal{P}_n$ 是可数个内点为空的闭集之并。由 @cor:baire-category 的第 3 部分，完备空间绝不是这样的并。

## 原理及其证明

N3 已对一族有界算子 $T_i \colon X \to Y$ 证明了这个原理，其中 $X$ 是Banach空间，$Y$ 是赋范空间（@thm:baire-uniform-boundedness）。如果对每个 $x$ 都有 $\sup_i \lVert T_i x \rVert < \infty$，那么 $\sup_i \lVert T_i \rVert < \infty$。证明分两步。第一，闭集 $A_n = \{ x : \lVert T_i x \rVert \le n \text{ for all } i \}$ 覆盖 $X$，故由Baire定理，其中某个含有球。第二，线性性把这个球平移到原点，而球上的界就是范数的界。具体地，设 $A_n$ 含有以 $x_0$ 为中心、半径为 $r$ 的球。对 $\lVert x \rVert < r$ 以及每个 $i$，
$$ \lVert T_i x \rVert \le \lVert T_i (x_0 + x) \rVert + \lVert T_i x_0 \rVert \le 2 n , $$
因此对每个 $i$ 都有 $\lVert T_i \rVert \le 2 n / r$。对于 $\mathcal{P}$ 上的族 $T_k$，@prop:omap-polynomials 的第 1 部分表明没有哪个 $A_n$ 含有球。@cor:baire-pointwise-limit 还补充说，Banach空间上一列在每点收敛的有界算子，其极限也是有界算子。$c_{00}$（见 @ex:baire-c00）与上面的 $\mathcal{P}$ 表明完备性是必要的。

本章所有定理的形式都相同：完备空间是可数个闭集之并，Baire定理说明其中一个闭集含有球，线性性再把球铺满整个空间。第 5.2 节把这原理用于算子序列，例子有求积公式和傅里叶级数。第 5.3 和 5.4 节证明开映射定理和有界逆定理，第 5.5 节证明闭图像定理。第 5.6 节用它研究可补子空间，第 5.7 节回到 N3 的反函数定理。

::: check chk:omap-examples
1. 设 $\delta_k f = f(1/k)$ 定义在 $C[0, 1]$ 上。求 $\lVert \delta_k \rVert$。这族泛函在每一点都有界吗？
2. 设 $f(x) = x \sin(1/x)$ 对于 $x > 0$ 和 $f(0) = 0$。计算 $T_k f$。数列有界吗？它收敛吗？
3. 为什么 @prop:omap-polynomials 第 3 部分的证明对 $C[0, 1]$ 不成立？
:::
