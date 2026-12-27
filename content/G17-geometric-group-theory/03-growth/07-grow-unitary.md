---
title: 酉矩阵群
---

调和函数在$G$的作用下构成一个有限维空间。在下一节中，我们将把它变成酉矩阵的作用。因此，我们要问哪些酉矩阵群具有多项式增长。答案很明确：只有虚阿贝尔群。例如，海森堡群不与任何酉矩阵群同构。

本节中，$\|g\|$是有$n$行的复矩阵的算子范数，$U(n)$是酉矩阵群。对于$u \in U(n)$，我们有$\|ugv\| = \|g\|$对所有$g$和所有$v \in U(n)$成立。这个答案的依据是下面的不等式。在$1$附近，交换子比它的因子更接近$1$。

::: lemma lem:grow-commutator (接近 1 的交换子)
对于$g, h \in U(n)$我们有$\|[g, h] - 1\| \leq 2 \, \|g - 1\| \, \|h - 1\|$。
:::

::: proof
我们有$[g, h] - 1 = (gh - hg) g^{-1}h^{-1}$和$gh - hg = (g - 1)(h - 1) - (h - 1)(g - 1)$。
:::

::: example ex:grow-rotations (两次旋转)
$\mathbb{R}^3$的一个旋转$g$，旋转角为$\alpha \in [0, \pi]$，是酉矩阵，特征值为$1, e^{\pm i\alpha}$。因此$\|g - 1\| = 2 \sin \frac{\alpha}{2}$。设$h$是绕垂直于$g$轴的轴旋转角度$\beta$的旋转。那么$[g, h]$是旋转角为$\gamma$的旋转，且
$$ \sin \frac{\gamma}{4} = \sin \frac{\alpha}{2} \, \sin \frac{\beta}{2} . $$ {#eq:grow-rotation-angle}
这源于单位四元数的乘积，程序@fig:grow-commutator用矩阵验证了这一点。对于$\alpha = \beta = 30°$，得到$\gamma = 15.4°$；对于$\alpha = \beta = 3°$，得到$\gamma = 0.157°$（@fig:grow-commutator）。
:::

::: figure fig:grow-commutator {fig=g17-grow-commutator width=1.0}
两个绕垂直轴旋转相同角度的旋转变换的对易子$\alpha$。（a）由@eq:grow-rotation-angle绕$[g, h]$产生的旋转角度$\gamma$。虚线是$\gamma = \alpha$。在$62.6°$下方，对易子更接近$1$而非$g$和$h$。（b）球面上一点依次移动了$h^{-1}$、$g^{-1}$、$h$和$g$，每次都是绕某一轴旋转$30°$。最终位置接近起始位置。
:::

::: theorem thm:grow-unitary (多项式增长的酉矩阵群)
设$\Gamma$是$U(n)$的一个有限生成子群，且具有多项式增长。则$\Gamma$是虚阿贝尔群。
:::

*思路。* 靠近$1$的元素生成一个有限指数的子群。如果该子群有一个不是标量的中心元，那么这个元素的特征子空间会使矩阵变小。如果没有这样的中心元，我们就不断取交换子。这样得到一个序列$h_1, h_2, \dots$，它迅速趋于$1$，而其中元素的乘积太多，不可能有多项式增长。

::: proof
我们对$n$用归纳法。群$U(1)$是阿贝尔群。设$n \geq 2$，并设定理对更小的矩阵成立。设$\Gamma$的增长至多为$Ck^d$，其中$d \geq 1$是整数。令
$$ q = 2^{d+1} - 1 , \qquad 0 < \epsilon \leq \frac{1}{16q} , \qquad \epsilon < 2 \sin \frac{\pi}{n} . $$

*第 1 步：靠近$1$的元素。* 设$\Gamma_\epsilon$是$\Gamma$中由所有满足$\|g - 1\| \leq \epsilon$的$g \in \Gamma$生成的子群。群$U(n)$是紧的，所以它是有限多个直径至多为$\epsilon$的集合的并。若$g$和$g'$在同一个集合中，那么$\|g^{-1}g' - 1\| = \|g' - g\| \leq \epsilon$，所以$g' \in g\Gamma_\epsilon$。因此$\Gamma_\epsilon$在$\Gamma$中的指数有限。所以它是有限生成的。有限生成集中的每个元素都是$\Gamma$中有限多个元素的乘积，这些元素与$\epsilon$的距离至多为$1$。所以$\Gamma_\epsilon$有一个有限对称生成集$S'$，对所有$s \in S'$有$\|s - 1\| \leq \epsilon$。由@prop:grow-invariant，$\Gamma_\epsilon$关于$S'$的增长函数至多为$C'k^d$，其中某个$C'$。我们证明$\Gamma_\epsilon$是几乎阿贝尔的。

*第2步：一个不是标量的中心元。* 假设$\Gamma_\epsilon$的中心包含这样一个$z$。则$\mathbb{C}^n$是$z$的特征子空间$E_1, \dots, E_k$的正交直和，其中$k \geq 2$。每个$\Gamma_\epsilon$中的元素都与$z$可交换，所以它保持每个$E_i$。 $\Gamma_\epsilon$在$U(E_i)$中的像是$\Gamma_\epsilon$的商群，所以它具有多项式增长。由归纳法，它有一个有限指数的阿贝尔子群。这$k$个子群的原像的交在$\Gamma_\epsilon$中指数有限。它的两个元素的交换子在每个$E_i$上都是$1$，所以它是$1$。这个子群是阿贝尔群。

*第3步：一列交换子。* 现在设$\Gamma_\epsilon$的每个中心元都是标量。如果所有$s \in S'$都是标量，则$\Gamma_\epsilon$是阿贝尔群。否则，设$h_1 \in S'$不是标量。如果$h_k \in \Gamma_\epsilon$不是标量，则它不是中心元，所以有$s \in S'$使得$h_{k+1} = [s, h_k] \neq 1$。由@lem:grow-commutator
$$ 0 < \|h_{k+1} - 1\| \leq 2\epsilon \, \|h_k - 1\| . $$ {#eq:grow-shrinking}
假设$h_{k+1}$是标量$\zeta$。它是一个交换子，所以它的行列式是$\zeta^n = 1$。由$\zeta \neq 1$得到$\|h_{k+1} - 1\| = |\zeta - 1| \geq 2 \sin \frac{\pi}{n} > \epsilon$。但@eq:grow-shrinking说它小于$\epsilon$。所以$h_{k+1}$不是标量，这个序列无限延续下去。长度满足$|h_1| = 1$和$|h_{k+1}| \leq 2|h_k| + 2$，所以$|h_k| \leq 3 \cdot 2^{k-1}$。

*第4步：许多乘积。* 设$m \geq 1$。我们断言这$(q + 1)^m$个乘积
$$ h_1^{i_1} h_2^{i_2} \cdots h_m^{i_m} , \qquad 0 \leq i_1, \dots, i_m \leq q , $$
互不相同。假设其中两个相等，设$j$是第一个指数不同的下标，并设$e > 0$是这里指数的差。把左边相同的因子消去。那么$h_j^e$是$h_{j+1}, \dots, h_m$的幂及其逆的乘积，对每个$k > j$，至多有$2q$个因子$h_k^{\pm 1}$。令$\delta = \|h_j - 1\| \leq \epsilon$。对于酉矩阵，$\|gh - 1\| \leq \|g - 1\| + \|h - 1\|$。所以由@eq:grow-shrinking
$$ \|h_j^e - 1\| \leq 2q \sum_{k > j} \|h_k - 1\| \leq 2q \delta \cdot \frac{2\epsilon}{1 - 2\epsilon} \leq 2q\delta \cdot \frac{1}{8q} \cdot \frac87 = \frac27 \, \delta . $$
另一方面，$h_j^e - 1 = (h_j - 1) \big( e + \sum_{i=0}^{e-1} (h_j^i - 1) \big)$且$\|h_j^i - 1\| \leq i\delta$。结合$e \leq q$可得
$$ \|h_j^e - 1\| \geq e\delta - \delta \cdot \frac{e(e-1)}{2} \, \delta \geq e\delta \Big( 1 - \frac{q\epsilon}{2} \Big) \geq \frac{31}{32} \, \delta . $$
因为$\delta > 0$，这就产生了矛盾。

*第5步：计数。* 每个乘积的长度至多为$q \sum_{k=1}^{m} 3 \cdot 2^{k-1} \leq 3q \cdot 2^m$。所以
$$ 2^{(d+1)m} = (q + 1)^m \leq C' (3q \cdot 2^m)^d , $$
且对所有$m$都有$2^m \leq C'(3q)^d$。取足够大的$m$时这不成立。所以第3步中有某个$h_1$的情形不会发生。
:::

量$\epsilon$取决于$n$和$d$，但与$C$无关。这很重要，因为$S'$和$C'$是在选好$\epsilon$之后才选的。

::: check chk:grow-unitary
1. 计算@eq:grow-rotation-angle在$\alpha = \beta = 90°$和$\alpha = \beta = 180°$情况下的角度$\gamma$。
2. $H(\mathbb{Z})$的矩阵不是酉矩阵。为什么$U(n)$的任意子群都不与$H(\mathbb{Z})$同构？
3. 证明为$n = 2$和$d = 1$选择了哪一个$q$和哪一个$\epsilon$？
:::
