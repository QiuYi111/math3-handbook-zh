---
title: 练习
---

除非另有说明，范数都是欧几里得范数，且$n, N \ge 1$。

::: exercise exr:lipf-constants {level=1}
求 $\operatorname{Lip}(f)$ 在 $f(x) = \sin x$ 上关于 $\mathbb{R}$ 的值，关于 $f(x) = |x|^2$ 在 $\mathbb{R}^n$ 的闭单位球上的值，以及关于 $f(x) = \max(x_1, \dots, x_n)$ 在 $\mathbb{R}^n$ 上的值。
:::

::: exercise exr:lipf-opening-constant {level=1}
设$g$为@ex:lipf-slopes中的函数。利用$u = \sin^2 \theta$证明$|\nabla g|^2 = 1 - 6u + 13u^2 - 8u^3$在远离$0$处成立。求$\operatorname{Lip}(g)$。
:::

::: exercise exr:lipf-tent {level=1}
设$l > 0$，并在$A = \{0, l\} \subset \mathbb{R}$上设$f = 0$。求$L = 1$情形下的$F^+$和$F^-$，以及常数为$1$的所有延拓$F$中$\int_0^l F(x) \, dx$的最大值。
:::

::: exercise exr:lipf-square {level=1}
设$Q = [-1, 1]^2$。当$F = Q$时，到$F$的距离在何处不可微？当$F = \partial Q$时呢？
:::

::: exercise exr:lipf-chain {level=2}
设$u \colon \mathbb{R}^n \to \mathbb{R}$和$h \colon \mathbb{R} \to \mathbb{R}$为利普希茨函数。

1. 设$Z \subset \mathbb{R}$的测度为$0$。证明$Du(x) = 0$在$u^{-1}(Z)$的几乎每个点$x$处成立。从$n = 1$和@thm:cvar-lipschitz-null开始。
2. 证明$D(h \circ u)(x) = h'(u(x)) \, Du(x)$在几乎每个$x$处成立。当$Du(x) = 0$时，右边为$0$；当$h'(u(x))$不存在时也是如此。
:::

::: exercise exr:lipf-limits {level=2}
设映射$f_j \colon \mathbb{R}^n \to \mathbb{R}^N$具有常数$L$，并且对所有$x$有$f_j(x) \to f(x)$。证明$f$具有常数$L$，且收敛在紧集上是一致的。$Df_j$是否几乎处处收敛到$Df$？
:::

::: exercise exr:lipf-modulus {level=2}
设$\omega \colon [0, \infty) \to [0, \infty)$非减，且满足$\omega(0) = 0$和$\omega(s + t) \le \omega(s) + \omega(t)$。设$A \ne \varnothing$是度量空间$X$的子集，并对$a, b \in A$有$|f(a) - f(b)| \le \omega(d(a, b))$。将$f$延拓到$X$，并保持同一不等式。利用$\omega(t) = t^2$和$X = \mathbb{R}$证明$\omega(s + t)$的条件不能省略。
:::

::: exercise exr:lipf-maxnorm {level=2}
给$x$所在的平面赋予最大范数。令$A$由$(-1, 1)$、$(1, -1)$和$(1, 1)$组成，并令$f$把$A$映射到欧几里得平面中边长为$2$的等边三角形的顶点上。证明$f$具有常数$1$，但不存在保持常数$1$到$A \cup \{0\}$的延拓。最小可能的常数是多少？
:::

::: exercise exr:lipf-level {level=2}
设$f \colon \mathbb{R}^n \to \mathbb{R}^N$为利普希茨函数，且$c \in \mathbb{R}^N$。证明$Df = 0$在$\{f = c\}$的几乎每个点处成立。由此，对两个在某集合上相等的利普希茨映射，有什么结论？
:::

::: exercise exr:lipf-monotone {level=2}
设$f \colon [a, b] \to \mathbb{R}$非减。利用@thm:ldiff-vitali-lemma证明$f$的差商在几乎每个点附近有界。由此推出$f$几乎处处可微。
:::

::: exercise exr:lipf-convex {level=2}
设$f \colon \mathbb{R}^n \to \mathbb{R}$为凸函数。证明$f$在每个球上是有界的，它在每个球上是利普希茨连续的，并且几乎处处可微。
:::

::: exercise exr:lipf-touching {level=2}
证明：一个开集在 $\mathbb{R}^n$ 中的 Whitney 立方体 $Q$ 最多与 $6^n - 4^n$ 个其他 Whitney 立方体有公共点。在平面上，有多少个这样的立方体？
:::

::: exercise exr:lipf-random {level=2 compute=true}
设$f(x)$为$x$到圆心为$(\frac12, \frac12)$、半径为$\frac14$的圆的距离。取$k = 10, 40, 160, 640$个单位正方形内的随机点作为数据。对$L = 1$，在$101 \times 101$个点的网格上计算$F^+ - F^-$和$|\frac12 (F^+ + F^-) - f|$的最大值，并求出数据的常数。与你先证明的界$F^+(x) - F^-(x) \le 2L \, d(x, A)$进行比较。
:::

::: exercise exr:lipf-dense-poles {level=3}
设$\varphi$为@ex:lipf-poles中当$n = 2$时的函数，并设$q_1, q_2, \dots$为$\mathbb{Q}^2$中的点。证明$\varphi \in W^{1,2}(\mathbb{R}^2)$，且$\sum_j 2^{-j} \varphi(x - q_j)$在$W^{1,2}(\mathbb{R}^2)$中收敛。证明没有任何几乎处处等于该和函数的函数能在任何点附近有界。
:::

::: exercise exr:lipf-sequence {level=3}
设$a_1 > a_2 > \dots$趋于$0$，并设$c_1, c_2, \dots$为实数。

1. 证明：存在满足对所有$j$有$g(a_j) = c_j$的$g \in C^1(\mathbb{R})$，当且仅当数$c_j$和斜率$s_j = \frac{c_j - c_{j+1}}{a_j - a_{j+1}}$都收敛。
2. 设$a_j$为$2^{-i} + 8^{-i}$中的数（取值为$8^{-i}$）以及$2^{-i}$中的数（取值为$0$），其中$i \ge 1$。证明$\frac{c_j}{a_j} \to 0$。第 1 问中的函数$g$是否存在？
:::

::: exercise exr:lipf-mixed {level=3}
构造一个利普希茨函数$f \colon \mathbb{R} \to \mathbb{R}$，使得集合$\{f' = 1\}$和$\{f' = -1\}$中的每一个都与每个开区间相交于一个正测度集。
:::

::: exercise exr:lipf-lean {level=3 lean=true}
在 Lean 中使用 Mathlib，设`A`是伪度量空间`X`中的一个非空集合，设`f`在`A`上恒等于常数`L ≥ 0`。设`F x`为数`f a + L * dist x a`、 `a ∈ A`的下确界。证明：`F = f`在`A`上成立；`F`恒等于常数`L`；且`F`是以此常数为界的最大延拓。
:::

::: exercise exr:lipf-c11 {level=4 source=stein1970}
设$F \subseteq \mathbb{R}^n$为闭合且非空，且$f \colon F \to \mathbb{R}$、$L \colon F \to \mathbb{R}^n$和$M \ge 0$满足
$$ |f(b) - f(a) - L(a) \cdot (b - a)| \le M|b - a|^2 , \qquad |L(b) - L(a)| \le M|b - a| \qquad \text{for all } a, b \in F . $$ {#eq:lipf-c11}
证明：存在$g \in C^1(\mathbb{R}^n)$，使得$F$上有$g = f$和$\nabla g = L$，且$\nabla g$恒等于常数$C M$，其中$C$只依赖于$n$。同时证明：这样的函数$g$必须满足这些条件，至多相差一个常数。
:::

## 谈谈它

1. 朋友说：“几乎每一个点都是好的，所以坏的点并不重要。” 从线和测度中各给出一个答案。
2. 你知道一个函数在$100$个点的值。你使用本章的哪个扩展部分，以及出于什么目的？
3. 你认为哪种证明方式更容易记住？为什么？

项目：将平面中十个点的映射扩展到整个平面，使用@alg:lipf-ball-step构造细网格，并绘制该网格的像。点的顺序重要吗？
