---
title: 周长极小集
---

从现在起$n \ge 2$，且$U \subset \mathbb{R}^n$是开集。在$U$中具有局部有限周长的集合$E \subset \mathbb{R}^n$有外法向$\nu_E$和约化边界$\partial^*E \subset U$（@def:fper-reduced-boundary）。

## 真正起作用的边界

周长“看不见”零测集，但拓扑边界看得见。因此，我们先在所有与$E$几乎处处相等的集合中选一个好集合。令$U_1$为所有$x \in U$构成的集合：对某个$r > 0$，有$|B(x, r) \setminus E| = 0$。再令$U_0$为所有$x \in U$构成的集合：对某个$r > 0$，有$|B(x, r) \cap E| = 0$。这两个集合都是开集，且互不相交，而$U_1 \setminus E$和$U_0 \cap E$是零测集。我们把$U_1$加入$E$，并去掉$U_0$。对于这个新集合（仍记为$E$），
$$ U \cap \partial E = \{ x \in U : 0 < |E \cap B(x, r)| < |B(x, r)| \text{ for all } r > 0 \} . $$ {#eq:mnsr-boundary}
这就是$|D1_E|$在$U$中的支撑。事实上，若对某个球$B \subset U$有$|D1_E|(B) = 0$，则由@thm:fper-relative，有$|E \cap B| = 0$或$|B \setminus E| = 0$。反之，$D1_E = 0$在$U_0$中以及在$U_1$中都成立。*本章中的所有集合都是Borel集，且满足*@eq:mnsr-boundary。Borel集总能取到，因为每个可测集都与某个Borel集只相差一个零测集。

::: definition def:mnsr-minimizer (周长极小集) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$在$U$中具有局部有限周长。若下面成立，就称集合$E$是$U$中的**周长极小集**：
$$ P(E; W) \le P(F; W) $$ {#eq:mnsr-minimizer}
其中$W \Subset U$是开集，$F$是可测集，且$E \Delta F$的闭包是$W$的紧子集。这样的集合$F$称为$W$中的一个*竞争集*。
:::

我们简称为*极小集*。允许$P(F; W) = \infty$取此值。若它是有限的，则$F$在$U$中具有局部有限周长，因为$F$在紧集$A = \overline{E \Delta F}$之外与$E$相同。在$U \setminus A$上，测度$|D1_E|$与$|D1_F|$一致。因此@eq:mnsr-minimizer表示
$$ P(E; A) \le P(F; A) , $$ {#eq:mnsr-compact-form}
且$W \supset A$的选取无关紧要。空集与$\mathbb{R}^n$都是极小集。半空间在$\mathbb{R}^n$中是极小集（@exr:mnsr-half-space），并用$E$可知其补集也是极小集。第11.1节中的集合则不是。

::: example ex:mnsr-strip (一条带状区域)
设$E = \{ 0 < x_2 < d \}$在平面上。从$E$中移除矩形$[0, L] \times (0, d)$。边界失去两条长度为$L$的边，并增加两条长度为$d$的边。因此，若$U$包含一个闭矩形$[p, p + L] \times [0, d]$，且满足$L > d$，则该条带不是$U$的极小周长集。这两条线各自是某个极小周长集的边界，但它们的并集不是。*最小周长是整个边界的性质，而非其局部部分的性质。*
:::

## 小球中的估计

设$x \in U$，$\overline{B}(x, R) \subset U$。当$r < R$时，记$B_r = B(x, r)$。我们需要求$E \setminus B_r$的周长。设$r$是@lem:fper-cut的半径之一，这些半径几乎都是半径。设$X$是开集$W$中具有紧支集的$C^1$类向量场，其中$\overline{B}_r \subset W \Subset U$，并设$|X| \le 1$。我们从$E$的公式@eq:fper-normal中减去@eq:fper-cut：
$$ \int_{E \setminus B_r} \operatorname{div} X \, dy = \int_{W \setminus B_r} X \cdot \nu_E \, d|D1_E| - \int_{E \cap \partial B_r} X \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1} . $$
对$X$取上确界得到
$$ P(E \setminus B_r; W) \le P(E; W \setminus B_r) + \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:mnsr-outside}
若$E$是极小集，则$E \setminus B_r$是竞争集，于是得到
$$ P(E; B_r) \le \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:mnsr-cap-bound}
用文字表述：球内的边界部分的面积最多等于封住孔的帽状区域的面积（@fig:mnsr-density）。

::: figure fig:mnsr-density {fig=n20-mnsr-density width=0.95}
(a) 集合$E$以及边界点周围的一个球。 (b) 竞争集$E \setminus B_r$。它失去球内的边界，并增加弧$E \cap \partial B_r$。 (c) 半平面的体积$|E \cap B_r|$以及@prop:mnsr-density的下界$r^2/2$。
:::

::: proposition prop:mnsr-density (密度的上下界) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是$U$中的极小集，并设$\overline{B}(x, r) \subset U$。

1. $P(E; B(x, r)) \le n \omega_n r^{n-1}$.
2. 若$x \in \partial E$，则$|E \cap B(x, r)| \ge c_n r^n$，且$|B(x, r) \setminus E| \ge c_n r^n$，其中$c_n = n^{-n/2}$。
3. 若$x \in \partial E$，则$P(E; B(x, r)) \ge c'_n r^{n-1}$，其中$c'_n > 0$只依赖于$n$。
:::

::: proof
第一部分：取 $R > r$ 与 $\overline{B}(x, R) \subset U$。由 @eq:mnsr-cap-bound 得 $P(E; B_\rho) \le \mathcal{H}^{n-1}(\partial B_\rho) = n \omega_n \rho^{n-1}$ 对几乎每一个 $\rho \in (r, R)$ 成立。令 $\rho \to r$。

*第二部分.* 设 $m(\rho) = |E \cap B_\rho|$ 对于 $0 < \rho \le r$。该函数是利普希茨函数，且 $m'(\rho) = \mathcal{H}^{n-1}(E \cap \partial B_\rho)$ 几乎对所有 $\rho$ 成立。由 @eq:mnsr-boundary $m(\rho) > 0$。等周不等式（@cor:fper-isoperimetric），@lem:fper-cut 和 @eq:mnsr-cap-bound 给出，几乎对所有 $\rho$ 成立。
$$ m^{(n-1)/n} \le \frac{P(E \cap B_\rho)}{2\sqrt n} = \frac{P(E; B_\rho) + m'}{2\sqrt n} \le \frac{m'}{\sqrt n} . $$ {#eq:mnsr-volume-ode}
所以 $\big( m^{1/n} \big)' = \frac1n m^{1/n - 1} m' \ge \frac{1}{\sqrt n}$。函数 $m^{1/n}$在每个区间 $[\rho_0, r]$上关于 $\rho_0 > 0$是利普希茨连续的，并且当 $\rho \to 0$时趋近于 $0$。因此 $m(r)^{1/n} \ge \frac{r}{\sqrt n}$。$E$的补集是一个具有相同边界的极小值，因此它具有相同的上界。

*第三部分.* 由第二部分及@thm:fper-relative$(c_n r^n)^{(n-1)/n} \le C(n) \, P(E; B(x, r))$可知。
:::

第七章求出的最佳等周常数，使第二部分中的界$n^{-n/2}$可以由$2^{-n} \omega_n$替代。当$n = 2$时，这是$0.785$，而不是$0.5$。我们只需要这些界为正。

::: example ex:mnsr-half-space (半空间的常数)
设$E$为一个半空间且$x \in \partial E$。则$|E \cap B(x, r)| = \frac{\omega_n}{2} r^n$和$P(E; B(x, r)) = \omega_{n-1} r^{n-1}$。

| $n$ | $n^{-n/2}$ | $\omega_n / 2$ | $\omega_{n-1}$ | $n \omega_n$ |
| --- | --- | --- | --- | --- |
| $2$ | $0.50000$ | $1.57080$ | $2.00000$ | $6.28319$ |
| $3$ | $0.19245$ | $2.09440$ | $3.14159$ | $12.56637$ |
| $4$ | $0.06250$ | $2.46740$ | $4.18879$ | $19.73921$ |
| $8$ | $0.00024$ | $2.02936$ | $4.72477$ | $32.46970$ |

@prop:mnsr-density中的界与这些值相差很远。在第11.5节中，我们求出了周长的最佳下界：它是$\omega_{n-1} r^{n-1}$。@exr:mnsr-upper-bound把上界改进了$\frac12$倍。
:::

::: corollary cor:mnsr-boundary (各种边界一致)
设$E$是$U$中的极小集。则$\mathcal{H}^{n-1}\big( (U \cap \partial E) \setminus \partial^*E \big) = 0$且$|D1_E| = \mathcal{H}^{n-1} \llcorner (U \cap \partial E)$。
:::

::: proof
由@prop:mnsr-density的第2部分可知，$U \cap \partial E$中的任意一点对$0$或$1$在$E$上均无密度。因此$U \cap \partial E \subset \partial^eE$，而@thm:fper-federer给出了第一个结论。它结合@thm:fper-degiorgi可推出第二个结论。
:::

对于一般的有限周长集，这不成立。例如，@ex:fper-dense中的集合，其拓扑边界具有无限面积。

## 极小集的极限

若对每个紧集$K \subset U$都有$|(E_j \Delta E) \cap K| \to 0$，则称$E_j \to E$在$L^1_{\mathrm{loc}}(U)$中收敛。这些集合可能是在不同开集中的极小集。这对放大图像很重要，因为窗口会变大。

::: theorem thm:mnsr-compactness (极小集的紧性) {lean="none: Mathlib has no sets of finite perimeter"}
设$U_j$和$U$是开集，使得对所有充分大的$j$，$U$的每个紧子集都包含于$U_j$。设$E_j$是$U_j$中的极小集。

1. $E_j$的一个子列在$L^1_{\mathrm{loc}}(U)$中收敛于一个集合$E$。

现在假设$E_j \to E$在$L^1_{\mathrm{loc}}(U)$中。

2. 集合$E$是$U$中的极小集。
3. 作为$U$上的测度，$D1_{E_j} \to D1_E$和$|D1_{E_j}| \to |D1_E|$弱星收敛。因此对每个球$B \Subset U$（其中$P(E; \partial B) = 0$），有$P(E_j; B) \to P(E; B)$。
4. 若$x_j \in \partial E_j$且$x_j \to x \in U$，则$x \in \partial E$。$U \cap \partial E$的每个点都是点列$x_j \in \partial E_j$的极限。对紧集$K \subset U$和$\varepsilon > 0$，当$j$充分大时：对$K \cap \partial E_j$的每个点，都能找到到$\partial E$的距离小于$\varepsilon$的点；对$K \cap \partial E$的每个点，都能找到到$\partial E_j$的距离小于$\varepsilon$的点。
:::

最重要的情况是$U_j = U$，以及$U = \mathbb{R}^n$，其中$U_j = B(0, R_j)$，且$R_j \to \infty$。

::: proof
*第一部分.* 一个紧集 $K \subset U$ 可被球 $B(x, r)$ 有限覆盖，且满足 $\overline{B}(x, r) \subset U$。根据 @prop:mnsr-density 的第一部分，当 $j$ 足够大时，数值 $P(E_j; B(x, r))$ 是有界的。因此，由 @thm:fper-compactness 的第二部分，并对增长的紧集采用对角序列，可得局部有限周长的极限 $E$。

*比较。* 设$F$是$U$中的局部有限周长集，且$A = \overline{E \Delta F}$是$U$的紧子集。设$W \Subset U$是开集，且$A \subset W$。取$\eta \in C_c^\infty(W)$，满足$0 \le \eta \le 1$，且在$A$的一个邻域内$\eta = 1$。我们粘合的是函数，而不是集合：
$$ u_j = \eta \, 1_F + (1 - \eta) \, 1_{E_j} , \qquad |Du_j| \le \eta \, |D1_F| + (1 - \eta) \, |D1_{E_j}| + |\nabla\eta| \, |1_F - 1_{E_j}| \, dx . $$ {#eq:mnsr-glue}
第二个公式由乘积法则$D(\eta v) = \eta \, Dv + v \nabla\eta \, dx$得出。我们有$0 \le u_j \le 1$。由@thm:fper-coarea得$|Du_j|(W) = \int_0^1 P(\{ u_j > t \}; W) \, dt$。当$0 < t < 1$时，集合$\{ u_j > t \}$在$\eta$的支集之外与$E_j$相同，因此，当$\overline{W} \subset U_j$时，它是$W$中$E_j$的竞争集。于是$P(E_j; W) \le |Du_j|(W)$。数$P(E_j; W)$是有限的。减去$\int_W (1 - \eta) \, d|D1_{E_j}|$，便得到
$$ \int \eta \, d|D1_{E_j}| \le \int \eta \, d|D1_F| + \sup |\nabla\eta| \cdot \big| (E_j \Delta E) \cap \operatorname{supp} \eta \big| . $$ {#eq:mnsr-comparison}
在最后一项中，我们用了如下事实：在$A$外$F = E$，且在$A$上$\nabla\eta = 0$。这一项趋于$0$。

*第3部分。* 取$F = E$和$A = \emptyset$。则对每个满足$0 \le \eta \le 1$和$\limsup_j \int \eta \, d|D1_{E_j}| \le \int \eta \, d|D1_E|$的$\eta \in C_c^\infty(U)$，@eq:mnsr-comparison成立。另一方面，集合$\{ \eta > t \}$是开的。因此，由@prop:fper-semicontinuous以及Fatou引理（@thm:mct-fatou）可得
$$ \int \eta \, d|D1_E| = \int_0^1 |D1_E|(\{ \eta > t \}) \, dt \le \liminf_{j \to \infty} \int \eta \, d|D1_{E_j}| . $$
因此，对于光滑的$\eta \ge 0$，积分收敛。质量在紧集上有界，且$C_c(U)$中的每个函数都是这样$\eta$的均匀极限，其支撑集包含在一个紧集中。所以$|D1_{E_j}| \to |D1_E|$弱*收敛，且$D1_{E_j} \to D1_E$由@prop:fper-semicontinuous得出。关于球的陈述是@prop:hcov-weak-limits。

*第2部分。* 设$F$是$E$的竞争集，且$P(F; W) < \infty$。在@eq:mnsr-comparison中令$j \to \infty$。由第3部分得$\int \eta \, d|D1_E| \le \int \eta \, d|D1_F|$。在$A$之外，两个测度相同，且在$A$上$\eta = 1$。因此$P(E; A) \le P(F; A)$，即@eq:mnsr-compact-form。

*第4部分。* 设$x_j \in \partial E_j$且$x_j \to x \in U$。取$r > 0$，满足$\overline{B}(x, 2r) \subset U$。当$j$充分大时，球$B(x_j, r)$包含于$B(x, 2r)$。因此由@prop:mnsr-density得$|E_j \cap B(x, 2r)| \ge c_n r^n$和$|B(x, 2r) \setminus E_j| \ge c_n r^n$。取极限后，$E$满足同样的界。这对所有充分小的$r$都成立，因此$x \in \partial E$。现在设$x \in U \cap \partial E$，并假设对无穷多个$j$，球$B(x, r) \Subset U$都不含$\partial E_j$的任何点。于是对这些$j$，有$P(E_j; B(x, r)) = 0$，且由@prop:fper-semicontinuous得$P(E; B(x, r)) = 0$。但$x$在$|D1_E|$的支集中。一致结论也成立，因为$K \cap \partial E$和$K$是紧的：违反其中之一的点列有聚点在$K$中，这与已证的结论矛盾。
:::

有限周长集合的极限可能丢失周长，如@ex:vrfd-zigzag中的锯齿那样。*极限中的极小集不会丢失周长。* 本章几乎每个证明都用到第3部分。

::: check chk:mnsr-minimizers
1. 平面上的圆盘是$\mathbb{R}^2$中的极小集吗？它是否是某个边界点周围的小圆盘中的极小集？
2. 设$E$是$U$中的极小集，且$V \subset U$是开集。那么$E$是$V$中的极小集吗？
3. @thm:mnsr-compactness第4部分的证明在哪里用到了极小性？给出有限周长集$E_j$，使得$E_j \to \emptyset$在$L^1_{\mathrm{loc}}(\mathbb{R}^2)$中成立，并且对每个$j$都有$0 \in \partial E_j$。
:::
