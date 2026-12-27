---
title: Kruzkov的熵解
---

条件@eq:pcs-down谈的是沿光滑曲线的跃变。我们需要一个对任意有界可测的$u$都有意义的条件。它来自这个定律所忽略的一个微小效应。

## 来源：一种小黏度

真实的流体有摩擦，而司机会往前看，并对密度的变化作出反应。这类项中最简单的是$\varepsilon u_{xx}$，其中$\varepsilon > 0$很小：
$$ u_t + f(u)_x = \varepsilon u_{xx} . $$ {#eq:pcs-viscous-law}
这是一个多了一个项的热方程，跃变会立刻被抹平。假设$u^\varepsilon$是$C^2$类函数，是$t > 0$上的解，且对所有$\varepsilon$都有$|u^\varepsilon| \le B$，又当$\varepsilon \to 0$时几乎处处有$u^\varepsilon \to u$。

设$\eta \in C^2(\mathbb{R})$为凸函数，设$q$为一个满足$q' = \eta'f'$的函数。我们将@eq:pcs-viscous-law乘以$\eta'(u^\varepsilon)$。由链式法则
$$ \eta(u^\varepsilon)_t + q(u^\varepsilon)_x = \varepsilon \eta(u^\varepsilon)_{xx} - \varepsilon \eta''(u^\varepsilon) (u^\varepsilon_x)^2 \le \varepsilon \eta(u^\varepsilon)_{xx} . $$ {#eq:pcs-entropy-viscous}
我们不知道$\varepsilon (u^\varepsilon_x)^2$是否趋于$0$，而且在激波处它并不趋于零。但它的符号我们知道。乘以一个在$t > 0$上属于$C^2$类的测试函数$\psi \ge 0$，再分部积分：
$$ \iint \big( \eta(u^\varepsilon)\psi_t + q(u^\varepsilon)\psi_x \big) \, dx \, dt \ge -\varepsilon \iint \eta(u^\varepsilon)\psi_{xx} \, dx \, dt . $$
当$\varepsilon \to 0$时，右边趋于$0$。左边由控制收敛定理得到$u$的积分，所以它$\ge 0$。满足$\eta$凸且$q' = \eta'f'$的一对$(\eta, q)$称为熵及其通量。

Kruzkov 发现，带常数$k$的函数$\eta(u) = |u - k|$就足够了。这里$\eta' = \operatorname{sgn}(u - k)$，其中$\operatorname{sgn} 0 = 0$，通量为
$$ Q(u, k) = \operatorname{sgn}(u - k) \, \big( f(u) - f(k) \big) . $$ {#eq:pcs-kruzkov-flux}
这一对可以由光滑的一对取极限得到。设$\eta_\delta(u) = \sqrt{(u - k)^2 + \delta^2}$和$q_\delta(u) = \int_k^u \eta_\delta'(w)f'(w) \, dw$。当$\delta \to 0$时，$\eta_\delta(u) \to |u - k|$，且$\eta_\delta'(w) \to \operatorname{sgn}(w - k)$。所以由控制收敛定理有$q_\delta(u) \to Q(u, k)$，因为$|\eta_\delta'| \le 1$。

::: definition def:pcs-entropy-solution (熵解)
设 $f \in C^1(\mathbb{R})$，且设 $g$在 $\mathbb{R}$上有界且可测。函数 $u$在 $\mathbb{R} \times (0, \infty)$上为有界可测函数，若其是 @eq:pcs-law的**熵解**，则

1. 对每一个$k \in \mathbb{R}$以及定义在$\mathbb{R} \times (0, \infty)$上的测试函数$\psi \ge 0$
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt \ge 0 ; $$ {#eq:pcs-entropy}
2. 对每一个$R > 0$，$\int_{-R}^R |u(x, t) - g(x)| \, dx \to 0$在几乎所有的$t$上都等于$t \to 0$。
:::

::: lean def:pcs-entropy-solution
:::

第 2 部分说明数据是按什么意义取的。第 1 部分包含方程。若$|u| \le B$且$k = B$，则$|u - k| = B - u$且$Q(u, k) = f(B) - f(u)$。这些常数使积分$0$，且@eq:pcs-entropy变为$\iint (u\psi_t + f(u)\psi_x) \le 0$。对$k = -B$，我们得到$\ge 0$。因此对$\psi \ge 0$等号成立。每个测试函数都是两个这样的函数之差：若$0 \le \omega \in C^1$具有紧支集且$\omega \ge |\psi|$，则$\psi = (\psi + \omega) - \omega$。由@lem:pcs-start，每个熵解都是积分解。

常数是熵解，通过分部积分可得。两个简短公式将有所帮助。利用两个数的$\max$和$\min$，
$$ |u - k| = \max(u, k) - \min(u, k) , \qquad Q(u, k) = f(\max(u, k)) - f(\min(u, k)) . $$ {#eq:pcs-max-min}
特别地，$Q$是对称的。若$|u|, |k| \le B$，则$|Q(u, k)| \le M|u - k|$，其中$M$是@eq:pcs-speed-bound中的常数，且$Q$对每个变量都是利普希茨连续的，常数为$M$。

## 哪些跃变是熵解

::: proposition prop:pcs-entropy-jump (熵解中的跃变) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
设$f \in C^1(\mathbb{R})$，且$u$沿曲线$x = \sigma(t)$在$D$中有一个跃变。则对所有$k$和$D$上的所有测试函数$\psi \ge 0$，@eq:pcs-entropy成立，当且仅当在$D$中曲线的每一点处满足两个条件。第一个是 Rankine-Hugoniot 条件。第二个是：对$u_-$与$u_+$之间的每个$k$，
$$ f(k) \le f(u_-) + \sigma'(k - u_-) \ \text{ if } u_- > u_+ , \qquad f(k) \ge f(u_-) + \sigma'(k - u_-) \ \text{ if } u_- < u_+ . $$ {#eq:pcs-chord}
:::

用文字说：向下跃变时，$f$的图像位于两个值之间的弦的下方；向上跃变时，位于弦的上方。对一般通量$f$，这就是熵条件，满足它的跃变称为激波。

::: proof
在$D_-$和$D_+$中，函数$u$是一个$C^1$解，因此在$\eta_\delta(u)_t + q_\delta(u)_x = 0$处成立。@thm:pcs-rankine-hugoniot的证明仅用了$u$和$f(u)$在曲线外属于$C^1$类，且具有$u_t + f(u)_x = 0$。该结论对$\eta_\delta(u)$和$q_\delta(u)$同样成立。然后由占优收敛定理，$\delta \to 0$给出
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt = \int_I E_k(t) \, \psi(\sigma(t), t) \, dt , $$
$$ E_k = Q(u_-, k) - Q(u_+, k) - \sigma' \big( |u_- - k| - |u_+ - k| \big) . $$
这里$E_k$在$t$上连续。因此，不等式对所有$\psi \ge 0$成立，当且仅当在曲线上的每一点满足$E_k \ge 0$。

设$\ell(k) = f(k) - \sigma'k$。若$k$不小于$u_-$和$u_+$，则$E_k = \ell(u_+) - \ell(u_-)$。若$k$不大于二者，则$E_k = \ell(u_-) - \ell(u_+)$。因此，这些$k$合在一起给出$\ell(u_-) = \ell(u_+)$，这就是 Rankine-Hugoniot 条件。设它成立。对$u_+ < k < u_-$，我们得到$E_k = \ell(u_-) + \ell(u_+) - 2\ell(k) = 2(\ell(u_-) - \ell(k))$，而$E_k \ge 0$是@eq:pcs-chord的第一部分。对$u_- < k < u_+$，所有符号都改变，得到第二部分。
:::

对于严格凸函数$f$，图像位于每条弦的下方。因此允许向下跳跃，不允许向上跳跃。这就是@eq:pcs-down。对于严格凹函数$f$，情况正好相反，这符合交通的预期。对于$f(u) = u^3$，以及在$-1$与$1$之间的跳跃，都不被允许，因为图像穿过弦（@exr:pcs-cubic）。

::: example ex:pcs-entropy-loss (在冲击中会损失什么)
设$u = 1$（当$x < \frac t2$），且$u = 0$（当$x > \frac t2$），其中$f(u) = \frac12 u^2$。对$0 < k < 1$，得到$E_k = \frac12 (1 - k^2) - \frac12 k^2 - \frac12 (1 - 2k) = k(1 - k) > 0$。激波附近区间内$|u - k|$的总量增长得比两端通量所预示的要慢，每单位时间少$k(1 - k)$。对于向上跳跃，所有符号都改变，该定律就必须产生这么多量。
:::

::: check chk:pcs-entropy
1. 计算 $Q(u, k)$ 对于 $f(u) = \frac12 u^2$ 和 $k = 0$。
2. 对于$f(u) = bu$，哪些整数解是熵解？使用@prop:pfo-integrated。
3. 用@eq:pcs-chord证明从$0$跃升到$1$对$f(u) = u(1 - u)$是允许的。它的速度是多少？
:::
