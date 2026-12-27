---
title: 两个角和一个距离
---

在@ex:hgt-tree中，我们可以走到树底量出距离。@fig:hgt-opening中的塔建在河对岸，所以塔底够不到。这时只测一个角不够：河边近处的矮塔和远处的高塔，可能测得同一个角。我们需要再测一次。

## 沿直线往回走

在过塔底的一条直线上取两点$A$和$B$，测出塔顶的仰角，并量出距离$AB$（@fig:hgt-two-angles）。离塔较近的点$B$测得的角较大。

::: figure fig:hgt-two-angles {fig=s19-hgt-two-angles width=0.85}
顶端为$P$的物体高$h$，底端$F$在水平地面上。点$A$和$B$与$F$在同一条直线上，且$AB = d$。从$A$看$P$的仰角是$\alpha$，从$B$看是$\beta$，其中$\alpha < \beta$。
:::

::: proposition prop:hgt-two-angles (用两个角测高度)
在@fig:hgt-two-angles中，已知$0^\circ < \alpha < \beta < 90^\circ$，
$$ h = \frac{d \tan \alpha \tan \beta}{\tan \beta - \tan \alpha} . $$ {#eq:hgt-two-angles}
:::

::: proof
三角形$AFP$和$BFP$都在$F$处是直角，并且共用边$FP = h$。在$BFP$中，$\tan \beta = \frac{h}{FB}$，所以$FB = \frac{h}{\tan \beta}$。在$AFP$中，同理有$FA = \frac{h}{\tan \alpha}$。由于$B$位于$A$和$F$之间，所以$FA - FB = d$：
$$ \frac{h}{\tan \alpha} - \frac{h}{\tan \beta} = d, \qquad h \cdot \frac{\tan \beta - \tan \alpha}{\tan \alpha \tan \beta} = d . $$
由于 $\alpha < \beta$，$\tan \alpha < \tan \beta$（@prop:rtt-increasing），因此可以除以 $\tan \beta - \tan \alpha$。这得到了该公式。
:::

你不需要记住公式@eq:hgt-two-angles。做题时，写出两个方程$FA = \frac{h}{\tan \alpha}$和$FB = \frac{h}{\tan \beta}$，再解它们。证明说明了这样做的道理。

::: example ex:hgt-thirty (30°与60°的角)
从$A$看，塔顶的仰角是$30^\circ$。朝塔走20米后，仰角是$60^\circ$。于是
$$ h = \frac{20 \cdot \frac{\sqrt3}{3} \cdot \sqrt3}{\sqrt3 - \frac{\sqrt3}{3}} = \frac{20}{\frac{2\sqrt3}{3}} = 10\sqrt3 \approx 17.32 \text{ m}. $$
这是第二章的@ex:spa-two-angles，其中我们用等腰三角形得到了相同的结果。
:::

::: example ex:hgt-river (河的宽度)
一棵树立在河的对岸。从近岸上一点$B$（与树相对）看，树顶的仰角为$40^\circ$。从同一直线上、离河更远15米的另一点$A$看，树顶的仰角为$28^\circ$。求树的高度和河的宽度。

应用@eq:hgt-two-angles，其中$d = 15$，$\alpha = 28^\circ$，$\beta = 40^\circ$，得到
$$ h = \frac{15 \tan 28^\circ \tan 40^\circ}{\tan 40^\circ - \tan 28^\circ} \approx \frac{15 \cdot 0.5317 \cdot 0.8391}{0.3074} \approx 21.77 \text{ m}. $$
河流的宽度是 $FB = \frac{h}{\tan 40^\circ} \approx 25.95$ 米。我们在这一步使用了 $h$ 的精确值，而不是四舍五入后的值。
:::

## 同一点测两个角

有时，两个角是在同一点对着上下两处的两个物体测的。

::: example ex:hgt-flagpole (一栋楼上的旗杆)
一根旗杆竖立在建筑物的屋顶上。从距离建筑物40米的一点看，建筑物顶部的仰角是$35^\circ$，旗杆顶部的仰角是$41^\circ$。旗杆的长度是多少？

两处顶端在同一垂线上，从该垂线到观察点的水平距离都是40米。楼顶在眼睛上方$40 \tan 35^\circ$，旗杆顶在眼睛上方$40 \tan 41^\circ$。旗杆的长度就是两者之差：
$$ 40 (\tan 41^\circ - \tan 35^\circ) \approx 40 (0.8693 - 0.7002) \approx 6.76 \text{ m}. $$
这里眼睛的高度不影响结果，因为它被消去了。
:::

## 角度误差的影响

测斜仪测量角度的误差约为1度。高度的误差有多大？用@ex:hgt-river的数据，只改变$A$处的角。

| $\alpha$ | $27^\circ$ | $28^\circ$ | $29^\circ$ |
|---|---|---|---|
| $h$ (m) | 19.46 | 21.77 | 24.50 |

1度的误差使高度改变超过10%。原因在@eq:hgt-two-angles的分母里。两个角越接近，差$\tan \beta - \tan \alpha$越小；小的数有一点误差，做起商来就会产生很大的误差。

::: pitfall pit:hgt-close-angles (两点离得太近)
如果$A$和$B$靠得太近，两个角就几乎相等，结果也靠不住。应选两点，使两个角相差$10^\circ$或更多。每个角测几次，取平均值。
:::

::: check chk:hgt-two-angles
1. 从$A$看悬崖顶的仰角是$20^\circ$，从近50米的$B$看是$35^\circ$。求悬崖的高度。
2. 在@fig:hgt-two-angles中，已知$d$、$\alpha$和$\beta$，求距离$AF$。
3. 一座高3米的雕像立在一根柱子上。从地面某一点看，雕像顶部的仰角是$50^\circ$，底部的仰角是$45^\circ$。该点到柱子的距离是多少？
:::
