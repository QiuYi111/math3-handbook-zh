---
title: 原子
---

::: definition def:hhs-atom (原子) {lean="none: Mathlib has no atoms and no Hardy spaces of functions on the space"}
一个**$H^1$原子**是定义在$\mathbb{R}^n$上的可测函数$a$，对于某个立方体$Q$有

1. 在$Q$外，$a = 0$；
2. $|a| \le \frac{1}{|Q|}$ 几乎处处；
3. $\int a \, dx = 0$.
:::

所以每个原子都满足$\lVert a \rVert_1 \le 1$。@fig:hhs-atoms显示了三个原子。

::: figure fig:hhs-atoms {fig=n13-hhs-atoms width=0.95}
三个$H^1$原子，位于区间$[0, 1]$、$[2, 4]$和$[5, 9]$。虚线矩形表示边界$\pm \frac{1}{|Q|}$。每个的面积为$2$。
:::

若$a_1, a_2, \dots$为原子且$\sum_j |c_j| < \infty$，则$\sum_j c_j a_j$在$L^1(\mathbb{R}^n)$上绝对收敛。一个函数可以有这种表示的多种形式，因此我们取下确界。

::: definition def:hhs-hardy-space (空间 $H^1$) {lean="none: Mathlib has no Hardy spaces of functions on the space"}
**实Hardy空间** $H^1(\mathbb{R}^n)$是所有函数的集合
$$ f = \sum_{j=1}^\infty c_j a_j , \qquad a_j \text{ atoms} , \quad c_j \in \mathbb{C} , \quad \sum_j |c_j| < \infty , $$ {#eq:hhs-decomposition}
其中级数在 $L^1(\mathbb{R}^n)$处收敛。我们称 @eq:hhs-decomposition为 $f$的一个**原子分解**。范数是 $\lVert f \rVert_{H^1} = \inf \sum_j |c_j|$，其中下确界取遍 $f$的所有原子分解（有限或无限）。
:::

如果$f$是实数，我们可以取$c_j a_j$的实部。每个$\operatorname{Re}(c_j a_j)$是$|c_j|$倍的一个实原子，因此实函数只需实原子和实$c_j$。

::: proposition prop:hhs-complete (空间$H^1$是完备的) {lean="none: new; Mathlib has no atomic Hardy space"}
1. $H^1(\mathbb{R}^n)$是巴拿赫空间，具有$\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$和$\int f \, dx = 0$关于$f \in H^1$的性质。
2. 级数@eq:hhs-decomposition在$H^1$中收敛。因此，原子倍数的有限和在$H^1$中是稠密的。
:::

::: proof
*第一部分.* 对每个分解 $\lVert f \rVert_1 \le \sum_j |c_j|$，有 $\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$。积分在 $L^1$上连续，并且对原子是 $0$。若 $\lVert f \rVert_{H^1} = 0$，则 $f = 0$。两个分解合起来构成一个级数，这给出了三角不等式。

为完整性起见，令 $\sum_i \lVert f_i \rVert_{H^1} < \infty$。由 @thm:nsp-absolute-series可知，只需证明 $\sum_i f_i$在 $H^1$中收敛。对每个 $i$，选取一个分解 $f_i = \sum_j c_{ij} a_{ij}$，满足 $\sum_j |c_{ij}| \le \lVert f_i \rVert_{H^1} + 2^{-i}$。所有项 $c_{ij} a_{ij}$ 组成一个原子分解，因为 $\sum_{i,j} |c_{ij}| < \infty$。其和 $f$ 属于 $H^1$，且 $f = \sum_i f_i$ 属于 $L^1$。函数 $f - \sum_{i \le m} f_i$ 有如下分解，其各项对应于 $i > m$。因此其范数至多为 $\sum_{i > m} (\lVert f_i \rVert_{H^1} + 2^{-i}) \to 0$。

*第二部分.* 剩余部分$\sum_{j > m} c_j a_j$是原子分解，因此其范数至多为$\sum_{j > m} |c_j|$。
:::

::: example ex:hhs-telescoping (可以抵消的和)
设 $h_j = 2^{-j} \, 1_{[0, 2^j)}$ 在直线上。则 $h_j - h_{j+1}$ 是 $2^{-j-1}$ 在 $[0, 2^j)$ 上且在 $-2^{-j-1}$ 上 $[2^j, 2^{j+1})$。这是 $[0, 2^{j+1})$ 上的一个原子，且
$$ 1_{[0, 1)} - 2^{-m} \, 1_{[0, 2^m)} = \sum_{j=0}^{m-1} (h_j - h_{j+1}) $$ {#eq:hhs-telescoping}
是一个$m$原子的和（@fig:hhs-telescoping）。对于$N = 2^m - 1$，块$1_{[N, N+1)}$是$1_{[0, 1)}$在$[0, 2^m)$中的镜像。我们减去这个和的镜像，宽块相互抵消。所以$\lVert 1_{[0, 1)} - 1_{[N, N+1)} \rVert_{H^1} \le 2m = 2 \log_2 (N + 1)$。
:::

::: figure fig:hhs-telescoping {fig=n13-hhs-telescoping width=0.95}
函数$1_{[0, 1)} - \frac18 1_{[0, 8)}$（左上角）及其三个原子$h_0 - h_1$、$h_1 - h_2$和$h_2 - h_3$，其和即为该函数。
:::

## 二元原子

何时一个给定函数具有这样的分解？下一个引理在单个立方体中回答这个问题，其证明是第8.4节的范例。对于$f \in L^1(Q)$，令$M_Q f(x)$为$|f_R|$在所有满足$x \in R$的$R \in \mathcal{D}(Q)$上的上确界，其中$\mathcal{D}(Q)$是$Q$的dyadic立方体族（第7.3节）。绝对值位于平均值之外，因此$f$可在$f_R$中抵消。

::: lemma lem:hhs-dyadic (立方体中的原子) {lean="none: new; the dyadic case can go to the Lean file of the volume"}
设$Q$为一个立方体，设$f \in L^1(\mathbb{R}^n)$为$0$在$Q$之外，且具有$\int f = 0$和$\int_Q M_Q f \, dx < \infty$。则$f = \sum_j c_j a_j$，其中$a_j$是位于$\mathcal{D}(Q)$立方体上的原子，且
$$ \lVert f \rVert_{H^1} \le \sum_j |c_j| \le 6 \cdot 2^n \int_Q M_Q f \, dx . $$ {#eq:hhs-dyadic}
:::

对于每个高度$2^k$，我们用其在立方体上的平均值替代$f$，当$f$的平均值变得过大时如此处理。原子是两个这样的函数的差。

::: proof
设$k \in \mathbb{Z}$。我们选取具有这一性质的最大立方体$R \in \mathcal{D}(Q)$：$|f_R| > 2^k$，或$|f_{R'}| > 2^k$对于$R$的子立方体$R'$。设$O_k$为它们的并集。若$R \ne Q$被选中，则$R$的父立方体不具有该性质，因此$|f_R| \le 2^k$。对于$R = Q$，这成立是因为$f_Q = 0$。因此，所选立方体有一个子立方体满足$M_Q f > 2^k$，且
$$ |O_k| \le 2^n \, |\{ M_Q f > 2^k \}| . $$ {#eq:hhs-open-sets}
在每个选定的$R$上取$g_k = f_R$，并在$O_k$外取$g_k = f$。在$x \in Q \setminus O_k$处，所有立方体$R \ni x$都有$|f_R| \le 2^k$。因此由@prop:ldiff-nicely，$|g_k| \le 2^k$几乎处处成立。

*原子。* $k + 1$的性质蕴含$k$的性质。因此，每一个用于$k + 1$的立方体都包含在一个用于$k$的立方体$R$中。在$O_k$之外，有$g_{k+1} = f = g_k$。在$R$上，$g_{k+1}$和$g_k$都有积分$\int_R f$，因为我们用$R$内各立方体上的平均值代替了$f$。所以$(g_{k+1} - g_k) 1_R$具有积分$0$和界$3 \cdot 2^k$，且它是$R$上的一个原子的$3 \cdot 2^k |R|$倍。

*系数之和。* 由@eq:hhs-open-sets可知它为
$$ \sum_{k \in \mathbb{Z}} 3 \cdot 2^k |O_k| \le 3 \cdot 2^n \int_Q \sum_{k \, : \, 2^k < M_Q f(x)} 2^k \, dx \le 6 \cdot 2^n \int_Q M_Q f \, dx . $$

*原子之和。* 这些原子构成的级数在$L^1$中收敛，其在$k$上的部分和为$g_{m+1} - g_{-m}$。我们有$|g_{-m}| \le 2^{-m}$。另外，由@eq:hhs-open-sets可知$|O_m| \to 0$，且集合$O_m$递减，因此$g_{m+1} \to f$几乎处处成立。故该和为$f$。
:::

::: proposition prop:hhs-l2-atoms ($L^q$中的原子) {lean="none: new; Mathlib has no atoms"}
设$1 < q \le \infty$，设$Q$为一个立方体，设$a \in L^q(\mathbb{R}^n)$在$Q$之外为$0$，且具有$\int a = 0$和$\lVert a \rVert_q \le |Q|^{1/q - 1}$。则$\lVert a \rVert_{H^1} \le 6 \cdot 2^n q'$，其中$q' = \frac{q}{q - 1}$。因此，具有$\sum |c_j| < \infty$的此类函数之和构成同一个空间$H^1$，并具有等价范数。
:::

由@lem:hhs-dyadic可知，我们只需估计$M_Q a$的积分，而@exr:hhs-l2-atoms完成了这一点。我们称这些函数为$L^q$原子。因此，每个具有紧支集、满足$f \in L^q$和$q > 1$的$\int f = 0$都属于$H^1$。对于$q = 1$，这不成立。

::: example ex:hhs-not-hardy (积分$0$还不够。)
令$f(y) = \frac{1}{y \log^2 y}$在$(0, \frac12)$上，$f = - \frac{1}{\log 2}$在$(1, 2)$上，其他处$f = 0$。由于$\int_0^{1/2} \frac{dy}{y \log^2 y} = \frac{1}{\log 2}$，$f$的积分为$0$。对于$0 < x < \frac12$，其在$(0, \frac12)$上的部分如@eq:hht-not-integrable所示给出
$$ |Hf(-x)| \ge \frac{1}{2 \pi x \, |\log x|} - \frac{1}{\pi \log 2} \int_1^2 \frac{dy}{x + y} \ge \frac{1}{2 \pi x \, |\log x|} - \frac1\pi . $$
右边在$0$附近不可积，所以$Hf \notin L^1(\mathbb{R})$。由@thm:hhs-singular，$H$将$H^1$映射到$L^1$。因此$f \notin H^1$。
:::

::: check chk:hhs-atoms
1. 设$a$为一个原子，$|c| \le 1$。$ca$是原子吗？两个位于不相交立方体上的原子之和是原子吗？
2. 为什么@prop:hhs-complete需要无穷多项的分解？
3. 求$M_Q f$，其中$Q = [0, 1)$，$f = 1$在$[0, \frac12)$上，$f = -1$在$[\frac12, 1)$上。
:::
