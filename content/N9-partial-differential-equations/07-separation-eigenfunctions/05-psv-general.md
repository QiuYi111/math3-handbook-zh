---
title: 任意有界开集
---

对于L形板，或边沿粗糙的板，没有公式能给出特征函数。我们现在证明，对每个有界开集$U \subset \mathbb{R}^n$、$U \ne \varnothing$，即使边界无任何条件，特征函数也存在。首先需回答两个问题：我们在哪个空间中寻找特征函数？对于粗糙边界，“$u = 0$在$\partial U$上”是什么意思？

## 能量空间

::: definition def:psv-energy (能量空间)
**能量空间** $V(U)$ 是所有这样的 $u \in L^2(U)$ 组成的集合：存在函数 $v_j \in C_c^\infty(U)$，使得 $v_j \to u$ 在 $L^2(U)$ 中成立，并且每个序列 $\partial_i v_j$，$1 \le i \le n$，都在 $L^2(U)$ 中收敛。这些极限构成向量 $\nabla u$。对 $u, v \in V(U)$，令 $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$。
:::

::: lean def:psv-energy
:::

向量 $\nabla u$ 与所取的序列无关。设 $F_i$ 为 $\partial_i v_j$ 的极限，并设 $\psi \in C_c^\infty(U)$。对 $v_j$ 用分部积分，再令 $j \to \infty$，这一步由柯西—施瓦茨不等式保证，便得到
$$ \int_U F_i \, \psi \, dx = -\int_U u \, \partial_i \psi \, dx . $$ {#eq:psv-gradient}
右边仅包含$u$，且测试函数在$L^2(U)$中是稠密的（@thm:lcvx-mollifier-density）。因此$u$决定了$F_i$。

$V(U)$的函数是趋于零的函数在$\partial U$附近的极限。这便是我们对边界上$0$值的定义。它不需要在任何单个边界点上有定义。N11将此空间称为$H_0^1(U)$。

::: proposition prop:psv-poincare (零边界值情形的庞加莱不等式) {lean="none: Mathlib has no Poincare inequality for functions with zero boundary values"}
设$U$位于两个距离为$d$的平行平面之间。则
$$ \int_U u^2 \, dx \le \Big( \frac d\pi \Big)^2 D(u, u) \qquad \text{for all } u \in V(U) , $$ {#eq:psv-poincare}
并且 $V(U)$ 配上内积 $D$ 构成一个希尔伯特空间。
:::

这就是**零边界值情形的庞加莱不等式**，@exr:psv-poincare 要求给出证明。一个在边界上为 $0$ 的函数，取值大就必有大的梯度。

::: definition def:psv-eigenvalue (狄利克雷特征值)
一个数$\lambda$是$U$的**狄利克雷特征值**，如果存在$u \in V(U)$、$u \ne 0$，使得
$$ D(u, v) = \lambda \int_U u v \, dx \qquad \text{for all } v \in V(U) . $$ {#eq:psv-weak-eigen}
这样的$u$是$\lambda$的特征函数。
:::

::: lean def:psv-eigenvalue
:::

选择$v = u$得到$\lambda > 0$。如果$u$和$v$是$\lambda \ne \mu$的本征函数，则$\lambda \langle u, v \rangle = D(u, v) = \mu \langle u, v \rangle$，因此它们在$L^2(U)$中正交。

::: proposition prop:psv-classical (经典本征函数) {lean="none: needs the Green identity on a bounded domain and elliptic regularity, which Mathlib does not have"}
设 $u$ 在 $\overline U$ 上连续，在 $U$ 内属于 $C^2$ 类，并在 $\partial U$ 上满足 $u = 0$，且 $\int_U |\nabla u|^2 \, dx < \infty$。则 $u \in V(U)$ 具有通常意义的梯度。如果另有 $-\Delta u = \lambda u$ 在 $U$ 中成立，且 $u \ne 0$，那么 $u$ 是狄利克雷特征值 $\lambda$ 对应的特征函数。
:::

::: proof
取 $\eta \in C^\infty(\mathbb{R})$，满足 $\eta(s) = 0$（$|s| \le 1$）和 $\eta(s) = s$（$|s| \ge 2$），并令 $u_\varepsilon = \varepsilon \eta(u/\varepsilon)$。该函数在紧集 $\{ |u| \ge \varepsilon \} \subset U$ 外为 $0$，且 $u_\varepsilon \to u$ 一致成立。其梯度 $\eta'(u/\varepsilon) \nabla u$ 不超过 $C |\nabla u|$，在 $u \ne 0$ 处趋于 $\nabla u$。在满足 $u = 0$ 和 $\nabla u \ne 0$ 的点附近，集合 $\{ u = 0 \}$ 是一个图，因而是一个零测集。所以 $\nabla u_\varepsilon \to \nabla u$ 几乎处处成立，并由控制收敛定理在 $L^2(U)$ 中成立。$u_\varepsilon$ 的磨光版本是检验函数，它们连同其梯度一致收敛于 $u_\varepsilon$。因此 $u \in V(U)$。

对 $v \in C_c^\infty(U)$，分部积分给出 $D(u, v) = -\int_U \Delta u \, v \, dx = \lambda \langle u, v \rangle$。两端作为 $v$ 中的元素，在范数 $V(U)$ 下都是连续的，所以这对所有 $v \in V(U)$ 成立。
:::

所以 @prop:psv-rectangle 与正弦函数的乘积，以及 @thm:psv-disc 的乘积，按新定义都是特征函数。这两个系统都是完备的，而对应于另一个 $\lambda$ 的特征函数将与它们全部正交。所以方盒与圆盘的清单都是完整的清单。

## 存在性

::: theorem thm:psv-eigenfunctions (有界开集的特征函数) {lean="none: Mathlib has no Sobolev space H^1_0 of a bounded open set and no Rellich compactness theorem"}
设$U \subset \mathbb{R}^n$有界、开且非空。

1. 狄利克雷特征值构成一个序列 $0 < \lambda_1 \le \lambda_2 \le \cdots$，其中 $\lambda_k \to \infty$，每个特征值按其特征空间的有限维数重复出现。$\varphi_k$ 是 $\lambda_k$ 对应的特征函数，它们构成 $L^2(U)$ 的完备正交归一系。
2. 改变零测集上的取值后，每个 $\varphi_k$ 在 $U$ 内属于 $C^\infty$ 类，并且在那里满足 $-\Delta \varphi_k = \lambda_k \varphi_k$。
3. 设 $u = \sum c_k \varphi_k \in L^2(U)$。则 $u \in V(U)$ 当且仅当 $\sum \lambda_k c_k^2 < \infty$。此时 $D(u, u) = \sum \lambda_k c_k^2$，且该级数不但收敛到 $u$，也在 $V(U)$ 中收敛。
:::

证明分四步。

1. 在 $V(U)$ 中用 Riesz–Fréchet 定理求解 $-\Delta u = f$。这给出一个算子 $G$，满足 $u = Gf$。
2. $V(U)$ 中的有界集在 $L^2(U)$ 中的闭包是紧的。所以 $G$ 是紧算子，由谱定理即得第1部分。
3. 由 Weyl 引理，函数 $e^{\sqrt\lambda s} u(x)$ 在 $U \times \mathbb{R}$ 中是调和的。这就得到第2部分。
4. 比较第3部分的两个内积。

::: proof
*第1步.* 设 $f \in L^2(U)$。由 @eq:psv-poincare，映射 $v \mapsto \langle f, v \rangle$ 是希尔伯特空间 $V(U)$ 上的有界线性泛函。因此由 @thm:hilb-riesz-frechet，恰有一个 $Gf \in V(U)$ 满足
$$ D(Gf, v) = \langle f, v \rangle \qquad \text{for all } v \in V(U) . $$ {#eq:psv-green-operator}
取 $v = Gf$ 得 $D(Gf, Gf) \le \lVert f \rVert \lVert Gf \rVert \le \frac d\pi \lVert f \rVert D(Gf, Gf)^{1/2}$。所以 $G$ 是从 $L^2(U)$ 到 $V(U)$ 的有界算子。由于 $\langle f, Gh \rangle = D(Gf, Gh)$，$G$ 在 $L^2(U)$ 上是自伴的。若 $Gf = 0$，则 $f$ 与所有检验函数正交，所以 $f = 0$。

*第2步.* 我们证明 $\mathcal{F} = \{ v \in V(U) : D(v, v) \le 1 \}$ 在 $L^2(U)$ 中的闭包是紧的。把其中的元素在 $\mathbb{R}^n$ 中用 $0$ 延拓。对 $p = 2$，我们验证 @thm:lsp-kolmogorov-riesz 的三个条件。

- 由 @eq:psv-poincare，$\mathcal{F}$ 在 $L^2(\mathbb{R}^n)$ 中有界。
- 对检验函数 $v$ 和 $h \in \mathbb{R}^n$，有 $v(x + h) - v(x) = \int_0^1 h \cdot \nabla v(x + th) \, dt$。由柯西—施瓦茨不等式和富比尼定理得 $\int |v(x + h) - v(x)|^2 dx \le |h|^2 D(v, v)$。取极限可知它对所有 $v \in V(U)$ 成立。所以平移是一致接近的。
- 在包含 $U$ 的球之外，尾部为 $0$。

所以 $G$ 是 $L^2(U)$ 上的紧算子。它是单射，由 @thm:cst-spectral，它有一组完备正交归一的特征向量 $\varphi_k$，满足 $G\varphi_k = \mu_k \varphi_k$。空间 $L^2(U)$ 是无限维的，所以序列是无限的，且 $\mu_k \to 0$。由 @eq:psv-green-operator，$Gu = \mu u$ 且 $\mu \ne 0$ 等价于（$D(u, v) = \frac1\mu \langle u, v \rangle$）对所有 $v$ 成立。所以狄利克雷特征值就是这些数 $\lambda_k = \frac{1}{\mu_k} > 0$，其特征子空间不变。

*第3步.* 设 $u$ 是 $\lambda$ 的特征函数，并设 $W(x, s) = e^{\sqrt\lambda s} u(x)$ 在 $U \times \mathbb{R}$ 上成立。我们验证 Weyl 引理的条件（@thm:plp-weyl）。设 $\psi \in C_c^\infty(U \times \mathbb{R})$。对每个固定的 $s$，函数 $\psi(\cdot, s)$ 是 $U$ 上的检验函数。由 @eq:psv-gradient，把 $\partial_i \psi$ 换成 $\psi$，再由 @eq:psv-weak-eigen，得
$$ \int_U u \, \Delta_x \psi \, dx = -D(u, \psi(\cdot, s)) = -\lambda \int_U u \, \psi \, dx . $$
在 $s$ 中分部积分两次，得 $\int_{\mathbb{R}} e^{\sqrt\lambda s} \psi_{ss} \, ds = \lambda \int_{\mathbb{R}} e^{\sqrt\lambda s} \psi \, ds$。将第一个恒等式乘以 $e^{\sqrt\lambda s}$ 并对 $s$ 积分。将第二个乘以 $u(x)$ 并对 $x$ 积分。由富比尼定理，两者之和为
$$ \int_{U \times \mathbb{R}} W \, ( \Delta_x \psi + \psi_{ss} ) \, dx \, ds = 0 . $$
因此，$W$在$U \times \mathbb{R}$上几乎处处等于一个调和函数$w$；由富比尼定理可知，存在$s_0$，使得对几乎所有的$x$都有$w(x, s_0) = e^{\sqrt\lambda s_0} u(x)$；因此，$u$几乎处处等于$\varphi(x) = e^{-\sqrt\lambda s_0} w(x, s_0)$，而后者属于$C^\infty$类；对于$U$上的每个检验函数$\psi$，我们得到$\int_U (\Delta\varphi + \lambda\varphi) \psi \, dx = 0$，从而得到$-\Delta\varphi = \lambda\varphi$。

*第4步.* 由 @eq:psv-weak-eigen，$D(\varphi_j, \varphi_k) = \lambda_j \langle \varphi_j, \varphi_k \rangle$。所以函数 $e_k = \lambda_k^{-1/2} \varphi_k$ 在 $V(U)$ 中正交归一。若对所有 $k$ 有 $D(u, \varphi_k) = 0$，则对所有 $k$ 有 $\langle u, \varphi_k \rangle = 0$，且 $u = 0$。所以它们在 $V(U)$ 中完备。对 $u \in V(U)$，有 $D(u, e_k) = \sqrt{\lambda_k} \, c_k$，帕塞瓦尔恒等式（@thm:hilb-parseval）给出 $D(u, u) = \sum \lambda_k c_k^2$，且收敛在 $V(U)$ 中进行。反过来，设 $\sum \lambda_k c_k^2 < \infty$。则 $\sum c_k \varphi_k$ 的部分和在 $V(U)$ 中构成柯西列。该极限在 $L^2(U)$ 中也是极限，所以它就是 $u$。
:::

从现在起，$\varphi_k$是第2部分的光滑函数。我们不声称$\varphi_k$在$\partial U$上连续。对于一个角朝内的集合，如@fig:psv-general所示，可以证明这一点，但$\varphi_1$的梯度在那里无界。如果一个圆盘失去它的圆心，那么$\varphi_k$不改变，而在这个新的边界点上，$\varphi_1$不趋于$0$。

## 第一个特征值

由第3部分可知，$D(u, u) = \sum \lambda_k c_k^2 \ge \lambda_1 \sum c_k^2 = \lambda_1 \lVert u \rVert^2$对$u \in V(U)$成立。等号仅当$\lambda_1$的特征函数或$u = 0$时成立。因此，$\frac{1}{\lambda_1}$是庞加莱不等式中的最佳常数。

::: proposition prop:psv-first (第一个特征函数) {lean="none: needs the Dirichlet eigenfunctions and the Harnack inequality, which Mathlib does not have"}
设$U$也连通。则特征值$\lambda_1$是简单的，即$\lambda_1 < \lambda_2$，且$\varphi_1$在$U$内无零点。对应其他特征值的每个特征函数都取正负两种符号。
:::

::: proof
*绝对值*。设$u \in V(U)$。我们证明$|u| \in V(U)$和$D(|u|, |u|) \le D(u, u)$。取如@def:psv-energy中$v_j \to u$的测试函数，并令$w_j = \sqrt{v_j^2 + j^{-2}} - \frac1j$。这些是测试函数，满足$\big| w_j - |v_j| \big| \le \frac1j$和$|\nabla w_j| \le |\nabla v_j|$。因此$w_j \to |u|$在$L^2(U)$中成立。对每个$K$，@thm:psv-eigenfunctions的第3部分给出
$$ \sum_{k \le K} \lambda_k \langle |u|, \varphi_k \rangle^2 = \lim_{j \to \infty} \sum_{k \le K} \lambda_k \langle w_j, \varphi_k \rangle^2 \le \lim_{j \to \infty} D(v_j, v_j) = D(u, u) . $$
令 $K \to \infty$，再使用第3部分。

*符号*。设$u$是$\lambda_1$的特征函数。则$D(|u|, |u|) \le \lambda_1 \lVert u \rVert^2$，因此等号成立，$|u|$也是$\lambda_1$的特征函数。由上面的第3步可知$e^{\sqrt{\lambda_1} s} |u(x)|$在$U \times \mathbb{R}$中是调和的。这个集合是连通的，且该函数是$\ge 0$。如果它在某点取$0$，它就会在该点取得最小值，由@thm:plp-strong-maximum可知它为常数，因此$u = 0$，矛盾。所以$u$没有零点，并且由于$U$连通，它只有一种符号。

*其余部分*。两个同号的函数不正交。因此，$\lambda_1$的特征空间维数为$1$。$\lambda \ne \lambda_1$的一个特征函数与$\varphi_1$正交，且不为$0$，因此它取正负两种符号。
:::

::: figure fig:psv-general {fig=n9-psv-general width=0.8}
用@sec:psv-computing中的方法，以步长$\frac{1}{40}$求得L形区域（即正方形$(0, 2)^2$去掉右上四分之一）的首个特征函数。线条表示最大值的等值线$0.1, 0.2, \dots, 0.9$。该函数在内部没有零点，正如@prop:psv-first所述。
:::

::: check chk:psv-general
1. 常数$1$在$L^2(U)$中。它在$V(U)$中吗？
2. 在步骤2的三个条件中，哪一个仍然适用于$\{ v \in C_c^\infty(\mathbb{R}^n) : D(v, v) \le 1 \}$？
3. 设$U$是由两个不相交的半径为$1$的圆盘组成的并集。$\lambda_1$和$\lambda_2$是什么？
4. $e^{\sqrt\lambda s} u$ 的哪个特性使得 $U \times \mathbb{R}$ 比 $U$ 更有用？
:::
