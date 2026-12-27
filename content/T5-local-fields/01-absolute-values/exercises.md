---
title: 练习
---

::: exercise exr:labs-orders {level=1}
求$\frac{t^3 + 1}{t^2 + t}$在$\mathbb{Q}$上、在$\mathbb{F}_2$上和在$\mathbb{F}_3$上的所有阶。在每种情况下验证乘法公式。
:::

::: exercise exr:labs-sizes {level=1}
写出$\frac{12}{35}$在$\mathbb{Q}$的所有位置上的绝对值。然后找出所有这样的有理数：它们在$\infty$处以及除$5$以外的所有质数处，都与$\frac{12}{35}$有相同的绝对值。
:::

::: exercise exr:labs-triples {level=1}
下列三元组中，哪些是$\mathbb{Q}_5$中三角形的三条边长？若有，给出三个点。

1. $1$, $\frac15$, $\frac15$;
2. $5$, $5$, $\frac{1}{25}$;
3. $\frac12$, $\frac12$, $\frac12$.
:::

::: exercise exr:labs-gauss-three {level=1}
对$r = 1$、$3$和$9$，计算$9x^2 + 3x + 1$在$\mathbb{Q}_3$上的高斯范数。你在$r = 3$处看到了什么？零可以具有怎样的大小？
:::

::: exercise exr:labs-restriction {level=2}
设$\lvert x \rvert$是$\mathbb{C}$上的一个非阿基米德绝对值。证明它在$\mathbb{Q}$上的限制要么是平凡的，要么对某个素数$p$是$\lvert x \rvert_p$的某次幂。在每种情况下，$\mathbb{C}$的剩余域的特征是什么？
:::

::: exercise exr:labs-no-boundary {level=2}
取 $\mathbb{Q}$ 与 $5$-进绝对值。证明每一个圆盘的边界为空。圆周 $\{x \in \mathbb{Q} : \lvert x \rvert_5 = 1\}$ 是开集吗？是闭集吗？它是圆盘吗？
:::

::: exercise exr:labs-algebraic-trivial {level=2}
设$k$为一个域。证明：若$k(t)$上的绝对值在$k(t^2)$上是平凡的，则该绝对值是平凡的。然后证明一般情形：若$L/K$是代数扩张，$L$上的绝对值在$K$上是平凡的，则该绝对值是平凡的。
:::

::: exercise exr:labs-switch {level=2}
设$K$为赋值域，$x \in K$。

1. 求 $\frac{1}{1 + x^n}$ 在 $n \to \infty$ 下的极限，若 $\lvert x \rvert < 1$ 成立，若 $\lvert x \rvert > 1$ 成立。
2. 设$K$是非阿基米德的，且$0 < \lvert x \rvert < 1$。求$\frac{1}{1 + x^n}$到其极限的精确距离。
3. 设$K = \mathbb{Q}$，配备$\lvert x \rvert_5$，且$x = 2$。证明$\frac{1}{1 + 2^n}$没有极限。
:::

::: exercise exr:labs-by-hand {level=2}
手动找出一个有理数$x$，使得在$\lvert x - 3 \rvert_2 \leq \frac14$和$\lvert x - 1 \rvert_5 \leq \frac15$的意义下$x \equiv 3 \pmod 4$和$x \equiv 1 \pmod 5$成立，并且$\lvert x - \sqrt 2 \rvert_\infty < 0.05$。
:::

::: exercise exr:labs-no-pole {level=2}
设$f \in k(t)$没有极点，即对所有首一不可约多项式$P$，有$\operatorname{ord}_P(f) \geq 0$，且$\operatorname{ord}_\infty(f) \geq 0$，或$f = 0$。证明$f \in k$。哪些有理数在$\mathbb{Q}$的所有位置$v$处都满足$\lvert x \rvert_v \leq 1$？
:::

::: exercise exr:labs-all-values {level=3}
构造一个具有非阿基米德绝对值的域，其值群由所有正实数组成。提示：使用幂$t^\gamma$的和，其中指数$\gamma \geq 0$为实数。
:::

::: exercise exr:labs-free-radius {level=3}
设$K$为一个非阿基米德赋值域，其剩余域为$k$，且设$r > 0$。假设对任意满足$n \geq 1$的幂$r^n$，它都不是$K^\times$中某元素的大小。证明：$K(x)$配备$r$的高斯范数，其剩余域为$k$。与@thm:labs-gauss-norm的第3部分比较。
:::

::: exercise exr:labs-exponents {level=3}
1. 我们使用$\lvert p \rvert_p = \frac1p$以及在$\infty$处的通常绝对值。对于$\mathbb{Q}$的每一个位置$v$，设$s_v$为一个实数，使得$\prod_v \lvert x \rvert_v^{s_v} = 1$对所有$x \in \mathbb{Q}^\times$成立。证明所有$s_v$都相等。
2. 设$K$为任意域，$S$为$K$的有限非空位置集，对每个$v \in S$有实数$s_v \neq 0$。证明存在一个$x \in K^\times$，使得$\prod_{v \in S} \lvert x \rvert_v^{s_v} \neq 1$成立。
:::

::: exercise exr:labs-sqrt-two {level=3}
求$\mathbb{Q}(\sqrt 2)$上的所有阿基米德绝对值。有多少个阿基米德位置？然后找出$a, b \in \mathbb{Q}$，使得$a + b\sqrt 2$在其中一个位置与$1$相差不超过$0.01$，在另一个位置与$0$相差不超过$0.01$。
:::

::: exercise exr:labs-s-units {level=3}
设$S$是$k(t)$的一个有限位置集，其中的位置在$k$上都是平凡的。设$U_S$是所有满足$\lvert f \rvert_v = 1$的$f \in k(t)^\times$组成的群，对每个这样的位置$v \notin S$。证明$U_S/k^\times$是一个有限生成的自由阿贝尔群，并求出当$S \neq \emptyset$时它的秩。
:::

::: exercise exr:labs-rank-two {level=4 source=krull1932}
对于$f \in \mathbb{Q}(x, y)^\times$，设$a = \operatorname{ord}_x(f)$为$\mathbb{Q}(y)[x]$在多项式$x$处的阶。则$x^{-a}f$在$x = 0$处的值为$f_0 \in \mathbb{Q}(y)^\times$。设$b = \operatorname{ord}_y(f_0)$和$w(f) = (a, b) \in \mathbb{Z}^2$。我们像字典中的单词那样排列$\mathbb{Z}^2$：当$a > 0$时为$(a, b) > (0, 0)$，或者$a = 0$且$b > 0$。

1. 证明$w$是一个赋值。设$V$为其赋值环。
2. 证明$V$恰好有两个非零素理想。这时说$V$的秩为$2$。
3. 证明$V$不是$\mathbb{Q}(x, y)$上绝对值的赋值环。

克鲁尔引入了取值于有序群的赋值 [@krull1932]。
:::

::: exercise exr:labs-five-places {level=2 compute=true}
计算一个有理数$x$，满足$\lvert x - 1 \rvert_2 \leq 2^{-10}$、$\lvert x - \frac13 \rvert_3 \leq 3^{-5}$、$\lvert x - 2 \rvert_5 \leq 5^{-4}$、$\lvert x \rvert_7 \leq 7^{-3}$和$\lvert x - 1.41421356 \rvert_\infty \leq 10^{-6}$。通过第二次计算验证每个条件。
:::

::: exercise exr:labs-lean {level=2 lean=true}
在 Mathlib 中，类 `IsUltrametricDist X`指出度量空间 `X`满足强三角不等式 `dist_triangle_max x y z`。证明三角法则：若两边不相等，则第三边为这两边中的较大者。不得使用引理 `dist_eq_max_of_dist_ne_dist`，该引理即为此命题。

```lean
import Mathlib.Topology.MetricSpace.Ultra.Basic

example {X : Type*} [PseudoMetricSpace X] [IsUltrametricDist X] (x y z : X)
    (h : dist x y ≠ dist y z) :
    dist x z = max (dist x y) (dist y z) := by
  sorry
```
:::

::: lean exr:labs-lean
:::

## 谈谈它

- @fig:labs-tree的树对于$\mathbb{Q}_3$和$\mathbb{F}_3((t))$是相同的。这棵树能回答关于这两个域的哪些问题，又不能回答哪些问题？
- 乘积公式使$\infty$成为一个像素数那样的位置。本章哪些命题中，$\mathbb{Q}$的位置$\infty$仍需单独证明？
- 教一教：用@fig:labs-tree的树，向朋友解释为什么$\mathbb{Q}_3$中的每个三角形都有两条相等的边。
- 一个小项目：画出$\mathbb{Z}_5$的树，延伸到半径$\frac1{25}$。标出$\frac12$、$\frac13$和$\frac23$的路径，并从图中读取它们的距离。
