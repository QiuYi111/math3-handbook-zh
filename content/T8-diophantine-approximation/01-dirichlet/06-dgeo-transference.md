---
title: 对偶转换
---

对于$\alpha \in \mathbb{R}^n$，我们可以求一个好的公分母，也可以求$a \cdot \alpha - r$的较小值。这两个问题对应的格互为对偶。所以关于一个问题的结论可给出另一个问题的结论。

## 极体与对偶格点

::: definition def:dgeo-polar (极体) {lean="none: Mathlib has polar sets, but not as convex bodies"}
$\mathbb{R}^n$中凸体$K$的**极体**是$K^* = \{ y \in \mathbb{R}^n : x \cdot y \leq 1 \text{ for all } x \in K \}$。
:::

::: proposition prop:dgeo-polar (极体的规则) {lean="none: Mathlib has polar sets, but not as convex bodies"}
设$K$是$\mathbb{R}^n$中的凸体。

1. $K^*$是一个凸体，且$|x \cdot y| \leq |x|_K|y|_{K^*}$对所有$x, y \in \mathbb{R}^n$成立。
2. 若$K \subseteq K'$，则$K'^* \subseteq K^*$。对于可逆矩阵$S$，有$(SK)^* = (S^{\mathsf T})^{-1}K^*$。
3. 单位球的极体是单位球。
4. 设$K$是长方体$|x_i| \leq c_i$，$K'$是长方体$|y_i| \leq \frac1{c_i}$，其中$i = 1, \dots, n$。那么$\frac1nK' \subseteq K^* \subseteq K'$。
:::

::: proof
1. $K^*$是闭的且是凸的，并且因为$K$对称而对称。如果$K$夹在半径为$r$和$R$的球之间，那么$K^*$夹在半径为$\frac1R$和$\frac1r$的球之间。这个不等式成立，因为对$u \in K$和$v \in K^*$有$\pm u \cdot v \leq 1$。
2. 第一个结论来自定义。由于$Sx \cdot y = x \cdot S^{\mathsf T}y$，点$y$在$(SK)^*$中当且仅当$S^{\mathsf T}y \in K^*$。
3. 这是柯西–施瓦茨不等式，等号当且仅当$x = y$。
4. $x \cdot y$在长方体上的最大值是$\sum c_i|y_i|$。如果所有$c_i|y_i| \leq \frac1n$，它至多为$1$；如果某个$c_i|y_i| > 1$，它就大于$1$。
:::

$\Lambda$的对偶格是$\Lambda^* = \{ y \in \mathbb{R}^n : x \cdot y \in \mathbb{Z} \text{ for all } x \in \Lambda \}$。如果$\Lambda = B\mathbb{Z}^n$，那么$y \in \Lambda^*$表示$B^{\mathsf T}y \in \mathbb{Z}^n$。所以
$$ \Lambda^* = (B^{\mathsf T})^{-1}\mathbb{Z}^n , \qquad \operatorname{covol}(\Lambda)\operatorname{covol}(\Lambda^*) = 1 . $$ {#eq:dgeo-dual-lattice}
@fig:dgeo-polar画出一个凸体和一个格及其对偶。

::: figure fig:dgeo-polar {fig=t8-dgeo-polar width=0.98}
左：一个椭圆 $K$ 和一个晶格 $\Lambda$，其向量 $v_1, v_2$ 达到最小值。右：极椭圆 $K^*$ 和对偶晶格 $\Lambda^*$，带有 $w_1, w_2$。这里 $v_1 \cdot w_1 = 0$，且 $v_1 \cdot w_2$ 和 $v_2 \cdot w_1$ 是 $\pm1$。
:::

::: theorem thm:dgeo-dual-minima (对偶格的最小值) {lean="none: Mathlib has no successive minima of a lattice"}
设$K$为一个凸体，$\Lambda$为$\mathbb{R}^n$中的一个格点群。设$\lambda_i = \lambda_i(K, \Lambda)$和$\lambda_i^* = \lambda_i(K^*, \Lambda^*)$。对于$i = 1, \dots, n$
$$ 1 \leq \lambda_i\,\lambda_{n+1-i}^* \leq c(n) , \qquad c(n) = \frac{n4^n}{V_n^2} . $$
如果$K$是椭球体，则$c(n)$可以被$4^n/V_n^2$替代。
:::

::: proof
*下界。* 设$v_1, \dots, v_n$和$w_1, \dots, w_n$分别达到$K, \Lambda$和$K^*, \Lambda^*$的最小值。$v_1, \dots, v_i$和$w_1, \dots, w_{n+1-i}$张成的空间维数分别为$i$和$n + 1 - i$。这两个维数之和大于$n$，所以这两个空间不正交。存在$j \leq i$和$k \leq n + 1 - i$满足$v_j \cdot w_k \neq 0$。该数是整数，所以$1 \leq |v_j \cdot w_k| \leq \lambda_j\,\lambda_k^* \leq \lambda_i\,\lambda_{n+1-i}^*$。

*椭球的上界。* 设$K = SB$，其中$B$是单位球。则$K^* = (S^{\mathsf T})^{-1}B$，因此$\operatorname{vol} K\operatorname{vol} K^* = V_n^2$。对两对下标分别应用@thm:dgeo-second-theorem的第2部分，并使用@eq:dgeo-dual-lattice。所有$\lambda_i\,\lambda_{n+1-i}^*$的乘积不超过$4^n/V_n^2$。所有$n$个因子都至少为$1$，所以它们的上界相同。

*任意凸体的上界。* 取@lem:dgeo-octahedron中的椭球$E \subseteq K \subseteq nE$。则$\lambda_i(K, \Lambda) \leq \lambda_i(E, \Lambda)$。另外$K^* \supseteq (nE)^* = \frac1nE^*$，因此$\lambda_j(K^*, \Lambda^*) \leq n\lambda_j(E^*, \Lambda^*)$。乘积至多为$n \cdot 4^n/V_n^2$。
:::

这里$c(1) = 1$、$c(2) = 3.24\ldots$、$c(3) = 10.9\ldots$。所以$\lambda_n$大当且仅当$\lambda_1^*$小。

## 辛钦不等式

设$N = n + 1$。固定一个分母，对应的格及其对偶格为
$$ \Lambda = \{ (q, q\alpha - p) : q \in \mathbb{Z}, p \in \mathbb{Z}^n \} , \qquad \Lambda^* = \{ (r - a \cdot \alpha, a) : r \in \mathbb{Z}, a \in \mathbb{Z}^n \} . $$ {#eq:dgeo-two-lattices}
确实 $(q, q\alpha - p) \cdot (y_0, y) = q(y_0 + \alpha \cdot y) - p \cdot y$。对所有 $q$ 和 $p$，这都为整数，当且仅当 $y = a \in \mathbb{Z}^n$ 和 $y_0 + \alpha \cdot a \in \mathbb{Z}$。

::: theorem thm:dgeo-khinchin-transference (辛钦的转置原理) {lean="none: Mathlib has neither the exponents nor the successive minima"}
设$\alpha \in \mathbb{R}^n$的指数为$\omega = \omega(\alpha)$和$\lambda = \lambda(\alpha)$。则
$$ \frac{\omega}{(n - 1)\omega + n} \leq \lambda \leq \frac{\omega - n + 1}{n} . $$ {#eq:dgeo-khinchin}
对于$\omega = \infty$，左边表示$\frac1{n-1}$如果$n \geq 2$且$\infty$如果$n = 1$，右边表示$\infty$。
:::

这是**辛钦的转移原理**[@khinchin1926b]。对于$\omega = n$，两边都是$\frac1n$。如果$1, \alpha_1, \dots, \alpha_n$线性相关，则$\omega = \infty$，且对于$n \geq 2$，其内容为$\lambda \geq \frac1{n-1}$。

两部分证明思路相同。一个好的近似对应一个格中的短向量，因此另一个格的最大最小值很大。由第二定理，它的最小最小值就很小。

::: proof
设$K$为盒子$|x_0| \leq X$，$|x_i| \leq Y$，其中$i = 1, \dots, n$，其体积为$2^NXY^n$。这里$C$是只依赖于$n$、$w$和$l$的正数，每一行可以不同。两个格的余体积都是$1$。

*左不等式。* 设$0 < w < \omega$。在$\mathbb{Z}^n$中有无穷多个$a \neq 0$，使得对某个整数$r$有$|r - a \cdot \alpha| \leq A^{-w}$，其中$A = |a|_\infty$。对这样的$a$，取$X = YA^{w+1}$。因为$K^*$包含$\frac1N$倍的盒子$|y_0| \leq \frac1X$，即$|y_i| \leq \frac1Y$，所以$\Lambda^*$中的向量$(r - a \cdot \alpha, a)$给出$\lambda_1^* \leq N\max(XA^{-w}, YA) = NYA$。由@thm:dgeo-dual-minima得$\lambda_N \geq \frac1{NYA}$。取@cor:dgeo-second-general
$$ \lambda_1^n \leq \lambda_1 \cdots \lambda_{N-1} \leq \frac{C}{XY^n\lambda_N} \leq \frac{C\,YA}{XY^n} = C\,A^{-w}Y^{-n} . $$
取$Y = C^{1/n}A^{-w/n}$，其中$C$是这个最后的常数。则$\lambda_1 \leq 1$。存在$(q, p) \neq (0, 0)$，满足$|q| \leq X = C\,A^{w+1-w/n}$和$|q\alpha - p|_\infty \leq Y = C\,A^{-w/n}$。当$A$很大时，有$Y < 1$，所以$q \neq 0$。可以取$q > 0$。两个指数之比为$l(w) = \frac{w/n}{w + 1 - w/n} = \frac{w}{(n-1)w + n}$，所以$\max_i\lVert q\alpha_i \rVert \leq Cq^{-l(w)}$。当$A$趋于$\infty$时，误差趋于$0$。若有无穷多个$q$，则$\lambda \geq l(w)$。否则某个$q$的误差为$0$，所以$\alpha \in \mathbb{Q}^n$且$\lambda = \infty$。令$w \to \omega$。

*右不等式。* 可以假设$\omega$有限。设$0 < l < \lambda$。存在无穷多个$q \geq 1$，使得对某个$p$有$|q\alpha - p|_\infty \leq q^{-l}$。对这样的$q$，取$X = Yq^{1+l}$。$\Lambda$中的向量$(q, q\alpha - p)$给出$\lambda_1 \leq \max(q/X, q^{-l}/Y) = q^{-l}/Y$。所以$\lambda_N^* \geq Yq^l$。由于$\operatorname{vol} K^* \geq C/(XY^n)$，对$K^*$和$\Lambda^*$重复同样的步骤，得到$(\lambda_1^*)^n \leq C\,XY^n/(Yq^l) = C\,q\,Y^n$。选取$Y$，使$C\,q\,Y^n = 1$。则$\lambda_1^* \leq 1$。又因为$K^*$在盒子$|y_0| \leq \frac1X$，$|y_i| \leq \frac1Y$中，存在$(r, a) \neq (0, 0)$满足$|a|_\infty \leq \frac1Y = C\,q^{1/n}$和$|r - a \cdot \alpha| \leq \frac1X = C\,q^{1/n - 1 - l}$。当$q$很大时，第二个界小于$1$，所以$a \neq 0$。它等于$C(q^{1/n})^{-(nl + n - 1)}$，所以$\lVert a \cdot \alpha \rVert \leq C|a|_\infty^{-(nl+n-1)}$。由于$\omega$有限，没有$a \neq 0$满足$\lVert a \cdot \alpha \rVert = 0$。因此当$q$趋于$\infty$时，有无穷多个$a$，并且$\omega \geq nl + n - 1$。令$l \to \lambda$。
:::

当$n = 2$时，这些不等式给出$\frac{\omega}{\omega + 2} \leq \lambda \leq \frac{\omega - 1}2$。对每个$\omega \geq 2$，两端都能取到@jarnik1936。@exr:dgeo-khinchin-ends证明了其中的一部分。

## 转置系统

::: corollary cor:dgeo-bad-transpose (转置矩阵) {lean="none: Mathlib has no badly approximable matrices"}
实矩阵$A$是坏逼近的，当且仅当$A^{\mathsf T}$是坏逼近的。
:::

::: proof
只需证明一个方向。设$A$有$n$行和$m$列，设$N = m + n$，并设$\delta$如@lem:dgeo-bad-box中所示。对每个$T \geq 1$，设$K_T$为盒$|x|_\infty \leq T^n$, $|y|_\infty \leq T^{-m}$在$\mathbb{R}^m \times \mathbb{R}^n$中。其体积为$2^N$。该引理表明$\lambda_1(K_T, \Lambda_A) \geq \delta$对@eq:dgeo-lattice-of-system的格成立。由@cor:dgeo-second-general $\lambda_N(K_T, \Lambda_A) \leq M$并结合$M = C_N2^{-N}\delta^{1-N}$。因此，由$K_T^*$在$\Lambda_A^*$上的第一极小值至少为$\frac1M$。如同@thm:dgeo-dual-minima，@eq:dgeo-two-lattices, $\Lambda_A^* = \{ (r - A^{\mathsf T}s, s) : r \in \mathbb{Z}^m, s \in \mathbb{Z}^n \}$。由@prop:dgeo-polar，体$K_T^*$包含$\frac1NK'$，其中$K'$是盒$|x|_\infty \leq T^{-n}$, $|y|_\infty \leq T^m$。因此对$(r, s) \neq (0, 0)$，$T^{-m}|s|_\infty$与$T^n|A^{\mathsf T}s - r|_\infty$的最大值至少为$\frac1{MN}$。这就是@lem:dgeo-bad-box对$A^{\mathsf T}$有$m$行和$n$列。
:::

由@thm:dgeo-perron，若$1, \alpha_1, \dots, \alpha_n$是实数域的一组基，则$\alpha$是坏逼近向量。所以对每个$n$，指数$\frac1n$都是最优的。对$\alpha = (\sqrt[3]2, \sqrt[3]4)$，在$q < 3 \cdot 10^5$时，$\sqrt q\max_i\lVert q\alpha_i \rVert$的最小值为$0.295\ldots$，在$q = 46$处取到。

::: check chk:dgeo-transference
1. 求椭圆$\frac{x^2}4 + y^2 \leq 1$的极体。
2. 设$\Lambda = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 1)$。求$\Lambda^*$的一组基及其余体积。
3. 哪些关于$\lambda(\alpha)$的界可以由$\omega(\alpha) = 3$推出$n = 2$？
:::
