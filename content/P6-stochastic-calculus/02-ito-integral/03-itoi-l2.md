---
title: $\mathbb{H}^2$的积分
---

固定 $M \in \mathbb{H}^2$。等距映射 @eq:itoi-elementary-isometry 表明 $H \mapsto H \cdot M$ 保持范数，因此可延拓到初等过程的闭包。本节确定该闭包，并用协变刻画这个延拓。

设 $\mathcal{P}$ 是 $[0, \infty) \times \Omega$ 上的进展 σ-代数，设 $\mu_M(A) = \mathbb{E} \int_0^\infty \mathbf{1}_A(s, \cdot) \, d\langle M \rangle_s$ 对于 $A \in \mathcal{P}$。内积分是一个随机变量，它是 $t \to \infty$ 的极限，即 @prop:qvs-continuous-progressive 中的适应过程 $\int_0^t \mathbf{1}_A \, d\langle M \rangle$，第二部分。$L^2(M)$ 是进展过程 $H$ 的空间，其中
$$ \lVert H \rVert_{L^2(M)}^2 = \mathbb{E} \int_0^\infty H_s^2 \, d\langle M \rangle_s < \infty , $$ {#eq:itoi-l2-norm}
其中，若两个过程在 $\mu_M$ 意义下几乎处处相等，就视为同一个。于是 $L^2(M) = L^2([0, \infty) \times \Omega, \mathcal{P}, \mu_M)$ 是希尔伯特空间（由 @thm:lsp-riesz-fischer）。每个初等过程都在 $L^2(M)$ 中，因为 $|H| \le C$ 给出 $\lVert H \rVert_{L^2(M)}^2 \le C^2 \mathbb{E} \langle M \rangle_\infty$。对在停时 $T$ 处停止的 $M = B$，测度 $\mu_M$ 在 $[0, T] \times \Omega$ 上等于 $ds \otimes \mathbb{P}$。

::: lemma lem:itoi-dense (初等过程是稠密的)
基本过程在$L^2(M)$中是稠密的。
:::

::: proof
基本过程构成一个子空间，因此由@thm:hilb-decomposition可知，只需证明其正交补是$\{0\}$。设$K \in L^2(M)$，对每个基本$H$有$\mathbb{E} \int_0^\infty K_s H_s \, d\langle M \rangle_s = 0$。由测度$d\langle M \rangle$的柯西-施瓦茨不等式，再在$\omega$中应用。
$$ \mathbb{E} \int_0^\infty |K_s| \, d\langle M \rangle_s \le \lVert K \rVert_{L^2(M)} \, (\mathbb{E} \langle M \rangle_\infty)^{1/2} < \infty . $$
因此 $X_t = \int_0^t K_s \, d\langle M \rangle_s$ 是有限变差的连续适应过程（@prop:qvs-continuous-progressive，第2部分），且 $X_0 = 0$、$\mathbb{E} \sup_t |X_t| < \infty$ 满足。对 $s < t$ 和 $A \in \mathcal{F}_s$，过程 $H = \mathbf{1}_A \mathbf{1}_{(s, t]}$ 是初等的，由假设得 $\mathbb{E}[\mathbf{1}_A (X_t - X_s)] = 0$。所以 $X$ 是鞅，再由 @thm:qvs-fv-constant 得 $X = 0$。于是对几乎每个 $\omega$，有符号测度 $K \, d\langle M \rangle$ 在所有端点为有理数的区间 $(s, t]$ 上为零，再由 @thm:salg-pi-lambda 对所有 Borel 集为零。把它用于 $\{K > 0\}$ 和 $\{K < 0\}$，得 $\int_0^\infty |K_s| \, d\langle M \rangle_s = 0$，故 $K = 0$ 在 $L^2(M)$ 中。
:::

该延拓现在可以定义为初等 $H^n \to H$ 的 $H^n \cdot M$ 的极限。用协变来刻画更有用：它无需选择 $H^n$ 就能确定积分，并且每条规则只需两行即可证明第2.4节的规则。

::: theorem thm:itoi-integral (伊藤积分)
设$M \in \mathbb{H}^2$和$H \in L^2(M)$。存在唯一的$H \cdot M \in \mathbb{H}^2$，使得对任意$N \in \mathbb{H}^2$
$$ \langle H \cdot M, N \rangle_t = \int_0^t H_s \, d\langle M, N \rangle_s \quad (t \ge 0). $$ {#eq:itoi-characterization}
:::

右边存在：由 @thm:qvs-kunita-watanabe 得 $\int_0^\infty |H_s| \, d|\langle M, N \rangle|_s \le (\int_0^\infty H_s^2 \, d\langle M \rangle_s)^{1/2} \langle N \rangle_\infty^{1/2}$，且由柯西-施瓦茨不等式，右边可积。

::: proof
*存在性。* 在 $\mathbb{H}^2$ 上设 $\Phi(N) = \mathbb{E} \int_0^\infty H_s \, d\langle M, N \rangle_s$。它是线性的，因为协变是双线性的；由上面的界和柯西-施瓦茨不等式得
$$ |\Phi(N)| \le \lVert H \rVert_{L^2(M)} \, (\mathbb{E} \langle N \rangle_\infty)^{1/2} \le \lVert H \rVert_{L^2(M)} \, \lVert N \rVert . $$
$\mathbb{H}^2$是内积空间，内积为$\mathbb{E}[X_\infty N_\infty]$（@thm:qvs-h2-complete），因此@thm:hilb-riesz-frechet给出$X \in \mathbb{H}^2$与
$$ \mathbb{E}[X_\infty N_\infty] = \mathbb{E} \int_0^\infty H_s \, d\langle M, N \rangle_s \quad (N \in \mathbb{H}^2). $$ {#eq:itoi-riesz}
因为 $X \in \mathbb{H}^2$，所以 $X_0 = 0$。

对 $N \in \mathbb{H}^2$ 和停时 $T$，停止过程 $N^T$ 属于 $\mathbb{H}^2$，且 $\langle M, N^T \rangle = \langle M, N \rangle^T$。事实上，$M$ 与 $N^T$ 在 $[0, t]$ 的一个划分上的乘积和，与 $M$ 和 $N$ 在 $[0, t \wedge T]$ 上的乘积和相同，只有包含 $T$ 的区间项不同。该项由路径连续性趋于 $0$，而这些和趋于协变（@prop:qvs-covariation-properties，第2部分）。

现在固定 $N \in \mathbb{H}^2$ 和有界停时 $T \le n$。由 @thm:ctm-optional-stopping、$X_T = \mathbb{E}[X_n \mid \mathcal{F}_T]$ 和 $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$，因 $X \in \mathbb{H}^2$，所以 $X_T = \mathbb{E}[X_\infty \mid \mathcal{F}_T]$。由 $N_T \in L^2(\mathcal{F}_T)$，结合对 $N^T$ 的 @eq:itoi-riesz，可得
$$ \mathbb{E}[X_T N_T] = \mathbb{E}[X_\infty N_T] = \mathbb{E} \int_0^T H_s \, d\langle M, N \rangle_s . $$
设 $Z = X N - \int_0^{\cdot} H \, d\langle M, N \rangle$，它是连续且适应的，$Z_0 = 0$，$\sup_t |Z_t|$ 根据 Doob 不等式（@prop:ctm-doob）是可积的，且对每个有界停时 $T$，有 $\mathbb{E} Z_T = 0$。对于 $s < t$ 和 $A \in \mathcal{F}_s$，时间 $T = s$ 在 $A$ 上且在 $T = t$ 处离开 $A$ 是一个停时，且 $\mathbb{E} Z_T = \mathbb{E} Z_t$ 表示为 $\mathbb{E}[\mathbf{1}_A (Z_t - Z_s)] = 0$。因此 $Z$ 是一个鞅。由于 $X N - \langle X, N \rangle$ 是局部鞅（@prop:qvs-covariation-properties，第1部分），差值 $\langle X, N \rangle - \int H \, d\langle M, N \rangle$ 是一个具有有限变差的连续局部鞅，起始点为 $0$，且由 @thm:qvs-fv-constant 知其为零。因此 $X$ 满足 @eq:itoi-characterization。

唯一性。如果$X$和$X'$都满足它，则$\langle X - X', N \rangle = 0$对所有$N$成立。由$N = X - X'$可得$\langle X - X' \rangle = 0$，而@prop:qvs-h2-bracket给出$\mathbb{E}(X_\infty - X'_\infty)^2 = 0$，因此$X = X'$。
:::

@fig:itoi-riesz展示了证明的几何结构。过程 $H \cdot M$ 是 $\mathbb{H}^2$ 中表示泛函 $\Phi$ 的点，初等积分逼近它。

::: figure fig:itoi-riesz {fig=p6-itoi-riesz width=0.6}
平面代表 $\mathbb{H}^2$。直线是泛函 $N \mapsto \mathbb{E} \int_0^\infty H \, d\langle M, N \rangle$ 的水平集 $\Phi(N) = c$。箭头 $H \cdot M$ 垂直于这些直线，初等过程 $H^n \to H$ 的积分 $H^n \cdot M$ 逼近它的箭头尖端。
:::

::: corollary cor:itoi-isometry (伊藤等式)
映射$H \mapsto H \cdot M$是从$L^2(M)$到$\mathbb{H}^2$的线性等距，并且$\langle H \cdot M \rangle = \int_0^{\cdot} H_s^2 \, d\langle M \rangle_s$。特别地
$$ \mathbb{E} (H \cdot M)_\infty^2 = \mathbb{E} \int_0^\infty H_s^2 \, d\langle M \rangle_s . $$ {#eq:itoi-isometry}
对初等 $H$，$H \cdot M$ 就是 @eq:itoi-elementary-integral 中的过程。若初等 $H^n$ 在 $L^2(M)$ 中趋近 $H$，则 $\mathbb{E} \sup_t |(H^n \cdot M)_t - (H \cdot M)_t|^2 \to 0$。
:::

::: proof
若 $X = H \cdot M$ 和 $X' = H' \cdot M$，则 $aX + bX'$ 对 $aH + bH'$ 满足 @eq:itoi-characterization，所以线性性可由唯一性得出。用 $N = M$ 的刻画得 $\langle M, H \cdot M \rangle = \int H \, d\langle M \rangle$，用 $N = H \cdot M$ 的刻画得 $\langle H \cdot M \rangle = \int H^2 \, d\langle M \rangle$，如 @prop:itoi-elementary-isometry 的证明。然后由 @prop:qvs-h2-bracket 得 @eq:itoi-isometry。对初等 $H$，过程 @eq:itoi-elementary-integral 在 $\mathbb{H}^2$ 中，并由 @prop:itoi-elementary-isometry 满足 @eq:itoi-characterization，所以它是 $H \cdot M$。最后结论由对 $H^n - H$ 的等距性质及 Doob 不等式 $\mathbb{E} \sup_t Y_t^2 \le 4 \mathbb{E} Y_\infty^2$ 得出。
:::

伊藤积分也写作 $\int_0^t H_s \, dM_s = (H \cdot M)_t$。**伊藤积分**这一名称涵盖这个过程以及第2.5节中的推广，而 @eq:itoi-isometry 称为**伊藤等距**。

对有界连续适应过程 $H$，若 $|H| \le C$，则近似是显式的，并回到了左和。令
$$ H^n = \sum_{k=0}^{n 2^n - 1} H_{k 2^{-n}} \mathbf{1}_{(k 2^{-n}, (k+1) 2^{-n}]} . $$
每个 $H^n$ 都是初等过程，由 $H$ 的连续性，对每个 $s > 0$ 有 $H^n_s \to H_s$，且 $|H^n - H| \le 2C$。测度 $\mu_M$ 有限，总质量为 $\mathbb{E} \langle M \rangle_\infty$，并且不给 $\{0\} \times \Omega$ 赋质量，因为 $\langle M \rangle$ 连续。所以由控制收敛定理（@thm:mct-dominated），$H^n \to H$ 在 $L^2(M)$ 中成立，再由 @cor:itoi-isometry 得
$$ \mathbb{E} \sup_t \Bigl| \sum_{k=0}^{n 2^n - 1} H_{k 2^{-n}} \bigl( M_{t \wedge (k+1) 2^{-n}} - M_{t \wedge k 2^{-n}} \bigr) - (H \cdot M)_t \Bigr|^2 \to 0 . $$
所以对这样的 $H$，积分是二进左和在 $L^2$ 中的极限。第2.5节去掉了对 $H$ 的界以及条件 $M \in \mathbb{H}^2$，代价是概率意义下的极限。

::: example ex:itoi-bdb-square ($\int_0^1 B \, dB$的二阶矩)
停止过程 $B^1$ 属于 $\mathbb{H}^2$，且 $\langle B^1 \rangle_t = t \wedge 1$。过程 $H = B$ 连续且适应，因此是进展的，并有 $\mathbb{E} \int_0^\infty B_s^2 \, d(s \wedge 1) = \int_0^1 s \, ds = 1/2$。所以 $\int_0^1 B \, dB = (B \cdot B^1)_\infty$ 存在，且
$$ \mathbb{E} \Bigl( \int_0^1 B_s \, dB_s \Bigr)^2 = \int_0^1 \mathbb{E} B_s^2 \, ds = \frac12 . $$ {#eq:itoi-bdb-square}
第2.5节表明积分是 $(B_1^2 - 1)/2$，而且确实是 $\mathbb{E}(B_1^2 - 1)^2/4 = (3 - 2 + 1)/4 = 1/2$。用 $200$ 步和 $20000$ 条路径，平方左和的均值为 $0.4935$，标准误差为 $0.0124$，@fig:itoi-isometry 展示了这些和的直方图。
:::

::: figure fig:itoi-isometry {fig=p6-itoi-isometry width=0.95}
(a) $20000$ 个左端和的直方图，对应 $\int_0^1 B \, dB$ 的 $200$ 步，以及 $(Z^2 - 1)/2$ 对 $Z \sim N(0, 1)$ 的密度。 (b) 平方和随路径数的滑动平均值，其中 @eq:itoi-bdb-square 的值为 $1/2$。
:::

::: example ex:itoi-sign (被积函数发生跃变)
设 $H_s = \mathbf{1}_{\{B_s > 0\}}$。它是循序可测的，因为 $B$ 是循序可测的，而 $\mathbf{1}_{(0, \infty)}$ 是 Borel 函数。但是每当 $B$ 穿过 $0$ 时，它的路径都会跳跃，所以 $H$ 既不连续也不初等。它属于 $L^2(B^1)$，因为 $H^2 \le 1$，且 @thm:itoi-integral 定义了 $\int_0^1 H \, dB$。等距性给出
$$ \mathbb{E} \Bigl( \int_0^1 \mathbf{1}_{\{B_s > 0\}} \, dB_s \Bigr)^2 = \int_0^1 \mathbb{P}(B_s > 0) \, ds = \frac12 . $$
同样地，令 $\operatorname{sgn}(0) = -1$，并取固定的 $T$。过程 $Y = \operatorname{sgn}(B) \cdot B^T$ 的括号为 $\langle Y \rangle_t = \int_0^{t \wedge T} \operatorname{sgn}(B_s)^2 \, ds = t \wedge T$，就像一个在 $T$ 处停止的布朗运动。所以 $Y^2 - t \wedge T$ 是局部鞅（@thm:qvs-bracket）。又因为 $Y \in \mathbb{H}^2$，将 @prop:qvs-h2-bracket 用于 $Y^t$ 得到 $\mathbb{E} Y_t^2 = t \wedge T$。第四章表明 $Y$ 是一个在 $T$ 处停止的布朗运动；第九章将 $Y$ 与 $|B|$ 以及 $B$ 在 $0$ 处的局部时联系起来。
:::

::: check chk:itoi-l2
1. 当 $p$ 取何值时，$H_s = s^{-p}$ 属于 $L^2(B^1)$？
2. 计算 $\mathbb{E} (\int_0^2 B_s \, dB_s)^2$。
:::
