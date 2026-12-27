---
title: 周期算子
---

周期势不衰减，其谱不是$[0, \infty)$。设$v$为周期$p \ge 1$的实数列，并令
$$ (H u)(n) = u(n + 1) + u(n - 1) + v(n) u(n) \qquad (u \in \ell^2(\mathbb{Z})) . $$ {#eq:essp-jacobi}
$H$有界且自伴。在$L^2_p = L^2([0, 2\pi], \frac{d\theta}{2\pi}; \mathbb{C}^p)$上定义
$$ (U u)(\theta)_j = \sum_{m \in \mathbb{Z}} u(j + mp) e^{-im\theta} \qquad (j = 0, \ldots, p - 1) , $$
并设$H(\theta)$为$p \times p$埃尔米特矩阵：对角线上的元素为$v(0), \ldots, v(p - 1)$，与对角线相邻的元素为$1$，并在角$(0, p - 1)$处加上$e^{-i\theta}$，在角$(p - 1, 0)$处加上$e^{i\theta}$。当$p = 2$时，非对角元素为$1 + e^{-i\theta}$和$1 + e^{i\theta}$；当$p = 1$时，$H(\theta) = v(0) + 2 \cos \theta$。设$E_1(\theta) \le \cdots \le E_p(\theta)$为$H(\theta)$的特征值。

::: theorem thm:essp-floquet-bloch (Floquet-Bloch分解)
1. $U$是从$\ell^2(\mathbb{Z})$到$L^2_p$的酉算子，且$U H U^{-1}$是乘以$H(\theta)$的算子。
2. 每个$E_k$都连续，且$\sigma(H) = \sigma_{ess}(H) = \bigcup_{k=1}^p B_k$，其中$B_k = E_k([0, 2\pi])$都是闭区间。
:::

映射$U$是**Floquet-Bloch分解**，区间$B_k$是$H$的**谱带**。两个谱带可以相切但不能重叠，因此谱是至多$p$个区间的并；相邻谱带之间的开区间称为带隙。

::: proof
*第1部分。*$\ell^2(\mathbb{Z})$是各空间的正交直和，这些空间中的序列支撑在类$j + p\mathbb{Z}$上。在每个类上，$m \mapsto u(j + mp)$对应其傅里叶级数$\sum_m u(j + mp) e^{-im\theta}$，由@thm:ltwo-riesz-fischer知它也是从$\ell^2(\mathbb{Z})$到$L^2([0, 2\pi], \frac{d\theta}{2\pi})$的酉算子。因此$U$是酉算子。对有限支撑的$u$和$0 \le j < p - 1$，$(Hu)(j + mp)$的第$u(j + 1 + mp)$项等于$(U u)_{j+1}$。对$j = p - 1$，该式成为$u(0 + (m + 1)p)$，并且$\sum_m u((m + 1)p) e^{-im\theta} = e^{i\theta} (U u)_0$。同理，$u(j - 1 + mp)$对$j > 0$给出$(U u)_{j-1}$，对$j = 0$给出$e^{-i\theta} (U u)_{p-1}$。所以$U H u = H(\theta) U u$在稠密集上成立，从而处处成立，因为两边都有界。

*第2部分。*由@cor:man-weyl，$|E_k(\theta) - E_k(\theta')| \le \lVert H(\theta) - H(\theta') \rVert \le 2 |e^{i\theta} - e^{i\theta'}|$，所以$E_k$连续，且$B_k$是闭区间。设$\lambda \notin \bigcup_k B_k$。从$\lambda$到$H(\theta)$的特征值的距离$d(\theta)$在$[0, 2\pi]$上连续且为正，所以有最小值$\delta > 0$。于是$\lVert (H(\theta) - \lambda)^{-1} \rVert = 1/d(\theta) \le 1/\delta$，而乘以$(H(\theta) - \lambda)^{-1}$的算子是$U (H - \lambda) U^{-1}$的有界逆。因此$\lambda \in \rho(H)$。

现设$\lambda = E_k(\theta_0)$，并设$w$为$H(\theta_0)$的单位特征向量。设$I_n$为满足$|\theta - \theta_0 - 2\pi m| < \frac1n$（对某个整数$m$）的$\theta \in [0, 2\pi]$所组成的集合，即圆周上一段长为$\frac2n$的弧；并令$f_n = \sqrt{\pi n} \, \chi_{I_n} w$，于是$\lVert f_n \rVert = 1$。由于$H(\theta)$连续且周期为$2\pi$，下式中的上确界趋于$0$。对$g \in L^2_p$，有$|\langle g, f_n \rangle| \le \lVert \chi_{I_n} g \rVert \to 0$，故$f_n \rightharpoonup 0$，并且
$$ \lVert (H(\theta) - \lambda) f_n \rVert = \lVert \chi_{I_n} \sqrt{\pi n} \, (H(\theta) - H(\theta_0)) w \rVert \le \sup_{\theta \in I_n} \lVert H(\theta) - H(\theta_0) \rVert \to 0 . $$
所以$U^{-1} f_n$是$H$和$\lambda$的奇异韦伊序列，由@thm:essp-weyl-criterion得$\lambda \in \sigma_{ess}(H)$。
:::

谱带也可以从$H u = E u$在$\mathbb{Z}$上的解得到，无需无穷远处的条件。这样的$u$满足$(u(n + 1), u(n)) = M_n (u(n), u(n - 1))$，其中传递矩阵为$M_n = \begin{pmatrix} E - v(n) & -1 \\ 1 & 0 \end{pmatrix}$，其行列式为$1$。判别式为$\Delta(E) = \operatorname{tr} (M_{p-1} \cdots M_0)$，是一个$p$次实多项式。本节中$\Delta(E)$始终指判别式，而不是拉普拉斯算子。单值矩阵$M_{p-1} \cdots M_0$的行列式为$1$，所以其特征值为$\rho$和$1/\rho$，满足$\rho + 1/\rho = \Delta(E)$。由第1部分的计算，$H(\theta)$的特征向量$w$给出解$u(j + mp) = e^{im\theta} w_j$，其中$u(n + p) = e^{i\theta} u(n)$；反之亦然。所以$E \in \sigma(H(\theta))$当且仅当$e^{i\theta}$是单值矩阵的特征值，即$\Delta(E) = 2 \cos \theta$，并且
$$ \sigma(H) = \{ E \in \mathbb{R} : |\Delta(E)| \le 2 \} . $$ {#eq:essp-discriminant}

::: example ex:essp-period-two (周期2)
设$p = 2$，$v = (a, -a)$，其中$a \in \mathbb{R}$。$H(\theta)$的特征值为$\pm (a^2 + |1 + e^{i\theta}|^2)^{1/2} = \pm (a^2 + 2 + 2\cos\theta)^{1/2}$。当$\theta$遍历$[0, 2\pi]$时，$2 + 2\cos\theta$取遍$[0, 4]$中的所有值，因此
$$ \sigma(H) = \big[ -\sqrt{a^2 + 4}, -|a| \big] \cup \big[ |a|, \sqrt{a^2 + 4} \big] , $$
带隙为$(-|a|, |a|)$（@fig:essp-bands）。判别式结果一致：$M_1 M_0$的迹为$\Delta(E) = (E + a)(E - a) - 2 = E^2 - a^2 - 2$，而$|\Delta(E)| \le 2$等价于$a^2 \le E^2 \le a^2 + 4$。当$a = 0$时，两个谱带在$0$处相接，得到自由谱带$[-2, 2]$（@exr:essp-free-band）。
:::

::: figure fig:essp-bands {fig=n12-essp-bands width=0.95}
(a) 当$a = 1$时，$H(\theta)$的特征值$\pm (a^2 + 2 + 2\cos\theta)^{1/2}$随$\theta \in [0, 2\pi]$变化的图像，以及它们在纵轴上扫出的两个谱带。(b) @ex:essp-period-two的谱带随$a \in [0, 3]$变化的图像，用阴影表示。带隙$(-|a|, |a|)$随$a$线性张开。
:::

对于周期为 $1$ 且在 $[0, 1]$ 上可积的 $-\frac{d^2}{dx^2} + V$ 在 $L^2(\mathbb{R})$ 上的 $V$，其结论同样成立，即在周期内微分方程的单值性（monodromy）成立，如同 Floquet 理论 [@floquet1883] 所述。设 $u_1$ 和 $u_2$ 满足 $-u'' + V u = E u$ 且满足 $u_1(0) = u_2'(0) = 1$ 和 $u_1'(0) = u_2(0) = 0$，设 $\Delta(E) = u_1(1) + u_2'(1)$。则 $\sigma = \{ E : |\Delta(E)| \le 2 \}$ 是无限多个带的并集，这些带之间存在间隙，且谱是纯粹的绝连续谱 [@reedsimon1978, 第 XIII.16 节]。我们不给出证明。

**Kronig-Penney 模型**对应点相互作用 $\alpha \sum_{n \in \mathbb{Z}} \delta(x - n)$ 的情形。其算子 $H_\alpha$ 属于 $H^1(\mathbb{R})$ 上的形式 $\lVert u' \rVert^2 + \alpha \sum_{n \in \mathbb{Z}} |u(n)|^2$。因为对每个 $\varepsilon > 0$ 都有 $|u(n)|^2 \le \varepsilon \int_n^{n+1} |u'|^2 + (1 + \frac1\varepsilon) \int_n^{n+1} |u|^2$，所以对任意实数 $\alpha$，该形式都是闭的且有下界，从而可以应用 @thm:qfrm-representation。与 @prop:krel-delta 中一样，$u$ 是连续的，且在每个整数 $n$ 处满足 $u'(n+) - u'(n-) = \alpha u(n)$。当 $E = k^2 > 0$ 时，$u_1 = \cos kx$ 和 $u_2 = \frac{\sin kx}{k}$ 在 $(0, 1)$ 上成立，且在 $1$ 处的跃变使 $u_2'(1)$ 增加 $\alpha u_2(1)$。因此 $\Delta(E) = 2 \cos k + \frac{\alpha}{k} \sin k$，能带条件 $\Delta(E) = 2 \cos\theta$ 写成
$$ \cos\theta = \cos k + \frac{\alpha}{2k} \sin k . $$ {#eq:essp-kronig-penney}
能带就是使等式右边落入 $[-1, 1]$（@fig:essp-kronig-penney）的 $k$ 的集合。在 $k = m\pi$ 附近，右边接近 $\pm 1$，所以当 $\alpha > 0$ 时，每个 $k = m\pi$ 上方都有一个间隙，且间隙随 $k$ 增大而变窄，因为 $\frac{\alpha}{2k} \to 0$。

::: figure fig:essp-kronig-penney {fig=n12-essp-kronig-penney width=0.95}
函数 $\cos k + \frac{\alpha}{2k} \sin k$（其中 $\alpha = 5$，$0 < k \le 4\pi$），带状区域 $[-1, 1]$ 已用阴影标出。能带是横轴上使图像落在该带状区域内的 $k$ 的那些区间；每个区间的右端点都是 $k = m\pi$。随着 $k$ 增大，$\pi$、$2\pi$、$3\pi$ 上方的间隙都变窄。
:::

几乎 Mathieu 算子（almost Mathieu operator）当 $v(n) = 2\lambda \cos(2\pi \omega n + \phi)$、且 $\omega$ 为无理数时不是周期的，它的谱可能是一个 Cantor 集。N47 卷讨论了这个算子。

::: check chk:essp-periodic
1. 对于$p = 1$和$v(0) = c$，从$H(\theta)$和$\Delta$求出$\sigma(H)$。
2. 在 @ex:essp-period-two 中，求能带边缘 $\pm |a|$ 和 $\pm \sqrt{a^2 + 4}$ 所对应的 $\theta$。
:::
