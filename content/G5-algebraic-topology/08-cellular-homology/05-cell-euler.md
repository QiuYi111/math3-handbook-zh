---
title: 欧拉示性数
---

二十面体和有两个胞的球面在@sec:cell-examples中给出了相同的数$2$。细胞同调解释了原因，并表明球面上没有其他胞结构能给出不同的数。

::: definition def:cell-euler (CW复形的欧拉示性数)
设$X$是有限CW复形，有$c_k$个维数为$k$的胞。CW复形$X$的**欧拉示性数**是整数
$$ \chi(X) = \sum_{k \ge 0} (-1)^k c_k = c_0 - c_1 + c_2 - \cdots . $$
:::

按定义，$\chi(X)$依赖于胞。下一个定理表明，它只依赖于$X$的同调，因而只依赖于其同伦型。这是G3第10.4节的承诺：那里用曲率证明了，对三角剖分的曲面，数$V - E + F$在所有三角剖分下都相同，但只对光滑曲面如此。

::: theorem thm:cell-euler-invariance (欧拉示性数是同伦不变量) {lean="none: the proof needs cellular homology, which Mathlib does not have"}
设$X$为一个有限的CW复形。则
$$ \chi(X) = \sum_{k \ge 0} (-1)^k b_k(X) , $$ {#eq:cell-euler-betti}
其中$b_k(X)$是@def:shom-betti的贝蒂数。所以同伦型相同的两个有限CW复形有相同的欧拉示性数，不管它们的胞如何。
:::

::: proof
设$N$是$X$的维数，设$D_k$是$d_k$在胞基下的整数矩阵，有$c_{k-1}$行和$c_k$列。把$D_k$看作线性映射$\mathbb{Q}^{c_k} \to \mathbb{Q}^{c_{k-1}}$，其秩为$r_k$，零度为$z_k = \dim \ker D_k$。令$r_0 = r_{N+1} = 0$。由秩-零度定理，对每个$k$，$c_k = z_k + r_k$。

秩$r_k$也是$D_k$的不变因子个数，因为史密斯标准形可由可逆的行、列变换得到。所以@thm:shom-snf-homology和@thm:cell-cellular-singular给出$b_k(X) = c_k - r_k - r_{k+1} = z_k - r_{k+1}$。因此
$$ \sum_k (-1)^k c_k = \sum_k (-1)^k (b_k + r_{k+1} + r_k) = \sum_k (-1)^k b_k + \sum_k (-1)^k (r_k + r_{k+1}) . $$
在最后的和中，每个满足$1 \le k \le N$的$r_k$出现两次，符号分别为$(-1)^k$和$(-1)^{k-1}$，所以和为$0$。同伦等价的空间有同构的同调（@thm:shom-homotopy-invariance），所以@eq:cell-euler-betti的右边只依赖于同伦型。
:::

同样的计算对任何有限自由链复形都成立，即@prop:shom-euler。在域上，这是把@exr:quo-alternating-proof应用于正合列$0 \to \ker D_k \to \mathbb{Q}^{c_k} \to \operatorname{im} D_k \to 0$。步骤$c_k = z_k + r_k$就是@exr:cell-lean-rank-nullity在Lean中检验的那一步。

::: algorithm alg:cell-euler (欧拉示性数的两种算法)
1. 输入：有限CW复形的胞数$c_0, \ldots, c_N$和边界矩阵$D_1, \ldots, D_N$
2. 设 $\chi_1 = \sum_k (-1)^k c_k$
3. 求出由@alg:shom-homology得到的贝蒂数$b_k$，并设$\chi_2 = \sum_k (-1)^k b_k$
4. 返回 $\chi_1$ 和 $\chi_2$；由 @thm:cell-euler-invariance 可知它们相等
:::

兰兰和本的程序包`cellular`中的函数`EulerCells`和`EulerBetti`计算$\chi_1$和$\chi_2$。对于$\mathbb{R}P^n$，各胞给出$1 - 1 + 1 - \cdots \pm 1$：当$n$为偶数时是$1$，当$n$为奇数时是$0$。@prop:cell-rpn的贝蒂数给出相同结果：$b_0 = 1$；当$n$为奇数时是$b_n = 1$。对于$\mathbb{C}P^n$，两者都给出$n + 1$。@prop:cell-surfaces的各曲面给出$\chi(S^2) = 2$、$\chi(M_g) = 1 - 2 g + 1 = 2 - 2 g$和$\chi(N_h) = 2 - h$。环面$T^n$在$n \ge 1$时给出$\sum_k (-1)^k \binom{n}{k} = 0$。

## 多胞体

$\mathbb{R}^3$中的凸多胞体$P$有$V$个顶点、$E$条棱和$F$个面。在$P$内部取一点$o$。由凸性，从$o$出发的每条射线与边界$\partial P$恰交于一点，这给出从$\partial P$到以$o$为中心的球面上的同胚。顶点、开棱和开面构成$\partial P$上CW结构的胞腔。每个面是凸多边形，即一个闭圆盘，其边界是一圈棱。

::: corollary cor:cell-euler-polyhedra (欧拉公式) {lean="none: the proof needs the invariance of the Euler characteristic, which this library has not stated yet"}
对一个有$V$个顶点、$E$条棱和$F$个面的凸多胞体，$V - E + F = 2$。
:::

::: proof
$\partial P$的胞腔给出$\chi(\partial P) = V - E + F$。由@thm:cell-euler-invariance，这等于$S^2$上一个点和一个$2$-胞腔结构的$\chi$，即$1 + 1 = 2$。
:::

@fig:cell-polyhedra列出了五种柏拉图立体。它们的$(V, E, F)$分别等于$(4, 6, 4)$、$(8, 12, 6)$、$(6, 12, 8)$、$(20, 30, 12)$和$(12, 30, 20)$，每种都给出$2$。欧拉在1758年对所有凸多胞体提出了这个公式。凸性的作用只在于它们与$S^2$同胚。多胞体环面，例如由方管构成的画框，满足$V - E + F = 0 = \chi(T^2)$。

::: figure fig:cell-polyhedra {fig=g5-cell-polyhedra width=1}
五种柏拉图立体及其顶点、棱和面的个数。四面体$4 - 6 + 4$，立方体$8 - 12 + 6$，正八面体$6 - 12 + 8$，正十二面体$20 - 30 + 12$，正二十面体$12 - 30 + 20$。每个交错和都等于$2$，即球面的欧拉示性数。
:::

同样的论证适用于每一维。维度为$d$的凸多胞体的边界同胚于$S^{d-1}$，其各$k < d$维面是胞腔。若它有$f_k$个$k$维面，则
$$ f_0 - f_1 + f_2 - \cdots + (-1)^{d-1} f_{d-1} = \chi(S^{d-1}) = 1 + (-1)^{d-1} . $$ {#eq:cell-euler-poincare}
$4$-立方体的边界有$16$个顶点、$32$条边、$24$个正方形和$8$个立方体，且$16 - 32 + 24 - 8 = 0$。庞加莱证明了他的复形满足公式@eq:cell-euler-betti［@poincare1895；@poincare1899b］，而@eq:cell-euler-poincare是它最早的应用之一。@exr:cell-compute-polytopes在更多例子上检验它。

## 覆盖

有限复形的$k$叶覆叠把每个胞腔提升$k$次。所以它把每个计数$c_n$都乘以$k$。

::: proposition prop:cell-covering-euler (覆叠空间的欧拉示性数) {lean="none: this library has not stated it yet"}
设$X$是连通有限CW复形，$p \colon \tilde{X} \to X$是有$k$叶的覆叠映射，$1 \le k < \infty$。则$\tilde{X}$是有限CW复形，有$k c_n$个$n$维胞腔，其中$c_n$是$X$中$n$-胞腔的个数。因此$\chi(\tilde{X}) = k \, \chi(X)$。
:::

::: proof
设$\Phi_\alpha \colon D^n \to X$是特征映射。圆盘$D^n$单连通且局部道路连通。于是对$\Phi_\alpha(0)$上的$k$个点$\tilde{x}$中的每一个，恰有一个$\Phi_\alpha$的提升$\tilde{\Phi}$满足$\tilde{\Phi}(0) = \tilde{x}$（@cor:covr-simply-connected-lift）。由@thm:covr-lifting-criterion中的唯一性，两个这样的提升若在一点相等就处处相等，所以它们对开圆盘的像互不相交。开胞腔$e_\alpha$上方的每一点$\tilde{y}$都落在这些像中的某一个里。事实上，若$p(\tilde{y}) = \Phi_\alpha(u)$，满足$\tilde{\Phi}(u) = \tilde{y}$的提升就是$k$个提升之一。在每个提升在开圆盘上都是单射，因为$\Phi_\alpha$是单射。

所以$\tilde{X}$是$k c_n$个开胞腔$\tilde{\Phi}(\operatorname{int} D^n)$的不交并。令$\tilde{X}^n = p^{-1}(X^n)$。每个提升把$S^{n-1}$映入$\tilde{X}^{n-1}$，因为$\Phi_\alpha$把它映入$X^{n-1}$。空间$X$是紧豪斯多夫的（@prop:cw-finite-hausdorff）。豪斯多夫空间的覆叠空间是豪斯多夫的，且$\tilde{X}^n$是紧致像$\tilde{\Phi}(D^m)$的有限并，其中$m \le n$。所以@lem:cw-recognize表明$\tilde{X}^n$由$\tilde{X}^{n-1}$沿其在$S^{n-1}$上的限制粘上提升的胞腔得到。该复形是有限的，所以满足@def:cw-complex的条件3。胞腔计数给出$\chi(\tilde{X}) = \sum_n (-1)^n k c_n = k \, \chi(X)$。
:::

@fig:cell-covering显示了一个二重覆叠$M_3 \to M_2$。把$M_3$放在空间中，以过中间孔洞的轴旋转$\rho$，角度为$\pi$，它不与曲面相交。轨道空间是$M_2$。覆叠把$M_2$的欧拉示性数$-2$乘以$2$，得到$-4 = \chi(M_3)$。一般地，对于覆叠$M_{\tilde{g}} \to M_g$，$\chi(\tilde{X}) = k \chi(X)$迫使$2 - 2 \tilde{g} = k (2 - 2 g)$。所以$\tilde{g} = k (g - 1) + 1$，亏格为$M_{\tilde{g}}$的曲面只有在$\tilde{g} = 1$时才覆叠环面。球面不能覆叠自身和$N_1 = \mathbb{R}P^2$以外的任何$M_g$或$N_h$曲面，因为$2 = k \chi(X)$迫使$k \le 2$。

::: figure fig:cell-covering {fig=g5-cell-covering width=0.9}
亏格为$2$的曲面$M_2$到亏格为$3$的曲面$M_3$的二重覆叠。绕$M_3$中间孔洞的垂直轴旋转$\pi$时，这个旋转在曲面上没有不动点。它交换两个外环柄，并把中间的环柄映到自身。$M_2$的每个胞腔有两个提升，且$\chi(M_3) = -4 = 2 \chi(M_2)$。
:::

这个命题再次给出了自由群的子群的秩。设$X$是$n$个圆构成的花束，有一个顶点和$n$条棱，所以$\chi(X) = 1 - n$且$\pi_1(X) = F_n$。指数为$k$的子群$H$对应于有$k$叶的连通覆叠$\tilde{X} \to X$（@thm:covr-classification，@prop:covr-sheets）。该覆叠是连通图，即其施赖尔图（@prop:covr-schreier）。由@prop:cw-graph-bouquet，它与$1 - \chi(\tilde{X})$个圆构成的花束同伦等价：即去掉极大树后的棱，极大树有$c_0 - 1$条棱。因此$H \cong \pi_1(\tilde{X})$是秩为的自由群。
$$ 1 - \chi(\tilde{X}) = 1 - k (1 - n) = k (n - 1) + 1 , $$
即@prop:pres-schreier-index的公式。当$n = 2$且$k = 2$时，秩为$3$：$F_2$中指数为$2$的子群是三个元素的自由群。

::: check chk:cell-euler
1. 用胞腔和贝蒂数求$S^1 \times S^1 \times S^2$的$\chi$。
2. 足球由五边形和六边形缝成，每个顶点有三个面。用$V - E + F = 2$证明它有$12$个五边形。
3. 克莱因瓶$N_2$能否覆叠$\mathbb{R}P^2$？$N_3$能否覆叠$N_2$？
:::
