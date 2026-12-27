---
title: 有限阶点
---

椭圆曲线上每个点生成一个循环子群$E(K)$。当该子群有限时，该点称为挠点。本节为这些点命名，并找出阶为 2 和 3 的点。

## 扭点

::: definition def:tors-torsion-point (扭点)
设$E$为域$K$上的椭圆曲线（@def:glaw-elliptic-curve）。当对某个整数$n \geq 1$有$nP = O$时，点$P \in E(K)$称为**挠点**。最小的这样的$n$称为$P$的阶。所有挠点构成$E(K)$的挠子群$E(K)_{\mathrm{tors}}$（@def:fab-torsion）。对$n \geq 1$，群$E[n]$是满足$nP = O$、坐标在代数闭包$\overline{K}$中的点$P$的集合。
:::

挠点也称为有限阶点。当$K = \mathbb{Q}$时，群$E[n]$包含于$E(\overline{\mathbb{Q}})$，且$E(\mathbb{Q})_{\mathrm{tors}}$是群$E[n] \cap E(\mathbb{Q})$的并。

在$y^2 = x^3 + 1$上，@prop:glaw-e1-z6的六个点是挠点，对$O$、$P$、$2P$、$3P$、$4P$、$5P$其阶分别为 1、6、3、2、3、6。@sec:tors-nagell-lutz表明$E(\mathbb{Q})$没有其他挠点。在$y^2 = x^3 - 2$上，点$(3, 5)$不是挠点，如@exr:tors-x3-minus-2所示。

第四章证明$E(\mathbb{Q})$是有限生成的，因此由@thm:fab-structure，其挠子群有限。本章不需要该定理。Nagell–Lutz 定理直接给出有限性，并给出明确的候选列表。

## 阶为 2 的点

从现在起，短形式指$y^2 = f(x)$，其中$f(x) = x^3 + ax + b$，定义在满足$2 \neq 0$的域$K$上。它的判别式为$\Delta = -16(4a^3 + 27b^2)$，是$f$的判别式的 16 倍。因此$\Delta \neq 0$恰好当$f$在$\overline{K}$中有三个互异根时成立。

::: proposition prop:tors-order-two (阶为 2 的点)
设$E : y^2 = f(x)$是域$K$上的短形式，且$2 \neq 0$、$\Delta \neq 0$成立。点$P = (x, y) \in E(K)$的阶为 2，当且仅当$y = 0$且$f(x) = 0$。群$E[2]$有四个元素，同构于$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。群$E(K)[2] = E[2] \cap E(K)$有 1、2 或 4 个元素，这取决于$f$在$K$中有 0、1 或 3 个根。
:::

::: proof
对于短形式$-(x, y) = (x, -y)$，点$P \neq O$的阶为 2，当且仅当$P = -P$，即$y = -y$。由于$2 \neq 0$，这等价于$y = 0$，进而等价于$f(x) = 0$。

在$\overline{K}$上，三次多项式$f$有三个互异的根$e_1$、$e_2$、$e_3$，所以$E[2] = \{O, (e_1, 0), (e_2, 0), (e_3, 0)\}$。一个 4 阶群若每个元素$P$都满足$2P = O$，它就不是循环群，因此同构于$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。最后，$f$在$K$中不可能恰有两个根，因为三个根的和是$0 \in K$。
:::

对于$y^2 = x^3 - x$，三个根$0$、$1$、$-1$都是有理数，因此$E(\mathbb{Q})[2]$有四个元素。对于$y^2 = x^3 + 1$，只有根$-1$是有理数，且$E(\mathbb{Q})[2] = \{O, (-1, 0)\}$（@fig:tors-order-two-three）。$E[2]$的另外两个点满足$x = (1 \pm \sqrt{-3})/2$。

::: figure fig:tors-order-two-three {fig=t4-tors-order-two-three width=0.95}
左图：$y^2 = x^3 - x$上三个阶为 2 的点，这些点处的切线是竖直的。右图：$y^2 = x^3 + 1$上两个阶为 3 的点，即拐点$(0, \pm 1)$，这些点处的切线与曲线有三次相交。
:::

## 阶为 3 的点

阶为 2 的点处切线是竖直的。由下一条命题可知，阶为 3 的点处切线“三重于曲线”，即接触阶数为 3。它还表现为@exr:glaw-flex-order-three。

::: proposition prop:tors-order-three-flex (阶为 3 的点是拐点)
设$E$是域$K$上的椭圆曲线，$P \in E(K)$，且$P \neq O$成立。则$3P = O$当且仅当$P$是$E$的拐点（@def:cubc-flex）。若$2 \neq 0$在$K$中，且$E$是短形式$y^2 = x^3 + ax + b$，则$P = (x, y)$的阶为 3，当且仅当$\psi_3(x) = 0$，其中
$$ \psi_3(x) = 3x^4 + 6ax^2 + 12bx - a^2 . $$ {#eq:tors-psi3}
:::

::: proof
设$T$是$P$处的切线，$P * P$是它与曲线的第三个交点。由@exr:glaw-collinear-sum知$P * P = -2P$。因此$3P = O$等价于$2P = -P$，也等价于$P * P = P$。这说明$T$与$E$在$P$处相交，且重数为 3，即$P$是拐点。

现在取短形式。切线公式@eq:glaw-short-add中的斜率为$\lambda = (3x^2 + a)/(2y)$，对$y \neq 0$给出
$$ x(2P) = \lambda^2 - 2x = \frac{x^4 - 2ax^2 - 8bx + a^2}{4y^2} . $$ {#eq:tors-double-x}
设$P$的阶为 3。则$y \neq 0$，因为$P$的阶不是 2；由$2P = -P$得$x(2P) = x$。代入$y^2 = x^3 + ax + b$得到$x^4 - 2ax^2 - 8bx + a^2 = 4x(x^3 + ax + b)$，即$-\psi_3(x) = 0$。

反过来，设$\psi_3(x) = 0$成立。直接展开得$\psi_3 = 2ff'' - f'^2$。若$y = 0$，则$f(x) = 0$，且$\psi_3(x) = -f'(x)^2 \neq 0$，因为$f$的根都是单根。所以$y \neq 0$，且上述计算给出$x(2P) = x$。于是$2P = \pm P$，而$2P = P$会推出$P = O$。因此$2P = -P$，从而$3P = O$。
:::

对于$y^2 = x^3 + 1$，$\psi_3 = 3x^4 + 12x = 3x(x^3 + 4)$。根$x = 0$给出两个阶为 3 的点$(0, \pm 1)$。另外三个根满足$x^3 = -4$和$y^2 = -3$，所以它们对应的六个点都不是实数。总之，除$O$外，$E[3]$还有$2 + 6 = 8$个点，并且$E(\mathbb{Q})[3] = \{O, (0, 1), (0, -1)\}$。

这个计数$9 = 3^2$并非巧合。下一节说明$E[n]$在$\mathbb{C}$上有$n^2$个点，而$\psi_3$是能找到这些点的一族多项式$\psi_n$中的第一个。

::: check chk:tors-points
1. $(-1, 0)$在$y^2 = x^3 + 1$上的阶是多少？
2. $y^2 = x^3 - 2$在$\mathbb{Q}$上有多少个阶为 2 的点？在$\mathbb{R}$上又有多少个？
3. 计算 $\psi_3$ 对于 $y^2 = x^3 - x$。
:::
