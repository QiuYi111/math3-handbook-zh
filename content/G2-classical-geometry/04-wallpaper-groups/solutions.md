---
title: 答案与解法
---

## 自我检查

::: answer chk:wpg-discrete
1. 不是。点$O$的像$(t, 0)$铺满了$x$轴，所以每个以$O$为心的圆盘内都有无穷多个这样的点。
2. 由@prop:ipl-conjugation可知$\tau_{-(2, 0)} = \tau_{(-2, 0)}$。
3. 两问答案都是肯定的。半转把瓷砖$[m, m + 1] \times [n, n + 1]$映到$[-m - 1, -m] \times [-n - 1, -n]$上，而$(-m - 1) + (-n - 1)$与$m + n$的奇偶性相同。向量$(2, 0)$的坐标和是偶数。
:::

::: answer chk:wpg-frieze
1. 跳跃群 p11m。字母 D 有一条水平镜面，没有其他对称。
2. 旋转跳跃群 p2。字母 N 有半转对称，没有镜面。
3. 不对。它的平方是 $\tau_{(2/3, 0)}$，且 $(2/3, 0) \notin \mathbb{Z}(1, 0)$。
:::

::: answer chk:wpg-lattices
1. 不是，因为$\lVert (1, 2) \rVert < \lVert (3, 0) \rVert$。由@alg:wpg-lattice-reduce得到$(1, 2)$和$(2, -2)$，满足$\mathbf{u} \cdot \mathbf{v} = -2$。于是$0 < 4 < 5$，晶格是斜晶格。
2. $\lvert 2 \cdot 3 - 1 \cdot 1 \rvert = 5$.
3. 不是。由@thm:wpg-five-lattices可知$H(\Lambda) = D_6$，其中没有阶为$4$的旋转。
:::

::: answer chk:wpg-wallpaper
1. 不是。由@thm:wpg-ten-point-groups可知它应为$C_{10}$或$D_5$，其中包含阶为$10$或$5$的旋转。
2. 正方形，由@thm:wpg-ten-point-groups可得。
3. 是。点$O$在恒等变换和半转下都不动，$G_0$中两个矩阵各对应一个元素。
:::

::: answer chk:wpg-seventeen
1. p1、p2、p3、p4 和 p6。
2. 群为 cm。@thm:wpg-seventeen的证明表明，对于$D_1$和$\Lambda_c$，只有群 cm 适用。
3. 一个。其他反射矩阵对应的元素都是滑动反射。
:::

::: answer chk:wpg-recognize
1. 不是。具有$n = 3$的群有 p3、p3m1 和 p31m：p3 没有滑动反射，p3m1 和 p31m 有镜面。
2. $\Lambda_6$的单元格面积是$\sqrt{3}/2$，而$\lvert D_6 \rvert = 12$，所以面积是$\sqrt{3}/24$。
3. $\frac{1}{2} + 1 + \frac{1}{4} + \frac{1}{4} = 2$.
:::

::: answer chk:wpg-compute
1. 第2步得到$k = 7$和$\mathbf{v} = (0, 1)$，第3步得到$(1, 0)$和$(0, 1)$。
2. $R_{\pi/2}(1, 0) = (0, 1)$不属于$\Lambda_6$，所以该生成元不保持晶格不变。
:::

## 练习题

::: solution exr:wpg-frieze-letters
1. 跳跃群 p1：字母 L 没有对称。
2. 滑移反射群 p1m1：b 和 d 之间的竖直线是镜面，平移一次移动两个字母。
3. 旋转跳跃群 p2mm：字母 H 有竖直镜面、水平镜面和半转对称。
4. 平移跳跃群 p11g：关于中线的反射把 p 映到同一位置的 b，所以先反射再平移一个字母的距离，就能使边饰图案与自身重合。它没有镜面，也没有半转。
:::

::: solution exr:wpg-lattice-type
1. 约化为$(0, 2)$和$(3, 0)$，满足$\mathbf{u} \cdot \mathbf{v} = 0$，且长度不等：矩形。
2. $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert = 2$且$2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$：六边形。
3. 长度相等且$\mathbf{u} \cdot \mathbf{v} = 0$：正方形。
4. 由@alg:wpg-lattice-reduce得到约化基$(-1, 1)$和$(1, 2)$。然后$\lVert \mathbf{u} \rVert^2 = 2 < 5$且$2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$：有心矩形。
:::

::: solution exr:wpg-hex-orders
对于$n = 2$、$3$和$6$，由@thm:wpg-five-lattices可知$H(\Lambda_6) = D_6$，其中出现的旋转阶为$1$、$2$、$3$和$6$。阶$4$由表格排除，阶$5$由@thm:wpg-crystallographic排除。
:::

::: solution exr:wpg-reduce-hand
这里$\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 63/37$，所以$k = 2$，且$\mathbf{v} - 2\mathbf{u} = (-2, 1)$，后者更短。交换后：$\mathbf{u} = (-2, 1)$，$\mathbf{v} = (6, 1)$。现在二者之比为$-11/5$，$k = -2$且$\mathbf{v} + 2\mathbf{u} = (2, 3)$，满足$13 \ge 5$。约化基是$(-2, 1)$和$(2, 3)$。由于$\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$，且$2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$既不等于$0$也不等于$5$，所以晶格是斜晶格。它的面积是$\lvert 6 \cdot 3 - 1 \cdot 10 \rvert = 8$。
:::

::: solution exr:wpg-p4g-point-group
$G_0 = D_4 = \{I, R_{\pi/2}, R_\pi, R_{3\pi/2}, S_0, S_{\pi/4}, S_{\pi/2}, S_{3\pi/4}\}$。由@thm:wpg-seventeen的证明可知，矩阵为$S_0$和$S_{\pi/2}$的元素是滑动量不为零的滑动反射，而矩阵为$S_{\pi/4}$和$S_{3\pi/4}$的元素中包含关于直线$y = x + 1/2 + k$和$x + y = k + 1/2$的反射。所以答案是$S_{\pi/4}$和$S_{3\pi/4}$。
:::

::: solution exr:wpg-frieze-generators
设$\tau = \tau_{(1, 0)}$和$g = (S_0, (1/2, 0))$，并有表@thm:wpg-seven-friezes。跃动是$\langle \tau \rangle$，步进是$\langle g \rangle$（因为$g^2 = \tau$），侧移是$\langle \tau, S_{\pi/2} \rangle$，旋转跃动是$\langle \tau, -I \rangle$，跳跃是$\langle \tau, S_0 \rangle$，旋转侧移是$\langle g, S_{\pi/2} \rangle$，旋转跳跃是$\langle \tau, S_0, S_{\pi/2} \rangle$。一个只有一个生成元的群是循环群。跳跃包含阶为$S_0$的元素$2$，而无限循环群中没有这样的元素。在其余四个操作中，一个反射或半转将$\tau$共轭到$\tau^{-1}$，因此它们不是阿贝尔群。所以只有跃动和步进需要一个生成元。
:::

::: solution exr:wpg-symmorphic-four
在其余十三行中，各生成元都固定$O$，因此$O$被$G_0$中每个矩阵对应的元素固定。参见@ex:wpg-symmorphic。在pmg和pgg中，对应矩阵$S_0$的元素是$(x, y) \mapsto (x + 1/2 + m, -y + c)$（对某个$c$），且滑移非零，因此这些元素都没有不动点。在p4g中，由@thm:wpg-seventeen的证明可知，对$S_0$也如此。共轭映射是仿射双射，会把不动点映成不动点，因此答案与坐标无关。
:::

::: solution exr:wpg-brick-wall
沿$(2, 0)$和$(1, 1)$的平移把墙映到自身，所以$\Lambda = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 1)$。镜线是竖直线$x = m$和穿过各行中点的水平线$y = k + 1/2$。行与行之间的灰缝不是镜线，因为上下两行的接缝错开。所以$n = 2$在两个方向上都有镜线，而绕$(3/2, 1)$的半转的中心不在任何镜线上。由表可知，该群是cmm。函数`Identify`给出相同答案。
:::

::: hint exr:wpg-no-translations
映射$p$在$G$上是单射，因此只需证明$G_0$是有限的。若不是，则$G$有无穷多个旋转。如果它们都以同一个点为中心，那么中心以外一点的像都落在一个圆上，且有无穷多个。否则，两个中心不同的旋转的交换子是非恒等的平移。
:::

::: hint exr:wpg-crystallographic-cyclotomic
这个多项式是$x^2 - 2\cos(2\pi/n)\, x + 1$，它的一个根是$e^{2\pi i/n}$。$e^{2\pi i/n}$在$\mathbb{Q}$上的次数是$\varphi(n)$，且$\varphi(n) \le 2$只在$n = 1, 2, 3, 4, 6$时成立。
:::

::: hint exr:wpg-forced-lattice
在$\Lambda$中取$\mathbf{u} \ne 0$。则由@prop:wpg-point-group-acts得$R\mathbf{u} \in \Lambda$，且它不在直线$\mathbb{R}\mathbf{u}$上。
:::

::: hint exr:wpg-pm-pg
pg 的元素是带有非零滑移的平移和滑移反射，因此 pg 没有阶为 $2$的元素。pm 的反射的阶为 $2$。
:::

::: hint exr:wpg-domain-p4g
在@thm:wpg-seventeen的坐标下，镜线$x + y = 1/2$、$x - y = 1/2$及其像围成一个以$O$为中心的正方形。取它的四分之一，即顶点为$O$、$(1/2, 0)$、$(0, 1/2)$的三角形。其面积为$1/8$。
:::

::: hint exr:wpg-compute-name
答案是：p4g，其约化基为正方形格的$(-1, 0)$、$(0, 1)$；p31m，其约化基为六边形格的$(1, 0)$、$(-1/2, \sqrt{3}/2)$。在后一种情形下，$(S_0, (0, 1/2))$把$R_{\pi/2}$共轭为绕$(0, 1/2)$的旋转，且$R_{\pi/2}$乘以这个旋转是平移$(-1/2, -1/2)$，而它不属于$\mathbb{Z}^2$。
:::

::: hint exr:wpg-fedorov
这篇论文是用俄语写的。@schattschneider1978介绍了其历史，并以几种记法列出了名称表。
:::

::: hint exr:wpg-polya-motif
具有非平凡稳定子的点位于每个单元格的有限多条对称轴和旋转中心上，因此大多数点的稳定子是平凡的。该图案的对称性将图案$P$映射到图案$g(\text{motif})$，而该图案本身没有对称性。
:::

::: hint exr:wpg-full-symbols
pmg 的完整符号是 p2mg。每个数字后面的字符代表晶胞的一个方向。
:::

::: hint exr:wpg-cost-list
一颗星花费$1$，每个数字至少花费$1/4$，因此一个单词至多有两颗星并且两颗星相邻，或者恰有一个$\mathrm{o}$。然后列出能使总费用达到$2$的数字：对于不含星的单词，各项费用$(n - 1)/n$之和必须等于$2$。
:::
