---
title: 练习
---

::: exercise exr:ury-metric-formula {level=1}
在$\mathbb{R}$中，设$A = (-\infty, 0]$和$B = [2, 3]$。在每个区间上写出函数$g(x) = d(x, A)/(d(x, A) + d(x, B))$（@sec:ury-metric）的公式，并画出它的图像。求出$r = \tfrac14, \tfrac12, \tfrac34$所对应的集合$\{ g < r \}$。
:::

::: exercise exr:ury-partition-03 {level=1}
设$X = [0, 3]$，开覆盖为$U_1 = [0, 2)$和$U_2 = (1, 3]$。给出一个从属于该覆盖的单位分解$\varphi_1, \varphi_2$，使每个$\varphi_i$在区间$[0, \tfrac54]$、$[\tfrac54, \tfrac74]$和$[\tfrac74, 3]$上都是线性的。
:::

::: exercise exr:ury-supports {level=1}
求每个函数的支撑集 $\mathbb{R} \to \mathbb{R}$。

1. $f(x) = \max(0, 1 - |x|)$.
2. $f(x) = x \sin(1/x)$（$x \ne 0$），且$f(0) = 0$。
3. 当$x \le 0$时$f(x) = 0$，当$x > 0$时$f(x) = x^2$。
:::

::: exercise exr:ury-converse-proof {level=2}
证明 @prop:ury-converse。使用集合 $\{ f < \tfrac12 \}$ 和 $\{ f > \tfrac12 \}$。
:::

::: exercise exr:ury-cr-regular {level=2}
证明@prop:ury-hierarchy的第2部分：完全正则空间是正则的。
:::

::: exercise exr:ury-extend-gap {level=2}
设$A = \{ 0, 1 \} \cup [2, 3]$，并设$f \colon A \to [-1, 1]$由$f(0) = 1$、$f(1) = -1$和$f(x) = 2x - 5$在$[2, 3]$上给出。用@ex:ury-line的方法给出一个连续延拓$F \colon \mathbb{R} \to [-1, 1]$，再给出另一个在空隙$(0, 1)$上不是线性的连续延拓。
:::

::: exercise exr:ury-tietze-normal {level=2}
设$X$为一个$T_1$空间，其中从闭集到$[0, 1]$的每一个连续函数均可延拓为在整个$X$上的连续函数。证明$X$是正常的。（使用闭集$A \cup B$。）
:::

::: exercise exr:ury-sorgenfrey-cr {level=2}
证明索根弗雷直线是完全正则的：取一个函数，它在基本集$[a, b)$上取值$0$，在其他点取值$1$。为什么这个函数在$\mathbb{R}$上不连续？
:::

::: exercise exr:ury-dyadic-compute {level=2 compute=true}
在宽为$120$、高为$60$的网格上，用@alg:ury-dyadic的方法，取条带$A = \{ x \le 5 \}$和$B = \{ x \ge 114 \}$。

1. 在深度$3$和深度$6$处运行它。证明该函数仅依赖于$x$。
2. 必须在深度 $7$处失效。每个集合 $U_{k+1}$都包含 $U_k$的闭包，因此至少多一列。
3. 将深度$6$处的函数与$(x - 5)/109$比较，后者是@sec:ury-metric中按步数计算距离的度量函数。
:::

::: exercise exr:ury-lean {level=2 lean=true}
在 Lean 中配合 Mathlib，用 Urysohn 引理`exists_continuous_zero_one_of_isClosed`证明：正规空间中两个不相交的闭集分别包含于两个不相交的开集中。该引理给出一个函数`f : C(X, ℝ)`，它在第一个集合上取值$0$，在第二个集合上取值$1$，值域为$[0, 1]$。
:::

::: lean exr:ury-lean
:::

::: exercise exr:ury-manifold-proof {level=3}
用@sec:ury-partitions中的$F$映射证明@thm:ury-manifold-embedding。

1. 设$\varphi_i h_i$在$U_i$之外取值为$0$，证明它在$X$上连续。使用开集$U_i$、$X \setminus \operatorname{supp} \varphi_i$以及@thm:tmap-pasting。
2. 证明$F$是单射的。若$F(x) = F(y)$，取$i$与$\varphi_i(x) > 0$。
3. 以@thm:tcpt-homeomorphism结束。
:::

::: exercise exr:ury-cube-proof {level=3}
证明 @thm:ury-cube-embedding。

1. 证明$[0, 1]^J$是完全正则的，并推导出简单方向。
2. 设$X$是完全正则的，且$e$是@sec:ury-completely-regular的映射。证明$e$是单射的。
3. 设 $U$ 在 $X$ 中且属于 $x \in U$。选取 $f$，使得 $f(x) = 0$ 和 $f = 1$ 不在 $U$ 上。证明 $e(U)$ 包含所有满足 $p_f(e(y)) < 1$ 的点 $e(y)$。推得 $e$ 是一个嵌入。
:::

::: exercise exr:ury-moore-cr {level=3}
证明摩尔平面是完全正则的。对于轴上的点$p = (a, 0)$和基本集$\{ p \} \cup D$（其中$D$是以$(a, \varepsilon)$为圆心、半径为$\varepsilon$的开圆盘），令$f(p) = 0$。
$$ f(u, v) = \min \Big( 1, \frac{(u - a)^2 + v^2}{2 \varepsilon v} \Big) $$
在轴上方平面的其他点处，以及$f = 1$在轴的其他点处。证明$f$是连续的，$f < 1$恰好在$\{ p \} \cup D$上，并讨论轴上方的点。
:::

::: exercise exr:ury-urysohn-paper {level=4 source=urysohn1925}
乌雷松引理见于他关于连通集基数的论文，该论文发表于1925年，当时他已于1924年8月去世。他用它来计算连通空间中的点数。

1. 设$X$是含两个点$x \ne y$的连通正规空间。证明$X$至少有$\mathfrak{c}$个点。对$\{ x \}$和$\{ y \}$用乌雷松函数，并证明它满射到$[0, 1]$。
2. 推导出：一个可数的连通正则空间至多有一个点。使用@thm:sax-lindelof-normal。
3. 乌雷松还给出了一个可数的连通豪斯多夫空间。为什么这与第2部分不矛盾？
:::

::: exercise exr:ury-tietze-paper {level=4 source=tietze1915}
蒂策1915年的论文证明了度量空间$X$中闭集的扩张定理。用度量可以借助公式给出简短证明。设$A$是$X$的非空闭集，设$f \colon A \to [1, 2]$连续。在$A$上令$F = f$，并
$$ F(x) = \inf_{a \in A} \frac{f(a)\, d(x, a)}{d(x, A)} \qquad \text{for } x \notin A . $$

1. 证明 $1 \le F \le 2$。
2. 证明$F$在开集$X \setminus A$上连续。
3. 设$a_0 \in A$和$\varepsilon > 0$。证明：当$x$靠近$a_0$时，$|F(x) - f(a_0)| < \varepsilon$。把下确界拆成靠近$a_0$的点$a$与远离它的点。
:::
