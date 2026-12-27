---
title: Cook方法
---

为证明$\Omega(t) \varphi$收敛，对它求导。若$\varphi \in D(H_0)$且$D(H_0) \subset D(H)$，则导数为$i e^{itH} (H - H_0) e^{-itH_0} \varphi$；当$V e^{-itH_0} \varphi$衰减得足够快时，该导数可积。这就是**Cook方法**。

::: theorem thm:scat-cook (Cook方法)
设$H_0$为自伴算子，$V$在$D(H_0) \subset D(V)$上为对称算子，且$H = H_0 + V$在$D(H_0)$上为自伴算子。假设稠密集合$\mathcal{D} \subset D(H_0)$有
$$ \int_1^\infty \lVert V e^{-itH_0} \varphi \rVert \, dt < \infty \qquad (\varphi \in \mathcal{D}) . $$ {#eq:scat-cook}
则$\Omega_+$存在。$\Omega_-$也同样存在（含$\int_{-\infty}^{-1}$）。
:::

::: proof
设 $\varphi \in D(H_0)$ 和 $u(t) = e^{-itH_0} \varphi$，它位于 $D(H_0) = D(H)$ 中且包含 $H_0 u(t) = e^{-itH_0} H_0 \varphi$。对于 $h \ne 0$，
$$ \frac{\Omega(t + h) \varphi - \Omega(t) \varphi}{h} = e^{i(t + h)H} \, \frac{u(t + h) - u(t)}{h} + \frac{e^{i(t + h)H} - e^{itH}}{h} \, u(t) . $$
当$h \to 0$时，第一个分式趋于$-i H_0 u(t)$；$e^{i(t + h)H}$有界（界为$1$）且强连续，因此第一项趋于$-i e^{itH} H_0 u(t)$；由@thm:ston-stone，第二项趋于$i e^{itH} H u(t)$。所以
$$ \frac{d}{dt} \Omega(t) \varphi = i e^{itH} V e^{-itH_0} \varphi . $$
这对$t$连续。由于$V$是对称的，它是可闭算子；因此由闭图像定理（@thm:omap-closed-graph），它是从配备图像范数的$D(H_0)$到$\mathcal{H}$的有界算子，而$t \mapsto u(t)$关于图像范数连续。所以对$\varphi \in \mathcal{D}$和$1 \le s < t$，
$$ \lVert \Omega(t) \varphi - \Omega(s) \varphi \rVert = \Big\lVert \int_s^t e^{iuH} V e^{-iuH_0} \varphi \, du \Big\rVert \le \int_s^t \lVert V e^{-iuH_0} \varphi \rVert \, du , $$
由@eq:scat-cook，当$s \to \infty$时它趋于$0$。因此$\Omega(t) \varphi$是柯西列并收敛。对一般的$\varphi$和$\varepsilon > 0$，取$\varphi' \in \mathcal{D}$使$\lVert \varphi - \varphi' \rVert < \varepsilon$。由于$\lVert \Omega(t) \rVert = 1$，有$\lVert \Omega(t) \varphi - \Omega(s) \varphi \rVert < 2\varepsilon + \lVert \Omega(t) \varphi' - \Omega(s) \varphi' \rVert$；当$s$和$t$足够大时，它小于$3\varepsilon$。
:::

在$\mathbb{R}^3$中，自由运动发生扩散：由@prop:fpde-dispersion，
$$ \lVert e^{-itH_0} \varphi \rVert_\infty \le (4\pi |t|)^{-3/2} \lVert \varphi \rVert_1 \qquad (\varphi \in L^1 \cap L^2) . $$ {#eq:scat-dispersive}
$L^2$中的势感受到波包的上确界范数，且$|t|^{-3/2}$在无穷远处可积。

::: theorem thm:scat-short-range (短程势)
设$V \in L^2(\mathbb{R}^3)$是实值的，且$H = -\Delta + V$在$H^2(\mathbb{R}^3)$上成立。则$\Omega_\pm(H, -\Delta)$存在。
:::

::: proof
由@thm:krel-kato，$V$是$H_0$有界的，界为$0$，因此$H$在$D(H_0)$上自伴，且$D(H_0) \subset D(V)$。设$\mathcal{D}$为施瓦茨空间，它在$L^2$中稠密，且包含于$L^1 \cap H^2$。对$\varphi \in \mathcal{D}$和$|t| \ge 1$，由@eq:scat-dispersive，
$$ \lVert V e^{-itH_0} \varphi \rVert_2 \le \lVert V \rVert_2 \, \lVert e^{-itH_0} \varphi \rVert_\infty \le \lVert V \rVert_2 \, (4\pi |t|)^{-3/2} \lVert \varphi \rVert_1 , $$
并且 $\int_1^\infty t^{-3/2} \, dt = 2$。@thm:scat-cook给出了两个极限。
:::

@fig:scat-cook展示了高斯波包情形下@eq:scat-cook的被积函数。对高斯波包可以算出它；只要$|V(x)| \le C (1 + |x|)^{-\beta}$且$\beta > 1$（@exr:scat-cook-power），Cook方法就有效。

::: figure fig:scat-cook {fig=n12-scat-cook width=0.95}
在$\mathbb{R}^3$中取$\varphi(x) = e^{-|x|^2/2}$，在对数坐标下作$\lVert V e^{-itH_0} \varphi \rVert$对$t$的图，并除以它在$t = 0$处的值。实线：$V = e^{-|x|^2}$，当$t$大时斜率为$-\frac32$。虚线：$V = (1 + |x|)^{-1}$，斜率为$-1$，不可积。
:::

对库仑势$V = \gamma / |x|$，Cook方法失效，波算子也不存在。速度为$v$的波包在时刻$t$位于$vt$附近，因此沿其路径的势约为$\gamma / (|v| t)$，它积累的相位$\int V \, dt$像$\log t$一样增长（@fig:scat-coulomb）。Dollard证明了$\Omega_\pm$不存在，而修正后的算子
$$ \Omega^D_\pm = \operatorname*{s-lim}_{t \to \pm \infty} e^{itH} \exp\Big( -itH_0 - i \operatorname{sgn}(t) \frac{\gamma}{2 \sqrt{H_0}} \log |t| \Big) $$
存在，且具有@thm:scat-intertwining的性质[@reedsimon1979]。这里$2\sqrt{H_0}$是能量为$H_0$的自由波包的速度$|v|$。

::: figure fig:scat-coulomb {fig=n12-scat-coulomb width=0.95}
经典运动$\dot x = 2p$（$\dot p = -V'(x)$）沿直线运动，从$x = 1$、$p = 1$出发，作出相位$\Phi(t) = \int_0^t V(x(s)) \, ds$对$\log_{10} t$的图。实线：库仑势$V = 1/x$，斜率为$\frac{\ln 10}{2 p_\infty} \approx 0.81$（对$\log_{10} t$），即$\frac{1}{2 p_\infty}$（对$\ln t$），其中$p_\infty = \sqrt 2$是最终动量。虚线：Yukawa势$V = e^{-x}/x$，其相位收敛。
:::

::: check chk:scat-cook
1. 在一维中，$\lVert e^{-itH_0} \varphi \rVert_\infty$像$|t|^{-1/2}$一样衰减。@thm:scat-short-range的证明在那里成立吗？
2. $1/|x|$是否在$L^2(\mathbb{R}^3)$中？
:::
