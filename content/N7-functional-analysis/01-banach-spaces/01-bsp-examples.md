---
title: 函数与序列的空间
---

赋范空间是配有范数$\lVert \cdot \rVert$的向量空间$X$（@def:nsp-normed-space）。范数给出距离$\lVert x - y \rVert$，并由它定义极限、连续性和Cauchy序列。本节列出本书用到的赋范空间。

## 区间上的函数

第一个例子是$C[0, 1]$，即$[0, 1]$上的连续函数，配以上确界范数$\lVert f \rVert_\infty = \max_{0 \le x \le 1} |f(x)|$。按这个范数收敛就是一致收敛。G1第12章曾指出，对每个紧空间$K$，$C(K)$配以这个范数是本书的基本例子。

这些函数上还有本节开头提到的范数$\lVert f \rVert_1 = \int_0^1 |f|$和$\lVert f \rVert_2 = \big( \int_0^1 |f|^2 \big)^{1/2}$。它们按面积而不是按高度衡量差距。一个又高又细的尖峰，上确界范数很大，而$\lVert \cdot \rVert_1$范数很小，所以这些范数会给出不同的极限。N6把$\lVert \cdot \rVert_p$中的连续函数完备化为空间$L^p[0, 1]$，并对每个测度$\mu$给出Banach空间$L^p(\mu)$，其中$1 \le p \le \infty$。

## 数列

对$1 \le p < \infty$，$\ell^p$是所有满足$x = (x_1, x_2, \ldots)$的实数列组成的空间，
$$ \lVert x \rVert_p = \Big( \sum_{k = 1}^\infty |x_k|^p \Big)^{1/p} < \infty , $$
而$\ell^\infty$是有界数列空间，其范数为$\lVert x \rVert_\infty = \sup_k |x_k|$。空间$\ell^p$就是$\mathbb{N}$上计数测度的$L^p$，Minkowski不等式就是它的三角不等式。$\ell^\infty$的三个子空间各有自己的名称：

- $c$，即收敛数列；
- $c_0$，具有 $x_k \to 0$的数列；**零序列空间**；
- $c_{00}$中，仅有限项不为$0$的数列。

兰兰、本和小金都有范数 $\lVert \cdot \rVert_\infty$。单位向量 $e_n$在 $1$处为 $n$，其余位置为 $0$，而 $c_{00}$是 $e_n$的张成空间。

::: example ex:bsp-inclusions (行中的序列空间)
对于$1 \le p < r \le \infty$，@prop:lsp-inclusions的第2部分给出$\lVert x \rVert_r \le \lVert x \rVert_p$，所以$\ell^p \subseteq \ell^r$。一个具有$p < \infty$的$\ell^p$序列趋于$0$。所以
$$ c_{00} \subseteq \ell^1 \subseteq \ell^p \subseteq \ell^r \subseteq c_0 \subseteq c \subseteq \ell^\infty \qquad (1 < p < r < \infty) . $$
每一项包含关系都是严格的。序列$x_k = k^{-1/2}$包含于$\ell^3$，因为$\sum k^{-3/2}$收敛，但不包含于$\ell^2$，因为$\sum k^{-1}$发散。同样，$x_k = k^{-1/p}$包含于$\ell^r$，但不包含于$\ell^p$。序列$(1, 1, \ldots)$包含于$c$，但不包含于$c_0$，而$((-1)^k)$包含于$\ell^\infty$，但不包含于$c$。
:::

@fig:bsp-unit-balls展示了平面$\mathbb{R}^2$中的单位球$\{\lVert x \rVert_p \le 1\}$。它们随$p$增大而变大，正如不等式$\lVert x \rVert_r \le \lVert x \rVert_p$所述。所有单位球都是凸的，因为范数满足三角不等式。它们的形状各不相同：$p = 1$和$p = \infty$的单位球有角和直边，而$1 < p < \infty$的单位球两者都没有。@sec:bsp-convexity表明，这些直边决定了最近点问题。

::: figure fig:bsp-unit-balls {fig=n7-bsp-unit-balls width=0.55}
平面$p = 1, 1.5, 2, 4$中的单位圆$|x_1|^p + |x_2|^p = 1$，以及$p = \infty$时的正方形$\max(|x_1|, |x_2|) = 1$。这些点是满足$t = 2^{-1/p}$的点$(t, t)$，它们随$p$的增大而向外移动。
:::

对于一个较大的$p$，在$\lVert x \rVert_p$的定义中，幂$|x_k|^p$会在计算机上溢出，尽管范数本身很小。解决方法是先除以最大的元素。

::: algorithm alg:bsp-pnorm (有限序列的$\ell^p$范数)
1. 给定 $x_1, \dots, x_n$ 和 $1 \le p \le \infty$
2. 设 $m = \max_k |x_k|$
3. 若$m = 0$或$p = \infty$，则返回$m$
4. 设 $s = \sum_k (|x_k|/m)^p$
5. 返回 $m \, s^{1/p}$
:::

每个$|x_k|/m$都在$[0, 1]$内，其中一个为$1$，所以$1 \le s \le n$，且每一步都不会溢出。

```go file=examples/N7/normspace/normspace.go region=pnorm
m := 0.0
for _, v := range x {
    m = math.Max(m, math.Abs(v))
}
if m == 0 || math.IsInf(p, 1) {
    return m
}
s := 0.0
for _, v := range x {
    s += math.Pow(math.Abs(v)/m, p)
}
return m * math.Pow(s, 1/p)
```

这些测试检查$\lVert (3, 4) \rVert_1 = 7$和$\lVert (3, 4) \rVert_2 = 5$，并验证$p = 1000$会得到一个接近$4$的数值，且不会发生溢出。

## 四个运算符与计划

本书有四个常设算子：Volterra 算子$V$、右移算子$S$、乘法算子$M$以及字符串算子$K$。它们作用于本节的两个空间$L^2[0, 1]$和$\ell^2$。第三章计算它们的范数。

本章的计划如下。@sec:bsp-complete证明上述空间是完备的。@sec:bsp-finite-dim回顾有限维空间所具有的性质。@sec:bsp-quotient构造商空间与补空间，@sec:bsp-convexity研究单位球的形状，@sec:bsp-bases研究基，@sec:bsp-isomorphism通过同构比较各类空间。

::: check chk:bsp-examples
1. 求 $\lVert x \rVert_1$、$\lVert x \rVert_2$ 和 $\lVert x \rVert_\infty$ 对 $x = (2^{-k})_{k \ge 1}$ 的值。
2. 给出一个位于$\ell^2$但不在$\ell^1$中的数列。
3. 求$f(x) = \max(0, 1 - nx)$在$[0, 1]$上的$\lVert f \rVert_\infty$和$\lVert f \rVert_1$。当$n \to \infty$时会发生什么？
:::
