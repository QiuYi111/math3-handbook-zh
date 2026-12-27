---
title: 练习
---

::: exercise exr:kur-cube-dual {level=1}
画出立方体$Q_3$的对偶图和正八面体的对偶图。它们分别是什么图？用@prop:kur-dual-faces检查顶点、边和面的个数。
:::

::: exercise exr:kur-dual-dual {level=2}
设$G$为一个连通的平面图。证明$G^{*}$的每个面恰好包含$G$的一个顶点，并且$(G^{*})^{*}$等于$G$。使用@prop:kur-dual-faces。
:::

::: exercise exr:kur-dual-loops {level=2}
设$G$是一个连通的平面多重图，$e$是一条边。证明$e^{*}$是$G^{*}$的自环当且仅当$e$是$G$的桥。再证明$e^{*}$是$G^{*}$的桥当且仅当$e$是$G$的自环。
:::

::: exercise exr:kur-petersen-two-ways {level=1}
用两种方法证明彼得森图不是平面图。第一种用欧拉公式，并利用它没有长度小于5的圈这一事实。第二种用一个与@fig:kur-subdivision中不同的库拉托夫斯基子图。
:::

::: exercise exr:kur-k44-matching {level=1}
从 $K_{4,4}$ 中删除一个完美匹配。结果是平面图吗？从 $K_6$ 中删除一个完美匹配。结果是平面图吗？
:::

::: exercise exr:kur-cubic-minor {level=2}
设$H$是最大度至多为3的图。证明$H$是$G$的图子式当且仅当$H$是$G$的拓扑子式。
:::

::: exercise exr:kur-outerplanar {level=3}
一个图是[外可平面图]{.idx}，如果它能画成所有顶点都在外部面的边界上。

1. 证明$G$是外可平面图当且仅当图$G + v$（新增顶点$v$，并把它与$G$的所有顶点相连）是平面图。
2. 证明$G$是外可平面图当且仅当它不含$K_4$的细分，也不含$K_{2,3}$的细分。
:::

::: exercise exr:kur-program-planarity {level=1 compute=true}
用`examples/D3/planarity`中的`Embed`和`Kuratowski`判断下列图是否平面：$K_{3,3}$加一条边，$K_6$去掉一个完美匹配，立方体$Q_4$，以及彼得森图去掉一个顶点。对每个非平面图，写出程序找到的库拉托夫斯基子图的类型。
:::

::: exercise exr:kur-tutte-prism {level=1 compute=true}
三棱柱有外三角形$u_1 u_2 u_3$、内三角形$v_1 v_2 v_3$和边$u_i v_i$。把$u_1$、$u_2$、$u_3$放在$(0, 0)$、$(3, 0)$和$(0, 3)$，手算Tutte的绘图。然后把$(0, 0)$、$(1, 1)$和$(2, 4)$放在同样的位置重做一遍（`Tutte`用的就是它们），并用程序检查结果。
:::

::: exercise exr:kur-tutte-two-connected {level=2}
给出一个2-连通平面图和一个面圈$C$，使得@eq:kur-barycentre把一个内部顶点放到多边形的一条边上。再给出一个例子，使两个内部顶点落到同一点。在第一个例子中，@prop:kur-barycentre-solution证明的哪一步失效？
:::

::: exercise exr:kur-dmp-k33 {level=2}
从6-圈开始，手算在$K_{3,3}$上运行@alg:kur-dmp。证明算法会到达一个没有可容许面的片。
:::

::: exercise exr:kur-blocks {level=1}
证明：一个图是平面图当且仅当它的每个块都是平面图。
:::

::: exercise exr:kur-degree-five-count {level=1}
设$T$是平面三角剖分，最小度为5，设$n_d$是其中度为$d$的顶点个数。证明$n_5 = 12 + \sum_{d \ge 7} (d - 6)\, n_d$。由此推出$T$至少有12个顶点，并给出一个恰好有12个顶点的例子。
:::

::: exercise exr:kur-heawood-table {level=1 compute=true}
用`Heawood`计算$g = 0, 1, \dots, 10$时的$H(g)$。验证对每个$g$，$h = H(g)$都满足$(h - 3)(h - 4) \le 12 g < (h - 2)(h - 3)$。
:::

::: exercise exr:kur-k4-rotation {level=1 compute=true}
图$K_4$有16个旋转系统。用`Faces`求出每个旋转系统的面行走条数，以及每种亏格的旋转系统个数。解释为什么$f$总是偶数。
:::

::: exercise exr:kur-genus-k5-k33 {level=2}
证明$\gamma(K_5) = \gamma(K_{3,3}) = 1$。对连通二部图，若它有$n \ge 3$个顶点和亏格为$g$的旋转系统，证明$m \le 2(n - 2 + 2g)$。
:::

::: exercise exr:kur-genus-kn-lower {level=2}
用@eq:kur-genus-edges证明对$n \ge 3$有$\gamma(K_n) \ge (n - 3)(n - 4)/12$。这是@thm:kur-ringel-youngs中容易的一半。它对$K_8$给出了什么？
:::

::: exercise exr:kur-papers-kuratowski {level=4}
阅读 Kuratowski 的论文 [@kuratowski1930] 和 Thomassen 的证明 [@thomassen1981]。Kuratowski 使用平面中的曲线，而 Thomassen 使用图论。Thomassen 的引理（@thm:kcon-contractible-edge）替代了 Kuratowski 证明中的哪些步骤？同时参考 Wagner 的论文 [@wagner1937]。
:::

::: exercise exr:kur-papers-drawing {level=4}
阅读图论学家图特的论文《How to draw a graph》[@tutte1963] 和霍普克罗夫特与塔扬的论文[@hopcroft1974]。什么性质使得3连通图的图特绘图不会出现交叉？哪种数据结构使得霍普克罗夫特与塔扬的算法具有线性运行时间？
:::

::: exercise exr:kur-papers-four-color {level=4}
阅读戈恩蒂埃的论述 [@gonthier2008] 和罗伯逊、桑德斯、西摩与托马斯的论文 [@robertson1997]，分别列出读者在每一证明中必须信任的内容。然后阅读林格尔与杨斯如何确定$K_n$的亏格 [@ringel1968]，并说明为什么亏格$g \ge 1$的曲面无需使用计算机。
:::
