---
title: 练习
---

::: exercise exr:stk-circle-xdy {level=1}
用三种方法计算逆时针单位圆上的$\int_{S^1} x \, dy$：用坐标图$c(t) = (\cos t, \sin t)$；用在$(0, \pi)$上的坐标图$t \mapsto (\cos 2t, \sin 2t)$；用@prop:stk-green。
:::

::: exercise exr:stk-annulus {level=1}
设$A = \{1 \le |x| \le 2\}$是$\mathbb{R}^2$中的区域，取标准定向。

1. 求$\partial A$在$(2, 0)$处和$(1, 0)$处的正向单位切向量，依据@def:stk-boundary-orientation。
2. 对$A$上的$\omega = x \, dy$，验证@thm:stk-stokes。
:::

::: exercise exr:stk-rp1 {level=1}
用两种方法证明$\mathbb{R}P^1$可定向：用@prop:stk-projective；以及用由$[\cos t, \sin t] \mapsto (\cos 2t, \sin 2t)$给出的微分同胚$\mathbb{R}P^1 \to S^1$。
:::

::: exercise exr:stk-preserving {level=1}
判断下列映射哪些保持定向：$S^1$的对径映射；$S^2$（取外向定向）的反射$(x, y, z) \mapsto (x, y, -z)$；$T^2$的映射$(\theta, \varphi) \mapsto (\varphi, \theta)$；$T^2$的映射$(\theta, \varphi) \mapsto (\theta + \varphi, \varphi)$。
:::

::: exercise exr:stk-rp2-mobius {level=2}
给出另一个证明，说明$\mathbb{R}P^2$不是可定向的。

1. 设$C = \{[x, y, z] : z^2 \ge 1/2\}$是$\mathbb{R}P^2$中的集合，它是$S^2$的两个极冠的像。证明$\mathbb{R}P^2 \setminus C$是$S^2$中带状区域$|z| < 1/\sqrt{2}$的像，其中对径点被等同。
2. 证明这个开集与@ex:vbd-mobius-band中的开莫比乌斯带$E_1$微分同胚。
3. 利用@prop:stk-mobius得出结论。
:::

::: exercise exr:stk-sphere-radius {level=2}
设$S_r$是$\mathbb{R}^3$中半径为$r$的球面，取外向定向。

1. $\frac{1}{r}\Phi = \frac{1}{r}(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$限制为$S_r$的面积微元。
2. 用@prop:stk-gauss从第1问计算$S_r$的面积，再用球面坐标图计算一次。
3. 计算$\int_{S_r} \Phi / r^3$，并用$r_1 \le |x| \le r_2$区域上的@thm:stk-stokes说明它为什么与$r$无关。
:::

::: exercise exr:stk-torus-angles {level=2}
在@prop:stk-torus-area所述的环面上，角度形式$du$和$dv$是闭的$1$-形式。

1. 证明：取外向定向时$\int_{T} du \wedge dv = 4\pi^2$，其中@lem:stk-null-sets。
2. 把面积形式$\mu$写成$f \, du \wedge dv$，并计算$\int_T z^2 \mu$。
3. 证明$du \wedge dv$不是恰当的。
:::

::: exercise exr:stk-green-area {level=2}
由@prop:stk-green可知，光滑边界闭合区域$D$的面积为$\frac{1}{2} \int_{\partial D} (x \, dy - y \, dx)$。

1. 求椭圆$x^2/a^2 + y^2/b^2 \le 1$的面积。
2. 求心形线$r = 1 + \cos t$内部的面积，其边界在原点处不光滑。解释为何该公式仍然成立。
:::

::: exercise exr:stk-s3-volume {level=2}
映射$\psi(\eta, a, b) = (\cos\eta \cos a, \cos\eta \sin a, \sin\eta \cos b, \sin\eta \sin b)$是从$(0, \pi/2) \times (0, 2\pi)^2$到$S^3$的一个坐标卡，它只漏掉一个测度为零的集合。

1. 证明$\psi_\eta$、$\psi_a$和$\psi_b$相互正交，并计算诱导度量下的$\sqrt{\det g}$。
2. 证明$\operatorname{Vol}(S^3) = 2\pi^2$。
:::

::: exercise exr:stk-green-sphere {level=2}
在单位球面上，设$z$为高度，满足$\Delta z = -2z$（@ex:stk-cap）。

1. 在球面坐标系中计算$\int_{S^2} z^2 \, dA$。
2. 使用@prop:stk-green-identities求$\int_{S^2} |\operatorname{grad} z|^2 \, dA$，并用$\operatorname{grad} z$的长度$\sqrt{1 - z^2}$验证之。
:::

::: exercise exr:stk-square-corners {level=3}
正方形$Q = [0, 1]^2$是一个有角流形。设$\omega = P \, dx + R \, dy$是在$Q$附近的一个光滑$1$形式。

1. 将$\partial Q$表示为四条边，每条边在其内部点处具有@def:stk-boundary-orientation的方向。
2. 用弗比尼定理和微积分基本定理证明$\int_Q d\omega = \int_{\partial Q} \omega$，如同在@thm:stk-stokes的证明第一部分中所示。
3. 将证明扩展至立方体 $[0, 1]^n$。
:::

::: exercise exr:stk-lie-orientable {level=3}
设$G$为一个维数为$n$的李群，设$E_1, \dots, E_n$为光滑向量场，其左平移$L_g$在单位元处构成一组基，且满足$E_i(gh) = d(L_g)_h E_i(h)$。

1. 证明对每个$g$，$E_1(g), \dots, E_n(g)$是$T_gG$的一个基。
2. 利用对偶标架构造体积形式，由此得出$G$可定向。
3. 再次推出$SO(3)$可定向，并与@thm:smf-so3比较。
:::

::: exercise exr:stk-klein-cover {level=3}
设$K$为克莱因瓶，是$\mathbb{R}^2$在由$a(t, v) = (t + 2\pi, -v)$和$b(t, v) = (t, v + 2\pi)$生成的群作用下的商空间。

1. 证明由满足$\det = 1$的映射组成的群构成一个指数为$2$的子群，该子群由$a^2$和$b$生成。
2. 证明$\mathbb{R}^2$关于这个子群的商空间是一个环面，并且它是$K$的定向二重覆盖（@def:stk-orientation-cover）。
3. 一个连通的不可定向流形，其定向二重覆盖总是连通的吗？证明你的结论。
:::

::: exercise exr:stk-outward-normal {level=3}
从@thm:stk-jordan-brouwer出发，给出@thm:stk-compact-hypersurface对连通$M$的第二个证明，不使用@lem:stk-crossing的第3部分。假设分离定理成立，设$N(p)$是$p$处的单位法向量，且当$t > 0$足够小时，$p + tN(p)$位于无界部分。

1. 证明$N$是良定义的。
2. 证明$N$是连续的，使用证明@lem:stk-crossing中的圆柱体方法。
3. 这个证明在本章中是循环的，因为它在证明某个命题时，使用了该命题本身作为前提。论证中的某一部分如果能独立于该命题进行验证，就能打破这个循环。
:::

::: exercise exr:stk-katz1979 {level=4 source=katz1979}
卡茨追溯了斯托克斯定理从格林和奥斯特罗格拉德斯基到卡坦的发展历史[@katz1979]。

1. 斯托克斯将该定理定为1854年2月史密斯奖考试的第8题[@stokes1905]。用@prop:stk-classical-stokes的语言写出这道题的陈述。
2. 这个定理最早出现在汤姆孙1850年写给斯托克斯的一封信中。经典表述隐含了哪些关于曲面及其边界的假设？而@thm:stk-stokes又明确指出了哪些假设？
3. 奥斯特罗格拉德斯基在1826年和1827年于巴黎提出散度定理，并于1831年在一篇关于热流的论文中发表了它[@ostrogradsky1831]。用@lem:stk-dictionary的词典写出他的公式。
:::

::: exercise exr:stk-samelson1969 {level=4 source=samelson1969}
兰兰的注记证明了每一个$\mathbb{R}^n$且是闭集的超曲面是可定向的[@samelson1969]。该章通过他的思路证明了紧致情形。

1. 证明@thm:stk-compact-hypersurface中哪一步使用了紧性？对于一个作为$\mathbb{R}^n$闭子集但不紧的超曲面，说明如何用连续正函数$s_0(p)$替代该步骤中的常数$s_0$。
2. 证明 N2 中的开莫比乌斯带（它是$\mathbb{R}^3$的超曲面）不是$\mathbb{R}^3$的闭子集。
3. 证明：不存在$\mathbb{R}^3$的闭子集既与$\mathbb{R}P^2$微分同胚，又是嵌入子流形。
:::

::: exercise exr:stk-compute {level=2 compute=true}
程序包`examples/G4/integrate`在坐标卡中积分微分形式（@alg:stk-integrate、@alg:stk-stokes-check）。

1. 使用`SphereIntegral`计算$\int_{S^2} \Phi_{\mathbf{F}}$对于$\mathbf{F} = (x^3, 0, 0)$，并与@prop:stk-gauss比较。
2. 在上半球上使用`HemisphereStokes`，配合从`RandomField`取得的$20$个随机向量场，并报告两边结果的最大差异。
3. 在环面上使用`PuncturedTorusStokes`，取$R = 2$、$r = 3/4$，并从角度坐标卡中挖去半径为$1$的圆盘。解释边界积分的符号。
4. 使用`SO3Volume`检验@ex:stk-so3-volume中的$\operatorname{Vol}(SO(3)) = 16\sqrt{2}\pi^2$，并报告误差随节点数增加如何减小。
:::

::: exercise exr:stk-lean {level=2 lean=true}
在维度$1$时，斯托克斯定理是微积分的基本定理。在Mathlib中，它表示为`intervalIntegral.integral_eq_sub_of_hasDerivAt`。用它来证明下面的命题。

```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  sorry
```
:::

::: lean exr:stk-lean
:::
