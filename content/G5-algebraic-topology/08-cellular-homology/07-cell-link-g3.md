---
title: 链接：高斯-博内公式与庞加莱-霍夫定理
---

G3 通过对$\mathbb{R}^3$中光滑曲面的曲率和向量场，与欧拉示性数建立了联系。本节把它的三种用途与本章的度和细胞欧拉示性数对应起来。本卷其余部分不依赖于此。

## 曲率与胞腔 {#sec:cell-link-gauss-bonnet link=G3}

G3 对紧致曲面$S$的光滑三角剖分$\mathcal{T}$定义了$\chi(\mathcal{T}) = V - E + F$（@def:ggb-euler-characteristic）。@thm:ggb-gauss-bonnet给出了$\iint_S K \, dA = 2 \pi \chi(\mathcal{T})$，@thm:ggb-chi-invariant由此得出$\chi(\mathcal{T})$与三角剖分无关。正如第5章的链接部分所示，$\mathcal{T}$的顶点、开边和开三角形构成了$S$上一个 CW 结构的胞腔。因此$\chi(\mathcal{T})$就是@def:cell-euler意义下的$\chi(S)$。

@thm:cell-euler-invariance现在解决了G3留下的问题。数$\chi(S)$是$S$的贝蒂数的交错和，因此对同胚的曲面而言相同，甚至对同伦类型相同的曲面也相同。具有$\chi(S) = 2 - 2 g$的曲面总有$\iint_S K \, dA = 2 \pi (2 - 2 g)$，无论其光滑形状如何。第五章通过阿贝尔化的基本群得出了相同的结论。当前的论证在任意维度都成立，因为此时不存在这种简单形式的曲率积分。

## 索引和与毛球定理 {#sec:cell-link-poincare-hopf link=G3}

G3 把向量场$\mathbf{w}$的孤立零点$\mathbf{p}$的指标定义为绕数（@def:ggb-index）。在正向坐标卡中，该向量场给出从围绕$\mathbf{p}$的小圆到单位圆的映射$\mathbf{w}/|\mathbf{w}|$。由@sec:cell-degree中关于$n = 1$的说明，其绕数就是该映射在@def:cell-degree意义下的度。G3 的庞加莱-霍普夫定理（@thm:ggb-poincare-hopf）指出，这些指标之和为$\chi(S)$。

@fig:cell-hairy-ball中的向量场除了北极处的一个零点外别无零点，且其方向绕过该点转了两次。因此它的指标是$2 = \chi(S^2)$，这正是@thm:ggb-poincare-hopf所要求的。G3 由此对满足$\chi(S) \neq 0$的曲面上的光滑向量场推出毛球定理（@thm:ggb-hairy-ball）。@prop:cell-hairy-ball既不需要光滑性，也不要求零点孤立，但它只覆盖球面。对$S^2$两者结合：若$S^2$上的向量场零点孤立，则其指标和为$2$，因此必有零点。

霍普夫证明了任意维数的情形 [@hopf1927]。设$M$是 n 维紧致光滑流形$n$。零点的指标是$\mathbf{w}/|\mathbf{w}|$在小球面$S^{n-1}$上的度，而向量场的各指标之和为$\chi(M)$。@exr:cell-hopf1927验证了$S^n$上偶极子场的情形，它有一个指标为$1 + (-1)^n = \chi(S^n)$的零点。

## 旋转指数与高斯映射 {#sec:cell-link-rotation link=G3}

闭正则平面曲线$\boldsymbol{\gamma}$（位于$[a, b]$上，见@def:gpc-rotation-index）的旋转指数，是$\boldsymbol{\gamma}'$的一个角度函数的总变化量除以$2 \pi$。由@prop:gpc-winding-tangent，它等于$\boldsymbol{\gamma}'$绕$\mathbf{0}$的绕数。把$[a, b]$的两端粘合成圆。于是由@def:cell-degree以及$n = 1$处的说明，旋转指数就是映射$\boldsymbol{\gamma}' / |\boldsymbol{\gamma}'| \colon S^1 \to S^1$的度。切线转角定理（@thm:gpc-hopf）指出，对简单曲线这个度是$\pm 1$。八字形的度是$0$，并且它是一条切线映射同伦于常值映射的闭曲线。

再高一维，切线映射就变为高斯映射$\mathbf{N} \colon S \to S^2$，它是紧致定向曲面$S$到$\mathbb{R}^3$中的映射。霍普夫证明了它的度是$\chi(S)/2$[@hopf1926]。这里的度是用$H_2$的生成元计取的，而生成元由定向给出，见@def:cell-degree的第2部分。在满足$K \neq 0$的点处，映射$\mathbf{N}$是局部微分同胚，其局部度数是$K$的符号。除去一个零测度集，$S^2$中的点只有有限个原像，而@lem:cell-local-sum按这些符号对原像计数。把该计数在$S^2$上积分，得到
$$ \iint_S K \, dA = 4 \pi \deg \mathbf{N} , $$
而@thm:ggb-gauss-bonnet把它化成$\deg \mathbf{N} = \chi(S)/2 = 1 - g$。球面有$\deg \mathbf{N} = 1$，旋转环面有$\deg \mathbf{N} = 0$：其外侧一半以$K > 0$覆盖$S^2$一次，内侧一半以$K < 0$覆盖一次。零测度这一步用到萨德定理，本卷不证明它 [@milnor1965]。
