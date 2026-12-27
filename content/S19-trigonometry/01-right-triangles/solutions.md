---
title: 答案与解法
---

## 自我检测

::: answer chk:rtt-sides
1. 斜边是$PR$，与直角相对。与$P$相对的边是$QR$。与$R$相邻的直角边是$QR$，因为$RP$是斜边。
2. 两者的高度与影长之比都是$\frac{2}{3}$，所以这座楼高$\frac23 \cdot 27 = 18$米。
3. 由@thm:rtt-ratios，两个直角三角形中对边与斜边的比都是$\frac34$。所以这条边是$\frac34 \cdot 10 = 7.5$。
:::

::: answer chk:rtt-ratios
1. 斜边是$\sqrt{64 + 225} = 17$。所以$\sin A = \frac{8}{17}$，$\cos A = \frac{15}{17}$，$\tan A = \frac{8}{15}$。
2. $\sin^2 A = 1 - 0.36 = 0.64$，且$\sin A > 0$，所以$\sin A = 0.8$。然后$\tan A = \frac{0.8}{0.6} = \frac43$。
3. 是：两条直角边为3和1的直角三角形中，与直角边3相对的角有$\tan A = 3$。否：由@prop:rtt-basic，对每个锐角都有$\sin A < 1$。
:::

::: answer chk:rtt-complement
1. $\cos 72^\circ = \sin 18^\circ$，且$\tan 25^\circ = \frac{1}{\tan 65^\circ}$。
2. $\cos 20^\circ = \sin 70^\circ$，所以由@prop:rtt-increasing可知，大小顺序为$\sin 20^\circ < \sin 50^\circ < \cos 20^\circ$。
3. 由@prop:rtt-complement，$\tan A \cdot \tan(90^\circ - A) = \tan A \cdot \frac{1}{\tan A} = 1$。
:::

::: answer chk:rtt-solve
1. 两条直角边是$20 \sin 35^\circ \approx 11.47$和$20 \cos 35^\circ \approx 16.38$。
2. 与直角边7相对的角有$\tan A = \frac79$，所以$A \approx 37.87^\circ$。另一个角是$90^\circ - A \approx 52.13^\circ$。
3. 风筝在手$60 \sin 50^\circ \approx 45.96$米上方，所以大约在地面上方47.46米。
:::

## 练习题

::: solution exr:rtt-name
斜边是$XZ = y$。与$X$相对的边是$YZ = x$。以$Z$为顶点的两条直角边是$ZY$和斜边，所以与$Z$相邻的边是$YZ = x$。所以$\sin X = \frac{x}{y}$，$\cos X = \frac{z}{y}$，$\tan X = \frac{x}{z}$，$\sin Z = \frac{z}{y}$，$\tan Z = \frac{z}{x}$。
:::

::: solution exr:rtt-compute
斜边是$\sqrt{25 + 144} = 13$。对于与边5相对的角：$\sin = \frac{5}{13}$，$\cos = \frac{12}{13}$，$\tan = \frac{5}{12}$。对于与边12相对的角：$\sin = \frac{12}{13}$，$\cos = \frac{5}{13}$，$\tan = \frac{12}{5}$。
:::

::: solution exr:rtt-hyp-leg
另一条直角边是$\sqrt{625 - 49} = \sqrt{576} = 24$。所以$\sin A = \frac{7}{25}$，$\cos A = \frac{24}{25}$，$\tan A = \frac{7}{24}$。
:::

::: solution exr:rtt-calc
（a）$\sin 25^\circ \approx 0.4226$、$\cos 63^\circ \approx 0.4540$和$\tan 78^\circ \approx 4.7046$。

（b）$A \approx 23.58^\circ$、$B \approx 31.79^\circ$和$C \approx 63.43^\circ$。
:::

::: solution exr:rtt-sides-from
（a）两条直角边是$12 \sin 28^\circ \approx 5.63$和$12 \cos 28^\circ \approx 10.60$。

（b）对边是$8 \tan 40^\circ \approx 6.71$。由$8 = c \cos 40^\circ$，斜边是$c = \frac{8}{\cos 40^\circ} \approx 10.44$。
:::

::: solution exr:rtt-one-ratio
取直角边7和24。斜边是$\sqrt{49 + 576} = 25$。所以$\sin A = \frac{7}{25}$，$\cos A = \frac{24}{25}$。
:::

::: solution exr:rtt-shadow-angle
太阳的角$\alpha$有$\tan \alpha = \frac{1.8}{2.5} = 0.72$，所以$\alpha \approx 35.75^\circ$。旗杆的高度与影长之比相同，所以它高$0.72 \cdot 15 = 10.8$米。第二个问题不需要角，只需要这个比，如@ex:rtt-shadow。
:::

::: solution exr:rtt-ladder-rule
兰兰站在离墙$6 \cos 75^\circ \approx 1.55$米的地方，顶端高$6 \sin 75^\circ \approx 5.80$米。
:::

::: solution exr:rtt-rhombus
两条对角线把菱形分成四个直角三角形，直角边为5和12。所以边长是$\sqrt{25 + 144} = 13$。在其中一个三角形中，长对角线端点处的角有$\tan = \frac{5}{12}$，所以约为$22.62^\circ$，菱形在该处的角约为$45.24^\circ$。菱形的另一个角是$180^\circ - 45.24^\circ \approx 134.76^\circ$。
:::

::: solution exr:rtt-hill
（a）路是斜边，所以上升$2000 \sin 6^\circ \approx 209$米。

（b）$\tan A = \frac{10}{100} = 0.1$，所以$A \approx 5.71^\circ$。10%的坡度比$10^\circ$的角更平缓。
:::

::: solution exr:rtt-order
（a）由@prop:rtt-basic，$\tan A = \frac{\sin A}{\cos A}$，其中$0 < \cos A < 1$、$\sin A > 0$。一个正数除以0与1之间的数会变大，所以$\tan A > \sin A$。

（b）由@prop:rtt-complement，$\cos 80^\circ = \sin 10^\circ$，$\cos 25^\circ = \sin 65^\circ$。由@prop:rtt-increasing，$\sin 10^\circ < \sin 25^\circ < \sin 65^\circ < \sin 70^\circ$。所以$\cos 80^\circ < \sin 25^\circ < \cos 25^\circ < \sin 70^\circ$。
:::

::: solution exr:rtt-iso-area
从顶角作的高把三角形分成两个直角三角形，斜边为8，顶角一半是$20^\circ$。半底边是$8 \sin 20^\circ \approx 2.74$，所以底边约为5.47。高是$8 \cos 20^\circ \approx 7.52$。面积是$\frac12 \cdot 5.47 \cdot 7.52 \approx 20.57$。
:::

::: solution exr:rtt-pentagon
中心的五个三角形是等腰三角形，顶角为$\frac{360^\circ}{5} = 72^\circ$。其中一个三角形的高把它分成两个直角三角形，中心处的角为$36^\circ$，对边为5。所以到一边的距离是$\frac{5}{\tan 36^\circ} \approx 6.88$。面积是$5 \cdot \frac12 \cdot 10 \cdot 6.88 \approx 172.0$。
:::

::: solution exr:rtt-square-sum
由@prop:rtt-basic，$(\sin A + \cos A)^2 = \sin^2 A + 2 \sin A \cos A + \cos^2 A = 1 + 2 \sin A \cos A$。第二个等式只是把加号换成减号。对于$A = 30^\circ$：$(0.5 + 0.8660)^2 \approx 1.8660$和$1 + 2 \cdot 0.5 \cdot 0.8660 = 1.8660$；$(0.5 - 0.8660)^2 \approx 0.1340$和$1 - 0.8660 = 0.1340$。
:::

::: hint exr:rtt-altitude
利用三角形$BCH$的内角和性质。然后观察直角三角形$ACH$和$BCH$，它们的斜边分别为$AC = \cos A$和$BC = \sin A$。
:::

::: solution exr:rtt-altitude
（a）三角形$BCH$在$H$处是直角，角$B = 90^\circ - A$。它的第三个角是$180^\circ - 90^\circ - (90^\circ - A) = A$。

（b）$AC = 1 \cdot \cos A$和$BC = \sin A$。三角形$ACH$在$H$处为直角，锐角$A$，斜边为$AC$，因此$AH = AC \cos A = \cos^2 A$和$CH = AC \sin A = \sin A \cos A$。三角形$BCH$在$H$处为直角，$A$角在$C$处，斜边为$BC$。边$HB$是这个角的对边，因此$HB = BC \sin A = \sin^2 A$。

（c）由@lem:pyt-foot-between可知，垂足$H$位于$A$与$B$之间。所以$AH + HB = AB$，即$\cos^2 A + \sin^2 A = 1$。这是S16中毕达哥拉斯定理第一种证明的思路。
:::

::: hint exr:rtt-perimeter
用$c$和$A$表示两条直角边。对于（b），从两条直角边分别为5和12的三角形中求出$\sin A$和$\cos A$。
:::

::: solution exr:rtt-perimeter
（a）两条直角边是$c \sin A$和$c \cos A$，所以周长是$c + c \sin A + c \cos A$。

由$\tan A = \frac{5}{12}$得$\sin A = \frac{5}{13}$和$\cos A = \frac{12}{13}$。所以$c \left(1 + \frac{17}{13}\right) = \frac{30c}{13} = 30$，且$c = 13$。直角边是$13 \cdot \frac{5}{13} = 5$和12。
:::

::: hint exr:rtt-bounds
将和平方。对于上界，使用$(\sin A - \cos A)^2 \ge 0$。
:::

::: solution exr:rtt-bounds
设$s = \sin A$和$c = \cos A$，两者均为正数。由@exr:rtt-square-sum，得$(s + c)^2 = 1 + 2sc > 1$。又由$s + c > 0$，所以$s + c > 1$。

又$(s - c)^2 = 1 - 2sc \ge 0$，所以$2sc \le 1$和$(s + c)^2 = 1 + 2sc \le 2$。所以$s + c \le \sqrt2$。等号成立需要$s = c$，即$\sin A = \cos A = \sin(90^\circ - A)$。由@cor:rtt-one-angle得$A = 90^\circ - A$，所以$A = 45^\circ$。再由@ex:rtt-forty-five得$s + c = 2 \cdot \frac{\sqrt2}{2} = \sqrt2$。
:::

::: hint exr:rtt-chord
三角形$OPQ$是等腰三角形。从$O$引出的高平分这条弦，也平分$O$处的角。
:::

::: solution exr:rtt-chord
三角形$OPQ$中，$OP = OQ = r$。设$M$为$PQ$的中点。在等腰三角形中，中线$OM$也是高，并且平分$O$处的角。所以三角形$OMP$在$M$处为直角，$A$角在$O$处，斜边为$r$。于是$PM = r \sin A$和$PQ = 2r \sin A$。

当$r = 1$且$2A = 60^\circ$时，弦是$2 \sin 30^\circ = 1$。确实，三角形$OPQ$是等腰三角形，顶角$60^\circ$在$O$处，所以另外两个角也是$60^\circ$，它是等边三角形：$PQ = OP = 1$。
:::

::: hint exr:rtt-cube
立方体的体对角线、底面的一条对角线和一条竖直棱构成一个直角三角形。
:::

::: solution exr:rtt-cube
让对角线从底面的一个顶点 $P$ 连到与底面另一顶点 $Q$ 相对的上方顶点 $R$。三角形 $PQR$ 在 $Q$ 处是直角，其中 $PQ = \sqrt2$（底面的对角线），$QR = 1$（一条棱）。在 $P$ 处的角满足 $\tan = \frac{1}{\sqrt2} \approx 0.7071$，所以它约为 $35.26^\circ$。
:::

::: hint exr:rtt-half-tangent
在（b）中，由（a）求出$CD$，并求$CD + DB = a$。然后使用直角三角形$ACD$，它在$A$处的角为$\frac{A}{2}$。
:::

::: solution exr:rtt-half-tangent
（a）根据角平分线定理，$\frac{CD}{DB} = \frac{AC}{AB} = \frac{b}{c} = \cos A$。

（b）由$\frac{CD}{DB} = \frac{b}{c}$和$CD + DB = a$得$CD = \frac{ab}{b + c}$。三角形$ACD$在$C$处为直角，$\frac{A}{2}$角在$A$处。所以
$$ \tan \frac{A}{2} = \frac{CD}{AC} = \frac{a}{b + c} = \frac{a/c}{b/c + 1} = \frac{\sin A}{1 + \cos A} . $$

（c）$\tan 15^\circ = \dfrac{\frac12}{1 + \frac{\sqrt3}{2}} = \dfrac{1}{2 + \sqrt3} = \dfrac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = 2 - \sqrt3$。计算器给出$\tan 15^\circ \approx 0.2679$和$2 - \sqrt 3 \approx 0.2679$。
:::
