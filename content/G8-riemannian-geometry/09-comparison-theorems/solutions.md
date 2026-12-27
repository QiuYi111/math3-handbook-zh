---
title: 答案与解法
---

## 自我检测

::: answer chk:rtop-opening
1. 由$k = 1$时的@eq:rtop-cosines可得$\cos c = \cos a \cos b + \sin a \sin b \cos\alpha$。当$a = b = \frac{\pi}{2}$时，这是$\cos\alpha$，所以$c = \alpha$。当$a = \pi$时，它是$-\cos t$，因此对每个$\alpha$都有$c = \pi - t$：第一条边终止于对边的点。
2. $\angle_0(3, 4, 5) = 90°$，因为$3^2 + 4^2 = 5^2$。边长为$0.3$、$0.4$、$0.5$的三角形，其$k = 0$处的角相同。对于$k = 1$，边长为$0.3$、$0.4$且夹角为$90°$的铰链，具有$\cos c = \cos 0.3 \cos 0.4$，因此$c = 0.49510 < 0.5$。由于$\operatorname{side}_1$随角度增大而增加，故$\angle_1(0.3, 0.4, 0.5)$大于$90°$。
3. $\hat{y}(t) = \frac12(a^2 + t^2 - 2at\cos\alpha)$。所以$\hat{y}'' = 1$，$\hat{y}(0) = \frac{a^2}{2} = \mathrm{md}_0(a)$和$\hat{y}'(0) = -a\cos\alpha$。
:::

::: answer chk:rtop-hessian
1. 两部分都成立。第一部分在$\operatorname{Cut}(p)$之外且$k = 1$时成立，即当$r < \frac{\pi}{2}$时成立，并给出$\operatorname{Hess} r \le \cot r \, (g - dr^2)$。第二部分在$k = 4$时成立，此时$r < D_4 = \frac{\pi}{2}$，这仍是整个区域。它给出$\operatorname{Hess} r \ge 2\cot 2r \, (g - dr^2)$。
2. 在第一部分中，不等式$r < D_k$是一个结论：曲率越大，共轭点最晚在$D_k$处出现。在第二部分中，流形在$D_k$之后仍可继续延伸。例如，在$\mathbb{R}^n$中，对每个$k > 0$都有$K = 0 \le k$，但$\mathrm{sn}_k(D_k) = 0$，所以右边在那里没有意义。
3. 这就是$k = 0$时的@eq:rtop-md-hessian。在$\partial_r$上总有等号成立。如果对所有包含$\sigma \ni \gamma'(t)$的平面且$t \le t_0$时都有$K(\sigma) = 0$，那么在$\gamma$上直到$t_0$为止，所有方向上都有等号成立。这也是必要的：如果在$t_0$处的法向量上有$\operatorname{Hess} r = \frac{1}{r}$，那么由@lem:rtop-sturm的最后一句话，对每个平行的法向单位场$E$，在$(0, t_0)$上都有$K(E, \gamma') = 0$。
:::

::: answer chk:rtop-rauch
1. 与$\tilde{M} = \mathbb{R}^n$比较，其中$|\tilde{J}| = t|\tilde{J}'(0)|$，且没有共轭点。所以对所有$t$都有$|J(t)| \ge t|J'(0)|$，并且$\frac{|J(t)|}{t}$是递增的。
2. 曲率较大的那个，即$\tilde{M}$。设$\tilde{M} = S^2$和$M = \mathbb{R}^2$。则$M$没有共轭点，但当$t > \pi$时，商$\frac{|J|}{|\tilde{J}|} = \frac{t}{|\sin t|}$并非在所有区间上都递增。因此，在$\tilde\gamma$的第一个共轭点之后，结论不成立。
3. 这里$1 \le K \le 4$，所以界为$\frac{\pi}{2}$和$\pi$。所有测地线的第一个共轭点都在$\frac{\pi}{2}$（@ex:jac-cpn）处，因为每条$\gamma'$都位于一个曲率为$4$的平面内。所以只出现下界。
:::

::: answer chk:rtop-statement
1. 由$k = 0$时的@thm:rtop-toponogov可知，它至多为$\sqrt{3^2 + 4^2} = 5$。在平面中，它是$5$。
2. 周长是 $3 < 2\pi$。所以每个角至少是 $\angle_1(1, 1, 1) = 69.465°$。
3. 不在整个流形上成立。在小球上成立相反的不等式（@cor:rtop-ball）。在平坦环面上$K \le 0$，但长铰链的端点距离至多等于直径，因而小于平面中的情形。
:::

::: answer chk:rtop-proof
1. 在估计$\operatorname{Hess} r_1$的@thm:rtop-hessian中，以及在估计$a, \ell \le D_k$的@thm:svar-bonnet-myers中。在长度为$10$的圆上且$k = 1$时，第一个估计什么也说明不了，因为没有法向，而第二个估计不成立。
2. 设$t_0 < t_1$，令$h$为满足$h(t_0) = u(t_0)$和$h(t_1) = u(t_1)$的线性函数。则$u - h$在支撑函数的意义下满足$(u - h)'' \le 0$。它在$[t_0, t_1]$的两端为$0$。由$k = 0$时的@lem:rtop-minimum，在平移到$[0, t_1 - t_0]$的区间上，有$u \ge h$。所以$u$是凹函数。
3. 它在$c$与$p$的割迹相交处不可微，而支撑函数必须是$C^2$的。
:::

::: answer chk:rtop-klingenberg
1. 将度量乘以$4$。于是$0 < K \le 1$，单射半径至少为$\pi$。在原来的度量中$\operatorname{inj}(M) \ge \frac{\pi}{2}$。$p$的割点到$p$的距离至少为这个值，所以$\operatorname{diam} M \ge \frac{\pi}{2}$也成立。
2. $K > 0$用于@lem:svar-synge，由此得到更短的闭路。$K \le 1$用于证明距离$i_0 < \pi$以内没有共轭点。
3. 它在$q$处的速度与$c'(i_0)$正交，$c$的两半在$q$处的速度为$\pm c'(i_0)$。
:::

::: answer chk:rtop-sphere
1. 在$S^n$上：$p$，按定义它是临界点；以及$-p$，其中每个单位向量都在$\Gamma_{-p}$中。其他点都只有唯一一条到$p$的最短测地线，因此是正则点。在$\mathbb{R}P^2$上：$p$，以及所有到$p$的距离为$\frac{\pi}{2}$的点。这样的点有两条到$p$的最短测地线，方向相反。
2. 在第一步中，当$\cos D < 0$时。当$D = \frac{\pi}{2}$时，由@eq:rtop-angle，只要$a$或$b$为$\frac{\pi}{2}$，就可取$\alpha = \frac{\pi}{2}$。
3. 将度量乘以$3.9$。于是$\frac{1}{3.9} \le K \le 1$，且$\frac{1}{3.9} > \frac14$。由@thm:rtop-sphere（本章已给出其对偶数$n$的完整证明），$M$与$S^4$同胚。
:::

::: answer chk:rtop-nonnegative
1. 万有覆叠是平面，$\Gamma$由平移构成。对于平面，$\Gamma = \{1\}$，不存在这样的元素。对于圆柱面，$\Gamma \cong \mathbb{Z}$：最短的元素是一个生成元，所以有一个。对于环面，$\Gamma$是一个格，最短向量$g_1$和$\mathbb{Z}g_1$之外的最短向量$g_2$生成它。（否则，用$g_1$和$g_2$的整数倍约化另一个向量，得到$xg_1 + yg_2$，且$|x|, |y| \le \frac12$。它比$g_2$短，所以在$\mathbb{Z} g_1$中，第一个向量就是由此生成的？不——第一个向量由$g_1$和$g_2$生成。）所以有两个。
2. 由$|g_i^{-1}g_j| \ge |g_j|$可得该角。数$|g_j|$是最小的，因为$g_i^{-1}g_j$在同一步中也是一个候选。
3. 在$\tilde{M}$中，元素$g_i$和$g_j$构成一个三边都是最短的三角形。在$M$中，三个顶点都是$p$，而这些闭路不是端点之间的最短测地线。所以@thm:rtop-toponogov不适用于它们。
:::

::: answer chk:rtop-computing
1. 函数$j$是沿测地线的雅可比场的长度。由@cor:rtop-conjugate-distance，它在$(0, 2.5133)$内没有零点，因为$K \le 1.5625$。我们要找的测地线长度至多为$a + b$。
2. 两条边的长度都是$1$。在平面$M_k^2$中，反射可以交换这两条边。在椭球上没有这样的等距变换。
3. 两端沿测地线可以共轭或近似共轭。那么$j$接近$0$，而$v$的修正量较大或没有定义。该方法也可能找到一条不是最短的测地线。
:::

## 练习题

::: solution exr:rtop-right-angle
这里 $\cos\alpha = 0$。对于 $k = 1$：$\cos c = \cos^2 1$，所以 $c = 1.274556$。对于 $k = 0$：$c = \sqrt2 = 1.414214$。对于 $k = -1$：$\cosh c = \cosh^2 1$，所以 $c = 1.513374$。
:::

::: solution exr:rtop-conjugate-bounds
由@cor:rtop-conjugate-distance及$b = 4$与$a = 1$可知，第一个共轭点的距离为$[\frac{\pi}{2}, \pi]$。在半径为$\frac12$的球面上，有$K = 4$，距离为$\frac{\pi}{2}$。在单位球面上，有$K = 1$，距离为$\pi$。
:::

::: solution exr:rtop-pinching
对于$c = 1.2$，挤压系数是$1.2^{-4} = 0.48225$（@ex:rtop-spheroid-pinching）。对于$c < 1$，我们有$K = \frac{c^2}{w^4}$，其中$c \le w \le 1$。所以$K$从$c^2$变为$c^{-2}$，对于$c = 0.8$，挤压系数是$c^4 = 0.4096$。两个数都大于$\frac14$，并且这些曲面是紧致且单连通的。因此对度量乘以一个常数后，该定理适用。
:::

::: solution exr:rtop-hexagonal
格的最短向量是六个单位向量，其方向角为$0°, 60°, \dots, 300°$。设$g_1$是其中之一。$g_1$的子群只包含六个中的$\pm g_1$，所以$g_2$是其余四个之一。这个角是$60°$或$120°$。在每种情况下，$g_1$和$g_2$都生成该格：差一个符号，它们要么是两个相邻向量，要么是一个向量和再隔一个的向量，而这两个向量之间的向量是它们的和。
:::

::: solution exr:rtop-circle
设$\xi(\theta) = \cos\theta \, e_1 + \sin\theta \, e_2$，其中$T_pM$的正交归一基为给定的基。所有满足$c(\xi(\theta)) > r$的$\theta$构成的集合$A$是开集，因为$c$连续（@lem:svar-cut-continuous）。因此，它是若干区间的并集，或者是整个圆。$\theta \mapsto \exp_p(r\xi(\theta))$的速度为$J(r)$，它是沿$\gamma_\xi$的雅可比场，满足$J(0) = 0$和$J'(0) = \xi'(\theta)$（@prop:jac-dexp）。它与$|J'(0)| = 1$正交。对于$\theta \in A$，在$(0, r]$上没有共轭点。将$M_k^2$的测地线（作为曲率较小的流形）与$\gamma_\xi$比较。由@thm:rtop-rauch，得$|J(r)| \le \mathrm{sn}_k(r)$。$A$上的积分至多为$2\pi \, \mathrm{sn}_k(r)$。若$r < \operatorname{inj}(p)$，则对所有$\xi$都有$c(\xi) > r$。
:::

::: solution exr:rtop-revolution
1. 沿从中心出发的子午线的法向雅可比场是$f(r)E$的倍数，其中$E$平行。因此，对单位向量$w \perp \partial_r$有$\operatorname{Hess} r(w, w) = \frac{f'}{f}$，并且$\operatorname{Hess} r(\partial_r, \cdot) = 0$。令$W = f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$。则只要$r < D_k$，就有$W(0) = 0$和$W' = f'' \, \mathrm{sn}_k + kf \, \mathrm{sn}_k = (k - K) f \, \mathrm{sn}_k \le 0$。所以$W \le 0$，这意味着$\frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$。令$k > 0$，并假设$b > D_k$。由$W \le 0$，商$\frac{f}{\mathrm{sn}_k}$在$(0, D_k)$上递减，所以它始终不超过$1$，从而$f(D_k) \le 0$。这是矛盾的。所以$r < D_k$处处成立。
2. 在$r_0$处相等意味着$W(r_0) = 0$。由于$W$随着$W(0) = 0$递减，因此它在$[0, r_0]$上是$0$的。所以在$W' = 0$处，且$K = k$。
:::

::: solution exr:rtop-equivalent
我们需要$|a - b| \le d \le \min(a + b, 2D_k - a - b)$。这由假设可得。因此由@prop:rtop-cosines，角$\alpha_0 = \angle_k(a, b, d)$有定义，且$d = \operatorname{side}_k(a, b, \alpha_0)$。函数$\operatorname{side}_k(a, b, \cdot)$在$[0, \pi]$上严格递增。所以$\operatorname{side}_k(a, b, \alpha_0) \le \operatorname{side}_k(a, b, \alpha)$恰好在$\alpha_0 \le \alpha$时成立。

这也说明：当铰链的两条边是最短测地线$a, b < D_k$时，由第2部分可推出第1部分。设其端点距离$d > 0$满足$a + b + d < 2D_k$。用最短测地线连接两端点。则第2部分给出$\alpha \ge \angle_k(a, b, d)$。
:::

::: solution exr:rtop-long-sides
从球心量起，长度为$\pi$的边对应角$\frac{3}{2}\pi$。设$q = \frac23 e_3$，并让两条边分别沿方向$e_1$和$e_2$出发。点$\frac23(\cos\varphi \, e_3 + \sin\varphi \, e_i)$在$\varphi = \frac32\pi$处为$-\frac23 e_i$。因此两端是$-\frac23 e_1$和$-\frac23 e_2$，球心处的角为$\frac{\pi}{2}$，距离为$\frac23 \cdot \frac{\pi}{2} = \frac{\pi}{3}$。在单位球面上，长度均为$\pi$的两条边都终止于$-q$，所以$\operatorname{side}_1(\pi, \pi, \frac{\pi}{2}) = 0$。我们有$K = \frac94 \ge 1$和$b = \pi \le D_1$。但没有一条边是最短的，因为直径是$\frac23\pi < \pi$。
:::

::: solution exr:rtop-angle-sum
对于$k = 0$，周长没有条件。由@thm:rtop-toponogov的第2部分，每个角至少等于边长相同的平面三角形的对应角，而这些三角形的内角和为$\pi$。对于$K \ge 1$且三边长度均为$1$，周长$3$小于$2\pi$。所以每个角至少为$69.465°$，内角和至少为$208.39°$。
:::

::: solution exr:rtop-diameter-pi
设$\gamma$是从$p$到$q$的一条最短测地线，长度为$\pi$，并设$\alpha$是$\gamma'(0)$与$c'(0)$之间的角。由@thm:rtop-toponogov取$k = 1$、$a = \pi$和$b = t \le \pi$，得$d(q, c(t)) \le \operatorname{side}_1(\pi, t, \alpha)$。由@eq:rtop-cosines得$\cos \operatorname{side}_1(\pi, t, \alpha) = -\cos t$，所以这对每个$\alpha$都等于$\pi - t$。另一方面，$d(q, c(t)) \ge d(q, p) - d(p, c(t)) \ge \pi - t$。因此等号成立。取$t = \pi$得$c(\pi) = q$。又$d(p, c(t)) \ge \pi - (\pi - t) = t$，所以$c$是最短的，直到时间$\pi$。
:::

::: solution exr:rtop-horoball
*极限。* 对$x \in M$令$b_T(x) = d(\gamma(T), x) - T$。对$T' > T$有$d(\gamma(T'), x) \le d(\gamma(T), x) + T' - T$，所以$b_T(x)$随$T$递减。它至少为$-d(\gamma(0), x)$，因为$d(\gamma(T), \gamma(0)) = T$。因此极限$b(x)$存在。点属于$B$当且仅当对某个$T > 0$有$b_T(x) < 0$，而这恰好等价于$b(x) < 0$。所以$M \setminus B = \{b \ge 0\}$。我们证明$b \circ c$是凹的。如果它在$[0, L]$的两端为$\ge 0$，则它在两端之间为$\ge 0$，这正是所要证的。对$n = 1$，每个带有射线的完备$M$都是$\mathbb{R}$，此时结论显然成立。令$n \ge 2$，并设$c$具有单位速度。

*二阶导数。* 设$\ell_T(t) = d(\gamma(T), c(t))$，并设$C$为$c$中的点到$\gamma(0)$的最大距离。所以$\ell_T \ge T - C$在$[0, L]$上成立。设$T > C$。由@prop:rtop-support取$k = 0$，函数$y = \frac12 \ell_T^2$在支撑函数意义下满足$y'' \le 1$。设$z$为$y$在$t_0$处的支撑函数，满足$z''(t_0) \le 2$。则$\sqrt{2z} \ge \ell_T$在$t_0$附近成立，且在$t_0$处取等号，并且
$$ (\sqrt{2z})''(t_0) = \frac{z''(t_0)}{\ell_T(t_0)} - \frac{z'(t_0)^2}{\ell_T(t_0)^3} \le \frac{2}{T - C} . $$
所以取$\eta = \frac{2}{T - C}$时，函数$h_T(t) - \frac{\eta}{2} t^2$（其中$h_T = \ell_T - T$）在支撑函数意义下的二阶导数为$\le 0$。由@chk:rtop-proof的第2问，它是凹的。

*结尾。* 当$T \to \infty$时，在每一点都有$\eta \to 0$和$h_T \to b \circ c$。凹函数的极限是凹函数。所以$b \circ c$是凹的。
:::

::: solution exr:rtop-closed-length
由@thm:rtop-klingenberg$\operatorname{inj}(M) \ge \pi$。设$c \colon [0, \ell] \to M$为单位速度的测地线，满足$c(0) = c(\ell) = p$。设$v = c'(0)$和$w = -c'(\ell)$。则$c(t) = \exp_p(tv)$和$c(\ell - t) = \exp_p(tw)$，所以
$$ \exp_p(\tfrac{\ell}{2} v) = c(\tfrac{\ell}{2}) = \exp_p(\tfrac{\ell}{2} w) . $$
我们有$v \ne w$。否则对一切$t$都有$c(\ell - t) = c(t)$，在$t = \frac{\ell}{2}$处求导得$c'(\frac{\ell}{2}) = 0$。假设$\ell < 2\pi$。则$\frac{\ell}{2} v$和$\frac{\ell}{2} w$是开球半径$\operatorname{inj}(M)$内两个不同的向量，而$\exp_p$在该开球上是单射。矛盾。所以$\ell \ge 2\pi$。对于闭测地线，有$w = -v$。该证明没有用到$c$无自交这一性质。
:::

::: solution exr:rtop-two-balls
设$D_1$和$D_2$为球，$X$为所得空间。设$Y$为把$h$换成恒等映射后粘合所得的空间。空间$Y$同胚于$S^n$：把$x \in D_1$映到$(x, \sqrt{1 - |x|^2})$，把$x \in D_2$映到$(x, -\sqrt{1 - |x|^2})$。这是从紧致空间到豪斯多夫空间的连续双射。

对$0 \le r \le 1$和$|x| = 1$，用$H(rx) = r \, h(x)$定义$H \colon D_1 \to D_1$。它是连续的，在$0$处也连续，因为$|H(y)| = |y|$。它的逆是$rx \mapsto r \, h^{-1}(x)$，所以$H$是同胚，且在边界上为$h$。让$F \colon X \to Y$在$D_1$上等于$H$，在$D_2$上是恒等映射。对$D_1$边界上的点$x$，$D_1$中的点$F(x) = h(x)$在$Y$中粘合到$D_2$中粘合到$X$中$x$的点的像$h(x)$。所以$F$有定义且连续。它是双射，$X$是紧的，$Y$是豪斯多夫的。所以$F$是同胚。

该证明没有给出微分同胚。如果$h$是微分同胚，则$H$在$0$处一般不可微：它在该处的导数将是一个在单位向量上等于$h$的线性映射。事实上，有些由两个球以这种方式粘合而成的流形不同胚于球面。
:::

::: solution exr:rtop-count
1. 对两个向量，有$|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$。所以以$v_1, \dots, v_m$为中心、半径为$\frac12$的开球两两不相交。它们也与以$0$为中心、半径为$\frac12$的球不相交，因为$|v_i| = 1$。全部$m + 1$个球都包含在以$0$为中心、半径为$\frac32$的球内。所以$(m + 1)(\frac12)^n \le (\frac32)^n$。
2. 按向量在$[0, 2\pi)$中的角度排列它们。若$m \ge 2$，则相邻向量的$m$个差，加上从最后一个到第一个的差，其和为$360°$，且每个至少为$60°$。所以$m \le 6$。角度为$0°, 60°, \dots, 300°$的六个单位向量表明$6$是可以达到的。
:::

::: solution exr:rtop-perimeter
设$q = c(0)$和$r = c(b)$为$c$的两端，带有$d(p, q) = a$、$d(p, r) = d$和$d(q, r) = b$。设$\ell(t) = d(p, c(t))$。由@thm:svar-bonnet-myers可知所有距离均不超过$\pi$。

第一种情况：$\ell(s) = \pi$对某个$s \in [0, b]$成立。$c$的两部分都是从$c(s)$出发的测地线。由@exr:rtop-diameter-pi可知，对于点$c(s)$和$p$，在$[0, b]$上成立$\ell(t) = \pi - |t - s|$。因此$a = \pi - s$和$d = \pi - (b - s)$，且$a + b + d = 2\pi$。直径为$\pi$。

第二种情况：$b = \pi$。由同样的练习可知，对于$q$和$r$，从$q$到$p$的最短测地线满足$d(r, p) = \pi - a$。因此$a + b + d = 2\pi$，直径为$\pi$。

*第三种情况：$\ell < \pi$在$[0, b]$和$b < \pi$上。* 假设$a + b + d \ge 2\pi$。令$s_1 = \pi - a > 0$。由于$a + b \ge 2\pi - d > \pi$，我们有$s_1 < b$。由@prop:rtop-support可知，函数$y = 1 - \cos\ell$在支撑函数意义下满足$y'' + y \le 1$。函数$\varphi(t) = -\cos(t - s_1)$满足$\varphi'' + \varphi = 0$。因此$u = \varphi - \cos\ell = y - 1 + \varphi$在支撑函数意义下满足$u'' + u \le 0$。在端点处
$$ u(0) = -\cos(\pi - a) - \cos a = 0 , \qquad u(b) = \cos(a + b) - \cos d . $$
我们有$\pi < a + b < 2\pi$和$\cos(a + b) = \cos(2\pi - a - b)$，且$0 < 2\pi - a - b \le d < \pi$。所以$u(b) \ge 0$。由@lem:rtop-minimum，取$k = 1$和$b < \pi$，得到$u \ge 0$在$[0, b]$上。在$s_1$处，这表示$\cos\ell(s_1) \le \varphi(s_1) = -1$。所以$\ell(s_1) = \pi$，与本情况的假设矛盾。

因此，第三种情况中$a + b + d < 2\pi$；另外两种情况下和为$2\pi$，直径为$\pi$。两部分都证毕。
:::

::: solution exr:rtop-diameter-limit
1. 在$\mathbb{R}P^n$中，当$K = 1$时，单位向量直线$[x]$与$[y]$之间的距离为$\arccos|\langle x, y \rangle|$，最大值为$\frac{\pi}{2}$。群$\pi_1(\mathbb{R}P^n)$有两个元素，且当$n \ge 2$时，$S^n$是单连通的。在$\mathbb{C}P^n$中，当$1 \le K \le 4$时，距离为$\arccos|\langle z, w \rangle_{\mathbb{C}}|$（@ex:rgeo-cpn），最大值同样是$\frac{\pi}{2}$。当$n \ge 2$时，同调群$H_2(\mathbb{C}P^n) \cong \mathbb{Z}$与$S^{2n}$的同调群不同。
2. 商空间$M = S^n/\Gamma$完备且连通，$K = 1$。若其直径大于$\frac{\pi}{2}$，则由@thm:rtop-grove-shiohama可知它与$S^n$同胚，因而单连通。但$S^n \to M$是万有覆叠，且$\pi_1(M) \cong \Gamma \ne \{1\}$。
3. 设$a = d(p, x)$，$b = d(q, x)$，并设$u'$是从$x$到$q$的最短测地线的初始向量。由于$x$是临界点，存在$u \in \Gamma_x$满足$\langle u, u' \rangle \ge 0$。由@thm:rtop-toponogov
$$ 0 = \cos d(p, q) \ge \cos a \cos b + \sin a \sin b \cos\alpha \ge \cos a \cos b \ge 0 , $$
    因为 $0 < a, b \le \frac{\pi}{2}$。所以 $\cos a \cos b = 0$，且$a$和$b$之中有一个是 $\frac{\pi}{2}$。
4. 在这两个空间中：$p$，以及到$p$的距离为$\frac{\pi}{2}$的所有点。若$0 < d(p, x) < \frac{\pi}{2}$，则$x \notin \operatorname{Cut}(p)$，且$\Gamma_x$只有一个元素，所以$x$是正则的。设$d(p, x) = \frac{\pi}{2}$。在$\mathbb{R}P^n$中，从$x$到$p$有两条方向相反的最短测地线，所以$x$是临界点。在$\mathbb{C}P^n$中，设$x = [w]$和$p = [z]$，在复内积下$z \perp w$为单位向量。测地线$[\cos t \, w + \sin t \, e^{is} z]$从$x$到$p$，属于水平向量$e^{is}z$。若$v$在$w$处是水平的，则$\pm z$中有一个与它的实内积为$\ge 0$。所以$x$是临界点。许多距离最大的点都是临界点，且从$p$到某一点$q$的流不存在。
:::

::: solution exr:rtop-thousand
`TestThousandHinges`在`examples/G8/comparison`中实现了这一点。这些点是正态分布的随机点投影到椭球面上的结果。边长在$0.25$与$1.25$之间，所以$a + b < 2.5133$；角度在$0.05\pi$与$\pi$之间。步长为$h = 0.1$，距离误差低于$10^{-5}$。所有$1000$个终点距离都介于$\operatorname{side}_k$的值之间，分别在$k = 1.5625$和$k = 0.30864$时取到。第一个位置取$0$，第二个取$1$。位置从$0.0531$变到$0.9974$。所以在这个曲面上，两个界都几乎达到。
:::

::: solution exr:rtop-lean
在开区间上，该商的导数为$\frac{f'g - fg'}{g^2} \ge 0$。该区间是凸集，而凸集$\mathbb{R}$上的函数，若其导数在内部$\ge 0$，则函数递增。

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  apply monotoneOn_of_deriv_nonneg (convex_Ioo 0 b)
  · exact hf.continuous.continuousOn.div hg.continuous.continuousOn
      fun t ht => (hpos t ht).ne'
  · rw [interior_Ioo]
    exact fun t ht => ((hf t).div (hg t) (hpos t ht).ne').differentiableWithinAt
  · rw [interior_Ioo]
    intro t ht
    have h : deriv (fun t => f t / g t) t =
        (deriv f t * g t - f t * deriv g t) / g t ^ 2 :=
      deriv_div (hf t) (hg t) (hpos t ht).ne'
    rw [h]
    exact div_nonneg (hW t ht) (sq_nonneg _)
```
:::
