---
title: 答案与解法
---

## 自我检测

::: answer chk:gexp-opening
1. 第一次转动固定$\mathbf{e}_1$，第二次转动把它送到$-\mathbf{e}_3$。同样，$\mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$和$\mathbf{e}_3 \mapsto -\mathbf{e}_2 \mapsto -\mathbf{e}_2$。向量$(1, 1, -1)$被固定，所以它给出转轴。
2. $\cos\frac{\theta}{2} = 0$，所以$\theta = 180^\circ$。只剩下含$k$的项，所以转轴是$z$轴。
3. 第一次修正项是$\frac{1}{2} \, \mathbf{a} \times \mathbf{b}$。它恰好在$\mathbf{b}$是$\mathbf{a}$的倍数时为零。这时$\mathbf{b}$的两次转动有同一转轴，角度相加。
:::

::: answer chk:gexp-abelian
1. 向量$v_1 = (1, 1)$是最短的，长度为$\sqrt{2}$。$(2, 0)$在垂直于$v_1$的直线上的投影是$(1, -1)$，该群中各向量的投影都是它的倍数。所以$(1, 1)$、$(2, 0)$是一组基。另一组基是$(1, 1)$、$(1, -1)$。
2. 它是$\mathbb{R}^2$。映射$(s, t) \mapsto \operatorname{diag}(e^s, e^t)$是同构。
3. 是的。$\exp(tY) = \exp(sX) \exp(tY) \exp(-sX) = \exp(t \operatorname{Ad}(\exp sX) Y)$对所有$t$成立，得到$\operatorname{Ad}(\exp sX) Y = Y$。在$s = 0$处的导数是$[X, Y] = 0$。
:::

::: answer chk:gexp-derivative
1. 它是$Y$，因为$[X(t), X'(t)] = [X_0 + tY, Y] = 0$。
2. 由$[H, E] = 2E$和$[H, F] = -2F$可知，特征值是$0$、$2$和$-2$。矩阵$\pi(E - F)$的特征值是$\pm i\pi$，所以$\operatorname{ad} \pi(E - F)$的特征值差为$0$和$\pm 2\pi i$。因此$\exp$在该点不是局部微分同胚。
3. 由@eq:gexp-su2可知，若$\sin\frac{\theta}{2} = 0$，则像为一个点，因此对于$\theta = 2\pi k$，当$k = 1, 2, \dots$时成立。
:::

::: answer chk:gexp-bch
1. $X * Y = tE + tF + \frac{t^2}{2} H + \cdots$，因为 $[E, F] = H$。
2. 当向量互相垂直时，$\mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = -|\mathbf{a}|^2 \, \mathbf{b}$。于是$Y$与$[X, [X, Y]]$的括号是$\mathbf{b} \times \mathbf{b} = \mathbf{0}$的倍数。
3. 对于$|X| + |Y| < \frac{1}{3} \ln 2 = 0.231$。
:::

::: answer chk:gexp-coordinates
1. 由$x = y = 1$和$z = -\frac{1}{2}$可知，右边为$\exp(X + Y)$。因此$\exp(X + Y) = \exp X \exp Y \exp(-\frac{1}{2} Z)$，坐标为$(1, 1, -\frac{1}{2})$。
2. 绕$y$轴旋转$90^\circ$把$\mathbf{e}_3$送到$\mathbf{e}_1$。所以$\exp(x\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3) = \exp((x + z)\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2)$。所有三元组$(x, 90^\circ, -x)$都属于这个转动。在这一点附近，坐标必须唯一。
:::

::: answer chk:gexp-continuous
1. 由对$H = \mathbb{R}_{>0}$的第2步，它们是与$t \mapsto e^{ct}$同类的映射$c \in \mathbb{R}$。
2. 它用于在$|t| \le t_0$下求出满足$\gamma(t) \in V$的$t_0$，并从数集$t_0 k/2^m$的稠密部分推广到所有$t$。
3. 是的，由@thm:gexp-continuous-smooth可知。它们与$a, b \in \mathbb{R}$是$(s, t) \mapsto e^{i(as + bt)}$。
:::

::: answer chk:gexp-small
1. 是$1$的三个立方根所成的群，角度为$0^\circ$和$\pm 120^\circ$。
2. 区间$(-1, 1)$中除了$\{0\}$外不含任何子群，因此$\mathbb{Q}$是一个没有小子群的群。它不是局部紧致的：$0$的每个邻域都包含一个收敛于$\mathbb{R}$中一个接近$0$的无理数的序列。所以@thm:gexp-gleason-yamabe对$\mathbb{Q}$没有任何说明。
3. $G' = \mathbb{Z}_p$，且$K = p^m \mathbb{Z}_p$。商群是有限群，有$p^m$个元素。
:::

::: answer chk:gexp-computing
1. $T_{1, 1} = [Z_1, X + Y] = 0$和$T_{1, 0} = 0$，所以$T_{2, 2} = [Z_1, T_{1, 1}] + [Z_2, T_{1, 0}] = 0$。因此$3Z_3 = \frac{1}{2} [X - Y, Z_2] = \frac{1}{4} [X - Y, [X, Y]]$。这由@eq:gexp-low的$Z_3$得出。
2. 它是$A + B$，由@lem:gexp-commuting得出。
3. 第一种方法的误差约为$57.1^\circ/n$，因此需要$n = 115$步。第二种方法的误差约为$17.3^\circ/n^2$，因此$6$步就足够了。
:::

## 练习题

::: solution exr:gexp-axb
设$M$为矩阵。则$M^2 = xM$，所以对$k \ge 1$有$M^k = x^{k - 1} M$。设$E(x) = \frac{e^x - 1}{x}$，其中$E(0) = 1$。则
$$ e^M = I + \sum_{k \ge 1} \frac{x^{k - 1}}{k!} M = I + E(x) M = \begin{pmatrix} e^x & y E(x) \\ 0 & 1 \end{pmatrix} . $$
所以$\exp(x, y) = (e^x, y E(x))$，如@eq:gexp-axb所示。函数$E$是光滑且为正的。因此$\exp$有光滑的逆函数$(a, b) \mapsto (\ln a, b/E(\ln a))$，且它是到$G$上的微分同胚。

$(a, b)$与$(a', b')$的乘积是$(aa', ab' + b)$。所以
$$ (x, y) * (x', y') = \Big( x + x' , \; \frac{e^x E(x') \, y' + E(x) \, y}{E(x + x')} \Big) . $$
这里$\exp$是单射的，因此这对所有数对都成立，而不仅限于小的数对。
:::

::: solution exr:gexp-right-angles
在@eq:gexp-quaternion中交换因式。积$\frac{1}{2} (1 + j)(1 + i) = \frac{1}{2} (1 + i + j + ji)$具有$ji = -k$。所以$\cos\frac{\theta}{2} = \frac{1}{2}$，且轴为$(1, 1, -1)$。旋转向量是$\frac{2\pi}{3\sqrt{3}} (1, 1, -1) = (1.2092, 1.2092, -1.2092)$。

把一种结果变到另一种结果的旋转由四元数给出
$$ \tfrac{1}{4} (1 + i + j + k)(1 - i - j + k) = \tfrac{1}{2} (1 + i - j + k) , $$
因为$1 - i - j + k$是$1 + i + j - k$的共轭。它的实部是$\frac{1}{2}$，所以角度为$120^\circ$。两次各转$90^\circ$时，顺序不同，差异会达到乘积本身那么大。
:::

::: solution exr:gexp-degree-two
精确到$2$次，
$$ u = e^X e^Y - 1 = (X + Y) + \big( \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 \big) + \cdots , \qquad \log(1 + u) = u - \tfrac{1}{2} u^2 + \cdots . $$
$u^2$的$2$次项是$(X + Y)^2 = X^2 + XY + YX + Y^2$。所以对数的$2$次项是
$$ \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 - \tfrac{1}{2} (X^2 + XY + YX + Y^2) = \tfrac{1}{2} (XY - YX) . $$
:::

::: solution exr:gexp-heisenberg
三个$3 \times 3$阶严格上三角矩阵的乘积是$0$。所以$e^M = I + M + \frac{1}{2} M^2$，并且
$$ e^X e^Y = I + X + Y + \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 . $$
设 $W = X + Y + \frac{1}{2} [X, Y]$。则 $W^2 = (X + Y)^2$，因为其他所有乘积至少有三个因数。所以
$$ e^W = I + X + Y + \tfrac{1}{2} (XY - YX) + \tfrac{1}{2} (X^2 + XY + YX + Y^2) = e^X e^Y . $$
设$g = I + u$在$\mathrm{Heis}$中，因此$u$是严格上三角矩阵。若$e^M = g$，则$u = M + \frac{1}{2} M^2$和$u^2 = M^2$，所以$M = u - \frac{1}{2} u^2$。反之，此$M$具有$M^2 = u^2$和$e^M = I + u$。因此每个$g$恰好有一个对数。
:::

::: solution exr:gexp-unitary
如果$X^* = -X$，那么$(e^X)^* = e^{-X}$，所以$e^X \in U(n)$。如果也$\operatorname{tr} X = 0$，那么$\det e^X = e^{\operatorname{tr} X} = 1$。

设$U \in U(n)$。它是正规矩阵，因此$U = VDV^{-1}$，其中$V$是酉矩阵，$D$是对角矩阵（@thm:spec-complex）。$D$的元素绝对值都是$1$，所以$D = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$。令$X = V \operatorname{diag}(i\theta_1, \dots, i\theta_n) V^{-1}$。则$X^* = -X$，且$e^X = U$。

设 $\det U = 1$。则 $\theta_1 + \dots + \theta_n = 2\pi m$，其中 $m \in \mathbb{Z}$。将 $\theta_1$ 替换为 $\theta_1 - 2\pi m$。这不会改变 $D$，现在得到 $\operatorname{tr} X = 0$。
:::

::: solution exr:gexp-sl2
由@prop:lgp-sl2-not-onto、$\operatorname{tr} e^X \ge -2$可知，仅当$-I$时取等号。因此像集包含在给定集合中。我们证明该集合中的每一个元素$g$都是指数型的。

- 若$\operatorname{tr} g > 2$，则$g$有两个实特征值$\lambda$和$1/\lambda$，且$\lambda > 1$。所以$g = P \operatorname{diag}(\lambda, 1/\lambda) P^{-1}$，而这就是$\exp\big( P \operatorname{diag}(\ln\lambda, -\ln\lambda) P^{-1} \big)$。
- 若$\operatorname{tr} g = 2$，令$N = g - I$。由凯利-哈密顿定理得$N^2 = 0$。亦有$\operatorname{tr} N = 0$，及$e^N = I + N = g$。
- 若$-2 < \operatorname{tr} g < 2$，则写出$\operatorname{tr} g = 2\cos\omega$用$0 < \omega < \pi$。凯利-哈密顿定理给出$g^2 - 2\cos\omega \, g + I = 0$，因此$(g - \cos\omega \, I)^2 = -\sin^2\omega \, I$。设$X = \frac{\omega}{\sin\omega} (g - \cos\omega \, I)$。则$\operatorname{tr} X = 0$且$X^2 = -\omega^2 I$。所以$e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X = g$。
- $-I = \exp(\pi(E - F))$，即旋转$180^\circ$。
:::

::: solution exr:gexp-so3-dexp
设 $A = \hat{\mathbf{a}}$。作为 $\mathbb{R}^3$ 的映射，$\operatorname{ad} \hat{\mathbf{a}}$ 是 $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$，即 $A$。我们有 $A^3 = -\theta^2 A$。因此奇次幂是 $A^{2m + 1} = (-\theta^2)^m A$，偶次幂是 $A^{2m + 2} = (-\theta^2)^m A^2$（对 $m \ge 0$）。将它们代入 @eq:gexp-beta：
$$ \beta(A) = I - \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 2)!} A + \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 3)!} A^2 . $$
两个和分别是 $\frac{1 - \cos\theta}{\theta^2}$ 和 $\frac{\theta - \sin\theta}{\theta^3}$。

在轴$\mathbb{R}\mathbf{a}$上，映射$\beta(A)$是恒等变换。在垂直于$\mathbf{a}$的平面上，若把该平面看作$\mathbb{C}$，则$A$相当于乘以$i\theta$。所以$\beta(A)$在那里相当于乘以$\beta(i\theta) = \frac{1 - e^{-i\theta}}{i\theta}$。当且仅当$\theta = 2\pi k$，其中$k = 1, 2, \dots$时，它等于$0$。对于其他一切$\theta > 0$，逆存在，并在该平面上相当于乘以
$$ \frac{i\theta}{1 - e^{-i\theta}} = \frac{\theta}{2} \cot\frac{\theta}{2} + \frac{i\theta}{2} . $$
映射$I + \frac{1}{2} A + cA^2$在轴上是恒等变换，在平面中是$1 + \frac{i\theta}{2} - c\theta^2$。所以
$$ \beta(A)^{-1} = I + \tfrac{1}{2} \hat{\mathbf{a}} + \frac{1}{\theta^2} \Big( 1 - \frac{\theta}{2} \cot\frac{\theta}{2} \Big) \hat{\mathbf{a}}^2 . $$
:::

::: solution exr:gexp-su2-singular
$\operatorname{ad} X$的特征值为$0$、$i\theta$和$-i\theta$，所以
$$ \det \beta(\operatorname{ad} X) = \beta(0) \beta(i\theta) \beta(-i\theta) = \frac{(1 - e^{-i\theta})(1 - e^{i\theta})}{\theta^2} = \frac{2 - 2\cos\theta}{\theta^2} = \Big( \frac{2}{\theta} \sin\frac{\theta}{2} \Big)^2 . $$
在$X = 0$处，行列式为$1$。因此，$\exp$不是局部微分同胚的点是那些满足$\theta = 2\pi k$和$k = 1, 2, \dots$的点。

在这样的点上，$\beta(\operatorname{ad} X)$在$\mathbb{R}X$上是恒等映射，在垂直于$\mathbf{a}$的平面上是$0$。所以$d\exp_X$的核就是这个平面，也就是球面的切平面。像是$d(L_g) X$张成的直线，其中$g = \exp X = (-1)^k I$。

在$X$附近，映射不是单射的：每个$X$的邻域都包含球面上无穷多个点，而它们全都映到$g$。
:::

::: solution exr:gexp-closed-rn
设 $V = \{ v \in \mathbb{R}^n : \mathbb{R}v \subseteq H \}$。对于 $v, w \in V$，我们有 $t(v + w) = tv + tw \in H$，所以 $V$是一个向量空间。设 $v_1, \dots, v_p$是 $V$的一个基，且设 $H' = H \cap V^\perp$。将 $h \in H$写成 $v + w$的形式，其中 $v \in V$和 $w \in V^\perp$。则 $w = h - v \in H$，所以 $H = V \oplus H'$。

$H'$是离散的。如果不是这样，存在$h_m \in H'$满足$h_m \ne 0$和$h_m \to 0$。取一个子列使得$h_m/|h_m| \to u$成立，于是有$|u| = 1$和$u \in V^\perp$。令$t \in \mathbb{R}$，并令$k_m$为满足$k_m |h_m| \le t$的最大整数。则有$k_m |h_m| \to t$，因此$k_m h_m \to tu$。集合$H'$是闭集，所以$tu \in H'$。由于这对所有$t$都成立，故有$u \in V$。但$V \cap V^\perp = \{0\}$，矛盾。

由@lem:gexp-discrete，$H' = \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$，其中向量是$V^\perp$中线性无关的向量。它们与$v_1, \dots, v_p$一起线性无关。
:::

::: solution exr:gexp-degree-four
设 $B = [X, Y]$。我们有 $T_{1, 0} = 0$ 和 $T_{1, 1} = [Z_1, X + Y] = 0$。对于 $n = 1$，这给出 $2Z_2 = \frac{1}{2} [X - Y, X + Y] = B$。对于 $n = 2$ 也成立 $T_{2, 2} = 0$，所以
$$ 3Z_3 = \tfrac{1}{2} [X - Y, \tfrac{1}{2} B] , \qquad Z_3 = \tfrac{1}{12} [X - Y, B] = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) . $$
对于$n = 3$我们需要$T_{2, 3} = [Z_1, T_{1, 2}] + [Z_2, T_{1, 1}] + [Z_3, T_{1, 0}] = [X + Y, T_{1, 2}]$。这里$T_{1, 2} = [Z_1, 0] + [Z_2, X + Y] = -\frac{1}{2} [X + Y, B]$。借助$b_2 = \frac{1}{12}$，
$$ 4Z_4 = \tfrac{1}{24} [X - Y, [X - Y, B]] - \tfrac{1}{24} [X + Y, [X + Y, B]] = -\tfrac{1}{12} \big( [X, [Y, B]] + [Y, [X, B]] \big) . $$
由雅可比恒等式，$[X, [Y, B]] - [Y, [X, B]] = [[X, Y], B] = [B, B] = 0$。因此 $4Z_4 = -\frac{1}{6} [Y, [X, B]]$，且 $Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$。
:::

::: solution exr:gexp-symmetric
对于小的 $s$，有 $S(s) = \log\big( \exp(\frac{s}{2} X) \exp(sY) \exp(\frac{s}{2} X) \big)$。$s^n$的系数是次数为 $n$的部分。乘积的逆是 $\exp(-\frac{s}{2} X) \exp(-sY) \exp(-\frac{s}{2} X)$。因此 $\exp S(-s) = \exp(-S(s))$。由于 $\exp$在 $0$附近是单射的，故 $S(-s) = -S(s)$。所以 $s$的所有偶次幂的系数都是 $0$。

设 $B = [X, Y]$。由 @eq:gexp-low可知，$W = (\frac{1}{2} X) * Y$具有各部分
$$ W_1 = \tfrac{1}{2} X + Y , \qquad W_2 = \tfrac{1}{4} B , \qquad W_3 = \tfrac{1}{48} [X, B] - \tfrac{1}{24} [Y, B] . $$
设 $V = \frac{1}{2} X$。$W * V$的次数为 $3$的部分是
$$ W_3 + \tfrac{1}{2} [W_2, V] + \tfrac{1}{12} \big( [W_1, [W_1, V]] + [V, [V, W_1]] \big) . $$
第二项是 $-\frac{1}{16} [X, B]$。由于 $[W_1, V] = -\frac{1}{2} B$，第三项是 $\frac{1}{12} [-\frac{1}{2} W_1 + \frac{1}{2} V, B] = -\frac{1}{24} [Y, B]$。和是
$$ -\tfrac{1}{24} [X, [X, Y]] - \tfrac{1}{12} [Y, [X, Y]] . $$
:::

::: solution exr:gexp-unipotent
李代数$\mathfrak{n}$由严格上三角矩阵组成，其中$n$个的乘积是$0$。因此，对$M \in \mathfrak{n}$和$u = g - I$，其中$g \in N$，
$$ \exp M = \sum_{k = 0}^{n - 1} \frac{M^k}{k!} , \qquad \log g = \sum_{k = 1}^{n - 1} \frac{(-1)^{k - 1}}{k} u^k . $$
两者都是多项式映射，分别从$\mathfrak{n}$到$N$以及从$N$到$\mathfrak{n}$。$e^z - 1$与$\log(1 + w)$的形式幂级数互为逆。所以$\log \exp M = M$和$\exp \log g = g$，因为$n$次及以上的所有项都是$0$。多项式映射是光滑的，所以$\exp$是微分同胚。

设$\mathfrak{h}$为一个子代数且$X, Y \in \mathfrak{h}$。代数$\mathfrak{n}$是幂零的，因此$\exp X \exp Y = \exp(X * Y)$由@prop:gexp-nilpotent得出。这里$X * Y$是$X$与$Y$的若干括号积的有限和，故属于$\mathfrak{h}$。同时$(\exp X)^{-1} = \exp(-X)$成立。所以$\exp \mathfrak{h}$是一个子群。子空间$\mathfrak{h}$在$\mathfrak{n}$中闭合，而$\exp$是同胚映射，因此$\exp \mathfrak{h}$在$N$中闭合。
:::

::: solution exr:gexp-borel
*$G = \mathbb{R}$的情形。* 设$V$是$e$在$H$中的邻域。由$(g, h) \mapsto gh^{-1}$的连续性，存在$e$的一个开邻域$V_0$，使得$V_0 V_0^{-1} \subseteq V$。$H$的拓扑有可数基，所以有可数多个平移$V_0 h$覆盖$H$，设为$V_0 h_1, V_0 h_2, \dots$。集合$B_m = F^{-1}(V_0 h_m)$是博雷尔集，并且覆盖$\mathbb{R}$。所以其中有一个具有正的勒贝格测度。对$s, t \in B_m$，
$$ F(s - t) = F(s) F(t)^{-1} \in V_0 h_m h_m^{-1} V_0^{-1} \subseteq V . $$
由@exr:omeas-steinhaus可知，差值$s - t$包含围绕$0$的一个区间。因此$F$在$0$处连续。由于$F(t_0 + t) = F(t_0) F(t)$，它处处连续。

*一般情形。* 设 $E_1, \dots, E_n$为$\mathfrak{g}$的一个基。映射$t \mapsto F(\exp tE_i)$是博雷尔可测的，因为它是由一个连续映射和一个博雷尔可测映射复合而成。它是同态，因此由第一种情形可知它是连续的。根据@thm:gexp-continuous-smooth证明中的第2步，它也是$\exp(tY_i)$。该证明的第3步仅依赖于此性质，它表明$F$是光滑的。
:::

::: solution exr:gexp-sl2c
*不是满射。* 设$g = -(I + E)$与$E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$。它的迹为$-2$。假设$g = e^X$且$\operatorname{tr} X = 0$。由凯莱-哈密顿定理，对某个$\mu \in \mathbb{C}$，有$X^2 = \mu^2 I$。若$\mu = 0$，则$e^X = I + X$的迹为$2$。所以$\mu \ne 0$，由级数得$e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$。取迹得$\cosh\mu = -1$。于是$\sinh^2\mu = \cosh^2\mu - 1 = 0$，因此$e^X = -I \ne g$。

*取商后是满射。* 设$g \in SL(2, \mathbb{C})$。若$g$可对角化，则$g = P \operatorname{diag}(z, 1/z) P^{-1}$。选取满足$e^\mu = z$的$\mu$。则$g = \exp\big( P \operatorname{diag}(\mu, -\mu) P^{-1} \big)$。若$g$不可对角化，则它的两个特征值相等，因此两者同为$1$或同为$-1$。此时，对所有满足$N^2 = 0$和$\operatorname{tr} N = 0$的$g = \pm(I + N)$，都有$I + N = e^N$。所以$g$所在的类等于$e^N$所在的类。
:::

::: solution exr:gexp-goldberg
*生成函数。* 对任意数$t$，令
$$ \Gamma(z) = \frac{e^z - 1}{1 + t(e^z - 1)} = \sum_{s \ge 1} \gamma_s(t) z^s . $$
第一个系数是 $1$。直接计算可得 $\frac{\partial\Gamma}{\partial t} = -\Gamma^2$ 和
$$ \frac{\partial\Gamma}{\partial z} = \frac{e^z}{(1 + t(e^z - 1))^2} = (1 - t\Gamma)\big( 1 + (1 - t)\Gamma \big) = 1 + (1 - 2t)\Gamma - t(1 - t)\Gamma^2 = 1 + \frac{\partial}{\partial t} \big( t(1 - t)\Gamma \big) . $$
要求$z^{s - 1}$中$s \ge 2$的系数，并得到$s\gamma_s = \frac{d}{dt} \big( t(1 - t)\gamma_{s - 1} \big)$。因此，这些就是本题所要求的$\gamma_s$。

*$1 + tu$的逆.* 设$u = e^x e^y - 1$、$p = \Gamma(x)$和$q = \Gamma(y)$。则$(1 - tp)^{-1} = 1 + t(e^x - 1)$与$(1 - tp)^{-1} p = e^x - 1$，且对$q$与$y$同样成立。所以
$$ (1 - tp)^{-1} \big( 1 - t(t - 1) pq \big) (1 - tq)^{-1} = (1 - t + te^x)(1 - t + te^y) - t(t - 1)(e^x - 1)(e^y - 1) . $$
右边是$1 - t + te^x e^y = 1 + tu$。两边取逆，得
$$ \frac{u}{1 + tu} = \frac{1}{t} \big( 1 - (1 + tu)^{-1} \big) = \frac{1}{t} \Big( 1 - (1 - tq) \sum_{k \ge 0} t^k (t - 1)^k (pq)^k (1 - tp) \Big) . $$

*系数。* 乘积 $(pq)^k$ 与 $k \ge 1$ 的系数是 $-t^{k - 1}(t - 1)^k = a_{2k}$。乘积 $(pq)^k p$ 和 $q(pq)^k$ 都有 $t^k(t - 1)^k = a_{2k + 1}$。乘积 $(qp)^k$ 与 $k \ge 1$ 的系数是 $-t^k(t - 1)^{k - 1}$。现在插入 $p = \sum \gamma_s x^s$ 和 $q = \sum \gamma_s y^s$。一个以 $x$ 开头、有 $m$ 个方块的词 $w$ 只来自乘积 $pqp\cdots$ 与 $m$ 的因子。该乘积中的系数是 $\gamma_{s_1} \cdots \gamma_{s_m}$。在 $t$ 上积分。

*以$y$开头的词。* 对奇数的$m$，什么都没有改变。当$m = 2k$时，因子$a_{2k}$被替换为$-t^k(t - 1)^{k - 1}$。这里的代换$t \mapsto 1 - t$有帮助。由$\frac{e^z - 1}{1 + (1 - t)(e^z - 1)} = -\frac{e^{-z} - 1}{1 + t(e^{-z} - 1)}$得$\gamma_s(1 - t) = (-1)^{s - 1} \gamma_s(t)$。设$n$为字母个数。该代换把$\gamma_{s_i}$的乘积改变$(-1)^{n - m}$；当$m = 2k$时，该变化等于$(-1)^n$，并且它把$-t^k(t - 1)^{k - 1}$变成$-a_{2k}$。因此，系数是交换了$x$和$y$的词的系数的$(-1)^{n - 1}$倍。

*例子。* 我们有 $\gamma_2 = \frac{1}{2} - t$。所以
$$ c_{xy} = \int_0^1 (1 - t) \, dt = \tfrac{1}{2} , \qquad c_{xxy} = \int_0^1 (1 - t)(\tfrac{1}{2} - t) \, dt = \tfrac{1}{12} , $$
$$ c_{xyx} = \int_0^1 t(t - 1) \, dt = -\tfrac{1}{6} , \qquad c_{xyxy} = -\int_0^1 t(t - 1)^2 \, dt = -\tfrac{1}{12} . $$
:::

::: solution exr:gexp-zassenhaus
*邻域。* 在$\mathfrak{g}$上选取一个范数。令$c(X, Y)$为交换子$\exp X \exp Y \exp(-X) \exp(-Y)$的对数。当$|X|, |Y| \le \varepsilon_0$且$\varepsilon_0 > 0$足够小时，它有定义且光滑。由于$c(X, 0) = c(0, Y) = 0$，
$$ c(X, Y) = \int_0^1 \!\! \int_0^1 \frac{\partial^2}{\partial s \, \partial t} \, c(sX, tY) \, ds \, dt , \qquad |c(X, Y)| \le K |X| |Y| $$
其中常数$K$。选取满足$K\varepsilon \le \frac{1}{2}$且足够小的$\varepsilon \le \varepsilon_0$，使得$\exp$是从半径为$\varepsilon$的闭球到其像的同胚，并且把开球$B_\varepsilon$映射到开集上。令$U = \exp B_\varepsilon$，当$g = \exp X \in U$时记$|g| = |X|$。那么对于$g, h \in U$，交换子$[g, h]$属于$U$，且$|[g, h]| \le \frac{1}{2} |h|$。

*有限多个元素。* 设$\Gamma$是离散的，并由$U$中的元素生成。令$S = \Gamma \cap U$。若$S$是无限的，其元素会在紧集$\exp \overline{B_\varepsilon}$的某点处聚集。那么就会存在$g \ne h$属于$S$，使$g^{-1} h$可以任意接近$e$，这与离散性矛盾。因此$S$是有限的。两个$S$中元素的交换子属于$S$。

*长交换子。* 设 $S_1 = S$ 和 $S_{i + 1} = \{ [g, h] : g \in S, h \in S_i \}$。由 $S_2 \subseteq S_1$ 可通过归纳法得到 $S_{i + 1} \subseteq S_i$。$S_{i + 1}$ 中元素的长度至多为 $2^{-i} \varepsilon$。由于 $S$ 是有限的，存在一个 $c$ 满足 $S_{c + 1} = \{e\}$。

*一个中心列.* 设$\Gamma_i$是子群，由$S_i$生成。因此有$\Gamma_1 = \Gamma$、$\Gamma_{i + 1} \subseteq \Gamma_i$和$\Gamma_{c + 1} = \{e\}$。我们断言$\Gamma_i$是正规子群，且$[\Gamma, \Gamma_i] \subseteq \Gamma_{i + 1}$对$i \le c$成立。从$i = c$往下推，假设$\Gamma_{i + 1}$在$\Gamma$中是正规的。在$\Gamma/\Gamma_{i + 1}$中，$S_i$的像与$S$的像可交换，因为$[g, h] \in S_{i + 1}$对$g \in S$和$h \in S_i$成立。集合$S$生成$\Gamma$，所以$\Gamma_i$的像是$\Gamma/\Gamma_{i + 1}$中的中心元素。这就是关于$i$的断言。因此$\Gamma_1 \supseteq \Gamma_2 \supseteq \dots \supseteq \Gamma_{c + 1} = \{e\}$是一个中心列，且$\Gamma$是 nilpotent（@def:solv-nilpotent）。
:::

::: solution exr:gexp-radius
*估计。* 递推式@eq:gexp-recursion给出$Z_n(1)$对$n \le 60$成立。在数$|Z_n(1)|^{-1/n}$中，最小的是：当$10 \le n \le 20$时为$3.316$，当$20 \le n \le 40$时为$3.488$，当$40 \le n \le 60$时为$3.573$。它们增长缓慢，所以收敛半径略大于$3.57$。

*精确值。* 由@eq:gexp-quaternion得，该乘积的角度为$2\arccos c$，其中$c = \cos^2\frac{\theta}{2} = \frac{1}{2} (1 + \cos\theta)$。最后三项是$\frac{1}{2} \sin\theta$、$\frac{1}{2} \sin\theta$和$\frac{1}{2} (1 - \cos\theta)$，这个向量的长度为$\sqrt{1 - c^2}$。因此旋转向量是
$$ h(c) \, \big( \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} (1 - \cos\theta) \big) , \qquad h(c) = \frac{2\arccos c}{\sqrt{1 - c^2}} . $$
令$c = \cos w$，则$h = 2w/\sin w$是$w$的偶函数，在$|\operatorname{Re} w| < \pi$上解析。因此$h$是$c$在去掉射线$(-\infty, -1]$的$\mathbb{C}$上的解析函数，且当$c \to -1$时，$|h| \to \infty$。

数$c$恰好位于射线上，当且仅当$\cos\theta \le -3$。对复数$\theta$，这表示$\theta = (2k + 1)\pi \pm i\tau$，其中$\cosh\tau \ge 3$。离$0$最近的这些点是$\pm\pi \pm i \operatorname{arcosh} 3$。因此旋转向量在以$0$为圆心的圆盘内解析，直到半径
$$ \rho = \sqrt{\pi^2 + (\operatorname{arcosh} 3)^2} = 3.6023 , $$
且其幂级数在此处收敛。对小的$\theta$，它是级数$\sum Z_n(\theta)$。在$\theta = \pi + i \operatorname{arcosh} 3$处有$c = -1$和$\frac{1}{2} (1 - \cos\theta) = 2$，因此第三个坐标在该点附近无界。所以半径恰好是$\rho$，即$206.4^\circ$。这远大于@thm:gexp-dynkin中给出的界$\frac{1}{2} \ln 2$，即$19.9^\circ$。

*旋转$0.3$与$0.4$。* 把角度改为$0.3s$和$0.4s$。于是$c(s) = \cos(0.15s) \cos(0.2s)$，并且当$|s| \le 1$时，有$|c(s) - 1| \le \cosh 0.15 \cosh 0.2 - 1 < 0.04$。把$0.05$换成稍大的值时，这一结论在稍大的圆盘上也成立。所以$c(s)$始终远离射线，旋转向量在那里解析，并且级数在$s = 1$处收敛。
:::

::: solution exr:gexp-lean
对于可交换矩阵，二项式定理成立，所以
$$ \sum_{m \ge 0} \frac{(A + B)^m}{m!} = \sum_{m \ge 0} \sum_{k = 0}^{m} \frac{A^k}{k!} \frac{B^{m - k}}{(m - k)!} = e^A e^B . $$
双级数绝对收敛，因此其项的顺序可以任意调整。在 Mathlib 中，这是一条定理。

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B :=
  Matrix.exp_add_of_commute A B h
```

假设`h`是类型`Commute A B`的一个项。该文件已对照Mathlib进行检查。
:::
