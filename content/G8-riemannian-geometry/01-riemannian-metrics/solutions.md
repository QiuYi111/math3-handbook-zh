---
title: 答案与解法
---

## 自我检测

::: answer chk:rmet-opening
1. 速度是$1$，所以长度是$2\pi$。
2. 它是平坦的：在坐标$(\theta, z)$下，其度量为$d\theta^2 + dz^2$。它不有界，因此不存在离原点最远的点。
:::

::: answer chk:rmet-frames
1. 它是$(dx + x \, dy)^2 + dy^2$。所以$\omega^1 = dx + x \, dy$，$\omega^2 = dy$是一个正交归一余框架，其框架是$E_1 = \partial_x$，$E_2 = \partial_y - x \, \partial_x$。
2. $\nabla x = e^{-2x} \partial_x$，所以$|\nabla x| = e^{x} e^{-2x} = e^{-x}$。
:::

::: answer chk:rmet-warped
1. 是的，函数$\tanh$是奇函数且光滑，在$0$处的导数为$1$。
2. 不对。对于$r > 0$，该函数是$r + r^2$。奇延拓为$r - r^2$（当$r < 0$时），其二阶导数在$0$处从$-2$跃变到$2$。
3. $2\pi \sin \frac{\pi}{6} = \pi$.
:::

::: answer chk:rmet-submersions
1. $\partial_t$的水平提升是$(\frac12, \frac12)$，带有平方$\frac12$。所以$c = \frac12$。
2. $2\pi$，因为它们是单位球面的大圆。
3. 不对。$\partial_x$在$(x, y)$处的水平提升是$\partial_x$，长度为$\frac1y$，该长度沿纤维变化。
:::

::: answer chk:rmet-quotients
1. 是的，这两个晶格相等，因为$(1, 2) = (1, 0) + (0, 2)$。
2. 基底$(1, 1), (1, -1)$被约简，数值为$2, 0, 2$。它是一个边长为$\sqrt2$的平方环面。
:::

::: answer chk:rmet-hyperbolic
1. $(\tanh \frac12, 0, \dots, 0)$，伴有$\tanh \frac12 = 0.4621$。
2. $\kappa(0) = -e + 2e = e$.
3. $\int_1^5 \frac{dy}{y} = \ln 5$.
:::

::: answer chk:rmet-symmetry
1. 是的。在第一个因子中使用旋转，在第二个因子中使用平移。
2. 对每个$h$都有$R_h = L_h$。
3. $\cosh d = 2$，所以$d = \operatorname{arcosh} 2 = 1.3170$。
:::

::: answer chk:rmet-volume
1. $\frac12 \, \mathrm{vol}(S^3) = \pi^2$.
2. $2\pi \int_0^R \sinh r \, dr = 2\pi(\cosh R - 1)$.
3. $\int_0^1 \int_1^\infty \frac{dy}{y^2} \, dx = 1$.
:::

::: answer chk:rmet-computing
1. 有$16$：$8$步用于$m = 1$和$8$步$(\pm 1, \pm 2)$，$(\pm 2, \pm 1)$。
2. 图中的路径是一条折线，即从$p$到$q$的分段光滑曲线；距离是所有这些曲线长度的下确界。
:::

## 练习题

::: solution exr:rmet-sphere-matrix
参数化对$\theta$和$\varphi$的导数互相正交，长度分别为$1$和$\sin\theta$。所以$(g_{ij}) = \begin{pmatrix} 1 & 0 \\ 0 & \sin^2\theta \end{pmatrix}$。

设 $\rho = \cot\frac{\theta}{2}$。则 $1 + \rho^2 = \sin^{-2}\frac{\theta}{2}$ 和 $d\rho = -\frac12 \sin^{-2}\frac{\theta}{2} \, d\theta$，所以 $d\theta = -\frac{2 \, d\rho}{1 + \rho^2}$。也 $\sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = \frac{2\rho}{1 + \rho^2}$。因此
$$ g = d\theta^2 + \sin^2\theta \, d\varphi^2 = \frac{4}{(1 + \rho^2)^2} \big( d\rho^2 + \rho^2 d\varphi^2 \big) = \frac{4(du^2 + dv^2)}{(1 + u^2 + v^2)^2} , $$
矩阵是$\frac{4}{(1 + u^2 + v^2)^2}$倍的单位矩阵。
:::

::: solution exr:rmet-three-circles
圆$r = 1$在$dr^2 + f(r)^2 d\theta^2$中的周长是$2\pi f(1)$。在$S^2$中是$2\pi\sin 1 = 5.2871$，在$\mathbb{R}^2$中是$2\pi = 6.2832$，在$\mathbb{H}^2$中是$2\pi\sinh 1 = 7.3840$。
:::

::: solution exr:rmet-saddle
导数是 $(1, 0, y)$ 和 $(0, 1, x)$。所以 $g_{11} = 1 + y^2$，$g_{12} = xy$，$g_{22} = 1 + x^2$。行列式是 $(1 + y^2)(1 + x^2) - x^2y^2 = 1 + x^2 + y^2$，密度是 $\sqrt{1 + x^2 + y^2}$。
:::

::: solution exr:rmet-double-sine
函数$f(r) = \sin 2r$是奇函数，但$f'(0) = 2$。由@prop:rmet-rotational可知，度量在$r = 0$处不光滑。在$0$附近，$f(r)$接近$2r$。因此，度量看起来像@ex:rmet-cone的锥面，带有$a = 2$，其总角度为$4\pi$：两个平面沿一条半直线剪开并交叉粘合。
:::

::: solution exr:rmet-inversion
如同在@eq:rmet-inversion中（$d\iota_x v = \frac{1}{|x|^2} \big( v - 2\frac{x \cdot v}{|x|^2} x \big)$），括号表示$v$的反射。所以$|d\iota_x v| = |x|^{-2} |v|$，这正是所需的结论。由$e^{2u} = |x|^{-2}$得到$u = -\ln|x|$，
$$ \iota^*(e^{2u}\bar{g}) = |\iota(x)|^{-2} \, \iota^*\bar{g} = |x|^2 |x|^{-4} \bar{g} = |x|^{-2} \bar{g} = e^{2u}\bar{g} . $$
在极坐标下取$t = \ln r$时，该度量是$dt^2 + ds^2$，它对应圆柱面；而$\iota$等于$t \mapsto -t$。
:::

::: solution exr:rmet-ball-volume
由@eq:rmet-hyperbolic-polar和@eq:rmet-warped-volume可知，体积为$4\pi \int_0^r \sinh^2 t \, dt$。由于$\sinh^2 t = \frac12(\cosh 2t - 1)$，这等于$4\pi \big( \frac14 \sinh 2r - \frac12 r \big) = \pi(\sinh 2r - 2r)$。由泰勒公式，它是$\frac43\pi r^3 + \frac{4}{15}\pi r^5 + \dots$，所以对小$r$，它略大于欧氏球的体积$\frac43\pi r^3$。当$r = 2$时，它是$73.167$，而欧氏球的体积为$33.510$。
:::

::: solution exr:rmet-lens-volume
映射$S^3 \to L(p, q)$是局部等距，也是具有$p$个叶片的覆叠映射，因此$2\pi^2 = \mathrm{vol}(S^3) = p \, \mathrm{vol}(L(p, q))$。等距保持体积（@prop:rmet-density）。所以等距的透镜空间有相同的$p$。
:::

::: solution exr:rmet-product-composition
1. 在$(x_1, x_2)$处，竖直空间是两个竖直空间之和，所以水平空间是两个水平空间之和。微分$d\pi_1 \oplus d\pi_2$保持每个加项上的内积，而且这两个加项互相正交。
2. 设$p \in M$。$d(\rho \circ \pi)_p$的核由满足$v$的$d\pi_p v \in \ker d\rho$组成。它包含$\ker d\pi_p$。所以，$\rho \circ \pi$的水平向量$v$对$\pi$也是水平的。对于$w \in \ker d\rho$及其到$p$的水平提升$\bar{w}$，$\bar{w}$属于$d(\rho \circ \pi)_p$的核，所以$\langle d\pi_p v, w \rangle = \langle v, \bar{w} \rangle = 0$。因此$d\pi_p v$对$\rho$也是水平的。所以$|d\rho \, d\pi_p v| = |d\pi_p v| = |v|$。
:::

::: solution exr:rmet-hopf-volume
$\chi, \alpha, \beta$中各导数的长度分别为$1$、$\cos\chi$、$\sin\chi$，且彼此正交。所以$g = d\chi^2 + \cos^2\chi \, d\alpha^2 + \sin^2\chi \, d\beta^2$，并且
$$ \mathrm{vol}(S^3) = \int_0^{2\pi} \! \int_0^{2\pi} \! \int_0^{\pi/2} \cos\chi \sin\chi \, d\chi \, d\alpha \, d\beta = 4\pi^2 \cdot \tfrac12 = 2\pi^2 . $$
纤维是使$\alpha$和$\beta$以相同速度增长的曲线；因此$T = \partial_\alpha + \partial_\beta$是竖直的，并且$|T| = 1$。$\partial_\alpha$的水平部分是$\partial_\alpha - \cos^2\chi \, T = \sin^2\chi \, \partial_\alpha - \cos^2\chi \, \partial_\beta$，其平方为$\sin^4\chi\cos^2\chi + \cos^4\chi\sin^2\chi = \sin^2\chi\cos^2\chi$；它是$\partial_\delta$的水平提升，其中$\delta = \alpha - \beta$。因此$\mathbb{C}P^1$的度量为$d\chi^2 + \frac14 \sin^2 2\chi \, d\delta^2$，其面积为$2\pi \int_0^{\pi/2} \frac12 \sin 2\chi \, d\chi = \pi$。纤维的长度为$2\pi$，且$2\pi \cdot \pi = 2\pi^2$。
:::

::: solution exr:rmet-torus-isometries
由@prop:rmet-flat-tori的证明可知，每个等距映射提升到$x \mapsto Ax + c$，具有$A \in O(2)$和$A\Lambda = \Lambda$。由@eq:rmet-lattice-minima和$|a| < |b|$可知，$\Lambda$的最短非零向量是$a$和$-a$。因此$Aa = \pm a$。经过变换至$-A$后，可假设$Aa = a$成立。则$A$是恒等变换或关于$a$直线的反射。该反射将$b$映射到$\frac{2\langle a, b \rangle}{|a|^2} a - b$。此结果仅在$\Lambda$中成立当且仅当$\frac{2\langle a, b \rangle}{|a|^2}$为整数，但它严格位于$0$与$1$之间。所以$A = \pm 1$。

若$\langle a, b \rangle = 0$，反射将$b$映射到$-b$。若$2\langle a, b \rangle = |a|^2$，它将$b$映射到$a - b$。若$|a| = |b|$，交换$a$与$b$的反射将$\Lambda$映射到自身。在这些情形下，还存在更多的等距变换。矩阵群$A$至少有$4$个元素，对于正方形晶格其群有$8$个元素，对于六角晶格其群有$12$个元素。
:::

::: solution exr:rmet-sl2
假设存在一个，设$h = \begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix}$和$X = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$，是单位元素处的切向量，因为$\det(1 + tX) = 1$。那么$\operatorname{Ad}(h)X = hXh^{-1} = 4X$。由@eq:rmet-ad-invariant、$|X| = |4X| = 4|X|$，得$X = 0$，这为假。
:::

::: solution exr:rmet-so3-invariant
设$\bar{g}$为圆度量，$N$为北极。绕经过$N$的轴的旋转作用在$T_NS^2$上，相当于该平面的所有旋转。因此，对每个满足$\bar{g}(u, u) = 1$且$g_N = c \, \bar{g}_N$的向量$u$，$g_N(u, u)$的值都等于同一个$c$。对$p \in S^2$，存在$A \in SO(3)$，使得$AN = p$。它对这两个度量都是等距变换，所以$g_p = c \, \bar{g}_p$。
:::

::: solution exr:rmet-berger
1. 设在单位元素$e$处度量取值为$B$。对$h \in SU(2)$，令$C_h(x) = hxh^{-1}$，并令$B'(X, Y) = B(\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y)$。由于$C_h \circ L_x = L_{C_h(x)} \circ C_h$，映射$C_h$是从$B'$的左不变度量到$B$的等距变换：这在$e$处成立，而左平移把它带到每一点。剩下只需选取$h$。在$T_eSU(2)$上，基$X_1, X_2, X_3$关于$\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$是标准正交的。由谱定理，关于这个内积有第二组标准正交基$w_1, w_2, w_3$，它关于$B$正交。把$w_3$的符号改一下后，映射$X_i \mapsto w_i$就是旋转。由@thm:lgp-su2-so3，每个旋转都是某个$h$的$\operatorname{Ad}(h)$。对这个$h$，对$i \ne j$有$B'(X_i, X_j) = B(w_i, w_j) = 0$。
2. 令$k$为对角矩阵，对角元为$\lambda, \bar{\lambda}$、$|\lambda| = 1$。则$\operatorname{Ad}(k)X_1 = X_1$，且$\operatorname{Ad}(k)$旋转$X_2$和$X_3$所在的平面。因此它保持$B$，而$R_k$是等距，如同@eq:rmet-ad-invariant的证明中那样。由@eq:lgp-su2，$Ak$的第一列为$(\lambda\alpha, \lambda\beta)$，所以$H$的纤维就是集合$\{ Ak \}$。在$A$处的竖直空间由$d(L_A)X_1$张成，水平空间由$d(L_A)X_2$、$d(L_A)X_3$张成。二者都不依赖于$\epsilon$，水平空间上的度量也不依赖。当$\epsilon = 1$时，该度量就是$S^3$的度量，且$\frac12 H$是黎曼淹没。因此对每个$\epsilon$它都是黎曼淹没。纤维$t \mapsto A \exp(tX_1)$，$0 \le t \le 2\pi$，的长度为$2\pi\epsilon$。
:::

::: solution exr:rmet-cpn-isotropic
设$U \in U(n + 1)$。它是$S^{2n+1}$的等距变换，并把$z$的圆映到$Uz$的圆。因此它诱导出双射$[z] \mapsto [Uz]$；由@cor:sie-characteristic可知它是光滑的，其逆也是光滑的。它把竖直空间映到竖直空间，因而把水平空间映到水平空间，并保持其中的长度。所以它是$\mathbb{C}P^n$的等距变换。

设$u$是$[z]$处的单位切向量，$u'$是$[z']$处的单位切向量，其水平提升分别是$v$到$z$和$v'$到$z'$。则$z, v$关于复内积是标准正交的，$z', v'$也是。把两者分别扩充为$\mathbb{C}^{n+1}$的标准正交基。把第一组基映到第二组基的矩阵$U$是酉矩阵，且$Uz = z'$、$Uv = v'$。所以该等距变换把$u$映到$u'$。
:::

::: solution exr:rmet-isothermal
设$\omega = E \, dx + (F + iW) \, dy$。由于$F^2 + W^2 = EG$，有$\omega\bar{\omega} = E^2 dx^2 + 2EF \, dx \, dy + EG \, dy^2 = E g$。我们寻找函数$w$，使得$dw$是$\omega$的倍数。

$E$、$F$和$W$的幂级数在复$x, y$接近$0$时收敛。设$x = X(y, c)$是满足$\frac{dx}{dy} = -\frac{F + iW}{E}$和$X(0, c) = c$的解。它在$(y, c)$中是解析的，并且在$y = 0$处$\frac{\partial X}{\partial c} = 1$。由隐函数定理，我们可以从$x = X(y, c)$解出$c = w(x, y)$，它是$0$附近的解析函数，且$w(x, 0) = x$。它在每个解上为常数，所以$-w_x \frac{F + iW}{E} + w_y = 0$。于是
$$ dw = w_x \, dx + w_y \, dy = \frac{w_x}{E} \, \omega . $$
现在设$x, y$为实数且$w = u + iv$。则$du^2 + dv^2 = dw \, d\bar{w} = \frac{|w_x|^2}{E^2} \, \omega\bar{\omega} = \frac{|w_x|^2}{E} \, g$。由于$w_x(0, 0) = 1$，该因子在$0$附近为正。所以$du^2 + dv^2$是正定的，$du$和$dv$相互独立，而$(u, v)$是$0$附近的坐标。在这些坐标中，$g = \lambda(du^2 + dv^2)$满足$\lambda = \frac{E}{|w_x|^2}$。
:::

::: solution exr:rmet-revolution
1. $F$在$r$和$\theta$中的导数互相正交，平方分别为$f'^2 + z'^2$和$f^2$。因此，$F$恰好诱导出$g$当且仅当$f'^2 + z'^2 = 1$。
2. 若$z' > 0$，则$f'^2 = 1 - z'^2 < 1$。反之，设$|f'| < 1$在$(0, L)$上成立。则$z' = \sqrt{1 - f'^2}$光滑且为正，并且$F$是单射，因为$z$递增。我们必须研究中心。在$r = 0$附近，$f'$是偶函数，满足$f'(0) = 1$，所以$1 - f'(r)^2 = r^2\chi(r)$，其中$\chi$是光滑偶函数（@lem:rmet-even）。由于$K = -\frac{f''}{f}$，中心处的曲率是$-f'''(0)$，并且$\chi(0) = -f'''(0) = K > 0$。所以$z' = r\sqrt{\chi(r)}$延拓为光滑奇函数，而$z$延拓为$r$的光滑偶函数。函数$\rho = f(r)$是奇函数，且$f'(0) = 1$，所以它的反函数在$0$附近是光滑奇函数，并且$z$是光滑偶函数$\zeta(\rho)$。由@lem:rmet-even，中心附近的曲面是光滑函数$z = \zeta(\sqrt{x^2 + y^2})$的图像。另一个中心的情形相同。
3. 有$K \, dV_g = -\frac{f''}{f} f \, dr \, d\theta$，所以积分是$-2\pi(f'(s) - f'(0)) = 2\pi(1 - f'(s))$。由第1部分，对每个$s$，若存在$F$，该积分介于$0$与$4\pi$之间。在$(0, \pi)$上取$f(r) = \sin r \, (1 + \sin^2 r)$。它是奇函数，$f'(0) = 1$，且$f(\pi - r) = f(r)$，因此$g$可拼成一个$S^2$上的光滑度量。但$f(r) = r + \frac56 r^3 + \dots$，所以当$r > 0$很小时有$f'(r) > 1$，不存在$F$。这里在中心处$K = -5$。
:::

::: solution exr:rmet-grid-error
输出为$1.763802$、$1.763767$和$1.763746$，误差分别是$0.001055$、$0.001019$和$0.000999$。经过$m = 10$和$200$步后，输出为$1.762891$，误差为$0.000144$，缩小到原来的 1/$6.93$。

这个因子的大小是有原因的。两相邻步之间夹角为$a$的间隙中，一个方向的代价至多约为$a^2/8$。测地线的斜率取遍从$1$到$-1$的所有值，所以弧上方向落在此间隙内的部分数量级为$a$。该间隙给误差增加了一个数量级为$a^3$的项。最宽的间隙在斜率$0$和$\pm 1$旁边。它们在$0$附近约为$1/m$，在$\pm 1$附近约为$1/(2m)$。所以误差的数量级为$1/m^3$，我们预计从$m = 5$到$m = 10$时因子接近$8$。网格本身也会引入误差，而中点法则掩盖了其中一部分。使用精确权重时，在$200$步处因子只有$2.6$。
:::

::: solution exr:rmet-lean-speed
由商数法则，导数分别为 $\frac{2(1 - t^2)}{(1 + t^2)^2}$ 和 $\frac{-4t}{(1 + t^2)^2}$。平方和为 $\frac{4(1 - t^2)^2 + 16t^2}{(1 + t^2)^4} = \frac{4(1 + t^2)^2}{(1 + t^2)^4}$，等于 $\frac{2}{1 + t^2}$ 的平方。

在Lean中，前两部分表示导数，第三部分是平方和。

```lean
example (t : ℝ) :
    HasDerivAt (fun s : ℝ => 2 * s / (1 + s ^ 2))
      (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) t ∧
    HasDerivAt (fun s : ℝ => (1 - s ^ 2) / (1 + s ^ 2))
      (-4 * t / (1 + t ^ 2) ^ 2) t ∧
    (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) ^ 2
      + (-4 * t / (1 + t ^ 2) ^ 2) ^ 2 = (2 / (1 + t ^ 2)) ^ 2 := by
  have h : 1 + t ^ 2 ≠ 0 := by positivity
  have hsq : HasDerivAt (fun s : ℝ => s ^ 2) (2 * t) t := by
    simpa using hasDerivAt_pow 2 t
  have hlin : HasDerivAt (fun s : ℝ => 2 * s) 2 t := by
    simpa using (hasDerivAt_id t).const_mul 2
  have hd := hsq.const_add 1
  refine ⟨?_, ?_, ?_⟩
  · refine (hlin.div hd h).congr_deriv ?_
    ring
  · refine ((hsq.const_sub 1).div hd h).congr_deriv ?_
    ring
  · field_simp
    ring
```
:::
