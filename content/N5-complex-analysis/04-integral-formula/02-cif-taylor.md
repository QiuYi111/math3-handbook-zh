---
title: 全纯函数是解析函数
---

第二章表明，幂级数在其收敛圆盘内是全纯的（@thm:cps-holomorphic）。柯西公式给出了逆命题。一个全纯函数在每一点附近都可以表示为幂级数，且该级数在该点的最大的收敛圆盘内收敛。

## 泰勒级数

想法是把@eq:cif-formula中的权重$1/(\zeta - z)$展开成关于$z - a$的几何级数。当$|z - a| < |\zeta - a|$时，
$$ \frac{1}{\zeta - z} = \frac{1}{(\zeta - a) - (z - a)} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} . $$ {#eq:cif-geometric}

::: theorem thm:cif-analytic (解析函数是全纯函数)
设$f$是开集$U$上的全纯函数，并设$D(a, R) \subseteq U$，其中$0 < R \le \infty$。那么
$$ f(z) = \sum_{n = 0}^{\infty} a_n (z - a)^n \quad \text{for } |z - a| < R, \qquad a_n = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:cif-coefficients}
其中$r$是满足$0 < r < R$的任一半径。系数与$r$无关，且$a_n = f^{(n)}(a)/n!$。
:::

::: proof
固定满足$|z - a| < R$的$z$，并选择满足$|z - a| < r < R$的$r$。闭圆盘$\bar D(a, r)$包含在$U$中，因此@eq:cif-formula成立。对$C(a, r)$上的$\zeta$，令$q = |z - a|/r < 1$。@eq:cif-geometric的第$n$项乘以$f(\zeta)$后的模至多为$M q^n / r$，其中$M$是$|f|$在圆周上的最大值。由M判别法（@prop:cps-m-test），该级数在圆周$\zeta$上一致收敛。因此可逐项积分（@prop:cint-uniform-limit）：
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \sum_{n = 0}^{\infty} \frac{f(\zeta) (z - a)^n}{(\zeta - a)^{n + 1}} \, d\zeta = \sum_{n = 0}^{\infty} a_n(r) (z - a)^n , $$
其中$a_n(r)$是@eq:cif-coefficients沿$C(a, r)$的积分。因此，在$D(a, r)$上，函数$f$是幂级数的和；由@prop:cps-coefficients可知其系数为$a_n(r) = f^{(n)}(a)/n!$。这与$r$无关，所以同一个级数适用于$D(a, R)$中的所有$z$。
:::

::: lean thm:cif-analytic
:::

正是这个定理使复分析与实分析不同。对实函数来说，每点有一阶导数并不能推出二阶导数；即使函数具有所有阶导数，它也未必是其泰勒级数之和（@ex:ps-flat）。对复函数来说，开集上每点有一个复导数，就能推出所有阶导数。

::: corollary cor:cif-smooth (所有阶的导数)
在开集上的全纯函数$U$在$U$上具有所有阶的复导数，且每一阶导数均为全纯函数。它的实部和虚部具有所有阶的连续偏导数，且都是调和函数。
:::

::: proof
在每个点$f$附近，函数可表示成一个幂级数，而幂级数在其圆盘（@cor:cps-smooth）内有所有阶导数。$u$和$v$的偏导数由$f' = u_x + i v_x = v_y - i u_y$经@thm:hol-cauchy-riemann得到，再对$f'$、$f''$等依次应用。所以它们都连续，@cor:hol-harmonic-parts无需额外假设即可适用。
:::

::: lean cor:cif-smooth
:::

所以“全纯”和“解析”这两个词在开集上指同一类函数。其中一个方向是@cor:cps-analytic-holomorphic，另一个方向是@thm:cif-analytic。

## 导数的公式

系数公式@eq:cif-coefficients将$f^{(n)}(a)$表示为关于$a$的圆上的积分。将关于$z$的展开代替$a$后，同样的论证可得非中心点的公式。

::: theorem thm:cif-derivative-formula (柯西求导公式)
设$f$是包含$\bar D(a, r)$的开集上的全纯函数。那么对每个$n \ge 0$和每个满足$|z - a| < r$的$z$，
$$ f^{(n)}(z) = \frac{n!}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z)^{n + 1}} \, d\zeta . $$ {#eq:cif-derivatives}
:::

::: proof
设$F(z)$为@eq:cif-formula的右边。对于$n = 0$，该命题是@thm:cif-integral-formula。积分的差商为
$$ \frac{F(z + h) - F(z)}{h} = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z - h)(\zeta - z)} \, d\zeta . $$
当$h \to 0$时，被积函数在圆周上一致收敛到$f(\zeta)/(\zeta - z)^2$，因为$|\zeta - z|$始终至少为$r - |z - a| > 0$。因此由@prop:cint-uniform-limit，$f'(z)$是带平方的积分。对带幂$n + 1$的积分做同样一步，可得到二阶导数并带上因子$n + 1$；再对$n$归纳即可完成证明。
:::

::: lean thm:cif-derivative-formula
:::

该公式有两种读法。它能从圆上的值计算导数，也能从导数计算积分。例如，
$$ \oint_{|\zeta| = 1} \frac{e^{\zeta}}{\zeta^3} \, d\zeta = \frac{2\pi i}{2!} \, \frac{d^2}{d\zeta^2} e^\zeta \Big|_{\zeta = 0} = \pi i , \qquad \oint_{|\zeta| = 2} \frac{\sin \zeta}{(\zeta - 1)^2} \, d\zeta = 2\pi i \cos 1 . $$

## 泰勒级数的半径

@thm:cif-analytic给出了关于$a$的泰勒级数收敛半径的一个下界：它至少是以$a$为中心、位于$U$内的最大圆盘的半径。当$U \neq \mathbb{C}$时，这等于$a$到$U$的补集的距离。对于整函数，该半径为$\infty$，因此$e^z$、$\sin z$以及每个多项式的级数都在整个$\mathbb{C}$上收敛。

::: example ex:cif-radius (为何级数$1/(1 + x^2)$在$1$处终止？)
在实数轴上，函数$f(x) = 1/(1 + x^2)$具有各阶导数，其图像在$|x| = 1$处看不出任何问题。但它的关于$0$的级数$\sum_n (-1)^n x^{2n}$的收敛半径为$1$。在复平面上，原因很清楚。函数$1/(1 + z^2)$在$\mathbb{C} \setminus \{i, -i\}$上全纯，且$|\pm i| = 1$。该级数不可能在更大的圆盘上收敛，因为幂级数在较小的闭圆盘上有界，而当$z \to i$时$|f(z)| \to \infty$。关于$a = 1.5$的级数，其半径为$|1.5 - i| = \sqrt{3.25} \approx 1.80$。
:::

@fig:cif-taylor-disc展示了两个圆盘。相同的推理在许多情况下可得出精确半径：若$f$在$D(a, R)$上全纯，并且在圆周$C(a, R)$上的某一点附近无界，则其关于$a$的级数的半径恰好为$R$。

::: figure fig:cif-taylor-disc {fig=n5-cif-taylor-disc width=0.55}
函数$1/(1 + z^2)$在两个点$\pm i$处以外的区域上全纯，这两个点画作孔洞。以$0$为中心、位于该区域内的最大圆盘的半径是$1$，以$1.5$为中心、阴影的最大圆盘的半径是$\sqrt{3.25} \approx 1.80$。这两个数就是两个泰勒级数的收敛半径。
:::

::: check chk:cif-taylor
1. 求$\frac{1}{z^2 - 3z + 2}$关于$0$、关于$3i$和关于$1.5$的泰勒级数的收敛半径。
2. 计算 $\oint_{|\zeta| = 1} \frac{\cos \zeta}{\zeta^5} \, d\zeta$。
3. 函数$|x|^3$在$\mathbb{R}$上具有两个连续导数。解释为何不存在在圆盘$D(0, r)$上的全纯函数与之在区间$(-r, r)$上一致。
:::
