---
title: 答案与解法
---

## 自测

::: answer chk:pmap-transformations
1. $[2 : 3 : 1] \mapsto [2 : 3 : 3]$，图上的点$(2/3, 1)$。
2. 是的，因为$2I$是$I$的倍数。也是的，因为$\operatorname{diag}(-1, -1, 1) = -\operatorname{diag}(1, 1, -1)$。
3. $27 \cdot 26 \cdot 8 = 5616$.
:::

::: answer chk:pmap-frames
1. 不对。前三个点位于直线$z = 0$上。
2. $\operatorname{diag}(1, 2, 3)$将$e_1$、$e_2$、$e_3$映射到自身，并将$(1, 1, 1)$映射到$(1, 2, 3)$。
3. 射影变换按定义把每条直线映成直线，所以$f(\ell_\infty)$是一条直线。
:::

::: answer chk:pmap-cross-ratio
1. $(0, \infty; 1, 3) = (1 - 0)/(3 - 0) = 1/3$，和 $(1, 2; 3, 4) = (2 \cdot 2)/(1 \cdot 3) = 4/3$。
2. $(A, C; B, D) = 1 - 3 = -2$ 和 $(B, A; C, D) = 1/3$。
3. $\infty$，由@ex:pmap-midpoint可知，因为$0$是$1$和$-1$的中点。
:::

::: answer chk:pmap-perspectivities
1. 是的，当 $\ell \ne m$时。这是 @exr:pmap-perspectivity-fixed。
2. $x \mapsto 1/(1 - x)$.
3. 恰好一个。由@thm:pmap-three-points，存在一个射影映射满足$A \mapsto A$、$B \mapsto B$、$C \mapsto D$。它把$D$映到点$D'$，且$(A, B; D, D') = (A, B; C, D) = -1$。又因为$(A, B; D, C) = 1/(-1) = -1$，所以$D' = C$。
:::

::: answer chk:pmap-conics
1. $xz - y^2$的矩阵有行$(0, 0, \tfrac12)$、$(0, -1, 0)$、$(\tfrac12, 0, 0)$，其行列式为$\tfrac14$。
2. 不对。矩阵$I$可逆，但$x^2 + y^2 + z^2 > 0$对于$(x, y, z) \ne 0$，因此集合为空。
3. 六个点：$[0 : 1 : 1]$、$[0 : 4 : 1]$、$[1 : 0 : 1]$、$[4 : 0 : 1]$、$[1 : 2 : 0]$和$[1 : 3 : 0]$。
:::

::: answer chk:pmap-pascal
1. 这条直线是$3y = 1$，也就是$y = 1/3$。
2. 对于$xz - y^2$，有$Sp = (p_3/2, -p_2, p_1/2)$。它是$(0, 0, 1)$的倍数，仅当$P = [1 : 0 : 0]$，即$x = y^2$的无穷远点时。
3. 这条圆锥曲线有$6$个点，所以有$6! = 720$个有序六边形。
:::

::: answer chk:pmap-compute
1. 这里$d = 2$且$a = b = c = 1$，所以矩阵的列是$(1, 1, 0)$、$(0, 1, 1)$、$(1, 0, 1)$。它把$(1, 1, 1)$映到$(2, 2, 2)$，也就是点$[1 : 1 : 1]$。
2. 这些点是$0$、$\infty$、$1$、$3$，所以交比是$(1 - 0)/(3 - 0) = 1/3$，在$\mathbb{F}_7$中等于$5$。
3. 在$\mathbb{F}_3$上，这条圆锥曲线只有$4$个点。在$\mathbb{F}_5$上有$6$个点，检验将检查$720$个六边形。
:::

## 习题

::: solution exr:pmap-cross-ratio-example
取$C = \infty$，去掉含$c$的因子：$(0, 1; \infty, 2) = (2 - 1)/(2 - 0) = 1/2$。方程$(D - 1)/D = -1$给出$D = 1/2$，即$0$与$1$的中点。
:::

::: solution exr:pmap-diagonal
不动点是特征向量的类。特征值$1$、$2$、$3$互不相同，所以不动点是$[1 : 0 : 0]$、$[0 : 1 : 0]$和$[0 : 0 : 1]$。映射$[A]$把直线$[l]$映成$[A^{-\mathsf T} l]$，且$A^{-\mathsf T} = \operatorname{diag}(1, \tfrac12, \tfrac13)$。因此不动直线是$x = 0$、$y = 0$和$z = 0$，即不动点所成三角形的三条边。
:::

::: solution exr:pmap-polar-example
由$S = \operatorname{diag}(1, 1, -1)$和$p = (2, 0, 1)$，极线是$2x - 1 = 0$，即直线$x = 1/2$。它与圆交于$T_{\pm} = (1/2, \pm\sqrt3/2)$。在$T_+$处的切线是$T_+$的极线，即$x/2 + (\sqrt3/2)y = 1$。点$(2, 0)$满足它，且$T_-$是同一个点。
:::

::: solution exr:pmap-six-values-example
如果六个值中有两个相等，那么用六个映射之一就可得$\lambda$等于其余五个之一。这些方程是$\lambda = 1/\lambda$、$\lambda = 1 - \lambda$、$\lambda = \lambda/(\lambda - 1)$、$\lambda = 1/(1 - \lambda)$和$\lambda = (\lambda - 1)/\lambda$。结合$\lambda \ne 0, 1$，得到$\lambda = -1$、$\tfrac12$、$2$以及$\lambda^2 - \lambda + 1 = 0$的根$(1 \pm i\sqrt3)/2$。前三个是调和值，每个值给出三个值$-1$、$\tfrac12$、$2$。两个复根只给出两个值$\lambda$和$\bar\lambda$。实数值是$-1$、$\tfrac12$和$2$。
:::

::: solution exr:pmap-fourth-harmonic
点$P$和$R$不在$\ell$上，点$Q$和$S$也不在$\ell$上，因为$PA$和$RB$与$\ell$交于不同的点。$P$、$Q$、$R$、$S$中任三点都不共线：例如，若$P$、$Q$、$R$共线，则$R$既在$PQ = PA$上又在$PC$上，所以$R = P$。其余情形相同。现在$PQ \cap RS = PA \cap RA = A$、$PS \cap QR = PB \cap RB = B$、$PR \cap \ell = C$和$QS \cap \ell = D$。于是由@prop:pmap-complete-quadrilateral得$(A, B; C, D) = -1$。$\ell$上的交比是一个坐标，所以$D$对所有选择都相同。
:::

::: solution exr:pmap-three-fixed
这三个点是特征向量$u$、$v$、$w$的类，而$u$、$v$线性无关，对应特征值$\lambda$、$\mu$。用$\alpha, \beta \ne 0$写出$w = \alpha u + \beta v$。于是$Aw = \alpha\lambda u + \beta\mu v = \nu w$给出$\lambda = \nu = \mu$，所以$A = \lambda I$。取$t = [t : 1]$和$\infty = [1 : 0]$，固定$\infty$的映射对应的矩阵左下角元素为$0$，所以它是$x \mapsto ax + b$型的映射，且$a \ne 0$。当$b = 0$时，它固定$0$：这些映射是$x \mapsto ax$。当$ax + b = x$无解时，它不固定任何有限点，即$a = 1$且$b \ne 0$：这些是平移。
:::

::: solution exr:pmap-affine-types
映射$[x : y : z] \mapsto [z : y : x]$把圆映成$z^2 + y^2 = x^2$，即$x^2 - y^2 = z^2$。它把直线$x = 0$映成无穷远直线，而$x = 0$与圆交于$2$个点$(0, \pm 1)$。映射$[x : y : z] \mapsto [z - x : y : z + x]$把圆映成$xz = y^2$，因为$(z - x)(z + x) = y^2$。它把直线$x + z = 0$映成无穷远直线。在图上，这条直线是$x = -1$，即在$(-1, 0)$处的切线，它与圆交于$1$个点。
:::

::: solution exr:pmap-pappus
对于$A = [0 : a_2 : a_3]$且$a_3 \ne 0$，取$A_\varepsilon = [\varepsilon a_2^2/a_3 : a_2 : a_3]$；对于$B = [b_1 : b_2 : 0]$且$b_1 \ne 0$，取$B_\varepsilon = [b_1 : b_2 : \varepsilon b_2^2/b_1]$。其余情况相同。它们都在$xz = \varepsilon y^2$上，其矩阵的行列式为$\varepsilon/4 \ne 0$，且当$\varepsilon$很小时它们互不相同。由@thm:pmap-pascal，$\det(X_\varepsilon, Y_\varepsilon, Z_\varepsilon) = 0$，其中$X_\varepsilon = (A_\varepsilon \times B_\varepsilon) \times (D_\varepsilon \times E_\varepsilon)$，依此类推。这些向量是$\varepsilon$的多项式。在$\varepsilon = 0$处，它们是$X = AB \cap DE$、$Y$、$Z$的向量；由于对边是不同的直线，这些向量非零。所以$\det(X, Y, Z) = 0$。这就是@thm:rpp-pappus在$A_1, A_2, A_3 = A, C, E$和$B_1, B_2, B_3 = D, F, B$时的情形，因为此时$X = C_{13}$、$Y = C_{23}$和$Z = C_{12}$。
:::

::: solution exr:pmap-conjugation
映射$\sigma$固定标准标架的四个点，因为它们的坐标都是实数。如果$\sigma$是射影的，那么@thm:pmap-frame就会使它成为恒等映射。但$\sigma([i : 0 : 1]) = [-i : 0 : 1]$，这是一个不同的点。
:::

::: solution exr:pmap-pgl-count
平面有$q^2 + q + 1$个点。第一个点是其中任意一个，第二个点是另一个点，第三个点必须不在前两个点所确定的直线上，这样剩下$q^2$种选择。第四个点必须避开由前三个点中每两个点所确定的三条直线。这些直线覆盖了$3(q + 1) - 3 = 3q$个点，因此剩下$(q - 1)^2$个点。乘积为$(q^2 + q + 1)(q^2 + q)\,q^2 (q - 1)^2 = q^3(q^3 - 1)(q^2 - 1)$。对于$\mathrm{GL}_3(\mathbb{F}_q)$，列向量可以是任一非零向量，然后是不在其张成空间中的任一向量，再是不在前两个向量所确定的平面中的任一向量：$(q^3 - 1)(q^3 - q)(q^3 - q^2)$。@prop:pmap-pgl-kernel的核是$q - 1$数量矩阵，商群为$q^3(q^3 - 1)(q^2 - 1)$。
:::

::: solution exr:pmap-perspectivity-fixed
在$\ell$上另取不同于$X_0$的两个点$A$、$B$，并令$A' = \varphi(A)$、$B' = \varphi(B)$。它们不是$X_0$，所以不在$\ell$上。直线$AA'$和$BB'$不同，因为经过$A$和$B$的直线就是$\ell$。令$O = AA' \cap BB'$。那么$O$不在$\ell$上：否则$O = A$，且$O = B$。同样，$O$不在$m$上。以$O$为中心、从$\ell$到$m$的透视$\pi$把$A \mapsto A'$、$B \mapsto B'$和$X_0 \mapsto X_0$映到相应的点，$\varphi$也这样做。由@thm:pmap-three-points，$\varphi = \pi$。
:::

::: solution exr:pmap-five-points
称这些点为$P$、$Q$、$A$、$B$、$C$。直线$PA$、$PB$、$PC$互不相同，且不同于$PQ$，同样的情况也适用于$Q$。一条线束是对偶平面中的一条直线，因此由@thm:pmap-three-points可知，存在一个射影映射$\varphi$，将线束$PA \mapsto QA$、$PB \mapsto QB$与$PC \mapsto QC$对应起来。若$\varphi(PQ) = PQ$成立，则@exr:pmap-perspectivity-fixed的对偶说明点$\ell \cap \varphi(\ell)$共线。于是$A$、$B$、$C$共线，这与事实不符。因此@thm:pmap-steiner给出了一条经过这五个点的圆锥曲线。设$C'$为任意经过这五个点的圆锥曲线。由@thm:pmap-steiner的逆定理可知，$C'$来源于一个映射$\varphi'$。对于$X = A$，直线$\varphi'(PA)$经过$A$和$Q$，因此它是$QA$。同样的结论也适用于$B$和$C$。所以$\varphi' = \varphi$，且$C' = C$。
:::

::: solution exr:pmap-polar-ruler
写出$A = [a]$、$B = [b]$和$P = [a + tb]$，并写出$t \ne 0$。然后写出$a^{\mathsf T} S b \ne 0$，否则$A$位于$B$处的切线之上。当点$[a + sb]$在$P$的极线上时，满足$(a + tb)^{\mathsf T} S (a + sb) = (s + t)\, a^{\mathsf T} S b = 0$，即$s = -t$。在基$a$下，点$b$的坐标为$(1, 0)$、$(0, 1)$、$(1, t)$、$(1, -t)$，其交叉比为$(-t \cdot 1)/(1 \cdot t) = -1$。因此，极线与$AB$相交于$H$，它是$P$的调和共轭点，且与$C'D'$相交于$K$，它是$P$的调和共轭点。

设$E = AC' \cap BD'$和$F = AD' \cap BC'$，设$H' = EF \cap AB$和$K' = EF \cap C'D'$。从$E$出发的透视射影将$A, B, P, H'$上的$AB$映射到$C', D', P, K'$。从$F$出发的透视射影将$C', D', P, K'$映射到$B, A, P, H'$。因此$x = (A, B; P, H')$满足$x = (B, A; P, H') = 1/x$。点$P$不在$EF$上，因为当$1 + 1 \ne 0$时，四边形$AC'BD'$的三个对角点不共线，正如@prop:pmap-complete-quadrilateral的证明所示。所以$x \ne 1$，且$x = -1$。因此$H' = H$，同样地$K' = K$。直线$EF$是$HK$，即点$P$的极线。
:::

::: solution exr:pmap-rectify
对于这张纸，第1步得到$(a, b, c, d) = (2, -2, 2, 2)$，对于这张照片得到$(4, -4, 8, 8)$。第4步得到一个倍数。
$$H = \begin{pmatrix} 2 & 2 & 0 \\ 0 & 4 & 0 \\ 0 & 1 & 1 \end{pmatrix}, \qquad (x, y) \mapsto \Big(\frac{2x + 2y}{y + 1}, \frac{4y}{y + 1}\Big).$$
逆矩阵是伴随矩阵的倍数，$(u, v) \mapsto \big((2u - v)/(4 - v), v/(4 - v)\big)$。中心$(1, \tfrac12)$映射到$(2, \tfrac43)$。从$(0, 0)$到$(3, 2)$的对角线和从$(4, 0)$到$(1, 2)$的对角线均经过$(2, \tfrac43)$，且在各自长度的$\tfrac23$处相交。点$[x : y : 0]$映射到$[2x + 2y : 4y : y]$，因此地平线是直线$v = 4$。它经过$(2, 4)$，即边$x = 0$和$x = 2$的像的交点。
:::

::: solution exr:pmap-pascal-hexagram
$720$ 个排列分成 $12$ 类，每类由 $6$ 个旋转及它们的反转构成，所以共有 $60$ 个六边形。我们的程序在六个点处于一般位置时，发现有 $45$ 个点落在四条直线上，另有 $80$ 个点恰好落在三条直线上。那 $45$ 个点是两条没有公共端点的弦的交点 $AB \cap DE$：每个这样的点都是四个六边形中相对边的交点。这 $80$ 个点分成两族，一族有 $20$ 个点，另一族有 $60$ 个点，它们在十九世纪被发现。两条帕斯卡线的所有其他交点只落在两条直线上。
:::

::: solution exr:pmap-von-staudt
由于$f(\infty) = \infty$和$(x, y; m, \infty) = -1$对中点$m$成立，点$f(m)$是$f(x)$和$f(y)$的中点。由$y = 0$可知得$f(x/2) = f(x)/2$，进而得到$f(x + y) = 2f((x + y)/2) = f(x) + f(y)$。因此$f(-x) = -f(x)$成立。对于$x > 0$、$x \ne 1$，四元组$(x, -x; 1, x^2)$是调和的，$(f(x), -f(x); 1, f(x^2))$也是调和的。由于$(f(x), -f(x); 1, f(x)^2) = -1$同样成立，故$f(x^2) = f(x)^2$成立。所以$f$将正方形映射为正方形，且对$y > x$有$f(y) - f(x) = f(y - x) \ge 0$。保持顺序且固定$1$的加法映射会固定每一个有理数，因而也固定每一个实数。
:::

::: solution exr:pmap-poncelet-reciprocal
设$S = \operatorname{diag}(1, 1, -1)$，设$T$为$K$的矩阵，其行向量为$(1, 0, -c)$、$(0, 1, 0)$、$(-c, 0, c^2 - r^2)$。$[p]$的极线是$[l]$，其行向量为$l = Sp$，因此$p = Sl$，且$[p] \in K$表示$l^{\mathsf T} STS\, l = 0$。所以极线构成对偶平面中的二次曲线$C_M$，其具有$M = STS$。其行向量为$(1, 0, c)$、$(0, 1, 0)$、$(c, 0, c^2 - r^2)$和$\det M = -r^2$。根据@thm:pmap-brianchon前文所述，这些直线是二次曲线$C_N$的切线，其具有$N = M^{-1} = \operatorname{adj}(M)/\det M$。矩阵$\operatorname{adj}(M)$的左上角块是$\operatorname{diag}(c^2 - r^2, -r^2)$。因此$C_N$与$z = 0$相交于$(r^2 - c^2)x^2 + r^2 y^2 = 0$。该交点有$0$、$1$或$2$个解$[x : y]$，当$|c| < r$、$|c| = r$或$|c| > r$时成立。所以$C_N$是椭圆、抛物线或双曲线。
:::
