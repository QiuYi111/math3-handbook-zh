---
title: 商与模曲线
---

现在我们使$H/\Gamma$成为黎曼面，在椭圆点处也是。对模群的子群，我们加上尖点，得到紧曲面。然后就可以计算它的亏格。

## 图表

设$\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$是有限指数子群。由@prop:fuch-trace-types证明中的二次方程知，$\operatorname{PSL}(2, \mathbb{Z})$的抛物元素固定$\mathbb{P}^1(\mathbb{Q}) = \mathbb{Q} \cup \{ \infty \}$的点。每个这样的点都是$\sigma \infty$，其中$\sigma \in \operatorname{PSL}(2, \mathbb{Z})$，因为既约的$\frac{a}{c}$是$\infty$在矩阵下的像，该矩阵第一列为$(a, c)$。$\sigma T \sigma^{-1}$的某个幂属于$\Gamma$。所以$\mathbb{P}^1(\mathbb{Q})$是$\Gamma$的尖点集。使$\sigma T^h \sigma^{-1} \in \Gamma$成立的最小的$h \geq 1$是尖点$\sigma \infty$的*宽度*。设$X(\Gamma) = (H \cup \mathbb{P}^1(\mathbb{Q}))/\Gamma$。对$U_A = \{ \operatorname{Im} z > A \}$，集合$\sigma(U_A) \cup \{ \sigma \infty \}$、$A \geq 1$是$\sigma \infty$在$H \cup \mathbb{P}^1(\mathbb{Q})$中的基本邻域，且$X(\Gamma)$具有商拓扑。

::: theorem thm:fuch-quotient (半平面的商空间) {lean="none: Mathlib has no complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps"}
1. 设$\Gamma$是 Fuchs 群。则$H/\Gamma$是黎曼面，且$q \colon H \to H/\Gamma$是全纯的。若$|\Gamma_p| = m$，且$w$是满足$w(p) = 0$的圆盘坐标，则$w^m$是$q(p)$处的坐标卡，且$q$在$p$处的分歧指数为$m$。
2. 设$\Gamma$在$\operatorname{PSL}(2, \mathbb{Z})$中指数有限。则$X(\Gamma)$是紧黎曼面，包含$H/\Gamma$。在宽度为$h$的尖点$\sigma \infty$处，函数$e^{2 \pi i \sigma^{-1}(z)/h}$是一个坐标卡。
:::

::: proof
1. 映射$q$是开映射（@prop:spq-orbit-open），所以$H/\Gamma$具有可数基且连通。它是豪斯多夫空间，正如我们在@thm:fuch-poincare-polygon中证明的那样，对每一个菲克西亚群而言皆成立。取$U$绕$p$从@thm:fuch-discrete出发。$U$中的两个点在同一个轨道上，当且仅当一个旋转$w \mapsto \zeta w$带有$\zeta^m = 1$将其中一个点移动到另一个点，即当$w^m$相同时成立。因此$w^m$是从$q(U)$到一个圆盘的同胚。远离中心时，坐标变换局部上是若干全纯映射的复合：一个$m$次根的分支、一个$\Gamma$的元素以及一个幂函数。在中心处该变换是连续的，因此由@thm:laur-riemann-removable可知它是全纯的。

2. *尖点*。设 $M \in \operatorname{PSL}(2, \mathbb{Z})$ 有 $c \neq 0$。由 @eq:fuch-imaginary-part
$$ \operatorname{Im}(Mz) \leq \frac{\operatorname{Im} z}{c^2 (\operatorname{Im} z)^2} \leq \frac{1}{\operatorname{Im} z} . $$ {#eq:fuch-horoball}
所以$M U_1 \cap U_1 = \varnothing$，除非$M \infty = \infty$，而这时$M$是$T$的幂。若$\sigma \infty$和$\tau \infty$不在同一轨道中，对$M = \tau^{-1} \gamma \sigma$应用此结论。它表明没有任何$\gamma \in \Gamma$能使$\sigma U_1$与$\tau U_1$相交。若$K \subset H$是紧的，则由@eq:fuch-horoball知，所有$MK$的并上虚部有界。所以对大的$A$，$\gamma K$不与$\sigma U_A$相交。所以$X(\Gamma)$是豪斯多夫空间。$\sigma U_1$的两个点在同一$\Gamma$轨道中，恰好当某个$k \in \mathbb{Z}$的$\sigma T^{hk} \sigma^{-1}$把一个移到另一个。这意味着$e^{2 \pi i \sigma^{-1}(z)/h}$相同。所以该函数（在$\sigma \infty$处取值为$0$）是从一个邻域到圆盘的同胚。在$H$上它在$z$中局部双全纯，所以坐标变换是全纯的。

*紧性。* 设$\sigma_1, \dots, \sigma_\mu$代表陪集$\Gamma \sigma$。由@prop:fuch-modular-domain知，集合$\gamma \sigma_i F$覆盖$H$。所以$X(\Gamma)$是紧集$\sigma_i(F \cap \{ \operatorname{Im} z \leq 2 \})$的像与集合$\sigma_i(\{ \operatorname{Im} z \geq 2 \} \cup \{ \infty \})$的并。后者是尖点坐标卡中的闭圆盘。它们是有限个紧集。
:::

因此，不含椭圆元素的 Fuchsian 群给出所有双曲曲面，正如第 10.2 节所述。

::: definition def:fuch-modular-curve (模曲线) {lean="none: the definition uses the complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps, which Mathlib does not have"}
设$\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$是$N$的一个子群，它包含$\Gamma(N)$的像。紧黎曼曲面$X(\Gamma)$是$\Gamma$的**模曲线**。对于$\Gamma(1)$、$\Gamma_0(N)$和$\Gamma(N)$，我们分别记作$X(1)$、$X_0(N)$和$X(N)$。
:::

::: proposition prop:fuch-j-invariant (曲线 $X(1)$) {lean="none: the statement uses the modular curve and the Riemann sphere as complex manifolds, which Mathlib does not have"}
@def:ell-j-invariant的函数$j$给出双全纯映射$X(1) \to \mathbb{P}^1$，满足$j(i) = 1728$、$j(\rho) = 0$和$j(\infty) = \infty$。
:::

::: proof
N5 证明了$j$是全纯且不变的，并求出在$i$和$\rho$处的值。*$j$在$H/\operatorname{PSL}(2, \mathbb{Z})$上是单射的。* 设$j(\Lambda) = j(\Lambda')$。不变量$g_2$恰好在$j = 0$处为零，且恰好在$j = 1728$处为$g_3$。因此，由@eq:ell-scaling可知，我们可以对$\Lambda'$进行缩放，使得两个晶格具有相同的$g_2$和$g_3$。若$g_2 \neq 0$，先使$g_2$相等。然后$g_3^2$一致，因为$j$一致，而因子$c = i$改变$g_3$的符号并保持$g_2$。若$g_2 = 0$，则$0$对两个晶格都成立，我们使$g_3$相等。由@prop:ell-wp-laurent可知，该级数为$\wp(z) = z^{-2} + \sum_{n \geq 1} a_n z^{2n}$，其具有$a_1 = \frac{g_2}{20}$和$a_2 = \frac{g_3}{28}$。$z^{2n - 2}$在$\wp'' = 6 \wp^2 - \frac{1}{2} g_2$（@eq:ell-wp-second）中的系数给出$n \geq 3$
$$ \big( 2n (2n - 1) - 12 \big) a_n = 6 \sum_{k = 1}^{n - 2} a_k a_{n - 1 - k} . $$
所以$g_2$和$g_3$决定了所有$a_n$。函数$\wp$在$0$附近相等，因而处处相等，且有相同的极点。所以缩放后$\Lambda = \Lambda'$。由@prop:ell-similar-lattices，这些点在同一轨道中。

*尖点。* 在$\infty$处的坐标图中，函数$j$在去心圆盘$D^*$上单射。它遗漏了在$H/\operatorname{PSL}(2, \mathbb{Z})$的某个开集（避开$D^*$）上取到的值。由@thm:laur-casorati-weierstrass，该奇点不是本质奇点。所以$j$是$X(1) \to \mathbb{P}^1$上的全纯映射。除$j(\infty)$外，每个值至多取一次；不是分支点的值，其原像数等于次数。由@thm:brc-degree因$1$，$j$是双全纯的。它在$H$上有界，且取值$\infty$，所以$j(\infty) = \infty$。
:::

这也证明了@thm:ell-uniformization中未加证明的结论：$j$把$H$映满$\mathbb{C}$，并分离轨道。

## 亏格

::: theorem thm:fuch-genus-formula (模曲线的亏格) {lean="none: the proof uses the Riemann-Hurwitz formula and the modular curve as a surface, which Mathlib does not have"}
设$\Gamma$在$\operatorname{PSL}(2, \mathbb{Z})$中具有有限指数$\mu$。设$\nu_2$和$\nu_3$分别为来自阶为$2$和$3$的椭圆点的$H/\Gamma$上的点的个数，$\nu_\infty$为来自尖点的$X(\Gamma)$上的点的个数。$X(\Gamma)$的亏格为
$$ g = 1 + \frac{\mu}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3} - \frac{\nu_\infty}{2} . $$ {#eq:fuch-genus}
:::

::: proof
设$\pi \colon X(\Gamma) \to X(1)$由$H$的恒等映射诱导。由坐标图可知它是全纯的。若$z \in H$在$\operatorname{PSL}(2, \mathbb{Z})$中的稳定子平凡，则其轨道由$\mu$个$\Gamma$的轨道组成。所以$\pi$的次数为$\mu$。在$z$的像处，分歧指数是$z$在$\operatorname{PSL}(2, \mathbb{Z})$中的稳定子的阶除以$|\Gamma_z|$；在尖点处，它是$h$的宽度。

在$j = 1728$上，$\nu_2$个点的指数为$1$，其余为$2$。所以$\sum (e - 1) = \frac{1}{2} (\mu - \nu_2)$。在$j = 0$上，$\nu_3$个点的指数为$1$，其余为$3$，且$\sum (e - 1) = \frac{2}{3} (\mu - \nu_3)$。在$\infty$上，总和为$\mu - \nu_\infty$。$X(1)$的亏格为$0$，所以由@thm:brc-riemann-hurwitz,
$$ 2g - 2 = - 2 \mu + \frac{\mu - \nu_2}{2} + \frac{2 (\mu - \nu_3)}{3} + \mu - \nu_\infty = \frac{\mu}{6} - \frac{\nu_2}{2} - \frac{2 \nu_3}{3} - \nu_\infty . $$
:::

对于$\Gamma(7)$，有$\mu = 168$，且没有椭圆点。该群是正规的，且$T^h \in \Gamma(7)$当且仅当$7 \mid h$。所以每个尖点的宽度为$7$，且$\nu_\infty = \frac{168}{7} = 24$。因此$X(7)$的亏格为$1 + 14 - 12 = 3$。已知$X(7)$是克莱因四次曲线$x^3 y + y^3 z + z^3 x = 0$[@klein1879；@elkies1999]。这里不加证明地陈述这一结论，@exr:fuch-klein-modular可引向证明。

当$\Gamma_0(N)$时，这些数可以在有限集中计数。令$\mathbb{P}^1(\mathbb{Z}/N)$为二元组$c, d \in \mathbb{Z}/N$的等价类$(c : d)$的集合，其中$\gcd(c, d, N) = 1$，且对$\mathbb{Z}/N$的单位$u$有$(uc : ud) = (c : d)$。

::: proposition prop:fuch-x011 (曲线$X_0(N)$) as compact surfaces, which Mathlib does not have"}
1. 把$M$映到其第二行$(c : d)$的映射，给出从陪集$\Gamma_0(N) M$到$\mathbb{P}^1(\mathbb{Z}/N)$的双射。$\nu_2$是满足$(d : -c) = (c : d)$的点的个数，$\nu_3$是满足$(d : d - c) = (c : d)$的点的个数。$\nu_\infty$是$(c : d) \mapsto (c : c + d)$的循环个数，循环的长度就是宽度。
2. 设$N = p$为素数。则$\mu = p + 1$，$\nu_\infty = 2$；尖点有$\infty$和$0$，宽度分别为$1$和$p$。$\nu_2$和$\nu_3$分别是$x^2 + 1 = 0$和$x^2 - x + 1 = 0$在$\mathbb{F}_p$中解的个数。
3. $X_0(11)$有$\mu = 12$，$\nu_2 = \nu_3 = 0$，$\nu_\infty = 2$和亏格$1$。
:::

::: proof
1. $M' M^{-1}$的左下角元素为$c'd - d'c$。它模$N$等于$0$当且仅当$(c : d) = (c' : d')$。确实，设它有两种写法$0$和$xc + yd = 1$，令$u = xc' + yd'$。则模$N$有$uc = c'$和$ud = d'$，且$u$是单位，因为$\gcd(c', d') = 1$。反过来显然成立。每个类都出现。对满足$\gcd(c, d, N) = 1$的$c \in \{ 1, \dots, N \}$和$d$，选取$k$，使$c$没有素因子整除$d + kN$。由中国剩余定理，这可以做到，因为整除$c$和$N$的素数不整除$d$。于是$c$和$d + kN$构成某矩阵的第二行。

$X(\Gamma)$在$j = 1728$上的点是点$Mi$的轨道。由$\Gamma M \mapsto \Gamma M S$，它们对应于$i$的稳定子$\{ 1, S \}$在陪集$\Gamma M$上的轨道。点$Mi$对$\Gamma$是椭圆点，当且仅当$M S M^{-1} \in \Gamma$，即$\Gamma M S = \Gamma M$。乘以$S$把行$(c, d)$移到$(d, - c)$。同样，我们用$ST$，它固定$\rho$，并把$(c, d)$移到$(d, d - c)$。对于尖点$M \infty$，我们用$T$，它把$(c, d)$移到$(c, c + d)$，而宽度是满足$\Gamma M T^h = \Gamma M$的最小$h$。
2. $p + 1$个点是$(0 : 1)$和$(1 : x)$，其中$x \in \mathbb{F}_p$。$T$的映射固定$(0 : 1)$（$M = 1$的点），把$x$映到$x + 1$；这是一个长度为$p$的循环，包含$M = S$的点$(1 : 0)$。$S$的映射为$x \mapsto - \frac{1}{x}$，$ST$的映射为$x \mapsto \frac{x - 1}{x}$。它们分别把$(0 : 1)$映到$(1 : 0)$和$(1 : 1)$。
3. $\mathbb{F}_{11}$中的平方是$0, 1, 3, 4, 5, 9$。所以$-1 = 10$不是平方，$x^2 - x + 1$的判别式$-3 = 8$也不是平方。亏格为$1 + 1 - 0 - 0 - 1 = 1$。
:::

@fig:fuch-x011展示了$12$个$F$。

::: figure fig:fuch-x011 {fig=g6-fuch-x011 width=0.95}
$\Gamma_0(11)$的基本域由$12$个模域$F$的像组成：集合$F$本身（深色）和集合$S T^k(F)$，其中$-5 \leq k \leq 5$，它们到达实轴上的尖点$0$。
:::

由@cremona1997可知，曲线$X_0(11)$的方程为$y^2 + y = x^3 - x^2 - 10x - 20$。我们不证明这一点。

::: algorithm alg:fuch-genus ($X_0(N)$的亏格)
一个整数 $N \geq 1$。

输出：$\mu$、$\nu_2$、$\nu_3$、$\nu_\infty$以及$X_0(N)$的亏格$g$。
1. 列出$\mathbb{P}^1(\mathbb{Z}/N)$中的点$(c : d)$。设$\mu$为这些点的个数。
2. 设$\nu_2$和$\nu_3$分别为具有$(d : -c) = (c : d)$和具有$(d : d - c) = (c : d)$的点的个数。
3. 设$\nu_\infty$为$(c : d) \mapsto (c : c + d)$的循环个数。
4. 根据@eq:fuch-genus返回这些数和$g$。
:::

::: lean alg:fuch-genus
:::

它求出$N = 1$到$10$以及$12$、$13$、$16$、$18$、$25$的亏格$0$，还求出$N = 11$、$14$、$15$、$17$、$19$、$20$、$21$、$24$、$27$、$32$、$36$、$49$的亏格$1$。对其余所有$N \leq 100$，亏格至少为$2$，例如$N = 37$的亏格为$2$。这些计数有闭式[@diamond2005，第 3 章]，例如$\mu = N \prod_{p \mid N} (1 + \frac{1}{p})$。测试把结果与$N \leq 100$的程序比较。

::: check chk:fuch-quotients
1. 用手求$X_0(13)$的亏格。
2. 为什么$\Gamma(1)$在$X(1)$中只有一个尖点？它的宽度是多少？
3. 设$\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$的指数为$\mu$，且无椭圆元素。证明$\mu$能被$6$整除。
:::
