---
title: 弧、扇形和转动的轮子
---

用度表示时，弧长为$\frac{\pi a}{180}\, r$，扇形面积为$\frac{a}{360}\pi r^2$。用弧度表示时，这两个公式就没有繁琐的系数了。本节中，我们用它们来计算地球上的弧长、比萨饼切片的面积，以及轮子转动的距离。

## 弧与扇形

::: proposition prop:rad-arc-sector (弧度制下的弧与扇形)
设半径为$r$的圆中，一个扇形的圆心角为$\theta$弧度，且$0 < \theta \le 2\pi$。那么它的弧长为$s$，面积为$A$，其中
$$ s = r\theta, \qquad A = \frac12 r^2 \theta = \frac12 r s . $$
:::

::: proof
设角为$a$度，则由@prop:rad-convert得$\theta = \frac{\pi a}{180}$。由@prop:rad-arc-degrees得$s = \frac{\pi a}{180}\, r = r\theta$。由@prop:disc-sector，把3.14换成精确值$\pi$，可得面积为$A = \frac{a}{360} \pi r^2 = \frac12 \cdot \frac{\pi a}{180} \cdot r^2 = \frac12 r^2\theta$。最后，$\frac12 r^2\theta = \frac12 r \cdot r\theta = \frac12 rs$。
:::

@fig:rad-sector中标出了三个量$r$、$\theta$和$s$。公式$A = \frac12 rs$看起来像底为$s$、高为$r$的三角形面积。把扇形分成许多细小的扇形。每一个细小扇形几乎都是高为$r$的三角形，而它们的底边加起来正好是弧$s$。

::: figure fig:rad-sector {fig=s19-rad-sector width=0.4}
一个半径为$r$、角度为$\theta$的扇形。弧长为$s = r\theta$，面积为$A = \frac12 r^2\theta$。
:::

::: example ex:rad-pendulum (单摆)
@fig:rad-opening中的单摆有$r = 1$米，且$\theta = 20^\circ = \frac{\pi}{9}$。摆锤从最低点到右端走过$s = 1 \cdot \frac{\pi}{9} \approx 0.349$米。一次完整的摆动中，摆锤从左端到右端走过$2 \cdot 0.349 \approx 0.698$米。
:::

::: example ex:rad-pizza (一块比萨饼)
一块比萨饼的半径为15厘米，切下的一块圆心角为0.8弧度。这块饼皮的弧长为$15 \cdot 0.8 = 12$厘米。这块饼的面积为$\frac12 \cdot 15^2 \cdot 0.8 = 90\ \text{cm}^2$。
:::

这个公式也可以反过来用：半径为$r$的圆上长为$s$的弧，所对的角为$\theta = \frac{s}{r}$。

::: example ex:rad-earth (地球上的距离)
地球近似于一个半径为6371公里的球体。河内位于北纬$21^\circ$。河内与同一经线上的赤道点在地球中心处的夹角为$21^\circ = \frac{21\pi}{180}$。因此，河内沿经线距赤道约$6371 \cdot \frac{21\pi}{180} \approx 2335$公里。纬度每1度约合$6371 \cdot \frac{\pi}{180} \approx 111$公里。

一条道路有一段圆弧形弯道，圆弧半径为200米，弧长为150米。道路转过角度$\frac{150}{200} = 0.75$，约为$42.97^\circ$。
:::

::: pitfall pit:rad-arc-degrees (角度制下的公式误用为弧度公式)
公式$s = r\theta$和$A = \frac12 r^2\theta$只适用于用弧度表示的$\theta$。如果把$20^\circ$的角写成$\theta = 20$，那么1米长的摆绳上的单摆会走过20米。要先把度换算成弧度。
:::

## 角速度

匀速转动的轮子，在相等时间内转过相等的角度。轮子上每一点转过的角度都相同，但离中心较远的点走得更远。

::: definition def:rad-angular-speed (角速度)
轮子以恒定速率绕中心转动。如果它在时间$t$内转过弧度角$\theta$，那么它的**角速度**为$\omega = \frac{\theta}{t}$。
:::

角速度的单位是弧度每秒、弧度每分钟或弧度每小时。每分钟转$n$整圈的轮子，角速度为每分钟$2\pi n$弧度。

::: proposition prop:rad-speed (轮子上一点的速度)
轮子上离轮心$r$远的一点，以角速度$\omega$转动时，沿它的圆周运动的速度为$v = r\omega$。
:::

::: proof
在时间$t$内，轮子转过角$\omega t$。由@prop:rad-arc-sector，该点沿圆周走过弧长$r \cdot \omega t$。它的速度等于路程除以时间，即$\frac{r\omega t}{t} = r\omega$。
:::

::: example ex:rad-bicycle (自行车轮)
自行车轮的半径为0.35米，每秒转3圈。它的角速度为每秒$\omega = 3 \cdot 2\pi = 6\pi \approx 18.85$弧度。轮胎接触地面，所以自行车的速度等于轮胎上一点的速度：每秒$v = 0.35 \cdot 6\pi \approx 6.60$米，约合每小时23.8公里。
:::

::: example ex:rad-rotation (转动的地球)
地球约24小时绕轴自转一圈，所以每小时转$\omega = \frac{2\pi}{24} \approx 0.262$弧度。赤道上一点在半径为6371公里的圆上运动，速度为每小时$6371 \cdot \frac{2\pi}{24} \approx 1668$公里。河内在一个较小的圆上运动。它到轴线的距离等于$6371\cos 21^\circ$乘以@prop:uci-point，所以它的速度约为每小时$6371 \cos 21^\circ \cdot \frac{2\pi}{24} \approx 1557$公里。
:::

一条链条或皮带连接两个轮子，如@fig:rad-gears所示，并以同一速度运动$v$。每个轮子转动时，其边缘上的各点都以这个速度运动。因此$r_1\omega_1 = r_2\omega_2 = v$，小轮转得更快。

::: figure fig:rad-gears {fig=s19-rad-gears width=0.62}
自行车链条连接一个半径为$r_1$的前链轮和一个半径为$r_2$的后链轮。链条以速度$v = r_1\omega_1 = r_2\omega_2$运动。
:::

::: check chk:rad-arcs
1. 一个圆的半径是 6 厘米。求对应圆心角为 $\frac{2\pi}{3}$ 的弧长和扇形面积。
2. 一条长 10 cm 的弧位于半径为 4 cm 的圆上。求这条弧所对的角，用弧度表示，并用度表示。
3. 一台风扇每分钟转 900 圈，扇叶长 20 cm。求它的角速度（用弧度每秒表示），以及一片扇叶尖端的线速度。
:::
