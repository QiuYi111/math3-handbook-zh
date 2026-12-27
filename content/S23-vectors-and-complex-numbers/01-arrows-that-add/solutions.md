---
title: 答案与解法
---

## 自我检测

::: answer chk:moves-and-arrows
1. 是的，两者都向左走三步，向下走两步。
2. $\overrightarrow{AB} = \overrightarrow{DC}$和$\overrightarrow{AD} = \overrightarrow{BC}$为真。$\overrightarrow{AB} = \overrightarrow{CD}$为假：因为$\overrightarrow{CD}$指向相反方向。
3. $\overrightarrow{PQ} = \overrightarrow{RS}$，由@prop:equal-arrows-midpoint得出，其中点$P$、$Q$、$R$、$S$分别相当于$A$、$B$、$C$、$D$。
:::

::: answer chk:adding-arrows
1. $\overrightarrow{PP} = \mathbf{0}$.
2. $\overrightarrow{AB}$，由@eq:difference得出。
3. 10 牛，因为 $\sqrt{6^2 + 8^2} = 10$。
4. 不成立。设$\lVert \mathbf{u} \rVert = 2$，$\lVert \mathbf{v} \rVert = 5$。$\mathbf{u}$、$\mathbf{v}$和$\mathbf{u} + \mathbf{v}$的箭头首尾相接，构成一个三角形（可能退化成一条线段），所以$5 \le 2 + \lVert \mathbf{u} + \mathbf{v} \rVert$，且这个和的长度至少为3。
:::

::: answer chk:stretching-arrows
1. $\lVert -3\mathbf{v} \rVert = 6$ 和 $\lVert \tfrac{1}{4}\mathbf{v} \rVert = \tfrac{1}{2}$。
2. 是的：$2\mathbf{u} - 6\mathbf{v} = -2(-\mathbf{u} + 3\mathbf{v})$。
3. $-\mathbf{u} + 9\mathbf{v}$.
4. 在直线$AB$上，位于$A$背离$B$的一侧，到$A$的距离是到$B$的两倍。
:::

::: answer chk:combinations
1. $\mathbf{u} + 1.5\,\mathbf{v}$.
2. $a - 1 = 3$和$2 = b$，所以$a = 4$和$b = 2$，由@thm:two-directions中的唯一性得出。
3. $\tfrac{1}{2}(\mathbf{b} + \mathbf{c})$.
4. $\sqrt{5^2 - 3^2} = 4$千米每小时。
:::

## 练习题

::: solution exr:read-arrows-grid
（a）$\overrightarrow{GH} = -\overrightarrow{AB}$：它向左移动3格，向下移动2格，是相反方向的移动。

（b）不是。由@prop:collinear-points可知，从$A$出发的$\overrightarrow{AB}$的各个倍数，其箭头终点都落在直线$AB$上。这条直线上的格点分别对应向右3格、向上2格；向右6格、向上4格；依此类推。从$A$出发的$\overrightarrow{EF}$的箭头终点是向右2格、向上3格，不在这条直线上。

（c）$X$在$A$向右2格、向上3格处。
:::

::: solution exr:vector-or-point
(a) 点。(b) 向量：这段行走有长度和方向，而且可以从任何地方开始。(c) 数。(d) 向量。(e) 点。(f) 向量。(g) 点。(h) 向量。

会检查的人会看（b）和（h）的理由：一次移动并没有说明它从哪里开始。
:::

::: solution exr:simplify-sums
（a）$\overrightarrow{AD}$，依三角形法则两次。

（b）$\overrightarrow{CB}$，由@eq:difference以$A$充当$O$的角色得出。

（c）重新排列：$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$。

（d）$\overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}$，且$\overrightarrow{BA} + \overrightarrow{AC} = \overrightarrow{BC}$。
:::

::: solution exr:solve-for-x
两边减去$\mathbf{u}$：$2\mathbf{x} = 4\mathbf{u} - 3\mathbf{v}$。乘以$\tfrac{1}{2}$：$\mathbf{x} = 2\mathbf{u} - \tfrac{3}{2}\mathbf{v}$。检验：$2(2\mathbf{u} - \tfrac{3}{2}\mathbf{v}) + \mathbf{u} = 4\mathbf{u} - 3\mathbf{v} + \mathbf{u} = 5\mathbf{u} - 3\mathbf{v}$。
:::

::: solution exr:hexagon-vectors
六个三角形$OAB$、$OBC$……是等边三角形，所以$OABC$是菱形，因而也是平行四边形。根据平行四边形法则，$\overrightarrow{OA} + \overrightarrow{OC} = \overrightarrow{OB}$，所以$\overrightarrow{OC} = \mathbf{v} - \mathbf{u}$。由@eq:difference得$\overrightarrow{AB} = \overrightarrow{OB} - \overrightarrow{OA} = \mathbf{v} - \mathbf{u}$。顶点$D$与顶点$A$相对，所以$\overrightarrow{OD} = -\mathbf{u}$且$\overrightarrow{AD} = -\mathbf{u} - \mathbf{u} = -2\mathbf{u}$。顶点$E$与顶点$B$相对，所以$\overrightarrow{OE} = -\mathbf{v}$且$\overrightarrow{EC} = \overrightarrow{OC} - \overrightarrow{OE} = 2\mathbf{v} - \mathbf{u}$。
:::

::: solution exr:quadrilateral-midpoints
固定一个点$O$，把从$O$分别到$A$、$B$、$C$、$D$的箭头记为$\mathbf{a}$、$\mathbf{b}$、$\mathbf{c}$、$\mathbf{d}$。由@eq:midpoint和@eq:difference，
$$ \overrightarrow{PQ} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \tfrac{1}{2}(\mathbf{a} + \mathbf{b}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}), \qquad \overrightarrow{SR} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) - \tfrac{1}{2}(\mathbf{d} + \mathbf{a}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}). $$
所以$\overrightarrow{PQ} = \overrightarrow{SR}$。两者也都等于$\tfrac{1}{2}\overrightarrow{AC}$，因此边$PQ$和$SR$都平行于对角线$AC$。
:::

::: solution exr:collinear-check
$\overrightarrow{AC} = \overrightarrow{OC} - \overrightarrow{OA} = 2\mathbf{a} - 2\mathbf{b} = -2(\mathbf{b} - \mathbf{a}) = -2\overrightarrow{AB}$由@prop:collinear-points可知，$C$在直线$AB$上。由于$t = -2 < 0$，点$C$在$A$远离$B$的一侧，且$AC = 2AB$。
:::

::: solution exr:ratio-point
由于$AP : PB = 1 : 2$，点$P$从$A$到$B$走了全程的三分之一，所以$\overrightarrow{AP} = \tfrac{1}{3}\overrightarrow{AB}$。然后
$$ \overrightarrow{OP} = \overrightarrow{OA} + \tfrac{1}{3}\left(\overrightarrow{OB} - \overrightarrow{OA}\right) = \tfrac{2}{3}\overrightarrow{OA} + \tfrac{1}{3}\overrightarrow{OB}. $$
对于$AP : PB = m : n$，用同样的步骤，以$\overrightarrow{AP} = \tfrac{m}{m + n}\overrightarrow{AB}$代替，得到$\overrightarrow{OP} = \tfrac{n}{m + n}\overrightarrow{OA} + \tfrac{m}{m + n}\overrightarrow{OB}$。注意，$\overrightarrow{OA}$前面的数对应远端部分$n$。
:::

::: solution exr:four-points-identity
把右边移到左边：$\overrightarrow{AB} + \overrightarrow{CD} - \overrightarrow{AD} - \overrightarrow{CB} = \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA}$。这是一条闭合路径，由@ex:closed-path知其等于$\mathbf{0}$。
:::

::: solution exr:river-time
（a）船以5千米/小时的速度横渡河，所以渡河用$0.6 / 5 = 0.12$小时，即7.2分钟。在这段时间里，水流把它冲走$3 \times 0.12 = 0.36$千米，所以它在下游360米处靠岸。

（b）同@ex:river-heading，航向与河岸成角$\theta$，偏向河的上游，其中$\cos\theta = \tfrac{3}{5}$，所以$\theta \approx 53.1^\circ$。船的横渡速度是$\sqrt{5^2 - 3^2} = 4$千米/小时，渡河用$0.6 / 4 = 0.15$小时，即9分钟。
:::

::: solution exr:zero-multiple
由@eq:length-of-multiple，得$\lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert$。长度为$0$的唯一向量是$\mathbf{0}$。因此，$t\mathbf{v} = \mathbf{0}$当且仅当$|t| \, \lVert \mathbf{v} \rVert = 0$，即当且仅当$t = 0$或$\lVert \mathbf{v} \rVert = 0$，而后者等价于$\mathbf{v} = \mathbf{0}$。
:::

::: solution exr:centroid-sum
在@thm:medians-meet中，点$O$可以是任意一点。取$O = G$：则$\overrightarrow{GG} = \tfrac{1}{3}(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC})$，且$\overrightarrow{GG} = \mathbf{0}$。乘以3。
:::

::: hint exr:cevians-meet
设 $\mathbf{a} = \overrightarrow{OA}$ 和 $\mathbf{b} = \overrightarrow{OB}$。将 $\overrightarrow{OP}$ 用两种方式写出：一次用 $\overrightarrow{BP} = s\overrightarrow{BM}$，一次用 $\overrightarrow{AP} = r\overrightarrow{AN}$。然后比较 $\mathbf{a}$ 和 $\mathbf{b}$ 前面的数。
:::

::: solution exr:cevians-meet
提示$\overrightarrow{OP} = \mathbf{b} + s(\tfrac{1}{2}\mathbf{a} - \mathbf{b}) = \tfrac{s}{2}\mathbf{a} + (1 - s)\mathbf{b}$和$\overrightarrow{OP} = \mathbf{a} + r(\tfrac{2}{3}\mathbf{b} - \mathbf{a}) = (1 - r)\mathbf{a} + \tfrac{2r}{3}\mathbf{b}$。向量$\mathbf{a}$与$\mathbf{b}$不平行，因为$OAB$是三角形，所以由@thm:two-directions得$\tfrac{s}{2} = 1 - r$和$1 - s = \tfrac{2r}{3}$。然后得$r = 1 - \tfrac{s}{2}$和$1 - s = \tfrac{2}{3} - \tfrac{s}{3}$，因此得$s = \tfrac{1}{2}$和$r = \tfrac{3}{4}$。所以$P$是$BM$的中点，满足$BP : PM = 1 : 1$，且$AP : PN = 3 : 1$。
:::

::: hint exr:trapezium-midline
写$\overrightarrow{MN}$两次，一次沿$M$、$A$、$B$、$N$，一次沿$M$、$D$、$C$、$N$，然后相加。
:::

::: solution exr:trapezium-midline
由三角形法则得，$\overrightarrow{MN} = \overrightarrow{MA} + \overrightarrow{AB} + \overrightarrow{BN}$和$\overrightarrow{MN} = \overrightarrow{MD} + \overrightarrow{DC} + \overrightarrow{CN}$。由于$M$和$N$是中点，故有$\overrightarrow{MA} + \overrightarrow{MD} = \mathbf{0}$和$\overrightarrow{BN} + \overrightarrow{CN} = \mathbf{0}$。相加得$2\overrightarrow{MN} = \overrightarrow{AB} + \overrightarrow{DC}$。在梯形中，$AB$和$DC$平行且方向相同，因此$\overrightarrow{DC} = k\overrightarrow{AB}$与$k > 0$。进而得$\overrightarrow{MN} = \tfrac{1 + k}{2}\overrightarrow{AB}$，它与$AB$平行，长度为$\tfrac{1}{2}(AB + k \, AB) = \tfrac{1}{2}(AB + DC)$。
:::

::: hint exr:three-forces
画出三个力首尾相接。
:::

::: solution exr:three-forces
称这三个力为$\mathbf{f}_1$、$\mathbf{f}_2$、$\mathbf{f}_3$，大小分别为3牛、4牛和5牛。从点$A$出发把它们首尾相接画出：$\mathbf{f}_1 = \overrightarrow{AB}$、$\mathbf{f}_2 = \overrightarrow{BC}$、$\mathbf{f}_3 = \overrightarrow{CD}$。它们的和是$\overrightarrow{AD} = \mathbf{0}$，所以$D = A$，且$ABC$是一个三边长分别为3、4、5的三角形。由于$3^2 + 4^2 = 5^2$，勾股定理的逆定理说明在$B$处有直角。从同一点画出的$\mathbf{f}_1$与$\mathbf{f}_2$的夹角，等于$180^\circ$减去三角形中的角$ABC$，所以也是$90^\circ$。会检查的人会留意最后这一步：三角形在$B$处的角是$\overrightarrow{BA} = -\mathbf{f}_1$与$\overrightarrow{BC} = \mathbf{f}_2$之间的角。
:::

::: hint exr:polygon-sum
把整个图形绕$O$旋转$360^\circ / n$。每个箭头$\overrightarrow{OA_k}$会变到哪里？它们的和又会怎样？
:::

::: solution exr:polygon-sum
设$\mathbf{s}$为从$O$引出的和。绕$O$旋转$360^\circ / n$，会把$A_k$变到$A_{k + 1}$（并把$A_n$变到$A_1$）。绕$O$旋转会把平行四边形变成平行四边形，所以由平行四边形法则，它把表示和的箭头从$O$变到各个被旋转箭头之和。被旋转的箭头还是原来的$\overrightarrow{OA_k}$，只是顺序不同，所以从$O$引出的$\mathbf{s}$的箭头旋转后还是它自己。旋转角在$0^\circ$和$360^\circ$之间时，除$O$外每个点都会移动，所以这个箭头的终点是$O$，且$\mathbf{s} = \mathbf{0}$。
:::

::: hint exr:swimmer-drift
从起点$P$画到点$C$的电流是$\mathbf{c}$。$\mathbf{h} + \mathbf{c}$的终点在以$C$为圆心、半径为2的圆上。当从$P$出发的路径最陡时，也就是与该圆相切时，靠岸点在下游最靠前。
:::

::: solution exr:swimmer-drift
在提示的引导下，从$P$出发的最陡路径与圆相切于点$T$。半径$CT$是箭头$\mathbf{h}$，且它垂直于路径$PT$，即箭头$\mathbf{h} + \mathbf{c}$。在直角三角形$PTC$中，斜边是$PC = 3$，边$CT$的长度为2。航向$\mathbf{h}$与河岸成角$\theta$，方向为逆流而上，其中$\cos\theta = \tfrac{2}{3}$，因此$\theta \approx 48.2^\circ$。游泳者随后顺流漂移了$\sqrt{5}/2 \approx 1.12$倍河宽的距离。
:::

::: hint exr:ceva-vectors
设$P$为$BE$与$CF$的交点，写出$\mathbf{b} = \overrightarrow{AB}$、$\mathbf{c} = \overrightarrow{AC}$。按照@exr:cevians-meet中的方式，用$\mathbf{b}$和$\mathbf{c}$表示$\overrightarrow{AP}$。直线$AP$与$BC$相交于点$D'$，其中$BD' : D'C$等于$\mathbf{c}$前面的数除以$\mathbf{b}$前面的数；你应该得到$\tfrac{1}{qr}$。当且仅当$D' = D$时，三条线段交于一点。
:::
