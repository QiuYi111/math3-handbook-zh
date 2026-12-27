---
title: Fredholm算子
---

设$A$为自伴算子，设$D_A$为$D(A)$配以图范数$\lVert x \rVert_A = (\lVert x \rVert^2 + \lVert A x \rVert^2)^{1/2}$所得的空间。由@prop:ubd-closed-graph-norm知它是希尔伯特空间，且$A - \lambda$是从$D_A$到$\mathcal{H}$的有界算子。于是，巴拿赫空间之间的Fredholm算子（@def:fred-operator）就能在不使用谱定理的情况下描述本质谱。

::: proposition prop:essp-fredholm (本质谱与Fredholm算子)
设$A$为自伴算子，$\lambda \in \mathbb{R}$。则$\lambda \notin \sigma_{ess}(A)$当且仅当$A - \lambda \colon D_A \to \mathcal{H}$是Fredholm算子。此时其指标（@def:fred-index）为$0$。
:::

证明是@exr:essp-fredholm。若$\lambda \in \sigma_d(A)$，则核是$\operatorname{ran} E(\{\lambda\})$，值域是它的正交补。反之，值域闭会给出$\lVert (A - \lambda) x \rVert \ge \delta \lVert x \rVert$，对所有与有限维核正交的$D(A)$中的向量成立；而奇异韦伊序列会违反这个界。指标为$0$，因为对自伴算子和实数$\lambda$有$\operatorname{ran}(A - \lambda)^\perp = \ker(A - \lambda)$。

该命题给出了@thm:essp-weyl第2部分的第二个证明。设$B$相对于$A$是相对紧的，$C = A + B$在$D(A)$上自伴。

1. $B \colon D_A \to \mathcal{H}$是紧算子，因为$B = B (A - i)^{-1} \cdot (A - i)$，且$A - i \colon D_A \to \mathcal{H}$有界。
2. $A$与$C$的图范数在$D(A)$上等价。由第1步知从$D_A$到$D_C$的恒等映射有界，因为$\lVert C x \rVert \le \lVert A x \rVert + \lVert B x \rVert$；它是希尔伯特空间之间的双射，所以其逆有界，由@thm:omap-bounded-inverse得到。
3. 对实数$\lambda$，把$C - \lambda = (A - \lambda) + B$看作从$D_A$到$\mathcal{H}$的算子。若$A - \lambda$是Fredholm算子，则由@thm:fred-index-stable知$C - \lambda$也是Fredholm算子，且指标相同。由第2步，这就是$C - \lambda$作为从$D_C$到$\mathcal{H}$的算子的Fredholm性质。

所以$\lambda \notin \sigma_{ess}(A)$蕴含$\lambda \notin \sigma_{ess}(C)$，反过来用$A = C + (-B)$可得：因为$-B$相对于$C$是相对紧的，$-B (C - i)^{-1} = -B (A - i)^{-1} \cdot (A - i)(C - i)^{-1}$，且由第2步知$(A - i)(C - i)^{-1}$有界。

对非自伴算子，$A - \lambda$可以是Fredholm算子，且指标非零，本质谱又有多种定义并存。右移$S$在$\ell^2(\mathbb{N})$上是等距算子，所以对$|\lambda| < 1$，$S - \lambda$的核是$\{0\}$，而$\ker(S^* - \bar\lambda)$由$(1, \bar\lambda, \bar\lambda^2, \ldots)$张成。于是$S - \lambda$的指标为$-1$。对自伴算子，该命题表明这些定义一致。

::: check chk:essp-fredholm
1. 设$P$是正交投影，秩和余秩都无限。那么$P$是Fredholm算子吗？$P - \frac12$呢？
2. 在第2步中，为什么$D_C$是完备的？
:::
