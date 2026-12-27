---
title: 练习
---

::: exercise exr:vbd-ts1-angle {level=1}
设$\partial_\theta$是$S^1$上的向量场$(-y, x)$。证明$TS^1 \to S^1 \times \mathbb{R}$，$(p, c\,\partial_\theta|_p) \mapsto (p, c)$，是向量丛的同构。把它写成映入$S^1 \times \mathbb{R}^2$的映射，其中$TS^1 \subseteq S^1 \times \mathbb{R}^2$。
:::

::: exercise exr:vbd-mobius-not-cylinder {level=1}
从圆柱体 $E_0$ 和莫比乌斯带 $E_1$ 中移除零截面。

1. 证明$E_0$剩下的部分包含两个部分：满足$v > 0$的点和满足$v < 0$的点。
2. 证明$E_1$剩下的部分是连通的：用一条避开零截面的路径把$[t, 1]$连到$[t, -1]$。
3. 再次推出$E_0$和$E_1$不同构。
:::

::: exercise exr:vbd-rank-sum {level=1}
设$M$的维数为$n$。给出每个丛的秩及其全空间的维数：$TM \oplus T^*M$；$\mathrm{Hom}(TM, TM)$；$TM \otimes TM \otimes T^*M$；$\gamma^1_n$，底为$\mathbb{R}P^n$；$\gamma^2(\mathbb{R}^5)$，底为$\mathrm{Gr}(2, \mathbb{R}^5)$；$\mathbb{R}^5$中曲面的法丛。
:::

::: exercise exr:vbd-frames {level=2}
在$M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$上设$X_1 = (x\,\partial/\partial x + y\,\partial/\partial y)/r$和$X_2 = -y\,\partial/\partial x + x\,\partial/\partial y$，其中$r = \sqrt{x^2 + y^2}$。

1. 证明$X_1, X_2$是$TM$的全局框架。
2. 设$\Phi$为该框架下@thm:vbd-frame-trivial的平凡化，$\Psi$为框架$\partial/\partial x, \partial/\partial y$的平凡化。求以$\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$表示的矩阵$g(p)$，及其行列式。
3. 兰兰所画的闭合曲线$\theta \mapsto g(\cos\theta, \sin\theta)$的环绕数是多少？
:::

::: exercise exr:vbd-tt2 {level=2}
设$T^2$是环面@eq:smf-torus，其中$0 < b < a$。

1. 证明$\mathbf{x}_u$和$\mathbf{x}_v$作为$T^2$上的向量场是良定义且光滑的，尽管角度$u$和$v$只在模$2\pi$的意义下确定。
2. 证明它们构成每个切平面的一组基，因此$T^2$是可平行化的。
3. 证明环面 $T^n = S^1 \times \dots \times S^1$ 是可平行化的。
:::

::: exercise exr:vbd-tm-cocycle {level=2}
设$(U_\alpha, \varphi_\alpha)$是$M$的一个图册中的坐标卡，$g_{\alpha\beta}(p)$是$\varphi_\alpha \circ \varphi_\beta^{-1}$在$\varphi_\beta(p)$处的雅可比矩阵，如@ex:vbd-tangent-transition所示。

1. 用链式法则证明这些矩阵的@eq:vbd-cocycle，不使用@thm:vbd-cocycle。
2. 证明$h_{\alpha\beta} = (g_{\alpha\beta}^{-1})^{\mathsf T}$也是一个上循环。
3. 证明$\det g_{\alpha\beta}$是$1 \times 1$矩阵的上循环。在$S^2$的两个球极投影坐标卡中计算它，并证明它在整个重叠区域上为负。
:::

::: exercise exr:vbd-tautological-rp1 {level=2}
在@eq:vbd-tautological-transition中取$n = 1$。

1. 描述$\mathbb{R}P^1$的两个坐标卡$U_1$和$U_2$，并证明$U_1 \cap U_2$有两个连通分支。
2. 证明$g_{12} = x^1/x^2$在一个连通分支上为正，在另一个连通分支上为负。
3. 通过@prop:vbd-tautological-mobius的微分同胚$h$与@eq:vbd-mobius-cocycle比较。$A$对应哪个连通分支，$B$又对应哪个？
:::

::: exercise exr:vbd-pullback-double {level=2}
设$f \colon S^1 \to S^1$为$f(z) = z^2$。写出$q = (\cos s, \sin s)$。

1. 利用@eq:vbd-mobius-operations，证明$\sigma(q) = (q, [2s, 1])$是$f^*E_1$的一个良定义的截面。
2. 推出$f^*E_1$是平凡的。
3. 对$f(z) = z^3$，$f^*E_1$平凡吗？用@thm:vbd-line-bundles-circle的符号积或一个截面来回答。
:::

::: exercise exr:vbd-normal-level-set {level=2}
设$F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$光滑，$c$是它的正则值，且$M = F^{-1}(c)$。

1. 证明梯度$\nabla F^1, \dots, \nabla F^{n - m}$构成$NM$的一个整体标架，因此$NM$是平凡的。
2. 给出$S^{n-1} \subseteq \mathbb{R}^n$的标架，以及环面$(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$的标架。
3. 设$\mathbf{N}(t)$是莫比乌斯曲面@eq:vbd-mobius-surface在$(t, 0)$处的单位法向量$\mathbf{x}_t \times \mathbf{x}_s / \lvert \mathbf{x}_t \times \mathbf{x}_s \rvert$。证明$\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$，并推出这个曲面不是函数$\mathbb{R}^3 \to \mathbb{R}$的正则水平集。
:::

::: exercise exr:vbd-tsn-sum {level=2}
证明$TS^n \oplus \varepsilon^1 \to S^n \times \mathbb{R}^{n+1}$、$(p, v, c) \mapsto (p, v + cp)$是同构。推得$TS^n \oplus NS^n$是平凡的，并且对每个$n$，$TS^n$是稳定平凡的。对于哪些$n$，你知道$TS^n$本身是平凡的？
:::

::: exercise exr:vbd-ts3-quaternion {level=3}
在$S^3$上设$Y_1(q) = qi$、$Y_2(q) = qj$、$Y_3(q) = qk$，采用右乘。

1. 将$Y_1, Y_2, Y_3$用坐标表示，并证明它们是$TS^3$的一个全局框架。
2. 证明$Y_m(q) = \sum_l A_{lm}(q) X_l(q)$，其中$X_l$是@eq:vbd-s3-frame中的向量场，$A(q)$是映射$v \mapsto qv\bar{q}$在虚四元数上、以$i, j, k$为基的矩阵表示。
3. 对$q = \cos\alpha + i\sin\alpha$计算$A(q)$，并证明它是旋转。绕哪个轴旋转，旋转多大角度？
:::

::: exercise exr:vbd-tube-curve {level=3}
设$\mathbf{c} \colon \mathbb{R} \to \mathbb{R}^3$是一条单位速度且周期为$L$的光滑曲线，其像集$C$是一个嵌入的圆。设$T = \mathbf{c}'$。

1. 设$U$满足$U' = -(U \cdot T')\,T$，其中$U(0) \perp T(0)$且$\lvert U(0) \rvert = 1$。证明对所有$t$，$U(t) \perp T(t)$且$\lvert U(t) \rvert = 1$，并且$W = T \times U$满足$W' = -(W \cdot T')\,T$。
2. 证明对于某个角$\alpha$成立$U(L) = \cos\alpha \, U(0) + \sin\alpha \, W(0)$。
3. 设 $V(t) = \cos(\alpha t/L)\,U(t) - \sin(\alpha t/L)\,W(t)$。证明 $V(L) = V(0)$，并推得 $V$ 和 $T \times V$ 构成 $NC$ 的全局框架。
4. 由@thm:vbd-tubular可推得，围绕$C$的细管与$S^1 \times D^2$微分同胚。
:::

::: exercise exr:vbd-line-bundles {level=3}
1. 设$L$是流形$M$上的一个线丛，其局部平凡化之间的过渡函数均为正数。证明$L$是平凡的，可借助与@thm:vbd-line-bundles-circle证明中相同的分区单位法。
2. 推出：对每个流形上的每个线丛$L$，$L \otimes L$都是平凡的。
3. 证明$s_1[t] = [t, (\cos\tfrac{t}{2}, \sin\tfrac{t}{2})]$和$s_2[t] = [t, (-\sin\tfrac{t}{2}, \cos\tfrac{t}{2})]$是$E_1 \oplus E_1$的良定义截面，其中$[t, (v, w)] = [t + 2\pi, (-v, -w)]$。推出$E_1 \oplus E_1$是平凡的，而$E_1$不是。
:::

::: exercise exr:vbd-clutching-ts2 {level=3}
把$S^2$的坐标卡$\varphi_S$换成$\bar\varphi_S = \rho \circ \varphi_S$，其中$\rho(u^1, u^2) = (u^1, -u^2)$。

1. 证明$TS^2$在$\varphi_N$与$\bar\varphi_S$两张图之间的粘合函数为$\rho \, c_{TS^2}(\theta)$，且此函数是角度为$\pi - 2\theta$的旋转。
2. 推得其环绕数为$-2$，行列式为$1$。
3. 解释符号的变化。证明对固定反射$B$，有$w(BA) = -w(A)$和$w(AB) = w(A)$。
4. 用复数表示，$\bar\varphi_S \circ \varphi_N^{-1}(u) = 1/u$。把粘合函数看成在圆周$\lvert u \rvert = 1$上乘以$1/u$的复导数。
:::

::: exercise exr:vbd-steenrod {level=4 source=steenrod1951}
阅读Steenrod《纤维丛的拓扑》[@steenrod1951]第一部分的前几节，内容涉及坐标丛，以及第二部分中关于球面丛的一节。Steenrod如何书写坐标变换$g_{ji}$？他对这些变换提出了哪些条件？将它们与@eq:vbd-cocycle比较。他如何由给定的坐标变换构造一个丛？他定义的$S^n$上丛的特征映射是什么？它与@def:vbd-clutching的粘合函数有何关系？
:::

::: exercise exr:vbd-milnorstasheff {level=4 source=milnorstasheff1974}
阅读米尔诺与斯塔谢夫《特征类》[@milnorstasheff1974]第2节和第3节。他们首先给出了哪些向量丛的例子？他们如何证明$\mathbb{R}P^n$上的典范线丛不是平凡的？这个证明与@prop:vbd-tautological-nontrivial的证明相比如何？他们如何通过笛卡尔积和拉回定义惠特尼和？为什么这与@def:vbd-whitney-sum一致？
:::

::: exercise exr:vbd-compute {level=2 compute=true}
程序包`examples/G4/bundle`包含`Transition`、`CocycleDefect`、`Mul`、`Winding`、`TS2Clutching`和`Rotation`。

1. 对$n = 3, 4, 5, 8$和$100$运行`Winding(TS2Clutching(1), n)`。结合角度真实的步长$4\pi/n$，解释每个输出。为什么$n = 4$是一个临界情形？
2. 利用`Mul`，计算@exr:vbd-clutching-ts2在`Winding`处的粘合函数的环绕数。
3. 写出循环 $\theta \mapsto R_1(\theta) \, \operatorname{diag}(1, -1) \, R_1(\theta)^{-1}$。`Winding`返回什么，为什么？
:::

::: exercise exr:vbd-lean {level=2 lean=true}
在 Mathlib 中，`Bundle.Trivial B F`是乘积丛$B \times F$，视为一个以$B$为底空间、纤维为$F$的丛。类`VectorBundle ℝ F E`说明一个纤维位于赋范空间$F$的丛`E`是一个拓扑向量丛。证明乘积丛是一个向量丛。

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) := by
  sorry
```
:::

::: lean exr:vbd-lean
:::
