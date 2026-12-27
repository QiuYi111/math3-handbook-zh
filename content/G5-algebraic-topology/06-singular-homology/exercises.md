---
title: 练习
---

::: exercise exr:shom-dd-triangle {level=1}
设$X$为$\{ 0, 1, 2 \}$的所有非空子集构成的有序单纯复形。

1. 写出$\partial [0, 1, 2]$和$\partial \partial [0, 1, 2]$的各项，并验证每个顶点都出现两次且符号相反。
2. 写出$\partial_1$和$\partial_2$中矩阵$D_1$和$D_2$在@ex:shom-triangle所给基下的表示，并验证$D_1 D_2 = 0$。
3. 求$X$的同调，并用@cor:shom-contractible解释答案。
:::

::: exercise exr:shom-three-points {level=1}
设$X = \{ p, q, r \}$带有离散拓扑。

1. 描述$X$的所有奇异$n$-单纯形，并证明$C(X)$是三个点的复形的直和。
2. 求出所有$n$对应的$H_n(X)$和$\tilde{H}_n(X)$。
3. 求 $H_0(\mathbb{Q})$，其中 $\mathbb{Q}$具有 $\mathbb{R}$的子空间拓扑。
:::

::: exercise exr:shom-triangle-boundary {level=1}
三角形的边界是一个圆。

1. 计算顶点为$0$、$1$、$2$，边为$[0, 1]$、$[0, 2]$、$[1, 2]$的复形的单纯同调，用@alg:shom-homology完成。
2. 计算具有一个顶点和一条边的圆的德尔塔复形的同调。
3. 计算具有顶点$u$、$w$，以及两条都从$u$到$w$的边的德尔塔复形的同调。在每种情形下，给出$H^\Delta_1$的一个生成元。
:::

::: exercise exr:shom-euler-count {level=1}
计算二十面体的$V - E + F$，以及被切成$6$个三角形、具有$6$个顶点的圆柱体$S^1 \times I$的值。利用$S^2$和$S^1$的 betti 数，以及@eq:shom-euler，解释这两个数值。
:::

::: exercise exr:shom-lean-triangle {level=1 lean=true}
在Lean中证明：对三角形边界$[0, 1, 2]$有$D_1 D_2 = 0$成立。矩阵`d1`的行是顶点$0$、$1$、$2$，列是边$[0, 1]$、$[0, 2]$、$[1, 2]$。第`d2`列是$\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$。

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  sorry
```
:::

::: exercise exr:shom-wedge {level=2}
给$S^1 \vee S^1$赋予德尔塔复形结构：一个顶点$v$，两条边$a$和$b$。

1. 计算其单纯同调。
2. 给它赋予顶点尽量少的单纯复形结构，再用@alg:shom-homology重新计算。
3. 使用 @cor:shom-h1-examples 验证 $H_1$。$\pi_1$ 中哪些元素位于希尔维茨同态的核中？
:::

::: exercise exr:shom-klein-again {level=2}
克莱因瓶也是带字$a a b b$的正方形（@prop:cw-klein-rp2表明它是$\mathbb{R}P^2 \# \mathbb{R}P^2$）。

1. 将正方形沿一条对角线切开，不能得到Δ复形：其中一个三角形的三条箭头围成了一个循环。改将正方形沿两条对角线切成四个三角形，在中心增加一个新顶点，并把中心放在每个三角形顶点顺序的最后。
2. 计算其单纯同调，并与@prop:shom-klein比较。
3. 找出一个属于阶为$2$的类的$1$-循环，并在正方形上画出它。
:::

::: exercise exr:shom-chain-homotopic {level=2}
设$C$和$D$为链复形。

1. 证明链同伦是链映射$C \to D$之间的等价关系。
2. 证明：若$f \simeq f'$，由$s$给出链同伦，且$g \colon D \to E$是链映射，则$g f \simeq g f'$，由$g s$给出链同伦。
3. 设$C$在次数$1$和$0$处分别为$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$中的链复形。证明$C$的恒等映射与$0$不链同伦，尽管它们在$H_1(C) = 0$上诱导相同的映射。它们在$H_0(C)$上分别诱导什么映射？
:::

::: exercise exr:shom-reduced-point {level=2}
1. 写出一个点的增广链复形，并直接证明它是恰当的。
2. 证明：$\tilde{H}_n(X) = 0$对所有$n$成立当且仅当$X$是路径连通的且$H_n(X) = 0$对所有$n \ge 1$成立。
3. 设$x_0 \in X$。证明$\tilde{H}_n(X)$同构于商复形$C(X) / C(\{ x_0 \})$的同调。使用常值映射$X \to \{ x_0 \}$，它也是一个收缩映射。
:::

::: exercise exr:shom-mobius {level=2}
莫比乌斯带是将正方形$[0, 1]^2$按$(0, t) \sim (1, 1 - t)$粘合得到的。

1. 将其切成两个三角形，并赋予其Δ复形结构。
2. 计算其单纯同调。
3. 与@thm:shom-homotopy-invariance和@cor:shom-h1-examples给出的$S^1$的同调比较。沿带状区域边界的哪一条$1$-循环同调于一个生成元的两倍？
:::

::: exercise exr:shom-dunce-hat {level=2}
笨蛋帽是把三角形按单词$a a a^{-1}$粘合三条边得到的。

1. 将三角形切割成若干个小三角形，使其构成一个三角复形。尽可能使用最少的切割。
2. 计算其单纯同调。
3. 利用@thm:shom-hurewicz和@prop:cw-presentation检验$H_1$。笨蛋帽是可缩的。这与你的答案一致吗？
:::

::: exercise exr:shom-compute-snf {level=2 compute=true}
使用函数`Boundary`、`SNF`和`Homology`的`examples/G5/homology/homology.go`。

1. 计算@fig:cw-triangulation中$7$个顶点的环面的同调，@sec:shom-simplicial中$6$个顶点的射影平面的同调，以及$4$-单纯形的边界的同调。
2. 打印每个边界矩阵的不变因子，并在每种情况下验证@eq:shom-euler。
3. 从$7$个顶点的环面中移除一个三角形，并重新计算。解释为何$b_2$降至$0$，而$b_1$保持为$2$。
:::

::: exercise exr:shom-prism-proof {level=3}
本题通过低次数的棱柱检验@thm:shom-homotopy-invariance。

1. 对于$n = 1$，将$P \sigma$写成两个奇异的$2$-单形，并列出它们边界中的六条边及其符号。验证$\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$。
2. 对于$n = 2$，将$P \sigma$写成三个奇异的$3$-单形，并验证同一等式。在@fig:shom-prism上画出十二个面。
3. 由第1部分和第2部分推导出$H_1$的@thm:shom-homotopy-invariance，无需@prop:shom-prism。
:::

::: exercise exr:shom-hurewicz-proof {level=3}
设$X$是路径连通的，且$\Phi$和$\gamma_x$与@thm:shom-hurewicz的证明中的内容相同。

1. 证明$\Phi$限制在$Z_1(X)$上诱导出一个同态$\bar{\Phi} \colon H_1(X) \to \pi_1(X, x_0)^{\mathrm{ab}}$。
2. 证明$\bar{\Phi} \circ \bar{h}$是恒等映射，其中$\bar{h}$是$h$在交换化上诱导的映射。
3. 通过证明$h$是满射的计算，可验证$\bar{h} \circ \bar{\Phi}$是恒等式。
4. 证明$\bar{\Phi}$与路径$\gamma_x$的选择无关。
:::

::: exercise exr:shom-torus-ranks {level=3}
设$X$为@fig:cw-triangulation中$7$个顶点的环面，三角形$\{ i, i+1, i+3 \}$和$\{ i, i+2, i+3 \}$模$7$。

1. 证明$r_1 = 6$，因为$1$-骨架是一个连通图，包含$7$个顶点。
2. 证明$2$-循环构成一个秩为$1$的群：若一个$2$-循环在某个三角形上的系数为$m$，则它在相邻三角形上的系数为$\pm m$。因此得$r_2 = 13$。
3. 推导$b_1 = 2$，并利用@thm:shom-simplicial-singular和@cor:shom-h1-examples证明$H_1$无挠。
:::

::: exercise exr:shom-genus-two {level=3}
曲面$M_2$是带有词$a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$的八边形。

1. 将八边形从一个顶点引出对角线，分割成$6$个三角形。证明所得图形，具有一个顶点，$9$条边和$6$个三角形，是按每个三角形顶点的适当顺序构成的德尔塔复形。
2. 计算其单纯同调。
3. 验证$\chi = -2$，并与@sec:shom-comparison的表格进行比较。
:::

::: exercise exr:shom-poincare1900 {level=4 source=poincare1900}
庞加莱[@poincare1900]通过模素数的关联矩阵计算贝蒂数，并在模不同素数的计数结果不一致时找出挠系数。设$C$为链复形，且$C_n = \mathbb{Z}^{c_n}$，设$p$为素数。将边界矩阵模$p$化简，令$b_n^{(p)}$为$\mathbb{Z}/p$上同调的维数。

1. 证明$b_n^{(p)} = b_n + t_n(p) + t_{n-1}(p)$，其中$t_n(p)$是$H_n(C)$的可被$p$整除的挠系数的个数。
2. 求$\mathbb{R}P^2$和克莱因瓶的$b_n^{(2)}$与$b_n^{(3)}$。
3. 证明对每个素数$p$，$\sum_n (-1)^n b_n^{(p)} = \sum_n (-1)^n b_n$成立。
4. 射影平面和一个点在$\mathbb{Q}$上有相同的贝蒂数。哪个素数能区分它们？
:::

::: exercise exr:shom-noether1925 {level=4 source=noether1925}
诺特[@noether1925]指出，贝蒂数和挠系数是群的同调不变量，而群携带的信息比这些数更多。下面给出这种额外信息的三个例子。

1. 证明$S^1$的映射$z \mapsto z^2$在$H_1(S^1) \cong \mathbb{Z}$上诱导出乘以$2$的映射。两个圆的贝蒂数能看出这个映射吗？
2. 设$i \colon S^1 \to T^2$为圆$a$到@fig:shom-torus-delta的包含映射，$q \colon T^2 \to S^1$为投影到圆$a$的映射。计算$i_*$和$q_*$在$H_1$上的值。
3. 设$f \colon K \to S^1$为映射。证明$f_*$在$H_1(K)$的挠部分上是$0$。利用克莱因瓶的圆丛结构，证明存在映射$K \to S^1$，使$f_*$是满射。
4. 解释为什么像$H_1(X) \cong \pi_1(X, x_0)^{\mathrm{ab}}$这样的命题不能仅用贝蒂数和挠系数来表达。
:::
