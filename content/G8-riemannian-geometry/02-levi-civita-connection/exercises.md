---
title: 练习
---

::: exercise exr:lcc-half-space {level=1}
由@eq:lcc-christoffel计算$g = (dx^2 + dy^2 + dz^2)/z^2$在$z > 0$上的克里斯托费尔符号。
:::

::: exercise exr:lcc-meridian {level=1}
在单位球面上，把一个向量从北极沿一条经线移到赤道，再沿赤道转过角度$\alpha$，然后沿另一条经线移到北极。这个向量转过了多少角度？
:::

::: exercise exr:lcc-radial-divergence {level=1}
对度量$dr^2 + f(r)^2 d\theta^2$，在$f = r$、$f = \sin r$和$f = \sinh r$三种情形下计算$\operatorname{div}(r \, \partial_r)$。并在$r = 0.8$处求出结果的值。
:::

::: exercise exr:lcc-three-operators {level=1}
设$D$是$T\mathbb{R}^2$上的平凡联络。以下算子中，$D_X Y + \langle X, Y \rangle \partial_x$、$D_X Y + X$和$D_X Y + |X| Y$哪些是联络？
:::

::: exercise exr:lcc-prove-metric {level=2}
证明@prop:lcc-metric。
:::

::: exercise exr:lcc-stereographic-frame {level=2}
在球极坐标中，圆度度量为 $4(dx^2 + dy^2)/(1 + x^2 + y^2)^2$。

1. 求$\omega^2_1$，已知$\theta^1 = 2 \, dx/(1 + x^2 + y^2)$和$\theta^2 = 2 \, dy/(1 + x^2 + y^2)$，并计算$d\omega^2_1$。
2. 证明：对球面的每个规范正交标架，有$d\omega^2_1 = -\theta^1 \wedge \theta^2$。由此推出，$S^2$在整个球面上没有规范正交标架。
:::

::: exercise exr:lcc-critical-hessian {level=2}
设$p$是$f$的一个临界点。

1. 证明对于$M$上的所有黎曼度量，$\operatorname{Hess} f$在$p$处的值是相同的双线性形式。
2. 给出$\mathbb{R}$上的一个函数和两个度量，使得它们在海森矩阵非临界点处具有不同符号。
:::

::: exercise exr:lcc-product {level=2}
设$M \times N$具有乘积度量。写出其李维-奇维塔联络在由$M$或$N$提升的向量场上的表达式。证明：若$X$由$M$提升、$Y$由$N$提升，则$R(X, Y) = 0$。
:::

::: exercise exr:lcc-conformal {level=2}
1. 证明 @eq:lcc-conformal。
2. 对于哪些函数$u$，若$M$是连通的，则$g$和$e^{2u} g$具有相同的联络？
:::

::: exercise exr:lcc-same-curves {level=3}
设$\nabla$和$\nabla'$是$TM$上的联络，且有相同的扭率。假设一条曲线$c$满足$D_t c' = 0$（关于$\nabla$）当且仅当它关于$\nabla'$也满足。证明$\nabla = \nabla'$。
:::

::: exercise exr:lcc-parallel-sections {level=3}
设$\nabla$是秩为$r$的向量丛$E$在连通空间$M$上的一个联络，设$\mathcal{P}$为$M$上的平行截面空间。

1. 证明 $\dim \mathcal{P} \le r$。
2. 设$M$是单连通的。证明$\dim \mathcal{P} = r$当且仅当$\nabla$是平坦的。
3. 给出一个具有$r = 1$和$\mathcal{P} = 0$的平展向量丛。
:::

::: exercise exr:lcc-line-bundle {level=3}
设$L$是定义在单连通空间$M$上的复线丛，并配备一个度量。

1. 若$L$具有平坦的度量联络，则其成立是显然的。
2. 设$\nabla$是$L$上的度量联络，其曲率对$M$上的$1$-形式$\alpha$为$d\alpha$。证明$L$是平凡的。
:::

::: exercise exr:lcc-small-square {level=3}
设$X = \partial_1$和$Y = \partial_2$是坐标场。从$p$出发，沿$X$走时间$s$，再沿$Y$走时间$t$，然后沿正方形的另外两条边返回。证明：沿正方形平行移动的结果，在忽略三阶项后为$1 - st \, R(X, Y)$。反方向的结果是什么？

提示：取一个标架，使其沿第一条边平行，也沿所有$Y$方向上的直线平行。
:::

::: exercise exr:lcc-lie-group {level=3}
设$G$为一个带有双不变度量的李群。对于常数$c$，设$\nabla^c$为左不变向量场的联络，其满足$\nabla^c_X Y = c[X, Y]$。

1. 证明$\nabla^c$是度量联络，并计算其扭率。
2. 计算曲率。对哪些$c$，$\nabla^c$对每个$G$都是平坦的？
3. 为每个$c$在$G$上找到一个平行框架。
:::

::: exercise exr:lcc-ambrose-singer {level=4 source=kobayashinomizu1963}
Ambrose–Singer 定理[@kobayashinomizu1963，第2章，第8节]。设$M$是单连通的，并设$\mathfrak{h}_p$是由从$p$出发的所有曲线$c$上的所有映射$P_c^{-1} R(u, v) P_c$张成的。对于$p$处的光滑闭曲线$c$，可以使用一个光滑映射$F \colon [0, 1]^2 \to M$，它在顶边上为$c$，在其余三边上为$p$。

1. 设$E$为一个复线丛。证明$P_c$或其逆是$\exp \int F^* \Omega$。
2. 证明：对从$p$到$q$的每条曲线$c$，有$P_c \mathfrak{h}_p P_c^{-1} = \mathfrak{h}_q$；并证明$\mathfrak{h}_p$对$[A, B] = AB - BA$封闭。
3. 设$H$是$E_p$上的线性映射的连通李群，其李代数为$\mathfrak{h}_p$。证明：对每条在$p$处的光滑闭合曲线$c$，有$P_c \in H$。
4. 原书证明$H$中每个元素都是$P_c$。请直接使用这一步而不加证明，并求定向实向量丛上度量联络的$\operatorname{Hol}_p$，该丛的秩为$2$。
:::

::: exercise exr:lcc-weyl {level=4 source=weyl1918}
韦伊联络 [@weyl1918]。设$\varphi$ 是$(M, g)$ 上的$1$-形式。

1. 证明存在唯一一个无扭率且满足$\nabla^\varphi_X g = -2\varphi(X) \, g$的联络$\nabla^\varphi$。计算$\nabla^\varphi_X Y - \nabla_X Y$。
2. 证明$\nabla^\varphi$的传输保持角度。长度沿曲线$c$变化时乘以哪个因子？反过来，设$\nabla'$是无扭率的联络，其沿每条曲线的传输使$g$乘以一个因子。证明：恰有一个$\varphi$使$\nabla' = \nabla^\varphi$成立。
3. 哪一个$1$-形式属于相同的联络和度量$e^{2u} g$？证明$d\varphi$保持不变。
4. 证明：$d\varphi = 0$当且仅当$\nabla^\varphi$在每一点附近都是某个度量$e^{2u} g$的 Levi-Civita 联络。
:::

::: exercise exr:lcc-ellipsoid {level=2 compute=true}
在@fig:lcc-transport的椭球上取闭合曲线$(p + 0.4 \cos t, \, 0.5 + 0.4 \sin t)$作为$p = 0.6, 0.8, \dots, 2.4$。该包具有`Ellipsoid`、`Circle`、`Transport`、`Angle`和`EllipsoidCurvature`。

1. 计算向量绕每条曲线转过的角度，并与$K$在圆盘上的积分比较。
2. 十条曲线中哪一条的角度最大？说明理由。
:::

::: exercise exr:lcc-lean {level=2 lean=true}
两个无扭率度量联络之差$A$给出三线性形式$S(X, Y, Z) = \langle A(X, Y), Z \rangle$。它在$X, Y$中对称，在$Y, Z$中反对称。请在 Lean 中证明这样的形式为$0$。

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  sorry
```
:::
