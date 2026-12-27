---
title: 练习
---

::: exercise exr:fsp-neighbourhoods {level=1}
令$f = 0$是$C(\mathbb{R}, \mathbb{R})$中的映射。写出$f$在点态拓扑、紧收敛拓扑和一致拓扑下的一个基本邻域。这三个邻域中，哪一个包含映射$g(x) = x^2/100$？
:::

::: exercise exr:fsp-powers {level=1}
在$[0, 1)$上令$f_n(x) = x^n$。$(f_n)$在$C([0, 1), \mathbb{R})$中按点态拓扑收敛吗？按紧开拓扑收敛吗？按一致度量收敛吗？
:::

::: exercise exr:fsp-homotopy-plane {level=1}
设$f, g \colon S^1 \to \mathbb{R}^2$是两个映射，且$f(\cos s, \sin s) = (\cos s, \sin s)$和$g(\cos s, \sin s) = (2 + \cos s, \sin s)$。写出从$f$到$g$的一个同伦。每个映射$H_t$是单射吗？
:::

::: exercise exr:fsp-pointwise-product {level=2}
证明@prop:fsp-pointwise-product。
:::

::: exercise exr:fsp-discrete {level=2}
设$X$为离散空间，$Y$为空间。证明每一个映射$X \to Y$都是连续的，且$C(X, Y) = Y^X$上的紧开拓扑是积拓扑。
:::

::: exercise exr:fsp-convex {level=2}
设$C \subseteq \mathbb{R}^n$为凸集，$X$为空间。证明任意两个连续映射$X \to C$是同伦的，且当$X$为局部紧豪斯多夫空间时，$C(X, C)$是路径连通的。
:::

::: exercise exr:fsp-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，证明：对局部紧空间$X$，求值映射$C(X, Y) \times X \to Y$连续；连续映射$X \times Y \to Z$给出连续映射$X \to C(Y, Z)$；对局部紧空间$Y$，其逆命题成立。打印证明所用的公理。
:::

::: lean exr:fsp-lean
:::

::: exercise exr:fsp-closure-dense {level=3}
证明$C([0, 1], \mathbb{R})$在$\mathbb{R}^{[0, 1]}$中以点态拓扑是稠密的。
:::

::: exercise exr:fsp-eval-rationals {level=3}
证明在紧开拓扑下，求值映射$C(\mathbb{Q}, \mathbb{R}) \times \mathbb{Q} \to \mathbb{R}$在$(0, 0)$处不连续。提示：$\mathbb{Q}$的紧子集内部为空。
:::

::: exercise exr:fsp-metric-r {level=3}
对$f, g \in C(\mathbb{R}, \mathbb{R})$，设
$$ D(f, g) = \sum_{n \ge 1} 2^{-n} \min \Bigl( \sup_{|x| \le n} |f(x) - g(x)|, 1 \Bigr) . $$
证明$D$是完备度量，且其拓扑是紧开拓扑。
:::

::: exercise exr:fsp-regular {level=3}
设$Y$为正则空间。证明$C(X, Y)$是正则空间。提示：首先证明当$K$紧且$F$闭时，$\{ f : f(K) \subseteq F \}$是闭集。
:::

::: exercise exr:fsp-ascoli-sin {level=3}
对$t \in \mathbb{R}$，令$f_t(x) = \sin(t x)$。证明$C(\mathbb{R}, \mathbb{R})$中的族$\{ f_t : t \in \mathbb{R} \}$没有紧闭包，且族$\{ f_t : |t| \le 1 \}$是紧的。
:::

::: exercise exr:fsp-fox-paper {level=4 source=fox1945}
阅读 Fox 1945 年的论文。他要求映射空间上的一个拓扑满足什么性质？他如何用这一性质研究同伦？将他的结果与@thm:fsp-exponential-law比较。
:::

::: exercise exr:fsp-arens-paper {level=4 source=arens1946}
阅读 Arens 于 1946 年发表的论文。证明：对局部紧豪斯多夫空间$X$，紧开拓扑是使求值映射连续的$C(X, Y)$上最粗的拓扑，正如 Arens 所证。
:::

::: exercise exr:fsp-ascoli-paper {level=4 source=ascoli1884}
1884 年的 Ascoli 和 1895 年的 Arzelà [@arzela1895]都写过曲线族。找出 Ascoli 论文中后来称为等度连续的条件，并用本章的语言叙述它。
:::
