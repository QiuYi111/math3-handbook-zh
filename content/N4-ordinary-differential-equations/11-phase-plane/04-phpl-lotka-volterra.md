---
title: 捕食者与猎物
---

二十世纪二十年代，洛特卡与沃尔泰拉建立了捕食者与猎物的同一模型。沃尔泰拉曾被生物学家达孔纳询问，为何在第一次世界大战期间（当时捕鱼量减少），亚得里亚海渔获中的捕食者比例却上升了。该模型具有一个第一积分，因此@sec:phpl-conservative中的方法适用，而@sec:phpl-nullclines中的零轨线显示了运动方向。

::: definition def:phpl-lotka-volterra (洛特卡-沃尔泰拉系统)
设 $a, b, c, d > 0$。**洛特卡-沃尔泰拉系统**为
$$ x' = x (a - b y) , \qquad y' = y (-c + d x) $$ {#eq:phpl-lotka-volterra}
在闭合象限 $x, y \ge 0$ 中。这里 $x$ 是猎物种群的大小，$y$ 是捕食者种群的大小。
:::

::: lean def:phpl-lotka-volterra
:::

没有捕食者时，猎物以速率$a$增长；每次猎物与捕食者相遇，都会以与$xy$成正比的速率减少猎物，并使捕食者获得食物。没有猎物时，捕食者以速率$c$死亡。与@sec:phpl-nullclines中竞争物种的情形一样，坐标轴是不变的，因此开象限$Q$也是不变的。坐标轴上的解可以显式写出：$x = x_0 e^{at}$对应$y = 0$，$y = y_0 e^{-ct}$对应$x = 0$。所以原点是鞍点，坐标轴是其分离线。$Q$中唯一的平衡点是$\mathbf{p} = (c/d, \, a/b)$。

对@ex:exu-lotka-volterra-time-change作时间变换，乘以因子$1/(xy)$后，在情形$a = b = c = d = 1$下可求得一个第一积分，一般情况下也一样。设
$$ H(x, y) = d x - c \log x + b y - a \log y . $$ {#eq:phpl-lv-integral}
在 $Q$ 的解中，
$$ \frac{d}{dt} H = \Big( d - \frac{c}{x} \Big) x (a - b y) + \Big( b - \frac{a}{y} \Big) y (dx - c) = (dx - c)(a - by) + (by - a)(dx - c) = 0 . $$

::: theorem thm:phpl-lotka-volterra (洛特卡-沃尔泰拉的周期轨道) {lean="none: this library has only that `H` is constant along a solution, not that the orbits are closed"}
@eq:phpl-lotka-volterra在$Q$中的每条轨道，除$\mathbf{p}$外，都是围绕$\mathbf{p}$的闭轨道，即$H$过其上各点的等值线。若$(x, y)$是周期解，周期为$T$，则
$$ \frac1T \int_0^T x(t) \, dt = \frac{c}{d} , \qquad \frac1T \int_0^T y(t) \, dt = \frac{a}{b} . $$ {#eq:phpl-lv-averages}
:::

::: proof
函数$\varphi(x) = dx - c \log x$在$(0, \infty)$上具有$\varphi''(x) = c/x^2 > 0$，其最小值出现在$x = c/d$，当$x \to 0$和$x \to \infty$趋近时，它趋近于$\infty$。对于$\psi(y) = by - a \log y$而言，其最小值出现在$a/b$。因此，$H = \varphi + \psi$在其最小值$h_0$处出现在$\mathbf{p}$，且对每一个$h$，集合$K_h = \{ H \le h \}$是$Q$的一个紧子集。

设$\mathbf{x}$是过$Q$中点$\mathbf{q} \ne \mathbf{p}$的解，并设$h = H(\mathbf{q}) > h_0$。该解停留在水平集$H = h$中，它是$K_h$的子集，因此由@thm:exu-blowup它对所有时间都存在。零倾线$x = c/d$和$y = a/b$把$Q$分成四个开区域。因子$a - by$和$dx - c$的符号表明：向量场在$R_1 = \{ x > c/d , \, y < a/b \}$中指向右上方，在$R_2 = \{ x > c/d , \, y > a/b \}$中指向左上方，在$R_3 = \{ x < c/d , \, y > a/b \}$中指向左下方，在$R_4 = \{ x < c/d , \, y < a/b \}$中指向右下方。所以运动绕$\mathbf{p}$逆时针进行。该解不可能在后来的所有时间里停留在同一个区域。若如此，@prop:phpl-monotone会使其收敛到$K_h$的一个平衡点，而唯一的平衡点是$\mathbf{p}$，在那里$H = h_0 \ne h$。当它在$R_1$中时，两个坐标都增大，所以它只能穿过半直线$\{ y = a/b , \, x > c/d \}$离开$R_1$而进入$R_2$。同样，它从$R_2$到$R_3$，从$R_3$到$R_4$，从$R_4$回到$R_1$，并且会穿过每条半直线，因为在那里有一个坐标的导数非零。

所以解离开半直线$\{ y = a/b , \, x > c/d \}$后还会回到它。在这条半直线$H(x, a/b) = \varphi(x) + \psi(a/b)$上，$\varphi$随$x > c/d$严格增大，因此水平线$h$与该半直线只有一个交点。所以解回到同一点，由@exr:exu-periodic可知它是周期的。在每个区域中，水平集是一条从一条半直线到下一条半直线的弧，因为在该弧上$y$是$x$的单调函数，而解沿着整条弧运动。所以轨道就是整条水平曲线。

对于平均值，将第一个方程除以 $x$：$(\log x)' = a - b y$。对一个周期进行积分得到 $0 = \log x(T) - \log x(0) = aT - b \int_0^T y \, dt$。同样地，$(\log y)' = -c + d x$给出了 $x$ 的平均值。
:::

::: example ex:phpl-lv-numbers (计算一个周期轨道)
取$x' = x(2 - y)$、$y' = y(x - 1)$，于是$a = 2$、$b = c = d = 1$，且$\mathbf{p} = (1, 2)$。在$\mathbf{p}$处的雅可比矩阵为$\begin{pmatrix} 0 & -1 \\ 2 & 0 \end{pmatrix}$，其特征值为$\pm i\sqrt2$，所以小周期轨道的周期接近$2\pi/\sqrt2 = 4.4429$。经过$(x_0, 2)$的轨道在$x_0 = 1.1$、$1.5$、$2$、$3$和$4$时的周期分别为$4.4455$、$4.4955$、$4.6149$、$4.9560$和$5.3754$：大的周期轨道需要更长时间。经过$(2, 2)$的轨道在最高点处达到$y = 3.321$，在最低点处达到$y = 1.087$，而$x$降到$0.406$。在一个周期内，$x$和$y$的数值平均值与$1$和$2$一致到五位数字。@fig:phpl-lotka-volterra展示了相图，@fig:phpl-populations展示了种群随时间的变化。
:::

::: figure fig:phpl-lotka-volterra {fig=n4-phpl-lotka-volterra width=0.65}
$x' = x(2 - y)$、$y' = y(x - 1)$的轨道，经过$(x_0, 2)$，对应$x_0 = 1.25$、$1.5$、$2$、$3$和$4$，箭头表示绕平衡点$(1, 2)$（点）的逆时针运动。零倾线$x = 1$和$y = 2$（虚线）把象限分成@thm:phpl-lotka-volterra证明中的四个区域。经过$(2, 2)$的轨道用强调色表示。
:::

::: figure fig:phpl-populations {fig=n4-phpl-populations width=1.0}
解满足$x(0) = y(0) = 2$时，猎物$x(t)$（强调色）和捕食者$y(t)$（深色），跨越两个周期的$4.615$。虚线是平均值$1$和$2$。捕食者的每个峰值都出现在猎物的峰值之后。
:::

## 捕捞

沃尔泰拉用平均值回答了达安科纳的问题。假设捕捞以相同速率$\varepsilon$减少两个物种，其中$0 < \varepsilon < a$。该系统变为
$$ x' = x (a - \varepsilon - b y) , \qquad y' = y (-c - \varepsilon + d x) , $$
它又具有形式@eq:phpl-lotka-volterra。由@thm:phpl-lotka-volterra可知，猎物的平均值现在是$(c + \varepsilon)/d$，捕食者的是$(a - \varepsilon)/b$。适度捕捞会增加猎物的平均数量，减少捕食者的平均数量。捕捞减少则有相反的效果，这正是达安科纳在战争年份的渔获中看到的现象。

::: pitfall pit:phpl-lv-fragile (这些周期轨道很脆弱)
@thm:phpl-lotka-volterra的闭合轨道来自精确的第一积分$H$，对模型做小的改动就可能破坏所有这些轨道。如果猎物本身也竞争，如在$x' = x(a - ex - by)$中加入一个小的$e > 0$，就完全不存在闭合轨道，解会盘旋趋向一个平衡点（@sec:phpl-dulac展示了这一点）。所以该模型解释了种群为什么会振荡，但其周期轨道族不应被视为自然界的真实规律。
:::

::: check chk:phpl-lotka-volterra
1. 求$x' = x(3 - y)$、$y' = y(-2 + x/2)$在开象限中的平衡点，以及$y$沿每个周期轨道的平均值。
2. 在@eq:phpl-lotka-volterra的一个周期中，猎物种群的最大值出现在哪些点？
3. 利用@eq:phpl-lv-integral中的函数$H$，证明$Q$中没有解趋近于轴$y = 0$。
:::
