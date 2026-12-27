---
title: 复数域上的扭点
---

在环面上，阶整除$n$的点是满足$nz \in \Lambda$的$z$。这给出$\mathbb{C}$上的$E[n]$，即除法多项式的根，以及一个伽罗瓦作用。

## 群 E[n]

::: theorem thm:ctor-torsion (复数域上的扭点)
设$E$是$\mathbb{C}$上的椭圆曲线，其格为$\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$，设$n \geq 1$。则$\psi$把$\tfrac1n\Lambda/\Lambda$映满$E[n]$，且
$$ E[n] \cong \mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z} , $$
其基为$P_1 = \psi(\omega_1/n)$、$P_2 = \psi(\omega_2/n)$。
:::

::: proof
因为$\psi$是群同构，所以$\psi(z) \in E[n]$当且仅当$z \in \tfrac1n\Lambda$。点$(a\omega_1 + b\omega_2)/n$属于$\Lambda$当且仅当$n \mid a$且$n \mid b$。所以$(a, b) \mapsto aP_1 + bP_2$是从$(\mathbb{Z}/n\mathbb{Z})^2$到$E[n]$的同构。
:::

由@thm:ctor-j-agree可知，每条$\mathbb{C}$上的曲线都满足此结论（@fig:ctor-torsion）。

::: figure fig:ctor-torsion {fig=t4-ctor-torsion width=0.9}
九个点$(a\omega_1 + b\omega_2)/3$，$0 \leq a, b \leq 2$，位于$y^2 + y = x^3 - x$的周期矩形中。三个实心点$0$、$\omega_1/3$和$2\omega_1/3$给出$E[3]$的实点：$O$和分支上的两个点。六个空心点给出坐标为复数的点。
:::

## 二阶点

::: proposition prop:ctor-half-periods (二阶点是半周期点)
设$E$是$\mathbb{C}$上的椭圆曲线，其格为$\mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$。令
$$ e_1 = \wp\big(\tfrac{\omega_1}{2}\big) , \qquad e_2 = \wp\big(\tfrac{\omega_1 + \omega_2}{2}\big) , \qquad e_3 = \wp\big(\tfrac{\omega_2}{2}\big) . $$
二阶点是三个半周期的$\psi$。$e_i$是$4X^3 - g_2X - g_3$的互异根，这些点满足$x = e_i - b_2/12$和$2y + a_1x + a_3 = 0$。
:::

::: proof
由@thm:ctor-torsion，$E[2]$是$\tfrac12\Lambda/\Lambda$的$\psi$的像。在半周期处$\wp' = 0$，由@eq:ell-roots，$\wp$的值就是这些根。在@eq:ctor-to-lattice中，$X = \wp(z)$且$Y = \wp'(z) = 0$。
:::

这些是N5中的名称。对矩形格$e_1 > e_2 > e_3$，次序与第二章相反。对$y^2 + y = x^3 - x$，@eq:ctor-37a给出$X = x$和三次式$4X^3 - 4X + 1$，其中
$$ e_1 \approx 0.837565 , \qquad e_2 \approx 0.269594 , \qquad e_3 \approx -1.107160 . $$
二阶点是$(e_i, -\tfrac12)$（@fig:ctor-half-periods）。该三次式在$\pm 1, \pm\tfrac12, \pm\tfrac14$处的值为$1, 1, -\tfrac12, \tfrac52, \tfrac1{16}, \tfrac{31}{16}$，故没有有理根，且$E(\mathbb{Q})[2] = \{O\}$。

::: figure fig:ctor-half-periods {fig=t4-ctor-half-periods width=0.95}
左：周期矩形$y^2 + y = x^3 - x$，半周期为$\omega_1/2$、$(\omega_1 + \omega_2)/2$和$\omega_2/2$，标出$\wp$在此处的值$e_1$、$e_2$、$e_3$。右：$4X^3 - 4X + 1$的图像及其根$e_3 < e_2 < e_1$，颜色对应。
:::

## 在环面上的除法多项式

设$E$为$y^2 = x^3 + ax + b$在$\mathbb{C}$上定义的曲线，使$X = x$、$Y = 2y$、$g_2 = -4a$和$g_3 = -4b$成立。函数$\wp - \wp(w)$的阶为2，故由@thm:ell-zeros-poles它的零点只有$\pm w$。因此$\wp(z) = \wp(w)$当且仅当$z \equiv \pm w$。

::: proposition prop:ctor-division-product (除法多项式作为乘积)
设$E$为$y^2 = x^3 + ax + b$在$\mathbb{C}$上定义，且$n \geq 2$。设$S_n$是$\tfrac1n\Lambda/\Lambda$中不在$\tfrac12\Lambda/\Lambda$内的各类在正负号下的代表元集合。对奇数$n$，$\#S_n = (n^2 - 1)/2$且$\psi_n = n\prod_{z \in S_n}(x - \wp(z))$。对偶数$n$，$\#S_n = (n^2 - 4)/2$且$\psi_n = y\,g_n$，其中$g_n = n\prod_{z \in S_n}(x - \wp(z))$。这些因子互不相同。
:::

::: proof
满足$z \equiv -z$的类在$\tfrac12\Lambda$中。对奇数$n$，只有$0$是这样的类；对偶数$n$，有四个。因此其余的类组成$(n^2 - 1)/2$或$(n^2 - 4)/2$个符号对$\{z, -z\}$，而满足$z \in S_n$的$\wp(z)$互不相同。对$z \in S_n$，由@prop:tors-division-recursion第2部分，$P = \psi(z) \neq O$有$\psi_n(P) = 0$；第三章只对$n \leq 3$证明了这一点，对更大的$n$只是引用。对偶数$n$，由@prop:ell-distinct-roots有$y(P) = \tfrac12\wp'(z) \neq 0$，故$g_n(\wp(z)) = 0$。由@prop:tors-division-recursion第1部分，$\psi_n$或$g_n$的次数为$\#S_n$，首项系数为$n$，这就迫使乘积成立。
:::

取$y^2 = x^3 - x$，用到第三章的$\psi_3 = 3x^4 - 6x^2 - 1$。其格为$\varpi(\mathbb{Z} + \mathbb{Z}i)$，其中$\varpi = \pi/M(\sqrt2, 1) \approx 2.622058$（@sec:ell-integrals）。取$S_3 = \{\varpi/3, i\varpi/3, \varpi(1 + i)/3, \varpi(1 - i)/3\}$。由@eq:ell-scaling，$\wp(iz) = -\wp(z)$，且
$$ \wp(\varpi/3) = \sqrt{1 + 2/\sqrt3} \approx 1.467890 , \qquad \wp(\varpi(1 \pm i)/3) = \mp i\sqrt{2/\sqrt3 - 1} \approx \mp 0.393320\,i , $$
因为$x^2 = 1 \pm 2/\sqrt3$满足$3x^4 - 6x^2 - 1 = 0$。实根$-\wp(\varpi/3)$满足$x^3 - x < 0$，所以只有$\wp(\varpi/3)$给出第三章中两个实的3阶点。

## 伽罗瓦作用

设$E$定义在$K \subseteq \mathbb{C}$上，令$K(E[n])$为在$K$上由$E[n]$中各点的坐标生成的域。

::: proposition prop:ctor-galois-torsion (伽罗瓦对挠点的作用)
设$E$是域$K \subseteq \mathbb{C}$上的椭圆曲线，且$n \geq 2$。则$K(E[n])/K$是有限伽罗瓦扩张。其伽罗瓦群中每个$\sigma$通过$\sigma(x, y) = (\sigma(x), \sigma(y))$作用在$E[n]$上，是群自同构。取基$P_1, P_2$，矩阵
$$ \rho_n(\sigma) = \begin{pmatrix} a & b \\ c & d \end{pmatrix} , \qquad \sigma(P_1) = aP_1 + cP_2 , \quad \sigma(P_2) = bP_1 + dP_2 , $$
定义了一个单射同态 $\rho_n \colon \operatorname{Gal}(K(E[n])/K) \to \mathrm{GL}_2(\mathbb{Z}/n\mathbb{Z})$。
:::

::: proof
变为短形式$y^2 = f(x)$在$K$上是线性的，所以可以使用它。令奇数$n$时$F = \psi_n$，偶数$n$时$F = fg_n$。由@prop:ctor-division-product，它的根是$E[n] \setminus \{O\}$的$x$坐标。对于$n \geq 4$，这依赖于@prop:tors-division-recursion中所引用的部分。置$G(T) = F(T)\prod_{F(x_0) = 0}(T^2 - f(x_0))$。这个乘积在$F$的根上对称，所以由@cor:splf-symmetric-roots得$G \in K[T]$。它的根是$E[n]$的坐标，所以$K(E[n])$是$K$上的分裂域，并且由@thm:ftgt-galois-equiv知它是伽罗瓦的，因为$K$的特征为0。

每个$\sigma$固定$a$和$b$，而@prop:glaw-formulas的公式的系数在$K$中。所以$\sigma(P + Q) = \sigma(P) + \sigma(Q)$，且$\sigma$把$E[n]$映到自身，逆映射为$\sigma^{-1}$。于是$\rho_n(\sigma\tau) = \rho_n(\sigma)\rho_n(\tau)$。若$\rho_n(\sigma) = 1$，则$\sigma$固定$K(E[n])$的生成元，所以$\sigma = 1$。
:::

所以$[K(E[n]) : K]$整除$\#\mathrm{GL}_2(\mathbb{Z}/n\mathbb{Z})$，当素数$n = p$时这个数为$(p^2 - 1)(p^2 - p)$。对于$n = 2$，这是$6$，且$\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z}) \cong S_3$置换三个2阶点。三条$\mathbb{Q}$上的曲线展示了这个范围。

- 对于$y^2 = x^3 - x$，根$0, \pm1$是有理数，且$\rho_2$是平凡的。
- 对于$y^2 = x^3 - 2$，$\mathbb{Q}(E[2]) = \mathbb{Q}(\sqrt[3]2, e^{2\pi i/3})$的次数为6（@prop:ftgt-s3），所以$\rho_2$是满射。
- 对$y^2 + y = x^3 - x$，$\mathbb{Q}(E[2])$是不可约多项式$4x^3 - 4x + 1$的分裂域。$x^3 - x + \tfrac14$的判别式为$-4(-1)^3 - 27 \cdot \tfrac1{16} = \tfrac{37}{16}$，不是平方数。由@thm:cgal-cubic，该群为$S_3$，且$\rho_2$是满射。

::: check chk:ctor-torsion
1. 一条椭圆曲线在$\mathbb{C}$上恰好有几阶为5的点？
2. 一条定义在$\mathbb{Q}$上的曲线有一个2阶有理点。为什么$\rho_2$的像不能是整个$\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z})$？
3. 对$y^2 + y = x^3 - x$，域$\mathbb{Q}(E[2])$包含于$\mathbb{R}$。限制在其上的复共轭所对应的$\rho_2$是什么？
:::
