---
title: 练习
---

::: exercise exr:grow-line-dihedral {level=1}
求$b(n)$，分别对$\mathbb{Z}$（生成元为$S = \{ \pm 1 \}$）和自由积$\mathbb{Z}/2 * \mathbb{Z}/2$（两个生成元的阶均为$2$）。
:::

::: exercise exr:grow-free-times-z {level=1}
对$F_2 \times \mathbb{Z}$（生成元为$x^{\pm 1}, y^{\pm 1}, z^{\pm 1}$），计算$b(n)$和速率。
:::

::: exercise exr:grow-short-ball {level=1}
证明一个有限生成群若满足$b(n) \leq n$对某个$n \geq 1$则为有限群。
:::

::: exercise exr:grow-harmonic-line {level=1}
求在$\mathbb{Z}$上对于$S = \{ \pm 1 \}$和$S = \{ \pm 1, \pm 2 \}$的调和函数。其中哪些是利普希茨函数？
:::

::: exercise exr:grow-z3-spheres {level=2}
证明半径为$n \geq 1$的$\mathbb{Z}^3$中的球有$4n^2 + 2$个元素，并且$b(n) = \frac13 (2n + 1)(2n^2 + 2n + 3)$。
:::

::: exercise exr:grow-free-subgroup {level=2}
设$x, y \in G$使得$x$和$y$中的两个不同的词（无逆元）总是表示不同的元素。证明$G$具有指数增长，并给出$\omega$的下界。证明一个由有限生成群包含秩为$2$的自由子群时，该群具有指数增长。
:::

::: exercise exr:grow-bs {level=2}
找出 $2^{n+1}$ 个长度不超过 $2n + 2$ 的 $BS(1, 2)$ 的不同元素。使用 @prop:wmet-bs-normal 的映射。
:::

::: exercise exr:grow-bounded-harmonic {level=2}
证明$\mathbb{Z}^2$上的有界调和函数$f$是常数。设$M$是$f(x + s) - f(x)$的上确界，其中$s \in S$固定。取$f$的平移序列的极限，使该上确界成为一个取值。
:::

::: exercise exr:grow-one-sequence {level=3}
设$G$有限生成，且对无穷多个$n$有$b(n) \leq Cn^d$。证明$G$是虚幂零的。回顾@thm:grow-gromov的证明，说明哪些步骤有变化。
:::

::: exercise exr:grow-square-root {level=3}
令$\sigma$把单词中的字母$a, b, c, d$替换为$aca, d, b, c$。证明$\sigma(w)$的第二部分等于$w$，且其第一部分位于一个含$8$个元素的群中。由此得出：对$\mathfrak{G}$有$b(n)^2 \leq 64 \, b(4n + 4)$，并且对某个$c > 0$及所有充分大的$n$，有$b(n) \geq 2^{c\sqrt n}$。
:::

::: exercise exr:grow-abac {level=3}
由$abac$、$abad$和$acad$的两个部分，求它们在$\mathfrak{G}$中的阶。
:::

::: exercise exr:grow-linear {level=4 source=wilkievandendries1984}
设$G$是无限的，且对某个$n \geq 8C^2$有$b(n) \leq Cn$，其中$C \geq 1$。不借用分析，证明$G$含有一个指数至多为$4C^2$的无限循环子群。先找出一个无限词，它的每个有限部分都是最短词，且长度为$k$的部分至多有$k$个。
:::

::: exercise exr:grow-harmonic-dimension {level=2 compute=true}
设$\mathcal{H}_n$是$B(n)$上在$B(n - 1)$点处调和的函数构成的空间（模去常数）。设$E_n(f)$为$|f(xs) - f(x)|^2$在$B(n)$的各条边上的和除以$b(n)$。若$E_n(f) = 1$，$\sum_{|x| \leq 2} (f(x) - f(1))^2$最大能有多大？求出其特征值能回答这个问题的对称矩阵，并计算$\mathbb{Z}^2$和$H(\mathbb{Z})$在$n = 3, 5, 9$时的特征值。这些特征值说明了调和 Lipschitz 函数的什么？
:::

::: exercise exr:grow-lean-submultiplicative {level=2 lean=true}
在 Lean 中证明：如果$b \colon \mathbb{N} \to \mathbb{N}$对所有$m, n$都满足$b(0) = 1$、$b(1) = 2k + 1$和$b(m + n) \leq b(m) \, b(n)$，则对所有$n$有$b(n) \leq (2k + 1)^n$。
:::

## 讨论一下

1. 向朋友解释：为什么海森堡群中的一个球约有$n^4$个元素，而矩阵只有三个自由项？哪条路径能用较少的步数大幅改变角落？
2. 小课题：在$a, b, c, d$中选五个长度为$10$的词。借助各个部分，手算每个词在$\mathfrak{G}$中的阶，再比较含有和不含字母$d$的词的运算量。
