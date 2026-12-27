---
title: 谱不为空
---

一个复矩阵有特征值，因为它的特征多项式有根。一个算子没有特征多项式，而@ex:sptr-shift-no-eigenvalue表明它未必有特征值。本节证明其谱仍然非空。证明分为四个步骤，仅使用复分析中的格林定理（N2）。在本节中，$X$是一个复巴拿赫空间，满足$X \ne \{0\}$，且$T \in B(X)$。

## 第一步：预解式恒等式

::: proposition prop:sptr-resolvent-identity (预解式恒等式)
设$z$和$w$属于$T$的预解集。则
$$ R(z) - R(w) = (w - z) \, R(z) R(w) , $$ {#eq:sptr-resolvent-identity}
和 $R(z) R(w) = R(w) R(z)$。
:::

::: proof
在右边插入$(w - T) R(w) = I$，在左边插入$R(z) (z - T) = I$：
$$ R(z) - R(w) = R(z) \big( (w - T) - (z - T) \big) R(w) = (w - z) \, R(z) R(w) . $$
交换 $z$ 和 $w$。这得到 $R(w) - R(z) = (z - w) R(w) R(z)$。两个恒等式的和是 $0 = (w - z) \big( R(z) R(w) - R(w) R(z) \big)$，因此两个乘积在 $z \ne w$ 上一致。对于 $z = w$，无需证明。
:::

::: lean prop:sptr-resolvent-identity
:::

将@eq:sptr-resolvent-identity除以$z - w$，并令$z \to w$。由于预解式是连续的（@thm:sptr-closed-bounded），
$$ \frac{R(z) - R(w)}{z - w} = - R(z) R(w) \to - R(w)^2 . $$
所以预解式有复导数，其值在$B(X)$中。

## 第二步：柯西-黎曼方程

我们把算子转化为数。固定$x \in X$和有界泛函$f \in X^*$，在预解集上令$g(z) = f(R(z) x)$。写成$z = s + i t$，其中$s, t$为实数。函数$h$关于$z$满足柯西-黎曼方程，当且仅当$\partial h/\partial t = i \, \partial h/\partial s$。

::: lemma lem:sptr-cauchy-riemann (预解式满足柯西-黎曼方程)
1. 函数$g(z) = f(R(z) x)$在$T$的预解集上具有连续偏导数，且
$$ \frac{\partial g}{\partial s} = - f \big( R(z)^2 x \big) , \qquad \frac{\partial g}{\partial t} = - i \, f \big( R(z)^2 x \big) = i \, \frac{\partial g}{\partial s} . $$
2. 设$h$在开集$\Omega$上具有连续偏导数，且$\partial h/\partial t = i \, \partial h/\partial s$。设$0 < r_1 < r_2$，且$\Omega$包含闭环形区域$r_1 \le |z| \le r_2$。则这些平均值
$$ m(r) = \frac{1}{2 \pi} \int_0^{2\pi} h(r e^{i\theta}) \, d\theta $$
对$r = r_1$和$r = r_2$而言是相等的。
:::

::: proof
对于第1部分，将$f$应用于@eq:sptr-resolvent-identity，取$z = w + \tau$和$z = w + i \tau$，其中$\tau \to 0$为实数：
$$ \frac{g(w + \tau) - g(w)}{\tau} = - f \big( R(w + \tau) R(w) x \big) , \qquad \frac{g(w + i \tau) - g(w)}{\tau} = - i \, f \big( R(w + i \tau) R(w) x \big) . $$
由于$R$的连续性，这些值趋近于$- f(R(w)^2 x)$和$- i f(R(w)^2 x)$。偏导数是连续的，因为$|f(R(z)^2 x) - f(R(w)^2 x)| \le \lVert f \rVert \lVert R(z)^2 - R(w)^2 \rVert \lVert x \rVert$。

对于第2部分，开集$\Omega' = \Omega \setminus \{0\}$包含环形区域$\Gamma = \{ z : r_1 \le |z| \le r_2 \}$。在$\Omega'$上设$\varphi(z) = h(z)/z$。函数$1/z$满足柯西-黎曼方程，且乘积法则给出$\partial_t \varphi = (\partial_t h)/z + h \, \partial_t (1/z) = i \, \partial_s \varphi$。取$\Omega'$上的场$(P, Q) = (- i \varphi, \varphi)$。其旋度为
$$ \frac{\partial Q}{\partial s} - \frac{\partial P}{\partial t} = \partial_s \varphi + i \, \partial_t \varphi = \partial_s \varphi - \partial_s \varphi = 0 . $$
沿圆周$C_r$逆时针方向，有$z = r e^{i\theta}$，$ds = - r \sin\theta \, d\theta$和$dt = r \cos\theta \, d\theta$。因此$P \, ds + Q \, dt = - i \varphi (ds + i \, dt) = - i \varphi \cdot i z \, d\theta = h \, d\theta$。对场的实部和虚部在环形区域上应用格林定理（@thm:green-general），如@eq:green-annulus所示：
$$ 2 \pi \, m(r_2) - 2 \pi \, m(r_1) = \int_{C_{r_2}} P \, ds + Q \, dt - \int_{C_{r_1}} P \, ds + Q \, dt = \iint_\Gamma 0 \, dA = 0 . $$
:::

::: lean lem:sptr-cauchy-riemann
:::

均值$m(r)$是$h$在圆周上关于角度$\theta$的平均值。它不是 N5 的围道积分$\int h \, dz$，但第2部分对均值的作用，正如柯西定理在环形区域上对围道积分的作用一样。@fig:sptr-circles显示了矩阵对应的圆周。

::: example ex:sptr-means-diagonal (对角矩阵的均值)
设$T$为对角矩阵，对角元为$1$和$2$，设$x = (1, 1)$，并设$f(y) = y_1 + y_2$。则$g(z) = \frac{1}{z - 1} + \frac{1}{z - 2}$。对于$|z| = r > |a|$，几何级数$\frac{1}{z - a} = \sum_{n \ge 0} a^n z^{-n-1}$关于$\theta$一致收敛，且每一项的均值为$0$。对于$r < |a|$，$\frac{1}{z - a} = - \sum_{n \ge 0} z^n a^{-n-1}$，其均值为$-1/a$。因此，当$0 < r < 1$时$m(r) = -\frac32$；当$1 < r < 2$时$m(r) = -\frac12$；当$r > 2$时$m(r) = 0$。均值只在圆周与谱相交处改变。
:::

::: figure fig:sptr-circles {fig=n7-sptr-circles width=0.95}
左图：对角矩阵@ex:sptr-means-diagonal的谱$\{1, 2\}$（用点表示），以$0$为圆心、半径分别为$\frac12$、$\frac32$和$\frac52$的圆，以及用阴影表示的环形区域$\frac54 \le |z| \le \frac74$。右图：半径为$r$的圆上$g$的均值$m(r)$。在环形区域不含谱点的$r$的每个区间上，它是常数。
:::

## 第3步和第4步：均值的极限

::: theorem thm:sptr-nonempty (谱不为空)
设$X \ne \{0\}$为复巴拿赫空间，且$T \in B(X)$。则$\sigma(T)$非空。
:::

::: proof
假设$\sigma(T)$为空，因此预解集为$\mathbb{C}$。固定$x \in X$和$f \in X^*$，并令$g(z) = f(R(z) x)$。由@lem:sptr-cauchy-riemann可知，$g$在半径为$r$的圆周上的均值$m(r)$对所有$r > 0$都是同一个数$m$。

设$r \to 0$。函数$g$连续，因此在圆盘$|z| \le 1$上一致连续，且$g(r e^{i\theta}) \to g(0)$关于$\theta$一致成立。所以$m = g(0) = f(R(0) x)$。这里$R(0) = (-T)^{-1} = - T^{-1}$，因此$m = - f(T^{-1} x)$。

设$r \to \infty$。对于$r \ge 2 \lVert T \rVert$和$|z| = r$，@eq:sptr-neumann给出$\lVert R(z) \rVert \le 1/(r - \lVert T \rVert) \le 2/r$。因此对所有充分大的$r$，$|m| \le 2 \lVert f \rVert \lVert x \rVert / r$成立，且$m = 0$。

所以对一切$x \in X$和$f \in X^*$有$f(T^{-1} x) = 0$。取$x \ne 0$，它存在是因为$X \ne \{0\}$。于是$T^{-1} x \ne 0$。由第 4.3 节的范数化泛函的复形式（见@exr:hahn-complex-real），得到$f \in X^*$满足$f(T^{-1} x) = \lVert T^{-1} x \rVert \ne 0$。这是一个矛盾。
:::

::: lean thm:sptr-nonempty
:::

该证明两次用到复标量。柯西-黎曼方程比较沿$1$和$i$两个方向的导数，而圆$r e^{i\theta}$位于复平面中。8.1节的旋转表明，该定理对实标量不成立。8.7节利用 N5 的刘维尔定理给出更短的证明。

::: check chk:sptr-nonempty
1. 验证$X = \mathbb{C}$上$T = 0$的预解式恒等式。
2. 对于@ex:sptr-means-diagonal的矩阵，取$x = (1, 0)$和$f(y) = y_1$。求$r \ne 1$对应的$m(r)$。
3. 在@thm:sptr-nonempty的证明中，哪里用到了假设$X \ne \{0\}$？$X = \{0\}$上唯一的算子$\sigma(T)$是什么？
:::
