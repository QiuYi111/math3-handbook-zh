---
title: 闭包与紧致性
---

现在分三步证明本章的主要定理。闭包定理说：极限仍保持整性。它的证明只用到@sec:fefl-slices-bv的切片、$BV$中的紧性以及@thm:fefl-rectifiable-slices。边界定理也用同样的工具。变形定理只在最后一步出现，在那里@cor:fefl-weak-flat把弱收敛变成平坦收敛。

## 点无法消失

::: lemma lem:fefl-point-sums (点的和的极限) {lean="none: Mathlib has no currents"}
设$S_j$是闭球$B$中带整数重数的点的有限和，且满足$\mathbf{M}(S_j) \le C$。设$S$是有限符号测度，对每个$\varphi \in C_c(\mathbb{R}^n)$都有$S_j(\varphi) \to S(\varphi)$。则$S$是$B$中带整数重数的点的有限和，且$\mathbf{M}(S) \le C$。
:::

::: proof
设$q$是满足$q \le C$的最大整数。把一个点以重数$z$恰好重复$|z|$次，再用零补足。于是$S_j = \sum_{i=1}^q \varepsilon_{ij} [\![x_{ij}]\!]$，其中$\varepsilon_{ij} \in \{-1, 0, 1\}$且$x_{ij} \in B$。取子列后，所有$\varepsilon_{ij} = \varepsilon_i$对$j$都是常数，且$x_{ij} \to x_i$。于是$S_j(\varphi) \to \sum_i \varepsilon_i \varphi(x_i)$，所以$S = \sum_i \varepsilon_i [\![x_i]\!]$。
:::

点在极限中可以重合。这时它们的重数相加，或相互抵消。高维情形也一样。两个相距$\frac1j$的平行单位圆，趋于重数为$2$的一个圆；若方向相反，则趋于$0$。在后一种情形，质量$4\pi$会丢失。

## 闭包定理

::: theorem thm:fefl-closure (闭包定理) {lean="none: Mathlib has no currents"}
设$0 \le m \le n$，设$B$为闭球，设$T_j$为维数为$m$的积分流，具有$\operatorname{supp} T_j \subset B$和$\sup_j ( \mathbf{M}(T_j) + \mathbf{M}(\partial T_j) ) < \infty$。若$T_j \to T$弱收敛，则$T$是积分流。
:::

这就是关于积分流的**闭包定理**。质量和边界质量都必须有界，正如@exr:fefl-dust所示。

::: proof
当$m = 0$时，这是@lem:fefl-point-sums。设$m \ge 1$，并令$K$为上确界。$T$的支撑包含在$B$中，且$\partial T_j \to \partial T$是弱收敛。由@eq:curr-lsc得$\mathbf{M}(T) \le K$和$\mathbf{M}(\partial T) \le K$。所以$T$是正规的。

*切片收敛。* 固定一个投影$\pi$，投影到$m$个坐标上。对$\varphi \in C_c^\infty(\mathbb{R}^n)$，设$u^j_\varphi$和$u_\varphi$分别是$T_j$和$T$在@eq:fefl-slice-function中定义的函数。由@thm:fefl-slices-bv的第2部分
$$ \int_{\mathbb{R}^m} |u^j_\varphi| \, dy + |Du^j_\varphi|(\mathbb{R}^m) \le 2K \, \big( \sup |\varphi| + \sup |d\varphi| \big) , $$ {#eq:fefl-closure-bv}
并且在紧集$\pi(B)$之外，所有$u^j_\varphi$都是$0$。由@thm:fper-compactness，每个子列都有一个再取出的子列，在$L^1(\mathbb{R}^m)$中收敛到一个函数$u$。对$\psi \in C_c^\infty(\mathbb{R}^m)$
$$ \int \psi \, u \, dy = \lim_j T_j\big( (\psi \circ \pi) \, \varphi \, dx^I \big) = T\big( (\psi \circ \pi) \, \varphi \, dx^I \big) = \int \psi \, u_\varphi \, dy . $$
所以$u = u_\varphi$，整个序列$u^j_\varphi$在$L^1(\mathbb{R}^m)$中收敛到$u_\varphi$。设$\mathcal{C}$为@thm:fefl-slices-bv的证明中那个可数稠密集。取对角子列（仍记为$T_j$），使$u^j_\varphi(y) \to u_\varphi(y)$对几乎每个$y$和所有$\varphi \in \mathcal{C}$都成立。

*极限切片是整值的。* 由 Fatou 引理（@thm:mct-fatou）
$$ \int_{\mathbb{R}^m} \liminf_j \mathbf{M}(T_{j,y}) \, dy \le \liminf_j \int_{\mathbb{R}^m} \mathbf{M}(T_{j,y}) \, dy \le K . $$
对于几乎每一个$y$，下极限是有限的。固定这样一个$y$，它位于前面陈述的零测集之外。存在一个数$C$和一个子列$j_1 < j_2 < \dots$（该子列依赖于$y$），满足$\mathbf{M}(T_{j_i, y}) \le C$。由@prop:fefl-slices-whole可知，这些切片是$B$中点的有限和，且具有整数重数。我们有$T_{j_i, y}(\varphi) \to T_y(\varphi)$对$\varphi \in \mathcal{C}$成立。由于质量有界且$\mathcal{C}$是稠密的，这一结论也适用于$\varphi \in C_c(\mathbb{R}^n)$。由@lem:fefl-point-sums可知，$T_y$是若干点的有限和，且具有整数重数。这对每个$\pi$都成立，因此$T$由@thm:fefl-rectifiable-slices可知是可求长的。

*边界。* 对于$m = 1$，$\partial T_j$是质量至多为$K$的点的和，且@lem:fefl-point-sums表明$\partial T$是可求长的。对于$m \ge 2$，电流$\partial T_j$是维数为$m - 1 \ge 1$的整数电流，因为$\partial \partial T_j = 0$。由已证明的部分可知，其极限$\partial T$是可求长的。
:::

Fatou 引理藏着一个不易察觉的陷阱。不同的$y$所对应的有界质量子列是不同的，且可能不存在共同的子列。这并无害处，因为对整个对角序列而言，收敛$u^j_\varphi(y) \to u_\varphi(y)$已经成立。极限$T_y$与选择无关。

## 边界定理

在@def:curr-integral中，边界必须是可求长的。事实上，边界具有有限质量就足够了。

::: theorem thm:fefl-boundary-rectifiability (边界可测性) {lean="none: Mathlib has no currents"}
设$T$是$\mathbb{R}^n$上维数为$m \ge 1$的可求长电流，且满足$\mathbf{M}(\partial T) < \infty$。则$\partial T$是可求长的。因此，整数电流就是那些是正规（normal）的可求长电流。
:::

::: proof
*维数 $1$.* 现在 $\mu = \partial T$ 是一个有限的有符号测度。设 $x \in \mathbb{R}^n$、$f(z) = |z - x|$ 和 $r > 0$。将切片的定义应用于函数 $1$，可得
$$ \langle T, f, r \rangle(1) = \partial( T \llcorner \{f \le r\} )(1) - \mu( \overline{B}(x, r) ) = - \mu( \overline{B}(x, r) ) . $$
由@prop:curr-integral-slices可知，对于几乎所有的$r$，这是一个整数。函数$r \mapsto \mu(\overline{B}(x, r))$在$r \ge 0$上从右连续。因此，$\mu(\overline{B}(x, r))$对每个$r \ge 0$都是整数，而对于$r = 0$，我们看到$\mu(\{x\})$也是整数。

由@prop:hcov-polar和@cor:hcov-lebesgue-points，对$|\mu|$-几乎每一个$x$
$$ \lim_{r \to 0} \Big| \frac{\mu( \overline{B}(x, r) )}{|\mu|( \overline{B}(x, r) )} \Big| = 1 . $$ {#eq:fefl-polar-limit}
设$x$是这样一个点，并假设$\mu(\{x\}) = 0$。则当$r \to 0$时，$\mu(\overline{B}(x, r)) \to 0$。绝对值小于$1$的整数只能是$0$，所以当$r$很小时$\mu(\overline{B}(x, r)) = 0$。这与@eq:fefl-polar-limit矛盾。因此，对$|\mu|$-几乎每一个点都有$|\mu(\{x\})| \ge 1$。这样的点至多有$|\mu|(\mathbb{R}^n)$个，且$\mu$是若干点的有限和，且这些点具有整数重数。

*维数 $m \ge 2$。* 电流 $\partial T$ 是正规的，维数为 $m - 1 \ge 1$。设 $\pi$ 为多指标 $J$ 所对应的坐标投影，它有 $m - 1$ 个分量。由 @lem:fefl-iterated 知，对几乎每一个 $y_1$，接着对几乎每一个 $y_2$，依此类推，存在一个维数为 $1$ 的正规可求长电流 $S_y$，满足 $\partial S_y = \pm (\partial T)_y$。由第一种情形可知，$(\partial T)_y$ 是若干点的有限和，且这些点具有整数重数。设 $B$ 为包含 $\operatorname{supp} T$ 的闭球。由 @lem:fefl-point-sums 知，在 $B$ 上质量不超过 $N$ 的这类和构成一个弱闭集。因此，使得 $(\partial T)_y$ 对某个 $N$ 是这种和的 $y$ 所成的集合，除去一个零测集后是博雷尔集。由 Fubini 定理可知，它包含几乎每一个 $y$。这对每个 $J$ 都成立，而 @thm:fefl-rectifiable-slices 表明 $\partial T$ 是可求长的。
:::

例如，一个有界且周长有限的集合$E \subset \mathbb{R}^n$对应于一个可求长电流$[\![E]\!]$，其$\mathbf{M}(\partial [\![E]\!]) = P(E) < \infty$。因此它的边界是可求长的。德乔尔吉（De Giorgi）首次在周长有限的集合的情形证明了这一点。

## 紧致定理

::: theorem thm:fefl-compactness (Federer 和 Fleming 的紧致性定理) {lean="none: Mathlib has no currents"}
设$0 \le m \le n$，设$B \subset \mathbb{R}^n$为一个闭球且$K > 0$。每一序列$T_j \in \mathcal{I}_m(B, K)$都有一个子列和一个整数电流$T \in \mathcal{I}_m(B, K)$，满足
$$ \mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0 , \qquad \mathbf{M}(T) \le \liminf_j \mathbf{M}(T_j) , \qquad \mathbf{M}(\partial T) \le \liminf_j \mathbf{M}(\partial T_j) $$ {#eq:fefl-compactness}
在子列上。
:::

这是**Federer–Fleming 紧致定理**[@federerfleming1960]。第一个证明用到了一个关于有限测度集结构的困难定理。White [@white1989] 找到了一个不需要该定理的简短证明。Ambrosio 和 Kirchheim [@ambrosiokirchheim2000a] 以有界变差的切片为主要工具。

::: proof
由@prop:curr-finite-mass可知，$T_j$是定义在$\mathbb{R}^n$上的向量测度，其总变差至多为$K$。由@thm:hcov-weak-compactness知，存在一个子列弱收敛于一个电流$T$，且$\operatorname{supp} T \subset B$。质量的两个上界由@eq:curr-lsc给出，分别对应$T_j$和$\partial T_j$。先取一个子列，使得$\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$收敛，于是$\mathbf{M}(T) + \mathbf{M}(\partial T) \le K$。由@thm:fefl-closure知，$T$是整数电流。现在@cor:fefl-weak-flat给出了平坦收敛。
:::

所以$\mathcal{I}_m(B, K)$配上距离$\mathbf{F}_{\mathbb{Z}}(T - T')$构成一个紧度量空间。每一个假设都是必需的。没有整数条件，@ex:fefl-segments中的线段就会消失。没有边界上界，短线段也会消失（@exr:fefl-dust）。没有球，圆可以移到无穷远处。此时它弱收敛于$0$，但在平坦范数下不收敛。

::: check chk:fefl-compactness
1. 设 $S_j = [\![\frac1j]\!] - [\![-\frac1j]\!] + [\![2]\!]$ 在直线上。极限是什么？损失了多少质量？
2. 本节中哪个定理能给出一个新的证明，说明有界有限周长集的边界落在一个可求长集合上？
3. 设$T$是维数为$1$的可求长电流，且$\mu = \partial T$具有有限质量。为什么$\mu$不能等于$\frac12 [\![p]\!] - \frac12 [\![q]\!]$，其中$p \ne q$？
:::
