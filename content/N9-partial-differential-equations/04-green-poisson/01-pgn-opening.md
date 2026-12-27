---
title: 一个点电荷
---

## 基本解

位于$\mathbb{R}^n$原点的一个小热源，每单位时间放出 1 单位的热量。状态是稳定的。那么在距离$r$处有多热？对每个$r$，每单位时间穿过半径为$r$的球面的热量是$1$。由对称性，球面上各点的通量相同，球面的面积为$n\omega_n r^{n-1}$。所以温度$\varphi(r)$满足
$$ -\varphi'(r) = \frac{1}{n \omega_n r^{n-1}} . $$ {#eq:pgn-flux-density}
积分一次得到$\varphi$加上一个常数。对于$n \ge 3$，我们选取常数，使得当$r \to \infty$时$\varphi(r) \to 0$。对于$n = 2$，这做不到，我们选取$\varphi(1) = 0$。

::: definition def:pgn-phi (拉普拉斯方程的基本解)
对于$x \in \mathbb{R}^n$，$x \ne 0$，设
$$ \Phi(x) = -\frac{1}{2\pi} \log |x| \ \ (n = 2) , \qquad \Phi(x) = \frac{1}{n(n - 2)\omega_n} \, |x|^{2 - n} \ \ (n \ge 3) . $$ {#eq:pgn-phi}
:::

::: lean def:pgn-phi
:::

在$\mathbb{R}^3$中，$\omega_3 = \frac{4\pi}{3}$，$\Phi(x) = \frac{1}{4\pi|x|}$。在平面上，当$|x| > 1$时$\Phi$为负。由@prop:plp-radial可知，函数在$x \ne 0$处是调和的。它的一阶导数为
$$ \nabla \Phi(x) = -\frac{x}{n \omega_n |x|^n} , \qquad |\nabla \Phi(x)| = \frac{1}{n \omega_n |x|^{n-1}} , $$ {#eq:pgn-gradient}
对所有$n \ge 2$成立。同一个函数在适当的单位下是点电荷$1$的电势，而$-\nabla\Phi$是该电荷的电场（@fig:pgn-opening）。从现在起我们使用电学的说法：位于点$a$的电荷$q$具有电势$q \, \Phi(x - a)$。

::: figure fig:pgn-opening {fig=n9-pgn-opening width=0.95}
（a）点电荷的电场$-\nabla \Phi$以及通过该电荷的平面内$\Phi$的等值线，其中$n = 3$。圆周上$\Phi$的取值等步长变化，所以圆周在靠近电荷处变密。（b）$\Phi(r)$，其中$n = 2$和$n = 3$。对于$n = 2$，当$r \to \infty$时，电势不会保持在任何有限数之上。
:::

::: example ex:pgn-flux (每个球面的通量)
在球面$\partial B(0, r)$上，外法向量是$\nu = \frac{x}{r}$，所以$\partial_\nu \Phi = \nabla\Phi \cdot \nu = -\frac{1}{n\omega_n r^{n-1}}$。它在球面上是常数，并且
$$ \int_{\partial B(0, r)} \partial_\nu \Phi \, dS = -1 \qquad \text{for each } r > 0 . $$ {#eq:pgn-flux}
如果$\Phi$能扩充为整个球上$C^2$类的函数，那么散度定理在这里会给出$0$。全部通量来自点$0$。
:::

由@prop:cvar-power-integrable，$|x|^{-a}$在$0$附近可积当且仅当$a < n$成立。所以$\Phi$和$\nabla\Phi$在$\mathbb{R}^n$上局部可积。二阶导数的大小为$|x|^{-n}$，它们不可积。所以我们不能把$\Delta$的两个导数都放在$\Phi$上。

## 泊松方程

按密度$f$分布的电荷是位于点$y$的许多小电荷$f(y) \, dy$之和。它的电势应当是各电势的积分。

::: definition def:pgn-newtonian (牛顿势)
设$f$在$\mathbb{R}^n$上连续，且在某个球外$f = 0$。函数$f$的**牛顿势**是
$$ u(x) = \int_{\mathbb{R}^n} \Phi(x - y) f(y) \, dy = \int_{\mathbb{R}^n} \Phi(z) f(x - z) \, dz . $$ {#eq:pgn-newtonian}
:::

::: lean def:pgn-newtonian
:::

积分收敛，因为$\Phi$是局部可积的，而$f$有界且在远处为零。方程$-\Delta u = f$是**泊松方程**。

::: theorem thm:pgn-newtonian (牛顿势满足泊松方程) {lean="none: Mathlib has no Newtonian potential and no derivative of a convolution with a singular kernel"}
设$f$在$\mathbb{R}^n$上属于$C^1$类，并且在某个球$B(0, R)$外$f = 0$。那么它的牛顿势$u$在$\mathbb{R}^n$上属于$C^2$类，且满足$-\Delta u = f$。对所有$i$和$j$，
$$ \partial_i u(x) = \int \partial_i \Phi(z) \, f(x - z) \, dz , \qquad \partial_j \partial_i u(x) = \int \partial_i \Phi(z) \, \partial_j f(x - z) \, dz . $$ {#eq:pgn-derivatives}
:::

::: proof
思路：把一阶导数放在$f$上，并在小球外通过散度定理把它移到$\Phi$上。然后把二阶导数放在$f$上。这样在$0$附近就不需要对$\Phi$的二阶导数积分。

*第一步.* 固定$\rho > 0$，令$|x| < \rho$。若$f(x - z) \ne 0$或$\nabla f(x - z) \ne 0$，则$|x - z| \le R$，所以$|z| < R' = R + \rho + 1$。设$M$是$|f|$和$|\nabla f|$的一个界。作为$x_i$的函数，被积函数$\Phi(z) f(x - z)$的导数为$\Phi(z) \, \partial_i f(x - z)$，它的绝对值在$|z| < R'$时至多为$M |\Phi(z)|$，在其他$z$时至多为$0$。这个界可积，且与$x$无关。由@thm:mct-parameter-derivative，
$$ \partial_i u(x) = \int \Phi(z) \, \partial_i f(x - z) \, dz . $$ {#eq:pgn-first-derivative}

*第二步.* 设$0 < \varepsilon < 1$，令$A_\varepsilon$为壳层$\varepsilon < |z| < R'$。对$z$有$\partial_i f(x - z) = -\frac{\partial}{\partial z_i} f(x - z)$。所以在$A_\varepsilon$上
$$ \Phi(z) \, \partial_i f(x - z) = \partial_i \Phi(z) \, f(x - z) - \frac{\partial}{\partial z_i} \big( \Phi(z) f(x - z) \big) . $$
在$A_\varepsilon$上对场$\Phi(z) f(x - z) e_i$应用散度定理@eq:plp-divergence。它在外球面附近为$0$。在内球面上，$A_\varepsilon$的外法向量是$-\frac{z}{\varepsilon}$。因此
$$ \int_{A_\varepsilon} \Phi(z) \, \partial_i f(x - z) \, dz = \int_{A_\varepsilon} \partial_i \Phi(z) \, f(x - z) \, dz + \int_{|z| = \varepsilon} \Phi(z) f(x - z) \, \frac{z_i}{\varepsilon} \, dS(z) . $$
最后一个积分的绝对值至多为$M \cdot |\Phi(\varepsilon e_1)| \cdot n\omega_n \varepsilon^{n-1}$。它在$n = 2$时为$M \varepsilon |\log \varepsilon|$，在$n \ge 3$时为$\frac{M \varepsilon}{n - 2}$，并且当$\varepsilon$时趋于$0$。由控制收敛定理，另外两个积分趋于$\mathbb{R}^n$上的积分，因为对$|z| < R'$而言$\Phi$和$\partial_i \Phi$都是可积的。这就是@eq:pgn-derivatives的第一个公式。

*第3步.* 在这个公式中，$x$只出现在$f$中。与第 1 步一样，被积函数关于$x_j$的导数在$|z| < R'$时绝对值至多为$M |\nabla \Phi(z)|$，在其他$z$时至多为$0$。这个界是可积的，于是我们得到第二个公式。函数$\partial_j f$是连续的，同一个界也允许对$x_k \to x$使用控制收敛定理。所以$u$的二阶导数是连续的。一阶导数和$u$也是如此。

*第4步.* 在@eq:pgn-derivatives中取$j = i$并相加：
$$ \Delta u(x) = \int \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = \lim_{\varepsilon \to 0} \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz . $$
在$A_\varepsilon$上，函数$\Phi$是调和的。所以场$f(x - z) \nabla \Phi(z)$关于$z$的散度为$-(\nabla f)(x - z) \cdot \nabla\Phi(z)$。在内球面$\nabla\Phi(z) \cdot \big( {-\frac{z}{\varepsilon}} \big) = \frac{1}{n\omega_n \varepsilon^{n-1}}$上，由@eq:pgn-gradient。散度定理给出
$$ \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = -\frac{1}{n \omega_n \varepsilon^{n-1}} \int_{|z| = \varepsilon} f(x - z) \, dS(z) = -M_f(x, \varepsilon) . $$ {#eq:pgn-small-sphere}
因为$f$是连续的，所以平均值$M_f(x, \varepsilon)$趋近于$f(x)$。因此$\Delta u(x) = -f(x)$。
:::

当$f$只是连续时，$u$属于$C^1$类，但二阶导数不一定存在。@gilbargtrudinger2001第 4 章有一个例子，它还表明对$f$加上赫尔德条件就足够了。

两个解相差一个调和函数，因此有许多解。对于$n \ge 3$，势满足$u(x) \to 0$，当$|x| \to \infty$时成立，因为$\Phi(x - y) \to 0$对$|y| \le R$一致成立。定义在$\mathbb{R}^n$上的调和函数，若在无穷远处趋于$0$，则是有界的；而@cor:plp-liouville表明它是$0$。所以对于$n \ge 3$，牛顿势是唯一趋于$0$的解。对于$n = 2$，当$|x|$很大时，它的性态像$-\frac{1}{2\pi} \big( \int f \, dy \big) \log |x|$。

## $-\Delta \Phi = \delta$的意义

设$\varphi \in C_c^\infty(\mathbb{R}^n)$，它是光滑函数，在某个球外恒为零。令$f(z) = \varphi(-z)$。$\Delta$的两个导数都可以按第1步的方式延拓到$f$，因此$\Delta u(0) = \int \Phi(z) \, \Delta\varphi(z) \, dz$。由@thm:pgn-newtonian可知，这等于$-f(0)$。因此
$$ \int_{\mathbb{R}^n} \Phi(z) \, \big( {-\Delta \varphi}(z) \big) \, dz = \varphi(0) \qquad \text{for all } \varphi \in C_c^\infty(\mathbb{R}^n) . $$ {#eq:pgn-delta}
这就是简写公式$-\Delta \Phi = \delta$的精确含义。N7定义了分布的导数，在那里$E = -\Phi$是$\Delta$的偏微分方程基本解。

## 一个均匀的球

::: example ex:pgn-uniform-ball (均匀球体的电势)
设$n = 3$，并且在$B(0, R)$上令$f = 1$，在其他地方令$f = 0$。我们把薄球壳的势加起来。由牛顿定理@eq:plp-newton，半径为$s$、厚度为$ds$的球壳质量为$4\pi s^2 \, ds$，势为$\frac{4\pi s^2 \, ds}{4\pi \max(s, |x|)}$。当$r = |x| \le R$时以及当$r \ge R$时，这给出
$$ u = \int_0^r \frac{s^2}{r} \, ds + \int_r^R s \, ds = \frac{R^2}{2} - \frac{r^2}{6} , \qquad u = \int_0^R \frac{s^2}{r} \, ds = \frac{R^3}{3r} . $$ {#eq:pgn-uniform-ball}
在球外，球的作用相当于位于球心、总质量为$\frac{4\pi}{3} R^3$的点电荷。球心处的势为$\frac{R^2}{2}$，等于球面上的势$\frac{R^2}{3}$的$\frac32$倍。

密度在球面上发生跃变 $r = R$，因此 @thm:pgn-newtonian在那里不成立。两个公式在 $r = R$处相等，它们的一阶导数也在 $-\frac{R}{3}$处相等。二阶导数在内部为 $-\frac13$，在外部为 $\frac23$。所以 $u$属于类 $C^1$，但不属于类 $C^2$，且 $-\Delta u = f$在球面之外成立。
:::

::: check chk:pgn-opening
1. 求$n = 4$时的$\Phi(x)$，其中$\omega_4 = \frac{\pi^2}{2}$。
2. 在证明的第2步中，边界项趋于$0$，但在第4步中它趋于$-f(x)$。小球上被积函数的大小是怎样的，才造成了这一差别？
3. 电荷$2$位于$a$，电荷$-1$位于$b$，两者都在$B(0, 1)$内。它们的势$u$通过$B(0, 1)$的电通量$-\nabla u$是多少？
:::
