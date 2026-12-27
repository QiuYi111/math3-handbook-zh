---
title: 明登定理
---

由绝妙定理（@thm:egr-theorema-egregium），局部等距保持高斯曲率。一般情况下逆命题不成立（@prop:egr-same-k-not-isometric），但当曲率恒定时成立。费迪南德·明登于1839年证明了这一点[@minding1839]，这一结果称为**明登定理**。我们用测地极坐标来证明它。

## 极坐标中的度量

设$p \in S$，并取$\varepsilon > 0$足够小，使$\exp_p$是从$T_pS$中半径为$\varepsilon$的开圆盘$B_\varepsilon$（@thm:geo-exp-diffeo）到$S$的一个开集上的微分同胚。$T_pS$的一组标准正交基$\mathbf{e}_1, \mathbf{e}_2$给出@def:geo-polar-coordinates的测地极坐标，
$$ \mathbf{x}(\rho, \theta) = \exp_p(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$
在这种坐标中，$E = 1$且$F = 0$，由@thm:geo-jacobi-polar，函数$g = \sqrt{G}$满足
$$ g_{\rho\rho} + K g = 0 , \qquad g \to 0 \ \text{ and } \ g_\rho \to 1 \ \text{ as } \rho \to 0 . $$ {#eq:ccs-jacobi}
当$K$为常数时，对每个固定的$\theta$，@eq:ccs-jacobi是一个常系数线性方程。它在$(0, \varepsilon)$上的解是$A\,c(\rho) + B\,s(\rho)$，其中$c$和$s$分别是满足$c(0) = 1$、$c'(0) = 0$和$s(0) = 0$、$s'(0) = 1$的解。两个极限给出$A = 0$和$B = 1$。所以
$$ \sqrt{G} = \begin{cases} \sin(\sqrt{K}\rho)/\sqrt{K} , & K > 0 , \\ \rho , & K = 0 , \\ \sinh(\sqrt{-K}\rho)/\sqrt{-K} , & K < 0 . \end{cases} $$ {#eq:ccs-polar-metric}
所有具有相同常曲率的曲面，其度量都相同。当$K = -1$时，它是$d\rho^2 + \sinh^2\rho\,d\theta^2$。

## 定理

::: theorem thm:ccs-minding (明登)
设$S$和$\bar S$是具有相同常高斯曲率$K$的正则曲面。设$p \in S$、$\bar p \in \bar S$，并设$L \colon T_pS \to T_{\bar p}\bar S$是线性等距。则存在$p$的邻域$V$和$\bar p$的邻域$\bar V$，以及等距$\psi \colon V \to \bar V$，满足$\psi(p) = \bar p$和$d\psi_p = L$。
:::

::: proof
选择$\varepsilon > 0$，使得$\exp_p$和$\exp_{\bar p}$分别在$T_pS$和$T_{\bar p}\bar S$的圆盘$B_\varepsilon$上是微分同胚。令$V = \exp_p(B_\varepsilon)$，$\bar V = \exp_{\bar p}(B_\varepsilon)$，以及
$$ \psi = \exp_{\bar p} \circ L \circ \exp_p^{-1} \colon V \to \bar V . $$
映射$L$把$B_\varepsilon$映到$B_\varepsilon$上，所以$\psi$是从$V$到$\bar V$的微分同胚，并且满足$\psi(p) = \bar p$。$\exp_p$在$\mathbf{0}$处的微分是恒等映射，$\exp_{\bar p}$的微分也是。所以$d\psi_p = L$成立，而它保持内积。

设$\mathbf{e}_1, \mathbf{e}_2$是$T_pS$的标准正交基，而$\bar{\mathbf{e}}_i = L\mathbf{e}_i$是$T_{\bar p}\bar S$的标准正交基。设$\mathbf{x}$和$\bar{\mathbf{x}}$是关于这些基的极坐标。由于$L$是线性的，它把$\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$映到$\rho\cos\theta\,\bar{\mathbf{e}}_1 + \rho\sin\theta\,\bar{\mathbf{e}}_2$。所以$\psi \circ \mathbf{x} = \bar{\mathbf{x}}$。这两个坐标图都有$E = 1$、$F = 0$和相同的$G$，由@eq:ccs-polar-metric给出。在每个集合$0 < \theta - \theta_0 < 2\pi$上，极坐标都是坐标图，所以由@thm:ffm-isometry-criterion，$\psi$在$V \setminus \{p\}$的每一点保持第一基本形式。在$p$处它也保持第一基本形式，因为$d\psi_p = L$。所以$\psi$是等距。
:::

取$\bar S = S$和$\bar p = p$。那么$L$可以是$T_pS$的任意旋转，定理给出一个以$p$为中心的小邻域的等距变换，该变换将其绕$p$旋转。取$\bar p \ne p$，定理将$S$的一个小部分移动到另一点。因此，在曲率恒定的表面上，一个小图形可以自由地移动和旋转，其长度与角度均不改变。赫尔姆霍茨称这种性质为*自由可动性*，这也是这些表面上三角形全等关系如同在平面上一样成立的原因。反之亦然。如果一个连通表面的任意两点都有等距邻域，则由《伟大定理》可知，$K$在任意两点处的值相同，因此$K$为常数。

这个定理是局部的。圆柱面和平面具有$K = 0$，但圆柱面包含闭测地线，而平面没有，因此它们不等距。该定理给出了小部分的等距变换，下一个例子将具体写出一些这样的变换。

::: example ex:ccs-spindle (纺锤形和凸起部分是球面的组成部分。)
纺锤体和隆起部分具有图表@sec:ccs-revolution，带有@eq:ccs-chart、$E = 1$、$F = 0$和$G = C^2\cos^2 s$。设$\boldsymbol{\sigma}(s, \lambda) = (\cos s\cos\lambda, \ \cos s\sin\lambda, \ \sin s)$为纬度$s$、经度$\lambda$的单位球面，带有$E = 1$、$F = 0$和$G = \cos^2 s$。映射$(s, \theta) \mapsto \boldsymbol{\sigma}(s, C\theta)$具有$d\lambda = C\,d\theta$，因此它将球面的度量$ds^2 + \cos^2 s\,d\lambda^2$映射到$ds^2 + C^2\cos^2 s\,d\theta^2$。从旋转曲面到球面的映射，将$\mathbf{x}(s, \theta)$映射到$\boldsymbol{\sigma}(s, C\theta)$，在$\theta$属于长度小于$2\pi$的区间时，是局部等距映射。具有$C < 1$的纺锤体是角度为$2\pi C$的球面二面角，被弯折使得其两条边相接。具有$C > 1$的隆起部分来自带状区域$\lvert \sin s \rvert \le 1/C$在经度区间长度为$2\pi C$的部分，该部分绕球面多圈延伸。
:::

同样的想法也给出了由平面扇形形成的锥面，且@exr:ccs-minding-explicit将表面表示为$K = -1$的双曲平面的片段。

::: check chk:ccs-minding
1. 写出单位球面在北极处的测地极坐标下的度量，并验证@eq:ccs-polar-metric。
2. 为什么半径为$2$的球面上没有任何一部分可以等距地映射到单位球面的一部分？
3. 设$S$具有$K = -1$。半径为$\rho$的测地圆关于$p$，当$\rho$很小时，其长度是多少？
:::
