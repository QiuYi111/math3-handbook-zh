---
title: 普吕弗角
---

斯图姆的定理每次只比较两个方程。要计算特征值个数，我们需要把$y$的零点看成$\lambda$的函数，以便一次处理所有$\lambda$。1926年，海因茨·普吕弗用极坐标写出了解。此时角度满足一个一阶方程，而$y$的零点就是角度经过$\pi$的整数倍的时刻。

## 相平面中的极坐标

固定 $\lambda$ 并令 $Q = \lambda w - q$。实数解 $y \ne 0$ 使得 $(p y')' + Q y = 0$ 给出平面中的曲线 $t \mapsto \big( p(t) y'(t), y(t) \big)$。由 @prop:strm-simple 这条曲线永不经过原点，因此具有极坐标。

::: definition def:strm-pruefer (普吕弗变换)
设$y \ne 0$是$(p y')' + Q y = 0$在$[a, b]$上的实解。它的**普吕弗变换**就是这两个函数$\rho > 0$和$\theta$，它们在$[a, b]$上连续，并满足
$$ y = \rho \sin\theta , \qquad p y' = \rho \cos\theta . $$ {#eq:strm-polar}
函数$\theta$是$y$的普吕弗角。
:::

::: lean def:strm-pruefer
:::

半径为$\rho = \sqrt{y^2 + (p y')^2}$。角在一个点处确定到$2\pi$的整数倍，然后在整个$[a, b]$上由连续性确定，就像N2中闭曲线的角一样。对$\tan\theta = y / (p y')$或$\theta = \operatorname{atan2}(y, p y')$求导，得到
$$ \theta' = \frac{(p y') \, y' - y \, (p y')'}{\rho^2} = \frac{(p y')^2 / p + Q y^2}{\rho^2} . $$
利用@eq:strm-polar，上式变为
$$ \theta' = \frac{\cos^2\theta}{p} + Q \sin^2\theta , \qquad \rho' = \Big( \frac{1}{p} - Q \Big) \rho \sin\theta \cos\theta . $$ {#eq:strm-pruefer}
第二个方程可用同样的方法从$\rho \rho' = y y' + (p y') (p y')'$推出。第一个方程只含$\theta$，不含$\rho$。它是一个一阶非线性方程，右端$f(t, \theta)$连续，且$|\partial f / \partial \theta| = |\sin 2\theta \, (Q - 1/p)| \le \max |Q| + \max 1/p$。因此，由第三章的理论，每个初值$\theta(a)$在$[a, b]$上恰好确定一个解。反过来，第一个方程的每个解$\theta$通过线性第二个方程定出$\rho$，而$y = \rho \sin\theta$满足二阶方程。

由@eq:strm-pruefer可得三个事实。

1. $y$的零点就是$\theta$等于$\pi$的整数倍的那些点。
2. 在这样的点上$\theta' = 1 / p > 0$。因此每次$\theta$都向上穿过水平线$j \pi$，而且一旦越过它，就始终在它上方，不会再落回。
3. 边界条件$\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$化为$\rho \sin(\theta(a) - \alpha) = 0$，即$\theta(a) \equiv \alpha \pmod{\pi}$。同样，$b$处的条件是$\theta(b) \equiv \beta \pmod{\pi}$。

对于这个问题，我们固定初始角$\theta(a) = \alpha \in [0, \pi)$，并用$\theta(t, \lambda)$表示@eq:strm-pruefer在$Q = \lambda w - q$下满足该条件的解。满足$y(a) = \sin\alpha$和$p(a) y'(a) = \cos\alpha$的解$y$满足$a$处的条件，$\theta(\cdot, \lambda)$是它的角。由上面的第二点，对$t > a$有$\theta(t, \lambda) > 0$：若$\alpha > 0$，角永远不会降到水平线$0$；若$\alpha = 0$，它立即上升。因此，$\lambda$是特征值当且仅当
$$ \theta(b, \lambda) = \beta + j \pi \quad \text{for some integer } j \ge 0 . $$ {#eq:strm-eigen-angle}
这就是为什么我们在$(0, \pi]$中取$\beta$：这样当$j \ge 0$时，$\beta + j\pi$取遍$(0, \infty)$中所有满足$\equiv \beta \pmod \pi$的值。

## 一个关于角度的比较引理

::: lemma lem:strm-angle-comparison (角度的比较)
设$f_1 \le f_2$在$[a, b] \times \mathbb{R}$上连续，且$|f_2(t, \theta) - f_2(t, \psi)| \le K |\theta - \psi|$。设$\theta_1' = f_1(t, \theta_1)$和$\theta_2' = f_2(t, \theta_2)$在$[a, b]$上，且$\theta_1(a) \le \theta_2(a)$。则$\theta_1 \le \theta_2$在$[a, b]$上成立。
:::

::: proof
设$d = \theta_1 - \theta_2$。则$d' = f_1(t, \theta_1) - f_2(t, \theta_2) \le f_2(t, \theta_1) - f_2(t, \theta_2) \le K |d|$。假设对某个$t^*$，有$d(t^*) > 0$。设$s$是$[a, t^*]$中满足$d(s) \le 0$的最后一个点。这个点存在，因为$d(a) \le 0$，且$(s, t^*]$上有$d(s) = 0$和$d > 0$。在那里$d' \le K d$，所以$(e^{-K t} d)' \le 0$，又有$e^{-K t^*} d(t^*) \le e^{-K s} d(s) = 0$。这是矛盾的。
:::

## 角随参数的增大而增大

::: proposition prop:strm-pruefer-monotone (角的单调性)
对于一个正规的斯蒂尔-刘维尔问题，函数$\lambda \mapsto \theta(b, \lambda)$在$\mathbb{R}$上连续且严格递增，且
$$ \lim_{\lambda \to -\infty} \theta(b, \lambda) = 0 , \qquad \lim_{\lambda \to \infty} \theta(b, \lambda) = \infty . $$
:::

::: proof
连续性由@prop:dep-parameters得出，因为$\lambda$连续地出现在@eq:strm-pruefer的右端。当$\lambda_1 < \lambda_2$时，@eq:strm-pruefer的两个右端$f_1$和$f_2$之差为$(\lambda_2 - \lambda_1) w \sin^2\theta \ge 0$，因此由@lem:strm-angle-comparison得$\theta_1 \le \theta_2$，其中$\theta_i = \theta(\cdot, \lambda_i)$。为了证明严格递增，令$d = \theta_2 - \theta_1 \ge 0$，并设$K$是$f_2$对$\theta$的偏导数的上界。于是
$$ d' = \big( f_2(t, \theta_2) - f_2(t, \theta_1) \big) + (\lambda_2 - \lambda_1) w \sin^2 \theta_1 \ge -K d + (\lambda_2 - \lambda_1) w \sin^2\theta_1 , $$
所以$(e^{K t} d)' \ge (\lambda_2 - \lambda_1) e^{K t} w \sin^2\theta_1$。右端连续且非负，并且$0$只在$\theta_1$为$\pi$的整数倍时成立；由上文的第二点，这只发生在孤立的点上。从$a$积分得到$e^{K b} d(b) > 0$。

对于$\lambda \to \infty$，我们与常系数方程作比较。设$P = \max p$，$m_w = \min w$，并取$\lambda$充分大，使得$M = \lambda m_w - \max q > 0$。则$f(t, \theta) \ge \cos^2\theta / P + M \sin^2\theta = g(\theta)$，由引理得$\theta(t, \lambda) \ge \psi(t)$，其中$\psi' = g(\psi)$，$\psi(a) = \alpha$。这个方程可分离变量。因为
$$ \int_0^\pi \frac{d\psi}{\cos^2\psi / P + M \sin^2\psi} = \pi \sqrt{\frac{P}{M}} , $$
角$\psi$增大$\pi$需要时间$\pi \sqrt{P / M}$。所以$\psi(b) \ge \big( \lfloor (b - a) \sqrt{M / P} / \pi \rfloor \big) \pi$，它随$M$的增大而趋于无穷。

对于$\lambda \to -\infty$，设$0 < \varepsilon < \pi - \alpha$，并取$\lambda$负得足以使$Q = \lambda w - q \le -N$在$[a, b]$上成立，其中$N \sin^2 \varepsilon > \max(1/p) + 1$。这时在带形$\varepsilon \le \theta \le \pi - \varepsilon$中，@eq:strm-pruefer的右端不超过$\max(1/p) - N \sin^2\varepsilon$，即一个负数$-C$，当$\lambda \to -\infty$时$C \to \infty$。若$\alpha < \varepsilon$，角就不能向上越过水平线$\varepsilon$，因为它在水平线处的导数为负，因此$0 < \theta(b, \lambda) < \varepsilon$。若$\alpha \ge \varepsilon$，角以至少为$C$的速率减小，直到降到$\varepsilon$，这至多需要时间$(\alpha - \varepsilon)/C$。当$C$较大时，这个时间小于$b - a$，于是又有$0 < \theta(b, \lambda) < \varepsilon$。
:::

@fig:strm-pruefer画出了@ex:strm-euler的弦在$\alpha = 0$和$\beta = \pi$下的$\theta(1, \lambda)$。它从接近$0$的值开始，随着参数增大，分别在$\lambda = 20.79$、$82.42$、$185.13$和$328.93$处穿过水平线$\pi$、$2\pi$、$3\pi$和$4\pi$，这些值正是特征值@eq:strm-euler。导数$v = \partial\theta / \partial\lambda$也满足一个线性方程：由@cor:dep-parameter-derivative可知，$v' = (Q - 1/p) \sin(2\theta) \, v + w \sin^2\theta$满足$v(a) = 0$，而常数变易公式再次给出$v(b) > 0$。

::: figure fig:strm-pruefer {fig=n4-strm-pruefer width=1.0}
$-y'' = \lambda w y$在$w = 1/(1 + t)^2$和$y(0) = 0$下的普吕弗角$\theta(1, \lambda)$，其中$-40 \le \lambda \le 380$。它随$\lambda$增大而增大，当$\lambda \to -\infty$时趋于$0$，并恰好在特征值$20.79$、$82.42$、$185.13$、$328.93$处分别到达水平线$\pi$、$2\pi$、$3\pi$、$4\pi$（虚线）。
:::

## 按参数打靶

该命题把特征值问题化为一个递增函数的求根问题，如同打靶法@alg:bvp-shooting中那样。那里未知量是$a$处的斜率。这里未知量是$\lambda$，偏差由$b$处的角度来度量。@fig:strm-shooting显示了弦满足$y(0) = 0$和$y'(0) = 1$的解在$\lambda$的三个取值下的情形。在$\lambda_1$时，解在$t = 1$处尚未降到$0$；而在它以上时，解在$t = 1$之前就穿过$0$。

::: figure fig:strm-shooting {fig=n4-strm-shooting width=1.0}
$-y'' = \lambda y / (1 + t)^2$的解，满足$y(0) = 0$和$y'(0) = 1$，分别对应$\lambda = 14$（虚线）、$\lambda = \lambda_1 = 20.79$（实线）和$\lambda = 28$（点线）。终点值$y(1)$为$0.206$、$0$和$-0.131$。只有本征值满足条件$y(1) = 0$。
:::

值$y(1)$不适合作为搜索函数，因为当$\lambda$较大时，它在$\lambda$中振荡，其符号不能说明附近是哪个本征值。角度则数出零点的个数，所以能说明是哪一个：第$k$个本征值是$\theta(b, \lambda) = \beta + (k - 1)\pi$的根，下一节将证明这一点。

::: algorithm alg:strm-pruefer-shoot (用普鲁弗角求本征值)
1. 输入：函数$p$、$q$、$w$，区间$[a, b]$，角度$\alpha$、$\beta$，下标$k \ge 1$，Runge-Kutta 步数$n$和容差$\varepsilon$
2. 设定目标$\tau = \beta + (k - 1)\pi$，并用@alg:foe-rk4计算$n$步，把$\Theta(\lambda)$定义为下列解在$b$处的值：该解满足@eq:strm-pruefer和$\theta(a) = \alpha$。
3. 设$\ell = -1$；当$\Theta(\ell) \ge \tau$时，把$\ell$加倍
4. 设$h = 1$；当$\Theta(h) < \tau$时，把$h$加倍
5. 当$h - \ell > \varepsilon \max(1, |h|)$时：
6. $\quad$设$m = (\ell + h)/2$；若$\Theta(m) < \tau$，则设$\ell = m$，否则设$h = m$
7. 返回 $(\ell + h)/2$
:::

本卷的 Go 语言包`sturm`把这个方法实现为`Eigenvalue`。它的循环经过$60$次加倍后会因出错而停止，这种情况只在问题不正则时发生。以下几行就是第 2 步到第 7 步。

```go file=examples/N4/sturm/sturm.go region=pruefer-shoot
target := pr.Beta + float64(k-1)*math.Pi
lo, hi := -1.0, 1.0
for i := 0; pr.Theta(lo, n) >= target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    lo *= 2
}
for i := 0; pr.Theta(hi, n) < target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    hi *= 2
}
for hi-lo > tol*math.Max(1, math.Abs(hi)) {
    mid := (lo + hi) / 2
    if pr.Theta(mid, n) < target {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2, nil
```

该包的测试在三个已知本征值的问题上检验这个方法：在$[0, 1]$上满足狄利克雷条件的问题，其中$-y'' = \lambda y$，本征值为$\lambda_k = (k\pi)^2$；同一区间上满足诺伊曼条件的问题，其中本征值为$\lambda_k = ((k - 1)\pi)^2$；以及@ex:strm-euler中的弦。取$n = 4000$步和$\varepsilon = 10^{-12}$时，弦的前五个本征值与@eq:strm-euler相比，相对误差为$10^{-6}$，第$k$个本征函数有$k - 1$次变号。第四项测试取@fig:strm-weyl中的问题，带第三类条件，并检验$\theta(b, \lambda)$以及本征值是否递增。

::: check chk:strm-pruefer
1. 求$y = \sin t$在$p = 1$中的普鲁弗角，并用$Q = 1$验证@eq:strm-pruefer。
2. 哪个角$\theta(a)$符合条件$y'(a) = 0$？
3. 对于$-y'' = \lambda y$在$[0, \pi]$中关于$y(0) = 0$，计算$\theta(\pi, 1)$和$\theta(\pi, 4)$。
:::
