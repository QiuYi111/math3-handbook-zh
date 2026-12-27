---
title: 练习
---

::: exercise exr:tgt-height-south {level=1}
设$h(x, y, z) = z$定义在$S^2$上。把$h$写成$\varphi_S$中的坐标表示，计算$dh_p$在基$\partial/\partial u^1|_p, \partial/\partial u^2|_p$下的矩阵，并证明它只在北极点处为零。在坐标图中的哪一点，$\lvert dh_p(\partial/\partial u^1|_p) \rvert$沿$u^1$轴方向最大？
:::

::: exercise exr:tgt-spherical {level=1}
$\mathbb{R}^3$的某个开集上的球坐标为$(\rho, \theta, \phi)$，其中$x = \rho\cos\phi\cos\theta$，$y = \rho\cos\phi\sin\theta$，$z = \rho\sin\phi$。用$\partial/\partial x$、$\partial/\partial y$和$\partial/\partial z$表示$\partial/\partial\rho$、$\partial/\partial\theta$和$\partial/\partial\phi$。证明这三个向量两两正交，长度分别为$1$、$\rho\cos\phi$和$\rho$。
:::

::: exercise exr:tgt-powers {level=1}
设$v \in T_pM$和$f \in C^\infty(M)$。证明对每个$k \ge 1$，$v(f^k) = k f(p)^{k-1} v(f)$。若$f(p) \ne 0$，证明$v(1/f) = -v(f)/f(p)^2$，其中$1/f$在$p$附近有定义。
:::

::: exercise exr:tgt-equator {level=1}
设$\gamma(t) = (\cos t, \sin t, 0)$，即$S^2$的赤道。把$\gamma$写进坐标图$\varphi_N$，并求$\gamma'(t)$在基$\partial/\partial u^1, \partial/\partial u^2$下的分量。用@prop:tgt-level-set验证$d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$。
:::

::: exercise exr:tgt-antipodal {level=1}
设$a(\mathbf{x}) = -\mathbf{x}$是$S^2$的对径映射。证明$\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$。求$da_p$在这些坐标图下的矩阵及其行列式。$da_{\mathbf{p}}$作为从$\mathbf{p}^\perp \to (-\mathbf{p})^\perp$出发的映射是什么？
:::

::: exercise exr:tgt-odd-powers {level=2}
对奇数$k \ge 1$，设$\mathbb{R}_k$是集合$\mathbb{R}$配以单张坐标图$\psi_k(t) = t^k$给出的光滑结构。于是$\mathbb{R}_1 = \mathbb{R}$和$\mathbb{R}_3 = \mathbb{R}_\psi$都属于@sec:tgt-smooth-maps。证明对所有奇数$k$和$l$，$\mathbb{R}_k$与$\mathbb{R}_l$微分同胚，并找出一个微分同胚。当$k$整除$l$时，恒等映射$\mathbb{R}_k \to \mathbb{R}_l$是否光滑？当$l$整除$k$时呢？
:::

::: exercise exr:tgt-rp1 {level=2}
设$\pi \colon S^1 \to \mathbb{R}P^1$为商映射。使用$S^1$在$(-\pi/2, \pi/2)$上的角度图$\theta$以及$\mathbb{R}P^1$在$[x : y] \mapsto y/x$上的仿射图。证明$\pi$的局部表示为$\tan$，并得出$\pi$是局部微分同胚。在第一章的微分同胚$\mathbb{R}P^1 \cong S^1$作用下，映射$\pi$变为哪个映射$S^1 \to S^1$？
:::

::: exercise exr:tgt-circle-bundle {level=2}
设$E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^2 \times \mathbb{R}^2 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$。对$S^1$的开集$W$上的角度图$\theta$，在$E$中满足$\mathbf{p} \in W$的点上设$\chi(\mathbf{p}, \mathbf{v}) = \big( \theta(\mathbf{p}), \, -p^2 v^1 + p^1 v^2 \big)$。

1. 证明这些坐标图使$E$成为光滑的$2$维流形，并且满足@lem:smf-ambient-charts中的条件。
2. 证明映射$TS^1 \to E$、$(p, v) \mapsto \big( p, d\iota_p(v) \big)$以及$S^1 \times \mathbb{R} \to E$、$(\mathbf{p}, t) \mapsto \big( \mathbf{p}, t(-p^2, p^1) \big)$都是微分同胚。
:::

::: exercise exr:tgt-column-e1 {level=2}
设$G \colon SO(3) \to S^2$，$G(A) = A\mathbf{e}_1$。在$I$处使用凯莱坐标图$c$，在$S^2$上使用图像坐标图$(x, y, z) \mapsto (y, z)$，其定义域为$x > 0$。求$dG_I$的矩阵、秩和核。哪些旋转在核中有速度？
:::

::: exercise exr:tgt-integral {level=2}
设$L(f) = \int_0^1 f'(t) \, dt$作用在$C^\infty(\mathbb{R})$上。证明$L$是线性的，且$L$在任一点$p$处都不是导子。再证明，任何在两点$p \ne q$处都是导子的线性映射$C^\infty(\mathbb{R}) \to \mathbb{R}$必为$0$。
:::

::: exercise exr:tgt-dtheta {level=2}
设$\omega = -y \, dx + x \, dy$作用在$\mathbb{R}^2$上。证明$\omega$在$S^1$的每一点限制为余向量$\omega_p = \omega|_{T_pS^1}$，并且$\omega_p(\partial_\theta|_p) = 1$以$\partial_\theta$作为@ex:tgt-circle-bundle。由此得出$T^*S^1$与$S^1 \times \mathbb{R}$微分同胚。对角度坐标图$\theta$，$\omega_p = d\theta_p$成立吗？
:::

::: exercise exr:tgt-hadamard-star {level=3}
1. 对关于$\mathbf{a}$星形的开集$U$，证明@prop:tgt-hadamard：从$\mathbf{a}$到$U$中任一点的线段都落在$U$中。
2. 当$n = 1$时，证明函数$g$是唯一的。对$n = 2$、$\mathbf{a} = \mathbf{0}$和$f(x, y) = xy$，找出两对不同的$(g_1, g_2)$。
3. 证明哈达玛引理对$f(x) = x \lvert x \rvert$在$a = 0$处不成立：不存在连续函数$g$，使$f(x) = x g(x)$和$g$在$0$处可微。
:::

::: exercise exr:tgt-curve-classes {level=3}
设$p \in M$。称经过$p$的两条光滑曲线$\gamma, \sigma$（满足$\gamma(0) = \sigma(0) = p$）等价，如果对某一张在$p$处的坐标图$\varphi$，有$(\varphi \circ \gamma)'(0) = (\varphi \circ \sigma)'(0)$。

1. 证明该关系与坐标图无关。
2. 证明$[\gamma] \mapsto \gamma'(0)$是从这些等价类到$T_pM$的良定义双射。
3. 借助这个双射，这些等价类构成一个向量空间。用坐标图中的一条曲线来描述和$[\gamma] + [\sigma]$。
:::

::: exercise exr:tgt-product {level=3}
设$M$和$N$为光滑流形，其投影为$\pi_1 \colon M \times N \to M$和$\pi_2 \colon M \times N \to N$。证明映射
$$ T_{(p, q)}(M \times N) \to T_pM \oplus T_qN , \qquad v \mapsto \big( d(\pi_1)_{(p, q)}(v), \, d(\pi_2)_{(p, q)}(v) \big) $$
是一个同构。用这种方式描述环面$S^1 \times S^1$的切空间，并证明$T(S^1 \times S^1)$与$S^1 \times S^1 \times \mathbb{R}^2$微分同胚。
:::

::: exercise exr:tgt-boundary-diffeo {level=3}
设$F \colon M \to N$是带边界光滑流形之间的微分同胚：它是双射，使得$F$和$F^{-1}$在坐标图中光滑，按@sec:smf-boundary的意义。用@thm:tgt-invariance证明$F(\partial M) = \partial N$和$F(\operatorname{Int} M) = \operatorname{Int} N$。由此推出：$\bar B^n$在@ex:smf-closed-ball中每个微分同胚都把球面$S^{n-1}$映到自身。
:::

::: exercise exr:tgt-sphere-bundle {level=3}
设$E = \{ (\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3 : \lVert \mathbf{p} \rVert = 1, \ \mathbf{p} \cdot \mathbf{v} = 0 \}$，并设$\Phi(p, v) = \big( p, d\iota_p(v) \big)$对$(p, v) \in TS^2$成立。

1. 证明$\Phi$是从$TS^2$到$E$的双射。
2. 证明自然坐标图$\varphi_N$和$\varphi_S$经$\Phi$移到$E$后，满足@lem:smf-ambient-charts中的条件。
3. 利用$\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$的雅可比矩阵，计算两个自然坐标图@eq:tgt-bundle-transition的过渡映射。
:::

::: exercise exr:tgt-milnor {level=4 source=milnor1956}
阅读米尔诺1956年关于与$7$维球面同胚的流形的论文[@milnor1956]。他构造了哪些$7$维流形，它们来自$S^4$上哪些底空间的丛？他定义了哪个不变量$\lambda$，为什么这个不变量能表明其中一些流形不与$S^7$微分同胚？他如何证明这些流形与$S^7$同胚？
:::

::: exercise exr:tgt-kervaire {level=4 source=kervaire1960}
阅读凯尔韦尔1960年的论文[@kervaire1960]。他的流形维数是多少，是如何构造的？用你自己的话陈述该论文的定理：它关于光滑结构说了什么？他用了哪个不变量，证明的哪一步需要光滑结构？
:::

::: exercise exr:tgt-compute {level=2 compute=true}
程序包`examples/G4/tangent`包含商映射$S^2 \to \mathbb{R}P^2$从坐标图$\varphi_N$到仿射坐标图$\varphi_3$的局部表示`QuotientLocal`。

1. 证明$\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$的雅可比矩阵是$\frac{2}{s - 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s - 1} \big)$，其中$s = \lVert \mathbf{u} \rVert^2$。
2. 把该矩阵及行列式@eq:tgt-double-cover-det在$1000$个随机点处与`Jacobian`比较，其中$[-3, 3]^2$，且满足$\lvert s - 1 \rvert \ge 0.2$。$\mathbf{u} = (2, 0)$和$(0.5, 0)$处的行列式分别是多少？
3. 利用`Pushforward`求坐标向量$\partial/\partial u^1$在$\mathbf{u} = (2, 0)$处的$d\pi$。为什么结果只有一个分量？
:::

::: exercise exr:tgt-lean {level=2 lean=true}
在 Mathlib 中，流形之间映射在一点处的微分是`mfderiv`，即切空间之间的连续线性映射。证明$\mathbb{R}$上的恒等映射在$0$处的微分是恒等映射。

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ := by
  sorry
```
:::

::: lean exr:tgt-lean
:::
