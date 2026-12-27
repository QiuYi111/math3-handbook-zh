---
title: 练习
---

::: exercise exr:pou-flat-bump {level=1}
设$g$是@eq:pou-flat中的函数。证明$f(t) = g(t) \, g(1 - t)$在$\mathbb{R}$上光滑，并且恰好在$(0, 1)$上取正值。把$f(t)$写成关于$0 < t < 1$的一个指数形式，并求$f$的最大值。
:::

::: exercise exr:pou-line-partition {level=1}
用区间$U_k = (k - 1, k + 1)$（$k \in \mathbb{Z}$）覆盖$\mathbb{R}$。令$S(x) = h(2x + 1/2)$，其中$h$是@eq:pou-step中的阶梯函数。证明$\psi_k(x) = S(x - k + 1/2) - S(x - k - 1/2)$是关于这个覆盖的光滑单位分解。$\psi_k$在哪些点等于$1$？
:::

::: exercise exr:pou-cube-map {level=1}
设$F(z) = z^3$在单位圆$S^1 \subseteq \mathbb{C}$上。求值$w$的所有前像，并证明每个值都是正则的。$\deg_2 F$和@sec:pou-degree-mod-2的有符号个数是多少？对$G(z) = \bar{z}^3$回答相同的问题。
:::

::: exercise exr:pou-height-squared {level=1}
求$f(x, y, z) = z^2$在$S^2$上的临界点和临界值。描述$f^{-1}(c)$在$c < 0$、$c = 0$、$0 < c < 1$、$c = 1$和$c > 1$时的情形。其中哪些是光滑子流形？
:::

::: exercise exr:pou-graph-null {level=1}
证明连续函数$f \colon [0, 1] \to \mathbb{R}$的图像在$\mathbb{R}^2$中测度为零。由此推出，连续函数$\mathbb{R} \to \mathbb{R}$的图像测度也为零。
:::

::: exercise exr:pou-proper-maps {level=2}
下列映射中哪些是固有映射：$x \mapsto x^2$（从$\mathbb{R}$到$\mathbb{R}$）；$x \mapsto e^x$（从$\mathbb{R}$到$\mathbb{R}$）；$S^1$到$\mathbb{R}^2$的包含映射；从$\mathbb{R}^2$到$\mathbb{R}$的投影$(x, y) \mapsto x$？其中哪些到$\mathbb{R}$的映射是穷竭函数？
:::

::: exercise exr:pou-homotopy-relation {level=2}
证明“光滑同伦”是$M \to N$型光滑映射上的等价关系。为证传递性，把从$F$到$G$的光滑同伦与从$G$到$K$的光滑同伦接起来，先按@sec:pou-transversality的做法使两者在两端附近为常值。
:::

::: exercise exr:pou-veronese {level=2}
设$V \colon S^2 \to \mathbb{R}^6$为$V(x, y, z) = (x^2, y^2, z^2, xy, xz, yz)$。

1. 证明 $V(\mathbf{p}) = V(\mathbf{q})$ 当且仅当 $\mathbf{q} = \pm \mathbf{p}$。
2. 证明$dV_{\mathbf{p}}$是单射。提示：$V(\mathbf{p})$包含了矩阵$\mathbf{p} \mathbf{p}^{\mathsf T}$的元素，而当$\mathbf{v} \perp \mathbf{p}$时，$\mathbf{v} \mathbf{p}^{\mathsf T} + \mathbf{p} \mathbf{v}^{\mathsf T}$把$\mathbf{p}$映到$\mathbf{v}$。
3. 由此推出，$V$给出$\mathbb{R}P^2$到$\mathbb{R}^6$的一个光滑嵌入，其像位于一个超平面内。
:::

::: exercise exr:pou-degree-powers {level=2}
对$k \in \mathbb{Z}$，在$S^1$上定义$F_k(z) = z^k$。对每个$k$计算$\deg_2 F_k$。证明$F_2$不与恒等映射光滑同伦，且$F_3$不与常值映射光滑同伦。为什么$\deg_2$不能说明$F_3$与恒等映射不同伦？
:::

::: exercise exr:pou-torus-curves {level=2}
在环面$T^2 = S^1 \times S^1$上，令$Z = S^1 \times \{ 1 \}$；对$k \in \mathbb{Z}$，令$\gamma_k(t) = (e^{it}, e^{ikt})$。这是从$S^1 \to T^2$到$t$的映射。对哪些$k$有$\gamma_k \pitchfork Z$？在这种情况下，求$\gamma_k^{-1}(Z)$中的点数。
:::

::: exercise exr:pou-compute {level=2 compute=true}
包`examples/G4/whitney`包含三叶结$\gamma(t) = (\sin t + 2 \sin 2t, \ \cos t - 2 \cos 2t, \ -\sin 3t)$、它的单位切向量、函数`NearTangentFraction`和函数`Crossings`。

1. 运行`NearTangentFraction`，使用容差$0.1$、$0.05$和$0.025$。在切线方向上，夹角$\varepsilon$内形成一个宽度约为$2\varepsilon$的带状区域，该带状区域位于两条曲线$\pm \gamma'/\lVert \gamma' \rVert$之间，属于@fig:pou-whitney-projection。利用此信息来估算每条曲线的长度$L$。
2. 沿$200$个随机方向计算投影的交叉数。你看到的最小交叉数是多少？为什么没有任何方向能产生$0$？
3. 对@fig:pou-degree中图示的映射`Folded`使用`Count`，找出有$1$个原像和有$3$个原像的值。
:::

::: exercise exr:pou-lean {level=2 lean=true}
在 Mathlib 中，@prop:pou-cutoff给出的光滑 Urysohn 引理是`exists_contMDiffMap_zero_one_of_isClosed`。用它证明：对$\mathbb{R}$中不相交的闭集$s$和$t$，存在一个光滑函数，在$s$上取$0$，在$t$上取$1$，且取值在$[0, 1]$中。

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 := by
  sorry
```
:::

::: lean exr:pou-lean
:::

::: exercise exr:pou-sard-line {level=3}
直接证明$C^1$函数$f \colon \mathbb{R} \to \mathbb{R}$的 Sard 定理。设$C$为$[0, 1]$中的临界点集。给定$\varepsilon > 0$，利用$f'$在$[0, 1]$上的一致连续性，用总长度不超过$\varepsilon$的区间覆盖$f(C)$。
:::

::: exercise exr:pou-algebra {level=3}
设$p$是次数为$d \ge 1$的复多项式。通过$S^2$的球极投影坐标，$p$给出一个光滑映射$F \colon S^2 \to S^2$，满足$F(\infty) = \infty$。

1. 证明$F$仅有有限个临界点。
2. 证明$F$的正则值集是连通的，并且$F^{-1}(y)$中的点数在其上局部不变。
3. 由此推出$F$是满射，所以$p$有根。
:::

::: exercise exr:pou-perron {level=3}
设$K \subseteq \mathbb{R}^k$为紧致且凸的，且有内点。

1. 证明$K$同胚于$\bar{B}^k$，所用映射关于一个内点是径向的。由此推出每个连续映射$K \to K$都有不动点。
2. 设$A$是一个元素全为正的$n \times n$矩阵，且$\Delta = \{ \mathbf{x} \in \mathbb{R}^n : x_i \ge 0, \ \sum_i x_i = 1 \}$。把第1部分应用于$\Delta$上的$\mathbf{x} \mapsto A\mathbf{x} / \sum_i (A\mathbf{x})_i$，推出$A$有一个对应正特征值的特征向量，其分量全为正。
:::

::: exercise exr:pou-intersection-mod-2 {level=3}
设$M$为紧致的，$Z \subseteq N$为闭的嵌入子流形，且$\dim M + \dim Z = \dim N$。对于光滑映射$F \colon M \to N$满足$F \pitchfork Z$，令$I_2(F, Z)$为$F^{-1}(Z)$的点数对$2$取模。

1. 证明$F^{-1}(Z)$是有限的。
2. 依照@thm:pou-mod2-degree的证明，当$F$和$G$在光滑同伦下且均与$Z$横截相交时，可得$I_2(F, Z) = I_2(G, Z)$。
3. 利用曲线@exr:pou-torus-curves说明$\gamma_1$不能光滑同伦于常值映射$S^1 \to T^2$。
:::

::: exercise exr:pou-sard-paper {level=4 source=sard1942}
阅读萨德1942年的论文[@sard1942]。他研究的是哪一类映射？对映射$\mathbb{R}^m \to \mathbb{R}^n$假设了何种光滑性？请用自己的话陈述他的主要定理。关于属于类$C^r$且$r$太小的映射，他说了什么？他举了哪个例子来说明这一点？
:::

::: exercise exr:pou-brouwer-paper {level=4 source=brouwer1911}
阅读布劳威尔1911年关于流形映射的论文@brouwer1911。他如何定义映射的度数？适用于哪些映射？他证明了哪种不动点定理？他是如何利用度数来证明该定理的？将他的连续映射逼近方法与@thm:pou-brouwer中证明的方法进行比较。
:::
