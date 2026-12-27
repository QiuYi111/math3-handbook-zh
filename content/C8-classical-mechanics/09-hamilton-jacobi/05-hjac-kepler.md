---
title: 再谈开普勒问题
---

第1章用Runge-Lenz向量解了开普勒问题（@thm:nwtn-runge-lenz）。现在我们用分离变量法在空间中求解它，并得到正则坐标，其中六个变量有五个是常数[@goldsteinpoolesafko2002，第10章]。

## 球坐标系

设$U = -k/r$，其中$k > 0$，并使用球坐标$(r, \vartheta, \varphi)$，其中$\vartheta$是从$x_3$轴量起的角。哈密顿函数是一个链（@prop:hjac-separation）：
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{H_2}{r^2} \Bigr) - \frac kr , \qquad H_2 = p_\vartheta^2 + \frac{H_3^2}{\sin^2\vartheta} , \qquad H_3 = p_\varphi . $$ {#eq:hjac-spherical}
这里$H_3$是角动量$\mathbf{M}$的分量$M_3$，并且$H_2 = \lvert\mathbf{M}\rvert^2$。第二个结论成立，是因为由@prop:cross-orthogonal有$\lvert\mathbf{p}\rvert^2 = p_r^2 + \lvert\mathbf{M}\rvert^2/r^2$。我们取$E$、$M = \lvert\mathbf{M}\rvert$和$M_3$作为参数。假设
$$ \lvert M_3 \rvert < M , \qquad -\frac{mk^2}{2M^2} < E < 0 . $$ {#eq:hjac-kepler-domain}
轨道是一个椭圆，其偏心率为$0 < e < 1$，轨道平面不是平面$x_3 = 0$。运动向上穿过平面$x_3 = 0$的点称为升交点。设$\iota$为倾角，满足$\cos\iota = M_3/M$及$0 < \iota < \pi$。

在升交点处，$\vartheta$减小，因此该处有$p_\vartheta < 0$。设$r_{\min}$为下转折点，并设
$$ S = M_3\varphi + \int_\vartheta^{\pi/2}\sqrt{M^2 - \frac{M_3^2}{\sin^2s}}\,ds + \int_{r_{\min}}^r\sqrt{2mE + \frac{2mk}s - \frac{M^2}{s^2}}\,ds . $$ {#eq:hjac-kepler-s}

::: proposition prop:hjac-kepler (开普勒问题的完全积分) {lean="none: the integrals from the turning points are in Lean, but the angles of the orbit in space are not worked out there"}
在@eq:hjac-kepler-domain成立的集合上，$p_r > 0$和$p_\vartheta < 0$成立，函数$S$是参数为$(E, M, M_3)$的完全积分。设$u$为偏心异常，设$f$为中心到最近点的夹角。设$\psi$为从升交点到天体的夹角，设$h$为从$x_1$轴到节点的夹角。则
$$ \frac{\partial S}{\partial E} = \frac T{2\pi}(u - e\sin u) , \qquad \frac{\partial S}{\partial M} = \psi - f , \qquad \frac{\partial S}{\partial M_3} = h . $$ {#eq:hjac-kepler-derivatives}
:::

::: proof
由@prop:hjac-separation可知$S$是完全积分，由@lem:hjac-turning可知我们可以对积分号下进行求导。

*半径。* 用$0 < u < \pi$写出$r = a(1 - e\cos u)$。式@eq:hjac-kepler-s中最后一个根是$w_r = \sqrt{mk/a}\;ae\sin u/r$，因为其平方的零点为$a(1 \pm e)$。对于第二个积分，令$v = 1/r$，并使用$2mE + 2mkv - M^2v^2 = \frac{m^2k^2}{M^2}\bigl( e^2 - (\frac{M^2v}{mk} - 1)^2 \bigr)$。从$r_{\min}$到$r$的积分为
$$ \int\frac{m\,dr}{w_r} = \sqrt{\frac{ma^3}k}\,(u - e\sin u) , \qquad \int\frac{M\,dr}{r^2w_r} = \arccos\Bigl( \frac1e\Bigl( \frac{M^2}{mkr} - 1 \Bigr) \Bigr) . $$ {#eq:hjac-true-anomaly}
由@prop:nwtn-third-law得根为$T/(2\pi)$，由圆锥曲线方程（@thm:nwtn-kepler-orbit）得第二个积分为$f$。

*角度。* 由@exr:hjac-central可知，$\vartheta$上的积分在$M$处导数为$\psi$，在$M_3$处导数为$-(\varphi - h)$。因此$\partial S/\partial M = \psi - f$和$\partial S/\partial M_3 = h$。
:::

现在@thm:hjac-jacobi给出了关于运动的全部信息。第二个和第三个函数是常数：指向最近点的方向和交点方向都不改变。第一个函数是$t + \text{const}$，即开普勒方程@prop:nwtn-kepler-equation。@fig:hjac-kepler将其与牛顿方程的数值解作了比较。

::: figure fig:hjac-kepler {fig=c8-hjac-kepler width=0.75}
运行轨道。曲线是牛顿方程的龙格-库塔解。点由积分@eq:hjac-central-motion给出，在@eq:hjac-substitution中取等步长$s$。两者都有$e = 0.44$。对于$U = -1/r$，变量$s$是偏近点角$u$。
:::

## 德劳内变量

$E$的导数每个周期增加$T$。用比$E$更好的参数，可将其化为一个角度，该角度每个周期增加$2\pi$。

::: definition def:hjac-delaunay (德劳内变量) {lean="none: it needs the angles of the orbit in space from the complete integral of the Kepler problem, which is not in Lean"}
设$\mathcal{D}$为开普勒问题的状态$(\mathbf{x}, \mathbf{p})$的集合，满足$0 < e < 1$和$\lvert M_3 \rvert < M$。$\mathcal{D}$中某状态的**德劳内变量**是三个动量
$$ \Lambda = \sqrt{mka} , \qquad M = \lvert\mathbf{M}\rvert , \qquad M_3 , $$ {#eq:hjac-delaunay}
以及三个模$2\pi$的角度。平均近点角为$\ell = 2\pi(t - t_0)/T$，其中$t_0$是经过最近点的时刻。角度$g$在轨道平面内从升交点量到最近点，$h$从$x_1$轴量到升交点。
:::

在天文学中，动量写作$L$、$G$和$H$。这里$L$是拉格朗日函数，$H$是哈密顿函数，因此我们使用其他字母。

::: proposition prop:hjac-delaunay (德劳内映射是典范映射) {lean="none: it needs the complete integral of the Kepler problem, which is not in Lean"}
映射$(\mathbf{x}, \mathbf{p}) \mapsto (\ell, g, h, \Lambda, M, M_3)$是从$\mathcal{D}$到$(\mathbb{R}/2\pi\mathbb{Z})^3 \times \{0 < M < \Lambda, \lvert M_3 \rvert < M\}$的典范微分同胚，具有形式$d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$。在这些变量中
$$ H = -\frac{mk^2}{2\Lambda^2} , \qquad \ell' = \frac{mk^2}{\Lambda^3} = \frac{2\pi}T , $$ {#eq:hjac-delaunay-h}
其余五个变量是常量。
:::

::: proof
由$E = -k/(2a)$得$H$。其导数$mk^2/\Lambda^3 = \sqrt{k/(ma^3)}$为$2\pi/T$。

*在$p_r > 0$和$p_\vartheta < 0$之处。* 将$E = -mk^2/(2\Lambda^2)$代入$S$。结果是一个以$\Lambda$、$M$、$M_3$为新动量的生成函数。由@eq:hjac-kepler-derivatives及链式法则，它关于这些新动量的导数为$u - e\sin u = \ell$、$\psi - f = g$和$h$。因此该映射（记作$\Delta$）由@prop:hjac-generating可知在那里是典范的。

*处处成立。* 映射$\Delta$在$\mathcal{D}$上是光滑的。事实上，$e\cos u = 1 - r/a$、$e\sin u = \mathbf{x} \cdot \mathbf{p}/\Lambda$和$e > 0$使$u$和$\ell$光滑。角度$g$和$h$是光滑且非$0$的向量之间的夹角。设$\sigma$为拉回形式与$\omega$之差。$H$的流保持$\omega$。映射$\Delta$将其映为$\ell \mapsto \ell + 2\pi s/T(\Lambda)$，即@eq:hjac-delaunay-h的流，后者保持新形式。所以$H$的流保持$\sigma$。若$g \ne \pi/2$，则轨道上有某点使$0 < f < \pi$且$\cos(f + g) > 0$，即$p_r > 0$且$p_\vartheta < 0$。该处$\sigma = 0$，从而沿整个轨道$\sigma = 0$。将状态绕$\mathbf{M}$作微小旋转会改变$g$，所以满足$g = \pi/2$的状态没有内点。又$\sigma$连续。因此$\sigma = 0$在$\mathcal{D}$上成立。

典范映射是局部微分同胚。这六个量确定椭圆、椭圆在空间中的位置以及天体在椭圆上的位置，且给定集合中的每个值都会出现。因此$\Delta$是双射，从而是微分同胚。
:::

::: pitfall pit:hjac-delaunay (变量失效之处)
对于圆轨道，没有最近点，$\ell$和$g$未定义。若轨道位于平面$x_3 = 0$内，则没有节点，$g$和$h$未定义。在该平面内进行具有$\mathbf{M} = M\mathbf{e}_3$、$0 < M < \Lambda$的运动时，使用配对$(\ell, \Lambda)$和$(\varpi, M)$，其中$\varpi$是从$x_1$轴到最近点的角度。该证明对它们成立于$S = M\theta + \int w_r\,dr$。
:::

::: algorithm alg:hjac-delaunay (由位置和动量求德劳内变量)
1. 输入：$m > 0$，$k > 0$，状态$(\mathbf{x}, \mathbf{p})$满足$\mathbf{x} \ne \mathbf{0}$
2. 计算 $E = \lvert\mathbf{p}\rvert^2/(2m) - k/\lvert\mathbf{x}\rvert$、$\mathbf{M} = \mathbf{x} \times \mathbf{p}$ 和 $\mathbf{A} = \frac1m\mathbf{p} \times \mathbf{M} - k\,\mathbf{x}/\lvert\mathbf{x}\rvert$。
3. 若$E \ge 0$、$\mathbf{M} = \mathbf{0}$、$\mathbf{A} = \mathbf{0}$或$M_1 = M_2 = 0$，则停止：状态不在$\mathcal{D}$中
4. 令$a = -k/(2E)$、$\Lambda = \sqrt{mka}$和$M = \lvert\mathbf{M}\rvert$
5. 设$u$为向量$(1 - \lvert\mathbf{x}\rvert/a, \; \mathbf{x} \cdot \mathbf{p}/\Lambda)$的夹角，$e$为其长度，并令$\ell = u - e\sin u$
6. 以$\mathbf{n} = (-M_2, M_1, 0)$为基准，设$h$为$(-M_2, M_1)$的角，设$g$为$\bigl( \mathbf{n} \cdot \mathbf{A}, \; (\mathbf{M} \times \mathbf{n}) \cdot \mathbf{A}/M \bigr)$的角。
7. 返回 $(\ell, g, h, \Lambda, M, M_3)$，角度使用 $[0, 2\pi)$。
:::

```go file=examples/C8/hamjac/hamjac.go region=delaunay

// Variables returns the Delaunay variables of the state (x, p) of a mass m in
// the potential energy -k/r. It fails if the orbit is not an ellipse with
// 0 < e < 1, or if its plane is the plane x3 = 0.
func Variables(m, k float64, x, p kepler.Vec) (Delaunay, error) {
    r := x.Norm()
    e := p.Dot(p)/(2*m) - k/r
    am := x.Cross(p)
    a := p.Cross(am).Scale(1 / m).Add(x.Scale(-k / r))
    if e >= 0 || am.Norm() == 0 || a.Norm() == 0 || (am[0] == 0 && am[1] == 0) {
        return Delaunay{}, ErrState
    }
    axis := -k / (2 * e)
    lambda := math.Sqrt(m * k * axis)
    ec, es := 1-r/axis, x.Dot(p)/lambda // e cos u and e sin u
    node := kepler.Vec{-am[1], am[0], 0}
    return Delaunay{
        L:      angle(math.Atan2(es, ec) - es),
        G:      angle(math.Atan2(am.Cross(node).Dot(a)/am.Norm(), node.Dot(a))),
        H:      angle(math.Atan2(am[0], -am[1])),
        Lambda: lambda, M: am.Norm(), M3: am[2],
    }, nil
}

// angle moves an angle to the interval [0, 2 pi).
func angle(x float64) float64 {
    x = math.Mod(x, 2*math.Pi)
    if x < 0 {
        x += 2 * math.Pi
    }
    if x >= 2*math.Pi {
        x = 0
    }
    return x
}

```

在排除的情形附近，第5步和第6步中的向量很短，角度误差会很大。

::: example ex:hjac-running-delaunay (运行轨道)
设 $m = k = 1$ 和 $a = 25/14$。则 $\Lambda = \sqrt{25/14} = 1.336306$、$H = -1/(2\Lambda^2) = -0.28$ 和 $\ell' = \Lambda^{-3} = 0.419066$，即 $2\pi/14.993321$。轨道位于平面 $x_3 = 0$内，因此由 @pit:hjac-delaunay可知其变量为 $\ell$、$\varpi = 0$、$\Lambda$ 和 $M = 1.2$。绕 $x_1$轴倾斜 $30$度：$\mathbf{p}(0) = (0, 1.2\cos\frac\pi6, 0.6)$。现在六个变量均存在。初始时 $\ell = g = h = 0$，且 $M_3 = 1.2\cos\frac\pi6 = 1.039230$。
:::

@fig:hjac-delaunay沿这条轨道比较两个角。

::: figure fig:hjac-delaunay {fig=c8-hjac-delaunay width=0.8}
沿龙格-库塔解的运行轨道的两个周期。平均近点角$\ell$（带标记）来自@alg:hjac-delaunay的第5步，沿斜率为$0.419066$的直线增长。中心角$f$（虚线）在最近点附近增长快，远离最近点时增长慢。两者每个周期都增加$2\pi$。
:::

当$H$与开普勒问题略有不同时（例如月球运动），这些变量最有用。此时除$\ell$外，其余变量都缓慢变化。@def:kam-averaging-principle描述了这种缓慢变化，@prop:kam-homological指出哪些小扰动项可以在一阶近似下消去。

::: check chk:hjac-kepler
1. 对$m = k = 1$和半径为$r_0$的圆轨道，求$\Lambda$和$\ell'$。圆轨道有哪些德劳内变量？
2. 用$\Lambda$和$M$表示$e$。
3. 具有$M_3 = 0$和$M > 0$的轨道是什么形状？其中哪些处于$\mathcal{D}$之中？
:::
