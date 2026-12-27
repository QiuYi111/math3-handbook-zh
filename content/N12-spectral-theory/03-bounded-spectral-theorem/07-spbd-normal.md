---
title: 正规算子与酉算子
---

正规的$T \in B(\mathcal{H})$已具有@thm:gelf-functional-calculus在$C(\sigma(T))$上的连续函数演算，其中$\sigma(T)$是$\mathbb{C}$的紧子集。@thm:spbd-borel-calculus后的注记将其推广到有界Borel函数，其在示性函数上的取值构成$\mathbb{C}$上的投影值测度。

::: theorem thm:spbd-normal (有界正规算子的谱定理)
设$T \in B(\mathcal{H})$是正规的。则存在唯一一个支集有界、定义在$\mathbb{C}$上的投影值测度$E$，满足$T = \int z \, dE(z)$。它的支撑集是$\sigma(T)$，并且在$C(\sigma(T))$上，映射$f \mapsto \int f \, dE$就是@thm:gelf-functional-calculus的函数演算。
:::

::: proof
*测度。* 设$K = \sigma(T)$是$\mathbb{C}$的紧子集。由@thm:gelf-functional-calculus，$f \mapsto f(T)$是从$C(K)$到$B(\mathcal{H})$的线性乘法映射，且对$u(z) = z$满足$\overline{f}(T) = f(T)^*$、$1(T) = I$、$\lVert f(T) \rVert = \lVert f \rVert_\infty$和$u(T) = T$。由@thm:spbd-borel-calculus后的注记，它可延拓到$B_b(K)$，并保持第1至3条性质。如同@thm:spbd-spectral的证明中所述，$E(\Omega) = \chi_{\Omega \cap K}(T)$是$\mathbb{C}$上的投影值测度，满足$E(\mathbb{C} \setminus K) = 0$，且对每个$f \in B_b(K)$有$\int f \, dE = f(T)$。取$f = u$即得$T = \int z \, dE$；对连续函数$f$，这表明$f \mapsto \int f \, dE$是@thm:gelf-functional-calculus在$C(\sigma(T))$上的函数演算。

*支撑集。* $E$的支撑集包含于$K$，因为$E(\mathbb{C} \setminus K) = 0$。设$z_0 \in K$，并假设对$z_0$附近半径为$r$的开圆盘$D$有$E(D) = 0$。则$g(z) = (z - z_0)^{-1} \chi_{K \setminus D}(z)$是$K$上的有界Borel函数，且$(z - z_0) g(z) = \chi_{K \setminus D}(z)$。由第1部分，$(T - z_0) g(T) = g(T) (T - z_0) = E(K \setminus D) = I$，所以$z_0 \notin \sigma(T)$，矛盾。因此支撑集是$K$。

*唯一性。* 若$F$是另一个这样的测度，则由@prop:spbd-pvm-integral，对$z$和$\overline{z}$的每个多项式$p$都有$\int p \, dF = p(T, T^*)$。对每个紧集$L \subseteq \mathbb{C}$，这些多项式在$C(L)$中稠密，因为它们的实部包含$\operatorname{Re} z$和$\operatorname{Im} z$的所有实系数多项式（@thm:sw-stone-weierstrass）。所以$\mu^F_x = \mu^E_x$，并由与@thm:spbd-spectral的证明相同的方法得$F = E$。
:::

酉算子$U$是正规的，$\sigma(U) \subseteq \mathbb{T}$，因为$\lVert U \rVert = \lVert U^{-1} \rVert = 1$。它的谱测度支集在单位圆上，且对所有$n \in \mathbb{Z}$有$U^n = \int z^n \, dE$，因为$U^{-1} = U^* = \int \overline{z} \, dE$。数列$c_n = \langle x, U^n x \rangle$是正定序列：由于$(U^k)^* U^j = U^{j-k}$，
$$ \sum_{j, k = 0}^{N} c_{j-k} z_j \overline{z_k} = \Big\lVert \sum_{j=0}^{N} z_j U^j x \Big\rVert^2 \ge 0 . $$
令$z = e^{i\theta}$，则$c_n = \int e^{in\theta} \, d\mu_x(\theta)$。因此对$(c_n)$，系数为$\int e^{-in\theta} \, d\nu$的@thm:ltwo-herglotz的测度，由该定理中的唯一性，是反射$\nu(\Omega) = \mu_x(-\Omega)$。对$\ell^2(\mathbb{Z})$上的双边移位$(U u)(n) = u(n - 1)$，$c_n = \langle \delta_0, \delta_n \rangle$在$n = 0$时为$1$，否则为$0$，所以$\mu_{\delta_0}$是归一化勒贝格测度$d\theta / 2\pi$。

::: example ex:spbd-fourier
N8 的傅里叶变换$\mathcal{F}$在$L^2(\mathbb{R})$上是酉算子，且对厄米特基（@thm:plch-hermite-basis，@cor:plch-eigenvalues）有$\mathcal{F} e_n = (-i)^n e_n$。所以$\sigma(\mathcal{F}) = \{1, -i, -1, i\}$，其投影值测度有四个原子。投影$P_k = E(\{(-i)^k\})$是到满足$n \equiv k \pmod 4$的$e_n$所张成闭子空间上的投影。在$\sigma(\mathcal{F})$上，$(-i)^k$的指示函数是多项式$\frac14 \sum_{m=0}^{3} (i^k z)^m$，所以
$$ P_k = \frac14 \sum_{m=0}^{3} i^{km} \mathcal{F}^m , \qquad k = 0, 1, 2, 3 . $$ {#eq:spbd-fourier-projections}
例如，$P_0 + P_2 = \frac12 (I + \mathcal{F}^2)$将$f$取其偶部，因为$\mathcal{F}^2 f(x) = f(-x)$。$f$的谱测度是$\sum_k \lVert P_k f \rVert^2 \delta_{(-i)^k}$，对于高斯$e_0$，其谱测度是$\delta_1$（@fig:spbd-hermite）。
:::

::: figure fig:spbd-hermite {fig=n12-spbd-hermite width=0.8}
傅里叶变换在单位圆上的四个特征值$1, -i, -1, i$，每个特征空间各含一个厄米特函数$e_0, e_1, e_2, e_3$。
:::

::: pitfall
该定理需要正规性。每个算子$\int f \, dE$都是正规的，因为由@prop:spbd-pvm-integral，它与伴随算子$\int \overline{f} \, dE$可交换。若$B$和$C$自伴，则$T = B + i C$有$T^* T - T T^* = 2 i (B C - C B)$。因此当$B C \ne C B$时，$T$不是正规的，也就不存在使$T = \int z \, dE$成立的投影值测度。
:::

::: check chk:spbd-normal
1. 对$\mathbb{C}^3$上的$T = \operatorname{diag}(1, i, i)$，求$E(\{i\})$及$(1, 1, 1)$的谱测度。
2. 将@eq:spbd-fourier-projections与$k = 1$应用于$e_1$和$e_2$。
:::
