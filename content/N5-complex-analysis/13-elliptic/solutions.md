---
title: 答案与解法
---

## 自我检测

::: answer chk:ell-lattices
(a) 不。方程$a(1 + i) + b(1 - i) = 1$需要$a + b = 1$和$a - b = 0$，因此$a = b = \frac12$，而$1$不在第一组中。第一组是$m + ni$中使$m + n$为偶数的格，它在$\mathbb{Z} + \mathbb{Z} i$中的指数为$2$。(b) $A = |\operatorname{Im}(2 (1 + 3i))| = 6$和$h = 6/\sqrt{10} \approx 1.897$。(c) 减去$2 - 3i$：该点为$\frac12 + \frac23 i$。
:::

::: answer chk:ell-liouville
(a) 三个解，计重数，通过将 @thm:ell-zeros-poles 应用于 $f - 5$ 得到。 (b) 由 @thm:ell-abel 可知，零点之和同余于 $3b$。 (c) 不行。$P_a$ 中的剩余项相加会得到 $1 \ne 0$，与 @thm:ell-residue-sum 相矛盾。
:::

::: answer chk:ell-wp
(a) $\wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5)$. (b) 当$\omega$遍历$\Lambda$时，$i\omega$也遍历。随着$(iz - i\omega)^{-2} = -(z - \omega)^{-2}$和$(i\omega)^{-2} = -\omega^{-2}$的变化，@eq:ell-wp的每一项符号都改变，因此$\wp(iz) = -\wp(z)$。另外$G_6(\Lambda) = G_6(i\Lambda) = i^{-6} G_6(\Lambda) = -G_6(\Lambda)$，所以$G_6 = 0$。最后$i \cdot \frac{1 + i}{2} = \frac{1 + i}{2} - 1$，因此$e_2 = \wp(\frac{1 + i}{2}) = -e_2$和$e_2 = 0$。
:::

::: answer chk:ell-differential-equation
(a) 展开 $4(x - e_1) x (x + e_1) = 4x^3 - 4 e_1^2 x$ 得到 $g_2 = 4 e_1^2$ 和 $g_3 = 0$。 (b) $g_2 \approx 4 \cdot 6.8752^2 \approx 189.07$。 (c) 由 @eq:ell-wp-second 得到 $\wp''(\frac12) = 6 e_1^2 - \frac{g_2}{2} = 4 e_1^2 \approx 189.07$。
:::

::: answer chk:ell-curves
(a) 这里 $g_2 = 4$ 和 $g_3 = -4$，所以 $g_2^3 - 27 g_3^2 = 64 - 432 = -368 \ne 0$。(b) 过 $P$ 和 $Q$ 的直线是 $y = 2$，所以 $m = 0$，第三个点满足 $x = 0 - 0 - 1 = -1$。因此 $R = (-1, 2)$，它在曲线上，且 $P + Q = (-1, -2)$。(c) $P + P = O$ 表示 $P = -P$，所以 $y = 0$ 和 $x^3 - x + 1 = 0$。这个三次方程只有一个实根，因此答案是满足 $x_0 \approx -1.3247$ 的那个点 $(x_0, 0)$。
:::

::: answer chk:ell-integrals
(a) $a_1 = 1.5$，$b_1 = \sqrt2 \approx 1.414214$，$a_2 \approx 1.457107$，$b_2 \approx 1.456475$，因此得到 $M(2, 1) \approx 1.457$。(b) $k = \sin 30^\circ = \frac12$，以及 $T/T_0 = \frac{2}{\pi} K(\frac12) \approx 1.0732$。(c) 代入 $t = cs$ 得到 $J(ca, cb) = J(a, b)/c$，因此得到 $\frac{\pi}{2 M(ca, cb)} = \frac{\pi}{2c M(a, b)}$。递推关系 @eq:ell-agm 在每一步也都按 $c$ 缩放。
:::

::: answer chk:ell-modular
(a) $|\tau|^2 = \frac12 < 1$，所以应用 $S$：$-1/\tau = -\frac{2}{1 + i} = -1 + i$。然后由 $T$ 得到 $i \in F$，以及 $j(\frac{1 + i}{2}) = j(i) = 1728$。(b) $\tau = (\tau + 1) - 1$ 和 $\tau + 1$ 都是 $1$ 和 $\tau$ 的整数线性组合，反过来也一样。(c) 由 $T^{-5}$ 得到 $3i \in F$。
:::

## 练习

::: solution exr:ell-periods-orders
(a) $\wp^2$ 在 $0$ 处有 $4$ 阶极点，没有其他极点，所以它的阶为 $4$。(b) $\wp'^2$ 的阶为 $6$，在 $0$ 处有 $6$ 阶极点。(c) $\wp(2z)$ 在满足 $2z \in \Lambda$ 的点处有极点：即 $0$、$\frac{\omega_1}{2}$、$\frac{\omega_2}{2}$ 和 $\frac{\omega_1 + \omega_2}{2}$。在每个这样的点附近，它等于 $\frac{1}{4(z - u)^2}$ 加上一个全纯函数，所以阶为 $4 \cdot 2 = 8$。(d) $\wp - e_1$ 在 $\frac{\omega_1}{2}$ 处有二阶零点（@prop:ell-distinct-roots），没有其他零点，所以 $\frac{1}{\wp - e_1}$ 在 $\frac{\omega_1}{2}$ 处有一个二阶极点，阶为 $2$。(e) 在 $0$ 和 $\frac{\omega_1}{2}$ 处各有二阶极点，所以阶为 $4$。
:::

::: solution exr:ell-laurent
由@eq:ell-wp-laurent（取$3 G_4 = g_2/20 \approx 9.4536$和$5 G_6 = 0$），
$$ \wp(z) = z^{-2} + 9.4536 \, z^2 + 0 \cdot z^4 + O(z^6) . $$
所以 $\wp(0.1) \approx 100 + 0.094536 = 100.094536$。下一项是 $7 G_8 z^6 = 3 G_4^2 z^6 \approx 3 \cdot 3.1512^2 \cdot 10^{-6} \approx 3.0 \cdot 10^{-5}$，由此得到 $100.094566$。@alg:ell-wp 的程序取 $n = 400$ 得到 $100.0945661$，误差界为 $1.5 \cdot 10^{-6}$。
:::

::: solution exr:ell-real-cubics
(a) $g_2 = 4$，$g_3 = 0$，且 $g_2^3 - 27 g_3^2 = 64$。这是一条椭圆曲线，根为 $-1, 0, 1$：它的实点在 $[-1, 0]$ 上是一个环，在 $[1, \infty)$ 上是一支，如@fig:ell-cubic所示。(b) $g_2 = 0$，$g_3 = 4$，判别式为 $-432 \ne 0$。这是一条椭圆曲线，只有一个实根 $x = 1$，它的实点在 $[1, \infty)$ 上组成一支。(c) 判别式为 $0$，所以它不是椭圆曲线。两个偏导数 $2y$ 和 $-12 x^2$ 在 $(0, 0)$ 处都为零，该点是奇点，即尖点。对 $t \ne 0$，$4 t^{-6} = (-2 t^{-3})^2$，所以该点在曲线上。反过来，在曲线的点 $(x, y) \ne (0, 0)$ 处，$x \ne 0$ 且 $y \ne 0$。于是由 $t = -2x/y$ 得到 $t^{-2} = \frac{y^2}{4x^2} = x$ 和 $-2 t^{-3} = \frac{y^3}{4x^3} = y$，而这个 $t$ 是唯一的选择。
:::

::: solution exr:ell-half-period-shift
左边是阶为$2$的椭圆函数，在$-\frac{\omega_1}{2} \equiv \frac{\omega_1}{2}$处有二阶极点。它在$z = 0$处与其导数$\wp'(\frac{\omega_1}{2}) = 0$同时为零，所以在$0$处有二阶零点，没有其他零点。右边在$0$处有二阶零点，那里正是$\wp$的极点所在；它在$\wp - e_1$的二阶零点$\frac{\omega_1}{2}$处有二阶极点。因此两边之商是没有零点和极点的椭圆函数，由@thm:ell-liouville-constant知它是常数。在$z = \frac{\omega_2}{2}$处，左边为$e_2 - e_1$，右边为$\frac{(e_1 - e_2)(e_1 - e_3)}{e_3 - e_1} = e_2 - e_1$。所以这个常数是$1$。
:::

::: solution exr:ell-duplication
写出$D = \wp'^2 = 4\wp^3 - g_2 \wp - g_3$和$\wp'' = 6\wp^2 - \frac{g_2}{2}$。然后@eq:ell-duplication给出
$$ \wp(2z) = \frac{\frac14 (6\wp^2 - \frac12 g_2)^2 - 2\wp D}{D} = \frac{9\wp^4 - \frac32 g_2 \wp^2 + \frac{1}{16} g_2^2 - 8\wp^4 + 2 g_2 \wp^2 + 2 g_3 \wp}{D} , $$
这就是所给的公式。右边在$0$处有一个二阶极点，其行为类似于$\wp/4$，并在每个半周期处有一个二阶极点，因为在这些位置$D$有二阶零点。因此它的阶数为$2 + 3 \cdot 2 = 8$，如@exr:ell-periods-orders所示。
:::

::: solution exr:ell-agm-quadratic
@eq:ell-agm-quadratic中的第一个等式是$\frac{a + b}{2} - \sqrt{ab} = \frac12 (\sqrt a - \sqrt b)^2$，第二个是$(\sqrt a - \sqrt b)(\sqrt a + \sqrt b) = a - b$。由于$b_n \ge b$，所以 $(\sqrt{a_n} + \sqrt{b_n})^2 \ge 4b$，这就给出了上界。取 $b = 1$ 和 $d_n = a_n - b_n$，数 $\epsilon_n = d_n/8$ 满足 $\epsilon_{n+1} \le \epsilon_n^2$。因此 $\epsilon_n \le \epsilon_0^{2^n}$，其中 $\epsilon_0 = \frac{\sqrt2 - 1}{8} \approx 0.0518 \approx 10^{-1.286}$。由于 $M$ 在 $[b_n, a_n]$ 内，$a_n$ 的误差至多为 $d_n \le 8 \cdot 10^{-1.286 \cdot 2^n}$。当 $n = 7$ 时，这个值小于 $10^{-160}$，所以 $7$ 步可得到 $100$ 位数字，前提是计算中保留了足够多的位数。
:::

::: solution exr:ell-pendulum-90
取$a_0 = 1$，$b_0 = 0.7071068$：$a_1 = 0.8535534$，$b_1 = 0.8408964$；$a_2 = 0.8472249$，$b_2 = 0.8472013$；$a_3 = 0.8472131$，$b_3 = 0.8472131$。所以 $M(1, \frac{1}{\sqrt2}) = 0.847213$，由 @eq:ell-k-agm 得到 $K(\frac{1}{\sqrt 2}) = \frac{\pi}{2 \cdot 0.847213} = 1.854075$。比值为 $T/T_0 = \frac{2}{\pi} K = \frac{1}{M} = 1.180341$，如@fig:ell-pendulum所示。当 $L = 1$ 米时，$\sqrt{L/g} = 0.319275$ 秒，所以 $T_0 = 2.0061$ 秒，$T = 4 \cdot 0.319275 \cdot 1.854075 = 2.3678$ 秒。
:::

::: solution exr:ell-g8
用$c_n = (2n + 1) G_{2n+2}$写出$\wp = z^{-2} + \sum_{n \ge 1} c_n z^{2n}$。精确到 $z^4$，
$$ \wp'' = 6 z^{-4} + 2 c_1 + 12 c_2 z^2 + 30 c_3 z^4 , \qquad \wp^2 = z^{-4} + 2 c_1 + 2 c_2 z^2 + (2 c_3 + c_1^2) z^4 . $$
比较@eq:ell-wp-second中 $z^4$ 的系数，得到 $30 c_3 = 12 c_3 + 6 c_1^2$，所以 $c_3 = \frac13 c_1^2$。即 $7 G_8 = 3 G_4^2$，或 $G_8 = \frac37 G_4^2$。一般地，对 $n \ge 3$，$z^{2n - 2}$ 的系数给出
$$ (2n(2n - 1) - 12) \, c_n = 6 \sum_{i + j = n - 1, \ i, j \ge 1} c_i c_j . $$
左边的因式是正的，右边只含 $c_i$，其中 $i \le n - 2$。由归纳法，每个 $c_n$ 都是关于 $c_1 = 3G_4$ 和 $c_2 = 5G_6$ 的多项式，系数为有理数。
:::

::: solution exr:ell-j-real
(a) $G_k(\bar\Lambda) = \sum \bar\omega^{-k} = \overline{G_k(\Lambda)}$，且 $g_2$、$g_3$ 分别是 $G_4$、$G_6$ 的实数倍。(b) 当 $\tau = iy$ 时，$\bar\tau = -\tau$。当 $\tau = \pm \frac12 + iy$ 时，$\bar\tau = \pm 1 - \tau$。两种情形下都有 $\bar\tau \in \Lambda_\tau$，所以 $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\bar\tau = \Lambda_\tau$。当 $|\tau| = 1$ 时，$\bar\tau = \tau^{-1}$，且 $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau^{-1} = \tau^{-1}(\mathbb{Z}\tau + \mathbb{Z}) = \tau^{-1} \Lambda_\tau$。(c) 由(a)，$j(\bar\Lambda) = \overline{j(\Lambda)}$。由(b)及 $j$ 的缩放不变性，这些情形下都有 $j(\bar\Lambda_\tau) = j(\Lambda_\tau)$。所以 $j(\tau)$ 是实数。
:::

::: solution exr:ell-legendre
(a) 这一项是 $\frac{z^2}{\omega^2 (z - \omega)}$，当 $|\omega| \ge 2|z|$ 时其模至多为 $\frac{2|z|^2}{|\omega|^3}$。由 @prop:ell-lattice-sum（取 $s = 3$），级数在 $\mathbb{C} \setminus \Lambda$ 上内闭一致收敛；由 @thm:cif-weierstrass 可以逐项求导：$\zeta'(z) = -z^{-2} - \sum (\frac{1}{(z - \omega)^2} - \frac{1}{\omega^2}) = -\wp(z)$。(b) $\zeta(z + \omega_k) - \zeta(z)$ 的导数是 $-\wp(z + \omega_k) + \wp(z) = 0$，且 $\mathbb{C} \setminus \Lambda$ 是连通的。(c) 取顶点为 $a$、$a + \omega_1$、$a + \omega_1 + \omega_2$、$a + \omega_2$ 的平行四边形，内部有一个格点，边界上没有格点。函数 $\zeta$ 在每个格点处有单极点，留数为 $1$，所以积分为 $2\pi i$。按@lem:ell-opposite-sides的方法配对两条对边，得到
$$ \int_a^{a + \omega_1} (\zeta(z) - \zeta(z + \omega_2)) \, dz + \int_a^{a + \omega_2} (\zeta(z + \omega_1) - \zeta(z)) \, dz = -\eta_2 \omega_1 + \eta_1 \omega_2 . $$
(d) 若 $F$ 是椭圆型且 $F' = \wp$，则 $\zeta + F$ 是常数。于是 $\zeta$ 是椭圆型且 $\eta_1 = \eta_2 = 0$，这与(c)矛盾。
:::

::: solution exr:ell-period-group
有界集合只含 $G$ 的有限多个点。否则这些点有聚点，附近点之差是 $G \setminus \{ 0 \}$ 中任意接近 $0$ 的元素，于是 $G$ 在 $0$ 处不离散。所以提示中的最小模存在。若 $t\omega_1 \in G$ 且 $t \notin \mathbb{Z}$，则 $(t - \lfloor t \rfloor)\omega_1$ 是模更小的元素。所以 $G \cap \mathbb{R}\omega_1 = \mathbb{Z}\omega_1$；若 $G \subseteq \mathbb{R}\omega_1$，则证毕。

否则取提示中的 $\omega_2$ 和 $g \in G$。把 $g = x\omega_1 + y\omega_2$ 写成 $x, y$ 为实数的形式，并令 $g' = s\omega_1 + t\omega_2$，其中 $s = x - \lfloor x \rfloor$、$t = y - \lfloor y \rfloor$。则 $g' \in G$。假设 $t > 0$。若 $s + t \le 1$，则 $|g'| < s|\omega_1| + t|\omega_2| \le (s + t)|\omega_2| \le |\omega_2|$。第一个不等式是严格的，因为 $\omega_1$ 和 $\omega_2$ 方向不同，且 $s > 0$；若 $s = 0$，则 $|g'| = t|\omega_2| < |\omega_2|$。这与 $\omega_2$ 的选择矛盾，因为 $g' \notin \mathbb{R}\omega_1$。若 $s + t > 1$，对 $\omega_1 + \omega_2 - g'$ 作同样的论证。所以 $t = 0$，进而 $g' \in \mathbb{Z}\omega_1$ 和 $s = 0$，于是 $g \in \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$。
:::

::: solution exr:ell-rectangle
由于$\bar\Lambda = \Lambda$，$\wp(\bar z) = \overline{\wp(z)}$。由偶性和周期性，$\wp$在直线$\operatorname{Re} z \in \frac{\omega_1}{2}\mathbb{Z}$和$\operatorname{Im} z \in \frac{|\omega_2|}{2}\mathbb{Z}$上取实值。例如$\overline{\wp(\frac{\omega_1}{2} + it)} = \wp(\frac{\omega_1}{2} - it) = \wp(-\frac{\omega_1}{2} + it) = \wp(\frac{\omega_1}{2} + it)$。四个开矩形$R$、$-R$、$\bar R$、$-\bar R$位于以$\pm\frac{\omega_1}{2} \pm \frac{\omega_2}{2}$为顶点的开平行四边形内，其中任意两点不模格合同。

若$\wp(z) = x$对某些$z \in R$为实数，则$z, -z, \bar z, -\bar z$将是阶为$2$的函数$\wp - x$的四个零点，这是不可能的。因此$\wp(R)$是一个没有实数点的连通集，且位于某一半平面内。对于$z = \epsilon e^{i\theta}$满足$0 < \theta < \frac{\pi}{2}$且$\epsilon$较小时，$\wp(z) = \epsilon^{-2} e^{-2i\theta} + O(\epsilon^2)$具有负的虚部，故$\wp(R)$位于下半平面，而$\wp(\bar R)$与$\wp(-\bar R)$位于上半平面。

设$\operatorname{Im} w < 0$。则$\wp - w$在基本平行四边形内恰好有两个零点$z_0$和$-z_0$，且它们不在$\wp$取实值的直线上。因此它们位于$R \cup (-R)$内，且恰有一个位于$R$。故$\wp$将$R$一一映射到下半平面。逆映射将下半平面映射到一个矩形，与@alg:conf-schwarz-christoffel的施瓦茨-克里斯托费尔映射一样，四个顶点分别映到$\infty, e_1, e_2, e_3$。
:::

::: solution exr:ell-group-law
（a）设$w \equiv z$，其中$z$不是半周期，因此$\wp'(z) \ne 0$。在$\Phi(z)$处的切线斜率为$m = \frac{12 \wp(z)^2 - g_2}{2\wp'(z)} = \frac{\wp''(z)}{\wp'(z)}$。则$f(u) = \wp'(u) - m\wp(u) - b$满足$f(z) = 0$和$f'(z) = \wp''(z) - m\wp'(z) = 0$，在$z$处有二重零点。由@thm:ell-abel可知其第三个零点为$-2z$，故切线与曲线再次交于$\Phi(-2z)$，且$\Phi(z) + \Phi(z) = \Phi(2z)$。若$z$是半周期，则切线竖直，$\Phi(z) + \Phi(z) = O = \Phi(2z)$。若$w \equiv -z$，则$\Phi(w)$是$\Phi(z)$的反射，其和为$O = \Phi(0)$。若$w \equiv 0$，则$\Phi(z) + O = \Phi(z)$，因为过$\Phi(z)$的竖直线与曲线再次交于其反射点。

(b) 由 (a) 和@thm:ell-addition，得$P + Q = \Phi(\Phi^{-1}(P) + \Phi^{-1}(Q))$对所有$P, Q \in E$成立，其中$\Phi$是@prop:ell-torus-curve的双射。因此，$E$上的加法是由$\Phi$搬运过来的$\mathbb{C}/\Lambda$的群运算。它满足结合律和交换律，$O$是单位元，$(x, -y)$是$(x, y)$的负元。

(c) 使用$x_3 = \frac{m^2}{4} - x_1 - x_2$，以及$y$对应的直线。对$P + P$：$m = \frac{12 \cdot 0 - 4}{2 \cdot 2} = -1$，所以$x = \frac14$，直线$y = 2 - x$给出$y = \frac74$。因此$P + P = (\frac14, -\frac74)$。再加上$Q$：$m = \frac{2 + 7/4}{1 - 1/4} = 5$，$x = \frac{25}{4} - \frac14 - 1 = 5$，该直线给出$y = 22$，所以$(P + P) + Q = (5, -22)$。另一方面，由@chk:ell-curves得$P + Q = (-1, -2)$。再加上$P$：$m = \frac{2 + 2}{0 + 1} = 4$，$x = 4 - 0 + 1 = 5$，直线$y = 4x + 2$给出$y = 22$，于是$P + (P + Q) = (5, -22)$。确实$4 \cdot 125 - 20 + 4 = 484 = 22^2$。
:::

::: solution exr:ell-lemniscate
（a）和（b）。从正方形格$\Lambda_i$开始。由@chk:ell-differential-equation和@eq:ell-half-period，其不变量为$g_2 = 4 e_1^2$、$g_3 = 0$，且$e_1 = \varpi^2$，其中$\varpi = \pi/M(\sqrt2, 1)$如@sec:ell-integrals所示。由@eq:ell-scaling，格$\Lambda = \varpi \Lambda_i = \mathbb{Z}\varpi + \mathbb{Z} i\varpi$具有$g_2 = 4$、$g_3 = 0$，以及$e_1 = 1$、$e_2 = 0$、$e_3 = -1$。它是矩形的，且$\omega_1 = \varpi$。现在将$t = s^{-1/2}$代入弧长：
$$ \int_0^r \frac{dt}{\sqrt{1 - t^4}} = \int_{1/r^2}^{\infty} \frac{ds}{2\sqrt{s^3 - s}} = \int_{1/r^2}^{\infty} \frac{ds}{\sqrt{4 s^3 - 4 s}} . $$
由@eq:ell-inversion，对$0 < u \le \frac{\varpi}{2}$，右边等于$u$当且仅当$\wp(u) = 1/r^2$。因此$\operatorname{sl}(u)^2 = 1/\wp(u)$。在$r = 1$处，这也给出$\frac{\varpi}{2} = \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$，即半周期。

(c) 设$q = \wp(\frac{\varpi}{4})$。由@exr:ell-duplication及$g_2 = 4$与$g_3 = 0$，得$1 = e_1 = \wp(\frac{\varpi}{2}) = \frac{(q^2 + 1)^2}{4q(q^2 - 1)}$。因此$q^4 - 4q^3 + 2q^2 + 4q + 1 = (q^2 - 2q - 1)^2 = 0$，且$q = 1 \pm \sqrt2$。由于$\wp > e_1 = 1$在$(0, \frac{\varpi}{2})$上，故$q = 1 + \sqrt 2$和$\operatorname{sl}(\frac{\varpi}{4})^2 = \frac{1}{1 + \sqrt2} = \sqrt2 - 1$。数$\sqrt{\sqrt2 - 1}$由$1$经开平方得到，因此可用直尺和圆规作出。阿贝尔证明，双纽线可分成$n$等弧，其$n$与圆相同 [@abel1827b]。
:::

::: solution exr:ell-wp-compute
程序在$z = 0.3 + 0.2i$和$n = 200$处给出$\wp(z) \approx 2.962327 - 6.241745 i$，其上界为$9.6 \cdot 10^{-5}$；在$\wp'(z) \approx 10.58319 + 47.06282 i$处给出$7.1 \cdot 10^{-4}$，其上界为$g_2 \approx 104.8414 + 17.9890 i$和$g_3 \approx 399.1063 - 79.6318 i$。残差$|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$为$0.024$、$0.0061$、$0.0015$和$0.00039$，对应于$n = 25, 50, 100, 200$。当$n$加倍时，残差下降一个因子$4$，如同$n^{-2}$，这即是误差上界的增长速率。在半周期$\frac12$、$\frac{1.4 + 1.1i}{2}$和$\frac{0.4 + 1.1i}{2}$处，$n = 200$的值分别为$|\wp'|$、$2.0 \cdot 10^{-5}$、$3.6 \cdot 10^{-5}$和$2.3 \cdot 10^{-5}$，均处于上界$1.0 \cdot 10^{-3}$、$1.8 \cdot 10^{-3}$和$1.2 \cdot 10^{-3}$之内。
:::

::: solution exr:ell-lean
偶性即`PeriodPair.weierstrassP_neg`。对于半周期，$\wp'$是奇函数且有周期$\omega_1$，所以$\wp'(\frac{\omega_1}{2}) = \wp'(-\frac{\omega_1}{2} + \omega_1) = \wp'(-\frac{\omega_1}{2}) = -\wp'(\frac{\omega_1}{2})$。以下证明已用 Mathlib 验证。

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

open PeriodPair

example (L : PeriodPair) (z : ℂ) : L.weierstrassP (-z) = L.weierstrassP z :=
  L.weierstrassP_neg z

example (L : PeriodPair) : L.derivWeierstrassP (L.ω₁ / 2) = 0 := by
  have h1 := L.derivWeierstrassP_neg (L.ω₁ / 2)
  have h2 := L.derivWeierstrassP_add_coe (-(L.ω₁ / 2)) ⟨L.ω₁, L.ω₁_mem_lattice⟩
  have h3 : -(L.ω₁ / 2) + ((⟨L.ω₁, L.ω₁_mem_lattice⟩ : L.lattice) : ℂ) = L.ω₁ / 2 := by
    show -(L.ω₁ / 2) + L.ω₁ = L.ω₁ / 2
    ring
  rw [h3, h1] at h2
  linear_combination h2 / 2
```
:::
