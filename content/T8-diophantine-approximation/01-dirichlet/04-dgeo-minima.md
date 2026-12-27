---
title: 相继极小值
---

闵可夫斯基定理找到格的一个短向量。现在我们要找$n$个线性无关的短向量。把凸体放大，直到它包含一个格向量，再包含两个线性无关的格向量，依此类推。出现这些情况的尺寸就叫相继极小值。

## 凸体的范数

设$K$是$\mathbb{R}^n$中的凸体。对于$x \in \mathbb{R}^n$，有$|x|_K = \min\{ t \geq 0 : x \in tK \}$。对于立方体$|x_i| \leq 1$，其值为$|x|_\infty$，对于单位球体，其值为$|x|_2$。

::: proposition prop:dgeo-gauge (一个物体的范数) {lean="none: Mathlib has the gauge of a convex set, but not this statement"}
最小值存在，且$x \in tK$当且仅当$|x|_K \leq t$，对于$t \geq 0$。函数$x \mapsto |x|_K$是$\mathbb{R}^n$上的范数，且存在$0 < r \leq R$满足$\frac1R|x|_2 \leq |x|_K \leq \frac1r|x|_2$，对所有$x$成立。
:::

::: proof
设$K$包含以$y$为中心、半径为$r > 0$的球。由对称性与凸性可知，它也包含以$-y$和$0$为中心、半径为$r$的球。由于$K$有界，它位于某个半径为$R$、中心为$0$的球内。这给出了两个界限。因为$0 \in K$和$K$是凸集，所以$tK \subseteq t'K$对$t \leq t'$成立。令$x \neq 0$。满足$x/t \in K$的数$t$至少为$|x|_2/R$，且构成一个闭集。因此最小值存在，所有更大的$t$均在该集合中。

对称性给出 $|sx|_K = |s|\,|x|_K$。若 $x \in sK$ 且 $y \in tK$，则由凸性得 $x + y \in (s + t)K$。这是三角不等式。
:::

## 最小值

::: definition def:dgeo-successive-minima (相继极小值) {lean="none: Mathlib has no successive minima of a lattice"}
设$K$为凸体，$\Lambda$为$\mathbb{R}^n$中的格。对$i = 1, \dots, n$，设$\lambda_i(K, \Lambda)$是最小的$t > 0$，使得$tK$包含$i$个$\Lambda$中的线性无关向量。这些数$\lambda_1(K, \Lambda) \leq \dots \leq \lambda_n(K, \Lambda)$叫作$K$关于$\Lambda$的**相继极小值**。
:::

如果凸体和格固定，就写作$\lambda_i$。指数$\lambda(\alpha)$没有下标。

::: proposition prop:dgeo-minima-attained (取得最小值的向量) {lean="none: Mathlib has no successive minima of a lattice"}
极小值存在，并且存在线性无关的$v_1, \dots, v_n \in \Lambda$，使$|v_i|_K = \lambda_i$对所有$i$成立。可以这样选取它们：每个满足$|x|_K < \lambda_i$的$x \in \Lambda$都是$v_1, \dots, v_{i-1}$的线性组合。
:::

::: proof
每个$tK$都有界，所以只包含$\Lambda$中的有限多个点。依次选取$v_1, v_2, \dots$：$v_i$是$\Lambda$中不在$v_1, \dots, v_{i-1}$张成的空间$U_{i-1}$里的向量，且其范数$|v_i|_K$最小。对$i \leq n$，这样的向量存在，因为$\Lambda$张成$\mathbb{R}^n$。由于$v_{i+1}$也不在$U_{i-1}$中，所以$|v_i|_K \leq |v_{i+1}|_K$。因此，当$t = |v_i|_K$时，凸体$tK$包含$i$个线性无关向量。对$t < |v_i|_K$，由$v_i$的选法，$tK$中$\Lambda$的所有向量都在$U_{i-1}$中，所以其中任意$i$个都不线性无关。这就证明了$\lambda_i = |v_i|_K$和最后一条断言。
:::

::: example ex:dgeo-minima-plane (平面上的两个极小值)
设$\Lambda = \mathbb{Z}(2, -1) + \mathbb{Z}(3, 1)$，其格基本体积为$5$。设$K$是椭圆$\frac{x^2}4 + y^2 \leq 1$。于是$|(x, y)|_K^2 = \frac{x^2}4 + y^2$。$\Lambda$的非零点上的最小值是$\pm(2, -1)$处的$2$，以及$\pm(3, 1)$处的$3.25$。所以$\lambda_1 = \sqrt2 = 1.41\ldots$，$\lambda_2 = \sqrt{3.25} = 1.80\ldots$。
:::

@fig:dgeo-minima画出了这两个椭圆。这里这两个向量是$\Lambda$的一组基；对平面上的每个格和每个椭圆，这都是对的（@exr:dgeo-plane-basis）。在$4$维及更高维就不成立（@exr:dgeo-four）。

::: figure fig:dgeo-minima {fig=t8-dgeo-minima width=0.8}
@ex:dgeo-minima-plane的格与椭圆$K$。椭圆$\lambda_1K$经过一对格点，$\lambda_2K$又在新的方向上经过另一对格点。
:::

::: example ex:dgeo-not-a-basis (不能构成基的极小向量)
设$\Lambda = \mathbb{Z}^5 + \mathbb{Z}h$，其中$h = (\frac12, \dots, \frac12)$，并设$K$为单位球。$\mathbb{Z}^5 + h$中的向量有五个坐标的绝对值至少为$\frac12$，所以其长度至少为$\frac{\sqrt5}2 > 1$。所以五个极小值都是$1$，只有向量$\pm e_i$能达到它们。它们生成$\mathbb{Z}^5$，这是指数为$2$的子群。$\Lambda$的任何一组基都不能达到这些极小值。
:::

## 最小值如何变化

::: proposition prop:dgeo-minima-rules (关于极小值的规则) {lean="none: Mathlib has no successive minima of a lattice"}
设$K$和$K'$为凸体，$\Lambda$是$\mathbb{R}^n$中的格点。

1. 对$s > 0$，$\lambda_i(sK, \Lambda) = \lambda_i(K, \Lambda)/s$。如果$K \subseteq K'$，那么$\lambda_i(K', \Lambda) \leq \lambda_i(K, \Lambda)$。
2. 对$\mathbb{R}^n$的每个可逆线性映射$S$，$\lambda_i(SK, S\Lambda) = \lambda_i(K, \Lambda)$。
3. 假设$K$包含每个$x$，也包含所有$(t_1x_1, \dots, t_nx_n)$，且$0 \leq t_i \leq 1$，如同盒子或球一样。让$S$将一个坐标乘以$s \geq 1$。则$\frac1s\lambda_i(K, \Lambda) \leq \lambda_i(SK, \Lambda) \leq \lambda_i(K, \Lambda)$。
4. $\lambda_1(K, \Lambda)^n\operatorname{vol} K \leq 2^n\operatorname{covol}(\Lambda)$.
:::

::: proof
1. 这由$t(sK) = (ts)K$和$tK \subseteq tK'$推出。
2. 映射$S$把$tK$中$\Lambda$的线性无关向量映为$tSK$中$S\Lambda$的线性无关向量，反过来也成立。
3. 映射$S^{-1}$和$\frac1sS$分别把每个坐标乘以$1$或$\frac1s$，所以它们都把$K$映到自身。这说明$K \subseteq SK \subseteq sK$。现在用规则1。
4. 对于$0 < t < \lambda_1$，凸体$tK$中除了$0$外不含$\Lambda$的任何点。由紧致凸体的闵可夫斯基定理（T2，@cor:geon-compact），$t^n\operatorname{vol} K < 2^n\operatorname{covol}(\Lambda)$。令$t \to \lambda_1$趋于。
:::

@sec:dgeo-systems中的方程组可归入这里。对于实$n \times m$矩阵$A$，令
$$ \Lambda_A = \{ (q, Aq - p) : q \in \mathbb{Z}^m, \ p \in \mathbb{Z}^n \} \subset \mathbb{R}^{m+n} . $$ {#eq:dgeo-lattice-of-system}
这是余容为$1$的格。长方体$|x|_\infty \leq Q$，$|y|_\infty \leq Q^{-m/n}$，在$\mathbb{R}^m \times \mathbb{R}^n$中，其体积为$2^{m+n}$。所以规则4给出$\lambda_1 \leq 1$，这正是@thm:dgeo-dirichlet，只是两个不等号都是弱不等号。

::: check chk:dgeo-minima
1. 求正方形$|x|_\infty \leq 1$关于$\mathbb{Z}(3, 0) + \mathbb{Z}(1, 1)$的$\lambda_1$和$\lambda_2$。
2. $\lambda_1 = \lambda_2$能否对平面中的格与单位圆盘成立？给出一个不是正方形格的例子。
3. 在@ex:dgeo-not-a-basis中将$5$替换为$3$。求三个最小值。
:::
