---
title: 练习
---

::: exercise exr:boch-divergence {level=1}
设 $\omega$为一个 $1$-形式且 $X = \omega^\sharp$。证明 $\delta\omega = -\operatorname{div} X$，并在局部坐标系中写出 $\delta\omega$。
:::

::: exercise exr:boch-circle-sphere {level=1}
求$S^1 \times S^2$上带有乘积度量的全部调和$1$-形式。不要用霍奇定理。
:::

::: exercise exr:boch-sphere-radius {level=1}
求$\operatorname{Ric}$，即球面$S^n(r)$($n \ge 2$)上的@thm:boch-lichnerowicz与$\lambda_1$的界。
:::

::: exercise exr:boch-flat-killing {level=1}
求平直环面$\mathbb{R}^n/\Lambda$的全部基灵向量场。在哪些$n$下，@prop:boch-killing-number的界取到等号？
:::

::: exercise exr:boch-star {level=2}
设$M$有定向。用@eq:boch-star证明$\star\Delta_H = \Delta_H\star$。所以调和形式的星算子仍是调和的。由此可知$\mathcal{H}^k(M)$的维数有什么结论？
:::

::: exercise exr:boch-product-tori {level=2}
设$S$和$T$是平坦环面。证明$S \times T$上的每个调和$k$-形式都可写成$\alpha \wedge \beta$之和，其中$\alpha$在$S$上调和的，$\beta$在$T$上调和的。用$S$和$T$的贝蒂数表示$b_k(S \times T)$。
:::

::: exercise exr:boch-normal {level=2}
用坐标证明@cor:boch-functions，在$p$处有$g_{ij} = \delta_{ij}$和$\partial_l g_{ij} = 0$，例如用正规坐标。
:::

::: exercise exr:boch-bi-invariant {level=2}
设$G$是一个带有双不变度量的紧致李群。若一个微分形式在左平移和右平移下保持不变，则称为双不变形式。证明每一个双不变形式都是调和的。使用映射$\nu(x) = x^{-1}$。
:::

::: exercise exr:boch-parallel {level=2}
证明任意黎曼流形上的平行形式都是调和的。求一个不平行、却是调和的$1$-形式，一次在$\mathbb{R}^2$上，一次在紧致曲面上。
:::

::: exercise exr:boch-low-dimension {level=3}
设$M$是紧致且连通的，具有$\operatorname{Ric} \ge 0$。

1. 设$b_1(M) = n - 1$，$n \ge 2$。证明$M$平坦且不可定向。$n = 2$时它是哪个曲面？对$n = 3$举一个例子。
2. 哪些曲面对应于$n = 2$和$b_1 = 0$？
3. 设 $n = 3$, $b_1 = 1$。证明 $M$是 $\mathbb{R} \times F$在映射 $(t, x) \mapsto (t + c, \varphi(x))$下的商空间，其中 $F$是紧致连通曲面，且 $K \ge 0$，$\varphi$是 $F$的一个等距变换。哪些 $F$会出现？若 $F$为圆型的 $S^2$或 $\mathbb{R}P^2$，哪些 $M$在微分同胚意义下出现？
:::

::: exercise exr:boch-torus-group {level=3}
设$M$紧致连通，且$\operatorname{Ric} \le 0$。证明$\operatorname{Iso}(M)$的恒等分支是维数不超过$n$的环面。
:::

::: exercise exr:boch-gradient-sum {level=3}
设$f$是紧连通曲面$M$上的特征函数，且满足$\lambda > 0$，令$C = |\nabla f|^2 + f^2$。

1. 证明单位球面$S^2$的第一特征函数使$C$为常数。
2. 设$C$为常数。在$\nabla f \ne 0$时计算$\operatorname{Hess} f$，并用@eq:boch-functions证明$\lambda = 2$且$K = 1$，或者$\lambda = 1$且$K = 0$。
3. 由此推出：椭球面满足$c \ne 1$时，$C$不是常数。
:::

::: exercise exr:boch-dual-lattice {level=3}
设 $T = \mathbb{R}^n/\Lambda$，设 $\Lambda^*$为所有满足 $\xi$且对任意 $x \in \Lambda$有 $\langle \xi, x \rangle \in \mathbb{Z}$的对偶格点。证明 $-\Delta$的特征值是满足 $4\pi^2|\xi|^2$且具有 $\xi \in \Lambda^*$的数。因此 $\lambda_1 = 4\pi^2 \min_{\xi \ne 0} |\xi|^2$。证明对于 $n \ge 2$，对所有满足 $\operatorname{Ric} \ge 0$且体积为 $1$的 $M$，$\lambda_1$没有正的下界。
:::

::: exercise exr:boch-einstein-three {level=3}
设$M$是$3$维紧致流形，且$\operatorname{Ric} = 2g$。设$\omega$是$1$-形式，满足$\delta\omega = 0$和$X = \omega^\sharp$。

1. 证明$\frac12 \int_M |\mathcal{L}_X g|^2 \, dV_g = (\Delta_H\omega, \omega) - 2\int_M \operatorname{Ric}(X, X) \, dV_g$，其中对称形式的范数是按所有指标对求和的。
2. 由此推出：$\Delta_H\omega = 4\omega$当且仅当$X$是基灵场。
3. 这些形式在单位球面$S^3$上构成的空间有多大？
:::

::: exercise exr:boch-maximum {level=4 source=bochner1946}
博赫纳的论文研究向量场与里奇曲率。这里是符号严格时的证明，用最大值代替积分。设$M$紧致。

1. 设处处有$\operatorname{Ric} > 0$，设$X$是满足$\operatorname{div} X = 0$的场，且其$\nabla X$对称。在最大值处研究$|X|^2$，并证明$X = 0$。
2. 设处处有$\operatorname{Ric} < 0$，设$\nabla X$为斜对称。证明$X = 0$。
3. 这一论证没有给出@thm:boch-bochner和@thm:boch-killing的哪些情形？然后阅读论文，把它的场和证明与这些进行比较。
:::

::: exercise exr:boch-lowest {level=4 source=petersenwink2021}
设$M$紧致连通，$1 \le k \le \frac{n}{2}$。设$\rho_1 \le \rho_2 \le \dots$是$\hat{R}$在某点处的特征值（计重数）。这是 Petersen 与 Wink 的定理：若每一点都有$\rho_1 + \dots + \rho_{n-k} > 0$，则$b_k(M) = 0$。

1. 设$\Xi \in \Lambda^2 T_pM$，且$|\Xi| = 1$。证明：对每个$k$-形式$\omega$，都有$|\Xi\omega|^2 \le k|\omega|^2$。使用使$\Xi = \sum \mu_j \, e_{2j-1} \wedge e_{2j}$成立的正交基。
2. 证明 $\langle \mathcal{R}(\omega), \omega \rangle \ge k(\rho_1 + \dots + \rho_{n-k}) |\omega|^2$，并证明该定理。
3. 检验关于$\mathbb{C}P^2$的定理对$k = 1$和$k = 2$是否成立。
:::

::: exercise exr:boch-spheroids {level=2 compute=true}
1. 计算$\lambda_1$和$nk$，对应形状为$c = 0.5$、$1$和$2$的椭球体，然后计算$c = 0.9$和$1.1$的情况。在哪个频率下达到$\lambda_1$？
2. 计算$\lambda_1$，其中$c = 0.2$、$0.1$和$0.05$。椭球面变成一个带两面的平圆盘。与$3.38996$比较，即在单位圆盘上、边界处法向导数为$0$的函数的最小正特征值。
:::

::: exercise exr:boch-lean {level=2 lean=true}
在 Lean 中证明步骤 @prop:boch-shortest：一个与 $e$正交的向量 $h$的长度不超过 $h + e$。

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  sorry
```
:::
