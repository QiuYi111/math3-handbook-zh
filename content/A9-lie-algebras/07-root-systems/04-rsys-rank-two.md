---
title: 秩为2的情形
---

现在我们证明，这四幅图就是秩为$2$的所有图形。我们从两个相邻的根出发，让镜像生成其余的根。

## 定理

我们用 $A_1 \times A_1$、$A_2$、$B_2$ 和 $G_2$ 表示 @ex:rsys-four 的根系 $R_2$、$R_3$、$R_4$ 和 $R_6$，以及与它们同构的每一个根系。

::: theorem thm:rsys-rank-two (秩为2的根系) {lean="none: a classification of the root systems of rank 2; Mathlib does not state it"}
每一个秩为$2$的根系都同构于$A_1 \times A_1$、$A_2$、$B_2$和$G_2$中的恰好一个。它们有$4$、$6$、$8$和$12$个根。
:::

::: proof
根的个数不同，所以这四者中没有两个同构。设$\Phi$是平面$E$中的一个根系。

*最小角。* 由于$\Phi$张成$E$，它含有两个不成比例的根。设$\theta$为这样的两个根之间的最小角。如果$\alpha$和$\beta$的夹角大于$90^\circ$，那么$\alpha$和$-\beta$的夹角更小。所以$\theta \leq 90^\circ$。由@prop:rsys-pairs知，$\theta$为$90^\circ$、$60^\circ$、$45^\circ$或$30^\circ$。所以$\theta = 180^\circ/m$，其中$m \in \{2, 3, 4, 6\}$。设$\alpha$和$\beta$是夹角为$\theta$的根；若两者长度不同，取较短者为$\alpha$。我们在$E$中选取标准正交坐标，使$\alpha$沿方向$0$，$\beta$沿方向$\theta$。

*$\theta$的所有倍数都出现。* 设$\gamma$和$\delta$分别是沿方向$(k - 1)\theta$和$k\theta$的根。那么$-s_\delta(\gamma)$是根。映射$-s_\delta$是沿$\delta$所在直线的反射。所以新根的方向为$(k + 1)\theta$，长度为$\gamma$。我们从$\alpha$和$\beta$出发，重复这一步。因此，每个方向$k\theta$上都有一个根。当$k$为偶数时，我们找到了长度为$\alpha$的根；当$k$为奇数时，我们找到了长度为$\beta$的根。

*没有别的根。* 方向$k\theta$（其中$0 \leq k < 2m$）把圆周分成角度为$\theta$的弧。如果某个根的方向严格位于一段弧的内部，它就会与该弧端点处的根形成小于$\theta$的角。这与$\theta$的选取矛盾。由（R2），每个方向只有一个根。所以$\Phi$有$2m$个根，方向和长度都与我们找到的相同。

*长度。* 对于$m = 2$，满足$\alpha \mapsto \varepsilon_1$和$\beta \mapsto \varepsilon_2$的线性映射把$\Phi = \{\pm\alpha, \pm\beta\}$映到$R_2$，并且所有的配对在两侧都是$0$或$\pm2$。所以它是一个同构。对于$m = 3, 4, 6$，关于@prop:rsys-pairs的表格给出$\beta$的长度与$\alpha$的长度之比，分别为$1$、$\sqrt2$、$\sqrt3$。我们把它乘以一个正数，使$\alpha$的长度为$1$。于是$\Phi$就是$R_m$。缩放保持配对关系不变，所以$\Phi$与$R_m$同构。
:::

::: example ex:rsys-square-run ($m = 4$的第二步)
从$\alpha = \varepsilon_1$和$\beta = \varepsilon_1 + \varepsilon_2$出发，得到$\theta = 45^\circ$。由于$\langle\varepsilon_1, \beta\rangle = 1$，因此有$s_\beta(\varepsilon_1) = \varepsilon_1 - \beta = -\varepsilon_2$。新根是$-s_\beta(\varepsilon_1) = \varepsilon_2$，方向为$90^\circ$。同样地，$\beta$和$\varepsilon_2$得到$-s_{\varepsilon_2}(\beta) = -\varepsilon_1 + \varepsilon_2$。接下来的四步得到
$$ -\varepsilon_1, \quad -\varepsilon_1 - \varepsilon_2, \quad -\varepsilon_2, \quad \varepsilon_1 - \varepsilon_2 . $$
再走一步便得到$\varepsilon_1$，圆周闭合。长短根交替出现，我们找到了@fig:rsys-b2的八个根。
:::

证明中用到了哪些公理？（R1）给出了两个不成比例的根，并给出了最小角。（R2）使一个方向上的根唯一。（R3）给出了新的根。（R4）只通过表格起作用，它把$m$限制为四个值。

缺少（R4）时还剩什么？反射仍会在每个方向$k\theta$上给出一个根，而由$\theta$的取法，这些方向之间没有别的根。由于$-\alpha$的方向是$180^\circ$，所以得到$\theta = 180^\circ/m$，其中$m \geq 2$为某个整数。每一个这样的$m$都会出现。取$2m$个长度为$1$、方向为$k \cdot 180^\circ/m$的向量。它们满足（R1）和（R2），由@ex:rsys-four中的计算也满足（R3），因为所有长度都相等。当$m = 5$时，它们指向正五边形的顶点和对面的点。两个相邻向量的夹角是$36^\circ$，而$2\cos36^\circ = 1.618\ldots$不是整数。所以（R4）排除了这一组。

@fig:rsys-g2展示了最大的系统。六个短根构成一个六边形，如$A_2$所示；六个长根也构成一个六边形。第二个六边形放大为原来的$\sqrt3$倍，并旋转了$30^\circ$。

::: figure fig:rsys-g2 {fig=a9-rsys-g2 width=0.62}
$G_2$的十二个根分布在两个六边形上，其中$\alpha_1$（短根）和$\alpha_2$（长根）是@ex:rsys-g2-coordinates的简单根，即第7.5节意义下的简单根。外六边形的顶点是长根，内六边形的顶点是短根。
:::

::: example ex:rsys-g2-coordinates ($G_2$ 在三维坐标中)
在由$x_1 + x_2 + x_3 = 0$确定的平面内，取$\mathbb{R}^3$的六个向量$\varepsilon_i - \varepsilon_j$（其中$i \neq j$），以及六个向量$\pm(2\varepsilon_i - \varepsilon_j - \varepsilon_k)$（其中$\{i, j, k\} = \{1, 2, 3\}$）。前六个向量的$(\alpha, \alpha) = 2$，其余向量的$4 + 1 + 1 = 6$。所以长度之比为$\sqrt3$。

为什么这是系统 $R_6$？前六个向量是 $A_2$的六边形。对于其余的向量，我们写作
$$ 2\varepsilon_i - \varepsilon_j - \varepsilon_k = (\varepsilon_i - \varepsilon_j) + (\varepsilon_i - \varepsilon_k) . $$
这两项的内积为$1$，所以它们的夹角是$60^\circ$，在六边形中相邻。它们的和位于两者之间，长度是原来的$\sqrt3$倍。再加上它们的负向量，就填满了六个空缺，所以这个集合在旋转和缩放下与$R_6$相同。

对于$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$我们得到
$$ \langle\alpha_1, \alpha_2\rangle = \frac{2 \cdot (-3)}{6} = -1, \qquad \langle\alpha_2, \alpha_1\rangle = \frac{2 \cdot (-3)}{2} = -3 . $$
所以$\alpha_1$是短根，$\alpha_2$是长根，它们的夹角是$150^\circ$。所有坐标都是整数，这对计算机计算很有帮助。
:::

::: pitfall pit:rsys-g2-two-hexagons
$G_2$的短根构成一个根系$A_2$，长根也同样构成一个根系。但$G_2$并非由两个独立部分组成。短根与长根之间的夹角为$30^\circ$、$90^\circ$或$150^\circ$，因此许多根并不正交。
:::

## 不同代数中的同一幅图

利用该定理，我们可以通过计数来比较根系。$\mathfrak{so}_5$和$\mathfrak{sp}_4$的根都构成秩为$2$、含八个根的根系。所以它们同构，无需选择映射。第九章说明，$\mathbb{C}$上两个半单代数若根系同构，则它们同构。那里的证明用到塞尔定理，第九章只陈述该定理而不加证明。

一个秩为$2$的根系的对偶具有相同数量的根。因此，这四个系统都与其对偶同构。在$B_2$和$G_2$中，长根对应短共根。

::: check chk:rsys-rank-two
1. 一个秩为$2$的根系包含两个夹角为$135^\circ$的根。它是哪一个？
2. 秩为$2$的根系中，哪些有两个正交根？
3. 一个定义在$\mathbb{C}$上的半单李代数具有一个最大对角子代数，其维数为$2$。该代数可能的维数是多少？
:::
