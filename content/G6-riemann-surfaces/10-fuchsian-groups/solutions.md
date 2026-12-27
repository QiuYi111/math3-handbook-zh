---
title: 答案与解法
---

## 自我检测

::: answer chk:fuch-tilings
1. 三个顶点都在无穷远处，所以面积是$\pi$。
2. $4g$个相等的角加起来等于$2 \pi$，所以每个角是$\frac{\pi}{2g}$。面积是$(4g - 2) \pi - 2 \pi = 2 \pi (2g - 2)$。
3. 它的面积将是$2 \pi - 4 \cdot \frac{\pi}{2} = 0$。
:::

::: answer chk:fuch-groups
1. 行列式是$1$，迹是$3$，所以它是双曲型的。不动点满足$z^2 - z - 1 = 0$，所以它们是$\frac{1 \pm \sqrt{5}}{2}$。
2. 只在$\lambda = 1$时如此。设$T(z) = z + 1$，$g(z) = \lambda z$。则$g^n T g^{-n}$是$z \mapsto z + \lambda^n$。当$\lambda \neq 1$时，这些映射在$n \to \infty$或$n \to - \infty$时趋于恒等映射，但它们不是恒等映射。
3. 映射$z \mapsto z + \frac{1}{n}$趋于恒等映射。
:::

::: answer chk:fuch-dirichlet
1. $i$的像是$4^n i$。由关于圆$|z| = 2$的对称性，$i$与$4i$的垂直平分线就是这个圆。所以域是$\frac{1}{2} \leq |z| \leq 2$。
2. 关于该圆的反射是$z \mapsto 1 + \frac{1}{\bar{z} - 1} = \frac{\bar{z}}{\bar{z} - 1}$。它把$2i$映到$\frac{4 + 2i}{5}$，而这是$2i$在$z \mapsto \frac{z}{z + 1}$下的像。由于对所有$z \in F$都有$|z - 1| \geq 1$，这一步不需要。
3. $S$给出$- \frac{5}{2 + i} = -2 + i$，而$T^2$给出$i$。
:::

::: answer chk:fuch-polygon
1. 这些角加起来将是$2 \pi$，于是面积是$0$。当$m = 2$时，这些角加起来是$\pi$，所以每个角是$\frac{\pi}{4}$，面积是$\pi$。
2. 对所有 $n \geq 3$。条件是面积为正，即 $\frac{2 \pi}{n} < \frac{5 \pi}{7}$（@exr:fuch-regular-polygon）。
3. $2 \pi (1 - \frac{1}{2} - \frac{1}{4} - \frac{1}{5}) = \frac{\pi}{10}$.
:::

::: answer chk:fuch-area
1. $2 \pi (0 + 1 - \frac{1}{2}) = \pi$。当$(0; m_1, m_2)$时，公式给出$- 2 \pi (\frac{1}{m_1} + \frac{1}{m_2}) < 0$。
2. 所有自同构的幂次$\neq 1$生成同一个群，因此该群作用无不动点。商空间$X \to Y$是次数为$p$的覆叠，且@thm:brc-riemann-hurwitz给出$2 = p (2h - 2)$，其中$h$是$Y$的亏格。所以$p (h - 1) = 1$，这不可能。
3. 指数是$168$，所以面积是$168 \cdot \frac{\pi}{3} = 56 \pi$。
:::

::: answer chk:fuch-quotients
1. $\mu = 14$和$\nu_\infty = 2$。在$\mathbb{F}_{13}$中，有$5^2 = -1$，而$x^2 - x + 1 = 0$的解为$4$和$10$。所以$\nu_2 = \nu_3 = 2$，且$g = 1 + \frac{7}{6} - \frac{1}{2} - \frac{2}{3} - 1 = 0$。
2. 每个点$\mathbb{Q} \cup \{ \infty \}$都是$\infty$的像。宽度是$1$，因为$T \in \Gamma(1)$。
3. 阶为$2$和$3$的元素$S$和$ST$从右侧作用在$\mu$$\Gamma M$个陪集上。若$S$或$ST$固定$\Gamma M$，则$\Gamma$包含椭圆元素$M S M^{-1}$或$M S T M^{-1}$。所以$S$的所有轨道都有$2$个元素，$ST$的所有轨道都有$3$个元素，且$2 \mid \mu$和$3 \mid \mu$。
:::

::: answer chk:fuch-moduli
1. 是的，因为$S$将$2i$移动到$\frac{i}{2}$。
2. 有$6 \cdot 3 - 6 = 12$个实参数。该曲面沿$3 \cdot 3 - 3 = 6$条测地线剪开，分成$2 \cdot 3 - 2 = 4$对裤形区域。
:::

## 练习题

::: solution exr:fuch-types-examples
映射$2z$是双曲型的，固定点为$0$和$\infty$。映射$z + 1$是抛物型的，固定点为$\infty$。映射$- \frac{1}{z}$的迹为$0$，因此它是椭圆型的，固定点为$i$。最后一个映射的行列式为$1$，迹为$2$。它是抛物型的，且$z = \frac{z}{3z + 1}$等于$z^2 = 0$，所以其固定点为$0$。
:::

::: solution exr:fuch-area-examples
由@cor:fuch-polygon-area可知面积为$\pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{7}) = \frac{\pi}{42}$，然后是$4 \pi - 6 \cdot \frac{\pi}{2} = \pi$，再是$2 \pi - 0 = 2 \pi$。
:::

::: solution exr:fuch-gamma-zero-two
由@prop:fuch-x011与$p = 2$得，指数为$3$。第$(0 : 1)$、$(1 : 0)$、$(1 : 1)$行属于代表元$1$、$S$、$ST$。方程$x^2 + 1 = 0$在$\mathbb{F}_2$中有一个解$1$，而$x^2 - x + 1 = 0$无解。因此$\nu_2 = 1$、$\nu_3 = 0$、$\nu_\infty = 2$，其亏格为$1 + \frac{3}{12} - \frac{1}{4} - 0 - 1 = 0$。
:::

::: solution exr:fuch-signature-examples
1. 函数$u = x^5$的次数为$5 \cdot 2 = 10$，并在群的轨道上为常数。因此它是映射到$\mathbb{P}^1$的商映射。在$u = 0$上方有两个点$(0, \pm i)$，其特征为$e = 5$；在$u = 1$上方有五个点$(\zeta^k, 0)$，其特征为$e = 2$；在$u = \infty$上方有一个点，其特征为$e = 10$。由$y^2 = u - 1$可知，没有其他分支点。因此其符号为$(0; 2, 5, 10)$，面积为$2 \pi (1 - \frac{1}{2} - \frac{1}{5} - \frac{1}{10}) = \frac{2 \pi}{5}$。该曲面的亏格为$2$，面积为$4 \pi = 10 \cdot \frac{2 \pi}{5}$。
2. 签名的面积是$2 \pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{2d}) = 2 \pi \cdot \frac{d - 3}{6d}$。它与$6 d^2$的乘积是$2 \pi d (d - 3)$。该曲线的亏格是$g = \frac{(d - 1)(d - 2)}{2}$，所以$2g - 2 = d (d - 3)$，且面积一致。
:::

::: solution exr:fuch-abelian
设$\Gamma \neq 1$是阿贝尔群，$h \neq 1$属于$\Gamma$。@prop:fuch-hurwitz-area的证明找出在三种正规形式下与$h$可交换的所有元素。

1. 若$h$以$p$为不动点，则$\Gamma$固定$p$。因此$\Gamma = \Gamma_p$是有限且循环的，由@thm:fuch-discrete可知。
2. 若$h(z) = z \pm 1$，则$\Gamma$由平移$z \mapsto z + b$构成。数字$b$构成$\mathbb{R}$的一个离散子群，因此它们是某个数的倍数。
3. 若$h(z) = \lambda z$，则$\Gamma$由满足$\mu > 0$的映射$z \mapsto \mu z$构成。数字$\log \mu$构成$\mathbb{R}$的一个离散子群，且再次有$\Gamma$为循环群。

如果环面是双曲的，它就是$H/\Gamma$，其中$\Gamma \cong \pi_1 \cong \mathbb{Z}^2$是富克斯群（@thm:unfm-quotients）。这个群是交换群，但不是循环群。
:::

::: solution exr:fuch-reduce-hand
1. $z = \frac{3 + i}{10}$，所以 $Sz = - \frac{10}{3 + i} = - (3 - i) = - 3 + i$，和 $T^3 S z = i$。所以
$$ M = T^3 S = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 1 & 0 \end{pmatrix} . $$
2. 顺序为$2$且固定$i$的元素是$S$。所以答案是
$$ M^{-1} S M = \begin{pmatrix} 0 & 1 \\ -1 & 3 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 3 & -1 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 10 & -3 \end{pmatrix} . $$
它的不动点满足 $10 z^2 - 6z + 1 = 0$，所以 $z = \frac{3 \pm i}{10}$。
:::

::: solution exr:fuch-regular-polygon
1. 由@cor:fuch-polygon-area可知，面积为$(n - 2) \pi - n \alpha > 0$，因此该条件是必要条件。一个以$0$为中心的正多边形，由$n$个圆围成，这些圆的中心为$c \, e^{2 \pi i k/n}$，半径为$s = \sqrt{c^2 - 1}$。如同@ex:fuch-octagon$c \sin \frac{\pi}{n} = s \cos \frac{\alpha}{2}$所示，
$$ c^2 = \frac{\cos^2 \frac{\alpha}{2}}{\cos^2 \frac{\alpha}{2} - \sin^2 \frac{\pi}{n}} . $$
设 $0 < \alpha < \frac{(n - 2) \pi}{n}$。则 $\frac{\alpha}{2} < \frac{\pi}{2} - \frac{\pi}{n}$，因此 $\cos \frac{\alpha}{2} > \sin \frac{\pi}{n}$，公式给出 $c > 1$。由于 $c \sin \frac{\pi}{n} < s$，相邻圆相交，且它们相交于角度 $\alpha$。
2. 由$\frac{\alpha}{2} = \frac{\pi}{n}$得$c^2 = \cos^2 \frac{\pi}{4g} / \cos \frac{\pi}{2g}$。面积是$(4g - 2) \pi - 2 \pi = 4 \pi (g - 1)$。
:::

::: solution exr:fuch-prime-level
方程$x^2 + 1 = 0$在$\mathbb{F}_p$中有两个解，当$p \equiv 1 \bmod 4$成立时，其他情况则无解，因为$\mathbb{F}_p^*$的阶为$p - 1$。方程$x^2 - x + 1 = 0$的解是阶为$6$的元素。当$p \equiv 1 \bmod 3$成立时有两个解，其他情况则无解。由@prop:fuch-x011可知，亏格为$\frac{p + 1}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3}$。这给出了
$$ g = k - 1 , \quad k , \quad k , \quad k + 1 \qquad \text{for } r = 1 , \; 5 , \; 7 , \; 11 . $$
所以$g = 0$恰好适用于$p = 13$，$5$和$7$。对于$p = 11$我们有$k = 0$，$r = 11$和$g = 1$。
:::

::: solution exr:fuch-level-two
$\Gamma(2)$在$\operatorname{PSL}(2, \mathbb{Z})$中的指数等于$\operatorname{SL}_2(\mathbb{F}_2)$的阶$6$，因为$- I \equiv I \bmod 2$。$\Gamma(2)$中的矩阵其$a$和$d$都是奇数，所以它的迹是偶数。若它是椭圆元，则迹为$0$且$d = - a$，所以$a^2 + bc = -1$。但$a^2 \equiv 1$且$bc \equiv 0 \bmod 4$，矛盾。故$\nu_2 = \nu_3 = 0$。该群是正规子群，包含$T^2$而不包含$T$。所以所有尖点的宽度都是$2$，共有$\frac{6}{2} = 3$个。亏格为$1 + \frac{6}{12} - \frac{3}{2} = 0$。

所以 $X(2) \cong \mathbb{P}^1$（@prop:unfm-list）。经过一个莫比乌斯变换后，顶点变为 $0$、$1$ 和 $\infty$，且 $H/\Gamma(2) \cong \mathbb{C} \setminus \{ 0, 1 \}$。根据 @thm:fuch-discrete 的第2部分，$\Gamma(2)$ 在 $H$ 上通过覆叠空间作用。因此 $H \to H/\Gamma(2)$ 是一个覆叠映射，且 $H$ 是单连通的。@thm:unfm-picard 的证明使用了这样的映射。
:::

::: solution exr:fuch-compact-quotient
如同证明@thm:fuch-dirichlet一样，$H$中存在一个闭圆盘$K$，其像覆盖$H$。假设$\Gamma$中有$z_n \in H$和$h_n \neq 1$满足$d(z_n, h_n z_n) \to 0$。选取$g_n$满足$k_n = g_n z_n \in K$，并令$f_n = g_n h_n g_n^{-1}$。则$d(k_n, f_n k_n) \to 0$成立。因此，对于大的$n$，点$f_n k_n$位于一个更大的闭圆盘$K'$内，且$f_n K' \cap K' \neq \varnothing$成立。由@thm:fuch-discrete可知，仅有有限多个$f_n$出现。对于一个子列$f_n = f$是常数，且$k_n \to k \in K$成立。所以$fk = k$和$f \neq 1$，且$f$是椭圆的，子列的$h_n$也是椭圆的。

1. 若$\Gamma$含有抛物元素，则可假设它为$h(z) = z \pm 1$。设$z_n = in$和$h_n = h$。由@eq:unfm-cosh得$\cosh d(z_n, h z_n) = 1 + \frac{1}{2 n^2}$，因此距离趋于$0$。所以$h$将是椭圆型的，矛盾。
2. 若不存在这样的$\delta$，则存在上述的$z_n$和$h_n$，且$\Gamma$具有椭圆元素。
:::

::: solution exr:fuch-prove-dirichlet
集合$D_p$是集合$\{ d(z, p) \leq d(z, gp) \}$与集合$gp \neq p$的交集。它们由@lem:fuch-bisector可知是闭合且凸的。对于$z \in H$，设$gp$为轨道上距离$z$最近的点。该点存在，因为轨道在$H$内没有极限点。则$g^{-1} z \in D_p$。

对于$g \in \Gamma_p$我们有$g D_p = D_{gp} = D_p$。设$z$是$D_p$的内点，且也在$g D_p$中，满足$gp \neq p$。则$d(z, p) \leq d(z, gp)$且$d(z, gp) \leq d(z, p)$。所以$z$在$p$与$gp$的角平分线上，且存在接近$z$的点更靠近$gp$。这些点不在$D_p$中，矛盾。

群 $\Gamma_p$由一个旋转角度为 $\frac{2 \pi}{m}$的变换生成。设 $W$是以 $p$为顶点、夹角为 $\frac{2 \pi}{m}$的闭合扇形。则 $D_p \cap W$是一个基本域。它在 $\Gamma_p$作用下的像覆盖了 $D_p$，因此所有像覆盖了 $H$。若 $D_p \cap W$内部一点也是 $g(D_p \cap W)$内部的一点，则 $g \in \Gamma_p$，且 $W$与 $gW$的内部相交，所以 $g = 1$。
:::

::: solution exr:fuch-finite-index
1. 商空间$H/\Gamma'$是紧致的，因为它被有限多个集合$h_i D$的像所覆盖，其中$D$是$\Gamma$的一个紧致的基本域。它的签名是$(g')$。由@thm:fuch-area
$$ 2g' - 2 = n \Big( 2h - 2 + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$
2. 根据@thm:fuch-quotient的第一部分，映射$H \to H/\Gamma$在阶为$m_i$的椭点处有分岔指数$m_i$，而$H \to H/\Gamma'$处处具有指数$1$。因此，$\pi \colon H/\Gamma' \to H/\Gamma$在每个覆盖$i$阶椭点的点处具有指数$m_i$。其度为$n$，如同@thm:fuch-genus-formula的证明所示。所以$m_i$整除$n$，且共有$\frac{n}{m_i}$个这样的点。@thm:brc-riemann-hurwitz给出
$$ 2g' - 2 = n (2h - 2) + \sum_{i=1}^r \frac{n}{m_i} (m_i - 1) , $$
同一个数。如果$\Gamma'$是正常的，阶为$n$的群$\Gamma/\Gamma'$作用于$H/\Gamma'$，这就是@eq:brc-quotient-rh。
:::

::: solution exr:fuch-prime-principal
$\operatorname{PSL}(2, \mathbb{Z})$中的椭圆元素的迹为$0$或$\pm 1$。矩阵$M \equiv \pm I \bmod p$的迹为$\pm 2 \bmod p$。由于$p \geq 5$不能整除$1, 2, 3$中的任何一个，这两个迹不相等，故$\nu_2 = \nu_3 = 0$。该群是正规的，并且恰好在$p \mid h$时包含$T^h$。因此所有尖点的宽度都是$p$，且$\nu_\infty = \frac{\mu}{p} = \frac{p^2 - 1}{2}$，其中$\mu = \frac{p (p^2 - 1)}{2}$取自@ex:fuch-modular-groups。所以
$$ g = 1 + \frac{p (p^2 - 1)}{24} - \frac{p^2 - 1}{4} = 1 + \frac{(p^2 - 1)(p - 6)}{24} . $$
当$p = 5$时亏格为$0$，当$p = 7$时亏格为$3$，当$p = 11$时亏格为$26$。
:::

::: solution exr:fuch-second-area
1. 其型（signature）为$(g; m_1, \dots, m_r)$，其中$m_1 \leq \dots \leq m_r$。令$a = \frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$。若$g \geq 1$或$r \geq 5$，则$a \geq \frac{1}{2}$。设$g = 0$。若$r = 4$，则$m_i$并非全都等于$2$，因此$a \geq - 2 + \frac{3}{2} + \frac{2}{3} = \frac{1}{6}$。当$r \leq 2$时没有型。设$r = 3$。若$m_1 \geq 3$，则它们并非全都等于$3$，因此$a \geq 1 - \frac{2}{3} - \frac{1}{4} = \frac{1}{12}$。若$m_1 = m_2 = 2$，该数为$- \frac{1}{m_3} < 0$，所以这种情况不会发生。若$m_1 = 2$且$m_2 \geq 5$，则$a \geq 1 - \frac{1}{2} - \frac{2}{5} = \frac{1}{10}$。若$m_1 = 2$且$m_2 = 4$，则$m_3 \geq 5$且$a \geq \frac{1}{4} - \frac{1}{5} = \frac{1}{20}$。若$m_1 = 2$且$m_2 = 3$，则$a = \frac{1}{6} - \frac{1}{m_3}$且$m_3 \geq 7$。这在$7$时等于$\frac{1}{42}$，在$8$时等于$\frac{1}{24}$，而在$m_3 \geq 9$时至少为$\frac{1}{18}$。因此，最小值是$\frac{1}{42}$和$\frac{1}{24}$，即面积$\frac{\pi}{21}$和$\frac{\pi}{12}$，且仅对$(0; 2, 3, 7)$和$(0; 2, 3, 8)$成立。由@prop:fuch-triangle-groups可知，这两种情形都会出现。
2. 在@prop:fuch-hurwitz-area的证明中，有$\operatorname{Aut}(X) = N/\Gamma$，其中$H/N$是紧的。由@thm:fuch-area可知，$N$的面积为$\frac{4 \pi (g - 1)}{|\operatorname{Aut}(X)|} < \frac{4 \pi (g - 1)}{48 (g - 1)} = \frac{\pi}{12}$。所以它等于$\frac{\pi}{21}$，且$|\operatorname{Aut}(X)| = 84 (g - 1)$。
:::

::: solution exr:fuch-klein-modular
1. 由于$\Gamma(7)$是正规子群，$\operatorname{PSL}(2, \mathbb{Z})$的每个元素都置换$\Gamma(7)$的轨道，并且它在各坐标图之间是全纯的。因此，$G$在$X = X(7)$上有一个作用。这个作用不是平凡的，因为$X(7) \to X(1)$的次数为$168$。由于$G$是单群，只有$1$作用为恒等。设$X$为超椭圆曲线，并设$f$是一个次数为$2$的函数；设$J \neq 1$是交换$f$的每个纤维中两个点的自同构。对$h \in \operatorname{Aut}(X)$，函数$f \circ h$是$f$上的莫比乌斯变换，这是由@prop:acrv-hyperelliptic-canonical得到的。所以$h$置换$f$的纤维，并与$J$交换。若$J \in G$，则$G$有中心$\neq 1$，于是它不是单群。若$J \notin G$，则$G$和$J$生成一个阶为$336$的群。这大于$84 \cdot 2 = 168$。两者都不可能。所以$X$不是超椭圆曲线。该群作用在维数为$3$的空间$\Omega(X)$上，因而也作用在典范映射的坐标上。
2. 我们有
$$ B A B^{-1} = \begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 5 & 0 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 15 & 9 \\ 0 & 15 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = A^2 . $$
同样的结论也适用于这些线性映射。又$A^7 = 1$，且$3^3 = 27 = -1$，因此在$G$中有$B^3 = 1$。由于作为线性映射，$A \neq 1$且$A^7 = 1$，所以它可对角化，并有一个特征值$\zeta \neq 1$，其中$\zeta^7 = 1$。设$x$是一个特征向量，$y = Bx$且$z = By$，所以$Bz = x$。由$A^2 B x = B A x = \zeta B x$得到$A y = \zeta^4 y$，因为$A$是$A^2$的幂，$A = (A^2)^4$。同样地，$A z = \zeta^{16} z = \zeta^2 z$。三个特征值互不相同，所以$x, y, z$构成一组基。
3. 对$h \in G$，形式$F \circ h$在$X$上也等于零，所以$F \circ h = \chi(h) F$，其中$\chi \colon G \to \mathbb{C}^*$是一个同态。由于$G$是单群且不是阿贝尔群，$\chi = 1$。所以$F$在$A$和$B$作用下不变。映射$A$将$x^a y^b z^c$乘以$\zeta^{a + 4b + 2c}$。次数为$4$的$15$个单项式在$B$的作用下形成五个轨道。代表元$x^4$、$x^3 y$、$x^3 z$、$x^2 y^2$、$x^2 y z$的指数分别为$4$、$7$、$5$、$10$、$8$，而$B$将该指数乘以一个模$7$的单位。所以只有$x^3 y$、$y^3 z$、$z^3 x$在$A$下不变。由$B$下的不变性，它们有相同的系数。所以$F = c \, (x^3 y + y^3 z + z^3 x)$，并且$X(7)$是克莱因四次曲线。
:::

::: solution exr:fuch-pants
1. 设测地线为虚轴，线段从$i$到$e^t i$。过$i$的垂线是单位圆。测地线$L$与它在距$i$向右$a > 0$处正交。同一条测地线的两条不同垂线不相交，因为有两个直角的三角形面积不可能为正。所以$L$不与虚轴相交。反演$z \mapsto 1/\bar{z}$保持$L$不变，所以$L$的端点为$e^{-r}$和$e^r$，其中某个$r > 0$。同样地，$M$的端点为$e^{t - r'}$和$e^{t + r'}$。令$t > t_0 = r + r'$。映射$w(z) = \frac{z - e^r}{z - e^{-r}}$把$L$移到虚轴上，把$M$移到一个以$0 < u < v$为端点的半圆上。圆$|w| = \sqrt{uv}$与两者都正交。它与$M$交于一点，该点与$\mathbb{R}$的夹角为$\varphi$，其中$\cos \varphi = \frac{2 \sqrt{uv}}{u + v}$。公共垂线的长度为
$$ \delta(t) = \int_\varphi^{\pi/2} \frac{d \theta}{\sin \theta} = \operatorname{artanh} \frac{2 \sqrt{uv}}{u + v} . $$
它在$t$处连续。当$t \to t_0$时，有$u \to 0$，且$v$有一个正的极限，所以$\delta \to 0$。当$t \to \infty$时，$u$和$v$都趋于$1$，所以$\delta \to \infty$。因此，对某个$t$有$\delta(t) = c$。

   这条公垂线$N$不与另外两条垂线相交，因为每条垂线都垂直于$L$或$M$，而$N$与之不同。$N$的一个端点位于$M$两个端点之间。因此$N$在单位圆之外，同样地也在$|z| = e^t$之内。所以这六条测地线围成一个四个角为直角的六边形。
2. 取这个六边形及其镜像，沿三条不是$a, b, c$的边粘合起来。在六个角上，每处两个直角构成为一个平角。所以边界由三条闭测地线组成，其长度为$2a, 2b, 2c$。把两对这样的裤子沿等长的曲线粘合起来。在每一点周围，各块拼成一个$H$中的圆盘：在边上，是两个半圆盘；在角上，是四个直角，或两个直角加一个半圆盘。这些坐标图之间的变换是$H$中保持定向的等距变换，因此是全纯的。所以所得结果$X$是一个紧黎曼面，带有度量$m$，并且该度量在各坐标图中是$m_H$。粘合时不扭转，使角与角相接。共有$6$个顶点、$12$条边和$4$个面。因此$2 - 2g = -2$，且$g = 2$。

   度量$m$是$X$上的双曲度量$m_X = \lambda |dz|$。记$m = e^u m_X$。两者的曲率都是$-1$，所以由@eq:unfm-curvature得$\Delta u = \lambda^2 (e^{2u} - 1)$。在$u$的最大值点处，有$\Delta u \leq 0$，因此在那里$u \leq 0$；在最小值点处，有$u \geq 0$。所以$u = 0$。
3. 令$X = H/\Gamma$。$X$上长度为$l$的闭测地线提升为$H$上的一条测地线，其上某个$g \in \Gamma$ U+4F5C作用为平移$l$。因此$g$与$z \mapsto e^l z$共轭，且$|\operatorname{tr} g| = 2 \cosh \frac{l}{2}$。由于$\Gamma$是可数的，$X$上只出现可数多个长度。由@thm:unfm-quotients可知，双全纯的曲面具有相同的长度。如果亏格为$2$的曲面在双全纯意义下只有可数多个，那么所有这些曲面上只出现可数多个长度。但由第 2 部分，每个数$2a > 0$都会出现。
:::

::: solution exr:fuch-compute
1. 当$N = 1$到$10$、$12$、$13$、$16$、$18$、$25$时，亏格为$0$。当$11$、$14$、$15$、$17$、$19$、$20$、$21$、$24$、$27$、$32$、$36$、$49$时，亏格为$1$。当$22$、$23$、$26$、$28$、$29$、$31$、$37$、$50$时，亏格为$2$。当$30$、$33$、$34$、$35$、$39$、$40$、$41$、$43$、$45$、$48$时，亏格为$3$。当$38$、$44$、$47$时，亏格为$4$；当$42$、$46$时，亏格为$5$。
2. 包中的测试`TestGenusFormulas`对$N \leq 100$进行了这一比较，所有数值都一致。例如，$N = 50 = 2 \cdot 25$给出$\mu = 50 \cdot \frac{3}{2} \cdot \frac{6}{5} = 90$。方程$x^2 = -1$的解为$7$和$43$，所以$\nu_2 = 2$。模$2$时，方程$x^2 - x + 1 = 0$无解，所以$\nu_3 = 0$。约数$1, 2, 5, 10, 25, 50$给出$\nu_\infty = 1 + 1 + 4 + 4 + 1 + 1 = 12$。亏格为$1 + \frac{90}{12} - \frac{2}{4} - 6 = 2$。
:::

::: solution exr:fuch-lean
若$|x| \leq \frac{1}{2}$且$x^2 + y^2 \geq 1$，则$y^2 \geq 1 - x^2 \geq \frac{3}{4}$。这两个条件正是`ModularGroup.fd`的两个部分。

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  exact ModularGroup.exists_smul_mem_fd z

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  have h1 : 1 ≤ Complex.normSq (z : ℂ) := hz.1
  have h2 : |z.re| ≤ 1 / 2 := hz.2
  have h3 := abs_le.mp h2
  rw [Complex.normSq_apply] at h1
  simp only [UpperHalfPlane.coe_re, UpperHalfPlane.coe_im] at h1
  nlinarith [h3.1, h3.2]
```
:::
