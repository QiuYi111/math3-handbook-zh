---
title: 三条曲线
---

这本书反复遇到了三个紧致曲面：一个环面、一个由多项式定义的曲面$y^2 = x^5 - 1$，以及克莱因四次曲面。它们都是由多项式给出的曲线。我们整理目前已知关于它们的信息，并探讨它们的特殊性。

::: example ex:acrv-torus (环面作为三次曲线)
设$X = \mathbb{C}/\Lambda$。由@prop:divl-torus-cubic可知，映射$(\wp : \wp' : 1)$将$X$嵌入$\mathbb{P}^2$，像为$Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$。由@thm:ell-rational-in-wp可知，$X$上的每个亚纯函数都是$\wp$与$\wp'$的有理式。这个方程本身来自一次计数。七个函数
$$ 1, \ \wp, \ \wp', \ \wp^2, \ \wp \wp', \ \wp^3, \ \wp'^2 $$ {#eq:acrv-seven}
在$0$处有阶数至多为$6$的极点，在别处没有极点。它们属于$L(6 [0])$，由@prop:divl-torus-spaces知其维数为$6$。所以它们满足一个线性关系，这个关系就是那个三次方程。
:::

::: example ex:acrv-genus-two (亏格为2的曲面)
设$X$为$y^2 = x^5 - 1$的紧致曲面，其第二张图卡为@eq:rsurf-second-chart上的$v^2 = u - u^6$，其中$u = 1/x$，$v = y/x^3$。在$\infty$处，函数$x$和$y$的极点阶数分别为$2$和$5$。这十个函数
$$ 1, \ x, \ x^2, \ y, \ x^3, \ xy, \ x^4, \ x^2 y, \ x^5, \ y^2 $$ {#eq:acrv-ten}
属于$L(10 \infty)$，由@prop:divl-hyperelliptic-basis知其维数为$9$。同样存在一个线性关系，即$y^2 - x^5 + 1 = 0$。该曲线在$\mathbb{P}^2$中的射影闭包在其无穷远点处是奇异的。但$(1 : x : x^2 : y)$将$X$嵌入$\mathbb{P}^3$（@ex:divl-genus-two-map）。
:::

::: example ex:acrv-klein (克莱因四次曲线)
曲线$x^3 y + y^3 z + z^3 x = 0$在$\mathbb{P}^2$中是光滑的（@prop:rsurf-fermat-klein-smooth）且连通的，亏格为$3$（@prop:brc-plane-curve-genus）。这里曲面从一开始就作为射影曲线给出。令$z = 1$，则方程$y^3 + x^3 y + x = 0$关于$y$是$3$次的，所以函数$x$的次数为$3$。
:::

在以上三种情形中，我们都从一个函数或一个方程出发。抽象的紧致黎曼面$X$只有它的图卡。本章证明，它仍然是某个$\mathbb{P}^n$中的曲线，即若干多项式的公共零点集。第一个工具是第8.2节的代数：在$X$上的任意两个亚纯函数都满足一个多项式方程。

::: check chk:acrv-examples
1. 在@eq:acrv-seven中，找出每个函数的极点阶数，并验证阶数$0, 2, 3, 4, 5, 6$均出现。
2. 在@eq:acrv-ten中，哪两个函数具有相同的极点阶数？
3. 对于具有$z = 1$的克莱因四次曲面，求函数$y$的次数。
:::
