---
title: 练习
---

::: exercise exr:hcob-count {level=1}
设$W$是 h-配边，相对于$V$有$c_\lambda$个指标为$\lambda$的柄。

1. 证明 $\sum_\lambda (-1)^\lambda c_\lambda = 0$。
2. 设$\dim W = 6$，且所有指标都在$2$和$4$之间。$D_3$和$D_4$的秩分别是多少？
3. 设所有柄的指标都是$3$或$4$。关于$c_3$、$c_4$和$D_4$，你能得出什么结论？
:::

::: exercise exr:hcob-one-five {level=1}
两个$\lambda$-柄和两个$(\lambda+1)$-柄的矩阵为$D_{\lambda+1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$。

1. 哪些滑动能使它变为单位矩阵？
2. 按照@eq:hcob-basis的方式写出$P$和$P^{-1}$。
3. 假设还有一个索引为$\lambda + 2$的柄。它在$D_{\lambda+2}$中的列是什么？
:::

::: exercise exr:hcob-dimensions {level=1}
1. 设$P$为一个维度为$6$的流形，其中嵌入了两个维度为$r \leq s$的球面，具有$r + s = 6$。在哪些$r$和$s$下可以使用@thm:hcob-whitney-trick？需要满足什么基本群的条件？
2. 设$\dim W = 6$，$\lambda = 2$。水平$N_2$、3-柄的附着球面和2-柄的带球面各是什么维数的？
3. 对于$\dim W = 6$和$\lambda = 3$，哪一个假设在该技巧中失效了？
:::

::: exercise exr:hcob-cylinder-pair {level=1}
取环带$S^1 \times [0, 1]$，其中$V = S^1 \times 0$。画出一个分解，其中有一对指标为$0$和$1$的相消对，再画一个含有一对指标为$1$和$2$的相消对。在两个图中标出附着球面、带球面以及它们的公共点，并写出矩阵。
:::

::: exercise exr:hcob-three-slides {level=2}
1. 用三次滑动把$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$化为单位矩阵，每次滑动的符号分别取$\pm 1$中的一个。
2. 证明不存在一组滑动能使$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$变为单位矩阵。用滑动和一次定向改变来完成。
3. 第1部分中的滑动对$C_{\lambda+1}$的基$e_1$、$e_2$有什么作用？
:::

::: exercise exr:hcob-other-side {level=2}
设$W$为一个带$\partial W = V \sqcup V'$和$H_*(W, V) = 0$的紧致定向流形。

1. 用@thm:hndl-duality证明$H_*(W, V') = 0$。
2. 用柄分解的矩阵及其对偶矩阵来说明相同的情况。
3. 完成@prop:hcob-homology-form中条件2与条件3等价性的证明。
:::

::: exercise exr:hcob-contractible {level=2}
设$M$是紧致定向$n$维流形，$n \geq 2$，且它的同调群与一个点的同调群相同。

1. 证明$\partial M$非空。
2. 证明$\partial M$的同调群与$S^{n-1}$相同。
3. 设$n = 3$。证明$\partial M$的每个分支都是球面，并且只有一个分支。
:::

::: exercise exr:hcob-minus-disc {level=2}
设$\Sigma$是$n \geq 3$维同伦球面，$f \colon D^n \to \Sigma$是光滑嵌入。证明$M = \Sigma \setminus f(\operatorname{int} D^n)$是单连通的，且其同调群与一个点的同调群相同。
:::

::: exercise exr:hcob-linear-gluing {level=2}
沿边界用一个微分同胚$\varphi$将两个盘粘合在一起，该微分同胚作用于$S^{n-1}$。

1. 设$\varphi$是正交映射的限制。证明$D^n \cup_\varphi D^n$与$S^n$微分同胚。
2. 若$\varphi$是$D^n$上微分同胚的限制，则结论相同。
3. 设$\varphi$和$\psi$是$S^{n-1}$的微分同胚，且$\psi$同痕于恒等映射。证明$D^n \cup_{\varphi\psi} D^n \cong D^n \cup_\varphi D^n$。
:::

::: exercise exr:hcob-four-handles {level=3}
设$M$是一个具有$S^3 \times S^3$同调群的闭单连通6维流形。证明$M$有一个柄分解，包含索引为$0$、$3$、$3$和$6$的四个柄。

*提示* 取出两个圆盘。h-配边定理的证明对其消去的每个指标只用到一个同调群。
:::

::: exercise exr:hcob-slice-exterior {level=3}
设$\Delta \subset D^{n+3}$是$n + 1$维光滑盘，$n \geq 1$，它与$S^{n+2} = \partial D^{n+3}$横截相交，且交集恰为其边界$K \cong S^n$。设$X$是$D^{n+3}$中$\Delta$周围一个细开管道的补集，$Y = X \cap S^{n+2}$是该管道在$K$周围的补集。

1. 证明$X$的同调群与圆的相同。哪个圆生成$H_1(X)$？
2. 证明$Y$的同调群与圆相同，且$H_*(X, Y) = 0$。

*提示* 用切除公理计算$H_*(D^{n+3}, X)$。圆盘的法丛是平凡的。
:::

::: exercise exr:hcob-surface-curves {level=3}
设$F$为一个闭定向曲面，其亏格为$2$，$M \subset F$是一条将它分成两部分$F_1$和$F_2$的圆，这两部分的亏格分别为$1$。求一条圆$N \subset F$，它与$M$相交于两个符号相反的点，且$F$的任意同伦不会使$M$远离$N$。除维度外，缺少了白尼技巧中的哪一个假设？

*提示* 观察$N$在$H_1(F) = H_1(F_1) \oplus H_1(F_2)$中的同调类。
:::

::: exercise exr:hcob-schoenflies {level=3}
设$S \subset S^n$是微分同胚于$S^{n-1}$的光滑子流形，并且$n \geq 6$。证明$S$把$S^n$分成两部分，且每一部分的闭包都微分同胚于$D^n$。

*提示* 对两部分分别使用van Kampen定理和Mayer-Vietoris序列，然后@thm:hcob-disc。
:::

::: exercise exr:hcob-no-one-handles {level=3}
设$M$为一个维度为$n \geq 5$的闭单连通流形。

1. 证明$M$有一个柄分解，包含一个0-柄、一个$n$-柄，其余柄的指标都在$2$和$n - 2$之间。
2. 设$n = 5$。证明这个分解中2-柄与3-柄的个数相等，且$H_2(M)$是某个方阵的余核。
3. 反过来证明：若闭流形有像第1部分那样的分解，则它是单连通的。

*提示* 取出两个圆盘，并使用 @prop:hcob-index-0-1。
:::

::: exercise exr:hcob-with-boundary {level=4 source=kosinski1993}
h-配边的两端可以带有边界。设$W$是有角流形，其边界为$V \cup Q \cup V'$。这里$Q \cong \partial V \times [0, 1]$与$V$相交于$\partial V \times 0$，与$V'$相交于$\partial V' = \partial V \times 1$。设$W$、$V$、$V'$都是单连通的，且$H_*(W, V) = 0$、$\dim W \geq 6$。证明微分同胚$Q \cong \partial V \times [0, 1]$可以延拓为微分同胚$W \cong V \times [0, 1]$。通读本章的证明，说明哪些地方需要改动。边界$\partial V$一定连通吗？
:::

::: exercise exr:hcob-mazur {level=4 source=mazur1961}
设$K$是$S^1 \times S^2 = \partial(S^1 \times D^3)$中的圆周，且同伦于$S^1 \times \mathrm{pt}$。以某个标架沿$K$把一个2-柄粘到$S^1 \times D^3$上，所得流形记为$M$。

1. 证明$M$可缩，且$\partial M$的同调群与$S^3$相同。
2. 证明：对每种标架，若$K = S^1 \times \mathrm{pt}$，则$M \cong D^4$。
3. 马祖尔找到一个圆周$K$，使得$\pi_1(\partial M)$不平凡。读一读他的构造，并画出$K$。由此得出：$M$不同胚于$D^4$。
4. 证明：对每个$K$，$M \times [0, 1] \cong D^5$。
:::

::: exercise exr:hcob-random-matrices {level=2 compute=true}
取500个行列式为$1$的随机矩阵，大小从$2$到$8$。把每个大小为$c$的矩阵写成$6c$个随机初等矩阵$I \pm E_{ij}$的乘积。用@alg:hcob-reduce把它们化为单位矩阵，再用@alg:hcob-check检查这些列表。行数如何依赖于大小？计算过程中矩阵元会变得多大？
:::

::: exercise exr:hcob-lean-matrices {level=2 lean=true}
在Lean中证明两个初等矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$生成行列式为$1$的整数矩阵群$2 \times 2$。因此，滑块足以满足尺寸$2$的要求。Mathlib已知矩阵`S`和`T`能生成该群。

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  sorry

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  sorry
```
:::

## 谈谈它

- h-配边定理断言该流形是圆柱。但它没有说明哪些滑动能把它化出来。证明中的哪些步骤可以由计算机完成？哪些步骤需要矩阵之外的信息？
- 在 $3$ 维中，庞加莱猜想曾是困难情形；在高维中，它早在四十年前就已解决。向朋友解释：为什么维数更多反而能让问题更容易。
- “同调对单连通流形决定一切。”找出这句话成立时的准确表述，并给出一个反例，说明原句并不成立。

*项目* 读Milnor的讲义[@milnor1965b]第5至第9节。把他的步骤和本章的步骤列成表格对照。他在哪里用到梯度型场？我们在哪里用到附着映射？
