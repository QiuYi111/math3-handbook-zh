---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hkk-opening
1. 通过$\frac\pi3$，三角形的角。半径为$1$的扇形在顶点处到达对边仅在其中点。
2. 方向$e$上的直径是一个单位线段。直径为$d < 1$的圆盘上任意两点之间的距离至多为$d$。
3. $K$与它旋转$\frac\pi2$后的集合的并集。第二个集合包含方向角在$[\frac\pi2, \pi]$内的方向。
:::

::: answer chk:hkk-perron
1. 因子是 $\frac34$、$\frac23$ 和 $\frac{11}{16}$。
2. 这个引理适用于一个三角形的两个等底等高的部分。不同高度的心形不是同一个三角形的两个半部分，所以引理不适用于它们。其证明利用了每条水平线上两个区间长度相等这一事实。
3. 从右到左：$V_1$是最右边的，因为$t_1 > t_2 > \dots$。
4. 所有$R_j$都有公共顶点，所以它们不互斥。
:::

::: answer chk:hkk-besicovitch
1. 线段$I + v_i$的极限必定在每个$\overline{U_m}$中。线段$I + v_i$对所有$i \ge m$都在$U_m$中，因为这些集合是嵌套的；而该集合是闭集，所以极限在$\overline{U_m}$中。
2. 细三角形移动的距离小于所切三角形底边的长度。所以，如果这个底边较短，它们就仍在邻域$U$内。
3. 它是$\frac{1}{\sin 0.001} = 1000$。
4. 是的。这时集合$\overline{U_i}$是紧致且连通的，而紧致连通集合的递减序列的交集是连通的。
:::

::: answer chk:hkk-rectangles
1. 它是$1$：$|f|$的平均值不超过$\lVert f \rVert_\infty$，且常数情形取等号。
2. 对于$f = 1_E$和$\beta = \frac17$，左边至少为$|T| = \frac12$，右边至多为$C 7^p \varepsilon$。
3. 围绕$T_j \cup R_j$的矩形面积至多为$3w$，所以$T_j$是其中的固定部分。围绕宽三角形也有这样的矩形，但如果没有细三角形，就得不到面积小的树。
:::

::: answer chk:hkk-maximal
1. $|f|$的每个平均值至多为$\lVert f \rVert_\infty$。
2. 它是$\delta^2$，即正方形的面积。
3. 这里 $K_\delta 1_{E_\delta} = 1$，所以 $2\pi \le C^2 \log \frac1\delta \, |E_\delta|$。如果 $|E_\delta| = \infty$，则无需证明。
4. 在重叠和的界中。在$\mathbb{R}^n$中，与给定方向成约$m\delta$角的约有$m^{n-2}$个方向，该和变成$\frac1\delta$的幂乘以$|T_j|$。
:::

::: answer chk:hkk-dimension
1. 同一尺寸的球集$E_k$只包含每条线段的一部分，其长度可小到$\frac{1}{2k^2}$。所以我们需要部分填充的管子的界。
2. 如同@eq:hkk-restricted，$\lambda^2 \sigma(S) \le C \delta^{-1/2} |E|$。所以$n - s_0 = \frac12$，维数至少为$\frac32$。
3. 它是$3$：由两个事实知至少为$2 + 1$，而在$\mathbb{R}^3$中至多为$3$。
:::

::: answer chk:hkk-ball
1. 正方形是四个半平面的公共部分，因此仅使用四个方向。证明中的矛盾需要一棵树的$2^k$个方向来覆盖所有$k$。
2. 在@eq:hkk-upper-sum中，$|E|$的指数$1 - \frac2p$必须为正。由@prop:hml-rules的规则2，$p$和$p'$的范数相等，所以对$p < 2$的界可推出对$p' > 2$的界。
3. 其中$t = 1$和$s = 0$，值为$\frac{1}{2\pi} \log 2 = 0.110$。
4. 不。设$\chi \in C_c^\infty$在$|\xi| \le \frac32$时取$1$，在$|\xi| \ge 2$时取$0$。它是一个乘子。若$m$是给定的函数，则$\chi - \chi m = 1_{\{|\xi| < 1\}}$。所以$m$会给出球。
:::

::: answer chk:hkk-higher
1. 树丛给出$\frac32$、$2$和$\frac{11}{2}$。沃尔夫定理给出$2$、$\frac52$和$6$。
2. 在重叠的界中：至多有$C\lambda^{-(n-1)}$个方向靠近$y - x$的方向。方向的个数$N$也起了作用。
3. 测度$|T_j|$的和至少为$c$，所有管子都可以放在半径为$1$的球内。所以由赫尔德不等式得$\int (\sum_j 1_{T_j})^{s/2} \, dx \ge c$。对于$s < \frac{2n}{n-1}$，@eq:hkk-square-tubes的右边会趋于$0$。对于$s > \frac{2n}{n-1}$，它是$\delta$的负幂，界变弱。
:::

::: answer chk:hkk-computing
1. 这样的边不在并集的边界上，而面积只是对边界的积分。
2. 它有$3 \cdot 1024 = 3072$条边。每条边与其他$1023$个三角形比较，最多产生$3\,142\,656$个区间。
:::

## 习题

::: solution exr:hkk-triangle
设$s$为边长。高是$\frac{\sqrt3}{2} s = 1$，所以$s = \frac{2}{\sqrt3}$，面积为$\frac s2 = \frac{1}{\sqrt3}$。

设三角形为$ABC$。顶点到对边的距离是$1$，所以每个顶点处半径为$1$的扇形都在三角形内。把针放在$AB$上，使其第一端位于$A$。它绕$A$转过$\frac\pi3$到边$AC$，再滑动直到第二端到达$C$。它绕$C$转到边$CB$，再滑动直到第一端到达$B$。它绕$B$转到边$BA$，再滑动直到第二端到达$A$。现在针回到原处，但两端互换了位置。
:::

::: solution exr:hkk-three-steps
这个界是$(\frac34)^6 + 2 \cdot \frac14 = 0.678$。由@eq:hkk-step，三步的耳朵面积分别是$|T|$的$\frac18$、$\frac18 \cdot \frac{9}{16}$和$\frac18 \cdot \frac{81}{256}$倍。所以加上心形后总和是$0.178 + 0.235 = 0.413$。

设$w$为底边的八分之一。三步之前的心形底边分别为$w$、$\frac32 w$和$\frac94 w$。每一步中，右组先合上心形之间的间隙，然后再移动心形底边的$2 \cdot \frac14$。间隙分别为$0$、$2w - \frac32 w$和$4w - \frac94 w$。所以移动距离分别为$\frac12 w$、$\frac54 w$和$\frac{23}{8} w$。

最后一个三角形在每一步都在右组，所以它的路径和是$\frac{37}{8} w$。这是底边的$\frac{37}{64} = 0.578$。有个简单检查：它的底边终止于最后一个心形底边的终点，即$T$底边的$(\frac34)^3 = \frac{27}{64}$处，且$1 - \frac{27}{64} = \frac{37}{64}$。

这个和把不同步骤和不同组的耳朵当作互不重叠来计算。其中一些重叠，所以面积更小。
:::

::: solution exr:hkk-crossing
公共部分是一个平行四边形。它的两条高分别是条带的宽度$\delta$。一个条带边界上的边与另一条带相交成角$\theta$，所以其长为$\frac{\delta}{\sin\theta}$。面积是$\frac{\delta}{\sin\theta} \cdot \delta = \frac{\delta^2}{\sin\theta}$。
:::

::: solution exr:hkk-product
这个集合的测度是$|B| \cdot 1 = 0$。$\mathbb{R}^n$中的每个方向都与$(re, w)$、$e \in S^1$、$r \ge 0$、$w \in \mathbb{R}^{n-2}$和$r^2 + |w|^2 = 1$垂直。集合$B$包含线段$\{a + te : 0 \le t \le 1\}$。若$w_i \ge 0$，令$b_i = 0$；若$w_i < 0$，令$b_i = 1$。因为$r \le 1$和$|w_i| \le 1$，满足$0 \le t \le 1$的点$(a + tre, \, b + tw)$都在$B \times [0, 1]^{n-2}$中。它们在方向$(re, w)$上构成一个单位线段。
:::

::: solution exr:hkk-deltoid
1. 我们有$z' = \frac i2 (e^{i\theta} - e^{-2i\theta})$和$\bar z = \frac12 e^{-i\theta} + \frac14 e^{2i\theta}$。乘积是$\frac i2 (\frac12 - \frac14) = \frac i8$加上$e^{3i\theta}$和$e^{-3i\theta}$的倍数，这些倍数的积分是$0$。所以面积是$\frac12 \cdot 2\pi \cdot \frac18 = \frac\pi8$。

2. 设$D$为提示中所有点$z = \frac14 (u_1 + u_2 + u_3)$的集合。因为$\bar u_i = u_i^{-1}$和$u_1 u_2 u_3 = 1$，所以$u_1 u_2 + u_1 u_3 + u_2 u_3 = 4\bar z$。于是$u_i$是$X^3 - 4zX^2 + 4\bar z X - 1$的根，而$z$决定它们。曲线由满足$u_1 = u_2 = e^{i\theta}$和$u_3 = e^{-2i\theta}$的点组成。重根由$z$决定，所以曲线不自交。

设$u_1 = e^{i\theta}$，$u_2 = e^{-i\theta/2 + i\psi}$和$u_3 = e^{-i\theta/2 - i\psi}$。这是点$\frac14 e^{i\theta} + \frac12 \cos\psi \, e^{-i\theta/2}$，线段上的所有点都具有这种形式。所以这些线段都在$D$中。

映射$(\alpha, \beta) \mapsto \frac14 (e^{i\alpha} + e^{i\beta} + e^{-i(\alpha + \beta)})$有偏导数$\frac i4 (u_1 - u_3)$和$\frac i4 (u_2 - u_3)$。它们在$\mathbb{R}$上线性相关，当且仅当单位圆上$u_i$的三个点共线，即其中两点相等。因此，$D$中曲线外的每个点都是$D$的内点。设$U$为曲线补集的无界连通分支。则$D \cap U$是开集，并且在$U$中是闭集，因为$D$是紧集。由于$U$连通，而$D$有界，所以$D \cap U = \varnothing$。因此$D$在曲线内部的闭区域中。
:::

::: solution exr:hkk-best-ratio
1. 该函数在$\alpha > 0$时是凸函数。其导数$2k\alpha^{2k-1} - 2$在$\alpha_k^{2k-1} = \frac1k$时为$0$。最小值为$\frac{\alpha_k}{k} + 2(1 - \alpha_k)$。当$\alpha_k = \exp(-\frac{\log k}{2k-1})$时，第二项为$\frac{2\log k}{2k - 1} (1 + o(1))$。第一项至多为$\frac1k$。因此，除以$\frac{\log k}{k}$所得的商趋于$1$。

2. 在步骤$i$之前，心形与它们所来自的三角形的比是$P_{i-1}$。到步骤@lem:hkk-step时，步骤$i$的耳朵的面积合起来是$2(1 - \alpha_i)^2 P_{i-1}^2 |T| = 2(P_{i-1} - P_i)^2 |T|$。最后一个心形的面积是$P_k^2 |T|$。

3. 设$x = 1 - P_k = \sum_i (P_{i-1} - P_i)$。由柯西–施瓦茨不等式，平方和至少为$\frac{x^2}{k}$，当各差值相等时取等。函数$(1 - x)^2 + \frac{2x^2}{k}$在$x = \frac{k}{k+2}$处取得最小值，最小值为
$$ \frac{4}{(k+2)^2} + \frac{2k}{(k+2)^2} = \frac{2}{k+2} . $$
所以这些差值是$\frac{1}{k+2}$、$P_i = \frac{k + 2 - i}{k + 2}$和$\alpha_i = \frac{k + 2 - i}{k + 3 - i}$。所有这些比值都至少为$\frac23$，因此可以应用该引理。
:::

::: solution exr:hkk-pal
1. 面积是 $\varphi = 0.01$。针从 $A$ 移动到 $A'$，经过长度 $\frac{1}{\sin 0.01} = 100$。

2. 我们可以假设$K$是一个贝塞尔集。在时刻$t \in [0, 1]$，针的位置是從$a(t)$到$a(t) + e(t)$的线段，其中$a$和$e$是连续的。固定$t_0$，并选取坐标系，使$a(t_0) = 0$和$e(t_0) = (1, 0)$位于坐标原点。对于$t$在$J$区间内围绕$t_0$的取值，该线段包含定义在$[\frac14, \frac34]$上的仿射函数$x \mapsto g(x, t)$，且$g$是连续的。对于固定的$x$，集合$\{g(x, t) : t \in J\}$是一个区间，且$K$包含满足$y$在该区间内的点$(x, y)$。由菲比定理可知，该区间长度为$0$，几乎对所有$x$成立。因此，对于这些$x$和所有$t \in J$，有$g(x, t) = g(x, t_0)$。两个$x$的取值确定了仿射函数。因此，针的直线方向对所有$t \in J$都相同，并由连续性得$e(t) = e(t_0)$。故$e$在$[0, 1]$上局部常数，因而它是常数。
:::

::: solution exr:hkk-kakeya-l1
1. $|f|$ 的平均值最多为 $\lVert f \rVert_\infty$，也最多为 $|T_\delta^e(a)|^{-1} \lVert f \rVert_1 = C \delta^{-(n-1)} \lVert f \rVert_1$。对球面的积分给出了第二个界限。

2. 设$f$为以$0$为中心、半径为$\frac\delta2$的球的示性函数。对每个$e$，管状区域$T_\delta^e(0)$都包含该球。因此对每个$e$，$K_\delta f(e) \ge c \, \delta^{-(n-1)} \lVert f \rVert_1$。
:::

::: solution exr:hkk-lower
在极坐标中
$$ \lVert f \rVert_2^2 = \pi\delta^2 \cdot \delta^{-2} + 2\pi \int_\delta^1 \frac{dr}{r} = \pi + 2\pi \log \frac1\delta . $$
对$T_\delta^e(0)$中满足$|t| \ge \delta$的$x = te + v$，有$|x| \le (t^2 + \frac{\delta^2}{4})^{1/2} \le \frac{\sqrt5}{2} |t| \le 1$。所以$f(x) \ge \frac{2}{\sqrt5 \, |t|}$，因为这个数小于$\frac1\delta$。对每个$e$，在该管状区域上取平均，得到
$$ K_\delta f(e) \ge 2 \int_\delta^{1/2} \frac{2}{\sqrt5 \, t} \, dt = \frac{4}{\sqrt5} \log \frac{1}{2\delta} \ge \frac{2}{\sqrt5} \log \frac1\delta , $$
因为当$\delta \le \frac14$时，$2\delta \le \delta^{1/2}$。所以$\lVert K_\delta f \rVert_{L^2(S^1)} \ge c \log \frac1\delta$且$\lVert f \rVert_2 \le C (\log \frac1\delta)^{1/2}$。该商至少为$c (\log \frac1\delta)^{1/2}$。
:::

::: solution exr:hkk-dimension
设$B$在每个方向上都包含一个单位线段，并设$0 < s < s_0$。我们证明$\mathcal{H}^s(B) > 0$。于是$\dim_H B \ge s$，引理得证。设$\varepsilon = \frac{s_0 - s}{3}$，并选取$k_0$使$2^{-k_0} < \delta_\varepsilon$。

*球。* 设非空集合$U_1, U_2, \dots$覆盖$B$，直径为$d_i \le 2^{-k_0 - 1}$，并设$\eta > 0$。若$d_i > 0$，则$U_i$在半径为$r_i = 2d_i$的开球内。若$d_i = 0$，取半径$r_i \le 2^{-k_0}$使$r_i^s \le 2^{-i} \eta$。则$\sum r_i^s \le 2^s \sum d_i^s + \eta$。因此，只需找到$c > 0$，使对$B$的每个由开球$B(x_i, r_i)$构成的覆盖（其中$r_i \le 2^{-k_0}$），都有$\sum r_i^s \ge c$。

*一个尺度。* 对于$k > k_0$，设$I_k$为$i$中满足$2^{-k} < r_i \le 2^{-k+1}$的元素集合。设$E_k$为球$B(x_i, r_i)$的并集，$E_k'$为球$B(x_i, 2r_i)$的并集，且满足$i \in I_k$。设$\lambda_k = \frac{1}{2k^2}$，并设$S_k$为满足$e \in S^{n-1}$的元素集合，其中存在某个$a$。
$$ |\{ t \in [0, 1] : a + te \in E_k \}| > \lambda_k . $$
对固定的$a$，由Fatou引理，左端关于$e$是下半连续的，因为$E_k$是开集。所以$S_k$是开集。对每个$e$，集合$B$在这个方向包含一个单位线段，且$E_k$覆盖它。它在$E_k$中各部分的长度之和至少为$1$，而$\sum_k \lambda_k \le \frac{\pi^2}{12} < 1$。所以每个$e$都在某个$S_k$中。因此存在$k$使$\sigma(S_k) \ge \frac{c}{k^2}$，其中$c = \frac{6}{\pi^2} \sigma(S^{n-1})$。我们固定这个$k$。

*界值。* 设$\delta = 2^{-k}$、$e \in S_k$和$a$如上所述。若$a + te \in E_k$且$|v| \le \frac\delta2$，则$a + te + v \in E_k'$，因为$\frac\delta2 < r_i$对$i \in I_k$成立。所以以$a + \frac e2$为中心的管状区域至少包含其测度的一部分$\lambda_k$在$E_k'$内，且$K_\delta 1_{E_k'}(e) \ge \lambda_k$。假设@eq:hkk-dimension给出
$$ |E_k'| \ge c_\varepsilon \, 2^{-k(n - s_0 + \varepsilon)} \, \Big( \frac{1}{2k^2} \Big)^M \Big( \frac{c}{k^2} \Big)^M \ge c' \, 2^{-k(n - s_0 + 2\varepsilon)} , $$
因为 $2^{\varepsilon k} k^{-4M}$ 有正的下界。设 $m$ 为 $I_k$ 的元素个数。则 $|E_k'| \le C m 2^{-kn}$，所以 $m \ge c \, 2^{k(s_0 - 2\varepsilon)}$。我们得到
$$ \sum_i r_i^s \ge m \, 2^{-ks} \ge c \, 2^{k(s_0 - 2\varepsilon - s)} = c \, 2^{k\varepsilon} \ge c . $$
常数$c$依赖于$\varepsilon$、$n$和$M$，但与覆盖无关。
:::

::: solution exr:hkk-slices
设 $f, g \in \mathcal{S}(\mathbb{R}^{n-1})$、$\varphi(t) = e^{-t^2/p}$ 和 $\psi(t) = e^{-t^2/p'}$。对于 $\varepsilon > 0$，设 $F(x) = \varepsilon^{1/p} f(x') \varphi(\varepsilon x_n)$ 和 $G(x) = \varepsilon^{1/p'} g(x') \psi(\varepsilon x_n)$。由于 $\int \varphi^p \, dt = \int \psi^{p'} \, dt = \int e^{-t^2} \, dt = \sqrt\pi$，我们有 $\lVert F \rVert_p \lVert G \rVert_{p'} = \sqrt\pi \, \lVert f \rVert_p \lVert g \rVert_{p'}$。$F$ 的变换为 $\varepsilon^{1/p - 1} \hat f(\xi') \hat\varphi(\frac{\xi_n}{\varepsilon})$。由普朗歇尔定理及代换 $\xi_n = \varepsilon\eta$
$$ \int T_m F \, \overline{G} \, dx = \int_{\mathbb{R}^{n-1}} \int_{\mathbb{R}} m(\xi', \varepsilon\eta) \, \hat f(\xi') \, \overline{\hat g(\xi')} \, \hat\varphi(\eta) \, \overline{\hat\psi(\eta)} \, d\eta \, d\xi' . $$
左边至多为 $\lVert m \rVert_{\mathcal{M}_p} \sqrt\pi \, \lVert f \rVert_p \lVert g \rVert_{p'}$。对于 $\varepsilon \to 0$ 和几乎每一个 $\xi'$，因子 $m(\xi', \varepsilon\eta)$ 趋于 $m_0(\xi')$。函数 $m$ 有界，因此可应用控制收敛定理。极限是
$$ \int m_0 \, \hat f \, \overline{\hat g} \, d\xi' \int \hat\varphi \, \overline{\hat\psi} \, d\eta = \sqrt\pi \int T_{m_0} f \, \overline{g} \, dx' , $$
因为$\int \hat\varphi \, \overline{\hat\psi} \, d\eta = \int \varphi\psi \, dt = \int e^{-t^2} \, dt$。我们除以$\sqrt\pi$：
$$ \Big| \int T_{m_0} f \, \overline{g} \, dx' \Big| \le \lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p \lVert g \rVert_{p'} \qquad (f, g \in \mathcal{S}(\mathbb{R}^{n-1})) . $$
Schwartz函数在每个范数下都能逼近$L^2 \cap L^p$中的每个函数，也能在每个范数下逼近$L^2 \cap L^{p'}$中的每个函数。因此该估计对所有$f \in L^2 \cap L^p$和$g \in L^2 \cap L^{p'}$成立。结合@lem:hip-converse，得到$\lVert T_{m_0} f \rVert_p \le \lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p$。
:::

::: solution exr:hkk-tubes
1. 设$U$为该并集。由柯西–施瓦茨不等式和@eq:hkk-overlap
$$ (N\delta)^2 = \Big( \int_U \sum_j 1_{T_j} \, dx \Big)^2 \le |U| \sum_{j, k} |T_j \cap T_k| \le |U| \cdot C N \delta \log \frac1\delta . $$

2. 一个线性变换会以相同的因子改变所有面积，并保持平移不变。因此，我们可以取$T$，其顶点为$(-\frac12, 0)$、$(\frac12, 0)$和$(0, 1)$。设$w = 2^{-k}$，并设$u_j$是从第$j$个薄三角形底边中点$(x_j, 0)$指向其顶点的向量。所以$u_j = (-x_j, 1)$且$1 \le |u_j| \le \frac{\sqrt5}{2}$。当取$h = (1, 0)$时，该薄三角形包含由这些点构成的平行四边形。
$$ V_j - tu_j + sh , \qquad \tfrac12 \le t \le 1 , \quad |s| \le \tfrac w4 . $$
设$n_j$为与$u_j$正交的单位向量。则$n_j = \pm |u_j| h + \beta u_j$，其中$|\beta| \le \frac12$。因此平行四边形包含满足$|\tau| \le \frac18$且$|\rho| \le \frac w8$的点$V_j - \frac34 u_j + \tau \frac{u_j}{|u_j|} + \rho n_j$。这是一个长为$\frac14$、宽为$\frac w4$的矩形。按$4$放大后，它成为宽为$\delta = w$的管状区域。

对$i \ne j$，$u_i$与$u_j$之间夹角的正弦为$\frac{|x_i - x_j|}{|u_i| |u_j|} \ge \frac45 |i - j| w$。因此，就每隔一个的第二个下标而言，这些方向间的距离至少为$\delta$。用$N \ge \frac{1}{2\delta}$根管的第一部分表明，放大后的并集面积至少为$\frac{c}{\log(1/\delta)} = \frac{c}{k \log 2}$。放大倍数$16$和$|T| = \frac12$只改变$c$。
:::

::: solution exr:hkk-partial-sums
假设对每个$f$，$S_N f$都在$L^p$中收敛。由@thm:omap-banach-steinhaus，存在常数$C$，使对所有$N$和$f$都有$\lVert S_N f \rVert_p \le C \lVert f \rVert_p$。我们证明，这将推出单位圆盘的示性函数是$L^p$乘子，从而与@thm:hkk-fefferman矛盾。

设$f, g \in C_c^\infty(\mathbb{R}^2)$，并取$N$足够大，使两个函数在正方形$[-\frac N2, \frac N2]^2$外都为$0$。设$F_N$为周期函数，在$[-\frac12, \frac12]^2$上等于$f(Nx)$；$G_N$同样由$g$定义。它们的系数为$N^{-2} \hat f(\frac kN)$和$N^{-2} \hat g(\frac kN)$。它们的范数为$\lVert F_N \rVert_p = N^{-2/p} \lVert f \rVert_p$和$\lVert G_N \rVert_{p'} = N^{-2/p'} \lVert g \rVert_{p'}$。所以
$$ \Big| N^{-4} \sum_{|k| \le N} \hat f \big( \tfrac kN \big) \, \overline{\hat g \big( \tfrac kN \big)} \Big| = \Big| \int_{\mathbb{T}^2} S_N F_N \, \overline{G_N} \, dx \Big| \le C N^{-2} \lVert f \rVert_p \lVert g \rVert_{p'} . $$
我们乘以$N^2$。左边则成为一个黎曼和，当$N \to \infty$时，它趋近于函数$\hat f \, \overline{\hat g}$在单位圆盘上的积分。若$T$是其符号为圆盘指示函数的算子，则该积分等于$\int Tf \, \overline{g} \, dx$。所以
$$ \Big| \int Tf \, \overline{g} \, dx \Big| \le C \lVert f \rVert_p \lVert g \rVert_{p'} \qquad (f, g \in C_c^\infty(\mathbb{R}^2)) . $$
如同解@exr:hkk-slices结束时，密度与@lem:hip-converse给出$\lVert Tf \rVert_p \le C \lVert f \rVert_p$。对于$p' = \infty$，我们用在$L^2$中的光滑函数近似一个简单的函数$g$，且对$|g|$有相同的上界。
:::

::: solution exr:hkk-box
*延拓算子。* 设$\frac{2n}{n-1} < s < \infty$。由@eq:hrs-restriction-conjecture，对所有球面上的有界博雷尔函数$g$，均有$\lVert Eg \rVert_s \le C \lVert g \rVert_\infty$成立。

*波。* 设$\delta > 0$很小，设$e_1, \dots, e_N$是两两距离至少为$5\delta$的方向构成的极大集合。则$N \ge c \, \delta^{-(n-1)}$。这些帽$S_j = \{\xi \in S^{n-1} : |\xi - e_j| \le 2\delta\}$互不相交。对点$y_j \in \mathbb{R}^n$，令$g_j(\xi) = e^{-2\pi i y_j \cdot \xi} 1_{S_j}(\xi)$。则$Eg_j(x) = E1_{S_j}(x - y_j)$。由@eq:hrs-knapp，在$\delta$中用$2\delta$代替，就在上得到$|Eg_j| \ge c \, \delta^{n-1}$
$$ P_j = \Big\{ y_j + \tau e_j + x' : |\tau| \le \frac{1}{24\delta^2} , \ x' \perp e_j , \ |x'| \le \frac{1}{24\delta} \Big\} . $$
设$r_1, \dots, r_N$为@thm:hlp-khinchin中的拉德马赫函数。对每个$t$，函数$g = \sum_j r_j(t) g_j$满足$|g| \le 1$。因此$\int |\sum_j r_j(t) Eg_j|^s \, dx \le C$。我们在$t$上积分，交换积分顺序，并使用欣钦不等式：
$$ c \, \delta^{(n-1)s} \int \Big( \sum_j 1_{P_j} \Big)^{s/2} dx \le \int \Big( \sum_j |Eg_j|^2 \Big)^{s/2} dx \le C . $$
按$12\delta^2$所作的伸缩变换把$P_j$映成一根管状区域$T_j$，其长度为$1$，宽度为$\delta$，方向为$e_j$。它的中心$12\delta^2 y_j$是任意的。在$x$上的积分是新积分的$(12\delta^2)^{-n}$倍。这就是@eq:hkk-square-tubes。

*集合。* 设$B$有界，且在每个方向上都含有一条单位线段。对$T_j$，取沿方向$e_j$的线段周围的管状区域。它位于闭的$\frac\delta2$-邻域$B_\delta$内。这些测度$|T_j|$之和至少为$c$。取指数为$\frac s2 > 1$的赫尔德不等式，得到
$$ c \le \int_{B_\delta} \sum_j 1_{T_j} \, dx \le |B_\delta|^{1 - 2/s} \, \big( C \, \delta^{2n - (n-1)s} \big)^{2/s} . $$
所以$|B_\delta| \ge c \, \delta^\kappa$，其中$\kappa = \frac{2((n-1)s - 2n)}{s - 2}$。若$N_\delta(B)$个边长为$\delta$的网格立方体与$B$相交，则以其中心为心、半径为$(\sqrt n + 1)\delta$的球覆盖$B_\delta$。因此$N_\delta(B) \ge c \, \delta^{-n} |B_\delta| \ge c \, \delta^{\kappa - n}$，且下盒维数至少为$n - \kappa$。当$s \to \frac{2n}{n-1}$时，有$\kappa \to 0$。上盒维数至多为$n$。所以两者都是$n$。
:::

::: solution exr:hkk-wolff
在这个证明中，$c$和$C$依赖于$c_0$和$\theta_0$。令$E = \bigcup T_j$，并令$A = \sum |T_j|$。则$A \ge c$，且$N \le C\delta^{-2}$，因为方向之间相互分离。

*两根管子。* 若$x$和$x + h$都在$T_j \cap T_k$中，则$h$分别与$e_j$和$e_k$正交的部分至多为$\delta$。因此$|h| \sin\theta_{jk} \le C\delta$，并且
$$ |T_j \cap T_k| \le \frac{C\delta^3}{\delta + \theta_{jk}} . $$

*一根茎。* 柯西-施瓦茨不等式给出$A^2 \le |E| \sum_{j,k} |T_j \cap T_k|$。由假设，满足$\theta_{jk} \ge \theta_0$的配对之和至少为$\frac{A^2}{2|E|}$。所以存在一根管子，称为*茎*$T_0$，它对其余指标求和至少为$\frac{A^2}{2N|E|} \ge \frac{c \, \delta^2}{|E|}$。每一项至多为$C\delta^3$。因此至少有$m = \frac{c}{\delta |E|}$根管子与茎的夹角至少为$\theta_0$。这些管子称为*鬃毛*。

*平面。* 设$e_0$为茎的方向，$\ell$为其轴。设$P_1, \dots, P_L$是过$\ell$的平面，使得每个过$\ell$的平面与其中一个的夹角至多为$\delta$，其中$L \le \frac C\delta$，且这些平面两两夹角至少为$\frac\delta2$。方向为$e$的一根鬃毛含有一点，该点到某个点$p \in \ell$的距离不超过$\frac\delta2$。因此它到平面$p + \operatorname{span}(e_0, e)$的距离不超过$C\delta$，到某个$P_i$的距离也不超过$C\delta$。我们把它归入这个$i$。设$m_i$是归入$P_i$的鬃毛数，则$\sum m_i \ge m$。

*远离茎的部分。* 令$\rho = c \, \theta_0$，并令$T_j'$为鬃毛$T_j$中到$\ell$的距离至少为$\rho$的部分。$T_j$中到$\ell$的距离不超过$\rho$的部分，长度至多为$\frac{C(\rho + \delta)}{\sin\theta_0}$。所以对小的$c$和小的$\delta$，有$|T_j'| \ge \frac12 |T_j|$。到$\ell$的距离至少为$\rho$的点，至多落在$C$个平面$P_i$的$C\delta$范围内。令$E_i$为$P_i$中鬃毛$T_j$所对应的$T_j'$的并。于是每一点至多属于$C$个集合$E_i$，且$|E| \ge c \sum_i |E_i|$。

*一个平面。* $P_i$的鬃毛方向都在某个大圆的$C\delta$范围内，且它们之间的距离至少为$\delta$。所以对固定的$j$，至多有$C$根鬃毛满足$\theta_{jk} \in [r\delta, (r+1)\delta)$，这对每个整数$r \ge 0$都成立。如同@eq:hkk-overlap中那样，$P_i$的鬃毛$k$上的$|T_j \cap T_k|$之和至多为$C\delta^2 \log \frac1\delta$。柯西-施瓦茨不等式给出
$$ (c \, m_i \delta^2)^2 \le |E_i| \cdot C m_i \delta^2 \log \frac1\delta , \qquad |E_i| \ge \frac{c \, m_i \delta^2}{\log \frac1\delta} . $$

*结论。* 把这些界加起来：
$$ |E| \ge \frac{c \, m \, \delta^2}{\log \frac1\delta} \ge \frac{c \, \delta}{|E| \log \frac1\delta} . $$
所以$|E|^2 \ge \frac{c \, \delta}{\log(1/\delta)}$。当$\delta$不小的时候，$|E| \ge |T_1|$就足够了。

@wolff1995的完整定理不需要对角度作任何假设，它在$\mathbb{R}^n$中成立，并且对只含每根管子一部分的集合$E$也成立。其证明通过改变尺度来处理小角度。我们在此不证明。该结果给出维数$\frac{n+2}{2}$，并且对$n = 3$，给出$\frac52 = 3 - \frac12$。
:::

::: solution exr:hkk-finite-fields
设$V$是$F$上$n$个变量、次数至多为$q - 1$的所有多项式构成的集合。满足$i_1 + \dots + i_n \le q - 1$的单项式$x_1^{i_1} \cdots x_n^{i_n}$构成一组基，所以$\dim V = \binom{q + n - 1}{n}$。

假设$|K| < \dim V$。对$x \in K$的条件$P(x) = 0$是关于$P$的系数的$|K|$个线性方程。因此存在$P \in V$，即$P \ne 0$，它在$K$上等于零。设$d$为它的次数。由于$K$非空，$1 \le d \le q - 1$。设$P_d$为次数恰为$d$的项之和，于是$P_d \ne 0$。

设$b \ne 0$，并设$a$如假设中所述。多项式$t \mapsto P(a + tb)$的次数至多为$d < q$，且对所有$q$个元素$t \in F$，它都满足$0$。所以它的所有系数都是$0$。$t^d$的系数是$P_d(b)$。因此对所有$b \ne 0$都有$P_d(b) = 0$，且由于$d \ge 1$，有$P_d(0) = 0$。

但是，若一个多项式$Q \ne 0$在每个变量上的次数都小于$q$，它就不可能在$F^n$上处处为零。当$n = 1$时，它的零点少于$q$个。当$n > 1$时，我们写成$Q = \sum_i Q_i(x_1, \dots, x_{n-1}) x_n^i$。有某个$Q_i$不等于$0$，由归纳法，它在某个点$(x_1, \dots, x_{n-1})$处不等于$0$。于是$Q$是$x_n$中的一个非零多项式，其零点少于$q$个。这与$P_d = 0$在$F^n$上矛盾。

所以$|K| \ge \binom{q+n-1}{n} = \frac{q(q+1) \cdots (q + n - 1)}{n!} \ge \frac{q^n}{n!}$。
:::

::: solution exr:hkk-search
兰兰的函数`Search`在`examples/N13/kakeya`中具有第一步$0.02$，只要它大于容差$0.001$，就不断将其减半，直到最后一步为$0.00125$。面积从$0.280 \, |T|$下降到$0.250 \, |T|$，这相当于$\frac{2}{k+2}$的$k = 6$。比值大约是$0.862$、$0.870$、$0.823$、$0.810$、$0.705$和$0.710$。@exr:hkk-best-ratio的比值为$\frac78$、$\frac67$、$\frac56$、$\frac45$、$\frac34$和$\frac23$。这些比值彼此接近，且在此点附近面积变化很小。

搜索在此停止，但$\frac{2}{k+2}$并非最小面积。它是边界值的最小值，将耳朵视为互不相交来计算。对于$k = 3$以及比值$\frac23$、$\frac78$、$\frac23$，面积为$\frac{1553}{3888} |T| = 0.3994 \, |T|$，小于$\frac25 |T|$。对于$k = 4$和$\frac45$、$\frac23$、$\frac{9}{10}$、$\frac23$，面积为$\frac{3731}{11250} |T| = 0.3316 \, |T|$，小于$\frac13 |T|$。对于$k = 6$和$0.856$、$0.760$、$0.945$、$0.660$、$0.894$、$0.681$，面积约为$0.248 \, |T|$。对于这些比值，边界大于$\frac{2}{k+2}$，但耳朵的公共部分面积超过这一差值。
:::

::: solution exr:hkk-lean
商$\frac{\log k}{k}$趋近于$0$。对于$k \ge 1$，我们有$0 \le 1 - \frac{\log k}{k}$和$\big( 1 - \frac{\log k}{k} \big)^k \le e^{-\log k} = \frac1k$。因此第一项在$0$与$\frac{1}{k^2}$之间。

```lean
import Mathlib.Analysis.Complex.Exponential
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Analysis.SpecialFunctions.Pow.Asymptotics
import Mathlib.Analysis.SpecificLimits.Basic

open Filter Topology Real

/-- For `α = 1 - log k / k`, the bound `α ^ (2k) + 2(1 - α)` of the tree tends to 0. -/
theorem tree_bound_tendsto : Tendsto
    (fun k : ℕ => (1 - log k / k) ^ (2 * k) + 2 * (1 - (1 - log k / k))) atTop (𝓝 0) := by
  have h1 : Tendsto (fun k : ℕ => log k / k) atTop (𝓝 0) :=
    isLittleO_log_id_atTop.tendsto_div_nhds_zero.comp tendsto_natCast_atTop_atTop
  have h2 : Tendsto (fun k : ℕ => (1 / (k : ℝ)) ^ 2) atTop (𝓝 0) := by
    simpa using (tendsto_one_div_atTop_nhds_zero_nat (𝕜 := ℝ)).pow 2
  have h3 : Tendsto (fun k : ℕ => (1 - log k / k) ^ (2 * k)) atTop (𝓝 0) := by
    refine squeeze_zero' (Eventually.of_forall fun k => ?_) ?_ h2
    · rw [pow_mul]
      positivity
    · filter_upwards [eventually_ge_atTop 1] with k hk
      have hk' : (0 : ℝ) < k := by exact_mod_cast hk
      have hle : log k ≤ k := (log_le_sub_one_of_pos hk').trans (by linarith)
      have hq : (0 : ℝ) ≤ 1 - log k / k := by
        rw [sub_nonneg, div_le_one hk']
        exact hle
      have he : (1 - log k / k) ^ k ≤ 1 / k := by
        calc (1 - log k / k) ^ k ≤ exp (-log k) := one_sub_div_pow_le_exp_neg hle
          _ = 1 / k := by rw [exp_neg, exp_log hk', one_div]
      calc (1 - log k / k) ^ (2 * k) = ((1 - log k / k) ^ k) ^ 2 := by rw [mul_comm, pow_mul]
        _ ≤ (1 / (k : ℝ)) ^ 2 := pow_le_pow_left₀ (pow_nonneg hq k) he 2
  simpa using h3.add (h1.const_mul 2)
```

该代码已用 Lean 4.36.0 和 Mathlib 检查过。
:::
