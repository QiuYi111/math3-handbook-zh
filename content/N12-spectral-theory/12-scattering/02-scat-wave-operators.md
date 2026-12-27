---
title: 波算子
---

设$H$和$H_0$在$\mathcal{H}$上自伴。主要情形是$H_0 = -\Delta$作用在$H^2(\mathbb{R}^n)$上、以及$H = H_0 + V$，其中$V$是实势，使得$H$在$D(H_0)$上自伴，例如由@thm:krel-kato-rellich保证。定义
$$ \Omega(t) = e^{itH} e^{-itH_0} , $$
这是一个幺正算子。由@eq:scat-asymptotic，$\lVert e^{-itH} \psi - e^{-itH_0} \varphi \rVert = \lVert \psi - \Omega(t) \varphi \rVert$，所以$\psi$恰好当$t \to \infty$时，才追随$\varphi$的自由运动，即$\Omega(t) \varphi \to \psi$。

::: definition def:scat-wave-operator (波动算子)
配对$(H, H_0)$的**波算子**是
$$ \Omega_\pm = \Omega_\pm(H, H_0) = \operatorname*{s-lim}_{t \to \pm \infty} e^{itH} e^{-itH_0} , $$
其中它们存在，也就是说，对每个$\varphi \in \mathcal{H}$，$\lim \Omega(t) \varphi$都存在。
:::

所以$\Omega_- \varphi$是这样的态：在遥远的过去，它的运动就是$\varphi$的自由运动；而$\Omega_+ \varphi$是在遥远的未来像$\varphi$一样运动的态。@fig:scat-wave-operator显示了@sec:scat-opening的势阱中的$\Omega_- \varphi$。若$V = 0$，则$\Omega_\pm = I$（@exr:scat-free）。

::: figure fig:scat-wave-operator {fig=n12-scat-wave-operator width=0.95}
@fig:scat-opening的势阱，以及以$0$为中心、平均波数为$0.4$的自由波包$\varphi$；$\psi = \Omega_- \varphi$按$\Omega(-300) \varphi$计算。(a) $|e^{-itH_0} \varphi|^2$（虚线）和$|e^{-itH} \psi|^2$（实线）在$t = -60$与$t = 0$处。(b) $\lVert e^{-itH} \psi - e^{-itH_0} \varphi \rVert$关于$t$的以10为底的对数图：当$t \to -\infty$时，真实运动趋近自由运动，一直降到约$10^{-4}$，即停留在势阱附近的波包慢部分的大小。在$t = -300$处，距离按构造为$0$，图在此处停止于$t = -240$。
:::

::: theorem thm:scat-intertwining (intertwining（缠绕关系）)
若$\Omega = \Omega_+$或$\Omega_-$存在，则：

1. $\Omega$是等距算子，且它的值域是闭的；
2. $e^{isH} \Omega = \Omega e^{isH_0}$ 对所有 $s \in \mathbb{R}$；
3. $\Omega D(H_0) \subset D(H)$ 和 $H \Omega = \Omega H_0$ 在 $D(H_0)$；
4. 如果$H_0$具有纯绝对连续谱，例如$H_0 = -\Delta$，则$\operatorname{ran} \Omega \subset \mathcal{H}_{ac}(H)$。
:::

::: proof
1. $\lVert \Omega \varphi \rVert = \lim \lVert \Omega(t) \varphi \rVert = \lVert \varphi \rVert$，且等距变换的像集是完备的，因此是闭集。

2. $e^{isH} \Omega(t) = \Omega(t + s) e^{isH_0}$。将此式应用于$\varphi$，并令$t \to \pm \infty$；由于$e^{isH}$有界，左边趋于$e^{isH} \Omega \varphi$。

3. 设 $\varphi \in D(H_0)$。由第2部分，
$$ \frac{e^{isH} \Omega \varphi - \Omega \varphi}{s} = \Omega \, \frac{e^{isH_0} \varphi - \varphi}{s} \to \Omega (i H_0 \varphi) \qquad (s \to 0) . $$
由@def:ston-generator和@thm:ston-stone，得$\Omega \varphi \in D(H)$和$i H \Omega \varphi = i \Omega H_0 \varphi$。

4. 对于非实数$z$，第3部分给出$(z - H) \Omega \varphi = \Omega (z - H_0) \varphi$在$D(H_0)$上成立，因此预解式$R_H(z) = (z - H)^{-1}$和$R_{H_0}(z)$满足$R_H(z) \Omega = \Omega R_{H_0}(z)$。令$\psi = \Omega \varphi$。则由$\langle \psi, R_H(z) \psi \rangle = \langle \Omega \varphi, \Omega R_{H_0}(z) \varphi \rangle = \langle \varphi, R_{H_0}(z) \varphi \rangle$可得$\Omega^* \Omega = I$。取$z = \lambda + i\varepsilon$和泊松核$P_\varepsilon(u) = \frac{\varepsilon}{\pi (u^2 + \varepsilon^2)}$，将虚部除以$-\pi$，得到
$$ \int P_\varepsilon(\lambda - s) \, d\mu_\psi(s) = \int P_\varepsilon(\lambda - s) \, d\mu^0_\varphi(s) , $$
其中$\mu_\psi$是$\psi$关于$H$的谱测度，$\mu^0_\varphi$是$\varphi$关于$H_0$的谱测度。乘以$g \in C_c(\mathbb{R})$并关于$\lambda$积分。由@thm:fub-fubini，两边变为$\int (P_\varepsilon * g) \, d\mu$；当$\varepsilon \to 0$时，$P_\varepsilon * g \to g$有界且逐点收敛，因此由@thm:mct-dominated得$\int g \, d\mu_\psi = \int g \, d\mu^0_\varphi$。$\mathbb{R}$上的有限Borel测度由这些积分确定（这就是@thm:rmk-riesz中的唯一性），所以$\mu_\psi = \mu^0_\varphi$，它是绝对连续的。因此$\psi \in \mathcal{H}_{ac}(H)$（@def:spbd-spectral-types）。
:::

由第3部分，波算子把$\mathcal{H}$上的$H_0$映到$\operatorname{ran} \Omega_\pm$上的$H$：$H$在值域上的限制与$H_0$酉等价。由第4部分，这些值域位于$\mathcal{H}_{ac}(H)$中，因此$H$的特征向量与两者都正交，且当$H$有束缚态时，$\Omega_\pm$不是酉算子。波算子在改变算子对时也有良好性质：对酉算子$U$（@exr:scat-unitary-change），有$\Omega_\pm(U H U^*, U H_0 U^*) = U \Omega_\pm U^*$；当右侧存在时（@exr:scat-chain-rule），有$\Omega_\pm(A, C) = \Omega_\pm(A, B) \Omega_\pm(B, C)$。

::: check chk:scat-wave-operators
1. 设 $H_0 = -\Delta$ 和 $H\psi = E\psi$。从定义直接证明 $\langle \psi, \Omega_\pm \varphi \rangle = 0$。
2. 是否有$\Omega_+^* \Omega_+ = I$？是否有$\Omega_+ \Omega_+^* = I$？
:::
