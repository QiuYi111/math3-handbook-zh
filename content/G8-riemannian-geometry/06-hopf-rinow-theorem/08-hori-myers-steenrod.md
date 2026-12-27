---
title: 保持距离的映射
---

黎曼流形的等距映射保持曲线的长度和距离。现在设一个映射保持所有距离，但不假设它有导数。它是等距映射吗？我们首先把$p$附近的距离与切空间中的距离作比较。

::: lemma lem:hori-two-vectors (两条短测地线)
设$M$连通，$p \in M$且$v, w \in T_pM$。则
$$ \lim_{t \to 0, \, t > 0} \frac{d(\exp_p(tv), \exp_p(tw))}{t} = |v - w| . $$ {#eq:hori-two-vectors}
:::

::: proof
使用$x$在$p$处的正规坐标，其中$g_{ij}(0) = \delta_{ij}$（@prop:rgeo-normal-coordinates）。设$0 < \eta < 1$。存在$\rho > 0$，使得在正规球$B_\rho(p)$上，每个切向量范数的$1 - \eta$到$1 + \eta$倍之间就是它在坐标中的欧几里得范数。设$R > \max(|v|, |w|)$和$3Rt < \rho$。在坐标中，两点分别为$tv$和$tw$。连接它们的线段位于$B_\rho(p)$内，所以$d \le (1 + \eta) t|v - w|$。一条离开$B_{3Rt}(p)$、连接这两点的曲线长度至少为$4Rt$；而经过$p$的路径给出$d \le 2Rt$。因此对$d$，只需考虑$B_\rho(p)$内的曲线，其长度至少为$(1 - \eta)t|v - w|$。由于$\eta$可任意小，即得极限。
:::

::: theorem thm:hori-myers-steenrod (迈尔斯和斯滕罗德)
设$M$和$N$为连通的黎曼流形。设$\varphi \colon M \to N$是从$M$到$N$的映射，且
$$ d_N(\varphi(x), \varphi(y)) = d_M(x, y) \qquad \text{for all } x, y \in M . $$ {#eq:hori-keeps}
于是$\varphi$是光滑微分同胚，也是黎曼流形的等距映射。
:::

这是**迈尔斯-斯滕罗德定理**。

::: proof
由@eq:hori-keeps$\varphi$是连续且单射的。它是满射，因此有反函数，且$\varphi^{-1}$也保持距离。

*测地线。* 固定$p \in M$，令$p' = \varphi(p)$。选取$\varepsilon > 0$，使$\exp_p$和$\exp_{p'}$分别是从半径为$\varepsilon$的球到法球（normal ball）的微分同胚。令$v \in T_pM$满足$|v| < \varepsilon$，并对$0 \le t \le 1$令$c(t) = \exp_p(tv)$。由@cor:rgeo-shortest-is-geodesic，对$s$取彼此足够接近的$t$时，有$d(c(s), c(t)) = |s - t||v|$。因此$\varphi \circ c$也具有同样的性质；由@lem:hori-metric-geodesic，它是$N$中的测地线，速度为$|v|$。令$A(v) \in T_{p'}N$为它在$0$处的速度。于是$|A(v)| = |v|$，且
$$ \varphi(\exp_p v) = \exp_{p'}(A(v)) \qquad (|v| < \varepsilon) . $$ {#eq:hori-conjugate}
当$0 \le s \le 1$时，$sv$对应的曲线是$t \mapsto c(st)$，所以$A(sv) = sA(v)$。因此$A$到$T_pM$有唯一的延拓，且对所有$s \ge 0$有$A(sv) = sA(v)$。它仍满足$|A(v)| = |v|$。

*内积。* 设$v, w \in T_pM$。由@eq:hori-conjugate和@eq:hori-keeps，当$t > 0$很小时，$\exp_p(tv)$与$\exp_p(tw)$的距离等于$\exp_{p'}(tA(v))$与$\exp_{p'}(tA(w))$的距离。两边同除以$t$，再令$t \to 0$。由@lem:hori-two-vectors得$|v - w| = |A(v) - A(w)|$。由于$A$保持范数，$|v - w|^2 = |v|^2 - 2\langle v, w\rangle + |w|^2$表明$\langle A(v), A(w) \rangle = \langle v, w \rangle$。

*$A$是线性的。* 设$a, b \in \mathbb{R}$和$u = av + bw$。数值$|A(u) - aA(v) - bA(w)|^2$是$A(u)$、$A(v)$、$A(w)$的内积的组合。它们等于$u$、$v$、$w$的内积，所以该数值为$|u - av - bw|^2 = 0$。因此$A$是线性的，且是单射。由此得$\dim M \le \dim N$。对$\varphi^{-1}$作同样的论证得$\dim N \le \dim M$，所以$A$是同构。

$\varphi$是光滑的。由@eq:hori-conjugate可知，$\varphi = \exp_{p'} \circ A \circ \exp_p^{-1}$在球体$B_\varepsilon(p)$上成立。这是若干光滑映射的复合。它在$p$处的导数为$A$，保持内积。由于$p$是任意一点，故$\varphi$是局部等距映射。它是一一对应的，因此是微分同胚。
:::

证明中有两处用到$\varphi$是满射：一是维数相等，二是在最后用到逆映射。去掉这个条件，映射$x \mapsto (x, 0)$从$\mathbb{R}$到$\mathbb{R}^2$仍保持距离，但不是满射。

::: pitfall pit:hori-two-isometries (“等距”的两种含义)
满足$|dF v| = |v|$的光滑映射$F$保持曲线的长度，但它不一定保持距离。例如，单位圆上一对对径点在圆上的距离是$\pi$，在平面上的距离是$2$。
:::

## 等距变换群

$M$的等距映射在复合下构成一个群，即**黎曼流形的等距映射群**。记作$\operatorname{Iso}(M)$，并用紧开拓扑。当$M$紧时，这就是距离$D(\varphi, \psi) = \max_x d(\varphi(x), \psi(x))$给出的拓扑。

不加证明地指出：对每个连通的$M$，群$\operatorname{Iso}(M)$是李群，并光滑作用于$M$[@myerssteenrod1939]，另见[@kobayashinomizu1963]。一个等距映射由它在一个点上的像和一个正交基决定（@thm:rgeo-isometry-rigidity）。所以$\operatorname{Iso}(M)$的维数至多为$n + \frac{1}{2} n(n - 1) = \frac{1}{2} n(n + 1)$，其中$n = \dim M$。$\mathbb{R}^n$、$S^n$和$\mathbb{H}^n$都达到了这个数。

::: proposition prop:hori-isometry-compact (紧的等距映射群)
若$M$紧且连通，则$\operatorname{Iso}(M)$是紧的拓扑群。
:::

::: proof
等距映射保持$d$，所以对$\alpha, \beta \in \operatorname{Iso}(M)$有$D(\alpha\varphi\beta, \alpha\psi\beta) = D(\varphi, \psi)$。因此$D(\varphi\psi, \varphi_0\psi_0) \le D(\varphi, \varphi_0) + D(\psi, \psi_0)$，且$D(\varphi^{-1}, \psi^{-1}) = D(\psi, \varphi)$。故乘法和求逆都是连续的。

设$(\varphi_k)$是$\operatorname{Iso}(M)$中的序列，取$\iota \colon M \to \mathbb{R}^N$和$\Lambda$如@thm:hori-closed-geodesic的证明中那样。映射$\iota \circ \varphi_k$一致有界，且$|\iota(\varphi_k(x)) - \iota(\varphi_k(y))| \le \Lambda \, d(x, y)$。所以由@thm:fsp-ascoli，其中有一个子列一致收敛。同该证明一样，存在映射$\varphi \colon M \to M$，使该子列满足$D(\varphi_k, \varphi) \to 0$。取极限得$d(\varphi(x), \varphi(y)) = d(x, y)$。

映射$\varphi$是满射。设$y \in M$和$y = \varphi_k(x_k)$。则$d(y, \varphi(x_k)) \le D(\varphi_k, \varphi) \to 0$。集合$\varphi(M)$是紧的，所以$y \in \varphi(M)$。由@thm:hori-myers-steenrod，$\varphi$是等距映射。因此$\operatorname{Iso}(M)$中每个序列都有收敛子列，其极限仍在$\operatorname{Iso}(M)$中，所以这个度量空间是紧的。
:::

例如，$\operatorname{Iso}(S^n) = O(n + 1)$。$\mathbb{R}^n$的等距映射群包含所有平移，所以不是紧的。

::: check chk:hori-myers-steenrod
1. 让$\varphi \colon \mathbb{R}^n \to \mathbb{R}^n$保持欧几里得距离且是满射的。定理说明了什么？哪一个公式对应$\varphi$？
2. 设$M$紧，$\varphi \colon M \to M$保持距离。证明$\varphi$是满射。
3. 对$M = \mathbb{R}^n$，紧性的证明中哪一步不成立？
:::
