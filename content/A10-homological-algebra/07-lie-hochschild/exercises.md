---
title: 练习
---

::: exercise exr:lieh-abelian {level=1}
设$\mathfrak{g}$是维数为$n$的阿贝尔李代数。求$\dim H^q(\mathfrak{g}, k)$对所有$q$的值。
:::

::: exercise exr:lieh-d-squared {level=1}
证明$d^2m = 0$由$m \in M = C^0(\mathfrak{g}, M)$从@eq:lieh-low得出。括号出现在哪里？
:::

::: exercise exr:lieh-center {level=1}
根据定义计算 $HH^0(M_n(k))$。
:::

::: exercise exr:lieh-kxk {level=1}
设$A = k \times k$，其基为$1$和$e = (1, 0)$。设一阶变形满足恒等式$1$。则其表达式为$e \ast e = e + t(\alpha + \beta e)$。求$e' = e + t(\gamma + \delta e)$，其中给定$e' \ast e' = e'$。得出该变形是平凡的。
:::

::: exercise exr:lieh-commutator {level=2}
计算所有$n \times n$矩阵构成的李代数，以及严格上三角矩阵构成的李代数的$\dim H^1(\mathfrak{g}, k)$，其中$n \geq 2$。
:::

::: exercise exr:lieh-inner {level=2}
设$D$是$M_n(k)$的导子。证明$D(a) = ba - ab$对$b = \sum_i D(E_{i1})E_{1i}$成立。导子空间的维数是多少？
:::

::: exercise exr:lieh-euler {level=2}
设 $\dim \mathfrak{g} \geq 1$，且设 $\dim M$ 为有限值。证明 $\sum_q (-1)^q\dim H^q(\mathfrak{g}, M) = 0$。
:::

::: exercise exr:lieh-affine {level=2}
写出一个不裂的由 $k_1$ 对 @ex:lieh-affine 扩展 $\mathfrak{b}$ 的括号。直接证明它不裂。
:::

::: exercise exr:lieh-trace {level=2}
证明迹给出一个同构 $HH_0(M_n(k)) \cong k$。求有限群 $G$ 的 $\dim HH_0(k[G])$。
:::

::: exercise exr:lieh-product {level=2}
证明对所有$n$成立$HH^n(A \times B) \cong HH^n(A) \oplus HH^n(B)$。
:::

::: exercise exr:lieh-truncated {level=3}
设$A = k[x]/(x^m)$，其中$m \geq 2$。推广@prop:lieh-dual-numbers的证明，求$\dim HH^n(A)$对所有$n$的值。在哪些域上这些维数都相等？
:::

::: exercise exr:lieh-obstructed {level=3}
设 $S = k[x, y, z]$ 和 $m_1(a, b) = y\,\frac{\partial a}{\partial y}\frac{\partial b}{\partial z} + \frac{\partial a}{\partial x}\frac{\partial b}{\partial y}$。证明 $m_1$ 是一个上循环。证明变形 $ab + tm_1(a, b)$ 不能延拓至 $S[t]/(t^3)$。
:::

::: exercise exr:lieh-char-p {level=3}
设$k$的特征为$p > 2$，设$V = V(p)$，且设$W$是$u^p$与$v^p$的张成空间。证明$W$是$\mathfrak{sl}_2$-模$V$中的平凡子模，并且没有补子模。因此，群$H^1(\mathfrak{sl}_2, M)$不是$0$？
:::

::: exercise exr:lieh-morita {level=3}
证明对所有的$n$和$r \geq 1$，$HH^n(M_r(A)) \cong HH^n(A)$成立。
:::

::: exercise exr:lieh-poisson {level=4 source=kontsevich2003}
一个在$S = \mathbb{R}[x_1, \dots, x_n]$上的泊松括号是关于每个变量的导数形式的李括号。证明$m_1 = \tfrac12\{\ ,\ \}$是一个上余循环，且若所有$\{x_i, x_j\}$为常数，则存在具有此$m_1$的变形。孔采维奇证明了每一个有限维的泊松流形都有一个标准的变形量子化。他的定理对$m_1$的障碍说了什么？
:::

::: exercise exr:lieh-happel {level=4 source=buchweitzgreenmadsensolberg2005}
设$q \in k$不同于$0$且不是单位根。设$A$以$x, y$为生成元，满足关系$x^2 = y^2 = 0$和$xy = -qyx$。证明$\dim A = 4$，$A$具有无穷全局维数，以及$\dim HH^0(A) = 2$。Happel曾问：是否所有足够大的$n$都有$HH^n(A) = 0$的有限维代数具有有限全局维数？该论文回答否定。将其例子与$A$比较。
:::

::: exercise exr:lieh-nilpotent {level=2 compute=true}
维数为$4$的幂零李代数是阿贝尔李代数，$\mathfrak{h} \oplus k$，以及以$x, y, z, w$为基、括号为$[x, y] = z$、$[x, z] = w$的李代数。在@alg:lieh-ce下，对这三个代数在$\mathbb{Q}$和$\mathbb{F}_p$上分别计算$\dim H^q(\mathfrak{g}, k)$，其中$p = 2, 3, 5$。你能看出什么对称性？
:::

::: exercise exr:lieh-lean {level=2 lean=true}
Mathlib 将李模的不变量表示为 `LieModule.maxTrivSubmodule`。在 Lean 中证明：李模同态将不变量映入不变量。
:::

::: lean exr:lieh-lean
:::
