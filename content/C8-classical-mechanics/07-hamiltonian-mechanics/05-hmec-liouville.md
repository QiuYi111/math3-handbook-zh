---
title: 相空间的体积不变
---

取单摆状态的一个小圆盘，让其中每个点运动时间$t$。圆盘变成一条细长的弯曲带。@fig:hmec-liouville展示了它在四个时刻的样子。这条带的面积等于圆盘的面积。

::: figure fig:hmec-liouville {fig=c8-hmec-liouville width=0.95}
单摆$H = \frac12p^2 - \cos q$的状态小圆盘，在时刻$0$、$1.5$、$3$和$5$。它的中心是$(0, 1.4)$，半径是$0.5$。细曲线是$H$的等值线，虚线是分界线。能量较高的状态转一圈需要的时间更长，因而落在后面，所以区域被拉长。它在所有时刻的面积都是$\pi/4$。
:::

## 刘维尔体积

::: definition def:hmec-liouville-volume (刘维尔体积)
设$P$是维数为$2n$的相空间。形式$\omega^n = \omega \wedge \dots \wedge \omega$处处不为零，因此给$P$指定了定向。紧致区域$D \subseteq P$的**刘维尔体积**是
$$ \operatorname{vol}(D) = \frac{1}{n!}\int_D \omega^n , $$ {#eq:hmec-volume}
配合这个定向，对每个积分有定义的$D$而言，就是该体积。在$T^*Q$的自然坐标卡中，它等于体积$\int_D dq^1 \cdots dq^n\,dp_1 \cdots dp_n$。
:::

最后一个结论是@eq:dfm-canonical：$\omega^n$等于$\pm n!\,dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n$，符号只决定定向。体积不依赖于自然坐标卡的选取。改变$q$会使$p$按逆因子缩放。当$n = 1$时，体积就是面积，其量纲是作用量，即质量乘以长度平方再除以时间。

## 刘维尔定理

如果$H$依赖于$t$，那么一个运动就依赖于它开始的时间。我们把在时刻$s$位于$z$的那个运动在时刻$t$的状态记为$\Phi_{t,s}(z)$。如果$H$不依赖于$t$，那么$\Phi_{t,s} = \Phi_{t-s}$就是流。运动可能在有限时间内离开$P$，所以$\Phi_{t,s}$只在开集$P_{t,s} \subseteq P$上有定义。它是到开集$P_{s,t}$上的微分同胚，并且当$r$在$s$和$t$之间时，在$P_{t,s}$上有$\Phi_{t,s} = \Phi_{t,r} \circ \Phi_{r,s}$（@thm:vff-fundamental-flows对于$\mathbb{R} \times P$上的场$\partial_t + X_H$）。

::: theorem thm:hmec-liouville (刘维尔定理)
设$H$是维数为$2n$的相空间$P$上的光滑函数，它可以依赖于$t$。那么

1. 在$P_{t,s}$上有$\Phi_{t,s}^*\,\omega = \omega$；
2. 对每个有体积的紧致区域$D \subseteq P_{t,s}$，有$\operatorname{vol}(\Phi_{t,s}(D)) = \operatorname{vol}(D)$。
:::

::: proof
1. 在$\mathbb{R} \times P$上取向​​量场$Y = \partial_t + X_H$和$2$-形式$\Omega = \omega + dH \wedge dt$。这里$\omega$是从$P$拉回的，而$dH$包含项$(\partial H/\partial t)\,dt$。$Y$在时间$t - s$内的流把$(s, z)$带到$(t, \Phi_{t,s}(z))$。由$X_H$的定义，$i_Y\omega = dH - (\partial H/\partial t)\,dt$。同时$dH(Y) = \partial H/\partial t$，因为$dH(X_H) = \omega(X_H, X_H) = 0$。所以
    $$ i_Y\Omega = dH - \frac{\partial H}{\partial t}\,dt + \frac{\partial H}{\partial t}\,dt - dH = 0 . $$
    由于$d\Omega = d\omega + ddH \wedge dt = 0$，嘉当公式（@thm:dfm-cartan）给出$\mathcal{L}_Y\Omega = d(i_Y\Omega) + i_Yd\Omega = 0$。由@thm:tlie-invariance，$Y$的流保持$\Omega$。在切片$\{s\} \times P$和$\{t\} \times P$的切向量上，形式$dt$等于$0$，而$\Omega$等于$\omega$。由此得到$\Phi_{t,s}^*\,\omega = \omega$。
2. 拉回与形式乘积可交换，所以$\Phi_{t,s}^*\,\omega^n = \omega^n$。特别地，$\Phi_{t,s}$保持定向。由@thm:stk-integral-well-defined，有$\int_{\Phi_{t,s}(D)}\omega^n = \int_D\Phi_{t,s}^*\,\omega^n = \int_D\omega^n$。
:::

若$H$不包含$t$，则第1部分就是@thm:dfm-hamiltonian-flow。用矩阵写出来如下。由@eq:hmec-omega，有$\omega(a, b) = a \cdot Jb$。所以在自然坐标卡中，导数$X = D\Phi_{t,s}(z)$满足
$$ X^{\mathsf T}JX = J . $$ {#eq:hmec-symplectic-matrix}
@exr:hmec-liouville在$\mathbb{R}^{2n}$中利用变分方程再次证明了这一点。

在$\mathbb{R}^{2n}$中，第2部分有一个更简短的证明。向量场的散度为
$$ \sum_{i=1}^n \Bigl( \frac{\partial}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) = 0 . $$ {#eq:hmec-divergence}
所以@prop:dep-volume对不显含$t$的$H$给出了这个结论。这个证明所说明的要少一些。对于$n > 1$，第1部分比第2部分更强：线性映射$(q^1, q^2, p_1, p_2) \mapsto (2q^1, \frac12q^2, p_1, p_2)$的行列式是$1$，但它把$\omega$映到了$2\,dq^1 \wedge dp_1 + \frac12\,dq^2 \wedge dp_2$。

该定理回答了本章开头提出的问题。对于直线上的$L = \frac12W(q)v^2$，运动满足$v' = -\frac12(W'/W)v^2$。在$q$与$v$构成的平面中，散度为$-(W'/W)v$，所以在$W' \ne 0$且$v \ne 0$处面积可能改变。在$q$与$p = Wv$构成的平面中，面积从不改变。

## 摩擦使体积缩小

::: proposition prop:hmec-damped (阻尼系统)
设$U$是定义在$\mathbb{R}^n$的某个开集上的光滑函数，$m > 0$和$c$是常数，并且
$$ \frac{dq^i}{dt} = \frac{p_i}{m} , \qquad \frac{dp_i}{dt} = -\frac{\partial U}{\partial q^i} - cp_i . $$ {#eq:hmec-damped}
若流$\Phi_t$定义在紧致的若尔当可测集$D$上，则变量$(q, p)$下的体积满足$\operatorname{vol}(\Phi_t(D)) = e^{-nct}\operatorname{vol}(D)$。
:::

::: proof
前几项是$\lvert p\rvert^2/(2m) + U$的哈密顿方程，散度为$0$。项$-cp_i$对每个$i$都贡献了$-c$。所以散度是常数$-nc$，由@prop:dep-volume的第2部分即得结论。
:::

::: lean prop:hmec-damped
:::

这里$p = mq'$，摩擦力是$-cmq'$。若写成$-bq'$，则$c = b/m$。用$v = p/m$代替$p$时，所有体积都乘同一个因子$m^{-n}$，所以比值仍为$e^{-nct}$。@fig:hmec-damped展示了四个时刻的区域。

::: figure fig:hmec-damped {fig=c8-hmec-damped width=0.95}
阻尼方程$q' = p$和$p' = -\sin q - 0.2p$下，@fig:hmec-liouville中的圆盘在相同四个时刻的样子。面积是$e^{-0.2t}\pi/4$。在$t = 5$时为$e^{-1}\pi/4 = 0.288932$，约为初始值的$37$%。
:::

在@fig:hmec-damped中，状态螺旋地趋向静止状态，面积趋于$0$。任何哈密顿系统都做不到这一点。但@ex:hmec-time为同样的运动给出了一个哈密顿函数。这并不矛盾。那里的正则动量是$e^{ct}mq'$，在变量$(q, e^{ct}mq')$下面积不变。在变量$(q, mq')$下，面积按因子$e^{-ct}$变小，正如命题所说。

## 计算面积

$\Phi_t(D)$的边界是$D$的边界的像。所以只需考察一条闭曲线。

::: algorithm alg:hmec-phase-area (被搬运区域的面积)
1. 输入：一条闭曲线$\gamma \colon [0, 1] \to \mathbb{R}^2$，一个计算$\Phi_t$的过程，一个整数$N \ge 3$，以及一个距离$\delta > 0$
2. 计算$i = 0, \dots, N$下$z_i = \Phi_t(\gamma(i/N))$的点，例如用@alg:foe-rk4
3. 当相邻两点相距超过$\delta$时，计算它们参数之间的中点处$\gamma$的像，并把它插入两者之间
4. 返回闭合多边形所有相邻顶点之和$\frac12\sum(q_ip_{i+1} - q_{i+1}p_i)$
:::

第4步是@prop:shoelace的鞋带公式。第3步会终止，因为$\Phi_t \circ \gamma$一致连续。结果是多边形的面积，所以即使点完全精确，也有误差。代码把$d = 0$设为不添加点。

```go file=examples/C8/phaseflow/phaseflow.go region=area
var z []Point
var add func(s0, s1 float64, a, b Point)
add = func(s0, s1 float64, a, b Point) {
    if d > 0 && math.Hypot(a[0]-b[0], a[1]-b[1]) > d {
        s := (s0 + s1) / 2
        m := flow(c(s))
        add(s0, s, a, m)
        add(s, s1, m, b)
        return
    }
    z = append(z, a)
}
first := flow(c(0))
a := first
for i := 1; i <= n; i++ {
    b := first
    if i < n {
        b = flow(c(float64(i) / float64(n)))
    }
    add(float64(i-1)/float64(n), float64(i)/float64(n), a, b)
    a = b
}
return z, Shoelace(z)
```

::: example ex:hmec-disk (单摆的状态圆盘)
@fig:hmec-liouville中的圆盘面积是$\pi/4 = 0.785398$。我们用步长约$0.01$的龙格-库塔法搬运它边界的$2000$个点。表中给出多边形的面积及其长度。

| $t$ | 面积 | 边界长度 |
|---|---|---|
| $0$ | $0.785397$ | $3.14$ |
| $1.5$ | $0.785397$ | $3.38$ |
| $3$ | $0.785396$ | $5.42$ |
| $5$ | $0.785394$ | $6.82$ |

面积精确到$10^{-5}$，而边界长度已增加一倍以上。用$40$个点且不做细化时，$t = 5$处的面积是$0.7744$。当$\delta = 0.02$时，算法一直加点，直到有$500$个点，求得$0.7853$。面积相等并不意味着区域保持原来的形状。
:::

::: check chk:hmec-liouville
1. 求向量场$H = \frac12p^2$在平面上的流动。它对正方形$[0, 1] \times [0, 1]$产生什么作用？
2. 振子$mq'' + bq' + kq = 0$有$m = 2$和$b = 0.6$。在时间$10$内，$q$与$p = mq'$所在平面内的面积会变为原来的多少倍？
3. 一个平面上的线性映射保持每一块的面积及其方向。它是否保持$dq \wedge dp$？
:::
