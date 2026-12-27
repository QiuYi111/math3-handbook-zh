---
title: 答案与解法
---

## 自我检测

::: answer chk:ctor-recall
1. $\Phi(z)$恰好在三个半周期$\omega_1/2$、$\omega_2/2$和$(\omega_1 + \omega_2)/2$处满足$Y = \wp'(z) = 0$，依据是@prop:ell-distinct-roots。2. 和$z_1 + z_2 + z_3$属于$\Lambda$，所以$z_3 = -2z$。直线与曲线在$\Phi(z)$处二次相交，所以它是该点处的切线。3. 这里$a = -1$且$b = 0$，所以$\Delta = -16(4a^3 + 27b^2) = -16 \cdot (-4) = 64$。取$X = x$和$Y = 2y$得到$Y^2 = 4X^3 - 4X$，于是$g_2 = 4$，$g_3 = 0$且$g_2^3 - 27g_3^2 = 64$。
:::

::: answer chk:ctor-uniformization
1. 由$a_6 = -2$和另一个$a_i = 0$，我们得到$b_2 = b_4 = 0$和$b_6 = -8$。因此$c_4 = 0$和$c_6 = -216b_6 = 1728$。进而$g_2 = 0$、$g_3 = 1728/216 = 8$、$\Delta = -27 \cdot 64 = -1728$和$j = 0$。2. 两条曲线都有$j = 0$，所以它们的格是位似的，依据是@prop:ctor-homothetic-iso。变换$x = u^2x'$、$y = u^3y'$将$y^2 = x^3 + 1$变为$y'^2 = x'^3 + u^{-6}$，因此我们需要$u^6 = -\tfrac12$，例如$u = i \cdot 2^{-1/6}$。两条曲线在$\mathbb{Q}(i, 2^{1/6})$上同构，但在$\mathbb{R}$上不同构，因为$u^6 < 0$在该处无解。3. 由@eq:ell-scaling、$g_2(\Lambda') = (2i)^{-4}g_2(\Lambda) = g_2(\Lambda)/16$和$g_3(\Lambda') = (2i)^{-6}g_3(\Lambda) = -g_3(\Lambda)/64$。
:::

::: answer chk:ctor-torsion
1. $E[5]$有$25$个点，除$O$外，其他点的阶都恰为5。所以共有$24$。2. 阶为2的有理点$T$被每个$\sigma$固定，所以每个$\rho_2(\sigma)$都固定$T$中的非零向量。而$\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z})$中阶为3的元素会循环置换三个非零向量，不固定任何一个，所以它不在像中。3. 三个点$(e_i, -\tfrac12)$都是实的，所以复共轭固定每一个，而$\rho_2$是单位矩阵。
:::

::: answer chk:ctor-periods
1. 这里$a_1 = 0$和$a_3 = 1$，所以$\omega = dx/(2y + 1)$。由于$b_2 = 0$，@eq:ctor-37a的坐标是$X = x$和$Y = 2y + 1$，于是$\omega = dX/Y$。2. 两段都给出$\omega_1$，所以卵形部分也贡献$3.1$，并且$\Omega_E = 6.2$。3. 根是$1, 0, -1$，所以$\sqrt{e_1 - e_3} = \sqrt2$和$\sqrt{e_1 - e_2} = 1$。三步 AGM 给出$M = 1.19814023\ldots$，于是$\omega_1 = \pi/M = 2.62205755\ldots$和$\Omega_E = 2\omega_1 = 5.24411510\ldots$，因为$\Delta = 64 > 0$。
:::

::: answer chk:ctor-real
1. $y^2 = x^3 - x$有$\Delta = 64$，$y^2 + y = x^3 - x$有$\Delta = 37$，所以两者都是矩形格。$y^2 = x^3 - 2$有$\Delta = -1728$，所以它是菱形格。2. 两个实分支上分别是$\omega_1/2$：在分支上，$E^0(\mathbb{R})$对应$X = e_1$；在卵形上，$\omega_2/2$和$(\omega_1 + \omega_2)/2$对应$X = e_3$和$X = e_2$。3. 由@thm:ctor-real-components，$E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z}$，其中唯一的阶为2的元素是$\tfrac12$。用三次方程来说，它有一个实根和两个共轭复根。
:::

::: answer chk:ctor-maps
1. 由@thm:ctor-maps，同构需要$\alpha\Lambda = \Lambda$，进而$|\alpha|^2 = [\Lambda : \alpha\Lambda] = 1$。$\Lambda$中绝对值为1的$\alpha$只有$\pm1$和$\pm i$，它们各自满足$\alpha\Lambda = \Lambda$。2. $R_2$的次数为4，且$R_2 = (x^4 - 2ax^2 - 8bx + a^2)/\big(4(x^3 + ax + b)\big)$，因为$\phi_2 = x^4 - 2ax^2 - 8bx + a^2$和$\psi_2^2 = 4y^2$。3. 若$\alpha\Lambda \subseteq \Lambda$，则$\alpha = \alpha \cdot 1 \in \Lambda$，所以$\alpha = a + b\sqrt2\,i$，其中$a, b \in \mathbb{Z}$。反过来，这样的$\alpha$满足$\alpha \cdot \sqrt2\,i = -2b + a\sqrt2\,i \in \Lambda$。因此答案就是所有$\alpha \in \mathbb{Z} + \mathbb{Z}\sqrt2\,i$。
:::

::: answer chk:ctor-link-g3
1. $\mathbb{C}/\Lambda$的亏格为 1，所以由@prop:ggb-genus-chi得$\chi = 2 - 2 \cdot 1 = 0$。2. 是的。梯度$(3x^2, 3y^2, -3z^2)$仅在$0$处为零，所以这条三次曲线非奇异。在$[1 : 0 : 1]$处切线为$x = z$，它与曲线相交于满足$y^3 = 0$的点，所以该点是有理拐点。于是@thm:glaw-cubic-to-weierstrass给出$\mathbb{Q}$上的一条 Weierstrass 方程。
:::

## 练习题

::: solution exr:ctor-square-two-torsion
这些点是 $0$、$\tfrac12$、$\tfrac i2$ 和 $\tfrac{1 + i}2$。乘以 $i$ 将 $\tfrac12$ 映射到 $\tfrac i2$，并将 $\tfrac i2$ 映射到 $-\tfrac12 \equiv \tfrac12$。它还将 $\tfrac{1 + i}2$ 映射到 $\tfrac{i - 1}2 \equiv \tfrac{1 + i}2$。因此 $0$ 和 $\tfrac{1 + i}2$ 是不动点，而另外两个点被交换。
:::

::: solution exr:ctor-j-1728
对于$a = -1$、$b = 0$，得到$c_4 = -48a = 48$、$c_6 = -864b = 0$和$\Delta = 64$。所以$j = 48^3/64 = 110592/64 = 1728$。对于$\Lambda = \mathbb{Z} + \mathbb{Z}i$、@eq:ell-scaling，得到$g_3(i\Lambda) = i^{-6}g_3(\Lambda) = -g_3(\Lambda)$。由于$i\Lambda = \Lambda$，这就说明$g_3 = -g_3$，所以$g_3 = 0$。然后$g_2 \neq 0$，因为$g_2^3 - 27g_3^2 \neq 0$，且$j = 1728g_2^3/g_2^3 = 1728$。
:::

::: solution exr:ctor-order-four
$E[4]$有$16$个点，$E[2]$有$4$个点，所以阶恰好为4的点有$12$个。对于$y^2 = x^3 - x$，我们有$\Delta = 64 > 0$，所以由@thm:ctor-real-components得$E(\mathbb{R})[4] \cong \mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。它有8个元素，其中4个的阶整除2，所以有4个实点的阶为4。它们就是满足$x = 1 \pm \sqrt2$的点。这些点在@exr:ctor-r2中满足$R_2(x) = 1$，所以$2P = (1, 0)$。
:::

::: solution exr:ctor-rhombic-example
一个元素$m + n(\tfrac12 + i) = (m + \tfrac n2) + ni$在$n = 0$时是实数，因此$\Lambda \cap \mathbb{R} = \mathbb{Z}$。当$m = -n/2$时是虚数，因此$n = 2k$和$\Lambda \cap i\mathbb{R} = \mathbb{Z}\,2i$。基础$1, \tfrac12 + i$呈菱形，如@lem:ctor-real-lattice所示，具有$v = 1$。由@thm:ctor-real-components可知$\Delta < 0$。
:::

::: solution exr:ctor-lean-1728
当$g_3 = 0$时，项$27 \cdot 0^2$消失，且$g_2^3 \neq 0$消去。

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.Tactic.NormNum

example (g₂ : ℂ) (h : g₂ ≠ 0) :
    1728 * g₂ ^ 3 / (g₂ ^ 3 - 27 * 0 ^ 2) = 1728 := by
  have h3 : g₂ ^ 3 ≠ 0 := pow_ne_zero 3 h
  norm_num [h3]
```
:::

::: solution exr:ctor-square-lattice
这里$g_2 = 4$，$g_3 = 0$，且由@thm:ctor-j-agree可知，恰好有一个格具有这些不变量。设$\Lambda_0 = \mathbb{Z} + \mathbb{Z}i$，其中由@exr:ctor-j-1728得$g_3(\Lambda_0) = 0$。对于$c > 0$，@eq:ell-scaling给出$g_2(c\Lambda_0) = c^{-4}g_2(\Lambda_0)$和$g_3(c\Lambda_0) = 0$。因此当$c^4 = g_2(\Lambda_0)/4 \approx 47.2682$时，$c\Lambda_0$就是该格，即$c = \varpi \approx 2.6221$。
:::

::: solution exr:ctor-agm-x3-x
晶格形式为 $Y^2 = 4X^3 - 4X$，根为 $1, 0, -1$ 和 $\Delta = 64 > 0$。从 $a_0 = \sqrt2 = 1.41421356$ 和 $b_0 = 1$ 开始。

| $n$ | $a_n$ | $b_n$ | $a_n - b_n$ |
| --- | --- | --- | --- |
| 1 | 1.2071067812 | 1.1892071150 | 0.018 |
| 2 | 1.1981569481 | 1.1981235215 | 3.3e-5 |
| 3 | 1.1981402348 | 1.1981402347 | 1.2e-10 |

平均值介于$b_n$和$a_n$之间，因此经过三步后，其值可精确到小数点后2、5和10位。然后是$\omega_1 = \pi/M = 2.6220575543$和$\Omega_E = 2\omega_1 = 5.2441151086$。
:::

::: solution exr:ctor-three-torsion-grid
网格是$\{(a + bi)/3 : 0 \leq a, b \leq 2\}$，除$0$外的8个点的阶为3。每个3阶子群都是$\{0, P, -P\}$，包含其中2个点，所以共有$8/2 = 4$个子群。它们分别由$\tfrac13$、$\tfrac i3$、$\tfrac{1 + i}3$和$\tfrac{1 + 2i}3$生成。对于矩形实格，由@thm:ctor-real-components得$E(\mathbb{R})[3] \cong \mathbb{Z}/3\mathbb{Z}$。所以有2个阶为3的实点，即$\psi(\omega_1/3)$和$\psi(2\omega_1/3)$。
:::

::: solution exr:ctor-x3-minus-2
这里$\Delta = -16 \cdot 27 \cdot 4 = -1728 < 0$。由@thm:ctor-real-components可知，$E(\mathbb{R})$是一段，且该格是菱形的。阶为2的实点是$\psi(\omega_1/2)$。它的$x$坐标是$x^3 - 2$的实根，所以它是$(2^{1/3}, 0)$。
:::

::: solution exr:ctor-r2
当$a = -1$且$b = 0$时，由@prop:ctor-multiplication-n得
$$ R_2(x) = \frac{x^4 + 2x^2 + 1}{4(x^3 - x)} = \frac{(x^2 + 1)^2}{4x(x^2 - 1)} . $$
分子与分母互素，次数分别为4和3，因此次数为4。具有$2P = (0, 0)$的点有$R_2(x) = 0$，所以$x = \pm i$。对于$x = i$我们得到$y^2 = -2i$，所以$y = \pm(1 - i)$。对于$x = -i$我们得到$y^2 = 2i$，所以$y = \pm(1 + i)$。这四个点的阶为4。
:::

::: solution exr:ctor-37a-compute
`PeriodsBig`给出
$$ \omega_1 = 2.9934586462319596298\ldots , \quad \omega_2 = 2.4513893819867900609\ldots\,i , \quad \Omega_E = 2\omega_1 = 5.9869172924639192597\ldots . $$
由@eq:ctor-37a可知，格形式为$Y^2 = 4X^3 - 4X + 1$，其中$g_2 = 4$，$g_3 = -1$。由@eq:ell-roots可知，它的根是$\wp$在半周期处的值。在$e_1 = 0.837565435283323035444$处，三次式$4x^3 - 4x + 1$的值小于$10^{-20}$，计算证实了这一点。`Wp(w1/2, w1, w2, 4, -1)`返回$0.8375654352833276$，与$e_1$在$10^{-14}$以内一致（`TestWp`）。
:::

::: solution exr:ctor-torsion-galois
从$\mathbb{Z}^2$到$E[n]$的映射$(a, b) \mapsto \psi((a\omega_1 + b\omega_2)/n)$是同态，因为$\psi$是同态。它是满射，因为$\tfrac1n\Lambda$中的每个点都是这种形式。它的核是$n\mathbb{Z}^2$，因为$(a\omega_1 + b\omega_2)/n \in \Lambda$当且仅当$n \mid a$且$n \mid b$。所以$(a, b) \mapsto aP_1 + bP_2$是从$(\mathbb{Z}/n\mathbb{Z})^2$出发的同构。其中$(a, b)$的阶为$n/\gcd(a, b, n)$，所以它恰好是$n$当且仅当$\gcd(a, b, n) = 1$。当$n = p$时，这样的点有$p^2 - 1$个。当$n = p^2$时，阶恰好为$p^2$的点是$E[p]$之外的点，所以有$p^4 - p^2$个。
:::

::: solution exr:ctor-automorphisms
固定 0 的全纯双射是$z \mapsto \alpha z$，其中$\alpha\Lambda \subseteq \Lambda$，且核平凡，这由@thm:ctor-maps得出。所以$[\Lambda : \alpha\Lambda] = 1$，即$\alpha\Lambda = \Lambda$和$|\alpha|^2 = 1$。反之，这样的$\alpha$的逆是$z \mapsto \alpha^{-1}z$。由@sec:ctor-maps可知，$\alpha$是$T^2 - tT + \alpha\bar\alpha = T^2 - tT + 1$的根，其中$t = \alpha + \bar\alpha \in \mathbb{Z}$，$|t| \leq 2$。当$t = \pm2$时得到$\pm1$，当$t = 0$时得到$\pm i$，当$t = \pm1$时得到 1 的本原三次根和六次根。该群是单位圆上的有限子群，所以是循环群。它不能同时包含$i$和 1 的一个三次根$\rho$，因为$i\rho$的阶为12。由于$-\Lambda = \Lambda$，它总包含$-1$，所以它的阶是偶数：2、4或6。若$i\Lambda = \Lambda$，则如@exr:ctor-j-1728所示有$g_3(\Lambda) = 0$。若$\rho\Lambda = \Lambda$，则由$g_2(\rho\Lambda) = \rho^{-4}g_2(\Lambda)$得$g_2 = 0$。把$\mathbb{Z} + \mathbb{Z}i$或$\mathbb{Z} + \mathbb{Z}\rho$缩放到相同的非零不变量，再用@thm:ctor-j-agree中的唯一性。于是，阶为4的恰好是与$\mathbb{Z} + \mathbb{Z}i$成比例的格，阶为6的是与$\mathbb{Z} + \mathbb{Z}\rho$成比例的格。
:::

::: solution exr:ctor-j-short-form
由@alg:glaw-short-form得到从$[1, r, s, t]$到$y^2 = x^3 + ax + b$的容许变换，其中$a = -c_4/48$，$b = -c_6/864$。由@prop:glaw-delta-scale（取$u = 1$）可知，它保持$c_4$、$c_6$和$\Delta$，所以保持$j$。取$X = x$和$Y = 2y$时，短形式变为$Y^2 = 4X^3 + 4aX + 4b$。所以$g_2 = -4a = c_4/12$，$g_3 = -4b = c_6/216$，并且
$$ j(\Lambda) = \frac{1728g_2^3}{g_2^3 - 27g_3^2} = \frac{1728 \cdot (-64a^3)}{-64a^3 - 432b^2} = 1728\,\frac{4a^3}{4a^3 + 27b^2} , $$
由@eq:glaw-j-short知，这等于$j(E)$。
:::

::: solution exr:ctor-real-count
2 阶点满足$Y = 0$，所以它恰在其$X$是$f(X) = 4X^3 - g_2X - g_3$的实根时为实点。该三次多项式系数为实数，且根互异。当其判别式$\Delta/16$为正时，有三个实根；为负时，有一个实根和一对共轭根。在环面上，@thm:ctor-real-components证明的第一部分没有用到$\Delta$。它给出：矩形格对应$E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$，有三个 2 阶实点；菱形格对应$\mathbb{R}/\mathbb{Z}$，有一个 2 阶实点。比较点数可知，该格恰好当$\Delta > 0$时是矩形格。
:::

::: solution exr:ctor-halving
若$\Delta < 0$，则$E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} = E^0(\mathbb{R})$，且每个$t$都是$2 \cdot (t/2)$。若$\Delta > 0$，则$E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$，且倍点将$(t, \varepsilon)$送到$(2t, 0)$。它的像是$\mathbb{R}/\mathbb{Z} \times \{0\} = E^0(\mathbb{R})$。当$y^2 + y = x^3 - x$时，点$(0, 0)$满足$X = 0 \in [e_3, e_2]$，所以它位于卵形上。若$(0, 0) = 2Q$，其中$Q$是有理数，则$Q$是实数且$2Q \in E^0(\mathbb{R})$，这是不对的。
:::

::: solution exr:ctor-abel1827b
(a) 由于$du/ds = (1 - s^4)^{-1/2}$，逆函数满足$s'(u) = \sqrt{1 - s^4}$，所以$s'^2 = 1 - s^4$。(b) 取$X = t^{-2}$，有$dX = -2t^{-3}\,dt$和$\sqrt{4X^3 - 4X} = 2t^{-3}\sqrt{1 - t^4}$。当$t$从$0$变到$s$时，$X$从$\infty$降到$s^{-2}$，所以$u(s) = \int_{1/s^2}^\infty dX/\sqrt{4X^3 - 4X}$。(c) 对于$Y^2 = 4X^3 - 4X$的格，根为$1, 0, -1$，而$\wp$在$(0, \omega_1/2]$上从$\infty$降到$e_1 = 1$，其中$\wp' = -\sqrt{f(\wp)}$。积分$du = -d\wp/\sqrt{f(\wp)}$在该处给出$u = \int_{\wp(u)}^\infty dX/\sqrt{f(X)}$。$\wp(u)$和$1/s(u)^2$都是同一个递减函数的反函数，所以它们相等。在$s = 1$处得到$u(1) = \int_1^\infty dX/\sqrt f = \omega_1/2$，并且由@exr:ctor-square-lattice有$\omega_1 = \varpi$。(d) 函数$1/\wp$是亚纯的，且对$\varpi(\mathbb{Z} + \mathbb{Z}i)$是椭圆函数，它在$(0, \varpi/2]$上等于$s^2$。所以它是$s^2$的延拓。
:::

::: solution exr:ctor-eisenstein1847
(a) 由@prop:ell-lattice-sum，和$\sum'|\omega|^{-k}$在$k \geq 3$时收敛。在紧集上，除有限多个$\omega$外有$|z - \omega| \geq |\omega|/2$，所以去掉有限多项后级数在该处一致收敛，且$E_k$是亚纯的。把$z$换成$z + \omega_0$只是重排各项，所以$E_k$是椭圆函数。逐项求导@eq:ell-wp得$\wp' = -2E_3$，如@eq:ell-wp-prime所示。(b) 映射$\omega \mapsto -\omega$置换$\Lambda \setminus \{0\}$，所以$G_k = (-1)^kG_k$，且对奇数$k$有$G_k = 0$。(c) 按$m$拆分$G_4(\Lambda_\tau) = \sum'(m\tau + n)^{-4}$。其中$m = 0$的项给出$2\zeta(4) = \pi^4/45$。因指数为偶，$m$和$-m$两项相等。把利普希茨公式中的$\tau$换成$m\tau$，得
$$ G_4 = \frac{\pi^4}{45} + 2 \cdot \frac{16\pi^4}{6}\sum_{m, r \geq 1} r^3q^{mr} = \frac{\pi^4}{45}\Big(1 + 240\sum_{N \geq 1}\sigma_3(N)q^N\Big) , $$
因为$\tfrac{16}{3} \cdot 45 = 240$。那么$g_2(\Lambda_\tau) = 60G_4 = \tfrac{4\pi^4}{3}(1 + 240\sum\sigma_3(N)q^N)$。由@eq:ell-scaling、$g_2(\omega_1\Lambda_\tau) = \omega_1^{-4}g_2(\Lambda_\tau)$和$\tfrac{4\pi^4}{3} = (2\pi)^4/12$。这就是@eq:ctor-q-series。
:::
