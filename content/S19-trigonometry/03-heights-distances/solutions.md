---
title: 答案与解法
---

## 自我检测

::: answer chk:hgt-elevation
1. 旗杆高$40 \tan 27^\circ + 1.5 \approx 20.38 + 1.5 = 21.88$米。
2. 该飞机相对于机场的高度也是$8^\circ$（@prop:hgt-equal）。所以距离是$\frac{1200}{\tan 8^\circ} \approx 8538$米。
3. 影子长$\frac{3}{\tan 45^\circ} = 3$米，与旗杆一样长。
:::

::: answer chk:hgt-two-angles
1. 由@eq:hgt-two-angles，$h = \frac{50 \tan 20^\circ \tan 35^\circ}{\tan 35^\circ - \tan 20^\circ} \approx 37.90$米。
2. 在三角形$AFP$中，$AF = \frac{h}{\tan \alpha}$。由@eq:hgt-two-angles可知，这是$AF = \frac{d \tan \beta}{\tan \beta - \tan \alpha}$。
3. 设$x$为距离，$c$为柱子的高度。那么$c = x \tan 45^\circ = x$，且$c + 3 = x \tan 50^\circ$。相减得：$3 = x(\tan 50^\circ - \tan 45^\circ)$，所以$x = \frac{3}{\tan 50^\circ - 1} \approx 15.65$米。
:::

::: answer chk:hgt-bearings
1. 东北是$045^\circ$，东南是$135^\circ$，西南是$225^\circ$。
2. 由@prop:hgt-back可知，它是$215^\circ - 180^\circ = 035^\circ$。
3. 与南线所成的锐角是$250^\circ - 180^\circ = 70^\circ$。该平面位于起点西边$300 \sin 70^\circ \approx 281.9$公里，南边$300 \cos 70^\circ \approx 102.6$公里。
:::

::: answer chk:hgt-space
1. 三角形$AFB$在$F$处是直角，所以$AB$的中点$N$到$A$、$B$和$F$的距离相等。因此$FN = \frac{AB}{2} \approx 47.21$米。仰角$\gamma$满足$\tan \gamma = \frac{39.06}{47.21}$，所以$\gamma \approx 39.61^\circ$。
2. 对角线从底面的一个顶点延伸到顶面的对角顶点。它在底面上的垂足是底面的另一个顶点，距离为$\sqrt2$。所以$\tan \theta = \frac{1}{\sqrt2}$，且$\theta \approx 35.26^\circ$。
3. 走$h = 0.1$公里，距离大约是$\sqrt{2 \cdot 6371 \cdot 0.1} \approx 35.70$公里。
:::

## 练习题

::: solution exr:hgt-lighthouse
从船上看山顶的仰角是$7^\circ$（@prop:hgt-equal）。距离是$\frac{45}{\tan 7^\circ} \approx 366.5$米。
:::

::: solution exr:hgt-shadow
$\tan \alpha = \frac{4}{6.5}$，所以 $\alpha \approx 31.61^\circ$。
:::

::: solution exr:hgt-building
眼睛上方的部分是$60 \tan 35^\circ \approx 42.01$米。这座建筑大约高$42.01 + 1.5 = 43.51$米。
:::

::: solution exr:hgt-exact
高度是 $30 \tan 60^\circ = 30\sqrt3 \approx 51.96$ 米。在距离 $\frac{30\sqrt3}{\tan 30^\circ} = \frac{30\sqrt3}{\sqrt3 / 3} = 90$ 米处，仰角为 $30^\circ$。
:::

::: solution exr:hgt-bearing-names
(a) 西是$270^\circ$，西北是$315^\circ$。

(b) $047^\circ + 180^\circ = 227^\circ$.

(c) $312^\circ - 180^\circ = 132^\circ$.
:::

::: solution exr:hgt-components
与南线所成的锐角是$180^\circ - 125^\circ = 55^\circ$。船位于起点以东$20 \sin 55^\circ \approx 16.38$公里、以南$20 \cos 55^\circ \approx 11.47$公里处。
:::

::: solution exr:hgt-two-buildings
俯角是$35^\circ$，第一栋楼的顶部高出地面40米。所以距离是$d = \frac{40}{\tan 35^\circ} \approx 57.13$米。较高楼的顶部比第一栋楼的顶部高$d \tan 25^\circ \approx 26.64$米。所以它的高度约为$40 + 26.64 = 66.64$米。
:::

::: solution exr:hgt-approach
由@eq:hgt-two-angles与$d = 400$，$\alpha = 12^\circ$及$\beta = 18^\circ$，
$$ h = \frac{400 \tan 12^\circ \tan 18^\circ}{\tan 18^\circ - \tan 12^\circ} \approx 245.9 \text{ m} . $$
:::

::: solution exr:hgt-balloon
设$h$为气球的高度，$F$为气球正下方$AB$上的点。那么$AF = \frac{h}{\tan 40^\circ}$，且$FB = \frac{h}{\tan 55^\circ}$。两者之和为1000米，所以
$$ h = \frac{1000}{\frac{1}{\tan 40^\circ} + \frac{1}{\tan 55^\circ}} \approx 528.6 \text{ m} . $$
:::

::: solution exr:hgt-ship-two
第一个位置离悬崖底部的距离是$\frac{60}{\tan 10^\circ} \approx 340.28$米，第二个是$\frac{60}{\tan 20^\circ} \approx 164.85$米。船大约行驶了$340.28 - 164.85 = 175.4$米。
:::

::: solution exr:hgt-return
航向相差$90^\circ$，所以航线转了直角。距离为$\sqrt{250^2 + 180^2} \approx 308.1$公里。起点处第一航向与指向终点的连线所成的角满足$\tan \varphi = \frac{180}{250}$，所以$\varphi \approx 35.75^\circ$。从起点看终点，方位约为$040^\circ + 35.75^\circ = 075.75^\circ$。返航时，飞机沿方位$255.75^\circ$飞行，约$256^\circ$。
:::

::: solution exr:hgt-walk
第一部分向东走$5 \sin 70^\circ \approx 4.698$公里，向北走$5 \cos 70^\circ \approx 1.710$公里。第二部分与南线成锐角$20^\circ$，向西走$3 \sin 20^\circ \approx 1.026$公里，向南走$3 \cos 20^\circ \approx 2.819$公里。走完后，行人位于起点以东$4.698 - 1.026 = 3.672$公里、以南$2.819 - 1.710 = 1.109$公里处。距离为$\sqrt{3.672^2 + 1.109^2} \approx 3.84$公里。它与南线的夹角满足$\tan \varphi = \frac{3.672}{1.109}$，所以$\varphi \approx 73.20^\circ$，方位为$180^\circ - 73.20^\circ \approx 106.8^\circ$。
:::

::: solution exr:hgt-room
地板的对角线是$\sqrt{5^2 + 4^2} = \sqrt{41} \approx 6.403$米。绳子、这条对角线和房间的一条竖边构成直角三角形。所以绳子长$\sqrt{41 + 9} = \sqrt{50} \approx 7.07$米。角$\theta$与地板的夹角满足$\tan \theta = \frac{3}{\sqrt{41}}$，所以$\theta \approx 25.10^\circ$。
:::

::: solution exr:hgt-window
设$d$为窗到塔的距离。塔底在窗下方$a$处，所以$\tan \beta = \frac{a}{d}$，且$d = \frac{a}{\tan \beta}$。塔顶在窗上方$d \tan \alpha$处。所以塔高为
$$ a + d \tan \alpha = a + \frac{a \tan \alpha}{\tan \beta} = a \, \frac{\tan \beta + \tan \alpha}{\tan \beta} . $$
:::

::: hint exr:hgt-slope
求树脚与人之间的水平距离以及树高于人的高度。然后使用水平距离和角度 $35^\circ$。
:::

::: solution exr:hgt-slope
树底与人之间的水平距离为$30 \cos 10^\circ \approx 29.54$米，树底高出人$30 \sin 10^\circ \approx 5.21$米。树顶在人上方$29.54 \tan 35^\circ \approx 20.69$米处。所以树高约为$20.69 - 5.21 = 15.48$米。
:::

::: hint exr:hgt-south-west
设$F$为塔底。用$h$求出$FA$和$FB$，并利用$F$处南与西之间的直角。
:::

::: solution exr:hgt-south-west
（a）如同@ex:hgt-tower-space，$FA = \frac{h}{\tan \alpha}$且$FB = \frac{h}{\tan \beta}$。南与西在$F$处成直角，所以
$$ d^2 = FA^2 + FB^2 = h^2 \left( \frac{1}{\tan^2 \alpha} + \frac{1}{\tan^2 \beta} \right) . $$
除以括号，再开平方。

（b）$\frac{1}{\tan^2 30^\circ} = 3$ 和 $\frac{1}{\tan^2 45^\circ} = 1$。所以 $h = \frac{100}{\sqrt4} = 50$ 米。
:::

::: hint exr:hgt-pass
求三角形$STL$的各个角，其中$L$是灯塔。使用$T$处的外角。
:::

::: solution exr:hgt-pass
设$L$为灯塔。角$TSL$为$30^\circ$。三角形$STL$在$T$处的外角为$60^\circ$，所以由@cor:pll-exterior-angle得$\angle SLT = 60^\circ - 30^\circ = 30^\circ$。所以该三角形是等腰三角形，$TL = TS = 10$公里。当船离灯塔最近时，到灯塔的连线垂直于航线。这个距离是$TL \sin 60^\circ = 10 \cdot \frac{\sqrt3}{2} = 5\sqrt3 \approx 8.66$公里。
:::

::: hint exr:hgt-two-lights
这条线与地球在两个灯塔之间的点$H$相切。线的每一段是一个塔顶到地平线的距离。
:::

::: solution exr:hgt-two-lights
从顶到顶的连线与地球相切于$H$。从第一个塔顶看，$H$是地平线，距离为$\sqrt{2 \cdot 6371 \cdot 0.04} \approx 22.58$公里。从第二个塔顶看，地平线距离为$\sqrt{2 \cdot 6371 \cdot 0.06} \approx 27.65$公里。所以灯光可照到约$22.58 + 27.65 = 50.23$公里。地球上的弧长几乎等于这些长度，所以这也等于两座灯塔之间的距离。
:::

::: hint exr:hgt-best-angle
将每一个变化与它所属组的中间值进行比较。
:::

::: solution exr:hgt-best-angle
（a）对于$9^\circ$、$10^\circ$和$11^\circ$：7.92米、8.82米和9.72米。对于$44^\circ$、$45^\circ$和$46^\circ$：48.28米、50.00米和51.78米。对于$79^\circ$、$80^\circ$和$81^\circ$：257.2米、283.6米和315.7米。

（b）在$10^\circ$附近，每升高一度，高度约变化10%。在$45^\circ$附近约变化3.5%。在$80^\circ$附近又约变化10%，且向上变化大于向下变化。所以最佳位置在仰角接近$45^\circ$的地方，即距离约等于高度的地方。
:::

::: hint exr:hgt-statue
过雕像顶端$T$和底端$B$的圆与地面相切于$X_0$。求$FX_0$，其中$F$为柱子底端，且满足@prop:cir-tangent-secant。对于地面上任意另一点$X$，将$\angle BXT$与内接角比较。
:::

::: solution exr:hgt-statue
设$F$为柱底，$B$为雕像底，$T$为其顶端，所以$FB = 6$，且$FT = 9$。过点$B$和$T$作一个圆，使它与地面相切于点$X_0$，切点在人这一侧。由@prop:cir-tangent-secant得$FX_0^2 = FB \cdot FT = 54$。故$FX_0 = \sqrt{54} = 3\sqrt6 \approx 7.35$米。

设$X \ne X_0$为地面在此侧的另一点。地面仅在$X_0$处接触圆，因此$X$在圆外。线段$XT$穿过圆的内部，故它在$X$与$T$之间再次与圆相交于点$Y$。由@cor:cir-same-arc得$\angle BYT = \angle BX_0T$。角$BYT$是三角形$BXY$的外角，因此大于$\angle BXY = \angle BXT$（@thm:pll-exterior-inequality）。所以$\angle BXT < \angle BX_0T$，雕像在距离$3\sqrt6 \approx 7.35$米处看起来最大。在那里，$T$和$B$的仰角分别为$\frac{9}{\sqrt{54}}$和$\frac{6}{\sqrt{54}}$，约为$50.77^\circ$和$39.23^\circ$，因此雕像占据的角度为$11.54^\circ$。
:::
