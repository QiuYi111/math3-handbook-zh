---
title: 台球
---

一个球在桌面内无摩擦地滚动，并在边缘弹回，反射角等于入射角。取半径为$1$的圆桌，让球从弧长为$s$的点出发，与切线成角度$\alpha \in (0, \pi)$。它所走的弦截出一段弧长为$2\alpha$的弧，并且它再次碰到圆时角度相同。所以弹跳遵循映射$(s, \alpha) \mapsto (s + 2\alpha, \alpha)$，这是环带的扭映射，且每一点都有一条固定角度的圆经过。

::: definition def:apm-billiard (弹球映射)
设$\Gamma$是一条属于$C^2$类、长度为$\ell$的闭合曲线，它围成一个凸集，且处处曲率为正。设$\gamma(s)$是它的弧长参数为$s$的点，沿逆时针方向。**弹道映射**$B$把$(s, \alpha)$（其中$\alpha \in (0, \pi)$）映到$(s', \alpha')$。这里$\gamma(s')$是从$\gamma(s)$出发、与$\gamma'(s)$成$\alpha$角的射线上，$\Gamma$的下一个交点；$\alpha'$是从$\gamma'(s')$到反射方向的角度。我们用$p = -\cos\alpha \in (-1, 1)$代替$\alpha$。
:::

::: proposition prop:apm-billiard-area (弹道映射保持面积)
在坐标$(s, p)$下，弹道映射是周长为$\ell$的圆柱上的扭映射。函数$h(s, s') = -|\gamma(s') - \gamma(s)|$在@thm:apm-generating-function的意义下生成它。
:::

::: proof
设$L(s, s') = |\gamma(s') - \gamma(s)|$，其中$s < s' < s + \ell$，并设$u = (\gamma(s') - \gamma(s))/L$。则$\partial L/\partial s = -\langle u, \gamma'(s) \rangle = -\cos\alpha = p$。又$\partial L/\partial s' = \langle u, \gamma'(s') \rangle = \cos\alpha' = -p'$为$u$。进而$p = -\partial_1 h$，$p' = \partial_2 h$，即@eq:apm-generating。再求一次导数得$\partial_1 \partial_2 L = \sin\alpha \sin\alpha' / L > 0$，所以$\partial_1 \partial_2 h < 0$。@thm:apm-generating-function的第一部分给出其余结论，因为弹道映射是单射：反向运动的球沿原弦返回。
:::

所以测度$ds \, dp = \sin\alpha \, ds \, d\alpha$保持不变。在圆桌中，$p$也保持不变，每个圆$p = c$都是不变圈。由@eq:apm-euler-lagrange，弹道映射的轨道是内接于$\Gamma$的闭合多边形长度的临界点。伯克霍夫由此对任意互素的$p$和$q$，只要$0 < p < q$，就找到至少两条周期为$q$、绕桌转$p$圈的轨道[@birkhoff1927]。其中周长最大的多边形是其中之一。我们证明$q = 2$的情形。

::: theorem thm:apm-billiard-two-periodic (两个周期为二的轨道)
每个@def:apm-billiard都至少有两条周期为$2$、且不是同一条弦的轨道。若恰好有两条，则它们分别是它的直径和最窄的弦。
:::

::: proof
周期为$2$的轨道沿一条在两端都垂直于$\Gamma$的弦来回弹跳。由紧致性，存在最长的弦$\gamma(s_1)\gamma(s_2)$。它是$L$的临界点。所以$\partial_1 L = \partial_2 L = 0$，两个角都是$\pi/2$，这条弦就是一个轨道。

对于第二条轨道，设$u(\varphi) = (\cos\varphi, \sin\varphi)$，并设$x_\pm(\varphi)$为$\Gamma$上使$\pm\langle x, u(\varphi) \rangle$取最大值的点。宽度$w(\varphi) = \langle x_+ - x_-, u \rangle$可导；由于$u$在$x_\pm$处垂直于$\Gamma$，故$w'(\varphi) = \langle x_+ - x_-, u'(\varphi) \rangle$。在$w$的极小值处，弦$x_+ - x_-$垂直于$u'$，因而平行于$u$，并且在两端都垂直于$\Gamma$。最长弦的长度为$\max w$。若两条弦重合，则$\min w = \max w$，桌面是等宽的，每个方向都给出周期为$2$的弦。
:::

## 椭圆

对于椭圆$x_1^2/a^2 + x_2^2/b^2 = 1$（其中$a > b > 0$），设$A = \operatorname{diag}(1/a^2, 1/b^2)$。对于椭圆上的点$x$和从它出发的单位速度$v$，Joachimsthal 积分是$J = \langle Ax, v \rangle$。@exr:apm-joachimsthal证明了弹道映射保持$J$。弹道的**焦散线**是一条被轨道每条弦相切的曲线。@fig:apm-ellipse展示了两条轨道及其焦散线。

::: figure fig:apm-ellipse {fig=n10-apm-ellipse panels=2 width=1.0}
椭圆$x^2/4 + y^2 = 1$中的弹道轨道，每条由$40$条弦组成。(a) 从参数$t = 0.3$出发，角度为$0.9$：各条弦绕一个共焦椭圆，其中$\lambda = 0.774$。(b) 从$t = 1.2$出发，角度为$0.8$：各条弦从两焦点$(\pm\sqrt3, 0)$之间穿过，并与一个共焦双曲线相切，其中$\lambda = 1.856$。
:::

::: proposition prop:apm-ellipse-caustic (椭圆的焦散线)
对椭圆中的一条轨道，设$\lambda = a^2 b^2 J^2$，其中$\lambda \ne b^2$。轨道的每条弦都与二次曲线$x_1^2/(a^2 - \lambda) + x_2^2/(b^2 - \lambda) = 1$相切，该曲线与桌面有相同的焦点。当$\lambda < b^2$时它是椭圆，当$b^2 < \lambda < a^2$时它是双曲线。
:::

::: proof
若直线具有单位法向量$n$，且到$0$的距离为$d$，则它恰好与$x_1^2/c_1 + x_2^2/c_2 = 1$相切，当且仅当$d^2 = c_1 n_1^2 + c_2 n_2^2$。对于过$x$、方向为$v$的直线，有$n = (-v_2, v_1)$和$d = x_1 v_2 - x_2 v_1$。因此它恰好与参数为$\lambda$的二次曲线相切，当且仅当$\lambda = b^2 v_1^2 + a^2 v_2^2 - d^2$。取$y = (x_1/a, x_2/b)$为单位向量，并令$z = (b v_1, a v_2)$。于是$\langle y, z \rangle = abJ$和$y_1 z_2 - y_2 z_1 = d$，而恒等式$\langle y, z \rangle^2 + (y_1 z_2 - y_2 z_1)^2 = |y|^2 |z|^2$给出$a^2 b^2 J^2 = b^2 v_1^2 + a^2 v_2^2 - d^2$。由于每条弦的$J$都相同，$\lambda$也都相同。焦点位于$\pm\sqrt{(a^2 - \lambda) - (b^2 - \lambda)}$，与桌面的情况相同。
:::

在@fig:apm-billiard-phase中，满足$\lambda < 1$的轨道绕桌子一周，满足$\lambda > 1$的轨道则绕短轴来回弹跳。椭圆中没有混沌轨道。

::: figure fig:apm-billiard-phase {fig=n10-apm-billiard-phase panels=1 width=1.0}
$x^2/4 + y^2 = 1$中弹道的相柱面，长度为$9.688$，其中$s$从$(2, 0)$量起。$16$条轨道从$(0, 1)$以角度$k\pi/17$射出；每条都位于$J$的一个水平集上。实心点是短轴上周期为$2$的轨道，它是椭圆型的；空心点是长轴上的那条，它是双曲型的。
:::

::: algorithm alg:apm-billiard (弹道映射)
1. 输入：一条周期为$P$的凸曲线$c(t)$，一个参数$t$，以及一个指向桌内的单位速度$v$
2. 沿从$c(t)$出发、方向为$v$的射线，从$c(t + jP/64)$在射线上或在其左侧开始，按$j = 1, \dots, 63$的顺序扫描，找出第一个这样的$j$
3. 在最后扫描的两个参数之间二分，直到最后一位，得到$t'$
4. 反射：$v' \leftarrow 2\langle v, \tau \rangle \tau - v$，其中$\tau$是$t'$处的单位切向量
5. 输出$t'$（模$P$）和$v'$
:::

函数`Bounce`对任意`Curve`都按此算法运行，例如`Ellipse`和`Stadium`。

```go file=examples/N10/symplectic/symplectic.go region=billiard
x0, y0 := c.Point(t)
P := c.Period()
// side(s) > 0 while c(t+s) lies to the right of the ray, <= 0 after it
side := func(s float64) float64 {
    x, y := c.Point(t + s)
    return ((x-x0)*vy - (y-y0)*vx) / s
}
const scan = 64
lo, hi := 0.0, P
for j := 1; j < scan; j++ {
    if side(P*float64(j)/scan) <= 0 {
        hi = P * float64(j) / scan
        break
    }
    lo = P * float64(j) / scan
}
for i := 0; i < 200; i++ { // bisection down to the last bit
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break
    }
    if side(mid) > 0 {
        lo = mid
    } else {
        hi = mid
    }
}
t2 := math.Mod(t+(lo+hi)/2, P)
tx, ty := c.Tangent(t2)
n := math.Hypot(tx, ty)
tx, ty = tx/n, ty/n
d := vx*tx + vy*ty // reflect: keep the tangential part, reverse the normal part
return t2, 2*d*tx - vx, 2*d*ty - vy
```

对于@fig:apm-ellipse中的轨道 (a)，$J = -0.439989324241$，经过$1000$次反弹后它漂移了$3.5 \times 10^{-14}$。接着$\lambda = 0.774362$，并且每条弦都满足证明中关于$1.7 \times 10^{-13}$的相切检验。对于 (b)，$J = -0.681119179680$漂移了$1.3 \times 10^{-14}$，并且$\lambda = 1.855693$。

## 体育场

stadium 的边界是 $C^1$ 但不是 $C^2$，其在各段上的曲率是 $0$，因此 @def:apm-billiard 无法覆盖它。弹跳依然成立。邦尼莫维奇证明了体育场的弹跳映射对于测度 $ds \, dp$ 是遍历的 [@bunimovich1979]：几乎每条轨道都会遍布整个相空间圆柱面，如同 @fig:apm-stadium。两条初始相距 $10^{-10}$ 的轨道，在完成 $10$、$20$、$30$ 和 $40$ 次弹跳后，会分别分离出 $1.81 \times 10^{-6}$、$0.125$、$1.71$ 和 $2.82$。塔巴钦科夫的书是弹跳问题的指南 [@tabachnikov2005]。

::: figure fig:apm-stadium {fig=n10-apm-stadium panels=2 width=1.0}
体育场：两个半径为$1$的半圆，由长度为$2$的线段连接。(a) 从$s = 0.5$出发、角度为$1.0$的轨道的前$30$条弦。(b) 同一轨道在$20000$次反弹中访问的相柱面上$120$乘$40$网格的单元格数：超过$97$%。
:::

::: check chk:apm-billiards
1. 在圆桌中，哪些轨道是周期的？哪些轨道的轨线在桌面上稠密？
2. 对椭圆中的一条轨道，若它的第一条弦经过一个焦点，求$\lambda$。
3. 为什么弹球映射没有吸引不动点？
:::
