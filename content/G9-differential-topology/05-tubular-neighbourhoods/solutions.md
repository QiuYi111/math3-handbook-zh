---
title: 答案与解法
---

## 自我检测

::: answer chk:tubn-opening
1. 不是。环面是可定向的，因此其中每条闭曲线都是双侧的。
2. 这条带子是莫比乌斯带，因为$C \cdot C = 1$在$\mathbb{R}P^2$中的一条直线上成立。其余部分是一个圆盘。$S^2$中赤道周围的带子之外的部分由两顶帽子组成，对径映射使它们互换。
3. 圆环带得到两部分。莫比乌斯带得到一部分：由$\nu_C$中的向量$v \neq 0$组成的集合是连通的，因为$v$绕一圈后变成$-v$。
:::

::: answer chk:tubn-tubes
1. 两次。在第3步中，若$E(z, v) = E(z', v')$成立，它就限定了$z$与$z'$的距离，因此这两对点都落在$E$为单射的同一个集合里。对于性质2，它使点$z_j$保持有界。$|v|$的一个界限定了$z + v$到$z$的距离。但$E(z, v)$是$\rho(z + v)$，而收缩映射$\rho$又把这个点移动了一次，移动距离未知。
2. 取$e((x, 0), v) = (x, v)$为一个竖直向量$v$。它的像是$(0, 1) \times \mathbb{R}$，而闭管$(0, 1) \times [-c, c]$在$\mathbb{R}^2$中并不闭。满足$x = 0$或$x = 1$的极限点缺失。
3. $f(z, w) = w$，正则值为$1$。
4. 不行。该函数的梯度会是一个无零点的法向量场，因此法丛将是平凡的。但它实际上是莫比乌斯带。
:::

::: answer chk:tubn-isotopy
1. 速度是常向量$y - x$，它定义在轨迹上，即在$\mathbb{R}^n \times \mathbb{R}$中点$(x + t(y - x), t)$构成的线段上。该定理把它延拓成一个具有紧支集的场。
2. 速度是轨迹$M \times J$上的一个函数。在轨迹上，两个点分别是$(F_0(x), 0)$和$(F_1(x'), 1)$，并且它们不同。
3. 不能。由@thm:tubn-isotopy-extension可知，同痕给出一个环境同痕$\Phi$。映射$\Phi_t$把一对曲线映到另一对，而环绕数（linking number）是定义它的映射的同伦不变量（@def:oint-linking-number）。在同痕过程中，两个圆始终不相交，因此该数为$1$。
4. 打的结那部分的中间部分对应参数$u = \frac1t$。$k(u - \frac1t) + (\frac1t, 0, 0)$关于$t$的导数是$\frac{1}{t^2} (k'(u - \frac1t) - \mathbf{e}_1)$。在这个参数处，导数是$\frac{1}{t^2} (k'(0) - \mathbf{e}_1)$。
:::

::: answer chk:tubn-uniqueness
1. $f_t(z, y) = (z + t^2y^2, \ \frac1t(ty + zt^2y^2)) = (z + t^2y^2, \ y + tzy^2)$，且$f_0(z, y) = (z, y)$。
2. 映射$e_1^{-1} \circ e_0$只有在$e_0$的取值落在$e_1$的像中时才有意义。这一点在$S$附近成立，但在整个$\nu_S$上不成立。第1步把$e_0$收缩进这一区域。
3. 向量丛$\nu_S$就是向量空间$T_pM$。推论指出，围绕$p$的、由管状邻域得到的两个闭圆盘相差一个固定$p$的环境同痕。
4. 在第1步中，一个数$r$必须对所有$z \in S$都适用。最后，同痕延拓定理需要$\overline{D}_c\nu_S$是紧致的。
:::

::: answer chk:tubn-gluing
1. 例如对$y \in S^{n-1}$和$0 \leq s < 1$取$\kappa(y, s) = (1 - \frac{s}{2})y$。它的像是集合$|x| > \frac12$。高度函数是$b(x) = 1 - |x|^2$，因为$db(-y) = 2$在$y \in S^{n-1}$处成立。
2. 第一个是环面，第二个是克莱因瓶。给$[0, 1] \times S^1$赋予乘积定向。方向$\partial/\partial s$在$s = 1$处指向外，在$s = 0$处指向内，因此两个圆的边界定向相反。映射$(1, w) \mapsto (0, w)$将它们的定向反转，因此满足@prop:tubn-gluing第4部分的规则。第二个映射不满足。
3. 这里$c = 2$，且$a = 7 \equiv 1$模$2$。所以$M_A \cong L(2, 1) = \mathbb{R}P^3$。
4. 它使用了@thm:tubn-collar的第二部分，这部分需要紧致的边界。
:::

::: answer chk:tubn-discs
1. 在第1步中，等价类是连通分支的并。如果$M$有多个连通分支，两个圆盘的中心可能位于不同的分支中，并且没有环境同痕能把一个移到另一个。
2. 从$f$到$f_1$不存在这样的同痕，因为环境同痕保持定向，而$R$反转定向。两者的像都是同一个集合$D^2$，所以对这两个像来说，常值同痕就可以了。
3. 对角矩阵，对角元为$1, 1, 1, -1$。
4. 由@cor:tubn-disc-complement可以去掉单位球。剩下的部分是$\{ |x| \geq 1 \} \cong S^{n-1} \times [0, \infty)$。把它取两份，用$S^{n-1}$的微分同胚$\varphi$粘合起来，得到$S^{n-1} \times \mathbb{R}$。为了看出这一点，在第一份上取恒等映射，在第二份上取$\varphi^{-1} \times \mathrm{id}$。
:::

::: answer chk:tubn-corners
1. 对于正方形，边是$\{0, 1\} \times [0, 1]$和$[0, 1] \times \{0, 1\}$，而$C$由四个角组成。对于圆柱，边是$S^1 \times [0, 1]$和$D^2 \times \{0, 1\}$，且$C = S^1 \times \{0, 1\}$。
2. $q(1, 1) = (0, \sqrt2)$和$q(3, 4) = \frac15(-7, 24)$。$q(s, t)$的长度是$\sqrt{s^2 + t^2}$，与之前相同。
3. 像是直线$b = 0$。映射$q^{-1}$把这条直线映成一条转了直角的曲线。如果$q^{-1}$在$\mathbf{0}$处光滑，那么$a \mapsto q^{-1}(a, 0)$在$a = 0$处就只有一个导数。但是两个单侧导数分别是$(0, -1)$和$(1, 0)$。
4. 函数$u$在$s = 0$以及所有$t$上为零，因此在$(y, 0, 0)$处有$\partial u/\partial t = 0$。同样，$\partial v/\partial s = 0$成立，因为对$t = 0$有$v = 0$。
:::

::: answer chk:tubn-ehresmann
1. 场的提升。如果$p|_{\partial E}$在$x$处是临界的，那么$\partial E$在$x$处的切向量都不是某个$\partial_i$上的提升。一个不沿$\partial E$的场，它的流线会离开$E$。
2. 不行。球面是单连通的，因此映射$f \colon S^2 \to \mathbb{R}/\mathbb{Z}$可以提升为$\tilde{f} \colon S^2 \to \mathbb{R}$（@cor:covr-simply-connected-lift）。这个提升函数有最大值，而在最大值处$d\tilde{f} = 0$，所以$df = 0$。
3. 所有纤维都微分同胚，因此每个纤维都只有一个点，于是$p$是双射。由于维数相同，每个$dp$都是同构，并且$p$的逆是光滑的。
:::

::: answer chk:tubn-computing
1. 设中心为$\mathbf{0}$。对球面上的$x, y$，有$|y - x|^2 = 2r^2 - 2\langle x, y \rangle$。$y - x$的法向分量的长度是$|\langle y - x, x/r \rangle| = (r^2 - \langle x, y \rangle)/r$。所以对所有点对都有$\varrho(x, y) = r$，可达性是$r$。
2. 它是$\frac12$。曲率给出$1$。最短的瓶颈是两个圆之间的间隙，长度为$1$。
3. 可达性至多为$0.7$。没有下界：在两个样本点之间，曲线可以急剧弯曲，或者靠近自身。
4. 曲率。它的最大值是$a/b^2$，在长轴两端取得，并且$1/\kappa = b^2/a < b$。短轴给出$\beta/2 = b$。
:::

## 练习题

::: solution exr:tubn-circle-tube
设$S$的中心为$\mathbf{0}$。对$z \in S$令$n = z/r$，并设$\mathbf{e}$是垂直于$P$的单位向量。

1. 在$z$处的法向量是$an$，方向为$a \in \mathbb{R}$和$E(z, an) = (r + a)n$。对于$|a| < r$，数值$r + a$为正，因此点$y = (r + a)n$决定了$n = y/|y|$和$a = |y| - r$。若$c > r$，则在每个$z$处允许向量$-rn$，且所有这些向量都趋于$\mathbf{0}$。所以$E$在$c \leq r$时是单射的。对于$c = r$，像集是$\{ y \in P : 0 < |y| < 2r \}$，是一个不含中心的圆盘。
2. 法向量是 $an + b\mathbf{e}$ 和 $E(z, an + b\mathbf{e}) = (r + a)n + b\mathbf{e}$。若 $a^2 + b^2 < r^2$，则 $r + a > 0$，且该点确定了 $n$、$a$ 和 $b$，如前所述。对于 $c > r$，点 $\mathbf{0}$ 有多个前像。因此，最大的 $c$ 也是 $r$。像集是距离 $S$ 小于 $r$ 的所有点的集合。这是一个开实心环面，其孔洞已闭合：它不与轴 $\mathbb{R}\mathbf{e}$ 相交，而仅点 $\mathbf{0}$ 是轴上的极限点。
3. 在$P$中，中心及具有$|y| \geq 2r$的点。在$\mathbb{R}^3$中，所有到$S$的距离至少为$r$的点。
:::

::: solution exr:tubn-pullback-normal
1. 设$k$为$Z$的余维数。由@thm:trnv-preimage-boundary知，$S$是余维数为$k$的子流形，且$T_zS$是$T_{f(z)}Z$在$df_z$下的原像。对于$v \in \nu_S$在$z$处，令$b_z(v)$为$df_z(v)$在$T_{f(z)}N$中的法向分量，相对于$T_{f(z)}Z$。若$b_z(v) = \mathbf{0}$，则$df_z(v) \in T_{f(z)}Z$，因此$v \in T_zS$。由于$v$垂直于$S$，故$\mathbf{0}$。两个法向空间的维数均为$k$，所以$b_z$是同构映射。映射$(z, v) \mapsto (z, b_z(v))$是光滑的，因此它是从$\nu_S$到$\nu_Z$的拉回（@lem:vbd-fibrewise-iso）的同构映射。
2. 取$Z = \{c\}$。丛$\nu_Z$是单点$T_cN$上的向量空间，其拉回为$S \times T_cN$。
3. $S^2$在$z \in C$处的切平面是与$z$正交的空间。$g|_{S^2}$在$z$处的微分在这个平面上就是与$\operatorname{grad} g(z)$的乘积。这个微分不是$0$，因为$\operatorname{grad} g(z)$不是$z$的倍数。所以在$C$附近，曲线是$g|_{S^2}$的正则水平集，第 2 部分适用。$S^2$中每条闭曲线的断言是@prop:mint-one-sided，因为$S^2$是可定向的：曲线是双侧的，而带有无零点截面的线丛是平凡的。
:::

::: solution exr:tubn-klein-annulus
@ex:tubn-klein-curves中映射生成由这些映射组成的群，
$$ g(x, y) = (x + k, \ (-1)^k y + l) , \qquad k, l \in \mathbb{Z} , $$ {#eq:tubn-klein-group}
且$\mathbb{R}^2 \to K$是覆盖。设$\gamma \colon \mathbb{R} \to K$为$C$的一个周期为$1$的参数化，该参数化在$[0, 1)$上单射，并具有$\gamma'(t) \neq \mathbf{0}$，且设$\gamma(0) \notin A$。这可行，因为$C \cap A$是有限的。设$\tilde{\gamma} = (x(t), y(t))$为一个提升。则对所有$t$，有$\tilde{\gamma}(t + 1) = g(\tilde{\gamma}(t))$，其中有一个群的映射$g$。

*带状区域。* 设$J$为$\mathbb{R}^2$绕直角旋转所得，并设$n(t) = J\tilde{\gamma}'(t)$。这是提升曲线的法向量。$g$的线性部分是矩阵$G = \operatorname{diag}(1, (-1)^k)$，且$JG = (-1)^kGJ$。因此$n(t + 1) = JG\tilde{\gamma}'(t) = (-1)^k G n(t)$。若$k$为偶数，则$n$给出$C$的一个处处非零的法向场，带状区域是圆环。若$k$为奇数，则$C$的每个法向场都具有形式$\mu(t)n(t)$，其中$\mu(t + 1) = -\mu(t)$。因此$\mu$有零点，法向丛不平凡，带状区域是莫比乌斯带。

*交叉点。* $C$与$A$的公共点属于$t \in (0, 1)$，其$x(t) \in \mathbb{Z}$。在这些$t$处，由于曲线横截相交，有$x'(t) \neq 0$。因此，$x(t)$的整数部分在此变化$1$或$-1$，其他地方都不变。从$t = 0$到$t = 1$，总共变化$k$。所以公共点的个数与$k$的奇偶性相同。

*四条曲线。* $y = 0$和$y = \frac12$的像与$A$相交一次，它们的带状区域都是莫比乌斯带。$y = \frac14$的像与$A$相交两次，一处在$(0, \frac14)$，一处在$(1, \frac14)$的像处，后者是$(0, -\frac14)$。它的带状区域是圆环。第四条曲线是$A$本身。它不与$A$横截相交，但它是曲线$x = s$当$s \to 0$时的极限。这些曲线不与$A$相交，因此它们的带状区域都是圆环。由@prop:tubn-framed可知，$A$的带状区域也是圆环，其中$g = x$。
:::

::: solution exr:tubn-move-point
1. 从$p$到$q$的线段是凸集$B$的紧子集。设$\lambda \colon \mathbb{R}^n \to [0, 1]$在$B$内光滑，支集紧，且在该线段上$\lambda = 1$。由@lem:tubn-time-flow知，场$V(y) = \lambda(y)(q - p)$的流是支撑在$B$内的环境同痕。曲线$p + t(q - p)$满足$0 \leq t \leq 1$的方程，所以$\Phi_1(p) = q$。
2. 由中值定理得$|\lambda(y) - \lambda(y')| \cdot |q - p| \leq c|y - y'|$。因此$|\Phi_t(y) - \Phi_t(y')| \geq (1 - c)|y - y'|$，且$\Phi_t$是单射。同样有$|d\Phi_t(w)| \geq (1 - c)|w|$，所以微分可逆，且$\Phi_t$的像是开集。像也是闭集，因为$\Phi_t$在紧集外是恒等映射。因此$\Phi_t$映到$\mathbb{R}^n$上，且由反函数定理知它是微分同胚。另外有$\Phi_0 = \mathrm{id}$，因为$h(0) = 0$，且$\Phi_1(p) = p + (q - p) = q$。
3. 设 $d = |q - p| < R$，并选取 $c$ 满足 $d/R < c < 1$。则 $c/d > 1/R$。因此存在一个在 $\mathbb{R}$ 上取值于 $[0, c/d]$ 的光滑函数 $\beta$，其在 $(0, R)$ 中具有紧支集，且积分值为 $1$。定义 $\lambda(y) = 1 - \int_0^{|y - p|} \beta(s) \, ds$。它在 $p$ 附近是 $1$，在 $B$ 的边界附近以及在 $B$ 外部是 $0$。其梯度的模长为 $\beta(|y - p|) \leq c/d$。
:::

::: solution exr:tubn-double-mobius
1. 定义两个从$X$到$K$的映射：
$$ i_1(x, v) = \bigl[ x, \tfrac{v}{4} \bigr] , \qquad i_2(x, v) = \bigl[ x, \tfrac12 - \tfrac{v}{4} \bigr] . $$ {#eq:tubn-double-klein}
它们是良定义的。对第一个映射，$(x + 1, -\frac v4)$等价于$(x, \frac v4)$。对第二个映射，$(x + 1, \frac12 + \frac v4)$等价于$(x, -\frac12 - \frac v4)$，也等价于$(x, \frac12 - \frac v4)$。$K$中的点有代表元满足$-\frac14 \leq y < \frac34$，且$|y| \leq \frac14$和$\frac14 \leq y \leq \frac34$分别是$i_1$和$i_2$的像。映射$i_1$和$i_2$是嵌入，其像为两个有公共边界的闭区域，公共边界是$y = \pm \frac14$的像。当$v = 1$时，两个映射都给出$y = \frac14$。当$v = -1$时，它们给出$y = -\frac14$和$y = \frac34$，二者等价。因此$i_1 = i_2$在$\partial X$上成立，两者合起来给出同胚$D(X) \to K$。取$X$的领圈$v = \pm(1 - s)$。在$K$的坐标图$y$中，$y = \frac14$附近的双侧领圈是$y = \frac14 + \frac s4$，$y = -\frac14$附近的双侧领圈是$y = -\frac14 - \frac s4$。因此该同胚是微分同胚。两条核心曲线是$y = 0$和$y = \frac12$的像。缝是$y = \frac14$的像，是一条长为$2$的闭曲线。
2. 设$W$为莫比乌斯带去掉一个开圆盘。它的欧拉示性数是$0 - 1 = -1$，圆的欧拉示性数是$0$。由@thm:exc-mayer-vietoris得$\chi(D(W)) = 2 \cdot (-1) - 0 = -2$。表面$D(W)$是紧致的、连通且无边界的，且包含一个莫比乌斯带。它不可定向，由@cor:cw-distinct-surfaces可知，它同胚于表面$N_4$，即四个射影平面的和。它也是第一部分中的克莱因瓶去掉两个圆盘后，将两个边界圆圈粘合而成的表面。
:::

::: solution exr:tubn-double-bounds
1. 设$\chi \colon [0, 1) \to [0, 1]$光滑，在$s \leq \frac13$上满足$\chi(s) = 1$，在$s \geq \frac23$上满足$\chi(s) = 0$。令$b(\kappa(y, s)) = \chi(s)s + 1 - \chi(s)$，并在$\partial X \times [0, \frac23]$的像之外令$b = 1$。该像是紧集，因此是闭集，所以$b$光滑。它在$\partial X$之外为正，在$s \leq \frac13$时等于$s$。
2. 集合$X'$在$X \times \mathbb{R}$中闭，且在第二个因子上有界，因此是紧集。设$(x, s) \in X'$。若$x \notin \partial X$，则$X \times \mathbb{R}$在$(x, s)$附近是无边流形。函数$f = b(x) - s^2$在该处以$0$为正则值：在零点处$s^2 = b(x) > 0$，所以$\partial f/\partial s = -2s \neq 0$。因此在$(x, s)$附近，$X' = \{ f \geq 0 \}$是带边流形，边界为$f = 0$。若$x = y \in \partial X$，则$s = 0$。在$(y, 0)$附近，集合$X'$是$\{ (\kappa(y', \sigma), s) : \sigma \geq s^2 \}$。条件$\sigma \geq 0$由$\sigma \geq s^2$推出。因此在$\partial X \times \mathbb{R} \times [0, \infty)$中$(y', s, \sigma - s^2)$是坐标，且$X'$在那里是带边流形，边界为$\sigma = s^2$。
3. 设$g \colon [0, \frac13) \to [0, \frac13)$是光滑函数，在$0$附近有$g(t) = t^2$，当$t \geq \frac14$时$g(t) = t$，当$t > 0$时$g'(t) > 0$。例如，取$g = \mu t^2 + (1 - \mu)t$，其中光滑函数$\mu$从$1$下降到$0$。于是$g' = 2\mu t + (1 - \mu) + \mu'(t^2 - t)$，且没有任何一项是负的。把接缝附近的$D(X)$中的点写成$(y, t)$，其中$|t| < \frac13$，位于双边领@eq:tubn-bicollar内，且$t = -s$，使得$t \geq 0$是第一个副本。令
$$ \Theta(y, t) = \Bigl( \kappa(y, g(|t|)), \ \operatorname{sign}(t) \sqrt{g(|t|)} \Bigr) , $$ {#eq:tubn-double-boundary}
而在其他点处取$\Theta(x) = (x, \pm\sqrt{b(x)})$，在第一个副本上取$+$。当$|t| \geq \frac14$时，两条规则一致。该映射是到集合$s^2 = b(x)$上的双射。在$b > 0$处它是微分同胚，因为平方根光滑且$g' > 0$。在缝附近它是$(y, t) \mapsto (\kappa(y, t^2), t)$，在那里$(y, s)$是$\partial X'$上的坐标。因此$\Theta$是微分同胚。
4. 当$n \geq 1$时有$S^n = D(D^n)$；环面是圆环面的加倍，克莱因瓶是莫比乌斯带的加倍（@exr:tubn-double-mobius）。
:::

::: solution exr:tubn-hopf-boundary
*准备。* 设$\kappa$为$\partial X$的邻域。在$\partial X$附近，该场沿$\partial/\partial s$有分量，而在$s = 0$处为负。由于$\partial X$是紧致的，因此在$s \leq \varepsilon$处该分量也为负，且存在某个$\varepsilon > 0$。设$\chi(s)$在$s \leq \varepsilon/3$处为$1$，在$s \geq 2\varepsilon/3$处为$0$。在$V$处将其替换为$(1 - \chi)V - \chi \, \partial/\partial s$。沿$\partial/\partial s$的分量仍保持为负，因此没有新的零点，旧零点的索引不变。所以我们可以假设在$\partial X$附近$V = -\partial/\partial s$成立。

1. 空间$D(X)$是一个紧致流形，而$X$是通过折叠得到的它的一个退化。因此，$X$的同调是$D(X)$同调的一个和项，且所有的贝蒂数都是有限的。$X$的两个副本是来自双邻域的开邻域的变形退化，它们的交集是$\partial X$。根据@thm:exc-mayer-vietoris，秩的交错和为$\chi(\partial X) - 2\chi(X) + \chi(D(X)) = 0$。
2. 在双环@eq:tubn-bicollar中，第一个副本是$s \leq 0$，其中$V$在双环的坐标上是$+\partial/\partial s$。在第二个副本中取$-V$，它也是$+\partial/\partial s$。两个区域拼合成为一个连续的区域在$D(X)$上。零点$p$属于$V$会产生两个零点，其指标分别为$\operatorname{ind}_p(V)$和$\operatorname{ind}_p(-V) = (-1)^n \operatorname{ind}_p(V)$，因为$S^{n-1}$的反点映射的度为$(-1)^n$。由@thm:oint-poincare-hopf及第一部分
$$ (1 + (-1)^n) \sum_p \operatorname{ind}_p(V) = 2\chi(X) - \chi(\partial X) . $$ {#eq:tubn-hopf-double}
对于偶数 $n$，流形 $\partial X$具有奇数维且无边界。因此 $\chi(\partial X) = 0$由 @prop:pdual-odd-euler得出，结论成立。（若 $\partial X = \emptyset$，则使用 @thm:oint-poincare-hopf本身。）
3. 设$n$为奇数。流形$X'$的维度@exr:tubn-double-bounds为偶数$n + 1$。设$U(x, s) = (V(x), cs)$带有$c > 0$。

*$U$方向向外。* 我们有$X' = \{ s^2 - b(x) \leq 0 \}$，因此必须证明在方向$U$上，$s^2 - b$的导数在$s^2 = b(x)$处为正。它是$2cs^2 - db(V) = 2c \, b(x) - db(V(x))$。在$\partial X$附近，我们有$db(V) = -1$，所以它至少为$1$。在$X$的其余部分，函数$b$具有正的最小值，而$db(V)$是有界的，因此对于大的$c$，它为正。

*零点。* 它们是满足$V(p) = \mathbf{0}$的点$(p, 0)$。下面证明$\operatorname{ind}_{(p, 0)}(U) = \operatorname{ind}_p(V)$。在坐标图中，令$B' \subset \mathbb{R}^{n+1}$为$(p, 0)$附近一个不含其他零点的闭球，并令$B = B' \cap \mathbb{R}^n$。如同@lem:oint-index-diffeo的证明，在$B$附近存在光滑的$G$，它可以任意接近$V$，其在$B$中的零点$p_i$都是非退化的。于是$\operatorname{ind}_p(V)$等于$\det dG_{p_i}$的符号之和。若$G$足够接近$V$，则从$(V, cs)$到$(G, cs)$的同伦在$\partial B'$上没有零点。$(G, cs)$在$B'$中的零点就是点$(p_i, 0)$，且该处的行列式为$c \det dG_{p_i}$。所以@lem:oint-direction给出相同的和。

*结尾。* 对$X'$用第2部分可知，指数之和为$\chi(X')$。映射$(x, s) \mapsto (x, (1 - t)s)$始终落在$X'$中，并将它收缩到$X \times \{0\}$。所以$\chi(X') = \chi(X)$。

4. 在$D^n$处，场$V(x) = x$指向外侧，其唯一的零点具有索引$1 = \chi(D^n)$。若$V$指向内侧，则$-V$指向外侧，且$\sum_p \operatorname{ind}_p(V) = (-1)^n \chi(X)$。
:::

::: solution exr:tubn-euler-sum
1. 设$M^\circ$为$M$去掉开圆盘。流形$M$是$M^\circ$与一个闭圆盘的并集，二者在$S^{n-1}$处相交。由@thm:exc-mayer-vietoris$\chi(M) = \chi(M^\circ) + 1 - \chi(S^{n-1})$，同样的结论也适用于$N$。和$M \# N$是$M^\circ$与$N^\circ$的并集，二者在$S^{n-1}$处相交。所以
$$ \chi(M \# N) = \chi(M^\circ) + \chi(N^\circ) - \chi(S^{n-1}) = \chi(M) + \chi(N) - 2 + \chi(S^{n-1}) . $$ {#eq:tubn-euler-sum}
最后 $\chi(S^{n-1}) + \chi(S^n) = 2$，因为其中一数是 $2$，另一数是 $0$。
2. 取$k$个$\mathbb{R}P^2$时，得到$k - 2(k - 1) = 2 - k$。取$k$个$\mathbb{C}P^2$时，得到$3k - 2(k - 1) = k + 2$。
3. 在维数$4$中，与$\mathbb{C}P^2$作和使$\chi$增加$1$，与$S^1 \times S^3$作和使它减少$2$，因为$\chi(S^1 \times S^3) = 0$。从$S^4$开始，此时$\chi = 2$。取$j$个$\mathbb{C}P^2$和$l$个$S^1 \times S^3$时，该数为$2 + j - 2l$。对$m \geq 2$，取$l = 0$和$j = m - 2$。对$m < 2$，取$j \in \{0, 1\}$，其中$j \equiv m$模$2$，并取$l = (2 + j - m)/2$。
:::

::: solution exr:tubn-collar-field
1. 用局部坐标图$U_i$覆盖$X$，并配备一个从属的单位划分$(\psi_i)$。在与$\partial X$相交的半空间坐标图中令$V_i = \partial/\partial x_n$，在其他坐标图中令$V_i = \mathbf{0}$。定义$V = \sum_i \psi_i V_i$。在$\partial X$上的任意一点，若某向量的最后一个分量为正，则该向量指向内部，每个坐标图中皆如此。这样的向量的凸组合仍是一个指向内部的向量。因此$V$沿$\partial X$指向内部。
2. 设 $y \in \partial X$。在围绕 $y$ 的图表中，将 $V$ 延拓为定义在 $\mathbb{R}^n$ 的某个开子集上的光滑场。其流 $\theta_s(x)$ 在 $x$ 附近于 $y$ 和 $|s| < \varepsilon_y$ 处有定义且光滑，由 @thm:vff-fundamental-flows 给出。若使 $\varepsilon_y$ 及其邻域足够小，则 $V$ 的最后一个分量在所有点 $\theta_s(x)$ 上为正。因此，对于 $x \in \partial X$，$\theta_s(x)$ 的最后一个坐标在 $s > 0$ 时为正，在 $s < 0$ 时为负。特别地，$\theta_s(x) \in X$ 对于 $s \geq 0$ 成立。在 $X$ 中，$V$ 的积分曲线若起点相同，则彼此一致，因此局部映射可以拼合。有限多个邻域覆盖 $\partial X$，而 $\varepsilon$ 是这些邻域数量中的最小值 $\varepsilon_y$。
3. $\theta$在$(y, 0)$处的微分在$T_y\partial X$上是恒等映射，并把$\partial/\partial s$映到内向向量$V(y)$。所以它是同构。由反函数定理，延拓后的映射是$\mathbb{R}^n$中$(y, 0)$的邻域与$y$的邻域之间的微分同胚。由第2部分，它把$s \geq 0$映到$X$，把$s < 0$映到外部。所以在$(y, 0)$附近，映射$\theta \colon \partial X \times [0, \varepsilon) \to X$是到$X$的某个开子集上的微分同胚。

假设对任意$\varepsilon' > 0$，$\theta$在$\partial X \times [0, \varepsilon')$上都不是单射。则存在点$(y_j, s_j) \neq (y_j', s_j')$，它们的像相同，且满足$s_j, s_j' \to 0$。取子列后，$y_j \to y$且$y_j' \to y'$。取极限得$y = y'$。所以当$j$很大时，两点都落在$(y, 0)$的同一邻域内；在该邻域内$\theta$是单射，矛盾。所以当$\varepsilon'$足够小时，映射$\theta$在$\partial X \times [0, \varepsilon')$上是单射的局部微分同胚，且$\kappa(y, s) = \theta_{\varepsilon's}(y)$是领。
:::

::: solution exr:tubn-proper-diffeo
1. 当$n = 0$时，无须证明。当$n \geq 1$时，由@thm:tubn-ehresmann，$p$是满射，而且它是具有有限个叶片的覆盖映射。空间$\mathbb{R}^n$连通且单连通，因此基空间的恒等映射有一个提升$\sigma \colon \mathbb{R}^n \to \mathbb{R}^n$，满足$p \circ \sigma = \mathrm{id}$，并且经过任意点$x$（@cor:covr-simply-connected-lift）。于是$\sigma \circ p$和$\mathrm{id}$是$p$的两个提升，它们在$x$处相等，所以二者相等。因此$p$是双射。每个$dp$都是同构，所以$p$是微分同胚。
2. 假设$p \colon \mathbb{R}^n \to \mathbb{R}^m$是$n > m \geq 1$的真浸没。纤维$F = p^{-1}(\mathbf{0})$是$n - m \geq 1$维紧致无边流形，且非空。映射$H(x, t) = (1 - t)x$把$F$收缩到$\mathbb{R}^n$中，且$F \times [0, 1]$的像是紧的。所以$p \circ H$的取值落在一个立方体$Q = (-R, R)^m$内。@thm:tubn-ehresmann的证明对这个立方体也适用，因为底空间只有一个坐标图：在$Q$上取$\chi = 1$。所以存在微分同胚$\Psi \colon F \times Q \to p^{-1}(Q)$，满足$\Psi(x, \mathbf{0}) = x$。令$\operatorname{pr}$为从$F \times Q$到$F$的投影。映射$\operatorname{pr} \circ \Psi^{-1} \circ H_t$是从$F$的恒等映射到常值映射的同伦。所以$F$是可缩的。由@prop:mint-contractible，这对正维数、无边的紧致流形是不可能的。
3. 映射$(x, y) \mapsto (e^x \cos y, e^x \sin y)$的行列式为$e^{2x} \neq 0$，且$(0, 0)$与$(0, 2\pi)$有相同的像。它不是真映射。
:::

::: solution exr:tubn-two-discs
1. 把$\varphi$提升为光滑函数$g$，满足$\varphi(e^{i\theta}) = e^{ig(\theta)}$。则$g' \neq 0$处处成立，且$g(\theta + 2\pi) = g(\theta) + 2\pi d$，其中$d$是整数。由于$g$单调，所以$d \neq 0$。若$|d| \geq 2$，则$g$在$(0, 2\pi)$的某点取值为$g(0) + 2\pi$或$g(0) - 2\pi$，从而$\varphi$不是单射。所以$d = \pm 1$，且$g'$与$d$同号。令$g_t(\theta) = (1 - t)g(\theta) + t \, d\theta$。它的导数与$d$同号，并且$g_t(\theta + 2\pi) = g_t(\theta) + 2\pi d$。所以$g_t$把长度为$2\pi$的区间双射到这样的区间上，并给出$S^1$的微分同胚$\varphi_t$。我们有$\varphi_0 = \varphi$，且$\varphi_1$是$w \mapsto w$或$w \mapsto \bar{w}$。
2. 由第1部分及@prop:tubn-isotopic-gluing，我们可以假设粘合映射是恒等映射或反射。反射可延拓到$D^2$上。所以该命题的第2部分取$\alpha = \mathrm{id}$，且$\beta$为反射，就说明两种情形得到同一个流形。对恒等映射，结果是$D(D^2) = S^2$。
3. 设$\varphi_1$为第 1 部分同痕的终点。它延拓为$D^2$的一个等距映射$L$。映射$\varphi_t \circ \varphi_1^{-1}$将$\varphi \circ \varphi_1^{-1}$带到恒等映射。如同@eq:tubn-collar-twist中所述，$D^2$中$S^1$的一个领邻域给出$D^2$的一个微分同胚$\Psi$，它在$S^1$上等于$\varphi \circ \varphi_1^{-1}$，在内部为恒等映射。于是$\Psi \circ L$延拓$\varphi$。
:::

::: solution exr:tubn-one-form
1. 固定 $x_0 \in M$，令 $f(x)$为 $\int_{x_0}^x \alpha$沿任意路径对 $\mathbb{Z}$的类。两条路径相差一个闭合曲线，因此 $f$是良定义的。在每个点 $\alpha = dg$附近，存在一个光滑函数 $g$，且 $f$等于 $g$加上一个常数。所以 $f$是光滑的且满足 $f^*(dt) = \alpha$。由于 $\alpha$没有零点，$f$是一个子浸没。流形 $M$是紧致的，因此 $f$是纤维丛，由 @thm:tubn-ehresmann所构成。
2. 如果所有积分都是$0$，那么$\alpha = dg$在$M$上成立，其中$g$是一个函数；并且，在$g$的最大点处，该形式为零。所以该群是$d\mathbb{Z}$，其中$d \geq 1$。

*情形 $d = 1$.* 选取 $M$ 上的一个度量。属于 $\alpha$ 的向量场 $V$，除以 $|\alpha|^2$ 后具有 $\alpha(V) = 1$。其流 $\theta_s$ 对所有时间存在，且 $f(\theta_s(x)) = f(x) + s$。设 $x$ 和 $x'$ 是同一纤维上的两点，设 $\gamma$ 是 $M$ 中从 $x$ 到 $x'$ 的一条路径。数 $\int_\gamma \alpha$ 是一个整数 $k$，因为 $f(x) = f(x')$。存在一条闭合曲线，其积分值为 $-k$，并有一条路径从 $x'$ 出发再返回，起点为 $x'$。将其加到 $\gamma$ 上。因此我们可以假设 $\int_\gamma \alpha = 0$。设 $a(t)$ 为 $\alpha$ 沿 $\gamma$ 从 $0$ 到 $t$ 的积分。路径 $t \mapsto \theta_{-a(t)}(\gamma(t))$ 保持在纤维内，因为 $f(\gamma(t)) = f(x) + a(t)$。它从 $x$ 走到 $x'$，因为 $a(0) = a(1) = 0$。所以该纤维是连通的。

一般情形。形式$\alpha/d$给出一个映射$f_1$，其纤维连通，且$f = m \circ f_1$在$m(t) = d \cdot t$上满足$\mathbb{R}/\mathbb{Z}$。每个点在$m$下的原像有$d$个。因此，$f$的一个纤维是$d$个$f_1$的纤维的并集，这些纤维是闭的、互不相交且连通的。
3. 这里 $f(x, y) = 2x + 4y$ 模 $1$。类 $(p, q)$ 的一个环的积分是 $2p + 4q$，因此 $d = 2$，且 $f_1(x, y) = x + 2y$。映射 $f$ 在 $c$ 处的纤维由两条闭合曲线 $x + 2y = \frac c2$ 和 $x + 2y = \frac{c + 1}{2}$ 模 $1$ 构成。这两条曲线都是直线，方向为 $(-2, 1)$。
:::

::: solution exr:tubn-homology-spheres
1. 对于一个紧致连通定向的$n$维流形，群$H_0$和$H_n$是$\mathbb{Z}$。对于$0 < k < n$，@thm:pdual-closed给出$H_k \cong H^{n-k}$。因此由@prop:tubn-sum-homology可知$H_k(M \# N) \cong H_k(M) \oplus H_k(N)$适用于$0 < k < n$。该和等于$0$当且仅当两个项都是$0$。
2. 设$M^\circ$为$M$去掉开圆盘。它是$M$去掉一点的变形退化，因此由@prop:trnv-complement得$\pi_1(M^\circ) \cong \pi_1(M)$，因为点的余维数为$n \geq 3$。同样的结论也适用于$N$。将$M^\circ$和$N^\circ$在$M \# N$中增厚为带有双邻域的开集。它们的交集是$S^{n-1} \times (-1, 1)$，对于$n \geq 3$而言是单连通的。所以@thm:svk-van-kampen给出自由积。
3. 设$P_k$是$k$个$P$的连通和。由第1部分可知，它是同调球面，由第2部分可知，其群是$k$个$G$的自由积。从这个自由积到$G$的同态是一个$k$元组的同态$G \to G$。这样的同态个数为$h^k$，其中$h$是同态$G \to G$的个数。它有限，因为$G$有限，且$h \geq 2$，因为单位元与平凡同态不同。因此，群$\pi_1(P_k)$对于不同的$k = 1, 2, 3, \dots$互不同构，且没有两个流形$P_k$是同胚的。
:::

::: solution exr:tubn-mapping-tori
1. 设$I$是长度不超过$1$的开区间，其在$\mathbb{R}/\mathbb{Z}$中的像为$U$。每个轨道在$U$上恰好有一个点位于$M \times I$。因此$M \times I \to p^{-1}(U)$是一个双射，其中$p([x, s]) = s$模$1$，且它是一个同胚，因为群的映射是连续可逆的。对于两个区间，从一种描述转换到另一种描述在交集的每部分上是$(x, s) \mapsto (f^k(x), s - k)$，且是光滑的。三个这样的区间覆盖整个圆，所以$T_f$是第二可数的。圆上不同点对应的两点具有不相交的邻域，且$U$上的两点也是如此。因此$T_f$是一个流形，映射$M \times I \to p^{-1}(U)$表明$p$是一个纤维丛，其纤维为$M$。
2. 设$f_t$是从$f_0 = f$到$f_1 = g$的同伦，对$t \leq 0$和$t \geq 1$保持不变。对于$0 \leq s \leq 1$，设$\psi_s = g^{-1} \circ f_{2 - 3s}$。它在$s \leq \frac13$处为恒等，在$g^{-1} \circ f$处对$s \geq \frac23$成立。将这一族扩展至所有$s \in \mathbb{R}$。
$$ \psi_s = g^{-1} \circ \psi_{s-1} \circ f . $$ {#eq:tubn-equivariant}
对于$s = 1$，该规则给出$g^{-1} \circ f$，这与第一个定义一致。该族在每个整数附近为常量，因此在$(x, s)$上是光滑的。设$\Psi(x, s) = (\psi_s(x), s)$在$M \times \mathbb{R}$上成立。它是一个双射且具有可逆微分，因此是一个微同胚。根据此规则，$\psi_{s-1}(f(x)) = g(\psi_s(x))$成立。所以$\Psi$将配对$(f(x), s - 1)$映射到$(g(\psi_s(x)), s - 1)$，并将$f$的轨道映射到$g$的轨道。它给出了一个微同胚$T_f \to T_g$。
3. 由@exr:tubn-two-discs可知，我们只需考虑恒等变换和反射。恒等变换得到环面。对于反射，写出$w = e^{2\pi iy}$。点$(y, s)$、$(y + 1, s)$和$(-y, s - 1)$被识别，这构成了一个@ex:tubn-klein-curves的克莱因瓶，具有$x = s$。
4. 流形$E$是紧致的，因为$p$是良定义的。如同证明@thm:tubn-ehresmann中一样，在$E$上存在一个场$V$，满足$dp(V) = \partial/\partial t$。其流满足$p(\theta_s(x)) = p(x) + s$。令$F = p^{-1}(0)$。所有纤维是微分同胚的，因此$F \cong M$。映射$f = \theta_1|_F$是$F$上的微分同胚。映射$F \times \mathbb{R} \to E$$(x, s) \mapsto \theta_s(x)$是满射，因为$e = \theta_s(\theta_{-s}(e))$对$s$在类$p(e)$中成立。其微分是同构，因为$V$不切于纤维。若$\theta_s(x) = \theta_{s'}(x')$，则$s' = s - k$满足$k \in \mathbb{Z}$，且$x' = \theta_k(x) = f^k(x)$。因此它诱导了一个微分同胚$T_f \to E$。
:::

::: solution exr:tubn-rn-isotopic
1. 映射$f - tf(\mathbf{0})$是将某个流形同伦到一个保持$\mathbf{0}$不变的微分同胚，因此设$f(\mathbf{0}) = \mathbf{0}$。对于$0 < t \leq 1$，设$f_t(x) = \frac1t f(tx)$，它是$\mathbb{R}^n$上的一个微分同胚。根据微积分基本定理，$f(x) = B(x)x$具有光滑矩阵$B(x)$以及$B(\mathbf{0}) = df_{\mathbf{0}}$。所以$f_t(x) = B(tx)x$在$(x, t)$上是光滑的，且在$t = 0$处也光滑，而$f_0$是线性映射$df_{\mathbf{0}}$。其行列式为正。@lem:tubn-gl给出了一条从它到$I$的光滑可逆矩阵路径。用阶梯函数$h$连接这三部分。
2. 若同胚具有紧支集，则其在紧集外恒为恒等映射。但平移没有不动点。对于球体$B$，设$\lambda$为一个具有紧支集的光滑函数，在包含$B$和$B + \mathbf{e}_1$的球体内等于$1$。该更大的球体是凸的。因此，场$\lambda\mathbf{e}_1$的流将$x \in B$移动到$x + t\mathbf{e}_1$，持续时间为$0 \leq t \leq 1$。
3. 设$\overline{B}$为闭球。由第1部分可知，存在从恒等映射到$f$的同伦$f_t$，且该同伦由微分同胚构成。其在$\overline{B}$上的限制是从包含映射到$f|_{\overline{B}}$的紧致流形$\overline{B}$在$\mathbb{R}^n$中的嵌入同伦。由@thm:tubn-isotopy-extension可知，存在一个支撑在紧集上的环境同伦$\Phi$，且对所有$x \in \overline{B}$有$\Phi_1(x) = f(x)$。
:::

::: solution exr:tubn-tischler
*1 给出 2。设 $f \colon M \to \mathbb{R}/\mathbb{Z}$ 是一个满射，且 $\alpha = f^*(dt)$。这个形式是闭的，因为 $dt$ 是闭的，且它没有零点，因为 $df_x$ 对每个 $x$ 都是满射。

*2 给出 1。设 $\alpha$ 为无零点的闭合流形。紧致流形 $M$ 的上同调是有限生成的，正如 G5 在 @sec:pdual-consequences 中所述。因此 $H_1(M)$ 是一个有限群与一个自由阿贝尔群之和，其基为 $a_1, \dots, a_b$。由 @thm:shom-hurewicz 知，每个 $a_i$ 都是某条闭合曲线 $c_i$ 的类，且我们可以选择这条曲线为光滑的。由 @thm:drc-de-rham 知，存在闭合的 $1$-形式 $\beta_1, \dots, \beta_b$，在 $i = j$ 上满足 $\int_{c_i} \beta_j = 1$，在 $i \neq j$ 上满足 $0$。对于实数 $\varepsilon_j$，该形式
$$ \alpha' = \alpha + \sum_{j=1}^b \varepsilon_j \beta_j $$ {#eq:tubn-rational-form}
是闭合的，且$\int_{c_i} \alpha' = \int_{c_i} \alpha + \varepsilon_i$。选择一个度量。由于$M$是紧致的，$|\alpha|$有正的最小值，且$|\beta_j|$是有界的。因此对于足够小的$\varepsilon_j$，形式$\alpha'$没有零点。有理数是稠密的，所以我们可以选择足够小的$\varepsilon_i$，使得所有数$\int_{c_i} \alpha'$都是有理数。

设$q \geq 1$为一个公共分母。闭形式$q\alpha'$在闭曲线上的积分仅依赖于曲线在$H_1(M)$中的同伦类，且是一个同态。它在有限阶类上是$0$，在每一个$a_i$上是整数。因此，$q\alpha'$在所有闭曲线上的积分都是整数，且@exr:tubn-one-form给出了一个纤维化$M \to \mathbb{R}/\mathbb{Z}$。
:::

::: solution exr:tubn-reach-curves
1. `examples/G9/tubes`程序打印以下数值，此处保留六位数字。

| 曲线 | 输出 | $1/\kappa$ |
| --- | --- | --- |
| 椭圆 $(1, 1)$ | $1.000000$ | $1$ |
| 椭圆 $(2, 1)$ | $0.500004$ | $0.5$ |
| 椭圆 $(3, 1)$ | $0.333340$ | $0.333333$ |
| 椭圆 $(3, 2)$ | $1.333337$ | $1.333333$ |
| $r = 1 + 0.1 \cos 3t$ | $0.605001$ | $0.605$ |
| $r = 1 + 0.3 \cos 2t$ | $0.676001$ | $0.676$ |
| $r = 1 + 0.2 \cos 5t$ | $0.152405$ | $0.152381$ |
| 结 $(2, 3)$ | $0.831642$ | $1.430293$ |
| 结 $(2, 5)$ | $0.564406$ | $1.208041$ |
| 结 $(3, 5)$ | $0.534271$ | $1.380513$ |

瓶颈决定了三个结点：输出远小于$1/\kappa$，程序选取了曲线上两个相距很远的点。对于圆，这两个数值都是$1$。对于其余六条曲线，曲率起决定作用，最佳配对由相邻点构成。

2. 极坐标$\kappa = |r^2 + 2r'^2 - rr''| / (r^2 + r'^2)^{3/2}$下的曲线$r(t)$。在$t = 0$处，有$r = 1 + a$、$r' = 0$和$r'' = -ak^2$。在$t = \pi/k$处，有$r = 1 - a$、$r' = 0$和$r'' = ak^2$。因此取值是
$$ \frac{1 + a + ak^2}{(1 + a)^2} \quad \text{and} \quad \frac{|1 - a - ak^2|}{(1 - a)^2} . $$ {#eq:tubn-flower-curvature}
曲线在这两个角度处关于坐标轴对称。因此，曲率是关于$t$到这两个参数的距离的偶函数，其导数在那些位置为$0$。对$(0.1, 3)$，值为$2/1.21$和$0$。较大的那个给出$1/\kappa = 0.605$。对$(0.3, 2)$，值为$2.5/1.69$和$0.5/0.49$，所以$1/\kappa = 0.676$。对$(0.2, 5)$，值为$6.2/1.44$和$4.2/0.64$。这里第二个值较大，且$1/\kappa = 0.152381$：曲线在向内凹处弯曲得最厉害。这三个数都与表格一致。

3. 输出为 $0.536708$对应 $20$个点，$0.500370$对应 $200$个点，$0.500004$对应 $2000$个点。通过 @eq:tubn-ellipse-pair可使误差变为 $\frac34(1 - \cos\theta) \approx \frac38\theta^2$，误差与 $\theta = 2\pi/m$成正比，对应 $m$个点。因此，点数增加十倍，误差大约缩小为 $100$倍。
:::

::: solution exr:tubn-lean-flow
从点$\Phi(a, b, x)$出发、在时刻$b$的解，就是经过点$x$、在时刻$a$的解，由唯一性可知。因此，$\Phi(b, a, \cdot)$和$\Phi(a, b, \cdot)$互为逆运算。

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  have back : ∀ a b x, Φ b a (Φ a b x) = x := by
    intro a b x
    have h : (fun s => Φ b s (Φ a b x)) = fun s => Φ a s x :=
      ODE_solution_unique_univ (s := fun _ => Set.univ) (t₀ := b)
        (fun s => (hV s).lipschitzOnWith)
        (fun s => ⟨flow b (Φ a b x) s, Set.mem_univ _⟩)
        (fun s => ⟨flow a x s, Set.mem_univ _⟩)
        (start b (Φ a b x))
    have h' := congrFun h a
    simpa [start] using h'
  exact Function.bijective_iff_has_inverse.mpr ⟨Φ t 0, back 0 t, back t 0⟩
```

证明不需要紧支集。其假设是该解对所有时刻都有定义，而利普希茨常数保证唯一性。
:::
