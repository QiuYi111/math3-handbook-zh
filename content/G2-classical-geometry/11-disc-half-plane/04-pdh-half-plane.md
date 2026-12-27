---
title: 半平面
---

一个将单位圆映射到一条直线的莫比乌斯变换，会将单位圆盘映射到一个半平面。这给出了双曲平面的另一种图像，在这种图像中，等距变换是实矩阵。

::: definition def:pdh-half-plane (半平面模型)
设$\mathbb{U} = \{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$，并设$\psi(z) = i (1 + z)/(1 - z)$。**半平面模型**是$\mathbb{U}$，其距离为$d(\psi z, \psi w) = d(z, w)$，由$\mathbb{D}$给出，其直线为$\mathbb{D}$中直线的像。
:::

::: lean def:pdh-half-plane
:::

我们称$\psi$为凯莱映射。$\mathbb{U}$的理想点是实数以及点$\infty$。

::: proposition prop:pdh-cayley-map (凯莱映射) {lean="none: this library has not stated it yet"}
映射$\psi$是莫比乌斯映射，且对$z$和$w$在$\mathbb{C} \setminus \{ 1 \}$中
$$\operatorname{Im} \psi(z) = \frac{1 - |z|^2}{|1 - z|^2}, \qquad \psi(z) - \psi(w) = \frac{2 i (z - w)}{(1 - z)(1 - w)}.$$
所以$\psi$把$\mathbb{D}$映到$\mathbb{U}$上，并把单位圆映到实轴加上$\infty$。它把$0$、$1$、$-1$分别映到$i$、$\infty$、$0$。
:::

::: proof
将$\psi(z) = i(1 + z)/(1 - z)$乘以$(1 - \overline{z})/(1 - \overline{z})$。分子变为$i(1 + z - \overline{z} - |z|^2)$，其虚部为$1 - |z|^2$，分母变为$|1 - z|^2$。对于第二个公式，$(1 + z)(1 - w) - (1 + w)(1 - z) = 2(z - w)$。因此$\operatorname{Im} \psi(z) > 0$当且仅当$|z| < 1$，且$\psi$将$\mathbb{D}$映射到$\mathbb{U}$。它的逆$w \mapsto (w - i)/(w + i)$将$\mathbb{U}$映射到$\mathbb{D}$，因为当$\operatorname{Im} w > 0$时，$|w - i| < |w + i|$。
:::

## 距离与直线

::: theorem thm:pdh-distance-half-plane (半平面中的距离)
对于$z$和$w$在$\mathbb{U}$中，
$$\cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w}.$$
:::

::: proof
设 $z = \psi(\zeta)$ 和 $w = \psi(\omega)$。由 @prop:pdh-cayley-map，
$$\frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} = \frac{4 |\zeta - \omega|^2}{|1 - \zeta|^2 |1 - \omega|^2} \cdot \frac{|1 - \zeta|^2 |1 - \omega|^2}{2 (1 - |\zeta|^2)(1 - |\omega|^2)} = \frac{2 |\zeta - \omega|^2}{(1 - |\zeta|^2)(1 - |\omega|^2)},$$
这就是$\cosh d(\zeta, \omega) - 1$由@prop:pdh-distance-disc得出。
:::

::: lean thm:pdh-distance-half-plane
:::

对于虚轴上的两个点$i a$和$i b$，满足$0 < a < b$，该公式给出$\cosh d = (a^2 + b^2)/(2ab) = \cosh \ln(b/a)$，所以
$$d(i a, i b) = \ln \frac{b}{a}.$$
特别地，$d(i, 2i) = \ln 2$，且实轴上任何点都距离无限远。映射$\psi$是莫比乌斯映射，因此它保持角，并把广义圆映成广义圆。$\mathbb{D}$的直线与单位圆正交，所以$\mathbb{U}$的直线是$\mathbb{U}$中与实轴正交的广义圆在其中的部分。这些是以实轴上点为圆心的竖直半直线和半圆，如@fig:pdh-half-plane所示。

::: figure fig:pdh-half-plane {fig=g2-pdh-half-plane width=0.9}
左：图$\mathbb{D}$的直线，带有从$-1$到$1$的直径（带斜线）。右：它们在凯莱映射$\psi$下的像。带斜线的直径变成虚轴，以$1$为端点的直线变成竖直半直线。
:::

## 等距变换

::: theorem thm:pdh-half-plane-isometries (半平面的等距变换) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{U}$的等距变换是这些映射
$$z \mapsto \frac{a z + b}{c z + d} \quad (ad - bc > 0) \qquad \text{and} \qquad z \mapsto \frac{a \overline{z} + b}{c \overline{z} + d} \quad (ad - bc < 0),$$
其中$a$、$b$、$c$、$d$为实数。第一类保持定向，并且构成与$\mathrm{PSL}_2(\mathbb{R}) = \mathrm{SL}_2(\mathbb{R}) / \{ \pm I \}$同构的群。
:::

::: proof
对于实数 $a$, $b$, $c$, $d$ 和 $T(z) = (az + b)/(cz + d)$，
$$\operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2}, \qquad T(z) - T(w) = \frac{(ad - bc)(z - w)}{(cz + d)(cw + d)}.$$
若$ad - bc > 0$，第一个公式表明$T$把$\mathbb{U}$映到自身，然后@thm:pdh-distance-half-plane中的因子相互抵消，所以$T$是等距变换。反射$z \mapsto -\overline{z}$是等距变换，而第二类的映射是在其后的一类映射，因为$(a \overline{z} + b)/(c \overline{z} + d) = (-a(-\overline{z}) + b)/(-c(-\overline{z}) + d)$。

反过来，每个等距变换都是至多三个反射的乘积（@thm:hyb-three-reflections），因此只需证明$\mathbb{U}$的每个反射具有第二种形式。$\mathbb{D}$的反射是关于$\mathbb{D}$的一条直线$K$的反演$\iota$（@thm:pdh-disc-isometric）。映射$\psi \iota \psi^{-1}$是反莫比乌斯的，固定广义圆$\psi(K)$的每个点，且不是恒等映射。关于$\psi(K)$的反演具有相同的性质。两者的乘积是固定$\psi(K)$中三个点的莫比乌斯映射，所以由@prop:pdh-three-points它是恒等映射，因此该反射就是关于$\psi(K)$的反演。对于圆心为$x_0$、半径为$r$的半圆，这是
$$z \mapsto x_0 + \frac{r^2}{\overline{z} - x_0} = \frac{x_0 \overline{z} + r^2 - x_0^2}{\overline{z} - x_0},$$
行列式为$-r^2 < 0$。对于竖直线$\operatorname{Re} z = x_0$，其值为$z \mapsto 2x_0 - \overline{z}$，行列式为$-1$。

实矩阵的作用如@thm:pdh-inversive-mobius所示，实矩阵的乘积仍是实矩阵，其行列式之积等于乘积的行列式。因此，等距变换是列表中的映射。一个正行列式的实矩阵是$\mathrm{SL}_2(\mathbb{R})$中某矩阵的正倍数，两个$\mathrm{SL}_2(\mathbb{R})$的矩阵若给出相同的映射，则它们仅相差因子$\pm 1$（@prop:pmap-pgl-kernel）。
:::

三种类型的@thm:hyb-classification在$\mathbb{U}$中很容易看出。映射$z \mapsto z + 1$仅固定$\infty$，因此它是抛物型的。映射$z \mapsto 2z$固定理想点$0$和$\infty$，因此它是沿虚轴的平移，平移量为$\ln 2$。映射$z \mapsto (z \cos \theta + \sin \theta)/(-z \sin \theta + \cos \theta)$固定$i$，因此它是椭圆型的。它在$i$处的导数是$e^{2i\theta}$，因此它是以$i$为中心的旋转，旋转角为$2\theta$。

## 由交叉比求距离

::: proposition prop:pdh-distance-cross-ratio (距离与交比) {lean="none: this library has not stated it yet"}
设$z \ne w$在$\mathbb{U}$内，设$p$和$q$为过这两点的直线的两端。则
$$d(z, w) = \big| \ln (z, w; p, q) \big|,$$
对于复数，交叉比为@def:pmap-cross-ratio。
:::

::: proof
一个一阶等距变换将$T$映射到$p$和$q$，并将$0$和$\infty$映射到。对于实数$p$和$q$，取$T(z) = \pm (z - p)/(z - q)$，符号使行列式为正；当$q = \infty$时取$T(z) = z - p$，当$p = \infty$时取$T(z) = -1/(z - q)$。它保持距离和交叉比（@thm:pmap-cross-ratio-invariant）。通过$T z$和$T w$的直线两端为$0$和$\infty$，因此是虚轴，且为$T z = i a$和$T w = i b$。由@lem:pmap-cross-ratio-coordinates，
$$(ia, ib; 0, \infty) = \frac{0 - ia}{0 - ib} = \frac{a}{b},$$
和 $d(ia, ib) = |\ln(b/a)|$。
:::

::: check chk:pdh-half-plane
1. 求$\mathbb{U}$中的$d(i, 1 + i)$。
2. 求过$-1 + i$和$1 + i$的$\mathbb{U}$线，并求其端点。
3. 证明$z \mapsto -1/z$是$\mathbb{U}$的一个等距变换，并求其不动点。
:::
