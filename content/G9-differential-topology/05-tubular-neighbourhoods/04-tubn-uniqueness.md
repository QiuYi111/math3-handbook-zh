---
title: 唯一性
---

你可以用直线法线段画曲线的管，也可以用弯曲的线段，可以画粗，也可以画细。本节说明，对紧的$S$，所有这些选择在保持$S$不动的环境等距同痕下是相同的。

## 法向分量

设$S$是$M$的紧致子流形，二者都没有边界，并设$e \colon \nu_S \to M$是如@sec:tubn-tubes所述的管状邻域。对于$(z, v) \in \nu_S$，设$A_e(z, v)$是$t \mapsto e(z, tv)$在$t = 0$处的导数的法向部分，即它到$\nu_S$在$z$上方的纤维的正交投影。映射$A_e \colon \nu_S \to \nu_S$在各纤维上是线性的。它是一个丛同构：$de$在$(z, \mathbf{0})$处是同构，且它在$T_zS$上是恒等映射，因此它在$T_zM / T_zS$上诱导出同构。我们称$A_e$为$e$的*法向导数*。对于@thm:tubn-tubular中的管状邻域，它就是恒等映射。

## 放大看

通过“显微镜”放大来看$S$。如果不断放大$S$上某点附近的一个小邻域，弯曲的纤维看起来就像直的，如@fig:tubn-microscope所示。按因子$1/t$放大是一个同痕，在$t = 0$处图像是线性的。

::: figure fig:tubn-microscope {fig=g9-tubn-microscope width=1.0}
对于满足$f(z, \mathbf{0}) = z$的映射$f$，它在三种尺度下所呈现的纤维与平行于$S$的直线的像。(a) 映射$f_1 = f$。(b) 对于$t = 1/3$的映射$f_t$，它是$f$在$S$附近的部分，并在法向上放大了三倍。(c) 极限映射$f_0$在每条纤维上是线性的。
:::

::: lemma lem:tubn-microscope (显微镜) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$c > 0$，并设$f$是开集$D_{2c}\nu_S = \{ |v| < 2c \}$到$\nu_S$中的光滑嵌入，满足对所有$z \in S$都有$f(z, \mathbf{0}) = (z, \mathbf{0})$。设$m_t(z, v) = (z, tv)$。这些映射
$$ f_t = m_{1/t} \circ f \circ m_t \quad (0 < t \leq 1) , \qquad f_0(z, v) = (z, A_f(z, v)) $$ {#eq:tubn-microscope}
在$D_{2c}\nu_S \times [0, 1]$上构成一个光滑映射。这里$A_f$是$f$的法向导数，其定义与管状邻域的情形相同，即沿$S$方向求导。每个$f_t$都是光滑嵌入，且在$S$上是恒等映射。
:::

::: proof
当$t > 0$时，映射$f_t$对所有变量都是光滑的，且作为嵌入的复合仍是嵌入。映射$f_0$是丛同构。在$t = 0$处的光滑性是局部问题。设$z_0 \in S$。在$S$中取$z_0$的一个邻域$V$，在其上取坐标以及$\nu_S$在$V$上的平凡化，并设$x_0$为$z_0$的坐标。在那里，当$x$接近$x_0$且$y \in \mathbb{R}^k$较小时，有$f(x, y) = (p(x, y), q(x, y))$，其中$p(x, \mathbf{0}) = x$且$q(x, \mathbf{0}) = \mathbf{0}$。由微积分基本定理
$$ q(x, y) = \int_0^1 \frac{d}{ds} q(x, sy) \, ds = B(x, y) \, y , \qquad B(x, y) = \int_0^1 \frac{\partial q}{\partial y}(x, sy) \, ds . $$ {#eq:tubn-hadamard}
矩阵$B$关于$(x, y)$是光滑的。映射$m_{1/t}$在每个平凡化中把纤维坐标乘以$1/t$，因此对于$t > 0$
$$ f_t(x, y) = \Bigl( p(x, ty) , \ \tfrac1t \, q(x, ty) \Bigr) = \bigl( p(x, ty) , \ B(x, ty) \, y \bigr) . $$ {#eq:tubn-smooth-at-zero}
右边关于$(x, y, t)$是光滑的，在$t = 0$处也一样，只要$x$接近$x_0$且$ty$较小。当$t = 0$时，它是$(x, B(x, \mathbf{0}) y)$。由于$B(x, \mathbf{0}) = \frac{\partial q}{\partial y}(x, \mathbf{0})$，这就是$f_0$。
:::

## 定理

::: theorem thm:tubn-uniqueness (管的唯一性) {lean="none: Mathlib has no tubular neighbourhoods"}
设$S \subseteq M$是紧致子流形，二者都没有边界，并设$e_0, e_1 \colon \nu_S \to M$是$S$的管状邻域。令$A = A_{e_1}^{-1} \circ A_{e_0}$。对于每个$c > 0$，存在$M$的一个紧支集环境同痕$\Phi$，使得对所有$z \in S$和所有$t$都有$\Phi_t(z) = z$，并且
$$ \Phi_1 \circ e_0 = e_1 \circ A \qquad \text{on } \overline{D}_c\nu_S . $$ {#eq:tubn-uniqueness}
:::

::: proof
以下所有同痕都是紧致带边流形$\overline{D}_c\nu_S$上的映射，并且在$S$上是恒等映射。

*第 1 步：放进另一个管状邻域。* 由于$S$是紧致的，所以存在$r \in (0, 1)$，使得$e_0(D_{2rc}\nu_S) \subseteq e_1(\nu_S)$。由$e_0 \circ m_s$（其中$s$）给出的从$1$到$r$的映射构成从$e_0$到$e_0 \circ m_r$的一个同痕。

*第二步：显微镜。* 映射 $f = e_1^{-1} \circ e_0 \circ m_r$是 $D_{2c}\nu_S$在 $\nu_S$中的嵌入。由 @lem:tubn-microscope可知，从 $1$到 $0$的映射 $e_1 \circ f_t$具有 $t$，构成从 $e_0 \circ m_r$到 $e_1 \circ f_0$的同伦。由链式法则得 $A_f = A_{e_1}^{-1} \circ A_{e_0} \circ m_r = A \circ m_r$。

*第 3 步：回到原来的大小。* 由$e_1 \circ A \circ m_s$给出的映射（参数为$s$）从$r$到$1$构成从$e_1 \circ f_0$到$e_1 \circ A$的一个同痕。

于是，$\overline{D}_c\nu_S$的嵌入$e_0$和$e_1 \circ A$是同痕的，同痕为$F$，它在$S$上是恒等映射。@thm:tubn-isotopy-extension给出$\Phi$，其中$\Phi_t \circ F_0 = F_t$。在$t = 1$处，这是@eq:tubn-uniqueness；而对于$z \in S$，它表明$\Phi_t(z) = z$。
:::

同构$A$是必要的。把一条直线在$\mathbb{R}^3$中所有法向量绕该直线旋转，转角沿直线增长。结果仍然是一个管状邻域，但它在$S$上有另一个法向导数。固定$S$的同痕一般不能消除它：在$\mathbb{R}^3$中的一个圆上，完整旋转的圈数保持不变。

对于$S$中$M = \mathbb{R}^n$里的一点以及$c = 1$，这说明一个嵌入的球可以移到它的线性部分。@sec:tubn-discs从这里开始。

## 闭管状邻域作为集合

集合$e(\overline{D}_c\nu_S)$在相差一个环境同痕的意义下不依赖于$e$和$c$的选择。

::: corollary cor:tubn-closed-tubes (封闭管是唯一的) {lean="none: Mathlib has no tubular neighbourhoods"}
设$e_0$和$e_1$是$M$的紧致子流形$S$的管状邻域，并设$c, c' > 0$。存在一个紧支集环境同痕$\Phi$，它固定$S$的各点，并满足$\Phi_1(e_0(\overline{D}_c\nu_S)) = e_1(\overline{D}_{c'}\nu_S)$。所以流形$e(\overline{D}_c\nu_S)$和$M \setminus e(D_c\nu_S)$在相差微分同胚的意义下不依赖于$e$和$c$。
:::

::: proof
由该定理，可以从$e_1 \circ A$开始。在每条纤维上令$B = (A^{\mathsf T}A)^{-1/2}$为正定平方根。它关于$z$是光滑的，因为平方根是正定矩阵上的光滑映射，是局部微分同胚$X \mapsto X^2$的逆。对于$0 \leq s \leq 1$，映射$(1 - s) I + s B$是正定的，所以$A_s = A \, ((1 - s) I + s B)$可逆。映射$e_1 \circ A_s$在$\overline{D}_c\nu_S$上构成从$e_1 \circ A$到$e_1 \circ O$的同痕，且$O = A (A^{\mathsf T}A)^{-1/2}$。这个$O$保持长度，因为$O^{\mathsf T}O = I$。所以$O$把$\overline{D}_c\nu_S$映到自身。最后再用$e_1 \circ O \circ m_s$做一次从$1$到$c'/c$的同痕（$s$），来改变半径。用@thm:tubn-isotopy-extension延拓这些同痕。
:::

::: example ex:tubn-knot-exterior (结的外部)
设$C \subset \mathbb{R}^3$是一个结，它是$S^1$的一个光滑嵌入的像。它的闭管状邻域$T$微分同胚于$S^1 \times D^2$，因为$\nu_C$可定向，因而是平凡的（见@exr:vbd-tube-curve）。由@cor:tubn-closed-tubes可知，流形$\mathbb{R}^3 \setminus \operatorname{int} T$只依赖于$C$。它是该结的*外部*，是一个以环面为边界的流形。由@cor:tubn-complements可知，同痕的结有微分同胚的外部。

集合$T$是确定的，但微分同胚$T \cong S^1 \times D^2$不确定。对于$j\varphi$，在$\varphi$处把纤维旋转$A_j$角所得到的管状邻域$e \circ A_j$，对不同的整数$j$各不相同。这种对$j$的选择称为该结的一个*标架*。在@sec:tubn-gluing中，这个选择很重要：沿$\partial T$的不同粘合方式会得到不同的流形。
:::

::: check chk:tubn-uniqueness
1. 计算$f_t$和$f_0$，其中$f(z, y) = (z + y^2, \, y + zy^2)$在平面内接近$S = \{ y = 0 \}$。
2. 为什么@thm:tubn-uniqueness的证明需要第一步？
3. 设$S$为一点。$\nu_S$是什么？@cor:tubn-closed-tubes说了什么？
4. 证明在何处使用了$S$的紧致性？请列举两个地方。
:::
