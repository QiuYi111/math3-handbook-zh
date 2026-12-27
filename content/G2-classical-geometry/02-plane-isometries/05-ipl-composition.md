---
title: 组合与共轭
---

@prop:ipl-two-reflections中的自由使等距变换的乘积变成了一场关于直线的游戏。第一个例子是关于不同点的两个旋转的乘积。

::: proposition prop:ipl-rotation-product (两个旋转的乘积) {lean="none: the proof is long and is left to a later pass"}
设 $P \ne Q$，且设 $\alpha$ 和 $\beta$ 为严格位于 $0$ 与 $2\pi$ 之间的角。

1. 若$\alpha + \beta$不是$2\pi$，则$\rho_{Q, \beta} \rho_{P, \alpha}$是绕点$R$转角为$\alpha + \beta$的旋转。若$\alpha + \beta < 2\pi$，则$R$是三角形$PQR$的第三个顶点，该三角形在$P$和$Q$处的角分别为$\alpha/2$和$\beta/2$。
2. 若$\alpha + \beta = 2\pi$，则$\rho_{Q, \beta} \rho_{P, \alpha}$是平移。
:::

::: proof
设$\ell$是直线$PQ$。由@prop:ipl-two-reflections可写$\rho_{P, \alpha} = \sigma_\ell \sigma_m$，其中$m$经过$P$，且从$m$到$\ell$的角为$\alpha/2$。同样，可写$\rho_{Q, \beta} = \sigma_n \sigma_\ell$，其中$n$经过$Q$，且从$\ell$到$n$的角为$\beta/2$。于是
$$\rho_{Q, \beta} \rho_{P, \alpha} = \sigma_n \sigma_\ell \sigma_\ell \sigma_m = \sigma_n \sigma_m.$$
直线$m$和$n$与$\ell$的夹角分别为$\alpha/2$和$\beta/2$，如@fig:ipl-rotations所示。当且仅当$\alpha/2 + \beta/2 = \pi$时，它们平行，此时乘积是平移。否则它们交于点$R$，从$m$到$n$的角为$\alpha/2 + \beta/2$。所以乘积是绕$R$转角为$\alpha + \beta$的旋转。
:::

::: figure fig:ipl-rotations {fig=g2-ipl-rotations width=0.6}
两个旋转的乘积。过$P$的直线$m$与直线$PQ$成角$\alpha/2$，过$Q$的直线$n$成角$\beta/2$。旋转$\rho_{P, \alpha}$是$\sigma_\ell \sigma_m$，$\rho_{Q, \beta}$是$\sigma_n \sigma_\ell$。它们的乘积$\sigma_n \sigma_m$是绕$R$旋转$\alpha + \beta$。
:::

下面考虑共轭。在群中，用$g$共轭$h$的结果是$g h g^{-1}$。对等距变换来说，它就是从$g$的视角看映射$h$：它在$g(P)$处的作用和$h$在$P$处的作用相同。

::: proposition prop:ipl-conjugation (等距变换的共轭) {lean="none: this library has not stated it yet"}
设$g(x) = Ax + b$是等距变换。

1. $g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$.
2. $g \sigma_\ell g^{-1} = \sigma_{g(\ell)}$.
3. 当$g$是保向的，$g \rho_{P, \theta} g^{-1} = \rho_{g(P), \theta}$；当$g$是反向的，$\rho_{g(P), -\theta}$。
4. 轴为$\ell$、平移向量为$\mathbf{v}$的滑移反射，其共轭是轴为$g(\ell)$、平移向量为$A\mathbf{v}$的滑移反射。
:::

::: proof
(1) 逆映射是$g^{-1}(x) = A^{-1}(x - b)$，所以$g \tau_{\mathbf{v}} g^{-1}(x) = A(A^{-1}(x - b) + \mathbf{v}) + b = x + A\mathbf{v}$。

(2) 由行列式可知，映射$h = g \sigma_\ell g^{-1}$是反向的。它固定点$g(X)$，其中$X$在$\ell$上。由@lem:ipl-lines-to-lines并结合$g$是双射，这些点构成直线$g(\ell)$。由@thm:ipl-chasles，有一条不动直线的反向等距变换是反射，所以$h = \sigma_{g(\ell)}$。

(3) 映射$h = g \rho_{P, \theta} g^{-1}$是保向的且固定$g(P)$，所以它是绕$g(P)$的旋转。它的线性部分是$A R_\theta A^{-1}$。若$A$是旋转矩阵，由于旋转矩阵可交换，它是$R_\theta$。若$A$是反射矩阵，由公式$S_\beta S_\alpha = R_{2(\beta - \alpha)}$得$S_\varphi R_\theta S_\varphi = R_{-\theta}$，所以它是$R_{-\theta}$。

(4) 把滑移反射写成$\tau_{\mathbf{v}} \sigma_\ell$，并利用(1)和(2)对$g \tau_{\mathbf{v}} \sigma_\ell g^{-1} = (g \tau_{\mathbf{v}} g^{-1})(g \sigma_\ell g^{-1})$进行变形。向量$A\mathbf{v}$平行于$g(\ell)$。
:::

这个命题给出了$E(2)$的共轭分类。每条直线都是某个等距变换$g$的$g(\ell)$，所以所有反射都共轭。两个平移共轭当且仅当它们的向量长度相同。转角为$\theta$和$\theta'$的两个旋转（$\theta$不是$2\pi$的整数倍）共轭当且仅当$\theta' = \pm\theta$（相差$2\pi$的整数倍）。两个滑移反射共轭当且仅当它们的向量长度相同。在每种情形中，共轭类保持不变的量都是距离或角度。这是第12章一条原理的最早体现：一种几何的不变量就是它的群所保持的量。

现在我们找出$E(2)$的有限子群。一个有界的图形，例如一朵花或一座建筑的平面图，其对称群中不含平移，且通常该群是有限的。每个点都是有限多个点的重心，而等距变换保持重心不变，因为它们是仿射变换：对于权重$\lambda_i$，其总和为$1$，
$$g\Big(\sum_i \lambda_i x_i\Big) = A \sum_i \lambda_i x_i + b = \sum_i \lambda_i (A x_i + b) = \sum_i \lambda_i\, g(x_i).$$

::: theorem thm:ipl-leonardo (有限个等距变换群) {lean="none: the proof is long and is left to a later pass"}
设$G$是$E(2)$的一个有限子群，且有$n$个元素。则$G$的所有元素都固定同一个点$c$，并且下列情形之一成立：

1. $G$是围绕$c$的旋转构成的循环群，旋转角度为$2\pi/n$的倍数；
2. $n = 2k$，且$G$是一个二面体群$D_k$：它包括绕$c$旋转角度为$2\pi/k$的倍数的$k$次旋转，以及关于$k$条过$c$的直线的反射。
:::

::: proof
取一点 $x_0$，设 $c$为其像点的重心：$c = \frac{1}{n} \sum_{h \in G} h(x_0)$。对 $g$∈$G$，重心法则给出 $g(c) = \frac{1}{n} \sum_{h} gh(x_0) = c$，因为 $h \mapsto gh$是 $G$的双射。将 $c$平移到 $O$；此平移共轭了 $G$，且由 @prop:ipl-conjugation知，旋转保持为旋转，反射保持为反射。因此可假设 $G$固定 $O$。于是 $G$是 $O(2)$的子群。

$G$的旋转构成一个子群$H$，有$m$个元素。若$m = 1$，令$\theta = 2\pi$。否则，令$\theta$是$H$中旋转$R_\theta$的$(0, 2\pi)$内的最小角。对$H$中的每个$R_\psi$，写成$\psi = q\theta + r$，其中$0 \le r < \theta$。则$R_r = R_\psi R_\theta^{-q}$在$H$中，所以由$\theta$的选择得$r = 0$。因此$H$是由$R_\theta$生成的循环群，并且$\theta = 2\pi/m$。

若$G = H$，则为情况1。否则$G$有一个反射$s$。对于$G$中的每个反向变换$g$，乘积$s^{-1} g$属于$H$。因此$G = H \cup sH$，$n = 2m$，且$sH$的元素都是固定$O$的反向矩阵：关于$m$条过$O$的直线的反射。旋转$R_\theta$与反射$s$满足$s R_\theta s = R_\theta^{-1}$，这由@prop:ipl-conjugation得出，所以$G$是按$D_m$作用的二面体群，见@def:grp-dihedral。
:::

这个定理以达·芬奇（1452–1519）的名字命名。赫尔曼·外尔在1952年的对称性讲座中提到，达·芬奇列出了中心建筑可能具有的对称性，并发现了循环群和二面体群[@weyl1952]；@fig:ipl-leonardo展示了每一类中的一种图案。

::: figure fig:ipl-leonardo {fig=g2-ipl-leonardo width=0.7}
(a) 一个图案，其对称群是阶为$5$的循环群，由旋转角度为$72^\circ$的倍数的旋转构成，没有镜像。(b) 一个图案，其对称群是阶为$10$的二面体群，有五条过中心的镜像线。
:::

::: check chk:ipl-composition
1. 两点的$\rho_{P, \pi} \rho_{Q, \pi}$是什么，其中$P \ne Q$？
2. 设$g = \sigma_\ell$，其中$x$轴为$\ell$。求$g \rho_{(0, 1), \pi/2} g^{-1}$。
3. 一个有限的等距变换群能否包含满足$\mathbf{v} \ne 0$的平移$\tau_{\mathbf{v}}$？
:::
