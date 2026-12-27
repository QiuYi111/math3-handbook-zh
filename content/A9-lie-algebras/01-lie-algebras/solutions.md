---
title: 答案与解法
---

## 自测

::: answer chk:lalg-opening
1. $\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$，$\mathbf{e}_2 \times \mathbf{e}_1 = -\mathbf{e}_3$，所以第一个乘积是 $-\mathbf{e}_3$。第二个乘积是 $\mathbf{0} \times \mathbf{e}_3 = \mathbf{0}$。因此，叉积不满足结合律。
2. $hf = -f$ 和 $fh = f$，所以 $[h, f] = -2f$。
3. 不对。乘积 $XY + YX$ 是可交换的，但不符合反交换性。取 $X = Y = I$ 时，它给出 $2I$，而反交换性要求 $XX + XX = 0$。只有特征为 $2$ 时，这两个说法才一致。
:::

::: answer chk:lalg-definition
1. 由 $y = x$ 和反交换性得 $[x, x] = -[x, x]$，所以 $2[x, x] = 0$。在 $k$ 中 $2 \ne 0$，因此 $[x, x] = 0$。
2. 由 @prop:lalg-jacobi-basis，三元组 $i < j < k$ 取自 $\{1, 2, 3, 4\}$，所以共有 $\binom{4}{3} = 4$ 个三元组。
3. $[2x + y, x - y] = -2[x, y] + [y, x] = -2y - y = -3y$.
:::

::: answer chk:lalg-classical
1. 六个矩阵 $M_{ab} = E_{ba} - E_{ab}$ 满足 $1 \le a < b \le 4$。反对称矩阵由其对角线上方的元素唯一确定，所以这些矩阵构成一组基，并且 $6 = 4 \cdot 3/2$。
2. $[E_{13}, E_{32}] = E_{12} - \delta_{21} E_{33} = E_{12}$，并且 $[E_{13}, E_{31}] = E_{11} - E_{33}$。
3. $\hat{\mathbf{v}}$ 的行是 $(0, -3, 2)$、$(3, 0, -1)$ 和 $(-2, 1, 0)$。于是 $\hat{\mathbf{v}} \mathbf{v} = (-6 + 6, 3 - 3, -2 + 2) = \mathbf{0}$，这是当然的，因为 $\mathbf{v} \times \mathbf{v} = \mathbf{0}$。
:::

::: answer chk:lalg-ideals
1. 不对。$[E_{11}, E_{12} - E_{21}] = E_{12} + E_{21}$，它是对称的且非零，因此不在 $\mathfrak{so}_2$ 中。
2. 若$z = ax + by$和$[x, z] = 0$，则$by = 0$，所以$b = 0$和$z = ax$。然后$[z, y] = ay$，所以$z$仅对$a = 0$是中心的。因此$Z(L) = 0$。
3. 是的。它包含 $n$，而且任何包含 $n$ 的子空间都是理想，因为任意两个 $\mathfrak{b}_2$ 的括号都属于 $kn$。
:::

::: answer chk:lalg-homomorphisms
1. 不对。行列式不是线性映射，因为 $\det(2I) = 4 \ne 2 \det I$。
2. 这个映射是线性的，并且保持括号，因为 $\mathfrak{b}_2$ 中任意两个元素的括号对角元为零，而 $k \times k$ 是交换的。它的核是直线 $kn = \mathfrak{n}_2$。
3. $[L_3, L_2] = -[L_2, L_3] = -L_1$.
:::

::: answer chk:lalg-derivations
1. 设 $z \in Z(L)$，$x \in L$。则 $[x, Dz] = D[x, z] - [Dx, z] = 0 - 0 = 0$，所以 $Dz \in Z(L)$。
2. $D[x, y] = [Dx, y] + [x, Dy]$是括号的和，因此属于$[L, L]$。由于$[L, L]$由括号张成，且$D$是线性的，故$D[L, L] \subseteq [L, L]$。
3. 每个括号都是 $0$，所以每个线性映射都是导子，于是 $\operatorname{Der} L = \mathfrak{gl}(L)$ 的维数是 $n^2$。每个 $\operatorname{ad} x$ 都是 $0$，所以唯一的内导子是 $0$。
:::

::: answer chk:lalg-representations
1. $\operatorname{ad} x$ 把 $x \mapsto 0$，把 $y \mapsto y$，所以它的矩阵的行是 $(0, 0)$ 和 $(0, 1)$。$\operatorname{ad} y$ 把 $x \mapsto -y$，把 $y \mapsto 0$，所以它的矩阵的行是 $(0, 0)$ 和 $(-1, 0)$。
2. 不对。每个元素的作用都是 $0$，所以每条直线都是子模。
3. 这个映射对 $x$ 不是线性的，因为 $2x$ 的作用是 $x$ 作用的 $4$ 倍。括号法则也不成立。设 $\mathfrak{sl}_2$ 在特征不为 $2$ 时作用在 $V = W = k^2$ 上。在 $\mathbf{e}_2 \otimes \mathbf{e}_2$ 上，先作用 $f$ 再作用 $e$ 得 $\mathbf{0}$；先作用 $e$ 再作用 $f$ 得 $\mathbf{e}_2 \otimes \mathbf{e}_2$。所以两者之差为 $-\mathbf{e}_2 \otimes \mathbf{e}_2$，而 $h = [e, f]$ 给出 $(-\mathbf{e}_2) \otimes (-\mathbf{e}_2) = \mathbf{e}_2 \otimes \mathbf{e}_2$。
:::

::: answer chk:lalg-matrix-groups
1. $e^{tL_3}$ 的行是 $(\cos t, -\sin t, 0)$、$(\sin t, \cos t, 0)$ 和 $(0, 0, 1)$，表示绕 $z$ 轴旋转 $t$。它的列向量正交且为单位长度，行列式为 $\cos^2 t + \sin^2 t = 1$。
2. $\det e^{X} = e^{\operatorname{tr} X} \ne 0$，因为指数函数没有零点。
3. $t^2 [e, f] = t^2 h$.
:::

## 练习题

::: solution exr:lalg-cross-basis
取 $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ 时，三项分别是 $\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_3) = \mathbf{e}_1 \times \mathbf{e}_1 = \mathbf{0}$、$\mathbf{e}_2 \times (\mathbf{e}_3 \times \mathbf{e}_1) = \mathbf{e}_2 \times \mathbf{e}_2 = \mathbf{0}$ 和 $\mathbf{e}_3 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_3 \times \mathbf{e}_3 = \mathbf{0}$。它们的和是 $\mathbf{0}$。

取 $(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$ 时，三项分别是 $\mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$、$\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_1) = \mathbf{e}_1 \times (-\mathbf{e}_3) = \mathbf{e}_2$ 和 $\mathbf{e}_2 \times \mathbf{0} = \mathbf{0}$。它们的和仍是 $\mathbf{0}$。

叉积是双线性的，且有 $\mathbf{u} \times \mathbf{u} = \mathbf{0}$（@prop:cross-rules）。所以 @prop:lalg-jacobi-basis 适用于 $n = 3$。唯一的三元组 $i < j < k$ 是 $(1, 2, 3)$，第一个检验已经涵盖了它。
:::

::: solution exr:lalg-b2-table
1. 由 @eq:lalg-matrix-units，得 $[a, n] = n$，$[a, d] = 0$，$[n, d] = E_{12} E_{22} - E_{22} E_{12} = n$。再利用 $[u, u] = 0$ 和反交换性，表格为：$[a, a] = 0$，$[a, n] = n$，$[a, d] = 0$；$[n, a] = -n$，$[n, n] = 0$，$[n, d] = n$；$[d, a] = 0$，$[d, n] = -n$，$[d, d] = 0$。
2. $c_{12}^{2} = 1$、$c_{21}^{2} = -1$、$c_{23}^{2} = 1$和$c_{32}^{2} = -1$。其他所有常数都是$0$。
3. 每个括号都是 $n$ 的倍数，而 $[a, n] = n$，所以 $[\mathfrak{b}_2, \mathfrak{b}_2] = kn = \mathfrak{n}_2$。对 $u = \alpha a + \beta n + \gamma d$，有 $[a, u] = \beta n$ 和 $[n, u] = (\gamma - \alpha) n$。所以 $u$ 是中心元，当且仅当 $\beta = 0$ 和 $\alpha = \gamma$，此时 $Z(\mathfrak{b}_2) = kI$。
:::

::: solution exr:lalg-dimensions
由 $n(n - 1)/2$：$\dim \mathfrak{so}_2 = 1$、$\dim \mathfrak{so}_3 = 3$ 和 $\dim \mathfrak{so}_4 = 6$。由 $n(2n + 1)$：$\dim \mathfrak{sp}_4 = 10$、$\dim \mathfrak{sp}_6 = 21$ 和 $\dim \mathfrak{sp}_8 = 36$。接着是 $\dim \mathfrak{so}_5 = 5 \cdot 4/2 = 10 = \dim \mathfrak{sp}_4$ 和 $\dim \mathfrak{so}_6 = 6 \cdot 5/2 = 15 = 4^2 - 1 = \dim \mathfrak{sl}_4$。$\mathfrak{so}$ 的计数假设特征不是 $2$。
:::

::: solution exr:lalg-dual-module
1. 设 $\mathbf{e}_1, \dots, \mathbf{e}_n$ 为标准基，于是 $\varphi_j(\mathbf{e}_i) = \delta_{ij}$。则 $(x\varphi_j)(\mathbf{e}_i) = -\varphi_j(x\mathbf{e}_i) = -x_{ji}$。所以 $x\varphi_j = \sum_i (-x_{ji}) \varphi_i$，而矩阵的 $(i, j)$ 元是 $-x_{ji}$。这就是矩阵 $-x^{\mathsf T}$。
2. 这个映射是线性的。并且 $[-x^{\mathsf T}, -y^{\mathsf T}] = x^{\mathsf T} y^{\mathsf T} - y^{\mathsf T} x^{\mathsf T} = (yx - xy)^{\mathsf T} = -[x, y]^{\mathsf T}$，它是 $[x, y]$ 的像。同样计算得 $[x^{\mathsf T}, y^{\mathsf T}] = -[x, y]^{\mathsf T}$。取 $x = e$ 和 $y = f$ 时，$[e, f]^{\mathsf T} = h$，而 $[e^{\mathsf T}, f^{\mathsf T}] = [f, e] = -h$。当特征不为 $2$ 时，两者不同，所以 $x \mapsto x^{\mathsf T}$ 不是同态。
:::

::: solution exr:lalg-dim-two
1. 设 $u, v$ 为一组基。每个括号都是 $[u, v]$ 的倍数，如 @prop:lalg-dim-two 的证明中那样；并且 $[u, v] \ne 0$，因为 $L$ 不是交换的。所以 $[L, L] = k[u, v]$，这是一条直线。设 $y = [u, v]$。
2. 由 $[x, y] \in [L, L] = ky$ 得 $[x, y] = cy$。如果 $c = 0$，那么 $[x, y] = 0$，于是每个括号（都是 $[x, y]$ 的倍数）都等于 $0$。这与假设矛盾，所以 $c \ne 0$。
3. 令 $x' = c^{-1} x$。于是 $x', y$ 是一组基，且 $[x', y] = y$。
4. 同构 $\phi$ 满足 $\phi[x, y] = [\phi x, \phi y]$，所以它把 $[L, L]$ 映满 $[L', L']$。交换代数满足 $[L, L] = 0$，另一个代数有 $[L, L]$，维数为 $1$。
:::

::: solution exr:lalg-so3-cross
对任意 $\mathbf{u}$，
$$ [\hat{\mathbf{v}}, \hat{\mathbf{w}}] \mathbf{u} = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) - \mathbf{w} \times (\mathbf{v} \times \mathbf{u}) = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) . $$
由@eq:lalg-cross-jacobi代入字母$\mathbf{v}$、$\mathbf{w}$、$\mathbf{u}$，右边得$-\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$。这等于$\widehat{\mathbf{v} \times \mathbf{w}}\, \mathbf{u}$。两个在每个向量上都相等的矩阵是相等的。
:::

::: solution exr:lalg-derived-gl
1. 始终使用 $[\mathfrak{sl}_n, \mathfrak{sl}_n] \subseteq \mathfrak{sl}_n$。令 $i \ne l$。对于 $n \ge 3$，选择一个与 $i$ 和 $l$ 不同的 $j$。于是 $E_{ij}$ 和 $E_{jl}$ 的迹为 $0$，且 $[E_{ij}, E_{jl}] = E_{il} - \delta_{li} E_{jj} = E_{il}$。另外 $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$。这些矩阵张成 $\mathfrak{sl}_n$，依据 @prop:lalg-derived-gl 证明中的计数。
2. 由@eq:lalg-sl2-table可知，基向量的括号是$2e$、$-2f$和$h$的倍数。若$2 \ne 0$，则$e$、$f$、$h$位于$[\mathfrak{sl}_2, \mathfrak{sl}_2]$中。若$2 = 0$，则每一个括号都是$h$的倍数，且$[e, f] = h \ne 0$，因此导出代数是$kh$。
3. 设 $n \ge 2$。证明@prop:lalg-derived-gl中的中心时，只用到满足 $i \ne j$ 的单位 $E_{ij}$，这些单位位于 $\mathfrak{sl}_n$中。因此，$\mathfrak{sl}_n$中与 $\mathfrak{sl}_n$可交换的元素是数量矩阵 $cI$，满足 $\operatorname{tr}(cI) = nc = 0$。若特征不整除 $n$，则必有 $c = 0$。若特征整除 $n$，则每个 $cI$的迹为 $0$，且处于中心，故 $Z(\mathfrak{sl}_n) = kI$。
:::

::: solution exr:lalg-heisenberg-center
1. 对于$u = \alpha x + \beta y + \gamma z$，$[x, u] = \beta z$ 和 $[y, u] = -\alpha z$。所以$u$是中心元当且仅当$\alpha = \beta = 0$，且 $Z(L) = kz$。每一个括号都是$z$的倍数，且 $[x, y] = z$，因此 $[L, L] = kz$。
2. 在$L$中，$[L, L] \subseteq Z(L)$。在$\mathfrak{b}_2$中，由@exr:lalg-b2-table得$[\mathfrak{b}_2, \mathfrak{b}_2] = kn$和$Z(\mathfrak{b}_2) = kI$，并且$n \notin kI$。同构$\phi$把导出代数映到导出代数。它也把中心映到中心，因为$[\phi u, \phi w] = \phi[u, w]$且$\phi$是满射。所以它保持性质$[L, L] \subseteq Z(L)$，并且$L \not\cong \mathfrak{b}_2$。
:::

::: solution exr:lalg-der-two
设$D$为线性映射，满足$Dx = ax + by$和$Dy = cx + dy$。配对$(x, x)$与$(y, y)$的规则成立，因为两边均为$0$；配对$(y, x)$由$(x, y)$通过反交换性得出。对于$(x, y)$，$D[x, y] = Dy = cx + dy$，以及
$$ [Dx, y] + [x, Dy] = a[x, y] + d[x, y] = (a + d) y . $$
所以$c = 0$和$a = 0$。导子是映射$Dx = by$、$Dy = dy$，其中$b$和$d$可自由选取，这是一个维数为$2$的空间。

现在 $\operatorname{ad} x$ 是 $x \mapsto 0$ 和 $y \mapsto y$，即 $b = 0$，$d = 1$。而 $\operatorname{ad} y$ 是 $x \mapsto -y$ 和 $y \mapsto 0$，即 $b = -1$，$d = 0$。所以参数为 $b, d$ 的导子是 $d \operatorname{ad} x - b \operatorname{ad} y$，且每个导子都是内导子。
:::

::: solution exr:lalg-gl-split
1. 写$\pi(x) = x - \tfrac{1}{n}(\operatorname{tr} x) I$，其迹为$0$。映射$\Phi(x) = (\pi(x), \operatorname{tr} x)$是线性的，且$(y, c) \mapsto y + \tfrac{c}{n} I$是它的逆。由于$I$是中心的，故$[\pi(x), \pi(x')] = [x, x']$。因为$[x, x']$的迹为$0$，所以$\pi[x, x'] = [x, x']$和$\operatorname{tr}[x, x'] = 0$。因此$\Phi[x, x'] = ([x, x'], 0) = ([\pi x, \pi x'], [\operatorname{tr} x, \operatorname{tr} x'])$，这是$\mathfrak{sl}_n \times k$中的括号。
2. 由@prop:lalg-derived-gl（在每个域上都成立），$[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$ 的维数为 $3$。在 $\mathfrak{sl}_2 \times k$ 中，括号为 $([y, y'], 0)$，因此由 @exr:lalg-derived-gl 得导出代数为 $[\mathfrak{sl}_2, \mathfrak{sl}_2] \times 0 = kh \times 0$。其维数为 $1$。同构保持导出代数的维数，因此这些代数不同构。第1部分中的映射在此没有定义，因为 $n = 2 = 0$ 在 $k$ 中。
:::

::: solution exr:lalg-sl2-simple
1. 由@eq:lalg-sl2-table、$[h, e] = 2e$、$[h, h] = 0$和$[h, f] = -2f$可知。当$2 \ne 0$时，值$2$、$0$、$-2$不同，因为$2 - (-2) = 4$。
2. $[h, x] = 2ae - 2cf$和$[h, [h, x]] = 4ae + 4cf$。两者都在$I$中。则$[h, [h, x]] + 2[h, x] = 8ae$和$[h, [h, x]] - 2[h, x] = 8cf$都在$I$中。由于$8 \ne 0$，$ae \in I$和$cf \in I$，因而$bh = x - ae - cf \in I$。
3. 若$x \ne 0$，则$a$$b$$c$之一不为$0$，故$e$$h$$f$之一在$I$中。若$e \in I$，则$h = [e, f] \in I$与$f = -\tfrac12 [h, f] \in I$。若$f \in I$，则$h = [e, f] \in I$与$e = \tfrac12 [h, e] \in I$。若$h \in I$，则$e = \tfrac12 [h, e]$与$f = -\tfrac12 [h, f]$在$I$中。每种情形下皆有$I = \mathfrak{sl}_2$。由于$\mathfrak{sl}_2$不是阿贝尔的，故为单的。
4. 在特征 $2$ 下，$[e, f] = h$，$[e, h] = -[h, e] = -2e = 0$ 和 $[f, h] = 2f = 0$。这些正是 $[x, y] = z$、$[x, z] = 0$、$[y, z] = 0$，即 @def:lalg-heisenberg 的括号。
:::

::: solution exr:lalg-so4
1. 映射$(a, b, M) \mapsto aM - Mb$在$(a, b)$和$M$上都是线性的。对于$(a, b)$和$(a', b')$，
$$ \rho(a, b)\rho(a', b')M - \rho(a', b')\rho(a, b)M = (aa' - a'a)M - M(bb' - b'b) , $$
因为项$aMb'$和$a'Mb$相互抵消。这是$\rho([a, a'], [b, b'])M$，而$([a, a'], [b, b'])$是$\mathfrak{sl}_2 \times \mathfrak{sl}_2$中的括号。
2. $\beta$是双线性的，并且由$\operatorname{tr}(MN) = \operatorname{tr}(NM)$是对称的。如果$M$的特征值为$\lambda$和$\mu$，则$\beta(M, M) = (\lambda + \mu)^2 - \lambda^2 - \mu^2 = 2\lambda\mu = 2 \det M$。在基$E_{11}, E_{12}, E_{21}, E_{22}$下，基向量对上的非零值仅为$\beta(E_{11}, E_{22}) = \beta(E_{22}, E_{11}) = 1$和$\beta(E_{12}, E_{21}) = \beta(E_{21}, E_{12}) = -1$。该矩阵的行列式为$1$，因此$\beta$是非退化的。
3. $\operatorname{tr}(M \operatorname{adj} N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN) = \beta(M, N)$。所以
$$ \beta(aM - Mb, M) = \operatorname{tr}(aM \operatorname{adj} M) - \operatorname{tr}(b (\operatorname{adj} M) M) = (\det M)(\operatorname{tr} a - \operatorname{tr} b) = 0 . $$
4. 令 $x = \rho(a, b)$，并用第3部分展开 $\beta(x(M + N), M + N) = 0$。只含 $M$或只含 $N$的项为零，因此 $\beta(xM, N) + \beta(xN, M) = 0$。由对称性，这正是 @def:lalg-classical的条件，所以 $x \in \mathfrak{so}(W, \beta)$。若 $\rho(a, b) = 0$，则由 $M = I$得 $a = b$，从而对所有 $M$有 $aM = Ma$。由 @prop:lalg-derived-gl，$a$是数量矩阵，再由 $\operatorname{tr} a = 0$得 $a = 0$。因此 $\rho$是单射。由 @prop:lalg-classical-dimensions，两个代数的维数都是 $6$，所以 $\rho$是同构。在 $\mathbb{C}$上，由第 1.3 节关于合同矩阵的注记，维数为 $4$的空间上的非退化对称形式的代数是一个 $\mathfrak{so}_4$ 的副本。
:::

::: solution exr:lalg-heisenberg-der
写出 $Dx = a_1 x + a_2 y + a_3 z$、$Dy = b_1 x + b_2 y + b_3 z$ 和 $Dz = c_1 x + c_2 y + c_3 z$。对于数对 $(x, y)$、$Dz = [Dx, y] + [x, Dy] = a_1 z + b_2 z$，因为 $z$ 是中心的，所以 $Dz = (a_1 + b_2) z$。对于数对 $(x, z)$ 和 $(y, z)$，两边都是 $0$，因为 $[x, z] = [y, z] = 0$ 和 $Dz \in kz$。所以导子是满足 $a_1, a_2, a_3, b_1, b_2, b_3$ 可自由选取且 $Dz = (a_1 + b_2) z$ 的映射。这是一个维数为 $6$ 的空间，与 @alg:lalg-derivations 的输出一致。

对于$u = \alpha x + \beta y + \gamma z$，$\operatorname{ad} u$是$x \mapsto -\beta z$、$y \mapsto \alpha z$和$z \mapsto 0$。因此，内导子是满足 $a_1 = a_2 = b_1 = b_2 = 0$的映射，构成维数为$2$的空间。

每个导子都把$kz$映到自身，因此诱导出$L/kz$上的线性映射$\bar D$，满足$\bar D \bar x = a_1 \bar x + a_2 \bar y$和$\bar D \bar y = b_1 \bar x + b_2 \bar y$。四个元素$a_1, a_2, b_1, b_2$可自由选取，所以$\mathfrak{gl}_2$中的每个矩阵都会出现。核是满足$a_1 = a_2 = b_1 = b_2 = 0$的导子集合，即内导子空间。
:::

::: solution exr:lalg-so3-sl2r
1. 对于$y \in L$，$\operatorname{ad} \phi(x)(\phi y) = [\phi x, \phi y] = \phi[x, y]$。所以$\operatorname{ad} \phi(x) = \phi \circ \operatorname{ad} x \circ \phi^{-1}$。相似的映射有相同的特征多项式和相同的特征值。
2. $[h, e] = 2e$，其中 $e \ne 0$。
3. 由@prop:lalg-so3-cross及第1部分可知，它只需在$\mathbb{R}^3$中用叉积来处理，其中$\operatorname{ad} \mathbf{v}$是$\mathbf{w} \mapsto \mathbf{v} \times \mathbf{w}$。设$\mathbf{v} \times \mathbf{w} = \lambda \mathbf{w}$，其中$\lambda$为实数，且$\mathbf{w} \ne \mathbf{0}$。与$\mathbf{w}$作点积：$\lambda\, \mathbf{w} \cdot \mathbf{w} = (\mathbf{v} \times \mathbf{w}) \cdot \mathbf{w} = 0$。由于$\mathbf{w} \cdot \mathbf{w} > 0$，故$\lambda = 0$。

若存在同构$\phi : \mathfrak{sl}_2(\mathbb{R}) \to \mathfrak{so}_3$，则由第1和第2部分，会给出一个元素$\phi(h)$，其$\operatorname{ad}$有实特征值$2$。第3部分排除了这种情况。
:::

::: solution exr:lalg-dim-three
首先，列表中没有重复项。导出代数的维数：第1项为$0$，第2、3项为$1$，第4、5项为$2$，第6项为$3$。在第2项中，导出代数$kz$是中心的；而在第3项中，它是$ky$，且$[x, y] = y \ne 0$。第4和第5项在情形$\dim L' = 2$的末尾比较。由@prop:lalg-jacobi-basis知每一项都是李代数，并有一个关于$x, y, z$的检验。对第4项，该检验为$[x, 0] + [y, -y - z] + [z, y] = 0$；第5项相同，只是把$az$换成$y + z$。

情形$\dim L' = 0$。则$L$是阿贝尔的。

情形$\dim L' = 1$：$L' = \mathbb{C} w$。每一个括号都是$w$的倍数。先假设$w$是中心元。取$u, v$，满足$[u, v] = w$。若$w = \alpha u + \beta v$，则$0 = [u, w] = \beta w$且$0 = [v, w] = -\alpha w$，所以$w = 0$，矛盾。因此$u, v, w$构成一组基，其括号关系为海森堡代数的括号关系。接下来假设$w$不是中心元，取$x$，满足$[x, w] \ne 0$。于是$[x, w] = cw$，其中$c \ne 0$；将$x$缩放后，有$[x, w] = w$。映射$\operatorname{ad} x$的像是$\mathbb{C} w$，所以它的核是过$x$的一个平面。在核中取$z_0$，使$x, z_0$线性无关，并记$[w, z_0] = \gamma w$。则$z = z_0 + \gamma x$满足$[x, z] = 0$，且$[w, z] = \gamma w - \gamma w = 0$。向量$x, w, z$构成一组基，因为$w$不在$\operatorname{ad} x$的核中。因此$z$是中心元，且$x, w, z$的括号关系为$L_2 \times \mathbb{C}$。

情形$\dim L' = 2$。首先，$L'$是阿贝尔的。$L'$中的每个元素都是括号之和，且$\operatorname{tr} \operatorname{ad}[u, v] = \operatorname{tr}[\operatorname{ad} u, \operatorname{ad} v] = 0$，所以对$u \in L'$，$\operatorname{ad} u$的迹为$0$。若$L'$不是阿贝尔的，则由@prop:lalg-dim-two可知，它有一组基$y, z$，满足$[y, z] = z$。映射$\operatorname{ad} y$把$L$映到$L'$中，所以它的迹等于它在$L'$上的限制的迹。该限制把$y \mapsto 0$，把$z \mapsto z$。这个迹是$1 \ne 0$，矛盾。

现在取$x \notin L'$，于是$L = \mathbb{C} x \oplus L'$。由于$L'$是阿贝尔的，$L' = [L, L] = [x, L']$。所以$\operatorname{ad} x$在$L'$上的限制$A$把$L'$映满$L'$，并且可逆。若$A$不可对角化，则它有若尔当基$y, z$，满足$Ay = \lambda y$和$Az = y + \lambda z$，其中$\lambda \ne 0$。把$x$换成$\lambda^{-1} x$，把$y$换成$\lambda^{-1} y$。这就得到第4项。若$A$可对角化，特征值为$\lambda$和$\mu$，且都非零，则把$x$换成$\lambda^{-1} x$。这就得到第5项，其中$a = \mu/\lambda$。交换$\lambda$与$\mu$的角色，就得到$1/a$。

比较起来，设$\phi : L \to M$是两个这样的代数之间的同构。它将$L'$映射到$M'$，并将$\phi(x) = cx_M + m$映射为$c \ne 0$和$m \in M'$。由于$M'$是阿贝尔群，$\operatorname{ad} \phi(x)$在$M'$上的限制是$c$倍的$\operatorname{ad} x_M$的限制。因此，$A_L$与$c A_M$相似。Jordan块不与对角矩阵相似，所以第4项不同于每一个$L_a$。而$\operatorname{diag}(1, a)$与$c \operatorname{diag}(1, b)$相似当且仅当$\{1, a\} = \{c, cb\}$，即当且仅当$b = a$或$b = 1/a$。

情形$\dim L' = 3$，所以$L' = L$。若$z \ne 0$是中心元，则$L/\mathbb{C} z$是维数为$2$的李代数，且等于它自身的导出代数。这不可能，因为在$2$维时，每个括号都是某一个括号的倍数。所以$Z(L) = 0$，且每个满足$x \ne 0$的$\operatorname{ad} x$都非零。每个$\operatorname{ad} x$的迹为$0$，如同前一情形，且$\operatorname{ad} x(x) = 0$。所以对某个$\lambda \in \mathbb{C}$，它的特征值为$0$、$\lambda$、$-\lambda$。

假设某个$x$有$\lambda \ne 0$。缩放后，$\lambda = 2$。设$y$和$z$分别是特征值$2$和$-2$的特征向量。则$x, y, z$构成一组基，且$\operatorname{ad} x$的核为$\mathbb{C} x$。由@eq:lalg-jacobi-leibniz，有$[x, [y, z]] = [2y, z] + [y, -2z] = 0$，所以$[y, z] = cx$。若$c = 0$，则$L' = \mathbb{C} y + \mathbb{C} z$，矛盾。令$e = c^{-1} y$，$h = x$，$f = z$。则$[h, e] = 2e$，$[h, f] = -2f$，$[e, f] = h$，所以$L \cong \mathfrak{sl}_2$。

反之，假设对每个$x$，都有$\lambda = 0$。那么每个$\operatorname{ad} x$都是幂零的。取$x \ne 0$。若$\operatorname{ad} x$的秩为$2$，则它的核为$\mathbb{C} x$，它就是一个大小为$3$的若尔当块。于是$(\operatorname{ad} x)^2$的像就是它的核$\mathbb{C} x$。所以存在某个$v$，使$[x, [x, v]] = x$。令$w = [x, v]$，则$[w, x] = -x$，且$\operatorname{ad} w$有特征值$-1$，矛盾。若$\operatorname{ad} x$的秩为$1$，则它的像是一条直线$\mathbb{C} u$，其中$u = [x, v]$。若$u = dx$，则$\operatorname{ad} v$在$x$上有特征值$-d \ne 0$，矛盾。否则$[x, u] = 0$，因为秩为$1$的幂零映射会把它的像映为零。于是$x, u, v$构成一组基。设$[u, v] = \alpha x + \beta u + \gamma v$。映射$\operatorname{ad} u$把$x$和$u$映为零，把$v$映到$[u, v]$，所以它的迹为$\gamma$，且$\gamma = 0$。现在每个括号都在$u$和$x$的张成空间中，所以$\dim L' \le 2$，矛盾。
:::

::: solution exr:lalg-su2
1. 由@def:matrix-exponential，得$(e^{tx})^{*} = e^{tx^{*}} = e^{-tx} = (e^{tx})^{-1}$。由@prop:lalg-det-exp，得$\det e^{tx} = e^{t \operatorname{tr} x} = 1$。所以$e^{tx} \in SU(2)$。条件都是实线性的，所以$\mathfrak{su}_2$是实空间。它对括号运算封闭：$[x, y]^{*} = [y^{*}, x^{*}] = [-y, -x] = -[x, y]$，且$\operatorname{tr}[x, y] = 0$。$\mathfrak{su}_2$中的矩阵的两行是$(ia, b + ic)$和$(-b + ic, -ia)$，其中$a, b, c$为实数，所以维数为$3$。
2. $\sigma_1 \sigma_2 = i\sigma_3$和$\sigma_2 \sigma_1 = -i\sigma_3$，所以$[\sigma_1, \sigma_2] = 2i\sigma_3$。同样地，$[\sigma_2, \sigma_3] = 2i\sigma_1$和$[\sigma_3, \sigma_1] = 2i\sigma_2$。然后$[u_1, u_2] = (-\tfrac{i}{2})^2 \cdot 2i\sigma_3 = -\tfrac{i}{2}\sigma_3 = u_3$，另外两个规则也以同样的方式得出。
3. $u_1$的两行是$(0, -\tfrac{i}{2})$和$(-\tfrac{i}{2}, 0)$。$u_2$的两行是$(0, -\tfrac12)$和$(\tfrac12, 0)$。$u_3 = \operatorname{diag}(-\tfrac{i}{2}, \tfrac{i}{2})$。这些是第1部分中$c = -\tfrac12$、$b = -\tfrac12$和$a = -\tfrac12$的情形，所以它们构成一组基。满足$u_k \mapsto L_k$的线性映射保持括号关系$[L_1, L_2] = L_3$、$[L_2, L_3] = L_1$和$[L_3, L_1] = L_2$，所以它是到$\mathfrak{so}_3$上的同构。
4. $-I$是酉矩阵，满足$\det(-I) = 1$，并且与一切元素可交换。设$g \in SO(3)$是中心元。它与$R_1 = \operatorname{diag}(1, -1, -1)$可交换，所以把$R_1$的特征子空间$\mathbb{R} \mathbf{e}_1$映到自身。同理，对$\operatorname{diag}(-1, 1, -1)$和$\operatorname{diag}(-1, -1, 1)$，$\mathbf{e}_2$和$\mathbf{e}_3$的特征子空间也保持不变。所以$g = \operatorname{diag}(d_1, d_2, d_3)$，其中$d_i = \pm 1$。满足$P\mathbf{e}_1 = \mathbf{e}_2$、$P\mathbf{e}_2 = \mathbf{e}_3$、$P\mathbf{e}_3 = \mathbf{e}_1$的矩阵$P$属于$SO(3)$。于是$gP\mathbf{e}_1 = d_2 \mathbf{e}_2$且$Pg\mathbf{e}_1 = d_1 \mathbf{e}_2$，所以$d_1 = d_2$；同理$d_2 = d_3$。由于对$3 \times 3$矩阵有$\det(-I) = -1$，所以$g = I$。群的同构把中心映到中心，但$SU(2)$的中心至少含有两个元素$\pm I$，而$SO(3)$的中心只有一个。
:::

::: solution exr:lalg-sl3-compute
在$64$个有序对中，$42$个的括号非零。其余的有：$8$对$(u, u)$；$(h_1, h_2)$和$(h_2, h_1)$这两对；以及$12$个形如$[E_{12}, E_{13}] = 0$的单位有序对。非零常数共有$44$个。每个非零括号对应一个非零常数，只有$[E_{13}, E_{31}] = h_1 + h_2$和$[E_{31}, E_{13}] = -h_1 - h_2$对应两个。非零值有$1$、$-1$、$2$和$-2$。例如$[h_1, E_{12}] = 2E_{12}$、$[h_1, E_{13}] = E_{13}$和$[E_{12}, E_{21}] = h_1$。然后@alg:lalg-jacobi检验全部$512$个有序三元组，没有发现失败。`examples/A9/brackets`中的检验`TestSL3Jacobi`核对这些计数。
:::

::: solution exr:lalg-cross-lean
```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  exact jacobi_cross u v w
```

`jacobi_cross u v w`项在Mathlib中称为@eq:lalg-cross-jacobi。
:::
