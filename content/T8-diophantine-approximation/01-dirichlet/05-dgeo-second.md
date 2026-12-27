---
title: 闵可夫斯基第二定理
---

闵可夫斯基第一定理给出了$\lambda_1^n$的上界。第二定理从上下两侧限制了乘积$\lambda_1 \cdots \lambda_n$。因此，如果第一个向量比它应有的长度短得多，那么另一个向量就会很长。

::: theorem thm:dgeo-second-theorem (闵可夫斯基第二定理) {lean="none: Mathlib has Minkowski's first theorem but no successive minima"}
设$K$是凸体，$\Lambda$是$\mathbb{R}^n$中的格，其最小值为$\lambda_1, \dots, \lambda_n$。

1. $\displaystyle \frac{2^n}{n!}\operatorname{covol}(\Lambda) \leq \lambda_1 \cdots \lambda_n\operatorname{vol} K$.
2. 如果$K$是椭球，那么$\lambda_1 \cdots \lambda_n\operatorname{vol} K \leq 2^n\operatorname{covol}(\Lambda)$。
:::

这就是**闵可夫斯基第二定理**。椭球是单位球在可逆线性映射下的像。第2部分的思路是：取到最小值的向量构成一条子空间链。我们沿这条链的第$i$个方向，把球拉伸$\lambda_i$倍，如@fig:dgeo-flag所示。新的椭球内部除了$0$外仍没有格点，因此可以应用第一定理。

::: proof
设$v_1, \dots, v_n$为@prop:dgeo-minima-attained中的向量。

*第1部分.* 凸体$K$包含点$\pm v_i/\lambda_i$，因此它包含所有满足$\sum|t_i| \leq 1$的$\sum_i t_iv_i/\lambda_i$。集合$\sum|t_i| \leq 1$体积为$\frac{2^n}{n!}$（T2，@lem:geon-volume，取$r_2 = 0$和$t = 1$）。所以$\operatorname{vol} K \geq \frac{2^n}{n!} \cdot \frac{D}{\lambda_1 \cdots \lambda_n}$，其中$D = |\det(v_1, \dots, v_n)|$。数$D$是$\Lambda$的一个子格的余容，所以$D \geq \operatorname{covol}(\Lambda)$（T2，@prop:geon-index）。

*第2部分.* 可逆线性映射使$\operatorname{vol} K$和$\operatorname{covol}(\Lambda)$乘以同一个因子（N2，@thm:linear-change-volume），并保持各最小值不变（@prop:dgeo-minima-rules）。所以可以假设$K$是单位球。设$U_i$是$v_1, \dots, v_i$的张成空间，设$u_1, \dots, u_n$是 Gram-Schmidt 过程由$v_1, \dots, v_n$得到的标准正交基（A1，@thm:gram-schmidt）。那么$u_1, \dots, u_i$是$U_i$的一组基。设$S$是满足$Su_i = u_i/\lambda_i$对所有$i$成立的线性映射，于是$\det S = (\lambda_1 \cdots \lambda_n)^{-1}$。

我们断言：对每个满足$x \neq 0$的$x \in \Lambda$，都有$|Sx|_2 \geq 1$。设$i$是使$x \in U_i$成立的最小下标，并把$x = t_1u_1 + \dots + t_iu_i$记为。由$x \notin U_{i-1}$及@prop:dgeo-minima-attained，得$|x|_2 \geq \lambda_i$。由于$\lambda_j \leq \lambda_i$对$j \leq i$成立，
$$ |Sx|_2^2 = \sum_{j=1}^{i} \frac{t_j^2}{\lambda_j^2} \geq \frac{1}{\lambda_i^2}\sum_{j=1}^{i} t_j^2 = \frac{|x|_2^2}{\lambda_i^2} \geq 1 . $$
所以开单位球中除$0$外不含$S\Lambda$的任何点。由闵可夫斯基凸体定理（T2，@thm:geon-minkowski），其体积$V_n$至多为$2^n\operatorname{covol}(S\Lambda) = 2^n\operatorname{covol}(\Lambda)/(\lambda_1 \cdots \lambda_n)$。这就是第2部分。
:::

::: figure fig:dgeo-flag {fig=t8-dgeo-flag width=0.85}
一个平面格，对单位圆盘有$\lambda_1 = 1$和$\lambda_2 = 2.02\ldots$。椭圆的半轴为$\lambda_1$，沿$v_1$方向；另一半轴为$\lambda_2$，与它垂直。除$0$外，椭圆内部没有格点。
:::

对于@ex:dgeo-minima-plane中的椭圆，$\lambda_1\lambda_2\operatorname{vol} K = 16.0\ldots$，两个界是$10$和$20$。

## 每一个凸体

我们把一般凸体夹在两个椭球之间，损失只依赖于$n$。$K$中体积最大的八面体给出这两个椭球（@fig:dgeo-octahedron）。

::: lemma lem:dgeo-octahedron (在两个椭球之间) {lean="none: Mathlib has no such approximation of a convex body by ellipsoids"}
对$\mathbb{R}^n$中的每个凸体$K$，都存在一个椭球$E$和一个平行多面体$P$，满足$E \subseteq K \subseteq P \subseteq nE$和$\operatorname{vol} P = 2^nn^{n/2}\operatorname{vol} E/V_n$。
:::

::: proof
函数$|\det(x_1, \dots, x_n)|$在紧集$K^n$上连续，所以在某点$(x_1, \dots, x_n)$处取到最大值（N2，@thm:extreme-value-rn）。最大值是正的，因为$K$包含一个以$0$为中心的球。所以$x_1, \dots, x_n$是$\mathbb{R}^n$的一组基。由凸性和对称性，$K$包含八面体$\{\sum t_ix_i : \sum|t_i| \leq 1\}$。

设$x = \sum t_ix_i$是$K$中的一点。如果把$x_i$换成$x$，行列式就乘以$t_i$。由于它是最大的，$|t_i| \leq 1$。所以$K$在平行多面体$P = \{\sum t_ix_i : |t_i| \leq 1 \text{ for all } i\}$中。

设$E = \{\sum t_ix_i : \sum t_i^2 \leq \frac1n\}$。对于其中的点$\sum|t_i| \leq \sqrt n\,(\sum t_i^2)^{1/2} \leq 1$，所以$E$在八面体中。如果所有$|t_i| \leq 1$，那么$\sum t_i^2 \leq n = \frac{n^2}n$，所以$P \subseteq nE$。设$D = |\det(x_1, \dots, x_n)|$，则$\operatorname{vol} P = 2^nD$和$\operatorname{vol} E = V_nn^{-n/2}D$。
:::

::: figure fig:dgeo-octahedron {fig=t8-dgeo-octahedron width=0.62}
平面内的一个凸体。其面积最大的八面体是顶点为$\pm x_1$和$\pm x_2$的平行四边形。外侧的平行四边形是$P$，虚线椭圆是$E$。
:::

::: corollary cor:dgeo-second-general (对任意凸体的第二定理) {lean="none: Mathlib has no successive minima"}
对$\mathbb{R}^n$中的每个凸体$K$和每个格$\Lambda$，都有$\lambda_1 \cdots \lambda_n\operatorname{vol} K \leq C_n\operatorname{covol}(\Lambda)$，其中$C_n = 4^nn^{n/2}/V_n$。
:::

::: proof
从@lem:dgeo-octahedron中取$E$和$P$。由于$E \subseteq K$，有$\lambda_i(K, \Lambda) \leq \lambda_i(E, \Lambda)$。用@thm:dgeo-second-theorem的第2部分界定$\lambda_i(E, \Lambda)$的乘积，并利用$\operatorname{vol} K \leq \operatorname{vol} P$。
:::

我们有$C_1 = 2$，$C_2 = 10.1\ldots$和$C_3 = 79.3\ldots$。后面的章节只需知道$C_n$只依赖于$n$，不依赖别的。闵可夫斯基证明了$2^n$对每个凸体都成立[@minkowski1896]。我们只陈述而不证明，后面也没有证明用到它。证明见[@cassels1997，第八章]。常数$2^n$是最优的：立方体$|x|_\infty \leq 1$和$\mathbb{Z}^n$的所有$\lambda_i = 1$都相等。下界也是最优的（@exr:dgeo-equality）。

::: pitfall pit:dgeo-product (乘积有界，单个最小值无界)
体积不能给出$\lambda_n$的上界。对于余容为$1$的格$\mathbb{Z}(s, 0) + \mathbb{Z}(0, \frac1s)$和单位圆盘，$\lambda_2 = s$可以任意大。要给出$\lambda_n$的界，需要$\lambda_1$的下界。
:::

::: check chk:dgeo-second
1. 检验单位圆盘和格$\mathbb{Z}(s, 0) + \mathbb{Z}(0, \frac1s)$在$s \geq 1$时的两个界。
2. 设$\operatorname{covol}(\Lambda) = 1$，$\operatorname{vol} K = 2^n$和$\lambda_1 \geq \delta$。用$C_n$给出$\lambda_n$的上界。
3. 在第2部分的证明中，为什么取使$x \in U_i$成立的最小$i$，而不是对所有$x$都取$i = n$？
:::
