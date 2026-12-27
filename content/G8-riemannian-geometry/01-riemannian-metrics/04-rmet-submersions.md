---
title: 黎曼淹没
---

将$\mathbb{R}^3$绕$z$轴旋转，并将每个圆映射到一个点。远离轴的点被映射到配对$(r, z)$与$r > 0$所构成的半平面。平坦度量$dr^2 + r^2 d\theta^2 + dz^2$中$d\theta$项消失，仅留下$dr^2 + dz^2$。

设$\pi \colon M \to N$是流形间的淹没，且$M$具有度量。过$p$的纤维是子流形，其切空间为$V_p = \ker d\pi_p$，即垂直空间。水平空间为$H_p = V_p^\perp$。因此$T_pM = V_p \oplus H_p$，且$d\pi_p$将$H_p$同构地映到$T_{\pi(p)}N$上。

::: definition def:rmet-submersion (黎曼淹没)
设$(M, g)$和$(N, h)$为黎曼流形。若$\pi \colon M \to N$为一个**黎曼子流形**，则对每个$p \in M$
$$ \langle d\pi_p v, d\pi_p w \rangle_h = \langle v, w \rangle_g \qquad \text{for all } v, w \in H_p . $$ {#eq:rmet-submersion}
对于$w \in T_qN$和$p \in \pi^{-1}(q)$，向量$w$到$p$的**水平提升**是向量$\bar{w} \in H_p$，满足$d\pi_p \bar{w} = w$。
:::

@fig:rmet-submersion展示了第一个例子。投影$B \times F \to B$对每个扭曲积$B \times_f F$都是黎曼淹没，因为水平空间是$T_bB$。

::: figure fig:rmet-submersion {fig=g8-rmet-submersion width=0.95}
黎曼淹没$(x, y, z) \mapsto (r, z)$。（a）一条纤维，一个绕轴的圆，以及其中两点处的水平平面。每个平面上都有向量$w$的水平提升。（b）纤维的像是单点$q$，其中带有$w$和半径为$|w|$的圆。
:::

## 提升与距离

$N$上的光滑向量场$X$有水平提升$\bar{X}$，其中$\bar{X}(p)$是$X(\pi(p))$的水平提升。它是光滑的。为说明这一点，取一个使得$\pi$为$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$的坐标卡（@cor:sie-local-forms）。分量为$X^1, \dots, X^n, 0, \dots, 0$的向量场是光滑的，并被映到$X$。对$\partial_{n+1}, \dots, \partial_m, \partial_1, \dots, \partial_n$应用@prop:rmet-frames。该标架的前$m - n$个向量场张成$V$。减去该向量场沿这些方向的部分。

设$v = v^V + v^H$为$v \in T_pM$在$V_p$和$H_p$中的部分。则$|d\pi_p v| = |v^H| \le |v|$。因此$\pi$不会使曲线变长，且$d(\pi(p), \pi(q)) \le d(p, q)$。一条曲线$\gamma$与其像具有相同的长度，当且仅当$\gamma$在每个时刻的速度是水平的。

## 底面上的度量

现在只有$M$有度量。要使$\pi$成为黎曼淹没，$N$上的度量必须使纤维上各点处$w$的提升长度相同。一个沿纤维移动的群能保证这一点。

::: theorem thm:rmet-quotient-metric (底面的度量)
设$\pi \colon M \to N$是光滑流形间的满射淹没（流形可以连通，也可以不连通），且$M$具有黎曼度量$g$。设$G$是$(M, g)$的等距变换群，它把$\pi$的每条纤维映到自身，并在每条纤维上传递。则$N$恰有一个黎曼度量$h$，使得$\pi$为黎曼淹没。
:::

::: proof
对于$q \in N$和$w_1, w_2 \in T_qN$，方程@eq:rmet-submersion表明
$$ h_q(w_1, w_2) = \langle \bar{w}_1, \bar{w}_2 \rangle_g , $$ {#eq:rmet-quotient-metric}
其中提升是在$q$上纤维的任意一点$p$处取的，该纤维非空。因此$h$是唯一的。我们用@eq:rmet-quotient-metric定义$h$，并证明$p$的选取无关紧要。

设$p, p' \in \pi^{-1}(q)$。存在$\varphi \in G$，使得$\varphi(p) = p'$。由于$\varphi$把每条纤维映到自身，故$\pi \circ \varphi = \pi$，从而$d\pi_{p'} \circ d\varphi_p = d\pi_p$。因此$d\varphi_p$把$V_p$映到$V_{p'}$中，且是满射，因为维数相等。它是内积空间的等距映射，所以把$H_p = V_p^\perp$映到$H_{p'}$上。若$\bar{w}$是$w$到$p$的水平提升，则$d\varphi_p \bar{w}$是水平的，且被映到$w$，所以它是$w$到$p'$的水平提升。由于$d\varphi_p$保持内积，到$p$和到$p'$的提升在@eq:rmet-quotient-metric中给出相同的数。

形式$h_q$是双线性的、对称的且正定的，因为$w \mapsto \bar{w}$是线性的且单射的。还需证明$h$是光滑的。设$X, Y$是在开集$N$上的光滑场，且设$\sigma \colon U \to M$是$\pi$在此集合中的一个光滑局部截面。这样的集合$U$覆盖了$N$（@thm:sie-submersion-sections）。在$U$上，有$h(X, Y) = \langle \bar{X}, \bar{Y} \rangle_g \circ \sigma$。提升$\bar{X}, \bar{Y}$是光滑的，因此$h(X, Y)$是光滑的。
:::

证明不依赖于$G$上的任何拓扑结构，且该作用不必是自由的。第11章将该定理应用于$\pi \colon G \to G/K$，其中紧致群$K$通过右平移作用。其轨道即为纤维$gK$，因此只需这些平移是$G$的等距变换即可。

## Fubini-Study 度量

记$\langle z, w \rangle = \sum_j \bar{z}_j w_j$为$\mathbb{C}^{n+1}$的复内积。它的实部是$\mathbb{R}^{2n+2}$的点积。映射$\pi \colon S^{2n+1} \to \mathbb{C}P^n$，$\pi(z) = [z]$，是满射淹没，其纤维是圆$\{ \lambda z : |\lambda| = 1 \}$（@exr:sie-hopf-cpn）。映射$z \mapsto \lambda z$，其中$|\lambda| = 1$，是球面的等距变换，因此满足@thm:rmet-quotient-metric的假设。

::: definition def:rmet-fubini-study (Fubini-Study 度量)
$\mathbb{C}P^n$上的 **Fubini-Study 度量**是使$\pi \colon S^{2n+1} \to \mathbb{C}P^n$成为黎曼淹没的度量，其中$S^{2n+1}$是$\mathbb{C}^{n+1}$中的单位球面。
:::

在$z \in S^{2n+1}$处，垂直空间是$\mathbb{R} \, iz$，水平空间是$\{ v \in \mathbb{C}^{n+1} : \langle z, v \rangle = 0 \}$。同一公式对$\mathbb{C}^{n+1}$中每个$z \ne 0$定义了$\pi$。在$z$处的向量$u$在到球面的途中被$\frac{1}{|z|}$缩放，它沿$\mathbb{C}z$的部分被映到$0$。因此，它的像的长度为
$$ |d\pi_z u|^2 = \frac{|u|^2 |z|^2 - |\langle z, u \rangle|^2}{|z|^4} . $$ {#eq:rmet-fubini-study}

::: example ex:rmet-fs-chart (仿射坐标系中的度量)
在图表$w \mapsto [1 : w_1 : \dots : w_n]$中，取$z = (1, w)$和$u = (0, v)$，并赋$v \in \mathbb{C}^n$。然后@eq:rmet-fubini-study给出
$$ |v|_{w}^2 = \frac{(1 + |w|^2) |v|^2 - |\langle w, v \rangle|^2}{(1 + |w|^2)^2} . $$ {#eq:rmet-fs-chart}
对$n = 1$，有$|\langle w, v \rangle|^2 = |w|^2 |v|^2$，因此度量为$\frac{|dw|^2}{(1 + |w|^2)^2}$。这就是球面度量@eq:tlie-round-metric的$\frac14$倍。因此，$\mathbb{C}P^1$与半径为$\frac12$的球面$S^2(\frac12)$等距，其曲率为$4$。
:::

由@eq:sie-hopf-chart，霍普夫映射$H \colon S^3 \to S^2$，即$H(z_1, z_2) = (2z_1\bar{z}_2, |z_1|^2 - |z_2|^2)$，在立体投影坐标图中是$z_1/z_2$。因此，$\frac12 H$是从$S^3$到$S^2(\frac12)$的黎曼淹没。图@fig:rmet-hopf给出了一些纤维和一条水平曲线。

::: figure fig:rmet-hopf {fig=g8-rmet-hopf width=1.0}
该黎曼淹没$\frac12 H \colon S^3 \to S^2(\frac12)$。（a）底空间上纬度为$30$度的圆，上面有八个点。（b）这些点上的纤维，用立体投影画在$\mathbb{R}^3$中。细的暗色圆是暗点上的那条纤维（圆）。从一点到另一点的粗曲线是该圆的一条水平提升。它与每条纤维以直角相交，并且不闭合。
:::

::: example ex:rmet-hopf-lift (一条不闭合的提升)
设 $c = \frac{\sqrt3}{2}$、$s = \frac12$ 和 $z(t) = (c \, e^{i s^2 t}, s \, e^{-i c^2 t})$ 对应于 $0 \le t \le 2\pi$。则 $H(z(t)) = (2cs \, e^{it}, \frac12)$ 沿纬度为 $30$ 度的纬线绕行一圈。由于 $\langle z, z' \rangle = i(s^2c^2 - c^2s^2) = 0$，曲线 $z$ 是水平提升。但 $z(2\pi) = i \, z(0)$，在同一纤维上再转四分之一圈。第二章将这种转动称为平行移动。
:::

::: check chk:rmet-submersions
1. 设$\pi \colon \mathbb{R}^2 \to \mathbb{R}$为$\pi(x, y) = x + y$。在$\mathbb{R}$上是哪一个度量$c \, dt^2$，使得$\pi$成为黎曼淹没？
2. $S^{2n+1} \to \mathbb{C}P^n$的纤维长度是多少？
3. 从具有度量$\frac{dx^2 + dy^2}{y^2}$的上半平面到$\mathbb{R}$的投影$(x, y) \mapsto x$是淹没。是否存在$\mathbb{R}$上的度量，使得它成为黎曼淹没？
:::
