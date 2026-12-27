---
title: 不可约特征构成一组基
---

不可约特征在$\mathcal{C}(G)$中正交归一，所以线性无关。它们的个数至多为$r$，其中$r$是共轭类的个数。对于$S_3$和$S_4$，我们恰好找到了$3$个和$5$个。本节说明这总是成立。

::: theorem thm:chor-basis (不可约特征构成一组基) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
$G$的不可约特征构成$\mathcal{C}(G)$的一组正交归一基。
:::

::: proof
由@thm:chor-orthogonality知，不同的不可约特征互相正交，范数为$1$。所以它们线性无关：若$\sum_\chi c_\chi\chi = 0$，则与$\psi$作内积得$c_\psi = 0$。剩下要数它们的个数。由@thm:rgal-modules知，$G$的不可约表示就是单$\mathbb{C}[G]$-模，表示等价就是模同构。由@cor:chor-determines以及@def:chor-character后面的注记可知，两个不可约表示等价当且仅当它们的特征相同。所以$|\operatorname{Irr}(G)|$就是单$\mathbb{C}[G]$-模在同构意义下的个数。由A6的@thm:artw-sum-of-squares知，$\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$，其中$r$是共轭类的个数。由A6的@thm:artw-artin-wedderburn知，这个$r$也是单模的个数。所以$|\operatorname{Irr}(G)| = r = \dim \mathcal{C}(G)$。而$r$维空间中的$r$个线性无关向量构成一组基。
:::

只有计数的步骤需要用到A6。@exr:chor-basis-fourier用特征和舒尔引理证明了该定理，不需要用到$\mathbb{C}[G]$的结构。@fig:chor-class-functions对$S_3$说明了该定理。把每个类$C$上的值乘以$\sqrt{|C|/|G|}$。这样@def:chor-inner-product就变成了$\mathbb{C}^3$中的标准内积，三个不可约特征变成三个正交归一向量。

::: figure fig:chor-class-functions {fig=a8-chor-class-functions width=0.8}
在图$C$中，把$S_3$的类函数看作$\mathbb{R}^3$中的向量，每个类上的值按$\sqrt{|C|/6}$缩放。三个不可约特征变为$(0.408, 0.707, 0.577)$、$(0.408, -0.707, 0.577)$和$(0.816, 0, -0.577)$。它们是三个正交归一向量，所以构成一组基。
:::

::: corollary cor:chor-sum-squares (数不可约特征) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
不可约特征标个数等于$G$的共轭类个数，也等于$G$的共轭类个数，以及$|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$的共轭类个数。
:::

::: proof
第一个断言是@thm:chor-basis证明中的计数，第二个是@cor:chor-regular。
:::

这是A6的@thm:artw-sum-of-squares那种形式，正如A6所承诺的：其中的$n_i$就是度数$\chi(1)$。@fig:chor-sum-squares对$S_4$说明了这一点。在这里，仅凭推论就能确定这些度数。共有$5$个共轭类，所以$24$必须写成五个平方之和，其中一项是平凡特征的$1$。简单搜索表明，$1 + 1 + 4 + 9 + 9$是唯一的这种和。

::: figure fig:chor-sum-squares {fig=a8-chor-sum-squares width=0.9}
把$S_4$的不可约特征的度数画成边长$1, 1, 2, 3$和$3$的正方形的面积。它们的面积之和$1 + 1 + 4 + 9 + 9$恰好填满一个$4 \times 6$格子的矩形，共$24$个单位格，每个格子对应$S_4$中的一个元素。
:::

## 傅里叶反演

设$f: G \to \mathbb{C}$为任意函数，不仅限于类函数。对于表示$\rho$，定义$\hat{f}(\rho) = \sum_{g}f(g)\rho(g)$，其为大小为$\rho$的矩阵。对每一类不可约表示任选一个，记为$\rho$，其度为$d_\rho$。对于$G = C_n$，所有$\rho$的度均为$1$，且$\hat f$是离散傅里叶变换。

::: theorem thm:chor-fourier-inversion (傅里叶反演与普朗歇尔定理) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
设$f, h: G \to \mathbb{C}$，并令$h^{*}(g) = \overline{h(g^{-1})}$。则
$$ f(g) = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\rho(g^{-1})\hat{f}(\rho)\bigr), $$
$$ \sum_{g \in G}f(g)\overline{h(g)} = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\hat{f}(\rho)\widehat{h^{*}}(\rho)\bigr), $$
其中，每类不可约表示各取一个$\rho$。
:::

::: proof
第一个公式的两边关于$f$都是线性的，因此只需取$f = \delta_x$，在$x$处取值为$1$，在其他位置取值为$0$。则$\hat{f}(\rho) = \rho(x)$，右边为$\frac{1}{|G|}\sum_\rho d_\rho\chi_\rho(g^{-1}x)$。由@cor:chor-regular可知，其结果为$\frac{1}{|G|}\chi_{\mathrm{reg}}(g^{-1}x)$，当$g = x$时为$1$，否则为$0$，即为$\delta_x(g)$。

对于第二个公式，令 $(f * k)(x) = \sum_y f(y)k(y^{-1}x)$。设 $x = yz$；则 $\widehat{f * k}(\rho) = \sum_{y, z}f(y)k(z)\rho(y)\rho(z) = \hat{f}(\rho)\hat{k}(\rho)$。将第一个公式应用于 $f * h^{*}$ 在 $g = 1$。左边是 $(f * h^{*})(1) = \sum_y f(y)h^{*}(y^{-1}) = \sum_y f(y)\overline{h(y)}$。
:::

当$\rho$是单位ary（@exr:chor-basic-proof）时，$\widehat{h^{*}}(\rho)$是$\hat{h}(\rho)$的共轭转置。类函数是每个$\rho$对应的$f$带$\hat{f}(\rho)$标量，对于它们，公式表现为在基$\operatorname{Irr}(G)$（@exr:chor-fourier-proof）上的展开。

以$f$在$S_3$上的$1$在$1$上的旋转$r$为例，其余部分为$0$，并使用@sec:rgal-opening的整数矩阵表示平面。则$\hat{f}(1) = 2$、$\hat{f}(\operatorname{sgn}) = 2$、
$$ \hat{f}(\chi) = I + r = \begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}. $$
在$g = r$、$\operatorname{tr}(r^{-1}(I + r)) = \operatorname{tr}(r^2 + I) = -1 + 2 = 1$及公式给出$\frac{1}{6}(2 + 2 + 2 \cdot 1) = 1 = f(r)$。在$g = r^2$处它给出$\frac{1}{6}(2 + 2 + 2\operatorname{tr}(r + r^2)) = \frac{1}{6}(4 - 4) = 0$。@fig:chor-fourier展示了函数及其系数。对于普朗歇尔公式，当$h = f$、$\widehat{f^{*}}(\chi) = I + r^2$和$\operatorname{tr}((I + r)(I + r^2)) = \operatorname{tr}(2I + r + r^2) = 2$时，右边为$\frac{1}{6}(4 + 4 + 2 \cdot 2) = 2$，即满足$f = 1$的元素个数。

::: figure fig:chor-fourier {fig=a8-chor-fourier width=0.95}
左图：在$S_3$上的函数$f$，在$1$和$r$处取值为$1$，以六个元素表示，其中两个元素被填上。右图：其傅里叶系数为数值$\hat{f}(1) = 2$和$\hat{f}(\operatorname{sgn}) = 2$，以及$2 \times 2$矩阵$\hat{f}(\chi) = I + r$。逆变换公式中的权重$d_\rho = 1, 1, 2$位于下方。
:::

::: check chk:chor-basis
1. $D_4$ 有多少个不可约特征，以及它们的度数是多少？
2. 一个类函数 $\varphi$ 对所有 $\chi \in \operatorname{Irr}(G)$ 都有 $\langle \varphi, \chi \rangle = 0$。$\varphi$ 是什么？
3. 对于$f = \delta_1$，$\hat{f}(\rho)$是什么？在$g = 1$处，反演公式说明了什么？
:::
