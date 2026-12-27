---
title: 微分方程与共振
---

以后各章都不需要这个与N4的联系，N4是微分方程卷。

## 共振被视为一种增益 {#sec:ltis-link-n4 link=N4}

N4 用拉普拉斯变换$V(s) = \int_0^\infty v(t)\, e^{-st}\, dt$（@def:lsys-laplace）求解如@eq:ltis-rc的方程。该变换将求导变为乘法，$\mathcal{L}[v'](s) = sV(s) - v(0)$（@thm:lsys-laplace-derivative）。因此，电路在时间域$0$的方程变为$V(s) = \frac{U(s) + RC\, v(0)}{1 + RC\, s}$。因子$H(s) = \frac{1}{1 + RC\, s}$是@eq:lsys-transfer的传递函数。在虚轴上，当$s = 2\pi i \xi$时，它就是频率响应@eq:ltis-rc-frequency。

串联一个线圈后，方程中出现二阶导数，形式为$y'' + c\, y' + \omega_0^2\, y = \omega_0^2\, u$，即带有阻尼$c$的弹簧上质点的运动方程。对于$u = \cos \omega t$，增益是@prop:lsys-resonance中振幅的$\omega_0^2$倍。对于$\omega_0 = 1$和$c = 0.25$，增益在$\omega = \omega_0$附近出现峰值$4.03$：该频率处输出的音调是输入的 4 倍。因此，N4 的共振是频率响应的一个尖锐峰值。

只有一个电容器的电路没有峰值。包含两个旧输出的递推关系可以有峰值，第 5 章将它放在选定的频率处。
