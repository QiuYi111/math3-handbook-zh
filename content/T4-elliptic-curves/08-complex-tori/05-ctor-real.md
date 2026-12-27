---
title: 实点构成的子群
---

在环面上，第二章的一个或两个实分支来自复共轭。

## 共轭不变的格

::: lemma lem:ctor-real-lattice (实格)
设$\bar\Lambda = \Lambda$。则$\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$，其中$\omega_1 > 0$，且$\Lambda$有基$\omega_1, \omega_2$，它要么是*矩形*的，满足$\omega_2 \in i\mathbb{R}$，要么是*菱形*的，满足$\omega_2 = \omega_1/2 + iv$和$v > 0$。
:::

::: proof
对于$\lambda \in \Lambda$，$\lambda + \bar\lambda = 2\operatorname{Re}\lambda$和$\lambda - \bar\lambda = 2i\operatorname{Im}\lambda$都位于$\Lambda$中。因此$\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$和$\Lambda \cap i\mathbb{R} = \mathbb{Z}iu$在$\omega_1, u > 0$下成立，且$\Lambda_0 = \mathbb{Z}\omega_1 + \mathbb{Z}iu$满足$\Lambda_0 \subseteq \Lambda \subseteq \tfrac12\Lambda_0$。在$\tfrac12\Lambda_0/\Lambda_0$的三个类$\omega_1/2$、$iu/2$和$(\omega_1 + iu)/2$中，前两类不在$\Lambda$中。所以$\Lambda = \Lambda_0$，或$\Lambda$具有基底$\omega_1$、$(\omega_1 + iu)/2$。
:::

设$E$是定义在$\mathbb{R}$上的曲线。对$g_2$和$g_3$的求和进行共轭运算，可知$\bar\Lambda$与$\Lambda$具有相同的实不变量，因此由@thm:ctor-j-agree中的唯一性得$\bar\Lambda = \Lambda$。对@eq:ell-wp进行共轭运算得到$\wp(\bar z) = \overline{\wp(z)}$，所以$\psi(\bar z) = \overline{\psi(z)}$。

## 一个或两个圆圈

::: theorem thm:ctor-real-components (实点)
设$E$是定义在$\mathbb{R}$上的椭圆曲线，其格为$\Lambda$，且$\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$。

1. 如果$\Delta > 0$，则$\Lambda$是矩形，$E(\mathbb{R}) = \psi(\mathbb{R}) \cup \psi(\omega_2/2 + \mathbb{R})$是两个圆，且$E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。
2. 若$\Delta < 0$，则$\Lambda$为菱形，且$E(\mathbb{R}) = \psi(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z}$。

在两种情况下，$t \mapsto \psi(t\omega_1)$是从$\mathbb{R}/\mathbb{Z}$到经过$O$的$E^0(\mathbb{R})$的同构。
:::

::: proof
点$\psi(z)$是实数当且仅当$z - \bar z = 2i\operatorname{Im}z \in \Lambda \cap i\mathbb{R}$。对于矩形晶格$\Lambda \cap i\mathbb{R} = \mathbb{Z}\omega_2$，有$z \in \mathbb{R} + \mathbb{Z}\omega_2/2$，从而得到$\mathbb{R}/\mathbb{Z}\omega_1$的两个陪集。对于菱形晶格$m\omega_1 + n\omega_2$仅为虚数的情形是$n = 2k$、$m = -k$，因此有$\Lambda \cap i\mathbb{R} = \mathbb{Z}\,2iv$。然后有$z \in \mathbb{R} + \mathbb{Z}iv = \mathbb{R} + \Lambda$，因为$iv = \omega_2 - \omega_1/2$。在两种情况下，$t \mapsto \psi(t\omega_1)$都是连续同态，其核为$\mathbb{Z}$。

由@eq:ell-roots，得$\Delta = g_2^3 - 27g_3^2 = 16\big((e_1 - e_2)(e_1 - e_3)(e_2 - e_3)\big)^2$。对于矩形晶格，每个半周期$h$满足$\bar h \equiv h$，因此$e_i$为实数且$\Delta > 0$。对于菱形晶格$\bar\omega_2 = \omega_1 - \omega_2$，故$e_1$为实数且$e_3 = \bar e_2$。于是$(e_1 - e_2)(e_1 - e_3) = |e_1 - e_2|^2 > 0$和$(e_2 - e_3)^2 < 0$，所以$\Delta < 0$。
:::

这与@prop:glaw-real-components一致，椭圆是陪集$\psi(\omega_2/2) + E^0(\mathbb{R})$（@fig:ctor-real）。

::: figure fig:ctor-real {fig=t4-ctor-real width=0.95}
顶部：矩形格$y^2 + y = x^3 - x$，其中$\Delta = 37$。直线$\operatorname{Im}z = 0$和$\operatorname{Im}z = \operatorname{Im}\omega_2/2$分别给出右侧的连通分支和卵形。底部：菱形格$y^2 = x^3 - 2$，其中$\Delta = -1728$。只有实轴给出实点，即右侧的那一块。
:::

## 实曲线的周期

我们证明@alg:ctor-periods中的公式。对于矩形格，$\wp$在$\mathbb{R}$上为实数，在$i\mathbb{R}$上为实数，在过各半周期且平行于它们的直线上也为实数。设$Q$为以$0$、$\omega_1/2$、$(\omega_1 + \omega_2)/2$和$\omega_2/2$为顶点的闭矩形。$Q$中任意两个不同的点模$\Lambda$不互为相反数，且$\wp(z) = \wp(w)$仅当$z \equiv \pm w$时成立。沿$Q$的边界，从$0$经$\omega_1/2$、$(\omega_1 + \omega_2)/2$和$\omega_2/2$回到$0$走一圈。在这条开路径上，$\wp$取实值、连续且单射，因此严格单调。它从$+\infty$开始，值为$\wp(t) \approx t^{-2}$，所以递减，一直降到$-\infty$，值为$\wp(it) \approx -t^{-2}$。因此$\wp(\omega_1/2) > \wp((\omega_1 + \omega_2)/2) > \wp(\omega_2/2)$。由偶性和周期性，$\wp$将实轴映到$[e_1, \infty)$，将$\omega_2/2 + \mathbb{R}$映到$[e_3, e_2]$。所以这里的$e_i$是@sec:ctor-periods的根，即$e_1 > e_2 > e_3$。由于$\omega = dz$，$E(\mathbb{R})$的每个连通分支都有$\int|\omega| = \omega_1$，所以当$\Delta > 0$时$\Omega_E = 2\omega_1$，当$\Delta < 0$时$\Omega_E = \omega_1$。

对于$\omega_2 = iu$，同样的路径表明，当$s$在$[0, u/2]$上取值时，$\wp(\omega_1/2 + is)$从$e_1$降到$e_2$，且一一对应。所以$u/2 = \int_{e_2}^{e_1} dX/\sqrt{-f(X)}$。作代换$X = e_2 + (e_1 - e_2)\sin^2\theta$和@eq:ell-agm-period得$u = \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$。对于菱形格，$\wp$在$i(0, v]$上从$-\infty$升到$\wp(iv) = e_1$。所以$v = \int_{-\infty}^{e_1} dX/\sqrt{-f(X)}$，$X = e_1 - s$把它化为$\tfrac12I(-3e_1)$，这来自@prop:ctor-agm-period的证明。

## 椭圆对数

要计算$\psi(z)$，需要$\wp(z)$和$\wp'(z)$。将@prop:ell-wp-laurent的洛朗级数写成$\wp(z) = z^{-2} + \sum_{k \geq 2} c_kz^{2k-2}$，其中包含$c_2 = g_2/20$和$c_3 = g_3/28$。比较$\wp'' = 6\wp^2 - g_2/2$中系数，即@eq:ell-differential-equation的导数，可得$k \geq 4$。
$$ (2k + 1)(k - 3)\,c_k = 3\sum_{m = 2}^{k - 2} c_mc_{k - m} . $$ {#eq:ctor-laurent}
在$0$远处我们使用@eq:ell-duplication。借助$X = \wp(z)$、$Y = \wp'(z)$以及切线斜率$m = (12X^2 - g_2)/(2Y)$，点$\Phi(2z)$是
$$ X' = \frac{m^2}{4} - 2X , \qquad Y' = -Y - m(X' - X) . $$ {#eq:ctor-double}

反过来的过程是$E(\mathbb{R})$上的 Abel-Jacobi 映射。由于$\wp$在$(0, \omega_1/2]$和$\omega_2/2 + [0, \omega_1/2]$上单调，二分法可以由$X$求出$t$，再由$Y$的符号在$t$和$\omega_1 - t$之间作出选择。

::: algorithm alg:ctor-wp-map (映射到曲线及其返回)
一个格点和$z \in \mathbb{C}$；或一条实曲线和$E(\mathbb{R})$上的一个点。
1. 对于这条曲线：将$z$对$\Lambda$取模，并将最短周期缩放为1
2. | 二分 $z$ $k$ 次直到 $|z| \leq 1/3$，并用 @eq:ctor-laurent 求出数列的前 40 项和
3. | 双倍$k$乘以@eq:ctor-double并撤销缩放
4. 反向：用@eq:ctor-to-lattice求$(X, Y)$；若$X \geq e_1$，则用$\wp(t) = X$对$t \in (0, \omega_1/2]$进行二分查找
5. | 返回 $t$ 若 $Y \leq 0$，否则 $\omega_1 - t$
6. 否则用$\wp(\omega_2/2 + t) = X$平分$t \in [0, \omega_1/2]$
7. | 返回 $\omega_2/2 + t$ 若 $Y \geq 0$，否则 $\omega_2/2 + \omega_1 - t$
:::

缩放后，在$|z| \leq 1/3$处，各项约缩小到 1/9。函数`Wp`和`Log`在`examples/T4/torus/wp.go`中完成两个半程。对于$y^2 + y = x^3 - x$上的$P = (0, 0)$，@eq:ctor-37a给出$(X, Y) = (0, 1)$，其中$e_3 \leq 0 \leq e_2$，所以$P$位于卵形上。`Log`给出
$$ z(P) = \frac{\omega_2}{2} + 0.9295927152853957\ldots , \qquad z(2P) = 1.8591854305707913\ldots , $$
其中$2P = (1, 0)$位于连通分支上，测试`TestLog`检验$2z(P) \equiv z(2P)$。Cremona 在[@cremona1997]中列出$P$是$E(\mathbb{Q}) \cong \mathbb{Z}$的生成元。当$n$为奇数时，倍数$nP$位于卵形上；当$n$为偶数时，位于连通分支上。

::: check chk:ctor-real
1. $y^2 = x^3 - x$、$y^2 = x^3 - 2$和$y^2 + y = x^3 - x$中哪些具有矩形格？
2. 对于矩形格，写出三个二阶实点各自的$z$，以及每个点位于$E(\mathbb{R})$的哪一块。
3. 为什么定义在$\mathbb{R}$上且满足$\Delta < 0$的曲线恰有一个二阶实点？
:::
