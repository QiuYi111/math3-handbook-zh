---
title: 氢原子是自伴的吗？
---

1926年，薛定谔把氢原子的能级作为微分算子的特征值求出。在以$\hbar^2/2m$和电荷平方为$1$的单位制下，该算符为
$$ H u = -\Delta u - \frac{1}{|x|} u , \qquad u \in C_c^\infty(\mathbb{R}^3) . $$ {#eq:krel-hydrogen}
它是良定义的，因为$\int_{|x| < 1} |x|^{-2} \, dx = 4\pi$由极坐标可得（@thm:cvar-polar），所以$u/|x| \in L^2(\mathbb{R}^3)$。它是对称的，因为势$V(x) = -1/|x|$是实值的。对$\psi(x) = e^{-|x|/2}$和$r = |x| > 0$，有$\Delta \psi = (\frac14 - \frac1r) \psi$，所以在原点以外$H \psi = -\frac14 \psi$。这是氢原子的基态，能量为$-\frac14$（@fig:krel-opening）。

时间演化$e^{-itH}$和谱测度只对自伴算子存在（@thm:spub-spectral）。如果有多个自伴延拓，就会得到多个不同的物理规律，谱也不同。因此问题在于$H$是否恰好有一个自伴延拓，即它的闭包是否自伴。

对于有界实值势，答案是肯定的：$-\Delta + V$在$H^2(\mathbb{R}^3)$上是自伴的（由@prop:sadj-sum-product的第3部分），它在$C_c^\infty(\mathbb{R}^3)$上的限制本质上是自伴的。但$1/|x|$不是有界的。第二章中的外尔方法一次只处理一个角动量，对多个电子失效。加藤在1951年[@kato1951]对所有原子回答了这个问题。他的想法是：$V$的奇异部分相对于$-\Delta$很小。对于在$L^2$中归一化的高斯函数$u = e^{-r^2/2s^2}$，有$\lVert \nabla u \rVert^2 = \frac{3}{2s^2}$，而$\langle u, V u \rangle = -\frac{2}{\sqrt\pi \, s}$。@sec:krel-relative把这一点作为定义，@sec:krel-kato-rellich证明加藤定理。

::: check chk:krel-opening
1. 若接受 $\psi$ 的弱拉普拉斯是函数 $(\frac14 - \frac1r) \psi$，则 $\psi(x) = e^{-|x|/2}$ 属于 $H^2(\mathbb{R}^3)$。$\psi / |x|$ 属于 $L^2$ 吗？
2. 对于标准化高斯分布，求宽度$s$使得$|\langle u, V u \rangle| = \lVert \nabla u \rVert^2$，并证明$|\langle u, V u \rangle| / \lVert \nabla u \rVert^2 \to 0$当$s \to 0$时成立。
:::
