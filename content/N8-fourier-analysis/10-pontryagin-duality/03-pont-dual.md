---
title: 对偶群
---

## 特征

::: definition def:pont-character (局部紧致阿贝尔群的特征)
LCA群$G$的一个特征是一个连续同态$\chi \colon G \to \mathbb{T}$。作为复值函数，它连续且满足@eq:pont-wave。
:::

::: lean def:pont-character
:::

在有限群上，每个同态都是连续的，这些是 A5 的特征，也是@def:fagr-character的特征。群$\mathbb{R}$也有到$\mathbb{T}$的同态，但它们不连续（@exr:pont-dual-examples）。

两个特征的乘积$(\chi \psi)(x) = \chi(x) \psi(x)$仍是特征。常数函数$1$是单位元，$\chi$的逆元是$\overline{\chi}$。因此特征构成一个阿贝尔群，我们再给它一个拓扑。对紧集$K \subseteq G$和$\varepsilon > 0$，令
$$ W(K, \varepsilon) = \{ \chi : |\chi(x) - 1| < \varepsilon \text{ for all } x \in K \} . $$ {#eq:pont-neighbourhood}

::: definition def:pont-dual (对偶群)
LCA群$G$的**庞特里亚金对偶**$\hat G$是由其特征在紧开拓扑下构成的群（@def:fsp-compact-open）。
:::

::: lean def:pont-dual
:::

由@thm:fsp-compact-open-metric可知，这是紧集上的一致收敛拓扑。集合$\chi \, W(K, \varepsilon)$构成$\chi$的邻域基，因为$|\chi \psi - \chi| = |\psi - 1|$。群运算连续，因为$|\chi \psi - \chi' \psi'| \le |\chi - \chi'| + |\psi - \psi'|$和$|\overline{\chi} - \overline{\chi'}| = |\chi - \chi'|$。所以$\hat G$是拓扑群，并且由@prop:fsp-hausdorff可知它是豪斯多夫的。

@fig:pont-compact-open展示了$G = \mathbb{R}$的这样一个邻域。其中的一个特征在$K$上必须保持在$1$附近，而在$K$之外它可以绕圆周转。

::: figure fig:pont-compact-open {fig=n8-pont-compact-open width=0.95}
平凡特征关于$K = [-1, 1]$和$\varepsilon = \frac12$在$\mathbb{R}$中的邻域$W(K, \varepsilon)$。曲线是$e^{2\pi i x \xi}$的角$2\pi x \xi$，约化到$(-\pi, \pi]$。方框是$K$乘以满足$|e^{i\alpha} - 1| < \frac12$的角，即$|\alpha| < 0.5054$。取$\xi = 0.06$的特征（实线）在$K$上留在方框内，而取$\xi = 0.3$的特征（虚线）离开方框。该邻域是区间$|\xi| < 0.0804$。
:::

## 直线、圆周和整数的对偶

::: theorem thm:pont-dual-examples (四个对偶) {lean="none: Mathlib has no identification of the duals of R, Z, the circle and Z/n as topological groups"}
1. $\mathbb{R}$的特征是$\chi_\xi(x) = e^{2\pi i x\xi}$（$\xi \in \mathbb{R}$），而$\xi \mapsto \chi_\xi$是拓扑群$\mathbb{R} \cong \hat{\mathbb{R}}$的同构。
2. $\mathbb{T}$的特征是$e_n(\theta) = e^{in\theta}$（$n \in \mathbb{Z}$），而$n \mapsto e_n$是拓扑群$\mathbb{Z} \cong \hat{\mathbb{T}}$的同构。
3. $\mathbb{Z}$的特征是$n \mapsto e^{in\theta}$（$\theta \in \mathbb{T}$），这给出了拓扑群的同构$\mathbb{T} \cong \hat{\mathbb{Z}}$。
4. $\mathbb{Z}/N\mathbb{Z}$的特征是$\chi_k(j) = e^{2\pi i jk/N}$（$k \in \mathbb{Z}/N\mathbb{Z}$），而$k \mapsto \chi_k$是同构$\mathbb{Z}/N\mathbb{Z} \cong \widehat{\mathbb{Z}/N\mathbb{Z}}$。
:::

::: proof
1. 每个$\chi_\xi$都是特征，且$\xi \mapsto \chi_\xi$是单射同态。设$\chi$是$\mathbb{R}$的特征。因为$\chi(0) = 1$，且$\chi$连续，所以存在某个$a > 0$使$c = \int_0^a \chi(t) \, dt \ne 0$。于是
$$ c \, \chi(x) = \int_0^a \chi(x + t) \, dt = \int_x^{x + a} \chi(t) \, dt . $$
右边可导，所以$\chi$可导。对$y$中的$\chi(x + y) = \chi(x) \chi(y)$在$0$处求导，得$\chi' = \lambda \chi$，其中$\lambda = \chi'(0)$，所以$\chi(x) = e^{\lambda x}$。由于$|\chi| = 1$，$\lambda$是纯虚数，且$\chi = \chi_\xi$，其中$\lambda = 2\pi i \xi$。至于拓扑，设$K = [-R, R]$。若$|\xi| < \frac{\varepsilon}{2\pi R}$，则$|e^{2\pi i x \xi} - 1| \le 2\pi |x| |\xi| < \varepsilon$在$K$上成立，所以$\chi_\xi \in W(K, \varepsilon)$，该映射连续。反之，设$\chi_\xi \in W([-1, 1], \varepsilon)$且$\varepsilon \le 2$。则$|\xi| < \frac12$，否则$x = \frac{1}{2\xi}$落在$[-1, 1]$中，且$\chi_\xi(x) = -1$。取$x = 1$可得$\varepsilon > |e^{2\pi i \xi} - 1| = 2 \sin \pi |\xi| \ge 4 |\xi|$。所以逆映射连续。
2. 设$\chi$是$\mathbb{T}$的特征。则$\theta \mapsto \chi(\theta)$是$\mathbb{R}$的特征，故由第1部分知它是$e^{i\lambda\theta}$，其中$\lambda \in \mathbb{R}$。它在$\theta = 2\pi$处取值为$1$，所以$\lambda \in \mathbb{Z}$。对$n \ne 0$有$e_n(\frac{\pi}{n}) = -1$，所以$W(\mathbb{T}, 1) = \{1\}$。因此$\hat{\mathbb{T}}$是离散的，和$\mathbb{Z}$一样。
3. $\mathbb{Z}$的特征由$\chi(1) = e^{i\theta}$决定，且每个$\theta$都会出现。$\mathbb{Z}$的紧子集都是有限的。所以$\hat{\mathbb{Z}}$的拓扑是逐点$n$收敛的拓扑。由于$e^{in\theta}$关于$\theta$连续，且$\chi \mapsto \chi(1)$在$\hat{\mathbb{Z}}$上连续，该双射是同胚。
4. 这里$\chi(1)$是一个$N$次单位根$e^{2\pi i k/N}$，它决定了$\chi$。两个群都是有限豪斯多夫群，所以都是离散的。
:::

对偶形式成对出现，如@fig:pont-dual-pairs所示。同构是坐标的选择。在$\mathbb{R}$中，也可将特征写作$e^{ix\xi}$（第10.6节）。

::: figure fig:pont-dual-pairs {fig=n8-pont-dual-pairs width=0.8}
四个群及其对偶群。箭头从一个群指向它的对偶。紧致群用强调色表示，离散群带双框。箭头交换这两个性质。
:::

## 代数$L^1(G)$的特征

对于$\ell^1(\mathbb{Z})$，N7 发现 Banach 代数的特征是圆周上的点（@prop:gelf-l1-characters）。这个圆周是$\mathbb{Z}$的对偶，对每个$G$也成立。我们称$L^1(G)$上满足$\varphi(f * g) = \varphi(f) \varphi(g)$的线性泛函$\varphi \ne 0$是代数$L^1(G)$的一个特征。N7 在这里假设存在单位元。我们只在离散的$G$中才有单位元，所以我们直接证明所需内容。

::: proposition prop:pont-gelfand ($G$和$L^1(G)$的特征) {lean="none: Mathlib has no characters of the algebra L1 of a group and no Gelfand transform for it"}
1. 对于 $\chi \in \hat G$，映射 $\varphi_\chi(f) = \int_G f(x) \overline{\chi(x)} \, dx$ 是代数 $L^1(G)$ 的一个特征。每个 $L^1(G)$ 的特征恰好对应一个 $\chi \in \hat G$ 的 $\varphi_\chi$。
2. $\hat G$的紧开拓扑是$\varphi_\chi$的弱*拓扑。
3. 对偶$\hat G$是一个LCA群。
:::

::: proof
第1部分。我们有$|\varphi_\chi(f)| \le \lVert f \rVert_1$。设$f, g \in C_c(G)$。由于$\varphi_\chi(\tau_y f) = \overline{\chi(y)} \, \varphi_\chi(f)$，由@eq:pont-sums可知$\varphi_\chi(f * g)$是和的极限$\sum_j c_j \overline{\chi(y_j)} \, \varphi_\chi(f)$。这里$\sum_j c_j \overline{\chi(y_j)} = \int g \sum_j h_j \overline{\chi(y_j)}$。若在$V$上$|\chi - 1| < \varepsilon$成立，则它与$\int g \overline{\chi} = \varphi_\chi(g)$的差至多为$\varepsilon \lVert g \rVert_1$。所以
$$ \varphi_\chi(f * g) = \varphi_\chi(f) \varphi_\chi(g) , $$ {#eq:pont-multiplicative}
由稠密性，这在$L^1(G)$上成立。该泛函不是$0$，因为对某个$g \ge 0$在$C_c(G)$中有$\varphi_\chi(g\chi) = \int g > 0$。若$\varphi_\chi = \varphi_\psi$，则对所有$f \in C_c(G)$有$\int f (\overline{\chi} - \overline{\psi}) = 0$，于是$\chi = \psi$。

设$\varphi$是$L^1(G)$的特征。则$|\varphi(f)| \le \lVert f \rVert_1$。否则存在某个$f$使$\lVert f \rVert_1 < 1$且$\varphi(f) = 1$。幂$f, f * f, \dots$的和$g$收敛且满足$g = f + f * g$，所以$\varphi(g) = 1 + \varphi(g)$，这不可能。取$f \in C_c(G)$使$\varphi(f) \ne 0$，并定义$\chi$：$\overline{\chi(y)} = \varphi(\tau_y f) / \varphi(f)$。它由@lem:pont-translation连续。由$\tau_y f * g = f * \tau_y g$可得$\varphi(\tau_y f) \varphi(g) = \varphi(f) \varphi(\tau_y g)$，所以
$$ \varphi(\tau_y g) = \overline{\chi(y)} \, \varphi(g) \qquad \text{for all } g \in L^1(G) . $$ {#eq:pont-translate-character}
取$g = \tau_z f$可得$\chi(y + z) = \chi(y) \chi(z)$。另外$|\chi| \le \lVert f \rVert_1 / |\varphi(f)|$。取值于非零复数的有界同态满足$|\chi| = 1$，因为$\chi(y)$和$\chi(-y)$的幂有界。所以$\chi \in \hat G$。第一段中的计算取@eq:pont-translate-character，对$g \in C_c(G)$给出$\varphi(f * g) = \varphi(f) \varphi_\chi(g)$。因此$\varphi = \varphi_\chi$。

第2部分。设$f \in L^1(G)$和$\varepsilon > 0$。选$g \in C_c(G)$使$\lVert f - g \rVert_1 < \varepsilon$，并令$K = \operatorname{supp} g$。若$\psi \in \chi W(K, \varepsilon)$，则$|\varphi_\psi(f) - \varphi_\chi(f)| \le 2\varepsilon + \varepsilon \lVert g \rVert_1$。所以$\chi \mapsto \varphi_\chi(f)$在$\hat G$上连续，于是弱星拓扑包含在紧开拓扑中。

反之，给$\hat G$赋予弱星拓扑。我们有
$$ |\varphi_\psi(\tau_y f) - \varphi_\chi(\tau_x f)| \le \lVert \tau_y f - \tau_x f \rVert_1 + |\varphi_\psi(\tau_x f) - \varphi_\chi(\tau_x f)| , $$
所以 $(\psi, y) \mapsto \varphi_\psi(\tau_y f)$ 在 $\hat G \times G$ 上连续。取 $\chi \in \hat G$ 和 $f$，并取 $\varphi_\chi(f) \ne 0$。由 @eq:pont-translate-character，函数 $(\psi, y) \mapsto \psi(y)$ 在 $\varphi_\psi(f) \ne 0$ 处连续，$\{\chi\} \times G$ 的一个邻域。设 $K \subseteq G$ 是紧的。满足 $|\psi(y) - \chi(y)| < \varepsilon$ 的 $(\psi, y)$ 的开集包含 $\{\chi\} \times K$。由 @thm:tcpt-tube，对于 $\chi$ 的弱星邻域 $U$，它包含 $U \times K$，以及 $U \subseteq \chi W(K, \varepsilon)$。

第三部分：设$D$为$L^1(G)$上所有范数不超过$1$、且对所有$f, g$都满足$\varphi(f * g) = \varphi(f) \varphi(g)$的线性泛函$\varphi$组成的集合。由第一部分，它由$0$和$\varphi_\chi$组成。这些条件是弱*闭的，所以$D$是单位球的闭子集；由 Banach–Alaoglu 定理（@thm:wtop-alaoglu），单位球是紧的。由第二部分，$\hat G$同胚于紧 Hausdorff 空间中的开子集$D \setminus \{0\}$，因此是局部紧的。我们在前面已经看到，它是 Hausdorff 拓扑群。
:::

当$G = \mathbb{Z}$时，N7 的字符$\varphi_w(x) = \sum_n x_n w^n$属于满足$\chi(1) = \overline{w}$的$\chi$。字符总是足够多：对 LCA 群中任意的$x \ne 0$，都存在某个$\chi \in \hat G$满足$\chi(x) \ne 1$。这来自 Gelfand 与 Raikov 关于所有局部紧群的定理[@gelfandraikov1943]，这里不予证明。对于@thm:pont-dual-examples中的群，从列表中可以直接看出这一点。

::: check chk:pont-dual
1. 对哪些$\xi$，$\mathbb{R}$上的字符$\chi_\xi$在$\mathbb{Z}$上恒等于$1$？
2. 找出紧集$K \subseteq \mathbb{Z}$和$\varepsilon > 0$，使$W(K, \varepsilon)$成为$\hat{\mathbb{Z}} = \mathbb{T}$中$|\theta| < \frac{\pi}{6}$的弧。
3. 为什么映射$f \mapsto \int f$是代数$L^1(G)$的特征？它属于哪个$\chi$？
:::
