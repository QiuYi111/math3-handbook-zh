---
title: 答案与解法
---

## 自我检测

::: answer chk:hyb-lorentz
1. $(1, 1, 2)$的值为$-2$，是类时的；$(3, 4, 5)$的值为$0$，是类光的；$(2, 0, 1)$的值为$3$，是类空的。
2. $\langle x, y \rangle = -2$、$\langle x, x \rangle = -1$和$\langle y, y \rangle = -2$，以及$4 \ge 2$。
3. 例如 $(1, 0, 0)$。它是类空的，因为 $e_3$是类时的，且该形式在 $e_3^{\perp}$上为正。
:::

::: answer chk:hyb-model
1. $(0, 1, \sqrt{2})$，在距离$\operatorname{arcosh} \sqrt{2} \approx 0.881$处。
2. $\pm (0, 1, 0)$，它与两个点均正交，并具有$\langle n, n \rangle = 1$。
3. 不，$(0, 0, 1)$是类时的。是的，$(1, 1, 1)$具有$\langle n, n \rangle = 1$。
:::

::: answer chk:hyb-lorentz-group
1. $J^{\mathsf{T}} J J = J$，所以$J$在$\mathrm{O}(2,1)$中。其元素$a_{33} = -1$为负数，因此它不在$\mathrm{O}^+(2,1)$中。
2. $\operatorname{diag}(1, -1, 1)$，而其积为$\operatorname{diag}(-1, -1, 1) = R_\pi$。
3. 向量$(\sinh 2, 0, \cosh 2 - 1) = 2 \sinh 1 \, (\cosh 1, 0, \sinh 1)$给出$n = (\cosh 1, 0, \sinh 1)$，仅符号可能不同。
:::

::: answer chk:hyb-classification
1. $\cosh(\ln 2) = 5/4$，所以迹是$3.5 > 3$。它是一个平移。
2. $\operatorname{diag}(-1, -1, 1) = R_\pi$，其迹为$-1$。它是椭圆的，并固定$e_3$。
3. 迹是 $3$，$P_1$固定了 $(-1, 0, 1)$。
:::

::: answer chk:hyb-trigonometry
1. $\cosh c = \cosh^2 1 \approx 2.381$，所以 $c \approx 1.513$。欧几里得值是 $\sqrt{2} \approx 1.414$。
2. 不对，角度和应为$\pi$，与@thm:hyb-angle-sum相矛盾。
3. 每个角都趋近于$0$，所以缺陷趋近于$\pi$。
:::

::: answer chk:hyb-parallels
1. $\cosh 1 \approx 1.543 > 1$。这两条直线是超平行的，距离为$1$。
2. $\langle e_3, n \rangle = -\sinh 2$，所以距离为$2$。
3. $\sin \Pi = 1 / \cosh(\ln 3) = 0.6$，所以 $\Pi = 2 \arctan(1/3) \approx 0.644$。
:::

::: answer chk:hyb-compute
1. $n_1 = (\cosh 1, 0, \sinh 1)$，如@chk:hyb-lorentz-group所示。
2. 行列式为$1$，迹为$-1$，因此判定为椭圆型。
3. 对于相近的点，它会丢失一半的有效数字。
:::

## 练习题

::: solution exr:hyb-distance-example
提升是$(1, 0, \sqrt{2})$和$(0, 1, \sqrt{2})$，且$\langle x, y \rangle = -2$。所以$d = \operatorname{arcosh} 2 \approx 1.317$。
:::

::: solution exr:hyb-vector-type
$(1, 2, 2)$的值为$1$，是类空的。$(2, 1, 3)$的值为$-4$，是类时的，其点为$(1, 1/2, 3/2)$。$(0, 3, 3)$是类光的。
:::

::: solution exr:hyb-reflection-branch
$\langle p(t), n \rangle = \sinh(t - s)$。由$2 \sinh A \cosh B = \sinh(A + B) + \sinh(A - B)$，$r_n p(t)$的第一个坐标是$\sinh t - 2 \sinh(t - s) \cosh s = \sinh(2s - t)$。同样，最后一个坐标是$\cosh(2s - t)$。
:::

::: solution exr:hyb-lightlike-product
写出$\ell = (w, |w|)$和$\ell' = (w', |w'|)$，其中$w, w'$属于$\mathbb{R}^2$。于是$\langle \ell, \ell' \rangle = w \cdot w' - |w| \, |w'| \le 0$，等号成立当且仅当$w' = a w$且$a > 0$。
:::

::: solution exr:hyb-transitive
这里$\cosh r = \sqrt{3}$，$\sinh r = \sqrt{2}$，$\phi = \pi / 4$。所以$A = R_{\pi/4} B_r$的各行是$(\sqrt{6}/2, -\sqrt{2}/2, 1)$、$(\sqrt{6}/2, \sqrt{2}/2, 1)$和$(\sqrt{2}, 0, \sqrt{3})$。
:::

::: solution exr:hyb-translation-distance
$B_t x = (\sinh t \cosh y, \sinh y, \cosh t \cosh y)$，所以$-\langle x, B_t x \rangle = \cosh t \cosh^2 y - \sinh^2 y$，这正是要证的结论。轴上的点$y = 0$移动得最少，移动量为$t$。
:::

::: solution exr:hyb-pythagoras-compare
由@thm:hyb-pythagoras，$f(c^2) = f(a^2) + f(b^2)$。由于$f'(u) = \tanh(\sqrt{u}) / (2 \sqrt{u})$递减，所以$f$严格凹，且$f(0) = 0$。因此对$u, v > 0$，有$f(u + v) < f(u) + f(v)$。于是$f(a^2 + b^2) < f(c^2)$，且$f$递增。
:::

::: solution exr:hyb-equilateral
由@ex:hyb-equilateral，$\cosh s / (1 + \cosh s) = 1 / \sqrt{2}$，所以$\cosh s = 1 + \sqrt{2}$，且$s \approx 1.529$。缺陷为$\pi / 4$。
:::

::: solution exr:hyb-two-reflections-type
由@prop:hyb-two-reflections：$c = \cosh 1$给出平移$2$。$c = 0$给出绕$e_3$旋转$\pi$。$n = (1, 1, 1)$是单位法向量，且$c = 1$，所以乘积是抛物型的，其公共理想点是$(0, 1, 1)$的公共理想点。
:::

::: solution exr:hyb-solve-sss
解得$\alpha \approx 0.3295$，$\beta \approx 0.6264$，$\gamma \approx 1.6237$，缺陷为$0.5620$。欧几里得角为$0.505$、$0.812$和$1.823$。三个比值$\sin \alpha / \sinh a$都等于$0.27534$。
:::

::: solution exr:hyb-classification-proof
类光向量$\ell$满足$\ell_3 > 0$，因此$\langle \ell, e_3 \rangle < 0$，所以$\langle A \ell, A e_3 \rangle < 0$，而$A \ell$的最后一个坐标为正。所以$A$把理想点映到理想点。

平移：设$A m = m$，其中$m$是类空的。那么$A$保持$m^{\perp}$及其两个理想点$\ell_1, \ell_2$。若$A \ell_1 = a \ell_2$且$A \ell_2 = b \ell_1$，则$a b = 1$，且$\ell_1 + a \ell_2$是固定的类时向量（@exr:hyb-lightlike-product）。所以在交换$A \ell_1 = e^t \ell_1$和$A \ell_2 = e^{-t} \ell_2$之后，有$t > 0$。作尺度变换使$\langle \ell_1, \ell_2 \rangle = -2$。把$e_2$、$(1, 0, 1)$、$(-1, 0, 1)$映到$m$、$\ell_1$、$\ell_2$的矩阵$G$在基上保持该形式，并且属于$\mathrm{O}^+(2,1)$。那么$G^{-1} A G$在这个基上的作用与$B_t$相同。

抛物型：设$A \ell = \ell$，其中$\ell$是类光的。若$A$有除$1$之外的特征值，令$W$为$A - I$在其上可逆的平面。由$\langle \ell, A w \rangle = \langle A \ell, A w \rangle = \langle \ell, w \rangle$得$W \subseteq \ell^{\perp}$，故$W = \ell^{\perp}$包含$\ell$，矛盾。所以迹为$3$。旋转使$\ell = (-1, 0, 1)$。于是$A e_2 = e_2 + a \ell$，其中$a \ne 0$，它是$P_a e_2$。所以$P_a^{-1} A$保持平面$\ell^{\perp}$不变，且由@lem:hyb-fixed-vector得$A = P_a$。
:::

::: solution exr:hyb-ultraparallel-distance
向量$k$与$m$和$n$正交，且是类空的。把$L_k$移到轴$L_{e_2}$上。则$m = \pm (\cosh u, 0, \sinh u)$和$n = \pm (\cosh v, 0, \sinh v)$，且$\langle p(t), m \rangle = \pm \sinh(t - u)$。所以$L_m$与轴相交于$p(u)$，$L_n$与之相交于$p(v)$，距离为$|u - v|$，且$|c| = \cosh(u - v)$。这两条直线互相垂直，因为它们的法向量互相垂直。
:::

::: solution exr:hyb-aaa
解@thm:hyb-dual-law-cosines得$\cosh c$。因此角度决定边长。将$C$移至$e_3$，并依@lem:hyb-transitive旋转，使得从$C$发出的射线一致。则$A$与$B$一致。
:::

::: solution exr:hyb-plane-separation
如果线段所在的直线与$L_n$相交两次，那么由@prop:hyb-unique-line，这两条直线重合。所以$\langle \gamma(t), n \rangle$至多有一个零点，结论由介值定理得出。如果$L_n$越过$A$、$B$、$C$并与线段$AB$相交，那么$A$和$B$处的符号不同。$C$处的符号与其中一个不同，所以$L_n$与$AC$或$BC$相交。
:::

::: solution exr:hyb-lobachevsky-unit
$\Pi(d) = 2 \arctan e^{-d}$从$\pi / 2$连续递减到$0$，且$e^{-d_1 - d_2} = e^{-d_1} e^{-d_2}$。以新单位计的长度$x$在我们的单位中是$k x$，所以$a^{-x} = e^{-k x}$，且$a = e^k$。
:::

::: solution exr:hyb-circle-length
取$\gamma(\phi) = (\sinh r \cos \phi, \sinh r \sin \phi, \cosh r)$，距离$e_3$为$r$。然后$\langle \gamma', \gamma' \rangle = \sinh^2 r$，长度是$2 \pi \sinh r > 2 \pi r$。
:::

::: solution exr:hyb-stereographic
反演是$(u, v) \mapsto (2u, 2v, 1 + \rho^2) / (1 - \rho^2)$，其中$\rho^2 = u^2 + v^2 < 1$。直线$L_n$变为$2 n_1 u + 2 n_2 v = n_3 (1 + \rho^2)$。当$n_3 = 0$时，它是直径；否则，它是以$(n_1, n_2) / n_3$为圆心、半径的平方为$1 / n_3^2$的圆。其圆心到$0$的距离的平方为$1 + 1/n_3^2$，所以它与单位圆正交。第11章研究这一模型。
:::
