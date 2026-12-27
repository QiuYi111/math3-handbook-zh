---
title: Caccioppoli不等式
---

## 能量由尺寸控制

函数$\frac1k \sin(k x_1)$的规模至多为$\frac1k$，其梯度的规模为$1$。一般而言，$u$的任何上界并不能推出$\nabla u$的上界。对于椭圆方程的解，若接受一个更小的球域，则存在这样的上界。

::: proposition prop:edq-caccioppoli (卡乔波利不等式)
设$A$在球$B_R = B_R(x_0)$上满足@eq:ewk-elliptic，设$f \in L^2(B_R)$，并设$u \in H^1(B_R)$为$-\operatorname{div}(A \nabla u) = f$在$B_R$中的弱解。则对$0 < \rho < R$和每个常数$m \in \mathbb{R}$
$$ \int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{(R - \rho)^2} \int_{B_R} |u - m|^2 \, dx + (R - \rho)^2 \int_{B_R} f^2 \, dx , \qquad C = \frac{16 a_1^2 + 1}{a_0^2} . $$ {#eq:edq-caccioppoli}
若$f = 0$，則右側的第一個積分僅能取於$B_R \setminus B_\rho$。
:::

::: proof
设$\zeta \in C_c^\infty(B_R)$为一个*截断函数*：在$\zeta = 1$上满足$B_\rho$,$0 \le \zeta \le 1$，且$|\nabla \zeta| \le \frac{2}{R - \rho}$（@fig:edq-cutoff）。令$w = u - m$，并将方程与$v = \zeta^2 w \in H_0^1(B_R)$相乘。由于$\nabla v = \zeta^2 \nabla u + 2 \zeta w \nabla \zeta$，
$$ \int \zeta^2 A \nabla u \cdot \nabla u \, dx = -2 \int \zeta w \, A \nabla u \cdot \nabla \zeta \, dx + \int f \zeta^2 w \, dx . $$ {#eq:edq-tested}
左边至少为 $a_0 \int \zeta^2 |\nabla u|^2 \, dx$。在右边的第一个项中，我们使用 $2st \le \frac{a_0}{2} s^2 + \frac{2}{a_0} t^2$，其中包含 $s = \zeta |\nabla u|$ 和 $t = a_1 |w| \, |\nabla \zeta|$。含有 $s^2$ 的部分移到左边。我们乘以 $\frac{2}{a_0}$，得到
$$ \int \zeta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int w^2 |\nabla \zeta|^2 \, dx + \frac{2}{a_0} \int |f| \, \zeta^2 |w| \, dx . $$
$\zeta$的梯度在$B_R \setminus B_\rho$之外为$0$，且为$|\nabla \zeta|^2 \le \frac{4}{(R - \rho)^2}$。对于最后一项使用$\frac{2}{a_0} |f| |w| \le (R - \rho)^2 f^2 + \frac{w^2}{a_0^2 (R - \rho)^2}$。
:::

这是**卡乔波利不等式**。它是庞加莱不等式的反向：在庞加莱不等式中，梯度控制函数；在这里，函数控制梯度。它不需要对$A$作光滑性假设，第9章以它为基础建立了De Giorgi定理。

::: figure fig:edq-cutoff {fig=n11-edq-cutoff width=0.95}
截断函数在两个球之间的应用。（a）$\zeta = 1$在$B_\rho$内，$\zeta = 0$在$B_R$外，阴影环是$\nabla \zeta \ne 0$的唯一区域。（b）通过中心的横截面。一个光滑函数在宽度$R - \rho$内从$1$下降到$0$，其斜率最多为$\frac{2}{R - \rho}$。
:::

::: example ex:edq-harmonic-waves (快波必须增长)
对于$k > 0$，函数$u = e^{k x_2} \sin(k x_1)$在$\mathbb{R}^2$中是调和的。它振荡得越来越快。$B_r$与$B_{2r}$的不等式给出
$$ \int_{B_r} |\nabla u|^2 \, dx \le \frac{17}{r^2} \int_{B_{2r}} u^2 \, dx , $$
这里 $|\nabla u|^2 = k^2 e^{2k x_2}$。对于大的 $k$，左边含有因子 $k^2$，而右边没有。不存在矛盾，因为 $u$在小球顶端与大球顶端之间增长了因子 $e^{kr}$。调和函数不能快速振荡且保持相同大小。
:::

::: example ex:edq-compactness (解的极限)
设$u_j$为$-\operatorname{div}(A \nabla u_j) = 0$在$U$中的弱解，且满足$\lVert u_j \rVert \le 1$，并设$\bar B_{2r} \subset U$。由@eq:edq-caccioppoli知，$u_j$在$H^1(B_r)$中是有界的。因此，由@thm:esm-rellich-kondrachov和@thm:wtop-reflexive-ball可知，存在一个子列在$L^2(B_r)$中收敛，并在$H^1(B_r)$中弱收敛。极限仍是$B_r$中的弱解。对于调和函数，这种紧致性来源于N9的平均值性质。
:::

::: pitfall pit:edq-same-ball (两边放同一个球)
因子$(R - \rho)^{-2}$是必要的。在单位圆盘上，调和函数$u_k = r^k \cos k\theta$满足$\int u_k^2 \, dx = \frac{\pi}{2k + 2}$和$\int |\nabla u_k|^2 \, dx = \pi k$。商$2k(k + 1)$无界。靠近边界时，$u$的大小无法控制能量，除非$u$满足一个边界条件。
:::

::: check chk:edq-caccioppoli
1. 为什么$v = \zeta^2 (u - m)$是一个允许的测试函数，而$v = u - m$不允许？
2. 哪个常数$m$能使@eq:edq-caccioppoli的右边最小？
3. 用分部积分法检验$|\nabla u_k|^2$的积分。
:::
