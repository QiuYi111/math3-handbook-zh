---
title: 积与扭曲积
---

设$(B, g_B)$和$(F, g_F)$为黎曼流形。$B \times F$在$(b, x)$处的切空间是$T_bB \oplus T_xF$，乘积度量$g_B \oplus g_F$具有$|(v, w)|^2 = |v|^2 + |w|^2$。@sec:rmet-opening的环面是$S^1 \times S^1$，圆柱是$S^1 \times \mathbb{R}$。我们现在让$F$的大小依赖于$B$上的点。

::: definition def:rmet-warped-product (扭曲乘积)
设$f \colon B \to (0, \infty)$是光滑函数，**扭曲积**$B \times_f F$是流形$B \times F$加上度量$g = g_B + f^2 g_F$，即在$(b, x)$处$|(v, w)|^2 = |v|^2 + f(b)^2 |w|^2$。函数$f$称为扭曲函数。
:::

子集$\{ b \} \times F$是$F$的一个拷贝，其上所有长度都乘以$f(b)$。它正交于$B \times \{ x \}$，后者是$B$的一个拷贝。

远离轴线处，每个旋转曲面都是一个扭曲积。若$r$是沿轮廓曲线的弧长，$f(r)$是到轴线的距离，则其度量为$dr^2 + f(r)^2 d\theta^2$，其中$B$是区间或圆，且$F = S^1$。其高斯曲率为$K = -\frac{f''}{f}$（@prop:gcv-revolution）。@fig:rmet-warped展示了三种情形。

::: figure fig:rmet-warped {fig=g8-rmet-warped width=1.0}
三种度量$dr^2 + f(r)^2 d\theta^2$。（a）至（c）：扭曲函数分别为$\sin r$、$\sqrt{1 + r^2}$和$e^{-r}$。（d）至（f）：具有这些度量的旋转曲面。球面有$K = 1$，悬链面有$K = -\frac{1}{(1 + r^2)^2}$，伪球面有$K = -1$。
:::

我们也可以将$g$乘以一个正函数。满足$u \in C^\infty(M)$的度量$e^{2u} g$构成$g$的共形类。它们与$g$测得相同的角。在球极投影坐标图中，球面度量与平直度量共形，比例因子为$\frac{4}{(1 + u^2 + v^2)^2}$（@prop:tlie-round-metric）。

## 旋转度量

将$x \in \mathbb{R}^n \setminus \{ 0 \}$写成$x = r\omega$，其中$r = |x|$，$\omega \in S^{n-1}$，并设$ds^2$为$S^{n-1}$上的球面度量。$x$的微分$dr \, \omega + r \, d\omega$各分量互相正交，所以平直度量为$dr^2 + r^2 ds^2$。

::: definition def:rmet-rotational (旋转度量)
设$n \ge 2$，$0 < b \le \infty$，且$f \colon (0, b) \to (0, \infty)$光滑。轮廓为$f$的**旋转度量**是指度量
$$ g = dr^2 + f(r)^2 \, ds^2 $$ {#eq:rmet-rotational}
在去心球$\{ x \in \mathbb{R}^n : 0 < |x| < b \}$中，使用极坐标。
:::

对于哪些$f$，该度量可以延拓为整个球上的光滑度量？答案需要一个关于偶函数的事实。

::: lemma lem:rmet-even (距离的偶函数)
设$\varphi \colon (-b, b) \to \mathbb{R}$光滑且为偶函数。则$x \mapsto \varphi(|x|)$在$\mathbb{R}^n$中的球$|x| < b$上光滑，且$\varphi(r) = \varphi(0) + r^2 \chi(r)$，其中$\chi$是光滑偶函数。
:::

::: proof
由于$\varphi'$是奇函数，$\varphi'(0) = 0$，且$\varphi_1(r) = \int_0^1 \varphi''(rs) \, ds$是光滑偶函数，满足$\varphi'(r) = r\varphi_1(r)$。令$\Phi(x) = \varphi(|x|)$。我们对$k$归纳证明：对每个偶函数$\varphi$，$\Phi$属于$C^k$类。它是连续的。当$x \ne 0$时，
$$ \frac{\partial \Phi}{\partial x_i} = \varphi'(|x|) \frac{x_i}{|x|} = x_i \, \varphi_1(|x|) . $$ {#eq:rmet-even-derivative}
在$x = 0$处，偏导数为$0$，因为$\varphi'(0) = 0$，所以@eq:rmet-even-derivative在那里也成立。若该命题对$k$成立，则$\varphi_1(|x|)$属于$C^k$类，因此$\Phi$的所有偏导数都存在，且$\Phi$属于$C^{k+1}$类。最后，泰勒公式给出$\chi(r) = \int_0^1 (1 - s) \varphi''(rs) \, ds$，它是光滑且偶函数。
:::

::: proposition prop:rmet-rotational (中心处的光滑性)
旋转度量@eq:rmet-rotational能延拓为球$\{ |x| < b \}$上的光滑度量，当且仅当$f$能延拓为$(-b, b)$上的光滑奇函数，且满足$f'(0) = 1$。
:::

::: proof
设$x = r\omega \ne 0$，$v \in \mathbb{R}^n$。$v$的径向部分为$\frac{x \cdot v}{r}$，沿球面的部分在平直度量下的平方为$r^2 ds^2(v, v) = |v|^2 - \frac{(x \cdot v)^2}{r^2}$。因此，令$\varphi(r) = \frac{f(r)^2}{r^2}$，有
$$ g_x(v, v) = \frac{(x \cdot v)^2}{r^2} + \varphi(r) \Big( |v|^2 - \frac{(x \cdot v)^2}{r^2} \Big) = \varphi(r) \, |v|^2 + \frac{1 - \varphi(r)}{r^2} (x \cdot v)^2 . $$ {#eq:rmet-cartesian}

设$f$为奇函数且满足$f'(0) = 1$。则$\frac{f(r)}{r} = \int_0^1 f'(rs) \, ds$是光滑的、偶函数，并在$0$处等于$1$。因此$\varphi$可延拓为一个光滑的偶函数，且满足$\varphi(0) = 1$。由@lem:rmet-even、$\varphi(r) = 1 + r^2\chi(r)$、$\varphi(|x|)$及$\chi(|x|)$可知，@eq:rmet-cartesian、$g_x(v, v) = \varphi(|x|)|v|^2 - \chi(|x|)(x \cdot v)^2$成立，所以$g$的各分量均为光滑函数。在$x = 0$处，其值为$|v|^2$，且为正定矩阵。

反过来，设$g$可延拓为一个光滑度量，且$e_1, e_2$是标准基的前两个向量。函数$\psi(t) = g_{te_1}(e_2, e_2)$、$|t| < b$是光滑且正的。对于$t \ne 0$，由@eq:rmet-cartesian得$\psi(t) = \varphi(|t|)$，因此$\psi$是偶函数。在另一轴上，$g_{te_2}(e_2, e_2) = 1$对应于$t \ne 0$，因为$e_2$具有径向性。两个函数在$t = 0$处连续，且取值为$g_0(e_2, e_2)$，所以$\psi(0) = 1$。因此$\tilde{f}(t) = t \sqrt{\psi(t)}$是光滑且奇函数，满足$\tilde{f}'(0) = 1$，且$\tilde{f}(t) = t \cdot \frac{f(t)}{t} = f(t)$对$t > 0$成立。
:::

::: example ex:rmet-cone (锥面)
设 $f(r) = ar$，并设 $a > 0$ 和 $n = 2$。度量 $dr^2 + a^2 r^2 d\theta^2$ 是平直的，因为由 $\alpha = a\theta$ 可知其为 $dr^2 + r^2 d\alpha^2$。但距离中心为 $r$ 的圆周长度为 $2\pi a r$。对于 $a < 1$，这是在 $\mathbb{R}^3$ 中的锥面，其母线与轴线成 $\arcsin a$ 角。由 @prop:rmet-rotational 知，该锥面仅在 $0$ 处光滑，当且仅当 $a = 1$ 时，它为平面。@fig:rmet-cone 也显示了尖端被圆滑处理的轮廓。
:::

::: figure fig:rmet-cone {fig=g8-rmet-cone width=1.0}
具有度量 $dr^2 + f(r)^2 d\theta^2$ 的曲面对于 $0 \le r \le 2$。（a）$f(r) = \frac{r}{2}$，一个锥面，其母线与轴线成 $30$ 度角。（b）$f(r) = r$，平直的圆盘。（c）一个光滑的帽状曲面，其边界为 $f'(0) = 1$，终止于锥面的斜率 $f' = \frac12$。
:::

## 三个模型度量

对于$k \in \mathbb{R}$，设$\mathrm{sn}_k$是满足$f'' + kf = 0$、且$f(0) = 0$和$f'(0) = 1$的解。于是
$$ \mathrm{sn}_k(r) = \frac{\sin \sqrt{k} \, r}{\sqrt{k}} \ (k > 0) , \qquad \mathrm{sn}_0(r) = r , \qquad \mathrm{sn}_k(r) = \frac{\sinh \sqrt{-k} \, r}{\sqrt{-k}} \ (k < 0) . $$ {#eq:rmet-sn}
每个都是奇函数，在$0$处的导数为$1$。因此$dr^2 + \mathrm{sn}_k(r)^2 ds^2$是$\mathbb{R}^n$中以$0$为中心的球上的光滑度量，其中当$k > 0$时$b = \frac{\pi}{\sqrt{k}}$，否则$b = \infty$。当$n = 2$时，其曲率为$-\frac{\mathrm{sn}_k''}{\mathrm{sn}_k} = k$（@thm:egr-orthogonal）。

对于$k = 0$，它是$\mathbb{R}^n$的度量。对于$k = 1$，它是$S^n$去掉一个点的度量：映射$(r, \omega) \mapsto (\sin r \, \omega, \cos r)$在$r$处具有导数$(\cos r \, \omega, -\sin r)$，长度为$1$，并将与$S^{n-1}$相切的向量放大$\sin r$倍。对于$k = -1$，它是双曲空间（@sec:rmet-hyperbolic）。

在旋转度量$|v| \ge |dr(v)|$中，等号成立当且仅当$v$是径向的。从$0$到$x$的曲线，首次到达球面$r = |x|$时有一个首次时刻。在此之前，其长度至少为$|x|$。因此径向线段是最短曲线，且$d(0, x) = |x|$成立。通过旋转，$S^n$上的每一点都可以作为中心。所以$S^n$上的距离为$\arccos(x \cdot y)$；对于$y = -x$，这由连续性可知。G4 证明了$n = 2$的情形。

球有两个中心，$r = 0$和$r = \pi$。一般而言，一个定义在$0 < r < L$上的度量$dr^2 + f(r)^2 ds^2$恰好闭合为一个光滑球面度量，当且仅当$f(r)$和$f(L - r)$都满足@prop:rmet-rotational的条件。

::: check chk:rmet-warped
1. 度量$dr^2 + \tanh^2 r \, ds^2$在$r = 0$处是否光滑？
2. 度量$dr^2 + (r + r^2)^2 \, ds^2$在$r = 0$处是否光滑？
3. 在单位球中，距离某点为$\frac{\pi}{6}$的点构成的圆的长度是多少？
:::
