---
title: 开普勒问题
---

**开普勒问题**是质量为$m$的质点在中心场中的运动，该场的势能为$U(r) = -k/r$，其中$k > 0$。对于绕固定太阳（质量为$m_0$）的行星，$k = G m_0 m$。由@eq:nwtn-relative-gravity可知，引力两体问题是$m = \mu$、$k = G m_1 m_2$的情形。本节证明**开普勒定律**[@arnold1989, §8]，[@landau1976, §15]。行星沿椭圆运动，太阳位于一个焦点上，且在相等时间内扫过相等面积。周期的平方与半长轴的立方成正比。

## 比内方程

方法是把轨道描述为$u = 1/r$关于角度的函数。令$M > 0$。则由@eq:nwtn-m-polar可知，$\theta$在$t$上严格递增，所以$r$和$u$是$\theta$的$C^2$函数。写出$\dot u = du/d\theta$。

::: proposition prop:nwtn-binet (比内方程)
在具有势能$U(r)$和$M > 0$的中央场中，函数$u(\theta) = 1/r$满足
$$ \ddot u + u = -\frac{m}{M^2} \frac{d}{du} U(1/u) . $$ {#eq:nwtn-binet-general}
对于开普勒问题，这是$\ddot u + u = mk/M^2$。
:::

::: proof
由@eq:nwtn-m-polar，得$\theta' = Mu^2/m$。因此$r' = -\dot u \, \theta'/u^2 = -(M/m)\dot u$和$r'' = -(M/m)\ddot u \, \theta' = -(M^2/m^2) u^2 \ddot u$成立。@prop:nwtn-effective-potential的径向方程$m r'' = -U'(r) + M^2/(mr^3)$变为
$$ -\frac{M^2}{m} u^2 \ddot u = -U'(1/u) + \frac{M^2}{m} u^3 . $$
除以$-M^2u^2/m$，并使用$\frac{d}{du} U(1/u) = -U'(1/u)/u^2$。对于$U = -k/r$，$U(1/u) = -ku$。
:::

::: lean prop:nwtn-binet
:::

## 轨道是圆锥曲线

::: theorem thm:nwtn-kepler-orbit (开普勒问题的轨道)
设开普勒问题的一个运动具有能量$E$和$M > 0$，且
$$ p = \frac{M^2}{mk} , \qquad e = \sqrt{1 + \frac{2EM^2}{mk^2}} . $$ {#eq:nwtn-p-e}
则对于某个角度$\theta_0$，轨道是该曲线
$$ r = \frac{p}{1 + e\cos(\theta - \theta_0)} , $$ {#eq:nwtn-conic}
其中$1 + e\cos(\theta - \theta_0) > 0$。这是一条以中心为焦点的二次曲线，离心率为$e$：当$e = 0$时是圆，当$E < 0$时是椭圆，当$E = 0$时是抛物线，当$E > 0$时是双曲线的一支。对于$E < 0$，半长轴为$a = -k/(2E)$，且$p = a(1 - e^2)$。
:::

::: proof
$\ddot u + u = 1/p$的解为$u = (1 + \varepsilon\cos\varphi)/p$，带$\varphi = \theta - \theta_0$，其中$\varepsilon \ge 0$和$\theta_0$为常数。由@prop:nwtn-effective-potential和$r' = -(M/m)\dot u$的能量得，
$$ E = \frac{M^2}{2m}(\dot u^2 + u^2) - ku = \frac{k}{2p}(1 + \varepsilon^2 + 2\varepsilon\cos\varphi) - \frac{k}{p}(1 + \varepsilon\cos\varphi) = \frac{k}{2p}(\varepsilon^2 - 1) , $$
因为$M^2/(mp) = k$。所以$\varepsilon^2 = 1 + 2pE/k$，并且$\varepsilon = e$。

若$e = 0$，轨道为圆$r = p$。设$e > 0$和$\theta_0 = 0$。由$\psi = \theta + \pi$，@eq:nwtn-conic变为$r = e(p/e)/(1 - e\cos\psi)$。由@thm:plr-conic可知，这是以极点为焦点、离心率为$e$、准线距离为$p/e$且旋转了$\pi$的圆锥曲线。由@thm:fdx-eccentricity可知，它是椭圆、抛物线或双曲线，当$e < 1$、$e = 1$或$e > 1$时，即当$E < 0$、$E = 0$或$E > 0$时。当$e > 1$时，运动具有$r > 0$，围绕焦点的分支为@thm:plr-conic。

运动覆盖整条曲线。由于$r \ge p/(1 + e)$，能量限制了速度，所以状态在每个有界时间区间内都保持在紧集内。因此，解在所有时间上存在（N4，@thm:exu-blowup）。又$\theta' = M/(mr^2) > 0$。若$\theta$在$1 + e\cos(\theta - \theta_0) > 0$处有极限，则$r$将保持有界，而$\theta'$将始终大于一个正常数，矛盾。当$t \to -\infty$时，结论同样成立。

对于$e < 1$，最近点和最远点满足$r = p/(1 + e)$和$r = p/(1 - e)$。它们的和是$2a = 2p/(1 - e^2)$，而$1 - e^2 = -2pE/k$给出$a = -k/(2E)$。
:::

::: lean thm:nwtn-kepler-orbit
:::

在椭圆上，$\theta' = M/(mr^2) \ge M/(m r_{\max}^2) > 0$，因此该点不断绕椭圆运行。其半短轴为$b = a\sqrt{1 - e^2} = \sqrt{ap}$。能量固定为$a$，进而角动量固定为$e$。@fig:nwtn-conics展示了从同一初始条件出发的四种轨道类型。

::: figure fig:nwtn-conics {fig=c8-nwtn-conics width=0.75}
单位质量在$-\mathbf{x}/\lvert\mathbf{x}\rvert^3$场中，受$(1, 0)$作用且具有$(0, v)$速度时的轨道。这里$M = v$、$p = v^2$和$E = v^2/2 - 1$，因此为$e = \lvert v^2 - 1 \rvert$。速度$1$、$1.2$、$\sqrt2$和$1.6$分别对应圆周轨道、运行椭圆、抛物线和双曲线，对应于$e = 0$、$0.44$、$1$和$1.56$。
:::

## 开普勒第三定律

::: proposition prop:nwtn-third-law (开普勒第三定律)
一个半长轴为 $a$ 的椭圆轨道，其周期为 $T = 2\pi \sqrt{m a^3/k}$。因此，围绕一个固定太阳质量为 $m_0$ 的轨道周期为 $T^2 = 4\pi^2 a^3/(G m_0)$，两体系统中轨道周期为 $T^2 = 4\pi^2 a^3/(G(m_1 + m_2))$，相对轨道的周期为 $a$。
:::

::: proof
第一个公式是@exr:nwtn-third-law：面积$\pi ab$以速率$M/(2m)$变化，速率为@cor:nwtn-areal。然后代入$k = G m_0 m$，或$m = \mu$和$k = G m_1 m_2$。@sec:nwtn-kepler-equation给出了第二种证明。
:::

::: lean prop:nwtn-third-law
:::

::: example ex:nwtn-running-elements (运行轨道的要素)
运行轨道有 $m = k = 1$、$\mathbf{x}_0 = (1, 0, 0)$ 和 $\mathbf{v}_0 = (0, 1.2, 0)$。于是 $E = 0.72 - 1 = -0.28$、$\mathbf{M} = (0, 0, 1.2)$。所以 $p = 1.44$、$e^2 = 1 - 2 \cdot 0.28 \cdot 1.44 = 0.1936$ 和 $e = 0.44$。接着 $a = 1/0.56 = 25/14 = 1.785714$、$b = \sqrt{ap} = 1.603567$、$r_{\min} = p/(1 + e) = 1$ 和 $r_{\max} = p/(1 - e) = 2.571429$。周期是 $T = 2\pi (25/14)^{3/2} = 14.993321$。初始时 $r = r_{\min}$，所以 $\theta_0 = 0$，轨道是 $r = 1.44/(1 + 0.44\cos\theta)$，如 @fig:nwtn-opening 所示。
:::

::: example ex:nwtn-escape (逃逸速度)
一个点满足$M > 0$时，能逃逸到无穷远，当且仅当其轨道是抛物线或双曲线，也就是当$E \ge 0$，或$\frac12 m v^2 \ge k/r$：
$$ v \ge v_{\mathrm{esc}} = \sqrt{\frac{2k}{mr}} = \sqrt{\frac{2Gm_0}{r}} . $$
这是$\sqrt2$倍的@ex:nwtn-circular的圆周速度。在$r = 1$的运行单位中，它等于$\sqrt2 = 1.414214$，即@fig:nwtn-conics中抛物线的速度。
:::

::: pitfall pit:nwtn-binet-zero (宾特方程需要 M > 0)
对于$M = 0$，角度不会改变，且$u$不是$\theta$的函数。轨道位于中心引出的一条射线上，而非圆锥曲线，尽管@eq:nwtn-p-e给出了$p = 0$和$e = 1$。
:::

::: check chk:nwtn-kepler
1. 对于$m = k = 1$，一个运动具有$E = -0.5$和$M = 1$。求$p$、$e$、$a$和$T$。
2. 一颗彗星有$e = 0.9$和$r_{\min} = 0.5$，以及$m = k = 1$。求$a$、$r_{\max}$和$T$。
3. 在$-\mathbf{x}/\lvert\mathbf{x}\rvert^3$场中，半径为2的圆与从$(1, 0)$出发、速度$(0, 1.3)$的轨道，哪一个周期更长？
:::
