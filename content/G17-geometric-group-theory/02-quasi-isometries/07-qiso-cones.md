---
title: 渐近锥
---

对度量空间$(X, d)$，空间$(X, \frac1n d)$是$X$按距离$n$来看的样子，如@fig:qiso-opening所示。我们想要这些空间的极限，但数$\frac1n d(x_n, y_n)$不必收敛。超滤子为每个有界序列选择极限。

设$\omega$是定义在$\{1, 2, 3, \dots\}$上的超滤子，且包含所有补集为有限集的集合。由@thm:club-ultrafilter-exists可知，这样的超滤子存在一个。设$(a_n)$是实数域上的有界数列。则存在唯一的$a \in \mathbb{R}$，使得对所有$\epsilon > 0$都有$\{ n : |a_n - a| < \epsilon \} \in \omega$。我们记作$a = \lim_\omega a_n$。为了求得$a$，将包含所有$a_n$的区间一分为二。在其中一个半区间中，集合$n$满足$a_n$的元素属于$\omega$。继续选择该半区间。这些区间逐渐缩小至一点$a$。由于两个不相交的集合不可能同时属于$\omega$，故$a$唯一。集合$\omega$在有限交下封闭，因此通常的运算规则对和、倍数、绝对值及$\leq$成立。若$a_n$收敛，则$\lim_\omega a_n$即为通常意义下的极限。

::: definition def:qiso-asymptotic-cone (渐近锥)
设$(X, d)$为一个度量空间，$p \in X$。取$X$中所有满足数列$\frac1n d(p, x_n)$有界的序列$(x_n)$，并令
$$ d_\omega\big( (x_n), (y_n) \big) = \lim_\omega \frac{d(x_n, y_n)}{n} . $$ {#eq:qiso-cone-metric}
若这个数是$0$，则可识别出两个序列。具有度量$d_\omega$的类集合$[x_n]$构成**渐近锥**$\operatorname{Cone}_\omega(X)$。
:::

另一个点$p$给出相同的序列和相同的锥。锥可以依赖于$\omega$[@drutukapovich2018, 第10章]。有界空间的锥是一个点。

::: theorem thm:qiso-cone-invariant (准等距空间的锥体)
设$f \colon X \to Y$是具有常数$(L, C)$的准等距嵌入。则$\hat f[x_n] = [f(x_n)]$定义了一个映射$\hat f \colon \operatorname{Cone}_\omega(X) \to \operatorname{Cone}_\omega(Y)$，其中
$$ \frac1L d_\omega(\xi, \eta) \leq d_\omega(\hat f(\xi), \hat f(\eta)) \leq L \, d_\omega(\xi, \eta) . $$ {#eq:qiso-cone-map}
如果$f$是准等距，则$\hat f$是同胚。
:::

::: proof
将@eq:qiso-embedding除以$n$。我们得到
$$ \frac1L \frac{d(x_n, y_n)}{n} - \frac{C}{n} \leq \frac{d(f(x_n), f(y_n))}{n} \leq L \frac{d(x_n, y_n)}{n} + \frac{C}{n} . $$
由$y_n = p$可知，$(f(x_n))$是$Y$及基点$f(p)$的一个序列。极限$\lim_\omega$给出@eq:qiso-cone-map，因为$\frac{C}{n} \to 0$。所以$\hat f$是良定义的、连续且单射的，其在像上的逆也是连续的。若$f$是准等距映射，令$g$为@prop:qiso-inverse的准逆，且令$[y_n] \in \operatorname{Cone}_\omega(Y)$。则$x_n = g(y_n)$给出$\operatorname{Cone}_\omega(X)$中的一个点，且$d(f(x_n), y_n) \leq C$。因此$\hat f[x_n] = [y_n]$。
:::

误差$C$已消失，只剩下因子$L$。@fig:qiso-cone显示了$\mathbb{Z}^2$的球正朝锥体滚动。

::: figure fig:qiso-cone {fig=g17-qiso-cone width=1.0}
半径为$n$、以$0$为中心、在$\mathbb{Z}^2$中的球（以词度量绘制），比例为$\frac1n$。（a）$n = 1$有$5$个点。（b）$n = 4$有$41$个点。（c）$n = 16$有$545$个点。该线是锥体中的单位球面$|u_1| + |u_2| = 1$。
:::

::: example ex:qiso-cone-lattice (锥体$\mathbb{Z}^k$)
设$\mathbb{Z}^k$以标准基为词度量，$d(x, y) = \|x - y\|_1$带有$\|u\|_1 = |u_1| + \dots + |u_k|$。对于具有有界$\frac1n \|x_n\|_1$的序列，令$\Phi[x_n] = \lim_\omega \frac{x_n}{n} \in \mathbb{R}^k$，在每一坐标上。$\lim_\omega$的规则给出
$$ d_\omega([x_n], [y_n]) = \lim_\omega \Big\| \frac{x_n}{n} - \frac{y_n}{n} \Big\|_1 = \big\| \Phi[x_n] - \Phi[y_n] \big\|_1 . $$
所以$\Phi$有定义，并且保持距离。它是满射：对$v \in \mathbb{R}^k$，把$nv$的每个坐标向下取整，得到$x_n$。所以对每个$\omega$，$\operatorname{Cone}_\omega(\mathbb{Z}^k)$是赋范$\|\cdot\|_1$的$\mathbb{R}^k$（@fig:qiso-cone）。
:::

::: corollary cor:qiso-dimension (格点的维度)
如果$\mathbb{Z}^m$和$\mathbb{Z}^n$是准等距的，则$m = n$。
:::

::: proof
由@thm:qiso-cone-invariant和@ex:qiso-cone-lattice，$\mathbb{R}^m$和$\mathbb{R}^n$是同胚的。由@cor:exc-invariance-dimension，$m = n$。
:::

::: check chk:qiso-cones
1. 设$\omega$包含偶数集合。$\lim_\omega (-1)^n$是什么？
2. $\operatorname{Cone}_\omega(\mathbb{Z}^2)$中的哪个点由$x_n = (\lfloor \sqrt n \rfloor, 3n)$给出？
3. 半直线$[0, \infty)$的锥是什么？
:::
