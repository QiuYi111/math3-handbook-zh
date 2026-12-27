---
title: 答案与解法
---

## 自我检测

::: answer chk:hilb-examples
1. $\lVert x \rVert^2 = \sum_{k \ge 1} 4^{-k} = \frac13$，所以 $\lVert x \rVert = \frac{1}{\sqrt3}$。而且 $\langle x, y \rangle = \overline{x_1} \cdot 1 = \frac12$。
2. $f' = 1$在$(0, \frac12)$上，且$f' = -1$在$(\frac12, 1)$上，因此$\lVert f \rVert^2 = 1$。该界给出$|f(\frac12)| \le \sqrt{\frac14} \cdot 1 = \frac12$，以及$f(\frac12) = \frac12$，所以取等号。事实上$f = 2 G_{1/2}$满足$G_{1/2}$的@ex:hilb-green。
3. $f(1) = 1 \ne 0$.
:::

::: answer chk:hilb-parallelogram
1. $x + y = (4, 1)$和$x - y = (-2, 3)$，所以左边是$17 + 13 = 30$。右边是$2 (5 + 10) = 30$。
2. $\langle x, y \rangle = \frac14 (25 - 9) = 4$.
3. 不，它的单位球是正方形。配对$e_1, e_2$在法则中给出$1 + 1$对$2 + 2$，因此由@thm:hilb-jordan-von-neumann可知，范数来自一个内积。
:::

::: answer chk:hilb-projection
1. 各坐标的平均值是$\frac13$，因此$P x = (\frac23, -\frac13, -\frac13)$，$x - P x = (\frac13, \frac13, \frac13)$。距离是$\frac{1}{\sqrt3}$。
2. $P f = \mathbf{1}_{(1/2, 1]}$，距离是$\lVert \mathbf{1}_{[0, 1/2]} \rVert = \frac{1}{\sqrt2}$。
3. 不。由@prop:hilb-perp-perp可知，$M$是稠密的，但不一定闭合。子空间$D$属于@ex:hilb-l2-hyperplanes，具有$D^\perp = \{0\}$和$D \ne \ell^2$。若$M$是闭合的，则$M = \overline M = H$。
:::

::: answer chk:hilb-riesz
1. $y = (2, -1, 2)$，且$\lVert f \rVert = \lVert y \rVert = 3$。
2. $y = (1, 1 - i)$，因为$\langle y, z \rangle = z_1 + \overline{(1 - i)} z_2$。而且$\lVert f \rVert = \sqrt{1 + 2} = \sqrt3$。
3. $\lVert \delta_{1/3} \rVert = \sqrt{\frac13 \cdot \frac23} = \frac{\sqrt2}{3} \approx 0.471$。由柯西–施瓦茨不等式的等号情形，最优的$f$是$G_{1/3} / \lVert G_{1/3} \rVert = \frac{3}{\sqrt2} G_{1/3}$，并有$f(\frac13) = \frac{\sqrt2}{3}$。
:::

::: answer chk:hilb-orthonormal
1. 第一个收敛，因为$\sum 1/k^2 < \infty$（@lem:hilb-series）。第二个不收敛，因为$\sum 1/k = \infty$。
2. $a_1 = \frac32 \int_{-1}^{1} x e^x \, dx = \frac32 \cdot \frac2e = \frac3e \approx 1.104$.
3. 由关于$x - y$的帕塞瓦尔恒等式，得$\lVert x - y \rVert^2 = \sum_k |c_k - d_k|^2$。
:::

::: answer chk:hilb-fourier
1. $c_0 = \frac12$，而对于$n \ne 0$，有$c_n = \frac{1}{2\pi} \int_0^\pi e^{-i n x} \, dx = \frac{1 - (-1)^n}{2 \pi i n}$。这个值在$n$为偶数时是$0$，在$n$为奇数时是$\frac{1}{\pi i n}$。帕塞瓦尔恒等式给出$\frac12 = \frac14 + 2 \sum_{n \text{ odd}, \, n > 0} \frac{1}{\pi^2 n^2}$，因此和为$\frac{\pi^2}{8}$。
2. $\langle 1, f \rangle = \frac14$，$\langle \psi_{0,0}, f \rangle = \frac14$，$\langle \psi_{1,0}, f \rangle = \sqrt2 \cdot \frac14$，其余系数全为$0$，因为$f$属于$V_2$。帕塞瓦尔恒等式：$\frac{1}{16} + \frac{1}{16} + \frac{2}{16} = \frac14 = \lVert f \rVert^2$。
3. $L^2$中的收敛看不到单个点，因为单点的测度为$0$。它不提供关于$S_N(\pi)$的任何信息。
:::

::: answer chk:hilb-lax-milgram
1. $a(u, u) = \lVert u \rVert^2 + 2 \int u' u + \int u^2 = \lVert u \rVert^2 + \int u^2$，因为$\int u' u = 0$。所以它具有强制性（强单调），系数为$\alpha = 1$；它是有界的，常数为$C = 1 + \frac{2}{\sqrt6} + \frac16$。它不是对称的：取$u = \sin \pi x$和$v = \sin 2 \pi x$，得$a(u, v) - a(v, u) = 2 \int (u' v - v' u) = \frac{16}{3}$。
2. 对所有$v \in H_0^1$，有$\int_0^1 u' v' = \int_0^1 v$。这个形式就是内积，因此$\alpha = C = 1$。弱解是$u = \frac12 x (1 - x)$，见@sec:hilb-riesz。
3. 用$h = \frac12$、$a(\varphi_1, \varphi_1) = 4$和$\ell(\varphi_1) = \frac12$，可得$c_1 = \frac18$。这正是$u(\frac12) = \frac18$。
:::

## 习题

::: solution exr:hilb-dist-x2
1. 这些常数是$1$和$\lVert 1 \rVert = 1$的倍数，因此投影为$\langle 1, x^2 \rangle = \frac13$。距离的平方是$\lVert x^2 \rVert^2 - \frac19 = \frac15 - \frac19 = \frac{4}{45}$，所以距离是$\frac{2}{3 \sqrt 5} \approx 0.298$。
2. 在$[0, 1]$上，$1, x$的 Gram 矩阵是$\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1/3 \end{pmatrix}$，且$b = (\int x^2, \int x^3) = (\frac13, \frac14)$。方程$a + \frac12 b = \frac13$和$\frac12 a + \frac13 b = \frac14$给出$b = 1$和$a = -\frac16$。因此投影是$x - \frac16$。误差是$\int x^4 - \langle x - \frac16, x^2 \rangle = \frac15 - (\frac14 - \frac{1}{18}) = \frac{1}{180}$，所以距离是$\frac{1}{\sqrt{180}} \approx 0.0745$。因此这两条直线把平方误差从$\frac{4}{45}$降到$\frac{1}{180}$。
:::

::: solution exr:hilb-exp-line
这里$b = (\int e^x, \int x e^x) = (e - 1, 1)$。方程$a + \frac12 b = e - 1$和$\frac12 a + \frac13 b = 1$给出$b = 18 - 6 e$和$a = 4 e - 10$。所以$p = (4 e - 10) + (18 - 6 e) x \approx 0.8731 + 1.6903 x$。误差是
$$ \lVert e^x - p \rVert^2 = \int_0^1 e^{2x} - a (e - 1) - b = \frac{e^2 - 1}{2} - (4 e^2 - 20 e + 28) \approx 0.00394 , $$
所以$\lVert e^x - p \rVert \approx 0.0628$。对泰勒多项式，$\int_0^1 (e^x - 1 - x)^2 = \frac{e^2 - 1}{2} - 2 e + \frac73 \approx 0.0913$，因此误差约为$0.302$，几乎是前者的五倍。泰勒多项式在$0$附近表现好，在$1$附近表现差。
:::

::: solution exr:hilb-riesz-x
1. 设 $g(x) = x$。则 $g \in L^2[0, 1]$ 和 $\ell(f) = \int_0^1 \overline{g} f = \langle g, f \rangle$，因为 $g$ 是实数。由 @thm:hilb-riesz-frechet 中的唯一性可知，$g$ 是 $\ell$ 的向量，且 $\lVert \ell \rVert = \lVert g \rVert = \big( \int_0^1 x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt 3} \approx 0.577$。
2. 设 $u = \frac16 (x - x^3)$。则 $u(0) = u(1) = 0$ 和 $u'' = -x$。对于 $v \in H_0^1$，分部积分得 $\langle u, v \rangle = \int u' v' = -\int u'' v = \int x v = \ell(v)$。因此 $u$ 是 $\ell$ 的向量，且
$$ \lVert \ell \rVert^2 = \int_0^1 \frac{(1 - 3x^2)^2}{36} \, dx = \frac{1}{36} \Big( 1 - 2 + \frac95 \Big) = \frac{1}{45} , $$
所以 $\lVert \ell \rVert = \frac{1}{\sqrt{45}} \approx 0.149$。并且 $\int_0^1 (\min(x, t) - x t) t \, dt = \frac{x^3}{3} + \frac{x (1 - x^2)}{2} - \frac{x}{3} = \frac{x - x^3}{6}$。
:::

::: solution exr:hilb-legendre-p3
由于$\langle 1, x^3 \rangle = 0$和$\langle v_2, x^3 \rangle = 0$（奇函数积分），只有$v_1$有贡献：$v_3 = x^3 - \frac{\langle x, x^3 \rangle}{\langle x, x \rangle} x = x^3 - \frac{2/5}{2/3} x = x^3 - \frac35 x$。然后$\lVert v_3 \rVert^2 = \frac27 - \frac65 \cdot \frac25 + \frac{9}{25} \cdot \frac23 = \frac{8}{175}$。由于$v_3(1) = \frac25$，得$P_3 = \frac12 (5 x^3 - 3 x)$。
:::

::: solution exr:hilb-dense-perp
1. 多项式在$L^2[0, 1]$中稠密，这由@prop:hilb-legendre在$[0, 1]$上的证明可知。设$g \in L^2[0, 1]$对所有$n \ge 1$都与$x^n$正交。那么$x g \in L^2[0, 1]$对所有$m \ge 0$都与$x^m$正交，从而与所有多项式正交。由@prop:hilb-perp-perp得$x g = 0$几乎处处成立，所以$g = 0$几乎处处成立。再由@prop:hilb-perp-perp可知，满足$p(0) = 0$的多项式是稠密的。
2. 对每个这样的$p$，$\lVert 1 - p \rVert_\infty \ge |1 - p(0)| = 1$。所以常数$1$在$C[0, 1]$中不属于这些函数的闭包。
:::

::: solution exr:hilb-basel-four
对于$n \ne 0$，两次分部积分得到$\int_{-\pi}^{\pi} x^2 e^{-i n x} \, dx = \frac{2}{i n} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{4 \pi (-1)^n}{n^2}$，因为边界项相互抵消。所以$c_n = \frac{2 (-1)^n}{n^2}$，且$c_0 = \frac{1}{2\pi} \int x^2 = \frac{\pi^2}{3}$。帕塞瓦尔恒等式结合$\lVert x^2 \rVert^2 = \frac{1}{2\pi} \int x^4 = \frac{\pi^4}{5}$得
$$ \frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \sum_{n \ge 1} \frac{1}{n^4} , \qquad \text{so} \qquad \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{8} \Big( \frac15 - \frac19 \Big) = \frac{\pi^4}{90} . $$
:::

::: solution exr:hilb-even-odd
1. 设 $R f(x) = f(-x)$。则 $R$是线性的且保持范数，因此是连续的，且 $E = \{ f : R f = f \}$是闭集。对于 $f \in E$ 和 $g \in O$，$\overline f g$是奇函数，所以 $\langle f, g \rangle = 0$，且 $O \subseteq E^\perp$。反之，设 $g \in E^\perp$，并将 $g = e + o$写成 $e = \frac12 (g + R g) \in E$与 $o = \frac12 (g - R g) \in O$之和。则 $0 = \langle e, g \rangle = \lVert e \rVert^2$，所以 $g = o \in O$。
2. 有$f = \frac12 (f + R f) + \frac12 (f - R f)$，其中第一项在$E$中，第二项在$O = E^\perp$中。由@thm:hilb-decomposition得，$P_E f = \frac12 (f + R f)$。
3. $P_E e^x = \cosh x$，所以距离是 $\lVert \sinh \rVert = \big( \int_{-1}^1 \sinh^2 x \, dx \big)^{1/2} = \big( \frac{\sinh 2}{2} - 1 \big)^{1/2} \approx 0.902$。
:::

::: solution exr:hilb-weak-minus
1. 设 $u = \frac12 x (1 - x)$。则 $u \in H_0^1$ 和 $u' = \frac12 - x$。对于 $v \in H_0^1$，分部积分得 $\int_0^1 u' v' = \big[ (\tfrac12 - x) v \big]_0^1 + \int_0^1 v = \int_0^1 v$，因为 $v(0) = v(1) = 0$。由唯一性可知，$u$ 是弱解，且 $u(\frac12) = \frac18$。
2. 由 @sec:hilb-riesz、$u = K f$，因此为 $u(x) = \int_0^{1/2} (\min(x, t) - x t) \, dt$。对于 $x \le \frac12$，它是 $\frac{x^2}{2} + x (\frac12 - x) - \frac{x}{8} = -\frac{x^2}{2} + \frac{3x}{8}$，而对于 $x \ge \frac12$，则是 $\frac18 - \frac{x}{8} = \frac{1 - x}{8}$。因此为 $u(\frac12) = \frac{1}{16}$。直接验证：$u' = \frac38 - x$ 在 $(0, \frac12)$ 上，$u' = -\frac18$ 在 $(\frac12, 1)$ 上。对每一段进行分部积分得到
$$ \int_0^1 u' v' = \Big( -\frac18 v(\tfrac12) + \int_0^{1/2} v \Big) + \frac18 v(\tfrac12) = \int_0^1 f v . $$
导数$u'$连续，在$\frac12$处的值为$-\frac18$，但$u''$在左侧为$-1$，在右侧为$0$。所以$u$在$\frac12$处没有二阶导数，该问题没有二阶导数连续的解。
:::

::: solution exr:hilb-projection-char
1. 若$y = Q z$，则$Q y = Q^2 z = y$。所以$M = \{ y : Q y = y \}$是连续映射$I - Q$的核，且$M$是闭的。设$x \in H$，写成$x = Q x + (x - Q x)$。这里$Q x \in M$；对$m \in M$，有
$$ \langle m, x - Q x \rangle = \langle Q m, x - Q x \rangle = \langle m, Q x - Q^2 x \rangle = 0 . $$
所以$x - Q x \in M^\perp$，且由@thm:hilb-decomposition中的唯一性得$Q x = P_M x$。
2. $Q^2 (a, b) = Q(a + b, 0) = (a + b, 0)$。由柯西–施瓦茨不等式得$|a + b| \le \sqrt2 \, \lVert (a, b) \rVert$，当且仅当$a = b$时取等号，所以$Q$的范数为$\sqrt2$。由@prop:hilb-projection-operator可知，正交投影的范数为$1$。另外，$\langle Q e_2, e_1 \rangle = 1$且$\langle e_2, Q e_1 \rangle = 0$。因此，仅由$Q^2 = Q$还不够。
:::

::: solution exr:hilb-perp-perp
每个$u \in M$都与$M^\perp$中的每个向量正交，因此$M \subseteq (M^\perp)^\perp$。右侧是闭集，所以$\overline M \subseteq (M^\perp)^\perp$。闭包$N = \overline M$是闭子空间；又因为$z \mapsto \langle z, x \rangle$是连续的，所以$N^\perp = M^\perp$。取$x \in (M^\perp)^\perp$，并写成$x = P_N x + z$，其中$z \in N^\perp = M^\perp$。则$\langle z, x \rangle = 0$且$\langle z, P_N x \rangle = 0$，所以$\lVert z \rVert^2 = \langle z, x - P_N x \rangle = 0$。因此$x = P_N x \in N$。

如果$M$是稠密的，则$\overline M = H$，且$M^\perp = H^\perp = \{0\}$。如果$M^\perp = \{0\}$，则$\overline M = \{0\}^\perp = H$。
:::

::: solution exr:hilb-galerkin-two
取$h = \frac13$，$d = 6 + \frac29 = \frac{56}{9}$且$e = -3 + \frac{1}{18} = -\frac{53}{18}$，并有$b_1 = b_2 = \frac13$。由对称性，$c_1 = c_2 = c$；由$(d + e) c = \frac13$得$\frac{59}{18} c = \frac13$，故$c = \frac{6}{59} \approx 0.101695$。节点处的误差约为$8.6 \cdot 10^{-4}$，而在$\frac12$处，单个帽子函数的误差为$2.2 \cdot 10^{-3}$。
:::

::: solution exr:hilb-cosine
1. $\int_0^1 2 \cos n \pi x \cos m \pi x \, dx = \int_0^1 (\cos (n - m) \pi x + \cos (n + m) \pi x) \, dx$，这是$1$对$n = m \ge 1$，以及$0$对$n \ne m$。并且$\int_0^1 \sqrt2 \cos n \pi x \, dx = 0$。因此该系统是正交归一的。设$f$与所有其函数正交，且设$F$为$f$在$[-1, 1]$上的偶延拓。则$\int_{-1}^1 F \cos n \pi x = 2 \int_0^1 f \cos n \pi x = 0$对$n \ge 0$成立，且$\int_{-1}^1 F \sin n \pi x = 0$，因为被积函数是奇函数。设$G(t) = F(t / \pi)$在$[-\pi, \pi]$上成立。则$G$与$\cos n t$和$\sin n t$正交，因而与每一个$e^{i n t}$正交。由@thm:hilb-trig-complete知，$G = 0$几乎处处成立，所以$f = 0$。
2. 正交性是对$\cos (n - m) \pi x - \cos (n + m) \pi x$作同样的计算。为证完备性，取$f$的奇延拓：由假设，它与正弦函数正交；又因为被积函数是奇函数，它与余弦函数和常数函数也正交。
:::

::: solution exr:hilb-separable-converse
1. 正交归一族中两个向量之间的距离为$\sqrt2$。因此，以它们为球心、以$\frac{\sqrt2}{2}$为半径的开球彼此不相交。可数稠密集$D$与每个球都相交。在每个球中取$D$中的一个点，就得到从该族到$D$的一一映射，所以该族是可数的。
2. $s_n' = \sqrt2 \cos n \pi x$，所以由@exr:hilb-cosine得$\langle s_n, s_m \rangle = \int_0^1 2 \cos n \pi x \cos m \pi x = \delta_{nm}$。设$f \in H_0^1$满足$\langle s_n, f \rangle = 0$对所有$n$成立。则对$n \ge 1$，$f'$与$\cos n \pi x$正交，且$\int_0^1 f' = f(1) - f(0) = 0$。因此$f'$与@exr:hilb-cosine这个完备系正交，且$f' = 0$。于是$f(x) = \int_0^x f' = 0$。
:::

::: solution exr:hilb-lax-milgram-second
1. 设$u \in H_0^1$，并令$c_n = \langle s_n, u \rangle$。由@thm:hilb-parseval得$u = \sum c_n s_n$在$H_0^1$中成立，且$\lVert u \rVert^2 = \sum c_n^2$。由@prop:hilb-h01的第2部分，该级数也在$L^2$中收敛。在$L^2$中，$s_n$彼此正交，且$\int s_n^2 = \frac{1}{n^2 \pi^2}$。所以
$$ \int_0^1 u^2 = \sum_n \frac{c_n^2}{n^2 \pi^2} \le \frac{1}{\pi^2} \sum_n c_n^2 = \frac{\lVert u \rVert^2}{\pi^2} , $$
当且仅当$c_n = 0$对所有$n \ge 2$成立时取等号，这与$u = \sin \pi x$的情形相同。
2. 由第1部分，$|\int u v| \le \pi^{-2} \lVert u \rVert \lVert v \rVert$，所以$a_c$有界，且$C = 1 + |c| / \pi^2$。当$0 \le c < \pi^2$时，$a_c(u, u) = \lVert u \rVert^2 - c \int u^2 \ge (1 - c / \pi^2) \lVert u \rVert^2$。当$c < 0$时，$a_c(u, u) \ge \lVert u \rVert^2$。所以$a_c$是强制的。泛函$v \mapsto \int f v$有界，如@ex:hilb-lax-milgram-one所示，而@thm:hilb-lax-milgram恰好给出一个弱解。
:::

::: solution exr:hilb-lax-milgram-proof
第一步：对于固定的 $u$，映射 $v \mapsto a(u, v)$是线性的且有界，其范数至多为 $C \lVert u \rVert$。由 @thm:hilb-riesz-frechet可知，存在唯一的向量 $A u \in H$，使得对所有 $v$都有 $a(u, v) = \langle A u, v \rangle$，且满足 $\lVert A u \rVert \le C \lVert u \rVert$。由唯一性可知，$A$是线性的。同样地，设 $w$为 $\ell$的向量，那么 $\ell(v) = \langle w, v \rangle$且 $\lVert w \rVert = \lVert \ell \rVert$。方程 $a(u, v) = \ell(v)$对所有 $v$成立，意味着 $A u = w$。

步骤2：固定$\rho > 0$，令$T u = u - \rho (A u - w)$。则$T u = u$当且仅当$A u = w$。

步骤3：设$u, u' \in H$，且$z = u - u'$。则$T u - T u' = z - \rho A z$，并且
$$ \lVert z - \rho A z \rVert^2 = \lVert z \rVert^2 - 2 \rho \, a(z, z) + \rho^2 \lVert A z \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert z \rVert^2 . $$
取$\rho = \alpha / C^2$。则该因子为$1 - \alpha^2 / C^2$，它属于$[0, 1)$，因为由$\alpha \lVert u \rVert^2 \le a(u, u) \le C \lVert u \rVert^2$有$\alpha \le C$。所以$T$是完备空间$H$上的压缩映射，由@thm:cmap-banach知它恰有一个不动点。

为得到这个界，有$\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$。
:::

::: solution exr:hilb-separable
设$H$有可数稠密子集$d_1, d_2, \ldots$。对每个$d_k$，若它是$d_1, \dots, d_{k-1}$的线性组合，就删去它。剩下的是有限或无限个线性无关的向量，它与删去前的张成空间相同，因此其张成空间稠密。施密特正交化过程把它变成可数的完备正交归一系，如@prop:hilb-zorn之后所示。

反过来，设$(e_k)$是可数的完备正交系。设$D$为有限组合$\sum_{k \le n} c_k e_k$，其中$c_k$属于$\mathbb{Q}$，或属于$\mathbb{Q} + i \mathbb{Q}$对于$\mathbb{K} = \mathbb{C}$。则$D$是可数的。设$x \in H$和$\varepsilon > 0$。由@thm:hilb-parseval可知存在一个$n$，满足$\lVert x - \sum_{k \le n} \langle e_k, x \rangle e_k \rVert < \varepsilon$。将每个$\langle e_k, x \rangle$替换为一个有理数$c_k$，且满足$|c_k - \langle e_k, x \rangle| < \varepsilon / n$。这会使和的变化小于$\varepsilon$。因此$D$是稠密的。

为证最后一个结论，设$n$为$e_k$的个数，可能有限，也可能无限。映射$x \mapsto (\langle e_k, x \rangle)_k$是从$H$到$\mathbb{K}^n$（当有限时）或到$\ell^2$的酉映射，正如我们在@thm:hilb-parseval之后所证明的。
:::

::: solution exr:hilb-trig-complete
当$m \ne n$时，$\langle e_m, e_n \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (n - m) x} \, dx = 0$，因为$e^{i (n - m) x}$有周期为$2 \pi$的原函数。并且$\langle e_n, e_n \rangle = 1$。

由@prop:hilb-perp-perp可知，只需证明三角多项式$\sum_{|n| \le N} a_n e_n$是稠密的。设$f \in L^2[-\pi, \pi]$和$\varepsilon > 0$。

1. 用$0$将$f$延拓到$\mathbb{R}$。由@thm:lsp-dense，存在$\mathbb{R}$上紧支撑的连续函数$g$，使得$\lVert f - g \rVert < \varepsilon$在$L^2[-\pi, \pi]$中成立。
2. 设$0 < \delta < \pi$，并设$\varphi$是$[-\pi, \pi]$上的连续函数：它在$[-\pi + \delta, \pi - \delta]$上取$1$，在$\pm \pi$处取$0$，两端之间是线性的。则$|g - \varphi g| \le \sup |g|$在长度为$\delta$的两个区间上成立，其他地方为$0$。所以当$\delta$很小时，$\lVert g - \varphi g \rVert^2 \le \frac{\delta}{\pi} (\sup |g|)^2 < \varepsilon^2$。
3. 函数$h = \varphi g$连续，且$h(-\pi) = h(\pi) = 0$，因此可延拓为$\mathbb{R}$上周期为$2\pi$的连续函数。由@cor:sw-trigonometric，存在三角多项式$T$，使得在$[-\pi, \pi]$上有$|h - T| < \varepsilon$，所以$\lVert h - T \rVert \le \varepsilon$。

合起来可得$\lVert f - T \rVert < 3 \varepsilon$。
:::

::: solution exr:hilb-haar-complete
记$I_m = [m 2^{-n}, (m + 1) 2^{-n})$，其中$0 \le m < 2^n$。空间$V_n$的维数为$2^n$。函数$1$和$\psi_{j,k}$在$j < n$时属于$V_n$，它们正交归一，共有$1 + (1 + 2 + \dots + 2^{n - 1}) = 2^n$个。所以它们张成$V_n$。令$A f$等于$f$在每个$I_m$上的平均值。则$A f \in V_n$，并且$f - A f$在每个$I_m$上的积分为$0$，所以它与$V_n$正交。由@thm:hilb-decomposition得$A f = P_{V_n} f$。

由@thm:lsp-dense可知，阶梯函数在$L^2[0, 1]$中是稠密的。每个阶梯函数都是若干个指示函数$\mathbf{1}_{[a, b)}$的有限组合。将$a$和$b$移动到最近的点$m 2^{-n}$。指示函数在测度至多为$2^{-n}$的集合上发生变化，因此它在$L^2$中到$V_n$的距离至多为$2^{-n/2}$。所以$V_n$的并集是稠密的，哈尔系是完备的。
:::

::: solution exr:hilb-haar-step
1. $P_{V_n} f$等于$f$在每个长度为$h = 2^{-n}$的区间$I$上的平均值。在$[0, a)$内或$[a, 1]$内的区间上，它等于$f$。最多有一个区间$I$在其内部包含$a$。若在$I$的一部分$t h$上有$f = 1$，则在$I$上有$P_{V_n} f = t$，且在$I$上的误差为$h (t (1 - t)^2 + (1 - t) t^2) = h t (1 - t) \le \frac h4$。
2. 若$a = m / 2^n$，则$f \in V_n$，它与$\psi_{j,k}$（其中$j \ge n$）正交。若只有有限多个系数非零，则对某个$N$，$f \in V_N$成立，所以$f$在第$N$层的区间上为常数，且$a$是点$m / 2^N$。对于$a = \frac13$，只有包含$\frac13$的第$j$层区间给出非零系数。$\frac13$的二进制数字为$0.0101\ldots$，所以$\frac13$距这个区间一端的距离为$\frac{h}{3}$，其中$h = 2^{-j}$。对于每个$j$，系数为$2^{j/2} \cdot \frac h3 = \frac{2^{-j/2}}{3}$。帕塞瓦尔等式检验： $\frac19 + \sum_j \frac{2^{-j}}{9} = \frac13 = \lVert f \rVert^2$。
:::

::: solution exr:hilb-hilbert-forms
1. 修正 $j$ 和 $n$。取 $x = e_j$ 和 $y_k = b_{jk}$ 作为 $k \le n$，$y_k = 0$ 作为 $k > n$。假设给出 $\sum_{k \le n} b_{jk}^2 \le M \big( \sum_{k \le n} b_{jk}^2 \big)^{1/2}$，因此对每个 $n$ 有 $\big( \sum_{k \le n} b_{jk}^2 \big)^{1/2} \le M$。同样的论证适用于列。
2. 设 $B_n(x, y) = \sum_{j, k \le n} b_{jk} x_j y_k$。它是双线性的，且 $|B_n(x, y)| \le M \lVert x \rVert \lVert y \rVert$。若 $x$ 和 $y$ 的非零项都只有有限多个，则当 $n$ 足够大时，$B_n(x, y)$ 为常数。一般地，设 $\varepsilon > 0$，并把 $x$ 和 $y$ 截断为有限序列 $x'$ 和 $y'$，使 $\lVert x - x' \rVert < \varepsilon$ 和 $\lVert y - y' \rVert < \varepsilon$ 成立。则
$$ |B_n(x, y) - B_n(x', y')| \le |B_n(x - x', y)| + |B_n(x', y - y')| \le M \varepsilon (\lVert y \rVert + \lVert x \rVert) $$
对每个 $n$ 都成立。因此 $(B_n(x, y))$ 是柯西序列，有极限 $B(x, y)$。该极限是双线性的，并仍满足该界。
3. 对于固定的$x$，映射$y \mapsto B(x, y)$是一个有界线性泛函，其范数至多为$M \lVert x \rVert$。由@thm:hilb-riesz-frechet可知，存在唯一的向量$A x$满足$B(x, y) = \langle A x, y \rangle$，且$\lVert A x \rVert \le M \lVert x \rVert$。由唯一性可知，$A$是线性的。则$(A x)_k = \langle A x, e_k \rangle = B(x, e_k) = \lim_n \sum_{j \le n} b_{jk} x_j$成立，且该级数收敛，因为第$k$列位于$\ell^2$中。两个这样的映射在所有$y$上给出相同的$\langle A x, y \rangle$，因此它们相等。希尔伯特本人的例子是$b_{jk} = 1/(j + k - 1)$，其中$M = \pi$成立。这一点更难证明。
:::

::: solution exr:hilb-gram-determinants
1. 设 $p = \sum c_i u_i$ 是 $x$ 在张成空间上的投影，且 $d = x - p$。把 $x$ 换成 $d$，相当于从 Gram 矩阵的最后一列减去第 $i$ 列的 $\sum c_i$ 倍，从最后一行减去第 $i$ 行的 $\sum \overline{c_i}$ 倍。这不改变行列式。$u_1, \dots, u_n, d$ 的 Gram 矩阵形如 $\begin{pmatrix} G & 0 \\ 0 & \lVert d \rVert^2 \end{pmatrix}$，因为 $d \perp u_i$。所以 $\Gamma(u_1, \dots, u_n, x) = \Gamma(u_1, \dots, u_n) \lVert d \rVert^2$。
2. $v_n = u_n - P u_n$，其中$P$投影到$u_1, \dots, u_{n-1}$的张成空间上。因此$\lVert v_n \rVert^2$是第一部分的平方距离，其中$u_n$代替了$x$。
3. $\Gamma(1) = 2$，$\Gamma(1, x) = \det \begin{pmatrix} 2 & 0 \\ 0 & 2/3 \end{pmatrix} = \frac43$，且 $\Gamma(1, x, x^2) = \frac23 \det \begin{pmatrix} 2 & 2/3 \\ 2/3 & 2/5 \end{pmatrix} = \frac23 \cdot \frac{16}{45} = \frac{32}{135}$。所以 $\lVert v_1 \rVert^2 = \frac{4/3}{2} = \frac23$，$\lVert v_2 \rVert^2 = \frac{32/135}{4/3} = \frac{8}{45}$。直接计算得 $\int_{-1}^1 (x^2 - \frac13)^2 = \frac25 - \frac49 + \frac29 = \frac{8}{45}$。
4. 设 $M_n = \operatorname{span}\{u_1, \dots, u_n\}$，并设 $m > n$。则 $p_m - p_n \in M_m$，且 $x - p_m \perp M_m$。所以 $x - p_n = (x - p_m) + (p_m - p_n)$ 是两个正交向量之和，且 $d_n^2 = d_m^2 + \lVert p_m - p_n \rVert^2$。所以 $(d_n^2)$ 递减。它有下界 $0$，因此收敛，且 $(p_n)$ 是柯西序列。其极限 $p$ 位于闭子空间 $M$ 中。对每个 $k$，当 $n \ge k$ 时 $\langle u_k, x - p_n \rangle = 0$，再由连续性得 $\langle u_k, x - p \rangle = 0$。所以 $x - p$ 与所有 $u_k$ 张成的空间正交，再由连续性它与 $M$ 正交。由 @thm:hilb-decomposition 中的唯一性，$p = P_M x$。于是 $d_n \to \lVert x - p \rVert = \operatorname{dist}(x, M)$，且第1部分给出 $d_n^2$ 的公式。
:::

::: solution exr:hilb-legendre-errors
1. `GramSchmidt(10)` 和 `Legendre(10)` 在 `examples/N7/hilbert` 中用精确分数完成这件事。它们给出
$$ P_{10}(x) = \frac{1}{256} \big( 46189 x^{10} - 109395 x^8 + 90090 x^6 - 30030 x^4 + 3465 x^2 - 63 \big) , $$
并且该测试检查首项系数 $\frac{46189}{256}$。各项系数之和为 $256$，所以 $P_{10}(1) = 1$。对偶数 $i$ 取 $\langle x^i, x^8 \rangle = \frac{2}{i + 9}$，则和 $\frac{46189}{19} - \frac{109395}{17} + \frac{90090}{15} - \frac{30030}{13} + \frac{3465}{11} - \frac{63}{9}$ 为 $0$。
2. 由 `Legendre(n)` 和 `Inner`，系数为 $a_n = \frac{2n + 1}{2} \langle P_n, |x| \rangle$，其中 $\langle x^i, |x| \rangle$ 对偶数 $i$ 取 $\frac{2}{i + 2}$。误差为 $\frac23 - \sum_{k \le n} a_k^2 \frac{2}{2k + 1}$。同样的误差也来自 `Best(MonomialGram(n), AbsMoments(n))`，因为 $\frac23 - \sum_i b_i c_i$。结果如下。

| $n$ | $a_n$ | $\lVert \lvert x \rvert - p_n \rVert^2$ | $\lVert \lvert x \rvert - p_n \rVert$ | $n^{3/2}$ 乘误差 |
|---|---|---|---|---|
| 0 | $1/2$ | $1/6$ | $0.4082$ | |
| 2 | $5/8$ | $1/96$ | $0.1021$ | $0.289$ |
| 4 | $-3/16$ | $1/384$ | $0.0510$ | $0.408$ |
| 6 | $13/128$ | $25/24576$ | $0.0319$ | $0.469$ |
| 8 | $-17/256$ | $49/98304$ | $0.0223$ | $0.505$ |
| 10 | $49/1024$ | $147/524288$ | $0.0167$ | $0.530$ |
| 12 | $-75/2048$ | $363/2097152$ | $0.0132$ | $0.547$ |
| 14 | $957/32768$ | $61347/536870912$ | $0.0107$ | $0.560$ |
| 16 | $-1573/65536$ | $511225/6442450944$ | $0.00891$ | $0.570$ |
| 18 | $5291/262144$ | $5909761/103079215104$ | $0.00757$ | $0.578$ |
| 20 | $-9061/524288$ | $17631601/412316860416$ | $0.00654$ | $0.585$ |

$n = 10$ 的误差就是测试中的 $\frac{147}{524288}$。最后一列增长得越来越慢，因此误差大约按 $n^{-3/2}$ 下降。这很慢：$|x|$ 在 $0$ 处的角使系数只按 $n^{-3/2}$ 那样小。
:::

::: solution exr:hilb-lean
Mathlib 将实内积空间的定律表述为 `parallelogram_law_with_norm`，并明确将域 `ℝ`作为参数。

```lean
import Mathlib.Analysis.InnerProductSpace.Basic

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (x y : E) :
    ‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2) :=
  parallelogram_law_with_norm ℝ x y
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
