---
title: 共振态
---

由于 $f_+ = a \overline{f_-} + b f_-$ 和 $W(f_-, \overline{f_-}) = 2ik$，透射系数为
$$ t(k) = \frac{2ik}{W(f_-(\cdot, k), f_+(\cdot, k))} . $$ {#eq:scat-t-wronskian}
对于$\operatorname{Im} k > 0$，Volterra方程仍定义了$f_\pm$，现在在$\pm\infty$处衰减，右边在该点继续$t$。在这样的$k$处Wronskian的一个零点使$f_+$成为$f_-$的倍数，这是一个在两端均衰减的解，因此$k^2$是$H$的特征值。由于$H$是自伴的，$k^2$为实数，故$k = i\kappa$与$\kappa > 0$及$k^2 = -\kappa^2 < 0$相等。$t$在上半平面的极点即为束缚态，如同点相互作用的情形。

若$V$具有紧支集，则Volterra方程在有界区间上积分，$f_\pm$是$k$的整函数，且$t$在$\mathbb{C}$上是亚纯函数。其在下半平面的极点没有特征向量：那里$f_+$以$+\infty$的速度增长。它们仍影响实轴上的散射现象。

::: definition def:scat-resonance (散射共振)
设 $V$ 具有紧支集。$H$ 的一个**散射共振**是指 $t$ 的延拓在满足 $\operatorname{Im} k < 0$ 的 $k$ 处的极点。
:::

::: example ex:scat-two-barriers (两个点状势垒)
在 $0$ 处和 $d$ 处放置势垒 $\alpha \delta$，其中 $\alpha > 0$，并设 $\beta = \alpha / (2ik)$。在位于 $x_0$ 的势垒紧左侧，$u = A e^{ikx} + B e^{-ikx}$ 的平面波系数 $(A, B)$ 变到紧右侧时成为
$$ M_{x_0} \begin{pmatrix} A \\ B \end{pmatrix} , \qquad M_{x_0} = \begin{pmatrix} 1 + \beta & \beta e^{-2ikx_0} \\ -\beta e^{2ikx_0} & 1 - \beta \end{pmatrix} , $$
根据跃变条件，如 @prop:scat-delta 的证明中那样。这里 $\det M_{x_0} = 1$。来自左侧的波，在最左侧的系数为 $(1, r)$，在最右侧的系数为 $(t, 0)$，所以当 $M = M_d M_0$ 时 $t = 1 / M_{22}$ 成立；并且
$$ t(k) = \frac{1}{(1 - \beta)^2 - \beta^2 e^{2ikd}} = \frac{(2ik)^2}{(2ik - \alpha)^2 - \alpha^2 e^{2ikd}} . $$ {#eq:scat-two-barriers}
极点满足 $(2ik - \alpha)^2 = \alpha^2 e^{2ikd}$。当 $k \ne 0$ 为实数时，左边模为 $4k^2 + \alpha^2 > \alpha^2$；当 $\operatorname{Im} k > 0$ 时，左边模更大而右边更小，所以所有极点都位于下半平面。当 $\alpha \to \infty$ 时，方程趋于 $e^{2ikd} = 1$，极点趋于 $k = n\pi/d$。在 $1/\alpha$ 中展开到二阶，得到
$$ k_n = \frac{n\pi}{d + 2/\alpha} - i \, \frac{2 n^2 \pi^2}{\alpha^2 d^3} + O(\alpha^{-3}) . $$
对于$d = 1$和$\alpha = 20$，牛顿法得到$k_1 = 2.8619 - 0.0360i$、$k_2 = 5.7552 - 0.1330i$和$k_3 = 8.6956 - 0.2664i$（@fig:scat-poles、@exr:scat-resonance-strength）。
:::

::: figure fig:scat-poles {fig=n12-scat-poles width=0.95}
当 $d = 1$ 时，@eq:scat-two-barriers 在 $\alpha$ 从 $3$ 增大到 $60$ 的过程中，前三个极点位于下半平面。圆点标记 $\alpha = 5, 10, 20, 40$。当 $\alpha$ 增大时，极点向上移动，靠近实轴上的 $n\pi$。
:::

在靠近实轴的极点 $k_n$ 附近，$|t|^2$ 有一个尖锐的峰（@fig:scat-resonance）。写出 $k_n^2 = E_r - \frac{i}{2} \Gamma$。由于 $t$ 在该处有一个单极点，且 $E - k_n^2 \approx 2k_n (k - k_n)$，所以在 $E_r$ 附近
$$ |t(k)|^2 \approx \frac{P \, (\Gamma/2)^2}{(E - E_r)^2 + (\Gamma/2)^2} , $$ {#eq:scat-breit-wigner}
这就是布里特-威格纳曲线，高度为 $P \le 1$，半高处的宽度为 $\Gamma$。对于两个相等的势垒，$P$ 接近 $1$。把能量接近 $E_r$ 的波包放在两势垒之间，它会缓慢泄漏：其内部的概率按 $e^{-\Gamma t}$ 衰减，其中 $|e^{-itk_n^2}|^2 = e^{-\Gamma t}$。这些位于两势垒之间、寿命较长的状态，正是共振所描述的。当 $\alpha = 20$ 时，第一个共振态的 $E_r = 8.189$ 和 $\Gamma = 0.412$，所以其寿命约为 $1/\Gamma = 2.4$ 个时间单位；而同能量的自由波穿过腔体需要 $d/(2k) = 0.17$。

::: figure fig:scat-resonance {fig=n12-scat-resonance width=0.95}
两个势垒 $20 \, \delta$ 位于 $0$ 和 $1$ 处，$|t(k)|^2$ 随 $k$ 的变化如图所示。峰位于 @fig:scat-poles 的 $\operatorname{Re} k_n$ 附近，并随 $n$ 的增大而变宽，$|\operatorname{Im} k_n|$ 也是如此。
:::

对于衰减很快但没有紧支集的势函数，以及高维情形，共振是解析延拓后的预解式 $R_H(z)$ 作为加权空间之间算子的极点。大圆盘内共振的个数、它们的分布以及它们对波衰减的影响，是 Dyatlov 和 Zworski 的著作[@dyatlovzworski2019]的主题。

::: check chk:scat-resonances
1. 从$k_2$中找出@fig:scat-resonance的能量和第二个峰的宽度。
2. 为什么 $t$ 在下半平面的极点不能是特征值？
:::
