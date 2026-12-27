---
title: 练习
---

::: exercise exr:erl-stabilizer-euclidean {level=1}
把点$p = (3, 0)$在$\mathrm{E}(2)$中的稳定子写成映射集$u \mapsto Q u + t$的形式。再找出$\mathrm{E}(2)$中所有把集合$\{(1, 0), (-1, 0)\}$映到自身的元素。
:::

::: exercise exr:erl-affine-triangles {level=1}
求一个仿射映射，使它把$(0, 0)$、$(1, 0)$、$(0, 1)$分别映到$(1, 1)$、$(3, 2)$、$(2, 4)$。再用它说明：“$A$处的角是直角”不是仿射几何的不变性质。
:::

::: exercise exr:erl-klein-half {level=1}
由@def:erl-cayley-klein-distance计算$d_K((0, 0), (\tfrac12, 0))$和$d_K((-\tfrac12, 0), (\tfrac12, 0))$，再比较这两个值。
:::

::: exercise exr:erl-klein-to-poincare {level=2}
设$\sigma(x) = (x_1, x_2) / (1 + x_3)$是@exr:hyb-stereographic中从$\mathbf{H}^2$到庞加莱圆盘的映射。证明$\sigma \circ \kappa^{-1}$是从克莱因模型到庞加莱圆盘的映射$u \mapsto u / (1 + \sqrt{1 - |u|^2})$。求$(\tfrac12, 0)$的像，并证明这个映射把每个点向中心移动，且固定中心。
:::

::: exercise exr:erl-elliptic-distance {level=2}
设$P = [1 : 0 : 1]$和$Q = [0 : 1 : 1]$。求它们的椭圆距离。求直线$PQ$与二次曲线$x_1^2 + x_2^2 + x_3^2 = 0$的两个复交点$A$和$B$，再验证这一对点满足@prop:erl-elliptic-cayley-klein。
:::

::: exercise exr:erl-affine-from-euclidean {level=2}
结合@prop:erl-transfer与仿射群，证明两件事。第一，平行四边形的两条对角线互相平分。第二，三角形三边中点连成的三角形，面积是原三角形的四分之一。
:::

::: exercise exr:erl-sphere-quotient {level=2}
证明$\mathrm{SO}(3)$传递地作用在$S^2$上，$e_3$的稳定子是由形如$\operatorname{diag}(R_\theta, 1)$的矩阵构成的群，从而$S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$。在$\mathrm{SO}(3)$中找出一个满足$g e_3 = (1, 0, 0)$的$g$，并把$(1, 0, 0)$的稳定子写成$g\,\mathrm{SO}(2)\,g^{-1}$的形式。
:::

::: exercise exr:erl-form-reflection-example {level=2}
设$B(x, y) = x_1 y_1 - x_2 y_2$定义在$\mathbb{R}^2$上，且$v = (2, 1)$。写出$r_v$关于@alg:erl-form-reflection的矩阵。验证$r_v$固定$(1, 2)$，并把$v$映到$-v$。$r_v$是否把双曲线的分支$x_1 > 0$$x_1^2 - x_2^2 = 1$映到自身？
:::

::: exercise exr:erl-compute-decompose {level=2 compute=true}
用 erlangen 包中的 Decompose 函数，取$\varepsilon = 0$分解滑动反射$u \mapsto (u_1 + 2, -u_2)$，取$\varepsilon = -1$分解$B_1 R_{\pi/2}$。写出每次反射的直线名称，说明每种情况下反射的个数，再把各次反射按顺序乘回去。
:::

::: exercise exr:erl-three-reflections-axis {level=3}
给出@thm:erl-three-reflections在$\mathrm{O}(3)$中的第二个证明。计算$\det(A - \det A \cdot I)$，证明$\mathrm{O}(3)$中的每个元素$A$都有一个特征值为$\det A$的特征向量$u$。然后把$e_3$换成$u$。
:::

::: exercise exr:erl-cd-sharp {level=3}
设$\operatorname{diag}(R_\theta, R_\varphi)$是$\mathbb{R}^4$中的旋转，其中$\theta$和$\varphi$都不是$2\pi$的倍数。证明该旋转恰好能写成四个反射的乘积，且不能少于四个。
:::

::: exercise exr:erl-klein-perpendicular {level=3}
设$L_m$和$L_n$是$\mathbf{H}^2$中两条相交的直线，设$[m]$是直线$\kappa(L_m)$关于$C$（@def:pmap-polar）的极点。利用@prop:hyb-two-reflections证明：这两条直线互相垂直，当且仅当$\mathbb{RP}^2$中构成弦$\kappa(L_n)$的直线经过$[m]$。求弦$u_1 = \tfrac12$的极点，并证明它就是曲线$C$上弦两端点处切线的交点。
:::

::: exercise exr:erl-degenerate {level=3}
设$B(x, y) = x_1 y_1 + x_2 y_2$在$\mathbb{R}^3$上，为退化形式。证明每个反射$r_v$关于$B$固定$e_3$，且具有形式$(x', x_3) \mapsto (H x', x_3 + c \cdot x')$，其中$x' = (x_1, x_2)$、$H$属于$\mathrm{O}(2)$，$c$属于$\mathbb{R}^2$。找出一个不属于$\mathrm{O}(B)$的反射积的元素。
:::

::: exercise exr:erl-principal-group {level=4 source=klein1872}
克莱因把空间中运动、相似映射和反射构成的群称为主群，把该群保持不变的性质称为几何性质。证明：在平面中，这个群是$\mathrm{Sim}(2)$，且$0$的稳定子是满足$u \mapsto k Q u$的映射构成的群，其中$k > 0$，$Q$∈$\mathrm{O}(2)$。在克莱因的意义下，“三角形$ABC$有一个直角”和“线段$AB$的长度为$1$”这两个性质中，哪些是几何性质？
:::

::: exercise exr:erl-laguerre {level=4 source=cayley1859}
兰兰的构造也给出欧几里得角。设$I = [1 : i : 0]$和$\bar I = [1 : -i : 0]$，为直线$z = 0$在每个圆$x^2 + y^2 = r^2 z^2$上的两个复点。设过$0$的两条直线方向分别为$(\cos \alpha, \sin \alpha)$和$(\cos \beta, \sin \beta)$，并设$L_\alpha = [\cos \alpha : \sin \alpha : 0]$和$L_\beta$为它们在$z = 0$上的交点。证明$(I, \bar I; L_\alpha, L_\beta) = e^{2 i (\alpha - \beta)}$，因此这两条直线之间的夹角是$\tfrac{1}{2i} \log$个交叉比，至多相差符号和$\pi$的倍数。
:::

::: exercise exr:erl-transfer-conic {level=4 source=hawkins1984}
克莱因纲领通过一个双射比较两种几何，这个双射把一个群作用对应到另一个群作用。设$\nu(t) = [1 : t : t^2]$，其中$t$∈$\mathbb{R}$，并设$\nu(\infty) = [0 : 0 : 1]$。证明$\nu$是从$\mathbb{RP}^1$到二次曲线$y^2 = x z$的双射。对满足$a d - b c \ne 0$的$g(t) = (a t + b) / (c t + d)$，求一个$3 \times 3$矩阵$M$满足$\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$。因此，配上作用$\mathrm{PGL}_2(\mathbb{R})$的射影直线就是一条二次曲线，也带有保持它的射影映射。
:::

::: exercise exr:erl-product-geometry {level=4 source=thurston1982}
设$X = S^2 \times \mathbb{R}$，再让$G = \mathrm{O}(3) \times \mathrm{E}(1)$通过$(A, h) \cdot (x, s) = (A x, h(s))$作用，其中$\mathrm{E}(1)$是形如$s \mapsto \pm s + c$的映射构成的群。证明这个作用是传递的，求$(e_3, 0)$的稳定子，并把$X$写成$G / H$。证明稳定子中没有元素能把$\mathbb{R}$上点$(e_3, 0)$处的方向映成沿$S^2$的方向。
:::

## 讨论

- 克莱因纲领先考虑群，再考虑空间。本卷中是否有某个定理，用群表述比用点表述更容易？
- 三个度量平面的稳定子都是$\mathrm{O}(2)$，而@thm:erl-three-reflections对三者有同一个证明。在本卷的证明中，曲率的符号在哪里有影响？在哪里没有影响？
