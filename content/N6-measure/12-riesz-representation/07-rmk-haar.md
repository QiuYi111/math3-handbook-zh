---
title: 哈尔测度
---

勒贝格测度是$\mathbb{R}^n$（@thm:omeas-translation-unique）上的平移不变测度。许多群都带有这样的测度。拓扑群是带有拓扑的群$G$，其乘法映射$(x, y) \mapsto xy$和取逆映射$x \mapsto x^{-1}$都连续。对$g \in G$和$E \subseteq G$，令$gE = \{gx : x \in E\}$。映射$x \mapsto gx$是一个同胚，其逆映射为$x \mapsto g^{-1} x$，因此当$E$是博雷尔集时，$gE$也是博雷尔集。

::: definition def:rmk-haar (哈尔测度)
设$G$是一个拓扑群，且作为拓扑空间是局部紧豪斯多夫空间。在$G$上，左**哈尔测度**是定义在$G$上的非零Radon测度$\mu \ne 0$，满足$\mu(gE) = \mu(E)$对任意$g \in G$及任一博雷尔集$E$成立。右哈尔测度则满足$\mu(Eg) = \mu(E)$。
:::

::: theorem thm:rmk-haar (哈尔测度的存在性与唯一性)
每一个作为局部紧豪斯多夫空间的拓扑群都具有左哈尔测度。两个左哈尔测度仅相差一个常数因子$c > 0$。
:::

我们不证明这个定理。阿尔弗雷德·哈尔在1933年为具有可数基的群构建了测度@haar1933，安德烈·韦伊证明了该定理对所有此类群成立@weil1940。其思想是计数。对一个紧集$K$和一个非空开集$V \ne \varnothing$，设$(K : V)$为覆盖$K$的集合$gV$的最少个数。固定一个内部非空的紧集$K_0$。当$V$缩小，并适当选取集合$V$时，比值$(K : V)/(K_0 : V)$趋于一个左不变容度。它是紧集$K$的函数，在不相交集合上可加，在$K_0$处取值为$1$。哈尔测度由此构造成，而@exr:rmk-haar1933在$\mathbb{R}$上计算该测度。

::: proposition prop:rmk-haar-examples (哈尔测度)
1. 勒贝格测度$m_n$是群$\mathbb{R}^n$在加法下的哈尔测度。
2. 在乘法下的圆群$\mathbb{T} = \{z \in \mathbb{C} : |z| = 1\}$上，弧长$\mu(E) = m(\{t \in [0, 2\pi) : e^{it} \in E\})$是哈尔测度。
3. 在群$(0, \infty)$（乘法）上，$\mu(E) = \int_E dx/x$是哈尔测度。
4. 在可逆实$n \times n$矩阵构成的群$\mathrm{GL}_n(\mathbb{R})$上，$\mu(E) = \int_E |\det X|^{-n} \, dX$既是左哈尔测度，也是右哈尔测度。这里$dX$是所有$n \times n$矩阵构成的空间$\mathbb{R}^{n^2}$上的勒贝格测度。
:::

::: proof
每种情况中，群是某个$\mathbb{R}^k$的开子集或闭子集，且测度在紧集上有限。因此，根据@thm:rmk-regular及其后的注记，它是一个Radon测度。我们验证其不变性。

1. 这是$m_n$的平移不变性，已在第3章中证明。
2. 乘以$g = e^{is}$会将角度集合$t$整体平移$s$，模$2 \pi$。将$[0, 2\pi)$在$2\pi - s$处剪开，分成两个区间，并分别平移每一段。勒贝格测度不变。@fig:rmk-haar-circle中显示了一段弧$A$及其像$gA$。
3. 对于$c > 0$，测度$E \mapsto \mu(cE)$与$\mu$在满足$0 < a < b$的区间$[a, b)$上一致，因为$\int_{ca}^{cb} dx/x = \log(b/a) = \int_a^b dx/x$。这些区间连同空集构成一个$\pi$-系，它生成$(0, \infty)$的博雷尔集，而$(0, \infty)$是有限测度的区间$[1/k, k)$的并集。由@prop:salg-sigma-finite-uniqueness可知，两个测度一致。@fig:rmk-haar-multiplicative显示了面积相等。
4. 矩阵乘法和由克拉默法则给出的逆映射都是连续的，且$\mathrm{GL}_n(\mathbb{R})$是开集$\{\det X \ne 0\}$。设$A \in \mathrm{GL}_n(\mathbb{R})$。线性映射$T(X) = AX$作用于$\mathbb{R}^{n^2}$，将$X$的每一列$x_j$映到$A x_j$。按列排列$X$的元素时，其矩阵的对角线上有$n$个块，每块为$A$，因此$\det T = (\det A)^n$。第11章对线性映射$T$证明了$m(T(E)) = |\det T| \, m(E)$。利用简单函数和单调收敛定理，可得$\int_{T(E)} h(X) \, dX = |\det T| \int_E h(AY) \, dY$对博雷尔集$h \ge 0$成立。再结合$h(X) = |\det X|^{-n}$，
$$ \mu(AE) = |\det A|^n \int_E |\det A|^{-n} |\det Y|^{-n} \, dY = \mu(E) . $$
映射$X \mapsto XA$把矩阵$X$的每一行$r$映到$rA$，这就是矩阵$A^{\mathsf T}$把$r$看作列向量时的作用。其行列式为$(\det A^{\mathsf T})^n = (\det A)^n$，同样的计算给出$\mu(EA) = \mu(E)$。
:::

::: figure fig:rmk-haar-circle {fig=n6-rmk-haar-circle width=0.45}
圆群 $\mathbb{T}$ 上从角度 $20^\circ$ 到 $70^\circ$ 的弧 $A$ 及其在 $g = e^{i \cdot 110^\circ}$ 作用下的像 $gA$。这两段弧的长度均为 $5\pi/18 \approx 0.873$。
:::

::: figure fig:rmk-haar-multiplicative {fig=n6-rmk-haar-multiplicative width=0.95}
$1/x$的图像，以及它在$[a, 2a]$上分别对$a = \frac14, \frac12, 1, 2$所围成的区域。每个区域的面积为$\int_a^{2a} dx/x = \log 2 \approx 0.693$，因此区间$[a, 2a]$具有相同的哈尔测度。
:::

左与右的哈尔测度不一定一致。在映射群$x \mapsto ax + b$与$a > 0$上，相同的雅可比计算得到左哈尔测度$da \, db/a^2$和右哈尔测度$da \, db/a$。群上的调和分析始于哈尔测度。

::: check chk:rmk-haar
1. 求$\int_E dx/x$对$E = [1, e]$的值，以及对$3E$的值。
2. 计数测度是否是群$\mathbb{Z}$在加法下的哈尔测度？
3. 写出@prop:rmk-haar-examples中第4部分在$n = 1$时的哈尔测度。
:::
