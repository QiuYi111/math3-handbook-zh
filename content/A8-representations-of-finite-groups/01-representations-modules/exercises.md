---
title: 练习
---

::: exercise exr:rgal-cyclic-shift {level=1}
让 $C_4 = \langle g \rangle$ 通过循环移位 $ge_i = e_{i+1}$ 作用于 $\mathbb{C}^4$，索引 $0, 1, 2, 3$ 模 $4$ 计算。

1. 写出$g$、$g^2$和$g^3$的矩阵及其迹。
2. 对于$\lambda$与$\lambda^4 = 1$，证明$u_\lambda = \sum_i \lambda^{-i}e_i$满足$gu_\lambda = \lambda u_\lambda$。
3. 推出$\mathbb{C}^4$是四个次数为$1$的子表示的直和。
:::

::: exercise exr:rgal-determinant {level=1}
设$\rho$是$G$的表示。证明$g \mapsto \det\rho(g)$是一维特征标。分别对三角形所在平面以及$S_n$在$k^n$上的置换表示，求出这个一维特征标。
:::

::: exercise exr:rgal-regular-c3 {level=1}
在基$1, g, g^2$下，写出$C_3 = \{1, g, g^2\}$的正则表示对应的三个矩阵。证明它与$C_3$在$\{1, 2, 3\}$上的置换表示等价，其中$g \mapsto (1\ 2\ 3)$。
:::

::: exercise exr:rgal-q8-check {level=1}
设$I_i$、$J$和$K$分别为$i$、$j$和$k$在@sec:rgal-examples中的矩阵。

1. 验证$I_i^2 = J^2 = K^2 = -I$、$I_iJ = K$和$JI_i = -K$。
2. 证明$\pm I, \pm I_i, \pm J, \pm K$是八个不同的矩阵，并且从$Q_8$出发的映射是一个忠实表示。
3. 证明它在$\mathbb{C}$上不可约。
:::

::: exercise exr:rgal-kernel-image {level=2}
设$f: V \to W$是交织映射，$U$是$V$的子表示。

1. 证明$g(v + U) = \rho(g)v + U$在$V/U$上是一个良定义的表示。
2. 证明$f$给出等价$V/\ker f \cong \operatorname{im} f$。
3. 若$V$和$W$不可约，证明$f$是$0$或是等价，不用模的语言。
:::

::: exercise exr:rgal-dual-tensor-hom {level=2}
设$V$和$W$的次数分别为$n$和$m$。

1. 证明$g$在$\operatorname{Hom}(V, W)$上的迹是$\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$。提示：使用矩阵的基$E_{ij}$。
2. 找出$V^{*} \otimes V$中的元素，使@prop:rgal-dual-tensor-hom的$\Phi$把它送到恒等映射，并证明它是不变的。
:::

::: exercise exr:rgal-linear-d4-q8 {level=2}
用@prop:rgal-linear-abelianization求出$D_4$和$Q_8$在$\mathbb{C}$上的所有线性特征。证明$D_4' = \{1, r^2\}$和$Q_8' = \{\pm 1\}$，并说明每个群有四个线性特征。
:::

::: exercise exr:rgal-standard-s4 {level=2}
证明$S_4$在$\mathbb{C}$上的标准表示$V_0$不可约。提示：对满足$w_i \ne w_j$的$w \in V_0$，计算$w - (i\ j)w$。这个论证对$S_n$也成立吗？
:::

::: exercise exr:rgal-tensor-square {level=2}
设$V$是域上的表示，该域满足$1 + 1 \ne 0$。

1. 证明$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$作为表示成立。
2. 证明$g$在$\mathrm{Sym}$上的迹为$\tfrac{1}{2}(\operatorname{tr}\rho(g)^2 + \operatorname{tr}\rho(g^2))$，并求其在$\mathrm{Alt}$上的迹。
3. 检查三角形平面的@sec:rgal-constructions中的迹。
:::

::: exercise exr:rgal-lift-s4 {level=2}
设$N$是$G$的正规子群。

1. 兰兰将表示从$G/N$映射到具有$N$为核的$G$的表示，并且该映射是双射，且保持不可约性。
2. 设$V$是三角形平面经$S_4 \to S_3$提升到$S_4$的像。求$V$在$(1\ 2)$、$(1\ 2\ 3)$、$(1\ 2)(3\ 4)$和$(1\ 2\ 3\ 4)$处的迹。$V$是忠实的吗？
:::

::: exercise exr:rgal-cube-diagonals {level=2 compute=true}
编写程序，用四分之一转$(x, y, z) \mapsto (-y, x, z)$和三分之一转$(x, y, z) \mapsto (z, x, y)$生成$24$种立方体旋转。对每种旋转，写出它在对角线$d_1, \dots, d_4$上的作用的$4 \times 4$置换矩阵。用@alg:rgal-check-rep检验这些矩阵构成一个表示，检验它们互不相同，并计算它们的迹。
:::

::: exercise exr:rgal-lean-inverse {level=2 lean=true}
Mathlib 用`Representation k G V`表示一个表示，即从`G`到`V`的线性映射的幺半群同态。用`map_mul`、`inv_mul_cancel`和`map_one`证明$\rho(g^{-1})\rho(g) = 1$。

```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  sorry
```
:::

::: lean exr:rgal-lean-inverse
:::

::: exercise exr:rgal-abelian-closed {level=3}
设$k$是一个任意特征的代数闭域。

1. 对$\dim V$归纳，证明有限维空间$V \ne 0$的可交换线性映射有公共特征向量。
2. 推导出：每一个有限阿贝尔群在$k$上的不可约表示的度数为$1$。
3. 证明$g \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$是$C_3$在$\mathbb{F}_2$上的次数为$2$的不可约表示。
:::

::: exercise exr:rgal-p-group {level=3}
设$G$为一个$p$-群，$k$为特征为$p$的域。设$V \ne 0$是$G$在$k$上的一个表示。

1. 设 $v \ne 0$，设 $W$为向量 $gv$的 $\mathbb{F}_p$-线性张成。证明 $W$是有限集且 $G$作用于该集上。
2. 使用 A3 和 @prop:act-fixed-points-mod-p，证明 $V^G \ne 0$。
3. 推导出$G$在$k$上的唯一不可约表示是平凡表示。
:::

::: exercise exr:rgal-faithful-cyclic {level=3}
证明：一个有限阿贝尔群若在$\mathbb{C}$上有一个忠实的不可约表示，则该群是循环群。哪些循环群具有这样的表示？
:::

::: exercise exr:rgal-klein-f2 {level=3}
设$C_2 \times C_2 = \langle a, b \rangle$，考虑其在$\mathbb{F}_2$上的次数为$2$的表示。

1. 证明$t \ne I$属于$\mathrm{GL}_2(\mathbb{F}_2)$且满足$t^2 = I$的元素是三个矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$、$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$和$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，且它们两两不交换。
2. 推得存在 $10$ 个同态 $C_2 \times C_2 \to \mathrm{GL}_2(\mathbb{F}_2)$。
3. 证明$9$个非平凡的同态中，每个都恰保持一条直线，这条直线没有不变补集，并且它们在等价意义下分成$3$类。
:::

::: exercise exr:rgal-schur1905 {level=4 source=schur1905}
舒尔为矩阵表述了他的引理。设$\rho$和$\sigma$是$G$在$\mathbb{C}$上的不可约矩阵表示，次数分别为$m$和$n$。

1. 设$P$是一个$n \times m$矩阵，对所有$g$都有$\sigma(g)P = P\rho(g)$。证明$P = 0$或$m = n$且$P$可逆，并证明当$\sigma = \rho$时$P = cI$。
2. 对任意$n \times m$矩阵$X$，证明$P = \sum_g \sigma(g)X\rho(g^{-1})$满足第1部分的条件。
3. 推导出：当$\rho$和$\sigma$不等价时，对所有$i, j, k, l$都有$\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl} = 0$；并且有$\sum_g \rho(g)_{ij}\rho(g^{-1})_{kl} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$。
:::

::: exercise exr:rgal-q8-real {level=4 source=serre1977}
设$Q_8$从左边乘以四元数$\mathbb{H} = \mathbb{R}^4$。

1. 证明这个实表示的度数为$4$，在$\mathbb{R}$上是不可约的。
2. 证明 intertwining maps $\mathbb{H} \to \mathbb{H}$ 是右乘法 $x \mapsto xq$，因此它们构成一个除环，且不是 $\mathbb{R}$。
3. 使用 A6、@prop:artw-rq8，列出 $Q_8$ 在 $\mathbb{R}$ 上的不可约表示。
:::
