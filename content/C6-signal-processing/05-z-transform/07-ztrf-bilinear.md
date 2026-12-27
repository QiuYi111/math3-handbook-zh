---
title: 从电路到递推关系
---

第1.8节的电路具有平方增益$\frac{1}{1 + \Omega^2}$，并带有$\Omega = 2\pi RC\,\xi$。该增益缓慢下降：在半功率频率的两倍时，仍为$\frac15$。1930年，S. Butterworth提出一种滤波器，其在$\Omega < 1$处平坦，在$\Omega > 1$处衰减较小，并使用了平方增益$\frac{1}{1 + \Omega^{2N}}$。本节将这种滤波器转化为一个递推关系。

## 巴特沃斯滤波器

在连续时间下，由有限个线圈、电容和电阻构成的滤波器具有频率响应 $G(i\Omega)$，其中 $G$是复变量 $s$的有理函数。对于仅含一个电阻和一个电容的电路，$G(s) = \frac{1}{1 + s}$的单位为时间 $RC$（@prop:ltis-rc）。当 $G$在 $\infty$处有界，且所有极点位于半平面 $\operatorname{Re} s < 0$内时，该系统是稳定的且因果的，因为极点 $s_k$会带来响应 $e^{s_k t}$随 $t \ge 0$的变化。

::: definition def:ztrf-butterworth (巴特沃斯滤波器)
**巴特沃斯滤波器**的阶数为$N \ge 1$，截止频率为$\Omega_c > 0$，其有理函数形式为$G(s) = \frac{1}{Q(s)}$，其中$Q$是实系数、次数为$N$的多项式，且$Q(0) = 1$，所有根位于$\operatorname{Re} s < 0$内。
$$ |G(i\Omega)|^2 = \frac{1}{1 + (\Omega/\Omega_c)^{2N}} \qquad (\Omega \in \mathbb{R}) . $$ {#eq:ztrf-butterworth}
:::

::: lean def:ztrf-butterworth
:::

::: proposition prop:ztrf-butterworth (巴特沃斯滤波器的极点）{lean="无：巴特沃斯滤波器的极点来自 1 + (s / i Omega)^(2N 的根) and the factorization of its left half plane part, which Mathlib does not give as a short proof"}
（a）恰好存在一个这样的$G$。对于$\theta_k = \frac{(2k-1)\pi}{2N}$，其极点是
$$ s_k = \Omega_c\, (-\sin\theta_k + i\cos\theta_k) , \qquad k = 1, \dots, N , $$ {#eq:ztrf-butterworth-poles}
这些是位于圆 $|s| = \Omega_c$ 左半部分、以 $\frac{\pi}{N}$ 为等间距点的 $N$ 点。

（b）$|G(i\Omega)|$从$1$处下落至$\Omega = 0$处，到达$\frac{1}{\sqrt2}$处并抵达$\Omega_c$处，最终到达$0$处。$|G(i\Omega)|^2$在$\Omega = 0$处的一阶$2N - 1$导数为零。
:::

证明是 @exr:ztrf-butterworth。如同第5.6节一样，我们选取一半根：多项式 $1 + (s/(i\Omega_c))^{2N}$在圆上具有 $2N$个关于虚轴对称的根，且 $Q$取左半部分。极点 $s_k$和 $s_{N+1-k}$是共轭的。它们共同构成实因式 $s^2 + 2\Omega_c \sin\theta_k\, s + \Omega_c^2$，当 $N$为奇数时，中间极点给出 $s + \Omega_c$。

## 从圆盘到上半平面的映射

莫比乌斯变换将稳定电路的半平面映射到稳定递推的单位圆盘。**线性分式变换**将$s$替换为$\frac{z-1}{z+1}$。

::: proposition prop:ztrf-bilinear (双线性变换) {lean="none: this library has only the inverse and the image of the disc, not the circle and the transfer function"}
设 $\beta(z) = \dfrac{z - 1}{z + 1}$ 对于 $z \ne -1$。

（a）$\beta$是从$\mathbb{C} \setminus \{-1\}$到$\mathbb{C} \setminus \{1\}$的双射，其反函数为$s \mapsto \frac{1+s}{1-s}$。它将$|z| < 1$映射到$\operatorname{Re} s < 0$，将不含$-1$的圆映射到虚轴，将$|z| > 1$映射到$\operatorname{Re} s > 0$，且去掉点$1$。如同$z \to -1$，$|\beta(z)| \to \infty$。

（b）$\beta(e^{i\omega}) = i\tan\frac\omega2$对于$|\omega| < \pi$。

(c) 设$G = P/Q$为一个有理函数，其零点在$\deg P \le \deg Q = N$，所有极点位于$\operatorname{Re} s < 0$。则$H(z) = G(\beta(z))$是稳定递推关系的传递函数，最多有$N + 1$个抽头，最多依赖$N$个过去的输出值，且$\hat h(\omega) = G(i\tan\frac\omega2)$成立于$|\omega| < \pi$。
:::

证明是@exr:ztrf-bilinear。它从$\operatorname{Re}\beta(z) = \frac{|z|^2 - 1}{|z + 1|^2}$开始。因此稳定性得以保持，阶数不会增长。整个轴$-\infty < \Omega < \infty$趋于$-\pi < \omega < \pi$，每个点恰好一次，但被$\Omega = \tan\frac\omega2$（@fig:ztrf-bilinear）弯曲。点$\Omega = \infty$趋于$\omega = \pi$。所以对于边$\omega_c$，采用设计$G$，具有$\Omega_c = \tan\frac{\omega_c}{2}$。

::: figure fig:ztrf-bilinear {fig=c6-ztrf-bilinear width=1}
双线性变换。（a）半平面$\operatorname{Re} s < 0$，包含虚线$\operatorname{Re} s = -0.25, -0.5, -1$和实线$\operatorname{Im} s = \pm 0.5, \pm 1$，以及二阶巴特沃斯滤波器的两个极点$\Omega_c = 1$（叉号）。（b）单位圆盘中的像。 （c）频率$\Omega = \tan\frac\omega2$（实线）及其在$0$处的切线$\frac\omega2$（虚线）。
:::

对于分子为$q$的一个因式，乘以$(1 + z^{-1})^2$后得到，
$$ \frac{q}{s^2 + ps + q} = \frac{q}{d} \cdot \frac{(1 + z^{-1})^2}{1 - \frac{2(1-q)}{d} z^{-1} + \frac{1 - p + q}{d} z^{-2}} , \qquad d = 1 + p + q . $$ {#eq:ztrf-bilinear-section}

::: algorithm alg:ztrf-bilinear (巴特沃斯低通递推公式)
1. 顺序 $N$ 和边 $\omega_c$ 与 $0 < \omega_c < \pi$。
2. 设 $\Omega_c = \tan\frac{\omega_c}{2}$。
3. 对于$k = 1, \dots, \lfloor N/2 \rfloor$：应用@eq:ztrf-bilinear-section，使用$p = 2\Omega_c \sin\frac{(2k-1)\pi}{2N}$和$q = \Omega_c^2$。
4. 如果$N$是奇数，则加上因子$\frac{\Omega_c}{1 + \Omega_c} \cdot (1 + z^{-1}) \big/ \big( 1 - \frac{1 - \Omega_c}{1 + \Omega_c} z^{-1} \big)$。
5. 因式，每个都是至多二阶的递推关系。
:::

::: example ex:ztrf-butterworth (第二阶与第四阶)
设$N = 2$和$\omega_c = \frac\pi2$。则$\Omega_c = \tan\frac\pi4 = 1$、$p = 2\sin\frac\pi4 = \sqrt2$、$q = 1$和$d = 2 + \sqrt2$。水龙头是$\frac{1}{2+\sqrt2} = 0.292893$、$0.585786$和$0.292893$。分母是$1 + 0 \cdot z^{-1} + 0.171573\, z^{-2}$，有$0.171573 = \frac{2 - \sqrt2}{2 + \sqrt2} = 3 - 2\sqrt2$。

现在设采样频率为每秒8000个样本，边缘频率为1000 Hz，因此$\omega_c = \frac\pi4$和$\Omega_c = \tan\frac\pi8 = \sqrt2 - 1$。一个2000 Hz的音调经过四阶滤波器后强度如何？那里$\Omega = \tan\frac\pi4 = 1$，且$\Omega/\Omega_c = \sqrt2 + 1$。平方增益为$\frac{1}{1 + (\sqrt2+1)^8} = \frac{1}{1155}$，相对于$0$处的增益，其值为$-30.6$dB。
:::

::: check chk:ztrf-bilinear
1. 将电路 $G(s) = \frac{\Omega_c}{s + \Omega_c}$ 用 $\Omega_c = 1$ 进行变换。你得到哪个递推关系？在 $\omega = \pi$ 处它的增益是多少？
2. $\beta$将点$z = 1$、$0$、$i$映射到何处？
3. 一个阶数为$N$、截止频率为$\Omega_c = 1$的巴特沃斯滤波器，在频率$\Omega = 2$处的平方增益最多为$10^{-4}$。$N$至少应为多大？
:::
