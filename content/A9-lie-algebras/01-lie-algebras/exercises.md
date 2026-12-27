---
title: 练习
---

::: exercise exr:lalg-cross-basis {level=1}
对$(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$和$(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$上的叉积，计算雅可比恒等式的三项。说明为什么@prop:lalg-jacobi-basis使第一次检验就足够。
:::

::: exercise exr:lalg-b2-table {level=1}
在$\mathfrak{b}_2$中取基底$a = E_{11}$、$n = E_{12}$、$d = E_{22}$。

1. 写出对$u, v \in \{a, n, d\}$的所有括号$[u, v]$的完整表格。
2. 在基 $x_1 = a$、$x_2 = n$、$x_3 = d$下，列出非零的结构常数。
3. 求导出代数$[\mathfrak{b}_2, \mathfrak{b}_2]$和中心$Z(\mathfrak{b}_2)$。
:::

::: exercise exr:lalg-dimensions {level=1}
利用@prop:lalg-classical-dimensions求出$\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$在$n = 2$、$3$和$4$中的维数。验证$\mathfrak{so}_5$和$\mathfrak{sp}_4$的维数相同，$\mathfrak{so}_6$和$\mathfrak{sl}_4$的维数也相同。
:::

::: exercise exr:lalg-dual-module {level=1}
让$\mathfrak{gl}_n$通过矩阵乘法作用于$V = k^n$，并通过$(x\varphi)(v) = -\varphi(xv)$作用于$V^*$，如@prop:lalg-new-modules所述。

1. 证明$x$在$V^*$的对偶基下的矩阵是$-x^{\mathsf T}$。
2. 验证$x \mapsto -x^{\mathsf T}$是$\mathfrak{gl}_n \to \mathfrak{gl}_n$的同态，而当$k$的特征不等于$2$时，$x \mapsto x^{\mathsf T}$不是$n = 2$的同态。
:::

::: exercise exr:lalg-dim-two {level=2}
用导出代数给出@prop:lalg-dim-two的第二个证明。设维数为$2$的$L$不是阿贝尔的。

1. 证明$[L, L]$是一条直线$ky$。
2. 选取$x$，使$x, y$构成一组基。证明$[x, y] = cy$，其中$c \ne 0$。
3. 将$x$替换为一个倍数，得到$[x, y] = y$。
4. 利用$[L, L]$的维数再次证明$L$不与阿贝尔代数同构。
:::

::: exercise exr:lalg-so3-cross {level=2}
在@prop:lalg-so3-cross中由$\hat{\mathbf{v}} \mathbf{u} = \mathbf{v} \times \mathbf{u}$和@eq:lalg-cross-jacobi给出$\widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}]$的第二个证明。证明这两个矩阵都将每个$\mathbf{u}$映为$(\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$。
:::

::: exercise exr:lalg-derived-gl {level=2}
1. 证明：对任意域上的$n \ge 3$，$[\mathfrak{sl}_n, \mathfrak{sl}_n] = \mathfrak{sl}_n$成立。利用$[E_{ij}, E_{jl}] = E_{il}$，其中$i$、$j$、$l$互不相同。
2. 证明当$k$的特征不为$2$时，$[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$，且在特征为$2$时，它是直线$kh$。
3. 证明$Z(\mathfrak{sl}_n)$是$0$当特征不整除$n$时，且当特征整除时，它是$kI$。考察$E_{ij}$的证明@prop:lalg-derived-gl使用了哪些单位。
:::

::: exercise exr:lalg-heisenberg-center {level=2}
设$L$为海森堡代数，其基为$x, y, z$。

1. 证明 $Z(L) = [L, L] = kz$。
2. $L$和$\mathfrak{b}_2$的中心和导出代数的维数都是$1$。证明它们不同构。
:::

::: exercise exr:lalg-der-two {level=2}
设$L$以$x, y$为基，且$[x, y] = y$。证明$\operatorname{Der} L$的维数为$2$，且每个导子都是内导子。
:::

::: exercise exr:lalg-gl-split {level=2}
1. 设$k$的特征不整除$n$。证明映射$\mathfrak{gl}_n \to \mathfrak{sl}_n \times k$，$x \mapsto \left(x - \tfrac{1}{n}(\operatorname{tr} x) I, \ \operatorname{tr} x\right)$，是李代数的同构，其中$k$是阿贝尔的。
2. 设$k$的特征为$2$。利用导出代数证明$\mathfrak{gl}_2 \not\cong \mathfrak{sl}_2 \times k$。
:::

::: exercise exr:lalg-sl2-simple {level=3}
用$\operatorname{ad} h$的特征向量给出@thm:lalg-sl2-simple的第二个证明。

1. 设$k$的特征不是$2$。证明$\operatorname{ad} h$有特征向量$e$、$h$、$f$，对应的三个不同特征值为$2$、$0$、$-2$。
2. 设$I$为理想，且$x = ae + bh + cf \in I$。计算$[h, x]$和$[h, [h, x]]$。证明$ae$、$bh$和$cf$都在$I$中。
3. 由此得出，非零理想包含$e$、$h$或$f$，进而得出它是$\mathfrak{sl}_2$。
4. 现在设特征为$2$。证明$x = e$、$y = f$、$z = h$满足海森堡代数的括号关系。
:::

::: exercise exr:lalg-so4 {level=3}
在$\mathbb{C}$上再次证明$\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$。设$W = M_2(\mathbb{C})$。

1. 对$(a, b) \in \mathfrak{sl}_2 \times \mathfrak{sl}_2$和$M \in W$，令$\rho(a, b)M = aM - Mb$。证明$\rho$是$\mathfrak{sl}_2 \times \mathfrak{sl}_2$在$W$上的表示。
2. 定义$\beta(M, N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN)$。证明$\beta$是非退化对称双线性型，且$\beta(M, M) = 2 \det M$。
3. 对于$2 \times 2$矩阵，有$\operatorname{adj} N = (\operatorname{tr} N) I - N$和$N \operatorname{adj} N = (\operatorname{adj} N) N = (\det N) I$。证明$\beta(M, N) = \operatorname{tr}(M \operatorname{adj} N)$，然后证明对所有$M$都有$\beta(\rho(a, b)M, M) = 0$。
4. 推出$\rho$是$\mathfrak{sl}_2 \times \mathfrak{sl}_2$到$\mathfrak{so}(W, \beta)$的同构，且这个代数与$\mathfrak{so}_4$同构。
:::

::: exercise exr:lalg-heisenberg-der {level=3}
设$L$为海森堡代数，其基为$x, y, z$。证明$\operatorname{Der} L$的维数为$6$，且内导子构成维数为$2$的子空间。然后证明，把$D$映到它在$L/kz$上诱导的映射的映射，是到$\mathfrak{gl}_2$的满射，其核为内导子。
:::

::: exercise exr:lalg-so3-sl2r {level=3}
证明实李代数$\mathfrak{so}_3$和$\mathfrak{sl}_2(\mathbb{R})$不同构。

1. 对于同构$\phi : L \to L'$，证明$\operatorname{ad} x$和$\operatorname{ad} \phi(x)$有相同的特征值。
2. 注意$\operatorname{ad} h$在$\mathfrak{sl}_2(\mathbb{R})$中有特征值$2$。
3. 用@prop:lalg-so3-cross证明在$\mathfrak{so}_3$中，没有映射$\operatorname{ad} x$有除$0$以外的实特征值。提示：$\mathbf{v} \times \mathbf{w}$与$\mathbf{w}$正交。
:::

::: exercise exr:lalg-dim-three {level=4 source=erdmannwildon2006}
证明：在$\mathbb{C}$上，每个维数为$3$的李代数$L$，都恰好与下列某一个代数同构。

1. 阿贝尔代数。
2. 海森堡代数。
3. 乘积$L_2 \times \mathbb{C}$，其中$L_2$以$x, y$为基，具有$[x, y] = y$。
4. 基为$x, y, z$、$[x, y] = y$、$[x, z] = y + z$、$[y, z] = 0$的代数。
5. 代数$L_a$的基为$x, y, z$和$[x, y] = y$、$[x, z] = az$、$[y, z] = 0$，其中$a \ne 0$。这里$L_a \cong L_b$当且仅当$b = a$或$b = 1/a$。
6. $\mathfrak{sl}_2$.

按$L' = [L, L]$的维数分情况。对于$\dim L' = 2$，先利用$\operatorname{tr} \operatorname{ad}[u, v] = 0$（@prop:lalg-adjoint）证明$L'$是阿贝尔的。对于$\dim L' = 3$，证明$Z(L) = 0$，并说明某个$\operatorname{ad} x$有非零特征值。
:::

::: exercise exr:lalg-su2 {level=4 source=stillwell2008}
设$SU(2)$为由$2 \times 2$复矩阵$g$构成的群，满足$g^{*} g = I$和$\det g = 1$，其中$g^{*}$表示共轭转置。设$\mathfrak{su}_2$为满足$x$和$x^{*} = -x$的矩阵$\operatorname{tr} x = 0$构成的实空间。

1. 证明对$x \in \mathfrak{su}_2$和$t \in \mathbb{R}$，有$e^{tx} \in SU(2)$；且$\mathfrak{su}_2$是维数为$3$的实李代数。
2. 设$\sigma_1$、$\sigma_2$、$\sigma_3$是行分别为$(0, 1), (1, 0)$、$(0, -i), (i, 0)$和$(1, 0), (0, -1)$的矩阵。令$u_k = -\tfrac{i}{2} \sigma_k$。证明$[u_1, u_2] = u_3$、$[u_2, u_3] = u_1$和$[u_3, u_1] = u_2$。
3. 推出作为实李代数，$\mathfrak{su}_2 \cong \mathfrak{so}_3$。
4. 证明$-I$在$SU(2)$的中心中，而$SO(3)$的中心是$\{I\}$。所以这两个群不同构。
:::

::: exercise exr:lalg-sl3-compute {level=2 compute=true}
利用@alg:lalg-structure-constants计算$\mathfrak{sl}_3$以六个单位$E_{ij}$为基时的结构常数，其中$i \ne j$，接着是$h_1 = E_{11} - E_{22}$和$h_2 = E_{22} - E_{33}$。有多少个有序对$64$的括号非零？有多少个$512$常数非零？出现了哪些值？对表格运行@alg:lalg-jacobi。
:::

::: exercise exr:lalg-cross-lean {level=2 lean=true}
在 Mathlib 中，两个向量`u v : Fin 3 → R`的叉积是`u ⨯₃ v`。用`jacobi_cross`证明这种形式的雅可比恒等式@eq:lalg-cross-jacobi。

```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  sorry
```
:::
