---
title: 任何度量
---

设 $\mu$ 是 $\mathbb{R}^n$ 上的 Radon 测度，并设 $f \in L^1_{\mathrm{loc}}(\mu)$。关于 $\mu$ 的中心最大函数是
$$ M_\mu f(x) = \sup_{r} \frac{1}{\mu(B_r(x))} \int_{B_r(x)} |f| \, d\mu , $$ {#eq:hmx-measure-maximal}
其中 $r$ 遍历满足 $\mu(B_r(x)) > 0$ 的半径（若没有这样的球，则取 $0$）。Vitali 引理把球 $B$ 换成 $3B$，而 $\mu(3B)$ 可能比 $\mu(B)$ 大得多。我们需要用这些球本身来覆盖。Besicovitch 定理能做到这一点，前提是每个要被覆盖的点都是它自己的球的中心。

## 一个例子首先

条件中的“中心”是必需的。设 $\mu$ 为平面上的测度：在 $0$ 处有质量 $1$，并在单位圆上的 $N$ 个等距点 $x_1, \dots, x_N$ 的每一点处也有质量。取 $f = 1_{\{0\}}$，于是 $\lVert f \rVert_{L^1(\mu)} = 1$。

*不要求圆心的圆盘。* 以 $0$ 到 $x_j$ 为直径的闭圆盘不含其他质量点。一个稍大的、与它同心的开圆盘包含 $0$ 和 $x_j$，仍不含其他质量。该开圆盘上 $f$ 的平均值是 $\frac12$。因此不要求圆心的最大函数在所有 $N + 1$ 个点处都至少为 $\frac12$；用常数 $C$ 的弱估计对每个 $\alpha < \frac12$ 给出 $N + 1 \le \frac{C}{\alpha}$。因此 $C \ge \frac{N + 1}{2}$，也就是对任何 $N$ 都没有常数能成立。

*以给定点为圆心的圆盘。* 以 $x_j$ 为圆心、包含 $0$ 的圆盘，其半径大于 $1$。因此，它包含的每个 $x_i$ 与 $x_j$ 的夹角至多为 $60°$，这样的点有 $1 + 2q$ 个，其中 $q = \lfloor N/6 \rfloor$。质量在 $0$ 处时，得到 $M_\mu f(x_j) = \frac{1}{2 + 2q}$。当 $N + 1 \le 6q + 6$ 成立时，对 $\alpha < M_\mu f(x_j)$ 有 $\alpha \, \mu\{M_\mu f > \alpha\} \le \frac{N + 1}{2 + 2q} \le 3$。更大的 $\alpha$ 时，集合中至多有点 $0$，乘积小于 $1$。这个上界不依赖于 $N$。

## 覆盖定理

::: theorem thm:hmx-besicovitch (贝西科维奇覆盖定理)
设$N_n = 50^n$。设$A \subseteq \mathbb{R}^n$有界，对每个$x \in A$，设$\bar{B}(x)$为以$x$为中心、半径为$r(x) > 0$的闭球。则存在$N_n$个可数子族$\mathcal{G}_1, \dots, \mathcal{G}_{N_n}$，使得每个$\mathcal{G}_i$中的球两两不相交，且所有$\mathcal{G}_i$中的球共同覆盖$A$。
:::

::: lean thm:hmx-besicovitch
:::

这就是**贝西科维奇覆盖定理**。我们依次选球：每次选一个中心尚未被覆盖、且半径接近最大的球。选出的球覆盖 $A$。每个球与在它之前选出的球中至多 $N_n$ 个相交，因此可以用 $N_n$ 种颜色给这些球染色，使同色的球互不相交。计数时，与后选球大小相近的球按体积比较，大得多的球按角度比较。

::: proof
可以假设 $A \ne \emptyset$。设 $R = \sup_A r(x)$。若 $R = \infty$，则存在 $\bar B(x)$，其半径大于 $A$ 的直径，并且覆盖 $A$。因此设 $R < \infty$。

*选择。* 令 $A_1 = A$。若 $A_k \ne \emptyset$，选 $x_k \in A_k$ 使 $r(x_k) > \frac34 \sup_{A_k} r$ 成立。记 $r_k = r(x_k)$ 和 $B_k = \bar{B}(x_k)$，并令 $A_{k+1} = A_k \setminus B_k$。若 $A_{k+1}$ 为空，则停止。对 $i < k$，点 $x_k$ 在 $A_{i+1} \subseteq A_i$ 中，因此 $|x_i - x_k| > r_i$ 且 $r_k < \frac43 r_i$。以 $x_k$ 为心、半径 $\frac13 r_k$ 的球互不相交，因为对 $i < k$ 有 $|x_i - x_k| > r_i = \frac13 r_i + \frac23 r_i > \frac13 r_i + \frac12 r_k$。

*这些球覆盖 $A$。* 如果选择过程停止，这显然成立。否则，圆心在 $\frac13 r_k$ 的互不相交的球落在某个有界集合内，因此 $r_k^n$ 的和有限，且 $r_k \to 0$。若某点 $x \in A$ 不属于任何 $B_k$，则对每个 $k$ 都有 $x \in A_k$，于是 $r(x) < \frac43 r_k \to 0$。这是不可能的。

*计数。* 固定 $k$，令 $I$ 为满足 $B_i$ 与 $B_k$ 相交的 $i < k$ 的集合。对 $i \in I$ 有 $|x_i - x_k| \le r_i + r_k$。经缩放和平移，可使 $x_k = 0$ 和 $r_k = 1$。此时对 $i \in I$ 有 $\frac34 < r_i < |x_i| \le r_i + 1$。

*满足 $r_i \le 9$ 的球。* 以 $x_i$ 为心、半径为 $\frac14 < \frac13 r_i$ 的球互不相交。它们位于以 $0$ 为心、半径为 $11$ 的球内，因为 $|x_i| + \frac14 \le 10 + \frac14$。比较体积得，这样的 $i$ 至多有 $44^n$ 个。

*满足 $r_i > 9$ 的球。* 取其中两个球，设 $i < j$，记 $a = |x_i|$，$b = |x_j|$。两者都大于 $9$。设 $\theta$ 为在 $0$ 处 $x_i$ 与 $x_j$ 的夹角。有 $|x_i - x_j| > r_i \ge a - 1$ 和 $b \le r_j + 1 < \frac43 r_i + 1 < \frac43 a + 1$。由余弦定理
$$ \cos\theta = \frac{a^2 + b^2 - |x_i - x_j|^2}{2ab} < \frac{a^2 + b^2 - (a - 1)^2}{2ab} = \frac{b^2 + 2a - 1}{2ab} < \frac{b}{2a} + \frac1b . $$
这里 $\frac{b}{2a} < \frac23 + \frac{1}{2a}$，所以 $\cos\theta < \frac23 + \frac{1}{18} + \frac19 = \frac56$。单位向量 $u_i = x_i / |x_i|$ 于是满足 $|u_i - u_j|^2 = 2 - 2\cos\theta > \frac13$，因此 $|u_i - u_j| > \frac12$。以 $u_i$ 为心、半径为 $\frac14$ 的球互不相交，并且都落在以 $0$ 为心、半径为 $\frac54$ 的球内。因此这样的 $i$ 至多有 $5^n$ 个。

*颜色。* 集合 $I$ 至多有 $44^n + 5^n \le 50^n - 1$ 个元素。依次处理 $k = 1, 2, \dots$，给 $B_k$ 从颜色 $1$ 到 $N_n$ 中选一种，使它与前面同色的 $B_i$（满足 $i \in I$）不同色。这样的颜色存在，因为 $I$ 的元素少于 $N_n$ 个。于是同色的两个球从不相交。令 $\mathcal{G}_i$ 为颜色 $i$ 的球组成的族。
:::

数 $50^n$ 远不是最好的，但只依赖于 $n$。对于圆心不在另一个圆内的闭圆盘，一个点 $p$ 至多属于五个。事实上，两个圆心的距离大于两个半径，因而大于两圆心到 $p$ 的距离。所以三角形中 $p$ 处的角最大，且大于 $60°$。@fig:hmx-besicovitch 说明恰有五个。

::: figure fig:hmx-besicovitch {fig=n13-hmx-besicovitch width=0.95}
左：五个圆盘半径从 $1$ 到 $1.3$，都围绕公共点 $p$。没有一个圆盘包含另一个圆盘的中心，且在 $p$ 处任意两个中心之间的最小夹角为 $70°$。右：一组 $40$ 个点按证明中的方法选取的圆盘。这些 $13$ 个圆盘覆盖该点集，平面内任一点至多落在 $3$ 个圆盘中，且 $3$ 种颜色足够。
:::

## 弱界

::: theorem thm:hmx-radon (关于Radon测度的最大定理) {lean="none: Mathlib has no maximal function for a Radon measure"}
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度，设$N_n$为@thm:hmx-besicovitch的个数。

1. $M_\mu f$对每个$f \in L^1_{\mathrm{loc}}(\mu)$都是Borel函数。
2. 对于$f \in L^1(\mu)$和$\alpha > 0$，$\mu\{M_\mu f > \alpha\} \le \frac{N_n}{\alpha} \lVert f \rVert_{L^1(\mu)}$。
3. 对于$1 < p < \infty$和$f \in L^p(\mu)$，$\lVert M_\mu f \rVert_{L^p(\mu)} \le 2 (N_n p')^{1/p} \lVert f \rVert_{L^p(\mu)}$，以及$M_\mu f \le \lVert f \rVert_{L^\infty(\mu)}$，适用于$p = \infty$。
:::

::: proof
*第一部分.* 设$\nu$为测度$\mu$，或密度为$|f|$的测度$\mu$。若$x_i \to x$成立，则对充分大的$i$，开球$B_r(x)$中的每个点都属于$B_r(x_i)$。因此由Fatou引理得$\nu(B_r(x)) \le \liminf_i \nu(B_r(x_i))$。于是$x \mapsto \nu(B_r(x))$是下半连续的，因而是Borel函数。式@eq:hmx-measure-maximal中的商是定义在Borel集$\{x : \mu(B_r(x)) > 0\}$上的Borel函数。对固定的$x$，$\mu(B_r(x))$和积分在$r$上都是左连续的，因此取有理半径得到的上确界相同。可数个Borel函数的上确界仍是Borel函数。

*第二部分.* 设 $\rho > 0$ 且 $A = \{M_\mu f > \alpha\} \cap B_\rho(0)$。对每个 $x \in A$，存在 $r$ 使得 $\int_{B_r(x)} |f| \, d\mu > \alpha \, \mu(B_r(x)) > 0$。当 $s$ 增至 $r$ 时，半径为 $s$ 的闭球趋于开球 $B_r(x)$，积分和测度都收敛。因此存在一个以 $x$ 为中心的闭球 $\bar{B}(x)$，满足 $\alpha \, \mu(\bar{B}(x)) < \int_{\bar{B}(x)} |f| \, d\mu$。

将@thm:hmx-besicovitch应用于$A$及这些球。同一族的球$\mathcal{G}_i$互不相交，因此它们积分之和至多为$\lVert f \rVert_1$，且
$$ \mu(A) \le \sum_{i=1}^{N_n} \sum_{\bar{B} \in \mathcal{G}_i} \mu(\bar{B}) \le \frac1\alpha \sum_{i=1}^{N_n} \sum_{\bar{B} \in \mathcal{G}_i} \int_{\bar{B}} |f| \, d\mu \le \frac{N_n}{\alpha} \lVert f \rVert_1 . $$
现在令 $\rho \to \infty$。

*第三部分.* $p = \infty$ 的情形显然成立，所以设 $p < \infty$。如同N6，我们在高度 $\frac\alpha2$ 处截取 $f$。设当 $|f| > \frac\alpha2$ 时 $f_1 = f$，其他情况 $f_1 = 0$。则 $f_1 \in L^1(\mu)$，因为 $|f_1| \le (\frac2\alpha)^{p-1} |f|^p$。$|f|$的每个平均值至多为 $\frac\alpha2$ 加上 $|f_1|$ 的平均值，因此
$$ \mu\{M_\mu f > \alpha\} \le \mu\Big\{ M_\mu f_1 > \frac\alpha2 \Big\} \le \frac{2N_n}{\alpha} \int_{\{|f| > \alpha/2\}} |f| \, d\mu . $$ {#eq:hmx-cut-bound}
将此式代入 @eq:hmx-layer-cake，并使用托内利定理：
$$ \int (M_\mu f)^p \, d\mu \le 2N_n p \int |f| \int_0^{2|f|} \alpha^{p-2} \, d\alpha \, d\mu = 2^p N_n p' \int |f|^p \, d\mu . $$
$p$次方根是这个说法。
:::

## 测度的导数

::: corollary cor:hmx-differentiation (Radon 测度的微分)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度。

1. 若$f \in L^1_{\mathrm{loc}}(\mu)$，则对$\mu$-几乎每一个$x$
$$ \lim_{r \to 0} \frac{1}{\mu(B_r(x))} \int_{B_r(x)} |f - f(x)| \, d\mu = 0 . $$ {#eq:hmx-measure-lebesgue}
2. 设$\nu$为Radon测度，其勒贝格分解为 $\nu = f\mu + \nu_s$，$\nu_s \perp \mu$（@thm:radn-lebesgue-decomposition），其中$f$是绝对连续部分的密度（@thm:radn-radon-nikodym）。则对 $\mu$-几乎每一个$x$
$$ \lim_{r \to 0} \frac{\nu(B_r(x))}{\mu(B_r(x))} = f(x) . $$ {#eq:hmx-measure-derivative}
:::

::: proof
满足对某个$r > 0$有$\mu(B_r(x)) = 0$的点$x$，落在某个测度为$0$、中心与半径均为有理数的球内。这样的球只有可数多个。因此，对几乎每一个$x$，所有商都有定义。

*第一部分.* $x \in B_\rho(0)$的断言只依赖于 $B_{\rho+1}(0)$ 中的 $f$，因此可以假设 $f \in L^1(\mu)$。设 $\Lambda f(x)$ 是 @eq:hmx-measure-lebesgue 中关于 $r \to 0$ 的均值的上极限。对 $g \in C_c(\mathbb{R}^n)$，由连续性有 $\Lambda g = 0$。故 $\Lambda f \le \Lambda(f - g) \le M_\mu(f - g) + |f - g|$。集合 $\{\Lambda f > 2\alpha\}$ 包含在 $\{M_\mu(f - g) > \alpha\}$ 与 $\{|f - g| > \alpha\}$ 的并集中。由 @thm:hmx-radon 和马尔可夫不等式，这个并集的测度至多为 $\frac{N_n + 1}{\alpha} \lVert f - g \rVert_1$。这样的 $g$ 在 $L^1(\mu)$ 中稠密（@thm:rmk-cc-dense），所以对每个 $\alpha$，$\{\Lambda f > 2\alpha\}$ 都落在一个测度为 $0$ 的集合中。取 $\alpha = 1, \frac12, \frac13, \dots$。

*第二部分.* 函数 $f$ 属于 $L^1_{\mathrm{loc}}(\mu)$，因为 $\nu$ 在有界集上有限。由第一部分，只需证明对 $\mu$-几乎每一个 $x$ 有 $\nu_s(B_r(x)) / \mu(B_r(x)) \to 0$。设 $Z$ 是满足 $\mu(Z) = 0$ 且 $\nu_s(\mathbb{R}^n \setminus Z) = 0$ 的Borel集。固定 $\alpha, \rho > 0$，令 $D$ 为满足以下条件的 $x \in B_\rho(0) \setminus Z$ 的集合：以 $x$ 为中心的每个球都有正测度，且商的上极限大于 $\alpha$。

设 $\varepsilon > 0$。测度 $\nu_s$ 在紧集上有限，因此是Radon测度（@thm:rmk-regular）。由于 $\nu_s(B_\rho(0) \setminus Z) = 0$，存在开集 $U \supseteq B_\rho(0) \setminus Z$ 满足 $\nu_s(U) < \varepsilon$。对每个 $x \in D$，存在球 $B_r(x) \subseteq U$ 使 $\nu_s(B_r(x)) > \alpha \, \mu(B_r(x))$。如同 @thm:hmx-radon 的证明中一样，于是存在一个以 $x$ 为中心、位于 $U$ 内、具有同样性质的闭球。@thm:hmx-besicovitch 可按 $N_n$ 族互不相交的此类球覆盖 $D$。因此 $D$ 落在一个 Borel 集中，其 $\mu$-测度至多为 $\frac{N_n}{\alpha} \nu_s(U) < \frac{N_n \varepsilon}{\alpha}$。这对每个 $\varepsilon$ 都成立，所以 $D$ 包含在零测集中。最后取可数多个 $\alpha \to 0$ 和 $\rho \to \infty$。
:::

::: lean cor:hmx-differentiation
:::

::: check chk:hmx-besicovitch
1. 在例题中取$N = 6$。求一个中心为$x_1$、半径略大于$1$的圆盘的质量。
2. 为何@thm:hmx-besicovitch的证明选择具有$r(x_k) > \frac34 \sup_{A_k} r$的球，而不选择最大的球？
3. 设$\mu = \delta_0$为位于$0$的单位质量，设$\nu$为在$\mathbb{R}$上的勒贝格测度。@eq:hmx-measure-derivative说明了什么？
:::
