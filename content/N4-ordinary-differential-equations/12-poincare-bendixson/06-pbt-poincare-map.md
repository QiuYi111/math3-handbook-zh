---
title: 庞加莱映射与周期轨道的稳定性
---

庞加莱将周期轨道的研究简化为对一个线段到自身的映射的研究。追踪从轨道上某点的横截线出发的解，直到它们再次回到该横截线。将每个起点映射到其返回点所得到的映射，在轨道的点处有一个不动点，该点的导数决定了附近解是否趋近于该轨道。

## 返回映射

设$\Gamma$为周期为$T$的周期轨道，设$\mathbf{p} \in \Gamma$，且设$L = \{ \mathbf{p} + s \mathbf{v} : |s| < \delta \}$为通过$\mathbf{p}$的横截线，其法向量为$\mathbf{n}$，使得$\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0$。函数$G(t, \boldsymbol{\eta}) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\eta}) - \mathbf{p})$属于类$C^1$（@thm:dep-differentiable），且满足$G(T, \mathbf{p}) = 0$和
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0 . $$
由隐函数定理（@thm:implicit-function），在$\mathbf{p}$附近存在$C^1$类函数$\tau$，满足$\tau(\mathbf{p}) = T$和$G(\tau(\boldsymbol{\eta}), \boldsymbol{\eta}) = 0$。所以点$\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta})$位于经过$L$的直线上，且当$\boldsymbol{\eta}$接近$\mathbf{p}$时，它位于$\mathbf{p}$附近。

::: definition def:pbt-poincare-map (庞加莱映射)
$\Gamma$在$L$上的**庞加莱映射**，或称返回映射，是对小的$|s|$按如下方式定义的函数$P$：
$$ \varphi_{\tau(\mathbf{p} + s \mathbf{v})}(\mathbf{p} + s \mathbf{v}) = \mathbf{p} + P(s) \, \mathbf{v} . $$
数$\tau(\mathbf{p} + s \mathbf{v})$是*返回时间*。
:::

::: lean def:pbt-poincare-map
:::

函数$P$属于$C^1$类，且$P(0) = 0$。对于小的$s$，时间$\tau$是解首次与$L$相遇的$t > 0$。事实上，轨道$\Gamma$只在$\mathbf{p}$处与$L$相交（@prop:pbt-one-crossing）。因此当$\varepsilon \le t \le T - \varepsilon$时，$\varphi_t(\mathbf{p})$与$L$保持正距离；由连续性，当$\boldsymbol{\eta}$接近$\mathbf{p}$时，$\varphi_t(\boldsymbol{\eta})$也是如此。$P$的不动点就是穿过$L$的周期轨道，迭代$P^k(s)$就是解的各次相继穿越。由@thm:pbt-monotone可知该映射是递增的：两个解在$L$上不能交换次序。

对于@eq:pbt-polar，$L$位于正$x$轴上且$s = r - 1$，@eq:pbt-polar-solution给出
$$ P(s) = \big( 1 + ((1 + s)^{-2} - 1) e^{-4\pi} \big)^{-1/2} - 1 , \qquad P'(0) = e^{-4\pi} , $$
对每个$s$，返回时间都是$2\pi$。导数$P'(0)$很小：旋转一圈后，到圆周的距离缩小为原来的$e^{-4\pi} \approx 3.5 \cdot 10^{-6}$倍。

## 映射的导数

导数$P'(0)$无需了解$\Gamma$附近的解，只需了解$\Gamma$本身。

::: theorem thm:pbt-cycle-stability (周期轨道的稳定性)
设$\gamma(t) = \varphi_t(\mathbf{p})$是周期为$T$的周期解，$P$是其在过$\mathbf{p}$的横截面上的庞加莱映射。则
$$ P'(0) = \exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt . $$ {#eq:pbt-multiplier}
若$P'(0) < 1$，所有初始值接近$\Gamma$的解都趋近于$\Gamma$，且$\Gamma$是一个吸引极限环。若$P'(0) > 1$，则$\Gamma$是一个排斥极限环。
:::

::: proof
设$M = D_{\boldsymbol{\xi}} \varphi_T(\mathbf{p})$为流关于初始点的导数。@thm:dep-differentiable指出，它等于变分方程$Y' = D\mathbf{f}(\gamma(t)) \, Y$（$Y(0) = I$）的解在$T$处的取值。由@ex:dep-variational-velocity，$\gamma'(t) = \mathbf{f}(\gamma(t))$是该方程的解，因此$M \mathbf{f}(\mathbf{p}) = \mathbf{f}(\gamma(T)) = \mathbf{f}(\mathbf{p})$。

设$\ell$是满足$\ell(\mathbf{v}) = 1$和$\ell(\mathbf{f}(\mathbf{p})) = 0$的线性形式；由于$\mathbf{v}$与$\mathbf{f}(\mathbf{p})$线性无关，这个线性形式存在。则$P(s) = \ell(\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta}) - \mathbf{p})$，其中$\boldsymbol{\eta} = \mathbf{p} + s \mathbf{v}$。由链式法则，
$$ P'(0) = \ell \big( \mathbf{f}(\mathbf{p}) \, D\tau(\mathbf{p}) \mathbf{v} + M \mathbf{v} \big) = \ell(M \mathbf{v}) . $$
因此，在基底$\mathbf{f}(\mathbf{p})$、$\mathbf{v}$下，$M$的矩阵是$\begin{pmatrix} 1 & \ast \\ 0 & P'(0) \end{pmatrix}$，且$\det M = P'(0)$。由刘维尔公式（@thm:dep-liouville）可得$\det M = \exp \int_0^T \operatorname{tr} D\mathbf{f}(\gamma(t)) \, dt$，而$D\mathbf{f}$的迹就是散度。

设$P'(0) < 1$，并取$k$满足$P'(0) < k < 1$。当$|s|$很小时，$|P(s)| \le k |s|$，因此迭代$P^j(s)$几何地趋于$0$，交点与$\mathbf{p}$的距离也几何地趋于零。两次穿越之间，解运行的时间接近$T$，由流的连续性，它与$\Gamma$保持接近。从$\Gamma$附近出发的解，在接近$T$的时间内会在$\mathbf{p}$附近与$L$相遇，这由流的连续性和@lem:pbt-flow-box得出。所以它趋于$\Gamma$。$\Gamma$附近没有别的周期轨道，否则$P$就会有第二个不动点。当$P'(0) > 1$时，对$-\mathbf{f}$应用上述结论，其庞加莱映射是$P^{-1}$。
:::

数$P'(0)$不依赖于$\mathbf{p}$或$L$的选取，因为@eq:pbt-multiplier的右边不依赖于它们。矩阵$M$是沿$\gamma$的变分方程的单值矩阵，该变分方程的系数是$T$-周期的。它的特征值就是@def:lvar-floquet-multiplier的弗洛凯乘子；证明表明，这些乘子为$1$（沿轨道的方向）和$P'(0)$。若$P'(0) \ne 1$，则称这个周期轨道是*双曲的*。

对于@eq:pbt-polar，散度为$2 - 4r^2$，在单位圆上等于$-2$，而@eq:pbt-multiplier再次给出$P'(0) = e^{-4\pi}$。对于圆环@eq:pbt-annulus，积分为$-14.066$；对于$\mu = 1$且$\operatorname{div} \mathbf{f} = \mu (1 - x^2)$的范德波尔周期轨道，积分为$-7.059$，因此$P'(0) \approx 8.6 \cdot 10^{-4}$（@fig:pbt-poincare-map）。周期轨道在散度为负的区域停留得越久，吸引得越快。当$P'(0) = 1$时，该检验失效，如@exr:pbt-semistable的半稳定周期轨道。

## 李纳定理

李纳在1928年证明了：在一类包含范德波尔方程的方程中，范德波尔周期轨道是唯一的。我们陈述这一结果；[@hirsch2013，第12章]给出了证明，该证明用类似@prop:pbt-van-der-pol的能量估计来研究@sec:pbt-trapping中的映射$\alpha \mapsto \beta$。

::: proposition prop:pbt-lienard (李纳定理)
考虑$x'' + g(x) x' + h(x) = 0$，其中$g$和$h$在$\mathbb{R}$上属于$C^1$类，$h$是奇函数且对$x > 0$有$h(x) > 0$，$g$是偶函数。设$G(x) = \int_0^x g$，并假设$G$恰有一个正零点$a$，在$(0, a)$上$G < 0$，且$G$在$(a, \infty)$上为正且递增，并满足$G(x) \to \infty$。则该系统恰有一个周期轨道，且除平衡点$\mathbf{0}$外的每个轨道都趋近于它。
:::

范德波尔方程满足$g(x) = \mu (x^2 - 1)$、$h(x) = x$、$G(x) = \mu (x^3/3 - x)$和$a = \sqrt3$。因此对每个$\mu > 0$，它的周期轨道唯一，且除$\mathbf{0}$外的每个解都趋于它。

::: figure fig:pbt-poincare-map {fig=n4-pbt-poincare-map panels=2 width=1.0}
$\mu = 1$时范德波尔系统的庞加莱映射，截面取在正$x$轴上，用@alg:pbt-poincare-map计算。(a) $P$的图像与对角线；不动点为$s^* = 2.0086$，$P'(s^*) \approx 8.6 \cdot 10^{-4}$。阶梯线显示了从$s = 0.2$出发的迭代。(b) 平面中对应的轨道。
:::

## 计算映射

映射是这样计算的：沿着解走到它们再次回到截面。返回点是沿一步过程中函数$\mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$的零点，割线法通过调整最后一步的步长来找到它。

::: algorithm alg:pbt-poincare-map (一次回到截面)
1. 输入：场$\mathbf{f}$，截面上的点$\mathbf{p}$和方向$\mathbf{v}$，参数$s$，步长$h > 0$，步数$N$
2. $\mathbf{n} \leftarrow (-v_2, v_1)$, $g(\mathbf{x}) = \mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$, $\mathbf{x} \leftarrow \mathbf{p} + s \mathbf{v}$, $t \leftarrow 0$
3. $\sigma \leftarrow$$\mathbf{n} \cdot \mathbf{f}(\mathbf{x})$的符号；若它是$0$，则报错停止
4. 重复 $N$ 次：
5. $\quad$$\mathbf{y} \leftarrow$@alg:foe-rk4从$\mathbf{x}$出发、步长为$h$的一步
6. $\quad$若$\sigma g(\mathbf{x}) < 0 \le \sigma g(\mathbf{y})$：用以$0$和$h$为起点的割线法，从$\mathbf{x}$出发，求一步步长为$\theta$后满足$g = 0$的$\theta \in (0, h]$；返回终点的参数及时间$t + \theta$
7. $\quad$ $\mathbf{x} \leftarrow \mathbf{y}$, $t \leftarrow t + h$
8. 报错停止：没有返回
:::

第6步的测试跳过起点，其中$g = 0$，仅统计与第一个方向相同的交叉点。Go包`poincare`中的函数`Return`遵循该算法。

```go file=examples/N4/poincare/poincare.go region=return
x := c.Point(s)
fx := f(0, x)
sigma := -c.V[1]*fx[0] + c.V[0]*fx[1]
if sigma == 0 {
    return 0, 0, ErrTangent
}
sigma = math.Copysign(1, sigma)
t := 0.0
for k := 0; k < maxSteps; k++ {
    y := rk.RK4(f, 0, x, h)
    g0, g1 := sigma*c.side(x), sigma*c.side(y)
    if g0 < 0 && g1 >= 0 {
        // secant method for the step theta with side = 0
        a, b := 0.0, h
        ga, gb := g0, g1
        z := y
        for it := 0; it < 50 && math.Abs(gb) > 1e-14; it++ {
            th := b - gb*(b-a)/(gb-ga)
            z = rk.RK4(f, 0, x, th)
            a, ga = b, gb
            b, gb = th, sigma*c.side(z)
        }
        return c.coord(z), t + b, nil
    }
    x = y
    t += h
}
return 0, 0, ErrNoReturn
```

$P$的不动点是$P(s) - s$的零点，函数`Cycle`用割线法求出它。对极坐标系中的系统，该包程序的检验从上面的公式得到$P(s)$，误差为$10^{-8}$；得到乘子$e^{-4\pi}$，误差为$0.1\%$。对$\mu = 1$的范德波尔系统，它找到过$(2.0086, 0)$的周期轨道，周期为$6.6633$；$P$的差商给出$\log P'(s^*) \approx -7.06$，与@eq:pbt-multiplier给出的值$-7.059$一致。

## 松弛振荡

当$\mu$很小时，范德波尔周期轨道接近半径为$2$的圆，其周期接近$2\pi$。当$\mu$很大时，它会改变形状。在李纳平面中，令$y = \mu w$，$F(x) = \mu \hat F(x)$，其中$\hat F(x) = x^3/3 - x$。则
$$ x' = \mu \big( w - \hat F(x) \big) , \qquad w' = -x / \mu . $$
远离曲线 $w = \hat F(x)$时，变量 $x$变化迅速，速度为阶 $\mu$，而 $w$变化缓慢，速度为阶 $1/\mu$。因此解水平跃迁至曲线，并沿其外支$|x| \ge 1$缓慢移动，直到到达拐点$x = \pm 1$，然后跃迁至另一支。从拐点$(1, -\frac23)$的跃迁落在$x = -2$，因为$\hat F(-2) = -\frac23$。在支$w = \hat F(x)$上，有$w' = (x^2 - 1) x' = -x/\mu$，所以从$x = 2$到$x = 1$的蠕动所需时间是
$$ \mu \int_1^2 \frac{x^2 - 1}{x} \, dx = \mu \Big( \frac32 - \ln 2 \Big) . $$
两个分支给出周期$T \approx (3 - 2\ln 2) \mu \approx 1.614 \mu$，振幅保持在$2$附近。这种缓慢积累后突然释放的现象称为*松弛振荡*；范德波尔用它来模拟心跳。@fig:pbt-relaxation展示了$\mu = 10$时的周期轨道和解$x(t)$，计算出的周期为$19.08$。首项$16.14$的误差约为$3$。展开式的下一项是$7.014 \, \mu^{-1/3}$，它来自在拐角附近停留的时间，使估计值变为$19.4$。

::: figure fig:pbt-relaxation {fig=n4-pbt-relaxation panels=2 width=1.0}
$\mu = 10$时范德波尔方程的松弛振荡。(a) $x$与$w = y / \mu$平面中的周期轨道（高亮）沿三次曲线$w = x^3/3 - x$（虚线）的外侧分支前进，并在拐角处跳过去。(b) 解$x(t)$爬行并跳跃，周期为$19.08$。
:::

::: check chk:pbt-poincare-map
1. 一个周期轨道满足$P'(0) = 0.2$。附近的解大约需要转多少圈才能与轨道的距离缩小为原来的$10^{-6}$倍？
2. 对于哈密顿系统$\mathbf{x}' = J \nabla H$的闭轨道，$\int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$等于多少？
3. 利用$(3 - 2\ln 2)\mu$计算$\mu = 5$的预测周期，并与计算出的$11.61$进行比较。
:::
