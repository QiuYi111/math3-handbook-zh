---
title: 球面定理
---

在球面上，每个点$p$都有一个最远点$q$，沿经线的流动从$p$流向$q$。本节在每个具有$K \ge 1$且直径大于$\frac{\pi}{2}$的完备流形上寻找这样的流动。

## 距离函数的临界点

设$M$是完备且连通的，$p \in M$和$x \ne p$。函数$d(p, \cdot)$在割线集上不光滑。但我们知道它在哪些方向上递减：沿从$p$出发的最短测地线方向。设$\Gamma_x \subset T_xM$为从$x$到$p$的所有单位速度最短测地线的初始向量集合。该集合是紧致且非空的。

::: definition def:rtop-critical (临界点)
如果对每个$v \in T_xM$，都存在$u \in \Gamma_x$满足$\langle u, v \rangle \ge 0$，那么点$x$是距离函数$d(p, \cdot)$的一个**临界点**。$p$本身也称为临界点。其他点称为*正则点*。
:::

所以$x$是正则的，当且仅当某个$v$对所有$u \in \Gamma_x$（@fig:rtop-critical）满足$\langle u, v \rangle < 0$。然后我们可以沿方向$v$远离$p$。

::: lemma lem:rtop-berger-max (伯杰)
如果$d(p, \cdot)$在$q \ne p$处有局部最大值，那么$q$对$p$是临界点。
:::

::: proof
设$v \in T_qM$为单位向量，$c(t) = \exp_q(tv)$。对$t_j \to 0$、$t_j > 0$，设$u_j$是从$c(t_j)$到$p$的最短测地线$\sigma_j$的初始向量，并取子列使$u_j \to u$。则$u \in \Gamma_q$。设$\theta_j$为$u_j$与$-c'(t_j)$的夹角，即指向$q$的方向。取一个很小的$s > 0$。到$\sigma_j(s)$的距离在$q$附近光滑，而且具体的界与$j$无关。所以
$$ d(p, q) \le d(p, c(t_j)) - s + d(\sigma_j(s), q) \le d(p, c(t_j)) - t_j \cos\theta_j + C t_j^2 . $$ {#eq:rtop-berger-max}
当$j$很大时，有$d(p, c(t_j)) \le d(p, q)$，所以$\cos\theta_j \le Ct_j$。取极限得$\langle u, -v \rangle \le 0$。
:::

::: example ex:rtop-torus-critical (平方环面)
在$\mathbb{R}^2/\mathbb{Z}^2$上取$p = 0$。割点集外的点只有一个$u$，所以是正则点。在割点集（@ex:svar-cut-examples）上，满足$0 < |y| < \frac12$的点$(\frac12, y)$有两个向量$u$，它们都含有指向$-y$方向的分量，所以是正则点。当$y = 0$时，两个向量方向相反，该点是临界点。有四个向量的点$(\frac12, \frac12)$也是临界点。所以共有四个临界点：$0$、$(\frac12, 0)$、$(0, \frac12)$和$(\frac12, \frac12)$。
:::

::: figure fig:rtop-critical {fig=g8-rtop-critical width=1.0}
正方形环面，点$p$位于基本区域的角上。箭头是$\Gamma_x$中的向量，线段是指向$p$的最短测地线。（a）点$(\frac12, 0)$和中点$(\frac12, \frac12)$是临界点：不存在一个半平面，能把它内部的箭头全部包含进去。（b）割点集上的点$(\frac12, 0.3)$和点$(0.3, 0.7)$是正则点。虚线把全部箭头分在了一侧。
:::

## Grove与Shiohama的定理

**球面定理**由曲率和尺寸的界推出流形是球面。

::: theorem thm:rtop-grove-shiohama (Grove 和 Shiohama)
设$M$是$n \ge 2$维完备连通黎曼流形，且$K \ge 1$，$\operatorname{diam} M > \frac{\pi}{2}$。则$M$同胚于$S^n$。
:::

::: proof
*计划：取距离最大的两个点 $p$ 和 $q$。根据托普诺戈夫定理，其他点均非临界点。因此，在 $M \setminus \{p, q\}$ 上存在一个向量场，其流从 $p$ 流向 $q$（@fig:rtop-sphere）。*

由@thm:svar-bonnet-myers，$M$是紧致的。设$D = \operatorname{diam} M = d(p, q) > \frac{\pi}{2}$。

*第1步：第三个点处的角。* 设$x \ne p, q$，且$a = d(x, p)$、$b = d(x, q)$。取$u \in \Gamma_x$，设$u'$是从$x$到$q$的最短测地线的初始向量，$\alpha$是它与该向量的夹角。我们断言$\alpha > \frac{\pi}{2}$。由@thm:rtop-toponogov和@eq:rtop-cosines，对$k = 1$有
$$ \cos D \ge \cos a \cos b + \sin a \sin b \cos\alpha . $$ {#eq:rtop-angle}
这里$0 < a, b \le D$且$\cos D < 0$。假设$\cos\alpha \ge 0$。那么$\cos a \cos b \le \cos D < 0$。所以$a$和$b$中有一个，设它为$a$，小于$\frac{\pi}{2}$，另一个更大。因为$b \le D$，我们有$\cos b \ge \cos D$，但$|\cos b| \cos a < |\cos b| \le |\cos D|$，这是因为$a > 0$。所以$\cos a \cos b > \cos D$，矛盾。

由此，$q$是从$p$出发距离为$D$的唯一一点：否则另一点$x$会由@lem:rtop-berger-max成为临界点。这样对$v = u'$就会存在$u \in \Gamma_x$满足$\langle u, u' \rangle \ge 0$。同样，没有$x \ne p, q$是对$p$或$q$的临界点。

*第2步：向量场。* 设$\varepsilon > 0$，且$2\varepsilon < \operatorname{inj}(M)$、$4\varepsilon < D$。我们需要在$M \setminus \{p, q\}$上有一个光滑向量场$X$，满足
$$ \langle X(x), u \rangle < 0 \qquad \text{for all } x \ne p, q \text{ and } u \in \Gamma_x , $$ {#eq:rtop-field}
对$0 < d(p, x) \le \varepsilon$有$\operatorname{grad} d(p, \cdot)$；对$0 < d(q, x) \le \varepsilon$有$-\operatorname{grad} d(q, \cdot)$。

对$x_0 \ne p, q$，设$Y$是$x_0$附近的光滑向量场，满足第1步中的$Y(x_0) = u'$。那么只要$x$落在$x_0$的一个小邻域$N$内，就有$\langle Y, u \rangle < 0$对一切$u \in \Gamma_x$成立。否则存在$x_j \to x_0$和$u_j \in \Gamma_{x_j}$满足$\langle Y, u_j \rangle \ge 0$。这些$u_j$的一个极限属于$\Gamma_{x_0}$，这与第1步矛盾。如果$d(p, x_0) > \varepsilon$且$d(q, x_0) > \varepsilon$，就在两个闭球之外选取$N$。这些$N$连同集合$0 < d(p, x) < 2\varepsilon$、$0 < d(q, x) < 2\varepsilon$及其径向场一起覆盖$M \setminus \{p, q\}$。在第一个集合上$\Gamma_x = \{-\operatorname{grad} d(p, \cdot)\}$，在第二个集合上$-\operatorname{grad} d(q, \cdot) = u'$。所以径向场也满足@eq:rtop-field。条件@eq:rtop-field关于$X$是凸的。用单位分解把它们拼起来（@thm:pou-partition-exists）。在半径为$\varepsilon$的闭球上，覆盖中只有这一个集合起作用，所以那里$X$就是径向场。

*第 3 步。流离开$p$。* 设$M_\varepsilon$是所有满足$d(p, x) \ge \varepsilon$和$d(q, x) \ge \varepsilon$的$x$组成的紧集。所有满足$x \in M_\varepsilon$的$u \in \Gamma_x$组成的集合是紧的，所以存在$\mu > 0$，使$\langle X, u \rangle \le -\mu$在其上成立。设$\varphi(t)$是$X$在$M_\varepsilon$中的一条流线，且$h(t) = d(p, \varphi(t))$。我们断言
$$ h(t) - h(t_1) \ge \mu (t - t_1) \qquad \text{for } t \ge t_1 . $$ {#eq:rtop-growth}
固定 $t$，令 $u \in \Gamma_{\varphi(t)}$，并令 $\sigma$ 为到 $p$ 且满足 $\sigma'(0) = u$ 的最短测地线。对于较小的 $s > 0$，函数 $\eta = d(\sigma(s), \cdot)$ 在 $\varphi(t)$ 附近是光滑的，且其在该处的梯度为 $-u$。因此，对于较小的 $\tau > 0$
$$ h(t - \tau) \le h(t) - s + \eta(\varphi(t - \tau)) = h(t) + \tau \langle X, u \rangle + O(\tau^2) \le h(t) - \mu\tau + O(\tau^2) . $$
于是对每个 $\mu_1 < \mu$，函数 $h(t) - \mu_1 t$ 在 $t$ 处的值大于所有满足$\tau > 0$较小的 $t - \tau$ 处的值。在 $[t_1, t_2]$ 上连续、且在每一点 $t > t_1$ 都具有这一性质的函数，其值不低于在 $t_1$ 处的值。事实上，设它在 $[t_1, t_2]$ 上的最小值在 $m$ 处取到。若 $m > t_1$，则在 $m$ 之前不远处有更小的值。这就证明了 @eq:rtop-growth 对 $\mu_1$ 成立，进而对 $\mu$ 成立。

*步骤 4. 同胚。* 对单位向量 $\omega \in T_pM$，令 $\varphi_\omega$ 为满足：当 $0 < t \le \varepsilon$ 时，有 $\varphi_\omega(t) = \exp_p(t\omega)$ 的流线。经过 $\varepsilon$ 之后，到 $p$ 的距离不再降到 $\varepsilon$ 以下，因为那里的场是径向的。由 @eq:rtop-growth，这条流线在时刻 $\varepsilon + \frac{D}{\mu}$ 之前离开 $M_\varepsilon$。因此它进入以 $q$ 为中心、半径为 $\varepsilon$ 的球，并在其中沿一条半径到达 $q$。它在有限时间 $T(\omega)$ 到达 $q$。反之，设 $x \ne p, q$。同样由 @eq:rtop-growth，过 $x$ 的流线在时间反向上离开 $M_\varepsilon$。这只能发生进入以 $p$ 为中心的球，因此它来自 $p$。于是每个满足 $x \ne p, q$ 的 $\varphi_\omega(t)$ 恰好对应一个 $\omega$ 和一个 $t \in (0, T(\omega))$。

$\varphi_\omega$ 进入以 $q$ 为中心的球的时刻连续依赖于 $\omega$，因为流是连续的，且 $X$ 与球面边界正交。因此 $T$ 是连续的。设 $S$ 为 $T_pM$ 的单位球面。定义
$$ \Psi \colon S \times [0, 1] \to M , \qquad \Psi(\omega, s) = \varphi_\omega(s \, T(\omega)) , \quad \Psi(\omega, 0) = p , \ \Psi(\omega, 1) = q . $$ {#eq:rtop-homeo}
它是连续的：在 $s = 0$ 附近有 $d(p, \Psi(\omega, s)) = s \, T(\omega)$，在 $s = 1$ 附近有 $d(q, \Psi(\omega, s)) = (1 - s) T(\omega)$。它是满射。它只粘合满足 $s = 0$ 的点，以及满足 $s = 1$ 的点。从 $S \times [0, 1]$ 到 $T_pM \times \mathbb{R}$ 的单位球面的映射 $(\omega, s) \mapsto (\sin(\pi s) \, \omega, \cos(\pi s))$ 是满射，并且粘合相同的点。因此存在一个双射 $S^n \to M$，把这两幅图中的一个对应到另一个。两个映射都是从紧致空间到豪斯多夫空间的连续满射，因此都是商映射。故该双射在两个方向上都是连续的。
:::

::: figure fig:rtop-sphere {fig=g8-rtop-sphere width=1.0}
半轴为 $0.7$、$0.75$、$0.9$ 的椭球，其中 $K \ge 1.0754$。(a) 极点 $p$ 和 $q$ 的距离为 $2.5231$。粗线是场 $X = -\operatorname{grad} z$ 的流线，它满足 @eq:rtop-field。(b) 沿着其中三条流线，以弧长 $s$ 为参数，$X$ 与到 $p$ 的最短测地线之间的夹角保持在 $\frac{\pi}{2}$ 以上。
:::

::: example ex:rtop-half-pi (极限 $\frac{\pi}{2}$)
对于 $n \ge 2$，空间 $\mathbb{C}P^n$ 带有 $1 \le K \le 4$，其直径为 $\frac{\pi}{2}$（@ex:svar-cut-examples），且它不与 $S^{2n}$ 同胚，因为其在次数 $2$ 的同调不是 $0$。又 $\mathbb{R}P^n$ 带有 $K = 1$ 时直径为 $\frac{\pi}{2}$。因此若直径等于 $\frac{\pi}{2}$（@exr:rtop-diameter-limit），该定理不成立。
:::

## 夹紧曲率

正曲率的黎曼流形具有$\delta$**-夹紧曲率**，如果对所有的平面$\sigma$和$\sigma'$，都有$K(\sigma) \ge \delta \, K(\sigma')$，不同的点处也成立。如果不等式是严格的，就称它是*严格*$\delta$-夹紧的。把度量乘以一个常数后，这相当于$\delta \le K \le 1$。

::: theorem thm:rtop-sphere (Rauch、Berger 和 Klingenberg 球面定理)
设 $M$ 为紧致单连通黎曼流形，维数为 $n \ge 2$，且 $\frac14 < K \le 1$。则 $M$ 同胚于 $S^n$。
:::

::: proof
紧流形的平面集合是紧的，因此 $K$ 有最小值 $\delta > \frac14$。单连通流形是可定向的：其定向二重覆盖（@prop:stk-double-cover）不可能连通。若 $n$ 为偶数，则由 @thm:rtop-klingenberg 得出 $\operatorname{inj}(M) \ge \pi$。若 $n$ 为奇数，我们使用 Klingenberg 在 @sec:rtop-klingenberg 中的结论，该结论我们尚未证明。一个点和它的割点之间的距离至少为 $\operatorname{inj}(M)$，因此 $\operatorname{diam} M \ge \pi$。把度量乘以 $\delta$。此时有 $K \ge 1$ 和 $\operatorname{diam} M \ge \pi\sqrt{\delta} > \frac{\pi}{2}$。结论就是 @thm:rtop-grove-shiohama。
:::

$\mathbb{C}P^n$ 带有 $\frac14 \le K \le 1$ 的度量表明不能把 $\frac14$ 包括进去。在 $\mathbb{R}P^n$ 上有 $K = 1$，所以需要“单连通”这一条件。

::: example ex:rtop-spheroid-pinching (旋转椭球)
在半轴为 $1, 1, c$、$c \ge 1$ 的旋转椭球上，曲率为 $\frac{c^2}{w^4}$，其中 $1 \le w \le c$（@ex:rcur-spheroid）。因此它从 $c^{-2}$ 变化到 $c^2$，夹紧常数为 $c^{-4}$。当 $c < \sqrt2$ 时，它大于 $\frac14$。
:::

::: check chk:rtop-sphere
1. $S^n$ 中哪些点是 $p$ 的临界点？哪些点是 $\mathbb{R}P^2$ 上的临界点？
2. @thm:rtop-grove-shiohama 的证明在哪里用到了直径大于 $\frac{\pi}{2}$？
3. 紧致单连通的 $M$，维数为 $4$，且 $1 \le K \le 3.9$。$M$ 是什么？
:::
