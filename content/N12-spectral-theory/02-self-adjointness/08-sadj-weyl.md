---
title: Weyl 择一定理
---

对于 $-i \frac{d}{dx}$，缺陷指数可以从 $e^{\pm x}$ 直接看出。对于半直线上的 $\tau = -\frac{d^2}{dx^2} + q$，方程 $\tau u = \pm i u$ 的解很少能写成闭合形式。1910 年，在抽象理论尚未建立之前，Weyl 找到了一种方法，无需求解方程即可判断这些解是否平方可积。

本节中，$q$ 在 $[0, \infty)$ 上是实值且连续的，并且 $\tau u = -u'' + q u$。对每个 $z \in \mathbb{C}$ 和每个点 $x_0 \ge 0$，方程 $\tau u = z u$ 是线性系统 $(u, u')' = (u', (q - z) u)$。根据 Picard–Lindelöf 定理（@thm:cmap-picard-lindelof），在 $[0, b]$ 的每个区间上，给定 $u(x_0)$ 和 $u'(x_0)$ 之后，方程在 $[0, \infty)$ 上有唯一解。所有解构成一个维数为 $2$ 的空间。对于同一方程的两个解 $u, v$，其 Wronskian 行列式 $W(u, v) = u v' - u' v$ 是常数，因为 $W' = u v'' - u'' v = 0$。

## 格林恒等式

对于在$[a, b]$上属于$C^2$类的函数$v, w$，定义$[v, w] = \bar v w' - \bar v' w$。两次分部积分得到格林恒等式
$$ \int_a^b \big( \bar v \, \tau w - \overline{\tau v} \, w \big) \, dx = [v, w](a) - [v, w](b) . $$ {#eq:sadj-green}
除符号外，这正是带有势函数的 @eq:sadj-boundary-form-interval；项 $q$ 抵消，因为 $q$ 是实数。

::: definition def:sadj-limit-point (极限点与极限圈)
若对某个 $z \in \mathbb{C}$，方程 $\tau u = z u$ 的每个解都属于 $L^2(0, \infty)$，则称表达式 $\tau$ 在 $\infty$ 处处于**极限圆情形**。否则，称它在 $\infty$ 处处于**极限点情形**。
:::

由于解在 $[0, \infty)$ 上连续，因此只需关注它们在 $\infty$ 附近的行为。这个定义看起来似乎依赖于 $z$。Weyl 定理表明，它并不依赖。

::: theorem thm:sadj-weyl-alternative (Weyl 择一定理)
1. 若$\tau u = z_0 u$的每一个解对于某个$z_0 \in \mathbb{C}$都包含在$L^2(0, \infty)$中，则$\tau u = z u$的每一个解对于每一个$z \in \mathbb{C}$都包含在$L^2(0, \infty)$中。
2. 对于 $\operatorname{Im} z \ne 0$，方程 $\tau u = z u$ 在 $L^2(0, \infty)$ 中有一个解 $u \ne 0$。在极限点情形下，这个解除了一个因子外是唯一的。
:::

::: proof
第一部分。设 $u_1, u_2$ 是方程 $\tau u = z_0 u$ 的解，满足 $W(u_1, u_2) = 1$，且都在 $L^2(0, \infty)$ 中；设 $u$ 解方程 $\tau u = z u$。则 $-u'' + (q - z_0) u = (z - z_0) u$。由常数变易法，对 $c \ge 0$，存在常数 $c_1, c_2$ 使得
$$ u(x) = c_1 u_1(x) + c_2 u_2(x) - (z - z_0) \int_c^x G(x, t) \, u(t) \, dt , \qquad G(x, t) = u_1(t) u_2(x) - u_1(x) u_2(t) . $$
（求两次导数即可验证；积分上限贡献的是 $W(u_1, u_2) = 1$ 乘以因子 $-(z - z_0) u(x)$。）设 $M_c = \max(\lVert u_1 \rVert_{L^2(c, \infty)}, \lVert u_2 \rVert_{L^2(c, \infty)})$，并设 $N(x) = \lVert u \rVert_{L^2(c, x)}$，它随 $x$ 增大。由 Cauchy–Schwarz 不等式，对 $c \le s \le x$ 有 $\big| \int_c^s G(s, t) u(t) \, dt \big| \le \big( |u_1(s)| + |u_2(s)| \big) M_c N(x)$。在 $s$ 中取 $L^2(c, x)$ 范数，得 $N(x) \le (|c_1| + |c_2|) M_c + 2 |z - z_0| M_c^2 N(x)$。由于当 $c \to \infty$ 时 $M_c \to 0$，可以选取 $c$ 使得 $2 |z - z_0| M_c^2 \le \frac{1}{2}$。于是对所有 $x \ge c$ 有 $N(x) \le 2 (|c_1| + |c_2|) M_c$，因此 $u \in L^2(c, \infty)$，并且 $u$ 在 $[0, c]$ 上连续。

第二部分将在下面借助 Weyl 圆证明。唯一性：若有两个线性无关的解都在 $L^2$ 中，那么所有解都会在其中，从而 $\tau$ 处于极限圆情形。
:::

## Weyl 圆

固定 $z = x + i y$，其中 $y > 0$，并固定一个角 $\alpha \in [0, \pi)$。设 $\theta$ 和 $\varphi$ 是方程 $\tau u = z u$ 的解，满足 $\theta(0) = \cos\alpha$、$\theta'(0) = -\sin\alpha$、$\varphi(0) = \sin\alpha$ 和 $\varphi'(0) = \cos\alpha$。则 $W(\theta, \varphi) = 1$，并且 $\varphi$ 满足条件 $\cos\alpha \, u(0) - \sin\alpha \, u'(0) = 0$。对 $m \in \mathbb{C}$，令 $\psi_m = \theta + m \varphi$。对 $[0, b]$ 应用 @eq:sadj-green，取 $v = w = \psi_m$。左边是 $(z - \bar z) \int_0^b |\psi_m|^2 = 2 i y \int_0^b |\psi_m|^2$，并且 $[\psi, \psi] = 2 i \operatorname{Im}(\bar \psi \psi')$。在 $0$ 处，$\operatorname{Im}(\bar \psi_m(0) \psi_m'(0)) = \operatorname{Im}\big( (\cos\alpha + \bar m \sin\alpha)(-\sin\alpha + m \cos\alpha) \big) = \operatorname{Im} m$。所以
$$ y \int_0^b |\psi_m|^2 \, dx = \operatorname{Im} m - \operatorname{Im}\big( \overline{\psi_m(b)} \, \psi_m'(b) \big) . $$ {#eq:sadj-weyl-identity}

::: lemma lem:sadj-weyl-circles (Weyl 圆)
对于 $b > 0$，集合
$$ D_b = \Big\{ m \in \mathbb{C} : y \int_0^b |\psi_m|^2 \, dx \le \operatorname{Im} m \Big\} = \big\{ m : \operatorname{Im}\big( \overline{\psi_m(b)} \, \psi_m'(b) \big) \ge 0 \big\} $$
是上半平面中的一个闭圆盘，半径为 $r_b = \big( 2 y \int_0^b |\varphi|^2 \big)^{-1}$。若 $b < b'$，则 $D_{b'} \subset D_b$。
:::

::: proof
这两种描述由 @eq:sadj-weyl-identity 得到一致。设 $Q(m) = \operatorname{Im}(\overline{\psi_m(b)} \psi_m'(b)) = \frac{1}{2i} [\psi_m, \psi_m](b)$。展开并利用 $[\varphi, \theta] = -\overline{[\theta, \varphi]}$，
$$ Q(m) = a |m|^2 + 2 \operatorname{Re}(e \, m) + d , \qquad a = \tfrac{1}{2i} [\varphi, \varphi](b) , \quad e = \tfrac{1}{2i} [\theta, \varphi](b) , \quad d = \tfrac{1}{2i} [\theta, \theta](b) , $$
其中 $a$ 和 $d$ 取实值。由 @eq:sadj-weyl-identity 取 $\varphi$ 本身（其中 $0$ 处的项为 $\operatorname{Im}(\sin\alpha \cos\alpha) = 0$），得 $a = -y P$，其中 $P = \int_0^b |\varphi|^2 > 0$。因此 $Q(m) \ge 0$ 等价于 $\big| m - \frac{\bar e}{y P} \big|^2 \le \frac{|e|^2 - a d}{a^2}$。为计算右边，令 $M$ 为以 $(\theta(b), \theta'(b))$ 和 $(\varphi(b), \varphi'(b))$ 为列的矩阵，并设 $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。则对 $v, w$ 的列 $V, W$ 有 $[v, w](b) = \bar V^{\mathsf T} J W$，所以矩阵 $M^* J M$ 的元素为 $[\theta, \theta]$、$[\theta, \varphi]$、$[\varphi, \theta]$ 和 $[\varphi, \varphi]$。其行列式为 $[\theta, \theta][\varphi, \varphi] + |[\theta, \varphi]|^2 = |\det M|^2 \det J = |W(\theta, \varphi)|^2 = 1$。由于 $[\theta, \theta][\varphi, \varphi] = (2i)^2 a d = -4 a d$ 和 $|[\theta, \varphi]|^2 = 4 |e|^2$，这给出 $|e|^2 - a d = \frac{1}{4}$，因此 $D_b$ 是以 $\frac{\bar e}{y P}$ 为圆心、以 $\frac{1}{2 |a|} = \frac{1}{2 y P}$ 为半径的圆盘。对于 $m \in D_b$，有 $\operatorname{Im} m \ge y \int_0^b |\psi_m|^2 > 0$，因为 $\psi_m \ne 0$。在 $D_b$ 的第一种描述中，积分随 $b$ 增大，因此这些圆盘是嵌套的。
:::

现在完成 @thm:sadj-weyl-alternative 的证明。圆盘 $D_b$ 是紧致的且相互嵌套，所以它们的交集 $D_\infty$ 非空。若 $r_b \to 0$，交集是一个点；否则是半径为 $r_\infty > 0$ 的圆盘；故名由此来。对于 $m \in D_\infty$，对所有 $b$ 都有 $y \int_0^b |\psi_m|^2 \le \operatorname{Im} m$，所以 $\psi_m$ 是 $L^2(0, \infty)$ 中的一个非零解。对于 $\operatorname{Im} z < 0$，取复共轭：$\bar u$ 满足 $\tau \bar u = \bar z \bar u$，因为 $q$ 取实值。此外，$r_\infty > 0$ 当且仅当 $\varphi \in L^2(0, \infty)$。在这种情况下，$\varphi$ 和 $\psi_m$ 是两个线性无关的平方可积解，且 $\tau$ 处于极限圆情形。在极限点情形下，$r_\infty = 0$ 和 $\varphi \notin L^2(0, \infty)$。

::: algorithm alg:sadj-weyl-circle ($b$ 处的 Weyl 圆)
1. 输入：势函数 $q$，数 $z$ 满足 $y = \operatorname{Im} z > 0$，角 $\alpha$，点 $b$ 和步数 $N$
2. 令 $s = b / N$，并在 $x = 0$ 处令 $(\theta, \theta', \varphi, \varphi', P) = (\cos\alpha, -\sin\alpha, \sin\alpha, \cos\alpha, 0)$
3. 对 $j = 0, \dots, N - 1$，用经典 Runge–Kutta 方法将系统 $\theta'' = (q - z) \theta$、$\varphi'' = (q - z) \varphi$、$P' = |\varphi|^2$ 从 $js$ 推进到 $(j + 1)s$，共一步
4. 在 $b$ 处令 $e = \frac{1}{2i} \big( \bar\theta \varphi' - \bar\theta' \varphi \big)$
5. 返回圆心 $\frac{\bar e}{y P}$ 和半径 $\frac{1}{2 y P}$
:::

Go 函数 `WeylCircle` 实现了该算法。取 $z = i$、$\alpha = 0$ 和 $N = 4000 b$，在 $b = 2, 3, 6$ 处的半径分别为：当 $q = 0$ 时，依次为 $0.1741$、$0.0396$、$0.0006$；当 $0.3761$ 时，依次为 $0.3010$、$0.2437$、$q = -x^4$。

对于 $q = 0$，圆收缩到 $m = -\omega$，因为解 $e^{-\omega x}$ 在 $L^2$ 中，且 $\omega = \frac{1 - i}{\sqrt 2}$，等于 $\theta - \omega \varphi$。对于 $q = -x^4$，半径趋于一个正的极限，接近 $0.2$（@fig:sadj-weyl-circles）。

::: figure fig:sadj-weyl-circles {fig=n12-sadj-weyl-circles width=0.95}
韦伊圆$\partial D_b$用于$z = i$及条件$u(0) = 0$。左图：$q = 0$与$b = 1.5, 2, 3$；圆圈收缩至一点$\frac{-1 + i}{\sqrt 2}$，极限点情形。右图：$q = -x^4$与$b = 1.5, 2, 3, 6$；圆圈收缩至一个正半径的圆，极限圆情形。
:::

## 半直线上的自伴性

对于$\alpha \in [0, \pi)$，设$H_\alpha = \tau$在$u \in C^2[0, \infty)$上满足且在有界区域外恒为零，且满足$\cos\alpha \, u(0) - \sin\alpha \, u'(0) = 0$。对于两个这样的函数$[v, u](0) = 0$，因为$(u(0), u'(0))$和$(v(0), v'(0))$都是实向量$(\sin\alpha, \cos\alpha)$的倍数。所以@eq:sadj-green在某个大区间上成立，表明$H_\alpha$具有对称性。

::: corollary cor:sadj-weyl-self-adjoint (韦伊极限点判别法)
$H_\alpha$本质上是自伴的，当且仅当$\tau$在$\infty$处处于极限点情形。在极限圈情形下，$H_\alpha$的缺陷指数为$(1, 1)$，其自伴延拓构成一个圈，类似于$(0, 1)$上的动量。
:::

::: proof
设 $v \in D(H_\alpha^*)$与$H_\alpha^* v = \pm i v$。在有界区间$(a, b) \subset (0, \infty)$上，$H_\alpha$包含$\tau$于$C_c^\infty(a, b)$，其伴随算子为$\tau$在$H^2(a, b)$上，由@lem:sadj-weak-derivative与$m = 2$给出，如@ex:sadj-momentum-adjoint所示，并且@prop:sadj-sum-product。因此$v \in H^2(a, b)$，且$v'' = (q \mp i) v$连续：$v$是$\tau v = \pm i v$在$[0, \infty)$上的经典解。对于$u \in D(H_\alpha)$，@eq:sadj-green得出$0 = \langle v, \tau u \rangle - \langle \tau v, u \rangle = [v, u](0) = \overline{v(0)} u'(0) - \overline{v'(0)} u(0)$。若有一个$u$具有$(u(0), u'(0)) = (\sin\alpha, \cos\alpha)$，则这说明$v$满足$0$处的条件。所以$v$是$\varphi(\cdot, \pm i)$的倍数，即具有$\varphi(0) = \sin\alpha$和$\varphi'(0) = \cos\alpha$的解。

反过来，如果$\varphi(\cdot, \pm i) \in L^2(0, \infty)$，同样的恒等式表明它属于$\ker(H_\alpha^* \mp i)$。因此$n_\pm = 1$当$\varphi(\cdot, \pm i) \in L^2(0, \infty)$成立，否则为$n_\pm = 0$。由于$\varphi(\cdot, -i) = \overline{\varphi(\cdot, i)}$，故有$n_+ = n_-$。在@thm:sadj-weyl-alternative证明结束时，$\varphi(\cdot, i) \in L^2$恰好出现在极限圈情形下。@cor:sadj-essential-criterion完成了证明。在极限圈情形下，从$K_+$到$K_-$的酉映射构成一个圆，由@thm:sadj-extensions扩展后的映射也构成一个圆。
:::

在极限圈情形下，粒子可能到达无穷远，需要一个规则使其返回。一个有下界的势函数永远不会导致这种情况发生。

::: proposition prop:sadj-bounded-below (下有界的势)
若$q \ge -C$在$[0, \infty)$上对常数$C$成立，则$\tau$在$\infty$处为极限点情形。
:::

证明是 @exr:sadj-bounded-below。对于 $q = 0$，$-\frac{d^2}{dx^2}$在具有紧支集的$C^2$函数上，并在$0$处满足某个条件时，本质上是自伴的。

## 一个逃逸的粒子

::: example ex:sadj-quartic (势能 $-x^4$)
设 $q(x) = -x^4$。我们证明 $u'' = -x^4 u$（即方程 $\tau u = 0$）的每一个实数解都是 $O(1/x)$，因此所有解均在 $L^2(0, \infty)$ 中，且 $\tau$ 属于极限圆情形。设
$$ H = \frac{u'^2}{x^2} + x^2 u^2 + \frac{2 u u'}{x^3} = \Big( \frac{u'}{x} + \frac{u}{x^2} \Big)^2 + u^2 \Big( x^2 - \frac{1}{x^4} \Big) \qquad (x \ge 1) . $$
对$u'' = -x^4 u$求导并使用它，所有项都抵消，只剩下$H' = -\frac{6 u u'}{x^4}$。对于$x \ge 2$，第二种形式得到$u^2 \le \frac{2H}{x^2}$。它也得到$\big| \frac{u'}{x} + \frac{u}{x^2} \big| \le \sqrt{H}$，所以$\frac{|u'|}{x} \le \sqrt{H} + \frac{|u|}{x^2} \le 2 \sqrt{H}$。因此$|H'| \le \frac{12 \sqrt 2 \, H}{x^4} \le \frac{17 H}{x^4}$。由格罗沃尔论证可知$H(x) \le H(2) e^{17 / 24}$成立于$x \ge 2$，所以$u^2 \le \frac{2H}{x^2}$是可积的。复解的实部和虚部都是实解。
:::

经典地，能量为 $E \ge 0$、哈密顿量为 $p^2 + q(x)$ 的粒子通过 $x' = 2 \sqrt{E + x^4}$ 运动，因此从 $x = 1$ 到达 $\infty$ 所需时间最多为 $\int_1^\infty \frac{dx}{2 x^2} = \frac{1}{2}$（@fig:sadj-escape）。在 $\infty$ 处的边界条件说明了量子粒子如何返回。

::: figure fig:sadj-escape {fig=n12-sadj-escape width=0.85}
经典运动具有能量 $0$ 来自 $x = 1$。在势能 $-x^4$ 中，粒子沿 $x(t) = \frac{1}{1 - 2t}$ 运动，并在 $t = \frac{1}{2}$ 处到达无穷远（虚线）。在势能 $-x^2$ 中，它沿 $x(t) = e^{2t}$ 运动，且在任意时刻都处于有限位置。
:::

## 平方反比势

设$q$在$(0, \infty)$上连续，可能在$0$附近无界。则$\tau$在$0$处为极限圈情形，当且仅当$\tau u = z u$的每一个解均属于$L^2(0, 1)$，且@thm:sadj-weyl-alternative在$0$处成立：第1部分的证明中，以$c \to 0$代替$c \to \infty$。

::: proposition prop:sadj-inverse-square (平方反比势)
设$q(x) = \frac{c}{x^2}$在$(0, \infty)$上，且$c$为实数。则$\tau$在$0$处为极限点情形当且仅当$c \ge \frac{3}{4}$。
:::

证明是 @exr:sadj-inverse-square。方程 $\tau u = 0$ 的解为 $x^a$，其中 $a(a - 1) = c$，即
$$ a_\pm = \frac{1}{2} \pm \sqrt{\frac{1}{4} + c} , $$ {#eq:sadj-inverse-square-exponents}
当且仅当$x^a \in L^2(0, 1)$时$a > -\frac{1}{2}$成立。指数$a_+ \ge \frac{1}{2}$始终是良好的，而$a_- > -\frac{1}{2}$表示$c < \frac{3}{4}$（@fig:sadj-inverse-square）。

::: figure fig:sadj-inverse-square {fig=n12-sadj-inverse-square width=0.85}
解$x^a$的指数$a_\pm = \frac{1}{2} \pm \sqrt{\frac{1}{4} + c}$与$c \ge -\frac{1}{4}$的关系（$-u'' + \frac{c}{x^2} u = 0$）。解$x^a$在$0$附近、虚线$a = -\frac{1}{2}$之上（阴影区域）平方可积。下支在$c = \frac{3}{4}$处离开阴影区域；圆点标出$c = 0$、$\frac{3}{4}$和$2$。
:::

::: check chk:sadj-weyl
1. 检验 @eq:sadj-weyl-identity 是否符合 $q = 0$、$z = i$、$\alpha = 0$ 和 $m = \frac{-1 + i}{\sqrt 2}$，令 $b \to \infty$。
2. 求 $a_\pm$ 的指数，针对 $c = -\frac{3}{16}$，并在 $0$ 处判断情况。
:::
