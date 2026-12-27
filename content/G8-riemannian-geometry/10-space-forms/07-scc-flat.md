---
title: 低维平直流形
---

## 曲面

::: proposition prop:scc-flat-surfaces (紧致平坦曲面)
每个紧致连通的平坦曲面，都等距于一个平坦环面或一个克莱因瓶。
$$ K_{a,b} = \mathbb{R}^2/\langle \alpha, \beta \rangle , \qquad \alpha(x, y) = \big(x + \tfrac{a}{2}, -y\big) , \quad \beta(x, y) = (x, y + b) , $$ {#eq:scc-klein}
其中$a, b > 0$（@fig:scc-klein）。曲面决定数$a$和$b$。
:::

::: proof
设曲面为$\mathbb{R}^2/\Gamma$，并设$L$为$\Gamma$中全体平移构成的格。$\mathbb{R}^2$中保持定向的等距变换要么是平移，要么有不动点。所以$\Gamma$中每个保持定向的元素都属于$L$。若没有别的元素，曲面就是平坦环面。

否则，设$\gamma \in \Gamma$反转定向。我们选取坐标使$\gamma(x, y) = (x + s, -y)$。它没有不动点，所以$s \ne 0$。该群是$L \cup L\gamma$。元素$\gamma^2$是平移$(2s, 0)$。所以$L$沿$x$轴的平移都是某个$(c, 0)$的整数倍，其中$c > 0$，并且$2s \in c\mathbb{Z}$。对$v = (v_1, v_2) \in L$，向量$\gamma v\gamma^{-1}$为$(v_1, -v_2)$，所以$(2v_1, 0) \in L$和$2v_1 \in c\mathbb{Z}$。

元素$v\gamma$是$(x, y) \mapsto (x + s + v_1, -y + v_2)$。它没有不动点，当且仅当$s + v_1 = 0$。若再加上$(c, 0)$的倍数，便得：对每个$v \in L$，$s + v_1 \notin c\mathbb{Z}$。取$v = 0$，这给出$s \in \frac{c}{2} + c\mathbb{Z}$，进而对每个$v \in L$有$v_1 \in c\mathbb{Z}$。因此$L = \mathbb{Z}(c, 0) \oplus \mathbb{Z}(0, b)$，其中$b > 0$。可以平移$L$来改变$\gamma$，使得$s = \frac{c}{2}$。取$a = c$，则$\Gamma = \langle \alpha, \beta \rangle$。

反过来，$\langle\alpha, \beta\rangle$的元素是平移$(ma, lb)$以及映射$(x, y) \mapsto (x + \frac{a}{2} + ma, -y + lb)$。除了$1$以外，这些元素都没有不动点。反转定向的元素移动一点的最小距离是$\frac{a}{2}$，面积是$\frac{ab}{2}$。两者在共轭下都不变，所以$a$和$b$由曲面确定。
:::

::: figure fig:scc-klein {fig=g8-scc-klein width=1.0}
(a) 克莱因瓶$K_{a,b}$，其中$a = 3$，$b = 1.1$。左边与右边反射后粘合，下边与上边粘合。直线$y = 0$和$y = \frac{b}{2}$经过长度$\frac{a}{2}$后闭合。(b) 它的二重覆盖，是边长分别为$a$和$b$的矩形环面。平移半个边长并作反射，会交换两半。
:::

::: example ex:scc-klein (克莱因瓶的二重覆盖)
$K_{a,b}$的格$L$由$(a, 0)$和$(0, b)$张成，且$\Gamma/L$有两个元素。所以推论中的环面是边长为$a$和$b$的矩形环面。如果一个环面的格中没有两个正交的基向量（例如六边形环面），它就不能以两层覆盖任何平坦克莱因瓶。水平线给出长度为$a$的闭测地线，但其中两条的长度为$\frac{a}{2}$。
:::

## 维数 3

在维数$3$中，在仿射映射意义下恰好有十个紧致平坦流形[@hantzschewendt1935；@conwayrossetti2003]。其中六个可定向，和乐群分别为$1$、$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/4$、$\mathbb{Z}/6$和$\mathbb{Z}/2 \times \mathbb{Z}/2$。四个不可定向。对前五个可定向流形，取一个格胞上的棱柱，把顶面与底面按保持格的旋转粘合。转轴方向保留，所以$b_1 \ge 1$。第六个则不同。

::: proposition prop:scc-hantzsche-wendt (汉茨希-温特流形)
设$\Gamma$是如下$\mathbb{R}^3$中的螺旋运动生成的群：
$$ \begin{aligned} a(x, y, z) &= \big(x + \tfrac12, -y + \tfrac12, -z\big) , \\ b(x, y, z) &= \big({-x}, y + \tfrac12, -z + \tfrac12\big) , \\ c(x, y, z) &= \big({-x} + \tfrac12, -y, z + \tfrac12\big) . \end{aligned} $$ {#eq:scc-hw}
则$\mathbb{R}^3/\Gamma$是紧致可定向的平坦流形，其第一贝蒂数为$b_1 = 0$。
:::

它是**汉茨希-温特流形**（@fig:scc-hantzsche-wendt）。

::: proof
我们计算$a^2(x, y, z) = (x + 1, y, z)$；同样，$b^2$和$c^2$是沿另外两个单位向量$e_2$和$e_3$的平移。所以$\Gamma$包含$L = \mathbb{Z}^3$。又$ab(x, y, z) = (-x + \frac12, -y, z - \frac12)$，所以$ab = e_3^{-1}c$。因此，$a$、$b$、$c$中任意两个的乘积等于第三个或$1$，至多差一个$L$的元素。旋转部分是对角矩阵，对角元为$\pm 1$，所以保持$L$。因此$\Gamma = L \cup La \cup Lb \cup Lc$。$La$中的元素把$x$变为某个$s \in \frac12 + \mathbb{Z}$，所以没有不动点。对$Lb$中的元素（改变$y$）和$Lc$中的元素（改变$z$）同样成立。所以$\Gamma$自由作用。它离散，且商空间是立方体的像，因此紧致。所有旋转部分的行列式都是$1$，所以它可定向。

由@thm:shom-hurewicz，$H_1$是$\Gamma$的阿贝尔化。在$\Gamma$中有$be_1b^{-1} = e_1^{-1}$，所以$2[e_1] = 0$在$H_1$中成立。同理，与$a$共轭可得$2[e_2] = 2[e_3] = 0$。由$a^2 = e_1$得$4[a] = 0$，对$b$和$c$也成立。所以$H_1$的生成元都是有限阶，$H_1$是有限的，且$b_1 = 0$。
:::

::: figure fig:scc-hantzsche-wendt {fig=g8-scc-hantzsche-wendt width=0.75}
螺旋运动$a$、$b$、$c$在格的单位胞$0 \le x, y, z \le 1$中的轴。$a$的轴是直线$y = \frac14$、$z = 0$。对$b$，轴是$x = 0$、$z = \frac14$；对$c$，轴是$x = \frac14$、$y = 0$。每个运动都旋转$180°$，并沿轴移动$\frac12$，如箭头所示。任意两条轴都不相交。
:::

除$0$外，$\mathbb{R}^3$中没有一个向量被这三个旋转部分固定。因此，该流形上除$0$外不存在平行场，且其上每条闭曲线都有某个倍数构成边界。

## 平坦环面的空间

由@prop:rmet-flat-tori可知，至等距的平直环面对应于至$O(n)$的格。在维数$2$时，这些类构成一幅图景。设$T$是一个面积为$1$的有向平直环面。我们把它在$\mathbb{C}$中的格写出来，并选取一组基$v_1, v_2$，使得$v_2$位于$v_1$的左侧。数$z = v_2/v_1$位于上半平面$\operatorname{Im} z > 0$中。

::: proposition prop:scc-flat-moduli (平直环面作为点)
1. 两个面积为$1$的有向平直环面，当且仅当它们的数满足$z' = \frac{pz + q}{rz + s}$（其中$ps - qr = 1$）时，才存在保持定向的等距映射。每个满足$\operatorname{Im} z > 0$的$z$都会出现。
2. 设$D$是满足$\operatorname{Im} z > 0$、$|\operatorname{Re} z| \le \frac12$和$|z| \ge 1$的$z$的集合。每个类在$D$中有一个点。两个不同的点$z, z' \in D$属于同一个类，当且仅当$z' = z \pm 1$（在两条竖直边上），或$z' = -\frac{1}{z}$（在弧$|z| = 1$上）。
3. 如果等距变换可以改变定向，那么$z$和$-\bar{z}$也给出同一个环面。
:::

所以这些类就是模群$SL(2, \mathbb{Z})$的商中的点，而$D$是它的基本域（@fig:scc-moduli）。

::: proof
*1.* 另一个同定向的基是$v_2' = pv_2 + qv_1$、$v_1' = rv_2 + sv_1$，满足$ps - qr = 1$，其商为$\frac{pz + q}{rz + s}$。保持定向的等距变换来自把一个格映到另一个格的旋转（@prop:rmet-flat-tori）。旋转使$v_1$和$v_2$乘以同一个数，且不改变$z$。反之，格是$v_1(\mathbb{Z} + \mathbb{Z}z)$，面积$1 = |v_1|^2\operatorname{Im} z$决定$|v_1|$。所以$z$在相差一个旋转的意义下决定格。

*2.* 设$v_1$是格中不为$0$的最短向量。它属于一组基$v_1, v_2$（@alg:rmet-lattice）。把$v_1$的倍数加到$v_2$上，使得$|\operatorname{Re} z| \le \frac12$。于是$|z| = |v_2|/|v_1| \ge 1$，所以$z \in D$。

现在设$z \in D$，并设$m$、$l$为整数，且不同时为$0$。则
$$ |m + lz|^2 = m^2 + 2ml\operatorname{Re} z + l^2|z|^2 \ge m^2 - |ml| + l^2 \ge 1 . $$ {#eq:scc-shortest}
所以$1$是$\Lambda_z = \mathbb{Z} + \mathbb{Z}z$中的最短长度。如果$z, z' \in D$在同一类中，那么$\Lambda_{z'} = w\Lambda_z$，对某个$w \in \mathbb{C}$。比较最短长度得到$|w| = 1$，比较面积得到$\operatorname{Im} z' = \operatorname{Im} z$。

若$w = \pm 1$，则$\Lambda_z$包含$z'$，且虚部相同：$z' = z + m$。两者都在$D$中，所以$m = 0$，或$m = \pm 1$且两点位于两条边上。若$w \ne \pm 1$，则$\Lambda_z$包含长度为$1$的向量$w^{-1}$，且$\Lambda_{z'}$包含$w$。所以两者都有最短向量$m + lz$，且$l \ne 0$。于是@eq:scc-shortest是等式，其第一步给出$|z| = 1$，也给出$|z'| = 1$。虚部相等，故$z' = z$或$z' = -\bar{z} = -\frac1z$。逆命题是第1部分对$z + 1$和$-\frac{1}{z}$的情形。

*3.* 该格的镜像有一组基$\bar{v}_1, -\bar{v}_2$，其定向正确，所以它的数是$-\bar{z}$。
:::

@eq:rmet-reduced的约化基给出$D$右半部分$0 \le \operatorname{Re} z \le \frac12$中的点。这个半域对每个面积为$1$的无向环面含有一个点。

::: figure fig:scc-moduli {fig=g8-scc-moduli width=0.7}
区域$D$。箭头表示边如何粘合：$z \mapsto z + 1$粘合边，$z \mapsto -\frac{1}{z}$粘合弧上的点。点$i$是正方形环面，点$e^{i\pi/3}$是六边形环面，与它配对的是点$e^{2\pi i/3}$。点$0.4 + 1.8i$是第10.9节中的环面。$D$中很靠上的环面有一条短的闭测地线。虚线是各边的像。
:::

::: check chk:scc-flat
1. 求@ex:chad-flat-manifolds中克莱因瓶的$a$和$b$，以及它的面积。
2. 虚轴上$D$中的哪些点对应哪些格？
3. 面积为$1$的平直环面有一条最短的闭测地线，长度为$\frac12$。求它在$D$中的点的$\operatorname{Im} z$。
:::
