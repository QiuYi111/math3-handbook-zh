---
title: n维空间中球的体积
---

$\mathbb{R}^n$中的单位球是所有到原点距离不超过1的点的集合。$n = 1, 2, 3$的体积是2，$\pi$和$\frac43 \pi$。接下来是什么？本节通过一个递推关系求出这些数值。答案有一个惊喜：体积先在第5维达到最大，然后逐渐下降至0。

## 一个递推关系

记$B_n(R)$为$\mathbb{R}^n$中以原点为中心、半径为$R$的闭球，并令$\omega_n = v(B_n(1))$为**单位球的体积**。该球是若尔当可测的，因为它的边界即球面，是两个连续函数$\pm \sqrt{1 - x_1^2 - \dots - x_{n-1}^2}$的图像之并（@prop:content-zero-graph）。映射$\mathbf{x} \mapsto R\mathbf{x}$的矩阵为$RI$，其行列式为$R^n$，并且它把$B_n(1)$映满$B_n(R)$。因此由@thm:linear-change-volume，
$$ v\big( B_n(R) \big) = \omega_n R^n . $$ {#eq:cov-ball-scaling}

::: theorem thm:volume-ball (球的体积)
体积$\omega_n$满足$\omega_1 = 2$、$\omega_2 = \pi$和
$$ \omega_n = \frac{2\pi}{n} \, \omega_{n-2} \qquad \text{for } n \ge 3 . $$ {#eq:cov-ball-recursion}
因此，对于$k \ge 1$，
$$ \omega_{2k} = \frac{\pi^k}{k!} , \qquad \omega_{2k+1} = \frac{2^{k+1} \pi^k}{1 \cdot 3 \cdot 5 \cdots (2k+1)} . $$
:::

::: proof
值$\omega_1 = 2$和$\omega_2 = \pi$分别是$[-1, 1]$的长度和单位圆盘的面积。设$n \ge 3$，并将$\mathbb{R}^n$中的一个点表示为$(\mathbf{y}, \mathbf{z})$，其中$\mathbf{y}$在$\mathbb{R}^{n-2}$内，$\mathbf{z}$在$\mathbb{R}^2$内。当$\lVert \mathbf{y} \rVert^2 \le 1 - \lVert \mathbf{z} \rVert^2$时，该点位于单位球内。因此，对于单位圆盘$D$中的固定点$\mathbf{z}$，球的截面是球$B_{n-2}\big( \sqrt{1 - \lVert \mathbf{z} \rVert^2} \big)$在$\mathbb{R}^{n-2}$中的部分，其体积为$\omega_{n-2} (1 - \lVert \mathbf{z} \rVert^2)^{(n-2)/2}$，由@eq:cov-ball-scaling得出。当$\mathbf{z}$位于$D$之外时，截面为空。根据菲比尼定理（@thm:fubini-box），对定义在球上的函数（在球内为1，在其余区域为0），以$\mathbf{z}$作为外变量，
$$ \omega_n = \iint_D \omega_{n-2} \big( 1 - \lVert \mathbf{z} \rVert^2 \big)^{(n-2)/2} \, dA . $$
在极坐标系中（@thm:polar-integral），有$\lVert \mathbf{z} \rVert = r$，
$$ \omega_n = \omega_{n-2} \int_0^{2\pi} \int_0^1 (1 - r^2)^{(n-2)/2} \, r \, dr \, d\theta = \omega_{n-2} \cdot 2\pi \Big[ -\frac{(1 - r^2)^{n/2}}{n} \Big]_0^1 = \frac{2\pi}{n} \, \omega_{n-2} . $$
当$n = 2k$时，把递推关系用$k - 1$次，直到$\omega_2 = \pi$：$\omega_{2k} = \frac{2\pi}{2k} \cdot \frac{2\pi}{2k - 2} \cdots \frac{2\pi}{4} \cdot \pi = \frac{\pi^k}{k!}$。当$n = 2k + 1$时，一直用到$\omega_1 = 2$：$\omega_{2k+1} = \frac{2\pi}{2k+1} \cdots \frac{2\pi}{3} \cdot 2 = \frac{2^{k+1} \pi^k}{3 \cdot 5 \cdots (2k+1)}$。
:::

::: lean thm:volume-ball
:::

当$n = 3$时，递推关系给出$\omega_3 = \frac{2\pi}{3} \cdot 2 = \frac43 \pi$，即@ex:cov-ball-volume的值。这两个公式其实是同一个公式，它用到N1中的伽马函数（@def:gamma-function）：对所有$n$，$\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$成立，因为$\Gamma(k + 1) = k!$和$\Gamma(\frac12) = \sqrt\pi$。@exr:cov-ball-recursion请你验证这一点。

## 高维情形

表格列出了初始值。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 12 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\omega_n$ | 2 | 3.1416 | 4.1888 | 4.9348 | 5.2638 | 5.1677 | 4.7248 | 4.0587 | 2.5502 | 1.3353 | 0.0258 |

由@eq:cov-ball-recursion，当$\omega_n > \omega_{n-2}$时，即$2\pi/n > 1$时，有$n \le 6$；当$n \ge 7$时，有$\omega_n < \omega_{n-2}$。最大值是$\omega_5 \approx 5.264$。当$n$很大时，因子$2\pi/n$很小，且$\omega_n \to 0$比任何幂函数都快：$\omega_{2k} = \pi^k / k!$是$e^\pi$的级数中的一项。@fig:cov-ball-volumes显示了这些值。

::: figure fig:cov-ball-volumes {fig=n2-ball-volumes width=0.75}
单位球在$\mathbb{R}^n$中的体积$\omega_n$，其中$n = 1, \dots, 20$（圆点）；以及该球所占立方体$[-1, 1]^n$的比例$\omega_n / 2^n$（方块，右轴为对数刻度）。体积在$n = 5$时最大。该比例从$n = 1$时的1降到$n = 10$时的$0.0025$，再降到$n = 20$时的$2.5 \cdot 10^{-8}$。
:::

单位球位于体积为$2^n$的立方体$[-1, 1]^n$内，立方体不断变大，而球却越来越小。在10维中，单位球只占立方体的百分之零点二五。其余部分都在角上：角点$(1, \dots, 1)$到中心的距离为$\sqrt{n}$，而球内任一点到中心的距离至多为1。这对蒙特卡洛方法很重要，这类方法向立方体中随机投点来估计球的体积（@exr:cov-ball-monte-carlo）：在高维中几乎所有的点都落在球外。

第二个意外之处在于球的体积分布在哪里。满足$1 - \varepsilon \le \lVert \mathbf{x} \rVert \le 1$的点的壳层，由@eq:cov-ball-scaling可知体积为$\omega_n \big( 1 - (1 - \varepsilon)^n \big)$，因此它在球中占的比例为$1 - (1 - \varepsilon)^n$。当$n = 100$且$\varepsilon = 0.05$时，这个比例是$1 - 0.95^{100} \approx 0.994$。在高维中，球的体积几乎全部靠近表面。

::: remark rem:cov-sphere-area (球的表面积)
在半径$R$与$R + \Delta R$之间的壳层体积为$\omega_n \big( (R + \Delta R)^n - R^n \big) \approx n \omega_n R^{n-1} \Delta R$。因此，半径为$R$的球在$\mathbb{R}^n$中的表面积为$n \omega_n R^{n-1}$，即体积对半径的导数。对于$n = 2$，这是圆的长度$2\pi R$；对于$n = 3$，是球的表面积$4\pi R^2$。第14章定义了曲面的面积，并证明了情形$n = 3$。
:::

::: check chk:cov-ball
1. 由@eq:cov-ball-recursion计算$\omega_4$和$\omega_5$。
2. 单位球$\mathbb{R}^{10}$中，位于中心距离$\frac12$以内的部分所占体积比例是多少？
:::
