---
title: 单摆、中心场与共振
---

## 单摆

设圆柱上的$H = \frac12p^2 - \cos q$。我们使用$\kappa = \sqrt{(1 + E)/2}$，即第一章称为$k$的模数，以及@eq:nwtn-k的积分$K(\kappa) = \int_0^{\pi/2}du/\sqrt{1 - \kappa^2\sin^2u}$。

::: proposition prop:larn-pendulum (单摆的作用)
当$-1 < E < 1$时，振动的作量为
$$ I(E) = \frac8\pi\int_0^{\pi/2}\frac{\kappa^2\cos^2u}{\sqrt{1 - \kappa^2\sin^2u}}\,du , $$ {#eq:larn-pendulum-action}
并且$T(E) = 2\pi\,dI/dE = 4K(\kappa)$。当$E \to 1$时，$I(E) \to 8/\pi = 2.546479\ldots$。当$E > 1$时，两种旋转各自的作用量均为$\frac1{2\pi}\int_{-\pi}^\pi\sqrt{2(E + \cos q)}\,dq$（相差一个符号），并且当$E \to 1$时它趋于$4/\pi$。
:::

::: proof
振幅$A$满足$E = -\cos A$和$\kappa = \sin(A/2)$。由对称性，$I = \frac4{2\pi}\int_0^A\sqrt{2(\cos q - \cos A)}\,dq$。作代换$\sin(q/2) = \kappa\sin u$，如同@prop:nwtn-pendulum-period的证明中那样。根式变为$2\kappa\cos u$，且$dq = 2\kappa\cos u\,du/\sqrt{1 - \kappa^2\sin^2u}$。由此得到@eq:larn-pendulum-action。$T$的公式是@cor:larn-period，其中@prop:nwtn-pendulum-period。

当$0 \le \kappa \le 1$时，被积函数在$0$与$\cos^2u/\sqrt{1 - \sin^2u} = \cos u$之间。因此它在$[0, 1] \times [0, \frac\pi2]$上关于$(\kappa, u)$连续，当$u = \frac\pi2$时取值为$0$。所以可以在积分号下取极限，结果为$\frac8\pi\int_0^{\pi/2}\cos u\,du = \frac8\pi$。在最后一个公式中，被积函数一致收敛于$\sqrt{2(1 + \cos q)} = 2\cos(q/2)$。它在$[-\pi, \pi]$上的积分是$8$。
:::

::: lean prop:larn-pendulum
:::

所以分界线内的面积是$16$，与@eq:hmec-sixteen一致。在分界线上，作用量从$8/\pi$跃变到$4/\pi$，因为曲线分裂为两条，各自包围一半面积；一直到$p = 0$都是如此。在分界线附近不存在作用-角变量。周期从两侧都趋于无穷大（@fig:larn-pendulum-action，@fig:larn-period）。

::: figure fig:larn-pendulum-action {fig=c8-larn-pendulum-action width=0.85}
单摆的作用量随能量的变化。振动时，它从$0$增长到$8/\pi = 2.546479$。旋转时（虚线），它从$4/\pi = 1.273240$开始。斜率为$T/(2\pi)$，在$E = 1$处为无穷大。
:::

积分$K$可以用两种方法计算。对$0 < b_0 \le a_0$，令$a_{j + 1} = \frac12(a_j + b_j)$和$b_{j + 1} = \sqrt{a_jb_j}$。两个序列收敛到同一极限，即$a_0$和$b_0$的算术-几何平均。高斯证明了$K(\kappa) = \pi/(2a)$，其中$a$是对$a_0 = 1$的这一极限，$b_0 = \sqrt{1 - \kappa^2}$[@cox1984]。N5中有证明。

::: algorithm alg:larn-agm (用两种方法计算积分$K$)
1. 输入：模数$\kappa$，满足$0 \le \kappa < 1$
2. 令$a = 1$和$b = \sqrt{(1 - \kappa)(1 + \kappa)}$
3. 当$a - b > 10^{-15}a$时：把$(a, b)$替换为$\bigl( \frac12(a + b), \sqrt{ab} \bigr)$，右边使用旧值
4. 返回 $\pi/(2a)$
:::

```go file=examples/C8/actionangle/actionangle.go region=agm
a, b := 1.0, math.Sqrt((1-x)*(1+x))
n := 0
for a-b > 1e-15*a && n < 60 {
    a, b = (a+b)/2, math.Sqrt(a*b)
    n++
}
return math.Pi / (2 * a), n
```

新的差为$\frac12(\sqrt a - \sqrt b)^2 \le (a - b)^2/(8b)$。因此每步正确位数大约翻倍。当$\kappa = 1$时，初值为$b = 0$，且$a$会趋于$0$。积分在那里发散。

::: example ex:larn-pendulum (振幅为$\pi/2$的单摆)
这里$E = 0$和$\kappa = 1/\sqrt2$。平均迭代为

| 步骤 | $a$ | $b$ | $\pi/(2a)$ |
| --- | --- | --- | --- |
| 0 | 1 | 0.7071067812 | 1.570796 |
| 1 | 0.8535533906 | 0.8408964153 | 1.840302 |
| 2 | 0.8472249029 | 0.8472012667 | 1.854049 |
| 3 | 0.8472130848 | 0.8472130848 | 1.854075 |

所以$K = 1.854075$和$T = 4K = 7.416299$。现在我们用面积计算。@alg:larn-action取$64$个节点，@alg:larn-frequency取$h = 10^{-4}$，得到这些值：

| $E$ | $I(E)$ | $4K(\kappa)$ | $2\pi\,dI/dE$ |
| --- | --- | --- | --- |
| $-0.9$ | 0.100637 | 6.364014 | 6.364014 |
| $-0.5$ | 0.517316 | 6.743001 | 6.743001 |
| $0$ | 1.078705 | 7.416299 | 7.416299 |
| $0.5$ | 1.711048 | 8.626063 | 8.626063 |
| $0.9$ | 2.330173 | 11.633349 | 11.633349 |

计算这些能量下的作用量时，即使只用$16$个节点，误差也小于$10^{-11}$。
:::

::: figure fig:larn-period {fig=c8-larn-period width=0.85}
单摆的周期随能量的变化。振荡时曲线为$4K(\kappa)$，旋转时为$2\kappa_1K(\kappa_1)$，其中$\kappa_1^2 = 2/(1 + E)$。圆点是由面积算出的$2\pi\,dI/dE$。程序检验两者在$10^{-6}$的误差内一致。在$E = 1$处周期为无穷大。
:::

## 中心场

::: proposition prop:larn-central-frequencies (中心场的作用量与频率) {lean="none: it takes the action-angle variables from the theorem on them, which is not in Lean"}
在平面中，设$M > 0$，设$r_{\min} < r_{\max}$为转折点，且在两端有$U_{\mathrm{eff}} = E$和$U_{\mathrm{eff}}' \ne 0$，其间有$U_{\mathrm{eff}} < E$。具有这些$E$、$M$和$r_{\min} \le r \le r_{\max}$的状态构成一个不变的环面。其作用量为
$$ I_\theta = M , \qquad I_r = \frac1\pi\int_{r_{\min}}^{r_{\max}}\sqrt{2m\bigl( E - U_{\mathrm{eff}}(r) \bigr)}\,dr . $$ {#eq:larn-radial-action}
设$T_r$为相邻两个最近点之间的时间，设$\Delta\theta$为在该时间内$\theta$的增长量。则频率为
$$ \nu_r = \frac{2\pi}{T_r} , \qquad \nu_\theta = \frac{\Delta\theta}{T_r} . $$ {#eq:larn-central-frequencies}
:::

::: proof
状态是平面中$(r, p_r)$的闭合曲线与$\theta$的圆的乘积。该乘积是紧致的、连通的，并且是$(H, M)$某一水平集的连通分支。由@ex:larn-central可知，其所有点都是正则点。

$M = p_\theta$的流动将$s$加到$\theta$上。$H$在时间$T_r$内的流动使$(r, p_r)$返回，并将$\Delta\theta$加到$\theta$上。因此，对于积分$(H, M)$，向量$v_r = (T_r, -\Delta\theta)$和$v_\theta = (0, 2\pi)$位于$\Gamma$中。它们构成一组基。若$(\tau_1, \tau_2) \in \Gamma$，则$(r, p_r)$在时间$\tau_1$后返回，因此$\tau_1$是$T_r$的倍数。减去$v_r$的一个倍数后得$\tau_1 = 0$，然后得$\tau_2 \in 2\pi\mathbb{Z}$。

在$v_\theta$的曲线上，只有$\theta$运动一圈，且$I_\theta = \frac1{2\pi}\oint M\,d\theta = M$。在$v_r$的曲线上，一对$(r, p_r)$沿其曲线运动一圈，而$\theta$无转动地返回。因此$2\pi I_r = \oint p_r\,dr$，这是$\sqrt{2m(E - U_{\mathrm{eff}})}$积分的两倍。由@eq:larn-action-derivative，
$$ dI_r = \frac{T_r}{2\pi}\,dE - \frac{\Delta\theta}{2\pi}\,dM , \qquad dI_\theta = dM . $$ {#eq:larn-central-derivatives}
将此式代入$dE = \nu_r\,dI_r + \nu_\theta\,dI_\theta$，并比较$dE$和$dM$的系数。
:::

::: example ex:larn-rosette (玫瑰花形图)
设$m = 1$、$U = -1/r - 0.05/r^2$、$M = 1.2$和$E = -0.33$，@fig:nwtn-rosette在$r_{\min} = 1$与$r_{\max} = 67/33$作用下的轨道。@alg:larn-action给出$I_r = 0.073331$。径向周期为$T_r = 11.718283$，所以$\nu_r = 0.536187$。由@exr:nwtn-rosette得$\Delta\theta = 2\pi\sqrt{72/67}$。因此$\nu_\theta/\nu_r = \sqrt{72/67} = 1.036642$和$\nu_\theta = 0.555834$。比值是无理数。所以轨道在其环面中稠密，平面中的曲线在环$1 \le r \le 67/33$（@fig:larn-central）中稠密。
:::

::: figure fig:larn-central {fig=c8-larn-central width=0.95}
玫瑰线轨道。(a) 在平面上，它充满$r = 1$与$r = 67/33$之间的环带。(b) 以$\theta$为长角、以$(r, p_r)$为横截面的环面，从侧面看，以及其上的一段轨道。该环带是环面从上方看时的样子。
:::

## 开普勒问题

::: proposition prop:larn-kepler-degenerate (开普勒问题是退化的)
设$U = -k/r$与$k > 0$在平面内，设$M > 0$和$-\frac{mk^2}{2M^2} < E < 0$。则
$$ I_r + I_\theta = \sqrt{\frac{mk^2}{-2E}} , \qquad E(I_r, I_\theta) = -\frac{mk^2}{2(I_r + I_\theta)^2} , \qquad \nu_r = \nu_\theta = \frac{2\pi}T . $$ {#eq:larn-kepler-energy}
因此这些环面上的所有运动都是周期性的，且$\det(\partial^2E/\partial I_i\,\partial I_j) = 0$。
:::

::: proof
由@thm:nwtn-kepler-orbit可知，轨道是椭圆，力的中心位于一个焦点，因此$\Delta\theta = 2\pi$和$T_r = T$。由$a = k/(-2E)$和@prop:nwtn-third-law得$T/(2\pi) = \sqrt{ma^3/k} = \sqrt m\,k\,(-2E)^{-3/2}$。所以@eq:larn-central-derivatives变为
$$ dI_r = \sqrt m\,k\,(-2E)^{-3/2}\,dE - dM = d\bigl( \sqrt m\,k\,(-2E)^{-1/2} - M \bigr) . $$
点对$(E, M)$的集合是连通的，因此$I_r = \sqrt m\,k\,(-2E)^{-1/2} - M + c$，其中$c$为常数。固定$M$，令$E \to -mk^2/(2M^2)$。轨道趋于一个圆。在@eq:larn-radial-action中，区间和被积函数趋于$0$，所以$I_r \to 0$。该公式趋于$c$。因此$c = 0$。能量只依赖于$I_r + I_\theta$。所以它的两个偏导数相等，所有二阶偏导数也相等。
:::

::: lean prop:larn-kepler-degenerate
:::

对于运行轨道$m = k = 1$，$E = -0.28$和$M = 1.2$。所以$I_r + I_\theta = 1/\sqrt{0.56} = 1.336306$和$I_r = 0.136306$。频率为$0.56^{3/2} = 0.419066$，即$2\pi/14.993321$。

在空间中有第三个作用量。用球坐标时，作用量为$I_r$、$I_\vartheta = M - \lvert M_3\rvert$和$I_\varphi = M_3$，能量只依赖于$I_r + I_\vartheta + \lvert I_\varphi\rvert$[@goldsteinpoolesafko2002，第10章]。因此对于$M_3 > 0$，三个频率都相等。在其他角度下，大多数频率为$0$。@def:hjac-delaunay的德洛内变量具有作用量$\Lambda = I_r + I_\vartheta + \lvert I_\varphi\rvert$、$M$和$M_3$。在这些变量中，能量为$-mk^2/(2\Lambda^2)$，频率向量为$(2\pi/T, 0, 0)$。两种描述都是正确的。它们相差一个$\mathrm{GL}_3(\mathbb{Z})$中的矩阵，正如@thm:larn-liouville-arnold中的命题3所述。在平面情形中，变换为$(\varphi_r, \varphi_\theta) \mapsto (\varphi_r, \varphi_\theta - \varphi_r)$，作用量为$(I_r + I_\theta, I_\theta)$。

这种退化是有原因的。开普勒问题有比$n$更多的积分，例如龙格-楞次向量（@def:nwtn-runge-lenz），所以它的轨道位于比环面更小的集合上。

## 共振与频率图

::: definition def:larn-resonant (共振环面)
如果不变环面的频率向量是共振的，就称它为**共振环面**：对某个$z \in \mathbb{Z}^n$，$z \ne 0$，有$\langle z, \nu\rangle = 0$。
:::

这与角度的选择无关，因为$\langle z, A\nu\rangle = \langle A^{\mathsf T}z, \nu\rangle$。在共振环面上，没有一条轨道是稠密的。当$n = 2$且$\nu \ne 0$时，它的所有轨道都是闭的。

::: definition def:larn-frequency-map (频率图)
在作用角变量$W$下，该映射
$$ \nu \colon D \to \mathbb{R}^n , \qquad \nu(I) = \frac{\partial E}{\partial I}(I) $$ {#eq:larn-frequency-map}
称为**频率映射**。如果$D$的每一点都有$\det(\partial\nu_i/\partial I_j) = \det(\partial^2E/\partial I_i\,\partial I_j) \ne 0$，则系统在$D$上是非退化的。
:::

::: lean def:larn-frequency-map
:::

::: proposition prop:larn-resonant-dense (非退化系统中的共振环面)
设$n \ge 2$，且系统在$D$上是非退化的。则具有共振$\nu(I)$的$I \in D$的集合在$D$中是稠密的，并且测度为零。
:::

::: proof
由@thm:inverse-function可知，映射$\nu$是局部微分同胚。因此，$D$是可数个开球$D_k$的并，在每个开球上，$\nu$是到某个开集的微分同胚。共振向量构成可数多个超平面$\langle z, \nu\rangle = 0$的并。这个并的测度为零，并且由@prop:pou-measure-zero-invariant可知，它在$D_k$中的原像的测度也为零。它在$\mathbb{R}^n$中稠密，因为它包含所有坐标为有理数的向量。因此其原像也是稠密的。
:::

::: lean prop:larn-resonant-dense
:::

当$n = 1$时，唯一的共振频率是$0$，稠密性不成立。

::: example ex:larn-frequency-maps (三个系统)
解耦振子有$E = \sum\nu_jI_j$。频率映射是常数，所以所有环面都是共振的，或者都不是。平面开普勒问题只有共振环面。对于场$-k/r + c/r^2$，当$c \ne 0$时系统是非退化的，这可在@exr:larn-central-actions中看到。只需对场作很小的改变。
:::

@fig:larn-resonance显示了一个非退化系统的共振环面。作用量平面上的每一点都对应一个环面。具有给定共振$z$的环面位于一条曲线上。

::: figure fig:larn-resonance {fig=c8-larn-resonance width=0.95}
两个频率依赖于振幅的振子：$E = I_1 + \frac32I_2 - \frac18(I_1^2 + I_2^2)$。(a) 作用量平面中满足$\nu_2/\nu_1 = a/b$的环面，其中$a, b \le 6$。线条越粗，$a + b$越小。(b) 频率映射把它们映到过$0$的直线上。其中四条用$\nu_2/\nu_1$标出。
:::

如果系统受到轻微扰动，这些环面还剩下哪些？共振的环面很脆弱（@prop:kam-resonance-pendulum），而许多其他的环面仍能存活（@thm:kam-kam）。非退化条件是一种假设（@def:kam-nondegenerate）。

::: check chk:larn-examples
1. 求$T^2$上自由粒子的$\nu(I)$，其中$H = \frac12(p_1^2 + p_2^2)$。系统是非退化的吗？哪些环面是共振的？
2. 为何@prop:larn-central-frequencies排除了圆周轨道？
3. 平面中的谐振场$U = \frac12r^2$有$m = 1$。$\nu_\theta/\nu_r$是多少？
:::
