---
title: 答案与解法
---

## 自我检测

::: answer chk:erl-program
1. 否：相似变换$u \mapsto 2u$会将每条长度加倍。是：仿射映射保持直线上的比值（@prop:afg-ratio-kept），因此它将$AB$的中点映射到像的中点。
2. 在仿射几何中是的：映射$(x, y) \mapsto (a x, b y)$将单位圆映射为一个半轴分别为$a$和$b$的椭圆，并通过平移和旋转可将其置于合适位置。在欧几里得几何中则不然，除非该椭圆是半径相同的圆，因为等距变换会将圆映射为半径相同的圆。
3. 内角和在这里是$3\pi/2$。$S^2$的等距变换保持角度（@thm:sph-isometries），因此也保持内角和。
:::

::: answer chk:erl-hierarchy
1. 不对。映射$[x : y : z] \mapsto [x : y : x + z]$在$0$附近的坐标卡上是$(u, v) \mapsto (u, v) / (u + 1)$。它把$0$、$(1, 0)$和$(2, 0)$分别映射到$0$、$(\tfrac12, 0)$和$(\tfrac23, 0)$。点$(1, 0)$是前两点的中点，但$(\tfrac12, 0)$不是像的中点。
2. $\mathrm{AGL}_2(\mathbb{R})$。仿射映射保持平行线，但射影映射可能移动直线$z = 0$，于是两条平行线会变成在坐标卡内相交的两条直线。
3. 仿射映射不保持角平分线，所以这一性质不是仿射性质。相似变换保持它，但三角形在相似变换下的轨道是给定角度的三角形类，而等边三角形只占其中一个轨道。
:::

::: answer chk:erl-homogeneous
1. 映射$u \mapsto Q(u - p) + p$，其中$Q$属于$\mathrm{O}(2)$，且$p = (1, 2)$。加上平移$g(u) = u + p$，这就是$g\,\mathrm{O}(2)\,g^{-1}$。
2. 是，由@cor:ipl-triangles。否，因为等距变换保持距离。
3. 证明将$C = [a + b]$用$A$和$B$中的向量$a$和$b$表示。点$[\lambda a + \mu b]$等于$A$当且仅当$\mu = 0$，等于$B$当且仅当$\lambda = 0$，因此只有当$C$不同于$A$且不同于$B$时，两个系数才能都为$1$。
:::

::: answer chk:erl-cayley-klein
1. 弦是第一条轴，端点为$a = -1$和$b = 1$。交比为$(1)(0.4) / ((1)(1.6)) = \tfrac14$，所以$d_K = \tfrac12 \log 4 = \log 2 \approx 0.693$，即$\operatorname{artanh} 0.6$。
2. 是。它来自$\operatorname{diag}(-1, -1, 1) = R_\pi$，因为$[-x_1 : -x_2 : x_3]$在坐标卡中的点是$-u$。
3. 单位向量$(1, 0, 0)$和$(1, 1, 0) / \sqrt{2}$的点积为$1/\sqrt{2}$，所以$\theta = \pi/4$。交比为$e^{\mp i\pi/2} = \mp i$。
:::

::: answer chk:erl-three-reflections
1. $|v|^2 = 2$，所以$r_v = I - v v^{\mathsf T}$，其行向量为$(0, -1, 0)$、$(-1, 0, 0)$和$(0, 0, 1)$。它交换前两个坐标。
2. 不行。$\langle v, v \rangle = 1 - 1 = 0$，所以$v$是各向同性的，公式中要除以$0$。
3. 在$\mathrm{E}^2$中，直线是$u_1 - \tfrac12 = 0$。在$\mathbf{H}^2$中，平面$m_1 \cdot x = 0$是$\sinh 1 \, x_1 = (\cosh 1 - 1) x_3$，它与坐标卡相交于$u_1 = (\cosh 1 - 1) / \sinh 1 = \tanh \tfrac12$。
:::

::: answer chk:erl-beyond
1. 五个，由紧致性论证。恒等变换不需要反射：它是空乘积。
2. $B(v, v) = 1$，所以 $r_v(x) = x - 2 x_1 (1, 0) = (-x_1, x_2)$。然后 $B(r_v x, r_v y) = (-x_1)(-y_1) - x_2 y_2 = B(x, y)$。
3. $S^3$，$\mathrm{E}^3$和$\mathbf{H}^3$。
:::

::: answer chk:erl-compute
1. 矩阵的行是$(1, 0, 0)$、$(0, 1, 2)$和$(0, 0, 1)$，于是$w = (0, 2, 1)$和$m_1 = (0, 2, -2)$，即直线$u_2 = 1$。接着$r_{m_1} A$是反射$u \mapsto (u_1, -u_2)$，第4步加上$(0, 1, 0)$，即直线$u_2 = 0$。这是关于两条平行直线的两次反射，两直线相距$1$。
2. 第一步把$f(e_n)$移回$e_n$。如果$e_n$是类时的，那么@thm:hyb-reverse-cauchy-schwarz使$f(e_n) - e_n$成为非各向同性，此后$e_n^{\perp}$上的形式是定号的。如果不定空间中先出现一个类空的$e_n$，那么$f(e_n) - e_n$可能是非零的各向同性向量，它没有反射。
3. 这里$d = (\tfrac12, 0)$，所以$\tfrac14 s^2 - 1 = 0$，且$a = -2$、$b = 2$。交比为$(0 + 2)(1 - 2) / ((0 - 2)(1 + 2)) = \tfrac13$，距离为$\tfrac12 \log 3$。
:::

## 练习题

::: solution exr:erl-stabilizer-euclidean
兰兰把$u \mapsto Q u + t$在$p$附近写成$t = p - Q p$，于是稳定子是所有满足$Q$属于$\mathrm{O}(2)$的映射$u \mapsto Q(u - p) + p$的集合。把集合$\{(1, 0), (-1, 0)\}$映到自身的等距变换，会把这两点的中点$0$映成像的中点，仍是$0$。所以$t = 0$，并且$Q e_1 = \pm e_1$。于是$Q e_2 = \pm e_2$，共有四个映射：$I$、$-I$、$\operatorname{diag}(1, -1)$和$\operatorname{diag}(-1, 1)$。
:::

::: solution exr:erl-affine-triangles
映射是$u \mapsto M u + t$，其中$t = (1, 1)$，列向量为$(2, 1)$和$(1, 3)$属于$M$。$(0, 0)$处$(1, 0)$与$(0, 1)$的直角，映到$(1, 1)$处$(2, 1)$与$(1, 3)$的夹角。它们的点积是$5$，所以余弦为$5 / (\sqrt 5 \sqrt{10}) = 1/\sqrt 2$，夹角为$\pi/4$。
:::

::: solution exr:erl-klein-half
对$P = 0$和$Q = (\tfrac12, 0)$，交比为$(1)(\tfrac12) / ((1)(\tfrac32)) = \tfrac13$，$d_K = \tfrac12 \log 3 \approx 0.549$。对$(-\tfrac12, 0)$和$(\tfrac12, 0)$，交比为$(\tfrac12)(\tfrac12) / ((\tfrac32)(\tfrac32)) = \tfrac19$，$d_K = \log 3 \approx 1.099$。第二个值是第一个值的两倍：点$0$位于这两点之间，到每点的距离都是$\tfrac12 \log 3$，而沿直线的距离相加。
:::

::: solution exr:erl-klein-to-poincare
设 $s = \sqrt{1 - |u|^2}$。则 $\kappa^{-1}(u) = (u_1, u_2, 1) / s$，且
$$\sigma(\kappa^{-1}(u)) = \frac{u / s}{1 + 1/s} = \frac{u}{s + 1}.$$
对$u = (\tfrac12, 0)$，$s = \sqrt{3}/2$，像为$(1 / (2 + \sqrt 3), 0) = (2 - \sqrt 3, 0) \approx (0.268, 0)$。因为$s + 1 > 1$对$|u| < 1$，$u \ne 0$的像在同一条射线上，更靠近$0$，而且$0$映到$0$。当$|u| \to 1$时，$s \to 0$，像趋于$u$，所以两个圆盘有相同的端点。
:::

::: solution exr:erl-elliptic-distance
单位向量$(1, 0, 1) / \sqrt 2$和$(0, 1, 1) / \sqrt 2$的点积为$\tfrac12$，所以$\theta = \pi/3$。直线上的点是$[x + \mu y] = [1 : \mu : 1 + \mu]$，其中$x = (1, 0, 1)$和$y = (0, 1, 1)$取$[y]$，即$\mu = \infty$。这样的点在二次曲线上时，$1 + \mu^2 + (1 + \mu)^2 = 2(\mu^2 + \mu + 1) = 0$，即$\mu = \omega = e^{2\pi i/3}$或$\mu = \bar\omega$。所以$A = [1 : \omega : 1 + \omega]$和$B = [1 : \bar\omega : 1 + \bar\omega]$。取$p = 0$和$q = \infty$时，含$q$的因子消去，得到$(A, B; P, Q) = (0 - \omega) / (0 - \bar\omega) = \omega^2 = e^{-2\pi i/3}$。其辐角的一半是$\pi/3 = \theta$。
:::

::: solution exr:erl-affine-from-euclidean
仿射映射保持直线、平行关系和中点，并把所有面积乘以同一因子$|\det M|$，所以面积之比是仿射不变量。平行四边形$ABCD$满足$C = B + D - A$，仿射映射保持这一关系。由@thm:afg-maps-basis，仿射映射把$A$、$B$、$D$分别映到$(0, 0)$、$(1, 0)$、$(0, 1)$，从而把该平行四边形映成单位正方形。它的对角线交于$(\tfrac12, \tfrac12)$，即两条对角线的中点，所以由@prop:erl-transfer，这对所有平行四边形成立。第二个结论：取面积为$\tfrac12$的三角形$(0, 0)$、$(1, 0)$、$(0, 1)$。三个中点$(\tfrac12, 0)$、$(\tfrac12, \tfrac12)$、$(0, \tfrac12)$构成的三角形面积为$\tfrac18$，两者之比为$\tfrac14$。
:::

::: solution exr:erl-sphere-quotient
设$w$位于$S^2$中。选取一个与$w$正交的单位向量$u$，并令$v = w \times u$。以$u$、$v$、$w$为列的矩阵是正交矩阵，行列式为$1$，它把$e_3$映到$w$。$\mathrm{SO}(3)$中保持$e_3$不变的矩阵是$\operatorname{diag}(Q, 1)$，如@ex:erl-three-quotients所示，且$\det Q = 1$，因此$Q = R_\theta$。由@thm:erl-homogeneous可得$S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$。绕$e_2$旋转角度$\pi/2$的旋转$g$，其行向量为$(0, 0, 1)$、$(0, 1, 0)$、$(-1, 0, 0)$，把$e_3$映到$e_1$。于是$g \operatorname{diag}(R_\theta, 1) g^{-1}$保持$e_1$不变，其行向量为$(1, 0, 0)$、$(0, \cos \theta, -\sin \theta)$、$(0, \sin \theta, \cos \theta)$：即关于第一轴的旋转。
:::

::: solution exr:erl-form-reflection-example
这个形式具有 $G = \operatorname{diag}(1, -1)$，所以 $w = G v = (2, -1)$ 和 $q = 3$。然后 $r_v = I - \tfrac23 v w^{\mathsf T}$ 的行是 $(-\tfrac53, \tfrac43)$ 和 $(-\tfrac43, \tfrac53)$。它将 $(1, 2)$ 映射到 $(-\tfrac53 + \tfrac83, -\tfrac43 + \tfrac{10}{3}) = (1, 2)$，并将 $v$ 映射到 $(-2, -1)$。它保持了双曲线，因为它保持了 $B$，但将 $(1, 0)$ 映射到 $(-\tfrac53, -\tfrac43)$，这是一个另一支上的点。因此 $r_v$ 交换了两支。
:::

::: solution exr:erl-compute-decompose
这个滑移变换的矩阵的行向量为$(1, 0, 2)$、$(0, -1, 0)$、$(0, 0, 1)$。分解得到$m_1 = (2, 0, -2)$，即直线$u_1 = 1$，它平分$0$和$(2, 0)$。然后$r_{m_1} A$是$u \mapsto -u$，即旋转角度$\pi$。第5步加入$(-1, 0, 0)$和$(0, 1, 0)$，即直线$u_1 = 0$和$u_2 = 0$。滑移变换不固定任何点，且改变定向，所以需要三个反射。对于$B_1 R_{\pi/2}$、$w = (\sinh 1, 0, \cosh 1)$和$m_1 = (1.1752, 0, -0.5431)$，弦为$u_1 = \tanh \tfrac12$。然后$r_{m_1} B_1$是直线$x_1 = 0$的反射，所以$r_{m_1} A$的块的行向量为$(0, 1)$和$(1, 0)$，即关于与角度$\pi/4$的直线的反射。第4步加入$(-0.7071, 0.7071, 0)$。两个反射：$A$是绕一点的旋转，迹为$\cosh 1 < 3$。两种情况下，反射的乘积与$A$的误差都在$10^{-15}$以内。
:::

::: solution exr:erl-three-reflections-axis
设 $\delta = \det A = \pm 1$。由于 $A A^{\mathsf T} = I$ 和 $\delta^2 = 1$，
$$A - \delta I = A (I - \delta A^{\mathsf T}) = -\delta A (A^{\mathsf T} - \delta I).$$
取行列式：$\det(A - \delta I) = (-\delta)^3 \delta \det(A - \delta I) = -\det(A - \delta I)$，所以它是$0$。设$u$是单位向量，满足$A u = \delta u$。若$\delta = 1$，则$A$固定$u$，并保持平面$u^{\perp}$不变，在其上它是旋转。平面上的旋转是平面内两条直线反射的乘积；而$r_x$与$x$关于$u^{\perp}$的反射固定$u$，所以$A$是两个反射的乘积。若$\delta = -1$，则$r_u A$固定$u$，行列式为$1$，因此它是两个反射的乘积，且$A$是三个反射的乘积。
:::

::: solution exr:erl-cd-sharp
当$\theta$不是$2\pi$的倍数时，旋转$R_\theta$（作用在$\mathbb{R}^2$上）只固定$0$，所以$\operatorname{diag}(R_\theta, R_\varphi)$只固定$0$。$k$个反射的乘积固定$k$个超平面的交，其维数至少为$4 - k$。所以$k \ge 4$。反过来，取第一个平面中的$R_\theta = S_{\theta/2} S_0$和第二个平面中的$R_\varphi = S_{\varphi/2} S_0$，$\mathbb{R}^4$中关于向量$(-\sin \tfrac{\theta}{2}, \cos \tfrac{\theta}{2}, 0, 0)$、$(0, 1, 0, 0)$、$(0, 0, -\sin \tfrac{\varphi}{2}, \cos \tfrac{\varphi}{2})$和$(0, 0, 0, 1)$的四个反射给出该旋转。
:::

::: solution exr:erl-klein-perpendicular
取单位法向量$m$和$n$。由于两直线相交，$|\langle m, n \rangle| < 1$，由@prop:hyb-two-reflections得角度$\theta$满足$\cos \theta = |\langle m, n \rangle|$。所以该角为直角的充要条件是$\langle m, n \rangle = 0$。在$\mathbb{RP}^2$中，由$\kappa(L_n)$给出的直线是所有满足$\langle x, n \rangle = 0$的$[x]$构成的集合（@thm:erl-klein-isometric的证明），因此它经过$[m]$当且仅当$\langle m, n \rangle = 0$。二次曲线$C$的矩阵为$J$，点$[m]$的极线是所有满足$m^{\mathsf T} J x = \langle x, m \rangle = 0$的$[x]$构成的集合，即直线$\kappa(L_m)$。所以$[m]$是它的极点。弦$u_1 = \tfrac12$是直线$x_1 - \tfrac12 x_3 = 0$，所以$m = (1, 0, \tfrac12)$，其极点是图表点$(2, 0)$。端点$(\tfrac12, \tfrac{\sqrt 3}{2})$处的切线$\tfrac12 u_1 + \tfrac{\sqrt 3}{2} u_2 = 1$经过$(2, 0)$，由对称性，另一条切线也如此。
:::

::: solution exr:erl-degenerate
一个向量$v$在$v' = (v_1, v_2) \ne 0$时是各向异性的。由于$B(e_3, v) = 0$，$r_v(e_3) = e_3$成立。对于$x = (x', x_3)$，
$$r_v(x) = x - \frac{2\, x' \cdot v'}{|v'|^2} v,$$
其前两个坐标是$H x'$，其中$H$是$\mathbb{R}^2$关于$v'$的反射；最后一个坐标是$x_3 + c \cdot x'$，其中$c = -2 v_3 v' / |v'|^2$。所以每个反射的乘积都固定$e_3$。映射$(x', x_3) \mapsto (x', 2 x_3)$保持$B$不变，把$e_3$映到$2 e_3$，所以它不是反射的乘积。
:::

::: solution exr:erl-principal-group
一个运动后接一个伸缩$u \mapsto k u$是相似变换，每个相似变换都具有这种形式（@prop:ipl-similarity-form）。反射属于$\mathrm{E}(2)$，所以这三种映射生成的群是$\mathrm{Sim}(2)$。相似变换$u \mapsto k Q u + b$固定$0$的充要条件是$b = 0$。相似变换保持角度，所以“三角形有直角”是几何性质。映射$u \mapsto 2u$把$AB$的长度加倍，所以“长度为$1$”不是几何性质。
:::

::: solution exr:erl-laguerre
在直线$z = 0$上取点$[1 : t : 0]$的坐标$t$。则$I$、$\bar I$、$L_\alpha$、$L_\beta$的坐标分别为$t = i$、$-i$、$\tan \alpha$、$\tan \beta$（若$\cos \alpha = 0$，先旋转两条直线，这不改变任何结果）。由于$\tan \alpha - i = -i e^{i\alpha} / \cos \alpha$和$\tan \alpha + i = i e^{-i\alpha} / \cos \alpha$，由@lem:pmap-cross-ratio-coordinates得
$$(I, \bar I; L_\alpha, L_\beta) = \frac{(\tan \alpha - i)(\tan \beta + i)}{(\tan \alpha + i)(\tan \beta - i)} = \frac{(-i e^{i\alpha})(i e^{-i\beta})}{(i e^{-i\alpha})(-i e^{i\beta})} = e^{2i(\alpha - \beta)}.$$
所以$\beta - \alpha = \pm \tfrac{1}{2i} \log (I, \bar I; L_\alpha, L_\beta)$，相差$\pi$的倍数。相似变换把$\{I, \bar I\}$这个集合映到自身，这就是它们保持角度的原因。
:::

::: solution exr:erl-transfer-conic
设二次曲线上的点$[x : y : z]$满足$x \ne 0$，则它为$[1 : t : t^2]$，其中$t = y / x$。若$x = 0$，则$y = 0$，该点为$[0 : 0 : 1]$。所以$\nu$是满射；它也是单射，因为$t$可由该点读出。对于$t \ne -d/c$，
$$\nu(g(t)) = [(c t + d)^2 : (a t + b)(c t + d) : (a t + b)^2].$$
展开：$M$的行向量为$(d^2, 2cd, c^2)$、$(bd, ad + bc, ac)$和$(b^2, 2ab, a^2)$，相乘得$\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$，该公式在$t = -d/c$和$t = \infty$处也成立。其行列式为$(ad - bc)^3 \ne 0$。所以$f_M$把二次曲线映到自身，它在二次曲线上的作用与$g$在$\mathbb{RP}^1$上的作用相同；而$\nu$把$\mathbb{RP}^1$上的交比变为二次曲线上四点的交比不变量。
:::

::: solution exr:erl-product-geometry
$\mathrm{O}(3)$在$S^2$上传递作用，平移在$\mathbb{R}$上传递作用，所以$G$在$X$上传递作用。对$(A, h)$固定的$(e_3, 0)$，$A e_3 = e_3$且$h(0) = 0$是其充要条件。所以$H = \mathrm{O}(2) \times \{s \mapsto \pm s\}$，由@thm:erl-homogeneous得$X = G / H$。在$(e_3, 0)$处，$H$中的元素$(\operatorname{diag}(Q, 1), \pm 1)$作用于方向$(\xi, \tau)$，其中$\xi$切于$S^2$，$\tau$沿$\mathbb{R}$，作用为$(Q \xi, \pm \tau)$。所以$(0, \tau)$变为$(0, \pm \tau)$，它仍沿$\mathbb{R}$。在$S^3$、以及$\mathrm{E}^3$和$\mathbf{H}^3$中，稳定子在一点处对方向传递作用；在$S^2 \times \mathbb{R}$中则不然。
:::
