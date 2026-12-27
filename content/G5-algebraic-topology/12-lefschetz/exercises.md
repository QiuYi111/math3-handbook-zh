---
title: 练习
---

::: exercise exr:lef-sphere-identity {level=1}
设 $n \ge 1$。

1. 计算$S^n$的$L(\mathrm{id})$，并验证它等于$\chi(S^n)$。
2. 计算$L(\mathrm{id})$对$\mathbb{R}P^n$和$\mathbb{C}P^n$的值。
3. 解释$S^n$为何有不动点，即使$L(\mathrm{id}) = 0$。
:::

::: exercise exr:lef-antipodal {level=1}
设$a$为$S^n$的对径映射，$n \ge 1$。

1. 用@eq:lef-sphere计算$L(a)$，分别取$n$为偶数和$n$为奇数。
2. 对奇数$n$，直接证明$a$同伦于恒等映射，并与第1部分比较。
3. 设$r$为关于一个坐标的反射。计算$L(r)$以及$r$的不动点集。
:::

::: exercise exr:lef-power-map {level=1}
设$f_d(z) = z^d$在$S^1$上。

1. 用霍普夫迹公式计算$L(f_d)$，取一个使$f_d$成为胞腔映射的胞腔结构。
2. 找出一个胞腔结构，使$|d - 1|$个顶点位于$d \ge 2$的固定点处，并写出$f_d$在此结构上的矩阵。
3. 证明与$f_d$同伦的每个映射都有不动点，其中$d \neq 1$。
:::

::: exercise exr:lef-stars {level=1}
设$\mathcal{K}$是闭合三角形$\{ 0, 1, 2 \}$连同其所有面的复形。

1. 描述$\operatorname{St} 0$，并证明$\operatorname{St} 0 \cap \operatorname{St} 1 \cap \operatorname{St} 2$是开三角形。
2. 证明顶点映射 $0 \mapsto 0$、$1 \mapsto 0$、$2 \mapsto 1$是单纯映射 $\mathcal{K} \to \mathcal{K}$，并描述其像。
3. 设$f$为单纯映射$0 \mapsto 1 \mapsto 2 \mapsto 0$。证明$|f|$有且仅有一个不动点。
:::

::: exercise exr:lef-rp2 {level=2}
本题用另一种方法证明$\mathbb{R}P^2$的不动点性质。

1. 设$f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$。用覆叠$p \colon S^2 \to \mathbb{R}P^2$和$\pi_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$证明$f p$可提升为映射$\tilde{f} \colon S^2 \to S^2$。
2. 由@prop:lef-sphere-degree，对某个$x$有$\tilde{f}(x) = \pm x$。推出$f$有不动点。
3. 证明每个$3 \times 3$实矩阵都有实特征向量，并由此推出对可逆矩阵诱导的映射的定理。
:::

::: exercise exr:lef-torus-matrix {level=2}
设$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$在$T^2$上。

1. 用@thm:lef-torus计算$L(f_A)$。
2. 列出 $f_A$ 的不动点。
3. 计算 $L(f_A^2)$ 和 $f_A^2$ 的不动点个数。
:::

::: exercise exr:lef-free-z3 {level=2}
设 $n \ge 1$。

1. 证明$\mathbb{Z}/3$在$S^{2n}$上没有自由作用，利用@prop:lef-free-action。
2. 用@prop:lef-free-action的第2部分证明，已知商空间是有限的CW复形。
3. 找出$\mathbb{Z}/3$在$S^1$和$S^3$上的自由作用，并计算生成元$g$对应的$L(g)$。
:::

::: exercise exr:lef-contractible {level=2}
设$X$是有限单纯复形的连通收缩核。

1. 每个映射$f \colon X \to X$若同伦于常值映射，则存在不动点。
2. 证明每个经可缩空间分解的映射$f \colon X \to X$都有不动点。
3. 设$f \colon S^n \to S^n$是一个不是满射的映射。证明$f$有一个不动点。
:::

::: exercise exr:lef-klein {level=2}
设$K$为克莱因瓶，即由词组$a b a b^{-1}$给出的正方形构成，且只有一个顶点。

1. 证明$L(f) = 1 - t$，其中映射$f$把$H_1(K; \mathbb{Q}) \cong \mathbb{Q}$乘以$t$。
2. 正方形上的映射$(x, y) \mapsto (x + \frac{1}{2}, y)$，其中$x$沿$a$，诱导出$K$上的映射。证明它没有不动点，并求出$t$。
3. 证明每个同伦于恒等映射的映射$f$都有$L(f) = 0$，并找出一个没有不动点的这样的映射。
:::

::: exercise exr:lef-surface-maps {level=2}
设$M_g$为闭的定向曲面，其亏格为$g \ge 1$（@prop:cell-surfaces），令$f \colon M_g \to M_g$将$H_2(M_g) \cong \mathbb{Z}$乘以$d$，并以矩阵$B$作用于$H_1(M_g) \cong \mathbb{Z}^{2g}$。

1. 证明 $L(f) = 1 - \operatorname{tr} B + d$。
2. 将$M_g$关于一条与之相交于$2g + 2$点的直线对称地放置在$\mathbb{R}^3$中，并令$f$为该直线上的$\pi$度旋转。已知$f$在$H_1(M_g)$上作用为$-1$，计算$L(f)$，并将其与不动点的个数进行比较。
3. 证明每个具有$B = I$和$d = 1$的映射，在$g \ge 2$时都有一个不动点。
:::

::: exercise exr:lef-degree-square {level=2}
使用三角形$\mathcal{S}$及其在第12.3节中的细分。

1. 证明：按模$3$定义的顶点映射$k \mapsto -k$，定义在$\operatorname{Sd} \mathcal{S}$上，其中$k$是角$\frac{k}{6}$的索引，它是$z \mapsto z^{-2}$的一个单纯逼近。
2. 依@eq:lef-degree-count计算次数。
3. 证明$z \mapsto z^3$对于$r = 3$存在单纯逼近$\operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$，但对于$r \le 2$不存在。
:::

::: exercise exr:lef-hopf-trace-proof {level=3}
本题在任意域$F$（代替$\mathbb{Q}$）上证明@lem:lef-chain-trace，并将其应用于模素数情形。

1. 在$C_k$中选取$B_k$的一组基，将其扩充为$Z_k$的一组基，再加入边界为$B_{k-1}$的所选基的向量。证明它们构成$C_k$的一组基，且$\varphi_k$在此基下的矩阵为块上三角矩阵，并找出三个对角块。由此推出@eq:lef-chain-trace在$F$上成立。
2. 设$f$是有限CW复形的一个胞腔映射，$p$为一个素数。在假设$H_k(X; \mathbb{Z}/p) \cong H_k(C^{\mathrm{CW}}(X) \otimes \mathbb{Z}/p)$成立的前提下，证明$\sum_k (-1)^k \operatorname{tr} f_*|_{H_k(X; \mathbb{Z}/p)} \equiv L(f)$模$p$。
3. 对$\mathbb{R}P^2$在$p = 2$时的恒等映射验证第2部分，其中三个群$H_k(\mathbb{R}P^2; \mathbb{Z}/2)$（$k \le 2$）均为$\mathbb{Z}/2$。
:::

::: exercise exr:lef-approximation-proof {level=3}
本题分步证明@thm:lef-simplicial-approximation。设$f \colon |\mathcal{K}| \to |\mathcal{L}|$为一个映射。

1. 证明$x \mapsto x_v$在$|\mathcal{K}|$上连续，因此$\operatorname{St} v$是开集，且$\operatorname{St} v$的闭包是包含$v$的所有闭单纯形的并集。
2. 证明：对于$\mathcal{L}$的顶点$w$，集合$f^{-1}(\operatorname{St} w)$构成$|\mathcal{K}|$的一个开覆盖，其勒贝格数为$\delta > 0$。证明$|\mathcal{K}|$的任意直径小于$\delta$的子集都包含在该覆盖的某个集合中。
3. 利用@lem:exc-diameter找出一个$r$，使$\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$成立，并证明每个更大的$r$也成立。
4. 对于这样的$r$，证明$\operatorname{Sd}^r \mathcal{K}$的每一个开星$\operatorname{St} v$都包含在球$B(v, \delta)$中。推得存在一个顶点映射$g$满足$f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$，并用@lem:lef-approximation-close完成证明。
5. 证明：若$f$已经是单纯映射$g$的映射$|g|$，则$g$是$f$的单纯逼近，且$r = 0$。
6. 设$\mathcal{K}$为边$\{ 0, 1 \}$，将$|\mathcal{K}|$与$[0, 1]$通过$x = x_1$等同，并设$f(x) = 4 x (1 - x)$。求一个使$f$存在单纯逼近$\operatorname{Sd}^r \mathcal{K} \to \mathcal{K}$的最小$r$，并给出一个逼近。
:::

::: exercise exr:lef-torus-proof {level=3}
本题通过手算验证@thm:lef-torus。

1. 对于$n = 2$，证明$\sum_S (-1)^{|S|} \det A_{S S} = 1 - \operatorname{tr} A + \det A = \det(I - A)$。
2. 对于$n = 3$，写出对$8$集合$S$的求和，并与$\det(I - A)$对比验证$A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}$。
3. 若$\det(I - A) = 0$，则$f_A$有无穷多个不动点。
:::

::: exercise exr:lef-periodic-count {level=3}
设$A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$，其特征值为$\lambda$和$\lambda^{-1}$，设$N_n$为$f_A^n$的不动点个数。

1. 证明$N_n = \lambda^n + \lambda^{-n} - 2$，且$t_n = \operatorname{tr} A^n$满足$t_{n+1} = 3 t_n - t_{n-1}$，其中使用$t_0 = 2$和$t_1 = 3$。
2. 计算 $N_1, \ldots, N_6$。
3. 设$P_n$为周期为$n$的点的个数。证明$N_n = \sum_{d \mid n} P_d$，并计算$P_1, \ldots, P_6$。验证$n$整除$P_n$。
:::

::: exercise exr:lef-lefschetz1926 {level=4 source=lefschetz1926}
兰兰首先对流形证明了他的定理，方法是计算$f$的图像与$M \times M$中对角线的交点个数。

1. 设$f_d$是$S^1$上的映射，且$d \neq 1$。证明$f_d$的图像与$T^2$中的对角线恰好有$|d - 1|$个交点。
2. 在$H_1(T^2) \cong \mathbb{Z}^2$中，$f_d$的图具有类$(1, d)$，对角线具有类$(1, 1)$。它们的交点数，即如@fig:pdual-intersection-torus所示的带符号交叉数，为$\det \begin{pmatrix} 1 & 1 \\ d & 1 \end{pmatrix}$。证明其等于$L(f_d)$。
3. 证明@fig:lef-opening中的每一个交叉点具有相同的符号，并将其与第2部分联系起来。
:::

::: exercise exr:lef-hopf1929 {level=4 source=hopf1929}
霍普夫将该定理推广到所有有限复形，并证明具有$L(f) = 0$的映射通常可以移动而避开其不动点。

1. 设$f \colon \mathcal{K} \to \mathcal{K}$为一个单纯映射。证明$|f|$的每一个不动点都位于一个闭单纯形$|s|$中，且满足$f(s) = s$。
2. 对于$S^2$在赤道平面中的反射$r$，求一个同伦于$r$且无不动点的映射。
3. 证明：在$S^2$上，每个满足$L(f) = 0$的映射都同伦于一个无不动点的映射。利用霍普夫定理：两个次数相同的映射$S^n \to S^n$是同伦的。
:::

::: exercise exr:lef-compute {level=2 compute=true}
使用`examples/G5/lefschetz/lefschetz.go`中的函数`Number`、`HomologyTraces`、`TorusCount`和`TorusFixed`。

1. 利用$S^2$、$T^2$和$\mathbb{R}P^2$的胞腔复形，计算它们恒等映射的$L$，并比较`Number`与`HomologyTraces`。
2. 计算猫映射的$|\det(I - A^n)|$以及$n \le 20$，并将其与`TorusFixed`对$n \le 8$列出的点数进行核对。
3. 求所有元素在$\{ -2, \ldots, 2 \}$中的$2 \times 2$整数矩阵，使得$f_A$恰好有一个不动点。
:::

::: exercise exr:lef-lean-cat {level=2 lean=true}
对于猫映射，$\det(I - A) = -1$。用`Matrix.det_fin_two`和`simp`在Lean中证明此结论。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  sorry
```
:::
