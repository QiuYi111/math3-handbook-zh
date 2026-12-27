---
title: 答案与解法
---

## 自测

::: answer chk:lef-examples
1. $z^{-2} = z$表示$z^3 = 1$，所以有$3$个不动点，且$1 - d = 1 - (-2) = 3$。
2. 设$\sigma \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$为球极投影，且$c \neq 0$。令$f(x) = \sigma^{-1}(\sigma(x) + c)$，并令$f(N) = N$。它是连续的，对每个$s c$都通过这些映射同伦于恒等映射，且$N$是它唯一的不动点。
3. 在$W$上，矩阵是$\begin{pmatrix} 1 & 0 \\ 1 & 2 \end{pmatrix}$，迹为$3$。在$V / W$上，$e_3 \mapsto e_1 + e_3 \equiv e_3$，迹为$1$。所以$\operatorname{tr} \varphi = 4 = 1 + 2 + 1$。
:::

::: answer chk:lef-number
1. 在$H_1 \cong \mathbb{Z}^2$上，矩阵是$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$，迹为$2$；$H_0$给出$1$。因此$L(f) = 1 - 2 = -1$。
2. 当$n = 1$时，@eq:lef-sphere可写为$L(f) = 1 + (-1) \deg f$。
3. $X$的同调与一个点相同，且每个$f_*$在$H_0(X; \mathbb{Q}) \cong \mathbb{Q}$上都是恒等映射。因此$L(f) = 1$。
:::

::: answer chk:lef-simplicial-approximation
1. 在四面体中，$\operatorname{St} v$是球面去掉与$v$相对的闭三角形后得到的部分。在细分中，$v$的星形是由$v$处的$6$个小三角形组成的开六边形，在$v$处的$3$个三角形中各有2个。
2. 否：单纯映射把顶点映到顶点。映射$g(0) = g(1) = 0$是近似，因为中点$x_0 = \frac{1}{2} > 0$，并且位于$\operatorname{St} 0$中。
3. 像由$\mathcal{S}^n$中维数不超过$k < n$的闭单纯形构成，是有限并。它不包含任何位于$n$维单纯形内部的点。
:::

::: answer chk:lef-theorem
1. 旋转角度不是$2 \pi$的倍数的旋转没有不动点。它同伦于恒等映射，所以$L = 1 - 1 = 0$。
2. 将圆$a$收缩到基点，然后把圆$b$旋转半圈。$b$中的点会移动，其余点映到$b$中基点的对径点。在$H_1$上，该映射满足$a \mapsto 0$和$b \mapsto b$，所以$L = 1 - 1 = 0$。
3. 度数为$1 = (-1)^{3+1}$的映射存在。$S^3$的对径映射度数为$1$，且没有不动点。
:::

::: answer chk:lef-tori
1. $\det(I + I) = 4$。不动点满足$2 x \in \mathbb{Z}^2$：它们是$(0, 0)$、$(\frac{1}{2}, 0)$、$(0, \frac{1}{2})$和$(\frac{1}{2}, \frac{1}{2})$。
2. $I - A = \begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix}$的行列式为$0$。当$(x + y, y) - (x, y) \in \mathbb{Z}^2$时，点$(x, y)$是不动点，即$y \in \mathbb{Z}$。因此，不动点构成圆$y = 0$。
3. $(1 - a)(1 - d) - b c = 1 - (a + d) + (a d - b c)$。对于$A^2$，它的值为$1 - 7 + 1 = -5$。
:::

::: answer chk:lef-euler
1. 只有环面。曲面$M_g$的欧拉示性数为$\chi = 2 - 2 g$，且仅当$g = 1$时$0$，而环面有流$x + t c$。
2. 群的阶为$4 > 2$，所以@prop:lef-free-action的第3部分将它排除。
3. $\chi(X) = 3 \chi(X / G)$由@prop:lef-free-action的第2部分得出。
:::

## 练习题

::: solution exr:lef-sphere-identity
1. $H_0$和$H_n$都是$\mathbb{Q}$，恒等映射在它们上的作用为$1$，所以$L(\mathrm{id}) = 1 + (-1)^n = \chi(S^n)$。
2. 由@prop:cell-rpn可知，$H_k(\mathbb{R}P^n; \mathbb{Q})$是$\mathbb{Q}$对于$k = 0$，且当$n$为奇数时，对于$k = n$。因此，$L(\mathrm{id})$对偶数$n$是$1$，对奇数$n$是$0$。对于$\mathbb{C}P^n$，由@prop:cell-cpn得$L(\mathrm{id}) = n + 1$。
3. 该定理只说明$L(f) \neq 0$会导致有不动点。当$L(f) = 0$时，它不能给出任何结论。
:::

::: solution exr:lef-antipodal
1. $\deg a = (-1)^{n+1}$，所以 $L(a) = 1 + (-1)^n (-1)^{n+1} = 0$ 对所有 $n$ 成立。
2. 当$n$为奇数时，把球面$S^n \subseteq \mathbb{C}^{(n+1)/2}$看作复向量空间中的子集，并令$h_t(z) = e^{i \pi t} z$。则$L(a) = L(\mathrm{id}) = 1 + (-1)^n = 0$，与第1部分相同。
3. $\deg r = -1$，所以$L(r) = 1 - (-1)^n$：当$n$为偶数时为$0$，当$n$为奇数时为$2$。不动点是该坐标为$0$的点，构成球面$S^{n-1}$。
:::

::: solution exr:lef-power-map
1. 取一个顶点在$1$，并取一条边，则$f_d$是胞腔映射，满足$f_0 = (1)$和$f_1 = (d)$。因此$L(f_d) = 1 - d$。
2. 把顶点放在$(d-1)$次单位根上，$f_d$固定这些顶点。角度为$\frac{1}{d - 1}$的边旋转后，映射为从其起点出发、转过$\frac{d}{d - 1} = 1 + \frac{1}{d - 1}$转的弧。因此，$f_1(e_j) = e_j + \sum_i e_i$的矩阵对角线元素为$2$。于是$L(f_d) = (d - 1) - 2(d - 1) = 1 - d$。
3. 与$f_d$同伦的映射满足$L = 1 - d \neq 0$。
:::

::: solution exr:lef-stars
1. $\operatorname{St} 0 = \{ x : x_0 > 0 \}$是闭三角形去掉闭边$\{ 1, 2 \}$后得到的部分。交集是三个坐标全为正的部分，即开三角形。
2. 各单纯形的像为$\{ 0, 1 \}$、$\{ 0 \}$、$\{ 0, 1 \}$、$\{ 0, 1 \}$以及若干顶点，它们都是单纯形。$|g|$的像是闭边$|\{ 0, 1 \}|$。
3. $|f|(x_0, x_1, x_2) = (x_2, x_0, x_1)$，仅在重心$(\frac{1}{3}, \frac{1}{3}, \frac{1}{3})$处有$x$。
:::

::: solution exr:lef-rp2
1. $S^2$是单连通的，所以由第4章提升准则，$f p \colon S^2 \to \mathbb{R}P^2$可经由覆盖$p$提升。
2. 如果 $\tilde{f}(x) = \pm x$，那么 $f(p(x)) = p(\tilde{f}(x)) = p(x)$。
3. 特征多项式的次数为$3$，系数为实数，所以它有一个实根，从而有一个实特征向量$v$。$v$张成的直线在诱导映射下保持不变。
:::

::: solution exr:lef-torus-matrix
1. $\det \begin{pmatrix} 0 & -2 \\ -3 & -3 \end{pmatrix} = -6$，所以$L(f_A) = -6$。
2. $(A - I)(x, y) = (2 y, 3 x + 3 y)$必须是整数。所以$y \in \{ 0, \frac{1}{2} \}$和$x + y \in \frac{1}{3} \mathbb{Z}$。$6$个定点为$(0, 0)$、$(\frac{1}{3}, 0)$、$(\frac{2}{3}, 0)$、$(\frac{1}{6}, \frac{1}{2})$、$(\frac{1}{2}, \frac{1}{2})$、$(\frac{5}{6}, \frac{1}{2})$。
3. $\operatorname{tr} A^2 = 29$和$\det A^2 = 4$，所以$L(f_A^2) = 1 - 29 + 4 = -24$，而$f_A^2$有$24$个不动点。
:::

::: solution exr:lef-free-z3
1. $3 > 2$.
2. $\chi(S^{2n}) = 2$将等于$3 \chi(X / G)$，但对整数$\chi(X / G)$来说这是不可能的。
3. 在$S^1$上采用旋转三分之一圈，在$S^3$上采用$\zeta = e^{2 \pi i / 3}$的映射$(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$。两者都同伦于恒等映射，所以两种情形都有$L(g) = 1 - 1 = 0$。
:::

::: solution exr:lef-contractible
1. 由@prop:lef-homotopy-invariance的第3部分得$L(f) = 1$。
2. 若$f = h g$，其中$g \colon X \to C$，且$C$可缩，则$g = \mathrm{id}_C \circ g$同伦于常值映射，$f$也同伦于常值映射。用第1部分。
3. 如果$f$错过$y$，它经由$S^n \setminus \{ y \} \cong \mathbb{R}^n$分解，而后者是可缩的。
:::

::: solution exr:lef-klein
1. 由@prop:shom-klein可得$H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$和$H_2(K) = 0$。所以$L(f) = 1 - t$。
2. 记$K = \mathbb{R}^2 / G$为映射$(x, y) \mapsto ((-1)^n x + m, y + n)$构成的群$G$。映射$s(x, y) = (x + \frac{1}{2}, y)$满足：对所有$g \in G$，有$s g s^{-1} \in G$，因此它在$K$上诱导出一个映射。若是不动点，则对某个$g \in G$需有$g(x, y) = (x + \frac{1}{2}, y)$，所以$n = 0$且$m = \frac{1}{2}$，这是不可能的。闭路$b$映射为同调类为$b - a$的闭路，所以$t = 1$且$L = 0$。
3. $L(f) = L(\mathrm{id}) = \chi(K) = 0$。对任意$c$，映射$(x, y) \mapsto (x, y + c)$与$G$交换，因此诱导出从恒等映射到$c = \frac{1}{2}$的映射的同伦。该映射没有不动点，因为不动点需要满足$n = \frac{1}{2}$。
:::

::: solution exr:lef-surface-maps
1. 有理同调群是$H_0 \cong \mathbb{Q}$、$H_1 \cong \mathbb{Q}^{2g}$和$H_2 \cong \mathbb{Q}$，且因$M_g$路径连通，$f_*$在$H_0$上是恒等映射。所以$L(f) = 1 - \operatorname{tr} B + d$。
2. 该旋转保持$\mathbb{R}^3$的定向，并把$M_g$上各点的外法向量映到其像点的外法向量，因此它保持$M_g$的定向，且$d = 1$。取$B = -I$，则$\operatorname{tr} B = -2g$和$L(f) = 2g + 2$。这正是其不动点的个数，也就是$M_g$中位于该直线上的点。$f$在这些点附近把切平面转过$\pi$，每个点的指数为$1$。
3. 于是$L(f) = 2 - 2g \neq 0$，且因$M_g$是有限 CW 复形，@thm:lef-lefschetz适用。
:::

::: solution exr:lef-degree-square
1. 顶点$-k$模$3$的角的星形位于$\frac{k-1}{6}$与$\frac{k+1}{6}$之间：这些角从顶点$k$的$\operatorname{Sd} \mathcal{S}$中分割出来。映射$z \mapsto z^{-2}$把它送到$-\frac{k+1}{3}$与$-\frac{k-1}{3}$之间的弧上。
2. $\mathcal{S}$的每条边都被两条方向相反的边覆盖，所以$p = 0$，$q = 2$和$\deg = -2$。
3. 顶点$\operatorname{Sd}^r \mathcal{S}$在角度$\frac{k}{3 \cdot 2^r}$处的星形映射到以$\frac{k}{2^r}$为中心、宽度为$\frac{1}{2^r}$的弧上。当$|\frac{k}{2^r} - \frac{j}{3}| \le \frac{1}{3} - \frac{1}{2^r}$成立时，它位于顶点$\frac{j}{3}$的星形内。对于$r = 1$，该弧是整个圆减去一个点。对于$r = 2$和$k = 2$，中心$\frac{1}{2}$到每个顶点的距离均为$\frac{1}{6} > \frac{1}{12}$。对于$r = 3$，每个点都距离某个顶点不超过$\frac{1}{6} \le \frac{5}{24}$，因此可以取最近的顶点。
:::

::: solution exr:lef-hopf-trace-proof
1. 向量线性无关，共有 $\dim Z_k + \dim B_{k-1} = \dim C_k$ 个。映射 $\varphi_k$ 保持 $B_k$ 和 $Z_k$，因此其矩阵是块上三角矩阵。对角块分别是 $\varphi_k|_{B_k}$，$Z_k / B_k = H_k(C)$ 上的 $\varphi_*$，以及 $C_k / Z_k$ 上的映射；该映射经 $\partial$ 共轭到 $\varphi_{k-1}|_{B_{k-1}}$。其和逐项相消，正如 @lem:lef-chain-trace 的证明中那样。
2. $f_k \otimes \mathbb{Z}/p$的矩阵是$f_k$模$p$的矩阵。由第1部分在$\mathbb{Z}/p$上的结论，$H_k(X; \mathbb{Z}/p)$上的迹之和为$\sum_k (-1)^k \operatorname{tr} f_k$模$p$，即$L(f)$，依据@thm:lef-hopf-trace。
3. 和是 $1 - 1 + 1 = 1 = L(\mathrm{id})$。
:::

::: solution exr:lef-approximation-proof
1. $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$，以及$x_v$是一个坐标。一个开单纯形的闭包是闭单纯形，且$\operatorname{St} v$是有限个开单纯形的并。
2. $\mathcal{L}$的开星覆盖 $|\mathcal{L}|$，且由第 1 部分可知它们是开的，因此它们的原像是开覆盖。空间 $|\mathcal{K}|$ 是紧致度量空间，所以 @thm:cpt-lebesgue-number 给出 $\delta$，使得覆盖中的每个球 $B(x, \delta)$ 都包含覆盖中的某一个集合。直径小于 $\delta$ 且包含点 $a$ 的集合 $A$ 位于 $B(a, \delta)$ 中。
3. 由 @lem:exc-diameter 得 $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le (\frac{n}{n+1})^r \operatorname{mesh} \mathcal{K}$，它趋于 $0$。把同一引理用于 $\operatorname{Sd}^r \mathcal{K}$，可知网格尺寸不随 $r$ 增大。
4. 若 $x \in \operatorname{St} v$，则 $v$ 是 $x$ 的承载的顶点，于是 $x$ 和 $v$ 落在同一个闭单纯形中，且 $|x - v| < \delta$。因此 $\operatorname{St} v \subseteq B(v, \delta)$ 落在某个 $f^{-1}(\operatorname{St} w)$ 中，我们令 $g(v) = w$。接着 @lem:lef-approximation-close 表明 $g$ 是单纯映射，且同伦于 $f$。
5. 若 $x_v > 0$，则 $|g|(x) = \sum_u x_u e_{g(u)}$ 在 $g(v)$ 处的坐标至少为 $x_v > 0$。
6. 当 $r = 0$ 时，$\operatorname{St} 0 = [0, 1)$ 包含 $0$ 和 $\frac{1}{2}$，并满足 $f(0) = 0 \notin \operatorname{St} 1$ 和 $f(\frac{1}{2}) = 1 \notin \operatorname{St} 0$。当 $r = 1$ 时，令 $g(0) = 0$，$g(\frac{1}{2}) = 1$ 和 $g(1) = 0$。于是 $f([0, \frac{1}{2})) = [0, 1)$，$f((0, 1)) = (0, 1]$ 和 $f((\frac{1}{2}, 1]) = [0, 1)$ 都落在右星中。
:::

::: solution exr:lef-torus-proof
1. 这些集合是 $\varnothing$，$\{ 1 \}$，$\{ 2 \}$ 和 $\{ 1, 2 \}$，其和为 $1 - a_{11} - a_{22} + \det A$。
2. 空集对应$1$，单点集对应$-(0 + 0 + 1)$，二元集合对应$0 + 0 + 0$，全集对应$-\det A = -1$。总和为$-1$，由按最后一行展开可得$\det(I - A) = -1$。
3. $A - I$的核是$\mathbb{R}^n$的一个非零子空间。其上的点是固定的，且过$0$的一条直线在模$\mathbb{Z}^n$下有无穷多个不同的点。
:::

::: solution exr:lef-periodic-count
1. $\det(I - A^n) = 1 - t_n + 1 = 2 - t_n$和$t_n = \lambda^n + \lambda^{-n} > 2$。数字$\lambda^{\pm 1}$是$x^2 - 3 x + 1$的根，由此得到递推关系。
2. $t_n = 2, 3, 7, 18, 47, 123, 322$，所以 $N_1, \ldots, N_6 = 1, 5, 16, 45, 121, 320$。
3. 一个具有$f^n x = x$的点，其最小周期$d$整除$n$。因此$P_1, \ldots, P_6 = 1, 4, 15, 40, 120, 300$。最小周期为$n$的点分成每组$n$个点的轨道。
:::

::: solution exr:lef-lefschetz1926
1. 满足 $z^d = z$ 的点 $(z, z^d)$ 共有 $|d - 1|$ 个。
2. $\det = 1 - d = L(f_d)$.
3. 在每个交点处，图像的斜率为$3$，对角线的斜率为$1$，因此每一对切方向都保持相同的定向。每个交点计 $-1$，总和 $-2$ 就是第 2 部分的交数 $1 - 3$。
:::

::: solution exr:lef-hopf1929
1. 若点 $x$ 的承载为 $s$，则 $|f|(x)$ 的承载为 $f(s)$。不动点给出 $f(s) = s$。
2. 把 $r$ 与绕竖直轴旋转 π（$\pi$）复合。复合映射是对径映射，而该旋转同伦于恒等映射。
3. $L(f) = 1 + \deg f = 0$ 给出 $\deg f = -1 = \deg a$。由霍普夫定理得 $f \simeq a$，且它没有不动点。
:::

::: solution exr:lef-compute
1. `Number` 给出 $2$，$0$ 和 $1$，`HomologyTraces` 也是如此。
2. 这些计数为 $1, 5, 16, 45, 121, 320, 841, 2205, \ldots$，在 $n = 20$ 时不超过 $228826125$，且 `TorusFixed` 与 $n \le 8$ 一致。
3. 这样的矩阵有 $120$ 个，其中 $60$ 个满足 $\det(I - A) = 1$，$60$ 个满足 $\det(I - A) = -1$。
:::

::: solution exr:lef-lean-cat
`Matrix.det_fin_two` 展开行列式，`simp` 计算 $I - A$ 的各项并完成算术。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  simp [Matrix.det_fin_two]
```
:::
